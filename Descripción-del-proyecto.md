AmbuPlanner
================

1. [Descripción](#1-descripci%C3%B3n)
2. [Herramientas utilizadas:](#2-herramientas-utilizadas)
3. [Funcionalidades.](#3-funcionalidades)
4. [Patrones utilizados.](#4-patrones-utilizados)

## 1. Descripción

AmbuPlanner es un sistema creado para mejorar el sistema de comunicación de ambulancias para poder realizar rutas en el menor tiempo posible. 

- Las ambulancia más cercana es enviada a recoger un paciente.
- Dicho paciente es trasladado al hospital más cercano utilizando la ruta óptima.
- Una vez es enviado el cliente, la ambulancia vuelve a su posición inicial.

![screen shot 2017-09-23 at 09 49 39](https://user-images.githubusercontent.com/22213393/30784201-594aa03a-a151-11e7-8e3c-ff832cb81d79.png)

Por ejemplo, la ambulancia escogida si aparece un paciente en la posición (1,7) será la 4.


## 2. Herramientas utilizadas:

Backend:
- Java.
- Spring Boot.
- IDE utilizado: intelliJ IDEA.

FrontEnd:
- AngularJS 4.
- TypeScript.
- Angular-Cli.

## 3. Funcionalidades.

- El mapa soporta distintos tamaños de array, escogerá el mayor y completará las casillas vacías con valores `null`
- La ruta de menor coste es calculada en cada paso.
- El cálculo de la ruta tiene en cuenta cualquier tipo de obstáculo: ambulancias, hospitales, paredes o cualquier otro.
- Algoritmo de búsqueda: A*
- El mapa puede puede tener tamaño variable.

![screen shot 2017-09-24 at 20 24 41](https://user-images.githubusercontent.com/22213393/30785438-fb0867bc-a166-11e7-9290-b9f679f959e7.png)
![screen shot 2017-09-24 at 20 24 38](https://user-images.githubusercontent.com/22213393/30785439-fb156d9a-a166-11e7-88d0-d3788c394157.png)

- Es posible mover cualquier ambulancia al mismo tiempo.
- Se diferencia el paso de encontrar un nuevo paciente y enviar una ambulancia a dicha posición (Al llamar a una ambulancia no es envíada en el mismo instante).
- El `backend` hará todas las operaciones.
- El `frontend` se encargará de renderizar los mapas.
- Notificaciones de error en el cliente, introduciendo valores vacíos o que no posean formato JSON.
- SPA.
- El cliente no requiere cambiar de ruta en el navegador.
- Los mapas son generados a partir del valor introducido en el cliente.

## 4. Patrones utilizados.

- Singleton: Al utilizar una `app` global en el proyecto solo es necesario ser instanciada una vez.
- Factoría: `AbstractNode` permite diversos tipos de nodos.


