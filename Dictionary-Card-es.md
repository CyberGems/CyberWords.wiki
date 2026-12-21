[English](Dictionary-Card) · **Español**

# Ficha de diccionario

Cada búsqueda produce una ficha compacta en el panel. Los campos que aparecen dependen de lo que haya devuelto la fuente.

## Campos

| Campo | Significado |
|---|---|
| **Palabra y categoría gramatical** | El término capturado o escrito y su categoría, cuando está disponible |
| **Transcripción fonética** | Se muestra si la fuente la ofrece |
| **Traducción** | Traducciones candidatas al idioma elegido en Ajustes |
| **Traducción inversa** | Cómo se traduce de vuelta el idioma de origen; útil al aprender |
| **Definiciones** | En inglés, de Free Dictionary API; en otros idiomas, de Wiktionary REST |
| **Ejemplos** | Frases de ejemplo cuando la fuente las incluye |
| **Sinónimos y antónimos** | De Datamuse, como chips clicables |
| **Fuentes** | Nombra los servicios que aportaron la respuesta |

Con **Copiar un término al hacer clic** activado (por defecto), un clic en cualquier término lo copia al portapapeles; desactiva ese ajuste para que un clic inicie una búsqueda nueva.

## Avisos de proveedores

Si un servicio falla o no tiene nada para una palabra, se siguen mostrando los demás resultados y un aviso nombra los proveedores que no respondieron. Los problemas de un mismo servicio se agrupan en una línea, con el texto completo al pasar el ratón.

Una palabra sin definiciones puede mostrar la traducción. El caso inverso también tiene su aviso: cuando el traductor no respondió pero sí las definiciones, la ficha indica **Sin traducción** y señala los servicios que sí contestaron. Una búsqueda al mismo idioma no pide traducción, así que nunca muestra ese aviso.

## Fuentes

| Uso | Servicio | Notas |
|---|---|---|
| Traducción y fichas de palabra | Google Translate (`client=gtx`) | No oficial y no documentado. La ficha más completa. Se puede desactivar. |
| Respaldo de traducción | MyMemory | 5.000 caracteres al día sin correo, 50.000 con él |
| Definiciones en inglés | Free Dictionary API | `dictionaryapi.dev`; siempre activa |
| Otras definiciones | Wiktionary REST | Contenido CC BY-SA, atribuido en el panel |
| Sinónimos y antónimos | Datamuse | Inglés |

Google Translate, MyMemory, Datamuse y Wiktionary tienen interruptor en **Ajustes → Fuentes**; Free Dictionary API sigue activa para definiciones en inglés. Con una fuente desactivada no se le envía ninguna petición. Solo se envía la palabra buscada, y solo al servicio que responde; consulta [PRIVACY.es.md](https://github.com/CyberGems/CyberWords/blob/master/PRIVACY.es.md).

## Conservar un resultado

El botón de fijar mantiene el panel abierto, **Guardar palabra** en Historial conserva la entrada aunque se borre el historial, y el botón del altavoz la pronuncia. Consulta [Historial y caché](History-and-Cache-es) y [Pronunciación](Pronunciation-es).
