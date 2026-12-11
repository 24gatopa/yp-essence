# Reglas de Diseño — ÉLITÉ Perfumes (eliteperfumes.xyz)

> Estas reglas son **obligatorias** para cada cambio visual que se haga en este proyecto.
> Sitio estático (HTML/CSS/JS puro) servido con GitHub Pages. Dominio: eliteperfumes.xyz.
> **Fuente de verdad de los tokens (colores, tipografía, radios, componentes): [DESIGN.md](DESIGN.md).** Esto es el resumen operativo.

---

## 1. Estética: boutique editorial de alta perfumería (no genérica)

North Star: **"La boutique editorial"** — una revista de perfumería impresa en papel crema, con el **frasco como protagonista**. Lujo por contención.

**Prohibido:**
- Fondos oscuros / casi-negros como base.
- El dorado como color dominante (bloques o fondos dorados).
- Degradados morados/azules o tipo arcoíris; sombras neón o glow de colores.
- Bordes redondeados genéricos tipo SaaS; tarjetas repetitivas tipo plantilla/dashboard.

**Paleta (usar estos valores; detalle y ramps en DESIGN.md):**

| Rol | Hex | Uso |
|-----|-----|-----|
| Fondo (papel) | `#faf6ef` | Fondo principal — **SIEMPRE claro** |
| Firma / acción | `#613547` (vino) | Botones, enlaces, precio, firma · hover `#492638` |
| Acento fino | `#e7cf9e` (champán) | Solo filetes, precio, detalles — **nunca domina** |
| Texto (tinta) | `#37262d` | Texto principal y títulos |
| Hairline | `#ddd2c5` | Líneas divisorias |

Usa los tokens existentes (`--paper`, `--wine`, `--ink`, `--hair`, `--champagne`) y
**úsalos siempre** — nunca hardcodear hex sueltos repetidos (unificar con `extract`).

## 2. Tipografía y jerarquía

- **Títulos y nombres de perfumes:** Serif editorial con espaciado elegante
  (usar la variable existente `--display`: Bodoni MT / Palatino / Georgia, serif).
- **Lectura, notas olfativas y precios:** Sans-serif limpia y legible
  (usar la variable existente `--reading`: Aptos / Segoe UI / system-ui, sans-serif).
- **Portada limpia:** máximo **1 titular fuerte + 1 línea de apoyo + 1 botón principal**.
  El protagonismo es para la **fotografía del frasco**, no para el texto.

## 3. Arquitectura de código

- Mantener **HTML, CSS y JS puro**. No instalar frameworks pesados (React, Tailwind build, etc.).
- **Reutilizar y ordenar** las hojas de estilo existentes en lugar de crear CSS duplicado:
  - `tw.css` · `identidad.css` · `boutique.css` · `movil.css`
  - (otras existentes: `coleccion.css`, `carrito.css`, `ficha.css`, `estudio.css`…)
- Antes de añadir una regla, **buscar si ya existe** un selector/variable para ese elemento y editarlo.
- Un color o medida que se repite → variable CSS, no valor suelto repetido.

## 4. Flujo obligatorio antes de dar por terminada una tarea

Para **cada** cambio visual, antes de cerrar:

1. Abrir la vista previa local en el navegador (Playwright / vista previa integrada).
2. Revisar en **escritorio (1440px)** y **móvil (390px)**.
3. Tomar **capturas** de ambas.
4. Verificar que **no haya**: desbordes horizontales, textos cortados, imágenes rotas,
   ni filtros/buscador del catálogo rotos.
5. **Corregir** cualquier defecto encontrado antes de decir que está listo.

---

### Dirección (confirmada con el dueño · 2026-12-11)
Mantener y **elevar** la identidad actual (boutique editorial: crema + vino, serif + sans),
con el dorado champán como **acento fino**. **NO** migrar a oscuro. Guía completa: [DESIGN.md](DESIGN.md).

### Herramientas de diseño instaladas (global, Claude Code)
- **impeccable** — `/impeccable critique | polish | typeset | layout | bolder | quieter | audit …` + detector de "slop".
- **emilkowalski/skills** — `animate`, `review-animations`, `improve-animations`, `apple-design`, `learn-taste`…
