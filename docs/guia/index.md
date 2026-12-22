---
hide:
  - navigation
---

# Guía didáctica

## Presentación

El Módulo Profesional de **Despliegue de Aplicaciones Web (`0614`)** capacita al alumnado de **2.º DAW** para llevar una aplicación web desde el entorno de desarrollo local hasta un entorno de producción seguro, documentado, reproducible y automatizado. Combina la administración avanzada de **Nginx y Apache 2.4 (HTTPS/TLS 1.3)**, **servidores de aplicaciones (Apache Tomcat 11, Node.js/PM2 y PHP-FPM)**, **contenedores Docker Compose**, servicios de transferencia (**FTPS / SFTP / WebDAV**) y red (**DNS BIND9 y OpenLDAP**), junto con **documentación automática (OpenAPI/Swagger, Javadoc/JSDoc/PHPDoc)** y flujos **CI/CD con Git y GitHub Actions**.

## Características del módulo profesional

| Característica | Detalle |
| :--- | :--- |
| **Código oficial** | `0614` — Despliegue de aplicaciones web |
| **Normativa de referencia** | Real Decreto 686/2010 (estatal) · Real Decreto 500/2024 · Orden 60/2012 (Comunitat Valenciana) |
| **Duración curricular** | 80 horas en el currículo de la Comunitat Valenciana (5 créditos ECTS) |
| **Distribución semanal** | 4 sesiones de 55 minutos en 2.º curso |
| **Unidad de competencia asociada** | *UC0493_3 — Implementar, verificar y documentar aplicaciones web en entornos Internet, intranet y extranet* |

## Metodología y entregas

La metodología sigue el principio **Infraestructura como Código (IaC)** y despliegues reproducibles sobre **Linux y Docker Compose**, versionando configuraciones, *Dockerfiles*, *workflows* de GitHub Actions y documentación técnica en **Git/GitHub** sin incluir jamás secretos ni claves privadas.

!!! info "Gestión de entregas, plazos y avisos de grupo"
    Las entregas evaluables, plazos concretos, pruebas y avisos específicos de cada grupo se gestionan a través de **Aules**.

## Contenidos del módulo profesional

| Unidad | Título | RA asociado | Peso del RA | Boletín |
| :---: | :--- | :---: | :---: | :---: |
| **UD1** | [Arquitecturas web y contenedores](../temario/ud01/index.md) | [RA1](resultados-aprendizaje/ra1.md) | 15 % | [Boletín UD1](../ejercicios/ud01.md) |
| **UD2** | [Administración avanzada de servidores web](../temario/ud02/index.md) | [RA2](resultados-aprendizaje/ra2.md) | 20 % | [Boletín UD2](../ejercicios/ud02.md) |
| **UD3** | [Servidores de aplicaciones y despliegue](../temario/ud03/index.md) | [RA3](resultados-aprendizaje/ra3.md) | 20 % | [Boletín UD3](../ejercicios/ud03.md) |
| **UD4** | [Servicios de transferencia de archivos](../temario/ud04/index.md) | [RA4](resultados-aprendizaje/ra4.md) | 15 % | [Boletín UD4](../ejercicios/ud04.md) |
| **UD5** | [Servicios de red: DNS y directorio LDAP](../temario/ud05/index.md) | [RA5](resultados-aprendizaje/ra5.md) | 15 % | [Boletín UD5](../ejercicios/ud05.md) |
| **UD6** | [Documentación técnica, Git y CI/CD](../temario/ud06/index.md) | [RA6](resultados-aprendizaje/ra6.md) | 15 % | [Boletín UD6](../ejercicios/ud06.md) |

## Contenidos mínimos

| Unidad / RA | Contenidos mínimos exigibles |
| :---: | :--- |
| **UD1 · [RA1](resultados-aprendizaje/ra1.md)** *(15 %)* | Diferenciar arquitecturas web, instalar servidores web y de aplicaciones (nativos y en Docker Compose), analizar la estructura/descriptores de una app web y documentar el despliegue. |
| **UD2 · [RA2](resultados-aprendizaje/ra2.md)** *(20 %)* | Configurar módulos, *VirtualHosts*, control de acceso, certificados TLS 1.3 y pruebas de rendimiento en **Nginx** y **Apache 2.4**. |
| **UD3 · [RA3](resultados-aprendizaje/ra3.md)** *(20 %)* | Desplegar aplicaciones en **Tomcat 11** / **Node.js** / **PHP-FPM** cooperando tras proxy inverso seguro, con autenticación, sesiones y logs verificados. |
| **UD4 · [RA4](resultados-aprendizaje/ra4.md)** *(15 %)* | Implantar y probar **vsftpd (FTPS activo/pasivo)**, **OpenSSH SFTP chroot** y **WebDAV** integrando la transferencia en despliegues web. |
| **UD5 · [RA5](resultados-aprendizaje/ra5.md)** *(15 %)* | Configurar zonas DNS (**BIND9**) y servicio de directorio (**OpenLDAP**) para resolución y autenticación centralizada de aplicaciones web. |
| **UD6 · [RA6](resultados-aprendizaje/ra6.md)** *(15 %)* | Generar documentación automática (**OpenAPI**, **Javadoc/JSDoc/PHPDoc**) y operar control de versiones **Git/GitHub + CI/CD** seguro y documentado. |

