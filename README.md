# Mi Biblia

Aplicación independiente de CREA-IA para lectura de la Biblia Reina-Valera 1909.

## Funciones de esta etapa
- Lectura integrada de la Reina-Valera 1909: 66 libros y 31,084 versículos.
- Lectura de capítulos completos, con numeración de versículos.
- Búsqueda de palabras y frases en el texto bíblico.
- Navegación por los 66 libros y sus capítulos.
- Búsqueda de libros por nombre.
- Favoritos guardados localmente en el dispositivo, con acceso directo a cada capítulo y opción para borrarlos.
- Navegación al capítulo anterior y al siguiente, incluso al cambiar de libro.
- Plan inicial de lectura de 7 días con seguimiento del progreso.
- Recuerdo del último capítulo seleccionado.
- Tema claro y nocturno.
- Manifiesto PWA, icono SVG y caché de los seis paquetes bíblicos para lectura sin conexión después de la primera carga.
- Botón de instalación cuando el navegador Android ofrece la opción.
- Página inicial de política de privacidad: `privacy.html`.

## Publicación de prueba
El repositorio incluye un flujo de GitHub Actions que valida los 66 libros y 31,084 versículos y publica el sitio en GitHub Pages cada vez que se actualiza `main`.

Primera activación: en GitHub abre **Settings → Pages** del repositorio y selecciona **GitHub Actions** como fuente de publicación. Luego abre la pestaña **Actions** y espera a que termine el flujo “Publicar Mi Biblia en GitHub Pages”. La dirección HTTPS aparecerá en el entorno `github-pages` del flujo.

Para instalar como PWA, abre esa dirección HTTPS con Chrome Android y usa la opción de instalar. La primera descarga incluye los seis paquetes bíblicos; después el service worker los conserva para lectura sin conexión.

## Estado y límites
- El texto completo está integrado en seis paquetes JSON y se valida al cargar: 66 libros y 31,084 versículos.
- El texto bíblico se almacena en caché para lectura sin conexión después de completar la primera descarga.
- Falta probar el comportamiento real en distintos teléfonos Android y navegadores.
- No se ha generado ni probado un APK Android firmado.
- No está lista para publicar en Google Play: faltan pruebas funcionales y de accesibilidad en Android, iconos Android requeridos en tamaños raster, empaquetado Android, firma, ficha de tienda, datos de contacto y revisión final de políticas de Google Play.
- La política de privacidad es inicial y deberá revisarse con los datos reales de soporte y cualquier servicio añadido antes de publicar.

## Próximas etapas
1. Completar pruebas de lectura, búsqueda, favoritos y modo sin conexión en Android.
2. Añadir marcadores por versículo y mejorar accesibilidad.
3. Preparar APK/AAB firmado y completar los requisitos de Google Play.
