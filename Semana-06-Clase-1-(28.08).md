Se inició la lección haciendo una revisión detallada del proyecto, haciendo preguntas, y explicando las partes más importantes de la especificación.

# Estructuras de Datos Lineales
## -	Arreglos:

En un arreglo, la primera posición es cero, y es indexado, de modo que se puede acceder a una posición determinada dentro de un arreglo, o de la misma manera se puede agregar o editar el valor de una posición.

Los elementos de un arreglo deben de acomodarse de manera secuencial en memoria.

**Limitaciones:**

Tienen un tamaño determinado, y es complejo cambiar el tamaño, ya que se debe crear un nuevo arreglo y copiar el que antiguo.

## -	Matrices:

Una matriz es un arreglo bidimensional, o lo que se llama un arreglo de arreglos.

**¿Cómo se declara?**

Para declararlo, se debe poner el tipo seguido de un doble grupo de paréntesis cuadrados.

**Ejemplo:**

Int [ ] [ ] nums = new int [5] [4]

En el orden filas y luego columnas

## -	Listas enlazadas:

Es una estructura de datos lineales, donde cada elemento (nodo) es un objeto separado y no necesariamente estarán adyacentes en memoria.

**Características:**

a.	Es una estructura de datos dinámica, ya que la cantidad de nodos que se tendrán no es fija.

b.	La lista puede crecer o encogerse dependiendo de lo necesitado por el usuario.

c.	Cualquier aplicación que tenga una cantidad no determinada de objetos necesitará del uso de listas enlazadas.

d.	Un nodo contiene una referencia a otro nodo (a quién está apuntando).

e.	El último nodo en la lista apunta a nulo.

f.	Existe más de una manera de programar una lista enlazada.


**Ejemplos:**

-	Lista enlazada:

 ![image](https://user-images.githubusercontent.com/50973343/64038117-8a34a080-cb14-11e9-9d64-ff50582ccb12.png)

-	Insertar u elemento a una lista:

![image](https://user-images.githubusercontent.com/50973343/64038155-9fa9ca80-cb14-11e9-90d6-2ceb1b34b363.png) 

-	Eliminar un elemento de una lista:

![image](https://user-images.githubusercontent.com/50973343/64038215-c36d1080-cb14-11e9-9cbc-fc4b4516b91f.png)


**Nota:** Siempre tiene que haber un constructor que inicialice los atributos de la clase.
