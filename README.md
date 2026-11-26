
Práctica 3 – Comunicación mediante archivos proyectados en memoria

-Descripción

En esta práctica se implementa un nuevo mecanismo de comunicación entre procesos mediante ficheros proyectados en memoria (mmap).

El objetivo es desarrollar un programa denominado bot, encargado de controlar automáticamente la raqueta 1 del juego de tenis. Para ello, el proceso bot intercambia información con el proceso tenis a través de una región de memoria compartida asociada a un fichero.

-Funcionamiento

La comunicación se realiza mediante una estructura compartida definida en DatosMemCompartida.h, que contiene:

Esfera: permite conocer la posición de la pelota.

Raqueta: permite conocer la posición de la raqueta controlada por el bot.

Acción: indica el movimiento que debe realizar la raqueta.


-Proceso tenis

El juego crea un fichero del tamaño necesario para almacenar la estructura compartida, lo proyecta en memoria mediante mmap y actualiza periódicamente la información de la pelota y la raqueta.

Además, consulta la acción indicada por el bot y ejecuta el movimiento correspondiente mediante el método OnKeyboardDown().

-Proceso bot

El programa abre el fichero proyectado en memoria y obtiene acceso a la estructura compartida.

A continuación, ejecuta un bucle periódico en el que consulta las posiciones de la pelota y de la raqueta y determina la acción que debe realizar para controlar automáticamente la raqueta 1.

