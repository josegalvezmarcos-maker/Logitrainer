# LOGITRAINER

Curso interactivo y gratuito de logística: seguridad en almacén y transporte, 5S, ubicaciones, palés, siglas y cadena de suministro. 13 módulos, 108 ejercicios, español e inglés.

## Contenido

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app completa |
| `manifest.webmanifest` | Permite instalarla como app (PWA) |
| `sw.js` | Hace que funcione sin conexión tras la primera visita |
| `privacidad.html` | Política de privacidad (obligatoria en Google Play) |
| `icons/` | Iconos de la app y la imagen destacada de 1024 × 500 para Google Play |

## Publicar en GitHub Pages

1. En GitHub, crea un repositorio público llamado exactamente `TU-USUARIO.github.io` (con tu nombre de usuario). Así la app queda en la raíz del dominio, que es lo que Google Play necesita para verificarla.
2. Sube todos estos archivos a la raíz del repositorio, incluida la carpeta `icons`.
3. Ve a **Settings → Pages**, y en **Build and deployment** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
4. En un par de minutos estará en `https://TU-USUARIO.github.io/`.

Antes de publicar, abre `privacidad.html` y cambia `[ESCRIBE AQUÍ TU CORREO DE CONTACTO]` por tu correo.

## Pasarla a Google Play

1. Entra en [PWABuilder](https://www.pwabuilder.com), pega la dirección de GitHub Pages y genera el paquete de **Android**.
2. Descarga el `.aab` y el archivo `assetlinks.json` que te da PWABuilder.
3. Sube `assetlinks.json` al repositorio en `.well-known/assetlinks.json`. Esto quita la barra del navegador dentro de la app.
4. En la Play Console, crea la app (gratuita, categoría Educación), sube el `.aab` a una prueba cerrada y usa `privacidad.html` como política de privacidad.

Nota: el gráfico de participantes compartido funciona en la versión de claude.ai. En esta versión independiente cada persona ve solo su propio perfil.
