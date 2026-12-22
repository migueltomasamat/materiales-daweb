---
hide:
  - navigation
---

# UD3 · Servidores de aplicaciones y despliegue

## Objetivos y criterios de evaluación

Esta unidad cubre el **[RA3](../../guia/resultados-aprendizaje/ra3.md)** (*Implanta aplicaciones Web en servidores de aplicaciones, evaluando y aplicando criterios de configuración para su funcionamiento seguro*, **20 %** del módulo) y sus criterios `CE3a`–`CE3i`. Estudiaremos la arquitectura interna de **Apache Tomcat 11** (como referencia del currículo Jakarta EE) y su comparación con **Node.js (PM2)** y **PHP-FPM**, la cooperación con **Nginx/Apache** como proxy inverso, la seguridad con *Realms*, la gestión de sesiones y el despliegue verificado y documentado.

---

## 1. Arquitectura, componentes y configuración de un servidor de aplicaciones (`CE3a`, `CE3b`)

Un servidor de aplicaciones proporciona un **contenedor gestionado** donde corren los componentes web: gestiona el ciclo de vida, el *pool* de hilos, la resolución de *DataSources* JNDI, filtros de peticiones, autenticación y sesiones HTTP.

### Jerarquía de componentes en Apache Tomcat 11

- **`Server`:** instancia completa de la JVM (`conf/server.xml`).
- **`Service`:** agrupa uno o más **`Connector`** (HTTP/1.1 puerto `8080`, HTTPS `8443`, AJP `8009`) con un único motor **`Engine`** (Catalina).
- **`Host`:** equivalente a un *VirtualHost* (por defecto `localhost`, directorio `webapps/`).
- **`Context`:** representa una aplicación web concreta (`/tienda`, `/api`), configurable en `META-INF/context.xml`.

| Directorio / archivo de Tomcat | Función principal |
| :--- | :--- |
| `conf/server.xml` | Conectores, puertos, *Engine*, *Host*, *Realms* y *Valves* de acceso |
| `conf/web.xml` | Configuración por defecto de servlets, tipos MIME y tiempo de expiración de sesión |
| `conf/context.xml` | Recursos compartidos por defecto (*DataSources* JNDI, gestor de sesiones) |
| `conf/tomcat-users.xml` | Usuarios y roles locales (solo recomendable para pruebas; en producción usar JDBC/LDAP) |
| `lib/` | Bibliotecas JAR compartidas por el servidor y todas las aplicaciones (ej. driver JDBC `postgresql-*.jar`) |
| `webapps/` | Directorio de despliegue de archivos `.war` o carpetas descomprimidas |
| `logs/` | `catalina.out`, `localhost_access_log.*.txt` y errores de aplicación |

---

## 2. Cooperación entre servidor web y servidor de aplicaciones (`CE3c`)

En producción nunca se expone el servidor de aplicaciones directamente a Internet: delante se coloca **Nginx** o **Apache 2.4** como **proxy inverso** encargado de:

1. Terminar **HTTPS/TLS 1.3** y servir recursos estáticos con caché.
2. Enrutar tráfico dinámico al backend en red interna (`127.0.0.1:8080` o nombre de servicio Docker `app:8080`).
3. Reenviar cabeceras de origen (`Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`) y balancear carga entre varias réplicas.

<iframe class="anatomy-embed" src="../../assets/ud03/cooperacion-nginx-tomcat.html" loading="lazy"></iframe>

=== "Proxy inverso Nginx → Tomcat / Node.js"
    ```nginx
    upstream backend_app {
        server app1:8080 max_fails=3 fail_timeout=15s;
        server app2:8080 max_fails=3 fail_timeout=15s;
        keepalive 32;
    }

    server {
        listen 443 ssl;
        http2 on;
        server_name portal.daw.local;

        location / {
            proxy_pass http://backend_app;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_read_timeout 60s;
        }
    }
    ```

=== "Tomcat `RemoteIpValve` (`conf/server.xml`)"
    ```xml
    <!-- Permite que Tomcat reconozca la IP del cliente y HTTPS detrás de Nginx -->
    <Valve className="org.apache.catalina.valves.RemoteIpValve"
           internalProxies="172\.(?:1[6-9]|2\d|3[0-1])\.\d+\.\d+|127\.0\.0\.1"
           remoteIpHeader="x-forwarded-for"
           protocolHeader="x-forwarded-proto" />
    ```

---

## 3. Seguridad, *Realms*, sesiones y filtros (`CE3d`, `CE3e`)

Los servidores de aplicaciones integran mecanismos declarativos de seguridad, control de sesiones y auditoría de solicitudes:

<iframe class="anatomy-embed" src="../../assets/ud03/seguridad-realms-tomcat.html" loading="lazy"></iframe>