## Bibliografía recomendada

| Portada | Título | Autor/es | Editorial | Año | ISBN |
| :---: | :--- | :--- | :--- | :---: | :--- |
| [![Portada Despliegue de aplicaciones web](../assets/bibliografia/munoz-2020.svg){ .book-cover-thumb }](../recursos/bibliografia/munoz-2020.md) | [**Despliegue de aplicaciones web**](../recursos/bibliografia/munoz-2020.md) | Javier Muñoz Carmona | Editorial Síntesis | 2020 | `978-84-1357-070-9` |
| [![Portada Despliegue de aplicaciones Web](../assets/bibliografia/garcia-2016.svg){ .book-cover-thumb }](../recursos/bibliografia/garcia-2016.md) | [**Despliegue de aplicaciones Web**](../recursos/bibliografia/garcia-2016.md) | Álvaro García Javier Sanz | Garceta Grupo Editorial | 2016 | `978-84-1622-861-4` |
| [![Portada The Docker Book & Compose Moderno](../assets/bibliografia/turnbull-2024.svg){ .book-cover-thumb }](../recursos/bibliografia/turnbull-2024.md) | [**The Docker Book & Compose Moderno**](../recursos/bibliografia/turnbull-2024.md) | James Turnbull | Referencia Técnica | 2024 | `978-0-9888202-0-3` |

## Evaluación

### Resultados de aprendizaje

| RA | Resultado de aprendizaje | Unidad | Peso en el módulo |
| :---: | :--- | :---: | :---: |
| [**RA1**](resultados-aprendizaje/ra1.md) | [Implanta arquitecturas Web analizando y aplicando criterios de funcionalidad.](resultados-aprendizaje/ra1.md) | [UD1](../temario/ud01/index.md) | **15 %** |
| [**RA2**](resultados-aprendizaje/ra2.md) | [Gestiona servidores Web, evaluando y aplicando criterios de configuración para el acceso seguro a los servicios.](resultados-aprendizaje/ra2.md) | [UD2](../temario/ud02/index.md) | **20 %** |
| [**RA3**](resultados-aprendizaje/ra3.md) | [Implanta aplicaciones Web en servidores de aplicaciones, evaluando y aplicando criterios de configuración para su funcionamiento seguro.](resultados-aprendizaje/ra3.md) | [UD3](../temario/ud03/index.md) | **20 %** |
| [**RA4**](resultados-aprendizaje/ra4.md) | [Administra servidores de transferencia de archivos, evaluando y aplicando criterios de configuración que garanticen la disponibilidad del servicio.](resultados-aprendizaje/ra4.md) | [UD4](../temario/ud04/index.md) | **15 %** |
| [**RA5**](resultados-aprendizaje/ra5.md) | [Verifica la ejecución de aplicaciones Web comprobando los parámetros de configuración de servicios de red.](resultados-aprendizaje/ra5.md) | [UD5](../temario/ud05/index.md) | **15 %** |
| [**RA6**](resultados-aprendizaje/ra6.md) | [Elabora la documentación de la aplicación Web evaluando y seleccionando herramientas de generación de documentación y control de versiones.](resultados-aprendizaje/ra6.md) | [UD6](../temario/ud06/index.md) | **15 %** |
| **Total** | **6 resultados de aprendizaje** | **6 UDs** | **100 %** |

### Criterios de evaluación

Utiliza el filtro por **RA** o el buscador para consultar los **50 criterios de evaluación** oficiales (`RD 686/2010`).

