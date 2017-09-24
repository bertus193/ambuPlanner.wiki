Para la puesta en marcha se necesitará:

 1. List item

.  Arrancar el servidor `Spring Boot` ejecutando `AmbuPlannerController`

```
./path/ambuPlanner/src/com.example.ambuplaner/controllers/AmbuPlannerController
```

2.  Iniciar cliente `Angular-Client` desde la carpeta `client`

```
$ cd client
$ ng serve
```

3. Configurar el array de nodos y notificaciones en
```
./path/ambuPlanner/src/com.example.ambuplaner/controllers/App -> initApp()
```

Un ejemplo sería:

```
[[1, null, null, null, null, null, null, null, null, 4], [null, "B", "B", null, "B", "B", null, "B", "B", null, "B", "B", null], [null, "B", "B", null, "B", "B", null, "B", "B", null, "B", "B", null], [null, null, null, null, null, null, null, null, null, null], [null, "B", "H", 2, "B", "B", null, "B", "B", null, "B", "B", null], [null, "B", "B", null, "B", "B", null, "B", "B", null, "H", "B", null], [null, null, null, null, null, null, null, 3, null, null], [null, "B", "B", null, "B", "B", null, "B", "B", null, "B", "B", null], [null, "B", "B", null, "B", "B", null, "B", "H", null, "B", "B", null],[5, null, null, null, null, null, null, 6, null, null]]
```

Desde la dirección [http://localhost:4200](http://localhost:4200) se podrá acceder al cliente.