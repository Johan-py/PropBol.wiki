# Onboarding para Nuevos Desarrolladores (PropBol)

> Guía oficial de incorporación técnica para desarrolladores de PropBol  
> Versión 1.0  
> Clasificación: Uso interno del equipo de desarrollo

---

# Tabla de Contenidos

1. [Objetivo del Onboarding](#1-objetivo-del-onboarding)
2. [Semana 1 — Roadmap General](#2-semana-1--roadmap-general)
3. [Día 1 — Configuración del Entorno y Ejecución Local](#3-día-1--configuración-del-entorno-y-ejecución-local)
4. [Día 2 — Arquitectura Backend, Frontend y APIs](#4-día-2--arquitectura-backend-frontend-y-apis)
5. [Día 3 — Dominio del Negocio, Base de Datos y CI/CD](#5-día-3--dominio-del-negocio-base-de-datos-y-cicd)
6. [Día 4 — Épicas Core y Flujos del Sistema](#6-día-4--épicas-core-y-flujos-del-sistema)
7. [Día 5 — Flujo de Trabajo, QA y Primera Tarea](#7-día-5--flujo-de-trabajo-qa-y-primera-tarea)
8. [Anexo A — Política de Seguridad](#8-anexo-a--política-de-seguridad)
9. [Anexo B — Variables de Entorno](#9-anexo-b--variables-de-entorno)
10. [Anexo C — Puertos y URLs de Desarrollo Local](#10-anexo-c--puertos-y-urls-de-desarrollo-local)
11. [Anexo D — Arquitectura Real del Backend](#11-anexo-d--arquitectura-real-del-backend)
12. [Anexo E — Rutas Principales del Frontend](#12-anexo-e--rutas-principales-del-frontend)
13. [Anexo F — Convenciones Git y Flujo de Trabajo](#13-anexo-f--convenciones-git-y-flujo-de-trabajo)
14. [Anexo G — Infraestructura y Deployment](#14-anexo-g--infraestructura-y-deployment)

---

# 1. Objetivo del Onboarding

El onboarding técnico de PropBol tiene como objetivo que un nuevo desarrollador:

- configure correctamente su entorno local,
- comprenda la arquitectura del monorepo,
- entienda los flujos críticos del negocio,
- conozca las políticas de seguridad y calidad,
- y complete su primer ciclo real de desarrollo durante la primera semana.

---

## Objetivo Operacional

Al finalizar el onboarding, el desarrollador debe ser capaz de:

- levantar frontend, backend y base de datos localmente,
- navegar la arquitectura completa del proyecto,
- seguir el flujo completo de una petición,
- comprender los principales módulos del negocio,
- crear ramas y Pull Requests correctamente,
- y ejecutar tareas reales sin bloquear al equipo.

---

## Duración Estimada

| Fase | Duración |
|---|---|
| Configuración inicial | 1 día |
| Comprensión arquitectónica | 2 días |
| Dominio del negocio | 1 día |
| Primer ciclo real de desarrollo | 1 día |

Duración total estimada: **5 días laborables**.

---

# 2. Semana 1 — Roadmap General

| Día | Objetivo Principal |
|---|---|
| Día 1 | Configurar entorno y levantar el sistema local |
| Día 2 | Comprender arquitectura Backend/Frontend |
| Día 3 | Comprender dominio del negocio y CI/CD |
| Día 4 | Analizar épicas principales y flujos core |
| Día 5 | Completar flujo real de desarrollo y PR |

---

# 3. Día 1 — Configuración del Entorno y Ejecución Local

El objetivo del primer día es eliminar toda fricción técnica y permitir que el desarrollador pueda ejecutar el sistema de manera autónoma.

---

## 3.1 Instalación de Prerrequisitos

### Node.js

Instalar:

```bash
Node.js 20.x
```

Verificar:

```bash
node -v
```

---

### pnpm

Instalar la versión requerida:

```bash
npm install -g pnpm@10.33.0
```

Verificar:

```bash
pnpm -v
```

---

### Docker y Docker Compose

Instalar:

- Docker
- Docker Compose

En Linux verificar:

```bash
sudo systemctl status docker
```

Habilitar si es necesario:

```bash
sudo systemctl enable docker
sudo systemctl start docker
```

---

## 3.2 Inicialización del Monorepo

### Clonar repositorio

```bash
git clone <repositorio>
cd <repositorio>
```

---

### Instalar dependencias

Desde la raíz:

```bash
pnpm run install:all
```

---

## 3.3 Configuración de Base de Datos

El proyecto utiliza PostgreSQL mediante Docker.

---

### Levantar contenedor

```bash
docker-compose up -d
```

---

### Verificar contenedor

```bash
docker ps
```

---

### Base de Datos

Solicitar credenciales al líder técnico o acceder mediante el gestor de secretos del equipo.

---

## 3.4 Variables de Entorno y Prisma

### Crear archivo `.env`

Ubicación:

```text
backend/.env
```

---

### Generar cliente Prisma

```bash
pnpm --filter backend run prisma:generate
```

---

### Aplicar migraciones

```bash
pnpm --filter backend run prisma:migrate
```

---

## 3.5 Levantar Entorno Completo

Desde la raíz:

```bash
pnpm run dev
```

Esto ejecuta:

- frontend,
- backend,
- watchers,
- servicios concurrentes.

---

## Validaciones

Verificar:

- conexión a PostgreSQL,
- resolución de módulos,
- compilación TypeScript,
- ausencia de errores críticos.

---

## Hito del Día

El desarrollador debe tener:

- PostgreSQL funcionando,
- Prisma sincronizado,
- backend operativo,
- frontend operativo,
- y entorno completamente funcional.

---

# 4. Día 2 — Arquitectura Backend, Frontend y APIs

El objetivo es comprender la arquitectura técnica y navegar correctamente el monorepo.

---

## 4.1 Gestión de Credenciales y Seguridad

### Variables de Entorno

Solicitar acceso al gestor de contraseñas del equipo.

Nunca compartir:

- JWT secrets,
- API keys,
- credenciales de producción,
- DATABASE_URL reales.

---

### Revisar `.gitignore`

Analizar:

```text
/.gitignore
/frontend/.gitignore
/backend/.gitignore
```

---

## 4.2 Arquitectura del Backend

Ubicación principal:

```text
backend/src/modules/
```

---

### Patrón Arquitectónico

Cada módulo sigue:

```text
.routes.ts
.controller.ts
.service.ts
.repository.ts
```

---

### Responsabilidades

| Archivo | Responsabilidad |
|---|---|
| routes | Endpoints y middlewares |
| controller | HTTP Request/Response |
| service | Lógica de negocio |
| repository | Acceso a datos |

---

### Prisma ORM

Archivo principal:

```text
backend/prisma/schema.prisma
```

Explorar relaciones y entidades.

---

### Prisma Studio

```bash
npx prisma studio
```

---

## 4.3 Arquitectura del Frontend

El frontend utiliza:

- Next.js App Router,
- React,
- TypeScript.

---

### Rutas

Ubicación:

```text
frontend/src/app/
```

---

### Componentes

Ubicación:

```text
frontend/src/components/
```

Categorías:

- layout/,
- ui/,
- filters/,
- map/,
- forms/.

---

### Servicios HTTP

Ubicación:

```text
frontend/src/services/
```

Ejemplos:

- api.ts
- properties.service.ts

---

### Hooks

Ubicación:

```text
frontend/src/hooks/
```

Ejemplos:

- useProperties.ts
- useFilterLogic.ts

---

## 4.4 Flujo de una Petición

Ejercicio obligatorio:

1. Buscar cómo se solicita un inmueble desde frontend.
2. Identificar el servicio HTTP utilizado.
3. Encontrar la ruta en backend.
4. Seguir flujo:
   - route
   - controller
   - service
   - repository

---

## Hito del Día

El desarrollador debe comprender:

- la arquitectura del monorepo,
- el patrón Backend,
- el App Router,
- Prisma,
- y el flujo completo de una petición.

---

# 5. Día 3 — Dominio del Negocio, Base de Datos y CI/CD

## 5.1 Modelo de Datos Relacional

Analizar:

```text
backend/prisma/schema.prisma
```

Identificar:

- usuarios,
- publicaciones,
- transacciones,
- planes,
- notificaciones.

---

### Restricción Crítica

Nunca ejecutar:

```bash
prisma migrate dev
```

contra:

- staging,
- producción.

---

## 5.2 Flujos Core del Backend

### Publicaciones

Revisar:

```text
backend/src/modules/publicacion/
backend/src/modules/publicaciones/
```

---

### Pagos y Monetización

Revisar:

```text
backend/src/modules/plans/
backend/src/modules/transacciones/
```

---

### Seguridad

Revisar:

```text
backend/src/modules/security/
backend/src/middleware/auth.middleware.ts
```

---

## 5.3 Integración Continua (CI/CD)

### GitHub Actions

Analizar:

```text
.github/workflows/CI.yml
.github/workflows/api-test.yml
```

---

### Validaciones Automáticas

El CI ejecuta:

- lint,
- TypeScript check,
- tests,
- build.

---

## 5.4 Testing Manual de APIs

Herramientas recomendadas:

- Postman,
- Insomnia,
- Thunder Client.

---

### Pruebas `.http`

Ejemplo:

```text
backend/src/modules/perfil/historial.http
```

---

### Regla de Seguridad

Solo usar:

- dummy data,
- credenciales ficticias,
- tokens temporales.

---

## Hito del Día

El desarrollador debe comprender:

- dominio del negocio,
- estructura relacional,
- CI/CD,
- flujos críticos,
- y validaciones automáticas.

---

# 6. Día 4 — Épicas Core y Flujos del Sistema

## 6.1 Autenticación y Perfil

### Flujo

- login,
- OAuth,
- JWT,
- sesiones,
- 2FA.

---

### Frontend

```text
frontend/src/app/auth/
frontend/src/app/profile/
```

---

### Backend

```text
backend/src/modules/auth/
backend/src/modules/perfil/
```

---

### Ejercicio

Seguir el flujo completo:

```text
Google OAuth → JWT → Cliente
```

---

## 6.2 Ciclo de Vida de una Publicación

### Flujo

```text
Creación → Multimedia → Publicación → Visualización
```

---

### Frontend

```text
frontend/src/app/registro-inmueble/
frontend/src/app/detalle-propiedad/
```

---

### Backend

```text
backend/src/modules/registro-publicacion/
backend/src/modules/multimedia/
```

---

## 6.3 Motor de Búsqueda Geoespacial

### Frontend

Analizar:

```text
frontend/src/components/filters/
frontend/src/hooks/useFilterLogic.ts
MapView.tsx
```

---

### Backend

Analizar:

```text
backend/src/modules/properties/
backend/src/modules/locations/
```

---

## 6.4 Sistema de Pagos y Suscripciones

### Flujo

```text
Plan → Orden → Pago → Validación → Activación
```

---

### Frontend

```text
frontend/src/app/pago/
frontend/src/app/api/transacciones/
```

---

### Backend

```text
backend/src/modules/transacciones/
backend/src/modules/LimiteSuscripcion/
```

---

## 6.5 Sistema de Notificaciones

### Arquitectura

- SSE,
- Email,
- WhatsApp,
- eventos internos.

---

### Frontend

```text
frontend/src/hooks/useNotifications.ts
frontend/src/app/notificaciones/
```

---

### Backend

```text
backend/src/modules/notificaciones/
```

---

## 6.6 Ejercicio de Síntesis

Construir un diagrama del flujo completo:

```text
USER publica inmueble
→ paga suscripción
→ VISITOR encuentra propiedad
→ recomendaciones
→ notificación WhatsApp
```

Herramientas sugeridas:

- Excalidraw,
- draw.io,
- Miro.

---

## Hito del Día

El desarrollador debe poder explicar:

- el viaje completo de los datos,
- las épicas principales,
- y la interacción Backend/Frontend.

---

# 7. Día 5 — Flujo de Trabajo, QA y Primera Tarea

## 7.1 Configuración Final del Entorno

### Extensiones VS Code

Instalar:

- REST Client
- Prisma
- GitLens
- ESLint

---

### Validaciones

```bash
pnpm run lint
pnpm tsc --noEmit
```

---

## 7.2 Comprender el Sprint Activo

### Revisar

- tablero,
- ceremonias,
- PRs anteriores,
- criterios de aceptación.

---

## 7.3 PR de Práctica

### Crear rama

```bash
git checkout -b chore/onboarding-tu-nombre
```

---

### Commit

```bash
git commit -m "docs: notas de onboarding semana 1"
```

---

### Verificar CI

Validar:

- lint,
- TypeScript,
- build,
- GitHub Actions.

---

## 7.4 Good First Issue

### Flujo esperado

```text
Rama → Desarrollo → Commits → PR → Review → Merge
```

---

### Reglas

- commits pequeños,
- Conventional Commits,
- descripción clara,
- PR hacia develop.

---

## Hito del Día

El desarrollador completa:

- primer PR,
- primer flujo CI,
- primera tarea real.

---

# 8. Anexo A — Política de Seguridad

## Gestión de Secretos

Prohibido:

- subir `.env`,
- compartir credenciales,
- exponer tokens.

---

## Datos de Prueba

Solo usar:

- dummy data,
- usuarios ficticios,
- credenciales temporales.

---

## Entornos

Nunca apuntar el entorno local a:

- producción,
- staging.

---

# 9. Anexo B — Variables de Entorno

## backend/.env

### Variables Obligatorias

```env
DATABASE_URL=
JWT_SECRET=
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
DISCORD_CLIENT_ID=
DISCORD_CLIENT_SECRET=
FACEBOOK_CLIENT_ID=
FACEBOOK_CLIENT_SECRET=
EMAIL_USER=
EMAIL_PASSWORD=
ADMIN_EMAIL=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

---

### Variables Opcionales

```env
GOOGLE_CALLBACK_URL=
DISCORD_CALLBACK_URL=
FACEBOOK_CALLBACK_URL=
FRONTEND_URL=
EVOLUTION_API_URL=
EVOLUTION_API_KEY=
EVOLUTION_INSTANCE=
CLOUDINARY_MULTIMEDIA_FOLDER=
```

---

## frontend/.env.local

```env
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

# 10. Anexo C — Puertos y URLs de Desarrollo Local

| Servicio | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:5000 |
| Prisma Studio | http://localhost:5555 |
| PostgreSQL | localhost:5432 |

---

# 11. Anexo D — Arquitectura Real del Backend

## Estructuras Existentes

| Ruta | Descripción |
|---|---|
| backend/src/api/ | Arquitectura legacy |
| backend/src/controllers/ | Arquitectura intermedia |
| backend/src/modules/ | Arquitectura modular objetivo |

---

## Servicios Compartidos

```text
backend/src/lib/
```

---

## Middlewares

```text
backend/src/middleware/
```

---

## Jobs

```text
backend/src/jobs/
```

---

## Regla Arquitectónica

Todo código nuevo debe implementarse en:

```text
backend/src/modules/
```

---

# 12. Anexo E — Rutas Principales del Frontend

| Ruta | Descripción |
|---|---|
| / | Homepage |
| /busqueda/ | Búsqueda textual |
| /busqueda_mapa/ | Mapa interactivo |
| /detalle-propiedad/[id]/ | Detalle inmueble |
| /registro-inmueble/ | Alta de inmueble |
| /profile/ | Perfil |
| /pago/ | Pasarela |
| /notificaciones/ | SSE |
| /admin/ | Administración |

---

## API Routes (BFF)

Ubicación:

```text
frontend/src/app/api/
```

---

### Endpoints principales

- `/api/transacciones/`
- `/api/recomendaciones/`
- `/api/inmuebles/recomendados/`
- `/api/telemetria/`

---

# 13. Anexo F — Convenciones Git y Flujo de Trabajo

## Estructura de Ramas

| Rama | Uso |
|---|---|
| main | Producción |
| develop | Integración |
| feature/* | Nuevas funcionalidades |
| fix/* | Corrección de bugs |
| chore/* | Tareas internas |

---

## Conventional Commits

| Prefijo | Uso |
|---|---|
| feat: | Nueva funcionalidad |
| fix: | Corrección |
| chore: | Mantenimiento |
| refactor: | Refactor |
| docs: | Documentación |
| test: | Testing |

---

## Reglas de Pull Request

- PR siempre hacia `develop`
- CI obligatorio
- mínimo una aprobación
- commits pequeños
- descripción clara

---

# 14. Anexo G — Infraestructura y Deployment

## Frontend

Infraestructura:

```text
Vercel
```

Deploy automático desde:

```text
main
```

---

## Backend

Infraestructura:

```text
Railway
```

Runtime:

```text
Bun
```

---

## Base de Datos

Infraestructura:

```text
Railway PostgreSQL
```

---

## Prisma

Archivo crítico:

```text
backend/prisma.config.js
```

No modificar sin validación técnica.

---

## CI/CD

Workflows:

```text
.github/workflows/CI.yml
.github/workflows/api-test.yml
```

---

## Scripts de Utilidad

### Chaos Monkey

```bash
pnpm run lab:chaos
```

---

### Monitor API

```bash
node backend/scripts/monitor.js
```

---

### Prisma Studio

```bash
npx prisma studio
```

---

### Archivos `.http`

Compatibles con:

- REST Client,
- VS Code.

---

*PropBol — Documento interno para onboarding técnico de desarrolladores.*