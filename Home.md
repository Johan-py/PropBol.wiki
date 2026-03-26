Welcome to the IND-OMEGA wiki!
# 🏠 PROPBOL - Diseño de sistema & Arquitectura


Bienvenido al Wiki de PROPBOL. Aquí encontrarás toda la documentación técnica y de diseño necesaria para entender y contribuir al proyecto.

---

## 📚 Documentación Disponible

### 📋 *[Planning](Planning)*
Planificación del proyecto y gestión de sprints.
- *Épicas* - Características principales del proyecto
- *Sprints* - Distribución de trabajo (Sprint 1, 2, 3)
- *User Stories* - Historias de usuario detalladas
- *Roadmap* - Cronograma del proyecto
- *Milestones* - Hitos importantes

### 🎨 *[Design System](Design-System)*
Paleta de colores, tipografía, componentes y tokens de diseño.
- [Color Palette](Color-Palette) - Colores del portal
- [Typography](Typography) - Escala tipográfica
- [Components](Components) - Componentes reutilizables
- [Icons](Icons-Iconography) - Librería de iconografía

### 📊 *[Diagrams](Diagrams)*
Diagramas del sistema y visualizaciones arquitectónicas.
- *UML Diagram* - Modelo de datos y clases
- *Architecture Diagram* - Flujo de datos
- *Database Schema* - Estructura de la base de datos
- *Wireframes* - Diseño de interfaz

### 🏗️ *[Architecture Decisions](Architecture-Decisions)*
Decisiones técnicas y justificación de tecnologías seleccionadas.
- *Stack Técnico* - Tecnologías seleccionadas
- *Design Patterns* - Patrones utilizados
- *Security* - Estrategia de seguridad
- *Performance* - Optimizaciones implementadas
- *Scalability* - Consideraciones de escalabilidad

### 📈 *(Roadmap)*
Plan de desarrollo del proyecto a través de los sprints.
- *Sprint 1* - Funcionalidades núcleo
- *Sprint 2* - Mejoras y características adicionales
- *Sprint 3* - Optimización y pulido
- *Post-Launch* - Mejoras futuras

### 💻 *(Stack-Tecnico)*
Arquitectura técnica y herramientas del proyecto.
- *Frontend:* Next.js + TypeScript
- *Styling:* Tailwind CSS
- *Backend:* Next.js API Routes
- *Database:* PostgreSQL (Supabase)
- *ORM:* Prisma
---

## 🌈 Paleta de Colores

### Modo Claro
| Uso | Color | Código |
|-----|-------|--------|
| *Primario (Acentos)* | 🟠 Amber | #D97706 |
| *Títulos* | ⬛ Stone 900 | #292524 |
| *Texto Secundario* | 🟤 Stone 600 | #78716c |
| *Bordes y Fondos* | ⬜ Stone 100 | #f5f5f4 |
| *Superficies (Tarjetas)* | ⚪ White | #ffffff |

*[Ver detalles completos →](Color-Palette)*

---

## 📝 Tipografía

| Nivel | Fuente | Tamaño | Peso | Ejemplo |
|-------|--------|--------|------|---------|
| *H1* | Montserrat | 4xl | Bold | El rápido zorro marrón |
| *H2* | Montserrat | 3xl | Bold | Salta sobre el perro perezoso |
| *H3* | Montserrat | xl | Bold | Visualización de datos |
| *Párrafos* | Inter | base | Regular | Lorem ipsum dolor sit amet... |
| *Small* | Inter | sm | Regular | *Términos y condiciones aplican. |

*[Ver detalles completos →](Typography)*



## 🧩 Componentes Principales

- *Breadcrumbs* - Navegación jerárquica
- *Loading States (Skeletons)* - Estados de carga
- *Property Grid* - Grid responsivo de propiedades
- *Error Pages* - 404 y 500 personalizadas
- *Filters* - Navegación por facetas
- *Modals* - Diálogos de confirmación
- *Drawers* - Menús laterales
- *Toasts* - Notificaciones toast
- *Tooltips* - Ayuda contextual
- *Accordions* - FAQs


---

## 🎨 Iconografía

Utilizamos la librería **[Lucide Icons](https://lucide.dev/)**

*Categorías principales:*
- Propiedades (Casa, Edificio, etc.)
- Ubicación (Mapa, Pin, etc.)
- Características (Dormitorios, Baños, etc.)
- Acciones (Buscar, Filtrar, Favoritos, etc.)
- Usuario (Perfil, Notificaciones, etc.)
- Sistema (Menú, Config, etc.)




## 💻 Stack Técnico

### Frontend

Next.js + TypeScript
├─ Tailwind CSS (Styling)
├─ Prisma (Database ORM)
└─ Lucide Icons (Iconografía)


### Backend

Next.js API Routes
├─ Autenticación (Auth)
├─ Gestión de propiedades
├─ Filtrado y búsqueda
└─ Pagos


### Database

PostgreSQL (Supabase)
├─ Row Level Security (RLS)
├─ Storage integrado (Imágenes)
└─ Escalabilidad automática


### Security

✓ Validación Client-side
✓ Validación Server-side
✓ Row Level Security (RLS)
✓ Encriptación de datos sensibles
✓ Tokens JWT



## 📋 Épicas del Proyecto

El proyecto se desarrolla en *3 sprints* con las siguientes épicas:

1. *Homepage* - Página principal con búsqueda
2. *Publicar Propiedades* - Formulario y publicación
3. *Comprar/Alquilar* - Búsqueda y filtros
4. *Notificaciones* - 3 canales (App, Email, WhatsApp)
5. *Pagos* - QR y efectivo
6. *Mapas* - OpenStreetMap integrado
7. *Filtros Avanzados* - Búsqueda con facetas
8. *Mi Perfil* - Gestión de usuario
9. *Sign In/Sign Up* - Autenticación

---

## 👥 Roles de Usuario

| Rol | Descripción | Permisos |
|-----|-------------|----------|
| *VISITOR* | Usuario no registrado | Ver propiedades, buscar |
| *USER* | Usuario registrado | Publicar, favoritos, comparar |
| *ADMIN* | Administrador | Gestionar usuarios, contenido |



