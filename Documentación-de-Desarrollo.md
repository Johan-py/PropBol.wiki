<html>
<body>
<!--StartFragment--><html><head></head><body>
<p><strong>Versión:</strong> 1.0 | <strong>Repositorio:</strong> Monorepo (pnpm workspace) | <strong>Equipo:</strong> PropBol Dev Team</p>
<hr>
<p>PropBol es una plataforma web para la compra, venta y gestión de inmuebles en Bolivia. El sistema está construido sobre una arquitectura moderna desacoplada: frontend en <strong>Next.js (App Router)</strong> con TypeScript y Tailwind CSS, backend en <strong>Node.js + TypeScript + Prisma</strong> sobre PostgreSQL, desplegados de forma independiente (Vercel / Render) y orquestados en un monorepo con pnpm.</p>
<p>Esta sección de la Wiki concentra toda la documentación técnica del equipo de desarrollo: épicas, historias de usuario, contratos de integración, flujos, estrategias de testing y puntos de atención por módulo.</p>
<blockquote>
<p><strong>Para desarrolladores nuevos:</strong> se recomienda comenzar por la épica de tu área asignada. Cada página detalla componentes, rutas, flujos de datos, contratos de API y puntos críticos a tener en cuenta.</p>
</blockquote>
<hr>
<h2>Stack tecnológico</h2>

Capa | Tecnología
-- | --
Frontend | Next.js (App Router) + TypeScript
Estilos | Tailwind CSS
Estado global | Zustand
Backend | Node.js + TypeScript
ORM | Prisma
Base de datos | PostgreSQL
Almacenamiento de imágenes | Cloudinary
Notificaciones en tiempo real | Server-Sent Events (SSE)
Email transaccional | SMTP / Nodemailer
OAuth | Google, Facebook, Discord, LinkedIn
CI/CD | GitHub Actions
Contenedores | Docker + Docker Compose

---

## Épicas

| # | Épica | Página |
|---|---|---|
| 1 | Sign In / Sign Up | [Ir a la épica](Epica-Sign-In-Sign-Up) |
| 2 | HOME Page | [Ir a la épica](Epica-HOME-Page) |
| 3 | Mi Perfil | [Ir a la épica](Epica-Mi-Perfil) |
| 4 | Filter and Search | [Ir a la épica](Epica-Filter-and-Search) |
| 5 | Mapas | [Ir a la épica](Epica-Mapas) |
| 6 | Página de Publicación | [Ir a la épica](Epica-Pagina-de-Publicacion) |
| 7 | Cobros dentro la Plataforma | [Ir a la épica](Epica-Cobros-dentro-la-Plataforma) |
| 8 | Notificaciones | [Ir a la épica](Epica-Notificaciones) |
| 9 | Comparar Propiedades | [Ir a la épica](Epica-Comparar-Propiedades) |

