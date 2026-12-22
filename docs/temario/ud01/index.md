---
hide:
  - navigation
---

# UD1 · Arquitecturas web y contenedores

## Objetivos y criterios de evaluación

Esta unidad cubre el **[RA1](../../guia/resultados-aprendizaje/ra1.md)** (*Implanta arquitecturas Web analizando y aplicando criterios de funcionalidad*, **15 %** de la calificación del módulo) y sus nueve criterios de evaluación (`CE1a`–`CE1i`). Al completarla serás capaz de comparar arquitecturas web modernas, instalar y verificar servidores web y de aplicaciones tanto de forma nativa como sobre **Docker Compose**, analizar la estructura y descriptores de una aplicación web y documentar el proceso completo de implantación.

---

## 1. Arquitecturas web: evolución y modelos (`CE1a`)

Una **arquitectura web** define cómo se distribuyen las responsabilidades de presentación, lógica de negocio, persistencia de datos y seguridad entre cliente y servidor.

| Modelo | Distribución de capas | Ventajas | Inconvenientes |
| :--- | :--- | :--- | :--- |
| **Monolito de 2 capas** | Servidor web/app + SGBD en 1–2 nodos | Despliegue simple, baja latencia interna, depuración directa | Escalado vertical limitado, acoplamiento fuerte |
| **Arquitectura de 3 capas** | Capa presentación (proxy/estáticos) + capa aplicación (API/SSR) + capa datos (SGBD/caché) | Separación de responsabilidades, escalado independiente por capa, DMZ clara | Mayor configuración de red y observabilidad |
| **SPA / Jamstack + API REST** | Frontend estático en CDN/Nginx + backend stateless + BD gestionada | Altísimo rendimiento en estáticos, despliegues desacoplados | Gestión de CORS, autenticación basada en tokens/cookies seguras |
| **Microservicios y contenedores** | Servicios autónomos empaquetados en contenedores OCI con *API Gateway* | Despliegue independiente, resiliencia por dominio, heterogeneidad tecnológica | Complejidad operativa (red, trazas, consistencia eventual) |

<iframe class="anatomy-embed" src="../../assets/ud01/arquitectura-web-capas.html" loading="lazy"></iframe>

!!! tip "Criterio profesional para 2.º DAW"
    La mayoría de aplicaciones web empresariales pequeñas y medianas empiezan con una **arquitectura de 3 capas modular** desplegada con **Docker Compose** (Nginx como proxy inverso + servidor de aplicaciones + PostgreSQL/MariaDB + Redis). Pasar a microservicios solo se justifica cuando existen múltiples equipos o requisitos de escalado radicalmente distintos por servicio.

---

## 2. Fundamentos y protocolos de un servidor web (`CE1b`)

Un **servidor web HTTP** escucha peticiones TCP/UDP de agentes de usuario (navegadores, clientes `curl`, aplicaciones móviles) y responde con recursos estáticos o delega la generación dinámica a un servidor de aplicaciones.

- **Modelo petición-respuesta HTTP/1.1, HTTP/2 y HTTP/3 (QUIC):**
  - **HTTP/1.1 (RFC 9112):** conexiones persistentes (`Keep-Alive`), mensajes textuales con línea de petición (`GET /index.html HTTP/1.1`), cabeceras (`Host`, `Accept`, `Authorization`) y cuerpo opcional.
  - **HTTP/2 (RFC 9113):** protocolo binario con multiplexación de *streams* sobre una única conexión TCP, compresión de cabeceras (**HPACK**) y prioridad.
  - **HTTP/3 (RFC 9114):** transporte sobre **QUIC/UDP**, elimina el *head-of-line blocking* a nivel TCP y acelera la reconexión con TLS 1.3 integrado.
- **Códigos de estado clave en despliegue:** `200 OK`, `201 Created`, `301/308` (redirección permanente HTTP→HTTPS), `304 Not Modified` (caché condicional), `401/403` (autenticación/autorización), `404 Not Found`, `502 Bad Gateway` (backend caído), `503 Service Unavailable`, `504 Gateway Timeout`.
- **Resolución y cabeceras críticas:** `Host` permite alojar múltiples dominios en una misma IP; `X-Forwarded-For`, `X-Forwarded-Proto` y `Forwarded` preservan la IP real y el esquema HTTPS cuando el tráfico atraviesa un proxy inverso.

