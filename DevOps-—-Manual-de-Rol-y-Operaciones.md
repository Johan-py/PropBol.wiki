# DevOpsCore — Manual de Rol y Operaciones

> **Guía para Equipos DevOps en Talleres de Ingeniería de Software**  
> Versión 1.1 — Basado en piloto exitoso (Sprint 1 · Sprint 2 · Sprint 3)  
> Clasificación: Uso interno del equipo DevOpsCore

---

# Tabla de Contenidos

1. [Propósito y Filosofía del Equipo DevOpsCore](#1-propósito-y-filosofía-del-equipo-devopscore)
2. [Contexto del Piloto y Resultados](#2-contexto-del-piloto-y-resultados)
3. [Estructura del Equipo DevOpsCore](#3-estructura-del-equipo-devopscore)
4. [Operaciones por Sprint](#4-operaciones-por-sprint)
5. [Estándares que DevOpsCore Debe Hacer Cumplir](#5-estándares-que-devopscore-debe-hacer-cumplir)
6. [Auditorías y Seguridad](#6-auditorías-y-seguridad)
7. [loreRepo — Sistema de Seguimiento y Scoring](#7-lorerepo--sistema-de-seguimiento-y-scoring)
8. [Escalamiento y Comunicación](#8-escalamiento-y-comunicación)
9. [Onboarding para Nuevos Integrantes DevOpsCore](#9-onboarding-para-nuevos-integrantes-devopscore)
10. [Glosario](#10-glosario)
11. [Arquitectura Técnica de loreRepo](#11-arquitectura-técnica-de-lorerepo)
12. [Control de Versiones del Documento](#12-control-de-versiones-del-documento)

---

# 1. Propósito y Filosofía del Equipo DevOpsCore

El equipo DevOpsCore nació como respuesta a un desafío estructural real: coordinar hasta 70 desarrolladores distribuidos en múltiples equipos Scrum, con niveles heterogéneos de madurez técnica y cultural.

La misión del equipo no es desarrollar funcionalidades por los demás equipos, sino:

> Crear las condiciones para que el trabajo fluya sin fricción.

---

## 1.1 Misión

Promover, instalar y custodiar la cultura DevOps en todos los equipos de desarrollo, asegurando:

- pipelines CI/CD funcionales,
- integración continua estable,
- estándares de calidad homogéneos,
- y soporte técnico operativo.

---

## 1.2 Principios Rectores

### Soporte activo, no policía

DevOpsCore desbloquea equipos y acompaña procesos. El score existe para mejorar, no para castigar.

### Cultura sobre herramientas

Pipelines, scripts y dashboards son medios. El objetivo real es internalizar buenas prácticas.

### Visibilidad radical

Todo lo que ocurre en el repositorio debe ser visible, medible y reportable.

### Temporalidad por diseño

DevOpsCore debe volverse innecesario. Su éxito se mide por qué tan rápido los equipos alcanzan autonomía.

---

## 1.3 Condición de Disolución

El equipo DevOpsCore deja de existir como entidad separada cuando todos los equipos adoptan plenamente la cultura DevOps.

En ese punto:

- pipelines,
- revisiones,
- calidad,
- integración,
- y prácticas CI/CD

son mantenidas naturalmente por los propios equipos.

---

> ⚠️ **REGLA DE ORO**  
> Nunca hagas por un equipo lo que ese equipo puede aprender a hacer solo.  
> Enseña, acompaña y desbloquea — pero no sustituyas.

---

# 2. Contexto del Piloto y Resultados

## 2.1 Estructura General del Taller

| Elemento | Detalle |
|---|---|
| Equipos de desarrollo | 14 equipos de 10 personas |
| Total de desarrolladores | 140 personas |
| Proyectos activos | 2 proyectos |
| Equipos por proyecto | 7 equipos |
| Roles por equipo | Lead, Cheer Lead, Scrum Master + Q |
| Product Owner | 1 PO compartido |
| Nivel Git inicial | 18/70 básico · 1 profesional |

---

## 2.2 Resultados del Piloto

| Métrica | Sprint 1 | Sprint 2 | Reducción |
|---|---|---|---|
| Incidentes totales | 115 | 53 | 54% |
| Incidentes Git | 87 | 9 | 89.6% |
| Otros incidentes | 28 | 44 | — |

---

## 2.3 Resultado Operacional

El piloto fue declarado exitoso por el Product Owner debido a:

- reducción drástica de incidentes Git,
- estabilización del flujo de integración,
- adopción acelerada de Conventional Commits,
- mejora en trazabilidad,
- reducción de merges conflictivos,
- y aumento de visibilidad operativa.

---

# 3. Estructura del Equipo DevOpsCore

El equipo DevOpsCore opera con roles especializados.

---

## 3.1 DevOps Lead

### Responsabilidades

- Definir planning DevOps del sprint.
- Mantener pipelines CI/CD.
- Coordinar loreRepo.
- Resolver incidentes críticos.
- Liderar auditorías.
- Presentar estado DevOps en Sprint Review.

### Perfil

- Git avanzado.
- CI/CD profesional.
- Comunicación técnica.
- Visión organizacional.

---

## 3.2 Database Administrator (DBA)

### Responsabilidades

- Garantizar disponibilidad de DB.
- Gestionar migraciones.
- Mantener integridad referencial.
- Revisar cambios estructurales.

### Perfil

- SQL/NoSQL intermedio-avanzado.
- Gestión de migraciones.
- Resolución rápida de bloqueos.

---

## 3.3 Monitor del Repositorio

### Responsabilidades

- Supervisar Pull Requests.
- Detectar merges riesgosos.
- Gestionar incidentes de integración.
- Mantener registro de incidentes.

### Perfil

- Git sólido.
- Revisión de código.
- Resolución de conflictos.

---

# 4. Operaciones por Sprint

---

## 4.1 Inicio del Sprint

### Actividades obligatorias

1. Publicar planning DevOps.
2. Verificar pipelines.
3. Validar branching strategy.
4. Publicar esquema DB.
5. Configurar loreRepo.
6. Reforzar estándares de commits.

---

## 4.2 Durante el Sprint

### Soporte Activo

- Resolver bloqueos críticos.
- Monitorear PRs.
- Supervisar pipelines.
- Validar migraciones.
- Revisar dashboards loreRepo.

---

## 4.3 Hitos Críticos

### 🔒 Code Freeze

No se aceptan nuevas funcionalidades.

Solo:

- hotfixes,
- correcciones críticas,
- cambios autorizados.

---

### 🧪 QA Test Run

El build congelado entra en validación QA.

---

### 📊 Sprint Review

DevOpsCore presenta:

- author_report,
- sprint_report,
- devops_report.

---

# 5. Estándares que DevOpsCore Debe Hacer Cumplir

---

## 5.1 Conventional Commits

| Prefijo | Uso |
|---|---|
| feat: | Nueva funcionalidad |
| fix: | Corrección de bug |
| docs: | Documentación |
| refactor: | Refactorización |
| test: | Pruebas |
| chore: | Mantenimiento |
| ci: | CI/CD |

---

### Ejemplo válido

```bash
feat: agregar autenticación JWT
```

### Ejemplo inválido

```bash
update
cambios
fix
```

---

## 5.2 Estrategia de Branching

```text
main
 └── develop
      ├── feature/*
      └── hotfix/*
```

---

## Reglas

- `main` protegida.
- PR obligatorio.
- Prohibido trabajar directo sobre producción.
- Feature branch obligatoria.

---

## 5.3 Flujo Pull Request

1. Crear feature branch.
2. Desarrollar cambios.
3. Abrir PR.
4. Ejecutar pipeline.
5. Revisar código.
6. Merge.
7. Eliminar rama.

---

## 5.4 Pipeline CI/CD Mínimo

```text
Push / PR
   ↓
Lint
   ↓
Build
   ↓
Tests
   ↓
Deploy Staging
   ↓
Deploy Producción
```

---

# 6. Auditorías y Seguridad

---

## 6.1 Tipos de Auditoría

| Tipo | Trigger | Output |
|---|---|---|
| Pentesting | Riesgo de seguridad | Reporte vulnerabilidades |
| Auditoría técnica | Deuda técnica | Plan remediación |
| QA + Security | Pre-review | Validación build |

---

## 6.2 Protocolo ante Incidente Crítico

```text
1. Detectar
2. Contener
3. Comunicar
4. Resolver
5. Postmortem
```

---

## Regla Operacional

Todo incidente crítico debe tener:

- causa raíz,
- impacto,
- remediación,
- contramedidas futuras.

---

# 7. loreRepo — Sistema de Seguimiento y Scoring

loreRepo es el sistema analítico desarrollado por DevOpsCore para medir salud operativa, trazabilidad y calidad de integración.

Repositorio oficial:

https://github.com/Johan-py/loreRepo

---

## 7.1 Objetivo de loreRepo

loreRepo busca medir:

- estabilidad,
- consistencia,
- trazabilidad,
- disciplina de integración,
- y madurez DevOps.

No mide productividad bruta.

---

## 7.2 Qué Analiza loreRepo

| Dimensión | Indicadores |
|---|---|
| Commits | Volumen, frecuencia |
| Mensajes | Conventional Commits |
| PRs | Tiempo revisión, merges |
| Pipeline | Builds exitosos |
| Temporalidad | Distribución trabajo |
| Lead Time | Velocidad integración |
| Incidentes | Reverts, bloqueos |

---

## 7.3 Escala de Scoring

| Nivel | Score |
|---|---|
| 🟢 Excelente | 90–100 |
| 🔵 Bueno | 75–89 |
| 🟡 Regular | 50–74 |
| 🔴 Crítico | <50 |

---

## 7.4 author_report — Reporte de Consistencia Individual

El `author_report` evalúa la consistencia técnica individual usando señales reales del repositorio.

---

### Modelo de Evaluación

| Dimensión | Peso |
|---|---|
| Commits | 12% |
| Mensajes | 21% |
| Tamaño | 10% |
| Impacto | 12% |
| Temporal | 12% |
| Pipeline | 21% |
| Lead Time | 15% |
| Reverts | 7% |

---

### Qué Evalúa

#### Commits

Frecuencia saludable de integración.

#### Mensajes

Uso correcto de Conventional Commits.

#### Tamaño

Consistencia del tamaño de cambios.

#### Impacto

Peso técnico de archivos modificados.

#### Temporal

Distribución uniforme durante el sprint.

#### Pipeline

Estabilidad de integración CI/CD.

#### Lead Time

Tiempo desde commit hasta integración.

#### Reverts

Penalización por rollbacks.

---

## 7.5 Ejemplo Real de author_report

```text
Top Contributors

#1 Oscar Tarque Guzmán
Score: 94.6/100
Commits: 24
Pipeline: 100
Lead Time: 100

#2 Vladimir Camacho Cabrera
Score: 93.7/100
Commits: 231
Pipeline: 100

#3 Jhoel Andrés Zeballos Romero
Score: 88.7/100
Pipeline: 99
```

---

## 7.6 sprint_report — Informe Ejecutivo del Sprint

El `sprint_report` consolida el estado global del sprint.

---

### Indicadores Globales

| Indicador | Score |
|---|---|
| Salud Sprint | 66 |
| Calidad Código | 55 |
| Consistencia | 71 |
| Regularidad | 54 |
| Trazabilidad | 79 |
| Integración | 69 |

---

### Alertas Automáticas

#### Pipeline Inestable

Detecta colaboradores con CI/CD deficiente.

#### Trabajo Concentrado

Detecta commits agrupados al final.

#### Trazabilidad Deficiente

Detecta mal uso de Conventional Commits.

---

## 7.7 devops_report — Informe Operacional DevOpsCore

El `devops_report` documenta el trabajo del propio equipo DevOpsCore.

---

### Áreas Registradas

| Área | Ejemplos |
|---|---|
| CI/CD | Pipelines |
| Soporte | Bloqueos |
| Capacitación | Git/GitHub |
| DBA | Migraciones |
| Monitoreo | PRs |
| Infraestructura | Deploys |

---

### Principio

> DevOpsCore también es auditable.

---

# 8. Escalamiento y Comunicación

---

## 8.1 Cadena de Escalamiento

| Situación | Destino | Tiempo |
|---|---|---|
| Incidente crítico | PO + Docente | 15 min |
| Equipo crítico | PO | Antes siguiente sprint |
| Bloqueo mayor | PO + Docente | 24h |

---

## 8.2 Comunicación con Equipos

- DevOpsCore explica.
- DevOpsCore acompaña.
- DevOpsCore documenta.
- DevOpsCore no reemplaza equipos.

---

# 9. Onboarding para Nuevos Integrantes DevOpsCore

---

## 9.1 Checklist

- Leer documentación.
- Revisar loreRepo.
- Acceder pipelines.
- Leer sprint reports.
- Revisar CI/CD.

---

## 9.2 Habilidades Mínimas

| Área | Nivel |
|---|---|
| Git | Intermedio-avanzado |
| CI/CD | Intermedio |
| DB | Intermedio |
| Comunicación | Alta |

---

## 9.3 Lo que NO es DevOpsCore

- No desarrolla features.
- No reemplaza equipos.
- No es policía.
- No es permanente.

---

# 10. Glosario

| Término | Definición |
|---|---|
| CI/CD | Integración y despliegue continuo |
| Code Freeze | Congelamiento previo QA |
| Pipeline | Flujo automatizado |
| PR | Pull Request |
| Lead Time | Tiempo integración |
| Postmortem | Análisis incidente |
| Hotfix | Corrección urgente |

---

# 11. Arquitectura Técnica de loreRepo

---

## Componentes Principales

### Ingesta Git

Extracción de:

- commits,
- merges,
- branches,
- autores,
- timestamps.

---

### Parsing Semántico

Clasificación automática de:

- Conventional Commits,
- reverts,
- hotfixes,
- merges.

---

### Motor de Scoring

Calcula:

- consistencia,
- trazabilidad,
- estabilidad,
- regularidad temporal,
- lead time.

---

### Correlación CI/CD

Integra información de:

- builds,
- tests,
- pipelines,
- deploys.

---

### Generador de Reportes

Produce:

- author_report,
- sprint_report,
- devops_report.

---

## Filosofía Arquitectónica

> El repositorio refleja el comportamiento técnico real del equipo.

---

# 12. Control de Versiones del Documento

| Versión | Fecha | Autor | Cambios |
|---|---|---|---|
| 1.0 | Sprint 2 | DevOps Lead | Versión inicial |
| 1.1 | Sprint 3 | DevOpsCore | Integración loreRepo y sistema analítico |

---

*DevOpsCore — Documento interno para fines académicos y organizacionales.*