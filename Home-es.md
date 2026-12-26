[English](Home) · **Español**

<p align="center">
  <img src="https://raw.githubusercontent.com/CyberGems/CyberWords/master/frontend/public/icon.png" width="120" alt="Logotipo de CyberWords" />
</p>

<h1 align="center">¡Bienvenido al wiki de CyberWords!</h1>

**CyberWords** es un diccionario y traductor ligero para Windows. Apunta a una palabra en cualquier aplicación, pulsa un atajo y lee su definición, traducción, sinónimos y antónimos en un panel pequeño junto al puntero. Consulta servicios públicos gratuitos, guarda una caché local de 30 días y un historial buscable, y nunca crea cuentas ni envía telemetría.

Aquí encontrarás las guías detalladas de cada parte de la app.

> ¿Es tu primera vez? Empieza por [¿Cómo se usa CyberWords?](How-Do-You-Use-es) para ver ejemplos cotidianos.

![Panel de consulta de CyberWords con la ficha de traducción de serendipia, acepciones, sinónimos y definición](images/main-es.png)

*Ficha de traducción con fonética, acepciones, sinónimos, antónimos y definición de la palabra consultada.*

---

## Funciones principales de un vistazo

| Función | Descripción |
|---|---|
| **Captura** | Tres vías — UI Automation, controles Win32 clásicos y MSAA — para leer la palabra en navegadores, Office y diálogos antiguos |
| **Panel** | Sin bordes, siempre visible, colocado junto al puntero y volteado en los bordes del monitor; toma el foco del teclado al abrirse |
| **Ficha de palabra** | Categoría gramatical, traducciones en ambos sentidos, definiciones, ejemplos, sinónimos y antónimos |
| **Pronunciación** | TTS de Google Translate con las voces del sistema de Windows como respaldo sin conexión |
| **Fuentes** | Google Translate, MyMemory, Free Dictionary API, Wiktionary y Datamuse; todas menos Free Dictionary API se pueden desactivar en Ajustes |
| **Historial y caché** | Base SQLite con caché de 30 días, historial buscable y palabras guardadas |
| **Idiomas y temas** | Interfaz completa en seis idiomas (inglés, español, alemán, francés, italiano y portugués de Brasil), con 3 temas (CyberWords, Gris y Claro) más Sistema, que sigue a Windows |
| **Tintes de acento** | Diez tintes (cian, azul, violeta, fucsia, rosa, rojo, coral, ámbar, verde y plata) en todos los temas, incluido Gris; Sistema sigue a Windows |
| **Ajustes y atajos** | La búsqueda de Ajustes filtra las seis secciones en el sitio con `Ctrl+F`; una hoja de atajos buscable se abre con `Alt+K` o desde Ayuda; las tarjetas de tema previsualizan cada aspecto con el tinte activo |
| **Actualizaciones** | Comprobación automática opcional, instaladores firmados y versión portable que se actualiza a mano |

### Política de privacidad

La declaración completa de la app, con todas las conexiones automáticas y cómo desactivar las fuentes opcionales, está en [PRIVACY.es.md](https://github.com/CyberGems/CyberWords/blob/master/PRIVACY.es.md). La declaración de la suite está en [cybergems.org/privacy](https://cybergems.org/privacy).

---

## Primeros pasos

1. Descarga el instalador desde [Versiones](https://github.com/CyberGems/CyberWords/releases). CyberWords está en 0.x, así que usa la lista de versiones y no `releases/latest`.
2. Ejecuta el setup e inicia CyberWords desde el menú Inicio; se queda en la bandeja del sistema.
3. Completa la guía de primer arranque en tres pasos, o reábrela después desde Acerca de.
4. Apunta a una palabra en otra aplicación y pulsa `Alt+Shift+D`.
5. Abre **Ajustes** para elegir el idioma de interfaz, el idioma de destino, las fuentes y los atajos.

---

## Índice de documentos

### Para empezar
- [¿Cómo se usa CyberWords?](How-Do-You-Use-es): ejemplos cotidianos y flujo normal
- [Instalación y configuración](Installation-and-Setup-es): instaladores, edición portable y compilación desde el código

### Funciones principales
- [Métodos de captura](Capture-Methods-es): las tres vías de texto y sus límites
- [Ficha de diccionario](Dictionary-Card-es): todos los campos de un resultado y cómo copiarlos
- [Pronunciación](Pronunciation-es): cómo se genera el audio y qué pasa sin conexión
- [Historial y caché](History-and-Cache-es): conservación, palabras guardadas y archivos locales

### Configuración
- [Ajustes](Settings-es): todas las opciones explicadas
- [Atajos de teclado](Keyboard-Shortcuts-es): atajos globales y el gesto opcional de clic
- [Bandeja del sistema](System-Tray-es): el menú de bandeja y sus acciones rápidas
- [Actualizaciones](Updates-es): pre-releases, aviso de actualización y actualización portable

### Referencia
- [Preguntas frecuentes](FAQ-es): dudas habituales
- [Registro de cambios](https://github.com/CyberGems/CyberWords/blob/master/CHANGELOG.md): historial de versiones

---

## Comparte

Si CyberWords te resulta útil, ayuda a que más personas lo descubran:

<p align="center">
  <a href="https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2FCyberGems%2FCyberWords&title=CyberWords%20%E2%80%94%20diccionario%20libre%20para%20Windows"><img src="https://img.shields.io/badge/Compartir_en_Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white" alt="Compartir en Reddit" /></a>
  &nbsp;<a href="https://twitter.com/intent/tweet?text=CyberWords%20%E2%80%94%20diccionario%20libre%20para%20Windows&url=https%3A%2F%2Fgithub.com%2FCyberGems%2FCyberWords"><img src="https://img.shields.io/badge/Compartir_en_X-1DA1F2?style=for-the-badge&logo=x&logoColor=white" alt="Compartir en X" /></a>
  &nbsp;<a href="mailto:?subject=CyberWords%20%E2%80%94%20diccionario%20libre%20para%20Windows&body=CyberWords%20%E2%80%94%20diccionario%20libre%20para%20Windows%20https%3A%2F%2Fgithub.com%2FCyberGems%2FCyberWords"><img src="https://img.shields.io/badge/Compartir_por_correo-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Compartir por correo" /></a>
</p>
