### **2.9. Épica: Mapas**

#### **2.9.1. Rutas**

| **Ruta**           | **Componente Página**                  | **Descripción**                           |
| ------------------ | -------------------------------------- | ----------------------------------------- |
| /busqueda_mapa     | busqueda_mapa/page.tsx                 | Vista principal de mapa                   |
| ---                | ---                                    | ---                                       |
| /profile/mis-zonas | profile/mis-zonas/page.tsx             | Gestión de zonas (relacionado)            |
| ---                | ---                                    | ---                                       |
| /detalle-propiedad | /detalle-propiedad/MapaInteractivo.tsx | Vista del inmueble ofertado (relacionado) |
| ---                | ---                                    | ---                                       |

#### **2.9.2. Componentes Clave**

**Dependencias y tecnologías**

**Frontend (React / Next.js):**

- leaflet y react-leaflet: Motor base para la renderización del mapa y marcadores.
- react-leaflet-draw y leaflet-draw: Proporcionan la interfaz de herramientas de dibujo (polígonos, edición, eliminación) sobre el mapa de Leaflet.
- @types/leaflet-draw: Tipado estricto para la integración con TypeScript.
- React - UseState:Sirve para detectar y mantener el estado de interacción del usuario (hover) sobre un inmueble, permitiendo activar cambios en la interfaz en tiempo real.
- Leaflet - DivIcon:Sirve para modificar la apariencia de los marcadores en el mapa, permitiendo resaltar visualmente el inmueble correspondiente cuando el usuario interactúa con él.
- Lucide-react (iconos): Se utilizó para mostrar el icono visual del **pin (MapPin)** en la tarjeta durante el hover, permitiendo representar de forma clara y consistente la ubicación del inmueble dentro de la interfaz.
- leaflet-gesture-handling: Plugin esencial integrado en Leaflet para interceptar el scroll de la página. Requiere que el usuario utilice dos dedos para arrastrar el mapa (Two-finger Pan), mostrando una advertencia visual si se intenta con un solo dedo.
- Eventos Nativos del DOM (touchstart, touchmove, touchend**)**: Utilizados en los hooks de React para calcular deltas de movimiento manuales en dispositivos móviles, superando las limitaciones nativas de la API de Leaflet para gestos combinados complejos.
- React / Next.js : Estructura de componentes, páginas y hooks del frontend.
- navigator.userAgent: Detección de dispositivo Android, iOS o Desktop.
- navigator.geolocation Obtención de la ubicación real del usuario como origen de la ruta.
- Google Maps URL / Deep Link: Redirección en Android y Desktop hacia rutas de Google Maps.
- Apple Maps URL Scheme: Redirección en iOS mediante el esquema maps://.
- Tailwind CSS / clases utilitarias: Ajuste visual, área táctil mínima y diseño responsive del botón.

**Procesamiento Geométrico (Frontend/Backend):**

- @turf/turf (específicamente @turf/boolean-point-in-polygon): Librería matemática estándar para operaciones geoespaciales. Se utiliza para ejecutar el algoritmo de Ray Casting y determinar si las coordenadas de un inmueble intersectan con el polígono dibujado por el usuario.

**Archivos en busqueda_mapa/:**

- MapView.tsx - Componente principal del mapa (renderiza el mapa con marcadores).

- page.tsx - Página que integra mapa + barra lateral de resultados.

**Componentes en components/map/:**

- MapaPinSelector.tsx: Contiene la lógica de selección de coordenadas.
- ZonasOverlay.tsx: Capa encargada de superponer los polígonos dibujados activos y las áreas de verticesDifuminado.
- MisZonasSidebar.tsx: Panel lateral para gestionar (guardar/cargar) los polígonos en zona_usuario.

**Componentes de soporte:**

- ClusterSidebar/ - Sidebar para clusters de marcadores agrupados.

- MapaPinSelector.tsx - Selector de ubicación en mapa (para registro de propiedad).

- GpsPin.ts - Recurso SVG.

- ZoomControls.tsx - Controles de zoom personalizados.

**Componentes de galería (vista mapa+lista):**

- galeria/MapaListadoPaginacion.tsx - Paginación en vista combinada.

