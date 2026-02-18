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

Muestra que el efector final únicamente posee velocidad angular alrededor del eje Z y no existe rotación en los ejes X ni Y, lo cual es consistente con la configuración plana del robot y la velocidad angular total es la suma de las velocidades de las tres juntas.

---
*  Interpretación global del resultado

Los resultados muestran que el robot solo puede moverse en el plano XY, ya que todas sus juntas son rotacionales y están alineadas con el eje Z, por esta razón, la velocidad lineal del efector final no tiene componente en Z, asimismo, la velocidad angular solo existe alrededor del eje Z.



---

---
* SECCIÓN 1 – Declaración de variables simbólicas

Se definen las variables articulares dependientes del tiempo, el tiempo y las longitudes de los eslabones. Esto permite trabajar con expresiones simbólicas del movimiento del robot.

```matlab

syms th1(t) th2(t) th3(t) t l1 l2 l3
```
---

* SECCIÓN 2 – Configuración del robot

Se define el tipo de cada articulación y El valor 0 representa una junta rotacional y 1 una prismática.


```matlab

RP=[0 0 0];
```
---

* SECCIÓN 3 – Coordenadas generalizadas

Se crea el vector de coordenadas articulares, que representa la configuración del robot.

```matlab

Q= [th1, th2, th3];
disp('Coordenadas generalizadas');
pretty (Q);
```
---



* SECCIÓN 4 – Velocidades generalizadas

Se calculan las velocidades articulares derivando las coordenadas respecto al tiempo.
```matlab

Qp= diff(Q, t);
disp('Velocidades generalizadas');
pretty (Qp);

```
---


* SECCIÓN 5 – Grados de libertad

Se obtiene el número de grados de libertad a partir del número de articulaciones.

```matlab

GDL= size(RP,2);
GDL_str= num2str(GDL);

```
---



* SECCIÓN 6 – Definición geométrica de las juntas

Se define la posición y rotación de cada junta respecto a la anterior.
```matlab

% Junta 1
P(:,:,1)= [l1*cos(th1); l1*sin(th1);0];
R(:,:,1)= [cos(th1) -sin(th1)  0;
           sin(th1)  cos(th1)  0;
           0         0         1];

% Junta 2
P(:,:,2)= [l2*cos(th2); l2*sin(th2);0];
R(:,:,2)= [cos(th2) -sin(th2)  0;
           sin(th2)  cos(th2)  0;
           0         0         1];

% Junta 3
P(:,:,3)= [l3*cos(th3); l3*sin(th3);0];
R(:,:,3)= [cos(th3) -sin(th3)  0;
           sin(th3)  cos(th3)  0;
           0         0         1];

```
---


* SECCIÓN 7 – Inicialización de matrices

Se crean las matrices de transformación y estructuras necesarias para la cinemática.
```matlab

Vector_Zeros= zeros(1, 3);

A(:,:,GDL)=simplify([R(:,:,GDL) P(:,:,GDL); Vector_Zeros 1]);
T(:,:,GDL)=simplify([R(:,:,GDL) P(:,:,GDL); Vector_Zeros 1]);

PO(:,:,GDL)= P(:,:,GDL); 
RO(:,:,GDL)= R(:,:,GDL); 
RO_inv(:,:,GDL)= R(:,:,GDL);

```
---


* SECCIÓN 8 – Cálculo de transformaciones

Se calculan las matrices de transformación locales y globales para obtener la cinemática directa.

```matlab

for i = 1:GDL
    i_str= num2str(i);

    % Matriz local Ai
    disp(strcat('Matriz de Transformación local A', i_str));
    A(:,:,i)=simplify([R(:,:,i) P(:,:,i); Vector_Zeros 1]);
    pretty (A(:,:,i));

    % Matriz global Ti
    try
       T(:,:,i)= T(:,:,i-1)*A(:,:,i);
    catch
       T(:,:,i)= A(:,:,i);
    end
    disp(strcat('Matriz de Transformación global T', i_str));
    T(:,:,i)= simplify(T(:,:,i));
    pretty(T(:,:,i))

    % Extracción de rotación y posición global
    RO(:,:,i)= T(1:3,1:3,i);
    RO_inv(:,:,i)= transpose(RO(:,:,i));
    PO(:,:,i)= T(1:3,4,i);
end

```
---

SECCIÓN 9 – Jacobiano diferencial

