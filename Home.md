# Practica 2: Contador de velocidad variable
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En esta practica vamos a realizar un sistema basado en un microcontrolador, este sistema se encargara de incrementar un contador cada cierto tiempo. Este contador podrá ser modificado por el usuario mediante el uso de dos push-buttons, uno para aumentar la velocidad y el otro para disminuirla, el contador se mostrara en un display de 7 segmentos e indicara la velocidad seleccionada por el usuario utilizando Leds. En este caso utilizaremos:
* Protoboard
* ATmega 328p
* 2 push-buttons
* Display de 7 segmentos Ánodo común
* Resistencias de 330 Ohms
* 6 Leds

### Objetivo
El objetivo de esta practica es familiarizarse con el uso y la programación de "delays" para generar retrasos en la ejecución de algún sistema.

### Desarrollo
1.- El sistema cuenta con 5 velocidades. Una velocidad intermedia de 1 segundo predefinida por default, 2 velocidades mayores y
dos menores. Las velocidades quedarán: 10-5-1-0.5-0.1 seg.

2.- Para lograr esto, nosotros calculamos el tiempo que tardaba la computadora en realizar las instrucciones y basándonos en esto sacamos el equivalente en ciclos que seria 0.1 seg, una vez que obtuvimos esta información procedimos a hacer las operaciones necesarias para las velocidades restantes. 

3.- La idea fue realizar multiplicaciones de 0.1 seg por las veces que se tenia que multiplicar para llegar al valor de tiempo que queríamos, creando así las 5 velocidades necesarias del sistema.

4.- El conteo se realizo en un decremento de 9 a 0 y se mostro en un display de 7 segmentos, cada vez que el display llega a 0 la cuenta se reinicia.

5.- Se utilizaron 5 pines del puerto B como salida, se conectaron 5 Leds a los pines de este puerto para poder señalar en que velocidad se encuentra trabajando el contador. Estos Leds permanecen encendidos en todo momento.

6.- Al puerto C se le puso un valor de 0xFC, con este valor se declaro que los pines 0 y 1 son entradas, pues son los pines que se utilizaron para los push buttons. Además se utilizo un 6 Led que se conecto al pin 3 del puerto C que parpadea a la velocidad en la cual el contador esta funcionando, de este modo podemos comprobar mediante un osciloscopio la velocidad.
 
En resumen, se realizo un contador de 9 a 0, con 5 velocidades, 2 botones que permiten aumentar y disminuir la
velocidad. El valor del contador se mostrará en un display de 7 segmentos y se mostrará mediante pines
de un puerto la velocidad actual.

## Esquemático de conexiones de AVR en Arduino UNO
![image](https://user-images.githubusercontent.com/99905630/157745635-46700426-239b-418b-854c-34c0c7843ab3.png)

## Esquemático de conexiones de la practica
![image](https://user-images.githubusercontent.com/99905630/157757028-cab94e5a-f2e1-4755-8e38-810a03c78461.png)

## Esquemático de conexiones en físico
![WhatsApp Image 2022-03-10 at 15 25 23](https://user-images.githubusercontent.com/99905630/157757384-e29ec4dc-93aa-48ec-b764-9ebe586b0b7d.jpeg)
![WhatsApp Image 2022-03-10 at 15 25 24](https://user-images.githubusercontent.com/99905630/157757406-ea577361-e9af-4bf5-85f6-c889ad7c9e06.jpeg)
![WhatsApp Image 2022-03-10 at 15 25 24 (1)](https://user-images.githubusercontent.com/99905630/157757576-c83b5131-ac90-4dfd-8fa5-99fadee82415.jpeg)

## Resultados obtenidos en el osciloscopio
# Medición de Velocidad 1, Vel = 0.1 seg
![TEK00005](https://user-images.githubusercontent.com/99905630/157759066-a337f11d-b0e6-41c0-bd52-ea73138ded6c.PNG)

## Medición de Velocidad 2, Vel = 0.5 seg
![TEK00001](https://user-images.githubusercontent.com/99905630/157758966-519b4c23-2e8f-4f7e-b19f-60e6d114ef5f.PNG)

## Medición de Velocidad 3, Vel = 1 seg
![TEK00000](https://user-images.githubusercontent.com/99905630/157759047-9e1db911-6275-4f37-8737-5daeb354fc78.PNG)

## Medición de Velocidad 4, Vel = 5 seg
![TEK00002](https://user-images.githubusercontent.com/99905630/157758992-0be4ff69-a605-4f9c-93b0-37aa5497b38e.PNG)

## Medición de Velocidad 5, Vel = 10 seg
![TEK00003](https://user-images.githubusercontent.com/99905630/157759020-2b3a7c79-843b-4fc9-a745-83f71c9f2d62.PNG)



## Preguntas y resultados
* ¿Generaste los retrasos de forma individual? ¿Qué harías si tuvieras que hacer 100 diferentes retrasos?

Si, fue una manera bastante sencilla de poder lograr que las velocidades funcionaran correctamente, al generar los retrasos de forma individual y obtener el de 0.1 seg con el método que vimos en clase. El siguiente paso solo fue multiplicar esa velocidad por en numero de veces que se necesitara para poder obtener la velocidad deseada, por lo que solamente necesitaríamos seguir multiplicando esa velocidad base por cada uno de los 100 diferentes retrasos para obtener las diferentes velocidades requeridas. 

* Menciona algún otro problema presentado y la forma de solucionarlo

Uno de los problemas que se nos presento fue a la hora de hacer que los leds parpadearan a la velocidad en que se estaba realizando la cuenta, ya que para encender los leds estábamos ejecutando la instrucción en la parte de las velocidades, sin embargo esto no nos dejaba hacer parpadear los Leds ya que solamente tomaba el primer valor que utilizamos para hacer encender los Leds, la solución fue utilizar otra salida, en este caso modificamos el puerto C para no fuera solamente de entrada, sino que tuviéramos 2 pines como entradas para los push buttons y el resto del puerto como salida. De este modo logramos encender el Led y que parpadeara a la velocidad en la que la cuenta se estaba efectuando y logramos mantener prendido el led de la velocidad a la que iba.

## Video
https://youtu.be/2NcjzCPZZFE 