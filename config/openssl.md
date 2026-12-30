## Certificates
### Generate Certificate
**For Entra ID App Registration**

```
openssl req -x509 -newkey rsa:2048 -nodes -keyout NAME.key -out NAME.crt -sha256 -days 365 -subj "/CN=APP-NAME"
```

Apply password protection:
```
openssl pkcs12 -export -out entra-app.pfx -inkey NAME.key -in NAME.crt && \ rm NAME.key
```