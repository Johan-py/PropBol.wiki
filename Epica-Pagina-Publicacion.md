# Índice

| N° | Sección |
|---:|---------|
| 1 | [Rutas de la Épica](#1-rutas-de-la-épica) |
| 2 | [Componentes Clave](#2-componentes-clave) |
| 3 | [Flujos de Interacción](#3-flujos-de-interacción) |
| 4 | [Estados y UX](#4-estados-y-ux) |
| 5 | [Endpoints del Backend](#5-endpoints-del-backend) |
| 6 | [Módulos Backend Relevantes](#6-módulos-backend-relevantes) |
| 7 | [Lógica de Negocio](#7-lógica-de-negocio) |

---

# 1. Rutas de la Épica

## Frontend

| Ruta / Archivo | Descripción |
|---|---|
| `frontend/src/app/registro-inmueble/page.tsx` | Pantalla principal para iniciar el registro de una propiedad. |
| `frontend/src/app/resumen-final/page.tsx` | Página que muestra el resumen final antes de confirmar la publicación. |
| `frontend/src/services/publicaciones.service.ts` | Servicio para consumir endpoints de publicaciones. |
| `frontend/src/services/publicacion.service.ts` | Servicio para acciones de publicaciones, estadísticas y publicidad. |

## Backend

| Ruta / Módulo | Descripción |
|---|---|
| `backend/src/modules/registro-publicacion/` | Maneja el registro inicial de propiedades. |
| `backend/src/modules/publicaciones/` | Gestiona listado, detalle, edición, eliminación, resumen, confirmación y publicidad. |
| `backend/src/modules/multimedia/` | Maneja imágenes, videos y subida a Cloudinary. |
| `backend/src/modules/parametros-publicacion/` | Gestiona parámetros personalizados. |
| `backend/src/modules/estadisticas-publicacion/` | Registra vistas, compartidos y estadísticas. |
| `backend/src/modules/tutorial-publicacion/` | Maneja el tutorial de publicación. |

---

# 2. Componentes Clave

| Componente / Carpeta | Función |
|---|---|
| `frontend/src/components/publicacion/` | Componentes para publicar, editar, eliminar, confirmar, errores, progreso y modales. |
| `frontend/src/components/contenido-multimedia/` | Componentes para agregar fotos y videos al inmueble. |
| `frontend/src/components/resumen-final/` | Componentes del resumen final antes de publicar. |
| `frontend/src/components/detalle-propiedad/` | Componentes de la vista pública de detalle de propiedad. |
| `frontend/src/components/extras-propiedad/` | Componentes para extras, tags o características adicionales. |

---

# 3. Flujos de Interacción

## Publicación de inmueble

1. El usuario ingresa desde el Home o Header.
2. El sistema valida si el usuario inició sesión.
3. Si no está autenticado, se redirige a Login / Registro.
4. Si está autenticado, se valida el límite de publicaciones gratuitas.
5. El usuario completa el formulario de publicación.
6. El usuario agrega multimedia.
7. El usuario agrega parámetros personalizados.
8. El sistema muestra el resumen final.
9. El usuario confirma la publicación.
10. La propiedad queda publicada en la plataforma.

## Edición de publicación

1. El usuario ingresa a **Mis publicaciones**.
2. Selecciona una publicación propia.
3. Edita datos principales o multimedia.
4. El backend valida permisos de propietario.
5. Se guardan los cambios.

## Eliminación de publicación

1. El usuario selecciona una publicación propia.
2. Confirma la eliminación.
3. El backend realiza eliminación lógica.
4. La publicación deja de mostrarse públicamente.

---

# 4. Estados y UX

| Estado | Comportamiento esperado |
|---|---|
| Usuario no autenticado | Redirección a Login / Registro. |
| Límite gratuito alcanzado | Mostrar modal de planes o pagos. |
| Campos obligatorios vacíos | Mostrar errores y bloquear avance. |
| Carga multimedia exitosa | Mostrar imágenes/videos asociados. |
| Error en Cloudinary | Mostrar mensaje de error claro. |
| Publicación confirmada | Mostrar confirmación de éxito. |
| Publicación eliminada | Ocultar publicación del listado público. |
| Estadísticas en cero | Mostrar `0` vistas y `0` compartidos. |
| Resumen final | Solo lectura, con opción de volver sin perder datos. |

---

# 5. Endpoints del Backend

## Registro de publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/properties` | Sí | Crea una propiedad nueva. |
| `POST` | `/api/properties/cancel` | No obligatorio | Cancela la operación de registro. |

## Publicaciones

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/publicaciones/mias` | Sí | Lista publicaciones del usuario autenticado. |
| `GET` | `/api/publicaciones/:id/resumen-final` | Sí | Obtiene resumen final. |
| `GET` | `/api/publicaciones/:id/detalle` | No obligatorio | Obtiene detalle público. |
| `GET` | `/api/publicaciones/inmueble/:inmuebleId/detalle` | No obligatorio | Obtiene detalle por ID de inmueble. |
| `PATCH` | `/api/publicaciones/:id/confirmar` | Sí | Confirma la publicación. |
| `PUT` | `/api/publicaciones/:id` | Sí | Edita datos principales. |
| `PUT` | `/api/publicaciones/:id/multimedia` | Sí | Actualiza multimedia. |
| `DELETE` | `/api/publicaciones/:id` | Sí | Elimina lógicamente una publicación. |

## Multimedia

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/:publicacionId/multimedia` | Sí | Obtiene imágenes y videos. |
| `POST` | `/api/:publicacionId/multimedia/video-link` | Sí | Registra enlace de video. |
| `POST` | `/api/:publicacionId/multimedia/images` | Sí | Sube imágenes usando Multer y Cloudinary. |

## Parámetros personalizados

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/parametros` | No obligatorio | Lista parámetros disponibles. |
| `POST` | `/api/parametros` | Sí | Crea un nuevo parámetro. |
| `GET` | `/api/publicaciones/:publicacionId/parametros` | No obligatorio | Obtiene parámetros de una publicación. |
| `PUT` | `/api/publicaciones/:publicacionId/parametros` | Sí | Actualiza parámetros de una publicación. |

## Estadísticas

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/publicaciones/:publicacionId/vistas` | Opcional | Registra vista por publicación. |
| `POST` | `/api/inmuebles/:inmuebleId/vistas` | Opcional | Registra vista por inmueble. |
| `POST` | `/api/publicaciones/:publicacionId/compartidos` | Sí | Registra compartido por publicación. |
| `POST` | `/api/inmuebles/:inmuebleId/compartidos` | Sí | Registra compartido por inmueble. |
| `POST` | `/api/publicaciones/estadisticas-publicas/resumen` | No obligatorio | Obtiene resumen público de estadísticas. |
| `GET` | `/api/publicaciones/:publicacionId/estadisticas` | Sí | Obtiene vistas y compartidos. |
| `GET` | `/api/usuarios/me/propiedades-vistas` | Sí | Obtiene propiedades vistas por el usuario. |

## Publicidad

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `POST` | `/api/publicaciones/:id/publicitar` | Sí | Inicia publicidad. |
| `POST` | `/api/publicaciones/:id/publicitar/confirmar` | Sí | Confirma pago o activación. |
| `DELETE` | `/api/publicaciones/:id/publicitar/cancelar` | Sí | Cancela publicidad activa. |
| `GET` | `/api/publicaciones/:id/publicitar/estado` | No obligatorio | Consulta estado de publicidad. |

## Tutorial de publicación

| Método | Endpoint | Auth | Descripción |
|---|---|---|---|
| `GET` | `/api/tutorial-publicacion/` | Sí | Obtiene contenido del tutorial. |
| `GET` | `/api/tutorial-publicacion/estado` | Sí | Consulta si debe mostrarse el tutorial. |
| `POST` | `/api/tutorial-publicacion/confirmar` | Sí | Confirma que el usuario vio el tutorial. |

---

# 6. Módulos Backend Relevantes

| Módulo | Responsabilidad |
|---|---|
| `registro-publicacion` | Crear inmueble, publicación y ubicación. |
| `publicaciones` | Gestionar publicaciones, resumen, confirmación, edición y eliminación. |
| `multimedia` | Subida de imágenes y registro de videos. |
| `parametros-publicacion` | Asociación de parámetros personalizados. |
| `estadisticas-publicacion` | Registro de vistas y compartidos. |
| `tutorial-publicacion` | Estado y contenido del tutorial. |
| `auth.middleware.ts` | Protección de rutas privadas. |
| `optional-auth.middleware.ts` | Permite visitantes en rutas públicas o estadísticas. |

---

# 7. Lógica de Negocio

## Reglas principales

- El usuario debe estar autenticado para crear, editar, eliminar o publicitar una publicación.
- El sistema debe validar el límite de publicaciones gratuitas antes de entrar al formulario.
- La eliminación de publicaciones debe ser lógica, no física.
- Solo el propietario puede editar, eliminar o modificar parámetros de su publicación.
- Las vistas pueden registrarse con usuario autenticado o visitante anónimo.
- Los compartidos aumentan el contador de compartidos de la publicación o inmueble.
- La publicación debe permitir imágenes y videos como contenido multimedia.
- El resumen final debe ser de solo lectura.
- El usuario debe poder volver desde el resumen final sin perder información.
- La publicidad puede iniciarse, confirmarse, cancelarse o consultarse.

## Puntos de cuidado

| Punto | Descripción |
|---|---|
| Límite gratuito | Validar antes de mostrar el formulario. |
| Rutas duplicadas | Revisar uso entre `/api/perfil/usuario/mis-publicaciones` y `/api/publicaciones/mias`. |
| `optionalAuth` | No cambiar por `requireAuth` en vistas públicas. |
| Cloudinary | Validar variables de entorno y errores de subida. |
| Límite de imágenes | Actualmente se permite máximo 5 imágenes por carga. |
| Permisos | Validar siempre que la publicación pertenezca al usuario autenticado. |
| Estadísticas | Mostrar `0` cuando no existan registros. |
| Modales | Mantener consistencia visual en éxito, error, edición y eliminación. |