<html>
<body>
<!--StartFragment--><html><head></head><body><h1>2.5 Épica: Sign In / Sign Up — Frontend</h1>
<hr>
<h2>Tabla de Contenidos</h2>
<ul>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#251-rutas">2.5.1 Rutas</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#252-componentes-clave">2.5.2 Componentes Clave</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#253-flujo-de-interacci%C3%B3n">2.5.3 Flujo de Interacción</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#254-estados-y-ux">2.5.4 Estados y UX</a></li>
</ul>
<hr>
<h2>2.5.1 Rutas</h2>

Ruta | Componente Página | Descripción
-- | -- | --
/sign-in | sign-in/page.tsx | Inicio de sesión
/sign-in/verify-2fa | sign-in/verify-2fa/page.tsx | Verificación 2FA en login
/sign-up | sign-up/page.tsx | Registro de nuevo usuario
/forgot-password | forgot-password/page.tsx | Recuperar contraseña
/reset-password | reset-password/page.tsx | Restablecer contraseña mediante token
/verify-email | verify-email/page.tsx | Verificar correo electrónico
/verify-2fa | verify-2fa/page.tsx | Configurar 2FA
/auth/google/callback | auth/google/callback/page.tsx | Callback OAuth de Google

</body></html><!--EndFragment-->
</body>
</html># 2.5 Épica: Sign In / Sign Up — Frontend

---

## Tabla de Contenidos

