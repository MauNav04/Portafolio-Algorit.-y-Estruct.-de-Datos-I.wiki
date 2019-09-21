# Algoritmos de búsqueda y ordenamiento
### ¿Qué es un algoritmo?
Un algoritmo es un conjunto de instrucciones precisas y finitas que al ejecutarse permiten resolver un problema. No deben tener ambigüedad.
Los algoritmos deben ser efectivos, pero no siempre son eficientes. Pero siempre se busca la mayor eficiente.

Generalmente se prueban varios algoritmos en base a una variable, para probar cuál es el de mayor eficiencia. Cuando se quiere evaluar complejidad, se pueden evaluar dos características, las cuales son tiempo (CPU) y espacio (Disco duro, memoria, entre otros)

Maneras estándar de hacer análisis de algoritmos:
-	Empírico: Se hace benchmark, se deben probar los algoritmos en el mismo ambiente o contexto.

-	Simulacional: Dividir en casos de prueba, se llama así porque se simulan datos. Se ve como se comporta el algoritmo respecto a los casos de prueba (Más complejo y un poco más profesional) (Problema, es imposible definir casos de prueba para todos los flujos de un programa)


-	Analítico: Es un modelo matemático de tiempo y espacio y con este se pueden evaluar casi todos los flujos o posibles situaciones en las que se puede encontrar un programa.

Generalmente los algoritmos se evalúan por complejidad por tiempo y por espacio, principalmente se utilizan los de complejidad por tiempo, pero el tiempo se relaciona con lo que son **ciclos de reloj** y cuántos ciclos de reloj tarda en completarse todo el algoritmo.

Las **instrucciones elementales** pueden ser operaciones aritméticas (sumas, restas), operaciones de corrimiento, operaciones lógicas, jumps (return de un método), asignaciones a variables, y accesos.

Otra manera de determinar la complejidad de un algoritmo es contar cuántas instrucciones elementales se pueden completar en un tiempo determinado. 

## 	Algoritmos de ordenamiento
Poder hacer búsquedas sobre un banco de información de una manera más sencilla 

-	Identificar el volumen de datos 
-	Determinar cuál es el criterio para la comparación de datos

### Notación asintótica (Big O)
Hace referencia a la manera de calcular la complejidad relativa de un algoritmo.

**Ejemplo:**

[n(n-1)]/2 = (n^2-n) /2

Al ser n^2 la variable de mayor grado en la fórmula, entonces su Big O sería:
O(n^2)

### Selection sort
Es un algoritmo de ordenamiento de **complejidad** de O = n^2.

Funciona en el ordenamiento de grupos de datos no muy grandes.

El algoritmo evalúa un conjunto de datos en repetidas ocasiones encontrando en cada una el mínimo elemento y colocándolo al inicio.

***

**_Nota:_** *Ver material sobre algoritmos de ordenamiento que se subirá al tec digital.

