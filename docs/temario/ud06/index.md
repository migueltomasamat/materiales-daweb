---
hide:
  - navigation
---

# UD6 · Documentación técnica, Git y CI/CD

## Objetivos y criterios de evaluación

Esta unidad cubre el **[RA6](../../guia/resultados-aprendizaje/ra6.md)** (*Elabora la documentación de la aplicación Web evaluando y seleccionando herramientas de generación de documentación y control de versiones*, **15 %** de la calificación) y sus criterios `CE6a`–`CE6g`. Aprenderás a generar documentación técnica directamente desde el código fuente y contratos de API (**Javadoc**, **JSDoc/TypeDoc**, **PHPDoc**, **OpenAPI 3.1**), publicarla en múltiples formatos colaborativos (**Markdown / Zensical / GitHub Pages / PDF**) y automatizar validaciones y despliegues con **Git** y **GitHub Actions**.

---

## 1. Herramientas de generación de documentación (`CE6a`, `CE6b`, `CE6c`)

La documentación que se mantiene manualmente en archivos desconectados del código queda obsoleta en pocas semanas. El enfoque **Docs-as-Code** extrae la referencia técnica directamente de comentarios estructurados y contratos declarativos versionados junto al código.

<iframe class="anatomy-embed" src="../../assets/ud06/generadores-documentacion.html" loading="lazy"></iframe>

| Ecosistema | Herramienta estándar | Sintaxis de anotación | Formatos de salida |
| :--- | :--- | :--- | :--- |
| **Java / Jakarta EE** | **Javadoc** (`javadoc`) | `/** @param @return @throws */` | HTML navegable, DocBook/PDF |
| **JavaScript / TypeScript** | **JSDoc** / **TypeDoc** | `/** @param {string} id @returns {Promise<User>} */` | HTML, Markdown, JSON |
| **PHP** | **phpDocumentor** (`phpdoc`) | `/** @param int $id @return array<string, mixed> */` | HTML, XML, Markdown |
| **APIs REST** | **OpenAPI 3.1** + Swagger UI / Redoc | `openapi.yaml` (rutas, esquemas, códigos HTTP) | Portal interactivo HTML, JSON/YAML, SDKs, PDF |
| **Guías de operación y arquitectura** | **Markdown** + **Zensical / MkDocs / Docusaurus** | Markdown + diagramas Mermaid | Sitio estático HTML (GitHub Pages), PDF |

=== "Ejemplo JSDoc"
    ```javascript
    /**
     * Despliega un artefacto compilado en el entorno indicado.
     * @param {string} releaseTag - Etiqueta SemVer (ej. "v1.2.0").
     * @param {"staging"|"production"} env - Entorno destino.
     * @returns {Promise<{status: string, url: string}>} Resultado del despliegue.
     * @throws {Error} Si falla el healthcheck tras el despliegue.
     */
    export async function deployRelease(releaseTag, env) {
      // ...
    }
    ```

=== "Ejemplo contrato OpenAPI 3.1 (`openapi.yaml`)"
    ```yaml
    openapi: 3.1.0
    info:
      title: API Inventario DAW
      version: 1.0.0
    paths:
      /api/v1/health:
        get:
          summary: Comprueba la disponibilidad del servicio
          responses:
            "200":
              description: Servicio operativo
              content:
                application/json:
                  schema:
                    type: object
                    properties:
                      status: { type: string, example: "ok" }
    ```

---

## 2. Documentación colaborativa y plantillas (`CE6c`, `CE6d`)

Para que todo el equipo contribuya con un estilo homogéneo se combinan **plantillas versionadas** y **flujos de revisión colaborativa**:

- **Estructura documental mínima en un repositorio DAW:** `README.md` (arranque rápido), `CHANGELOG.md` (Keep a Changelog + SemVer), `docs/arquitectura.md`, `docs/despliegue.md` (*runbook*) y `docs/api/openapi.yaml`.
- **Trabajo colaborativo:** ramas de documentación (`docs/actualizar-runbook`), **Pull Requests** con revisión por pares, *templates* de Issues/PRs (`.github/PULL_REQUEST_TEMPLATE.md`) y publicación automática en **GitHub Pages** o wikis corporativas.
- **Múltiples formatos:** un mismo repositorio puede generar portal web HTML estático (Zensical/Redoc), archivo JSON/YAML validable automáticamente y exportación PDF para entregas formales.

---

## 3. Control de versiones con Git: flujo de trabajo y seguridad (`CE6e`, `CE6f`)

