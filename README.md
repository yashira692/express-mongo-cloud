# express-mongo-cloud

API REST con Express y MongoDB Atlas, organizada en capas (modelo, repositorio, servicio, controlador y rutas), desplegada en Render con CI/CD mediante GitHub Actions.
Laboratorio 08 de Desarrollo de Aplicaciones Web Avanzado (TECSUP) – Yashira Rojas Alarcon.

## Endpoints

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/api/users` | Lista los usuarios |
| GET | `/api/users/:id` | Obtiene un usuario |
| POST | `/api/users` | Crea un usuario (`name`, `email`) |
| PUT | `/api/users/:id` | Actualiza un usuario |
| DELETE | `/api/users/:id` | Elimina un usuario |

## Ejecutar en local

1. Copiar `.env.example` como `.env` y poner la cadena de conexión de MongoDB Atlas.
2. `npm install`
3. `npm run dev`

## Despliegue continuo

Cada `push` a la rama `main` ejecuta el workflow `.github/workflows/deploy.yml`, que llama al Deploy Hook de Render guardado en el secreto `RENDER_DEPLOY_HOOK_URL`.

## Historial de despliegue

- Despliegue automático verificado: cada push a `main` dispara GitHub Actions, que llama al Deploy Hook de Render.
