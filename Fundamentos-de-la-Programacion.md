# Mi juego: Pilas-Engine
Para culminar el ciclo con la materia de Fundamentos de la programación, he creado con la ayuda de Pilas-Engine un videojuego en 2D.
## Tema
Por el hecho de pertenecer a un país en el cual la fauna y la flora son los principales atractivos, el tema principal en el cual se enfoca mi juego es la fauna, teniendo de así como actor principal, y el cual será manejado por el usuario, a un oso de anteojos el cual habita actualmente en el Ecuador, dentro de nuestros parques Nacionales como el Parque Nacional Cayambe-Coca.

## Objetivos
- Aprender a usar la aplicación de Pilas-Engine para crear un juego que sea atractivo al uso de todo tipo de usuarios sean así niños, jóvenes o adultos.
- Aplicar los conceptos aprendidos a lo largo del curso, dentro de un entorno diferente, de esta manera pulir el conocimiento adquirido hasta el momento.
- Introducir dentro de un entorno virtual actores, personajes que sean representativos de nuestro país.
- Conocer más acerca del mundo de la creación de videojuegos.
- Motivar a otras personas a crear sus propios juegos d manera fácil y entretenida.

## Marco Teórico
La primera dificultad que se encuentra a la hora de la creación, es el lenguaje de programación que vamos a utilizar.
En este caso como utilizamos un programa en el cual ya viene predefinido el lenguaje, Python, este será el lenguaje en el que vamos a trabajar.
Python es un lenguaje de programación bastante básico y fácil de usar, perfecto para las personas que están empezando con la programación.
Pilas-Engine es una herramienta la cual nos sirve para crear juegos de manera sencilla, está dirigida principalmemte hacia personas que están empezando a crear sus propios juegos. El idioma principal de esta herramienta es el castellano, por lo cual el uso de Pilas-Engine se nos facilitará bastante. Es una multiplataforma y software libre.

## Desarrollo de la Propuesta
El juego se realizó principalmente siguiendo las instrucciones que nos ofrece Pilas en su manual.
Primeramente se introdujo nuestro propio personaje, que como se mencionaba anteriormente es un oso de anteojos, creando una clase actor llamada "Oso" la cual nos permitirá ingresar nuestra imagen que dentro del área interactiva nos saldría como un personaje, dentro de esta clase se definen distintos método como el de "actualizar" dentro de este método le indicaremos a nuestro actor hacia donde debe de moverse, con que teclas y la distancia dentro de cada sentencia para que nuestro actor se mueva le introducimos grillas, las cuales le darán un efecto de movimiento a nuestro personaje.
una vez creado nuestro actor le damos tamaño e inicializamos sus coordenadas para que este aparezca en algún punto del mapa que queramos.
Lo mismo ocurre con los dos enemigos que se encuentran dentro del juego, la diferencia es que estos enemigos no serán controlados por el usuario, al contrario tendrán un objetivo diferente, para crear estos personajes lo hacemos en dos clases diferentes, una para cada actor igual que la clase Oso, pero sin el método "actualizar"
A estos actores enemigos se les indica lo que deben de aprender, como en nuestro juego a disparar con sentencias que Pilas nos ofrece como por ejemplo:
**cazador.aprender("Disparar", municion ='Municion', control=None)**
**def dispara():**
   **cazador.disparar()**
    **return True**
**pilas.tareas.agregar(1.5, dispara)**

Con esas sentencias tenemos que nuestro cazador tenga la habilidad de disparar por si solo dentro de un tiempo determinado.
Para la implementación de nuestro fondo usamos sentencias como las siguientes: 
**fondo = pilas.fondos.Fondo()**
**fondo.imagen = pilas.imagenes.cargar('fondo.jpg')**
Las imágenes que se vayan a introducir en el videojuego debes de estar guardadas dentro de la misma carpeta en la que guardaremos nuestro juego, o en la carpeta de "data" de Pilas-Engine.
A parte de esto creamos otro personaje en nuestro juego, uno que ya viene implementado dentro de nuestra herramienta, una manzana, la cual no la crearemos dentro de una clase:
**manzana = pilas.actores.Manzana()  * 6** (Lo multiplicamos por 6 para que se creen varios actores dentro de la pantalla.
De igual manera le introducimos un puntaje cada vez que nuestro actor principal colisione con una manzana, así mismo si nuestro personaje colisiona con algún disparo o algún cazador este morirá.

## Manual de Funcionamiento del juego
Al iniciar nuestro juego el oso se encuentra en la parte inferior izquierda, del cual comenzará y tendrá la libertdad de moverse por cualquier lado del mapa, sin salirse de los límites de la pantalla. El objetivo principal y único de nuestro actor es comerse todas las manzanas que se encuentran dentro del mapa, sin ser tocado por algún disparo o tener alguna roce o choque que los enemigos, una vez que pase algo de esto nuestro oso desaparecerá y se mostrará un mensaje en la pantalla diciendo "GAME OVER" que es el significado de haber perdido.

## Conclusiones
- Con la culminación de mi videojuego he podido concluir que la creación de un juego no es tan complicado como aparenta,el esfuerzo y dedicación nos sirve para poder hacer las cosas bien y aprender
- Pilas-Engine es una gran herramienta de uso bastante ágil y sencillo en castellano, lo que lo hace una herramienta bastante útil y con una librería amplía para poder entender y progresar en la programación.
- La mejor forma de aprender a programar es haciendo lo que a uno más le gusta de la programación y crear un juego es una forma muy didáctica de hacerlo además de ser entretenida.
## Anexos 
![](https://spaces.hightail.com/space/kdsJQ/files/fi-d2d8ed85-3ace-4ddd-9459-f1c76ad3ca86/fv-ccae96be-0977-4f05-a254-3ea1d7500e3a/1.png)
![](https://spaces.hightail.com/space/kdsJQ/files/fi-ab3af50c-762b-4842-aab9-82fbedf45dbc/fv-ac6e04a5-c7c1-4848-b64d-832583d35ab8/2.png)
![](https://spaces.hightail.com/space/kdsJQ/files/fi-ae34a123-1041-4094-9086-a33ccf859aab/fv-60a33646-fa1a-4006-97b3-dd71f8198867/3.png)
![](https://spaces.hightail.com/space/kdsJQ/files/fi-c8a1414b-f92c-43c3-927a-0e6a1d824fbe/fv-b629b256-086b-4528-a551-4927418a4b3c/4.png)