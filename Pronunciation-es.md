[English](Pronunciation) · **Español**

# Pronunciación

Haz clic en el botón del altavoz en un resultado para oír la palabra sin salir del panel.

## Cómo se elige el audio

1. Se prueba primero **Google Translate TTS**, mientras la fuente de Google está activa. Usa el mismo endpoint sin clave que el traductor web y devuelve un MP3 real con el acento del idioma de destino, que es lo que normalmente busca quien aprende.
2. Se usan **las voces del sistema de Windows** cuando no hay red o el endpoint rechaza la petición, así la pronunciación funciona también sin conexión.

La petición de audio contiene la palabra que se pronuncia. CyberWords no añade ningún identificador propio.

## Por qué no se usa la síntesis de WebView2

`speechSynthesis` de WebView2 pronuncia dos veces una frase en Windows en cuanto se le asigna una voz. Al usarlo se producía audio duplicado, así que CyberWords pide una grabación al endpoint de traducción y solo recurre a las voces del sistema cuando es necesario.

## Si no se oye nada

- Comprueba que el audio no esté silenciado y que haya una voz de Windows instalada.
- Cambia el idioma de destino en **Ajustes → Idiomas**: el acento sigue ese idioma.
- Desactiva la fuente de Google en **Ajustes → Fuentes** si el endpoint no oficial falla repetidamente: la pronunciación pasa entonces a la voz instalada de Windows y deja de llamar a ese endpoint.

Consulta [Ficha de diccionario](Dictionary-Card-es) para el resto del resultado y [Ajustes](Settings-es) para las opciones de idioma.