<hr>
<h2>Resumen por épica</h2>
<h3>1. Sign In / Sign Up</h3>
<p>Gestiona todo el ciclo de autenticación de usuarios: registro con formulario propio, inicio de sesión tradicional con JWT, login social mediante OAuth (Google, Facebook, Discord, LinkedIn), recuperación y restablecimiento de contraseña, verificación de email y autenticación en dos factores (2FA con OTP).</p>
<p><strong>Rutas principales:</strong> <code>/sign-in</code>, <code>/sign-up</code>, <code>/forgot-password</code>, <code>/reset-password</code>, <code>/verify-email</code>, <code>/verify-2fa</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>JWT con refresh tokens y tabla de sesiones activas.</li>
<li>Middleware <code>auth.middleware.ts</code> y <code>validarJWT.ts</code> para protección de rutas.</li>
<li>Flujo 2FA mediante código OTP antes de crear la sesión.</li>
<li>Cada proveedor OAuth tiene su propio módulo en <code>modules/auth/{proveedor}/</code>.</li>
</ul>
<hr>
<h3>2. HOME Page</h3>
<p>La página principal de PropBol y el ecosistema de contenido asociado (blogs, centro de ayuda). Incluye el header global de navegación, el banner de búsqueda con autocompletado inteligente, el carrusel de propiedades destacadas, el explorador de zonas, el listado de ofertas por ciudad y las secciones de blog. También abarca el panel de administración de blogs y el sistema de comentarios.</p>
<p><strong>Rutas principales:</strong> <code>/</code>, <code>/blog/[id]</code>, <code>/blogs</code>, <code>/ayuda</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Buscador con debounce (500ms) y autocompletado desde backend en &lt;100ms.</li>
<li>Imágenes de banner en WebP con <code>priority={true}</code> para optimizar el LCP.</li>
<li>SSR/ISR en páginas de detalle de blog para SEO (<code>generateMetadata</code>).</li>
<li>Sanitización de HTML en el editor de blogs para prevenir XSS (DOMPurify).</li>
<li>Sincronización de listados en tiempo real mediante WebSockets (socket.io).</li>
<li>Moderación de contenido con flujo de aprobación por administrador.</li>
</ul>
<blockquote>
<p>📄 <strong>Documentación completa de sprints:</strong> <a href="https://claude.ai/wiki/Epica-HOME-Page">Épica HOME Page — Historias de Usuario</a></p>
</blockquote>
<hr>
<h3>3. Mi Perfil</h3>
<p>Centraliza toda la gestión de la cuenta del usuario: edición de datos personales, cambio de correo con verificación OTP, sesiones activas, ajustes de visualización (tema claro/oscuro, accesibilidad por tipo de daltonismo), zonas geográficas personalizadas, historial de propiedades vistas, favoritos, comparaciones guardadas y preferencias de telemetría.</p>
<p><strong>Rutas principales:</strong> <code>/profile</code>, <code>/profile/security</code>, <code>/profile/sesiones-activas</code>, <code>/profile/mis-zonas</code>, <code>/mis-favoritos</code>, <code>/mis-comparaciones</code>, <code>/profile/historial</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Cambio de email con doble validación: contraseña actual + OTP enviado al nuevo correo.</li>
<li>Zonas personalizadas almacenadas como GeoJSON con consultas PostGIS (<code>ST_Within</code>).</li>
<li>Tema persistido con <code>next-themes</code> (localStorage); filtros de accesibilidad vía hook global.</li>
<li>Favoritos con paginación (máx. 9 por página) y modal de confirmación de eliminación.</li>
</ul>
<hr>
<h3>4. Filter and Search</h3>
<p>Motor de búsqueda avanzada de propiedades con vista combinada de listado lateral y mapa interactivo. Incluye filtros granulares (precio, m², habitaciones, baños, amenidades, tipo de oferta, etiquetas, ubicación jerárquica), ordenamiento por criterios múltiples, modo comparativo desde el listado y soporte de recomendaciones personalizadas con IA.</p>
<p><strong>Rutas principales:</strong> <code>/busqueda_mapa</code>, <code>/filters</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Estado de filtros serializado en <code>sessionStorage</code> y sincronizado bidireccional con la URL.</li>
<li>Debounce en inputs numéricos para evitar saturación del backend.</li>
<li>Detección automática de intención de oferta al escribir palabras clave ("oferta", "remate").</li>
<li>Panel lateral redimensionable con persistencia de ancho en <code>sessionStorage</code>.</li>
<li>Modo comparativo con Zustand store (máx. 4 propiedades) y telemetría de comparaciones.</li>
<li>Anti-flicker: timer de 1s antes de mostrar spinner de carga para evitar parpadeos en respuestas rápidas.</li>
</ul>
<hr>
<h3>5. Mapas</h3>
<p>Experiencia de visualización geoespacial de propiedades sobre mapa interactivo (Leaflet). Permite explorar inmuebles con marcadores diferenciados por tipo, agrupación por clusters, dibujo de polígonos de búsqueda personalizados y privacidad de ubicación mediante zonas difuminadas. Integra navegación hacia Google Maps / Apple Maps para indicaciones de cómo llegar.</p>
<p><strong>Rutas principales:</strong> <code>/busqueda_mapa</code>, <code>/profile/mis-zonas</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Leaflet + react-leaflet con <code>leaflet-gesture-handling</code> para evitar conflictos con el scroll de página en móviles.</li>
<li>Polígonos de búsqueda dibujados por el usuario con cálculo de intersección vía <code>@turf/boolean-point-in-polygon</code>.</li>
<li>Privacidad de ubicación: si <code>verticesDifuminado</code> está presente, se muestra el polígono y se ocultan las coordenadas exactas.</li>
<li>Geometrías persistidas como GeoJSON JSONB en PostgreSQL.</li>
<li>Detección de dispositivo (<code>navigator.userAgent</code>) para deep link a Google Maps (Android/Desktop) o Apple Maps (iOS).</li>
</ul>
<hr>
<h3>6. Página de Publicación</h3>
<p>Flujo guiado de 3 pasos para publicar una propiedad: registro de datos del inmueble, carga de multimedia (fotos/videos a Cloudinary) y resumen final con aceptación de términos. Incluye edición de publicaciones existentes, vista pública de detalle de propiedad con galería, mapa y formulario de contacto, y el panel de gestión de publicaciones propias del usuario.</p>
<p><strong>Rutas principales:</strong> <code>/registro-inmueble</code>, <code>/contenido-multimedia</code>, <code>/resumen-final</code>, <code>/detalle-propiedad/[id]</code>, <code>/mis-publicaciones</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Flujo en 3 pasos con <code>ProgressBar</code> y validaciones por etapa antes de avanzar.</li>
<li>Subida de multimedia a Cloudinary con preview progresivo.</li>
<li>Validación doble: <code>publicarValidator.ts</code> en frontend + <code>erroresPublicacion.ts</code> en backend.</li>
<li>Vista de detalle con SSR para SEO y carga lazy de galería.</li>
<li>Modal de confirmación obligatorio antes de eliminar una publicación.</li>
</ul>
<hr>
<h3>7. Cobros dentro la Plataforma</h3>
<p>Sistema de suscripciones y pagos que permite a los usuarios adquirir planes para publicar propiedades. Implementa un flujo de pago con código QR, temporizador de expiración, verificación manual por administrador mediante comprobante, gestión de cupones de descuento y job programado para control de vencimientos de suscripciones.</p>
<p><strong>Rutas principales:</strong> <code>/pago/resumen</code>, <code>/pago/qr</code>, <code>/pago/confirmacion</code>, <code>/pago/pendiente</code>, <code>/cobros-suscripciones</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Flujo de transacción: Pendiente → Comprobante enviado → Validación admin → Activada.</li>
<li>Temporizador de expiración de QR con hook <code>useCountdown</code>.</li>
<li>Polling de estado de pago desde el frontend mientras el QR está activo.</li>
<li>Job <code>suscripcion.job.ts</code> para verificar vencimientos de planes de forma programada.</li>
<li>Planes definidos en BD (básico, estándar, premium, pro — mensual/anual).</li>
</ul>
<hr>
<h3>8. Notificaciones</h3>
<p>Sistema de notificaciones en tiempo real que informa al usuario sobre eventos relevantes (aprobación/rechazo de blogs, estado de pagos, etc.). Utiliza Server-Sent Events (SSE) para una conexión persistente, con fallback a polling cada 60 segundos. Las notificaciones se pueden marcar como leídas, archivar o eliminar (soft delete).</p>
<p><strong>Rutas principales:</strong> <code>/notificaciones</code>, <code>/notificaciones/[id]</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>SSE con token JWT en query param para la conexión persistente (<code>/notificaciones/stream</code>).</li>
<li>EventEmitter interno en el backend para despacho de eventos por usuario.</li>
<li>Soft delete: el campo <code>eliminada</code> pasa a <code>true</code> pero el registro se conserva en BD.</li>
<li>Fallback a polling cada 60s si SSE falla o se desconecta.</li>
<li>Tipos de notificación: <code>GENERAL</code>, <code>BLOG_APROBADO</code>, <code>BLOG_RECHAZADO</code>, <code>BLOG_PENDIENTE</code>.</li>
<li>Canal adicional: notificaciones vía WhatsApp (Evolution API) y email SMTP.</li>
</ul>
<hr>
<h3>9. Comparar Propiedades</h3>
<p>Permite al usuario seleccionar hasta 4 propiedades desde la búsqueda o el detalle y visualizarlas en una matriz comparativa lado a lado. Las comparaciones realizadas se persisten en el historial del usuario y pueden ser filtradas por categoría.</p>
<p><strong>Rutas principales:</strong> <code>/mis-comparaciones</code></p>
<p><strong>Estrategias clave:</strong></p>
<ul>
<li>Store global con Zustand persistido en <code>localStorage</code> (<code>propbol-compare-storage</code>).</li>
<li>Barra flotante <code>CompareFooter</code> que emerge al tener al menos 1 propiedad seleccionada.</li>
<li>Mínimo 2 propiedades para crear una comparación; no se permiten duplicados.</li>
<li>Registro analítico silencioso: POST a <code>/api/comparaciones</code> al abrir la matriz (telemetría).</li>
<li>Categorías disponibles: CASA, DEPARTAMENTO, TERRENO, OFICINA, CUARTO.</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Documentación de Desarrollo — PropBol

