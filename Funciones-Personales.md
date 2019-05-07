La idea de las funciones personales es el hacer la vida mas facil a todos acortando variables inecesarias. Aun así, se recomienda analizar el código para entender su funcionamiento y no confundirse

**Cargar**

La funcion cargar toma como argumento un string la cual es el nombre de la imagen
dentro de la carpeta sprites, la carga en la memoria y retorna su posicion en la memoria

Ejemplo: 

`Icono = cargar("icono.png")`

¿Como funciona?

    def cargar(imagen):

        return pygame.image.load(archivo+"\Sprites\\"+imagen) 

Encadena la posicion del [archivo](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F) con el nombre de la imagen 

**Dibujar**

La funcion dibujar toma como argumentos la posicion en la memoria de la imagen cargada, la posicion
en el axis X y la posicion en el axis Y (siendo esta ascendiente para abajo) y dibuja esta imagen en la pantalla

Ejemplo:

`dibujar(Icono,250,125)`

¿Como funciona?

    def dibujar(imagen,x,y):

        pantalla.blit(imagen,(x,y))

le encarga a la clase [pantalla](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F) dibujar la imagen ya cargada en la posicion (x,y) dada



**Dibujar Rectangulo**

La funcion dibujar rectangulo tomo como argumentos: color con valores RGB por ejemplo: `negro = (0,0,0)`, posicion en el axis X, posicion en el axis Y, largo y ancho

Ejemplo:

    negro = (0,0,0)

        dibujar_rectangulo(negro,0,0,100,200)

¿Como Funciona?

    def dibujar_rectangulo(color,x,y,largo,ancho):

        pygame.draw.rect(pantalla, color, (x,y,largo,ancho))

Le encarga a la clase [pantalla](https://github.com/Skinde/Hormiguero/wiki/%C2%BFDonde-Programo%3F) poner un rectangulo del color dado en la posicion (x,y) siendo esta la esquina izquierda superior del rectangulo con el tamaño de largo y ancho dado


