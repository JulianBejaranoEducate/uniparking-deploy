# Imagen del frontend de Uni-parking (Angular servido por Nginx).
#
# Contexto de construcción: la carpeta `angular/parking/` del repositorio frontend-parking.
# La configuración de Nginx vive en este repositorio (frontend/nginx), así que entra
# como un segundo contexto con nombre: `--build-context nginx-config=frontend/nginx`.
# Desde la raíz de uniparking-deploy:
#   docker build -f frontend/Dockerfile --build-context nginx-config=frontend/nginx -t jbejarano10/uniparking-frontend <ruta>/frontend/angular/parking
#   docker build -f frontend/Dockerfile --target test <ruta>/frontend/angular/parking   (solo pruebas)
#
# Etapas: deps (dependencias y código) → test (pruebas) y build (compilación) → imagen final con Nginx.
# Un `docker build` normal no corre la etapa test: Docker solo construye lo que la imagen final necesita.

# ---------- deps: dependencias y código ----------
# Debian (slim) y no Alpine para compilar: algunas herramientas de Angular traen
# binarios precompilados para glibc.
FROM node:26-slim AS deps
WORKDIR /app
ENV CI=true NG_CLI_ANALYTICS=false

COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts
COPY . .

# ---------- test: las pruebas de Vitest ----------
FROM deps AS test
RUN npx ng test --watch=false

# ---------- build: compilar Angular ----------
FROM deps AS build
# El navegador llama al backend por el mismo Nginx que sirve la app (/api/...),
# así no hay CORS ni direcciones fijas. Se cambia solo dentro de la imagen:
# el repositorio del frontend no se modifica. Si el reemplazo no ocurre, falla la construcción.
ARG API_URL=/api
RUN sed -i -E "s#apiUrl: '[^']*'#apiUrl: '${API_URL}'#" src/app/environments/environments.ts \
 && grep -q "apiUrl: '${API_URL}'" src/app/environments/environments.ts \
 && npx ng build

# ---------- imagen final: Nginx ----------
FROM nginx:1.29-alpine
# Valores por defecto; el compose los repite. La imagen oficial reemplaza estas
# variables en la plantilla al arrancar el contenedor.
ENV NGINX_PORT=8361 BACKEND_HOST=backend BACKEND_PORT=4521
COPY --from=nginx-config default.conf.template /etc/nginx/templates/default.conf.template
COPY --from=build /app/dist/parking/browser /usr/share/nginx/html
EXPOSE 8361
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null "http://127.0.0.1:${NGINX_PORT}/" || exit 1
