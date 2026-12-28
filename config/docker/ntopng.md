USB/Ethernet Adaptor Interface: `enx5c857e39c89c`
Upon server reboot, likely in `DOWN` mode (check using `ip -br link show`)

**Set UP**: `sudo ip link set enx5c857e39c89c up`
**Set PROMISC ON**: `sudo ip link set enx5c857e39c89c promisc on`