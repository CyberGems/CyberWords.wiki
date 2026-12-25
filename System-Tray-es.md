[English](System-Tray) · **Español**

# Bandeja del sistema

CyberWords funciona como una app de instancia única en la bandeja. No abre una ventana principal al arrancar y cerrar un panel nunca sale de la app.

## Menú de bandeja

Haz clic izquierdo en el icono de la bandeja para abrir directamente el panel de búsqueda; haz clic derecho para abrir este menú dentro del panel.

| Opción | Acción |
|---|---|
| **Buscar una palabra…** | Abre el panel de búsqueda |
| **Historial…** | Abre la vista de historial |
| **Ajustes…** | Abre Ajustes |
| **Ayuda** | Submenú con **Atajos de teclado**, **Mostrar configuración rápida** y **Fijar icono en la barra...** |
| **Mantener el panel abierto** / **Permitir el cierre** | Fija el panel para que sobreviva a un clic fuera, o vuelve a dejar que se cierre al perder el foco |
| **Comprobar actualizaciones…** / **Actualizar a vX.Y.Z** | Comprueba el canal; pasa a la versión en espera cuando hay una disponible |
| **Cerrar el menú** | Cierra el menú sin cambiar el panel |
| **Salir de CyberWords** | Cierra la app |

No hay fila de «buscar palabra bajo el cursor»: el puntero está sobre el menú al hacer clic, así que el menú no puede leer la palabra que querías. Usa `Alt+Shift+D` sobre la palabra, o abre **Buscar** y escríbela.

La entrada de actualizaciones cambia en cuanto cambia el estado, así que el menú siempre indica si hay algo pendiente. Consulta [Actualizaciones](Updates-es).

Al pasar el ratón por el icono de la bandeja, el tooltip muestra CyberWords y el atajo de consulta actual. El aviso para fijar el icono se abre en su propia ventana pasiva junto a la bandeja sin quitar el foco a la aplicación activa, así que puedes leerlo y cerrarlo con sus propios botones; vuelve a abrirlo desde **Ayuda → Fijar icono en la barra...**.

## Comportamiento del panel

Una búsqueda abre un panel sin bordes junto al puntero, en el monitor donde este se encuentra. Está siempre encima y toma el foco del teclado al abrirse para que puedas escribir o usar sus atajos de inmediato. El panel se voltea al otro lado si se saldría del área de trabajo.

## Instancia única

Solo se ejecuta una instancia a la vez. Si vuelves a iniciar CyberWords, la instancia existente vuelve a la bandeja en lugar de abrirse una segunda copia.
