---
hide:
  - navigation
---

# Manual de HTTPS/TLS con CA privada y Let's Encrypt

## Certificado local con `mkcert` u `OpenSSL` (con SAN)

```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes   -keyout app.key -out app.crt -days 365   -subj "/CN=app.daw.local" -addext "subjectAltName=DNS:app.daw.local,DNS:api.daw.local"
```

## Certificado público gratuito con Certbot (ACME)

```bash
sudo certbot --nginx -d miapp.ejemplo.es --redirect --hsts
sudo certbot renew --dry-run
```

---

[:lucide-arrow-left: Volver a manuales adicionales](index.md)
