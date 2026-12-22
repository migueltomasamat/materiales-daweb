---
hide:
  - navigation
---

# UD4 · Servicios de transferencia de archivos

## Objetivos y criterios de evaluación

Esta unidad desarrolla el **[RA4](../../guia/resultados-aprendizaje/ra4.md)** (*Administra servidores de transferencia de archivos, evaluando y aplicando criterios de configuración que garanticen la disponibilidad del servicio*, **15 %** de la calificación) cubriendo `CE4a`–`CE4i`. Aprenderás a instalar y endurecer **vsftpd (FTPS)** y **OpenSSH SFTP con jaula `chroot`**, comprender los modos activo y pasivo de FTP, configurar **WebDAV** integrado en el servidor web, realizar pruebas con clientes CLI/GUI/navegador e integrar la transferencia segura en el despliegue de aplicaciones web.

---

## 1. Protocolos de transferencia de archivos: FTP, FTPS, SFTP y WebDAV (`CE4a`, `CE4f`)

Aunque en despliegues modernos predominan **Git + CI/CD** y registros de contenedores, los servicios de transferencia de archivos siguen siendo esenciales en *hosting* compartido, publicación de medios estáticos, intercambio de ficheros B2B y repositorios públicos.

| Protocolo | Puerto(s) | Cifrado | Atraviesa NAT/Firewall | Uso recomendado |
| :--- | :--- | :--- | :--- | :--- |
| **FTP clásico** | `21/TCP` + datos (`20` o rango pasivo) | Ninguno (texto plano) | Complejo | **Descartado en producción**; solo estudio o descarga anónima pública sin credenciales |
| **FTPS (FTP sobre TLS)** | `21/TCP` (explícito) + rango pasivo cifrado | TLS 1.2 / 1.3 | Requiere abrir rango pasivo | Entornos con clientes FTP heredados que exigen cifrado |
| **SFTP (SSH File Transfer)** | `22/TCP` único | SSHv2 (claves Ed25519 / TLS-equivalente) | Excelente (1 solo puerto) | **Estándar preferido** para transferencia segura y despliegues |
| **WebDAV sobre HTTPS** | `443/TCP` | TLS 1.3 | Excelente (HTTP estándar) | Edición y gestión de archivos integrada en el servidor web |

<iframe class="anatomy-embed" src="../../assets/ud04/ftps-vs-sftp-webdav.html" loading="lazy"></iframe>

---

## 2. Instalación de vsftpd, usuarios, cuotas y acceso anónimo (`CE4a`, `CE4b`, `CE4c`)

**vsftpd** (*Very Secure FTP Daemon*) es el servidor FTP/FTPS de referencia en Linux por su ligereza y diseño orientado a privilegios mínimos.

```bash
sudo apt update && sudo apt install -y vsftpd
# Crear grupo y usuario exclusivo sin shell interactiva
sudo groupadd -f webdeploy
sudo useradd -m -g webdeploy -s /usr/sbin/nologin deploy01
sudo passwd deploy01
```

### Parámetros fundamentales de `/etc/vsftpd.conf`

```ini
listen=YES
listen_ipv6=NO

# Acceso anónimo: solo lectura para repositorio público controlado (desactivar si no se necesita)
anonymous_enable=YES
anon_root=/srv/ftp/public
no_anon_password=YES
anon_max_rate=512000

# Usuarios locales enjaulados (chroot)
local_enable=YES
write_enable=YES
local_umask=022
chroot_local_user=YES
allow_writeable_chroot=NO
user_sub_token=$USER
local_root=/srv/ftp/$USER

# Seguridad TLS (FTPS explícito obligatorio para usuarios autenticados)
ssl_enable=YES
allow_anon_ssl=NO
force_local_data_ssl=YES
force_local_logins_ssl=YES
ssl_tlsv1_2=YES
ssl_sslv2=NO
ssl_sslv3=NO
rsa_cert_file=/etc/ssl/certs/ftps.crt
rsa_private_key_file=/etc/ssl/private/ftps.key

# Modo pasivo controlado para cortafuegos
pasv_enable=YES
pasv_min_port=40000
pasv_max_port=40100
```

!!! info "Permisos seguros de `chroot` y cuotas de disco"
    Para evitar la vulnerabilidad de `chroot` escribible, la raíz `/srv/ftp/deploy01` debe pertenecer a `root:root` con permisos `755` (solo lectura) y contener un subdirectorio escribible `www/` propiedad de `deploy01:webdeploy` (`750`). Para limitar espacio en disco por usuario/grupo se emplean cuotas de sistema de archivos (`quota` / `edquota`) o límites de volumen.

---

## 3. Modo activo frente a modo pasivo (`CE4d`)

FTP utiliza **dos conexiones TCP separadas**: un canal de control (`21/TCP`) y un canal de datos que cambia según el modo:

- **Modo activo (`PORT`):** el cliente abre un puerto efímero y el **servidor inicia la conexión de datos** desde su puerto `20/TCP` hacia el cliente. Suele fallar cuando el cliente está detrás de NAT o un cortafuegos estricto.
- **Modo pasivo (`PASV`):** el servidor responde con una IP y un puerto del rango configurado (`40000–40100`) y es el **cliente quien inicia ambas conexiones** (control y datos). Es el modo obligatorio en redes modernas tras NAT.

---

## 4. SFTP enjaulado con OpenSSH (`CE4f`)

