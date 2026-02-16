# Descripción del robot

El robot analizado es un manipulador plano de tres grados de libertad rotacionales y la configuración del robot se define mediante el vector:

RP = [0 0 0]

## Tipo de robot

<img width="1024" height="1024" alt="image" src="https://github.com/user-attachments/assets/6b46afc6-2fcf-4595-9fb3-bbaaf8214fc9" />


## Características del robot

El robot es un manipulador plano compuesto por tres eslabones conectados en serie y cada eslabón está unido mediante una junta rotacional, lo que permite al robot moverse dentro del plano XY. Debido a esta configuración, el efector final solo puede desplazarse en dos dimensiones y únicamente puede rotar alrededor del eje Z.

# Resultados obtenidos

En esta sección se analizan los resultados generados por la ejecución del código simbólico en MATLAB. Cada salida mostrada en la terminal corresponde a una etapa específica del proceso de modelado cinemático del robot y permite comprender cómo se obtiene la velocidad lineal y angular del efector final a partir de las variables articulares.

---

## Coordenadas generalizadas

Salida de MATLAB:

Coordenadas generalizadas  
(th1(t), th2(t), th3(t))

Esta salida representa el vector de coordenadas generalizadas del robot. Cada una de las variables θ₁(t), θ₂(t) y θ₃(t) corresponde al ángulo de una de las tres juntas rotacionales del manipulador. Al estar definidas como funciones del tiempo, estas variables describen la configuración del robot en cualquier instante. El conjunto de estos tres ángulos determina completamente la postura del robot en el plano.

---

## Velocidades generalizadas

Salida de MATLAB:

Velocidades generalizadas  
(d/dt th1(t), d/dt th2(t), d/dt th3(t))

Este resultado corresponde al vector de velocidades articulares, obtenido al derivar las coordenadas generalizadas con respecto al tiempo. Cada término representa la velocidad angular de una junta. Estas velocidades describen qué tan rápido se mueve cada articulación y son las variables de entrada del Jacobiano para calcular la velocidad del efector final.

---

## Matrices de transformación

Durante la ejecución del código, MATLAB muestra las matrices de transformación homogénea para cada junta. Estas matrices describen tanto la rotación como la traslación de cada eslabón respecto al anterior.

En la primera junta, la matriz local A1 representa la rotación del eslabón 1 por el ángulo θ₁ y su desplazamiento a lo largo de la longitud l₁. Como es la primera transformación, la matriz global T1 coincide con la local.

Al calcular la transformación global T2, MATLAB agrupa términos como senos y cosenos de la suma de ángulos. Esto indica que el segundo eslabón no solo depende de su propia articulación, sino también de la orientación del primero. El ángulo total del segundo eslabón es la suma de θ₁ y θ₂.

De manera similar, al calcular T3, se observa que el ángulo del efector final es la suma de los tres ángulos articulares. Esto ocurre porque el robot es una cadena cinemática en serie, donde cada eslabón acumula la rotación de los anteriores. Como resultado, la posición final del efector depende de la suma de las contribuciones de los tres eslabones.

---

## Jacobiano lineal obtenido de forma diferencial

El Jacobiano lineal se obtiene derivando la posición del efector final respecto a cada una de las coordenadas articulares. Este proceso determina cómo afecta cada junta al movimiento del efector final.

La primera columna del Jacobiano contiene términos asociados a las tres longitudes del robot. Esto ocurre porque la primera junta mueve todo el sistema, afectando a los tres eslabones. Cualquier cambio en θ₁ provoca un movimiento completo del robot.

La segunda columna solo contiene términos asociados a los eslabones 2 y 3. Esto indica que la segunda junta únicamente afecta la parte final del robot, sin influir en el eslabón 1.

La tercera columna contiene únicamente términos del eslabón 3, lo cual refleja que la tercera junta solo afecta la punta del robot, es decir, el efector final. Este comportamiento coincide con la estructura física del robot y confirma que el Jacobiano describe correctamente la influencia de cada junta.

---

## Jacobiano lineal obtenido de forma analítica

El Jacobiano obtenido de forma analítica coincide exactamente con el Jacobiano obtenido de forma diferencial. Esta coincidencia representa una verificación importante del modelo, ya que demuestra que tanto el método basado en derivadas parciales como el método geométrico producen el mismo resultado. Esto confirma que el modelo cinemático del robot es correcto.

---

## Jacobiano angular obtenido de forma analítica

El Jacobiano angular obtenido es:

[0 0 0  
 0 0 0  
 1 1 1]

Este resultado indica que todas las juntas del robot contribuyen únicamente con rotación alrededor del eje Z. No existe rotación en los ejes X ni Y, lo cual es consistente con el hecho de que el robot es plano. La velocidad angular total del efector final es la suma de las velocidades de las tres juntas.

---

## Velocidad lineal obtenida mediante el Jacobiano

La velocidad lineal del efector final se obtiene al multiplicar el Jacobiano lineal por el vector de velocidades articulares. El resultado muestra que la velocidad lineal es una combinación de las longitudes de los eslabones, las funciones trigonométricas de los ángulos y las velocidades articulares.

Desde el punto de vista físico, cada junta genera una velocidad tangencial en el efector final. Estas contribuciones se suman para producir la velocidad total. Si se mueve únicamente la primera junta, todo el robot se desplaza. En cambio, si solo se mueve la tercera junta, el movimiento se limita a la punta del robot.

---

## Velocidad angular obtenida mediante el Jacobiano

La velocidad angular obtenida es:

[0  
 0  
 θ̇₁ + θ̇₂ + θ̇₃]

Este resultado muestra que el efector final únicamente posee velocidad angular alrededor del eje Z. No existe rotación en los ejes X ni Y, lo cual es consistente con la configuración plana del robot. La velocidad angular total es la suma de las velocidades de las tres juntas.

---

## Interpretación global del resultado

Los resultados muestran que el robot solo puede moverse en el plano XY, ya que todas sus juntas son rotacionales y están alineadas con el eje Z. Por esta razón, la velocidad lineal del efector final no tiene componente en Z. Asimismo, la velocidad angular solo existe alrededor del eje Z.

El comportamiento observado coincide con el modelo teórico de un robot plano tipo RRR. La velocidad lineal resulta de la suma de las contribuciones de cada junta, mientras que la velocidad angular es la suma directa de las velocidades articulares. Esto confirma que el modelo cinemático y el cálculo del Jacobiano se realizaron correctamente.

