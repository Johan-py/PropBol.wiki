# **Onboarding para nuevos desarrolladores (PropBol)**

**Objetivo:** Lograr que el nuevo desarrollador configure su entorno local, comprenda la arquitectura general del sistema (Frontend, Backend e Infraestructura) y complete su primera tarea de baja complejidad al finalizar su primera semana.

**Duración estimada:** 5 días laborables.

### **Día 1: Configuración del Entorno, Base de Datos y Ejecución Local**

El desarrollador debe enfocarse en eliminar la fricción técnica, de modo que el nuevo desarrollador comprenda la arquitectura del monorepo y logre levantar todos los servicios locales de manera independiente.

**Task 1: Instalación de prerrequisitos del sistema**

● Instalar **Node.js**: Asegurar la versión 20.x especificada en el motor del proyecto.

● Instalar **pnpm**: El gestor de paquetes requerido es la versión 10.33.0. Se debe instalar globalmente mediante npm install -g pnpm@10.33.0.

● Instalar **Docker** y **Docker Compose**: Herramientas necesarias para contenerizar el servicio de la base de datos.

○ En distribuciones de Linux, es necesario verificar que el demonio de Docker esté habilitado y corriendo.

**Task 2: Inicialización del Monorepo**

● Clonar el repositorio de la plataforma inmobiliaria.

● Examinar la estructura de espacios de trabajo (workspaces): El proyecto opera bajo un esquema de monorepo dividido en dos módulos principales, backend y frontend.

● Ejecutar el script de instalación en la raíz del proyecto:

pnpm run install:all

**Task 3: Configuración y levantamiento de la Base de Datos**

● Ubicar el archivo docker-compose.yml en la raíz. Este archivo orquesta el servicio db-social utilizando la imagen postgres:15-alpine.

● Levantar el contenedor en segundo plano ejecutando:

docker-compose up -d

● Configurar el cliente SQL local. La base de datos estará expuesta en el puerto local. Para ello solicitar las credenciales.

**Task 4: Variables de entorno y Prisma ORM (Backend)**

● Crear el archivo .env en el directorio backend/. Es fundamental definir la cadena de conexión para el ORM estructurada con las credenciales del paso anterior.

● Generar los artefactos del cliente de Prisma y aplicar las migraciones a la base de datos PostgreSQL. Se deben utilizar los scripts provistos en el entorno del backend:

pnpm --filter backend run prisma:generate

pnpm --filter backend run prisma:migrate

**Task 5: Ejecución y validación del entorno de desarrollo**

● Levantar ambos entornos simultáneamente desde la raíz del proyecto. El script designado utiliza concurrently para esta operación:

pnpm run dev

● Validar la ejecución revisando los logs de la terminal para confirmar que no existen errores de conexión a la base de datos o fallos en la resolución de módulos.

**Hito del día:** El desarrollador tiene el contenedor de PostgreSQL corriendo localmente, el esquema relacional sincronizado mediante Prisma, y los servidores de desarrollo de frontend y backend operando de manera concurrente sin advertencias bloqueantes.

### **Día 2: Backend, Base de Datos y APIs**

Profundización en la capa de datos y lógica de negocio. Se debe comprender la arquitectura del proyecto, los patrones de diseño que estamos utilizando y la navegación por el monorepo.

**Task 1: Gestión de credenciales y entorno**

● **Obtención de variables de entorno:** El archivo .env del frontend y backend configurado parcialmente el Día 1 requiere claves de APIs externas (Cloudinary, Google Auth, pasarelas de pago, JWT secrets). Para obtener el archivo .env.development completo, solicitar acceso al gestor de contraseñas del equipo.

● **Archivos .gitignore:** Revisar los archivos .gitignore tanto en la raíz como en las carpetas frontend/ y backend/ para entender qué archivos de configuración local están excluidos del control de versiones.

**Task 2: Arquitectura del Backend (Node.js, Express y Prisma)**

● **Estructura Modular:** En backend/src/modules/ se halla una arquitectura basada en módulos (por dominio), como auth/, properties/, users/, etc.

● **Patrón de Capas:** Ingresar al módulo (ej. publicacion/) y analizar la separación de responsabilidades:

○ \*.routes.ts: Definición de endpoints y asignación de middlewares (ej. validación JWT).

