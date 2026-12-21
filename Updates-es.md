[English](Updates) · **Español**

# Actualizaciones

CyberWords está en 0.x, así que todas las versiones se publican como **pre-release**. El endpoint `releases/latest` de GitHub ignora las pre-releases y devuelve 404 para ellas; usa la [lista de versiones](https://github.com/CyberGems/CyberWords/releases).

## Comprobación automática

**Ajustes → Acerca de → Comprobar actualizaciones automáticamente** está activado por defecto. Unos segundos después del arranque la app consulta el manifiesto publicado. Solo lee la versión y las notas: no se descarga nada hasta que lo pidas. Una versión nueva cambia la entrada de bandeja de **Comprobar actualizaciones…** a **Actualizar a vX.Y.Z**.

La comprobación se puede desactivar en cualquier momento, y **Comprobar actualizaciones** la ejecuta manualmente.

## El aviso de actualización

Cuando hay una actualización disponible, el aviso muestra:

- las versiones instalada y disponible, una al lado de la otra;
- las novedades del release;
- **Descargar actualización**, **Después**, **Omitir esta versión** y **Página de la versión**.

**Después** cierra el aviso sin omitir la versión, así que se volverá a ofrecer. **Omitir esta versión** oculta esa versión concreta hasta que se publique una más nueva. **Página de la versión** abre el release en el navegador.

Durante la descarga el botón pasa a **Descargando** con una barra de progreso y una acción de cancelación. Terminada la descarga aparece **Instalar y reiniciar**; la app se reinicia sola tras la instalación. Si una comprobación falla, el aviso lo dice y ofrece **Comprobar de nuevo** en lugar de afirmar que ya estás al día.

## Firmas

Los instaladores se firman con minisign y la clave pública se compila dentro de la app. El manifiesto incluye una firma tanto para `windows-x86_64` como para `windows-x86_64-nsis`, de modo que una actualización detectada por cualquiera de las dos vías se verifica antes de instalarse. `SHA256SUMS.txt` en el release permite comprobar por tu cuenta el archivo descargado.

## Edición portable

Las versiones portables no comprueban ni instalan actualizaciones desde la app. Descarga el ZIP nuevo desde la [lista de versiones](https://github.com/CyberGems/CyberWords/releases) y descomprímelo sobre tu carpeta. Conserva el directorio `data`: contiene tus ajustes, historial y caché. Consulta [Instalación y configuración](Installation-and-Setup-es).

## Antes de una versión estable

Las versiones alpha y 0.x pueden cambiar los formatos de datos. Guarda una copia de la carpeta del perfil antes de actualizar si te importan las palabras guardadas.
