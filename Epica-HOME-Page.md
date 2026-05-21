<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Épica: HOME Page</h1>
<blockquote>
<p>Plataforma Inmobiliaria PropBol | Equipo: ByteMafia</p>
</blockquote>
<hr>
<h2>Índice</h2>

N° | Sprint | Feature
-- | -- | --
1 | Sprint 1 | Header de navegación
2 | Sprint 1 | Banner principal con buscador
3 | Sprint 1 | Listado de ofertas por ciudad y categoría
4 | Sprint 1 | Pie de página institucional
5 | Sprint 1 | Creación y publicación de artículos de blog
6 | Sprint 1 | Vista previa de blogs recientes del usuario
7 | Sprint 2 | Filtros avanzados de búsqueda de propiedades
8 | Sprint 2 | Carrusel de propiedades destacadas
9 | Sprint 2 | Buscador inteligente con autocompletado
10 | Sprint 2 | Exploración de propiedades por zona/barrio
11 | Sprint 2 | Centro de ayuda y guía de uso
12 | Sprint 2 | Panel de moderación de blogs (Admin)
13 | Sprint 2 | Sección de blogs recientes en el Home
14 | Sprint 2 | Listado general de artículos del blog
15 | Sprint 2 | Gestión de blogs propios del usuario
16 | Sprint 2 | Página de detalle de un blog
17 | Sprint 2 | Sistema de comentarios en blogs
18 | Sprint 3 | Sección de Testimonios en Home
19 | Sprint 3 | Widget de tipo de cambio referencial
20 | Sprint 3 | Sincronización en tiempo real del módulo de blogs
21 | Sprint 3 | Notificación de aprobación o rechazo de blog
22 | Sprint 3 | Panel de interacción y recomendaciones en detalle de blog
23 | Sprint 3 | Gestión de Testimonios en Panel Administrador


<h2>Módulos Backend Relevantes</h2>
<ul>
<li><code>modules/banners/</code> — Banners del HOME.</li>
<li><code>modules/city/</code> — Ciudades destacadas.</li>
<li><code>modules/blogs/</code> — Artículos del blog.</li>
<li><code>modules/testimonios/</code> — Testimonios.</li>
<li><code>modules/filtershomepage/</code> — Filtros del HOME.</li>
<li><code>api/exchange-rate/route.ts</code> (frontend) — Tasa de cambio.</li>
</ul>
<blockquote>
<p>Todos los datos de esta épica se cachean en Redis (<code>lib/cache.service.ts</code>) con TTL de 5 minutos. Banners y destacados son administrables desde el panel admin.</p>
</blockquote>
<hr>
<hr>
<h1>Sprint 1 — Completado</h1>
<hr>
<h2>Feature #2 — Header de navegación</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/layout/Header.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Proveer un componente superior global que incluya el logotipo de la marca, los enlaces principales de navegación (Inicio, Buscar, Blog) y el acceso rápido al perfil de usuario o inicio de sesión. Es el punto principal de navegación de toda la plataforma.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Layout Principal] --&gt; B[Header]
    B --&gt; C{Usuario autenticado}
    C --&gt;|Si| D[Avatar y menu de usuario]
    C --&gt;|No| E[Botones Login y Registro]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Contexto de Autenticación (<code>AuthContext</code> o <code>NextAuth</code> session)</li>
<li><code>lucide-react</code> para iconos del menú</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> <code>transparent</code> (boolean) — indica si el header debe volverse opaco al hacer scroll.</li>
<li><strong>📤 Output:</strong> El clic en logout limpia cookies/tokens y redirige al Home.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Hacer scroll hacia abajo en la web.</li>
<li>Verificar que el Header permanezca fijo en la parte superior (sticky/fixed) sin tapar contenido.</li>
<li>Probar el menú hamburguesa en modo móvil.</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>El <code>z-index</code> del header debe ser mayor que el del resto de la página (<code>z-50</code>), pero cuidar que no quede encima de modales globales.</li>
</ul>
<hr>
<h2>Feature #329 — Banner principal con buscador</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/home/HeroBanner.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Captar la atención del usuario en el primer impacto visual e invitar a la búsqueda inmediata de inmuebles mediante un formulario central. Es el elemento de mayor peso visual del Home (LCP).</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[HeroBanner] --&gt; B[SearchForm]
    B --&gt;|Submit Buscar| C[Redireccion a busqueda con params]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>next/router</code> o <code>next/navigation</code> para redirigir inyectando parámetros en la URL</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Inputs:</strong> Término de búsqueda escrito por el usuario, tipo de contrato (Alquiler / Venta).</li>
<li><strong>📤 Output:</strong> Envío del formulario que construye y empuja variables a la URL (<code>?city=La%20Paz</code>).</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Escribir "La Paz" en el input principal y presionar "Buscar".</li>
<li><strong>Resultado esperado:</strong> Redirección a la vista de búsqueda con query string correctamente armada (<code>?city=La%20Paz</code>).</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>La imagen de fondo es el elemento más grande del viewport inicial (LCP). Debe estar optimizada en formato WebP con <code>priority={true}</code> en Next.js.</li>
</ul>
<hr>
<h2>Feature #14 — Listado de ofertas por ciudad y categoría</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/properties/OffersList.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/properties/featured</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Mostrar de forma atractiva las propiedades en oferta agrupadas por ciudades (ej. Santa Cruz, Cochabamba) para incitar a la exploración directa del catálogo.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[OffersList] --&gt;|Filtra por categoria| B[API properties featured]
    B --&gt; C[Array de propiedades]
    C --&gt; D[Render PropertyCard]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Axios / React Query para obtener la lista desde la API</li>
<li>Backend: <code>GET /api/v1/properties/featured</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Ninguno (fetch directo en mount) o <code>cityId</code> si se tabula por ciudad.</li>
<li><strong>📤 Output:</strong> Tarjetas visuales interactivas (<code>PropertyCard</code>).</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟢 <strong>Unit / Integration Tests:</strong></p>
<ul>
<li>Verificar que si el backend retorna un arreglo vacío, se muestre el estado vacío con el mensaje "No hay ofertas en esta ciudad" en lugar de un error.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Implementar lazy loading o paginación. Si hay más de 20 ofertas, cargar solo las primeras 6 y mostrar un botón "Ver más" para no degradar el rendimiento.</li>
</ul>
<hr>
<h2>Feature #10 — Pie de página institucional</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/layout/Footer.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Proveer información de confianza, links institucionales, políticas de privacidad, SEO (mapa de sitio) y enlaces a redes sociales al fondo del sitio.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<p>Componente completamente estático de UI. No realiza llamadas a la API.</p>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Íconos sociales (<code>react-icons</code>)</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Ninguno.</li>
<li><strong>📤 Output:</strong> Enlaces salientes e internos.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Revisar los enlaces de redes sociales.</li>
<li><strong>Resultado esperado:</strong> Deben abrirse en nuevas pestañas (<code>target="_blank" rel="noopener noreferrer"</code>).</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Mantener actualizados los links de WhatsApp y páginas legales.</li>
</ul>
<hr>
<h2>Feature #220 — Creación y publicación de artículos de blog</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/blog/create/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>POST /api/v1/blogs</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Permitir a los redactores escribir nuevos artículos con imágenes, formato enriquecido y publicarlos en el sistema de Blogs. El contenido pasa por un flujo de moderación antes de ser visible al público.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Formulario Blog] --&gt; B[Subir imagen portada]
    B --&gt; C[Storage Cloud]
    A --&gt; D[Enviar formulario]
    D --&gt; E[POST a API blogs]
    E --&gt; F[Status PENDING en BD]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>React Quill</code> o <code>TipTap</code> para el editor de texto enriquecido</li>
