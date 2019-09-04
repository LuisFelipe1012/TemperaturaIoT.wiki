Welcome to the TemperaturaIoT wiki!

SISTEMA DE MONITORIZACIÓN Y ALERTAS TEMPRANAS PARA RECINTOS CERRADOS

Federico Gomez Gomez, Felipe Martínez Garzón 

Resumen

El presente proyecto tiene como objetivo reunir todos los conocimientos vistos durante el primer corte, de forma que el estudiante pueda elaborar un sistema de monitorización de temperatura con una generación de alertas haciendo uso de la Raspberry Pi, la plataforma Node Red y con la implementación del sensor de temperatura ds18b20.

Introducción

El estudiante debe realizar los componentes de software y hardware del controlador de temperatura, con el fin de cumplir con los requerimientos del sistema, el montaje debe contar con un led que informe de las variaciones a determinada temperatura, el sensor ds18b20 y un pulsador que pueda desactivar la alarma; debe realizar un despliegue web por medio del Node Red para la monitorización y control del sistema.

Materiales utilizados

Computador
Raspberry pi 3
Sensor ds18b20
Protoboard
resistencias de 330 ohms
Led
Cables de conexión (de los componentes y nos necesarios para la raspberry)

DS18B20

Es un sensor de temperatura que permite mediciones entre -55 y 125 °C, se encuentra en dos empaquetados, en transistor y otro que está sellado en un envoltorio que permite sumergirlo. Funciona en modo 1-wire, es decir que para el envío y la recepción de los datos solo cuenta con un pin; en si, el sensor solo tiene tres conexiones, la mencionada previamente, vcc y gnd, tiene una precisión de +- 0.5 °C con una resolución de 12 bits, cuenta con un rango de funcionamiento de 3 a 5v, lo que permite su fácil uso en cualquier sistema de microcontroladores

Características:


Rango de temperatura: -55 a 125°C
Resolución: de 9 a 12 bits (configurable)
Interfaz 1-Wire (Puede funcionar con un solo pin)
Identificador interno único de 64 bits
Múltiples sensores puede compartir el mismo pin
Precisión: ±0.5°C (de -10°C a +85°C)
Tiempo de captura inferior a 750ms
Alimentación: 3.0V a 5.5V


Imágen 1. sensor con empaquetado sumergible


Imágen 2. sensor con empaquetado de transistor


Diagrama de bloques


Procedimiento

Para cumplir con lo propuesto en el laboratorio, se siguieron los siguientes pasos:

instalación de la librería para el sensor de temperatura

abrir el node red en raspbian
ir a las opciones
Abrir Manage palette
Install
Buscar ds18b20
Instalar la librería de preferencia

o desde la consola con el comando:

npm install node-red.contrib-ds18b20-sensor

montaje del sensor para su prueba con la librería
En este punto se realizó el montaje del sensor en la protoboard, además se realizó una red con dos nodos para verificar su correcto funcionamiento con la medición de la temperatura


Imágen 3. conexión del sensor ds18b20 a la Raspberry pi

Unión con el led y el pulsador para el controlador físico
Se montó, junto al sensor, un led y un pulsador, si la temperatura aumentaba más de un rango definido por el usuario, el led debe parpadear y poder apagar la alerta con el pulsador

Creación de la web
se crea una página con los nodos http del node red, se añade entre estos una función donde se va a agregar el código en HTML y JavaScript

Envío de datos a través del HTML 
se reciben los datos en la página para que sean almacenados y se pueda mantener el último valor medido, realizar un histórico de datos y tener una alerta de la temperatura

![](https://drive.google.com/drive/u/1/my-drive)