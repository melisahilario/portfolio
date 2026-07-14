# Portafolio

Portafolio personal en HTML, CSS y JavaScript puro. Sin frameworks ni build step.

## Estructura

```
.
├── index.html
├── styles.css
├── script.js
├── assets/        (imágenes, CV en PDF, etc.)
└── README.md
```

## Personalizar

1. Edita `index.html`:
   - Cambia el texto de "Sobre mí".
   - Sustituye los 3 proyectos de ejemplo por los tuyos (título, descripción, tecnologías, enlace al repo).
   - Cambia el email, GitHub y LinkedIn en la sección de contacto.
2. Si quieres añadir una foto, guárdala en `assets/` y referencia la ruta desde el HTML.
3. Los colores y tipografías están centralizados en `:root` al principio de `styles.css`, en caso de que quieras cambiar la paleta.

## Ver en local

Simplemente abre `index.html` en el navegador, o sirve la carpeta con:

```bash
python3 -m http.server 8000
```

y visita `http://localhost:8000`.

## Publicar en GitHub Pages

1. Crea un repositorio nuevo en GitHub (por ejemplo, `tu-usuario.github.io` si quieres que sea tu página raíz, o cualquier otro nombre para un proyecto normal).
2. Conecta este repositorio local con el remoto (sustituye `tu-repositorio` por el nombre que le des en GitHub):

   ```bash
   git remote add origin https://github.com/melisahilario/tu-repositorio.git
   git branch -M main
   git push -u origin main
   ```

3. En GitHub, ve a **Settings → Pages**.
4. En "Source", selecciona la rama `main` y la carpeta `/ (root)`.
5. Guarda. En un par de minutos tu página estará publicada en:
   - `https://melisahilario.github.io/` (si creas un repo llamado exactamente `melisahilario.github.io`), o
   - `https://melisahilario.github.io/tu-repositorio/` (para cualquier otro nombre de repo).
