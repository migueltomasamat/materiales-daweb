---
hide:
  - navigation
---

# UD2 · Administración avanzada de servidores web

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA2](../../guia/resultados-aprendizaje/ra2.md)** (*Gestiona servidores Web, evaluando y aplicando criterios de configuración para el acceso seguro a los servicios*, **20 %** de la nota del módulo) abarcando `CE2a`–`CE2i`. Aprenderás a ajustar parámetros globales, activar módulos, configurar múltiples sitios virtuales (*VirtualHosts*), implantar control de acceso y autenticación, desplegar certificados **TLS 1.3** con cabeceras de endurecimiento y medir rendimiento mediante pruebas de carga.

---

## 1. Parámetros clave de administración y módulos (`CE2a`, `CE2b`)

La configuración eficiente de un servidor web parte de entender su modelo de concurrencia, límites de recursos y extensibilidad modular:

| Área | Directivas en **Nginx** | Directivas en **Apache 2.4** | Propósito |
| :--- | :--- | :--- | :--- |
| **Concurrencia** | `worker_processes auto;`, `worker_connections 1024;` | MPM `event`: `MaxRequestWorkers`, `ThreadsPerChild` | Escalar conexiones simultáneas sin agotar RAM |
| **Límites y tiempos** | `keepalive_timeout 65;`, `client_max_body_size 16m;` | `KeepAliveTimeout 5`, `LimitRequestBody 16777216` | Prevenir abusos (*Slowloris*, subidas masivas) |
| **Compresión** | `gzip on;`, `gzip_types ...`, `brotli on;` | `mod_deflate`, `mod_brotli` | Reducir ancho de banda en texto/JSON/CSS/JS |
| **Ocultación** | `server_tokens off;` | `ServerTokens Prod`, `ServerSignature Off` | Evitar exponer versiones exactas en respuestas |

### Gestión de módulos

- **Apache 2.4** carga módulos dinámicos mediante `a2enmod` / `a2dismod`: `ssl`, `rewrite`, `headers`, `proxy`, `proxy_http`, `deflate`, `http2`, `auth_basic`.
- **Nginx** incluye módulos compilados (estáticos) y módulos dinámicos (`load_module modules/ngx_http_brotli_filter_module.so;`), verificables con `nginx -V`.

```bash
# Apache 2.4: activar módulos esenciales para producción segura
sudo a2enmod ssl headers rewrite http2 proxy proxy_http deflate
sudo apache2ctl -M | grep -E "ssl|headers|rewrite|http2|proxy"
```

---

## 2. Sitios virtuales (*VirtualHosts*) y ajustes de despliegue (`CE2c`, `CE2i`)

Los **sitios virtuales basados en nombre** (*Name-based VirtualHosts*) permiten servir múltiples aplicaciones (`app.daw.local`, `api.daw.local`, `docs.daw.local`) en los puertos `80`/`443` de una misma dirección IP utilizando la cabecera HTTP `Host` y la extensión TLS **SNI** (*Server Name Indication*).

<iframe class="anatomy-embed" src="../../assets/ud02/virtualhosts-modulos-web.html" loading="lazy"></iframe>

=== "Nginx (`server` block para SPA + API)"
    ```nginx
    server {
        listen 443 ssl;
        http2 on;
        server_name app.daw.local;

        root /var/www/app/dist;
        index index.html;

        # Enrutado SPA (React / Vue / Angular)
        location / {
            try_files $uri $uri/ /index.html;
        }

        # Caché inmutable para assets con hash
        location ~* \.(?:js|css|woff2|svg|webp)$ {
            expires 30d;
            add_header Cache-Control "public, immutable";
        }

        # Páginas de error personalizadas
        error_page 404 /404.html;
        error_page 500 502 503 504 /50x.html;
    }
    ```

=== "Apache 2.4 (`<VirtualHost>`)"
    ```apache
    <VirtualHost *:443>
        ServerName app.daw.local
        DocumentRoot /var/www/app/dist

        <Directory /var/www/app/dist>
            Options -Indexes +FollowSymLinks
            AllowOverride None
            Require all granted
            FallbackResource /index.html
        </Directory>

        ErrorLog ${APACHE_LOG_DIR}/app-error.log
        CustomLog ${APACHE_LOG_DIR}/app-access.log combined
    </VirtualHost>
    ```

!!! warning "Desactivar siempre el listado de directorios"
    En Apache usa `Options -Indexes` y en Nginx mantén `autoindex off;` (valor por defecto). Dejar el listado habilitado expone archivos de respaldo, `.env` o código fuente no previsto.

---

## 3. Autenticación y control de acceso (`CE2d`)

El servidor web puede actuar como primera barrera de control de acceso antes de alcanzar la aplicación (por ejemplo, protegiendo entornos de *staging*, paneles de métricas o herramientas administrativas):

- **Control por IP / subred:** restringir rutas administrativas (`/admin`, `/metrics`) a la LAN corporativa o VPN.
- **Autenticación HTTP Basic sobre HTTPS:** genera credenciales con `htpasswd -B` (**bcrypt**, nunca MD5 ni texto plano) fuera del `DocumentRoot`.
- **Limitación de tasa (*rate limiting*):** en Nginx `limit_req_zone` y `limit_req` mitigan ataques de fuerza bruta sobre `/login`.

