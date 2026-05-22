# EPIC Página de Publicación / Gestión de Publicaciones de Inmuebles

## Información General

| Campo | Descripción |
|---|---|
| **Nombre del Feature** | EPIC Página de Publicación / Gestión de Publicaciones de Inmuebles |
| **Módulo General** | Publicaciones de inmuebles |
| **Estado** | En Desarrollo |
| **Alcance** | Documenta únicamente la EPIC de publicaciones y sus funcionalidades relacionadas, sin modificar ni incluir otras funcionalidades externas al flujo. |

---

## Índice

| N° | Sección |
|---:|---------|
| 1 | [Objetivo y Contexto](#1-objetivo-y-contexto) |
| 2 | [Arquitectura del Módulo Frontend](#2-arquitectura-del-módulo-frontend) |
| 3 | [Arquitectura del Módulo Backend](#3-arquitectura-del-módulo-backend) |
| 4 | [Endpoints del Backend](#4-endpoints-del-backend) |
| 5 | [Contratos de Integración](#5-contratos-de-integración) |
| 6 | [Estrategia de Validación y Pruebas del Feature](#6-estrategia-de-validación-y-pruebas-del-feature) |
| 7 | [Puntos de Dolor, Deuda Técnica o Gotchas](#7-puntos-de-dolor-deuda-técnica-o-gotchas) |

---

# 1. Objetivo y Contexto

La EPIC de **Publicaciones de Inmuebles** permite que un usuario pueda registrar, publicar, visualizar, editar, eliminar y administrar sus propiedades dentro de la plataforma inmobiliaria.

El flujo inicia desde el **Home** o **Header global** y continúa con:

- Validación de sesión.
- Validación del límite de publicaciones gratuitas.
- Registro de datos obligatorios del inmueble.
- Registro de ubicación.
- Carga de contenido multimedia.
- Registro de parámetros personalizados.
- Visualización del resumen final.
- Confirmación de la publicación.

Esta funcionalidad es importante porque conecta dos necesidades principales del sistema:

- El propietario necesita publicar y gestionar sus inmuebles.
- El visitante o usuario interesado necesita ver información clara y completa de una propiedad antes de contactarse con el anunciante.

La EPIC también incluye la administración posterior de la publicación desde **Mis publicaciones**, donde el usuario puede:

- Editar publicaciones.
- Eliminar publicaciones.
- Actualizar contenido multimedia.
- Revisar estadísticas de vistas y compartidos.
- Publicitar una propiedad.
- Agregar parámetros adicionales.

Además, contempla el detalle público de la propiedad, mostrando:

- Imágenes.
- Mapa.
- Descripción.
- Contacto.
- Características adicionales.
- Contadores de vistas.
- Contadores de compartidos.

---

# 2. Arquitectura del Módulo Frontend

El frontend se encarga de mostrar las pantallas, formularios, tarjetas, modales, validaciones y servicios que permiten al usuario interactuar con todo el ciclo de vida de una publicación inmobiliaria.

---

## 2.1. Rutas

| Ruta / Carpeta | Función dentro de la EPIC |
|---|---|
| `frontend/src/app/registro-inmueble/page.tsx` | Pantalla principal donde el usuario inicia, llena, valida y guarda los datos del inmueble. Incluye validaciones relacionadas con el límite gratuito de publicaciones. |
| `frontend/src/app/resumen-final/page.tsx` | Página que recibe el ID de la publicación y renderiza el resumen final antes de confirmar. |
| `frontend/src/app/detalle-propiedad/[id]/page.tsx` | Vista pública del detalle de una propiedad seleccionada desde resultados o filtros. También registra visualizaciones y muestra contadores de vistas y compartidos. |
| `frontend/src/app/api/estadisticas-zona/route.ts` | Ruta proxy de Next.js que consulta estadísticas por zona y tipo de operación hacia el backend. |
| `frontend/src/app/estadisticas-zona/page.tsx` | Vista principal del dashboard donde el usuario interactúa con filtros y visualiza gráficos estadísticos. |
| `frontend/src/app/propiedades/parametros/page.tsx` | Vista principal para agregar, editar y guardar parámetros personalizados. |
| `frontend/src/app/contenido-multimedia/page.tsx` | Pantalla desde donde el usuario continúa el flujo de publicación y puede acceder a la gestión de parámetros personalizados. |
| `frontend/src/app/video-publicacion/page.tsx` | Pantalla relacionada con el video tutorial que explica cómo publicar correctamente una propiedad. |
| `frontend/src/components/publicacion/` | Carpeta de componentes relacionados con gestión, confirmación, eliminación, publicidad, formularios y estados de publicación. |
| `frontend/src/components/contenido-multimedia/` | Carpeta de componentes para agregar fotos y videos durante el flujo de publicación. |
| `frontend/src/components/resumen-final/` | Componentes que muestran la revisión final de datos antes de publicar. |
| `frontend/src/components/detalle-propiedad/` | Componentes visuales para la página de detalle pública. |
| `frontend/src/components/extras-propiedad/` | Componentes para mostrar extras, tags o características adicionales. |
| `frontend/src/services/publicacion.service.ts` | Servicio principal frontend para consumir endpoints de publicaciones, estadísticas, publicidad y validación de límites. |
| `frontend/src/services/estadisticas-publicacion.service.ts` | Servicio encargado de registrar vistas, compartidos y obtener estadísticas de publicaciones. |
| `frontend/src/types/publicacion.ts` | Define interfaces y tipado estricto de TypeScript para mantener consistencia en los datos de publicación. |
| `frontend/src/lib/publicarValidator.ts` | Contiene reglas estrictas de validación para los campos del formulario de publicación. |

---

## 2.2. Componentes Clave

| Componente / Carpeta | Función |
|---|---|
| `frontend/src/app/registro-inmueble/page.tsx` | Permite registrar un inmueble, validar sus datos y guardar la publicación en el sistema. |
| `frontend/src/components/ui/HeaderPropio.tsx` | Muestra el encabezado con logo, inicio, notificaciones y acceso a la cuenta del usuario. |
| `frontend/src/components/layout/Navbar.tsx` | Barra de navegación global actualizada para gestionar el acceso a la publicación de inmuebles. |
| `frontend/src/components/layout/NavLinks.tsx` | Maneja enlaces de navegación, incluyendo accesos relacionados con publicación. |
| `frontend/src/components/layout/auth/formularioSignIn.tsx` | Componente de autenticación utilizado para validar sesión antes de permitir publicar. |
| `frontend/src/components/publicacion/` | Encapsula componentes relacionados con la gestión visual del formulario y flujo de publicación. |
| `PublicacionCard.tsx` | Muestra una publicación en formato tarjeta, incluyendo datos generales, acciones, estadísticas y opción para agregar otros parámetros. |
| `PublicarModal.tsx` | Modal usado para confirmar o iniciar el proceso de publicación. |
| `ConfirmDeleteModal.tsx` | Modal de confirmación antes de eliminar una publicación o ejecutar acciones delicadas. |
| `DeleteSuccessModal.tsx` | Modal de éxito al completar la eliminación lógica. |
| `DeleteErrorModal.tsx` | Modal de error cuando no se puede eliminar una publicación. |
| `EditarMultimediaModal.tsx` | Permite actualizar imágenes o videos asociados a una publicación existente. |
| `CancelPromocionModal.tsx` | Modal para cancelar publicidad o promoción de una publicación. |
| `PromocionModal.tsx` | Modal para iniciar o gestionar la publicidad de una propiedad. |
| `ProgressBar.tsx` | Muestra el avance durante el proceso de publicación o confirmación. |
| `ErrorPanel.tsx` | Muestra errores detectados en el flujo de publicación. |
| `SuccessModal.tsx` | Muestra confirmaciones exitosas dentro del flujo. |
| `FotosSection.tsx` | Sección para agregar y visualizar imágenes del inmueble. |
| `VideosSection.tsx` | Sección para registrar o mostrar enlaces de video. |
| `frontend/src/components/ui/PlanModal.tsx` | Modal que puede redirigir a planes o pagos cuando se supera el límite gratuito de publicaciones. |
| `frontend/src/components/Modal.tsx` | Componente UI genérico utilizado para confirmaciones dentro del flujo de publicación. |
| `contenido-multimedia/page.tsx` | Pantalla desde donde el usuario continúa el flujo y puede acceder a parámetros personalizados. |
| `propiedades/parametros/page.tsx` | Vista principal para agregar, editar y guardar parámetros personalizados. |
| `extras-propiedad/ExtrasPropiedad.tsx` | Componente visual del formulario donde se administran parámetros personalizados. |
| `ParametrosPersonalizados.tsx` | Componente relacionado con parámetros extra de una publicación. |
| `detalle-propiedad/[id]/page.tsx` | Registra una visualización cuando el usuario ingresa al detalle de una propiedad. |
| `components/detalle-propiedad/CompartirPublicacion.tsx` | Registra un compartido cuando el usuario usa las opciones de compartir publicación. |
| `components/PropertyCard.tsx` | Muestra contadores de vistas y compartidos en cada tarjeta de propiedad. |
| `GaleriaPropiedad.tsx` | Muestra la galería de imágenes en el detalle de propiedad. |
| `ResumenPropiedad.tsx` | Muestra datos principales como precio, título, operación y ubicación. |
| `DescripcionPropiedad.tsx` | Muestra la descripción del inmueble de forma legible. |
| `DetallesPropiedad.tsx` | Muestra características como habitaciones, baños, superficie y otros datos. |
| `UbicacionPropiedad.tsx` | Muestra la ubicación del inmueble en el detalle. |
| `MapaInteractivo.tsx` | Permite visualizar la ubicación en mapa. |
| `ContactoPropiedad.tsx` | Muestra opciones para contactar al propietario o agente. |
| `CompartirPublicacion.tsx` | Permite compartir una propiedad y registrar el evento de compartido. |
| `ExtrasPropiedad.tsx / TagsPropiedad.tsx` | Muestra parámetros, extras o características adicionales de la propiedad. |
| `ResumenPanel.tsx` | Componente principal que renderiza el resumen final antes de confirmar. |
| `frontend/src/app/estadisticas-zona/components/MapaSeleccionZona.tsx` | Permite visualizar la ubicación en mapa Leaflet y seleccionar áreas interactivas. |
| `frontend/src/app/estadisticas-zona/components/FiltrosEstadisticas.tsx` | Gestiona estados de selección del usuario para zona y tipo de operación. |
| `frontend/src/app/estadisticas-zona/components/DashboardResultados.tsx` | Contenedor principal que orquesta la información estadística y la distribuye a los gráficos. |
| `frontend/src/app/estadisticas-zona/components/GraficoDistribucion.tsx` | Renderiza distribución de datos interactiva según la zona seleccionada. |
| `frontend/src/app/estadisticas-zona/components/GraficoEvolucion.tsx` | Muestra métricas históricas mediante líneas de tendencia para análisis inmobiliario. |

---

## 2.3. Flujo de Interacción

El flujo principal inicia desde el **Header Global** o **Home**. Desde ahí el usuario puede publicar una propiedad, buscar inmuebles, ingresar a **Mis publicaciones** o revisar su perfil.

### Resumen del flujo

- El usuario autenticado puede publicar y gestionar inmuebles.
- El visitante puede buscar propiedades y revisar detalles públicos.
- Las acciones privadas requieren sesión activa.

### Acciones que requieren sesión activa

- Publicar.
- Editar publicación.
- Eliminar publicación.
- Confirmar publicación.
- Publicitar propiedad.
- Modificar parámetros personalizados.
- Acceder a Mis publicaciones.
- Registrar compartidos autenticados.
- Consultar propiedades vistas del usuario.

---

## 2.4. Estados y UX

| Estado / UX | Comportamiento esperado |
|---|---|
| Usuario no autenticado | Al intentar publicar o ingresar a Mis publicaciones, el sistema redirige al login o registro. |
| Sesión activa | El usuario puede acceder al formulario, Mis publicaciones y acciones protegidas. |
| Límite gratuito alcanzado | Se bloquea el ingreso al formulario y se muestra un modal con opción hacia planes o pagos. |
| Formulario incompleto | Se resaltan campos obligatorios y se muestran mensajes claros. |
| Datos válidos | El sistema permite avanzar a la siguiente etapa del flujo. |
| Resumen final | La información se muestra en modo solo lectura antes de confirmar. |
| Publicando inmueble | Se muestra barra de progreso, botón en estado `Publicando...` y bloqueo de acciones duplicadas. |
| Publicación exitosa | Se muestra mensaje de éxito y la publicación aparece en Mis publicaciones. |
| Edición con cambios | Se habilita guardar y se muestra confirmación antes de actualizar. |
| Edición sin cambios | El sistema puede cerrar el formulario o indicar `No se detectaron cambios`. |
| Eliminación | Se muestra modal de confirmación y luego modal de éxito o error. |
| Detalle público | Muestra imágenes, descripción, mapa, contacto, parámetros y estadísticas visibles. |
| Error de conexión o servidor | Se muestra mensaje de error sin perder los datos ingresados. |
| Tutorial pendiente | Se muestra el tutorial de publicación si el usuario aún no lo confirmó. |
| Estadísticas disponibles | Se muestran visualizaciones y compartidos en tarjetas o detalles según corresponda. |
| Estadísticas sin registros | Se muestran contadores en `0` para evitar valores vacíos o inconsistentes. |

---

## 2.5. Servicios y Funciones Frontend

| Función / Servicio | Descripción |
|---|---|
| `obtenerMisPublicaciones()` | Obtiene las publicaciones del usuario autenticado desde `/api/publicaciones/mias`. |
| `obtenerDetallePublicacion(id)` | Obtiene el detalle público de una publicación por ID. |
| `editarPublicacion(id, payload)` | Envía datos modificados para actualizar una publicación. |
| `eliminarPublicacion(id)` | Solicita la eliminación lógica de una publicación. |
| `editarMultimediaPublicacion(id, formData)` | Envía imágenes nuevas o multimedia actualizada con `FormData`. |
| `toggleEstado(id, activa)` | Cambia el estado de una publicación entre activa o pausada, según servicio de perfil. |
| `obtenerMisPublicacionesConEstadisticas()` | Obtiene publicaciones del usuario incluyendo `totalVisualizaciones` y `totalCompartidos`. |
| `iniciarPublicidad(publicacionId)` | Inicia el proceso de publicidad de una publicación y puede devolver `checkoutUrl`. |
| `confirmarPublicidad(publicacionId, paymentIntentId, planId)` | Confirma el pago o activación de publicidad. |
| `cancelarPublicidad(publicacionId)` | Cancela una publicidad activa. |
| `obtenerEstadoPublicidad(publicacionId)` | Consulta si una publicación tiene publicidad activa o estado asociado. |
| `registrarVista(publicacionId)` | Registra una visualización cuando el usuario ingresa al detalle de una publicación. |
| `registrarCompartido(publicacionId)` | Registra un compartido cuando el usuario usa la opción de compartir. |
| `API /estadisticas-zona` | Ruta frontend que valida `zonaId` y `tipoOperacion` antes de consultar el backend. |

---

# 3. Arquitectura del Módulo Backend

El backend se encarga de validar, proteger, registrar, consultar y actualizar la información relacionada con publicaciones.

La EPIC se divide en módulos especializados para:

- Registro de publicación.
- Publicaciones.
- Multimedia.
- Parámetros personalizados.
- Estadísticas.
- Tutorial de publicación.
- Publicidad.
- Perfil relacionado con publicaciones.

---

## 3.1. Módulos del Backend

| Módulo / Carpeta | Función dentro de la EPIC |
|---|---|
| `backend/src/modules/registro-publicacion/` | Maneja el registro inicial de propiedades. Valida datos, usuario autenticado y límite gratuito. |
| `backend/src/modules/publicaciones/` | Gestiona Mis publicaciones, detalle, resumen final, confirmación, edición, eliminación, multimedia y publicidad. |
| `backend/src/modules/multimedia/` | Gestiona imágenes, videos, validaciones de archivo y subida a Cloudinary. |
| `backend/src/modules/parametros-publicacion/` | Gestiona parámetros personalizados y su relación con publicaciones. |
| `backend/src/modules/estadisticas-publicacion/` | Registra vistas, compartidos y consultas estadísticas. |
| `backend/src/modules/tutorial-publicacion/` | Maneja el contenido del tutorial y el estado de confirmación por usuario. |
| `backend/src/controllers/publicacionesController.ts` | Controlador encargado de gestionar solicitudes de publicación y validar si el usuario alcanzó el límite gratuito. |
| `backend/src/modules/publicaciones/publicaciones.repository.ts` | Capa de acceso a datos para consultar publicaciones y cantidad de propiedades publicadas por el usuario. |
| `backend/src/middleware/auth.middleware.ts` | Protege rutas que requieren usuario autenticado. |
| `backend/src/middleware/optional-auth.middleware.ts` | Permite identificar usuarios con token válido, pero deja pasar visitantes sin sesión para registrar vistas. |
| `backend/tsconfig.json` | Archivo de configuración del backend relacionado con reglas de tipado y rutas del módulo. |

---

## 3.2. Responsabilidades del Backend

| Responsabilidad | Descripción |
|---|---|
| Crear propiedad | Registra inmueble, publicación y ubicación dentro de una transacción. |
| Validar límite gratuito | Cuenta las publicaciones del usuario antes de permitir crear una nueva. |
| Listar publicaciones propias | Devuelve solo las publicaciones pertenecientes al usuario autenticado. |
| Obtener detalle público | Devuelve datos necesarios para mostrar la propiedad a usuarios y visitantes. |
| Obtener resumen final | Devuelve datos finales para revisión antes de publicar. |
| Confirmar publicación | Finaliza el proceso de publicación después de la revisión. |
| Editar publicación | Actualiza datos principales de una publicación propia. |
| Editar multimedia | Actualiza imágenes o videos de una publicación. |
| Eliminar publicación | Realiza eliminación lógica sin borrar físicamente la publicación de la base de datos. |
| Gestionar parámetros | Lista, crea y asocia parámetros personalizados a publicaciones. |
| Registrar multimedia | Sube imágenes a Cloudinary y registra videos. |
| Registrar estadísticas | Registra visualizaciones y compartidos de publicaciones o inmuebles. |
| Gestionar publicidad | Inicia, confirma, cancela y consulta publicidad de propiedades. |
| Gestionar tutorial | Consulta y confirma si el usuario ya vio el tutorial de publicación. |
| Validar permisos | Verifica que solo el propietario pueda editar, eliminar o modificar una publicación. |

---

## 3.3. Validaciones y Reglas de Negocio

| Regla / Validación | Descripción |
|---|---|
| Autenticación requerida | Publicar, editar, eliminar, confirmar, publicitar y modificar parámetros requieren token válido. |
| Autenticación opcional | Las vistas usan `optionalAuth` para permitir visitantes y usuarios logueados. |
| Límite de publicaciones gratuitas | Si el usuario supera el límite permitido, se lanza `LIMIT_REACHED` y se bloquea el flujo. |
| Transacción al crear | La creación registra inmueble, publicación y ubicación dentro de una transacción para mantener consistencia. |
| Propietario obligatorio | Solo el dueño puede editar, eliminar o modificar parámetros de una publicación. |
| Eliminación lógica | La publicación se oculta o cambia de estado, pero no se elimina físicamente. |
| Multimedia | Solo se aceptan PNG, JPG o JPEG, máximo 5 MB por imagen y hasta 5 imágenes por carga. |
| Parámetro duplicado | No se debe crear un parámetro personalizado si ya existe. |
| Resumen final | Debe mostrar información en solo lectura y conservar datos si el usuario vuelve. |
| Estadísticas en cero | Si no existen vistas o compartidos, el frontend debe mostrar `0`. |
| Validación de zona | Para estadísticas por zona, se debe validar `zonaId` y `tipoOperacion` antes de consultar. |
| Publicidad | El flujo debe manejar estados de inicio, confirmación, cancelación y consulta. |

---

# 4. Endpoints del Backend

Los endpoints de la EPIC se concentran en las siguientes tablas. Se recomienda mantener esta sección como referencia principal para integración entre frontend y backend.

---

## 4.1. Registro de Publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/properties` | Sí | Crea una propiedad nueva. Valida campos, usuario autenticado y límite gratuito. |
| `POST` | `/api/properties/cancel` | No obligatorio | Cancela la operación de registro y retorna un mensaje de cancelación. |

---

## 4.2. Publicaciones

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/publicaciones/mias` | Sí | Lista las publicaciones del usuario autenticado. |
| `GET` | `/api/publicaciones/:id/resumen-final` | Sí | Obtiene el resumen final de una publicación antes de confirmarla. |
| `GET` | `/api/publicaciones/:id/detalle` | No obligatorio | Obtiene el detalle público de una publicación. |
| `GET` | `/api/publicaciones/inmueble/:inmuebleId/detalle` | No obligatorio | Obtiene el detalle público mediante el ID del inmueble. |
| `PATCH` | `/api/publicaciones/:id/confirmar` | Sí | Confirma o finaliza el proceso de publicación. |
| `PUT` | `/api/publicaciones/:id` | Sí | Edita los datos principales de una publicación propia. |
| `PUT` | `/api/publicaciones/:id/multimedia` | Sí | Actualiza multimedia de una publicación usando carga de archivos. |
| `DELETE` | `/api/publicaciones/:id` | Sí | Elimina lógicamente una publicación propia. |

---

## 4.3. Multimedia

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/:publicacionId/multimedia` | Sí | Obtiene imágenes y videos de una publicación. |
| `POST` | `/api/:publicacionId/multimedia/video-link` | Sí | Registra un enlace de video para una publicación. |
| `POST` | `/api/:publicacionId/multimedia/images` | Sí | Sube imágenes mediante Multer y Cloudinary. |

---

## 4.4. Parámetros Personalizados

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/parametros` | No obligatorio | Lista parámetros personalizados disponibles. |
| `POST` | `/api/parametros` | Sí | Crea un nuevo parámetro personalizado. |
| `GET` | `/api/publicaciones/:publicacionId/parametros` | No obligatorio | Obtiene parámetros asociados a una publicación. |
| `PUT` | `/api/publicaciones/:publicacionId/parametros` | Sí | Reemplaza o actualiza parámetros de una publicación propia. |

---

## 4.5. Estadísticas de Publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/publicaciones/:publicacionId/vistas` | Opcional | Registra una vista de una publicación. Permite visitante no logueado. |
| `POST` | `/api/inmuebles/:inmuebleId/vistas` | Opcional | Registra una vista usando el ID del inmueble. |
| `POST` | `/api/publicaciones/:publicacionId/compartidos` | Sí | Registra que una publicación fue compartida. |
| `POST` | `/api/inmuebles/:inmuebleId/compartidos` | Sí | Registra compartido usando el ID del inmueble. |
| `POST` | `/api/publicaciones/estadisticas-publicas/resumen` | No obligatorio | Obtiene resumen público de estadísticas para varias publicaciones. |
| `GET` | `/api/publicaciones/:publicacionId/estadisticas` | Sí | Obtiene vistas y compartidos de una publicación. |
| `GET` | `/api/usuarios/me/propiedades-vistas` | Sí | Obtiene propiedades vistas por el usuario autenticado. |

---

## 4.6. Publicidad de Propiedades

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/publicaciones/:id/publicitar` | Sí | Inicia proceso de publicidad y puede retornar una URL de checkout. |
| `POST` | `/api/publicaciones/:id/publicitar/confirmar` | Sí | Confirma pago o activación de publicidad. |
| `DELETE` | `/api/publicaciones/:id/publicitar/cancelar` | Sí | Cancela publicidad activa de una publicación. |
| `GET` | `/api/publicaciones/:id/publicitar/estado` | No obligatorio | Consulta estado de publicidad de una publicación. |

---

## 4.7. Tutorial de Publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/tutorial-publicacion/` | Sí | Obtiene contenido del tutorial de publicación. |
| `GET` | `/api/tutorial-publicacion/estado` | Sí | Consulta si el usuario debe ver el tutorial. |
| `POST` | `/api/tutorial-publicacion/confirmar` | Sí | Confirma que el usuario ya vio el tutorial. |

---

## 4.8. Estadísticas por Zona

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/estadisticas-zona?zonaId=:zonaId&tipoOperacion=:tipoOperacion` | No obligatorio | Consulta estadísticas según zona y tipo de operación. |

---

## 4.9. Rutas de Perfil Relacionadas con Publicaciones

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `PATCH` | `/api/perfil/usuario/publicaciones/:id/estado` | Sí | Cambia estado activo o pausado de una publicación desde el perfil. |
| `DELETE` | `/api/perfil/usuario/publicaciones/:id` | Sí | Elimina una publicación desde rutas antiguas o de perfil. |
| `GET` | `/api/perfil/usuario/mis-publicaciones` | Sí | Obtiene publicaciones del usuario desde rutas de perfil. |

---

# 5. Contratos de Integración

Este punto indica qué datos necesita cada parte del sistema para comunicarse correctamente con el módulo de publicaciones.

---

## 5.1. Inputs Principales

### Crear publicación

```ts
interface CrearPublicacionPayload {
  titulo: string;
  tipoAccion: string;
  categoria: string;
  precio: number;
  superficieM2?: number;
  nroCuartos?: number;
  nroBanos?: number;
  descripcion: string;
  direccion: string;
  latitud?: number;
  longitud?: number;
  ciudad?: string;
  zona?: string;
  verticesDifuminado?: unknown;
}
````

### Editar publicación

```ts
interface EditarPublicacionPayload {
  titulo?: string;
  descripcion?: string;
  precio?: number;
  tipoOperacion?: string;
  ubicacion?: string;
  detalles?: string;
}
```

### Actualizar parámetros personalizados

```ts
interface ReplacePublicationParametersPayload {
  parametros: Array<{
    parametroId: number;
    valor?: string | null;
  }>;
}
```

### Subir multimedia

```ts
FormData {
  imagenesNuevas: File[];
  images: File[];
}
```

---

## 5.2. Outputs Principales

| Acción                 | Resultado esperado                                                             |
| ---------------------- | ------------------------------------------------------------------------------ |
| Crear publicación      | Se crea inmueble, publicación y ubicación.                                     |
| Confirmar publicación  | La publicación queda disponible en la plataforma.                              |
| Editar publicación     | Los datos modificados se actualizan y se reflejan en Mis publicaciones.        |
| Eliminar publicación   | La publicación cambia de estado y deja de mostrarse públicamente.              |
| Subir multimedia       | Se registran imágenes o videos asociados a la publicación.                     |
| Crear parámetros       | Se registra un nuevo parámetro personalizado.                                  |
| Actualizar parámetros  | Se asocian parámetros a una publicación.                                       |
| Registrar vista        | Aumenta el contador de visualizaciones.                                        |
| Registrar compartido   | Aumenta el contador de compartidos.                                            |
| Confirmar tutorial     | El tutorial ya no se muestra nuevamente al usuario.                            |
| Publicitar propiedad   | La publicación entra a un flujo de promoción o publicidad.                     |
| Consultar estadísticas | El sistema devuelve vistas, compartidos o métricas públicas según corresponda. |

---

# 6. Estrategia de Validación y Pruebas del Feature

Actualmente no se identificó una carpeta específica de pruebas automatizadas para esta EPIC. Por ello, se recomienda mantener validación manual obligatoria y posteriormente agregar pruebas unitarias e integrales para los casos críticos.

---

## 6.1. Tests Automatizados

| Campo              | Detalle                                                                                                                       |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------- |
| Ubicación de tests | No identificado actualmente.                                                                                                  |
| Estado             | Pendiente / validación manual.                                                                                                |
| Recomendación      | Crear pruebas para validación de límites, permisos, formularios, estadísticas, multimedia, parámetros, tutorial y publicidad. |

---

## 6.2. Validación Manual Obligatoria

| Caso                                    | Pasos                                                         | Resultado esperado                                                         |
| --------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Usuario no autenticado intenta publicar | Ir al Home y hacer clic en **Publicar propiedad**.            | El sistema redirige a Login / Registro.                                    |
| Usuario autenticado publica             | Iniciar sesión y hacer clic en **Publicar propiedad**.        | Se abre el formulario de publicación.                                      |
| Usuario supera límite gratuito          | Intentar publicar teniendo el límite alcanzado.               | Se muestra modal de límite y opción de planes/pagos.                       |
| Campos obligatorios vacíos              | Dejar campos requeridos vacíos y continuar.                   | El sistema muestra errores y bloquea el avance.                            |
| Publicación completa                    | Completar datos, ubicación, multimedia, parámetros y resumen. | La publicación se crea correctamente.                                      |
| Editar publicación                      | Ir a **Mis publicaciones** y editar una publicación propia.   | Los cambios se guardan correctamente.                                      |
| Eliminar publicación                    | Eliminar una publicación propia desde **Mis publicaciones**.  | Se realiza eliminación lógica y deja de mostrarse.                         |
| Ver detalle                             | Abrir una propiedad desde resultados.                         | Se muestra detalle con imágenes, mapa, descripción, parámetros y contacto. |
| Registrar vista                         | Ingresar al detalle de una propiedad.                         | Aumenta el contador de visualizaciones.                                    |
| Compartir propiedad                     | Hacer clic en compartir.                                      | Aumenta el contador de compartidos.                                        |
| Subir multimedia                        | Agregar imágenes PNG/JPG/JPEG.                                | Las imágenes se suben y quedan asociadas.                                  |
| Parámetros personalizados               | Crear o seleccionar parámetros.                               | Los parámetros se asocian a la publicación.                                |
| Tutorial                                | Ingresar al flujo con tutorial no confirmado.                 | El sistema muestra el tutorial y luego permite confirmarlo.                |
| Publicitar propiedad                    | Iniciar publicidad desde **Mis publicaciones**.               | Se inicia o confirma el proceso de publicidad.                             |
| Estadísticas por zona                   | Seleccionar zona y tipo de operación.                         | El dashboard muestra gráficos y resultados estadísticos.                   |
| Publicación sin estadísticas            | Abrir una publicación sin vistas ni compartidos.              | El frontend muestra `0` en los contadores.                                 |

---

# 7. Puntos de Dolor, Deuda Técnica o Gotchas

| Punto de cuidado               | Descripción                                                                                                                                       |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Validación del límite gratuito | Debe realizarse antes de entrar al formulario para evitar que el usuario complete datos innecesariamente.                                         |
| Rutas duplicadas o antiguas    | Existen servicios que usan `/api/perfil/usuario/mis-publicaciones` y otros `/api/publicaciones/mias`. Se debe cuidar cuál pantalla usa cada ruta. |
| `optionalAuth`                 | No debe cambiarse por `requireAuth` en vistas, porque las visualizaciones deben registrarse también para visitantes.                              |
| Multimedia con Cloudinary      | Si fallan Cloudinary o sus variables de entorno, puede fallar la subida de imágenes.                                                              |
| Límite de imágenes             | Actualmente se permite un máximo de 5 imágenes por carga. Cambiar esto requiere revisar diseño, rendimiento y almacenamiento.                     |
| Eliminación lógica             | No se debe eliminar físicamente la publicación de la base de datos. Solo debe ocultarse o cambiar de estado.                                      |
| Permisos de propietario        | Editar, eliminar y modificar parámetros debe validar que la publicación pertenezca al usuario autenticado.                                        |
| Estadísticas en cero           | Si no existen registros, el frontend debe mostrar `0` en vistas y compartidos.                                                                    |
| Resumen final                  | Debe ser solo lectura y permitir volver sin perder información.                                                                                   |
| Consistencia visual            | Los modales de editar, eliminar, publicar, error y éxito deben tener estilo uniforme.                                                             |
| Formularios largos             | Se debe mantener el estado al retroceder entre pasos para no perder información.                                                                  |
| Publicidad                     | El flujo de publicidad depende de confirmaciones de pago o checkout, por lo que debe manejar errores y cancelaciones.                             |
| Estadísticas por zona          | Debe validarse que `zonaId` y `tipoOperacion` existan antes de consultar el backend.                                                              |
| Tutorial de publicación        | Debe mostrarse solo si el usuario aún no confirmó que ya lo vio.                                                                                  |
| Servicios frontend             | Deben mantenerse alineados con los endpoints reales del backend para evitar rutas rotas.                                                          |
| Tipado TypeScript              | Los contratos deben mantenerse actualizados en `frontend/src/types/publicacion.ts` para evitar inconsistencias entre frontend y backend.          |
