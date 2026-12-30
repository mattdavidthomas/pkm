**Domain**: `ad.custossandbox.com.au`
**Server Name**: `DC01`

## Health Check Commands
In elevated PS:
```
dcdiag /v
dcdiag /test:dns /v
net share
w32tm /query /status
Get-ADDomain
Get-ADForest
```

## Policy Management
If an option is greyed-out in the local security policy management console, it's due to a higher priority role at the domain/forest/controller level.

**Force update after changes**: `gpupdate \force`

## Assign VM Static IP
Find adaptor and current IP configuration:
```
Get-NetAdapter
Get-NetIPConfiguration

===
PS C:\WINDOWS\system32> Get-NetAdapter

Name                      InterfaceDescription                    ifIndex Status       MacAddress        Link
                                                                                                         Spee
                                                                                                            d
----                      --------------------                    ------- ------       ----------        ----
Ethernet                  Red Hat VirtIO Ethernet Adapter               6 Up           52-54-00-7F-4C-06 ...s


PS C:\WINDOWS\system32> Get-NetIPConfiguration


InterfaceAlias       : Ethernet
InterfaceIndex       : 6
InterfaceDescription : Red Hat VirtIO Ethernet Adapter
NetProfile.Name      : Network
IPv4Address          : 192.168.122.86
IPv6DefaultGateway   :
IPv4DefaultGateway   : 192.168.122.1
DNSServer            : 192.168.122.1

PS C:\WINDOWS\system32> Get-NetIPAddress -AddressFamily IPv4


IPAddress         : 192.168.122.86
InterfaceIndex    : 6
InterfaceAlias    : Ethernet
AddressFamily     : IPv4
Type              : Unicast
PrefixLength      : 24
PrefixOrigin      : Dhcp
SuffixOrigin      : Dhcp
AddressState      : Preferred
ValidLifetime     : 00:53:05
PreferredLifetime : 00:53:05
SkipAsSource      : False
PolicyStore       : ActiveStore

IPAddress         : 127.0.0.1
InterfaceIndex    : 1
InterfaceAlias    : Loopback Pseudo-Interface 1
AddressFamily     : IPv4
Type              : Unicast
PrefixLength      : 8
PrefixOrigin      : WellKnown
SuffixOrigin      : WellKnown
AddressState      : Preferred
ValidLifetime     :
PreferredLifetime :
SkipAsSource      : False
PolicyStore       : ActiveStore
```

Note the
- IPv4 Address
- Subnet Mask
- Default Gateway
- DNS Services (ideally DC's IP?)

If VM is using a `libvirt` NAT network, check from host:
```
sudo virsh net-list --all
sudo virsh net-dumpxml default 

===
in ...docker/development took 4.1s ➜  sudo virsh net-list --all
sudo virsh net-dumpxml default
[sudo: authenticate] Password:                  
 Name      State    Autostart   Persistent
--------------------------------------------
 default   active   yes         yes

<network connections='2'>
  <name>default</name>
  <uuid>8e3a4099-22af-49b9-a986-35d734ce44be</uuid>
  <forward mode='nat'>
    <nat>
      <port start='1024' end='65535'/>
    </nat>
  </forward>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:5b:9d:28'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
    </dhcp>
  </ip>
</network>
```

- Check DHCP allocation range `<dhcp></dhcp>` 
	- choose unused address within subnet but outside of DHCP pool or reserve address in DHCP
	- above indicates that all usable addresses are within the pool - **use DCHP reservation in `libvirt`**
	- run `Get-NetIPConfiguration` on each VM and `sudo virsh net-dhcp-leases default` where `default` is the bridge network name to show DHCP leases and MAC addresses for the VMs
	- using `192.168.122.86` for SyncVM, pointing its DNS to the DC's IP: `192.168.122.10`

**Create persistent DHCP reservation using the VMs MAC address on host:**
```
sudo virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:7f:4c:06' name='WIN-735NPT7HSHD' ip='192.168.122.86'/>" \
  --live --config
```

Verify with `sudo virsh net-dumpxml default`

![[Pasted image 20261229232143.png]]