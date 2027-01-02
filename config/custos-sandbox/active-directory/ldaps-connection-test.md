```
openssl s_client \
  -connect dc01.ad.custossandbox.com.au:636 \
  -servername dc01.ad.custossandbox.com.au \
  -verify_hostname dc01.ad.custossandbox.com.au \
  -showcerts </dev/null
```