[English](History-and-Cache) · **Español**

# Historial y caché

CyberWords guarda una base SQLite local llamada `cyberwords.db`. En ella están los ajustes, la caché de búsquedas y el historial buscable.

## Ubicación del perfil

| Versión | Ubicación |
|---|---|
| Instalada | `%APPDATA%\CyberWords` |
| Portable | Una carpeta `data` junto a `CyberWords.exe` |

**Ajustes → Datos → Ubicación del perfil** muestra la ruta activa y permite copiarla.

## Caché de búsquedas

Las respuestas se guardan en caché durante **30 días**. Una palabra ya buscada se responde al instante desde la caché y sigue siendo legible cuando un proveedor está caído. **Ajustes → Datos → Borrar caché** elimina las respuestas guardadas sin borrar el historial.

Una respuesta en caché pertenece al conjunto de fuentes que la produjeron. Desactivar una fuente en **Ajustes → Fuentes** deja inalcanzables sus fichas guardadas, así que la palabra se vuelve a pedir sin ese servicio. La app además marca la caché con una versión de esquema: cuando una actualización cambia lo que significa una respuesta guardada, las entradas de la versión anterior se descartan al arrancar y nunca se sirven.

## Historial

Cada búsqueda aparece en **Historial**, la más reciente primero. Puedes:

- filtrar la lista o buscar por palabra;
- borrar una entrada concreta, tras una confirmación que nombra la palabra;
- marcar una entrada como **Guardada**, que se conserva aunque se pode o se borre el historial;
- elegir cuántas entradas se conservan en **Ajustes → Datos → Entradas del historial**;
- borrar todo salvo las palabras guardadas con **Borrar historial** en la barra de Historial.

La confirmación de **Borrar historial** indica que las palabras guardadas se conservan, así que es seguro usarla mientras construyes tu lista personal.

## Copias y borrado

No hay sincronización en la nube ni servicio de copias. La base solo sale del equipo si la copias tú. Para borrar todos los datos de la app, elimina la carpeta del perfil que se muestra en Ajustes. Desinstalar la aplicación no borra esa carpeta.