- galeria/HeaderPanel.tsx - Panel superior.

- galeria/PropertyRow.tsx - Fila de propiedad en lista lateral.

- galeria/ActionButton.tsx - Botones de acción.

- galeria/ContactButton.tsx - Botón de contacto.

- galeria/ComoLlegarButton.tsx - Botón "Cómo llegar".

- galeria/EmptyState.tsx - Estado vacío.

**Componentes en components/layout/:**

PropertyCard.tsx: Gestiona la visualización de la tarjeta del inmueble e implementa la lógica de hover para mostrar un icono de pin como indicador visual de ubicación.

**Componentes en frontend/public/ (iconos SVG de inmuebles):**

house.svg: Icono utilizado para representar inmuebles tipo casa en el mapa o UI.

office.svg: Icono utilizado para identificar propiedades tipo oficina.

department.svg: Icono destinado a diferenciar departamentos.

land.svg: Icono que representa terrenos o lotes.

local.svg: Icono utilizado para locales comerciales.

Conjunto de iconos SVG empleados para diferenciar visualmente cada tipo de inmueble en el sistema, especialmente en mapas y listados.

#### **2.9.3. Arquitectura de Base de Datos (Prisma Schema)**

El diseño de la base de datos se maneja a través de PostgreSQL con campos nativos JSONB para almacenar las geometrías sin necesidad de instalar motores espaciales pesados.

##### **2.9.3.1. Modelo UbicacionInmueble (Privacidad y Coordenadas)**

El manejo de la privacidad (pines exactos vs. áreas) se resuelve en esta tabla. No se utilizan relaciones externas para el difuminado, sino el campo directo verticesDifuminado.

Fragmento del código:

model UbicacionInmueble {

id Int @id @default(autoincrement())

latitud Decimal @db.Decimal(10, 7)

longitud Decimal @db.Decimal(10, 7)

// ... (relaciones de ciudad, zona, barrio)

inmuebleId Int @unique @map("inmueble_id")

// Campo CRÍTICO para privacidad de ubicación:

verticesDifuminado Json? @map("vertices_difuminado")

inmueble Inmueble @relation(fields: \[inmuebleId\], references: \[id\], onDelete: Cascade)

}

**Lógica de Renderizado:** Si verticesDifuminado contiene un objeto GeoJSON válido, el frontend debe ignorar los campos latitud y longitud (para propósitos visuales) y trazar un polígono opaco que represente el área aproximada del inmueble.

##### **2.9.3.2. Modelo zona_usuario (Persistencia de polígonos**)

Permite a los usuarios registrados guardar sus zonas personalizadas.

Fragmento del código:

model zona_usuario {

id Int @id @default(autoincrement())

nombre String @db.VarChar(100)

geometria Json // Almacena el polígono en formato GeoJSON (LinearRing)

area Decimal? @db.Decimal(12, 4)

usuarioId Int

usuario Usuario @relation(fields: \[usuarioId\], references: \[id\], onDelete: Cascade)

}

#### **2.9.4. Hooks Relacionados**

- useMapRedirect - Redirección desde/hacia mapa.

- useZonas - Gestión de zonas personalizadas.

- usePopularidad - Datos de popularidad por zona.

**2.9.4.1. Hooks de Estado:**

- - frontend/src/hooks/useZonas.ts: Gestiona el ciclo de vida, fetch y estado local de las zonas.
    - frontend/src/hooks/useFiltrosGeograficos.ts: Intercepta el polígono activo y muta los parámetros de búsqueda globales.

#### **2.9.5. Flujo de Interacción**

- Usuario accede a /busqueda_mapa o cambia a vista mapa desde búsqueda.

- Mapa muestra marcadores de propiedades (con clustering en ClusterSidebar).

- Panel lateral muestra lista sincronizada con la vista del mapa.

- Puede gestionar zonas personalizadas en /profile/mis-zonas.
- Puede seleccionar ubicación en mapa con MapaPinSelector (en registro de propiedad).

#### **2.9.6. Estados y UX**

- **Carga de mapa:** Placeholder hasta que el SDK cargue.

- **Sin propiedades:** EmptyState en panel lateral.

- **Clustering:** Agrupación de marcadores en zoom lejano.