<li>Backend: <code>modules/blogs/</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Inputs:</strong> <code>title</code>, <code>content</code> (HTML String), <code>coverImage</code>, <code>tags</code>.</li>
<li><strong>📤 Output:</strong> Creación de registro en la tabla Blogs con status <code>PENDING</code>.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Escribir un blog, subir una imagen, añadir negritas y publicar.</li>
<li><strong>Resultado esperado:</strong> El blog se guarda exitosamente y redirige al dashboard.</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li><strong>SEGURIDAD CRÍTICA (XSS):</strong> El backend <strong>DEBE</strong> sanitizar el string HTML generado por el editor antes de guardarlo en la base de datos (ej. usar <code>DOMPurify</code>).</li>
</ul>
<hr>
<h2>Feature #221 — Vista previa de blogs recientes del usuario</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/blog/MyRecentBlogs.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/blogs/me?limit=5</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Dar visibilidad rápida al usuario sobre sus propios artículos recientemente publicados directamente en su Dashboard.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Dashboard] --&gt; B[MyRecentBlogs]
    B --&gt;|Fetch autenticado| C[API blogs del usuario]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Backend: <code>GET /api/v1/blogs/me?limit=5</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> ID o Token del usuario (header de autorización).</li>
<li><strong>📤 Output:</strong> Lista de blogs propios del usuario autenticado.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Si el usuario no tiene blogs, mostrar UI amigable: "Aún no has publicado artículos".</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>El caché del listado debe invalidarse al crear un nuevo blog para que aparezca inmediatamente.</li>
</ul>
<hr>
<hr>
<h1>Sprint 2 — Completado</h1>
<hr>
<h2>Feature #215 — Filtros avanzados de búsqueda de propiedades</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/search/AdvancedFilters.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Módulo backend:</strong> <code>modules/filtershomepage/</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Permitir a los usuarios refinar exhaustivamente su búsqueda usando criterios granulares: rango de precios, m², baños, habitaciones y facilidades (piscina, amoblado, etc.). Reduce el universo de resultados para mejorar la conversión.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Panel de Filtros] --&gt;|onChange| B[Construccion de Query URL]
    B --&gt; C[Push ruta search con parametros]
    C --&gt; D[Hook re-fetch de datos]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Hook personalizado de búsqueda</li>
<li><code>radix-ui</code> para sliders y componentes UI</li>
<li>Backend: <code>modules/filtershomepage/</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Parámetros leídos de la URL actual (<code>minPrice</code>, <code>maxPrice</code>, <code>beds</code>, <code>baths</code>, etc.).</li>
<li><strong>📤 Output:</strong> Modifica la URL empujando nuevas variables de filtro.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟢 <strong>Unit / Integration Tests:</strong></p>
<ul>
<li>Comprobar que el precio "Hasta" no pueda ser menor al precio "Desde".</li>
<li>Comprobar que limpiar los filtros elimine todos los parámetros de la URL.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Implementar <strong>debounce de 500ms</strong> en los inputs numéricos (precio) para evitar saturar el backend con múltiples peticiones mientras el usuario escribe.</li>
</ul>
<hr>
<h2>Feature #216 — Carrusel de propiedades destacadas</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/properties/FeaturedCarousel.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/properties/featured</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Destacar propiedades Premium (pagadas o seleccionadas) a través de un carrusel dinámico en el Home, incentivando la exploración de contenido premium.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Home] --&gt; B[FeaturedCarousel]
    B --&gt;|Fetch destacados| C[API properties featured]
    C --&gt; D[Render tarjetas deslizables]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>swiper</code> o <code>embla-carousel-react</code></li>
<li>Backend: <code>GET /api/v1/properties/featured</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Límite de ítems (ej. <code>limit={10}</code>).</li>
<li><strong>📤 Output:</strong> Interfaz deslizable con tarjetas de propiedades premium.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Verificar que al hacer swipe en dispositivos móviles no se bloquee el scroll vertical de la página.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Pausar el autoplay cuando el usuario posiciona el cursor sobre una tarjeta (hover).</li>
</ul>
<hr>
<h2>Feature #217 — Buscador inteligente con autocompletado</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/search/SmartSearchAutocomplete.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Mejorar la UX prediciendo las intenciones del usuario (ciudades, barrios, IDs de propiedades) mientras escribe, reduciendo el tiempo hasta encontrar el inmueble buscado.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph LR
    A[Input usuario] --&gt;|Debounce 500ms| B[API Autocomplete]
    B --&gt; C[Dropdown de sugerencias]
    C --&gt;|Seleccion| D[Redirect search con params]
</code></pre>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Valor del texto escrito por el usuario.</li>
<li><strong>📤 Output:</strong> Lista visual superpuesta de opciones clickeables.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Escribir "Coch". El sistema debe sugerir "Cochabamba (Ciudad)" y listar zonas relacionadas.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>El índice del backend para el autocompletado debe responder en menos de 100ms. Considerar usar <strong>Redis</strong> o un sistema de Full-Text Search como <strong>Elasticsearch</strong>.</li>
</ul>
<hr>
<h2>Feature #218 — Exploración de propiedades por zona/barrio</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/home/ZoneExplorer.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/cities</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Permitir a los usuarios que prefieren no tipear elegir zonas predefinidas populares a través de bloques visuales atractivos, como accesos rápidos al buscador.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<p>Componente mayormente estático que actúa como shortcuts a la vista de búsqueda. Al hacer clic en un bloque de zona, redirige directamente a <code>/search?zoneId=X</code>.</p>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Backend: <code>GET /api/v1/cities</code> para zonas y ciudades destacadas</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Zonas top predefinidas o cargadas desde <code>GET /api/v1/cities</code>.</li>
<li><strong>📤 Output:</strong> Clic lleva a <code>/search?zoneId=X</code>.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Hacer clic en "Equipetrol" y verificar que el mapa/lista de resultados aplique el filtro geográfico correctamente.</li>
</ul>
<hr>
<h2>Feature #219 — Centro de ayuda y guía de uso</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/help/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Página dedicada a reducir el soporte al cliente aglomerando FAQs y tutoriales para usuarios y agentes inmobiliarios.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<p>Página generada de forma estática (SSG) para máximo SEO y velocidad de carga. Sin dependencias de API en tiempo de ejecución.</p>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Componentes tipo Acordeón (Collapsibles)</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Archivos estáticos o CMS headless.</li>
<li><strong>📤 Output:</strong> Página renderizada con FAQs y tutoriales.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Probar que abrir una pregunta cierre automáticamente las demás (si así lo indica el diseño).</li>
</ul>
<hr>
<h2>Feature #222 — Panel de moderación de blogs (Admin)</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/admin/blogs/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Módulo backend:</strong> <code>modules/blogs/</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Vista protegida para que un Administrador pueda revisar los contenidos subidos por usuarios y marcarlos como <code>APPROVED</code> para que sean visibles al público.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Admin Dashboard] --&gt; B[Tabla blogs PENDING]
    B --&gt; C[Boton Aprobar o Rechazar]
    C --&gt; D[PATCH status en API]
    D --&gt; E[Notificacion al autor]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Backend: <code>modules/blogs/</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Filtros por status <code>PENDING</code>.</li>
