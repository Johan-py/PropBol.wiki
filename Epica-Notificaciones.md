<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2.12 Épica: Notificaciones — Frontend</h1>
<hr>
<h2>Tabla de Contenidos</h2>
<ul>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#2121-rutas">2.12.1 Rutas</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#2122-componentes-clave">2.12.2 Componentes Clave</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#2123-flujo-de-interacci%C3%B3n">2.12.3 Flujo de Interacción</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#2124-estados-y-ux">2.12.4 Estados y UX</a></li>
</ul>
<hr>
<h2>2.12.1 Rutas</h2>

Ruta | Componente Página | Descripción
-- | -- | --
/notificaciones | notificaciones/page.tsx | Centro de notificaciones con lista completa, filtros por estado y acciones masivas
/notificaciones/[id] | notificaciones/[id]/page.tsx | Vista de detalle de una notificación con acciones contextuales según tipo
/configuracion/notificaciones | configuracion/notificaciones/page.tsx | Gestión de preferencias de canal: email y WhatsApp
/dev/notificaciones | dev/notificaciones/page.tsx | Panel de desarrollo para crear notificaciones de prueba manualmente

</body></html><!--EndFragment-->
</body>

---

## 2.12.2 Componentes Clave

**`components/layout/Navbar.tsx`**
Integra la campana de notificaciones en la barra de navegación global. Muestra el contador de notificaciones no leídas, despliega un panel con las últimas notificaciones, filtros por estado, opción de marcar todas como leídas, acceso a configuración y enlace para ver todas. Permite cerrar el panel con Escape o clic fuera. Cuando llega una notificación por SSE, muestra un aviso flotante temporal en pantalla.

---

**`hooks/useNotifications.ts`**
Hook central del módulo de notificaciones. Administra:
- Estado general, carga de datos, filtros, contador de no leídas, paginación y errores
- Conexión en tiempo real mediante `EventSource` (SSE)
- Sincronización entre pestañas
- Escucha eventos SSE: `created`, `read`, `read-all`, `deleted`, `archived`
- Detección de conexión y desconexión de red para evitar peticiones innecesarias

**Estado principal:**
apertura del panel, filtro activo, lista de notificaciones, total, contador de no leídas, estado de sesión, carga, errores, conexión a internet, aviso de actualización en tiempo real, referencia de scroll.

**Funciones expuestas:**
abrir/cerrar panel, cambiar filtros, marcar una notificación como leída, marcar todas como leídas, eliminar, archivar, cargar más notificaciones, refrescar la bandeja, guardar posición del scroll.

---

**`app/notificaciones/page.tsx`**
Página principal del centro de notificaciones. Muestra la lista completa con paginación e implementación de scroll infinito. Incluye filtros por estado, botón para marcar todas como leídas, acceso a configuración, aviso de conexión y acciones individuales por notificación (archivar, eliminar).

---

**`app/notificaciones/[id]/page.tsx`**
Muestra el detalle de una notificación específica. Consulta la información mediante `GET /notificaciones/{id}` y presenta título, mensaje completo, estado, tipo y fecha formateada.

---

**`app/configuracion/notificaciones/page.tsx`**
Permite configurar las preferencias de canales de notificación del usuario. Carga las preferencias actuales y los datos del perfil para validar si existen medios disponibles (correo o teléfono). Permite activar o desactivar notificaciones por Email y WhatsApp, y guarda los cambios mediante el endpoint correspondiente.

---

**`app/dev/notificaciones/page.tsx`**
Herramienta de desarrollo para probar el sistema de notificaciones. Permite crear una notificación manualmente ingresando correo del destinatario, título y mensaje → `POST /notificaciones`.

---

## 2.12.3 Flujo de Interacción

### 1. Campana en Navbar — acceso rápido

1. El usuario ve el badge con el conteo de no leídas sobre el ícono de campana.
2. Al hacer clic, `toggleNotifications()` abre el panel dropdown. Al abrirse, el hook refresca silenciosamente las notificaciones para mostrar datos frescos.
3. El panel muestra: filtros de estado (arriba), lista scrollable (centro), enlace "Ver todas" (abajo).
4. Al hacer clic en una notificación: si está no leída llama a `markAsRead(id)`, navega al destino correspondiente según el tipo y cierra el panel.
5. Los botones de archivar y eliminar dentro del panel detienen la propagación del clic para no activar la navegación.

