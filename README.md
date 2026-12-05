# Galletica navideña (UAESP · SEUAESP) — experiencia digital

Sitio estático (HTML + CSS + JS, sin servidor ni servicios externos).

- `index.html` — página completa (pantalla de pago simulada → tarjeta sorpresa).
- `img/` — tarjeta (web y HD), logo y decoraciones.
- `fonts/` — tipografías (Lobster, Playfair Display, Poppins; licencia SIL OFL) alojadas localmente.

No recoge datos, no tiene formularios, no hace cobros ni usa cookies.

## Publicar gratis en GitHub Pages (recomendado)
1. Crea una cuenta gratuita en https://github.com (o inicia sesión).
2. Botón **New repository** → nombre, por ejemplo `galletica` → marca **Public** → **Create repository**.
3. En el repositorio vacío: **uploading an existing file** → arrastra TODO el contenido de la carpeta `sitio`
   (`index.html`, `img`, `fonts`, `README.md`) → **Commit changes**.
4. **Settings → Pages** → en *Build and deployment*: Source **Deploy from a branch**, Branch **main** / **(root)** → **Save**.
5. Espera 1–2 minutos y recarga: aparecerá la dirección pública, del tipo
   `https://TU-USUARIO.github.io/galletica/`
6. Ábrela en una ventana privada del celular para verificarla.

## Alternativa: Netlify (arrastrar y soltar)
1. Crea una cuenta gratuita en https://app.netlify.com (sin cuenta, los sitios se borran en 1 hora).
2. **Add new site → Deploy manually** → arrastra la carpeta `sitio`.
3. **Site configuration → Change site name** (p. ej. `galletica-navidena`) → `https://galletica-navidena.netlify.app/`

Con la URL definitiva se genera el código QR y el afiche final.
