# Sitio académico — Jhon Quiroga Varón

Jekyll + tema Minimal Mistakes (como `remote_theme`), listo para GitHub Pages. No usa plugins fuera de la lista permitida por GitHub Pages.

## Estructura

```
.
├── _config.yml              # configuración, barra lateral, enlaces, tema
├── _data/
│   └── navigation.yml       # menú superior
├── _pages/
│   ├── about.md             # página principal (permalink: /)
│   ├── research.md
│   ├── teaching.md
│   ├── publications.md
│   ├── projects.md
│   ├── cv.md                # visor del PDF + botón de descarga
│   └── 404.md
├── assets/
│   ├── files/
│   │   └── CV_Jhon_Quiroga_Varon.pdf
│   └── images/              # aquí va tu foto (profile.jpg)
├── Gemfile                  # solo para pruebas locales
├── .gitignore
└── README.md
```

## Publicar en GitHub Pages (sin instalar nada)

1. **Crea una cuenta** en <https://github.com> si no la tienes. Anota tu nombre de usuario (por ejemplo, `jquirogavaron`).
2. **Crea el repositorio.** Botón **+** → **New repository**.
   - *Repository name*: `TU-USUARIO.github.io` (exactamente tu usuario seguido de `.github.io`).
   - Visibilidad: **Public**.
   - No marques "Add a README". Pulsa **Create repository**.
3. **Edita `_config.yml` antes de subirlo.** Reemplaza las tres apariciones de `TU-USUARIO` (en `url`, `repository` y los enlaces de GitHub) por tu usuario real.
4. **Sube los archivos.** En la página del repositorio vacío, haz clic en **uploading an existing file**. Arrastra el *contenido* de la carpeta `site` (no la carpeta misma), incluidas las carpetas `_data`, `_pages` y `assets`. Pulsa **Commit changes**.
   - El archivo `.gitignore` empieza con punto y a veces el sistema lo oculta. No es imprescindible.
5. **Activa GitHub Pages.** **Settings** → **Pages** → en *Build and deployment*, *Source*: **Deploy from a branch**; *Branch*: **main** y carpeta **/ (root)** → **Save**.
6. **Espera 1–3 minutos.** El progreso aparece en la pestaña **Actions**. Cuando termine en verde, el sitio estará en `https://TU-USUARIO.github.io`.

Si el repositorio tiene otro nombre (por ejemplo `website`), el sitio queda en `https://TU-USUARIO.github.io/website`; en ese caso pon `baseurl: "/website"` en `_config.yml`.

## Editar después

- Cualquier archivo se puede editar en el navegador: abre el archivo en GitHub → ícono del lápiz → **Commit changes**. El sitio se reconstruye solo.
- **Foto:** sube `profile.jpg` a `assets/images/` y quita el `#` de la línea `avatar` en `_config.yml`.
- **Google Scholar, ORCID, LinkedIn:** en `_config.yml`, pega tus URLs y quita los `#` del bloque correspondiente.
- **Actualizar el CV:** sube el PDF nuevo a `assets/files/` con el mismo nombre, `CV_Jhon_Quiroga_Varon.pdf`, y reemplaza el anterior.
- **Noticias:** añade una fila arriba de la tabla en `_pages/about.md`.
- **Apariencia:** cambia `minimal_mistakes_skin` en `_config.yml` (por ejemplo `"air"` o `"contrast"`).

## Dominio propio (opcional)

El archivo `CNAME` del repositorio de ejemplo solo sirve para usar un dominio comprado (como `www.tunombre.com`). No lo necesitas para `TU-USUARIO.github.io`. Si compras un dominio: **Settings → Pages → Custom domain**, escribe el dominio y GitHub crea el `CNAME` por ti; luego configura los DNS en el proveedor según la guía de GitHub.

## Probar en tu computadora (opcional)

Requiere Ruby. Desde la carpeta del sitio:

```bash
bundle install
bundle exec jekyll serve
```

Abre <http://localhost:4000>.
