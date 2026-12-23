# DAKAR 450 — Build 1.8 · GitHub Pages

Paquete preparado para publicar gratuitamente en GitHub Pages. Es el mismo prototipo de la Build 1.8; no se ha cambiado el motor ni la etapa.

## Publicar desde iPhone (gratis)

1. Entra en https://github.com e inicia sesión o crea una cuenta gratuita.
2. Pulsa **+ → New repository**. Nombre: `dakar450`. Selecciona **Public** y crea el repositorio.
3. En el repositorio, pulsa **Add file → Upload files**.
4. En la app Archivos del iPhone, descomprime este ZIP. Selecciona y sube TODOS los archivos que contiene (incluido `.nojekyll`) directamente a la raíz del repositorio. No subas la carpeta contenedora.
5. Pulsa **Commit changes** para guardar los archivos.
6. Abre **Settings → Pages**. En **Build and deployment**, elige **Deploy from a branch**; selecciona la rama `main` y la carpeta `/(root)`, y pulsa **Save**.
7. Espera a que termine la publicación. En esa misma pantalla aparecerá **Visit site**. La dirección tendrá el formato `https://TU-USUARIO.github.io/dakar450/`.
8. Abre esa dirección en Safari, gira el iPhone en horizontal y pulsa **ARRANCAR ETAPA**.

## Instalar en el iPhone

Cuando el juego esté publicado: Safari → Compartir → Añadir a pantalla de inicio.

## Contenido

- `index.html`: juego 3D y etapa única de 6 km.
- `manifest.webmanifest`: configuración de la aplicación web.
- `sw.js`: caché de la aplicación y del módulo Three.js.
- `icon.svg`, `icon-192.png`, `icon-512.png`: iconos.
- `.nojekyll`: evita que GitHub Pages procese el sitio con Jekyll.

## Importante

- GitHub Pages es gratuito con GitHub Free si el repositorio es público. El contenido publicado también será público. No subas contraseñas ni datos privados.
- La primera carga necesita conexión para descargar Three.js desde jsDelivr.
- El service worker y la instalación PWA requieren HTTPS; GitHub Pages proporciona HTTPS.
- Es un prototipo 3D procedural con física arcade, no una simulación física comercial. La compatibilidad y el rendimiento deben probarse en Safari del iPhone.
