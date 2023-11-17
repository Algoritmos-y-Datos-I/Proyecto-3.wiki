## Descripción de los Algoritmos Desarrollados

### Algoritmo de Dijkstra

El código implementa el algoritmo de Dijkstra para encontrar las rutas más cortas entre nodos en un grafo ponderado(cada ruta tiene un peso). Este algoritmo se utiliza en el contexto de calcular las rutas óptimas entre el origen y el destino de los empleados para facilitar el Carpooling.

#### Funcionamiento del Algoritmo:

1. **Inicialización:**
   - Se inicia con un grafo ponderado representado por la clase `Grafo`.
   - Se asignan pesos a las aristas que conectan los nodos (empleados).

2. **Cálculo de Rutas:**
   - Para cada origen y destino, se invoca el algoritmo de Dijkstra para calcular la ruta más corta.
   - El algoritmo utiliza una cola de prioridad para seleccionar el nodo con la distancia mínima en cada iteración.
   - La distancia acumulada y la ruta se actualizan conforme se exploran los nodos adyacentes.

3. **Rutas Combinadas:**
   - Se combinan las rutas calculadas desde el origen hasta el destino y desde el destino hasta el nodo 0.
   - Esto proporciona una ruta completa que el conductor puede seguir para recoger y llevar a los pasajeros de manera eficiente.

### Generación Aleatoria de Grafo

Además del algoritmo de Dijkstra, el código también implementa la generación aleatoria de un grafo mediante la clase `Grafo`. Esta funcionalidad crea un grafo con aristas aleatorias, representando así una red de conexiones entre empleados.

#### Funcionamiento de la Generación Aleatoria:

1. **Aristas Aleatorias:**
   - Se generan aristas entre los nodos (ubicaciones) de manera aleatoria.
   - Cada nodo tiene al menos una arista saliente, asegurando conectividad.

2. **Pesos Aleatorios:**
   - Se asignan pesos aleatorios a las aristas para simular distancias o tiempos de viaje.
   - Los pesos están en el rango de 1 a 10, proporcionando variabilidad en la red de conexiones.

Este algoritmo de generación aleatoria contribuye a la creación de un grafo diverso y realista que se utiliza en las simulaciones del sistema de Carpooling.

