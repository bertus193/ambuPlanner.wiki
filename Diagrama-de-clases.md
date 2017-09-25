El diagrama de clases es el siguiente:


![screen shot 2017-09-25 at 22 11 24](https://user-images.githubusercontent.com/22213393/30828625-8a3f69b2-a23e-11e7-990f-94b10171ee69.png)


## MapRequest

Clase utilizada para encapsular los `JSON` vía `POST` del cliente en un objeto.

## App

Clase principal de la aplicacion, contiene el array de [mapas](#appmap) notificaciones que se utilizará en toda la aplicación.

## AppLaunch

Clase llamada desde el controlador para iniciar la aplicación.

## WebConfig

Configuración del controlador, se ha añadido para aceptar peticiones del cliente.

## AppMap

Contiene una lista de nodos. Cada mapa contiene su lista de [nodos](#abstractnode).

## Ambulance

Contiene la ruta de la ambulancia, contiene 4 nodos para conocer en cualquier movimiento donde empezó originalmente, desde qué posición empezó a moverse en un movimiento concreto y al igual con el destino.

## AbstractNode

Se ha factorizado `Node` por si se desean añadir distintos tipos de nodos.