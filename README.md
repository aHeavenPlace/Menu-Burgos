# 🍔 Burgos Gastro House

Página web de la hamburguesería **Burgos Gastro House** (Girón, Santander).
Cartas digitales, pedidos por WhatsApp y partes "al carbón" para resaltar.

## ¿Qué incluye

- HTML + Tailwind + CSS personalizado (variables `:root` en `css/style.css`)
- Sin JS pesado: solo `js/app.js` (logo del pedido / carrito + WhatsApp)
- Fuentes locales en `fonts/` + Google Fonts (`Playfair Display`, `Noto Sans JP`)
- `.htaccess` con reglas de cache (ver abajo)

## Arrancar local

```bash
cd Menu-Burgos
python3 -m http.server 8000
# abre http://localhost:8000
```

> El `.htaccess` pone `Cache-Control: no-cache` en HTML/CSS/JS para que los
> cambios no queden en caché. Si tu servidor no soporta headers, ignora el
> `.htaccess` o activa `mod_expires`/`mod_headers`.

## Despliegue

- GitHub Pages automático vía `.github/workflows/static.yml` (push a `main`).
- También se sirve en Hostinger; el `.htaccess` lo rige la cache (ver abajo).

### Cache / Versionado

> Hito: los cambios solo se ven al instante si se controla la caché (servidor
> y navegador) y se fuerza la recarga de assets (URLs vinculadas).

#### `.htaccess` (reglas del servidor)
El `.htaccess` en la raíz define:

- `HTML, CSS, JS, JSON, XML, SVG` → `Cache-Control: no-cache, no-store, must-revalidate`
- `Imágenes, fuentes, favicon` → `Cache-Control: max-age=2592000, public, immutable`
  (no cambian seguido, por eso pueden cachear 30 días)

#### Versionado de assets (HTML plano)
Como el proyecto no usa bundler (Vite/Webpack), cada recurso copia una URL
única. Para que el navegador cargue siempre la última versión, las referencias
incluyen un query string `?v=`:

```html
<link rel="stylesheet" href="css/style.css?v=1.0.2">
<script src="js/app.js?v=1.0.2"></script>
```

#### Convención de versionado
Cada vez que subas cambios, incrementa la versión en `?v=`:

- `1.0.2` → `1.0.3` → `1.0.4` …
- Con bundler (Vite/React) esto ya lo hace el build automáticamente con hashes.
  Aquí (HTML plano) hay que actualizar a mano.

> Puedes verificar en local: DevTools → Network → “Disable cache” (pestaña
> Network). Cuando el navegador recargue, cada recurso se descargará nuevo.

## Estructura

```
index.html             ← página principal: hero, tarjetas, footer, modal, order FAB
css/
  style.css            ← variables :root, estilos base y componentes
  tailwind.css         ← CSS de Tailwind (generado)
  fonts.css            ← @font-face y clases auxiliares
js/
  app.js               ← lógica del pedido / carrito / WhatsApp
fonts/                 ← fuentes locales (Bebas Neue, Caveat, DM Sans)
img/                   ← imágenes / avatares
.htaccess               ← cache: no-cache en HTML/CSS/JS, largo en imágenes/fuente
.github/workflows/      ← deploy a GitHub Pages
```

## Diseño / Tokens

### Colores (`:root` en `css/style.css`)

