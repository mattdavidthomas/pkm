Yes. For your Ubuntu server, I'd make the recovery container read-only by default, remove privileged access, and only grant additional access temporarily when necessary.

However, there's a safer option for your specific situation: use a timed rollback for network changes, with physical console access as your fallback. A Docker container cannot rescue you if Dockge itself becomes unreachable.

### 1. Safer Docker Compose configuration

Replace the previous configuration with:

services:
host-recovery:
image: ubuntu:24.04
container_name: host-recovery
restart: "no"

stdin_open: true
tty: true
command: ["sleep", "infinity"]

network_mode: host
pid: host

privileged: false
cap_drop:
- ALL

security_opt:
- no-new-privileges:true

read_only: true

tmpfs:
- /tmp:rw,noexec,nosuid,size=32m

volumes:
- /:/host:ro

mem_limit: 128m
pids_limit: 64

#### What this improves

|Safeguard|Purpose|
|---|---|
|`privileged: false`|Avoids granting all host capabilities|
|`cap_drop: ALL`|Removes Linux capabilities|
|`no-new-privileges`|Prevents privilege escalation through exec|
|`read_only: true`|Makes the container's root filesystem read-only|
|`/:/host:ro`|Allows inspection without modifying host files|
|`restart: "no"`|Prevents automatic restart|
|Memory and PID limits|Restricts resource consumption|

This is a diagnostic container, not a full host-recovery shell. It cannot directly repair Netplan or enter privileged host namespaces.

Because it still shares the host network and PID namespaces, it is not strongly isolated. Only run it when needed.

### 2. Safer recovery methods

For your homelab, I'd rank the options as follows:

|Method|Recommendation|
|---|---|
|Physical monitor and keyboard|Best independent recovery method|
|IPMI / remote KVM, if supported|Best remote recovery method|
|Timed network rollback|Best protection when changing Netplan|
|SSH over a second management interface|Good if configured independently|
|Dockge recovery container|Useful diagnostic fallback, not independent recovery|

#### Timed rollback example

Before making a risky network change, back up the working Netplan configuration and schedule a rollback using `systemd-run`.

For example:

sudo cp /etc/netplan/00-installer-config.yaml /root/netplan-working.yaml

After preparing the proposed change, schedule a rollback before applying it:

sudo systemd-run \
--unit=netplan-rollback \
--on-active=3min \
/bin/sh -c 'cp /root/netplan-working.yaml /etc/netplan/00-installer-config.yaml && netplan apply'

Then apply the change:

sudo netplan apply

If the connection breaks, the scheduled job should attempt to restore the previous configuration after three minutes.

If the new configuration works, cancel the rollback timer:

sudo systemctl stop netplan-rollback.timer

Caution: A scheduled rollback is not guaranteed if the network service or host becomes unresponsive. Also, restoring the YAML may not immediately restore the original DHCP address.

### 3. My recommendation for your setup

Since you have an unused `enp46s0` interface, a particularly good long-term solution would be to connect it to your LAN and configure it as an independent management interface, with a stable IP and appropriate routing.

That gives you a second way into the Ubuntu server when changing the primary bridge, without relying on Docker or Dockge.

For now, I'd keep your working `br0` at `192.168.0.235`, use the diagnostic container only when necessary, and prepare a timed rollback before changing DHCP behaviour again.

Configure enp46s0 for management access

Let's configure `enp46s0` as a dedicated management interface for your Ubuntu server, independent of the `br0` bridge used by Home Assistant.

I recommend a static management IP with no default gateway, so it doesn't interfere with your existing Docker, Traefik or KVM networking.

### 1. Recommended network layout

