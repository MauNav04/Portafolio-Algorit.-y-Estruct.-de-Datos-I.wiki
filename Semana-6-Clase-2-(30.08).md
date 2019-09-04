**Delete First:** crea un nodo temp que apunta al primero (que simplemente sirve para señalar cual es el objeto borrado) luego el head, pasa a apuntar al siguiente nodo, y el recolector de basura borrara el nodo temp.

**Add to a list:** el nuevo nodo debe apuntar al nodo que tendrá siguiente, y luego el head apuntará al nuevo, para que el recolector de basura no lo elimine.

Una manera de incrementar el rendimiento en caso de que se estén haciendo muchas inserciones al final, se pone un apuntador al primero y otro al final, a esto se le llama double ended list.

**Lista doblemente enlazada:** Cada nodo tiene una referencia hacia el siguiente nodo, como al anterior. 

**Listas circulares:** el nodo final apunta al primero, y este tipo de listas también se pueden hacer del tipo doblemente enlazadas.
***

**Tarea moral:** Averiguar si llamo a un atributo dentro de mi clase, pero es creado en una clase aparte de la que yo estoy usando.

**Nota:** Es diferente buscar un nodo dentro o fuera de una clase.