**SFTP** no comparte código con FTP: funciona como subsistema de **OpenSSH** sobre el puerto `22/TCP`, soportando autenticación mediante claves públicas **Ed25519** y aislamiento total con `ChrootDirectory`:

```sshconfig
# /etc/ssh/sshd_config.d/90-sftp-deploy.conf
Match Group webdeploy
    ChrootDirectory /srv/sftp/%u
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no
    PasswordAuthentication no
```

```bash
sudo mkdir -p /srv/sftp/deploy01/public_html
sudo chown root:root /srv/sftp/deploy01 && sudo chmod 755 /srv/sftp/deploy01
sudo chown deploy01:webdeploy /srv/sftp/deploy01/public_html
sudo sshd -t && sudo systemctl reload ssh
```

---

## 5. WebDAV integrado en servidores web y acceso desde navegador (`CE4g`, `CE4h`)

**WebDAV** (*Web Distributed Authoring and Versioning*, RFC 4918) extiende HTTP con métodos `PROPFIND`, `MKCOL`, `PUT`, `DELETE`, `MOVE` y `LOCK`, permitiendo montar o administrar carpetas remotas directamente sobre **HTTPS (`443`)**.

```apache
# Apache 2.4: habilitar módulos dav, dav_fs y auth_digest/auth_basic
Alias /webdav /var/www/webdav
<Directory /var/www/webdav>
    DAV On
    Options +Indexes
    AuthType Basic
    AuthName "Repositorio WebDAV DAW"
    AuthUserFile /etc/apache2/.htpasswd_webdav
    Require valid-user
</Directory>
```

!!! note "El navegador como cliente de transferencia (`CE4h`)"
    Los navegadores modernos (Chrome, Firefox, Edge) eliminaron el soporte integrado para URLs `ftp://` por motivos de seguridad. Hoy el acceso desde navegador al servicio de transferencia se realiza mediante **HTTPS + WebDAV** (listado y descarga directa), clientes web dedicados (*FileBrowser*, *Nextcloud*) o mediante `curl`/`cadaver`/explorador de archivos del SO para subidas `PUT`/`MKCOL`.

---

## 6. Pruebas con clientes CLI/GUI y despliegue de aplicaciones (`CE4e`, `CE4i`)

<iframe class="anatomy-embed" src="../../assets/ud04/despliegue-artefactos-web.html" loading="lazy"></iframe>

=== "Clientes en línea de comandos (`lftp`, `sftp`, `rsync`, `curl`)"
    ```bash
    # FTPS explícito en modo pasivo con lftp
    lftp -e "set ftp:ssl-force true; set ftp:passive-mode true; ls; bye" -u deploy01 ftps.daw.local

    # SFTP con clave Ed25519
    sftp -i ~/.ssh/id_ed25519 deploy01@sftp.daw.local <<< "ls public_html"

    # Despliegue incremental atómico sobre SSH/SFTP con rsync
    rsync -avz --delete --exclude='.git' ./dist/ deploy01@sftp.daw.local:/public_html/

    # Subida y listado contra WebDAV HTTPS con curl
    curl -u admin -T index.html https://webdav.daw.local/webdav/index.html
    curl -u admin -X PROPFIND -H "Depth: 1" https://webdav.daw.local/webdav/
    ```

=== "Clientes gráficos (GUI)"
    - **FileZilla** (multiplataforma): soporta FTPS explícito (forzando TLS y modo pasivo en el Gestor de Sitios) y SFTP con fichero de clave privada.
    - **WinSCP** (Windows) y **Cyberduck** (macOS/Windows): permiten gestionar FTPS, SFTP y WebDAV HTTPS con sincronización de directorios.

La **documentación de administración** (`CE4i`) debe detallar los puertos abiertos en cortafuegos (`21`, `40000-40100`, `22`, `443`), la matriz de permisos de `chroot`, la política de claves/certificados, las cuotas aplicadas y los registros (`/var/log/vsftpd.log`, `journalctl -u ssh`).

---

## Actividades y recursos de la unidad

- **Boletín práctico de la unidad:** [Boletín UD4](../../ejercicios/ud04.md)
  - [Ejercicio 1 · Instalación de vsftpd, usuarios enjaulados y permisos/cuotas](../../ejercicios/ud04.md#ej1-vsftpd-usuarios-cuotas) (`CE4a`, `CE4b`)
  - [Ejercicio 2 · Acceso anónimo controlado y pruebas de modo activo vs. pasivo](../../ejercicios/ud04.md#ej2-anonimo-activo-pasivo) (`CE4c`, `CE4d`)
  - [Ejercicio 3 · Endurecimiento FTPS/TLS y servidor SFTP chroot con pruebas CLI y GUI](../../ejercicios/ud04.md#ej3-ftps-sftp-chroot) (`CE4e`, `CE4f`)
  - [Ejercicio 4 · Servicio WebDAV HTTPS, acceso desde navegador y despliegue web](../../ejercicios/ud04.md#ej4-webdav-navegador-despliegue) (`CE4g`, `CE4h`)
  - [Ejercicio 5 · Runbook de administración y seguridad de transferencia de archivos](../../ejercicios/ud04.md#ej5-runbook-transferencia) (`CE4f`, `CE4i`)
- **Manual complementario:** [HTTPS, TLS 1.3 y gestión de certificados](../../recursos/manuales/https-tls-certificados.md)
- **Vídeo recomendado:** [UD4 · Servicios de transferencia de archivos](../../recursos/videos.md#ud4-servicios-de-transferencia-de-archivos)