- **Dominios de seguridad (*Realms*):** desacoplan el origen de identidades del código de la aplicación (`DataSourceRealm` contra PostgreSQL/MariaDB con contraseñas *hasheadas* PBKDF2/bcrypt, o `JNDIRealm` contra OpenLDAP en la UD5).
- **Restricciones declarativas en `WEB-INF/web.xml`:** definen `<security-constraint>` (rutas protegidas, roles permitidos y `<transport-guarantee>CONFIDENTIAL</transport-guarantee>`) y `<login-config>` (`FORM` o `BASIC`).
- **Sesiones seguras y persistentes:**
  - Marcar siempre las cookies de sesión con `HttpOnly`, `Secure` y `SameSite=Lax` (o `Strict`) y un `<session-timeout>` razonable (ej. 30 min).
  - En arquitecturas con varias instancias detrás de balanceador, externalizar las sesiones a **Redis** o base de datos para evitar pérdida de sesión si cae un nodo.
- **Registros de acceso y filtros (*Valves* / *Middlewares*):** `AccessLogValve` registra IP real, método, código HTTP y tiempo en milisegundos (`%D`); `RemoteAddrValve` restringe `/manager` a direcciones administrativas; eliminar `examples/` y `docs/` en producción.

---

## 4. Despliegue de aplicaciones en entornos reales (`CE3e`, `CE3f`)

### Despliegue en Apache Tomcat (WAR) vs. Node.js y PHP-FPM

| Stack | Artefacto / formato | Estrategia de despliegue seguro | Gestión de procesos |
| :--- | :--- | :--- | :--- |
| **Tomcat 11 (Java)** | Archivo `.war` (copiado a `webapps/` o vía `ROOT.war`) | Usuario sin privilegios (`tomcat`), `autoDeploy="false"` en producción, *DataSource* por entorno | `systemd` o contenedor inmutable (`COPY app.war`) |
| **Node.js 22 LTS** | Código compilado (`dist/`) + `package-lock.json` | `NODE_ENV=production`, `npm ci --omit=dev`, usuario `node` no root | `PM2` en modo *cluster* o contenedor con réplicas |
| **PHP-FPM 8.4** | Código PHP + `vendor/` (`composer install --no-dev`) | `open_basedir`, `expose_php = Off`, `display_errors = Off`, *OPcache* activo | Pool `php-fpm` escuchando en socket Unix o `:9000` |

```xml
<!-- Ejemplo de cookie segura y página de error en WEB-INF/web.xml -->
<session-config>
    <session-timeout>30</session-timeout>
    <cookie-config>
        <http-only>true</http-only>
        <secure>true</secure>
    </cookie-config>
    <tracking-mode>COOKIE</tracking-mode>
</session-config>
```

---

## 5. Pruebas de rendimiento y documentación de operación (`CE3g`, `CE3h`, `CE3i`)

Tras implantar la aplicación debemos verificar:

1. **Pruebas funcionales (*smoke tests*):** rutas públicas, autenticación por roles (`401`/`403`/`200`), persistencia en BD y cabeceras `Set-Cookie` (`HttpOnly; Secure; SameSite`).
2. **Pruebas de rendimiento y estabilidad:** uso de memoria heap JVM (`jstat` / `docker stats`), conexiones activas en el *pool* de BD y latencia p95 con `hey` o `k6`.
3. **Documentación diferenciada:**
   - **Manual de administración del servidor de aplicaciones (`CE3h`):** configuración de conectores, JVM (`-Xms`/`-Xmx`), *Realms*, rotación de logs y recomendaciones de seguridad.
   - **Guía de despliegue de la aplicación (`CE3i`):** requisitos del artefacto (`.war`/imagen), variables/JNDI, migraciones de BD, comprobaciones post-despliegue y plan de *rollback*.

---

## Actividades y recursos de la unidad

- **Boletín práctico de la unidad:** [Boletín UD3](../../ejercicios/ud03.md)
  - [Ejercicio 1 · Arquitectura, directorios y archivos clave de Tomcat 11](../../ejercicios/ud03.md#ej1-arquitectura-config-tomcat) (`CE3a`, `CE3b`)
  - [Ejercicio 2 · Cooperación Nginx (proxy inverso TLS) + servidor de aplicaciones](../../ejercicios/ud03.md#ej2-proxy-inverso-cooperacion) (`CE3c`)
  - [Ejercicio 3 · Seguridad declarativa, Realms y endurecimiento de sesiones](../../ejercicios/ud03.md#ej3-realms-seguridad-sesiones) (`CE3d`, `CE3e`)
  - [Ejercicio 4 · Despliegue completo de aplicación WAR y servicio Node.js/PHP-FPM](../../ejercicios/ud03.md#ej4-despliegue-war-node-php) (`CE3e`, `CE3f`)
  - [Ejercicio 5 · Pruebas de carga, inspección de logs y documentación dual](../../ejercicios/ud03.md#ej5-pruebas-carga-documentacion-app) (`CE3g`, `CE3h`, `CE3i`)
- **Manual complementario:** [Docker Compose para despliegues reproducibles](../../recursos/manuales/docker-compose-despliegue.md)
- **Vídeo recomendado:** [UD3 · Servidores de aplicaciones y despliegue](../../recursos/videos.md#ud3-servidores-de-aplicaciones-y-despliegue)
