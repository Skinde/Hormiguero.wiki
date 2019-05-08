Para facilitar la edicion de codigo simultanea y la estructura del proyecto. se a partido en 4 archivos de codigo

**Main**

Solo se recomienda programar en main para implementar variables globales previa a la ejecución del codigo ó [funciones personales](https://github.com/Skinde/Hormiguero/wiki/Funciones-Personales) que se utilizaran atraves del codigo

**Juego**

Uno programa dentro del Archivo "Juego.py" y su respectiva funcion juego() cuando quiere cambiar variables del juego por ejemplo: Vida, Recursos, Salud, Etc...

El bucle principal del proyecto (el cual se encuentra al final del main) llama a la funcion juego() la cual se encuentra dentro del archivo Juego.py, es decir programen adentro de juego() ó su codigo no se ejecutará


**Renderizacion**

Uno programa dentro del archivo "Renderizacion.py" y su respectiva funncion renderizacion() cuando vas a cambiar algo en la pantalla es decir cada vez que utilizas la funcion [dibujar()](https://github.com/Skinde/Hormiguero/wiki/Funciones-Personales) ó [dibujar_rectangulo()](https://github.com/Skinde/Hormiguero/wiki/Funciones-Personales)

El bucle principal del proyecto (el cual se encuentra al final del main) llama a la funcion renderizacion() justo despues de la función juego, la funcion renderizacion() se encuentra dentro del archivo Renderizacion.py, es decir programen adentro de renderizacion() ó su codigo no se ejecutará

**Inicio**

Aquí debes ejecutar tus comandos previo al inicio del juego es decir aquí debes de cargar archivos, imagenes, etc...