**Versión:** 1.0 | **Repositorio:** Monorepo (pnpm workspace) | **Equipo:** PropBol Dev Team

---

PropBol es una plataforma web para la compra, venta y gestión de inmuebles en Bolivia. El sistema está construido sobre una arquitectura moderna desacoplada: frontend en **Next.js (App Router)** con TypeScript y Tailwind CSS, backend en **Node.js + TypeScript + Prisma** sobre PostgreSQL, desplegados de forma independiente (Vercel / Render) y orquestados en un monorepo con pnpm.

Esta sección de la Wiki concentra toda la documentación técnica del equipo de desarrollo: épicas, historias de usuario, contratos de integración, flujos, estrategias de testing y puntos de atención por módulo.

> **Para desarrolladores nuevos:** se recomienda comenzar por la épica de tu área asignada. Cada página detalla componentes, rutas, flujos de datos, contratos de API y puntos críticos a tener en cuenta.

---

## Stack tecnológico

| Capa | Tecnología |
|---|---|
| Frontend | Next.js (App Router) + TypeScript |
| Estilos | Tailwind CSS |
| Estado global | Zustand |
| Backend | Node.js + TypeScript |
| ORM | Prisma |
| Base de datos | PostgreSQL |
| Almacenamiento de imágenes | Cloudinary |
| Notificaciones en tiempo real | Server-Sent Events (SSE) |
| Email transaccional | SMTP / Nodemailer |
| OAuth | Google, Facebook, Discord, LinkedIn |
| CI/CD | GitHub Actions |
| Contenedores | Docker + Docker Compose |