Se calcula el Jacobiano lineal mediante derivadas parciales de la posición del efector final.
```matlab

disp('Jacobiano lineal obtenido de forma diferencial');

Jv11= functionalDerivative(PO(1,1,GDL), th1);
Jv12= functionalDerivative(PO(1,1,GDL), th2);
Jv13= functionalDerivative(PO(1,1,GDL), th3);

Jv21= functionalDerivative(PO(2,1,GDL), th1);
Jv22= functionalDerivative(PO(2,1,GDL), th2);
Jv23= functionalDerivative(PO(2,1,GDL), th3);

Jv31= functionalDerivative(PO(3,1,GDL), th1);
Jv32= functionalDerivative(PO(3,1,GDL), th2);
Jv33= functionalDerivative(PO(3,1,GDL), th3);

jv_d=simplify([Jv11 Jv12 Jv13;
               Jv21 Jv22 Jv23;
               Jv31 Jv32 Jv33]);
pretty(jv_d);


```
---


* SECCIÓN 10 – Jacobiano analítico y velocidades del efector final

En esta sección se calcula el Jacobiano de forma analítica utilizando relaciones geométricas del robot, primero se inicializan las matrices del Jacobiano lineal y angular, donde cada columna corresponde a una articulación y luego se recorre cada junta del robot para calcular su contribución al movimiento final, todas las articulaciones son rotacionales, por lo que para cada una se utiliza la relación clásica del Jacobiano: la velocidad lineal se obtiene como el producto cruz entre el eje de rotación de la junta anterior y el vector que va desde esa junta hasta el efector final, mientras que la velocidad angular corresponde directamente a ese mismo eje de rotación, después de calcular cada columna del Jacobiano, las expresiones simbólicas se simplifican para obtener una forma más compacta, finalmente, se multiplican las matrices del Jacobiano lineal y angular por el vector de velocidades articulares, obteniendo así la velocidad lineal y la velocidad angular del efector final y esta sección es fundamental porque establece la relación directa entre las velocidades de las articulaciones y el movimiento del extremo del robot
```matlab

Jv_a(:,GDL)=PO(:,:,GDL);
Jw_a(:,GDL)=PO(:,:,GDL);

for k= 1:GDL
    if RP(k)==0 % Articulación rotacional
        try
            Jv_a(:,k)= cross(RO(:,3,k-1), PO(:,:,GDL)-PO(:,:,k-1));
            Jw_a(:,k)= RO(:,3,k-1);
        catch
            Jv_a(:,k)= cross([0,0,1], PO(:,:,GDL));
            Jw_a(:,k)=[0,0,1];
        end
        
    elseif RP(k)==1 % Articulación prismática
        try
            Jv_a(:,k)= RO(:,3,k-1);
        catch
            Jv_a(:,k)=[0,0,1];
        end
        Jw_a(:,k)=[0,0,0];
    end
end    

Jv_a= simplify (Jv_a);
Jw_a= simplify (Jw_a);

disp('Jacobiano lineal obtenido de forma analítica');
pretty (Jv_a);

disp('Jacobiano ángular obtenido de forma analítica');
pretty (Jw_a);

disp('Velocidad lineal obtenida mediante el Jacobiano lineal');
V=simplify (Jv_a*Qp');
pretty(V);

disp('Velocidad angular obtenida mediante el Jacobiano angular');
W=simplify (Jw_a*Qp');
pretty(W);

```
---


<img width="754" height="885" alt="image" src="https://github.com/user-attachments/assets/7a3434ee-6fde-455c-84ef-98fa6ab8cb15" />
<img width="717" height="828" alt="image" src="https://github.com/user-attachments/assets/6d98a26d-65b0-4084-a0a5-c2cb413d837d" />
<img width="974" height="832" alt="image" src="https://github.com/user-attachments/assets/531abdb9-f1c7-4ee9-81bd-03233e2b781c" />
<img width="1323" height="929" alt="image" src="https://github.com/user-attachments/assets/855c66f8-25db-44f2-a49b-81ce3b98560f" />
<img width="1439" height="488" alt="image" src="https://github.com/user-attachments/assets/8d7be881-a6a8-4801-a5f9-243a6bd2ae66" />
<img width="802" height="740" alt="image" src="https://github.com/user-attachments/assets/b26738cb-15a0-485a-a060-441890526114" />
<img width="850" height="411" alt="image" src="https://github.com/user-attachments/assets/11be2d93-32e3-4b96-8671-844984c26d3a" />
