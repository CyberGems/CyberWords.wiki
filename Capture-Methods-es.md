[English](Capture-Methods) · **Español**

# Métodos de captura

Windows expone texto mediante mecanismos que no tienen relación entre sí. Ninguno cubre todas las aplicaciones, así que CyberWords prueba tres vías en orden e indica cuál respondió.

## 1. UI Automation TextPattern

La usan navegadores, Office, WinUI, Electron y la mayoría de las apps basadas en Chromium. Devuelve la palabra exacta junto con su rango de texto, lo que permite también resaltarla en la ventana de origen. Tiempo típico: 5–40 ms.

## 2. Controles Win32 clásicos

Los controles de edición de Windows responden a `EM_CHARFROMPOS`. Cubren Notepad, diálogos antiguos y todo lo construido directamente sobre controles comunes. Estos controles no exponen ningún patrón de texto de UI Automation, así que esta vía no es opcional. Tiempo típico: 1 ms.

## 3. MSAA

Microsoft Active Accessibility es el último recurso para proveedores antiguos, mediante `accValue` y `accName`. Puede devolver un campo completo en vez de una palabra, así que CyberWords lo trata como baja confianza.

## Cuando fallan las tres

El panel se abre igualmente con el campo de búsqueda y una explicación breve, en lugar de parecer que no hace nada. Puedes escribir la palabra y continuar con normalidad.

## Límites que notarás

- **Aplicaciones elevadas:** Windows las aísla de procesos con menos integridad. CyberWords no puede leer texto de una app ejecutada como Administrador salvo que él también se eleve, cosa que no hace por defecto.
- **Terminales, juegos y texto en canvas:** dibujan su propio texto y no exponen árbol de accesibilidad.
- **Resaltado visual:** depende de que la app de origen ofrezca un rango de texto seleccionable. Chromium y Edge suelen hacerlo; Firefox a menudo no expone un rango y los controles Win32 no tienen ninguno. Cuando no hay resaltado no se informa de ningún error.
- **Varios monitores:** el panel se coloca junto al puntero en el monitor donde este se encuentra y se voltea si se saldría del área de trabajo. Las escalas distintas se resuelven monitor a monitor.

## Buscar al hacer clic

Mantén Ctrl, Alt o Shift y haz clic en una palabra para buscarla. El gesto viene desactivado; al activarlo, **Alt** es el modificador por defecto porque Ctrl+clic y Shift+clic ya significan algo en navegadores y editores. Un clic que dispara una búsqueda se consume, así que la aplicación de debajo no lo recibe. Con Ctrl seleccionado, Ctrl+clic ya no abre un enlace en pestaña nueva. Los clics sin modificador no se tocan y un par pulsar-soltar que se movió más de unos píxeles se trata como arrastre y se ignora. El mismo resultado está siempre disponible mediante el atajo global sin interferir.

Configura el modificador y el botón del ratón en **Ajustes → Captura**. Consulta [Atajos de teclado](Keyboard-Shortcuts-es).