<li><strong>📤 Output:</strong> Cambio de status en base de datos + disparo de notificación al autor.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Aprobar un blog desde el panel.</li>
<li>Entrar en modo incógnito al listado público de blogs y verificar que el blog recién aparezca.</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Bloquear el acceso estricto a esta ruta: si un usuario no tiene <code>role=ADMIN</code>, debe ser redirigido al Home automáticamente.</li>
</ul>
<hr>
<h2>Feature #223 — Sección de blogs recientes en el Home</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/home/RecentBlogs.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/blogs?sort=recent&amp;limit=3</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Cross-selling de contenido: mostrar los últimos 3-4 artículos del Blog en la página principal para captar tráfico orgánico de lectores.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Home] --&gt; B[RecentBlogs]
    B --&gt;|Fetch blogs recientes| C[API blogs sort recent]
    C --&gt; D[Tarjetas enlazadas al detalle]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Backend: <code>GET /api/v1/blogs?sort=recent&amp;limit=3</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Ninguno.</li>
<li><strong>📤 Output:</strong> Tarjetas enlazadas al <code>/blog/[id]</code>.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Verificar que en Mobile las tarjetas se adapten a una columna vertical sin romper el layout.</li>
</ul>
<hr>
<h2>Feature #224 — Listado general de artículos del blog</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/blog/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/blogs</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Página principal del blog donde se lista todo el contenido publicado, con búsqueda por texto, categorías y paginación.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Blog Index] --&gt; B[Filtros y Busqueda]
    A --&gt; C[Grid de articulos]
    B --&gt;|Params paginacion| D[API blogs paginados]
    D --&gt; C
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Backend: <code>GET /api/v1/blogs</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Parámetros de paginación (ej. <code>page=2</code>).</li>
<li><strong>📤 Output:</strong> Grilla completa de artículos paginados.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Navegar a la página 2 y verificar que los ítems sean distintos a los de la página 1.</li>
</ul>
<hr>
<h2>Feature #225 — Gestión de blogs propios del usuario</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/dashboard/my-blogs/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Módulo backend:</strong> <code>modules/blogs/</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Permitir a los creadores de contenido administrar (ver estados, editar, borrar) los artículos que han subido a la plataforma.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Vista Mis Blogs] --&gt; B[Tabla CRUD]
    B --&gt;|Eliminar| C[DELETE API blog por ID]
    B --&gt;|Editar| D[PUT API blog por ID]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Componente de Tabla o DataGrid</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Token de usuario (header de autorización).</li>
<li><strong>📤 Output:</strong> Elimina / edita registros en base de datos.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Al borrar un blog debe aparecer una modal de confirmación ("¿Estás seguro?") para evitar borrados accidentales.</li>
</ul>
<hr>
<h2>Feature #226 — Página de detalle de un blog</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/blog/[id]/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Módulo backend:</strong> <code>modules/blogs/</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Vista de lectura dedicada al artículo del blog. Extremadamente importante para el posicionamiento SEO de la plataforma.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Navegador] --&gt;|GET blog por ID| B[Servidor Nextjs]
    B --&gt;|SSR o ISR| C[HTML con MetaTags SEO]
    C --&gt; A
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>generateMetadata</code> de Next.js para metadatos dinámicos</li>
<li><code>Tailwind Typography</code> (<code>prose</code>) para dar estilo al HTML del contenido</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> <code>params.id</code> de la URL.</li>
<li><strong>📤 Output:</strong> Vista renderizada con HTML completo y metadatos SEO.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Inspeccionar el código fuente de la página (Ctrl+U).</li>
<li><strong>Resultado esperado:</strong> Las etiquetas <code>&lt;title&gt;</code> y <code>&lt;meta name="description"&gt;</code> deben existir y contener los datos del blog.</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Si el HTML almacenado en la BD contiene anchos fijos (iframes, imágenes grandes), puede romper el layout. Aplicar <code>max-width: 100%</code> global al contenedor del contenido.</li>
</ul>
<hr>
<h2>Feature #227 — Sistema de comentarios en blogs</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/blog/CommentsSection.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Sección interactiva al pie del artículo para debatir o consultar información relacionada al contenido publicado.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Detalle Blog] --&gt; B[CommentsSection]
    B --&gt;|GET| C[Cargar comentarios existentes]
    B --&gt;|POST| D[Enviar nuevo comentario]
</code></pre>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> <code>blogId</code>.</li>
<li><strong>📤 Output:</strong> Adición de nuevo comentario en la sección.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Intentar inyectar etiquetas <code>&lt;script&gt;</code> en un comentario. El backend debe escapar los caracteres para prevenir ataques XSS.</li>
</ul>
<hr>
<hr>
<h1>Sprint 3 — Completado</h1>
<hr>
<h2>Feature #108 — Sección de Testimonios en Home</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/home/TestimonialsSection.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/testimonios</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Generar confianza en el usuario exhibiendo experiencias reales de compradores/vendedores pasados directamente en la pantalla de inicio.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Vista Home] --&gt; B[TestimonialsSection]
    B --&gt;|Fetch testimonios activos| C[API testimonios]
    C --&gt;|Retorna activos| B
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li>Componente de Carrusel / Slider UI</li>
<li>Backend: <code>modules/testimonios/</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Ninguno (fetch interno al montar).</li>
<li><strong>📤 Output:</strong> Tarjetas visuales con los testimonios activos.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>El componente debe estar visible justo arriba o abajo de la sección de ofertas.</li>
<li>Verificar que soporte swipe en móviles.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Si la base de datos no tiene testimonios cargados, el componente <strong>no debe mostrarse vacío</strong>: debe ocultarse silenciosamente.</li>
</ul>
<hr>
<h2>Feature #109 — Widget de tipo de cambio referencial</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/home/ExchangeRateWidget.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Endpoint:</strong> <code>GET /api/v1/exchange-rate</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Mostrar el tipo de cambio oficial (BOB a USD o viceversa) como widget permanente, muy útil en mercados inmobiliarios que transan en dólares.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph LR
    A[Widget] --&gt; B{Existe cache local}
    B --&gt;|Si| E[Mostrar valor cacheado]
    B --&gt;|No| C[GET API exchange-rate]
    C --&gt; D[Guardar en LocalStorage]
    D --&gt; E
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>api/exchange-rate/route.ts</code> en frontend (API Route de Next.js)</li>
<li>Redis cache en backend (<code>lib/cache.service.ts</code>) con TTL corto</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Ninguno.</li>
<li><strong>📤 Output:</strong> Tipo de cambio BOB/USD disponible para otros componentes de conversión.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Desconectar el internet y verificar si el widget sobrevive mostrando el último valor cacheado.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li><strong>Nunca</strong> llamar directamente a la API financiera por cada usuario que cargue el Home. Depende estrictamente del caché para no generar costos o bloqueos por rate limit.</li>
</ul>
<hr>
<h2>Feature #110 — Sincronización en tiempo real del módulo de blogs</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/hooks/useBlogSync.ts</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Proveer una experiencia instantánea donde el listado de blogs se actualice sin que el usuario presione F5, cuando alguien más publique un nuevo artículo.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph LR
    A[Socket Backend] --&gt;|blog_published event| B[Socket Frontend]
    B --&gt; C[Invalidar cache React Query]
    C --&gt; D[Refetch automatico UI]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>socket.io-client</code> o Pusher</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Input:</strong> Conexión Socket activa.</li>
