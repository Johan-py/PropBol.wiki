# Documentación de Historias de Usuario — Sprints 1, 2 y 3

> Plataforma Inmobiliaria PropBol | Referencia técnica d eel equipo de desarrollo :  ByteMafia

---

## Índice

### Sprint 1 — Completado
- [HU-1 — Header de navegación con logo y menú de usuario](#hu-1--header-de-navegación-con-logo-y-menú-de-usuario)
- [HU-2 — Banner principal con buscador de propiedades](#hu-2--banner-principal-con-buscador-de-propiedades)
- [HU-3 — Listado de ofertas por ciudad y categoría](#hu-3--listado-de-ofertas-por-ciudad-y-categoría)
- [HU-4 — Pie de página institucional](#hu-4--pie-de-página-institucional)
- [HU-6 — Creación y publicación de artículos de blog](#hu-6--creación-y-publicación-de-artículos-de-blog)
- [HU-7 — Vista previa de blogs recientes del usuario](#hu-7--vista-previa-de-blogs-recientes-del-usuario)

### Sprint 2 — Completado
- [HU-01 — Filtros avanzados de búsqueda de propiedades](#hu-01--filtros-avanzados-de-búsqueda-de-propiedades)
- [HU-02 — Carrusel de propiedades destacadas](#hu-02--carrusel-de-propiedades-destacadas)
- [HU-03 — Buscador inteligente con autocompletado](#hu-03--buscador-inteligente-con-autocompletado)
- [HU-04 — Exploración de propiedades por zona/barrio](#hu-04--exploración-de-propiedades-por-zonabarrio)
- [HU-05 — Centro de ayuda y guía de uso](#hu-05--centro-de-ayuda-y-guía-de-uso)
- [HU-08 — Panel de moderación de blogs (Admin)](#hu-08--panel-de-moderación-de-blogs-admin)
- [HU-09 — Sección de blogs recientes en el Home](#hu-09--sección-de-blogs-recientes-en-el-home)
- [HU-10 — Listado general de artículos del blog](#hu-10--listado-general-de-artículos-del-blog)
- [HU-11 — Gestión de blogs propios del usuario](#hu-11--gestión-de-blogs-propios-del-usuario)
- [HU-12 — Página de detalle de un blog](#hu-12--página-de-detalle-de-un-blog)
- [HU-13 — Sistema de comentarios en blogs](#hu-13--sistema-de-comentarios-en-blogs)

### Sprint 3 — En Desarrollo / Ready
- [HU-1 — Sección de Testimonios en Home](#hu-1--sección-de-testimonios-en-home-sprint-3)
- [HU-2 — Widget de tipo de cambio referencial](#hu-2--widget-de-tipo-de-cambio-referencial)
- [HU-3 — Sincronización en tiempo real del módulo de blogs](#hu-3--sincronización-en-tiempo-real-del-módulo-de-blogs)
- [HU-4 — Notificación de aprobación o rechazo de blog](#hu-4--notificación-de-aprobación-o-rechazo-de-blog)
- [HU-5 — Panel de interacción y recomendaciones en detalle de blog](#hu-5--panel-de-interacción-y-recomendaciones-en-detalle-de-blog)
- [HU-6 — Gestión de Testimonios en Panel Administrador](#hu-6--gestión-de-testimonios-en-panel-administrador)

---

---

# Sprint 1 — Completado

---

## HU-1 — Header de navegación con logo y menú de usuario

| Campo | Detalle |
|---|---|
| **Feature** | #2 |
| **Componente** | `/src/components/layout/Header.tsx` |
| **Estado** | En Producción |

### Objetivo

Componente global superior que incluye el logotipo de la marca, los enlaces principales de navegación (Inicio, Buscar, Blog) y el acceso rápido al perfil de usuario o inicio de sesión.

### Flujo de datos

```mermaid
graph TD
A["Layout Principal"] --> B["Header"]
B --> C{"Usuario autenticado"}
C -->|"Sí"| D["Avatar y menú"]
C -->|"No"| E["Botones Login/Registro"]
```

### Dependencias clave

- Contexto de Autenticación (`AuthContext` o `NextAuth` session)
- `lucide-react` para iconos del menú

### Contrato de integración

- **Input:** `transparent` (boolean) — indica si el header debe volverse opaco al hacer scroll.
- **Output:** El clic en logout limpia cookies/tokens y redirige al Home.

### Validación manual

1. Hacer scroll hacia abajo en la web.
2. Verificar que el Header permanezca fijo en la parte superior (sticky/fixed) sin tapar contenido.
3. Probar el menú hamburguesa en modo móvil.

### ⚠️ Puntos de atención

- El `z-index` del header debe ser mayor que el del resto de la página (`z-50`), pero cuidar que no quede encima de modales globales.

---

## HU-2 — Banner principal con buscador de propiedades

| Campo | Detalle |
|---|---|
| **Feature** | #329 |
| **Componente** | `/src/components/home/HeroBanner.tsx` |
| **Estado** | En Producción |

### Objetivo

Captar la atención del usuario en el primer impacto visual e invitar a la búsqueda inmediata de inmuebles mediante un formulario central.

### Flujo de datos

```mermaid
graph TD
A["HeroBanner"] --> B["SearchForm"]
B -->|"Submit Buscar"| C["Redirección a búsqueda"]
```

### Dependencias clave

- `next/router` o `next/navigation` para redirigir inyectando parámetros en la URL

### Contrato de integración

- **Inputs:** Término de búsqueda escrito por el usuario, tipo de contrato (Alquiler / Venta).
- **Output:** Envío del formulario que construye y empuja variables a la URL.

### Validación manual

1. Escribir "La Paz" en el input principal y presionar "Buscar".
2. **Resultado esperado:** Redirección a la vista de búsqueda con query string correctamente armada (`?city=La%20Paz`).

### ⚠️ Puntos de atención

- La imagen de fondo es el elemento más grande del viewport inicial (LCP). Debe estar optimizada en formato WebP con `priority={true}` en Next.js.

---

## HU-3 — Listado de ofertas por ciudad y categoría

| Campo | Detalle |
|---|---|
| **Feature** | #14 |
| **Componente** | `/src/components/properties/OffersList.tsx` |
| **Estado** | En Producción |

### Objetivo

Mostrar de forma atractiva las propiedades en oferta agrupadas por ciudades (ej. Santa Cruz, Cochabamba) para incitar a la exploración directa.

### Flujo de datos

```mermaid
graph TD
A["OffersList"] -->|"Filtra categoría"| B["API propiedades destacadas"]
B --> C["Array de propiedades"]
C --> D["Render PropertyCard"]
```

### Dependencias clave

- Axios / React Query para obtener la lista desde la API

### Contrato de integración

- **Input:** Ninguno (fetch directo en mount) o `cityId` si se tabula por ciudad.
- **Output:** Tarjetas visuales interactivas.

### Validación (Unit / Integration Tests)

- Verificar que si el backend retorna un arreglo vacío, se muestre el estado vacío con el mensaje "No hay ofertas en esta ciudad" en lugar de un error.

### ⚠️ Puntos de atención

- Implementar lazy loading o paginación. Si hay más de 20 ofertas, cargar solo las primeras 6 y mostrar un botón "Ver más" para no degradar el rendimiento.

---

## HU-4 — Pie de página institucional

| Campo | Detalle |
|---|---|
| **Feature** | #10 |
| **Componente** | `/src/components/layout/Footer.tsx` |
| **Estado** | En Producción |

### Objetivo

Proveer información institucional, links de políticas de privacidad, SEO (mapa del sitio) y enlaces a redes sociales al fondo del sitio.

### Arquitectura

Componente completamente estático de UI.

### Dependencias clave

- Íconos sociales (`react-icons`)

### Contrato de integración

- **Input:** Ninguno.
- **Output:** Enlaces salientes e internos.

### Validación manual

1. Revisar los enlaces de redes sociales.
2. **Resultado esperado:** Deben abrirse en nuevas pestañas (`target="_blank" rel="noopener noreferrer"`).

### ⚠️ Puntos de atención

- Mantener actualizados los links de WhatsApp y páginas legales.

---

## HU-6 — Creación y publicación de artículos de blog

| Campo | Detalle |
|---|---|
| **Feature** | #220 |
| **Componente** | `/src/app/blog/create/page.tsx` |
| **Estado** | En Producción |

### Objetivo

Permitir a los redactores escribir nuevos artículos con imágenes, formato enriquecido y publicarlos en el sistema de Blogs.

### Flujo de datos

```mermaid
graph TD
A["Formulario Blog"] --> B["Subir imagen"]
B --> C["Storage Cloud"]
A --> D["Enviar formulario"]
D --> E["API Crear Blog"]
```

### Dependencias clave

- `React Quill` o `TipTap` para el editor de texto enriquecido

### Contrato de integración

- **Inputs:** `title`, `content` (HTML String), `coverImage`, `tags`.
- **Output:** Creación de registro en la tabla Blogs.

### Validación manual

1. Escribir un blog, subir una imagen, añadir negritas y publicar.
2. **Resultado esperado:** El blog se guarda exitosamente y redirige al dashboard.

### ⚠️ Puntos de atención — SEGURIDAD CRÍTICA (XSS)

- El backend **DEBE** sanitizar el string HTML generado por el editor antes de guardarlo en la base de datos (ej. usar `DOMPurify`).

---

## HU-7 — Vista previa de blogs recientes del usuario

| Campo | Detalle |
|---|---|
| **Feature** | #221 |
| **Componente** | `/src/components/blog/MyRecentBlogs.tsx` |
| **Estado** | En Producción |

### Objetivo

Dar visibilidad rápida al usuario sobre sus propios artículos recientemente publicados directamente en su Dashboard.

### Flujo de datos

```mermaid
graph TD
A["Dashboard"] --> B["MyRecentBlogs"]
B -->|"Fetch blogs"| C["API Blogs Usuario"]
```

### Contrato de integración

- **Input:** ID o Token del usuario.
- **Output:** Lista de blogs propios.

### Validación manual

- Si el usuario no tiene blogs, mostrar UI amigable: "Aún no has publicado artículos".

### ⚠️ Puntos de atención

- El caché del listado debe invalidarse al crear un nuevo blog para que aparezca inmediatamente.

---

---

# Sprint 2 — Completado

---

## HU-01 — Filtros avanzados de búsqueda de propiedades

| Campo | Detalle |
|---|---|
| **Feature** | #215 |
| **Componente** | `/src/components/search/AdvancedFilters.tsx` |
| **Estado** | En Producción |

### Objetivo

Permitir a los usuarios refinar exhaustivamente su búsqueda usando criterios granulares: rango de precios, m², baños, habitaciones y facilidades (piscina, amoblado, etc.).

### Flujo de datos

```mermaid
graph TD
A["Panel Filtros"] -->|"onChange"| B["Construcción URL"]
B --> C["Actualizar búsqueda"]
C --> D["Re-fetch datos"]
```

### Dependencias clave

- Hook personalizado de búsqueda
- `radix-ui` para sliders y componentes UI

### Contrato de integración

- **Input:** Parámetros leídos de la URL actual.
- **Output:** Modifica la URL empujando nuevas variables.

### Validación (Unit / Integration Tests)

- Comprobar que el precio "Hasta" no pueda ser menor al precio "Desde".
- Comprobar que limpiar los filtros elimine todos los parámetros de la URL.

### ⚠️ Puntos de atención

- Implementar **debounce de 500ms** en los inputs numéricos (precio) para evitar saturar el backend con múltiples peticiones mientras el usuario escribe.

---

## HU-02 — Carrusel de propiedades destacadas

| Campo | Detalle |
|---|---|
| **Feature** | #216 |
| **Componente** | `/src/components/properties/FeaturedCarousel.tsx` |
| **Estado** | En Producción |

### Objetivo

Destacar propiedades Premium (pagadas o seleccionadas) a través de un carrusel dinámico en el Home.

### Flujo de datos

```mermaid
graph TD
A["Home"] --> B["FeaturedCarousel"]
B -->|"Fetch destacados"| C["API Featured"]
```

### Dependencias clave

- `swiper` o `embla-carousel-react`

### Contrato de integración

- **Input:** Límite de ítems (ej. `limit={10}`).
- **Output:** Navegación interna deslizable.

### Validación manual

- Verificar que al hacer swipe en dispositivos móviles no se bloquee el scroll vertical de la página.

### ⚠️ Puntos de atención

- Pausar el autoplay cuando el usuario posiciona el cursor sobre una tarjeta (hover).

---

## HU-03 — Buscador inteligente con autocompletado

| Campo | Detalle |
|---|---|
| **Feature** | #217 |
| **Componente** | `/src/components/search/SmartSearchAutocomplete.tsx` |
| **Estado** | En Producción |

### Objetivo

Mejorar la UX prediciendo las intenciones del usuario (ciudades, barrios, IDs de propiedades) mientras escribe en el buscador.

### Flujo de datos

```mermaid
graph LR
A["Input usuario"] -->|"Debounce"| B["API Autocomplete"]
B --> C["Dropdown sugerencias"]
```

### Contrato de integración

- **Input:** Valor del texto escrito.
- **Output:** Lista visual superpuesta de opciones clickeables.

### Validación manual

- Escribir "Coch". El sistema debe sugerir "Cochabamba (Ciudad)" y listar zonas relacionadas.

### ⚠️ Puntos de atención

- El índice del backend para el autocompletado debe responder en menos de 100ms. Considerar usar **Redis** o un sistema de Full-Text Search como **Elasticsearch**.

---

## HU-04 — Exploración de propiedades por zona/barrio

| Campo | Detalle |
|---|---|
| **Feature** | #218 |
| **Componente** | `/src/components/home/ZoneExplorer.tsx` |
| **Estado** | En Producción |

### Objetivo

Permitir a los usuarios que prefieren no tipear elegir zonas predefinidas populares a través de bloques visuales atractivos.

### Arquitectura

Componente mayormente estático que actúa como accesos directos (shortcuts) a la vista de búsqueda.

### Contrato de integración

- **Input:** Zonas top predefinidas.
- **Output:** Clic lleva a `/search?zoneId=X`.

### Validación manual

- Hacer clic en "Equipetrol" y verificar que el mapa/lista de resultados aplique el filtro geográfico correctamente.

---

## HU-05 — Centro de ayuda y guía de uso

| Campo | Detalle |
|---|---|
| **Feature** | #219 |
| **Componente** | `/src/app/help/page.tsx` |
| **Estado** | En Producción |

### Objetivo

Página dedicada a reducir el soporte al cliente aglomerando FAQs y tutoriales para usuarios y agentes inmobiliarios.

### Arquitectura

Página generada de forma estática (SSG) para máximo SEO y velocidad de carga.

### Dependencias clave

- Componentes tipo Acordeón (Collapsibles)

### Contrato de integración

- **Input:** Archivos estáticos o CMS headless.

### Validación manual

- Probar que abrir una pregunta cierre automáticamente las demás (si así lo indica el diseño).

---

## HU-08 — Panel de moderación de blogs (Admin)

| Campo | Detalle |
|---|---|
| **Feature** | #222 |
| **Componente** | `/src/app/admin/blogs/page.tsx` |
| **Estado** | En Producción |

### Objetivo

Vista protegida para que un Administrador pueda revisar los contenidos subidos por usuarios y marcarlos como `APPROVED` para que sean visibles al público.

### Flujo de datos

```mermaid
graph TD
A["Admin Dashboard"] --> B["Tabla pendientes"]
B --> C["Aprobar/Rechazar"]
C --> D["Actualizar backend"]
```

### Contrato de integración

- **Input:** Filtros por status `PENDING`.
- **Output:** Cambio de status en base de datos.

### Validación manual

1. Aprobar un blog desde el panel.
2. Entrar en modo incógnito al listado público de blogs y verificar que el blog recién aparezca.

### ⚠️ Puntos de atención

- Bloquear el acceso estricto a esta ruta: si un usuario no tiene `role=ADMIN`, debe ser redirigido al Home.

---

## HU-09 — Sección de blogs recientes en el Home

| Campo | Detalle |
|---|---|
| **Feature** | #223 |
| **Componente** | `/src/components/home/RecentBlogs.tsx` |
| **Estado** | En Producción |

### Objetivo

Mostrar los últimos 3-4 artículos del Blog en la página principal para captar tráfico orgánico de lectores (cross-selling de contenido).

### Flujo de datos

```mermaid
graph TD
A["Home"] --> B["RecentBlogs"]
B -->|"Fetch"| C["API Blogs recientes"]
```

### Contrato de integración

- **Input:** Ninguno.
- **Output:** Tarjetas enlazadas al `/blog/[id]`.

### Validación manual

- Verificar que en Mobile las tarjetas se adapten a una columna vertical sin romper el layout.

---

## HU-10 — Listado general de artículos del blog

| Campo | Detalle |
|---|---|
| **Feature** | #224 |
| **Componente** | `/src/app/blog/page.tsx` |
| **Estado** | En Producción |

### Objetivo

Página principal del blog donde se lista todo el contenido publicado, con búsqueda por texto, categorías y paginación.

### Flujo de datos

```mermaid
graph TD
A[Blog Index] --> B[Filtros y Búsqueda]
A --> C[Blog Grid Layout]
```

### Contrato de integración

- **Input:** Parámetros de paginación (ej. `page=2`).
- **Output:** Grilla completa de artículos.

### Validación manual

- Navegar a la página 2 y verificar que los ítems sean distintos a los de la página 1.

---

## HU-11 — Gestión de blogs propios del usuario

| Campo | Detalle |
|---|---|
| **Feature** | #225 |
| **Componente** | `/src/app/dashboard/my-blogs/page.tsx` |
| **Estado** | En Producción |

### Objetivo

Permitir a los creadores de contenido administrar (ver estados, editar, borrar) los artículos que han subido a la plataforma.

### Flujo de datos

```mermaid
graph TD
A["Vista Mis Blogs"] --> B["Tabla CRUD"]
B -->|"Eliminar"| C["API Delete"]
```

### Dependencias clave

- Componente de Tabla o DataGrid

### Contrato de integración

- **Input:** Token de usuario.
- **Output:** Elimina / edita filas en base de datos.

### Validación manual

- Al borrar un blog debe aparecer una modal de confirmación ("¿Estás seguro?") para evitar borrados accidentales.

---

## HU-12 — Página de detalle de un blog

| Campo | Detalle |
|---|---|
| **Feature** | #226 |
| **Componente** | `/src/app/blog/[id]/page.tsx` |
| **Estado** | En Producción |

### Objetivo

Vista de lectura dedicada al artículo del blog. Extremadamente importante para el posicionamiento SEO.

### Flujo de datos

```mermaid
graph TD
A["Navegador"] -->|"GET Blog"| B["Servidor Next.js"]
B -->|"SSR / ISR"| C["HTML SEO"]
C --> A
```

### Dependencias clave

- `generateMetadata` de Next.js para metadatos
- `Tailwind Typography` (`prose`) para dar estilo al HTML del contenido

### Contrato de integración

- **Input:** `params.id` de la URL.
- **Output:** Vista renderizada con HTML completo.

### Validación manual

1. Inspeccionar el código fuente de la página (Ctrl+U).
2. **Resultado esperado:** Las etiquetas `<title>` y `<meta name="description">` deben existir y contener los datos del blog.

### ⚠️ Puntos de atención

- Si el HTML almacenado en la BD contiene anchos fijos (iframes, imágenes grandes), puede romper el layout. Aplicar `max-width: 100%` global al contenedor del contenido.

---

## HU-13 — Sistema de comentarios en blogs

| Campo | Detalle |
|---|---|
| **Feature** | #227 |
| **Componente** | `/src/components/blog/CommentsSection.tsx` |
| **Estado** | En Producción |

### Objetivo

Sección interactiva para debatir o consultar información relacionada al artículo publicado.

### Flujo de datos

```mermaid
graph TD
A["Detalle Blog"] --> B["CommentsSection"]
B -->|"GET"| C["Cargar comentarios"]
B -->|"POST"| D["Nuevo comentario"]
```

### Contrato de integración

- **Input:** `blogId`.
- **Output:** Adición de nuevo comentario.

### Validación manual

- Intentar inyectar etiquetas `<script>` en un comentario. El backend debe escapar los caracteres para prevenir ataques XSS.

---

---

# Sprint 3 — En Desarrollo / Ready

---

## HU-1 — Sección de Testimonios en Home (Sprint 3)

| Campo | Detalle |
|---|---|
| **Feature** | #108 |
| **Componente** | `/src/components/home/TestimonialsSection.tsx` |
| **Estado** | En Desarrollo (Ready) |

### Objetivo

Generar confianza en el usuario exhibiendo experiencias reales de compradores/vendedores pasados directamente en la pantalla de inicio.

### Flujo de datos

```mermaid
graph TD
A["Vista Home"] --> B["TestimonialsSection"]
B -->|"Fetch"| C["API Testimonios"]
C -->|"Retorna activos"| B
```

### Dependencias clave

- Componente de Carrusel / Slider UI

### Contrato de integración

- **Input:** Ninguno (fetch interno).
- **Output:** Tarjetas visuales con los testimonios.

### Validación manual

- El componente debe estar visible justo arriba o abajo de la sección de ofertas.
- Verificar que soporte swipe en móviles.

### ⚠️ Puntos de atención

- Si la base de datos no tiene testimonios cargados, el componente **no debe mostrarse vacío**: debe ocultarse silenciosamente.

---

## HU-2 — Widget de tipo de cambio referencial

| Campo | Detalle |
|---|---|
| **Feature** | #109 |
| **Componente** | `/src/components/home/ExchangeRateWidget.tsx` |
| **Estado** | En Desarrollo (Ready) |

### Objetivo

Mostrar el tipo de cambio oficial (BOB a USD o viceversa) como widget permanente, útil en mercados inmobiliarios que transan en dólares.

### Flujo de datos

```mermaid
graph LR
A["Widget"] --> B{"Existe caché"}
B -->|"No"| C["Fetch API"]
C --> D["Guardar LocalStorage"]
```

### Contrato de integración

- **Input:** Ninguno.
- **Output:** Tipo de cambio aplicable a componentes de conversión en la plataforma.

### Validación manual

- Desconectar el internet y verificar si el widget sobrevive mostrando el último valor cacheado.

### ⚠️ Puntos de atención

- **Nunca** llamar directamente a la API financiera por cada usuario que cargue el Home. Depende estrictamente del caché para no generar costos o bloqueos por rate limit.

---

## HU-3 — Sincronización en tiempo real del módulo de blogs

| Campo | Detalle |
|---|---|
| **Feature** | #110 |
| **Componente** | `/src/hooks/useBlogSync.ts` |
| **Estado** | En Desarrollo (Ready) |

### Objetivo

Actualizar el listado de blogs en tiempo real sin que el usuario necesite recargar la página (F5), cuando alguien más publique un nuevo artículo.

### Flujo de datos

```mermaid
graph LR
A["Socket Backend"] -->|"blog_published"| B["Socket Frontend"]
B --> C["Invalidar caché"]
C --> D["Refetch UI"]
```

### Dependencias clave

- `socket.io-client` o Pusher

### Contrato de integración

- **Input:** Conexión Socket activa.
- **Output:** Eventos de actualización local que disparan re-renders.

### Validación manual

1. Abrir dos pestañas del navegador.
2. Crear un blog desde una pestaña.
3. **Resultado esperado:** El nuevo blog aparece automáticamente en la otra pestaña sin recargar.

### ⚠️ Puntos de atención

- Gestionar correctamente los reinicios de conexión si el usuario apaga la pantalla del celular o pierde señal (reconexión automática).

---

## HU-4 — Notificación de aprobación o rechazo de blog

| Campo | Detalle |
|---|---|
| **Feature** | #129 |
| **Componente** | `/src/services/notifications.service.ts` |
| **Estado** | En Desarrollo (Ready) |

### Objetivo

Cerrar el ciclo del usuario creador enviándole un email automático con el veredicto del moderador sobre su blog, con acceso o feedback según el resultado.

### Flujo de datos

```mermaid
graph TD
A["Admin Modera"] --> B["Cambio estado"]
B --> C["Servicio Notificación"]
C --> D["Enviar Email"]
```

### Dependencias clave

- `nodemailer` o servicio cloud (AWS SES, Resend)

### Contrato de integración

- **Inputs:** Datos del destinatario y datos del blog.
- **Output:** Email disparado al autor del blog.

### Validación (Unit / Integration Tests)

- Probar el template de rechazo: debe incluir obligatoriamente el **motivo de rechazo** introducido por el Admin.

---

## HU-5 — Panel de interacción y recomendaciones en detalle de blog

| Campo | Detalle |
|---|---|
| **Feature** | #356 |
| **Componente** | `/src/components/blog/BlogInteractionPanel.tsx` |
| **Estado** | En Desarrollo (Ready) |

### Objetivo

Aumentar el engagement (tiempo en sitio) ofreciendo al lector opciones para reaccionar al blog y sugerirle lecturas similares.

### Flujo de datos

```mermaid
graph TD
A["Final Blog"] --> B["InteractionPanel"]
B --> C["Like / Share"]
A --> D["Fetch recomendaciones"]
```

### Contrato de integración

- **Inputs:** `blogId`, tags del blog.
- **Output:** Actualiza contador de interacciones en backend.

### Validación manual

- Probar el botón de compartir: debe abrir los modales o la API nativa del dispositivo móvil (Web Share API).

---

## HU-6 — Gestión de Testimonios en Panel Administrador

| Campo | Detalle |
|---|---|
| **Feature** | #354 |
| **Componente** | `/src/app/admin/testimonials/page.tsx` |
| **Estado** | En Desarrollo (Ready) |

### Objetivo

Permitir a los administradores cargar, aprobar y dar de baja testimonios que nutren el carrusel público del inicio, asegurando la calidad de la información.

### Flujo de datos

```mermaid
graph TD
A["Admin Dashboard"] --> B["Formulario Testimonios"]
B -->|"CRUD"| C["API Admin"]
```

### Dependencias clave

- `react-hook-form` para gestión de formularios

### Contrato de integración

- **Inputs:** Texto del testimonio, imagen de avatar, calificación (estrellas).
- **Output:** Inserciones / actualizaciones en la base de datos.

### Validación manual

- Dar de baja (Disable) un testimonio desde el panel y comprobar al instante que desaparece del Home.

### ⚠️ Puntos de atención

- Control estricto de roles: el backend **no debe procesar peticiones** que no vengan de un Administrador autenticado.
