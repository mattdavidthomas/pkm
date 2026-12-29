Script to re-enable server Ethernet/USB adaptor interface upon reboot.

```
echo "[$(date '+%Y-%m-%d %H:%M:%S')] Network setup started"
  
# turn on Ethernet/USB-C interface for port mirroring
echo 'turning enx5c857e39c89c interface on'
sudo ip link set enx5c857e39c89c up
  
# turn on promisc mode
echo 'setting promisc mode on'
sudo ip link set enx5c857e39c89c promisc on
  
ip link show enx5c857e39c89c
```

`sudo crontab -e` entry:

```
# enable Ethernet/USB-C network interface upon reboot
# sleep to allow network initialisation
@reboot sleep 30 && /home/matt/.local/bin/network-setup.sh >> /home/matt/.local/log/startup-network-setup-job.log 2>&1
# test
#*/1 * * * * /home/matt/.local/bin/network-setup.sh >> /var/log/startup-network-setup-job.log 2>&1
```