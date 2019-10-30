## Árbol Heap
* Se basa en el concepto de **colas de prioridad**
* Es un tipo especial de árboles que sirve para implementar colas de prioridad.
* La colas de prioridad se pueden basar en listas, arreglos, colas o pilas.

**Nota:** Cuando se carga un programa en memoria, hay un espacio que se le asigna al heap y otro al stack

![image](https://user-images.githubusercontent.com/50973343/66960874-b5267580-f02a-11e9-81f5-a5eb1be1bdea.png)

**¿Porque elegir el heap sobre el stack?**
Permite rápida incersión

## Heap:
Es un árbol binario el cumple las siguientes condiciones:

### Completo
Esta completamente lleno, leyéndolo de izquierda a derecha de arriba hacia abajo, ene el momento en el que encuentre un nodo vacío, ya no habrá más nodos después de él.

### Arreglos
Funciona como una lista.

### Satisface condición del heap
los nodos **llaves** siempre serán mayores a los que están por debajo de él

El heap se puede implementar de manera en que el mayor elemento del árbol se encuentre una raíz o de manera en que la raíz sea el menor.

### OPERACIONES
* ### Eliminar
* ### Insertar

## Árboles N-arios
También llamados árboles no binarios o árboles generales

Se accede primero al hijo más a la derecha de un nivel, de ahí se logra acceder a los hermanos que hay en ese nivel hacia la derecha.

## Árboles B
Se usa asumiendo que los árboles no están en memoria principal.
Nota: Existen casos en la que la data crece, o cuando los datos crecen exponencialmente. En estos casos la información se almacenará en memoria externa o discos duros, la desventaja es que estos son más lentos. Los árboles B son los más utilizados para ser guardados en almacenamiento externo.