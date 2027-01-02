**Allow docker network containers to initiate SSH connections to host**
```
sudo ufw allow from 172.23.0.0/16 to any port 42987 proto tcp
```

~~**Delete**~~
```
sudo ufw delete allow from 172.23.0.0/16 to any port 42987 proto tcp
```

**Don't delete** as this allows **docker subnet to access ssh**

**Ensure LAN SSH rule is still present before making changes**
```
sudo ufw status | grep 42987
```

# UPDATE
Migrated to `tailscale` for SSH/management access.
Use `ssh` command with `ip` from tailscale admin console.

Removed `ufw` rules:
```
[ 3] 42987/tcp                  ALLOW IN    192.168.0.0/24            
[ 4] 42987/tcp                  ALLOW IN    172.23.0.0/16 
```

Added `ufw` rules:
```
[ 5] 22/tcp on tailscale0       ALLOW IN    Anywhere                  
[ 6] 22/tcp (v6) on tailscale0  ALLOW IN    Anywhere (v6) 
```

**Removed cloudflare published application/route**:
**Hostname**: `ssh.matthewthomas.cc`'
**Service URL**: `ssh://172.22.0.1:42987`