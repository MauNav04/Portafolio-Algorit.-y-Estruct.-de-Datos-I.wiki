-Se inició la clase haciendo una actividad de repaso sobre los algoritmos de ordenamiento vistos hasta el momento
***

## Continuación

### Shell sort:
Basado en el **insertion sort** con una característica extra que mejoró su rendimiento.

**Pasos:**

- Se define un h. Hay diversas maneras de calcularlo dependiendo del problema.
- El h define la distancia a la que está el elemento con el que se comparará.
- Si el h = 1 se deben hacer comparaciones hacia atrás.
- Dado que hay diferentes valores para h, la **complejidad** de este algoritmo no está definida de manera estándar.

### Merge sort:
Es una llamada recursiva a dividirlo en mitades, y a cada mitad se le aplica el **merge sort** nuevamente.

Se divide hasta llegar a trabajar con unidades básicas.

De ahí se comparan elementos, para formar sublistas nuevamente hasta que se llega una lista final.

**Complejidad** de Nlog2N	

