# Backend JPP

API REST con NestJS para autenticación y gestión de productos.

**Autor:** José Pop

## Tecnologías

- NestJS
- TypeORM con SQLite (better-sqlite3)
- JWT con Passport
- bcryptjs para encriptar contraseñas
- class-validator para validar datos

## Requisitos

- Node.js 20 o superior
- pnpm (`npm i -g pnpm`)

## Instalación

```bash
pnpm install
```

Si pnpm bloquea scripts de instalación (`ERR_PNPM_IGNORED_BUILDS`), ejecuta `pnpm approve-builds`, selecciona `better-sqlite3`, confirma con `y` y vuelve a correr `pnpm install`.

## Configuración

Copia el archivo de ejemplo y completa los valores:

```bash
copy .env.example .env
```

| Variable | Descripción |
|---|---|
| `JWT_SECRET` | Clave secreta para firmar los tokens |
| `JWT_EXPIRES_IN` | Duración del token (por ejemplo `60m`) |
| `PORT` | Puerto del servidor (3001) |

## Ejecución

```bash
pnpm run start:dev
```

La API queda en `http://localhost:3001`. La base de datos `database.sqlite` se crea sola al iniciar.

## Endpoints

| Método | Ruta | Descripción | Requiere token |
|---|---|---|---|
| POST | `/auth/register` | Registrar usuario | No |
| POST | `/auth/login` | Iniciar sesión, devuelve `accessToken` | No |
| POST | `/products` | Crear producto | Sí |
| GET | `/products` | Listar productos | Sí |
| GET | `/products/:id` | Ver un producto | Sí |
| PATCH | `/products/:id` | Actualizar producto | Sí |
| DELETE | `/products/:id` | Eliminar producto | Sí |

El token se envía en el encabezado `Authorization: Bearer <token>`.

## Frontend

El frontend está en un repositorio separado: `frontend-jpp`.