<div class="ce-filter-widget" data-ce-filter-widget>
  <div class="ce-filter-controls">
    <div class="ce-filter-pills" role="group" aria-label="Filtrar criterios por Resultado de Aprendizaje">
      <button type="button" class="ce-pill is-active" data-ra="ALL" aria-pressed="true">Todos (50)</button>
      <button type="button" class="ce-pill" data-ra="RA1" aria-pressed="false">RA1 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA2" aria-pressed="false">RA2 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA3" aria-pressed="false">RA3 (20 %)</button>
      <button type="button" class="ce-pill" data-ra="RA4" aria-pressed="false">RA4 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA5" aria-pressed="false">RA5 (15 %)</button>
      <button type="button" class="ce-pill" data-ra="RA6" aria-pressed="false">RA6 (15 %)</button>
    </div>
    <div class="ce-filter-row">
      <input type="search" class="ce-search-input" placeholder="Buscar por código (ej. CE2e) o palabra clave..." aria-label="Buscar criterio de evaluación" />
      <div class="ce-summary" aria-live="polite">
        <span class="ce-badge">Criterios: <strong data-ce-count>50</strong></span>
        <span class="ce-badge">Peso en RA: <strong data-ce-ra-sum>—</strong></span>
        <span class="ce-badge">Peso global: <strong data-ce-global-sum>100,00 %</strong></span>
      </div>
    </div>
  </div>
  <div class="ce-ra-banner" hidden></div>
  <div class="ce-table-wrap">
    <table class="ce-table">
      <thead>
        <tr>
          <th>RA</th>
          <th>Código</th>
          <th>Criterio de evaluación</th>
          <th class="num">Peso en RA</th>
          <th class="num">Peso global</th>
        </tr>
      </thead>
      <tbody>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1a</td><td>Se han analizado aspectos generales de arquitecturas Web, sus características, ventajas e inconvenientes.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1b</td><td>Se han descrito los fundamentos y protocolos en los que se basa el funcionamiento de un servidor Web.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1c</td><td>Se ha realizado la instalación y configuración básica de servidores Web.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1d</td><td>Se han clasificado y descrito los principales servidores de aplicaciones.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1e</td><td>Se ha realizado la instalación y configuración básica de servidores de aplicaciones.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1f</td><td>Se han realizado pruebas de funcionamiento de los servidores web y de aplicaciones.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1g</td><td>Se ha analizado la estructura y recursos que componen una aplicación Web.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1h</td><td>Se han descrito los requerimientos del proceso de implantación de una aplicación Web.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA1" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra1/">RA1</a></td><td class="ce-code">CE1i</td><td>Se han documentado los procesos de instalación y configuración realizados sobre los servidores Web y sobre las aplicaciones.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2a</td><td>Se han reconocido los parámetros de administración más importantes del servidor Web.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2b</td><td>Se ha ampliado la funcionalidad del servidor mediante la activación y configuración de módulos.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2c</td><td>Se han creado y configurado sitios virtuales.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2d</td><td>Se han configurado los mecanismos de autenticación y control de acceso del servidor.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2e</td><td>Se han obtenido e instalado certificados digitales.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2f</td><td>Se han establecido mecanismos para asegurar las comunicaciones entre el cliente y el servidor.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2g</td><td>Se han realizado pruebas de funcionamiento y rendimiento del servidor Web.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2h</td><td>Se ha elaborado documentación relativa a la configuración, administración segura y recomendaciones de uso del servidor.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA2" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra2/">RA2</a></td><td class="ce-code">CE2i</td><td>Se han realizado los ajustes necesarios para la implantación de aplicaciones en el servidor Web.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3a</td><td>Se han descrito los componentes y el funcionamiento de los servicios proporcionados por el servidor de aplicaciones.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3b</td><td>Se han identificado los principales archivos de configuración y de bibliotecas compartidas.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3c</td><td>Se ha configurado el servidor de aplicaciones para cooperar con el servidor Web.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3d</td><td>Se han configurado y activado los mecanismos de seguridad del servidor de aplicaciones.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="12.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3e</td><td>Se han configurado y utilizado los componentes web del servidor de aplicaciones.</td><td class="num">12 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="14.00" data-peso-global="2.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3f</td><td>Se han realizado los ajustes necesarios para el despliegue de aplicaciones sobre el servidor.</td><td class="num">14 %</td><td class="num">2,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="10.00" data-peso-global="2.00"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3g</td><td>Se han realizado pruebas de funcionamiento y rendimiento de la aplicación Web desplegada.</td><td class="num">10 %</td><td class="num">2,00 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="9.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3h</td><td>Se ha elaborado documentación relativa a la administración y recomendaciones de uso del servidor de aplicaciones.</td><td class="num">9 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA3" data-peso-ra="9.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra3/">RA3</a></td><td class="ce-code">CE3i</td><td>Se ha elaborado documentación relativa al despliegue de aplicaciones sobre el servidor de aplicaciones.</td><td class="num">9 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4a</td><td>Se han instalado y configurado servidores de transferencia de archivos.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4b</td><td>Se han creado usuarios y grupos para el acceso remoto al servidor.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4c</td><td>Se ha configurado el acceso anónimo.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4d</td><td>Se ha comprobado el acceso al servidor, tanto en modo activo como en modo pasivo.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4e</td><td>Se han realizado pruebas con clientes en línea de comandos y clientes en modo gráfico.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4f</td><td>Se ha utilizado el protocolo seguro de transferencia de archivos.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4g</td><td>Se han configurado y utilizado servicios de transferencia de archivos integrados en servidores web.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="8.00" data-peso-global="1.20"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4h</td><td>Se ha utilizado el navegador como cliente del servicio de transferencia de archivos.</td><td class="num">8 %</td><td class="num">1,20 %</td></tr>
        <tr data-ra="RA4" data-peso-ra="10.00" data-peso-global="1.50"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra4/">RA4</a></td><td class="ce-code">CE4i</td><td>Se ha elaborado documentación relativa a la configuración y administración del servicio de transferencia de archivos.</td><td class="num">10 %</td><td class="num">1,50 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5a</td><td>Se ha descrito la estructura, nomenclatura y funcionalidad de los sistemas de nombres jerárquicos.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5b</td><td>Se han identificado las necesidades de configuración del servidor de nombres en función de los requerimientos de ejecución de las aplicaciones Web desplegadas.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5c</td><td>Se han identificado la función, elementos y estructuras lógicas del servicio de directorio.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5d</td><td>Se ha analizado la configuración y personalización del servicio de directorio.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5e</td><td>Se ha analizado la capacidad del servicio de directorio como mecanismo de autenticación centralizada de los usuarios en una red.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5f</td><td>Se han especificado los parámetros de configuración en el servicio de directorios adecuados para el proceso de validación de usuarios de la aplicación Web.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA5" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra5/">RA5</a></td><td class="ce-code">CE5g</td><td>Se ha elaborado documentación relativa a las adaptaciones realizadas en los servicios de red.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6a</td><td>Se han identificado diferentes herramientas de generación de documentación.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6b</td><td>Se han documentado los componentes software utilizando los generadores específicos de las plataformas.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6c</td><td>Se han utilizado diferentes formatos para la documentación.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="14.00" data-peso-global="2.10"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6d</td><td>Se han utilizado herramientas colaborativas para la elaboración y mantenimiento de la documentación.</td><td class="num">14 %</td><td class="num">2,10 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="18.00" data-peso-global="2.70"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6e</td><td>Se ha instalado, configurado y utilizado un sistema de control de versiones.</td><td class="num">18 %</td><td class="num">2,70 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="16.00" data-peso-global="2.40"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6f</td><td>Se ha garantizado la accesibilidad y seguridad de la documentación almacenada por el sistema de control de versiones.</td><td class="num">16 %</td><td class="num">2,40 %</td></tr>
        <tr data-ra="RA6" data-peso-ra="12.00" data-peso-global="1.80"><td><a class="ce-ra-tag" href="resultados-aprendizaje/ra6/">RA6</a></td><td class="ce-code">CE6g</td><td>Se ha documentado la instalación, configuración y uso del sistema de control de versiones utilizado.</td><td class="num">12 %</td><td class="num">1,80 %</td></tr>
        <tr class="ce-empty-row" hidden>
          <td colspan="5">No hay criterios de evaluación que coincidan con el filtro seleccionado.</td>
        </tr>
      </tbody>
      <tfoot>
        <tr>
          <td colspan="3">Total visible</td>
          <td class="num" data-ce-foot-ra>—</td>
          <td class="num" data-ce-foot-global>100,00 %</td>
        </tr>
      </tfoot>
    </table>
  </div>