| Uso               | Variable       | Valor      | Nota                        |
|-------------------|----------------|------------|-----------------------------|
| Primario          | `--rojo`       | `#e23b2e`  | Marca, acentos rojos        |
| Secundario        | `--azul`       | `#0012B0`  | Acentos azul                |
| Texto principal   | `--crema`      | `#f3e7d3`  | Textos, título              |
| Texto secundario  | `--crema-dim`  | `#c9b79c`  | Pequeños, terciarios        |
| Muy sutil         | `--crema-fade` | `#8c8071`  | Footer texto, nav             |
| Terciario (dorado)| `--ambar`      | `#fcbf49`  | Acentos dorados, "100%"       |
| Fondo             | `--negro`      | `#0c0a09`  | Fondo base                    |
| Fondo secundario  | `--negro2`     | `#16110f`  | Secciones (footer, cálices)    |
| Borde             | `--linea`      | `#3a2c24`  | Líneas, separadores           |
| Red              | `--rojo-deep`  | `#9e1b15`  | Acentos rojos más marcados    |
| Glow rojo         | `--rojo-glow`  | `#ff4d3d`  | Efectos de resplandor         |
| Glow azul         | `--azul-glow`  | `#0012B0` (con alpha) | Brillos azules        |
| Naranja           | `--naranja`    | `#f77f00`  | Acento naranja                |

### Tipografías

- `--font-primary`: `Playfair Display`, Georgia, serif — usada para títulos, frases de marca, el logo "ZENITH" (credencial de diseño).
- `--font-secondary`: `Noto Sans JP`, Helvetica Neue, Arial — texto corporativo.
- Fuentes locales (en `fonts/` y `@font-face` en `css/fonts.css`):
  - `DM Sans` (400/500/700) — fila base de la app.
  - `Bebas Neue` — títulos grandes.
  - `Caveat` — títulos e lifters.

### Aplicación de tipografía en el sitio

| Elemento               | Fuente              | Color          | Acento  |
|------------------------|---------------------|----------------|---------|
| Hero / título          | Playfair Display    | crema          | rojo    |
| Tarjetas / secciones   | Playfair Display    | crema          | rojo    |
| Marquee / tab          | DM Sans             | crema-fade     | —       |
| Footer / crédito       | DM Sans             | crema-fade     | —       |
| "Zenith Dev Studio"    | Playfair Display    | ambar (`#d4af37`) | dorado |

> La marca: crema sobre negro/bajo, acentos rojo y azul, "dorado" para el
> credo de diseño.

## Componentes principales

### Hero y tarjetas

- 3 tarjetas centradas (BURGER MASTER, AL CARBÓN, HECHO EN CASA), cada una con icono grande y subtítulo.
- Caja "100% AL CARBÓN" y "HECHO EN CASA" usan `--crema` + `text-shadow` con `--azul` (brillo).
- Botones y acciones usan `--rojo` (brand) y `--azul` (secundario).

### Marquee

- Barra horizontal scroll infinito (`.marquee .track`), `white-space: nowrap`, se detiene al hover.

### Tabs

- Botones sin estilo (solo texto), con `::after` punteado rojo/azul que aparece al `hover` o `.on`.
- Se usan en secciones como "Our Expertise" o "A Glimpse".

### Galería / A Glimpse

- Carrusel / grid de imágenes (imágenes con `img/`).

### Footer

- Marca (BLOCK "BURGOS · GASTRO HOUSE"), copyright y credo "diseñado y desarrollado por Zenith Dev Studio".
- Línea dorada + fuente Playfair para "Zenith Dev Studio".

### Order FAB + Modal

- Botón flotante (FAB) `order-fab` para abrir el modal del pedido.
- Modal (`id="modal"`) con `.box` dentro — todo el flujo de "pedido" se maneja ahí (ver `js/app.js`).

## Editando: puntos de atención

- **Credo / crédito "Zenith Dev Studio"** → `index.html` (~252–258): línea dorada + Playfair.
- **Tarjetas / hero / marquee / tabs** → `css/style.css` (clases `.card`, `.hero`, `.marquee`, `.tab`).
- **Pedidos / carrito** → `js/app.js` (FAB, modal y API de WhatsApp).
- **Cache** → `.htaccess` (ver arriba) — recordar para deploy.

## Recursos útiles

- Fuente "Playfair Display" y "Noto Sans JP": Google Fonts (ya enlazadas en `index.html`).
- Fuentes locales: `fonts/` (descargadas desde la web por Antigravity).
