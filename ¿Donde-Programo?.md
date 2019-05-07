Existe una multitud de espacios con diferentes propositos dentro del codigo ¡es importante
entender sus funciones!.

**Variables**

Aquí debes declarar tus variables antes de usarlas

Variables importantes:

* `ratio = 800, 500` el aspecto en pixeles largo x ancho de la ventana (pixeles x, y)

* `fase_dejuego = 0` determina la fase del juego 

0 = Loading Screen

1 = Title Screen

2 = Game Screen 

* `archivo` determina la carpeta en la que se ubica el main.py (codigo)

* `Mapa = [800] [450]` array 2d que determina el tamaño del area usable del mapa

**Clases**

Aquí se declaran clases con subcomandos y propiedades

clases Importantes:

* **Pantalla**

    La Pantalla es literalmente la pantalla, aqui se dibuja, cambia de titulo, iconos, etc es decir todo lo que pasa por 
    la ventana pasa por aquí

**Juego**

La funcion juego contiene todo lo que se actualiza cada frame cosas como: vida, tiempo, etc...

**Renderizacion**

en la funcion renderización debes incluir todo lo que va a cambiar algo en la pantalla es decir cada vez que utilizas la funcion [dibujar()](https://github.com/Skinde/Hormiguero/wiki/Comandos-Personales) ó [dibujar_rectangulo()](https://github.com/Skinde/Hormiguero/wiki/Comandos-Personales)

**Ordenes de entrada**

Aquí debes ejecutar tus comandos previo al inicio del juego es decir aquí debes de cargar archivos, imagenes, etc...


 
