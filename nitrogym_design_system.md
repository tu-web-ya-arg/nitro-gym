---
name: "NITROGYM — Sistema de Diseño"
description: "Identidad visual industrial de alto impacto para la cadena de gimnasios NITROGYM (8 sedes en CABA y GBA), inspirada en sus fachadas de chapa oscura, pisos de caucho negro y el rayo naranja-rojo característico."
---

## Overview

NITROGYM es una cadena consolidada de 8 gimnasios en CABA y Gran Buenos Aires con más de 4 años de trayectoria. El sistema visual traduce la arquitectura física de sus sedes —chapa acanalada gris grafito, estructuras metálicas negras, ladrillo visto e iluminación LED/neón cálida— en una interfaz **Industrial Atlética de Alto Contraste** en modo oscuro.

- **Personalidad:** Directa, enérgica, accesible y de comunidad real. Sin promesas vacías ni estética corporativa fría.
- **Audiencia:** Socios y futuros socios en GBA y CABA que buscan equipamiento moderno, ambientes climatizados, CrossFit al aire libre y cuotas accesibles.
- **Estilo:** Modo oscuro profundo (neutros carbón y grafito, nunca `#000000` puro) con acentos en **Naranja Nitro** (`#FF5631` / `#F23D14`) reservados para acciones principales, el rayo de marca y estados destacados como la nueva sede de Villa Ballester.

## Colors

La paleta parte del **Naranja Rayo Nitro** (`#F23D14`) extraído de la fachada oficial y del **Carbón Industrial** (`#111316`) de sus pisos de caucho y paredes oscuras.

- **Primary (`#FF5631`) y Nitro Accent (`#F23D14`):** Energía, acción y marca. Se usa en botones principales, el rayo del isotipo, indicadores de sede activa y la etiqueta `¡NUEVA!`.
- **Surfaces (`#111316` → `#282A2D`):** Capas tonales oscuras para separar secciones y tarjetas sin recurrir a bordes gruesos ni sombras pesadas.
- **Status (`success`, `warning`, `error`):** Exclusivos para estados operativos de cada sede (abierta/activa, ampliación reciente, pendiente de confirmar).

```yaml
colors:
  nitro-brand: "#F23D14"
  primary: "#FF5631"
  on-primary: "#260300"
  primary-container: "#8C1900"
  on-primary-container: "#FFDAD2"
  secondary: "#FFB4A3"
  on-secondary: "#630F00"
  secondary-container: "#2F3034"
  on-secondary-container: "#E2E2E6"
  tertiary: "#A3C9FF"
  on-tertiary: "#00315C"
  background: "#111316"
  on-background: "#F0F0F4"
  surface: "#111316"
  surface-container-lowest: "#0C0E11"
  surface-container-low: "#1A1C1F"
  surface-container: "#1E2023"
  surface-container-high: "#282A2D"
  surface-container-highest: "#333538"
  on-surface: "#F0F0F4"
  on-surface-variant: "#C6C6CA"
  outline: "#5D5E62"
  outline-variant: "#2F3034"
  success: "#4ADE80"
  on-success: "#052E16"
  warning: "#FBBF24"
  on-warning: "#451A03"
  error: "#FFB4AB"
  on-error: "#690005"
```

## Typography

Se utiliza el emparejamiento **Archivo** para titulares geométricos de fuerte presencia atlética (en sintonía con la tipografía corpórea de la fachada NITROGYM), **Recursive** para lectura ágil en español en descripciones y tarjetas, y **Source Code Pro** para precios, horarios y métricas numéricas con `tabular-nums`.

```yaml
typography:
  display-lg:
    fontFamily: "Archivo"
    fontSize: 56px
    fontWeight: 800
    lineHeight: 62px
    letterSpacing: -1px
  display-lg-mobile:
    fontFamily: "Archivo"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Archivo"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 42px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Archivo"
    fontSize: 26px
    fontWeight: 700
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Archivo"
    fontSize: 24px
    fontWeight: 700
    lineHeight: 30px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Archivo"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  title-md:
    fontFamily: "Archivo"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Recursive"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Recursive"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Recursive"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Archivo"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.4px
  label-sm:
    fontFamily: "Archivo"
    fontSize: 11px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.6px
  mono-md:
    fontFamily: "Source Code Pro"
    fontSize: 15px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
```

## Layout & Spacing

Grilla fija de ancho máximo **1280px** en escritorio con márgenes laterales de **32px** y ritmo base de **8px** (con paso medio de 4px). En móvil se colapsan las grillas multi-columna a 1 columna con márgenes de **16px**.

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  2xl: 48px
  3xl: 64px
  section: 80px
```

## Elevation & Depth

La jerarquía visual se construye mediante **capas tonales** (`surface` → `surface-container-low` → `surface-container` → `surface-container-high`) y líneas de contorno sutiles (`outline-variant` de 1px). No se utilizan desenfoques tipo glassmorphism ni sombras difusas pesadas, manteniendo la solidez del acero y el caucho.

## Shapes

Esquinas definidas con un radio moderado y técnico: las tarjetas principales usan `12px`, botones e inputs `8px`, y las insignias de estado (`¡NUEVA!`, `Activa`) usan `9999px` (píldora) o `6px` según jerarquía.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transiciones rápidas y mecánicas: cambios de estado en botones y tarjetas en **120ms** (`ease-out`) animando únicamente `transform`, `opacity` y `background-color`. Respetar `prefers-reduced-motion`.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 240ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tono:** Cercano, argentino (voseo natural: *"Elegí tu sede"*, *"Reservá tu clase"*, *"Entrená todo el año"*), directo y honesto.
- **Datos reales:** Mostrar siempre la información confirmada (direcciones, horarios conocidos, precios de referencia) y señalar con claridad los datos en actualización sin inventar cifras ni teléfonos falsos.
- **Acciones:** Verbos concretos orientados a la acción (*"Ver sede"*, *"Consultar por WhatsApp"*, *"Reservar en MisActividades"*).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
