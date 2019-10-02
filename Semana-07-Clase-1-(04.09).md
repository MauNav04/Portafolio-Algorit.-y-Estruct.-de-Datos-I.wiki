## **Listas doblemente enlazadas**

Es una variación de las listas simples y están apuntando en ambas direcciones tanto al siguiente como al anterior.
La dificultad aumenta, ya que si se quiere agregar un nuevo nodo hay que tomar en cuenta la doble referencia.

**1.	Insert at the beginning:** 
-	Se crea el nuevo nodo
-	Referenciar siguiente
-	Cabeza referencia al nuevo nodo

**2.	Insert at an arbitrary position:**
-	Se crea el nuevo nodo
-	Referenciar siguiente
-	Que el siguiente nodo referencie al nuevo en el previous
-	Nodo anterior al nuevo, referencia al nuevo en next

**3.	Delete an arbitrary position:**
-	Asegurarse que el siguiente no apunte al nodo que quiero elminar
-	El garbage collector lo borrará si nadie lo referencia

## Listas circulares

Lista que no tiene final. Se tiene un apuntador al primero y luego el último apunta nuevamente al primero.

Se pueden presentar problemas al momento de eliminar nodos al inicio, por lo que el nodo head, es recomendable tenerlo apuntando al último elemento; viceversa si lo que se quiere es eliminar el último.

Delete an arbitrary position en una lista circular se hace de la misma manera que en las otras listas.

**¿Cuándo se puede utilizar?**

Si es más sencillo trabajar en casos en los que se necesita dar un rango de nodos o una cantidad de nodos.  