![](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20Segoe%20UI%2C%20Helvetica%2C%20Apple%20Color%20Emoji%2C%20Arial%2C%20sans-serif%2C%20Segoe%20UI%20Emoji%2C%20Segoe%20UI%20Symbol%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argba\(255%2C%20255%2C%20255%2C%200.87\)%22%20viewBox%3D%220%200%20340%20174%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%0A%20%20%20%20%3Crect%20x%3D%22107%22%20y%3D%226%22%20width%3D%22126%22%20height%3D%2235%22%20rx%3D%228%22%20fill%3D%22%2364748b%22%20fill-opacity%3D%22.16%22%20stroke%3D%22%2364748b%22%2F%3E%0A%20%20%20%20%3Ctext%20x%3D%22170%22%20y%3D%2220%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20fill%3D%22currentColor%22%20font-weight%3D%22600%22%3ELAN%20%2F%20Router%3C%2Ftext%3E%0A%20%20%20%20%3Ctext%20x%3D%22170%22%20y%3D%2233%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3E192.168.0.1%3C%2Ftext%3E%0A%20%20%20%20%3Cpath%20d%3D%22M170%2041%20V57%20M82%2057%20H258%20M82%2057%20V78%20M258%2057%20V78%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.7%22%20fill%3D%22none%22%2F%3E%0A%20%20%20%20%3Crect%20x%3D%225%22%20y%3D%2278%22%20width%3D%22153%22%20height%3D%2254%22%20rx%3D%228%22%20fill%3D%22%230D9488%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%230D9488%22%2F%3E%0A%20%20%20%20%3Ctext%20x%3D%2281%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3Eenp45s0%20%E2%86%92%20br0%3C%2Ftext%3E%0A%20%20%20%20%3Ctext%20x%3D%2281%22%20y%3D%22109%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E192.168.0.235%3C%2Ftext%3E%0A%20%20%20%20%3Ctext%20x%3D%2281%22%20y%3D%22122%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3ENormal%20traffic%20%2B%20VMs%3C%2Ftext%3E%0A%20%20%20%20%3Crect%20x%3D%22182%22%20y%3D%2278%22%20width%3D%22153%22%20height%3D%2254%22%20rx%3D%228%22%20fill%3D%22%232563eb%22%20fill-opacity%3D%22.12%22%20stroke%3D%22%232563eb%22%2F%3E%0A%20%20%20%20%3Ctext%20x%3D%22258%22%20y%3D%2294%22%20text-anchor%3D%22middle%22%20font-size%3D%2212%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3Eenp46s0%3C%2Ftext%3E%0A%20%20%20%20%3Ctext%20x%3D%22258%22%20y%3D%22109%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20fill%3D%22currentColor%22%3E192.168.0.50%3C%2Ftext%3E%0A%20%20%20%20%3Ctext%20x%3D%22258%22%20y%3D%22122%22%20text-anchor%3D%22middle%22%20font-size%3D%2210%22%20fill%3D%22currentColor%22%3EManagement%20SSH%3C%2Ftext%3E%0A%20%20%20%20%3Cpath%20d%3D%22M81%20132%20V145%20H258%20V132%22%20stroke%3D%22%2364748b%22%20stroke-width%3D%221.5%22%20fill%3D%22none%22%2F%3E%0A%20%20%20%20%3Ctext%20x%3D%22170%22%20y%3D%22164%22%20text-anchor%3D%22middle%22%20font-size%3D%2211%22%20font-weight%3D%22600%22%20fill%3D%22currentColor%22%3EUbuntu%20homeserver%3C%2Ftext%3E%0A%20%20%3C%2Fsvg%3E)Proposed arrangement. Both interfaces connect to your LAN, but only br0 supplies the default route.

One consideration: two interfaces on the same `192.168.0.0/24` subnet can cause ARP and asymmetric-routing issues. For a truly reliable rescue interface, a separate management VLAN/subnet is preferable. The configuration below is a practical first step, but not fully independent of the LAN.

### 2. Connect the second Ethernet port

Connect `enp46s0` to a spare port on your Omada switch.

Check its link status:

cat /sys/class/net/enp46s0/carrier

`1` means a physical link is detected.

### 3. Update Netplan

Back up your current configuration:

sudo cp /etc/netplan/00-installer-config.yaml /root/netplan-before-management.yaml

In `/etc/netplan/00-installer-config.yaml`, leave `enp45s0` and `br0` unchanged.

Replace only the existing `enp46s0` section with:

enp46s0:
dhcp4: false
dhcp6: false
addresses:
- 192.168.0.50/24
optional: true

This assumes `192.168.0.50` is unused and outside your router's DHCP allocation range or otherwise excluded from assignment.

There is deliberately no gateway or DNS configuration on `enp46s0`.

### 4. Validate and apply

sudo netplan generate

Because you're connected over SSH, arrange physical console access or a timed rollback before applying.

Then:

sudo netplan apply

Verify:

ip -br addr show enp46s0
ip route

### 5. Test management access

From another computer on your LAN:

ssh matt@192.168.0.50

If it doesn't connect, check Ubuntu's firewall:

sudo ufw status numbered

Only if SSH is being blocked, add a narrowly scoped rule for your trusted management computer, rather than opening SSH to the whole network.

### Before you apply

I need to confirm one important detail:

Can your Omada switch and router support a separate management VLAN/subnet, or do you want to keep both Ethernet interfaces on your existing `192.168.0.x` LAN?

A separate subnet would be my preferred solution for avoiding routing conflicts and making `enp46s0` a more dependable recovery interface.