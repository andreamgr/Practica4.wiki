# Descripción 
Se implementara un sistema basado en microcontrolador y desarrollado con el compilador XC8, que nos permitirá reproducir 3 melodías en una bocina o audífonos.

# Objetivo 
Hacer el uso de puertos, interrupciones y timers para el desarrollo de aplicaciones con una mayor complejidad, donde los tiempos son muy importantes.

# Material
* Protoboard
![](https://github.com/andreamgr/Practica4/blob/main/protoboard.jpg)
* PIC18F4550
![](https://github.com/andreamgr/Practica4/blob/main/PIC18.jpg)
* Push buttom
![](https://github.com/andreamgr/Practica4/blob/main/push.jpg)
* Bocina
![](https://github.com/andreamgr/Practica4/blob/main/audifonos.jpg)
# Desarrollo 
1. Buscamos las melodías que íbamos a mostrar y nos basamos en las frecuencias de la siguiente imagen.
![](https://github.com/andreamgr/Practica4/blob/main/1.jpeg)
2. Declaramos las variables y creamos dos funciones la de tocar nota y silencio en las cuales configuramos el periodo de la nota y su duración.
![](https://github.com/andreamgr/Practica4/blob/main/2.jpeg)  
3. En esta parte configuramos el Timer0.
![](https://github.com/andreamgr/Practica4/blob/main/3.jpeg)
4. Aquí se muestran las tres melodías con sus frecuencias correspondientes. Se tomo como valor base 500 de ahí dependiente de la nota incrementábamos o disminuíamos el valor.
![](https://github.com/andreamgr/Practica4/blob/main/4.jpeg)
5. Programamos los botones por medio de condicionales para mostrar la melodía en cada uno, igualmente programamos los botones para generar una pausa si es que así lo desea el usuario. 
![](https://github.com/andreamgr/Practica4/blob/main/5.jpeg)
6. Se implemento el código en Proteus para corroborar el resultado. 
![](https://github.com/andreamgr/Practica4/blob/main/6.jpeg)
7. Por último conectamos todo en la Protoboard, junto con un transistor que tuvimos que agregar como extra para controlar el flujo de la corriente.
# Preguntas & Resultados
1.  ¿Cómo se define la frecuencia base que genera el timer?
2.  ¿Cuántos timer hicieron falta para una buena reproducción de la melodía?
3.  Menciona algún otro problema presentado y la forma de solucionarlo
# Video Final
En el siguiente video se muestra la demostración de forma física.
**https://youtu.be/KObDs026Zdw**


