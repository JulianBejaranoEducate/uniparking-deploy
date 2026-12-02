# uniparking-deploy

Contenedores y despliegue continuo de **Uni-parking**. Este repositorio no tiene el código de la aplicación: tiene cómo construirla, cómo correrla y cómo desplegarla. La decisión está en el ADR-027 de `planeacion-desarrollo.md` (repositorio del frontend).

| Código | Repositorio | Rama que se construye |
| --- | --- | --- |
| Frontend (Angular) | `JulianBejaranoEducate/frontend-parking` | `frontend-julian` |
| Backend (Express) | `Camilo-Sanchez144/Backend_Uni-Parking` | `backend-julian` |

## Qué hay aquí

```
uniparking-deploy/
├── docker-compose.yml               los 4 servicios, sus redes y el volumen de la base
├── .env.example                     variables (sin valores); se copia como .env
├── backend/Dockerfile               imagen del backend (compila TypeScript)
├── frontend/Dockerfile              imagen del frontend (pruebas + Angular + Nginx)
├── frontend/nginx/                  Nginx del frontend: sirve la app y reenvía /api/
├── health-proxy/                    Nginx que solo deja pasar GET /health
└── .github/workflows/               backend.yml y frontend.yml
```

## Cómo se conecta todo

```
              equipo   contenedor
navegador ──► 8461 ──► frontend :8361 ──/api/──┐
                                               ├──► backend :4521 ──► postgres :5643
monitoreo ──► 8462 ──► health-proxy :8362 ─────┘    (sin publicar)    (sin publicar)
                       solo GET /health; lo demás, 404

red frontend_net: frontend, health-proxy, backend
red backend_net (interna, sin internet): backend, postgres
```

- **Solo dos puertos llegan al equipo:** el de la aplicación y el del proxy de salud. El backend y la base de datos no publican ninguno.
- **Ningún puerto es el estándar** (3000, 5432, 80, 4200...) y **el publicado es distinto del interno**, como `8081:80` en la práctica de la materia. Todos se cambian en `.env`:

  | Servicio | Publicado en el equipo | Interno en el contenedor |
  | --- | --- | --- |
  | Nginx del frontend | `FRONTEND_PORT` = 8461 | `FRONTEND_INTERNAL_PORT` = 8361 |
  | Proxy de salud | `HEALTH_PROXY_PORT` = 8462 | `HEALTH_PROXY_INTERNAL_PORT` = 8362 |
  | Backend (Express) | — (no se publica) | `BACKEND_PORT` = 4521 |
  | PostgreSQL | — (no se publica) | `DB_PORT` = 5643 |
- **`frontend_net` no es `internal: true`**: los puertos publicados dejarían de funcionar y el backend necesita internet para hablar con Firebase.
- **Los dos Nginx buscan el backend en cada petición** (`resolver 127.0.0.11`). No se caen si el backend todavía no arrancó, y siguen funcionando cuando un despliegue lo recrea con otra IP.

## Levantar el stack en el PC

Requisitos: Docker Desktop abierto.

1. Crear el `.env` desde la plantilla y llenarlo (los valores de Firebase son los mismos del `.env` del backend):

   ```powershell
   Copy-Item .env.example .env
   ```

2. Descargar las imágenes y levantar todo:

   ```powershell
   docker compose pull
   docker compose up -d
   ```

3. Comprobar:

   ```powershell
   docker compose ps
   ```

   - <http://localhost:8461>: la aplicación.
   - <http://localhost:8462/health>: debe responder `ok`.
   - <http://localhost:8462/users>: debe responder 404.

Antes de que exista una imagen en Docker Hub, se pueden construir localmente (desde esta carpeta, con las rutas de tus repositorios):

```powershell
docker build -f backend/Dockerfile -t jbejarano10/uniparking-backend:latest C:\ruta\Backend_Uni-Parking\backend
```

```powershell
docker build -f frontend/Dockerfile --build-context nginx-config=frontend/nginx -t jbejarano10/uniparking-frontend:latest C:\ruta\frontend\angular\parking
```

Comandos útiles:

| Para | Comando |
| --- | --- |
| Ver los registros del backend | `docker compose logs -f backend` |
| Detener todo (conserva la base) | `docker compose down` |
| Borrar también la base | `docker compose down -v` (no se puede deshacer) |
| Volver a una versión anterior | `BACKEND_TAG=<commit>` en `.env` y `docker compose up -d backend` |
| Restablecer la contraseña del superadmin | poner la nueva en `SUPERADMIN_PASSWORD` del `.env`, `docker compose up -d backend` (para que el contenedor la reciba) y `docker compose exec backend node dist/scripts/resetSuperadminPassword.js` |

## Despliegue continuo (GitHub Actions)

Cada workflow tiene dos trabajos:

1. **En la nube (`ubuntu-latest`)**: descarga el código de la rama, construye la imagen y la sube a Docker Hub con dos etiquetas, `latest` y la del commit. En el frontend corren antes las 186 pruebas.
2. **En el PC (`self-hosted`)**: el runner entra a la carpeta local de este repositorio (`DEPLOY_DIR`), hace `docker compose pull` y `up` del servicio y comprueba que responde.

Se ejecutan con un push a `main` que cambie su carpeta, o a mano desde **Actions → Backend/Frontend → Run workflow**. Un push a `frontend-julian` o `backend-julian` **no** los dispara, porque son otros repositorios (PEN-036).

Configuración en GitHub (**Settings → Secrets and variables → Actions**):

| Tipo | Nombre | Valor |
| --- | --- | --- |
| Secret | `DOCKER_USERNAME` | usuario de Docker Hub |
| Secret | `DOCKER_TOKEN` | token de acceso de Docker Hub (no la contraseña) |
| Variable | `DEPLOY_DIR` | carpeta de este repositorio en el PC, p. ej. `C:\Users\...\uniparking-deploy` |

**Runner:** un runner registrado en un repositorio solo atiende a ese repositorio. Este necesita el suyo, instalado como servicio igual que el de `docker-ci-cd`, en otra carpeta (p. ej. `C:\actions-runner-uniparking`). Docker Desktop debe estar abierto cuando corra un despliegue.

## Notas

- **Firebase:** el frontend usa el proyecto `uniparking-ue`, que es la configuración que hoy está en `frontend-julian` (PEN-037).
- **`NODE_ENV=development`:** mientras no haya migraciones, así TypeORM crea las tablas en la base nueva (PEN-035).
- **La base del contenedor empieza vacía:** quien ya tenía cuenta en Firebase entra «en revisión» hasta que el superadmin le asigne un rol.
