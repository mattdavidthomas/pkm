Create a bridge from active ethernet connection
```
nmcli -f NAME,UUID,TYPE,DEVICE connection show --active

sudo nmcli connection add \
  type bridge \
  ifname br0 \
  con-name br0 \
  ipv4.method auto \
  ipv6.method auto
```

Attach Ethernet interface
```
sudo nmcli connection add \
  type ethernet \
  ifname enp0s31f6 \
  con-name br0-port \
  master br0
```

Disable autoconnection on original Ethernet profile (if connection drops, re-enable)
```
sudo nmcli connection modify "ORIGINAL_CONNECTION_NAME" \
  connection.autoconnect no
```

Activate bridge
```
sudo nmcli connection up br0
sudo nmcli connection up br0-port
```

Set VM network device as required