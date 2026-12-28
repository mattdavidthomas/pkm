**List certbot certificates**
```
docker exec certbot certbot certificates
```

**Update certificate to include wildcard subdomains**
```
docker exec -it certbot certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials /credentials/cloudflare.ini \
  --dns-cloudflare-propagation-seconds 30 \
  --cert-name custostech.link \
  --expand \
  -d custostech.link \
  -d '*.custostech.link'
```