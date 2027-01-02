Route specific DNS queries to a specific IP
e.g. DC runs on libvirt network, so route only `ad.custossandbox.com.au` queries to `192.168.122.10`

Get route `ip route get 192.168.122.10`
```
in ~ ➜  ip route get 192.168.122.10
192.168.122.10 dev virbr0 src 192.168.122.1 uid 1000 
    cache 
```

Run
```
sudo resolvectl dns virbr0 192.168.122.10
sudo resolvectl domain virbr0 '~ad.custossandbox.com.au'
```

Test
```
 ◆  [01/01/2027 19:55:00] with matt@homeserver 192.168.0.49
in ~ ➜  resolvectl query dc01.ad.custossandbox.com.au
dc01.ad.custossandbox.com.au: 192.168.122.10   -- link: virbr0

-- Information acquired via protocol DNS in 2.2ms.
-- Data is authenticated: no; Data was acquired via local or encrypted transport: no
-- Data from: network
```

