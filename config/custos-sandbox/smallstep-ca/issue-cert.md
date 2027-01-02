```
step ca certificate <subject> <crt-file> <key-file>
```

For AD DC, need to use custom x509 template with server authentication EKU and custom SAN, then convert PEM files to PFX/PKCS#12 bundle

Create server auth template `server.tpl`
```
{
  "subject": {{ toJson .Subject }},
  "sans": {{ toJson .SANs }},
  "keyUsage": ["digitalSignature", "keyEncipherment"],
  "extKeyUsage": ["serverAuth"]
}
```

Issue certificate
```
step ca certificate <SUBJECT> dc.crt dc.key \
  --san <SAN> \
  --template server.tpl
```

Convert to PFX for DC:
`step certificate p12 dc.pfx dc.crt dc.key`

Import into DC using `Manage Computer Certificates`