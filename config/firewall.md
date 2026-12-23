**Allow docker network containers to initiate SSH connections to host**
```
sudo ufw allow from 172.23.0.0/16 to any port 42987 proto tcp
```
**Delete**
```
sudo ufw delete allow from 172.23.0.0/16 to any port 42987 proto tcp
```
**Ensure LAN SSH rule is still present before making changes**
```
sudo ufw status | grep 42987
```