---

### 2. Página completa `/notificaciones`

1. El usuario ve la lista completa y puede cambiar el filtro activo con los botones pill, lo que refresca silenciosamente la lista y resetea el scroll al inicio.
2. Al llegar al final del contenedor scrollable, el `IntersectionObserver` detecta el elemento centinela y llama a `loadMoreNotifications()` automáticamente, añadiendo 20 notificaciones más al estado sin reemplazar las anteriores.
3. El botón "Marcar todas como leídas" llama a `markAllAsRead()` y refresca la lista.
4. El enlace de configuración lleva a `/configuracion/notificaciones`.

---

### 3. Detalle `/notificaciones/[id]`

El usuario llega desde la lista o desde el panel del Navbar. La página hace fetch del detalle por ID al montarse. El botón "Volver" regresa a `/notificaciones`.

---

### 4. Recepción en tiempo real (SSE)

1. Cuando el backend crea una notificación y emite el evento `created`, el `EventSource` del frontend lo recibe inmediatamente.
2. El hook llama a `refreshNotifications(filter, { silent: true })` para actualizar la lista sin mostrar spinner.
3. Simultáneamente activa `hasRealtimeUpdate = true`, haciendo aparecer el banner naranja flotante en el Navbar durante **3 segundos**.
4. Si la conexión SSE se cae (`onerror`): el hook cierra el `EventSource`, espera 2 segundos y llama a `refreshNotifications` como recuperación. El polling de 60 segundos mantiene los datos actualizados mientras tanto.

---

### 5. Comportamiento offline

1. El evento `offline` activa `isOnline = false`, se muestra el banner "Sin conexión" y se cierra el `EventSource`.
2. Los botones de eliminar y archivar se deshabilitan (`disabled={!isOnline}`).
3. Al volver la conexión, el evento `online` activa `isOnline = true` y llama a `refreshNotifications` para recuperar notificaciones perdidas durante la desconexión.

---

## 2.12.4 Estados y UX

| Estado | Comportamiento |
|--------|----------------|
| **Carga inicial** | Texto `"Cargando notificaciones..."` o spinner `Loader2` animado mientras se completa el fetch |
| **Sin notificaciones** | Mensaje `"No hay notificaciones"` centrado en el panel y en la página completa |
| **No leída** | Fondo ámbar claro con punto naranja a la izquierda del título |
| **Leída** | Fondo blanco sin indicador, texto en color normal |
| **Archivada** | Solo visible al seleccionar el filtro "Archivadas"; el botón de archivar desaparece de esas notificaciones |
| **Badge campana** | Número sobre el ícono; muestra `"99+"` si el conteo supera 99 |
| **Nueva en tiempo real** | Banner naranja flotante con texto `"Nueva notificación recibida"`, visible 3 segundos |
| **Sin conexión** | Banner gris con ícono en la parte superior del panel y de la página |
| **Error de red** | Mensaje de error en rojo con botón "Reintentar" |
| **Cargando más** | Texto `"Cargando más notificaciones..."` al final de la lista mientras se trae la siguiente página |
| **No autenticado** | Panel muestra `"Inicia sesión para recibir notificaciones"` con botón de acceso en vez de la lista |
| **WhatsApp sin teléfono** | Advertencia de que no hay número registrado, con link al perfil para agregarlo |
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3.11 Épica: Notificaciones — Backend</h1>
<hr>
<h2>Tabla de Contenidos</h2>
<ul>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#3111-endpoints">3.11.1 Endpoints</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#3112-m%C3%B3dulos-relevantes">3.11.2 Módulos Relevantes</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#3113-l%C3%B3gica-de-negocio">3.11.3 Lógica de Negocio</a></li>
</ul>
<hr>
<h2>3.11.1 Endpoints</h2>

Método | Endpoint | Descripción | Auth
-- | -- | -- | --
GET | /notificaciones | Listar notificaciones (filter, limit, offset) | JWT
GET | /notificaciones/unread-count | Contador de notificaciones no leídas | JWT
GET | /notificaciones/:id | Detalle de una notificación | JWT
POST | /notificaciones | Crear notificación (por correo del destinatario) | JWT
PATCH | /notificaciones/:id/read | Marcar una notificación como leída | JWT
PATCH | /notificaciones/read-all | Marcar todas las notificaciones como leídas | JWT
PATCH | /notificaciones/:id/archivar | Archivar una notificación | JWT
DELETE | /notificaciones/:id | Eliminar notificación (soft delete) | JWT
GET | /notificaciones/stream | Stream SSE en tiempo real | Token en query param

