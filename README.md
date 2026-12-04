<div align="center">

# Microtrón Support SPA

Aplicación full-stack para la gestión integral de soporte técnico de Microtrón SAS: autenticación, usuarios, incidencias, sesiones, chat en tiempo real y chatbot.

[![Angular](https://img.shields.io/badge/Angular-18-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Socket.IO](https://img.shields.io/badge/Socket.IO-4.8-010101?logo=socketdotio&logoColor=white)](https://socket.io/)
[![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?logo=swagger&logoColor=black)](https://swagger.io/)

</div>

---

## Descripción

Microtrón Support es una solución full-stack diseñada para centralizar la atención al cliente y la operación del soporte técnico. El repositorio contiene:

- **support-web**: SPA desarrollada con Angular 18.
- **support-api**: API desarrollada con NestJS 11, MongoDB, JWT y Socket.IO.

## Funcionalidades

- Registro, inicio de sesión y autenticación con JWT.
- Gestión de usuarios y control de roles mediante guards.
- Administración de incidencias y seguimiento de estados.
- Gestión de sesiones de soporte y estadísticas.
- Integración con Calendly para agendar y cancelar eventos.
- Chat en tiempo real mediante WebSockets.
- Chatbot y comunicación de soporte.
- Endpoint de estado de salud del servicio.
- Interfaz responsiva con Angular Material y Tailwind CSS.
- Documentación interactiva de la API mediante Swagger.

## Arquitectura

```text
microtron-support-spa/
├── support-web/                 # Cliente Angular
│   ├── src/
│   ├── public/
│   ├── angular.json
│   ├── package.json
│   └── tailwind.config.js
├── support-api/                 # API NestJS
│   ├── src/
│   │   ├── auth/                # JWT, login, registro y roles
│   │   ├── users/               # Gestión de usuarios
│   │   ├── incidents/           # Gestión de incidencias
│   │   ├── sessions/            # Sesiones e integración Calendly
│   │   ├── chat/                # Chat REST y WebSocket
│   │   ├── chatbot/             # Endpoints del chatbot
│   │   ├── health/              # Estado de salud de la API
│   │   ├── app.module.ts
│   │   └── main.ts
│   ├── test/                    # Prueba end-to-end
│   ├── package.json
│   └── README.md
├── setup.sh
├── setup.bat
├── PRODUCTION_SETUP.md
└── SESSIONS_API_DOCUMENTATION.md
```

## Stack tecnológico

| Capa | Tecnologías |
| --- | --- |
| Frontend | Angular 18, TypeScript 5.5, Angular Material, Tailwind CSS 3.4, RxJS |
| Backend | NestJS 11, TypeScript 5.7, Node.js 18+ |
| Persistencia | MongoDB, Mongoose 8, MongoDB Atlas/Cosmos DB |
| Seguridad | JWT, Passport, bcrypt, guards de autenticación y roles |
| Comunicación | REST, Socket.IO 4.8, WebSockets |
| Integraciones | Calendly, Nodemailer, Handlebars |
| Documentación | Swagger/OpenAPI |
| Validación | class-validator, class-transformer |
| Calidad | ESLint, Prettier, Jest, Supertest |
| Despliegue | Docker, Nginx y configuración de producción |

## Requisitos previos

- Node.js 18 o superior.
- npm.
- Git.
- Una instancia de MongoDB o una cadena de conexión de MongoDB Atlas/Cosmos DB.
- Variables de entorno para JWT y, opcionalmente, Calendly y correo.

## Configuración del backend

Desde la raíz del proyecto:

```bash
cd support-api
npm install
```

Crea un archivo `.env` dentro de `support-api/`:

```env
COSMOS_MONGO_CONN=mongodb://localhost:27017/support
DATABASE_NAME=support
JWT_SECRET=replace-with-a-long-random-secret
JWT_EXPIRES_IN=24h
CALENDLY_TOKEN=your-calendly-personal-access-token
PORT=3000
FRONTEND_URL=http://localhost:4200
```

Los nombres exactos utilizados por el módulo actual son `COSMOS_MONGO_CONN`, `DATABASE_NAME`, `JWT_SECRET`, `JWT_EXPIRES_IN` y `CALENDLY_TOKEN`. No incluyas secretos reales en el repositorio ni los expongas al frontend.

Consulta [support-api/CALENDLY_SETUP_GUIDE.md](support-api/CALENDLY_SETUP_GUIDE.md) para configurar la integración con Calendly.

## Ejecución local

### Backend

```bash
cd support-api
npm run start:dev
```

Servicios disponibles por defecto:

- API: `http://localhost:3000`
- Swagger: `http://localhost:3000/api`
- WebSocket: `http://localhost:3000`

### Frontend

En otra terminal:

```bash
cd support-web
npm install
npm start
```

Aplicación disponible en:

- `http://localhost:4200`

El backend permite CORS para `http://localhost:4200` y aplica globalmente validación de DTOs con transformación implícita.

## API REST

La documentación completa e interactiva está disponible en `/api` cuando el servidor está ejecutándose.

### Módulos principales

| Módulo | Base URL | Responsabilidad |
| --- | --- | --- |
| Autenticación | `/auth` | Registro, login y perfil autenticado |
| Usuarios | `/users` | Consulta y administración de usuarios |
| Incidencias | `/incidents` | CRUD y seguimiento de incidencias |
| Sesiones | `/sessions` | CRUD de sesiones y gestión de Calendly |
| Chat | `/chat` | Mensajería y canal REST asociado |
| Chatbot | `/chatbot` | Interacción con el chatbot |
| Salud | `/health` | Estado general y disponibilidad del servicio |

### Sesiones

El módulo de sesiones proporciona estas operaciones principales:

```text
POST   /sessions                         Crear una sesión
GET    /sessions                         Listar sesiones
GET    /sessions/stats                   Obtener estadísticas
GET    /sessions/:id                     Obtener una sesión
PATCH  /sessions/:id                     Actualizar una sesión
DELETE /sessions/:id                     Eliminar una sesión
POST   /sessions/:id/calendly-event      Asociar un evento de Calendly
DELETE /sessions/:id/calendly-event      Cancelar el evento asociado
GET    /sessions/:id/calendly-event/details Consultar detalles del evento
```

Ejemplo:

```bash
curl -X POST http://localhost:3000/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "manufacturerKey": "adobe",
    "manufacturerName": "Adobe",
    "title": "Sesión de soporte",
    "description": "Asistencia técnica",
    "admin": "admin@microtron.com",
    "emails": ["cliente@ejemplo.com"],
    "requestDate": "2026-12-04T10:00:00Z",
    "scheduledDate": "2026-12-05T14:00:00Z"
  }'
```

Para el modelo de datos y el flujo detallado de integración, consulta [SESSIONS_API_DOCUMENTATION.md](SESSIONS_API_DOCUMENTATION.md).

## Seguridad

- Las contraseñas se procesan con `bcrypt`.
- El acceso autenticado utiliza JWT mediante Passport.
- Existe un guard JWT y un guard de roles para proteger rutas administrativas.
- Los DTOs se validan antes de llegar a los controladores.
- El token de Calendly debe permanecer exclusivamente en el backend.
- Las variables sensibles no deben añadirse al control de código fuente.

## Scripts disponibles

### Frontend

```bash
cd support-web
npm start
npm run build
npm run watch
npm test
```

### Backend

```bash
cd support-api
npm run start          # ejecución normal
npm run start:dev      # ejecución con recarga automática
npm run start:debug    # depuración con recarga
npm run start:prod     # ejecución de dist/main
npm run build
npm run lint
npm run format
npm test
npm run test:watch
npm run test:cov
npm run test:e2e
```

## Testing

El backend incluye pruebas Jest unitarias y una prueba end-to-end. Para ejecutarlas:

```bash
cd support-api
npm test
npm run test:e2e
npm run test:cov
```

El frontend utiliza Karma y Jasmine:

```bash
cd support-web
npm test
```

## Producción

Consulta [PRODUCTION_SETUP.md](PRODUCTION_SETUP.md) para el despliegue, y construye ambos proyectos antes de desplegar:

```bash
cd support-api
npm install
npm run build

cd ../support-web
npm install
npm run build
```

El frontend de Angular genera los artefactos de distribución en `support-web/dist/`. El backend genera JavaScript compilado en `support-api/dist/` y se inicia con `npm run start:prod`.

## Documentación adicional

- [support-api/README.md](support-api/README.md)
- [support-api/CALENDLY_SETUP_GUIDE.md](support-api/CALENDLY_SETUP_GUIDE.md)
- [support-web/README.md](support-web/README.md)
- [SESSIONS_API_DOCUMENTATION.md](SESSIONS_API_DOCUMENTATION.md)
- [PRODUCTION_SETUP.md](PRODUCTION_SETUP.md)

## Buenas prácticas

- Mantener actualizados frontend y backend.
- Validar compilación, lint y pruebas antes de abrir un pull request.
- Usar variables de entorno distintas para desarrollo y producción.
- Mantener fuera del cliente tokens y claves privadas.
- Documentar cambios en DTOs, endpoints y esquemas de MongoDB.
- Activar HTTPS y configurar CORS con dominios explícitos en producción.

## Contribución

1. Haz un fork del repositorio.
2. Crea una rama para tu cambio.
3. Implementa y valida frontend y backend afectados.
4. Ejecuta lint, pruebas y compilación.
5. Envía un pull request con una descripción clara.

## Licencia

Este proyecto se mantiene bajo la política interna del equipo y del repositorio activo. Consulta los archivos del proyecto antes de distribuirlo fuera de Microtrón SAS.

---

<div align="center">

Desarrollado para Microtrón SAS.

</div>
