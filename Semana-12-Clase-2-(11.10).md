* Se inició realizando un quiz
* Posteriormente se entregó el quiz # 6
***


### Inserción en AVL

Al realizar la inserción se pueden presentar 4 casos de violación: / < \ >

RIGHT-RIGHT O LEFT-LEFT : Única rotación
RIGHT-LEFT o LEFT-RIGHT : Doble rotación

### Unica rotación LEFT-LEFT

![image](https://user-images.githubusercontent.com/50973343/66688011-0b1da680-ec42-11e9-9f72-5f1f4b3b6967.png)

**Ejemplo en código:**
1. n.left = n1.right;
2. n1.right = n;
3. n = n1;

### Unica rotación RIGHT-RIGHT

![image](https://user-images.githubusercontent.com/50973343/66687991-fe00b780-ec41-11e9-92d9-e010d1d58d07.png)

**Ejemplo en código:**
1. n.right = n1.left;
2. n1.left = n;
3. n = n1;

### Doble rotación 
Consiste en realizar dos rotaciones simples (LL) o (RR)

![image](https://user-images.githubusercontent.com/50973343/66688202-d1996b00-ec42-11e9-9a1d-3e3bbf9d4f4d.png)

**Ejemplo en código: LEFT-RIGHT**
1. n1.left = n2.right;
2. n2.right = n1;
3. n.right = n2.left;
4. n2.left = n;
5. n = n2;

**Ejemplo en código: RIGHT-LEFT**
1. n1.right = n2.left;
2. n2.left = n1;
3. n.left = n2.right;
4. n2.right = n;
5. n = n2;

## Árboles Splay
**¿Que es un árbol splay?**

Cuando se consulta o se realiza una función sobre un **nodo** el árbol splay se organiza de manera en que ese **nodo** pasa a ser la raíz. Con el objetivo de que los elementos que son más utilizados se conserven en la **parte superiror.**

### Tipos de rotaciones
* Zig (Rotación Simple)
  Es idéntico a la rotación simple del AVL.

* ZIG-ZAG
 Este caso necesita de un elemento **X**, un padre **P** y un abuelo **G**.

 X es el hijo izquierdo y P es el hijo derecho (Tiene que cumplirse esta condición)Con esto se hace una doble rotación como la de AVL.

* ZIG-ZIG
  En este caso el nodo **P** y **X** pueden ser ambos hijos izquierdos o ambos son hijos derechos. 

### Operaciones
* **Inserción:** Cuando un item es insertado, se convierte en la raíz del árbol
* **Find:** El último nodo accesado durante la búsqueda pasa a ser la raíz, haya sido o no el elemento buscado.
* **FindMin o FindMax:** hace un splay después de lograrlo
* **DeleteMin:** Hace un FindMin. Coloca el elemento mínimo elemento como la nueva raíz y no habrá hijo izquierdo. Luego utiliza el hijo derecho como la nueva raíz
* **DeleteMax:** Hace un FindMiax. Coloca el elemento máximo elemento como la nueva raíz y no habrá hijo derecho. Luego utiliza el hijo izquierdo como la nueva raíz.
* **Remove:** Acceda al nodo que se quiere eliminar, llevlo a la raíz, elimine la raíz. Tendré dos árboles (L) y (R). Encuentre el más grande en (L) usando la operación findMax, ahora este no tendrá hijo derecho y se le puede pegar el arbol (R) del lado derecho.

***
### Nota:
**Tarea Moral** buscar como funcionan a nivel de lógica y rotaciones del **árbol splay.** 