**Git** es el estándar distribuido para versionar tanto el código de la aplicación como la infraestructura (`Dockerfile`, `compose.yaml`, `nginx.conf`) y la documentación.

```bash
# Configuración inicial segura (identidad y rama principal)
git config --global user.name "Nombre Apellido"
git config --global user.email "correo@centro.es"
git config --global init.defaultBranch main

# Flujo de trabajo con rama de funcionalidad, rebase/merge y etiquetado SemVer
git switch -c feat/https-nginx
git add nginx/default.conf docs/despliegue.md
git commit -m "feat(nginx): habilitar TLS 1.3 y cabeceras HSTS"
git push -u origin feat/https-nginx

# Etiqueta anotada para publicación de versión
git tag -a v1.0.0 -m "Publicación inicial verificada en producción"
git push origin v1.0.0
```

### Seguridad y accesibilidad del repositorio (`CE6f`)

1. **Autenticación robusta:** claves **SSH Ed25519** o *Personal Access Tokens* de alcance mínimo; activar **2FA** en la plataforma.
2. **Protección de ramas (`main`):** exigir *Pull Request*, al menos 1 aprobación y paso obligatorio de los *checks* de CI antes de fusionar; bloquear `push --force`.
3. **Prevención de fuga de secretos:** `.gitignore` exhaustivo (`.env`, `*.key`, `*.pem`, `*.p12`), *secret scanning* y herramientas como `gitleaks` antes de subir cambios.
4. **Firma de commits y control de permisos:** `git commit -S` (SSH/GPG) y principio de mínimo privilegio por equipo (`Read`, `Write`, `Maintain`).

---

## 4. Integración y despliegue continuo (CI/CD) con GitHub Actions (`CE6e`, `CE6f`, `CE6g`)

Un *pipeline* **CI/CD** automatiza las pruebas, la compilación de documentación, la construcción de contenedores y el despliegue repetible sin intervención manual propensa a errores.

<iframe class="anatomy-embed" src="../../assets/ud06/pipeline-cicd-github-actions.html" loading="lazy"></iframe>

Consulta la guía detallada en [Manual: Pipelines CI/CD con GitHub Actions](../../recursos/manuales/github-actions-cicd.md).

```yaml
# .github/workflows/ci-docs.yml
name: CI y publicación de documentación
on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Validar sintaxis Docker Compose y OpenAPI
        run: |
          docker compose config --quiet
          npx --yes @redocly/cli lint docs/api/openapi.yaml
      - name: Generar documentación (JSDoc + sitio estático)
        run: npm ci && npm run docs:build
```

La **documentación de uso del sistema de control de versiones (`CE6g`)** (`CONTRIBUTING.md`) debe detallar la instalación de Git, la configuración de claves SSH, la convención de ramas y mensajes (*Conventional Commits*), las reglas de *Pull Request* y el esquema de etiquetado SemVer.

---

## Actividades y recursos de la unidad

- **Boletín práctico de la unidad:** [Boletín UD6](../../ejercicios/ud06.md)
  - [Ejercicio 1 · Comparativa y generación de documentación desde código (Javadoc / JSDoc / PHPDoc)](../../ejercicios/ud06.md#ej1-generadores-doc-codigo) (`CE6a`, `CE6b`)
  - [Ejercicio 2 · Contrato OpenAPI 3.1 y exportación multiformato (HTML / Markdown / PDF)](../../ejercicios/ud06.md#ej2-openapi-formatos-doc) (`CE6b`, `CE6c`)
  - [Ejercicio 3 · Flujo colaborativo de documentación con plantillas y Pull Requests](../../ejercicios/ud06.md#ej3-documentacion-colaborativa) (`CE6d`)
  - [Ejercicio 4 · Configuración segura de Git, SSH, ramas protegidas y etiquetas SemVer](../../ejercicios/ud06.md#ej4-git-flujos-ramas-seguridad) (`CE6e`, `CE6f`)
  - [Ejercicio 5 · Pipeline CI/CD en GitHub Actions y guía CONTRIBUTING.md](../../ejercicios/ud06.md#ej5-pipeline-cicd-documentado) (`CE6e`, `CE6f`, `CE6g`)
- **Manual complementario:** [Pipelines CI/CD con GitHub Actions](../../recursos/manuales/github-actions-cicd.md)
- **Vídeo recomendado:** [UD6 · Documentación técnica, Git y CI/CD](../../recursos/videos.md#ud6-documentacion-tecnica-git-y-cicd)