<li><strong>📤 Output:</strong> Eventos de actualización local que disparan re-renders automáticos.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ol>
<li>Abrir dos pestañas del navegador.</li>
<li>Crear un blog desde una pestaña.</li>
<li><strong>Resultado esperado:</strong> El nuevo blog aparece automáticamente en la otra pestaña sin recargar.</li>
</ol>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Gestionar correctamente los reinicios de conexión si el usuario apaga la pantalla del celular o pierde señal (reconexión automática).</li>
</ul>
<hr>
<h2>Feature #129 — Notificación de aprobación o rechazo de blog</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/services/notifications.service.ts</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Cerrar el ciclo del usuario creador enviándole un email automático con el veredicto del moderador sobre su blog, dándole feedback o confirmación de publicación.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Admin modera blog] --&gt; B[Cambio de estado en BD]
    B --&gt; C[Servicio de notificacion]
    C --&gt; D[Enviar email al autor]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>nodemailer</code> o servicio cloud (AWS SES, Resend)</li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Inputs:</strong> Datos del destinatario (email, nombre) y datos del blog (título, motivo de rechazo si aplica).</li>
<li><strong>📤 Output:</strong> Email disparado al autor del blog.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟢 <strong>Unit / Integration Tests:</strong></p>
<ul>
<li>Probar el template de rechazo: debe incluir obligatoriamente el <strong>motivo de rechazo</strong> introducido por el Admin.</li>
</ul>
<hr>
<h2>Feature #356 — Panel de interacción y recomendaciones en detalle de blog</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/components/blog/BlogInteractionPanel.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Aumentar el engagement (tiempo en sitio) al ofrecer al lector opciones para reaccionar al blog y sugerirle lecturas similares al final del artículo.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Final del Blog] --&gt; B[InteractionPanel]
    B --&gt; C[Like y Share actions]
    A --&gt; D[Fetch recomendaciones por tags]
</code></pre>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Inputs:</strong> <code>blogId</code>, tags del blog.</li>
<li><strong>📤 Output:</strong> Actualiza contador de interacciones en backend y muestra blogs relacionados.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Probar el botón de compartir: debe abrir los modales o la API nativa del dispositivo móvil (Web Share API).</li>
</ul>
<hr>
<h2>Feature #354 — Gestión de Testimonios en Panel Administrador</h2>
<ul>
<li><strong>Módulo/Componente:</strong> <code>/src/app/admin/testimonials/page.tsx</code></li>
<li><strong>Estado:</strong> En Producción</li>
<li><strong>Módulo backend:</strong> <code>modules/testimonios/</code></li>
</ul>
<h3>1. Objetivo y Contexto</h3>
<p>Permitir a los administradores cargar, aprobar y dar de baja testimonios que nutren el carrusel público del inicio, asegurando la calidad de la información mostrada.</p>
<h3>2. Arquitectura del Módulo y Flujo de Datos</h3>
<pre><code class="language-mermaid">graph TD
    A[Admin Dashboard] --&gt; B[Formulario y Tabla de testimonios]
    B --&gt;|CRUD| C[API Admin testimonios]
    C --&gt; D[Base de datos]
</code></pre>
<p><strong>Dependencias clave</strong></p>
<ul>
<li><code>react-hook-form</code> para gestión de formularios</li>
<li>Backend: <code>modules/testimonios/</code></li>
</ul>
<h3>3. Contratos de Integración</h3>
<ul>
<li><strong>📥 Inputs:</strong> Texto del testimonio, imagen de avatar, calificación en estrellas.</li>
<li><strong>📤 Output:</strong> Inserciones / actualizaciones en la base de datos que se reflejan en el carrusel público.</li>
</ul>
<h3>4. Estrategia de Validación y Pruebas</h3>
<p>🟡 <strong>Validación manual obligatoria:</strong></p>
<ul>
<li>Dar de baja (Disable) un testimonio desde el panel y comprobar al instante que desaparece del Home.</li>
</ul>
<h3>⚠️ 5. Puntos de Dolor y Gotchas</h3>
<ul>
<li>Control estricto de roles: el backend <strong>no debe procesar peticiones</strong> que no vengan de un Administrador autenticado (<code>role=ADMIN</code>).</li>
</ul></body></html><!--EndFragment-->
</body>
</html># Épica: HOME Page

> Plataforma Inmobiliaria PropBol | Equipo: ByteMafia

---

## Índice

