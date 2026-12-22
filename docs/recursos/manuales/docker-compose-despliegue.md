---
hide:
  - navigation
---

# Manual de Docker Compose para despliegues DAW

## Dockerfile multi-etapa (*multi-stage*) limpio

```dockerfile
FROM node:22-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:1.28-alpine
COPY --from=build /app/dist /usr/share/nginx/html
```

## Buenas prácticas obligatorias en `compose.yml`

- Usar redes separadas (`frontend` y `backend` con `internal: true`).
- No publicar nunca puertos de bases de datos (`3306`/`5432`) ni backends internos al anfitrión en producción.
- Externalizar secretos en `.env` (ignorado en `.gitignore`) y adjuntar `.env.example`.

---

[:lucide-arrow-left: Volver a manuales adicionales](index.md)