---

## Convenciones del equipo

- **Gestor de paquetes:** `pnpm` (workspace monorepo).
- **Commits:** prefijos `feat:`, `fix:`, `chore:` — máximo ~250 líneas por commit.
- **Ramas:** `main` (producción) → `develop` (integración) → `feature/nombre_HU`.
- **Variables de entorno:** en `backend/.env` — **nunca commitear**.
- **Linting:** ESLint configurado en `eslint.config.mjs`.

---

## Resumen por épica

### 1. Sign In / Sign Up

Gestiona todo el ciclo de autenticación de usuarios: registro con formulario propio, inicio de sesión tradicional con JWT, login social mediante OAuth (Google, Facebook, Discord, LinkedIn), recuperación y restablecimiento de contraseña, verificación de email y autenticación en dos factores (2FA con OTP).

**Rutas principales:** `/sign-in`, `/sign-up`, `/forgot-password`, `/reset-password`, `/verify-email`, `/verify-2fa`

**Estrategias clave:**
- JWT con refresh tokens y tabla de sesiones activas.
- Middleware `auth.middleware.ts` y `validarJWT.ts` para protección de rutas.
- Flujo 2FA mediante código OTP antes de crear la sesión.
- Cada proveedor OAuth tiene su propio módulo en `modules/auth/{proveedor}/`.

> 📄 **Documentación completa de sprints:** [Épica Sign In / Sign Up — Historias de Usuario](Epica-Sign-In-Sign-Up)

---

### 2. HOME Page

La página principal de PropBol y el ecosistema de contenido asociado (blogs, centro de ayuda). Incluye el header global de navegación, el banner de búsqueda con autocompletado inteligente, el carrusel de propiedades destacadas, el explorador de zonas, el listado de ofertas por ciudad y las secciones de blog. También abarca el panel de administración de blogs y el sistema de comentarios.

**Rutas principales:** `/`, `/blog/[id]`, `/blogs`, `/ayuda`

