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