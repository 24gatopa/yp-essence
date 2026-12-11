---
name: ÉLITÉ
description: Perfumería árabe y de diseñador — boutique editorial en crema y vino, con el frasco como protagonista.
colors:
  wine: "#613547"
  wine-deep: "#492638"
  champagne: "#e7cf9e"
  paper: "#faf6ef"
  ink: "#37262d"
  muted: "#71655f"
  hair: "#ddd2c5"
  focus: "#843857"
typography:
  display:
    fontFamily: "\"Bodoni MT\", \"Baskerville Old Face\", \"Palatino Linotype\", Georgia, serif"
    fontWeight: 400
    letterSpacing: "-0.035em"
    lineHeight: 1.05
  body:
    fontFamily: "Aptos, \"Segoe UI\", system-ui, sans-serif"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Aptos, \"Segoe UI\", system-ui, sans-serif"
    fontWeight: 600
    fontSize: "0.72rem"
    letterSpacing: "0.09em"
rounded:
  sm: "5px"
  md: "8px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "24px"
  section: "clamp(24px, 4vw, 52px)"
components:
  button-primary:
    backgroundColor: "{colors.wine}"
    textColor: "#fff9ef"
    rounded: "{rounded.sm}"
    padding: "14px 24px"
    height: "48px"
  button-primary-hover:
    backgroundColor: "{colors.wine-deep}"
  button-ghost:
    backgroundColor: "#fffdf9"
    textColor: "{colors.wine}"
    rounded: "{rounded.sm}"
    padding: "8px 14px"
  product-photo:
    backgroundColor: "{colors.paper}"
    rounded: "{rounded.md}"
---

# Design System: ÉLITÉ

## Overview
**Creative North Star: "La boutique editorial"**

ÉLITÉ se lee como una revista de perfumería impresa en papel crema: tinta color vino, mucho aire entre bloques, y una sola imagen protagonista por escena — el frasco. No es una tienda genérica ni un dashboard; es un escaparate curado donde cada fragancia tiene su página. El lujo aquí es la contención: tipografía serif de alto contraste para los nombres, una sans limpia para leer notas y precios, y el dorado champán usado como un sello de papel de oro — un hilo, nunca una pared.

