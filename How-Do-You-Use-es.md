[English](How-Do-You-Use) · **Español**

# ¿Cómo se usa CyberWords?

CyberWords arranca en la bandeja del sistema. No hay una ventana principal que cerrar, y el panel solo aparece cuando pides una palabra.

## Usar el menú de la bandeja

Haz clic derecho en el icono de la bandeja para abrir el menú. La app lo dibuja ella misma, así que coincide con el panel en todos los temas.

- El clic izquierdo abre el panel de búsqueda directamente; el menú está en el clic derecho.
- **Buscar** e **Historial** abren esas vistas. No hay una fila de "palabra bajo el cursor": al pulsar el menú el puntero está encima de él, así que no puede leer la palabra que te interesa. Usa `Alt+Shift+D` sobre la palabra, o abre **Buscar** y escríbela.
- La fila del anclaje dice qué hace el panel. **Mantener el panel abierto** lo ancla para que sobreviva a un clic fuera; entonces la misma fila pasa a **Permitir el cierre**, que vuelve a cerrarlo al perder el foco.
- La fila de actualización muestra la versión que espera para instalarse, o **Buscar actualizaciones** si no hay ninguna.
- **Salir de CyberWords** cierra la app.

Haz clic fuera del menú, o pulsa `Escape`, para cerrarlo sin cambiar el panel.

## Buscar una palabra mientras lees

1. Coloca el puntero sobre una palabra en un navegador, un documento, un correo o un chat.
2. Pulsa `Alt+Shift+D`.
3. Lee la ficha en el panel junto al puntero. El panel indica qué método de captura se usó y cuánto tardó.
4. Pulsa `Escape` para cerrarlo, o usa el botón de fijar si quieres que siga abierto mientras comparas resultados.

La palabra queda seleccionada en la app de origen mientras el panel está abierto si esa app expone un rango de texto accesible. Chromium, Edge y Office normalmente sí; los controles Win32 clásicos y Firefox a menudo no, y en ese caso no falla nada.

## Escribir la palabra tú mismo

1. Pulsa `Alt+Shift+F` para abrir el panel de búsqueda.
2. Escribe una palabra o una frase corta y elige el idioma de destino.
3. Pulsa `Intro` para buscarla.

Esta es también la vía que conviene usar en terminales, juegos y otros lugares donde no hay árbol de accesibilidad.

## Leer la ficha

La ficha agrupa la categoría gramatical, las traducciones candidatas, las traducciones inversas, las definiciones y los ejemplos. Los sinónimos y antónimos aparecen como chips. Haz clic en un término para copiarlo. Si la fuente ofrece una transcripción fonética, aparece junto a la palabra; el botón del altavoz la pronuncia.

Cuando un proveedor no responde, CyberWords muestra igualmente lo que recibió y nombra las fuentes que fallaron, agrupadas en una línea por servicio. Una ficha con definiciones pero sin traducción indica **Sin traducción** y nombra los servicios que sí respondieron.

## Traducir a otro idioma

Abre **Ajustes** y ve a **Idiomas**, y configura **Traducir a**. La elección se aplica a las nuevas búsquedas; las palabras ya guardadas en el historial conservan el idioma con el que se buscaron.

## Escuchar una palabra

Haz clic en el botón del altavoz en la ficha. CyberWords prueba primero el TTS de Google Translate y recurre a las voces del sistema de Windows si no hay red. Consulta [Pronunciación](Pronunciation-es) para saber por qué no se usa la síntesis de voz de WebView2.

## Conservar y revisar palabras

1. Abre **Historial** desde el panel.
2. Filtra la lista o búscala por palabra.
3. Usa **Guardar palabra** en una entrada que quieras conservar. Las palabras guardadas sobreviven a la poda o al borrado del historial.
4. Cambia cuántas entradas se conservan en **Ajustes → Datos**.

Consulta [Historial y caché](History-and-Cache-es) para ver los archivos locales y las reglas de conservación.

## Buscar al hacer clic

En **Ajustes → Captura** puedes activar **Buscar al hacer clic**: mantén Alt (por defecto), Ctrl o Shift y haz clic en una palabra. Es opcional porque la app consume ese clic, así que la aplicación de debajo no lo recibe. Si seleccionas Ctrl, Ctrl+clic ya no abre enlaces en pestañas nuevas. Los clics sin modificador y los arrastres no se tocan. Consulta [Atajos de teclado](Keyboard-Shortcuts-es).

## Detalles del día a día

- Una aplicación ejecutada como Administrador no se puede leer salvo que CyberWords también se ejecute elevado. No lo hace por defecto.
- MyMemory permite 5.000 caracteres anónimos al día. Suficiente para palabras y frases cortas, no para párrafos.
- El endpoint de Google Translate es no oficial. Está etiquetado como tal en Ajustes y se puede desactivar; entonces MyMemory se encarga solo de la traducción.

Para ver todas las opciones, continúa con [Ajustes](Settings-es).
