# Mi Biblia

Aplicación independiente de CREA-IA para lectura de la Biblia Reina-Valera 1909.

## Funciones de esta etapa
- Navegación por los 66 libros y sus capítulos.
- Búsqueda de libros por nombre.
- Favoritos guardados localmente en el dispositivo, con acceso directo a cada capítulo y opción para borrarlos.
- Navegación al capítulo anterior y al siguiente, incluso al cambiar de libro.
- Plan inicial de lectura de 7 días con seguimiento del progreso.
- Recuerdo del último capítulo seleccionado.
- Tema claro y nocturno.
- Manifiesto PWA, icono SVG y caché inicial para abrir la interfaz sin conexión después de la primera carga.
- Botón de instalación cuando el navegador Android ofrece la opción.
- Página inicial de política de privacidad: `privacy.html`.

## Probar
Abre `index.html` en un navegador para una prueba local. Para instalar como PWA, publica el sitio mediante HTTPS y ábrelo con Chrome Android.

## Estado y límites
- **No contiene todavía el texto completo** de la Reina-Valera 1909. La interfaz indica claramente esta limitación y no inventa versículos.
- El caché sin conexión cubre la estructura de la aplicación, no el contenido bíblico completo.
- No se ha generado ni probado un APK Android firmado.
- No está lista para publicar en Google Play: faltan el texto completo verificado, pruebas funcionales y de accesibilidad, iconos Android requeridos en tamaños raster, empaquetado Android, firma, ficha de tienda, datos de contacto y revisión final de políticas de Google Play.
- La política de privacidad es inicial y deberá revisarse con los datos reales de soporte y cualquier servicio añadido antes de publicar.

## Próximas etapas
1. Incorporar una fuente confiable y legalmente utilizable para el texto íntegro de la Reina-Valera 1909 y validar los 66 libros, capítulos y versículos.
2. Implementar lectura real, búsqueda de versículos y marcadores por versículo.
3. Pruebas en Android y accesibilidad.
4. Preparar APK/AAB firmado y completar los requisitos de Google Play.