```bash
# Crear archivo de contraseñas con bcrypt fuera del árbol web
sudo apt install -y apache2-utils
sudo htpasswd -c -B /etc/nginx/.htpasswd_admin admin
sudo chmod 640 /etc/nginx/.htpasswd_admin
sudo chown root:www-data /etc/nginx/.htpasswd_admin
```

```nginx
# Protección combinada: red interna O autenticación Basic (satisfy any)
location /admin/ {
    satisfy any;
    allow 10.20.0.0/24;
    deny all;

    auth_basic "Área restringida de administración";
    auth_basic_user_file /etc/nginx/.htpasswd_admin;
}
```

---

## 4. Certificados digitales y comunicaciones seguras HTTPS/TLS 1.3 (`CE2e`, `CE2f`)

**HTTPS** encapsula HTTP sobre **TLS** (*Transport Layer Security*), garantizando **confidencialidad** (cifrado simétrico negociado), **integridad** (AEAD) y **autenticidad del servidor** (certificado X.509 firmado por una Autoridad de Certificación).

- **Entornos públicos en producción:** certificados gratuitos y renovables automáticamente con **Let's Encrypt / ACME** (`certbot --nginx` o Caddy/Traefik).
- **Entornos locales / intranet de aula:** Autoridad de Certificación (CA) interna con `openssl` o `mkcert`, incluyendo siempre la extensión **SAN** (*Subject Alternative Name*) porque los navegadores modernos rechazan certificados que solo usan `CN`.

<iframe class="anatomy-embed" src="../../assets/ud02/tls13-control-acceso.html" loading="lazy"></iframe>

### Perfil recomendado de endurecimiento HTTPS (2026)

1. **Redirección permanente `301`/`308`** del puerto `80` al `443`.
2. **Protocolos:** solo `TLSv1.2` y `TLSv1.3` (desactivar SSLv3, TLS 1.0 y TLS 1.1).
3. **Cabeceras de seguridad HTTP:**
   - `Strict-Transport-Security: max-age=31536000; includeSubDomains` (**HSTS**)
   - `X-Content-Type-Options: nosniff`
   - `X-Frame-Options: DENY` (o `frame-ancestors 'none'` en CSP)
   - `Content-Security-Policy` restrictiva y `Referrer-Policy: strict-origin-when-cross-origin`.

Consulta el paso a paso completo en [Manual: HTTPS, TLS 1.3 y gestión de certificados](../../recursos/manuales/https-tls-certificados.md).

---

## 5. Pruebas de rendimiento y documentación de seguridad (`CE2g`, `CE2h`)

Validar un servidor web antes de pasar a producción implica comprobar tanto su **corrección funcional/criptográfica** como su **comportamiento bajo carga**:

```bash
# 1. Comprobar redirección, TLS 1.3 y cabeceras de seguridad
curl -I http://app.daw.local
curl -I https://app.daw.local
openssl s_client -connect app.daw.local:443 -servername app.daw.local -tls1_3 </dev/null

# 2. Pruebas de rendimiento y concurrencia (ApacheBench / wrk / hey)
ab -n 2000 -c 50 -k https://app.daw.local/
# Alternativa moderna con histograma de latencias (p50, p95, p99)
hey -z 15s -c 40 https://app.daw.local/
```

| Métrica | Qué mide | Umbral orientativo en laboratorio |
| :--- | :--- | :--- |
| **Requests/sec (RPS)** | Capacidad de despacho sostenido | Depende de si el recurso es estático o dinámico |
| **Latencia p95 / p99** | Tiempo de respuesta del 95 % / 99 % de peticiones | < 50 ms estáticos · < 300 ms API simple |
| **Errores 5xx / timeouts** | Saturación de *workers* o *sockets* | **0 %** bajo carga nominal |

La documentación de administración (`docs/HARDENING-WEB.md`, `CE2h`) debe recoger inventario de *VirtualHosts*, política de renovación de certificados, lista de módulos activos, ubicación de registros/rotación (`logrotate`) y línea base de rendimiento medida.

---

## Actividades y recursos de la unidad

- **Boletín práctico de la unidad:** [Boletín UD2](../../ejercicios/ud02.md)
  - [Ejercicio 1 · Ajuste de parámetros globales y activación de módulos](../../ejercicios/ud02.md#ej1-parametros-modulos-web) (`CE2a`, `CE2b`)
  - [Ejercicio 2 · Creación de VirtualHosts y ajustes para despliegue SPA/estático](../../ejercicios/ud02.md#ej2-virtualhosts-nginx-apache) (`CE2c`, `CE2i`)
  - [Ejercicio 3 · Control de acceso por IP, autenticación bcrypt y rate limiting](../../ejercicios/ud02.md#ej3-autenticacion-control-acceso) (`CE2d`)
  - [Ejercicio 4 · Emisión de certificados con SAN, TLS 1.3 y cabeceras HSTS/CSP](../../ejercicios/ud02.md#ej4-certificados-tls13-hsts) (`CE2e`, `CE2f`)
  - [Ejercicio 5 · Pruebas de carga, auditoría de cabeceras y guía de hardening](../../ejercicios/ud02.md#ej5-benchmark-documentacion-web) (`CE2g`, `CE2h`, `CE2i`)
- **Manual complementario:** [HTTPS, TLS 1.3 y gestión de certificados](../../recursos/manuales/https-tls-certificados.md)
- **Vídeo recomendado:** [UD2 · Administración avanzada de servidores web](../../recursos/videos.md#ud2-administracion-avanzada-de-servidores-web)
