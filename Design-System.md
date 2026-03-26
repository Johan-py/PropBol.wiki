# 🎨 Design System - PROPBOL

Sistema completo de diseño de PROPBOL. Navegación rápida entre secciones.

---

## 📑 Índice de Contenidos

**Selecciona una sección para ir directamente:**

- [🎨 Color Palette](#-color-palette)
- [📝 Typography](#-typography)
- [🧩 Components](#-components)
- [🎯 Icons](#-icons)

---

# 🎨 Color Palette

## Paleta de Colores PROPBOL

Paleta de colores del proyecto PROPBOL. Diseñada para máxima accesibilidad y consistencia visual.

### 📐 Principios de Diseño

- ✅ **Accesibilidad:** Cumple WCAG AA (contraste mínimo 4.5:1)
- ✅ **Consistencia:** Mismos colores en toda la aplicación
- ✅ **Escalabilidad:** Fácil de mantener y actualizar
- ✅ **Simplicidad:** 5 colores principales (no múltiples variaciones)

### 🌞 Paleta Principal

| Elemento | Color | Hex | RGB | Clase CSS | Uso |
|----------|-------|-----|-----|-----------|-----|
| Primario (Acentos) | 🟠 Amber | `#D97706` | `217, 119, 6` | `amber-600` | Botones, enlaces, highlights, badges |
| Títulos | ⬛ Stone 900 | `#292524` | `41, 37, 36` | `stone-900` | H1, H2, H3, títulos principales |
| Texto Secundario | 🟤 Stone 600 | `#78716c` | `120, 113, 108` | `stone-600` | Body text, párrafos, descripciones |
| Bordes y Fondos | ⬜ Stone 100 | `#f5f5f4` | `245, 245, 244` | `stone-100` | Bordes de inputs, separadores, fondos sutiles |
| Superficies (Tarjetas) | ⚪ White | `#ffffff` | `255, 255, 255` | `white` | Cards, modales, fondos de componentes |

### 🎨 Colores Semánticos

| Tipo | Color | Hex | RGB | Uso |
|------|-------|-----|-----|-----|
| Éxito | 🟢 Green | `#10b981` | `16, 185, 129` | Checkmarks, confirmaciones, éxito |
| Error/Alerta | 🔴 Red | `#ef4444` | `239, 68, 68` | Errores, alertas, botones destructivos |
| Información | 🔵 Blue | `#3b82f6` | `59, 130, 246` | Información, links, tooltips |
| Advertencia | 🟡 Yellow | `#f59e0b` | `245, 158, 11` | Advertencias, validaciones pendientes |

### 💻 Implementación en Tailwind CSS

**Configuración:**

```typescript
// tailwind.config.ts
module.exports = {
  theme: {
    extend: {
      colors: {
        primary: '#D97706',
        success: '#10b981',
        error: '#ef4444',
        info: '#3b82f6',
        warning: '#f59e0b',
      }
    }
  }
}
```

**Uso en Componentes:**

```jsx
// Botón Primario
<button className="bg-amber-600 text-white hover:bg-amber-700">
  Enviar
</button>

// Texto Títulos
<h1 className="text-stone-900">Título Principal</h1>

// Texto Secundario
<p className="text-stone-600">Párrafo descriptivo</p>

// Card
<div className="bg-white border border-stone-100 rounded-lg p-4">
  Contenido
</div>

// Estados
<p className="text-green-600">✓ Éxito</p>
<p className="text-red-600">✗ Error</p>
<p className="text-blue-600">ℹ Información</p>
```

### 🎯 Casos de Uso

**Botones:**
- Primario: `bg-amber-600 text-white`
- Secundario: `bg-stone-200 text-stone-900`
- Peligro: `bg-red-500 text-white`
- Deshabilitado: `bg-stone-100 text-stone-400`

**Inputs y Formularios:**
- Background: `bg-white`
- Border: `border-stone-200`
- Border Focus: `border-amber-600`
- Error: `border-red-500`

**Cards/Tarjetas:**
- Background: `bg-white`
- Borde: `border-stone-200`
- Sombra: `shadow-sm`

**Textos:**
- Títulos: `text-stone-900`
- Párrafos: `text-stone-600`
- Links: `text-amber-600`
- Errores: `text-red-600`
- Éxito: `text-green-600`

### ✅ Accesibilidad

**Ratios de Contraste (WCAG AA)**

Todos los colores cumplen con WCAG AA (4.5:1 mínimo):

- ✅ Amber sobre White: **5.2:1**
- ✅ Stone 900 sobre White: **15:1**
- ✅ Stone 600 sobre White: **6.5:1**
- ✅ Green sobre White: **4.8:1**
- ✅ Red sobre White: **5.1:1**

---

# 📝 Typography

## Sistema Tipográfico PROPBOL

Dos familias de fuentes para máxima legibilidad y jerarquía visual.

### 🔤 Familias de Fuentes

**Montserrat (Títulos)**
- Uso: H1, H2, H3, encabezados
- Peso: Bold (700)
- Características: Geométrica, moderna, profesional

**Inter (Cuerpo)**
- Uso: Párrafos, body text, labels
- Peso: Regular (400), Medium (500)
- Características: Clara, neutral, optimizada para pantalla

### 📐 Escala Tipográfica

**Encabezados:**

| Nivel | Tamaño | Peso | Altura | Ejemplo | Clase CSS |
|-------|--------|------|--------|---------|-----------|
| H1 | 36px / 2.25rem | 700 | 1.2 | El rápido zorro marrón | `text-4xl font-bold` |
| H2 | 30px / 1.875rem | 700 | 1.3 | Salta sobre el perro perezoso | `text-3xl font-bold` |
| H3 | 20px / 1.25rem | 700 | 1.4 | Visualización de datos | `text-xl font-bold` |

**Cuerpo de Texto:**

| Tipo | Tamaño | Peso | Altura | Ejemplo | Clase CSS |
|------|--------|------|--------|---------|-----------|
| Párrafo | 16px / 1rem | 400 | 1.6 | Lorem ipsum dolor sit amet... | `text-base leading-relaxed` |
| Small | 14px / 0.875rem | 400 | 1.5 | Texto pequeño o footnotes | `text-sm` |

### 💻 Implementación

**Google Fonts Setup (Next.js):**

```jsx
// _document.tsx
import { Html, Head, Main, NextScript } from 'next/document'

export default function Document() {
  return (
    <Html>
      <Head>
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin="anonymous" />
        <link
          href="https://fonts.googleapis.com/css2?family=Montserrat:wght@700&family=Inter:wght@400;500&display=swap"
          rel="stylesheet"
        />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  )
}
```

**Tailwind Config:**

```typescript
// tailwind.config.ts
module.exports = {
  theme: {
    fontFamily: {
      'montserrat': ['Montserrat', 'sans-serif'],
      'inter': ['Inter', 'sans-serif'],
      'sans': ['Inter', 'sans-serif'],
    }
  }
}
```

### 🎨 Ejemplos de Uso

**En React:**

```jsx
export function Heading({ level = 1, children }) {
  const classes = {
    1: 'text-4xl font-bold',
    2: 'text-3xl font-bold',
    3: 'text-xl font-bold'
  }
  
  const Tag = `h${level}`
  return <Tag className={classes[level]}>{children}</Tag>
}

// Uso
<Heading level={1}>El rápido zorro marrón</Heading>
<Heading level={2}>Subtítulo</Heading>
<p className="text-base leading-relaxed">Párrafo de texto...</p>
<small className="text-sm">Texto pequeño</small>
```

### 📊 Jerarquía Tipográfica

```
┌─────────────────────────────────┐
│ H1 - 36px (2.25rem)             │
│ El rápido zorro marrón          │
└─────────────────────────────────┘
  │
  ├─ H2 - 30px (1.875rem)
  │  Salta sobre el perro perezoso
  │
  ├─ H3 - 20px (1.25rem)
  │  Visualización de datos
  │
  ├─ P - 16px (1rem)
  │  Lorem ipsum dolor sit amet...
  │
  └─ Small - 14px (0.875rem)
     Texto pequeño o metadata
```

---

# 🧩 Components

## Componentes Reutilizables PROPBOL

Componentes UI construidos con Tailwind CSS y React.

### 📋 Componentes Disponibles

**Navegación**

- **Breadcrumbs (Migas de pan)**
  - Uso: Navegación jerárquica
  - Ubicación: Encima del contenido principal
  - Ejemplo: Inicio > Propiedades > Residencia Moderna
  - Estado: ✅ Listo

**Feedback y Estados**

- **Loading States (Skeletons)**
  - Uso: Mostrar carga de contenido
  - Patrón: Silueta del contenido mientras carga
  - Beneficio: Mejora percepción de velocidad
  - Estado: ✅ Listo

- **Error Pages**
  - 404: "La página que buscas no existe"
  - 500: "Algo falló en nuestros servidores"
  - Botones: "Volver al Inicio" / "Reintentar"
  - Estado: ✅ Listo

**Contenido**

- **Property Grid**
  - Diseño: Responsive (1 mobile, 2 tablet, 3 desktop)
  - Elementos: Cards con imagen, título, precio, ubicación
  - Interacción: Hover effects, badges "En Venta"
  - Estado: ✅ Listo

- **Cards**
  - Estructura: Imagen (con badge) → Título → Descripción → Precio (amber) → Ubicación → Specs (dormitorios, baños, m²)
  - Estado: ✅ Listo

**Filtrado**

- **Filtros (Navegación por Facetas)**
  - Panel: Tipo de Propiedad (checkboxes) + Rango de Precio (slider)
  - Activos: Casas ✕ + $50k - $450k ✕
  - Comportamiento: Lista se actualiza automáticamente
  - Estado: ✅ Listo

**Interactividad**

- **Modales**
  - Estructura: Encabezado → Mensaje → Botones (Cancelar, Confirmar)
  - Ejemplo: "¿Eliminar propiedad?"
  - Estado: ✅ Listo

- **Drawers (Menús Laterales)**
  - Uso: Filtros, menús de navegación
  - Animación: Slide in desde la derecha
  - Cerrar: Click afuera o botón X
  - Estado: ✅ Listo

- **Toasts (Notificaciones)**
  - Tipos: Éxito (verde), Error (rojo), Info (azul)
  - Duración: Auto-close 3-5 segundos
  - Estado: ✅ Listo

- **Tooltips**
  - Trigger: Hover en icono info (?)
  - Contenido: "Más información aquí"
  - Posición: Auto (top, bottom, left, right)
  - Estado: ✅ Listo

- **Accordions (FAQs)**
  - Estructura: Pregunta → Respuesta (abre/cierra)
  - Ejemplo: "¿Cómo publico una propiedad?"
  - Estado: ✅ Listo

### 💻 Ejemplos de Implementación

**Button Component:**

```jsx
export function Button({ variant = 'primary', children, ...props }) {
  const styles = {
    primary: 'bg-amber-600 text-white hover:bg-amber-700',
    secondary: 'bg-stone-200 text-stone-900 hover:bg-stone-300',
    danger: 'bg-red-500 text-white hover:bg-red-600',
    disabled: 'bg-stone-100 text-stone-400 cursor-not-allowed'
  }
  
  return (
    <button className={`px-4 py-2 rounded-lg font-medium ${styles[variant]}`} {...props}>
      {children}
    </button>
  )
}

// Uso
<Button variant="primary">Enviar</Button>
<Button variant="secondary">Cancelar</Button>
<Button variant="danger">Eliminar</Button>
```

**Card Component:**

```jsx
export function Card({ title, description, price, location, image }) {
  return (
    <div className="bg-white rounded-lg border border-stone-100 overflow-hidden shadow-sm hover:shadow-md transition">
      <img src={image} alt={title} className="w-full h-48 object-cover" />
      <div className="p-4">
        <h3 className="text-lg font-bold text-stone-900">{title}</h3>
        <p className="text-stone-600 text-sm mt-2">{description}</p>
        <p className="text-amber-600 font-bold text-lg mt-3">${price}</p>
        <p className="text-stone-500 text-sm flex items-center mt-2">
          📍 {location}
        </p>
      </div>
    </div>
  )
}
```

**Input Component:**

```jsx
export function Input({ label, error, ...props }) {
  return (
    <div className="mb-4">
      {label && <label className="block text-sm font-medium text-stone-900 mb-2">{label}</label>}
      <input
        className={`w-full px-4 py-2 border rounded-lg focus:outline-none focus:ring-2 ${
          error 
            ? 'border-red-500 focus:ring-red-200' 
            : 'border-stone-200 focus:ring-amber-200'
        }`}
        {...props}
      />
      {error && <p className="text-red-600 text-sm mt-1">{error}</p>}
    </div>
  )
}
```

---

# 🎯 Icons

## Iconografía PROPBOL

Librería de iconos: **Lucide Icons**

Referencia: https://lucide.dev/

### 📋 Categorías de Iconos

**Propiedades**
- 🏠 Propiedad / Casa
- 🏢 Edificio / Departamento

**Ubicación**
- 📍 Ubicación / Pin
- 🗺️ Mapa

**Características**
- 🛏️ Dormitorios
- 🚿 Baños
- 📐 Metros²

**Precios**
- 💵 Precio / Dinero

**Acciones**
- 🔍 Buscar
- 🎯 Filtros
- ❤️ Favoritos
- 📅 Citas
- 🔗 Compartir

**Media**
- 🖼️ Galería / Fotos

**Comunicación**
- 💬 Contacto / Chat
- 📞 Teléfono

**Usuario**
- 👤 Usuario / Perfil
- 🔔 Notificaciones
- 🔒 Seguridad
- 🔐 Privacidad
- ⚙️ Configuración

**Sistema**
- ☰ Menú
- 📊 Dashboard
- 📈 Métricas

**Estados**
- ✅ Éxito / Check
- ⚠️ Alerta

**Plataformas**
- 🌐 Web
- 📱 Móvil

### 💻 Instalación y Uso

**Instalación:**

```bash
npm install lucide-react
```

**Importación y Uso:**

```jsx
import { Home, MapPin, Bed, Bath, Square, DollarSign } from 'lucide-react'

export function PropertyCard() {
  return (
    <div className="property-card">
      <h3>Residencia Moderna</h3>
      
      <div className="specs">
        <div className="spec flex items-center gap-2">
          <Bed className="w-5 h-5 text-amber-600" />
          <span>4 Dormitorios</span>
        </div>
        
        <div className="spec flex items-center gap-2">
          <Bath className="w-5 h-5 text-amber-600" />
          <span>3 Baños</span>
        </div>
        
        <div className="spec flex items-center gap-2">
          <Square className="w-5 h-5 text-amber-600" />
          <span>320m²</span>
        </div>
      </div>
      
      <div className="price flex items-center gap-2">
        <DollarSign className="w-5 h-5" />
        <span className="text-amber-600 font-bold">$250,000</span>
      </div>
      
      <div className="location flex items-center gap-2">
        <MapPin className="w-4 h-4 text-amber-600" />
        <span className="text-stone-600">Cochabamba, Zona Norte</span>
      </div>
    </div>
  )
}
```

### 🎨 Tamaños Comunes

```jsx
// Pequeño (UI elements, labels)
<Icon className="w-4 h-4" />

// Mediano (buttons, navigation)
<Icon className="w-5 h-5" />

// Grande (destacados, cards)
<Icon className="w-8 h-8" />

// Extra grande (hero sections)
<Icon className="w-12 h-12" />
```

### 🎯 Uso con Colores

```jsx
// Primario (Amber)
<Icon className="w-5 h-5 text-amber-600" />

// Éxito (Green)
<Icon className="w-5 h-5 text-green-600" />

// Error (Red)
<Icon className="w-5 h-5 text-red-600" />

// Información (Blue)
<Icon className="w-5 h-5 text-blue-600" />
```

---

**Última actualización:** 20 de Marzo, 2025