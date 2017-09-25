Para la puesta en marcha se necesitará:

##  1.  Arrancar el servidor.

Para arrancar el servidor es necesario ejecutar `AmbuPlannerController`
```
./path/ambuPlanner/src/com.example.ambuplaner/controllers/AmbuPlannerController
```

## 2.  Iniciar cliente.

```
$ cd client
$ ng serve
```

## Ejemplo de funcionamiento.


Un ejemplo para ejecutar la aplicación sería el siguiente:

Nodos:
```
[[1, null, null, null, null, null, null, null, null, 4], [null, "B", "B", null, "B", "B", null, "B", "B", null, "B", "B", null], [null, "B", "B", null, "B", "B", null, "B", "B", null, "B", "B", null], [null, null, null, null, null, null, null, null, null, null], [null, "B", "H", 2, "B", "B", null, "B", "B", null, "B", "B", null], [null, "B", "B", null, "B", "B", null, "B", "B", null, "H", "B", null], [null, null, null, null, null, null, null, 3, null, null], [null, "B", "B", null, "B", "B", null, "B", "B", null, "B", "B", null], [null, "B", "B", null, "B", "B", null, "B", "H", null, "B", "B", null],[5, null, null, null, null, null, null, 6, null, null]]
```
Notificaciones:
```
[[1, 4, 4], [5, 1, 7], [20, 4, 9]]
```
Desde la dirección [http://localhost:4200](http://localhost:4200) se podrá acceder al cliente.