- [[2.5.1 Rutas](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#251-rutas)](#251-rutas)
- [[2.5.2 Componentes Clave](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#252-componentes-clave)](#252-componentes-clave)
- [[2.5.3 Flujo de Interacción](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#253-flujo-de-interacci%C3%B3n)](#253-flujo-de-interacción)
- [[2.5.4 Estados y UX](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#254-estados-y-ux)](#254-estados-y-ux)

---

## 2.5.1 Rutas

| Ruta | Componente Página | Descripción |
|------|------------------|-------------|
| `/sign-in` | `sign-in/page.tsx` | Inicio de sesión |
| `/sign-in/verify-2fa` | `sign-in/verify-2fa/page.tsx` | Verificación 2FA en login |
| `/sign-up` | `sign-up/page.tsx` | Registro de nuevo usuario |
| `/forgot-password` | `forgot-password/page.tsx` | Recuperar contraseña |
| `/reset-password` | `reset-password/page.tsx` | Restablecer contraseña mediante token |
| `/verify-email` | `verify-email/page.tsx` | Verificar correo electrónico |
| `/verify-2fa` | `verify-2fa/page.tsx` | Configurar 2FA |
| `/auth/google/callback` | `auth/google/callback/page.tsx` | Callback OAuth de Google |

---

## 2.5.2 Componentes Clave

### Sign In

**`app/sign-in/page.tsx`**
Renderiza la pantalla principal de inicio de sesión. Integra el formulario de autenticación y mantiene una vista centrada, enfocada en el acceso del usuario al sistema.

---

**`components/layout/auth/formularioSignIn.tsx`**
Componente principal del inicio de sesión. Administra:
- Ingreso con correo y contraseña
- Validaciones de campos y mensajes de error/éxito
- Visibilidad de contraseña y estados de carga
- Autenticación con redes vinculadas (Google, Facebook, Discord, LinkedIn)
- Solicitud de link mágico
- Activación de cuentas desactivadas
- Sesión en `localStorage`, expiración local y eventos globales de autenticación

**Estado principal:**
correo, contraseña, errores de validación, mensajes de error/éxito, estados de carga, visibilidad de contraseña, estado del formulario de link mágico, correo para link mágico, estado del modal de activación, método de activación, contraseña de activación, código de activación, correo de activación, errores de activación, temporizador de reenvío, estados de carga por proveedor (Google, Facebook, Discord, LinkedIn).

**Funciones principales:**
validar campos, iniciar sesión con correo/contraseña, guardar sesión, limpiar sesión local, guardar verificación 2FA pendiente, redirigir post-login, solicitar/reenviar link mágico, iniciar sesión social, abrir modal de activación, activar cuenta por contraseña, solicitar código de activación, activar cuenta por código, cerrar modal de activación.

---

**`app/sign-in/verify-2fa/page.tsx`**
Renderiza la pantalla de verificación en dos pasos. Esta ruta se utiliza cuando el backend indica que el usuario requiere 2FA antes de completar el inicio de sesión.

---

**`components/layout/auth/TwoFactorVerificationForm.tsx`**
Gestiona el ingreso del código 2FA. Recupera desde `localStorage` los datos pendientes de verificación, permite ingresar un código numérico de 6 dígitos, valida el código con el backend, guarda la sesión cuando la verificación es correcta y permite reenviar el código con temporizador de espera.

---

### Sign Up

**`app/sign-up/page.tsx`**
Renderiza la pantalla principal de registro. Integra el formulario de creación de cuenta tradicional y los botones de registro mediante redes vinculadas.

---

**`components/layout/auth/formularioSignUp.tsx`**
Formulario principal de registro. Administra los campos de correo, nombre, apellido, teléfono, contraseña y confirmación de contraseña. Valida los datos en tiempo real, muestra errores por campo, permite mostrar/ocultar contraseñas, envía la solicitud de registro al backend y redirige a `/verify-email` cuando el registro requiere confirmación por código.

**Estado principal:**
datos del formulario, errores por campo, campos tocados, visibilidad de contraseña, visibilidad de confirmación de contraseña, error del servidor, estado de envío.

**Funciones principales:**
validaciones de nombre, apellido, teléfono, correo, contraseña y confirmación; manejo de cambios de campos y eventos blur; cancelación del formulario; validación general; envío del registro; guardado temporal del token de verificación; redirección hacia `/verify-email`.

---

**Componentes de registro social**

| Componente | Proveedor |
|------------|-----------|
| `google/GoogleRegisterButton.tsx` | Google |
| `facebook/FacebookRegisterButton.tsx` | Facebook |
| `discord/DiscordRegisterButton.tsx` | Discord |
| `linkedin/LinkedInRegisterButton.tsx` | LinkedIn |

Cada botón abre una ventana emergente hacia el endpoint correspondiente del backend y espera una respuesta mediante `postMessage`. Si el registro social es exitoso, guarda la sesión y redirige al usuario a la aplicación.

**Toast de éxito:** `RegisterSuccessToast.tsx`

---

### Verificación y sesión

**`app/verify-email/page.tsx`**
Pantalla de verificación de correo posterior al registro. Recupera desde `sessionStorage` el token temporal de registro, el correo pendiente y la contraseña pendiente. Permite ingresar el código recibido por correo, verificarlo con el backend, crear la cuenta definitivamente y guardar la sesión del usuario.

---

**`app/magic-link-sent/page.tsx`**
Procesa el token recibido mediante link mágico. Cuando el usuario abre el enlace desde su correo, la pantalla valida el token con el backend. Si el token es correcto, crea la sesión, guarda los datos del usuario y redirige a la aplicación.

---

**`lib/validators/auth.ts`**
Centraliza validaciones reutilizables de autenticación: formato de correo y reglas mínimas de contraseña.

---

**`lib/session.ts`**
Normaliza los datos del usuario autenticado antes de guardarlos en almacenamiento local. Construye una estructura consistente de sesión para toda la aplicación.

---

## 2.5.3 Flujo de Interacción

### A. Inicio de sesión tradicional

1. El usuario ingresa a `/sign-in` e introduce correo y contraseña.
2. El frontend valida formato del correo y presencia de contraseña.
3. Al presionar **Iniciar sesión**, se normaliza el correo a minúsculas, se limpian errores previos, se elimina la sesión local anterior y se envía `POST /api/auth/login`.
4. **Credenciales correctas sin 2FA:** el backend devuelve token y datos básicos del usuario. El frontend guarda el token en `localStorage`, almacena nombre, correo, avatar y expiración local, dispara eventos globales de autenticación y redirige a la página principal (o ruta pendiente guardada antes del login).
5. **Credenciales incorrectas:** se muestra el mensaje de error sin redirigir.

---

### B. Inicio de sesión con 2FA

1. El backend responde indicando que se requiere 2FA y devuelve los datos necesarios.
2. El frontend guarda la información pendiente en `localStorage` y redirige a `/sign-in/verify-2fa`.
3. El usuario ingresa el código de 6 dígitos y presiona **Verificar código** → `POST /api/auth/verify-2fa`.
4. **Código correcto:** el backend crea la sesión final. El frontend elimina los datos temporales, guarda la sesión y redirige.
5. **Código incorrecto o expirado:** se muestra error. Se puede reenviar el código vía `POST /api/auth/resend-2fa`.

---

### C. Inicio de sesión con redes vinculadas

| Proveedor | Endpoint |
|-----------|----------|
| Google | `/api/auth/google/login` |
| Facebook | `/api/auth/facebook/login` |
| Discord | `/api/auth/discord/login` |
| LinkedIn | `/api/auth/linkedin/login` |

1. Al seleccionar un proveedor, el frontend abre una ventana emergente hacia el endpoint correspondiente.
2. El backend redirige al proveedor externo; al completar, procesa el callback y devuelve el resultado vía `postMessage`.
3. **Exitoso:** el frontend recibe el token, valida la sesión, guarda los datos y redirige.
4. **Falla o cancelación:** se muestra un mensaje de error sin crear sesión.

---

### D. Ingreso mediante link mágico

1. El usuario selecciona la opción de link mágico en `/sign-in`. El formulario cambia a una vista donde solo se solicita el correo.
2. Introduce su correo → `POST /api/auth/magic-link/request`.
3. El backend genera el enlace temporal y lo envía al correo. El frontend muestra confirmación.
4. Al abrir el enlace, el usuario llega a `/magic-link-sent` con el token → `POST /api/auth/magic-link/login`.
5. **Token válido:** se crea la sesión y se redirige a la aplicación.
6. **Token expirado, alterado o ya usado:** se muestra error; no se crea sesión.

---

### E. Activación de cuenta desactivada

1. El backend responde con `403` y el mensaje `"Esta cuenta está desactivada"`.
2. El formulario muestra una alerta con la opción **Activar cuenta**, que abre un modal con el correo parcialmente enmascarado.
3. El usuario elige entre dos métodos:

**Por contraseña:**
- Ingresa su contraseña actual → `POST /api/auth/activate-by-password`.
- El backend valida y activa la cuenta. El frontend cierra el modal, limpia los campos y muestra mensaje de éxito.

**Por código de verificación:**
- El frontend solicita el código → `POST /api/auth/request-activation-code`.
- El usuario ingresa el código de 6 dígitos → `POST /api/auth/activate-by-code`.
- El backend valida, activa la cuenta y marca el código como usado. El frontend muestra éxito y cierra el modal.

---

### F. Reenvío de código de activación

- El modal muestra un temporizador de 60 segundos: `"Reenviar en 0:59"`.
- Al llegar a cero, aparece la opción **Volver a enviar** → `POST /api/auth/request-activation-code`.
- El nuevo código reemplaza al anterior; solo el más reciente queda disponible.

---

### G. Registro tradicional

1. El usuario ingresa a `/sign-up` y completa: correo, nombre, apellido, teléfono, contraseña y confirmación.
2. El formulario valida en tiempo real: letras para nombre/apellido, números para teléfono, reglas de contraseña, coincidencia de confirmación.
3. Al presionar **Registrarse** → `POST /api/auth/register`.
4. El backend valida que el correo no esté registrado, genera un código de verificación y devuelve un token temporal.
5. El frontend guarda correo, contraseña y token en `sessionStorage` y redirige a `/verify-email`.

---

### H. Verificación de correo posterior al registro

1. En `/verify-email`, el usuario ingresa el código recibido por correo → `POST /api/auth/verify-register`.
2. **Código correcto:** el backend crea la cuenta y la sesión. El frontend guarda la sesión en `localStorage`, elimina los datos temporales de `sessionStorage` y redirige.
3. **Código incorrecto o expirado:** se muestra error. Se puede reenviar → `POST /api/auth/resend-register-code`.

---

### I. Registro con redes vinculadas

| Proveedor | Endpoint |
|-----------|----------|
| Google | `/api/auth/google/register` |
| Facebook | `/api/auth/facebook/register` |
| Discord | `/api/auth/discord/register` |
| LinkedIn | `/api/auth/linkedin/register` |

1. Se abre ventana emergente; el backend procesa el callback y valida si la cuenta puede crearse.
2. **Exitoso:** se devuelve token vía `postMessage`, el frontend guarda la sesión, emite eventos globales y redirige.
3. **Correo ya existe, proveedor falla o usuario cancela:** se muestra error.

---

## 2.5.4 Estados y UX

| Estado | Comportamiento |
|--------|----------------|
| **Carga en login** | Botón en estado de carga; nuevos envíos bloqueados para evitar duplicaciones |
| **Campos inválidos en login** | Mensajes de obligatoriedad o formato debajo del campo correspondiente |
| **Contraseña visible/oculta** | Botón toggle de ver/ocultar contraseña |
| **Cuenta no registrada** | Mensaje indicando que el usuario puede registrarse para crear una cuenta |
| **Cuenta desactivada** | Mensaje `"Esta cuenta está desactivada"` + opción **Activar cuenta** |
| **Modal de activación** | Correo enmascarado; cierre con X, clic fuera, botón Cancelar o tecla Escape |
| **Activación por contraseña** | Botón **Confirmar** habilitado solo cuando el campo tiene contenido válido |
| **Activación por código** | Campo numérico de 6 dígitos; botón habilitado solo cuando el código está completo |
| **Reenvío de código** | Bloqueado 60 segundos; al finalizar el contador se habilita la opción |
| **Error en activación** | Mensaje mostrado dentro del modal sin cerrarlo |
| **Activación exitosa** | Modal se cierra, se limpia la contraseña y aparece mensaje de éxito |
| **Carga social** | Cada proveedor tiene su propio estado de carga; evita doble ejecución del flujo |
| **Pop-up bloqueado** | Mensaje solicitando habilitar ventanas emergentes en el navegador |
| **Social cancelado** | Mensaje indicando que la operación fue cancelada |
| **Timeout social** | Se cierra el flujo y se muestra mensaje de expiración |
| **Link mágico enviado** | Mensaje confirmando que el enlace fue enviado al correo |
| **Link mágico inválido/expirado** | Mensaje de error; no se crea sesión |
| **Errores por campo en registro** | Mensajes debajo de cada input; botón deshabilitado mientras haya campos inválidos |
| **Registro en proceso** | Botón en estado de carga para evitar múltiples solicitudes |
| **Verificación de correo** | Muestra el correo destino; botón en estado de carga durante la verificación |
| **Reenvío de código de registro** | Temporizador antes de permitir reenviar el código |
| **Sin conexión** | El frontend evita ejecutar solicitudes y muestra aviso de red |
| **Error de servidor** | Mensaje genérico de error de conexión |
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3.4 Épica: Sign In / Sign Up — Backend</h1>
<hr>
<h2>Tabla de Contenidos</h2>
<ul>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#341-endpoints">3.4.1 Endpoints</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#342-m%C3%B3dulos-relevantes">3.4.2 Módulos Relevantes</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#343-l%C3%B3gica-de-negocio">3.4.3 Lógica de Negocio</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#344-modelos-de-datos">3.4.4 Modelos de Datos</a></li>
<li><a href="https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#variables-de-entorno">Variables de Entorno</a></li>
</ul>
<hr>
<h2>3.4.1 Endpoints</h2>
<h3>Autenticación general</h3>

Método | Endpoint | Descripción | Auth
-- | -- | -- | --
POST | /api/auth/login | Iniciar sesión con correo y contraseña | Público
POST | /api/auth/register | Iniciar registro tradicional y enviar código de verificación al correo | Público
POST | /api/auth/verify-register | Verificar código de registro, crear usuario y generar sesión | Público / Token temporal
POST | /api/auth/resend-register-code | Reenviar código de verificación de registro | Token temporal
POST | /api/auth/verify-2fa | Verificar código 2FA y completar inicio de sesión | Público / Datos 2FA pendientes
POST | /api/auth/resend-2fa | Reenviar código de verificación 2FA | Público / userId pendiente
GET | /api/auth/me | Validar sesión activa y devolver datos del usuario autenticado | JWT
POST | /api/auth/logout | Cerrar sesión activa del usuario | JWT
POST | /api/auth/magic-link/request | Solicitar link mágico de inicio de sesión | Público
POST | /api/auth/magic-link/resend | Reenviar link mágico al correo | Público
POST | /api/auth/magic-link/login | Iniciar sesión usando un magic link válido | Token en body
POST | /api/auth/forgot-password | Solicitar enlace de recuperación de contraseña | Público
POST | /api/auth/reset-password | Restablecer contraseña mediante token de recuperación | Token en body
POST | /api/auth/activate-by-password | Activar cuenta desactivada usando contraseña actual | Público
POST | /api/auth/request-activation-code | Solicitar código de activación de cuenta por correo | Público
POST | /api/auth/activate-by-code | Activar cuenta desactivada mediante código de verificación | Público
POST | /api/auth/activate-2fa | Activar verificación en dos pasos | JWT
POST | /api/auth/deactivate-2fa | Desactivar verificación en dos pasos | JWT
GET | /api/auth/2fa-status | Consultar si el usuario tiene 2FA activo | JWT

</body></html><!--EndFragment-->
</body>
</html># 3.4 Épica: Sign In / Sign Up — Backend

---

## Tabla de Contenidos

- [[3.4.1 Endpoints](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#341-endpoints)](#341-endpoints)
- [[3.4.2 Módulos Relevantes](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#342-m%C3%B3dulos-relevantes)](#342-módulos-relevantes)
- [[3.4.3 Lógica de Negocio](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#343-l%C3%B3gica-de-negocio)](#343-lógica-de-negocio)
- [[3.4.4 Modelos de Datos](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#344-modelos-de-datos)](#344-modelos-de-datos)
- [[Variables de Entorno](https://claude.ai/chat/50e4c7a5-25b8-4b68-9de4-038ccb53fdf9#variables-de-entorno)](#variables-de-entorno)

---

## 3.4.1 Endpoints

### Autenticación general

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `POST` | `/api/auth/login` | Iniciar sesión con correo y contraseña | Público |
| `POST` | `/api/auth/register` | Iniciar registro tradicional y enviar código de verificación al correo | Público |
| `POST` | `/api/auth/verify-register` | Verificar código de registro, crear usuario y generar sesión | Público / Token temporal |
| `POST` | `/api/auth/resend-register-code` | Reenviar código de verificación de registro | Token temporal |
| `POST` | `/api/auth/verify-2fa` | Verificar código 2FA y completar inicio de sesión | Público / Datos 2FA pendientes |
| `POST` | `/api/auth/resend-2fa` | Reenviar código de verificación 2FA | Público / userId pendiente |
| `GET` | `/api/auth/me` | Validar sesión activa y devolver datos del usuario autenticado | JWT |
| `POST` | `/api/auth/logout` | Cerrar sesión activa del usuario | JWT |
| `POST` | `/api/auth/magic-link/request` | Solicitar link mágico de inicio de sesión | Público |
| `POST` | `/api/auth/magic-link/resend` | Reenviar link mágico al correo | Público |
| `POST` | `/api/auth/magic-link/login` | Iniciar sesión usando un magic link válido | Token en body |
| `POST` | `/api/auth/forgot-password` | Solicitar enlace de recuperación de contraseña | Público |
| `POST` | `/api/auth/reset-password` | Restablecer contraseña mediante token de recuperación | Token en body |
| `POST` | `/api/auth/activate-by-password` | Activar cuenta desactivada usando contraseña actual | Público |
| `POST` | `/api/auth/request-activation-code` | Solicitar código de activación de cuenta por correo | Público |
| `POST` | `/api/auth/activate-by-code` | Activar cuenta desactivada mediante código de verificación | Público |
| `POST` | `/api/auth/activate-2fa` | Activar verificación en dos pasos | JWT |
| `POST` | `/api/auth/deactivate-2fa` | Desactivar verificación en dos pasos | JWT |
| `GET` | `/api/auth/2fa-status` | Consultar si el usuario tiene 2FA activo | JWT |

### Redes vinculadas

| Método | Endpoint | Descripción | Auth |
|--------|----------|-------------|------|
| `GET` | `/api/auth/google/login` | Iniciar flujo de inicio de sesión con Google | Público |
| `GET` | `/api/auth/google/register` | Iniciar flujo de registro con Google | Público |
| `GET` | `/api/auth/google/callback` | Callback OAuth de Google (login, registro o vinculación) | OAuth code/state |
| `GET` | `/api/auth/facebook/login` | Iniciar flujo de inicio de sesión con Facebook | Público |
| `GET` | `/api/auth/facebook/register` | Iniciar flujo de registro con Facebook | Público |
| `GET` | `/api/auth/facebook/callback` | Callback OAuth de Facebook | OAuth code/state |
| `GET` | `/api/auth/discord/login` | Iniciar flujo de inicio de sesión con Discord | Público |
| `GET` | `/api/auth/discord/register` | Iniciar flujo de registro con Discord | Público |
| `GET` | `/api/auth/discord/callback` | Callback OAuth de Discord | OAuth code/state |
| `GET` | `/api/auth/linkedin/login` | Iniciar flujo de inicio de sesión con LinkedIn | Público |
| `GET` | `/api/auth/linkedin/register` | Iniciar flujo de registro con LinkedIn | Público |
| `GET` | `/api/auth/linkedin/callback` | Callback OAuth de LinkedIn | OAuth code/state |
| `GET` | `/api/auth/social-links` | Consultar redes sociales vinculadas del usuario | JWT |
| `DELETE` | `/api/auth/social-links/:provider` | Desvincular una red social | JWT |

---

## 3.4.2 Módulos Relevantes

### `modules/auth/`

**`auth.controller.ts`**
Recibe las peticiones HTTP principales de autenticación. Extrae datos del body, headers o token, llama al service correspondiente y devuelve respuestas con estados HTTP adecuados. Gestiona login, registro, verificación de registro, 2FA, magic link, logout, recuperación de contraseña y activación de cuenta.

**`auth.service.ts`**
Contiene la lógica de negocio central de autenticación. Valida credenciales, normaliza correos, controla intentos fallidos, bloqueos temporales, cuentas desactivadas, creación de sesiones, generación de JWT, verificación 2FA, registro con código, magic links, recuperación de contraseña y activación de cuenta.

**`auth.repository.ts`**
Centraliza las operaciones contra base de datos mediante Prisma. Consulta usuarios, crea usuarios, crea sesiones, invalida sesiones, gestiona códigos 2FA, crea magic links, activa usuarios y administra registros de redes vinculadas.

**`magic-link-email.service.ts`**
Construye y envía el correo transaccional del link mágico. Recibe correo destino, nombre de usuario, enlace generado y tiempo de expiración.

---

### `modules/auth/google/`

| Archivo | Descripción |
|---------|-------------|
| `google.controller.ts` | Inicia login, registro y vinculación con Google. Construye la URL OAuth, procesa el callback y responde a la ventana principal mediante `postMessage`. |
| `google.service.ts` | Intercambia el `code` de Google por tokens, obtiene la información del usuario, valida correo, resuelve si corresponde login/registro/vinculación y crea sesión en PropBol. |
| `google.repository.ts` | Busca usuarios por ID externo, correo y sesión activa. Crea registros en `autenticacion_social`. |
| `google.types.ts` | Define tipos de respuesta, errores y payloads del flujo de autenticación con Google. |

### `modules/auth/facebook/`

| Archivo | Descripción |
|---------|-------------|
| `facebook.controller.ts` | Inicia login, registro y vinculación con Facebook. Construye URL OAuth, procesa callback y comunica resultado al frontend mediante `postMessage`. |
| `facebook.service.ts` | Intercambia el código OAuth, obtiene datos del perfil, valida correo, crea usuario si corresponde, vincula cuentas o genera sesión. |
| `facebook.repository.ts` | Gestiona consultas y persistencia de vínculos de Facebook en `autenticacion_social`. |
| `facebook.types.ts` | Define tipos de tokens, perfil, errores y respuestas del flujo de Facebook. |

### `modules/auth/discord/`

| Archivo | Descripción |
|---------|-------------|
| `discord.controller.ts` | Gestiona login, registro y vinculación con Discord. Redirige a OAuth, procesa callback y retorna resultado a la ventana principal. |
| `discord.service.ts` | Procesa intercambio de código por token, consulta información del usuario Discord, valida correo, crea sesión, registra o vincula cuenta. |
| `discord.repository.ts` | Administra las consultas asociadas a usuarios y vínculos sociales de Discord. |
| `discord.types.ts` | Define tipos de respuesta, errores y datos externos del proveedor Discord. |

### `modules/auth/linkedin/`

| Archivo | Descripción |
|---------|-------------|
| `linkedin.controller.ts` | Gestiona login, registro y vinculación con LinkedIn. Construye URL OAuth, procesa callback y responde mediante `postMessage`. |
| `linkedin.service.ts` | Intercambia código OAuth por token, obtiene información del usuario, valida correo, crea sesión, registra o vincula cuenta. |
| `linkedin.repository.ts` | Gestiona operaciones de base de datos para vínculos sociales de LinkedIn. |
| `linkedin-token-crypto.ts` | Utilidades de cifrado y manejo seguro de tokens de LinkedIn. |
| `linkedin.types.ts` | Define tipos y errores específicos del proveedor LinkedIn. |

### `modules/auth/social-links/`

**`social-links.controller.ts`**
Expone endpoints para consultar redes vinculadas, desvincular proveedores y obtener información adicional de LinkedIn.

**`social-links.service.ts`**
Valida proveedores soportados, lista redes activas, controla que el usuario no elimine su único método de acceso activo y desactiva vínculos sociales cuando corresponde.

---

### `lib/`

| Archivo | Descripción |
|---------|-------------|
| `email.service.ts` | Servicio general de envío de correos: código de registro, código 2FA, código de activación y correos de recuperación de contraseña. |
| `cache.service.ts` | Almacena temporalmente hashes de códigos de registro y valida que el usuario use el código más reciente. |
| `prisma.client.ts` | Inicializa el cliente Prisma usado por los repositorios. |

### `middleware/`

**`auth.middleware.ts`**
Valida JWT en rutas protegidas. Extrae el token del header `Authorization`, verifica sesión activa y agrega `req.user`.

### `utils/`

**`jwt.ts`**
Genera y valida tokens JWT usados para sesiones de autenticación.

---

### Archivos relevantes (rutas API)

- `api/auth/register.ts`
- `api/auth/login.ts`
- `api/auth/logout.ts`
- `api/auth/me.ts`
- `api/auth/forgot-password.ts`
- `api/auth/reset-password.ts`
- `api/auth/verify-register.ts`
- `api/auth/verify-password.ts`
- `modules/auth/` (todos los providers OAuth)
- `middleware/auth.middleware.ts`
- `middleware/validarJWT.ts`

---

## 3.4.3 Lógica de Negocio

### Medios de autenticación soportados

| Medio | Uso principal | Estado |
|-------|--------------|--------|
| Correo y contraseña | Login tradicional | Disponible |
| Registro con código | Creación de cuenta validando correo | Disponible |
| Google | Login, registro y vinculación | Disponible |
| Facebook | Login, registro y vinculación | Disponible |
| Discord | Login, registro y vinculación | Disponible |
| LinkedIn | Login, registro y vinculación | Disponible |
| Magic Link | Inicio de sesión sin contraseña | Disponible |
| 2FA por correo | Segundo factor después de login tradicional | Disponible |
| Activación de cuenta | Recuperar acceso a cuenta desactivada | Disponible |

---

### Flujo completo de inicio de sesión tradicional

1. El usuario envía correo y contraseña mediante `POST /api/auth/login`.
2. El controller extrae `correo` y `password` del body y llama a `loginService()`.
3. El service normaliza el correo con `trim().toLowerCase()` y valida que los campos no estén vacíos.
4. Antes de validar credenciales, verifica si el correo está bloqueado temporalmente por intentos fallidos. El sistema permite hasta **5 intentos fallidos**; al superar el límite, bloquea el login durante **15 minutos** y responde `429`.
5. Si el usuario no existe → `404`.
6. Si la contraseña es incorrecta → incrementa el contador de intentos y responde `401`; si alcanza el límite → `429`.
7. Si la contraseña es correcta → limpia el contador de intentos fallidos.
8. Si `user.activo === false` → responde `403` con `"Esta cuenta está desactivada"`.
9. Si `two_factor_activo = true`: genera un código de 6 dígitos, guarda su hash en `codigo_2fa`, invalida códigos anteriores, envía el código por correo y responde con `requires2FA = true`. No se crea sesión.
10. Si no tiene 2FA: genera un JWT, crea un registro en la tabla `sesion` con expiración de 1 hora y responde con token y datos básicos del usuario.

---

### Flujo completo de verificación 2FA

1. El frontend redirige a `/sign-in/verify-2fa` con los datos pendientes.
2. El usuario ingresa el código de 6 dígitos → `POST /api/auth/verify-2fa`.
3. El service valida que `userId` y `codigo` existan, y que el código tenga exactamente 6 dígitos numéricos.
4. Busca el usuario en BD. Si no existe → `404`. Si no tiene 2FA activo → `400`.
5. Busca el código activo más reciente en `codigo_2fa`. Si no existe → `401`.
6. Si el código expiró → lo marca como inactivo y responde que el código expiró.
7. Si el hash no coincide → incrementa intentos y responde `401`.
8. Si es correcto → marca el código como usado, genera JWT, crea sesión activa y devuelve usuario y token.

**Reenvío:** `POST /api/auth/resend-2fa` recibe `userId`, valida que el usuario tenga 2FA, genera un nuevo código de 6 dígitos, invalida los anteriores y envía el correo. Duración del código: **1 minuto**.

---

### Flujo completo de registro tradicional

1. El usuario envía `nombre`, `apellido`, `correo`, `teléfono`, `contraseña` y `confirmación` → `POST /api/auth/register`.
2. El service normaliza los datos (trim, correo a minúsculas) y valida campos obligatorios.
3. Valida que nombre y apellido no superen 30 caracteres.
4. Valida que `password` y `confirmPassword` coincidan.
5. Busca si ya existe un usuario con ese correo. Si existe → error de correo ya registrado.
6. Genera un código numérico de 6 dígitos, firmado junto al correo y un nonce usando HMAC con `JWT_SECRET`.
7. Genera un `verificationToken` con propósito `pending-register`, datos del usuario, nonce y firma del código.
8. Guarda en caché el hash del último código enviado para ese correo.
9. Envía el código al correo mediante `enviarCodigoRegistro()` y responde con:
   - `email`
   - `verificationToken`
   - `requiresEmailVerification: true`
   - `expiresInMinutes: 5`

---

### Verificación de correo y creación definitiva de cuenta

1. El usuario envía el código → `POST /api/auth/verify-register` con `verificationToken`, `codigo` y `password`.
2. El service verifica el `verificationToken` con `JWT_SECRET`.
3. Si el token expiró o no tiene propósito `pending-register` → responde que el código expiró o es inválido.
4. Recalcula la firma HMAC. Si no coincide → código inválido.
5. Compara el hash del código ingresado contra el hash en caché (último código enviado). Si no coincide → responde que el código fue reemplazado y debe usarse el más reciente.
6. Si el correo ya fue registrado mientras el usuario verificaba → `409`.
7. Si todo es correcto: crea el usuario en tabla `usuario`, asigna rol `VISITANTE`, crea teléfono principal si fue enviado, elimina el código temporal de caché, genera JWT, crea sesión y devuelve usuario y token.

**Reenvío:** `POST /api/auth/resend-register-code` valida el token pendiente, genera un nuevo código/nonce, actualiza la firma HMAC y el hash en caché. El código anterior queda inválido.

---

### Flujo completo de activación de cuenta desactivada

Si durante `POST /api/auth/login` el usuario existe, la contraseña es correcta y `user.activo === false`, el backend responde `403` con `"Esta cuenta está desactivada"`.

**Activación por contraseña** → `POST /api/auth/activate-by-password`
```json
{ "correo": "usuario@correo.com", "password": "contraseña" }
```
El service normaliza el correo, busca al usuario, verifica que esté desactivado y que la contraseña sea correcta. Si todo es válido → `activo = true`, `desactivado_en = null`. Responde: `"Cuenta activada correctamente. Ya puedes iniciar sesión."`

**Activación por código:**

1. `POST /api/auth/request-activation-code` con `{ "correo": "..." }`: genera un código de 6 dígitos, invalida códigos activos anteriores del mismo usuario, guarda el hash en `codigo_2fa` y envía el código al correo. Duración: **1 minuto**.

2. `POST /api/auth/activate-by-code` con `{ "correo": "...", "codigo": "123456" }`: valida el código, verifica que no haya expirado ni sido reemplazado. Si es correcto → activa la cuenta. Responde: `"Cuenta activada correctamente. Ya puedes iniciar sesión."`

---

### Flujo completo de Magic Link

1. `POST /api/auth/magic-link/request`: el service valida el correo, busca el usuario, valida límites de solicitud:
   - Cooldown de **60 segundos** entre envíos.
   - Máximo **3 solicitudes** en una ventana de 5 minutos.
   - Bloqueo si ya existe una solicitud en proceso.
2. Si pasa las validaciones: genera un JWT con propósito `magic-link-login`, `userId`, correo y nonce. Guarda el **hash** del token en la tabla `magic_link` (el token real no se guarda). Invalida magic links activos anteriores. Construye el enlace:
   ```
   FRONTEND_URL/magic-link-sent?token=<magicToken>
   ```
   El magic link expira en **15 minutos** y solo puede usarse **una vez**.

3. `POST /api/auth/magic-link/login`: verifica el JWT, calcula el hash del token recibido y busca el registro en `magic_link`.
   - No existe → enlace no reconocido.
   - Ya fue usado → `"El magic link ya fue utilizado"`.
   - Invalidado por uno nuevo → usar el enlace más reciente.
   - Expirado → lo desactiva y responde que el enlace expiró.
   - Usuario o correo no coinciden → error de seguridad.
   - Usuario desactivado → `403`.
   - Todo correcto → marca como usado, invalida sesiones anteriores, genera sesión con `metodo_auth = "magic_link"`, devuelve token y usuario.

---

### Flujo de inicio de sesión con redes vinculadas

1. El frontend abre ventana emergente hacia `GET /api/auth/{proveedor}/login`.
2. El controller construye la URL OAuth del proveedor con `client_id`, `redirect_uri`, `response_type=code`, `scope` y `state=login`.
3. El proveedor autentica al usuario y redirige al callback del backend.
4. Si el proveedor devuelve error → responde mediante `postMessage` con evento de error.
5. Si el código es válido → el service intercambia el código por tokens del proveedor y obtiene:
   - Identificador externo
   - Correo del proveedor
   - Nombre, apellido, avatar (cuando aplica)
6. Busca vínculo activo en `autenticacion_social`:
   - **Existe:** actualiza `ultimo_uso_en`, genera JWT, crea sesión → login exitoso.
   - **No existe, pero hay usuario con ese correo:** vincula automáticamente el proveedor y crea sesión.
   - **No existe usuario:** responde que la cuenta no está registrada; solicita registrarse primero.

---

### Flujo de registro con redes vinculadas

1. El frontend abre ventana emergente hacia `GET /api/auth/{proveedor}/register`.
2. El controller construye la URL OAuth con `state=register`.
3. Al recibir el callback, el backend obtiene los datos del usuario externo:
   - **Cuenta social ya registrada:** responde conflicto.
   - **Correo ya existe:** vincula el proveedor al usuario existente y crea sesión.
   - **Usuario nuevo:** crea cuenta en `usuario`, asigna rol `VISITANTE`, genera contraseña interna aleatoria, crea registro en `autenticacion_social`, genera JWT y crea sesión.
4. Responde a la ventana principal mediante `postMessage` con token y usuario.

---

### Flujo de vinculación de redes sociales

1. El usuario autenticado solicita la URL de vinculación → `GET /api/auth/{proveedor}/link-url` (requiere JWT).
2. El controller construye una URL OAuth con `state` en modo `link`, incluyendo el token de sesión actual.
3. Al recibir el callback, el backend decodifica el `state`.
4. Si `state.mode === "link"`:
   - Valida que la sesión siga activa.
   - Intercambia el código y obtiene el perfil externo.
   - Verifica que la cuenta social no esté vinculada a otro usuario.
   - Verifica que el usuario no tenga ya ese proveedor vinculado.
   - Si todo es válido → crea registro en `autenticacion_social` y responde con evento `propbol:social-link-success`.

---

### Flujo de desvinculación de redes sociales

`DELETE /api/auth/social-links/:provider` (requiere JWT)

1. El service valida que el `provider` esté entre los soportados: `google`, `facebook`, `discord`, `linkedin`.
2. Verifica que el usuario tenga esa red vinculada.
3. Cuenta cuántas redes sociales activas tiene el usuario. Si solo tiene una → no permite desvincularla para evitar pérdida del único método de acceso social.
4. Si es válido → marca el vínculo como inactivo en `autenticacion_social`.
5. Si el proveedor es LinkedIn → invalida otras sesiones asociadas al método `linkedin`.
6. Responde: `"La red social fue desvinculada correctamente."`

---

## 3.4.4 Modelos de Datos

### Tabla `usuario`

Campos relevantes para autenticación:

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único |
| `nombre` | Nombre del usuario |
| `apellido` | Apellido del usuario |
| `correo` | Correo electrónico |
| `password` | Hash de contraseña |
| `activo` | Estado de la cuenta |
| `desactivado_en` | Fecha de desactivación |
| `two_factor_activo` | Si tiene 2FA habilitado |
| `two_factor_metodo` | Método de 2FA configurado |
| `two_factor_activado_en` | Fecha de activación del 2FA |
| `rolId` | Rol asignado al usuario |
| `fechaRegistro` | Fecha de creación |

---

### Tabla `sesion`

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único |
| `token` | Token JWT de sesión |
| `fechaInicio` | Inicio de la sesión |
| `fechaExpiracion` | Expiración de la sesión |
| `estado` | `true` = activa, `false` = cerrada |
| `usuarioId` | FK al usuario |
| `metodo_auth` | Método usado para autenticarse |

Cada inicio de sesión crea una sesión activa. El logout cambia `estado` a `false`.

---

### Tabla `codigo_2fa`

Usada para verificación 2FA y activación de cuenta por código.

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único |
| `usuarioId` | FK al usuario |
| `codigoHash` | Hash del código (no se guarda en texto plano) |
| `creadoEn` | Fecha de creación |
| `expiraEn` | Fecha de expiración |
| `usadoEn` | Fecha de uso |
| `intentos` | Contador de intentos fallidos |
| `activo` | Si el código sigue vigente |

---

### Tabla `autenticacion_social`

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único |
| `usuarioId` | FK al usuario |
| `proveedor` | `google`, `facebook`, `discord`, `linkedin` |
| `correoProveedor` | Correo del proveedor externo |
| `idExterno` | ID del usuario en el proveedor |
| `vinculadoEn` | Fecha de vinculación |
| `activo` | Si el vínculo está activo |
| `token_acceso_cifrado` | Token de acceso cifrado |
| `token_expira_en` | Expiración del token (relevante en LinkedIn) |
| `ultimo_uso_en` | Último uso del vínculo |

Restricciones: combinación única entre `proveedor` e `idExterno`; combinación única entre `usuarioId` y `proveedor`.

---

### Tabla `magic_link`

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único |
| `usuario_id` | FK al usuario |
| `token_hash` | Hash del token (el token real no se guarda) |
| `correo` | Correo destino |
| `expira_en` | Expiración del enlace |
| `usado_en` | Fecha de uso |
| `activo` | Si el enlace está vigente |
| `creado_en` | Fecha de creación |
| `intentos_reenvio` | Contador de reenvíos |
| `ultimo_reenvio_en` | Fecha del último reenvío |
| `invalidado_en` | Fecha de invalidación |

---

### Tabla `recuperacion_password`

| Campo | Descripción |
|-------|-------------|
| `id` | Identificador único |
| `usuarioId` | FK al usuario |
| `token` | Token de recuperación |
| `expiraEn` | Expiración del token |
| `creadoEn` | Fecha de creación |
| `usadoEn` | Fecha de uso |
| `intentos` | Contador de intentos |
| `activo` | Si el token sigue vigente |

### Modelos de datos relacionados

- `usuario.ts` — Datos principales del usuario.
- `sesion.ts` — Registro de sesiones activas.
- `rol.ts` — Roles de usuario.
- `cambio_email.ts` — Solicitudes de cambio de email.

---

## Variables de Entorno

| Variable | Descripción |
|----------|-------------|
| `DATABASE_URL` | URL de conexión a PostgreSQL |
| `JWT_SECRET` | Secreto para firmar JWT y tokens temporales |
| `FRONTEND_URL` | URL base del frontend para redirecciones y magic links |
| `EMAIL_USER` | Cuenta emisora de correos transaccionales |
| `EMAIL_PASSWORD` | Contraseña o clave de aplicación para envío de correos |
| `GOOGLE_CLIENT_ID` | Client ID de Google OAuth |
| `GOOGLE_CLIENT_SECRET` | Client Secret de Google OAuth |
| `GOOGLE_CALLBACK_URL` | URL callback de Google |
| `FACEBOOK_CLIENT_ID` | Client ID de Facebook OAuth |
| `FACEBOOK_CLIENT_SECRET` | Client Secret de Facebook OAuth |
| `FACEBOOK_CALLBACK_URL` | URL callback de Facebook |
| `DISCORD_CLIENT_ID` | Client ID de Discord OAuth |
| `DISCORD_CLIENT_SECRET` | Client Secret de Discord OAuth |
| `DISCORD_CALLBACK_URL` | URL callback de Discord |
| `LINKEDIN_CLIENT_ID` | Client ID de LinkedIn OAuth |
| `LINKEDIN_CLIENT_SECRET` | Client Secret de LinkedIn OAuth |
| `LINKEDIN_CALLBACK_URL` | URL callback de LinkedIn |