# Open Shortest Path First (OSPF)

Es un protocolo de enrutamiento dinámico interno que utiliza un algoritmo de trayectoria más corta para construir y calcular rutas óptimas a todos los destinos conocidos. La trayectoria más corta se calcula mediante el algoritmo Dijkstra, cuando se presenta cualquier cambio en la topología de la red el algoritmo se recalcula. Para la evaluación de las rutas utiliza una métrica basada en el ancho de banda y congestión de los enlaces. Este protocolo utiliza los siguientes paquetes:

* **Paquetes Hello**: cada router envía periódicamente a sus vecinos un paquete que contiene el listado de vecinos reconocidos por el router, indicando el tipo de relación que mantiene con cada uno.
* **Paquetes de descripción de base de datos estado-enlace o DataBase Description**: se emplean en el intercambio de base de datos enlace-estado entre dos nodos, y permiten informar al otro nodo implicado en la sincronización acerca de los registros contenidos en la LSDB (Link State Database) propia, mediante un resumen de estos.
* **Paquetes de estado-enlace o Link State Advertisements (LSA)**: los cambios en el estado de los enlaces de un router son notificados a la red mediante el envío de mensajes LSA. Dependiendo del estado del router y el tipo de información transmitido en el LSA.

# Enhanced Interior Gateway Routing Protocol (EIGRP)

Es un protocolo de enrutamiento del tipo vector distancia y estado de enlace desarrollado por CISCO como una mejora al protocolo IGRP. Este protocolo utiliza el algoritmo difusor de actualizacion DUAL para calcular las mejoras rutas a cada punto de la red. EIGRP mantiene 3 tablas:

* **Tabla de vecinos**: mantiene la información de los routers adyacentes.
* **Tabla de encaminamiento**: contiene las mejores rutas hacia un destino, los router EIGRP mantienen una tabla de encaminamiento por cada protocolo de red. Esta tabla se encuentra formada por los siguientes campos:
   * **Distancia factible**: es la métrica calculada más baja hacia cada destino.
   * **Origen de ruta**: ID del router que publica la ruta.
   * **Distancia informada**
   * **Información de interfaz**: interfaz por la cual se puede alcanzar el destino.
   * **Estado de ruta**: Pasiva (la ruta es estable y lista y lista para usar), Activa (se encuentra en proceso de recálculo).

* **Tabla de topología**: se compone de todas las tablas de encaminamiento EIGRP recibidas de los vecinos, el protocolo toma la información de esta tabla y la de vecinos para calcular las rutas de menor costo hacia cada destino.

Utiliza 5 tipos de paquetes:
* **Hello**
* **Actualizaciones**
* **Consultas**
* **Contestaciones**
* **Solicitudes**



