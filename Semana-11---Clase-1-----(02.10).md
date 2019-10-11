# Estructuras de datos jerarquica

### ¿Qué es un árbol?
Es una estructura de almacenamiento que se utiliza en programación, el cual mezcla las ventajas de los arreglos ordenados y las listas enlazadas.

###  Arreglos 
* Búsqueda rápida
* Insert / elim es difícil y lento

###  Listas
* Búsqueda lenta
* Insert / elim es fácil y rápido

Un árbol es una especialización de los grafos
Los árboles son pequeños en el tope, pero conforme se baja, se hacen más anchos.
### Tipos de Arboles:
-	Binarios
-	Heap
-	AVL
-	Splay
-	B, B+, B*
-	De expresión
-	Ene-arios

Los árboles tienen niveles, el nivel cero es en el que se encuentra la **raíz**. 

## IMPLEMENTACIÓN:
### Usos:
* Implementar sistemas de archivos
* Organizar la información que será buscada
* En bases de datos la información se almacena como **árboles B** o alguna de las variaciones de las mismas.

### Aplicaciones 
* Compresión de algoritmos
* Compiladores

### Terminología:
* **Path:** “Caminar” de un nodo a otro
* **Root:** Nodo principal del árbol
* **Parent:** Solamente puede existir una única relación con el nodo padre.
* **Children:** Son una o más líneas que conectan hacia abajo del nodo padre.
* **Leaf node:** Es un nodo que no tiene hijos.
* **Siblings:** Nodos que vienen de un mismo padre.
* **Largo (de una ruta):** cantidad de **aristas(nodos)** que hay en una ruta.
* **Profundidad (de un nodo):** largo de la ruta única que va desde la **raíz** hasta cualquier nodo
* **Altura (de un nodo):** es el largo de la ruta **más larga** que va desde ese nodo hasta una hoja del mismo árbol.

* **…visited NODE:** un nodo solo es visitado cuando la información que guarda ha sido alterada de alguna manera.
* **Traverse:** Visitar todos los nodos de un árbol en un orden específico.

Cualquier nodo puede ser considerado la raíz de un sub-árbol
La profundidad de la raíz siempre es cero.

## Árbol binario:
Debe tener un máximo de dos hijos (hijo izquierdo, hijo derecho)

### Árbol binario de búsqueda: 
si para todos los nodos de un árbol se cumple que su hijo izquierdo es menor y su hijo derecho es mayor

### Árbol desbalanceado:
Se da cuando uno de los lados del árbol es más largo por dos o más niveles que el otro.

### Implementación
Se utilizarán listas enlazadas para su implementación.

### Operaciones

-	**Contains:** 
Retorna true si contiene un elemente específico y false si no se encuentra dentro del árbol.
-	**Find min:** 
-	**Find max:**
-	**Insert:**
Se utiliza la función contains, si el nodo ya existe, tal vez se quiere realizar una actualización en la información del nodo encontrado, y en caso contrario, simplemente no se hace nada. En caso de que el nodo no existe, entonces se agrega el nuevo nodo en la posición correspondiente.




