## Grafos

Son estructuras de datos generales que normalmente se utilizan en diversos entornos.
* Sociología
* Química
* Geografía
* Ingeniaría eléctrica
* Ingeniería industrial

Un **grafo G** agrupa física o conceptualmente entidades está compuesto por:
- Vértices, nodos o puntos que representan a cada una de las entindades.
- Aristas, arcos o lineas que representan las relaciones entre los vértices.

Un grafo es denotado como: **G = {V,A}**

Un grafo puede ser: 
* Dirigido:
  Tienen una dirección estricta **solo** en la dirección de la flecha.
* No dirigido:
  No tienen flechas solo lineas y la conexión es en ambos sentidos.

**Nota:** Un grafo solo puede ser **dirigido o no dirigido**, no se puede combinar. Se pueden tener 1 o más relaciones.

Las aristas pueden tener un peso asociado, denotando una magnitud asociada a esa relación.
![image](https://user-images.githubusercontent.com/50973343/67607303-4a1f2200-f741-11e9-91b5-c35dcf153cfd.png)

**Nota:** Si una arista tiene peso todas deben tenerlo, si el peso es cero es porque no hay arista.

En los grafos no dirigidos, **el grado** es la cantidad de aristas que tiene un vértice.
En los grafos dirigidos, se manejan los siguientes conceptos
* in degree (input): cuantas arista llegan al vértice.
* out degree (output): cuantas aristas salen del vértice.

Una ruta P = (V0, V1, V2, ... , Vn) es un grupo de vértices que forman una ruta de V0 a Vn , además, V0 y Vn pueden tener el mismo valor.

Si los vértices entre V0 y Vn son diferentes(No pasa por el mismo), la ruta se llama una **ruta simple**.

Un ciclo es una **ruta simple** que inicia y termina en el mismo nodo.

Un DAG (Grafo directo a-cíclico), es un grafo en el cual no se forma ningún ciclo.

Un grafo conectado es un grafo donde exista una ruta entre cualquier par de nodos que forman parte de ese grafo (puede ser una ruta indirecta).

Un grafo es fuertemente conectado si esta conectado y es dirigido.

### Implementación
Un grafo se puede implementar de dos maneras:
* Arreglos bidimencionales: matriz de adyacencia. (Recomendable si es denso)
* Representaciones dinámicas: lista de adyacencia. (Recomendable si no es denso)

**Nota:** Densidad es la cantidad de aristas internas.

Dentro de un grafo determinado, los nodos se pueden representar con una matriz de adyacencia donde cada elemento{...}

Una matriz de adyacencia sirve para representar las relaciones que hay entre los nodos. En el caso de que las aristas del grafo tengan un peso relacionado a ellas, en la matriz se coloca el peso para representar las relaciones.

Recorrer un grafo implica **visitar** todos los nodos alcanzables iniciando desde uno en específico. 

### Breadth-First
Algoritmo para recorrer un grafo y pasar por todos los nodos al menos una vez. Consiste en manejar una lista o una variable y una cola.

### Depth-First
Es otro algoritmo para recorrer un grafo y pasar por todos los nodos al menos una vez. Consiste en manejar una lista o una variable y una pila.

## Shortest- Path algorithms

### Dijkstra

Uno de los problemas más comunes es determinar la ruta más corta entre un par de nodos.
Este algortimo determina la ruta más corta **de un nodo origen a cualquier otro punto del grafo.**
El algoritmo de Dijkstra es un algoritmo ávido.+

**Nota:** Un algoritmo ávido o voraz es un algoritmo que retorna la mejor solución en cada iteración con la información que tiene en el momento  


 