</div>

### Instrumentos de evaluación

| Instrumento | Descripción | Ficha |
| :--- | :--- | :---: |
| [**Pruebas objetivas**](instrumentos/pruebas-objetivas.md) | Exámenes teóricos y prácticos individuales sobre despliegues, TLS, servidores de apps, DNS/LDAP y CI/CD | [Ver detalle](instrumentos/pruebas-objetivas.md) |
| [**Actividades entregables**](instrumentos/actividades-entregables.md) | Boletines prácticos, stacks Docker Compose, pipelines GitHub Actions y documentación en Aules/GitHub | [Ver detalle](instrumentos/actividades-entregables.md) |
| [**Observación directa**](instrumentos/observacion-directa.md) | Seguimiento diario en el aula de depuración de logs, buenas prácticas de seguridad y rigor técnico | [Ver detalle](instrumentos/observacion-directa.md) |
| [**Exposiciones y defensa**](instrumentos/exposiciones.md) | Demostración en vivo de despliegues seguros, automatización CI/CD y documentación generada | [Ver detalle](instrumentos/exposiciones.md) |

## Contacto del profesor

| Campo | Información |
| :--- | :--- |
| **Docente** | Miguel Ángel Tomás Amat |
| **Centro** | IES Poeta Paco Mollà (Petrer) |
| **Correo electrónico** | `migueltomas.informatica@iespacomolla.es` |
| **GitHub** | [github.com/migueltomasamat](https://github.com/migueltomasamat) |
| **Tutorías y avisos de grupo** | Consultar horarios y convocatorias actualizadas en **Aules** |