| N° | Sprint | Feature |
|---|---|---|
| 1 | Sprint 1 | [[Header de navegación](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-2--header-de-navegaci%C3%B3n)](#feature-2--header-de-navegación) |
| 2 | Sprint 1 | [[Banner principal con buscador](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-329--banner-principal-con-buscador)](#feature-329--banner-principal-con-buscador) |
| 3 | Sprint 1 | [[Listado de ofertas por ciudad y categoría](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-14--listado-de-ofertas-por-ciudad-y-categor%C3%ADa)](#feature-14--listado-de-ofertas-por-ciudad-y-categoría) |
| 4 | Sprint 1 | [[Pie de página institucional](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-10--pie-de-p%C3%A1gina-institucional)](#feature-10--pie-de-página-institucional) |
| 5 | Sprint 1 | [[Creación y publicación de artículos de blog](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-220--creaci%C3%B3n-y-publicaci%C3%B3n-de-art%C3%ADculos-de-blog)](#feature-220--creación-y-publicación-de-artículos-de-blog) |
| 6 | Sprint 1 | [[Vista previa de blogs recientes del usuario](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-221--vista-previa-de-blogs-recientes-del-usuario)](#feature-221--vista-previa-de-blogs-recientes-del-usuario) |
| 7 | Sprint 2 | [[Filtros avanzados de búsqueda de propiedades](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-215--filtros-avanzados-de-b%C3%BAsqueda-de-propiedades)](#feature-215--filtros-avanzados-de-búsqueda-de-propiedades) |
| 8 | Sprint 2 | [[Carrusel de propiedades destacadas](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-216--carrusel-de-propiedades-destacadas)](#feature-216--carrusel-de-propiedades-destacadas) |
| 9 | Sprint 2 | [[Buscador inteligente con autocompletado](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-217--buscador-inteligente-con-autocompletado)](#feature-217--buscador-inteligente-con-autocompletado) |
| 10 | Sprint 2 | [[Exploración de propiedades por zona/barrio](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-218--exploraci%C3%B3n-de-propiedades-por-zonabarrio)](#feature-218--exploración-de-propiedades-por-zonabarrio) |
| 11 | Sprint 2 | [[Centro de ayuda y guía de uso](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-219--centro-de-ayuda-y-gu%C3%ADa-de-uso)](#feature-219--centro-de-ayuda-y-guía-de-uso) |
| 12 | Sprint 2 | [[Panel de moderación de blogs (Admin)](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-222--panel-de-moderaci%C3%B3n-de-blogs-admin)](#feature-222--panel-de-moderación-de-blogs-admin) |
| 13 | Sprint 2 | [[Sección de blogs recientes en el Home](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-223--secci%C3%B3n-de-blogs-recientes-en-el-home)](#feature-223--sección-de-blogs-recientes-en-el-home) |
| 14 | Sprint 2 | [[Listado general de artículos del blog](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-224--listado-general-de-art%C3%ADculos-del-blog)](#feature-224--listado-general-de-artículos-del-blog) |
| 15 | Sprint 2 | [[Gestión de blogs propios del usuario](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-225--gesti%C3%B3n-de-blogs-propios-del-usuario)](#feature-225--gestión-de-blogs-propios-del-usuario) |
| 16 | Sprint 2 | [[Página de detalle de un blog](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-226--p%C3%A1gina-de-detalle-de-un-blog)](#feature-226--página-de-detalle-de-un-blog) |
| 17 | Sprint 2 | [[Sistema de comentarios en blogs](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-227--sistema-de-comentarios-en-blogs)](#feature-227--sistema-de-comentarios-en-blogs) |
| 18 | Sprint 3 | [[Sección de Testimonios en Home](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-108--secci%C3%B3n-de-testimonios-en-home)](#feature-108--sección-de-testimonios-en-home) |
| 19 | Sprint 3 | [[Widget de tipo de cambio referencial](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-109--widget-de-tipo-de-cambio-referencial)](#feature-109--widget-de-tipo-de-cambio-referencial) |
| 20 | Sprint 3 | [[Sincronización en tiempo real del módulo de blogs](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-110--sincronizaci%C3%B3n-en-tiempo-real-del-m%C3%B3dulo-de-blogs)](#feature-110--sincronización-en-tiempo-real-del-módulo-de-blogs) |
| 21 | Sprint 3 | [[Notificación de aprobación o rechazo de blog](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-129--notificaci%C3%B3n-de-aprobaci%C3%B3n-o-rechazo-de-blog)](#feature-129--notificación-de-aprobación-o-rechazo-de-blog) |
| 22 | Sprint 3 | [[Panel de interacción y recomendaciones en detalle de blog](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-356--panel-de-interacci%C3%B3n-y-recomendaciones-en-detalle-de-blog)](#feature-356--panel-de-interacción-y-recomendaciones-en-detalle-de-blog) |
| 23 | Sprint 3 | [[Gestión de Testimonios en Panel Administrador](https://claude.ai/chat/95a30ca5-9427-434f-822e-044c7268d048#feature-354--gesti%C3%B3n-de-testimonios-en-panel-administrador)](#feature-354--gestión-de-testimonios-en-panel-administrador) |

---

## Endpoints de la Épica

| Método | Endpoint | Descripción | Auth |
|---|---|---|---|
| GET | `/api/v1/properties/featured` | Propiedades destacadas | No |
| GET | `/api/v1/publications/recent` | Publicaciones recientes | No |
| GET | `/api/v1/cities` | Ciudades destacadas | No |
| GET | `/api/v1/banners/home` | Banners del HOME | No |
| GET | `/api/v1/testimonios` | Testimonios públicos | No |
| GET | `/api/v1/blogs` | Listado de blogs | No |
| GET | `/api/v1/exchange-rate` | Tasa de cambio actual | No |

## Módulos Backend Relevantes

- `modules/banners/` — Banners del HOME.
- `modules/city/` — Ciudades destacadas.
- `modules/blogs/` — Artículos del blog.
- `modules/testimonios/` — Testimonios.
- `modules/filtershomepage/` — Filtros del HOME.
- `api/exchange-rate/route.ts` (frontend) — Tasa de cambio.

> Todos los datos de esta épica se cachean en Redis (`lib/cache.service.ts`) con TTL de 5 minutos. Banners y destacados son administrables desde el panel admin.

---

---

# Sprint 1 — Completado

---

## Feature #2 — Header de navegación

- **Módulo/Componente:** `/src/components/layout/Header.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Proveer un componente superior global que incluya el logotipo de la marca, los enlaces principales de navegación (Inicio, Buscar, Blog) y el acceso rápido al perfil de usuario o inicio de sesión. Es el punto principal de navegación de toda la plataforma.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Layout Principal] --> B[Header]
    B --> C{Usuario autenticado}
    C -->|Si| D[Avatar y menu de usuario]
    C -->|No| E[Botones Login y Registro]
```

**Dependencias clave**
- Contexto de Autenticación (`AuthContext` o `NextAuth` session)
- `lucide-react` para iconos del menú

### 3. Contratos de Integración

- **📥 Input:** `transparent` (boolean) — indica si el header debe volverse opaco al hacer scroll.
- **📤 Output:** El clic en logout limpia cookies/tokens y redirige al Home.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Hacer scroll hacia abajo en la web.
2. Verificar que el Header permanezca fijo en la parte superior (sticky/fixed) sin tapar contenido.
3. Probar el menú hamburguesa en modo móvil.

### ⚠️ 5. Puntos de Dolor y Gotchas

- El `z-index` del header debe ser mayor que el del resto de la página (`z-50`), pero cuidar que no quede encima de modales globales.

---

## Feature #329 — Banner principal con buscador

- **Módulo/Componente:** `/src/components/home/HeroBanner.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Captar la atención del usuario en el primer impacto visual e invitar a la búsqueda inmediata de inmuebles mediante un formulario central. Es el elemento de mayor peso visual del Home (LCP).

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[HeroBanner] --> B[SearchForm]
    B -->|Submit Buscar| C[Redireccion a busqueda con params]
```

**Dependencias clave**
- `next/router` o `next/navigation` para redirigir inyectando parámetros en la URL

### 3. Contratos de Integración

- **📥 Inputs:** Término de búsqueda escrito por el usuario, tipo de contrato (Alquiler / Venta).
- **📤 Output:** Envío del formulario que construye y empuja variables a la URL (`?city=La%20Paz`).

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Escribir "La Paz" en el input principal y presionar "Buscar".
2. **Resultado esperado:** Redirección a la vista de búsqueda con query string correctamente armada (`?city=La%20Paz`).

### ⚠️ 5. Puntos de Dolor y Gotchas

- La imagen de fondo es el elemento más grande del viewport inicial (LCP). Debe estar optimizada en formato WebP con `priority={true}` en Next.js.

---

## Feature #14 — Listado de ofertas por ciudad y categoría

- **Módulo/Componente:** `/src/components/properties/OffersList.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/properties/featured`

### 1. Objetivo y Contexto

Mostrar de forma atractiva las propiedades en oferta agrupadas por ciudades (ej. Santa Cruz, Cochabamba) para incitar a la exploración directa del catálogo.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[OffersList] -->|Filtra por categoria| B[API properties featured]
    B --> C[Array de propiedades]
    C --> D[Render PropertyCard]
```

**Dependencias clave**
- Axios / React Query para obtener la lista desde la API
- Backend: `GET /api/v1/properties/featured`

### 3. Contratos de Integración

- **📥 Input:** Ninguno (fetch directo en mount) o `cityId` si se tabula por ciudad.
- **📤 Output:** Tarjetas visuales interactivas (`PropertyCard`).

### 4. Estrategia de Validación y Pruebas

🟢 **Unit / Integration Tests:**
- Verificar que si el backend retorna un arreglo vacío, se muestre el estado vacío con el mensaje "No hay ofertas en esta ciudad" en lugar de un error.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Implementar lazy loading o paginación. Si hay más de 20 ofertas, cargar solo las primeras 6 y mostrar un botón "Ver más" para no degradar el rendimiento.

---

## Feature #10 — Pie de página institucional

- **Módulo/Componente:** `/src/components/layout/Footer.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Proveer información de confianza, links institucionales, políticas de privacidad, SEO (mapa de sitio) y enlaces a redes sociales al fondo del sitio.

### 2. Arquitectura del Módulo y Flujo de Datos

Componente completamente estático de UI. No realiza llamadas a la API.

**Dependencias clave**
- Íconos sociales (`react-icons`)

### 3. Contratos de Integración

- **📥 Input:** Ninguno.
- **📤 Output:** Enlaces salientes e internos.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Revisar los enlaces de redes sociales.
2. **Resultado esperado:** Deben abrirse en nuevas pestañas (`target="_blank" rel="noopener noreferrer"`).

### ⚠️ 5. Puntos de Dolor y Gotchas

- Mantener actualizados los links de WhatsApp y páginas legales.

---

## Feature #220 — Creación y publicación de artículos de blog

- **Módulo/Componente:** `/src/app/blog/create/page.tsx`
- **Estado:** En Producción
- **Endpoint:** `POST /api/v1/blogs`

### 1. Objetivo y Contexto

Permitir a los redactores escribir nuevos artículos con imágenes, formato enriquecido y publicarlos en el sistema de Blogs. El contenido pasa por un flujo de moderación antes de ser visible al público.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Formulario Blog] --> B[Subir imagen portada]
    B --> C[Storage Cloud]
    A --> D[Enviar formulario]
    D --> E[POST a API blogs]
    E --> F[Status PENDING en BD]
```

**Dependencias clave**
- `React Quill` o `TipTap` para el editor de texto enriquecido
- Backend: `modules/blogs/`

### 3. Contratos de Integración

- **📥 Inputs:** `title`, `content` (HTML String), `coverImage`, `tags`.
- **📤 Output:** Creación de registro en la tabla Blogs con status `PENDING`.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Escribir un blog, subir una imagen, añadir negritas y publicar.
2. **Resultado esperado:** El blog se guarda exitosamente y redirige al dashboard.

### ⚠️ 5. Puntos de Dolor y Gotchas

- **SEGURIDAD CRÍTICA (XSS):** El backend **DEBE** sanitizar el string HTML generado por el editor antes de guardarlo en la base de datos (ej. usar `DOMPurify`).

---

## Feature #221 — Vista previa de blogs recientes del usuario

- **Módulo/Componente:** `/src/components/blog/MyRecentBlogs.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/blogs/me?limit=5`

### 1. Objetivo y Contexto

Dar visibilidad rápida al usuario sobre sus propios artículos recientemente publicados directamente en su Dashboard.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Dashboard] --> B[MyRecentBlogs]
    B -->|Fetch autenticado| C[API blogs del usuario]
```

**Dependencias clave**
- Backend: `GET /api/v1/blogs/me?limit=5`

### 3. Contratos de Integración

- **📥 Input:** ID o Token del usuario (header de autorización).
- **📤 Output:** Lista de blogs propios del usuario autenticado.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Si el usuario no tiene blogs, mostrar UI amigable: "Aún no has publicado artículos".

### ⚠️ 5. Puntos de Dolor y Gotchas

- El caché del listado debe invalidarse al crear un nuevo blog para que aparezca inmediatamente.

---

---

# Sprint 2 — Completado

---

## Feature #215 — Filtros avanzados de búsqueda de propiedades

- **Módulo/Componente:** `/src/components/search/AdvancedFilters.tsx`
- **Estado:** En Producción
- **Módulo backend:** `modules/filtershomepage/`

### 1. Objetivo y Contexto

Permitir a los usuarios refinar exhaustivamente su búsqueda usando criterios granulares: rango de precios, m², baños, habitaciones y facilidades (piscina, amoblado, etc.). Reduce el universo de resultados para mejorar la conversión.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Panel de Filtros] -->|onChange| B[Construccion de Query URL]
    B --> C[Push ruta search con parametros]
    C --> D[Hook re-fetch de datos]
```

**Dependencias clave**
- Hook personalizado de búsqueda
- `radix-ui` para sliders y componentes UI
- Backend: `modules/filtershomepage/`

### 3. Contratos de Integración

- **📥 Input:** Parámetros leídos de la URL actual (`minPrice`, `maxPrice`, `beds`, `baths`, etc.).
- **📤 Output:** Modifica la URL empujando nuevas variables de filtro.

### 4. Estrategia de Validación y Pruebas

🟢 **Unit / Integration Tests:**
- Comprobar que el precio "Hasta" no pueda ser menor al precio "Desde".
- Comprobar que limpiar los filtros elimine todos los parámetros de la URL.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Implementar **debounce de 500ms** en los inputs numéricos (precio) para evitar saturar el backend con múltiples peticiones mientras el usuario escribe.

---

## Feature #216 — Carrusel de propiedades destacadas

- **Módulo/Componente:** `/src/components/properties/FeaturedCarousel.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/properties/featured`

### 1. Objetivo y Contexto

Destacar propiedades Premium (pagadas o seleccionadas) a través de un carrusel dinámico en el Home, incentivando la exploración de contenido premium.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Home] --> B[FeaturedCarousel]
    B -->|Fetch destacados| C[API properties featured]
    C --> D[Render tarjetas deslizables]
```

**Dependencias clave**
- `swiper` o `embla-carousel-react`
- Backend: `GET /api/v1/properties/featured`

### 3. Contratos de Integración

- **📥 Input:** Límite de ítems (ej. `limit={10}`).
- **📤 Output:** Interfaz deslizable con tarjetas de propiedades premium.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Verificar que al hacer swipe en dispositivos móviles no se bloquee el scroll vertical de la página.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Pausar el autoplay cuando el usuario posiciona el cursor sobre una tarjeta (hover).

---

## Feature #217 — Buscador inteligente con autocompletado

- **Módulo/Componente:** `/src/components/search/SmartSearchAutocomplete.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Mejorar la UX prediciendo las intenciones del usuario (ciudades, barrios, IDs de propiedades) mientras escribe, reduciendo el tiempo hasta encontrar el inmueble buscado.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph LR
    A[Input usuario] -->|Debounce 500ms| B[API Autocomplete]
    B --> C[Dropdown de sugerencias]
    C -->|Seleccion| D[Redirect search con params]
```

### 3. Contratos de Integración

- **📥 Input:** Valor del texto escrito por el usuario.
- **📤 Output:** Lista visual superpuesta de opciones clickeables.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Escribir "Coch". El sistema debe sugerir "Cochabamba (Ciudad)" y listar zonas relacionadas.

### ⚠️ 5. Puntos de Dolor y Gotchas

- El índice del backend para el autocompletado debe responder en menos de 100ms. Considerar usar **Redis** o un sistema de Full-Text Search como **Elasticsearch**.

---

## Feature #218 — Exploración de propiedades por zona/barrio

- **Módulo/Componente:** `/src/components/home/ZoneExplorer.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/cities`

### 1. Objetivo y Contexto

Permitir a los usuarios que prefieren no tipear elegir zonas predefinidas populares a través de bloques visuales atractivos, como accesos rápidos al buscador.

### 2. Arquitectura del Módulo y Flujo de Datos

Componente mayormente estático que actúa como shortcuts a la vista de búsqueda. Al hacer clic en un bloque de zona, redirige directamente a `/search?zoneId=X`.

**Dependencias clave**
- Backend: `GET /api/v1/cities` para zonas y ciudades destacadas

### 3. Contratos de Integración

- **📥 Input:** Zonas top predefinidas o cargadas desde `GET /api/v1/cities`.
- **📤 Output:** Clic lleva a `/search?zoneId=X`.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Hacer clic en "Equipetrol" y verificar que el mapa/lista de resultados aplique el filtro geográfico correctamente.

---

## Feature #219 — Centro de ayuda y guía de uso

- **Módulo/Componente:** `/src/app/help/page.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Página dedicada a reducir el soporte al cliente aglomerando FAQs y tutoriales para usuarios y agentes inmobiliarios.

### 2. Arquitectura del Módulo y Flujo de Datos

Página generada de forma estática (SSG) para máximo SEO y velocidad de carga. Sin dependencias de API en tiempo de ejecución.

**Dependencias clave**
- Componentes tipo Acordeón (Collapsibles)

### 3. Contratos de Integración

- **📥 Input:** Archivos estáticos o CMS headless.
- **📤 Output:** Página renderizada con FAQs y tutoriales.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Probar que abrir una pregunta cierre automáticamente las demás (si así lo indica el diseño).

---

## Feature #222 — Panel de moderación de blogs (Admin)

- **Módulo/Componente:** `/src/app/admin/blogs/page.tsx`
- **Estado:** En Producción
- **Módulo backend:** `modules/blogs/`

### 1. Objetivo y Contexto

Vista protegida para que un Administrador pueda revisar los contenidos subidos por usuarios y marcarlos como `APPROVED` para que sean visibles al público.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Admin Dashboard] --> B[Tabla blogs PENDING]
    B --> C[Boton Aprobar o Rechazar]
    C --> D[PATCH status en API]
    D --> E[Notificacion al autor]
```

**Dependencias clave**
- Backend: `modules/blogs/`

### 3. Contratos de Integración

- **📥 Input:** Filtros por status `PENDING`.
- **📤 Output:** Cambio de status en base de datos + disparo de notificación al autor.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Aprobar un blog desde el panel.
2. Entrar en modo incógnito al listado público de blogs y verificar que el blog recién aparezca.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Bloquear el acceso estricto a esta ruta: si un usuario no tiene `role=ADMIN`, debe ser redirigido al Home automáticamente.

---

## Feature #223 — Sección de blogs recientes en el Home

- **Módulo/Componente:** `/src/components/home/RecentBlogs.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/blogs?sort=recent&limit=3`

### 1. Objetivo y Contexto

Cross-selling de contenido: mostrar los últimos 3-4 artículos del Blog en la página principal para captar tráfico orgánico de lectores.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Home] --> B[RecentBlogs]
    B -->|Fetch blogs recientes| C[API blogs sort recent]
    C --> D[Tarjetas enlazadas al detalle]
```

**Dependencias clave**
- Backend: `GET /api/v1/blogs?sort=recent&limit=3`

### 3. Contratos de Integración

- **📥 Input:** Ninguno.
- **📤 Output:** Tarjetas enlazadas al `/blog/[id]`.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Verificar que en Mobile las tarjetas se adapten a una columna vertical sin romper el layout.

---

## Feature #224 — Listado general de artículos del blog

- **Módulo/Componente:** `/src/app/blog/page.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/blogs`

### 1. Objetivo y Contexto

Página principal del blog donde se lista todo el contenido publicado, con búsqueda por texto, categorías y paginación.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Blog Index] --> B[Filtros y Busqueda]
    A --> C[Grid de articulos]
    B -->|Params paginacion| D[API blogs paginados]
    D --> C
```

**Dependencias clave**
- Backend: `GET /api/v1/blogs`

### 3. Contratos de Integración

- **📥 Input:** Parámetros de paginación (ej. `page=2`).
- **📤 Output:** Grilla completa de artículos paginados.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Navegar a la página 2 y verificar que los ítems sean distintos a los de la página 1.

---

## Feature #225 — Gestión de blogs propios del usuario

- **Módulo/Componente:** `/src/app/dashboard/my-blogs/page.tsx`
- **Estado:** En Producción
- **Módulo backend:** `modules/blogs/`

### 1. Objetivo y Contexto

Permitir a los creadores de contenido administrar (ver estados, editar, borrar) los artículos que han subido a la plataforma.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Vista Mis Blogs] --> B[Tabla CRUD]
    B -->|Eliminar| C[DELETE API blog por ID]
    B -->|Editar| D[PUT API blog por ID]
```

**Dependencias clave**
- Componente de Tabla o DataGrid

### 3. Contratos de Integración

- **📥 Input:** Token de usuario (header de autorización).
- **📤 Output:** Elimina / edita registros en base de datos.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Al borrar un blog debe aparecer una modal de confirmación ("¿Estás seguro?") para evitar borrados accidentales.

---

## Feature #226 — Página de detalle de un blog

- **Módulo/Componente:** `/src/app/blog/[id]/page.tsx`
- **Estado:** En Producción
- **Módulo backend:** `modules/blogs/`

### 1. Objetivo y Contexto

Vista de lectura dedicada al artículo del blog. Extremadamente importante para el posicionamiento SEO de la plataforma.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Navegador] -->|GET blog por ID| B[Servidor Nextjs]
    B -->|SSR o ISR| C[HTML con MetaTags SEO]
    C --> A
```

**Dependencias clave**
- `generateMetadata` de Next.js para metadatos dinámicos
- `Tailwind Typography` (`prose`) para dar estilo al HTML del contenido

### 3. Contratos de Integración

- **📥 Input:** `params.id` de la URL.
- **📤 Output:** Vista renderizada con HTML completo y metadatos SEO.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Inspeccionar el código fuente de la página (Ctrl+U).
2. **Resultado esperado:** Las etiquetas `<title>` y `<meta name="description">` deben existir y contener los datos del blog.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Si el HTML almacenado en la BD contiene anchos fijos (iframes, imágenes grandes), puede romper el layout. Aplicar `max-width: 100%` global al contenedor del contenido.

---

## Feature #227 — Sistema de comentarios en blogs

- **Módulo/Componente:** `/src/components/blog/CommentsSection.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Sección interactiva al pie del artículo para debatir o consultar información relacionada al contenido publicado.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Detalle Blog] --> B[CommentsSection]
    B -->|GET| C[Cargar comentarios existentes]
    B -->|POST| D[Enviar nuevo comentario]
```

### 3. Contratos de Integración

- **📥 Input:** `blogId`.
- **📤 Output:** Adición de nuevo comentario en la sección.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Intentar inyectar etiquetas `<script>` en un comentario. El backend debe escapar los caracteres para prevenir ataques XSS.

---

---

# Sprint 3 — Completado

---

## Feature #108 — Sección de Testimonios en Home

- **Módulo/Componente:** `/src/components/home/TestimonialsSection.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/testimonios`

### 1. Objetivo y Contexto

Generar confianza en el usuario exhibiendo experiencias reales de compradores/vendedores pasados directamente en la pantalla de inicio.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Vista Home] --> B[TestimonialsSection]
    B -->|Fetch testimonios activos| C[API testimonios]
    C -->|Retorna activos| B
```

**Dependencias clave**
- Componente de Carrusel / Slider UI
- Backend: `modules/testimonios/`

### 3. Contratos de Integración

- **📥 Input:** Ninguno (fetch interno al montar).
- **📤 Output:** Tarjetas visuales con los testimonios activos.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- El componente debe estar visible justo arriba o abajo de la sección de ofertas.
- Verificar que soporte swipe en móviles.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Si la base de datos no tiene testimonios cargados, el componente **no debe mostrarse vacío**: debe ocultarse silenciosamente.

---

## Feature #109 — Widget de tipo de cambio referencial

- **Módulo/Componente:** `/src/components/home/ExchangeRateWidget.tsx`
- **Estado:** En Producción
- **Endpoint:** `GET /api/v1/exchange-rate`

### 1. Objetivo y Contexto

Mostrar el tipo de cambio oficial (BOB a USD o viceversa) como widget permanente, muy útil en mercados inmobiliarios que transan en dólares.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph LR
    A[Widget] --> B{Existe cache local}
    B -->|Si| E[Mostrar valor cacheado]
    B -->|No| C[GET API exchange-rate]
    C --> D[Guardar en LocalStorage]
    D --> E
```

**Dependencias clave**
- `api/exchange-rate/route.ts` en frontend (API Route de Next.js)
- Redis cache en backend (`lib/cache.service.ts`) con TTL corto

### 3. Contratos de Integración

- **📥 Input:** Ninguno.
- **📤 Output:** Tipo de cambio BOB/USD disponible para otros componentes de conversión.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Desconectar el internet y verificar si el widget sobrevive mostrando el último valor cacheado.

### ⚠️ 5. Puntos de Dolor y Gotchas

- **Nunca** llamar directamente a la API financiera por cada usuario que cargue el Home. Depende estrictamente del caché para no generar costos o bloqueos por rate limit.

---

## Feature #110 — Sincronización en tiempo real del módulo de blogs

- **Módulo/Componente:** `/src/hooks/useBlogSync.ts`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Proveer una experiencia instantánea donde el listado de blogs se actualice sin que el usuario presione F5, cuando alguien más publique un nuevo artículo.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph LR
    A[Socket Backend] -->|blog_published event| B[Socket Frontend]
    B --> C[Invalidar cache React Query]
    C --> D[Refetch automatico UI]
```

**Dependencias clave**
- `socket.io-client` o Pusher

### 3. Contratos de Integración

- **📥 Input:** Conexión Socket activa.
- **📤 Output:** Eventos de actualización local que disparan re-renders automáticos.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
1. Abrir dos pestañas del navegador.
2. Crear un blog desde una pestaña.
3. **Resultado esperado:** El nuevo blog aparece automáticamente en la otra pestaña sin recargar.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Gestionar correctamente los reinicios de conexión si el usuario apaga la pantalla del celular o pierde señal (reconexión automática).

---

## Feature #129 — Notificación de aprobación o rechazo de blog

- **Módulo/Componente:** `/src/services/notifications.service.ts`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Cerrar el ciclo del usuario creador enviándole un email automático con el veredicto del moderador sobre su blog, dándole feedback o confirmación de publicación.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Admin modera blog] --> B[Cambio de estado en BD]
    B --> C[Servicio de notificacion]
    C --> D[Enviar email al autor]
```

**Dependencias clave**
- `nodemailer` o servicio cloud (AWS SES, Resend)

### 3. Contratos de Integración

- **📥 Inputs:** Datos del destinatario (email, nombre) y datos del blog (título, motivo de rechazo si aplica).
- **📤 Output:** Email disparado al autor del blog.

### 4. Estrategia de Validación y Pruebas

🟢 **Unit / Integration Tests:**
- Probar el template de rechazo: debe incluir obligatoriamente el **motivo de rechazo** introducido por el Admin.

---

## Feature #356 — Panel de interacción y recomendaciones en detalle de blog

- **Módulo/Componente:** `/src/components/blog/BlogInteractionPanel.tsx`
- **Estado:** En Producción

### 1. Objetivo y Contexto

Aumentar el engagement (tiempo en sitio) al ofrecer al lector opciones para reaccionar al blog y sugerirle lecturas similares al final del artículo.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Final del Blog] --> B[InteractionPanel]
    B --> C[Like y Share actions]
    A --> D[Fetch recomendaciones por tags]
```

### 3. Contratos de Integración

- **📥 Inputs:** `blogId`, tags del blog.
- **📤 Output:** Actualiza contador de interacciones en backend y muestra blogs relacionados.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Probar el botón de compartir: debe abrir los modales o la API nativa del dispositivo móvil (Web Share API).

---

## Feature #354 — Gestión de Testimonios en Panel Administrador

- **Módulo/Componente:** `/src/app/admin/testimonials/page.tsx`
- **Estado:** En Producción
- **Módulo backend:** `modules/testimonios/`

### 1. Objetivo y Contexto

Permitir a los administradores cargar, aprobar y dar de baja testimonios que nutren el carrusel público del inicio, asegurando la calidad de la información mostrada.

### 2. Arquitectura del Módulo y Flujo de Datos

```mermaid
graph TD
    A[Admin Dashboard] --> B[Formulario y Tabla de testimonios]
    B -->|CRUD| C[API Admin testimonios]
    C --> D[Base de datos]
```

**Dependencias clave**
- `react-hook-form` para gestión de formularios
- Backend: `modules/testimonios/`

### 3. Contratos de Integración

- **📥 Inputs:** Texto del testimonio, imagen de avatar, calificación en estrellas.
- **📤 Output:** Inserciones / actualizaciones en la base de datos que se reflejan en el carrusel público.

### 4. Estrategia de Validación y Pruebas

🟡 **Validación manual obligatoria:**
- Dar de baja (Disable) un testimonio desde el panel y comprobar al instante que desaparece del Home.

### ⚠️ 5. Puntos de Dolor y Gotchas

- Control estricto de roles: el backend **no debe procesar peticiones** que no vengan de un Administrador autenticado (`role=ADMIN`).