---

## 3. Instalación y configuración básica de servidores web (`CE1c`)

En entornos Linux de producción destacan **Nginx** (arquitectura asíncrona orientada a eventos, ideal como proxy inverso y servidor de estáticos) y **Apache HTTP Server 2.4** (MPM `event`, enorme ecosistema de módulos y soporte `.htaccess`).

=== "Nginx en Ubuntu/Debian"
    ```bash
    sudo apt update && sudo apt install -y nginx
    sudo systemctl enable --now nginx
    nginx -t                     # Valida sintaxis antes de recargar
    sudo systemctl reload nginx  # Recarga sin cortar conexiones activas
    ```

=== "Apache 2.4 en Ubuntu/Debian"
    ```bash
    sudo apt update && sudo apt install -y apache2
    sudo systemctl enable --now apache2
    sudo apache2ctl configtest
    sudo systemctl reload apache2
    ```

=== "Nginx en contenedor Docker"
    ```bash
    docker run -d --name web-nginx \
      -p 8080:80 \
      -v "$PWD/public:/usr/share/nginx/html:ro" \
      nginx:1.27-alpine
    ```

### Estructura de directorios esencial

| Servidor | Configuración principal | Sitios / VirtualHosts | Raíz por defecto | Registros (*logs*) |
| :--- | :--- | :--- | :--- | :--- |
| **Nginx** | `/etc/nginx/nginx.conf` | `/etc/nginx/sites-available/` y `conf.d/` | `/var/www/html` o `/usr/share/nginx/html` | `/var/log/nginx/access.log` y `error.log` |
| **Apache 2.4** | `/etc/apache2/apache2.conf` | `/etc/apache2/sites-available/` (`a2ensite`) | `/var/www/html` | `/var/log/apache2/access.log` y `error.log` |

---

## 4. Servidores de aplicaciones: clasificación e instalación (`CE1d`, `CE1e`)

Mientras un servidor web sirve archivos estáticos y termina TLS, un **servidor de aplicaciones** ejecuta código dinámico, gestiona hilos/procesos, sesiones, *pools* de conexiones a bases de datos y ciclos de vida de componentes.

| Plataforma | Servidores / runtimes habituales | Protocolo de cooperación con el proxy | Caso de uso principal |
| :--- | :--- | :--- | :--- |
| **Jakarta EE / Java** | **Apache Tomcat 11**, Jetty, WildFly, Payara | HTTP/1.1 proxy inverso o AJP interno | Servlets, JSP, Spring Boot, WAR/JAR |
| **PHP** | **PHP-FPM 8.4**, FrankenPHP, RoadRunner | FastCGI (`fastcgi_pass` / `proxy_fcgi`) | Laravel, Symfony, WordPress |
| **JavaScript / TypeScript** | **Node.js 22 LTS** (+ PM2 / systemd), Deno, Bun | HTTP proxy inverso (`proxy_pass`) + WebSockets | Express, NestJS, Next.js SSR |
| **Python** | **Gunicorn / Uvicorn** (WSGI / ASGI) | HTTP proxy inverso sobre socket Unix o TCP | Django, FastAPI |

```bash
# Ejemplo: desplegar Apache Tomcat 11 sobre JDK 21 en Docker para pruebas
docker run -d --name app-tomcat \
  -p 8081:8080 \
  tomcat:11.0-jdk21-temurin-noble
```

---

## 5. Estructura, recursos y requerimientos de implantación (`CE1g`, `CE1h`)

Antes de desplegar una aplicación web debemos inventariar su estructura de artefactos y sus dependencias externas:

- **Estructura estándar (ejemplo WAR Jakarta EE y proyecto Node/PHP):**
  - Recursos públicos estáticos (`public/`, `assets/`, `index.html`, CSS/JS compilados).
  - Código de aplicación y dependencias declaradas (`pom.xml` / `WEB-INF/web.xml` / `WEB-INF/lib/*.jar`, `package.json` + `package-lock.json`, `composer.json` + `composer.lock`).
  - **Descriptor de despliegue:** `WEB-INF/web.xml` en aplicaciones Java (servlets, filtros, restricciones de seguridad, páginas de error), `.env.example` / `compose.yaml` / `Dockerfile` en despliegues modernos.
