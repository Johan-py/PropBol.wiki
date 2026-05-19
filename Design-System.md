# 🎨 PROPBOL Design System

Sistema de diseño oficial de PROPBOL.  
Define colores, tipografía, componentes, iconografía y lineamientos visuales para mantener consistencia en toda la plataforma.

---

# 📑 Índice

- [🎯 Objetivo](#-objetivo)
- [🎨 Color Palette](#-color-palette)
- [📝 Typography](#-typography)
- [🧩 Components](#-components)
- [🎯 Icons](#-icons)
- [📐 Layout & Spacing](#-layout--spacing)
- [📱 Responsive Design](#-responsive-design)
- [♿ Accesibilidad](#-accesibilidad)
- [🖼️ Recursos Visuales](#️-recursos-visuales)

---

# 🎯 Objetivo

El Design System de PROPBOL busca:

- Mantener consistencia visual.
- Mejorar accesibilidad y UX.
- Reducir duplicación de componentes.
- Facilitar escalabilidad del frontend.
- Estandarizar patrones UI/UX.
- Centralizar estilos reutilizables.

---

# 🎨 Color Palette

## Paleta Principal

| Elemento | Color | Hex | Tailwind |
|---|---|---|---|
| Primario | 🟠 Amber | `#D97706` | `amber-600` |
| Texto Principal | ⬛ Stone 900 | `#292524` | `stone-900` |
| Texto Secundario | 🟤 Stone 600 | `#78716c` | `stone-600` |
| Bordes | ⬜ Stone 100 | `#f5f5f4` | `stone-100` |
| Surface | ⚪ White | `#ffffff` | `white` |

---

## Colores Semánticos

| Tipo | Color | Hex |
|---|---|---|
| Success | 🟢 Green | `#10b981` |
| Error | 🔴 Red | `#ef4444` |
| Info | 🔵 Blue | `#3b82f6` |
| Warning | 🟡 Yellow | `#f59e0b` |

---

## Principios

- WCAG AA
- Contraste mínimo 4.5:1
- Consistencia entre pantallas
- Minimalismo visual
- Paleta reducida y mantenible

---

## Configuración Tailwind

```ts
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

---

## Uso recomendado

### Botones

```jsx
bg-amber-600 text-white hover:bg-amber-700
```

---

### Cards

```jsx
bg-white border border-stone-100 shadow-sm
```

---

### Inputs

```jsx
border-stone-200 focus:border-amber-600
```

---

### Textos

```jsx
text-stone-900
text-stone-600
text-amber-600
```

---

# 📝 Typography

## Familias

| Fuente | Uso |
|---|---|
| Montserrat | Títulos |
| Inter | Body text |

---

## Configuración

```tsx
// next/font/google

import { Montserrat, Inter } from 'next/font/google'

export const montserrat = Montserrat({
  subsets: ['latin'],
  weight: ['700']
})

export const inter = Inter({
  subsets: ['latin'],
  weight: ['400', '500']
})
```

---

# Escala Tipográfica

## Headings

| Nivel | Tamaño | Peso |
|---|---|---|
| H1 | 36px | 700 |
| H2 | 30px | 700 |
| H3 | 20px | 700 |

---

## Body

| Tipo | Tamaño |
|---|---|
| Paragraph | 16px |
| Small | 14px |

---

## Clases Tailwind

```jsx
text-4xl font-bold
text-3xl font-bold
text-xl font-bold
text-base leading-relaxed
text-sm
```

---

# 🧩 Components

## Filosofía

Todos los componentes deben:

- ser reutilizables
- desacoplados
- accesibles
- tipados
- responsive
- consistentes

---

# Buttons

## Variantes

| Variante | Clase |
|---|---|
| Primary | `bg-amber-600 text-white` |
| Secondary | `bg-stone-200 text-stone-900` |
| Danger | `bg-red-500 text-white` |
| Disabled | `bg-stone-100 text-stone-400` |

---

## Ejemplo

```tsx
<Button variant="primary">
  Guardar
</Button>
```

---

# Cards

## Estructura

```txt
Imagen
→ Badge
→ Título
→ Descripción
→ Precio
→ Ubicación
→ Specs
```

---

## Estilos

```jsx
bg-white
rounded-xl
border
shadow-sm
hover:shadow-md
transition
```

---

# Inputs

## Estados

| Estado | Clase |
|---|---|
| Default | `border-stone-200` |
| Focus | `border-amber-600` |
| Error | `border-red-500` |

---

# Toasts

## Tipos

- success
- error
- info
- warning

---

# Drawers

## Uso

- filtros
- navegación mobile
- sidebars

---

# Modals

## Estructura

```txt
Header
→ Body
→ Actions
```

---

# Tooltips

## Uso

Hover contextual.

---

# Accordions

## Uso

FAQs y contenido colapsable.

---

# Property Grid

## Responsive

| Breakpoint | Columnas |
|---|---|
| Mobile | 1 |
| Tablet | 2 |
| Desktop | 3 |

---

# 🎯 Icons

## Librería Oficial

```bash
lucide-react
```

---

## Instalación

```bash
npm install lucide-react
```

---

## Categorías

### Propiedades

- Home
- Building

---

### Ubicación

- MapPin
- Map

---

### Características

- Bed
- Bath
- Square

---

### Acciones

- Search
- Heart
- Share
- Filter

---

### Usuario

- User
- Bell
- Shield
- Settings

---

## Tamaños

| Tamaño | Clase |
|---|---|
| Small | `w-4 h-4` |
| Medium | `w-5 h-5` |
| Large | `w-8 h-8` |
| XL | `w-12 h-12` |

---

## Colores

```jsx
text-amber-600
text-green-600
text-red-600
text-blue-600
```

---

# 📐 Layout & Spacing

## Sistema de Espaciado

Basado en múltiplos de 4.

| Clase | Valor |
|---|---|
| p-1 | 4px |
| p-2 | 8px |
| p-4 | 16px |
| p-6 | 24px |
| p-8 | 32px |

---

## Border Radius

| Clase | Valor |
|---|---|
| rounded-md | 6px |
| rounded-lg | 8px |
| rounded-xl | 12px |
| rounded-2xl | 16px |

---

## Sombras

| Clase | Uso |
|---|---|
| shadow-sm | Cards |
| shadow-md | Hover |
| shadow-lg | Modals |

---

# 📱 Responsive Design

## Breakpoints

| Breakpoint | Tamaño |
|---|---|
| sm | 640px |
| md | 768px |
| lg | 1024px |
| xl | 1280px |

---

## Reglas

- Mobile First
- Sidebar → Drawer en mobile
- Grid adaptable
- Touch-friendly
- Bottom Sheets en móvil

---

# ♿ Accesibilidad

## Reglas

- WCAG AA
- Navegación por teclado
- Focus visible
- aria-labels
- Contraste correcto
- Inputs accesibles

---

## Estados Focus

```jsx
focus:outline-none
focus:ring-2
focus:ring-amber-200
```

---

# 🖼️ Recursos Visuales

---

# 🏠 Homepage

<img width="1909" height="950" alt="screenshot-2026-05-18_23:05:24" src="https://github.com/user-attachments/assets/575d20e6-c667-4566-8090-1e04cfa99a0f" />

---

# 🏘️ Publicaciones

<img width="1909" height="939" alt="screenshot-2026-05-18_23:05:38" src="https://github.com/user-attachments/assets/c30f7e52-3510-4fe6-8eae-e67b5739387b" />

---

# 📰 Blogs

<img width="1903" height="945" alt="screenshot-2026-05-18_23:05:44" src="https://github.com/user-attachments/assets/d636d090-adde-41e9-a543-8c56d2ce36e5" />

---

# ✅ Reglas Finales del Design System

## Todo componente nuevo debe:

- usar Tailwind
- seguir esta paleta
- respetar tipografía oficial
- ser responsive
- ser accesible
- reutilizar componentes existentes
- evitar inline styles
- mantener consistencia visual

---

# 🚀 Objetivo Final

El Design System debe permitir:

- construir features rápido
- mantener consistencia
- mejorar UX
- reducir deuda técnica
- escalar frontend sin caos visual

---