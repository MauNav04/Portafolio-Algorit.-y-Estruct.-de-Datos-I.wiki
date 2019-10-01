-	Radix Sort:

Es un algoritmo que trata de descomponer los números en dígitos y verlos como una unidad
**Radix** hace referencia al número base de un sistema numérico, por ejemplo, en el sistema decimal el radix es 10.
Se calcula de derecha a izquierda.

Ejemplo:

1.	Arreglo inicial

170	45	75	90	802	24	2	66
	
2.	Arreglo de conteo
2	2	4	4	5	7	8	8	8	8

	**Nota:** El último debe ser la cantidad de elementos del primer arreglo.

3.	Arreglo acomodado por unidades
170	90	802	2	24	45	75	66

4.	Arreglo acomodado por decenas
802	02	24	45	66	170	75	90

5.	Arreglo acomodado por decenas
2	24	45	66	75	90	170	802

**Complejidad:** NLog2n

-	Quick Sort:

Es el algoritmo de ordenamiento más popular que existe, es generalmente el más rápido y efectivo. Es recursivo y se ordena al final. 

14	7	3	12	9	11	6	2	

**Fórmula para determinar el pívot:**
(Max -min /2) + min

Se pregunta si el Indice más pequeño es menor que el grande. O si el Indice mayor es más grande que el pivot.

**Nota:** Investigar sobre el Quick sort.

**Complejidad:** NLog2n

# Algoritmos de ordenamiento

## 	Búsqueda binaria:
1.	Encuentra un número en una lista ordenada.
2.	Compara el input con el elemento en el medio de la lista.
3.	Si el input calza, se retorna el índice de ese elemento.
4.	Si no el algoritmo sigue ejecutando el lado izquierdo o derecho de la lista.

## 	Búsqueda por interpolación:
Es una mejora del algoritmo de búsqueda binaria, intenta plantear una mejor manera de calcular el **middle.**

**Fórmula:**

Middle = low + ( (number – array[ low ]) * (high – low) )
		/(array[high] – array[low])

## 	Hash Search:
Es una estructura, la cual establece una función con la cual se puede mapear un conjunto grande de dato sen uno más pequeño. Es un método de búsqueda muy rápido y permite convertir una llave en un índice.
El problema es que una misma llave puede estar relacionada a diversos índices. 
Los números son los identificadores con los que de acuerdo a él se acomodarán objetos.

### Funciones de Hash:
-	Restas sucesivas
-	Aritmética modular
Usa un numero primo que determina la **cantidad de buckets** que habrá en el hash. 
-	Mid–Square Method
-	Folding method
-	Se divide en las partes que se requiera 

### Colisiones:
Es cuando dos a varias llaves caen en un mismo bucket o en similares. Hay que programar bien y observar bien el grupo de datos para saber cual es la mejor función para utilizar dependiendo del caso.