○ \*.controller.ts: Manejo de las peticiones HTTP (Request/Response) y derivación lógica.

○ \*.service.ts: Contiene la lógica de negocio pura.

○ \*.repository.ts: Capa de acceso a datos. Es el único lugar que debe interactuar directamente con la base de datos.

● **Exploración del ORM:** El archivo backend/prisma/schema.prisma se usa como source of truth para la base de datos. Se requiere de tiempo suficiente para leer las relaciones principales entre diferentes tablas. Ejecutar npx prisma studio en la terminal del backend para explorar la base de datos local mediante su interfaz gráfica.

**Task 3: Arquitectura del Frontend (Next.js App Router)**

● **Enrutamiento:** Navegar a frontend/src/app/. El proyecto utiliza el App Router de Next.js. Comprender la estructura de las carpetas y cómo define las rutas de la aplicación (ej. profile/, busqueda_mapa/, detalle-propiedad/).

● **Componentización:** Revisar frontend/src/components/. Están categorizados lógicamente (ej. layout/, filters/, ui/). Entender esta taxonomía evitará redundar con elementos ya creados.

● **Conexión con el Backend:** Analizar la carpeta frontend/src/services/ (ej. api.ts, properties.service.ts). Aquí centralizamos las llamadas HTTP hacia nuestro backend utilizando patrones limpios, separando la lógica de obtención de datos de los componentes visuales de React.

● **Gestión de Estado y Lógica:** Revisar frontend/src/hooks/ para ver los custom hooks (ej. useProperties.ts, useFilterLogic.ts) que encapsulan la lógica compleja de los componentes.

**Task 4: Flujo de Ejecución de una Petición (Ejercicio de Lectura)**

● Para consolidar lo aprendido, realizar el siguiente seguimiento en el código leyendo los archivos, sin programar:

1\. Buscar en el Frontend cómo se hace la petición al buscar un inmueble (frontend/src/services/ -> componente que lo llama).

2\. Ve al Backend y encuentra la ruta correspondiente en backend/src/modules/properties/properties.routes.ts.

3\. Sigue el flujo hacia el Controlador, luego al Servicio, y finalmente al Repositorio.

**Hito del día:** El desarrollador conoce dónde ubicar cualquier lógica específica dentro del monorepo, comprende la separación entre el enrutamiento del frontend y la lógica de negocio del backend, y asimila las políticas de seguridad para el manejo de credenciales del proyecto.

### **Día 3: Dominio del Negocio, Lógica Core y Flujos de CI/CD**

Para el Día 3, el enfoque ideal es sumergir al desarrollador en el dominio del negocio (la lógica inmobiliaria), la interacción con la base de datos y los procesos de aseguramiento de calidad automatizados.

**Task 1: Comprender el Modelo de Datos Relacional (Prisma)**

● Abrir el archivo backend/prisma/schema.prisma para visualizar el esquema completo de la base de datos. Entonces Identificar y analizar las entidades correspondientes del núcleo del negocio y sus relaciones.

● Bajo ninguna circunstancia se debe ejecutar comandos de migración (prisma migrate dev o prisma db push) apuntando a bases de datos de entornos de _staging_ o producción desde el entorno local.

**Task 2: Explorar los Flujos Core del Backend**

● Revisar el módulo de publicaciones (backend/src/modules/publicacion/ y backend/src/modules/publicaciones/) para comprender el ciclo de vida de un inmueble, desde su creación hasta su visualización en el mapa.

● Examinar el sistema de monetización navegando por backend/src/modules/plans/ y backend/src/modules/transacciones/. Identificar cómo se manejan los cupones, las órdenes de cobro y los comprobantes.

● Analizar el módulo de seguridad (backend/src/modules/security/) y los middlewares de autenticación (backend/src/middleware/auth.middleware.ts) para entender cómo se protegen las rutas privadas mediante JWT, sin exponer secretos lógicos.

**Task 3: Analizar la Integración Continua (CI) y Tests**

● Leer los flujos de trabajo de GitHub Actions ubicados en .github/workflows/CI.yml y .github/workflows/api-test.yml.

● Comprender qué validaciones (linting, tests, builds) se ejecutan automáticamente cada vez que se hace un _push_ o se abre un _Pull Request_ hacia la rama develop.

