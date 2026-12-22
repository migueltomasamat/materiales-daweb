---
hide:
  - navigation
---

# UD5 · Servicios de red: DNS y directorio LDAP

## Objetivos y criterios de evaluación

Esta unidad cubre el **[RA5](../../guia/resultados-aprendizaje/ra5.md)** (*Verifica la ejecución de aplicaciones Web comprobando los parámetros de configuración de servicios de red*, **15 %** de la calificación) y sus criterios `CE5a`–`CE5g`. Aprenderás cómo la resolución jerárquica **DNS (BIND9)** dirige el tráfico hacia tus servidores web y cómo un servicio de directorio **OpenLDAP** proporciona autenticación y autorización centralizada para aplicaciones y servidores web.

---

## 1. Sistema de nombres jerárquico DNS (`CE5a`)

El **Sistema de Nombres de Dominio (DNS)** es una base de datos distribuida y jerárquica que traduce nombres legibles (`app.daw.iespacomolla.es`) en direcciones IP y metadatos de servicio.

- **Estructura de árbol invertido:** raíz (`.`) → dominios de nivel superior **TLD** (`.es`, `.org`, `.com`) → dominios registrados (`iespacomolla.es`) → subdominios y *hosts* (`app.daw.iespacomolla.es.`). Un nombre terminado en punto es un **FQDN** (*Fully Qualified Domain Name*).
- **Tipos de servidores:** resolutor recursivo (cliente/ISP), servidores raíz, servidores TLD y servidores autoritativos (primario y secundario de zona).
- **Proceso de resolución:** consulta caché local → `/etc/hosts` → resolutor recursivo → iteración desde raíz → TLD → servidor autoritativo → respuesta con **TTL** (*Time To Live*).

<iframe class="anatomy-embed" src="../../assets/ud05/dns-despliegue-web.html" loading="lazy"></iframe>

---

## 2. Registros DNS y configuración de BIND9 para despliegues web (`CE5b`)

Al desplegar una aplicación web debemos verificar y configurar los registros DNS adecuados:

| Registro | Uso en despliegue web | Ejemplo |
| :--- | :--- | :--- |
| **`SOA`** | Autoridad de zona, número de serie (`YYYYMMDDnn`) y tiempos de refresco | `@ IN SOA ns1.daw.local. admin.daw.local. (...)` |
| **`NS`** | Servidores de nombres autoritativos de la zona | `@ IN NS ns1.daw.local.` |
| **`A` / `AAAA`** | Asocia un nombre a una dirección IPv4 / IPv6 | `app IN A 10.20.0.10` |
| **`CNAME`** | Alias hacia otro nombre canónico (útil para `www`, CDNs o balanceadores) | `www IN CNAME app.daw.local.` |
| **`TXT`** | Verificación de dominio (ACME DNS-01), políticas SPF/DKIM/DMARC | `_acme-challenge IN TXT "token..."` |
| **`CAA`** | Restringe qué autoridades de certificación pueden emitir certificados TLS | `@ IN CAA 0 issue "letsencrypt.org"` |
| **`PTR`** | Resolución inversa (IP → nombre) | `10 IN PTR app.daw.local.` |

```dns
; /etc/bind/zones/db.daw.local
$TTL 3600
@   IN  SOA ns1.daw.local. admin.daw.local. (
            2026040101 ; Serial
            3600       ; Refresh
            900        ; Retry
            604800     ; Expire
            300 )      ; Negative Cache TTL

@       IN  NS      ns1.daw.local.
ns1     IN  A       10.20.0.2
app     IN  A       10.20.0.10
api     IN  A       10.20.0.10
www     IN  CNAME   app.daw.local.
ldap    IN  A       10.20.0.20
@       IN  CAA     0 issue "letsencrypt.org"
```

```bash
# Validar sintaxis de BIND9 y zona antes de recargar
named-checkconf
named-checkzone daw.local /etc/bind/zones/db.daw.local
dig @10.20.0.2 app.daw.local A +short
dig @10.20.0.2 www.daw.local CNAME +noall +answer
```

---

## 3. Servicio de directorio LDAP: estructura lógica y configuración (`CE5c`, `CE5d`)

Un **servicio de directorio** (implementado mediante el protocolo **LDAPv3**, RFC 4511, con software como **OpenLDAP** o Active Directory) es una base de datos jerárquica optimizada para **lecturas masivas y autenticación centralizada**.

### Conceptos estructurales del DIT (*Directory Information Tree*)

- **DN (*Distinguished Name*):** ruta única de una entrada desde la hoja hasta la raíz, ej. `uid=ana,ou=usuarios,dc=daw,dc=local`.
- **RDN (*Relative Distinguished Name*):** identificador relativo en su nivel (`uid=ana`).
- **`objectClass` y esquema (*schema*):** definen los atributos obligatorios (`MUST`) y opcionales (`MAY`) de cada entrada (`inetOrgPerson`, `posixAccount`, `groupOfNames`).
- **LDIF (*LDAP Data Interchange Format*):** formato textual estándar para importar, exportar y modificar entradas y la propia configuración dinámica `cn=config` (`olcDatabase`).

```ldif
# Estructura base y usuario en formato LDIF (estructura-daw.ldif)
dn: ou=usuarios,dc=daw,dc=local
objectClass: organizationalUnit
ou: usuarios

dn: ou=grupos,dc=daw,dc=local
objectClass: organizationalUnit
ou: grupos

dn: uid=ana,ou=usuarios,dc=daw,dc=local
objectClass: inetOrgPerson
cn: Ana Morales
sn: Morales
uid: ana
mail: ana@daw.local
userPassword: {SSHA}ejemploHashGeneradoConSlappasswd

dn: cn=desarrolladores,ou=grupos,dc=daw,dc=local
objectClass: groupOfNames
cn: desarrolladores
member: uid=ana,ou=usuarios,dc=daw,dc=local
```

