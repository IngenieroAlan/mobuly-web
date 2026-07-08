# Design System — CRM SaaS

> **Versión:** 1.0
> **Última actualización:** Julio 2026
> **Stack:** Next.js / React / Tailwind CSS / shadcn-ui / Lucide React / TypeScript
> **Inspiración:** HubSpot, Linear, Vercel Dashboard, Stripe Dashboard, Notion, ClickUp, Salesforce Lightning, GitHub

---

## Tabla de contenidos

1. [Filosofía del diseño](#filosofía-del-diseño)
2. [Principios UX](#principios-ux)
3. [Estilo visual](#estilo-visual)
4. [Paleta de colores](#paleta-de-colores)
5. [Tipografía](#tipografía)
6. [Espaciados](#espaciados)
7. [Bordes](#bordes)
8. [Sombras](#sombras)
9. [Componentes](#componentes)
10. [Tablas](#tablas)
11. [Layout](#layout)
12. [Iconografía](#iconografía)
13. [Animaciones](#animaciones)
14. [Responsive](#responsive)
15. [Accesibilidad](#accesibilidad)
16. [Qué hacer](#qué-hacer)
17. [Qué evitar](#qué-evitar)
18. [Checklist de validación](#checklist-de-validación)

---

## Filosofía del diseño

Nuestro CRM debe sentirse **rápido, predecible y profesional**. Cada píxel debe tener un propósito.

### Principios rectores

| Principio | Explicación |
|---|---|
| **No friction** | El usuario nunca debe preguntarse "¿qué hago ahora?". La interfaz debe guiar. |
| **Data first** | Los datos son el centro de todo. Las pantallas deben mostrar información sin ruido visual. |
| **Consistencia radical** | Un botón primario se ve igual en cada rincón del producto. No hay excepciones. |
| **Progressive disclosure** | Muestra lo esencial primero. Lo avanzado solo cuando se necesita. |
| **Dark-first** | El tema oscuro no es un afterthought. Es el punto de partida. |
| **Rendimiento visual** | La UI debe sentirse instantánea. Skeleton loading, transiciones fluidas, sin parpadeos. |

---

## Principios UX

### 1. Simplicidad

- Elimina toda opción que no sea necesaria en el contexto actual.
- Una pantalla debe tener una sola acción primaria.
- Prefiere 3 pasos claros sobre 1 paso complejo.

### 2. Claridad

- Cada elemento debe tener un propósito evidente.
- Los labels deben ser descriptivos y consistentes.
- Los mensajes de error deben decir qué pasó y cómo solucionarlo.
- Los botones deben empezar con un verbo de acción: "Crear contacto", no "Contacto".

### 3. Consistencia

- Mismos patrones en todas las pantallas.
- Tablas siempre con el mismo estilo.
- Diálogos siempre con la misma estructura (título, contenido, acciones).
- Formularios siempre con labels flotantes o top-aligned (nunca mezclar).

### 4. Feedback visual

- Toda acción del usuario debe tener respuesta inmediata: hover, click, loading, success, error.
- Usar colores semánticos de forma predecible: rojo = error, verde = éxito, amarillo = warning.

### 5. Accesibilidad

- WCAG 2.2 AA como mínimo (objetivo AAA donde sea práctico).
- Navegación por teclado completa.
- Roles ARIA correctos.
- Contraste suficiente en todos los temas.

### 6. Facilidad de aprendizaje

- Un nuevo usuario debe completar su primera tarea sin ayuda en < 60 segundos.
- El onboarding debe destacar las 3 acciones principales del módulo.
- Tooltips informativos en iconos sin label.

---

## Estilo visual

### Semi Flat Design

- Sombras sutiles (pocas capas de elevación).
- Gradientes solo en elementos decorativos o gráficos.
- Botones sin gradiente, con colores sólidos y hover state.

### Material Design evolucionado

- Elevación controlada (ver tabla de sombras).
- Cards con bordes redondeados.
- Motion con propósito.

### Card Based UI

- Todo el contenido vive dentro de cards.
- Las cards no compiten entre sí: misma elevación y radio.

### Master Detail Layout

- Lista a la izquierda, detalle a la derecha.
- La selección de un item actualiza el detalle sin recargar.
- Mantener scroll position al volver.

### Dashboard Layout

- Primera vista del usuario: KPIs arriba, tablas abajo.
- KPIs en cards compactas.
- Charts integrados en cards.

### Minimalismo

- Sin decoración innecesaria.
- Sin líneas divisorias donde el espacio en blanco ya separa.
- Sin bordes en cards por defecto (solo se ven por la elevación).

### Espacio en blanco

- Espaciado generoso entre cards (24-32px).
- Padding interno de cards: 24px.
- Altura de línea amplia para mejorar legibilidad.

### Jerarquía visual

- Tamaño, peso y color definen jerarquía (no decoración).
- Cada nivel de información debe ser visualmente distinguible sin esfuerzo.

---

## Paleta de colores

### Colores base (modo oscuro)

| Token | HEX | Uso |
|---|---|---|
| `--background` | `#0A0A0B` | Fondo general de la app |
| `--surface` | `#18181B` | Cards, sidebars, dropdowns |
| `--surface-elevated` | `#1F1F23` | Modales, drawers, popovers |
| `--surface-hover` | `#27272A` | Hover sobre cards o filas |
| `--border` | `#2D2D32` | Bordes de inputs, tablas, separadores |
| `--border-light` | `#3F3F46` | Bordes en hover, focus |

### Colores semánticos

| Token | HEX | Uso |
|---|---|---|
| `--primary` | `#6366F1` (Indigo 500) | Botones primarios, links, estados activos |
| `--primary-hover` | `#818CF8` (Indigo 400) | Hover de elementos primarios |
| `--primary-muted` | `#1E1B4B` (Indigo 950) | Background de badges/alertas primarios |
| `--secondary` | `#A1A1AA` (Zinc 400) | Botones secundarios, texto secundario |
| `--secondary-hover` | `#D4D4D8` (Zinc 300) | Hover de elementos secundarios |
| `--success` | `#22C55E` (Green 500) | Estados completados, activos, confirmaciones |
| `--success-muted` | `#052E16` (Green 950) | Background de badges success |
| `--warning` | `#F59E0B` (Amber 500) | Estados pendientes, warnings, atención |
| `--warning-muted` | `#451A03` (Amber 950) | Background de badges warning |
| `--error` | `#EF4444` (Red 500) | Errores, estados fallidos, acciones destructivas |
| `--error-muted` | `#450A0A` (Red 950) | Background de badges error |
| `--info` | `#3B82F6` (Blue 500) | Información, notificaciones neutrales |
| `--info-muted` | `#172554` (Blue 950) | Background de badges info |

### Texto

| Token | HEX | Uso |
|---|---|---|
| `--text-primary` | `#FAFAFA` (Zinc 50) | Títulos, contenido principal |
| `--text-secondary` | `#A1A1AA` (Zinc 400) | Subtítulos, metadata, descripciones |
| `--text-tertiary` | `#71717A` (Zinc 500) | Placeholders, disabled text |
| `--text-inverse` | `#0A0A0B` | Texto sobre fondos de color (botones primarios) |

### Colores base (modo claro)

| Token | HEX |
|---|---|
| `--background` | `#FAFAFA` |
| `--surface` | `#FFFFFF` |
| `--surface-elevated` | `#FFFFFF` |
| `--surface-hover` | `#F4F4F5` |
| `--border` | `#E4E4E7` |
| `--border-light` | `#D4D4D8` |
| `--text-primary` | `#18181B` |
| `--text-secondary` | `#71717A` |
| `--text-tertiary` | `#A1A1AA` |

### Cuándo usar cada color

| Situación | Color |
|---|---|
| Botón de acción principal | `--primary` |
| Botón destructivo | `--error` |
| Link en texto | `--primary` |
| Badge "Activo" | `--success` |
| Badge "Pendiente" | `--warning` |
| Badge "Error" | `--error` |
| Badge informativo | `--info` |
| Fondo de tabla (zebra) | Alternar `--surface` y `--surface-hover` |
| Input focus ring | `--primary` con 30% de opacidad |
| Divider | `--border` |

### Gradientes permitidos

Solo en contextos específicos:

```css
/* Badge de estado "En vivo" o similar */
background: linear-gradient(135deg, #6366F1, #8B5CF6);

/* Hero / branding */
background: linear-gradient(135deg, #6366F1, #EC4899);
```

---

## Tipografía

### Familia tipográfica

```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

Para código mono:

```css
font-family: 'JetBrains Mono', 'Fira Code', monospace;
```

### Escala tipográfica

| Token | Tamaño | Line Height | Weight | Uso |
|---|---|---|---|---|
| `text-xs` | 12px | 16px | 400 / 500 | Captions, metadata, badges |
| `text-sm` | 14px | 20px | 400 / 500 | Body, descripciones, tabla celdas |
| `text-base` | 16px | 24px | 400 / 500 | Párrafos, body principal |
| `text-lg` | 18px | 28px | 500 / 600 | Subtítulos, lead text |
| `text-xl` | 20px | 28px | 600 | Títulos de sección |
| `text-2xl` | 24px | 32px | 600 / 700 | Títulos de card |
| `text-3xl` | 30px | 36px | 700 | Títulos de página |
| `text-4xl` | 36px | 44px | 700 / 800 | Page hero / dashboard titles |

### Pesos

| Weight | Uso |
|---|---|
| 400 (Regular) | Body, párrafos, labels |
| 500 (Medium) | Input text, botones, tablas |
| 600 (Semi Bold) | Subtítulos, sidebar items activos |
| 700 (Bold) | Títulos, headers de tabla |
| 800 (Extra Bold) | Números grandes, KPIs |

### Reglas tipográficas

- Títulos de página: `text-3xl font-bold text-[--text-primary]`
- Títulos de card: `text-2xl font-semibold text-[--text-primary]`
- Subtítulos: `text-lg font-medium text-[--text-secondary]`
- Body: `text-sm font-normal text-[--text-primary]`
- Metadata: `text-xs font-normal text-[--text-tertiary]`
- Links: `text-sm font-medium text-[--primary] hover:text-[--primary-hover]`

---

## Espaciados

Sistema basado en múltiplos de 4px (unidad base: `4px`).

### Escala

| Token | px | Rem |
|---|---|---|
| `space-1` | 4px | 0.25rem |
| `space-2` | 8px | 0.5rem |
| `space-3` | 12px | 0.75rem |
| `space-4` | 16px | 1rem |
| `space-5` | 20px | 1.25rem |
| `space-6` | 24px | 1.5rem |
| `space-8` | 32px | 2rem |
| `space-10` | 40px | 2.5rem |
| `space-12` | 48px | 3rem |
| `space-16` | 64px | 4rem |
| `space-20` | 80px | 5rem |
| `space-24` | 96px | 6rem |

### Reglas de espaciado

| Contexto | Espaciado |
|---|---|
| Padding interno de card | `space-6` (24px) |
| Gap entre cards | `space-6` (24px) |
| Gap entre secciones | `space-8` (32px) |
| Padding de página | `space-6` (24px) desktop, `space-4` mobile |
| Gap entre inputs en formulario | `space-4` (16px) |
| Padding de input | `space-3` (12px) horizontal, `space-2` (8px) vertical |
| Gap entre icono y texto en botón | `space-2` (8px) |
| Gap entre celdas de tabla | `space-4` (16px) |
| Padding de tabla celdas | `space-3` (12px) vertical, `space-4` (16px) horizontal |
| Gap sidebar-contenido | `space-0` (sidebar ocupa espacio fijo) |

---

## Bordes

### Border Radius

| Token | Valor | Uso |
|---|---|---|
| `radius-sm` | 4px | Inputs, badges, pequeños elementos |
| `radius-md` | 8px | Cards, botones, modales |
| `radius-lg` | 12px | Modales grandes, drawers |
| `radius-xl` | 16px | Paneles laterales |
| `radius-full` | 9999px | Avatares, pills, switches |

### Border Width

| Token | Valor | Uso |
|---|---|---|
| `border-default` | 1px | Bordes estándar |
| `border-focus` | 2px | Focus ring de inputs |

### Border Colors

- Inputs, cards, tablas: `--border`
- Hover / Focus: `--border-light` (input hover) y `--primary` (focus ring)
- Separadores: `--border`

---

## Sombras

### Elevación

| Nivel | Token | Uso |
|---|---|---|
| 0 | `shadow-none` | Cards planas, elementos sin elevación |
| 1 | `shadow-sm` | Cards por defecto, inputs |
| 2 | `shadow-md` | Sidebar, navbar, dropdowns |
| 3 | `shadow-lg` | Modales, drawers, popovers |
| 4 | `shadow-xl` | Toasts, tooltips, elementos flotantes |

### Valores dark mode

```css
/* Elevación 1 */
box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.3);

/* Elevación 2 */
box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.4);

/* Elevación 3 */
box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.5), 0 4px 6px -4px rgb(0 0 0 / 0.4);

/* Elevación 4 */
box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.6), 0 8px 10px -6px rgb(0 0 0 / 0.5);
```

### Valores light mode

```css
/* Elevación 1 */
box-shadow: 0 1px 2px 0 rgb(0 0 0 / 0.05);

/* Elevación 2 */
box-shadow: 0 4px 6px -1px rgb(0 0 0 / 0.08);

/* Elevación 3 */
box-shadow: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.05);

/* Elevación 4 */
box-shadow: 0 20px 25px -5px rgb(0 0 0 / 0.12), 0 8px 10px -6px rgb(0 0 0 / 0.06);
```

---

## Componentes

### Buttons

#### Variantes

| Variante | Background | Texto | Hover | Active / Disabled |
|---|---|---|---|---|
| **Primary** | `--primary` | `--text-inverse` | `--primary-hover` | 80% opacidad disabled |
| **Secondary** | transparent | `--text-secondary` | `--surface-hover` | `--text-tertiary` disabled |
| **Destructive** | `--error` | white | `#DC2626` | 80% opacidad disabled |
| **Outline** | transparent | `--text-primary` + border `--border` | `--surface-hover` | `--text-tertiary` disabled |
| **Ghost** | transparent | `--text-secondary` | `--surface-hover` | `--text-tertiary` disabled |
| **Link** | transparent | `--primary` | `--primary-hover` + underline | `--text-tertiary` disabled |

#### Tamaños

| Size | Padding | Font | Icon size |
|---|---|---|---|
| `sm` | `px-3 py-1.5` | `text-xs` | 14px |
| `md` | `px-4 py-2` | `text-sm` | 16px |
| `lg` | `px-6 py-2.5` | `text-base` | 18px |
| `icon-sm` | `p-1.5` | — | 16px |
| `icon-md` | `p-2` | — | 18px |

#### Estados

- **Default**: color sólido según variante
- **Hover**: variante +1 de brillo (o `--surface-hover`)
- **Active/Pressed**: escala al 97% + darken 5%
- **Focus**: ring de 2px `--primary` con 30% opacidad
- **Loading**: spinner en lugar de icono, botón deshabilitado
- **Disabled**: opacidad 50%, sin hover, sin pointer events

#### Comportamiento

- Los botones con icono deben mostrar el icono a la izquierda (excepto chevron en dropdowns que va a la derecha).
- Botones "icon-only" deben tener tooltip descriptivo.

---

### Inputs

#### Apariencia

```jsx
// Input estándar
<Input
  label="Email"
  placeholder="user@example.com"
  startContent={<MailIcon />}
/>
```

- Background: `--surface`
- Border: 1px solid `--border`
- Border radius: `radius-sm` (4px)
- Text: `text-sm font-medium`
- Placeholder: `--text-tertiary`
- Label: `text-sm font-medium text-[--text-secondary]` (arriba del input)
- Padding: `px-3 py-2` (12px horizontal, 8px vertical)

#### Estados

| Estado | Apariencia |
|---|---|
| **Default** | Borde `--border`, fondo `--surface` |
| **Hover** | Borde `--border-light` |
| **Focus** | Borde `--primary`, ring exterior 2px `--primary` al 30% |
| **Filled** | Igual que default, texto en `--text-primary` |
| **Error** | Borde `--error`, mensaje de error abajo |
| **Disabled** | Opacidad 50%, cursor not-allowed, sin hover |
| **Read only** | Sin borde visible, fondo ligeramente distinto |

#### Comportamiento

- El label nunca desaparece (siempre visible arriba).
- Mensaje de error debajo del input (no tooltip).
- Carácter de `*` rojo en label si es requerido.
- Los iconos dentro del input deben ser `--text-tertiary` por defecto, `--text-secondary` en focus.

---

### Select

- Misma apariencia que Input.
- Chevron a la derecha usando `ChevronDown` de Lucide.
- Dropdown con `--surface-elevated`, elevación 3, `radius-md`.
- Items del dropdown con hover `--surface-hover`.
- Item seleccionado con checkmark y `--primary`.
- Altura máxima del dropdown: 280px, con scroll.

---

### Checkbox

| Estado | Apariencia |
|---|---|
| **Unchecked** | Cuadrado 18x18, borde `--border`, fondo transparente, `radius-sm` |
| **Checked** | Fondo `--primary`, checkmark blanco |
| **Indeterminate** | Fondo `--primary`, línea horizontal blanca |
| **Hover** | Borde `--border-light` + ring sutil |
| **Disabled** | Opacidad 50% |
| **Error** | Borde `--error` |

- Label a la derecha con `text-sm font-medium text-[--text-primary]`.
- Espaciado mínimo: 8px entre checkbox y label.

---

### Switch

- Track: 36px x 20px, `radius-full`.
- Thumb: 16px x 16px, blanco, `radius-full`.
- **Off**: track `--border`, thumb left.
- **On**: track `--primary`, thumb right.
- **Hover**: ring exterior sutil.
- **Disabled**: opacidad 50%.

---

### Tables

(Veáse sección específica [Tablas](#tablas)).

---

### Cards

```jsx
<Card>
  <CardHeader>
    <CardTitle>Título</CardTitle>
    <CardDescription>Descripción opcional</CardDescription>
  </CardHeader>
  <CardContent>
    {/* contenido */}
  </CardContent>
</Card>
```

| Propiedad | Valor |
|---|---|
| Background | `--surface` |
| Border radius | `radius-md` (8px) |
| Shadow | Elevación 1 (`shadow-sm`) |
| Padding interno | `space-6` (24px) |
| Gap header-content | `space-4` (16px) |
| Gap content-actions | `space-6` (24px) |

- Cards que contienen tablas: padding 0 en content (la tabla ocupa todo el ancho).
- Cards clickeables: cursor pointer, hover con elevación +1 y borde sutil.
- Cards con KPI: título arriba, número grande en el centro, trend abajo.

---

### Sidebar

#### Apariencia

- Fondo: `--surface`
- Ancho: 260px (colapsada: 64px)
- Borde derecho: 1px solid `--border`
- Elevación: 2 (`shadow-md`)

#### Elementos

| Elemento | Especificación |
|---|---|
| Logo / Branding | Arriba, padding `space-6`, altura 40px |
| Nav items | `text-sm font-medium`, padding `px-3 py-2`, gap `space-1` |
| Iconos en nav | 20x20, `--text-tertiary` (activo: `--primary`) |
| Nav item activo | Background `--primary-muted`, color `--primary` |
| Nav item hover | Background `--surface-hover` |
| Sección/Group | `text-xs font-semibold text-[--text-tertiary] uppercase tracking-wider`, padding top `space-4` |
| User menu | Abajo, border top `--border`, padding `space-4` |

#### Comportamiento

- En desktop: siempre visible.
- En tablet: colapsable (iconos solamente) o toggle con hamburger.
- En mobile: overlay drawer (elevación 4).
- Transición: 200ms ease-in-out.
- Scroll interno si es necesario (overflow-y auto).

---

### Navbar (Topbar)

#### Apariencia

- Fondo: `--background` (transparente, se mezcla con la página)
- Altura: 56px (14 * 4)
- Borde inferior: 1px solid `--border`
- Padding: `space-4` (16px) horizontal

#### Elementos (de izquierda a derecha)

1. Breadcrumb (ver sección)
2. Espacio flexible
3. Global search (Command + K)
4. Notifications bell
5. Avatar / User dropdown

---

### Dialogs (Modales)

```jsx
<Dialog>
  <DialogTrigger>...</DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Título</DialogTitle>
      <DialogDescription>Descripción opcional</DialogDescription>
    </DialogHeader>
    {/* contenido */}
    <DialogFooter>
      <Button variant="outline">Cancel</Button>
      <Button>Confirm</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

| Propiedad | Valor |
|---|---|
| Overlay background | `rgb(0 0 0 / 60%)` |
| Content background | `--surface-elevated` |
| Border radius | `radius-lg` (12px) |
| Elevación | 3 (`shadow-lg`) |
| Ancho por defecto | `max-w-lg` (512px) |
| Padding content | `space-6` (24px) |
| Close button | Arriba derecha, ghost, icon-only |

#### Tamaños

| Size | max-width |
|---|---|
| `sm` | 384px |
| `md` | 512px |
| `lg` | 640px |
| `xl` | 800px |
| `full` | 100vw - 64px |

#### Comportamiento

- Animación entrada: fade + scale (0.95 → 1), duración 200ms.
- Animación salida: fade + scale (1 → 0.95), duración 150ms.
- Cerrar con: click fuera, ESC, close button.
- Scroll interno si contenido excede altura.
- Focus trap activo.
- Label en botón de confirmación debe ser específico: "Eliminar contacto", no "Confirmar".

---

### Drawer

#### Apariencia

- Fondo: `--surface-elevated`
- Ancho: 480px (por defecto), 640px (wide)
- Overlay: `rgb(0 0 0 / 50%)`
- Elevación: 4 (`shadow-xl`)

#### Comportamiento

- Animación: slide desde la derecha, 250ms ease-out.
- Header con título y close button.
- Footer sticky con acciones.
- Scroll interno en el contenido.

---

### Tabs

```jsx
<Tabs defaultValue="overview">
  <TabsList>
    <TabsTrigger value="overview">Overview</TabsTrigger>
    <TabsTrigger value="details">Details</TabsTrigger>
    <TabsTrigger value="activity">Activity</TabsTrigger>
  </TabsList>
  <TabsContent value="overview">...</TabsContent>
</Tabs>
```

| Propiedad | Valor |
|---|---|
| TabsList background | `--surface` |
| TabsTrigger active | `--primary` text + underline o indicator |
| TabsTrigger inactive | `--text-secondary`, hover `--text-primary` |
| Indicator | Línea inferior de 2px, `--primary` |
| Gap entre tabs | `space-6` (24px) |
| Padding tabs | `py-2 px-1` |

---

### Badges

| Variante | Background | Texto |
|---|---|---|
| `default` | `--surface-hover` | `--text-secondary` |
| `primary` | `--primary-muted` | `--primary` |
| `success` | `--success-muted` | `--success` |
| `warning` | `--warning-muted` | `--warning` |
| `error` | `--error-muted` | `--error` |
| `info` | `--info-muted` | `--info` |
| `outline` | transparent | `--text-secondary` + border `--border` |

- Padding: `px-2 py-0.5`
- Font: `text-xs font-medium`
- Border radius: `radius-sm` (4px)
- Badges con dot (status indicator): dot de 8px a la izquierda del texto.

---

### Avatars

| Size | Dimensión | Font |
|---|---|---|
| `sm` | 24px | `text-xs` |
| `md` | 32px | `text-sm` |
| `lg` | 40px | `text-base` |
| `xl` | 48px | `text-lg` |

- Border radius: `radius-full`
- Fallback: iniciales centradas con background `--primary-muted` y color `--primary`.
- Avatar group: overlap de -8px, border 2px `--surface`.

---

### Tooltips

- Aparecen en hover o focus.
- Delay de entrada: 500ms (para no molestar).
- Delay de salida: 100ms.
- Background: `--surface-elevated`, texto `--text-primary`.
- Elevación: 4 (`shadow-xl`).
- Font: `text-xs`.
- Max-width: 200px.
- Sidebar icon items sin label deben tener tooltip.

---

### Dropdown

```jsx
<DropdownMenu>
  <DropdownMenuTrigger>
    <Button variant="ghost" size="icon">
      <MoreHorizontal />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent>
    <DropdownMenuItem>Edit</DropdownMenuItem>
    <DropdownMenuItem>Duplicate</DropdownMenuItem>
    <DropdownMenuSeparator />
    <DropdownMenuItem variant="destructive">Delete</DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

| Propiedad | Valor |
|---|---|
| Background | `--surface-elevated` |
| Border radius | `radius-md` |
| Elevación | 3 (`shadow-lg`) |
| Item padding | `px-3 py-2` |
| Item font | `text-sm` |
| Item icon | 16px, `--text-tertiary` |
| Item hover | `--surface-hover` |
| Item destructive | Texto `--error`, sin icon hover especial |
| Separator | 1px `--border`, my-1 |
| Max height | 320px (con scroll si excede) |

---

### Pagination

```jsx
<Pagination>
  <PaginationContent>
    <PaginationItem>
      <PaginationPrevious />
    </PaginationItem>
    <PaginationItem>
      <PaginationLink isActive>1</PaginationLink>
    </PaginationItem>
    <PaginationItem>
      <PaginationLink>2</PaginationLink>
    </PaginationItem>
    <PaginationItem>
      <PaginationEllipsis />
    </PaginationItem>
    <PaginationItem>
      <PaginationNext />
    </PaginationItem>
  </PaginationContent>
</Pagination>
```

- Página activa: background `--primary`, texto blanco.
- Página inactiva: background transparent, texto `--text-secondary`, hover `--surface-hover`.
- `<` `>`: botones ghost, icon-only.
- Espaciado entre items: `space-1` (4px).
- Mostrar total de resultados al inicio: "Showing 1-10 of 50".

---

### Search (Global Command K)

- Trigger: `⌘K` en Mac, `Ctrl+K` en Windows.
- Modal con input centrado.
- Background overlay `rgb(0 0 0 / 60%)`.
- Resultados debajo del input con grupos.
- Navegación por teclado (arrow up/down, enter).
- Placeholder: "Search contacts, deals, tasks...".

---

### Breadcrumb

```jsx
<Breadcrumb>
  <BreadcrumbList>
    <BreadcrumbItem><BreadcrumbLink href="/">Home</BreadcrumbLink></BreadcrumbItem>
    <BreadcrumbSeparator />
    <BreadcrumbItem><BreadcrumbLink href="/contacts">Contacts</BreadcrumbLink></BreadcrumbItem>
    <BreadcrumbSeparator />
    <BreadcrumbItem><BreadcrumbPage>John Doe</BreadcrumbPage></BreadcrumbItem>
  </BreadcrumbList>
</Breadcrumb>
```

- Separator: `/` usando `ChevronRight` de Lucide (12px).
- Font: `text-sm`.
- Link: `--text-secondary`, hover `--text-primary`.
- Current page: `--text-primary font-medium`.

---

### Empty States

```jsx
<div className="flex flex-col items-center justify-center py-16 text-center">
  <InboxIcon className="mb-4 h-12 w-12 text-[--text-tertiary]" />
  <h3 className="text-lg font-semibold text-[--text-primary]">No deals yet</h3>
  <p className="mt-2 max-w-sm text-sm text-[--text-secondary]">
    Create your first deal to start tracking your sales pipeline.
  </p>
  <Button className="mt-6">
    <Plus className="mr-2 h-4 w-4" />
    Create deal
  </Button>
</div>
```

- Icono grande (48px) en `--text-tertiary`.
- Título: `text-lg font-semibold`.
- Descripción: `text-sm text-[--text-secondary]`, max 400px width.
- CTA button abajo.
- Padding vertical generoso (py-16).

---

### Skeletons

```jsx
// Card skeleton
<div className="space-y-3">
  <Skeleton className="h-4 w-[250px]" />
  <Skeleton className="h-4 w-[200px]" />
  <Skeleton className="h-4 w-[150px]" />
</div>

// Table skeleton
<div className="space-y-2">
  {Array.from({ length: 5 }).map((_, i) => (
    <Skeleton key={i} className="h-12 w-full" />
  ))}
</div>
```

- Background: `--surface-hover` con shimmer animation.
- Animación: `animate-pulse` (Tailwind) o shimmer personalizado.
- No usar skeleton + spinner juntos.
- Los skeletons deben reflejar la estructura real del contenido.

---

### Toast

```jsx
toast({
  title: "Contact created",
  description: "John Doe has been added to your contacts.",
  variant: "success", // success | error | warning | info | default
})
```

| Propiedad | Valor |
|---|---|
| Background | `--surface-elevated` |
| Border radius | `radius-md` |
| Elevación | 4 (`shadow-xl`) |
| Icon | Lucide icon según variante |
| Dismiss | Auto después de 5s o click en close |
| Posición | Bottom-right |
| Stack | Hasta 3 toasts visibles |

---

### Alerts

```jsx
<Alert variant="destructive">
  <AlertCircle className="h-4 w-4" />
  <AlertTitle>Error</AlertTitle>
  <AlertDescription>
    Your session has expired. Please log in again.
  </AlertDescription>
</Alert>
```

| Variante | Border | Icon |
|---|---|---|
| `default` | `--border` + left border `--primary` | `Info` |
| `success` | `--border` + left border `--success` | `CheckCircle2` |
| `warning` | `--border` + left border `--warning` | `AlertTriangle` |
| `destructive` | `--border` + left border `--error` | `AlertCircle` |

- Left border de 4px de ancho.
- Padding: `space-4`.
- Font: `text-sm`.
- No usar alerts para errores de formulario (usar inline validation).

---

### Charts

- Usar **Recharts** o **Tremor** (consistencia con el ecosistema React + Tailwind).
- Paleta de colores para charts:
  - Series: `--primary`, `--success`, `--warning`, `--info`, colores adicionales de la paleta.
  - Grid: `--border`.
  - Tooltip: mismo estilo que tooltips del DS.
  - Sin ejes decorativos cuando no aportan valor.
- Charts dentro de cards con header descriptivo.
- Estados vacíos en charts cuando no hay datos (no mostrar eje vacío).

---

### Forms

#### Estructura estándar

```jsx
<form onSubmit={handleSubmit}>
  <div className="space-y-4">
    <div className="grid grid-cols-2 gap-4">
      <Input label="First name" required />
      <Input label="Last name" required />
    </div>
    <Input label="Email" type="email" required />
    <Select label="Status">
      <SelectItem value="active">Active</SelectItem>
      <SelectItem value="inactive">Inactive</SelectItem>
    </Select>
    <div className="flex items-center gap-2">
      <Checkbox id="terms" />
      <Label htmlFor="terms">I agree to the terms</Label>
    </div>
    <div className="flex justify-end gap-3 pt-4">
      <Button type="button" variant="outline">Cancel</Button>
      <Button type="submit">Save changes</Button>
    </div>
  </div>
</form>
```

#### Reglas

- Labels siempre visibles (top-aligned).
- Required fields: asterisco rojo (`*`) en el label.
- Mensajes de error debajo del campo.
- Submit button alineado a la derecha.
- Deshabilitar submit button mientras se envía (loading state).

#### Layout de formularios

| Ancho de contenedor | Columnas |
|---|---|
| < 480px | 1 columna |
| 480px - 768px | 1-2 columnas |
| > 768px | 2 columnas |

- Campos relacionados (nombre/apellido) siempre juntos en la misma fila.

---

## Tablas

Las tablas son el componente más crítico del CRM. Deben ser consistentes en absolutamente todas las pantallas.

### Estructura base

```tsx
interface Column<T> {
  key: string
  header: string
  render?: (item: T) => React.ReactNode
  sortable?: boolean
  align?: 'left' | 'center' | 'right'
  width?: string
  sticky?: 'left' | 'right'
}
```

### Apariencia

| Propiedad | Valor |
|---|---|
| Header background | `--surface` |
| Header text | `text-xs font-semibold text-[--text-tertiary] uppercase tracking-wider` |
| Row background (even) | `--surface` |
| Row background (odd/zebra) | `--surface-hover` (o `--background`) |
| Row hover | `--surface-hover` (si even/odd no usan hover, o un tono más claro) |
| Cell padding | `py-3 px-4` |
| Cell font | `text-sm font-normal text-[--text-primary]` |
| Border bottom | 1px `--border` (solo entre filas) |
| Border radius table | `radius-md` (8px) |
| Sticky header | `position: sticky; top: 0; z-index: 10;` |

### Zebra

Alternar colores de fila mejora la legibilidad en tablas densas:

```css
/* Par */
tr:nth-child(even) { background: var(--surface); }
/* Impar */
tr:nth-child(odd) { background: var(--background); }
```

### Hover

```css
tr:hover { background: var(--surface-hover); }
```

### Sorting

- Indicador visual en el header: flecha arriba/abajo (`ArrowUpDown`, `ArrowUp`, `ArrowDown` de Lucide).
- Clic en header ordena asc → desc → none.
- Columna actualmente ordenada: texto `--text-primary font-semibold`.
- Icono de sort siempre visible pero atenuado cuando no está activo.

### Pagination en tablas

- Debajo de la tabla.
- Misma especificación que [Pagination](#pagination).
- Información adicional: `text-sm text-[--text-secondary]`.

### Acciones (inline)

- Última columna (align right).
- Dropdown con `MoreHorizontal` icon.
- Acciones comunes (según contexto): Edit, Duplicate, Delete, Archive, Share.

### Badges en tablas

Los badges dentro de celdas deben seguir la especificación de [Badges](#badges).
Usar `flex items-center gap-2` cuando badge + texto coexisten en la celda.

### Avatares en tablas

- Avatar + nombre: `flex items-center gap-3`.
- Avatar `sm` (24px) junto al texto.

### Sticky header

- Siempre activo.
- `position: sticky; top: 0; z-index: 10; background: inherit;`
- Borde inferior en sticky para separar del scroll.

### Sticky columns

- Columnas de acciones (derecha) pueden ser sticky si la tabla tiene muchas columnas.
- Solo la primera o última columna pueden ser sticky.

### Orden de columnas (estándar CRM)

1. Checkbox (selección múltiple)
2. Nombre / Título (con avatar si aplica)
3. Estado (badge)
4. Propietario / Asignado a
5. Fecha de creación / modificación
6. Acciones (dropdown)

### Ejemplo completo de tabla

```jsx
<Card className="overflow-hidden">
  <div className="overflow-x-auto">
    <table className="w-full">
      <thead>
        <tr className="border-b border-[--border]">
          <th className="sticky top-0 z-10 bg-[--surface] px-4 py-3 text-left text-xs font-semibold uppercase tracking-wider text-[--text-tertiary]">
            <Checkbox />
          </th>
          <th className="sticky top-0 z-10 bg-[--surface] px-4 py-3 text-left text-xs font-semibold uppercase tracking-wider text-[--text-tertiary] cursor-pointer hover:text-[--text-primary]">
            <span className="flex items-center gap-1">
              Name
              <ArrowUpDown className="h-3 w-3" />
            </span>
          </th>
          <th className="sticky top-0 z-10 bg-[--surface] px-4 py-3 text-left text-xs font-semibold uppercase tracking-wider text-[--text-tertiary]">Status</th>
          <th className="sticky top-0 z-10 bg-[--surface] px-4 py-3 text-left text-xs font-semibold uppercase tracking-wider text-[--text-tertiary]">Owner</th>
          <th className="sticky top-0 z-10 bg-[--surface] px-4 py-3 text-left text-xs font-semibold uppercase tracking-wider text-[--text-tertiary]">Created</th>
          <th className="sticky top-0 z-10 bg-[--surface] px-4 py-3 text-right text-xs font-semibold uppercase tracking-wider text-[--text-tertiary]">Actions</th>
        </tr>
      </thead>
      <tbody>
        {items.map((item) => (
          <tr
            key={item.id}
            className="border-b border-[--border] transition-colors hover:bg-[--surface-hover] cursor-pointer"
            onClick={() => onSelect(item)}
          >
            <td className="px-4 py-3 text-sm"><Checkbox /></td>
            <td className="px-4 py-3 text-sm font-medium text-[--text-primary]">
              <div className="flex items-center gap-3">
                <Avatar className="h-6 w-6" />
                {item.name}
              </div>
            </td>
            <td className="px-4 py-3"><Badge variant="success">Active</Badge></td>
            <td className="px-4 py-3 text-sm text-[--text-secondary]">{item.owner}</td>
            <td className="px-4 py-3 text-sm text-[--text-secondary]">{item.createdAt}</td>
            <td className="px-4 py-3 text-right">
              <DropdownMenu>
                <DropdownMenuTrigger asChild>
                  <Button variant="ghost" size="icon-sm">
                    <MoreHorizontal className="h-4 w-4" />
                  </Button>
                </DropdownMenuTrigger>
                <DropdownMenuContent align="end">
                  <DropdownMenuItem>Edit</DropdownMenuItem>
                  <DropdownMenuItem>Duplicate</DropdownMenuItem>
                  <DropdownMenuSeparator />
                  <DropdownMenuItem variant="destructive">Delete</DropdownMenuItem>
                </DropdownMenuContent>
              </DropdownMenu>
            </td>
          </tr>
        ))}
      </tbody>
    </table>
  </div>
  <div className="flex items-center justify-between border-t border-[--border] px-4 py-3">
    <p className="text-sm text-[--text-secondary]">Showing 1-10 of 50</p>
    <Pagination>
      <PaginationContent>
        <PaginationItem><PaginationPrevious /></PaginationItem>
        <PaginationItem><PaginationLink isActive>1</PaginationLink></PaginationItem>
        <PaginationItem><PaginationLink>2</PaginationLink></PaginationItem>
        <PaginationItem><PaginationEllipsis /></PaginationItem>
        <PaginationItem><PaginationNext /></PaginationItem>
      </PaginationContent>
    </Pagination>
  </div>
</Card>
```

---

## Layout

### Estructura general

```
┌──────────┬──────────────────────────────────────────────┐
│          │  Topbar (56px)                                │
│ Sidebar  ├──────────────────────────────────────────────┤
│ (260px)  │                                              │
│          │  Content area                                 │
│          │  (padding: 24px)                             │
│          │                                              │
│          │  ┌───────────┐ ┌───────────┐                │
│          │  │ Card KPI  │ │ Card KPI  │                │
│          │  └───────────┘ └───────────┘                │
│          │                                              │
│          │  ┌──────────────────────────────────────┐    │
│          │  │ Table (full width card)               │    │
│          │  └──────────────────────────────────────┘    │
│          │                                              │
└──────────┴──────────────────────────────────────────────┘
```

### Sidebar

- Ancho fijo: 260px.
- No se superpone al contenido (ocupa su espacio en el layout).
- Sección fija: branding, navegación principal.
- Sección variable: puede tener accesos rápidos o favoritos.
- Perfil de usuario abajo.

### Topbar

- Altura fija: 56px.
- No se superpone.
- Breadcrumb a la izquierda.
- Acciones globales a la derecha.

### Content area

- Padding: `space-6` (24px) en desktop.
- Ancho máximo de contenido: 1440px (centrado).
- Scroll vertical si el contenido excede la altura de la ventana.

### Optional right panel

- Ancho: 400px.
- Borde izquierdo: 1px solid `--border`.
- Contenido: detalle rápido del item seleccionado, actividad reciente, notas.

### Cards

- Distribución en grid usando CSS Grid.
- KPIs: `grid-cols-4` (desktop), `grid-cols-2` (tablet), `grid-cols-1` (mobile).
- Cards de contenido: ancho completo de la columna.

### Grids

```jsx
/* Dashboard KPIs */
<div className="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4">
  <Card>...</Card>
  <Card>...</Card>
  <Card>...</Card>
  <Card>...</Card>
</div>

/* Lista de items */
<div className="grid grid-cols-1 gap-6 md:grid-cols-2 xl:grid-cols-3">
  {/* cards de items */}
</div>
```

### Responsive

| Breakpoint | Layout |
|---|---|
| ≥ 1280px | Sidebar expandida + content |
| 768px - 1279px | Sidebar colapsada (iconos) o toggle |
| < 768px | Sidebar como drawer overlay, contenido full width |

---

## Iconografía

### Lucide React

- **Única librería de iconos permitida**: Lucide React.
- No mezclar con Heroicons, Phosphor, ni ninguna otra.
- Tamaños estándar:
  - Dentro de botones: 16px (sm) / 18px (md) / 20px (lg)
  - Dentro de inputs: 16px
  - Sidebar: 20px
  - Empty states: 48px
  - Badges / pequeños: 14px
  - Avatares de entidad: 32px
- Stroke width: `stroke-[1.5]` (por defecto).
- Color: hereda del texto del contenedor, o explícito según contexto.
- Iconos decorativos (no interactivos): `aria-hidden="true"`.
- No usar íconos de marca (logos) de Lucide para branding real.

### Convenciones de naming

| Concepto | Icono |
|---|---|
| Añadir / Crear | `Plus` |
| Editar | `Pencil` |
| Eliminar | `Trash2` |
| Cerrar | `X` |
| Volver | `ArrowLeft` |
| Menú | `Menu` |
| Más opciones | `MoreHorizontal` |
| Búsqueda | `Search` |
| Notificaciones | `Bell` |
| Configuración | `Settings` |
| Usuario | `User` |
| Compañía | `Building2` |
| Email | `Mail` |
| Teléfono | `Phone` |
| Calendario | `Calendar` |
| Archivo | `FileText` |
| Tag / Etiqueta | `Tag` |
| Pipeline | `GitBranch` |
| Dashboard | `LayoutDashboard` |
| Contactos | `Users` |
| Deals / Negocios | `Briefcase` |
| Tareas | `CheckSquare` |
| Reportes | `BarChart3` |
| Chat | `MessageSquare` |

---

## Animaciones

### Duración

| Contexto | Duración |
|---|---|
| Hover transitions | 150ms |
| Focus transitions | 150ms |
| Dropdown open | 150ms |
| Dialog / Drawer open | 200ms |
| Dialog / Drawer close | 150ms |
| Sidebar collapse | 200ms |
| Accordion | 200ms |
| Page transitions | 250ms |
| Toast in/out | 300ms |

### Easing

```css
/* Default */
transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);

/* Entrada */
transition-timing-function: cubic-bezier(0.16, 1, 0.3, 1);

/* Salida */
transition-timing-function: cubic-bezier(0.4, 0, 1, 1);
```

### Hover

- Botones: cambiar background + box-shadow + opcional transform scale(1.02) para icon buttons.
- Links: cambio de color + opcional underline.
- Cards: elevación +1, opcional border sutil.
- Filas de tabla: background color change.

### Focus

- Todos los elementos interactivos deben tener focus ring visible.
- `outline: none` y `ring-2 ring-[--primary]/30`.

### Transitions

```css
/* Ejemplo global */
*, *::before, *::after {
  transition-property: color, background-color, border-color, text-decoration-color, fill, stroke, opacity, box-shadow, transform, filter, backdrop-filter;
  transition-timing-function: cubic-bezier(0.4, 0, 0.2, 1);
  transition-duration: 150ms;
}
```

### Dialog / Drawer

- Overlay: fade opacity (0 → 0.6) en 200ms.
- Content: scale + fade (0.95 → 1, opacity 0 → 1) en 200ms.
- Drawer: slide desde la derecha (translateX 100% → 0) en 250ms.

### Dropdowns

- Fade + slight scale (0.95 → 1) en 150ms.
- Origin: según el ancla del trigger.

### Accordion

- Content: expand/contract con max-height + opacity.
- Icono de chevron: rotate 180°.

### Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}
```

---

## Responsive

### Breakpoints

| Breakpoint | Min width | Target |
|---|---|---|
| `sm` | 640px | Mobile landscape / small tablet |
| `md` | 768px | Tablet portrait |
| `lg` | 1024px | Tablet landscape / small desktop |
| `xl` | 1280px | Desktop estándar |
| `2xl` | 1536px | Desktop grande |

### Adaptaciones por breakpoint

#### Sidebar (xl+ = 1280px+)

- Visible y expandida (260px).
- Contenido principal a la derecha.

#### Sidebar (md-lg = 768px - 1279px)

- Colapsada a iconos (64px) o toggle con hamburger.
- Sidebar icons con tooltips.

#### Sidebar (< md = < 768px)

- Drawer overlay.
- Botón hamburger en topbar.
- Sidebar se cierra al hacer clic en un item.

#### Tablas

- `xl+`: tabla completa.
- `md-lg`: ocultar columnas no esenciales (definir prioridad de columnas).
- `< md`: mostrar como cards verticales o scroll horizontal.

#### Layout de página

- Desktop: sidebar + content + optional right panel.
- Tablet: sidebar colapsada + content.
- Mobile: full width content, sidebar como overlay.

#### Formularios

- Desktop: 2 columnas.
- Tablet: 1-2 columnas.
- Mobile: 1 columna.

---

## Accesibilidad

### WCAG

- Cumplir con **WCAG 2.2 nivel AA** como mínimo.
- Objetivo: **AAA** para contraste de texto y navegación por teclado.

### Reglas clave

#### Contraste

| Elemento | Ratio mínimo |
|---|---|
| Texto normal (< 18px) | 4.5:1 |
| Texto grande (≥ 18px bold o ≥ 24px) | 3:1 |
| Componentes UI (bordes, iconos) | 3:1 |

#### Navegación por teclado

- Todos los elementos interactivos deben ser accesibles por teclado.
- Tab order debe seguir el orden visual (de izquierda a derecha, arriba a abajo).
- Skip to content link visible en focus.
- Foco visible en todo momento (focus ring).
- Sin trampas de foco.

#### Roles y landmarks

```html
<!-- Estructura semántica -->
<header role="banner">Topbar</header>
<nav role="navigation" aria-label="Main navigation">Sidebar</nav>
<main role="main">Content</main>
<aside role="complementary" aria-label="Details">Right panel</aside>
```

#### Formularios

- Labels asociados correctamente (htmlFor / id).
- Mensajes de error asociados con `aria-describedby`.
- Required indicado con `aria-required="true"`.

#### Componentes dinámicos

- Dialog: `role="dialog"`, `aria-modal="true"`, `aria-labelledby`.
- Tabs: `role="tablist"`, `role="tab"`, `role="tabpanel"` con `aria-controls`.
- Dropdown: `role="menu"`, `role="menuitem"`.
- Tooltip: `role="tooltip"` con `aria-describedby`.

#### Texto

- No usar solo color para transmitir información (ej: error sin icono).
- Alt text descriptivo en imágenes.
- Links descriptivos (no "click here").

#### Reduced motion

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

---

## Qué hacer

1. **Usar los tokens de color en lugar de valores hardcodeados.** Siempre referenciar `--primary`, `--surface`, etc. No inventar colores nuevos.

2. **Mantener consistencia en espaciados.** Usar la escala definida (múltiplos de 4). No usar valores aleatorios como `13px` o `7px`.

3. **Priorizar el contenido.** Preguntar: "¿Esto ayuda al usuario a hacer su trabajo?". Si no, eliminarlo.

4. **Usar composición sobre configuración.** Preferir componentes pequeños que se componen (shadcn/ui style) sobre props gigantes.

5. **Escribir el estado vacío primero.** Antes de diseñar una pantalla con datos, diseñar cómo se ve vacía.

6. **Usar skeleton loading para datos async.** Nunca mostrar un spinner genérico.

7. **Optimizar para la tarea principal.** Cada pantalla tiene una acción principal. Hacerla prominente.

8. **Soporte offline/error states.** Toda pantalla debe considerar: loading, empty, error, y éxito.

9. **Mantener la tabla estándar.** Todas las tablas en el CRM deben verse iguales. No inventar variantes.

10. **Usar Lucide React para todos los iconos.** Sin excepciones.

11. **Probar con teclado antes de considerar una pantalla terminada.** Navegar con Tab, Enter, Escape.

12. **Diseñar en dark mode primero, ajustar para light mode después.**

13. **Documentar desviaciones.** Si una pantalla necesita romper una regla del DS, documentar por qué.

14. **Usar `aria-hidden="true"` en iconos decorativos** y `role="img"` con `aria-label` en iconos informativos.

15. **Agregar transiciones suaves a todos los elementos interactivos** (150ms, ease).

---

## Qué evitar

1. **No inventar nuevos colores.** Si necesitas un color que no está en la paleta, consultar con el equipo de diseño.

2. **No mezclar librerías de iconos.** Solo Lucide React.

3. **No usar gradientes en botones o cards de contenido.** Solo permitidos en contextos decorativos específicos (hero, branding).

4. **No usar border-radius inconsistentes.** Seguir la escala definida.

5. **No poner sombras agresivas.** El estilo es semi-flat, no neumórfico.

6. **No usar animaciones lentas o distractivas.** 200ms máximo para la mayoría de interacciones.

7. **No ocultar información crítica detrás de hovers o tooltips.** El contenido principal debe ser visible siempre.

8. **No usar placeholders como labels.** Los labels deben estar siempre visibles.

9. **No tener botones de acción primaria y secundaria con el mismo peso visual.** La jerarquía debe ser clara.

10. **No usar tablas sin paginación o virtualización para más de 50 filas.**

11. **No mezclar variantes de componentes en la misma pantalla.** Todas las cards deben verse iguales.

12. **No ignorar el estado empty de las tablas.** Siempre mostrar un empty state con CTA.

13. **No usar modales para contenido que podría estar en una página.** Modales solo para confirmaciones, formularios rápidos, o detalles contextuales.

14. **No poner acciones destructivas sin confirmación.** Eliminar, archivar, desactivar deben preguntar "¿Estás seguro?".

15. **No hardcodear strings de UI.** Usar i18n (incluso si solo hay un idioma).

---

## Checklist de validación

Usar este checklist para validar cualquier nueva pantalla **antes de mergear** al proyecto.

### Diseño visual

- [ ] Usa colores de la paleta definida (sin valores hardcodeados)
- [ ] Sigue la escala de espaciado (múltiplos de 4)
- [ ] Sigue la escala tipográfica definida
- [ ] Usa border-radius de la escala definida
- [ ] Usa elevación/sombras de la escala definida
- [ ] Todos los iconos son de Lucide React
- [ ] No hay gradientes no autorizados
- [ ] Es responsive (prueba en mobile, tablet, desktop)

### Componentes

- [ ] Botones usan las variantes definidas
- [ ] Inputs tienen label visible y mensaje de error
- [ ] Tablas siguen el formato estándar (zebra, hover, sticky header)
- [ ] Cards usan padding y gap correctos
- [ ] Modales tienen overlay, focus trap, y cierre con ESC
- [ ] Dropdowns usan la variante y posición correcta
- [ ] Badges usan los colores semánticos correctos
- [ ] Pagination está presente en tablas con más de 10 filas
- [ ] Empty state presente cuando no hay datos
- [ ] Skeletons presentes mientras cargan datos

### UX / Contenido

- [ ] La acción primaria de la pantalla es obvia
- [ ] Los labels de botones comienzan con verbo
- [ ] Los mensajes de error son descriptivos
- [ ] Hay feedback visual para hover, focus, active, disabled
- [ ] Las transiciones son suaves (150-200ms)
- [ ] El estado de carga es manejado (skeleton)
- [ ] El estado vacío tiene un CTA
- [ ] El estado de error tiene un mensaje claro y CTA

### Accesibilidad

- [ ] Navegación por teclado funciona (Tab, Enter, Escape)
- [ ] Focus ring visible en todos los elementos interactivos
- [ ] Roles ARIA correctos (dialog, menu, tab, etc.)
- [ ] Labels asociados correctamente (htmlFor)
- [ ] Mensajes de error asociados (aria-describedby)
- [ ] Contraste suficiente (4.5:1 texto normal)
- [ ] No se usa solo color para transmitir información
- [ ] `prefers-reduced-motion` soportado

### Responsive

- [ ] Funciona en 320px, 768px, 1024px, 1280px, 1536px
- [ ] Sidebar se comporta correctamente en cada breakpoint
- [ ] Tablas tienen scroll horizontal o columnas ocultas en mobile
- [ ] Formularios se adaptan a 1 columna en mobile
- [ ] Touch targets ≥ 44px en mobile

### Código

- [ ] No hay valores hardcodeados de color, spacing, o tipografía
- [ ] Usa tokens CSS o clases de Tailwind
- [ ] Los componentes son accesibles por teclado
- [ ] Los strings de UI están externalizados (i18n)
- [ ] Los iconos decorativos tienen `aria-hidden="true"`
- [ ] No hay console.log ni código muerto
- [ ] El layout usa la estructura definida (sidebar + topbar + content)

### Rendimiento

- [ ] Las imágenes tienen width/height definidos
- [ ] Las tablas con muchos datos usan virtualización o paginación
- [ ] No hay re-renders innecesarios
- [ ] Los bundles de icons son tree-shakeables (importación específica)

---

*Este documento es la fuente de verdad para el diseño del CRM. Cualquier desviación debe ser aprobada y documentada.*