**Estrategias clave:**
- Buscador con debounce (500ms) y autocompletado desde backend en <100ms.
- Imágenes de banner en WebP con `priority={true}` para optimizar el LCP.
- SSR/ISR en páginas de detalle de blog para SEO (`generateMetadata`).
- Sanitización de HTML en el editor de blogs para prevenir XSS (DOMPurify).
- Sincronización de listados en tiempo real mediante WebSockets (socket.io).
- Moderación de contenido con flujo de aprobación por administrador.

> 📄 **Documentación completa de sprints:** [Épica HOME Page — Historias de Usuario](Epica-HOME-Page)

---

### 3. Mi Perfil

Centraliza toda la gestión de la cuenta del usuario: edición de datos personales, cambio de correo con verificación OTP, sesiones activas, ajustes de visualización (tema claro/oscuro, accesibilidad por tipo de daltonismo), zonas geográficas personalizadas, historial de propiedades vistas, favoritos, comparaciones guardadas y preferencias de telemetría.

**Rutas principales:** `/profile`, `/profile/security`, `/profile/sesiones-activas`, `/profile/mis-zonas`, `/mis-favoritos`, `/mis-comparaciones`, `/profile/historial`

**Estrategias clave:**
- Cambio de email con doble validación: contraseña actual + OTP enviado al nuevo correo.
- Zonas personalizadas almacenadas como GeoJSON con consultas PostGIS (`ST_Within`).
- Tema persistido con `next-themes` (localStorage); filtros de accesibilidad vía hook global.
- Favoritos con paginación (máx. 9 por página) y modal de confirmación de eliminación.

> 📄 **Documentación completa de sprints:** [Épica Mi Perfil — Historias de Usuario](Epica-Mi-Perfil)

---

### 4. Filter and Search

Motor de búsqueda avanzada de propiedades con vista combinada de listado lateral y mapa interactivo. Incluye filtros granulares (precio, m², habitaciones, baños, amenidades, tipo de oferta, etiquetas, ubicación jerárquica), ordenamiento por criterios múltiples, modo comparativo desde el listado y soporte de recomendaciones personalizadas con IA.

**Rutas principales:** `/busqueda_mapa`, `/filters`

**Estrategias clave:**
- Estado de filtros serializado en `sessionStorage` y sincronizado bidireccional con la URL.
- Debounce en inputs numéricos para evitar saturación del backend.
- Detección automática de intención de oferta al escribir palabras clave ("oferta", "remate").
- Panel lateral redimensionable con persistencia de ancho en `sessionStorage`.
- Modo comparativo con Zustand store (máx. 4 propiedades) y telemetría de comparaciones.
- Anti-flicker: timer de 1s antes de mostrar spinner de carga para evitar parpadeos en respuestas rápidas.

> 📄 **Documentación completa de sprints:** [Épica Filter and Search — Historias de Usuario](Epica-Filter-and-Search)

---

### 5. Mapas

Experiencia de visualización geoespacial de propiedades sobre mapa interactivo (Leaflet). Permite explorar inmuebles con marcadores diferenciados por tipo, agrupación por clusters, dibujo de polígonos de búsqueda personalizados y privacidad de ubicación mediante zonas difuminadas. Integra navegación hacia Google Maps / Apple Maps para indicaciones de cómo llegar.

**Rutas principales:** `/busqueda_mapa`, `/profile/mis-zonas`

**Estrategias clave:**
- Leaflet + react-leaflet con `leaflet-gesture-handling` para evitar conflictos con el scroll de página en móviles.
- Polígonos de búsqueda dibujados por el usuario con cálculo de intersección vía `@turf/boolean-point-in-polygon`.
- Privacidad de ubicación: si `verticesDifuminado` está presente, se muestra el polígono y se ocultan las coordenadas exactas.
- Geometrías persistidas como GeoJSON JSONB en PostgreSQL.
- Detección de dispositivo (`navigator.userAgent`) para deep link a Google Maps (Android/Desktop) o Apple Maps (iOS).

> 📄 **Documentación completa de sprints:** [Épica Mapas — Historias de Usuario](Epica-Mapas)

---

### 6. Página de Publicación

