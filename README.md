# 🍔 Burgos Gastro House

Página web de la hamburguesería **Burgos Gastro House** (Girón, Santander).
Menú digital, pedidos por WhatsApp y cartas estilizadas al carbón.

## Tecnología

- HTML + Tailwind CSS + custom CSS variables
- Fuentes locales (`fonts/`) + Google Fonts (`Playfair Display`, `Noto Sans JP`)
- Sin frameworks JS: solo `js/app.js` para el carrito / pedido

## Arrancar local

```bash
cd Menu-Burgos
python3 -m http.server 8000
# abre http://localhost:8000
```

> Nota: el `.htaccess` fuerza `Cache-Control: no-cache` en HTML/CSS/JS para
> que los cambios se vean sin recargar la caché. Si usas un servidor que no
> soporta headers, ignora el `.htaccess` o activa `mod_expires`/`mod_headers`.

## Despliegue

GitHub Pages automático vía `.github/workflows/static.yml` (se despliega en
`push` a `main`). También se sirve en Hostinger; el `.htaccess` controla la
cache allí (ver arriba).

## Estructura

```
index.html            ← página principal (footer, menú, modal, pedido)
css/
  style.css           ← variables y estilos propios
  tailwind.css        ← Tailwind (generado)
  fonts.css           ← @font-face y clases auxiliares
js/
  app.js              ← lógica del pedido / carrito
fonts/                ← fuentes descargadas y usadas
img/                  ← imágenes y avatares
.htaccess              ← reglas de cache (no-cache en HTML/CSS/JS)
.github/workflows/     ← deploy automático a GitHub Pages
```

## Notas para editar

- Colores: variables `:root` en `css/style.css`
- Footer / crédito: `index.html` (líneas ~243–258)
- Pedido: `js/app.js` (API de WhatsApp / botón FAB)
