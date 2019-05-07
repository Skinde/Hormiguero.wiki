Bienvenido a la Wiki de Hormiguero!

Documentación para el programador:

El proyecto utiliza la libreria [Pygames](https://www.pygame.org/docs/) y crea sus
propias funciones


.large[**Cargar**]

La funcion cargar toma como argumento un string la cual es el nombre de la imagen
dentro de la carpeta sprites, la carga en la memoria y retorna su posicion en la memoria

Ejemplo: 

`Icono = cargar("icono.png")`



**Dibujar**

La funcion dibujar toma como argumentos la posicion en la memoria de la imagen cargada, la posicion
en el axis X y la posicion en el axis Y (siendo esta ascendiente para abajo) y dibuja esta imagen en la pantalla

Ejemplo:

`dibujar(Icono,250,125)`