```bash
# Generar hash seguro, importar LDIF y consultar por LDAPS/StartTLS
slappasswd -h {SSHA}
ldapadd -x -H ldap://10.20.0.20 -D "cn=admin,dc=daw,dc=local" -W -f estructura-daw.ldif
ldapsearch -x -ZZ -H ldap://ldap.daw.local -b "ou=usuarios,dc=daw,dc=local" "(uid=ana)" cn mail
```

---

## 4. Autenticación centralizada de aplicaciones web con LDAP (`CE5e`, `CE5f`)

Conectar servidores web y aplicaciones a **OpenLDAP** evita duplicar contraseñas en cada aplicación, facilita la baja instantánea de cuentas y permite mapear grupos LDAP a roles de negocio.

<iframe class="anatomy-embed" src="../../assets/ud05/ldap-autenticacion-web.html" loading="lazy"></iframe>

### Parámetros críticos de integración

| Parámetro | Ejemplo | Función |
| :--- | :--- | :--- |
| **URI del servidor** | `ldaps://ldap.daw.local:636` (o `ldap://` + `StartTLS`) | Garantiza credenciales cifradas en tránsito |
| **Bind DN de servicio** | `cn=readonly,dc=daw,dc=local` | Cuenta con privilegios mínimos de solo lectura para buscar el DN del usuario |
| **Base DN de usuarios** | `ou=usuarios,dc=daw,dc=local` | Rama desde la que se busca al usuario (`subtree`) |
| **Filtro de búsqueda** | `(&(objectClass=inetOrgPerson)(uid=%s))` | Evita inyección LDAP y filtra por atributo de acceso |
| **Filtro / Base de grupos** | `(&(objectClass=groupOfNames)(member=%s))` | Asigna roles (`admin`, `desarrolladores`) según pertenencia a grupo |

=== "Apache 2.4 (`mod_authnz_ldap`)"
    ```apache
    <Location /intranet>
        AuthType Basic
        AuthName "Intranet corporativa (LDAP)"
        AuthBasicProvider ldap
        AuthLDAPURL "ldaps://ldap.daw.local:636/ou=usuarios,dc=daw,dc=local?uid?sub?(objectClass=inetOrgPerson)"
        AuthLDAPBindDN "cn=readonly,dc=daw,dc=local"
        AuthLDAPBindPassword "${LDAP_BIND_PASS}"
        Require ldap-group cn=desarrolladores,ou=grupos,dc=daw,dc=local
    </Location>
    ```

=== "Apache Tomcat (`JNDIRealm` en `context.xml`)"
    ```xml
    <Realm className="org.apache.catalina.realm.JNDIRealm"
           connectionURL="ldaps://ldap.daw.local:636"
           connectionName="cn=readonly,dc=daw,dc=local"
           connectionPassword="${LDAP_BIND_PASS}"
           userBase="ou=usuarios,dc=daw,dc=local"
           userSearch="(uid={0})"
           roleBase="ou=grupos,dc=daw,dc=local"
           roleName="cn"
           roleSearch="(member={0})" />
    ```

---

## 5. Verificación y documentación de servicios de red (`CE5g`)

Antes de certificar un despliegue dependiente de DNS y LDAP, documenta en `docs/SERVICIOS-RED.md`:

- Tabla completa de zonas DNS, TTL, registros `A`/`AAAA`/`CNAME`/`TXT`/`CAA` y comandos de verificación (`dig`, `named-checkzone`).
- Diagrama del árbol DIT de OpenLDAP, esquemas usados, políticas de ACL (`olcAccess`), certificado TLS/LDAPS y parámetros exactos de enlace (*Bind DN*, *Base DN* y filtros) configurados en la aplicación web.

---

## Actividades y recursos de la unidad

- **Boletín práctico de la unidad:** [Boletín UD5](../../ejercicios/ud05.md)
  - [Ejercicio 1 · Jerarquía DNS y traza de resolución con dig](../../ejercicios/ud05.md#ej1-jerarquia-resolucion-dns) (`CE5a`)
  - [Ejercicio 2 · Configuración de zona BIND9 con registros web y validación](../../ejercicios/ud05.md#ej2-bind9-zonas-registros-web) (`CE5b`)
  - [Ejercicio 3 · Diseño del DIT, importación LDIF y consultas en OpenLDAP](../../ejercicios/ud05.md#ej3-dit-esquema-openldap) (`CE5c`, `CE5d`)
  - [Ejercicio 4 · Autenticación centralizada de una aplicación web contra OpenLDAP](../../ejercicios/ud05.md#ej4-autenticacion-ldap-web) (`CE5e`, `CE5f`)
  - [Ejercicio 5 · Diagnóstico integral de red y documentación técnica de adaptaciones](../../ejercicios/ud05.md#ej5-verificacion-documentacion-red) (`CE5b`, `CE5f`, `CE5g`)
- **Manual complementario:** [Docker Compose para despliegues reproducibles](../../recursos/manuales/docker-compose-despliegue.md)
- **Vídeo recomendado:** [UD5 · Servicios de red: DNS y directorio LDAP](../../recursos/videos.md#ud5-servicios-de-red-dns-y-directorio-ldap)
