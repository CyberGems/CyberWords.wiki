[English](FAQ) · **Español**

# Preguntas frecuentes

## ¿CyberWords es realmente gratis?

Sí. Es libre y de código abierto bajo GPL-3.0-only, también para uso comercial. No hay anuncios, ni telemetría, ni pago, ni cuenta.

## ¿Necesita CyberWords una cuenta o un servidor?

No. No tiene backend propio, ni sincronización ni registro remoto. Todo se guarda en local; la única petición de red automática es la comprobación opcional de actualizaciones contra GitHub.

## ¿Qué sale de mi equipo?

Solo la palabra o frase corta que buscas, y solo hacia el servicio que la responde: Google Translate, MyMemory, Free Dictionary API, Wiktionary o Datamuse. Cada servicio aplica su propia política de privacidad. Puedes desactivar Google Translate, MyMemory, Datamuse y Wiktionary en Ajustes; Free Dictionary API sigue activa para definiciones en inglés. Consulta [PRIVACY.es.md](https://github.com/CyberGems/CyberWords/blob/master/PRIVACY.es.md).

## ¿Por qué el panel dice que no hay una palabra bajo el cursor?

El puntero puede estar sobre una imagen, un espacio en blanco o una app que no expone texto mediante accesibilidad. Usa `Alt+Shift+F` y escribe la palabra. Consulta [Métodos de captura](Capture-Methods-es).

## ¿Por qué la palabra capturada no se resalta en la app de origen?

El resaltado necesita que esa app ofrezca un rango de texto accesible. Chromium, Edge y Office suelen hacerlo; Firefox y los controles Win32 clásicos a menudo no. No ha fallado nada: la búsqueda funciona igual.

## ¿Funciona en español?

Sí. La interfaz se publica en seis idiomas y las búsquedas funcionan entre 21 idiomas en ambos sentidos. Configura **Traducir a** en Ajustes. Wiktionary aporta definiciones para idiomas sin API de diccionario gratuita.

## ¿Por qué no puede leer una ventana de Administrador?

Windows aísla los procesos elevados. CyberWords tendría que ejecutarse también elevado, y no lo hace por defecto.

## ¿Cuál es el límite de MyMemory?

5.000 caracteres al día sin correo y 50.000 con él. Introduce un correo opcional en Ajustes para elevar la cuota. Está pensado para palabras y frases cortas, no para párrafos largos.

## ¿Por qué las versiones están marcadas como pre-release?

CyberWords sigue en 0.x. Las pre-releases se publican en la [lista de versiones](https://github.com/CyberGems/CyberWords/releases); `releases/latest` no las incluye.

## ¿Cómo se actualizan las versiones portables?

No comprueban ni instalan actualizaciones desde la app. Descarga el ZIP nuevo desde [Versiones](https://github.com/CyberGems/CyberWords/releases) y sobrescribe tu carpeta conservando el directorio `data`. Consulta [Actualizaciones](Updates-es).

## ¿Cómo borro mis datos?

Elimina `%APPDATA%\CyberWords` en la versión instalada, o la carpeta `data` junto al ejecutable en la portable. Consulta [Historial y caché](History-and-Cache-es).
