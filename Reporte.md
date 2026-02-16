## Descripción del robot

Este proyecto presenta el análisis cinemático de un manipulador plano con tres articulaciones rotacionales y el objetivo principal es obtener la velocidad lineal y angular del efector final a partir de las velocidades articulares, utilizando matrices de transformación homogénea y el Jacobiano, la configuración del robot se define mediante el vector:

RP = [0 0 0]

---

## Tipo de robot

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/6b46afc6-2fcf-4595-9fb3-bbaaf8214fc9" />


El robot es un manipulador plano compuesto por tres eslabones conectados en serie y cada eslabón está unido mediante una junta rotacional, lo que permite al robot moverse dentro del plano XY, debido a esta configuración, el efector final solo puede desplazarse en dos dimensiones y únicamente puede rotar alrededor del eje Z.


---
### Salida de MATLAB:

* Coordenadas generalizadas  
(th1(t), th2(t), th3(t))

Esta salida representa el vector de coordenadas generalizadas del robot. Cada una de las variables θ₁(t), θ₂(t) y θ₃(t) corresponde al ángulo de una de las tres juntas rotacionales del manipulador. Al estar definidas como funciones del tiempo, estas variables describen la configuración del robot en cualquier instante, el conjunto de estos tres ángulos determina completamente la postura del robot en el plano.

---


* Velocidades generalizadas 

 
(d/dt th1(t), d/dt th2(t), d/dt th3(t))

Este resultado corresponde al vector de velocidades articulares, obtenido al derivar las coordenadas generalizadas con respecto al tiempo. Cada término representa la velocidad angular de una junta y estas velocidades describen qué tan rápido se mueve cada articulación y son las variables de entrada del Jacobiano para calcular la velocidad del efector final.

---
* Matrices de transformación

Durante la ejecución del código, MATLAB muestra las matrices de transformación homogénea para cada junta, estas matrices describen tanto la rotación como la traslación de cada eslabón respecto al anterior.

En la primera junta, la matriz local A1 representa la rotación del eslabón 1 por el ángulo θ₁ y su desplazamiento a lo largo de la longitud l₁, como es la primera transformación, la matriz global T1 coincide con la local.

Al calcular la transformación global T2, MATLAB agrupa términos como senos y cosenos de la suma de ángulos, esto indica que el segundo eslabón no solo depende de su propia articulación, sino también de la orientación del primero

Al calcular T3, se observa que el ángulo del efector final es la suma de los tres ángulos articulares, porque el robot es una cadena cinemática en serie, donde cada eslabón acumula la rotación de los anteriores.

---

*  Jacobiano lineal obtenido de forma diferencial

El Jacobiano lineal se obtiene derivando la posición del efector final respecto a cada una de las coordenadas articulares, este proceso determina cómo afecta cada junta al movimiento del efector final.

La primera columna del Jacobiano contiene términos asociados a las tres longitudes del robot, porque la primera junta mueve todo el sistema, afectando a los tres eslabones y cualquier cambio en θ₁ provoca un movimiento completo del robot.

La segunda columna solo contiene términos asociados a los eslabones 2 y 3, esto indica que la segunda junta únicamente afecta la parte final del robot, sin influir en el eslabón 1.

La tercera columna contiene únicamente términos del eslabón 3, lo cual refleja que la tercera junta solo afecta la punta del robot, es decir, el efector final, este comportamiento coincide con la estructura física del robot y confirma que el Jacobiano describe correctamente la influencia de cada junta.

---

*  Jacobiano lineal obtenido de forma analítica

El Jacobiano obtenido de forma analítica coincide exactamente con el Jacobiano obtenido de forma diferencial y representa una verificación importante del modelo, ya que demuestra que tanto el método basado en derivadas parciales como el método geométrico producen el mismo resultado.

---
*  Jacobiano angular obtenido de forma analítica

El Jacobiano angular obtenido es:

[0 0 0  
 0 0 0  
 1 1 1]

Este resultado indica que todas las juntas del robot contribuyen únicamente con rotación alrededor del eje Z y no existe rotación en los ejes X ni Y, lo cual es consistente con el hecho de que el robot es plano, la velocidad angular total del efector final es la suma de las velocidades de las tres juntas.

---
*  Velocidad lineal obtenida mediante el Jacobiano

 El resultado muestra que la velocidad lineal es una combinación de las longitudes de los eslabones, las funciones trigonométricas de los ángulos y las velocidades articulares y desde el punto de vista físico, cada junta genera una velocidad tangencial en el efector final y estas contribuciones se suman para producir la velocidad total, si se mueve únicamente la primera junta, todo el robot se desplaza, en cambio, si solo se mueve la tercera junta, el movimiento se limita a la punta del robot.

---
* Velocidad angular obtenida mediante el Jacobiano

La velocidad angular obtenida es:

[0  
 0  
 θ̇₁ + θ̇₂ + θ̇₃]

Este resultado muestra que el efector final únicamente posee velocidad angular alrededor del eje Z. No existe rotación en los ejes X ni Y, lo cual es consistente con la configuración plana del robot y la velocidad angular total es la suma de las velocidades de las tres juntas.

---
*  Interpretación global del resultado

Los resultados muestran que el robot solo puede moverse en el plano XY, ya que todas sus juntas son rotacionales y están alineadas con el eje Z, por esta razón, la velocidad lineal del efector final no tiene componente en Z, asimismo, la velocidad angular solo existe alrededor del eje Z.

