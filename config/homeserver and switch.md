# Errors
### `traefik` Unable to Open

Was getting gateway errors when attempting to open applications exposed through my Cloudflare tunnel.

If due to 'port already in use', check if another reverse proxy is running - e.g. `nginx` container
Stop `nginx` and restart `traefik`

### `ntopng` Unable to Open Interface
- Switch is connected via USB-Ethernet adaptor
	- interface name: `enx5c857e39c89c`
	- Check interface state (should be UP): `ip -br link`
	- If DOWN, use `sudo ip link set enx5c857e39c89c up`
	- Restart `ntopng` using `docker restart ntopng`