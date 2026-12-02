# Imagen del backend de Uni-parking (Express + TypeORM).
#
# Contexto de construcción: la carpeta `backend/` del repositorio Backend_Uni-Parking.
#   docker build -f backend/Dockerfile -t jbejarano10/uniparking-backend <ruta>/Backend_Uni-Parking/backend
#
# Dos etapas: la primera compila TypeScript con todas las dependencias; la segunda
# solo lleva lo necesario para correr, así la imagen final pesa menos y no incluye
# herramientas de desarrollo.

# ---------- Etapa 1: compilar ----------
FROM node:26-alpine AS build
WORKDIR /app

# Primero solo package.json y el lockfile: mientras no cambien, Docker reutiliza
# la capa de `npm ci` y no vuelve a descargar las dependencias.
COPY package.json package-lock.json ./
# --ignore-scripts: no ejecuta scripts de instalación de terceros (igual que npm 12 en local).
RUN npm ci --ignore-scripts

COPY tsconfig.json ./
COPY src ./src
# Compila desde el código fuente (no se usa la carpeta dist/ que está en git).
RUN npm run build

# ---------- Etapa 2: ejecutar ----------
FROM node:26-alpine
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci --omit=dev --ignore-scripts && npm cache clean --force

COPY --from=build /app/dist ./dist

# No correr como root: la imagen oficial de Node trae el usuario `node`.
USER node

# Puerto interno por defecto (no estándar); el compose lo define con BACKEND_PORT.
# EXPOSE solo lo documenta: no lo publica (y el backend no publica nada).
ENV PORT=4521
EXPOSE 4521

# Docker marca el contenedor como "healthy" cuando /health responde 200
# (el backend hace SELECT 1 contra la base). Node 26 trae fetch, no hace falta curl.
HEALTHCHECK --interval=10s --timeout=5s --start-period=30s --retries=5 \
  CMD ["node", "-e", "fetch('http://127.0.0.1:'+process.env.PORT+'/health').then(r=>process.exit(r.ok?0:1)).catch(()=>process.exit(1))"]

# Las variables (DB_*, FIREBASE_*, SUPERADMIN_*...) llegan desde el compose; no hay .env en la imagen.
CMD ["node", "dist/index.js"]
