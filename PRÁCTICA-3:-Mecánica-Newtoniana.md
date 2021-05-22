# Práctica 3: Mecánica Newtoniana (Plano inclinado)
## Objetivo:
1. Implementar en una plataforma de desarrollo de videojuegos (game engine) situaciones que
involucren las Leyes de Newton
## Fórmulas utilizadas:
* Para la realización de esta práctica se utilizaron las fórmulas según el diagrama de fuerzas de un objeto en un plano inclinado, con coeficiente fricción, masa y ángulo de inclinación variable (similar al de la foto):

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/d_f.PNG)

[Simulador utilizado para comprobar funcionalidades](https://www.geogebra.org/m/mmghBE5w)

* FN = m * g * cos(alpha)
* Wx = m * g * sin(alpha)
* Ff = mi * N
* a = (Wx - Ff) / m

## Implementación
* Para la implementación de esta práctica se utilizó Godot Engine, en formato 2D:
1. Los actores principales en la escena son los nodos de cuerpo (KinematicBody2D) y piso (TileMap), se utilizaron Etiquetas para el despliegue de las variables.

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/n1.PNG)

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/n2.PNG)

Escena:

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/escena.PNG)

2. Globales.gd

* En este script se guardan las variables que estarán utilizando los nodos plano y cuerpo, también se implementarán las funcionalidades para incrementar o decrementarlas:

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/globales.PNG)

* Se colocaron límites en las variables para evitar salir de lo que puede ser un movimiento real, como evitar que la masa sea negativa o 0, o colocar un coeficiente de fricción muy grande:

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/limites.PNG)

3. Node2D.gd
* En este script se va actualizando el plano en la escena, según el valor que tenga en ese momento, al dar en la tecla 'arriba'.
* También se instancia la escena del cuerpo que se estará moviendo al presionar la tecla 'espacio' o 'Enter'.

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/node2d.PNG)

4. Plano_inclinado.gd
* Aquí se actualizan las etiquetas de la escena:

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/etiquetas.PNG)

5. cuerpo.gd
* En este script se implementan todas las ecuaciones presentadas en esta hoja.
* En la función _ready()_, que se ejecuta sólo una vez al comienzo de la escena, se calculan las fuerzas que actúan sobre el cuerpo según lo registrado en las variables globales de Globales.gd, así nos aseguramos que cuando el objeto entre a la escena tenga los valores que asignamos:

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/ready.PNG)

_Nota:_ La fuerza normal la hacemos negativa por la configuración del plano coordenado de Godot.

* En la función _physics_process()_ movemos nuestro objeto sobre el plano, con la fórmula:

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/pos.PNG)

_pos = (a * t^2)/2_

* Cuando el ángulo de inclinación es cambiada por el usuario, eliminamos el objeto, esto para que no intervenga con el siguiente experimento.

![](https://github.com/arianaishmo/Newt_practica/blob/main/ss/free.PNG)



