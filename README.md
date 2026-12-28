# Portafolio de Enrique Martín Martínez

Sitio personal en React, Tailwind CSS y Vite, con español e inglés.

## Desarrollo

Usar Node.js 22.12 o posterior y npm.

```sh
npm ci
npm run dev
```

## Validación

```sh
npm run lint
npm run build
npm audit
npm run preview
```

La vista previa local no proporciona el endpoint de Vercel Speed Insights.

## Contenido

- `src/data/portfolio.js`: contacto, enlaces al CV, habilidades, certificados y proyectos.
- `src/data/translations.js`: textos de interfaz y metadatos para cada idioma.
- `EMAILJS_CONFIG` es la única fuente de configuración para el envío del formulario. La clave pública está diseñada para utilizarse desde el navegador.
- El CV se abre en Google Drive. Actualmente ambos idiomas enlazan al documento existente; sustituir `CV_FILES.en.url` cuando esté disponible un CV en inglés.
- El portafolio y TaskFlow Client tienen demo y código disponibles. Añadir `demoUrl` y `repositoryUrl` a los otros proyectos cuando estén publicados; hasta entonces se muestran en desarrollo.

Antes de publicar, verificar el acceso público a los documentos de Drive y la recepción de un mensaje de prueba en EmailJS. Los metadatos que cambian en el navegador no crean URLs indexables independientes por idioma.
