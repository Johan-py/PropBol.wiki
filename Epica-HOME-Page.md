# Épica: HOME Page — Documentación Técnica

> Plataforma Inmobiliaria PropBol | Equipo: ByteMafia

---

## Índice

| N° | Sección |
|---|---|
| 1 | [Rutas de la Épica](#1-rutas-de-la-épica) |
| 2 | [Componentes Clave](#2-componentes-clave) |
| 3 | [Flujos de Interacción](#3-flujos-de-interacción) |
| 4 | [Estados y UX](#4-estados-y-ux) |
| 5 | [Endpoints del Backend](#5-endpoints-del-backend) |
| 6 | [Módulos Backend Relevantes](#6-módulos-backend-relevantes) |
| 7 | [Lógica de Negocio](#7-lógica-de-negocio) |

---

# 1. Rutas de la Épica

Las rutas que componen el ecosistema principal del HOME y del contenido relacionado son las siguientes:

| Ruta | Componente Página | Descripción |
|---|---|---|
| `/` | `page.tsx` | HOME principal de la plataforma PropBol. |
| `/blog/[id]` | `blog/[id]/page.tsx` | Vista individual de lectura de un artículo del blog. |
| `/blogs` | `blogs/page.tsx` | Listado general de artículos publicados. |
| `/ayuda` | `ayuda/page.tsx` | Centro de ayuda, preguntas frecuentes y tutoriales. |

---

# 2. Componentes Clave

La HOME Page está compuesta por módulos desacoplados y reutilizables organizados por dominio funcional dentro de `src/components/`.

| Componente | Responsabilidad |
|---|---|
| `layout/Header.tsx` | Navegación principal global, autenticación visual y acceso rápido al perfil. |
| `home/HeroBanner.tsx` | Banner principal con formulario de búsqueda inmobiliaria. |
| `properties/OffersList.tsx` | Renderizado de propiedades destacadas agrupadas por ciudad. |
| `layout/Footer.tsx` | Footer institucional con enlaces legales y redes sociales. |
| `home/RecentBlogs.tsx` | Sección de artículos recientes del blog en HOME. |
| `properties/FeaturedCarousel.tsx` | Carrusel dinámico de propiedades Premium. |
| `search/SmartSearchAutocomplete.tsx` | Buscador inteligente con autocompletado. |
| `home/ZoneExplorer.tsx` | Exploración rápida por zonas o barrios populares. |
| `blog/MyRecentBlogs.tsx` | Dashboard de blogs recientes del usuario autenticado. |

---

# 3. Flujos de Interacción

## Header Global

```mermaid
graph TD
    A["Layout Principal"] --> B{"Usuario autenticado"}
    B -->|"Sí"| C["Renderizar avatar y menú"]
    B -->|"No"| D["Renderizar botones Login y Registro"]
    A --> E["Detectar scroll"]
    E --> F["Cambiar opacidad del header"]
    C --> G["Logout"]
    G --> H["Eliminar sesión y tokens"]
    H --> I["Redirección al HOME"]
```

### Comportamiento

- El Header permanece fijo mediante `sticky/fixed`.
- La opacidad cambia dinámicamente según el scroll.
- El logout elimina tokens/cookies y destruye la sesión activa.

---

## Banner Principal y Buscador Inteligente

```mermaid
graph TD
    A["Usuario escribe búsqueda"] -->|"Debounce"| B["Endpoint autocomplete"]
    B --> C["Mostrar sugerencias"]
    C --> D["Seleccionar resultado o buscar"]
    D --> E["Construir query params"]
    E --> F["Redirección a búsqueda"]
```

### Comportamiento

- El input aplica `debounce` antes de disparar requests.
- El backend debe responder en menos de `100ms`.
- Las variables se serializan en la URL.

### Ejemplo

```txt
/search?city=LaPaz&type=venta
```

---

## Exposición de Catálogo y Ofertas

```mermaid
graph TD
    A["FeaturedCarousel"] -->|"GET Featured"| B["API Propiedades Destacadas"]
    B --> C["Renderizar carrusel"]

    D["OffersList"] -->|"GET propiedades"| E["API Ofertas"]
    E --> F["Renderizar PropertyCard"]

    G["ZoneExplorer"] -->|"Click zona"| H["Redirección filtrada"]
```

### Comportamiento

#### Carrusel Premium
- Consume propiedades destacadas (`featured=true`).
- Renderizado táctil y deslizable.
- Compatible con swipe móvil.

#### Ofertas por Ciudad
- Obtiene datos al montar el componente.
- Puede segmentarse por `cityId`.

#### Explorador de Zonas
- Accesos rápidos visuales.
- Redirección inmediata con filtros aplicados.

---

## Tráfico de Blogs y Contenido

```mermaid
graph TD
    A["HOME"] -->|"GET blogs recientes"| B["API Blogs"]
    B --> C["Tarjetas Blog"]

    D["Dashboard Usuario"] -->|"GET blogs propios"| E["API Blogs Usuario"]
    E --> F["Renderizar blogs personales"]
```

### Comportamiento

#### RecentBlogs
- Obtiene artículos recientes.
- Renderiza tarjetas enlazadas dinámicamente.

#### MyRecentBlogs
- Requiere token del usuario.
- Muestra últimos artículos publicados por el propietario.

---

# 4. Estados y UX

| Escenario | Comportamiento |
|---|---|
| **Carga Inicial (LCP)** | El Hero Banner utiliza imágenes WebP optimizadas con `priority={true}` para mejorar el Largest Contentful Paint. |
| **Lazy Loading** | El listado renderiza inicialmente pocas tarjetas y expande bajo demanda mediante "Ver más". |
| **Estados Vacíos** | Si el backend retorna `[]`, se muestran mensajes amigables e ilustraciones en lugar de layouts vacíos. |
| **Debounce Inputs** | Inputs de búsqueda esperan `500ms` antes de disparar peticiones. |
| **Mobile Swipe** | El carrusel no debe bloquear el scroll vertical en dispositivos táctiles. |
| **Hover Desktop** | El autoplay del carrusel se pausa al detectar hover. |
| **Responsive Layout** | Las grillas migran automáticamente a una columna vertical en móviles. |
| **Jerarquía Visual** | Header configurado con `z-50` sin superponerse a modales globales. |
| **Protección Admin** | Las rutas administrativas requieren `role=ADMIN`. |
| **Confirmación CRUD** | Eliminaciones muestran modal de confirmación obligatoria. |
| **SEO Blog Detail** | Las páginas usan SSR/ISR y `generateMetadata`. |
| **Contenido HTML Seguro** | Imágenes e iframes inyectados usan `max-width: 100%`. |

---

# 5. Endpoints del Backend

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| `GET` | `/api/v1/properties/featured` | Propiedades destacadas del HOME | No |
| `GET` | `/api/v1/publications/recent` | Publicaciones recientes | No |
| `GET` | `/api/v1/cities` | Ciudades destacadas | No |
| `GET` | `/api/v1/banners/home` | Banners dinámicos administrables | No |
| `GET` | `/api/v1/testimonios` | Testimonios públicos activos | No |
| `GET` | `/api/v1/blogs` | Blogs publicados y aprobados | No |
| `GET` | `/api/v1/exchange-rate` | Tipo de cambio BOB/USD | No |

---

# 6. Módulos Backend Relevantes

| Módulo | Responsabilidad |
|---|---|
| `modules/banners/` | Gestión de banners HOME. |
| `modules/city/` | Gestión de ciudades destacadas. |
| `modules/blogs/` | CRUD, moderación y renderizado de blogs. |
| `modules/testimonios/` | Gestión y moderación de testimonios. |
| `modules/filtershomepage/` | Filtros del HOME y segmentación de propiedades. |
| `api/exchange-rate/route.ts` | Proxy del tipo de cambio. |

---

# 7. Lógica de Negocio

## Caché con Redis

Todos los recursos de alto tráfico se cachean mediante:

```txt
lib/cache.service.ts
```

### TTL configurado

```txt
5 minutos
```

### Recursos cacheados

- Propiedades destacadas
- Publicaciones recientes
- Ciudades destacadas
- Banners HOME
- Testimonios activos
- Tipo de cambio

> El widget financiero nunca debe consultar directamente la API externa por cada usuario. Redis es el único punto autorizado de acceso para evitar rate limits y costos innecesarios.

---

## Administración Dinámica de Contenido

Los siguientes recursos son administrables desde el panel administrativo:

- Banners HOME
- Propiedades destacadas
- Testimonios
- Blogs destacados

Los cambios se reflejan automáticamente tras la expiración del TTL del caché.

---

## Flujo de Moderación de Blogs

```mermaid
graph LR
    A["Usuario publica blog"] --> B["Estado PENDING"]
    B --> C["Administrador revisa"]
    C -->|"Aprueba"| D["Estado APPROVED"]
    C -->|"Rechaza"| E["Estado REJECTED"]
    D --> F["Visible públicamente"]
    E --> G["Enviar email con motivo"]
```

### Reglas de negocio

- Ningún blog puede ser visible sin aprobación.
- Los rechazos deben incluir motivo obligatorio.
- Los cambios de estado disparan notificaciones automáticas.
- El listado público únicamente consume blogs `APPROVED`.

---

## Consideraciones Técnicas Críticas

### Seguridad

- Sanitización HTML obligatoria para contenido enriquecido.
- Escape de caracteres en comentarios.
- Middleware restrictivo en rutas administrativas.

### Performance

- Redis obligatorio para endpoints de alto tráfico.
- Debounce obligatorio en búsquedas.
- Lazy loading para catálogos extensos.

### SEO

- SSR/ISR en páginas públicas indexables.
- Metadatos dinámicos mediante `generateMetadata`.
- URLs semánticas y renderizado server-side.

---