# Práctica 3: Mecánica Newtoniana (Plano inclinado)
## Objetivo:
1. Implementar en una plataforma de desarrollo de videojuegos (game engine) situaciones que
involucren las Leyes de Newton
## Fórmulas utilizadas:
* Para la realización de esta práctica se utilizaron las fórmulas según el diagrama de fuerzas de un objeto en un plano inclinado, con coeficiente fricción, masa y ángulo de inclinación variable (similar al de la foto):

[Simulador utilizado para comprobar funcionalidades](https://www.geogebra.org/m/mmghBE5w)

* FN = m * g * cos(alpha)
* Wx = m * g * sin(alpha)
* Ff = mi * N
* a = (Wx - Ff) / m

## Implementación
* Para la implementación de esta práctica se utilizó Godot Engine, en formato 2D:
1. Los actores principales en la escena son los nodos de cuerpo (KinematicBody2D) y piso (TileMap), se utilizaron Etiquetas para el despliegue de las variables.

Escena:

2. Globales.gd

* En este script se guardan las variables que estarán utilizando los nodos plano y cuerpo, también se implementarán las funcionalidades para incrementar o decrementarlas:


* Se colocaron límites en las variables para evitar salir de lo que puede ser un movimiento real, como evitar que la masa sea negativa o 0, o colocar un coeficiente de fricción muy grande:

3. Node2D.gd
* En este script se va actualizando el plano en la escena, según el valor que tenga en ese momento, al dar en la tecla 'arriba'.
* También se instancia la escena del cuerpo que se estará moviendo al presionar la tecla 'espacio' o 'Enter'.



