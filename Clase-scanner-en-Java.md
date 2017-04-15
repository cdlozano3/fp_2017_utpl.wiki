# Scanner en Java
La clase scanner en Java nos sirve para leer los bytes y transformarlos en valores primitivos como son:
- Valores Booleanos
- Valores String
- Valores enteros (int)
- Valores Double

La clase Scanner se utiliza de la siguiente manera:
Se encuentra en el paquete java.util por lo tanto se debe incluir al inicio del programa la instrucción
**import java.util.Scanner;**

A continuación lo que debemos de hacer es crear un objeto de la clase Scanner asociado al dispositivo de entrada que vamos a utilizar, es decir teclado, mouse, etc... cómo por ejemplo:
**Scanner teclado = new Scanner(System.in);**
Lo que estamos haciendo es a la variable TECLADO de clases Scanner dandole un valor, este valor va a ser el cuál contenga System.in. Lo que la computadora hace es convertir en bytes la información que proporciona el Usuario presionando una tecla (la cuál es este caso ya que el dispositivo de entrada en el teclado, pero también puede ser el mouse, la computadora transforma la información en bytes que el usuario proporciona con un click), estos bytes se almacenan en System.in y se asignan a la variable teclado.

La palabra New que se encuentra seguido del parentesis lo que hace es crear otro objeto que simplemente reserva un espacio en la memoria para guardar los datos que se almacenan en System.in.

La clase Scanner proporciona diferentes métodos que sirven para convertir los bytes en valores más útiles, estos son:
-nextByte
-nextDouble
-nextFloat
-nextInt
-nextLine
-nextLong
