# Sono para Android

Crea stickers animados con audio, recorta tus videos y organiza tus paquetes para WhatsApp.

**[Descargar la última versión de Sono](https://github.com/luisavi244/Sono-Releases/releases/latest/download/Sono.apk)** · [Historial de versiones](https://github.com/luisavi244/Sono-Releases/releases)

Android 7.0 o posterior, dispositivos ARM y ARM64. La reproducción del sonido depende de la versión de WhatsApp.

## Instalar y actualizar

1. Abre `Sono.apk` y confirma la instalación en Android.
2. Al abrir Sono o volver a la app se comprueban las actualizaciones automáticamente. Si hay una disponible, aparece un aviso al terminar de editar.
3. Toca **Actualizar ahora**. Si Android lo solicita, autoriza a Sono a instalar la actualización y confirma en el instalador. Conserva la app instalada para mantener los paquetes.

Cada versión incluye `version.json` con el tamaño, SHA-256 y las novedades. Antes de abrir el instalador, Sono comprueba el archivo, la versión, el identificador de aplicación y el certificado de firma.

- Identificador: `studio.sono.clip`
- SHA-256 del certificado: `93f873aa4aa17d3fa718043bc48bb6e14ef1db0344a68c80be459347f40fcc93`

La edición se realiza en el teléfono. Las consultas de actualizaciones se conectan a GitHub. Si eliges importar desde TikTok, el teléfono solicita el video al servicio. Al añadir un paquete a WhatsApp se comparten sus stickers y sonidos con esa aplicación.

## Componentes

Sono utiliza [FFmpeg](https://ffmpeg.org/), [FFmpegKit Full 8.1.2](https://github.com/maitrungduc1410/ffmpeg-kit), [UIkit](https://getuikit.com/), [Lucide](https://lucide.dev/) y [NanoHTTPD](https://github.com/NanoHttpd/nanohttpd).
