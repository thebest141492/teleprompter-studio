# Teleprompter Studio (PWA)

Aplicación web progresiva con cámara, guion desplazable y grabación desde el navegador.

## Publicar en GitHub Pages
1. Sube **todo el contenido** de esta carpeta a la raíz de un repositorio.
2. Confirma que `index.html` quede en la raíz.
3. En GitHub abre **Settings → Pages**.
4. En **Build and deployment**, elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`.
5. Guarda y espera a que GitHub Pages publique el sitio.

## Instalar en Android
1. Abre la URL HTTPS publicada en Chrome.
2. Espera a que cargue y usa el menú de Chrome → **Instalar aplicación** o **Añadir a pantalla de inicio**.
3. Si aparece el botón **Instalar app** dentro de la página, también puedes usarlo.

## Notas
- La cámara y el micrófono requieren permiso y un contexto seguro (HTTPS; GitHub Pages lo proporciona).
- La instalación PWA y la grabación dependen de la compatibilidad del navegador/dispositivo.
- El service worker almacena la estructura de la app para abrirla sin conexión después de la primera visita. La cámara requiere que el navegador permita el acceso al dispositivo.


## Formato de video
- La app intenta grabar directamente en MP4 cuando el navegador lo admite.
- Si el navegador no ofrece grabación MP4 mediante MediaRecorder, guarda el archivo en WEBM para conservar la grabación sin cambiarle falsamente la extensión.
- En algunos navegadores Android/Chrome puede ser necesario convertir el WEBM a MP4 después de descargarlo.