El comportamiento observado coincide con el modelo teórico de un robot plano tipo RRR. La velocidad lineal resulta de la suma de las contribuciones de cada junta, mientras que la velocidad angular es la suma directa de las velocidades articulares


---


Coordenadas generalizadas
(th1(t), th2(t), th3(t))

Velocidades generalizadas
/  d          d          d        \
| -- th1(t), -- th2(t), -- th3(t) |
\ dt         dt         dt        /

Matriz de Transformación local A1
/ cos(th1(t)), -sin(th1(t)), 0, l1 cos(th1(t)) \
|                                              |
| sin(th1(t)),  cos(th1(t)), 0, l1 sin(th1(t)) |
|                                              |
|      0,            0,      1,        0       |
|                                              |
\      0,            0,      0,        1       /

Matriz de Transformación global T1
/ cos(th1(t)), -sin(th1(t)), 0, l1 cos(th1(t)) \
|                                              |
| sin(th1(t)),  cos(th1(t)), 0, l1 sin(th1(t)) |
|                                              |
|      0,            0,      1,        0       |
|                                              |
\      0,            0,      0,        1       /

Matriz de Transformación local A2
/ cos(th2(t)), -sin(th2(t)), 0, l2 cos(th2(t)) \
|                                              |
| sin(th2(t)),  cos(th2(t)), 0, l2 sin(th2(t)) |
|                                              |
|      0,            0,      1,        0       |
|                                              |
\      0,            0,      0,        1       /

Matriz de Transformación global T2
/ #2, -#1, 0, l1 cos(th1(t)) + l2 #2 \
|                                    |
| #1,  #2, 0, l1 sin(th1(t)) + l2 #1 |
|                                    |
|  0,  0,  1,            0           |
|                                    |
\  0,  0,  0,            1           /

where

   #1 == sin(th1(t) + th2(t))

   #2 == cos(th1(t) + th2(t))


Matriz de Transformación local A3
/ cos(th3(t)), -sin(th3(t)), 0, l3 cos(th3(t)) \
|                                              |
| sin(th3(t)),  cos(th3(t)), 0, l3 sin(th3(t)) |
|                                              |
|      0,            0,      1,        0       |
|                                              |
\      0,            0,      0,        1       /

Matriz de Transformación global T3
/ #2, -#1, 0, l1 cos(th1(t)) + l3 #2 + l2 cos(th1(t) + th2(t)) \
|                                                              |
| #1,  #2, 0, l1 sin(th1(t)) + l3 #1 + l2 sin(th1(t) + th2(t)) |
|                                                              |
|  0,  0,  1,                         0                        |
|                                                              |
\  0,  0,  0,                         1                        /

where

   #1 == sin(th1(t) + th2(t) + th3(t))

   #2 == cos(th1(t) + th2(t) + th3(t))


Jacobiano lineal obtenido de forma diferencial
/ - l1 sin(th1(t)) - #1 - l2 sin(th1(t) + th2(t)), - #1 - l2 sin(th1(t) + th2(t)), -#1 \
|                                                                                      |
|  l1 cos(th1(t)) + #2 + l2 cos(th1(t) + th2(t)),   #2 + l2 cos(th1(t) + th2(t)),   #2 |
|                                                                                      |
\                        0,                                       0,                0  /

where

   #1 == l3 sin(th1(t) + th2(t) + th3(t))

   #2 == l3 cos(th1(t) + th2(t) + th3(t))


Jacobiano lineal obtenido de forma analítica
/ - l1 sin(th1(t)) - #1 - l2 sin(th1(t) + th2(t)), - #1 - l2 sin(th1(t) + th2(t)), -#1 \
|                                                                                      |
|  l1 cos(th1(t)) + #2 + l2 cos(th1(t) + th2(t)),   #2 + l2 cos(th1(t) + th2(t)),   #2 |
|                                                                                      |
\                        0,                                       0,                0  /

where

   #1 == l3 sin(th1(t) + th2(t) + th3(t))

   #2 == l3 cos(th1(t) + th2(t) + th3(t))


Jacobiano ángular obtenido de forma analítica
/ 0, 0, 0 \
|         |
| 0, 0, 0 |
|         |
\ 1, 1, 1 /

Velocidad lineal obtenida mediante el Jacobiano lineal
/ - #4 (l3 sin(#1) + l2 sin(#2)) - #5 (l1 sin(th1(t)) + l3 sin(#1) + l2 sin(#2)) - l3 #3 sin(#1) \
|                                                                                                |
|  #4 (l3 cos(#1) + l2 cos(#2)) + #5 (l1 cos(th1(t)) + l3 cos(#1) + l2 cos(#2)) + l3 #3 cos(#1)  |
|                                                                                                |
\                                                0                                               /

where

   #1 == th1(t) + th2(t) + th3(t)

   #2 == th1(t) + th2(t)

         _________
          d
   #3 == -- th3(t)
         dt

         _________
          d
   #4 == -- th2(t)
         dt

         _________
          d
   #5 == -- th1(t)
         dt


Velocidad angular obtenida mediante el Jacobiano angular
/                 0                 \
|                                   |
|                 0                 |
|                                   |
| _________   _________   _________ |
|  d           d           d        |
| -- th1(t) + -- th2(t) + -- th3(t) |
\ dt          dt          dt        /
