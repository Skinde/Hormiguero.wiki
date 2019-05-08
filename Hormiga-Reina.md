El Primer objeto implementado, se mueve de forma aleatoria por ahora.

**[Juego](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F)**

En juego se encuentra la generación de movimiento "aleatorio". utiliza un algoritmo usando como inicio (tambien llamado semilla ingles por seed) el tiempo genera 2 numeros entre 0 y 2 utilizando `random.randint(0, 2)` de la libreria random

movex

* 0: Se mueve a la izquierda

* 1: No se mueve

* 2: Se mueve a la derecha

movey

* 0: Se mueve a arriba (condicion de que no este flotando en el aire)

* 1: No se mueve

* 2: Se mueve a abajo

Una vez determinado a donde se va a mover añade ó quita 5 ó no cambia la posición (x,y) de la hormiga en su respectiva [variable global](https://es.wikipedia.org/wiki/Variable_global) [`hormigax`](https://github.com/Skinde/Hormiguero/wiki/Variables-y-Clases) y [`hormigay`](https://github.com/Skinde/Hormiguero/wiki/Variables-y-Clases)

**[Renderización](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F)**

para determinar su posicion utiliza las variables `hormigax` y `hormigay` (previamente dado en el archivo [Juego](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F)) y muestra una imagen `hormiga_reina` previamente cargada en el archivo [Inicio](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F)

