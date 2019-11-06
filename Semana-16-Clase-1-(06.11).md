## Algoritmo de Warshall
Calcula si hay una ruta entre dos nodos aunque estas no sean adyacentes.
 
Calcula una matriz de caminos P de un grafo G de n vertices, es similar al algoritmo de Floyd.

En P0[i,j] Se coloca un 1 si hay un arco de vi a vj, si no hay una conexión se coloca un 0.

##Arboles de expansión mínima
Calcula si hay una ruta entre dos nodos aunque estas no sean adyacentes. Con grafos no dirigido.
Un grafo no dirigido es usado para modelar relaciones entre vertices de un grafo.
En un grafo pueden existir varios arboles de expanción mínima. Un arbol es un subconjunto del grafo que está conectado y no tiene ciclos.
* Si tiene n vertices, entonces tiene n-1 aristas.
* Existe un camino unico entre dos vertices cualquiera del árbol.
* Si se añade una arista, se creará un ciclo.
 
Si todos los vertices del grafo se encuentran en el arbol de expansión minima, es un arbol conectado.

## Algoritmo de Prim
El árbol va armaándose en diferetes etapas, en cada una se escoge un vertice como la raíz y se busca que la suma de las aristas sea la mejor. En cada iteración se ponen los vertices de menor costo, entre las opciones disponibles.

## Algoritmo de Kruskal
Ordena las aristas de menor a mayor con pesos, y va aceptando aristas a menos de que formen un ciclo al momento de añadirlo. Este algoritmo mantiene un "bosque" ya que tiene muchos sub-arboles que se van uniendo para dar la solución.