</body></html><!--EndFragment-->
</body>


---

## 3.11.2 Módulos Relevantes

### `modules/notificaciones/`

| Archivo | Descripción |
|---------|-------------|
| `notificaciones.controller.ts` | Recibe peticiones HTTP, extrae parámetros y llama al service |
| `notificaciones.service.ts` | Lógica de negocio: valida datos, orquesta repositorio, email y WhatsApp |
| `notificaciones.repository.ts` | Consultas a BD via Prisma (`findMany`, `count`, `update`, `create`) |
| `notificaciones.events.ts` | `EventEmitter` interno para comunicación en tiempo real |
| `notificaciones-stream.routes.ts` | Ruta SSE que mantiene conexión abierta con el cliente |

### `modules/whatsapp/`

| Archivo | Descripción |
|---------|-------------|
| `whatsapp.service.ts` | Función `enviarMensajeWhatsapp()` via Evolution API |
| `whatsapp.notifications.ts` | Notificaciones específicas: registro, pago, blog, contraseña |

### `modules/email/`

| Archivo | Descripción |
|---------|-------------|
| `notification-email.service.ts` | Envío de correos transaccionales via SMTP |

---

## 3.11.3 Lógica de Negocio

### Filtros soportados en `GET /notificaciones`

| Filtro | Descripción |
|--------|-------------|
| `todas` (default) | Notificaciones no eliminadas y no archivadas |
| `leida` | No eliminadas, no archivadas, `leida = true` |
| `no leida` | No eliminadas, no archivadas, `leida = false` |
| `archivada` | No eliminadas, `archivada = true` |

---

### Soft delete

Al eliminar una notificación, el campo `eliminada` pasa a `true` pero el registro permanece en la base de datos. Todas las consultas incluyen `WHERE eliminada = false`. Esto preserva el historial y evita errores de integridad referencial.

---

### Flujo completo al crear una notificación (`POST /notificaciones`)

1. El controller extrae el `usuarioId` del JWT y el body (`correo`, `titulo`, `mensaje`).
2. El service normaliza y valida que ningún campo esté vacío.
3. Busca el usuario en BD por correo (`findUserByCorreo`). Si no existe → lanza `ServiceError` con status `404`.
4. Crea el registro en tabla `notificacion` con `leida=false`, `archivada=false`, `eliminada=false`.
5. Llama a `emitNotificationEvent(usuarioId, 'created', notificationId)` para notificar en tiempo real vía SSE.
6. Si `usuario.notificacion_email === true` → llama a `sendNotificationEmail()` con título y mensaje.
7. Si `usuario.notificacion_whatsapp === true` → busca el teléfono con `principal: true` → llama a `enviarMensajeWhatsapp()`.
8. Los pasos 6 y 7 están en bloques `try/catch` independientes: si fallan, el error solo se registra en consola y la notificación en la app se creó correctamente.

---

### SSE — Server-Sent Events

El cliente abre `GET /notificaciones/stream?token=<jwt>`.

**Autenticación reforzada:**
1. El backend valida el token con `verifyJwtToken()`.
2. Adicionalmente verifica que exista una sesión activa en la tabla `sesion` con `findActiveSessionByToken()`. Esto es más seguro que solo validar el JWT porque detecta sesiones cerradas manualmente.

**Suscripción:**
Una vez autenticado, el backend suscribe al `EventEmitter` del usuario vía `subscribeToNotificationEvents(usuarioId, listener)`. Cada evento que ocurra se escribe inmediatamente en la conexión abierta.

**Formato de los eventos:**
```
event: created
data: {"type":"created","userId":42,"notificationId":15,"timestamp":"..."}
```

**Eventos disponibles:**

| Evento | Descripción |
|--------|-------------|
| `connected` | Se emite al establecer la conexión |
| `created` | Nueva notificación creada |
| `read` | Una notificación marcada como leída |
| `read-all` | Todas las notificaciones marcadas como leídas |
| `deleted` | Notificación eliminada |
| `archived` | Notificación archivada |