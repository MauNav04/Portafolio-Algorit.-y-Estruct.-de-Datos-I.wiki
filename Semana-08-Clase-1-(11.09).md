Se inició la clase haciendo una revisión del Quiz# 3 
***

## Pilas
Una pila es una estructura la cual permite acceder a un solo ítem en dicha estructura, específicamente el último en ser agregado. Las pilas trabajan con un formato **Lifo** (Last in first out).

**Se utiliza en:**
-	Procesadores 
-	Compiladores

**Operaciones fundamentales** (Todas son sobre el último elemento agregado):
-	Meter (Push)
-	Quitar (Pop)
-	Consultar (Peek)

### Ejercicio en clase:
**Pila inicial:** 49, 27, 14, 3, 92, 64

Instrucciones a ejecutar:
1.	Push (15)
2.	Push (7)
3.	Peek (92) *Incorrecto
4.	Pop (7) *Incorrecto
5.	Pop (92) *Incorrecto 
6.	Peek ( );

**Implementación pilas usando listas enlazadas**
Se utiliza una lista y se usan los métodos de la lista como insert first y get head para implementarlo.

## Queues
Una cola es una estructura la cual permite acceder a un solo ítem en dicha estructura, específicamente el primero en ser agregado. Las colas trabajan con un formato **Fifo **(First in first out).


**Se utiliza en:**
-	Cola de impresión 
-	Cola de ejecución

**Operaciones fundamentales** (Todas son sobre el último elemento agregado):
-	Meter (Enqueue)
-	Quitar (Dequeue)
-	Consultar (Peek)

### Ejemplo en código
Class QUeue{
Private int maxSize;
Private Object[] queueArray;
Private int front;
Private int rear;
Private int nItems;
…
Public void enqueue (Object elelment) {
   This. Front = (this.front +1 ) % this.maxSize;
   This.queueArray[this.front] = elemnt;
   This.nItems++;
  }
}

**Colas de prioridad**

Una estructura de datos más especializada que una pila o una cola. A diferencia de las colas los elementos se ordenan según una llave, elementos que tengan prioridad siempre estarán al frente de la cola. Lo que cambia es la manera de insertar. El Dequeue se queda igual. Se pueden cambiar las prioridades.



