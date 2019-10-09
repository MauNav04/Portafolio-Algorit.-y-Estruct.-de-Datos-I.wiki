**Notas: **
Hicimos una actividad con Kenneth
***



## Delete operation

* Delete es la operación más compleja

* Una ves se encuentra el nodo que se quiere eliminar las posibilidades son: que el nodo sea una hoja, que tenga un hijo o que tenga dos hijos

![image](https://user-images.githubusercontent.com/50973343/66522080-d840aa80-eaa9-11e9-91fd-f60cb9c24ad5.png)

### Cuando el nodo tiene un hijo
El padre del nodo eliminado tomará la referencia del hijo

### Cuando el nodo tiene dos hijos
* La estrategia es reemplazar la data del nodo actual con el dato más pequelo del arbol detecho y recursivamente eliminar ese nodo.
* Otra estategia es reemplazar  la data del nodo actual con el dato más grande del árbol izquierdo

##  Árbol AVL
Es un árbol el cual cumple la condición de que busca mantenerlo equilibrado.
Entre las alturas de los árboles izquierdo y derecho solo puede existir una diferencia de 1.

Para saber si es o no AVL, se compara la cantidad de aristas que toma el llegar hasta el nodo hoja que esté más abajo en el árbol izquierdo y lo comparo contra el nodo hoja que esté más abajo en el árbol derecho.

* **Factor de balanceo:** (altura del arbol derecho - altura del arbol izquierdo) 
* **Posibles resultados:** -1, 0, 1

### Operación Insertar
* Insertar un nuevo nodo epuede resultar en una violación de la condición de árbol AVL

* si la violación ocurre el AVL debe de ser restaurado usando una modificación del árbol conocido como **rotación**

* El nuevo nodo es añadadido como una hoja con un factor de balanceo de cero.

* Devolverse en el camino para poder recalcular el factor de balance habiendo agregado el nuevo nodo.

 **NOTA:** Investigar para viernes como funcionan las rotaciones en un árbol AVL (**Rotaciones:** LEFT-LEFT ; RIGHT-RIGHT ; RIGHT-LEFT ; LEFT-RIGHT)
