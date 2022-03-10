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

## Esquemático de conexiones en físico

### Preguntas y resultados
* ¿Generaste los retrasos de forma individual? ¿Qué harías si tuvieras que hacer 100 diferentes retrasos?

* Menciona algún otro problema presentado y la forma de solucionarlo
