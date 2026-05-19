<!-- obsidian --><h1 data-heading="DevOpsCore — Manual de Rol y Operaciones">DevOpsCore — Manual de Rol y Operaciones</h1>
<blockquote>
<p><strong>Guía para Equipos DevOps en Talleres de Ingeniería de Software</strong> Versión 1.0 | Basado en piloto exitoso — Sprint 1 &#x26; Sprint 2 &#x26; Sprint 3 <em>Clasificación: Uso interno del equipo DevOps</em></p>
</blockquote>
<hr>
<h2 data-heading="Tabla de Contenidos">Tabla de Contenidos</h2>
<ol>
<li><a href="#1-propósito-y-filosofía-del-equipo-devopscore" data-href="#1-propósito-y-filosofía-del-equipo-devopscore" class="internal-link">Propósito y Filosofía</a></li>
<li><a href="#2-contexto-del-piloto-y-resultados" data-href="#2-contexto-del-piloto-y-resultados" class="internal-link">Contexto del Piloto y Resultados</a></li>
<li><a href="#3-estructura-del-equipo-devopscore" data-href="#3-estructura-del-equipo-devopscore" class="internal-link">Estructura del Equipo DevOpsCore</a></li>
<li><a href="#4-operaciones-por-sprint" data-href="#4-operaciones-por-sprint" class="internal-link">Operaciones por Sprint</a></li>
<li><a href="#5-estándares-que-devopscore-debe-hacer-cumplir" data-href="#5-estándares-que-devopscore-debe-hacer-cumplir" class="internal-link">Estándares que DevOpsCore Debe Hacer Cumplir</a></li>
<li><a href="#6-auditorías-y-seguridad" data-href="#6-auditorías-y-seguridad" class="internal-link">Auditorías y Seguridad</a></li>
<li><a href="https://github.com/Johan-py/loreRepo" class="external-link" target="_blank" rel="noopener nofollow" aria-label="https://github.com/Johan-py/loreRepo" data-tooltip-position="top">loreRepo — Sistema de Seguimiento y Scoring</a></li>
<li><a href="#8-escalamiento-y-comunicación" data-href="#8-escalamiento-y-comunicación" class="internal-link">Escalamiento y Comunicación</a></li>
<li><a href="#9-onboarding-para-nuevos-integrantes-devopscore" data-href="#9-onboarding-para-nuevos-integrantes-devopscore" class="internal-link">Onboarding para Nuevos Integrantes</a></li>
<li><a href="#10-glosario" data-href="#10-glosario" class="internal-link">Glosario</a></li>
<li><a href="#11-control-de-versiones-del-documento" data-href="#11-control-de-versiones-del-documento" class="internal-link">Control de Versiones del Documento</a></li>
</ol>
<hr>
<h2 data-heading="1. Propósito y Filosofía del Equipo DevOpsCore">1. Propósito y Filosofía del Equipo DevOpsCore</h2>
<p>El equipo DevOpsCore nació como respuesta a un desafío estructural real: coordinar hasta 70 desarrolladores distribuidos en múltiples equipos Scrum, con niveles muy heterogéneos de madurez técnica y cultural. Su misión no es ejecutar el trabajo de los demás equipos, sino <strong>crear las condiciones para que ese trabajo fluya sin fricción</strong>.</p>
<h3 data-heading="1.1 Misión">1.1 Misión</h3>
<p>Promover, instalar y custodiar la cultura DevOps en todos los equipos de desarrollo, asegurando que el pipeline de integración continua funcione, que los estándares de calidad se cumplan y que ningún equipo quede bloqueado por razones técnicas u organizacionales que estén dentro del alcance DevOps.</p>
<h3 data-heading="1.2 Principios Rectores">1.2 Principios Rectores</h3>
<ul>
<li><strong>Soporte activo, no policía:</strong> el equipo DevOpsCore desbloquea, no sanciona. El score sirve para mejorar, no para castigar.</li>
<li><strong>Cultura sobre herramientas:</strong> las pipelines y scripts son medios. El objetivo real es que cada desarrollador internalice las buenas prácticas hasta que ya no necesite tutela.</li>
<li><strong>Visibilidad radical:</strong> todo lo que ocurre en el repositorio es visible, medible y reportable. La opacidad es el enemigo de la mejora.</li>
<li><strong>Temporalidad por diseño:</strong> el equipo DevOpsCore debe volverse innecesario. Su éxito se mide por qué tan rápido los demás equipos lo hacen obsoleto.</li>
</ul>
<h3 data-heading="1.3 Condición de Disolución">1.3 Condición de Disolución</h3>
<p>El equipo DevOpsCore <strong>deja de existir</strong> como entidad separada una vez que la cultura DevOps haya sido adoptada al 100% por todos los equipos. En ese punto, sus integrantes se incorporan a los equipos de desarrollo como miembros senior con perfil de infraestructura y calidad.</p>
<blockquote>
<p>⚠️ <strong>REGLA DE ORO</strong> Nunca hagas por un equipo lo que ese equipo puede aprender a hacer solo. <strong>Enseña, acompaña, desbloquea — pero no sustituyas.</strong></p>
</blockquote>
<hr>
<h2 data-heading="2. Contexto del Piloto y Resultados">2. Contexto del Piloto y Resultados</h2>
<p>El equipo DevOpsCore fue activado como piloto durante un taller de Ingeniería de Software con la siguiente estructura organizacional:</p>
<h3 data-heading="2.1 Estructura General del Taller">2.1 Estructura General del Taller</h3>