La paleta nace del papel (crema #faf6ef) y la tinta (vino #613547). El vino es el color de acción y de firma; el dorado champán (#e7cf9e) entra solo en los detalles. Las sombras son cálidas, teñidas de ciruela, nunca gris neutro, para que todo se sienta sobre papel y no sobre pantalla.

Anti-referencias confirmadas (rechazadas por el dueño): fondos oscuros / casi negros como base, el dorado como color dominante, degradados morados o azules, glow neón, y tarjetas tipo plantilla SaaS.

**Key Characteristics:**
- Papel crema siempre como fondo; nunca oscuro.
- Vino para acciones y firma; dorado champán solo como acento fino.
- El frasco manda; el texto y el cromo se retiran.
- Serif editorial para nombres, sans limpia para lectura.
- Sombras cálidas color ciruela, no negras.

## Colors
Una paleta de papel y tinta: crema cálido de base, vino como firma, dorado champán como foil de detalle.

### Primary
- **Vino** (#613547): color de firma y de acción — botones principales, enlaces de WhatsApp, precios destacados en ficha, el badge de la marca en el hero.
- **Vino profundo** (#492638): estado hover/activo de lo que es vino.

### Secondary
- **Dorado champán** (#e7cf9e): acento fino — hairlines de sección, el contador del carrito, pequeñas marcas y filetes. Nunca como fondo ni como color dominante.

### Neutral
- **Crema / Papel** (#faf6ef): fondo de toda la tienda.
- **Tinta** (#37262d): texto principal.
- **Apagado** (#71655f): texto secundario, metadatos.
- **Hairline** (#ddd2c5): líneas divisorias, bordes suaves.
- **Foco** (#843857): anillo de foco (3px, offset 3px).

### Named Rules
**The Cream Ground Rule.** El fondo base es siempre papel crema (#faf6ef) o una variante cálida muy clara. Jamás negro ni casi-negro: eso rompe la identidad.
**The Gold-as-Foil Rule.** El dorado champán es un sello de foil: líneas de ~1px, el precio, una viñeta. Si el oro ocupa un bloque de fondo o compite con el vino, se ha pasado.
**The Warm Shadow Rule.** Toda sombra lleva tinte ciruela/vino (p. ej. `#2a16202e`), nunca `rgba(0,0,0,·)` gris.

## Typography
**Display font:** Bodoni MT / Baskerville / Palatino / Georgia, serif — serif de alto contraste, editorial y de moda; para nombres de perfume y titulares. Peso 400, tracking apretado (−0.035em).
**Body font:** Aptos / Segoe UI / system-ui, sans — limpia y neutra; para notas olfativas, descripciones y controles.
**Label:** la misma sans en 600, 0.72rem, tracking +0.09em en versalitas — para familias olfativas, metadatos y etiquetas pequeñas.

### Hierarchy
- **Display / Titular** (serif 400, `clamp(24px, 2.25vw, 37px)`, lh 1.05, tracking −0.035em): nombres de perfume, H1/H2 de sección.
- **Body** (sans 400, ~16px, lh 1.55): lectura corrida, notas.
- **Label** (sans 600, 0.72rem, tracking +0.09em, versalitas): familia olfativa, chips, metadatos.
- **Price** (sans, `font-variant-numeric: tabular-nums`): cifras alineadas.

## Layout
Rejilla editorial de ancho contenido (`.shell`, centrado) con mucho aire vertical: el ritmo de sección usa `clamp(24px, 4vw, 52px)` y los gaps grandes llegan a `clamp(32px, 6vw, 92px)`. La colección es una `.grid` responsiva de fichas; una fragancia por celda, foto cuadrada arriba. Una sección = una idea, con respiración generosa entre bloques. Breakpoints de trabajo observados: ~620px (móvil), ~360px (móvil estrecho).

## Elevation & Depth
Profundidad por sombra ambiental cálida, no por bordes duros. Las superficies flotan sobre el papel con sombras teñidas de ciruela.

**Shadow Vocabulary:**
- `0 8px 24px #2a16202e` — fichas de producto (foto).
- `0 10px 28px #2b14223d` — botón flotante del carrito.
- `0 24px 80px #23111e40` — diálogos (comparador).
- `-18px 0 60px #23111e45` — drawer del carrito.

**The Warm Shadow Rule** (ver Colors) aplica aquí: el alfa lleva tinte vino, nunca negro puro.

## Shapes
Esquinas suaves y pequeñas (4–8px) para lo cotidiano; píldoras para controles; círculos para acciones flotantes.
- **sm (5px):** botones, chips de acción.
- **md (8px):** foto de producto, retratos.
- **pill (999px / 22–24px):** control de cantidad, avisos, barras de progreso.
- **Círculo (50%):** botón flotante del carrito, botones de cerrar.

### Named Rule
**The Bottle-Shoulder Rule.** Las superficies tipo overlay (diálogo, drawer, miniatura del carrito) usan un radio de "hombro de frasco": `34px 34px 14px 14px` (o `34px 34px 4px 4px`), redondeado arriba y casi recto abajo, como la curva del hombro de un perfume. Es una firma; consérvala.

## Components
**Botón primario.** Acción principal. Fondo vino (#613547), texto crema (#fff9ef), radio 5px, sans 600, `min-height` 44–50px. Hover: vino profundo (#492638).
**Botón fantasma / "Agregar".** Fondo casi-blanco (#fffdf9), texto vino, borde 1px #b89da5, radio 5px, `min-height` 44px.
**Order-card / CTA WhatsApp.** Fondo vino (#603749), texto crema, radio 5px, con pictograma a la izquierda (`::before`).
**Inputs / filtros.** Estilo subrayado: fondo transparente, sin radio, solo `border-bottom: 1px solid #ad9892`. Limpio y de revista.
**Ficha de producto.** Foto cuadrada (aspect 1, radio 8px, sombra cálida ambiental), nombre en serif, familia en versalitas doradas/apagadas, precio en tabular-nums. Hover: la foto se eleva ~4px.
**Chip de aroma.** Icono circular grabado (mix-blend multiply) + etiqueta en versalitas.
**Franja de confianza.** Fondo vino oscuro (#523042), texto crema, versalitas pequeñas, full-width arriba del header.
**Badge del carrito.** Círculo dorado champán (#e7cf9e) con cifra en tinta — el único punto donde el oro "llena", y aún así es diminuto.

## Do's and Don'ts

### Do:
- **Do** usar papel crema (#faf6ef) como fondo de todo.
- **Do** reservar el vino (#613547) para acciones, firma y precio; hover en #492638.
- **Do** usar el dorado champán (#e7cf9e) solo como filete/acento fino.
- **Do** poner nombres en serif (display) y notas/precios en sans (body).
- **Do** dar protagonismo a la foto del frasco y mucho aire alrededor.
- **Do** teñir las sombras de ciruela (#2a1620··), no de negro.
- **Do** conservar el radio "hombro de frasco" (34px 34px 14px 14px) en overlays.

### Don't:
- **Don't** usar fondos oscuros o casi-negros como base.
- **Don't** dejar que el dorado domine (nada de bloques ni fondos dorados).
- **Don't** meter degradados morados/azules, glow neón ni sombras de colores.
- **Don't** usar tarjetas genéricas tipo plantilla/SaaS.
- **Don't** introducir una tercera familia tipográfica.
- **Don't** redefinir `--display`/`--reading`/`--wine` con valores distintos en cada hoja (unificar con `extract`).