- **Requerimientos de implantación (`CE1h`):**
  1. **Versión exacta de runtime y librerías del sistema** (evitar *"en mi máquina funciona"*).
  2. **Variables de entorno y gestión de secretos** (principio *12-Factor App*: separar configuración de código y nunca subir `.env` con contraseñas a Git).
  3. **Persistencia y copias de seguridad** (volúmenes nombrados para BD y archivos subidos por usuarios).
  4. **Requisitos de red y seguridad** (puertos expuestos, aislamiento en red interna, límite de memoria/CPU, `healthcheck`).

### Orquestación reproducible con Docker Compose

<iframe class="anatomy-embed" src="../../assets/ud01/docker-compose-entornos.html" loading="lazy"></iframe>

Consulta el manual práctico [Docker Compose para despliegues reproducibles](../../recursos/manuales/docker-compose-despliegue.md) para ver plantillas listas con *multi-stage builds*, redes `frontend`/`backend` y *healthchecks*.

```yaml
services:
  proxy:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro
    depends_on:
      app:
        condition: service_healthy
    networks: [frontend]

  app:
    build: ./app
    env_file: .env
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://localhost:8080/health || exit 1"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks: [frontend, backend]

  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    networks: [backend]

networks:
  frontend:
  backend:
    internal: true

volumes:
  pgdata:
```

---

## 6. Pruebas de funcionamiento y documentación (`CE1f`, `CE1i`)

Todo despliegue debe verificarse de forma objetiva antes de darlo por cerrado y quedar registrado en un **documento de implantación (*runbook*)**:

```bash
# 1. Estado de contenedores y healthchecks
docker compose ps

# 2. Verificación HTTP con cabeceras y tiempos de respuesta
curl -i -sS -w "\nTotal: %{time_total}s | HTTP: %{http_code}\n" http://localhost:8080/health

# 3. Inspección de puertos en escucha y registros
ss -tlnp
docker compose logs --tail=50 proxy app
```

Un **runbook profesional** (`docs/DESPLIEGUE.md`) debe incluir: diagrama de arquitectura y puertos, versiones fijadas de imágenes/runtimes, tabla de variables de entorno (sin secretos reales), procedimiento de arranque/parada/actualización, comprobaciones *smoke test* y procedimiento de reversión (*rollback*).

---

## Actividades y recursos de la unidad

- **Boletín práctico de la unidad:** [Boletín UD1](../../ejercicios/ud01.md)
  - [Ejercicio 1 · Comparativa de arquitecturas web y protocolo HTTP](../../ejercicios/ud01.md#ej1-arquitecturas-web) (`CE1a`, `CE1b`)
  - [Ejercicio 2 · Instalación y verificación básica de Nginx y Apache](../../ejercicios/ud01.md#ej2-nginx-docker-basico) (`CE1c`, `CE1f`)
  - [Ejercicio 3 · Despliegue básico de servidores de aplicaciones (Tomcat / Node.js)](../../ejercicios/ud01.md#ej3-tomcat-node-apps) (`CE1d`, `CE1e`, `CE1f`)
  - [Ejercicio 4 · Análisis de estructura, descriptor de despliegue y requerimientos](../../ejercicios/ud01.md#ej4-estructura-descriptor-app) (`CE1g`, `CE1h`)
  - [Ejercicio 5 · Stack 3 capas en Docker Compose y runbook de implantación](../../ejercicios/ud01.md#ej5-compose-documentacion) (`CE1c`, `CE1e`, `CE1h`, `CE1i`)
- **Manual complementario:** [Docker Compose para despliegues reproducibles](../../recursos/manuales/docker-compose-despliegue.md)
- **Vídeo recomendado:** [UD1 · Arquitecturas web y contenedores](../../recursos/videos.md#ud1-arquitecturas-web-y-contenedores)