Flujo guiado de 3 pasos para publicar una propiedad: registro de datos del inmueble, carga de multimedia (fotos/videos a Cloudinary) y resumen final con aceptación de términos. Incluye edición de publicaciones existentes, vista pública de detalle de propiedad con galería, mapa y formulario de contacto, y el panel de gestión de publicaciones propias del usuario.

**Rutas principales:** `/registro-inmueble`, `/contenido-multimedia`, `/resumen-final`, `/detalle-propiedad/[id]`, `/mis-publicaciones`

**Estrategias clave:**
- Flujo en 3 pasos con `ProgressBar` y validaciones por etapa antes de avanzar.
- Subida de multimedia a Cloudinary con preview progresivo.
- Validación doble: `publicarValidator.ts` en frontend + `erroresPublicacion.ts` en backend.
- Vista de detalle con SSR para SEO y carga lazy de galería.
- Modal de confirmación obligatorio antes de eliminar una publicación.

> 📄 **Documentación completa de sprints:** [Épica Página de Publicación — Historias de Usuario](Epica-Pagina-de-Publicacion)

---

### 7. Cobros dentro la Plataforma

Sistema de suscripciones y pagos que permite a los usuarios adquirir planes para publicar propiedades. Implementa un flujo de pago con código QR, temporizador de expiración, verificación manual por administrador mediante comprobante, gestión de cupones de descuento y job programado para control de vencimientos de suscripciones.

**Rutas principales:** `/pago/resumen`, `/pago/qr`, `/pago/confirmacion`, `/pago/pendiente`, `/cobros-suscripciones`

**Estrategias clave:**
- Flujo de transacción: Pendiente → Comprobante enviado → Validación admin → Activada.
- Temporizador de expiración de QR con hook `useCountdown`.
- Polling de estado de pago desde el frontend mientras el QR está activo.
- Job `suscripcion.job.ts` para verificar vencimientos de planes de forma programada.
- Planes definidos en BD (básico, estándar, premium, pro — mensual/anual).

> 📄 **Documentación completa de sprints:** [Épica Cobros dentro la Plataforma — Historias de Usuario](Epica-Cobros-dentro-la-Plataforma)

---

### 8. Notificaciones

Sistema de notificaciones en tiempo real que informa al usuario sobre eventos relevantes (aprobación/rechazo de blogs, estado de pagos, etc.). Utiliza Server-Sent Events (SSE) para una conexión persistente, con fallback a polling cada 60 segundos. Las notificaciones se pueden marcar como leídas, archivar o eliminar (soft delete).

**Rutas principales:** `/notificaciones`, `/notificaciones/[id]`

**Estrategias clave:**
- SSE con token JWT en query param para la conexión persistente (`/notificaciones/stream`).
- EventEmitter interno en el backend para despacho de eventos por usuario.
- Soft delete: el campo `eliminada` pasa a `true` pero el registro se conserva en BD.
- Fallback a polling cada 60s si SSE falla o se desconecta.
- Tipos de notificación: `GENERAL`, `BLOG_APROBADO`, `BLOG_RECHAZADO`, `BLOG_PENDIENTE`.
- Canal adicional: notificaciones vía WhatsApp (Evolution API) y email SMTP.

> 📄 **Documentación completa de sprints:** [Épica Notificaciones — Historias de Usuario](Epica-Notificaciones)

---

### 9. Comparar Propiedades

Permite al usuario seleccionar hasta 4 propiedades desde la búsqueda o el detalle y visualizarlas en una matriz comparativa lado a lado. Las comparaciones realizadas se persisten en el historial del usuario y pueden ser filtradas por categoría.

**Rutas principales:** `/mis-comparaciones`

**Estrategias clave:**
- Store global con Zustand persistido en `localStorage` (`propbol-compare-storage`).
- Barra flotante `CompareFooter` que emerge al tener al menos 1 propiedad seleccionada.
- Mínimo 2 propiedades para crear una comparación; no se permiten duplicados.
- Registro analítico silencioso: POST a `/api/comparaciones` al abrir la matriz (telemetría).
- Categorías disponibles: CASA, DEPARTAMENTO, TERRENO, OFICINA, CUARTO.

> 📄 **Documentación completa de sprints:** [Épica Comparar Propiedades — Historias de Usuario](Epica-Comparar-Propiedades)
