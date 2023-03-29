# Actividad 1 (Mapeo)

Dana Marian Rivera Oropeza - A00830027

Iniciamos con la limpieza de las variables y la pantalla de códigos anteriores e iniciamos la instrucción tic con la que nos aseguramos que el código regrese el tiempo de ejecución total hasta que encuentre a su contraparte tac al final del código.

``` matlab
clear all
close all
clc

tic
```

Creamos las variables simbólicas que representan las tres posiciones del vector de movimiento en 3D donde las primeras dos nos muestran la posición en X y Y respectivamente, y el último de sus elementos nos representa el ángulo en el que se va a rotar con respecto a la matriz de movimiento en Z.

``` matlab
syms x(t) y(t) th(t)  t
```

Se generan los vectores de posición que es sencillamente colocar las variables simbólicas generadas en el punto anterior a un vector siguiendo el orden correspondiente, esto para el vector de posición, en el caso del vector de velocidades se genera a partir de la primera derivada de los valores del primero de los vectores y después agregamos el vector de posición y la matriz de movimiento en Z ya que es el único plano en el que puede moverse por su naturaleza de movimiento en dos dimensiones.

``` matlab
  xi_inercial= [x; y; th];
  disp('Coordenadas generalizadas');
  pretty (xi_inercial);

  xip_inercial= diff(xi_inercial, t);
  disp('Velocidades generalizadas');
  pretty (xip_inercial);

 
P(:,:,1)= [x;y;th]; 
R(:,:,1)= [cos(th) -sin(th)  0;
           sin(th)  cos(th)  0;
           0        0        1];
```

Se realiza la transformación del vector de posición con las variables simbólicas con respecto a la matriz de rotación en Z, esto porque se considera las coordenadas dadas como una especie de punto de origen, se realiza la transformación buscando obtener la perspectiva del objeto que se está moviendo.

``` matlab
xi_local=R(:,:,1)*P(:,:,1)
```

Finalmente le damos valores reales al proceso realizado arriba en el código y obtenemos el tiempo de ejecución por medio de la instrucción toc, complemento de tic.

``` matlab
x1 = 1;   
y1 = 1;  
th1= 45;   

Pos_1=[x1; y1; th1];
Rot_1= [cos(th1) -sin(th1) 0;
        sin(th1)  cos(th1) 0;
        0         0      1];
 
xi_local_1=Rot_1*Pos_1

magnitud= sqrt(xi_local_1(1)^2 + xi_local_1(2)^2)

inv_Rot_1= inv(Rot_1);
xi_inercial_1= inv_Rot_1*xi_local_1

 toc
```

### Resultados

a) (-5,9,-2°)
![image](https://user-images.githubusercontent.com/100874942/228392813-7277cb9d-5aa8-4197-91d1-1e99d1210165.png)

b) (-3,8,63°)
![image](https://user-images.githubusercontent.com/100874942/228392884-bfd64b2c-d144-4e4f-90c9-9cdea5a768ed.png)

c) (5,-2,90°)
![image](https://user-images.githubusercontent.com/100874942/228392938-694febbc-335e-4856-917e-df7adc3f1450.png)

d) (0,0,180°)
![image](https://user-images.githubusercontent.com/100874942/228392987-90e62377-2caa-44b3-8b3b-349dc568b4a6.png)

e) (-6,3,-55°)
![image](https://user-images.githubusercontent.com/100874942/228393070-17f0f779-47a7-4ac6-9bfd-3eeccd33662b.png)
