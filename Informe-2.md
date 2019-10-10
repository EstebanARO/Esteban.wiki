# **EXPERIENCIA 2, ROBÓTICA**
## PROGRAMACIÓN BÁSICA CON ARDUINO
***
## Resumen
Un arduino se puede definir como una placa con entradas y salidas, analógicas y digitales, basada en un lenguaje de programación para dispositivos electrónicos. Esta plataforma con microcontrolador está diseñada para facilitar el uso de la electrónica y controlar procesos, por lo que los códigos de programación que se pueden integrar a esta placa van desde cumplir operaciones básicas hasta las más complejas como las que son para aparatos electrónicos.

En este informe se expondrá una operación básica para arduinos: controlar y coordinar el encendido y apagado de un led. Junto a esto se mostrará el circuito utilizado para esta operación y el código para llevar a cabo esta función.

## Objetivos
### Objetivo general
Aprender acerca de la programación de arduinos mediante la creación de un código básico
### Objetivos específicos
Entender qué es un arduino mediante su definición

Comprender qué es un led y cómo funciona

Creación de un código de programación con ciclo "for"

Integración de un código a la placa arduino mediante el programa computacional Arduino

## Método experimental
Para controlar el encendido y apagado de un led se recurrirá a distintos dispositivos electrónicos; pero
**¿Qué es un led?**
La palabra LED son las siglas para la expresión inglesa _light-emitting diode_, o "diodo emisor de luz" en español, y consiste en un diodo que cuando recibe tensión genera luz.
**¿Cómo funciona?**
Esta válvula de dos electrodos permite el paso de la corriente solamente en un sentido; cuando se le aplica tensión a alguna de sus dos terminales, la recombinación de sus electrones provoca la liberación de energía en forma de protones.

Este led se instalará en una tarjeta de prototipo, la cual llevará también una resistencia. Esta tarjeta se conectará al arduino mediante cables que irán a los terminales GND y 13. Esta instalación se hará de la forma que se aprecia en el siguiente esquema:

![](https://github.com/EstebanARO/Esteban/blob/master/arduino.jpg)

Una vez hecho esto, la placa se conectará a un computador mediante el puerto USB y se abrirá el programa Arduino. En esta plataforma es donde se introducirá el código de programación para la coordinación del encendido y apagado de la luz led. Este código consistirá en el parpadeo de la luz, y al pasar cada ciclo, los parpadeos tomarán más tiempo, es decir, el led pasará cada vez más tiempo apagado y más tiempo encendido hasta que finalice el ciclo "for". El código que contiene este programa es el siguiente:

![](https://github.com/EstebanARO/Esteban/blob/master/codigo.jpg)

## Conclusiones
Este código de programación es una base para comenzar a utilizar arduino; a partir de esta secuencia de pasos se puede programar un conjunto de luces con órdenes específicas, como sucede con los semáforos, y así programar redes enteras.

De esta manera, se cumplen los objetivos de la experiencia y se aprehende la base para comenzar a utilizar las placas arduino.




