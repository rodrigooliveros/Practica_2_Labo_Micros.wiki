# Practica 2: Contador de velocidad variable
* Sebastián Llanos Arroyo A01731093
* Rodrigo Emmanuel Oliveros Vazquez A01329696

En esta practica vamos a realizar un sistema basado en un microcontrolador, este sistema se encargara de incrementar un contador cada cierto tiempo. Este contador podrá ser modificado por el usuario mediante el uso de dos push-buttons, uno para aumentar la velocidad y el otro para disminuirla, el contador se mostrara en un display de 7 segmentos e indicara la velocidad seleccionada por el usuario utilizando Leds. En este caso utilizaremos:
* Protoboard
* ATmega 328p
* 2 push-buttons
* Display de 7 segmentos Ánodo común
* Resistencias de 330 Ohms
* 5 Leds

### Objetivo
El objetivo de esta practica es familiarizarse con el uso y la programación de "delays" para generar retrasos en la ejecución de algún sistema.

### Desarrollo
1.- El sistema contará con 5 velocidades. Una velocidad intermedia de 1 segundo, 2 velocidades mayores y
dos menores. Las velocidades quedarán: 10-5-1-0.5-0.1 seg.

2.- Para lograr esto, puede hacer uso de la instrucción NOP y de la anidación de etiquetas. Recuerde que
cada instrucción tiene un número de ciclos específicos para su ejecución, por lo que debe de ser considerado
para la determinación del tiempo de latencia.

3.- La idea es crear un ciclo pequeño, por ejemplo 10mS y repetirlo tantas veces como sea necesario para
alcanzar los tiempos solicitados.

4.- El conteo será sólo de 9 {0 y se mostrará en un display de 7 segmentos (Puede hacer uso del código de
la practica anterior)

5.- Hará uso de otros 5 pines para indicar, mediante leds, en todo momento la velocidad a la que se
encuentra el sistema.

6.- En resumen, un contador de 9 a 0, con 5 velocidades, 2 botones que permiten aumentar y disminuir la
velocidad. El valor del contador se mostrará en un display de 7 segmentos y se mostrará mediante pines
de un puerto la velocidad actual. Encender un led por cada velocidad.

7.- Revise las herramientas de debugging que están disponibles para seleccionar la que más le convenga.

## Esquemático de conexiones de AVR en Arduino UNO

## Esquemático de conexiones de la practica

## Esquemático de conexiones en físico

### Preguntas y resultados
* ¿Generaste los retrasos de forma individual? ¿Qué harías si tuvieras que hacer 100 diferentes retrasos?

* Menciona algún otro problema presentado y la forma de solucionarlo
