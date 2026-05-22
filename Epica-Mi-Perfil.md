Épica: Mi Perfil — Documentación Técnica
Equipo: Commit Crew

***


Estado: Backend Consolidado — Arquitectura de Interfaces Integrada

***


## Índice
1. [Rutas de la Épica (Frontend)](#1-rutas-de-la-épica-frontend)
2. [Componentes Clave e Interfaces](#2-componentes-clave-e-interfaces)
3. [Flujos de Interacción y Ciclos de Vida](#3-flujos-de-interacción-y-ciclos-de-vida)
4. [Estados y UX](#4-estados-y-ux)
5. [Endpoints del Backend (Verificados)](#5-endpoints-del-backend-verificados)
6. [Reglas de Negocio](#6-reglas-de-negocio)
7. [Notas Técnicas y Telemetría Avanzada](#7-notas-técnicas-y-telemetría-avanzada)

***


1. Rutas de la Épica
Mapeo de rutas en el cliente Next.js (App Router) enfocadas en la gestión del perfil, preferencias, catálogo del usuario y recolección de métricas:

### 1. Rutas de la Épica

Mapeo de rutas en el cliente Next.js (App Router) enfocadas en la gestión del perfil, preferencias, catálogo del usuario y recolección de métricas:

| Ruta (Frontend) | Componente Página | Descripción |
| :--- | :--- | :--- |
| `/profile` | `app/profile/page.tsx` | Dashboard principal, edición de Datos Personales y gatillo de telemetría de usuario. |
| `/profile/sesiones-activas` | `app/profile/sesiones-activas/page.tsx` | Auditoría y revocación de sesiones/tokens activos. |
| `/profile/mis-zonas` | `app/profile/mis-zonas/page.tsx` | Panel de gestión de zonas geográficas delimitadas en mapa. |
| `/profile/ajustes-visualizacion` | `app/profile/ajustes-visualizacion/page.tsx` | Preferencias de personalización (Modo Oscuro, Daltonismo). |
| `/mis-publicaciones` | `app/mis-publicaciones/page.tsx` | Listado y administración de inmuebles ofertados por el usuario. |
| `/mis-favoritos` | `app/mis-favoritos/page.tsx` | Catálogo guardado de propiedades de interés. |
| `/mis-comparaciones` | `app/mis-comparaciones/page.tsx` | Historial y paneles de comparación de inmuebles. |
| `/vistas` | `app/vistas/page.tsx` | Historial de navegación de inmuebles vistos recientemente. |


***
2. Componentes Clave e Interfaces
Los componentes están desacoplados dentro del directorio de desarrollo src/components/ bajo los siguientes módulos funcionales:

2.1. Estructura Global e Integraciones Integradas
Layout Principal: Contenedor maestro del sistema. Monitorea de forma síncrona el estado de sesión del cliente e implementa escuchas globales (Detectar scroll) para alterar dinámicamente la opacidad del header.

Header / Navbar: Componente condicional. Si la sesión es afirmativa, renderiza el avatar y el menú desplegable del perfil; si es negativa, expone los botones de acceso rápido para Login y Registro.

Barra de Búsqueda: Entrada de texto con temporizador defensivo (Debounce) para consultas fluidas de autocompletado en el catálogo inmobiliario.

2.2. Módulo: Datos Personales & Preferencias (components/profile/)
ProfileCard.tsx: Tarjeta lateral/superior con el resumen visual del perfil (Avatar, Nombre, Rol).

ProfileForm.tsx: Formulario controlado que gestiona los inputs de datos biográficos (nombre, país, género, dirección, fecha de nacimiento).

SesionesActivas.tsx: Grilla de dispositivos conectados con opción de revocación concurrente.

MisZonas.tsx: Manager de polígonos e información de áreas de interés.

MapaZonas.tsx: Integración interactiva de mapas (Leaflet) con soporte gestual para móviles.

AjustesVisualizacion.tsx: Switches de configuración estética local (temas, accesibilidad).

2.3. Telemetría y Analíticas (components/telemetria/)
TelemetryTrigger.tsx: Componente invisible de ciclo de vida que evalúa las condiciones de inactividad para registrar las métricas demográficas de la sesión.

GuestTelemetryModal.tsx: Modal emergente inclusivo para usuarios anónimos (visitantes) que recopila género, rango de edad y zona de interés sin forzar el registro.

2.4. Publicaciones, Favoritos y Comparaciones (components/features/)
PublicacionCard.tsx: Tarjeta con métricas avanzadas, interruptores de estado físico y acciones de borrado/edición.

PromocionarModal.tsx / CancelPromocionModal.tsx: Modales vinculados a la suscripción y pasarela de destaques.

MisComparacionesPage.tsx: Tablas comparativas organizadas dinámicamente por tipología de propiedad.

***
3. Flujos de Interacción y Ciclos de Vida
3.1. Control de Autenticación y Cierre de Sesión (Layout Principal)Durante el ciclo de montado, el Layout evalúa el estado del token del usuario.Si el usuario está autenticado, se renderiza el menú contextual junto al avatar en la barra de navegación.Al accionar el comando de Logout, el sistema destruye de forma asíncrona la sesión del cliente, elimina los tokens de almacenamiento local/cookies y gatilla una redirección imperativa hacia el HOME.
3.2. Gestión de Sesiones ConcurrentesEl usuario navega a /profile/sesiones-activas $\rightarrow$ El cliente consume GET /api/sesion.La respuesta parsea el token actual mediante el middleware validarJWT.ts marcando la sesión en uso con la propiedad flag esActual: true.El botón de eliminación para la sesión actual se renderiza deshabilitado por seguridad en la UI.Al hacer clic en revocar otra sesión $\rightarrow$ Se dispara DELETE /api/sesion/:id $\rightarrow$ El backend destruye la validez del token en la base de datos de manera inmediata, forzando el deslogueo en el dispositivo remoto.
3.3. Búsqueda con Autocompletado e HistorialEl usuario digita términos en el cuadro de búsqueda $\rightarrow$ El sistema mitiga ráfagas de peticiones mediante un retraso controlado (Debounce).Se consulta el endpoint de autocomplete para desplegar de forma reactiva la lista de sugerencias.Al seleccionar un resultado o presionar el botón de ejecución, el cliente construye los parámetros de consulta (query params), guarda la acción si corresponde en el historial y redirige a la pantalla /busqueda.
3.4. Captura de Telemetría (Usuario Logueado vs Visitante)Al renderizarse cualquier vista principal o de perfil, TelemetryTrigger.tsx verifica si el usuario ya interactuó con la telemetría en esta pestaña (sessionStorage).Caso Visitante (No autenticado): Tras 4 segundos de inactividad, se despliega el GuestTelemetryModal.tsx. Si el visitante responde, se envía un payload a POST /api/telemetria/visitante y se guarda la bandera en localStorage para silenciar el modal de forma permanente en ese navegador.Caso Usuario Autenticado: Al aceptar los términos de uso del sitio o completar sus datos, el sistema sincroniza automáticamente su perfil enviando género y fecha de nacimiento a POST /api/telemetria/aceptar usando su token JWT para asociar el registro.

***


4. Estados y UX
###

| Escenario / Elemento | Comportamiento en la Interfaz (UX) |
| :--- | :--- |
| **Carga Inicial** | Spinner corporativo ámbar/naranja animado bloqueando las acciones de escritura. |
| **Enfoque de Input** | Fronteras con anillo de resalte en color ámbar (`ring-2 ring-amber-500`). |
| **Error de Validación** | Bordes e iluminaciones en tonalidades rojizas con un string de descripción en la base del input. |
| **Direccionamiento Estratégico** | Si el query params incluye `?focus=personal-data`, los campos en blanco parpadean por 6 segundos. |
| **Control de Cambios** | El botón de confirmación de formularios permanece deshabilitado (`disabled`) hasta mutar el estado inicial. |
| **Historial sin Registros** | Áreas con perímetros punteados, iconografía grisácea y leyendas de estados vacíos amigables. |
| **Telemetría Anónima** | El modal de visitante se presenta con transiciones suaves difuminando el fondo (`backdrop-blur-md`). Puede cerrarse de forma voluntaria sin interrumpir la navegación. |

***

5. Endpoints del Backend
Todos los endpoints listados aquí están verificados contra el ruteador real de Express (index.ts) y requieren la cabecera Authorization: Bearer <JWT> mediante el middleware de sesión (excepto las rutas explícitamente públicas).

Módulo de Telemetría (/api/telemetria)
POST /api/telemetria/visitante — [PÚBLICO] Registra los datos demográficos autodeclarados de un visitante anónimo (Payload: genero, rango_edad, zona_interes).

POST /api/telemetria/aceptar — Registra o actualiza el consentimiento y la información de telemetría del usuario logueado (genero, fecha_nacimiento).

GET /api/telemetria/estado — Obtiene el estado de consentimiento y configuración actual de telemetría del usuario autenticado.

GET /api/telemetria/estadisticas/filtros — [SOLO ADMIN] Endpoint consolidado que expone métricas demográficas avanzadas y tendencias para el equipo de desarrollo de filtros.

Perfil y Datos Personales (/api/perfil/usuario)
GET /api/perfil/usuario — Recupera el perfil completo del usuario en sesión.

GET /api/perfil/usuario/fecha-nacimiento — Obtiene la fecha de nacimiento registrada.

PUT /api/perfil/usuario/nombre — Modifica el nombre completo.

PUT /api/perfil/usuario/pais — Modifica el país de residencia (Sincronizado con restcountries).

PUT /api/perfil/usuario/genero — Actualiza la identidad de género (Mapeado contra un Enum de la BD).

PUT /api/perfil/usuario/direccion — Modifica la dirección física.

PUT /api/perfil/usuario/fecha-nacimiento — Actualiza la fecha de nacimiento.

PUT /api/perfil/usuario/telefonos — Reemplaza de forma transaccional el arreglo de teléfonos (Máx. 3).

PUT /api/perfil/usuario/foto-perfil — Carga y procesa imágenes de avatar en formato Multipart (Multer: campo foto).

Sesiones e Historiales
GET /api/sesion — Recupera la colección de tokens y sesiones vinculadas (/api/sesiones también disponible por redundancia).

GET /api/sesion/:id — Inspecciona los metadatos de una sesión específica.

DELETE /api/sesion/:id — Fuerza el logout lógico/físico de un dispositivo remoto.

DELETE /api/sesion/cerrar/todas — Cierra de forma masiva todas las sesiones excepto la activa.

GET /api/perfil/historial/vistas — Retorna los inmuebles visitados de manera cronológica descendente.

PATCH /api/perfil/historial/limpiar — Ejecuta un borrado lógico de las visualizaciones del usuario (activo: false).

GET /api/perfil/historial-busqueda — Obtiene los términos de búsqueda guardados de las consultas del usuario.

POST /api/perfil/historial-busqueda — Almacena una nueva consulta en el historial.

DELETE /api/perfil/historial-busqueda/:termino — Remueve un criterio de búsqueda guardado.

Zonas Geográficas Guardadas (/api/perfil/zonas)
GET /api/perfil/zonas — Listado de zonas creadas por el usuario.

GET /api/perfil/zonas/:id — Recupera la geometría de una zona específica.

POST /api/perfil/zonas — Almacena una nueva zona con polígono GeoJSON.

PUT /api/perfil/zonas/:id — Reconfigura coordenadas o metadatos de la zona.

DELETE /api/perfil/zonas/:id — Elimina la delimitación geográfica.

GET /api/perfil/zonas/:id/propiedades — Retorna los inmuebles contenidos dentro del polígono (Cálculo PostGIS).

Catálogos y Comparaciones
GET /api/perfil/usuario/mis-publicaciones — Listado de propiedades creadas por el cliente.

PATCH /api/perfil/usuario/publicaciones/:id/estado — Switch para activar/desactivar la visibilidad pública de un inmueble.

DELETE /api/perfil/usuario/publicaciones/:id — Remoción física de un inmueble del inventario del usuario.

GET /api/favorites — Listado paginado de elementos marcados como favoritos.

DELETE /api/favorites/:inmuebleId — Remoción de un favorito.

GET /api/comparaciones — Listado de tablas comparativas del usuario.

POST /api/comparaciones — Crea un grupo de comparación (Requiere mínimo 2 propiedades en el body).

DELETE /api/comparaciones/:id — Elimina una estructura de comparación completa.

***
6. Reglas de Negocio
6.1. Reglas de Telemetría y Privacidad
Consistencia Colectiva (Anonimato): Los datos de telemetría de visitantes no se asocian a cookies persistentes ni a huellas digitales del navegador (fingerprinting); se guardan de forma aislada en la base de datos para análisis macro de tendencias.

Control de Rol: El endpoint estadístico /api/telemetria/estadisticas/filtros exige de manera estricta que el JWT inyectado en req.usuario posea el flag o rol de administrador. De lo contrario, se retornará un código 403 Forbidden.

6.2. Reglas de Catálogo y Comparaciones
Mínimo de Comparación: Las comparaciones exigen de manera estricta la presencia de mínimo 2 propiedades. El backend responderá con un error 400 Bad Request si se intenta crear o actualizar una lista con menos elementos. No se permiten IDs duplicados dentro de un mismo grupo.

Sincronización de Estado: Las propiedades dadas de baja de forma lógica o inactivas en el catálogo de /mis-publicaciones deben impactar en tiempo real en las vistas de favoritos y comparaciones, inyectando un overlay oscuro con la etiqueta "Desactivada" sobre sus respectivas tarjetas de presentación.

6.3. Datos de Perfil
Límite de Teléfonos: El usuario puede registrar un máximo de 3 números telefónicos concurrentes. Cualquier inserción posterior sobreescribirá o truncará el arreglo por reemplazo transaccional completo del payload enviado al endpoint.

***

7. Notas Técnicas y Telemetría Avanzada
7.1. Control del Ciclo de Despacho de Métricas
Para no penalizar el tiempo de carga del usuario ni afectar los elementos interactivos prioritarios de la interfaz (LCP), la telemetría se despacha utilizando una estrategia de ejecución diferida.
// Implementación conceptual en TelemetryTrigger.tsx para optimizar el hilo principal
window.addEventListener('load', () => {
  if (typeof window.requestIdleCallback === 'function') {
    requestIdleCallback(() => {
      // Despachar el trigger de telemetría cuando el navegador esté libre
      initializeTelemetryCheck();
    }, { timeout: 4000 });
  } else {
    setTimeout(initializeTelemetryCheck, 4000);
  }
});
7.2. Operaciones Geoespaciales (PostGIS)
La manipulación de perímetros y áreas geográficas personalizadas dentro de /profile/mis-zonas delega la lógica de inclusión al motor de base de datos Postgres mediante extensiones espaciales. La detección de ofertas de propiedades dentro de los polígonos dibujados por los usuarios se procesa en base a la siguiente función nativa:
-- Lógica interna ejecutada por el backend de PropBol
SELECT * FROM "Inmueble" 
WHERE ST_Within(
  ST_MakePoint(longitud, latitud), 
  ST_GeomFromGeoJSON(geometria_zona)
);

***
💡 Nota de Performance Front: El renderizado móvil activa de forma mandatoria leaflet-gesture-handling para evitar interferencias del mapa con el scroll vertical nativo del dispositivo táctil.
🔗 Interfaces y Componentes Externos Relacionados
Para evitar colisiones de desarrollo, se identifican las dependencias con otros equipos:

FeaturedCarousel / OffersList / ZoneExplorer: Consumen endpoints de propiedades destacadas y ofertas globales para renderizar las tarjetas inmobiliarias en las vistas comunes.

Módulo Blogs: Consume la API de Blogs. Los artículos subidos por usuarios entran inicialmente en estado PENDING para revisión de moderación antes de pasar a APPROVED (público) o REJECTED (notificación vía email).