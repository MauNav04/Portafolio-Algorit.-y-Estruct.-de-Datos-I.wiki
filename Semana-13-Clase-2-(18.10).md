## Árboles B
Son árboles m-arios 
m != n

En el árbol B todas las hojas deben estar **en el mismo nivel** todas laspáginas internas excepto la raíz tiene un máximo de m ramificaciones y un mínimo de m/2 ramificaciones.
La cantidad de llaves que hay a lo interno de cada página debe coincidir con la cantidad de ramificaciones -1
Las llaves dividen las ramificaciones de una manera similar a la de los árboles binarios de búsqueda

La raíz tiene un máximo de m ramificaciones pero pueden tener menos de m/2 ramificaciones (La raíz es la única página que cumple esta condición.)

Un árbol B siempre va a estar perfectamente balanceado

El propósito de un árbol B es reducir la profundidad, gracias a esto reduce el impacto de acceso al disco.
Al momento de programarlo, el orden debe conincidir con la cantidad de bloques del disco.

* **Insertar:**
El arbol B nocrece hacia abajo sino que crece hacia arriba.

Si se quiere insertar una llave se busca la ruta de posicionamiento del valor, si no se encuentra siempre se asegura que se llegará a un nodo hoja.

ssplitting node involve 
separa el nod en  mitades para que sigan estando en el mismo nivel, la llave que esté a la mitad va a s ubir a la página padre y esa operaciónde split se puede propagar hasta llegar a la raíz.
