# EPIC Página de Publicación / Gestión de Publicaciones de Inmuebles

## Índice

| N° | Sección |
|---:|---------|
| 1 | [Contexto](#1-contexto) |
| 2 | [Arquitectura del Módulo](#2-arquitectura-del-módulo) |
| 3 | [Backend](#3-backend) |
| 4 | [Endpoints del Backend](#4-endpoints-del-backend) |
| 5 | [Contratos de Integración: Inputs y Outputs](#5-contratos-de-integración-inputs-y-outputs) |
| 6 | [Estrategia de Validación y Pruebas del Feature](#6-estrategia-de-validación-y-pruebas-del-feature) |
| 7 | [Puntos de Dolor, Deuda Técnica o Gotchas](#7-puntos-de-dolor-deuda-técnica-o-gotchas) |

---

# 1. Contexto

La EPIC de **Publicaciones de Inmuebles** permite que un usuario pueda registrar, publicar, visualizar, editar, eliminar y administrar sus propiedades dentro de la plataforma inmobiliaria.

Esta funcionalidad conecta al propietario, que necesita ofrecer sus inmuebles, con el visitante o usuario interesado, que necesita revisar información clara antes de contactarse.

Dentro de esta EPIC se incluyen funcionalidades como:

- Publicación de inmuebles.
- Validación de sesión.
- Límite de publicaciones gratuitas.
- Carga multimedia.
- Parámetros personalizados.
- Resumen final.
- Edición de publicaciones.
- Eliminación de publicaciones.
- Detalle público.
- Mapas.
- Estadísticas de vistas y compartidos.
- Tutorial de publicación.
- Publicidad de propiedades.

---

# 2. Arquitectura del Módulo

## 2.1. Rutas

| Módulo / Carpeta | Función dentro de la EPIC |
|---|---|
| `frontend/src/app/registro-inmueble/page.tsx` | Pantalla principal para iniciar el registro de una propiedad. |
| `frontend/src/app/resumen-final/page.tsx` | Página que muestra el resumen final de la publicación antes de confirmar. |
| `frontend/src/components/publicacion/` | Componentes relacionados con publicar, editar, eliminar, confirmar, errores, progreso y modales. |
| `frontend/src/components/contenido-multimedia/` | Componentes para agregar fotos y videos al inmueble. |
| `frontend/src/components/resumen-final/` | Componentes que muestran la información final de la propiedad antes de publicarla. |
| `frontend/src/components/detalle-propiedad/` | Componentes de la página pública de detalle de propiedad. |
| `frontend/src/components/extras-propiedad/` | Componentes para mostrar extras o tags adicionales de la propiedad. |
| `frontend/src/services/publicaciones.service.ts` | Servicio frontend para consumir endpoints de publicaciones. |
| `frontend/src/services/publicacion.service.ts` | Servicio frontend para acciones de publicaciones, estadísticas y publicidad. |

---

## 2.2. Componentes Clave

| Funcionalidad | Descripción |
|---|---|
| Acceso desde Header/Home | Permite ingresar al flujo de publicación desde la navegación principal. |
| Validación de sesión | Si el usuario no está logueado, se redirige al login o registro. |
| Validación de límite gratuito | Si el usuario alcanzó el límite de publicaciones gratuitas, se muestra un modal de planes o pagos. |
| Formulario de publicación | Permite ingresar datos obligatorios del inmueble como título, precio, tipo, descripción, habitaciones, baños, dirección y zona. |
| Contenido multimedia | Permite agregar imágenes y videos para mostrar mejor la propiedad. |
| Parámetros personalizados | Permite agregar características adicionales como balcón, terraza, vista panorámica u otros. |
| Resumen final | Muestra toda la información ingresada antes de confirmar la publicación. |
| Confirmación de publicación | Permite finalizar el proceso y publicar el inmueble. |
| Mis publicaciones | Muestra las propiedades creadas por el usuario autenticado. |
| Editar publicación | Permite actualizar los datos de una propiedad propia. |
| Editar multimedia | Permite modificar imágenes o videos de una publicación. |
| Eliminar publicación | Permite retirar una propiedad mediante eliminación lógica. |
| Detalle de propiedad | Muestra la vista pública del inmueble con imágenes, mapa, descripción, contacto y parámetros. |
| Estadísticas | Muestra visualizaciones y compartidos de cada publicación. |
| Publicidad de propiedad | Permite iniciar, confirmar o cancelar la publicidad de una publicación. |
| Tutorial de publicación | Muestra una guía inicial al usuario para orientar el proceso de publicación. |

---

## 2.3. Flujo General

### Flujo de publicación

1. El usuario ingresa desde el **Header** o **Home**.
2. El sistema valida si el usuario inició sesión.
3. Si el usuario no está autenticado, se redirige a **Login / Registro**.
4. Si el usuario está autenticado, se valida el límite de publicaciones gratuitas.
5. El usuario completa el formulario de publicación.
6. El usuario agrega imágenes o videos.
7. El usuario agrega parámetros personalizados.
8. El sistema muestra el resumen final.
9. El usuario confirma la publicación.
10. La publicación queda disponible en la plataforma.

### Flujo de edición

1. El usuario ingresa a **Mis publicaciones**.
2. Selecciona una publicación propia.
3. Edita datos principales o multimedia.
4. El backend valida permisos de propietario.
5. Los cambios se guardan correctamente.

### Flujo de eliminación

1. El usuario ingresa a **Mis publicaciones**.
2. Selecciona una publicación propia.
3. Confirma la eliminación.
4. El sistema realiza una eliminación lógica.
5. La publicación deja de mostrarse públicamente.

### Flujo de visualización pública

1. El visitante o usuario ingresa al detalle de una propiedad.
2. El sistema carga imágenes, descripción, ubicación, contacto y parámetros.
3. Se registra una vista de la publicación o inmueble.
4. El usuario puede compartir la propiedad.
5. Si comparte la publicación, se registra un compartido.

### Flujo de publicidad

1. El usuario ingresa a **Mis publicaciones**.
2. Selecciona una propiedad.
3. Inicia el proceso de publicidad.
4. El sistema puede generar una URL de checkout o flujo de pago.
5. El usuario confirma la publicidad.
6. La publicación pasa a estado de promoción activa.

---

## 2.4. Servicios Frontend

| Servicio | Función |
|---|---|
| `obtenerMisPublicaciones()` | Obtiene las publicaciones del usuario autenticado. |
| `obtenerDetallePublicacion(id)` | Obtiene la información pública detallada de una publicación. |
| `editarPublicacion(id, payload)` | Envía cambios para actualizar una publicación. |
| `eliminarPublicacion(id)` | Solicita la eliminación lógica de una publicación. |
| `editarMultimediaPublicacion(id, formData)` | Envía imágenes nuevas o multimedia actualizada. |
| `obtenerMisPublicacionesConEstadisticas()` | Obtiene publicaciones con vistas y compartidos. |
| `iniciarPublicidad(publicacionId)` | Inicia el proceso de publicidad de una propiedad. |
| `confirmarPublicidad(publicacionId, paymentIntentId, planId)` | Confirma el pago o activación de publicidad. |
| `cancelarPublicidad(publicacionId)` | Cancela una publicidad activa. |
| `obtenerEstadoPublicidad(publicacionId)` | Consulta si la publicación tiene publicidad activa. |

---

# 3. Backend

## 3.1. Módulos Principales del Backend

| Módulo / Carpeta | Función dentro de la EPIC |
|---|---|
| `backend/src/modules/registro-publicacion/` | Maneja el registro inicial de propiedades. |
| `backend/src/modules/publicaciones/` | Gestiona listado, detalle, edición, eliminación, resumen, confirmación y publicidad. |
| `backend/src/modules/multimedia/` | Maneja imágenes, videos y subida a Cloudinary. |
| `backend/src/modules/parametros-publicacion/` | Gestiona parámetros personalizados de propiedades. |
| `backend/src/modules/estadisticas-publicacion/` | Registra vistas, compartidos y consultas estadísticas. |
| `backend/src/modules/tutorial-publicacion/` | Maneja el tutorial de publicación y su estado por usuario. |
| `backend/src/middleware/auth.middleware.ts` | Protege rutas que requieren usuario autenticado. |
| `backend/src/middleware/optional-auth.middleware.ts` | Permite rutas con usuario opcional, especialmente para registrar vistas. |

---

## 3.2. Funciones Principales del Backend

| Funcionalidad | Descripción |
|---|---|
| Crear propiedad | Registra inmueble, publicación y ubicación dentro de una transacción. |
| Validar límite gratuito | Antes de publicar, verifica cuántas publicaciones tiene el usuario. |
| Listar mis publicaciones | Devuelve las propiedades creadas por el usuario autenticado. |
| Obtener detalle | Devuelve la información completa para la vista pública de una publicación. |
| Obtener resumen final | Devuelve los datos necesarios para mostrar la revisión antes de publicar. |
| Confirmar publicación | Cambia o confirma el estado de una publicación. |
| Editar publicación | Actualiza los datos principales de una publicación propia. |
| Editar multimedia | Permite actualizar imágenes o videos de una publicación. |
| Eliminar publicación | Realiza una eliminación lógica, sin borrar físicamente de la base de datos. |
| Gestionar parámetros y tags | Crea, lista y asocia parámetros personalizados y tags a publicaciones. |
| Gestionar multimedia | Sube imágenes a Cloudinary y registra enlaces de video. |
| Registrar estadísticas | Registra vistas y compartidos de publicaciones o inmuebles. |
| Gestionar publicidad | Inicia, confirma, cancela y consulta publicidad de una publicación. |
| Gestionar tutorial | Consulta y confirma si el usuario ya vio el tutorial de publicación. |

---

# 4. Endpoints del Backend

Los endpoints se agrupan por módulo para que sea más fácil identificar qué ruta consume cada funcionalidad.

---

## 4.1. Registro de Publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/properties` | Sí | Crea una propiedad nueva. Valida campos, usuario autenticado y límite gratuito. |
| `POST` | `/api/properties/cancel` | No obligatorio | Cancela la operación de registro y retorna mensaje de cancelación. |

---

## 4.2. Publicaciones

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/publicaciones/mias` | Sí | Lista las publicaciones del usuario autenticado. |
| `GET` | `/api/publicaciones/:id/resumen-final` | Sí | Obtiene el resumen final de una publicación antes de confirmarla. |
| `GET` | `/api/publicaciones/:id/detalle` | No obligatorio | Obtiene el detalle público de una publicación. |
| `GET` | `/api/publicaciones/inmueble/:inmuebleId/detalle` | No obligatorio | Obtiene el detalle público mediante el ID del inmueble. |
| `PATCH` | `/api/publicaciones/:id/confirmar` | Sí | Confirma o finaliza el proceso de publicación. |
| `PUT` | `/api/publicaciones/:id` | Sí | Edita los datos principales de una publicación. |
| `PUT` | `/api/publicaciones/:id/multimedia` | Sí | Actualiza la multimedia de una publicación. |
| `DELETE` | `/api/publicaciones/:id` | Sí | Elimina lógicamente una publicación propia. |

---

## 4.3. Multimedia

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/:publicacionId/multimedia` | Sí | Obtiene las imágenes y videos de una publicación. |
| `POST` | `/api/:publicacionId/multimedia/video-link` | Sí | Registra un enlace de video para una publicación. |
| `POST` | `/api/:publicacionId/multimedia/images` | Sí | Sube imágenes de una publicación usando Multer y Cloudinary. |

---

## 4.4. Parámetros Personalizados

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/parametros` | No obligatorio | Lista los parámetros personalizados disponibles. |
| `POST` | `/api/parametros` | Sí | Crea un nuevo parámetro personalizado. |
| `GET` | `/api/publicaciones/:publicacionId/parametros` | No obligatorio | Obtiene los parámetros asociados a una publicación. |
| `PUT` | `/api/publicaciones/:publicacionId/parametros` | Sí | Reemplaza o actualiza los parámetros de una publicación propia. |

---

## 4.5. Estadísticas de Publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/publicaciones/:publicacionId/vistas` | Opcional | Registra una vista de una publicación. Permite visitantes no logueados. |
| `POST` | `/api/inmuebles/:inmuebleId/vistas` | Opcional | Registra una vista usando el ID del inmueble. |
| `POST` | `/api/publicaciones/:publicacionId/compartidos` | Sí | Registra que una publicación fue compartida. |
| `POST` | `/api/inmuebles/:inmuebleId/compartidos` | Sí | Registra compartido usando el ID del inmueble. |
| `POST` | `/api/publicaciones/estadisticas-publicas/resumen` | No obligatorio | Obtiene un resumen público de estadísticas de varias publicaciones. |
| `GET` | `/api/publicaciones/:publicacionId/estadisticas` | Sí | Obtiene vistas y compartidos de una publicación. |
| `GET` | `/api/usuarios/me/propiedades-vistas` | Sí | Obtiene las propiedades vistas por el usuario autenticado. |

---

## 4.6. Publicidad de Propiedades

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/publicaciones/:id/publicitar` | Sí | Inicia el proceso de publicidad y puede retornar una URL de checkout. |
| `POST` | `/api/publicaciones/:id/publicitar/confirmar` | Sí | Confirma el pago o activación de publicidad. |
| `DELETE` | `/api/publicaciones/:id/publicitar/cancelar` | Sí | Cancela una publicidad activa. |
| `GET` | `/api/publicaciones/:id/publicitar/estado` | No obligatorio | Consulta el estado de publicidad de una publicación. |

---

## 4.7. Tutorial de Publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/tutorial-publicacion/` | Sí | Obtiene el contenido del tutorial de publicación. |
| `GET` | `/api/tutorial-publicacion/estado` | Sí | Consulta si el usuario debe ver el tutorial. |
| `POST` | `/api/tutorial-publicacion/confirmar` | Sí | Confirma que el usuario ya vio el tutorial. |

---

## 4.8. Estadísticas por Zona

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/estadisticas-zona?zonaId=:zonaId&tipoOperacion=:tipoOperacion` | Sí | Consulta estadísticas según zona y tipo de operación. |

---

# 5. Contratos de Integración: Inputs y Outputs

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
```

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
  imagenesNuevas: File[]
}
```

---

## 5.2. Outputs Principales

| Acción | Resultado esperado |
|---|---|
| Crear publicación | Se crea inmueble, publicación y ubicación. |
| Confirmar publicación | La publicación queda disponible en la plataforma. |
| Editar publicación | Los datos modificados se actualizan. |
| Eliminar publicación | La publicación cambia de estado y deja de mostrarse públicamente. |
| Subir multimedia | Se registran imágenes o videos asociados a la publicación. |
| Crear parámetros | Se registra un nuevo parámetro personalizado. |
| Actualizar parámetros | Se asocian parámetros a una publicación. |
| Registrar vista | Aumenta el contador de visualizaciones. Esto incluye hasta las propias vistas del mismo usuario de sus propias publicaciones. |
| Registrar compartido | Aumenta el contador de compartidos. También incluye la cantidad de compartidos del mismo usuario. |
| Confirmar tutorial | El tutorial ya no se muestra nuevamente al usuario. |
| Publicitar propiedad | La publicación pasa a un flujo de promoción o publicidad. |

---

# 6. Estrategia de Validación y Pruebas del Feature

## 6.1. Validación Manual Obligatoria

| Caso | Pasos | Resultado esperado |
|---|---|---|
| Usuario no autenticado intenta publicar | Ir al Home y hacer clic en **Publicar propiedad**. | El sistema redirige a Login / Registro. |
| Usuario autenticado publica | Iniciar sesión y hacer clic en **Publicar propiedad**. | Se abre el formulario de publicación. |
| Usuario supera límite gratuito | Intentar publicar teniendo el límite alcanzado. | Se muestra modal de límite y opción de planes/pagos. |
| Campos obligatorios vacíos | Dejar campos requeridos vacíos y continuar. | El sistema muestra errores y bloquea el avance. |
| Publicación completa | Completar datos, ubicación, multimedia, parámetros y resumen. | La publicación se crea correctamente. |
| Editar publicación | Ir a **Mis publicaciones** y editar una publicación propia. | Los cambios se guardan correctamente. |
| Eliminar publicación | Eliminar una publicación propia desde **Mis publicaciones**. | Se realiza eliminación lógica y deja de mostrarse. |
| Ver detalle | Abrir una propiedad desde resultados. | Se muestra detalle con imágenes, mapa, descripción, parámetros y contacto. |
| Registrar vista | Ingresar al detalle de una propiedad. | Aumenta el contador de visualizaciones. |
| Compartir propiedad | Hacer clic en compartir. | Aumenta el contador de compartidos. |
| Subir multimedia | Agregar imágenes PNG/JPG/JPEG. | Las imágenes se suben y quedan asociadas. |
| Parámetros personalizados | Crear o seleccionar parámetros. | Los parámetros se asocian a la publicación. |
| Publicitar propiedad | Iniciar publicidad desde **Mis publicaciones**. | Se inicia o confirma el proceso de publicidad. |

---

# 7. Puntos de Dolor, Deuda Técnica o Gotchas

| Punto de cuidado | Descripción |
|---|---|
| Validación del límite gratuito | Debe realizarse antes de entrar al formulario para evitar que el usuario complete datos innecesariamente. |
| Rutas duplicadas o antiguas | Existen servicios que usan `/api/perfil/usuario/mis-publicaciones` y otros `/api/publicaciones/mias`; se debe cuidar cuál pantalla usa cada ruta. |
| `optionalAuth` | No debe cambiarse por `requireAuth` en vistas, porque las visualizaciones deben registrarse también para visitantes. |
| Multimedia con Cloudinary | Si falla Cloudinary o sus variables de entorno, puede fallar la subida de imágenes. |
| Límite de imágenes | Actualmente se permite un máximo de 5 imágenes por carga. |
| Eliminación lógica | No se debe eliminar físicamente la publicación de la base de datos. Solo debe ocultarse o cambiar de estado. |
| Permisos de propietario | Editar, eliminar y modificar parámetros debe validar que la publicación pertenezca al usuario autenticado. |
| Estadísticas en cero | Si no existen registros, el frontend debe mostrar `0` en vistas y compartidos. |
| Resumen final | Debe ser solo lectura y permitir volver sin perder información. |
| Consistencia visual | Los modales de editar, eliminar, publicar, error y éxito deben tener estilo uniforme. |
| Formularios largos | Se debe mantener el estado al retroceder entre pasos para no perder información. |

---