Elemento | Detalle
-- | --
Equipos de desarrollo | 14 equipos de 10 personas c/u
Total de desarrolladores | 140 personas (70 por proyecto)
Proyectos activos | 2 proyectos (7 equipos cada uno)
Roles por equipo | Lead, Cheer Lead, Scrum Master + equipo de Q
Product Owner | 1 PO para los 14 equipos
Nivel de Git al inicio | 18/70 conocimiento básico; 1 nivel profesional


<hr>
<p><em>Este documento es propiedad del equipo DevOpsCore. Su reproducción para fines académicos está permitida citando la fuente.</em></p># DevOpsCore — Manual de Rol y Operaciones

> **Guía para Equipos DevOps en Talleres de Ingeniería de Software** Versión 1.0 | Basado en piloto exitoso — Sprint 1 & Sprint 2 & Sprint 3 _Clasificación: Uso interno del equipo DevOps_

---

## Tabla de Contenidos

1. [[Propósito y Filosofía](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#1-prop%C3%B3sito-y-filosof%C3%ADa-del-equipo-devopscore)](#1-propósito-y-filosofía-del-equipo-devopscore)
2. [[Contexto del Piloto y Resultados](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#2-contexto-del-piloto-y-resultados)](#2-contexto-del-piloto-y-resultados)
3. [[Estructura del Equipo DevOpsCore](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#3-estructura-del-equipo-devopscore)](#3-estructura-del-equipo-devopscore)
4. [[Operaciones por Sprint](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#4-operaciones-por-sprint)](#4-operaciones-por-sprint)
5. [[Estándares que DevOpsCore Debe Hacer Cumplir](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#5-est%C3%A1ndares-que-devopscore-debe-hacer-cumplir)](#5-estándares-que-devopscore-debe-hacer-cumplir)
6. [[Auditorías y Seguridad](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#6-auditor%C3%ADas-y-seguridad)](#6-auditorías-y-seguridad)
7. [[loreRepo — Sistema de Seguimiento y Scoring](https://github.com/Johan-py/loreRepo)](https://github.com/Johan-py/loreRepo)
8. [[Escalamiento y Comunicación](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#8-escalamiento-y-comunicaci%C3%B3n)](#8-escalamiento-y-comunicación)
9. [[Onboarding para Nuevos Integrantes](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#9-onboarding-para-nuevos-integrantes-devopscore)](#9-onboarding-para-nuevos-integrantes-devopscore)
10. [[Glosario](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#10-glosario)](#10-glosario)
11. [[Control de Versiones del Documento](https://github.com/Johan-py/PropBol/wiki/DevOps-%E2%80%94-Manual-de-Rol-y-Operaciones/_edit#11-control-de-versiones-del-documento)](#11-control-de-versiones-del-documento)

---

## 1. Propósito y Filosofía del Equipo DevOpsCore

El equipo DevOpsCore nació como respuesta a un desafío estructural real: coordinar hasta 70 desarrolladores distribuidos en múltiples equipos Scrum, con niveles muy heterogéneos de madurez técnica y cultural. Su misión no es ejecutar el trabajo de los demás equipos, sino **crear las condiciones para que ese trabajo fluya sin fricción**.

### 1.1 Misión

Promover, instalar y custodiar la cultura DevOps en todos los equipos de desarrollo, asegurando que el pipeline de integración continua funcione, que los estándares de calidad se cumplan y que ningún equipo quede bloqueado por razones técnicas u organizacionales que estén dentro del alcance DevOps.

### 1.2 Principios Rectores

- **Soporte activo, no policía:** el equipo DevOpsCore desbloquea, no sanciona. El score sirve para mejorar, no para castigar.
- **Cultura sobre herramientas:** las pipelines y scripts son medios. El objetivo real es que cada desarrollador internalice las buenas prácticas hasta que ya no necesite tutela.
- **Visibilidad radical:** todo lo que ocurre en el repositorio es visible, medible y reportable. La opacidad es el enemigo de la mejora.
- **Temporalidad por diseño:** el equipo DevOpsCore debe volverse innecesario. Su éxito se mide por qué tan rápido los demás equipos lo hacen obsoleto.

### 1.3 Condición de Disolución

El equipo DevOpsCore **deja de existir** como entidad separada una vez que la cultura DevOps haya sido adoptada al 100% por todos los equipos. En ese punto, sus integrantes se incorporan a los equipos de desarrollo como miembros senior con perfil de infraestructura y calidad.

> ⚠️ **REGLA DE ORO** Nunca hagas por un equipo lo que ese equipo puede aprender a hacer solo. **Enseña, acompaña, desbloquea — pero no sustituyas.**

---

## 2. Contexto del Piloto y Resultados

El equipo DevOpsCore fue activado como piloto durante un taller de Ingeniería de Software con la siguiente estructura organizacional:

### 2.1 Estructura General del Taller

|Elemento|Detalle|
|---|---|
|Equipos de desarrollo|14 equipos de 10 personas c/u|
|Total de desarrolladores|140 personas (70 por proyecto)|
|Proyectos activos|2 proyectos (7 equipos cada uno)|
|Roles por equipo|Lead, Cheer Lead, Scrum Master + equipo de Q|
|Product Owner|1 PO para los 14 equipos|
|Nivel de Git al inicio|18/70 conocimiento básico; 1 nivel profesional|

### 2.2 Resultados del Piloto — Reducción de Incidentes

La intervención del equipo DevOpsCore produjo resultados medibles entre el Sprint 1 y el Sprint 2:

|Métrica|Sprint 1|Sprint 2|Reducción|
|---|---|---|---|
|**Total de incidentes**|115|53|**54%**|
|Incidentes relacionados a Git|87|9|**89.6%**|
|Otros incidentes|28|44|—|

El piloto fue declarado **exitoso** por el Product Owner.

---

## 3. Estructura del Equipo DevOpsCore

En su versión piloto, el equipo DevOpsCore operó con **3 roles especializados** que responden directamente al PO y a la docente, y son corresponsables de la presentación del Sprint Review.

---

### 3.1 DevOps Lead

`ROL PRINCIPAL · Líder del equipo DevOpsCore`

#### Responsabilidades

- Establecer y comunicar el **planning DevOps** al inicio de cada sprint (code freeze, QA run, fechas críticas).
- Definir y hacer cumplir los estándares de trabajo: convenciones de commits, estrategia de branching, flujo de PRs.
- Configurar y mantener los **pipelines CI/CD** del repositorio de deploy.
- Resolver incidentes críticos que bloqueen a uno o más equipos.
- Administrar el programa **loreRepo** y coordinar la generación de los 3 informes por sprint.
- Liderar la presentación del estado DevOps en el **Sprint Review**.
- Coordinar auditorías de pentesting, QA y seguridad cuando sea necesario.

#### Perfil Requerido

- Dominio profesional de Git (branching, merge strategies, rebase, resolución de conflictos).
- Experiencia con CI/CD (GitHub Actions, Jenkins, GitLab CI o equivalente).
- Capacidad de comunicación técnica clara hacia perfiles de todos los niveles.
- Visión organizacional: entender el impacto de decisiones técnicas en el flujo de trabajo de 70+ personas.

---

### 3.2 Database Administrator (DBA)

`ROL · Administrador de Base de Datos`

#### Responsabilidades

- Garantizar la **disponibilidad continua** de la base de datos durante el sprint.
- Agilizar la incorporación de nuevas tablas por sprint, manteniendo la integridad referencial y los estándares de nomenclatura.
- Publicar y actualizar el **esquema de DB compartido** (migrations, ERD) al inicio de cada sprint.
- Validar que ninguna PR de desarrollo introduzca cambios de DB no autorizados o mal estructurados.
- Ser el **punto de contacto único** para cualquier duda o incidente relacionado con la base de datos.

#### Perfil Requerido

- Dominio del motor de base de datos utilizado en el proyecto (SQL o NoSQL según corresponda).
- Comprensión de patrones de migración y versionado de esquemas.
- Capacidad de turnaround rápido: **desbloquear en minutos, no en horas**.

---

### 3.3 Monitor del Repositorio

`ROL · Guardia de Producción`

#### Responsabilidades

- Vigilar en tiempo real las **Pull Requests** que lleguen a las ramas de producción y staging.
- Detectar y reportar PRs problemáticas: sin revisión, con conflictos no resueltos, que violen estándares de commits, o que rompan el build.
- Establecer **contramedidas inmediatas** ante merges problemáticos (revert, hotfix branch, notificación al equipo afectado).
- Mantener el **registro de incidentes** de repositorio para el sprint_report.
- Apoyar al DevOps Lead en la revisión de PRs durante períodos de alto tráfico.

#### Perfil Requerido

- Conocimiento sólido de Git: PRs, code review, conflict resolution, revert strategies.
- Atención al detalle y capacidad de reacción rápida.
- Familiaridad con las convenciones de commits y estándares del proyecto.

---

## 4. Operaciones por Sprint

Cada sprint tiene un ciclo de actividades DevOpsCore. Lo siguiente es la hoja de ruta estándar que el equipo debe seguir.

### 4.1 Inicio de Sprint — Planning DevOps

1. Publicar el **planning DevOps**: fechas de code freeze, QA test run y sprint review.
2. Verificar que los pipelines CI/CD estén activos y funcionando.
3. Confirmar la **estrategia de branching** con todos los leads de equipo.
4. Publicar o actualizar el esquema de DB para el sprint actual.
5. Repasar con equipos los estándares de commits y PRs (especialmente en sprints tempranos).
6. Configurar **loreRepo** para el tracking del sprint.

### 4.2 Durante el Sprint — Soporte Activo

#### Soporte Continuo

- Atender bloqueos técnicos con prioridad alta — objetivo: **desbloquear en < 30 minutos**.
- Revisar el dashboard de loreRepo diariamente para detectar equipos rezagados.
- El Monitor del Repo revisa todas las PRs hacia main/staging antes de aprobarlas.
- El DBA valida scripts de migración antes de que se apliquen al entorno compartido.

#### Hitos Críticos del Sprint

> 🔒 **CODE FREEZE** Ningún nuevo feature puede mergearse a producción. Solo bugfixes críticos con aprobación del DevOps Lead.

> 🧪 **QA TEST RUN** El equipo de Q ejecuta las pruebas sobre el build congelado. DevOpsCore garantiza la disponibilidad del entorno.

> 📊 **SPRINT REVIEW** DevOpsCore presenta el estado de calidad y adopción DevOps. Se entregan los 3 informes al PO y a la docente.

### 4.3 Cierre de Sprint — Los Tres Informes

Al finalizar cada sprint se generan **3 informes** con el programa loreRepo:

|Informe|Destinatarios|Contenido|
|---|---|---|
|`author_report`|PO, Docente, **todos los devs**|Score individual por developer: cumplimiento de estándar de commits, calidad de PRs y otros indicadores de loreRepo.|
|`devops_report`|PO, Docente|Detalle de todas las tareas realizadas por el equipo DevOpsCore durante el sprint: incidentes atendidos, pipelines configurados, auditorías, etc.|
|`sprint_report`|PO, Docente|Score de salud global del sprint por grupo, equipo y persona. Incluye tendencias, alertas y recomendaciones para el siguiente sprint.|

---

## 5. Estándares que DevOpsCore Debe Hacer Cumplir

### 5.1 Convención de Commits (Conventional Commits)

Todos los desarrolladores deben seguir el estándar de commits. DevOpsCore valida esto mediante loreRepo y lo refleja en el `author_report`.

|Prefijo|Uso|Ejemplo|
|---|---|---|
|`feat:`|Nueva funcionalidad|`feat: agregar pantalla de login`|
|`fix:`|Corrección de bug|`fix: corregir validación de email`|
|`add:`|Agregar archivo o recurso|`add: imagen de logo en assets`|
|`docs:`|Documentación|`docs: actualizar README con instrucciones de setup`|
|`refactor:`|Refactorización sin cambio de comportamiento|`refactor: extraer lógica de autenticación`|
|`test:`|Agregar o modificar pruebas|`test: pruebas unitarias para módulo de usuario`|
|`chore:`|Tareas de mantenimiento|`chore: actualizar dependencias npm`|
|`ci:`|Cambios en CI/CD|`ci: agregar job de linting al pipeline`|

> ⚠️ **INCIDENTE:** Un commit sin prefijo correcto o con mensaje genérico (ej. `fix`, `cambios`, `update`) cuenta como incidente y baja el score del `author_report`.

### 5.2 Estrategia de Branching

```
main
 └── develop
      ├── feature/nombre-descriptivo
      └── hotfix/descripcion-urgente
```

- **`main` / `master`:** rama de producción. Protegida. Solo acepta PRs aprobadas por DevOpsCore.
- **`develop` / `staging`:** rama de integración. Todos los equipos mergean aquí primero.
- **`feature/[nombre-descriptivo]`:** rama de trabajo por funcionalidad o tarea.
- **`hotfix/[descripción]`:** para correcciones críticas en producción.
- ❌ Está **prohibido** trabajar directamente sobre `main` o `develop` sin PR.

### 5.3 Flujo de Pull Request

1. Crear rama desde `develop` con nombre descriptivo.
2. Desarrollar la funcionalidad con commits que sigan la convención.
3. Abrir PR hacia `develop` con descripción clara del cambio.
4. El Monitor del Repo revisa la PR (no puede autoaprobarse).
5. Si pasa revisión y el pipeline CI está en verde, se mergea.
6. La rama de feature se **elimina** después del merge.

### 5.4 Pipeline CI/CD Mínimo

```
Push / PR abierta
     │
     ▼
 [1] Lint ──────── verifica estilo de código
     │
     ▼
 [2] Build ─────── compilación / transpilación
     │
     ▼
 [3] Tests ─────── pruebas unitarias
     │
     ▼
 [4] Deploy staging ─── automático en merge a develop
     │
     ▼
 [5] Deploy producción ── manual / protegido (post code freeze)
```

---

## 6. Auditorías y Seguridad

Cuando las condiciones del sprint o la estabilidad del sistema lo requieran, el equipo DevOpsCore puede activar auditorías formales. Estas son de **cumplimiento obligatorio** para los equipos de desarrollo.

### 6.1 Tipos de Auditoría

|Tipo|Trigger|Responsable|Output|
|---|---|---|---|
|**Pentesting — Pruebas de Ciberseguridad**|Sospecha de vulnerabilidades o antes de demo con datos reales|DevOps Lead|Reporte de vulnerabilidades con severidad y recomendaciones|
|**Auditoría de Software y Controles**|Deuda técnica crítica detectada o solicitud del PO|DevOps Lead + Monitor Repo|Informe de deuda técnica y plan de remediación|
|**QA + Security Validation**|Pre-sprint review o ante falla de pipeline de QA|Monitor Repo + equipo de Q|Certificación de calidad del build o lista de bloqueos|

### 6.2 Protocolo ante Incidente Crítico en Producción

```
1. DETECTAR   → Monitor del Repo o pipeline alerta sobre el problema
2. CONTENER   → revert del merge problemático o activar hotfix branch
3. COMUNICAR  → notificar al lead del equipo afectado y al PO en < 15 min
4. RESOLVER   → el equipo afectado corrige con acompañamiento de DevOpsCore
5. POSTMORTEM → documentar en el devops_report: qué ocurrió, causa raíz y contramedida
```

> ⚠️ **REGLA:** Ningún incidente crítico en producción puede quedar sin postmortem documentado. La repetición del mismo incidente sin postmortem es una **falla del equipo DevOpsCore**.

---

## 7. loreRepo — Sistema de Seguimiento y Scoring

loreRepo es el programa desarrollado por el equipo DevOpsCore para medir y reportar la calidad del trabajo a nivel de persona, equipo y grupo. Es la **fuente de verdad** de los 3 informes del sprint.

### 7.1 Qué Mide loreRepo

|Dimensión|Indicadores|
|---|---|
|**Commits**|Porcentaje con convención correcta, frecuencia, distribución por miembro|
|**Pull Requests**|PRs abiertas vs mergeadas, tiempo de revisión, PRs bloqueadas o revertidas|
|**Pipeline**|Porcentaje de pipelines en verde, tiempo promedio de build, fallos por equipo|
|**Incidentes**|Número y tipo por sprint, tiempo de resolución, reincidencias|
|**Participación**|Commits por persona, PRs abiertas por persona, revisiones realizadas|

### 7.2 Escala de Scoring

|Nivel|Score|Significado|
|---|---|---|
|🟢 **Excelente**|90 – 100|Adopción plena de la cultura DevOps. Referente para otros equipos.|
|🔵 **Bueno**|75 – 89|Cumple los estándares con desviaciones menores. En camino a la autonomía.|
|🟡 **En desarrollo**|50 – 74|Adopción parcial. Requiere acompañamiento activo de DevOpsCore.|
|🔴 **Crítico**|< 50|Alto riesgo para el pipeline. Requiere intervención inmediata de DevOpsCore.|

### 7.3 Uso de los Informes en el Sprint Review

- El `author_report` se comparte con **TODOS los desarrolladores**. La transparencia es parte del proceso de aprendizaje.
- El `sprint_report` se usa como insumo para la retrospectiva: qué mejoró, qué sigue siendo un riesgo.
- El `devops_report` documenta el trabajo del propio equipo DevOpsCore: **también somos auditables**.

---

## 8. Escalamiento y Comunicación

### 8.1 Cadena de Reporte

El equipo DevOpsCore reporta directamente al **Product Owner** y a la **docente**. Esta doble línea de reporte garantiza visibilidad técnica (PO) y académica (docente) del estado del proyecto.

|Situación|A quién se escala|Medio|Tiempo máximo|
|---|---|---|---|
|Incidente crítico en producción|PO + Docente|Canal directo (Slack/presencial)|**15 minutos**|
|Equipo con score crítico (< 50)|PO|Sprint report + reunión si aplica|Antes de próximo sprint|
|Bloqueo que DevOpsCore no puede resolver|PO + Docente|Reporte escrito|24 horas|
|Solicitud de auditoría|PO|Devops report|Al inicio del sprint afectado|

### 8.2 Comunicación con los Equipos de Desarrollo

- DevOpsCore **no da órdenes** a los leads: propone, acompaña y documenta. La autoridad es técnica, no jerárquica.
- Cada equipo tiene derecho a saber **por qué** se le señala un problema en el repositorio. DevOpsCore explica, no solo reporta.
- El canal de soporte DevOpsCore debe estar disponible durante el horario de trabajo del sprint.
- Si un equipo rechaza una recomendación de DevOpsCore, el incidente se documenta en el `devops_report` con la justificación del equipo.

---

## 9. Onboarding para Nuevos Integrantes DevOpsCore

### 9.1 Checklist del Primer Día

- [ ] Leer esta documentación completa.
- [ ] Revisar el repositorio de loreRepo y entender cómo genera los reportes.
- [ ] Acceder al repositorio de deploy con permisos de administrador.
- [ ] Revisar los pipelines CI/CD activos y confirmar que están en verde.
- [ ] Leer los `sprint_report` de los sprints anteriores para entender el contexto.
- [ ] Reunión de 30 minutos con el DevOps Lead saliente (si aplica) para transferencia de contexto.

### 9.2 Habilidades Mínimas Requeridas

|Área|Nivel mínimo|Recursos sugeridos|
|---|---|---|
|**Git**|Intermedio-Avanzado: branching, rebase, merge strategies, resolución de conflictos|[[Pro Git (libro libre)](https://git-scm.com/book/es/v2)](https://git-scm.com/book/es/v2), Atlassian Git tutorials|
|**CI/CD**|Básico-Intermedio: entender y modificar pipelines existentes|GitHub Actions docs, GitLab CI docs|
|**Base de datos**|Intermedio: SQL, migraciones, integridad referencial _(solo rol DBA)_|Documentación del motor del proyecto|
|**Comunicación técnica**|Alta: explicar errores complejos en lenguaje simple|Práctica con los equipos|

### 9.3 Lo que NO es el Equipo DevOpsCore

- ❌ No escribe código de negocio por los demás equipos.
- ❌ No es la policía del repositorio: documenta y acompaña, no sanciona unilateralmente.
- ❌ No es un recurso infinito: tiene capacidad limitada y debe priorizar bloqueos críticos.
- ❌ No es permanente: su misión es hacerse innecesario.

---

## 10. Glosario

|Término|Definición|
|---|---|
|**CI/CD**|Continuous Integration / Continuous Deployment. Práctica de integrar y desplegar código frecuentemente de forma automatizada.|
|**Code Freeze**|Punto en el sprint donde se congela el código de nuevas funcionalidades para estabilizar el build previo al QA final.|
|**loreRepo**|Programa de seguimiento desarrollado por el equipo DevOpsCore para medir calidad de trabajo y generar los informes de sprint.|
|**Pipeline**|Secuencia automatizada de pasos (lint, build, test, deploy) que se ejecuta en cada PR o push.|
|**PR (Pull Request)**|Solicitud de integración de una rama de trabajo hacia una rama compartida, sujeta a revisión.|
|**Sprint Review**|Ceremonia Scrum al final del sprint donde se presenta el trabajo completado. DevOpsCore presenta el informe de calidad.|
|**author_report**|Informe por desarrollador con su score de calidad según loreRepo. Se comparte con todos los devs.|
|**devops_report**|Informe de actividades del equipo DevOpsCore durante el sprint. Se entrega al PO y a la docente.|
|**sprint_report**|Informe de salud global del sprint con scores por grupo, equipo y persona. Se entrega al PO y a la docente.|
|**Postmortem**|Análisis documentado de un incidente: qué ocurrió, causa raíz, impacto y contramedida aplicada.|
|**Hotfix**|Corrección urgente aplicada directamente a producción ante un bug crítico, siguiendo un flujo especial de aprobación.|

---

## 11. Control de Versiones del Documento

|Versión|Fecha|Autor|Cambios|
|---|---|---|---|
|1.0|Sprint 2 — Cierre de piloto|DevOps Lead|Versión inicial basada en experiencia del piloto (Sprint 1 y 2). Documentación solicitada por el PO.|

---

_Este documento es propiedad del equipo DevOpsCore. Su reproducción para fines académicos está permitida citando la fuente._