● Observar el directorio backend/tests_api/ para identificar la estructura de las pruebas automatizadas (por ejemplo, el uso de scripts en Python con pytest en conftest.py y test_dummy.py).

**Task 4: Interacción local con la API (Pruebas de Caja Negra)**

● Utilizar herramientas cliente como Postman, Insomnia o Thunder Client para realizar peticiones HTTP hacia el servidor local (<http://localhost:3000> o el puerto configurado).

● Consultar archivos .http existentes en el repositorio (ej. backend/src/modules/perfil/historial.http) para ejecutar pruebas rápidas de los endpoints directamente desde el editor de código.

● Probar la creación de usuarios o la obtención de inmuebles utilizando únicamente credenciales de prueba (_dummy data_). Evitar estrictamente el uso de tokens reales, tarjetas de crédito personales o claves de APIs externas en estas pruebas manuales.

**Hito del día:** Comprender la estructura de datos que sostiene la plataforma, dominar el flujo de negocio principal (usuarios, publicaciones y pagos) y conocer los procesos automáticos de validación de código antes de su integración.

### **Día 4: Lógica Core y Épicas Principales del Sistema**

El objetivo de este día es comprender el flujo de negocio y la arquitectura de las principales épicas del proyecto, identificando dónde vive la lógica en el Frontend y Backend.

**Task 1: Explorar el flujo de Autenticación y Perfil**

Recorrer el código de la épica de autenticación de punta a punta, entendiendo cómo conviven el login tradicional y el OAuth social.

● **Flujo:** Registro/Login tradicional, autenticación social (Google, Facebook, Discord) y verificación en dos pasos (2FA).

● **Frontend:** Revisar vistas en frontend/src/app/auth/ y gestión del usuario en frontend/src/app/profile/ (Seguridad, Sesiones activas, Ajustes).

● **Backend:** Explorar backend/src/modules/auth/ (generación de tokens JWT) y backend/src/modules/perfil/ (telemetría, historial, zonas favoritas).

● **Ejercicio:** Seguir la ruta de un login con Google desde el clic del usuario hasta que el token JWT queda almacenado en el cliente. Anotar cada archivo involucrado.

**Task 2: Trazar el Ciclo de Vida de un Inmueble**

Entender los estados que atraviesa una publicación desde que se crea hasta que aparece en el mapa.

● **Flujo:** Creación progresiva (datos, parámetros, multimedia), visualización detallada y gestión de estados (activa, pausada, eliminada).

● **Frontend:** Formulario multi-paso en frontend/src/app/registro-inmueble/, subida de archivos y detalle en frontend/src/app/detalle-propiedad/.

● **Backend:** Lógica de guardado en backend/src/modules/registro-publicacion/, validaciones en publicacion.validator.ts, integración Cloudinary en backend/src/modules/multimedia/.

● **Ejercicio:** Identificar qué campo del schema de Prisma controla el estado de la publicación y listar qué endpoints lo modifican.

**Task 3: Analizar el Motor de Búsqueda Geoespacial**

PropBol permite dibujar polígonos en el mapa para delimitar la búsqueda. Este es el feature más complejo del frontend. El objetivo es entender cómo los filtros y el mapa se sincronizan.

● **Flujo:** Intersección de filtros (precio, tipo, características) con límites geográficos dibujados por el usuario.

● **Frontend:** Interacción entre frontend/src/components/filters/, el hook useFilterLogic.ts y MapView.tsx. Revisar cómo el estado de los filtros viaja al mapa y viceversa.

● **Backend:** Lógica de intersección geoespacial en backend/src/modules/properties/properties.repository.ts y catálogo de zonas en backend/src/modules/locations/.

● **Ejercicio:** Abrir el archivo busqueda_mapa/page.tsx e identificar el punto exacto donde los filtros del panel lateral disparan una nueva consulta al backend.

**Task 4: Comprender el Sistema de Pagos y Suscripciones**

El sistema de pagos integra QR, USDT y validación manual de comprobantes. Entender este flujo es crítico para no romper la lógica de límites de publicación.

● **Flujo:** Selección de plan → generación de orden de cobro → pago (QR/USDT) → validación del comprobante → activación de suscripción → actualización del límite de publicaciones.

● **Frontend:** Vistas de pasarela, generadores de QR y cronómetros de expiración en frontend/src/app/pago/. API routes BFF en frontend/src/app/api/transacciones/.

● **Backend:** Gestión de transacciones en backend/src/modules/transacciones/, integración USDT en usdt/, control de límites en backend/src/modules/LimiteSuscripcion/.

● **Ejercicio:** Usando los archivos .http del módulo de planes, simular la creación de una orden de cobro desde Postman o Thunder Client contra el servidor local. Observar el cuerpo de respuesta.

**Task 5: Mapear el Sistema de Notificaciones Omnicanal**

Las notificaciones usan Server-Sent Events (SSE) para tiempo real. Entender cuándo y cómo se disparan los eventos es útil para no introducir notificaciones huérfanas al agregar features.

● **Flujo:** Un evento del sistema (pago aprobado, nueva propiedad en zona favorita) dispara la creación de una notificación → se envía por SSE al cliente conectado → opcionalmente se envía por correo y WhatsApp.

● **Frontend:** Recepción de eventos SSE en frontend/src/hooks/useNotifications.ts e interfaz en frontend/src/app/notificaciones/. Para probar SSE en local: frontend/src/app/dev/notificaciones/.

● **Backend:** Arquitectura modular en backend/src/modules/notificaciones/, eventos definidos en notificaciones.events.ts, adaptadores para correo y WhatsApp (Evolution API).

**Task 6: Síntesis: Diagramar el viaje completo del dato**

Esta tarea no implica escribir código. El objetivo es consolidar todo lo aprendido en el día construyendo un mapa mental del sistema de forma activa.

● **Herramienta:** Usar papel, pizarra o una herramienta como _Excalidraw_, Miro o draw.io.

● **Escenario a diagramar:** Trazar el flujo completo desde que un usuario (USER) publica un inmueble → paga su suscripción → hasta que otro usuario (VISITOR) lo encuentra en el mapa interactivo con filtros → recibe una recomendación personalizada → el sistema le envía una notificación por WhatsApp.

● **Por cada paso del diagrama, anotar:** el módulo del backend responsable, la ruta HTTP involucrada y el componente del frontend que lo dispara.

● **Cierre:** Presentar el diagrama al líder técnico al final del día. No necesita ser formal: es una herramienta de aprendizaje y la base para hacer preguntas con contexto.

**Hito del día:** El desarrollador es capaz de trazar mentalmente o explicar el viaje completo de los datos: desde que un usuario (USER) publica un inmueble, paga su suscripción, hasta que otro usuario (VISITOR) lo encuentra en el mapa interactivo utilizando los filtros..

### **Día 5: Flujo de Trabajo, QA y Primera Tarea**

Alineación con las metodologías del equipo y primer ciclo completo de desarrollo real.

**Task 1: Configurar el entorno de trabajo personal**

Antes de tocar código del sprint, dejar el entorno optimizado para el día a día del equipo.

● **Instalar las extensiones recomendadas de VS Code:** REST Client (para ejecutar los archivos .http del repo), Prisma (syntax highlighting del schema), GitLens (historial de git inline) y ESLint.

● Verificar que pnpm run lint y pnpm tsc --noEmit corren sin errores en el repo local antes de crear cualquier rama. Si hay errores de TypeScript pendientes, reportarlos al líder técnico.

● Confirmar acceso al gestor de contraseñas del equipo y al tablero del sprint. Si alguno falta, solicitarlo antes de avanzar a la Task 3.

**Task 2: Familiarizarse con la metodología y el sprint activo**

Comprender el flujo de trabajo del equipo no es solo leer una wiki: implica observar el estado actual del tablero y entender cómo se prioriza el trabajo.

● **Metodología:** Revisar con el líder técnico el flujo de trabajo en el tablero (Scrum/Kanban), la duración de los sprints, las ceremonias del equipo (planning, daily, review, retro) y las convenciones de commits y Pull Requests documentadas en el Anexo F.

● **Tablero activo:** Localizar el sprint actual en el tablero. Identificar cuáles HU están en progreso, cuáles están bloqueadas y cuáles están en revisión. No modificar ninguna tarea todavía.

● **Lectura de criterios:** Seleccionar una HU completada del sprint anterior y leer su descripción, criterios de aceptación y el PR asociado. Comparar el código del PR con los criterios para entender cómo el equipo traduce requisitos a implementación.

**Task 3: Ciclo completo de desarrollo - PR de práctica**

Antes de tocar una tarea real, hacer el ciclo completo con un cambio mínimo. El objetivo es detectar problemas de acceso, CI o configuración sin bloquear el sprint.

● Crear una rama desde develop: git checkout -b chore/onboarding-\[tu-nombre\].

● Realizar un cambio trivial (por ejemplo, agregar una línea al README.md con una observación del onboarding o corregir un typo detectado durante la semana).

● Hacer commit siguiendo la convención: git commit -m "docs: notas de onboarding semana 1". Hacer push y abrir un Pull Request apuntando a develop.

● **CI (GitHub Actions):** Verificar que los jobs de lint, TypeScript check y build pasen en el PR. Revisar el workflow .github/workflows/CI.yml si algo falla. No hacer merge: el objetivo es practicar el flujo, no el contenido.

● Solicitar revisión del líder técnico en el PR y anotar el feedback recibido.

**Task 4: Asignación y ejecución del Good First Issue**

El primer ticket real. El objetivo no es entregarlo rápido, sino completar el ciclo correctamente: rama → commits atómicos → PR con descripción → revisión → merge.

● **Antes de escribir código:** Leer los criterios de aceptación del ticket completamente. Comentar en el ticket el approach que vas a seguir (qué archivos vas a tocar y por qué). Esperar confirmación del líder técnico si hay dudas.

● Crear la rama con la convención correcta: feature/HU-XX-descripcion-corta o fix/descripcion-del-bug según corresponda.

● Hacer commits pequeños y descriptivos mientras desarrollas. Correr pnpm run lint antes de cada commit para no acumular errores.

● Abrir el PR con una descripción que incluya: qué se hizo, por qué, y cómo probarlo manualmente. Enlazar el ticket del tablero en la descripción del PR.

# **Anexos adicionales**

### **Anexo A: Política de seguridad**

Para salvaguardar la integridad de la plataforma, todo desarrollador debe cumplir con las siguientes normativas:

- **Gestión de Secretos:** Queda estrictamente prohibido compartir credenciales por canales no seguros o hacer commit de archivos .env. Todas las claves de API, secretos JWT y cadenas de conexión deben solicitarse al líder técnico u obtenerse mediante el gestor de contraseñas del equipo.
- **Uso de Datos Ficticios:** Durante el desarrollo y pruebas locales (ej. Postman, Thunder Client), se deben utilizar de forma exclusiva datos simulados (dummy data). Está prohibido el uso de tarjetas bancarias reales o información verídica de usuarios durante el testeo.
- **Aislamiento de Entornos:** Los comandos destructivos o de alteración de esquemas (ej. migraciones de Prisma) ejecutados desde un equipo local jamás deben apuntar a bases de datos de _staging_ o producción.

### **Anexo B: Variables de Entorno**

La siguiente lista detalla todas las variables requeridas y opcionales del proyecto. Solicitar los valores al líder técnico o acceder al gestor de contraseñas del equipo.

**backend/.env**

Variables obligatorias (el servidor no arranca sin ellas):

● DATABASE_URL: Cadena de conexión PostgreSQL. Ej: postgresql://user:pass@localhost:5432/propbol

● JWT_SECRET: Clave secreta para firmar y verificar tokens JWT. Usar un string aleatorio de alta entropía.

● GOOGLE_CLIENT_ID: Client ID de la app OAuth en Google Cloud Console.

● GOOGLE_CLIENT_SECRET: Client Secret de la app OAuth en Google Cloud Console.

● DISCORD_CLIENT_ID: Client ID de la app en el portal de desarrolladores de Discord.

● DISCORD_CLIENT_SECRET: Client Secret del portal de Discord.

● FACEBOOK_CLIENT_ID: App ID de la app en Meta for Developers.

● FACEBOOK_CLIENT_SECRET: App Secret de Meta for Developers.

● EMAIL_USER: Correo electrónico origen para envíos transaccionales (ej. <noreply@propbol.com>).

● EMAIL_PASSWORD: Contraseña del correo o API Key de Brevo (BREVO_API_KEY como alternativa).

● ADMIN_EMAIL: Correo del administrador que recibe alertas críticas del sistema.

● CLOUDINARY_CLOUD_NAME: Nombre del cloud en Cloudinary (panel: Settings → Account).

● CLOUDINARY_API_KEY: API Key de Cloudinary.

● CLOUDINARY_API_SECRET: API Secret de Cloudinary.

Variables opcionales (tienen valor por defecto si no se definen):

● GOOGLE_CALLBACK_URL: por defecto <http://localhost:5000/api/auth/google/callback>

● DISCORD_CALLBACK_URL: por defecto <http://localhost:5000/api/auth/discord/callback>

● FACEBOOK_CALLBACK_URL: por defecto <http://localhost:5000/api/auth/facebook/callback>

● FRONTEND_URL: por defecto <http://localhost:3000>

● EVOLUTION_API_URL: por defecto <http://localhost:8080> - URL de Evolution API para notificaciones por WhatsApp.

● EVOLUTION_API_KEY: por defecto (vacío) - API Key de Evolution API, requerida en staging/producción.

● EVOLUTION_INSTANCE: por defecto propbol - Nombre de instancia de WhatsApp en Evolution API.

● CLOUDINARY_MULTIMEDIA_FOLDER: por defecto propbol/publicaciones/multimedia

**frontend/.env.local**

El frontend requiere un archivo .env.local en la carpeta frontend/ con la siguiente variable:

● NEXT_PUBLIC_API_URL=<http://localhost:5000> - URL base del backend. Es la única variable de entorno pública del frontend. Cambiarla al dominio de Railway en staging.

Nota: El prefijo NEXT*PUBLIC* hace que la variable sea accesible desde el browser. Sin este archivo, múltiples servicios del frontend lanzarán un error en tiempo de ejecución.

### **Anexo C: Puertos y URLs de Desarrollo Local**

● **Frontend (Next.js)**: <http://localhost:3000> → pnpm run dev:front

● **Backend (Express)**: <http://localhost:5000> → pnpm run dev:back

● **Prisma Studio**: <http://localhost:5555> → pnpm --filter backend run prisma:studio

● **PostgreSQL (Docker)**: localhost:5432 → docker-compose up -d

### **Anexo D: Estructura Real del Backend**

El backend presenta tres convenciones de organización que coexisten. Es importante reconocer cada una para navegar el código sin confusión:

● backend/src/api/ - Controladores directos de dominio temprano (auth/, locations/, users/). Patrón más simple: request → función exportada → respuesta.

● backend/src/controllers/ - Controladores desacoplados en transición (consumo, plan, propiedad, publicaciones, transacciones). Capa intermedia entre el enrutador y la lógica.

● backend/src/modules/ - Módulos por dominio con separación total en cuatro capas: .routes.ts → .controller.ts → .service.ts → .repository.ts. Es el patrón objetivo del proyecto. Todo código nuevo debe seguir esta convención.

● backend/src/lib/ - Servicios transversales: prisma.client.ts (instancia global del ORM), cache.service.ts, email.service.ts.

● backend/src/middleware/ - Middlewares de autenticación (auth.middleware.ts, validarJWT.ts) y manejo de errores (erroresPublicacion.ts). Aplican a rutas específicas desde el enrutador.

● backend/src/jobs/ - Jobs programados. suscripcion.job.ts ejecuta verificaciones periódicas del estado de suscripciones activas.

● backend/prisma.config.js - Configuración del driver adapter de Prisma v7. Requerido para el deployment en Railway. No modificar sin revisar la documentación de Prisma v7.

**Módulos de backend por dominio (referencia rápida):**

● auth/ - Autenticación JWT + OAuth social (Google, Discord, Facebook). Incluye subcarpetas por proveedor.

● perfil/ - Perfil de usuario, historial de búsqueda, telemetría de comportamiento, zonas favoritas, cambio de correo.

● publicacion/ - CRUD de una publicación individual: creación, edición, validación, ciclo de estados.

● publicaciones/ - Listados y queries de publicaciones (múltiples registros): búsqueda, filtros, mis publicaciones.

● registro-publicacion/ - Flujo progresivo de alta de inmueble: datos básicos, parámetros, multimedia.

● parametros-publicacion/ - Gestión de atributos configurables de un inmueble (características, amenidades).

● properties/ - Motor de búsqueda geoespacial con filtros e intersección de polígonos.

● locations/ - Ubicaciones maestras y popularidad de zonas para autocomplete.

● multimedia/ - Subida de archivos multimedia e integración con Cloudinary.

● plans/ y LimiteSuscripcion/ - Planes de suscripción, cálculo de precios, control de límites de publicación por plan.

● transacciones/ - Gestión de pagos: creación de orden, validación de comprobante, cupones, integración USDT.

● notificaciones/ - Sistema omnicanal: SSE para tiempo real, adaptadores para email y WhatsApp (Evolution API).

● favorites/ - Gestión de propiedades guardadas (favoritos) por usuario.

● recomendaciones/ - Motor de recomendaciones personalizado basado en historial de interacciones.

● blogs/ - CRUD de artículos del blog con soporte de moderación por rol de administrador.

● banners/ - Gestión de banners promocionales en la homepage.

● city/ - Catálogo de ciudades disponibles en la plataforma.

● security/ - Auditoría de sesiones activas y gestión de seguridad de cuenta.

● filtershomepage/ - Filtros rápidos de la homepage (tipo de inmueble, operación).

● email/ y notificaciones/email/ - Servicios de envío de correos transaccionales (Nodemailer/Brevo).

### **Anexo E: Rutas Principales del Frontend**

Todas las páginas se encuentran bajo frontend/src/app/ siguiendo el App Router de Next.js. Cada carpeta con page.tsx define una ruta pública.

● / - Homepage: filtros rápidos, listado de propiedades destacadas, ciudades populares.

● /busqueda/ - Búsqueda textual simple con resultados en lista.

● /busqueda_mapa/ - Búsqueda avanzada con mapa interactivo (MapView.tsx), filtros laterales y bottom-sheet móvil. Es la vista más compleja del frontend.

● /detalle-propiedad/\[id\]/ - Vista de detalle de un inmueble: galería, características, mapa de ubicación, contacto.

● /registro-inmueble/ - Formulario multi-paso para publicar un nuevo inmueble.

● /editarPublicacion/ - Edición de una publicación existente del usuario autenticado.

● /contenido-multimedia/ - Subida y gestión de imágenes y videos de una publicación.

● /profile/ (y subcarpetas) - Perfil del usuario: datos personales, seguridad, sesiones activas, mis publicaciones, zonas favoritas.

● /pago/ (y subcarpetas) - Flujo de pago de suscripción: selección de plan, pasarela (QR, USDT), confirmación con cronómetro.

● /cobros-suscripciones/ - Historial de cobros y estado de suscripción activa.

● /LimiteConsumo/ - Vista de consumo actual vs. límites del plan de suscripción.

● /Cobros-Limite/ - Control de límite de publicaciones gratuitas.

● /notificaciones/ - Centro de notificaciones: lectura y gestión de notificaciones en tiempo real (SSE).

● /configuracion/notificaciones/ - Preferencias de notificaciones del usuario.

● /blogs/ y /blog/\[id\]/ - Feed de artículos públicos del blog de PropBol. /blog/\[id\]/edit/ para edición.

● /admin/ - Panel de administración: moderación de blogs y gestión de pagos. Acceso restringido por rol.

● /ayuda/ - Página de ayuda y preguntas frecuentes.

● /forgot-password/ y /reset-password/ - Flujo de recuperación de contraseña por correo electrónico.

● /auth/google/callback/ - Callback de autenticación OAuth de Google. No es una vista de usuario.

● /dev/notificaciones/ - Página de desarrollo para probar el sistema de notificaciones. Solo en entorno local.

**API Routes del Frontend (BFF Pattern):**

Next.js expone rutas de API propias bajo frontend/src/app/api/. Estas rutas actúan como proxy seguro hacia el backend, permitiendo adjuntar cookies o tokens sin exponerlos al cliente.

● /api/transacciones/ - Crear transacción, confirmar pago, cancelar, aplicar cupón.

● /api/telemetria/click/ y /api/telemetria/search/ - Registro de eventos de interacción del usuario para el motor de recomendaciones.

● /api/recomendaciones/ordenar/ - Ordenar propiedades según score de recomendación personalizado.

● /api/inmuebles/recomendados/ - Obtener listado de inmuebles recomendados para el usuario actual.

### **Anexo F: Convenciones de Git y Flujo de Trabajo**

**Estructura de ramas:**

● main - Rama de producción. Solo recibe merges desde develop tras validación del equipo. Nunca hacer push directo.

● develop - Rama de integración. Es la rama base para crear nuevas ramas de trabajo.

● feature/nombre_HU - Rama para nuevas funcionalidades. Ej: feature/HU7-zonas-mapa. Se crea desde develop y se fusiona mediante Pull Request.

● fix/descripcion - Rama para corrección de bugs. Ej: fix/hydration-busqueda-mapa.

● chore/descripcion - Rama para tareas internas: refactors, actualizaciones de dependencias, configuración. Ej: chore/update-prisma-v7.

**Convención de commits (Conventional Commits):**

● feat: descripción - Nueva funcionalidad. Ej: feat: agregar filtro de precio en mapa

● fix: descripción - Corrección de bug. Ej: fix: resolver hydration mismatch en MapView

● chore: descripción - Tarea interna sin impacto funcional. Ej: chore: actualizar dependencias de prisma

● refactor: descripción - Refactorización sin cambio de comportamiento externo.

● docs: descripción - Cambios solo en documentación.

● test: descripción - Adición o corrección de tests.

**Reglas de Pull Request:**

● El PR debe apuntar siempre a develop, nunca directamente a main.

● El título del PR debe incluir el identificador de la HU o ticket. Ej: \[HU-07\] Implementar zonas predefinidas en búsqueda por mapa.

● El CI (GitHub Actions) debe pasar sin errores: lint, TypeScript check y build de ambos paquetes.

● El PR requiere al menos una aprobación del equipo antes de hacer merge.

● Los commits deben mantenerse pequeños: máximo 250 líneas de cambio por commit como guía.

### **Anexo G: Infraestructura y Deployment**

Esta sección es de referencia para el desarrollador que deba intervenir en entornos de staging o producción.

● **Frontend (Vercel)**: El frontend se despliega en Vercel conectado al repositorio. Los pushes a main disparan un deploy automático. La variable NEXT_PUBLIC_API_URL debe apuntar al dominio de Railway en el panel de entorno de Vercel.

● **Backend (Railway)**: El backend corre en Railway. El Dockerfile del proyecto usa la imagen oven/bun:latest (no Node) para ejecutar el servidor Express con Bun como runtime. Verificar que las variables de entorno estén configuradas en el panel de Railway antes de hacer deploy.

● **Base de datos (Railway PostgreSQL)**: La base de datos de producción corre como un servicio PostgreSQL en Railway. La DATABASE_URL de producción es provista por Railway y nunca debe usarse en local.

● **prisma.config.js**: El archivo backend/prisma.config.js configura el driver adapter requerido por Prisma v7. Es necesario para que Prisma funcione correctamente en el entorno de Railway. No modificar sin leer la documentación oficial de Prisma v7 sobre driver adapters y PrismaPostgres.

● **CI/CD (GitHub Actions)**: El workflow CI.yml ejecuta lint, TypeScript check y builds de backend y frontend en cada push a develop, main y ramas feature/\*\*. El workflow api-test.yml ejecuta pruebas de API con pytest contra el backend desplegado. Ambos workflows deben mantenerse en verde antes de cualquier merge a develop.

**Scripts de utilidad:**

● pnpm run lab:chaos - Ejecuta el chaos monkey (backend/scripts/chaos_monkey.ts): simula fallos aleatorios en la API para pruebas de resiliencia. Solo usar en entornos de prueba.

● node backend/scripts/monitor.js - Monitor de salud de la API: realiza peticiones periódicas a los endpoints clave y reporta latencias. Útil para diagnosticar degradación de rendimiento.

● npx prisma studio (desde backend/) - Interfaz gráfica web para explorar y editar la base de datos local. Disponible en <http://localhost:5555>.

● archivos .http en el repo - Los módulos del backend incluyen archivos .http (ej. backend/src/modules/perfil/historial.http) compatibles con la extensión REST Client de VS Code para probar endpoints sin salir del editor.