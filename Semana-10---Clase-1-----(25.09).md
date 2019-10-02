## Shell sort
  - Basado en insertion sort
  - Bueno para tamaño medio 
 Se define un h, para las siguientes iteraciones se tomará h/2


## Quick sort
 - Se toma un pivote y se divide la lista según cuáles elementos son menores y cuáles mayores al pivote.
     **Pivote** = Po + (Pmax - Pmin)/2

## Radix
- Ordena por los digitos de los numeros.
- O(N log2N)
     - Pero el doble de memoria que quicksort

# Algoritmos de búsqueda
## Binary search 
- El arreglo tiene que estar ordenado
- Compara el input con la mitad del arreglo, si fuera menor sigue buscando en la parte del array estrictamente menor al medio (o sea, se echa a lo que compara), si fuera mayor sigue buscando en la parte del array estrictamente mayor al medio.
- O(logN)

## Interpolación
- Binary search con un pequeño calculo, se le hizo una mejora mediante la cual intenta encontrar un mejor valor para el middle.
- Fórmula:
  **middle** = low+(high-low)*(number-array[low])array[high]-array[low] / array[high]-array[low]
- O(N)

## Hash search
- Mapea un conjunto grande de elementos en otro más pequeño
- Transforma **llaves** en **índices**
- Existen ciertas funciones básicas
- Son de los métodos más utilizados actualmente para búsqueda de información

**Nota:** investigar sobre los Hash.