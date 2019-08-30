Se inició haciendo una dinámica en Kahoot.

¿Por qué modelamos software?

**•	Comunicar:** Estructura y comportamiento deseado del sistema a construir.

**•	Visualizar y controlar:** Arquitectura del sistema para desarrollar una solución.

**•	Entender:** El problema al que se le quiere dar la solución.

**•	Gestionar Riesgos:** Se identifican riesgos y lograr prevenirlos o mitigarlos.

El modelado es una práctica aceptada en otras áreas.

Un modelo es una abstracción, realizando una representación de algo del mundo real.


## **UML**
Diagrama de clase o Vista estática. Esto ya que este diagrama no cambia, ya que no se ven los procesos, ni cómo se comporta el sistema al momento de ejecutarlo. Nos permite capturar toda la estructura de los objetos.
En un modelo de dominio no se ven cosas muy específicas, es más general y abarca los aspectos más importantes. Solo trata las clases que dan solución al problema.
Por otro lado, en un diagrama de clases si se incluyen atributos, métodos, clases, entre otros.
Normalmente una clase se representa de la siguiente manera:

---------
Nombre

---------

Atributos

---------

Métodos

---------


Existen 5 tipos de relaciones en un diagrama de clases, las cuales son:

Asociación      ____________________

Dependencia - - - - - - - - - - - - - - - - - - >

Generalización (Herencia) ------------------►

Realización - - - - - - - - - - - - - - - - - ►

                <<…>>
Uso - - - - - - - - - - - - >

Ejemplo:

![image](https://user-images.githubusercontent.com/50973343/63460510-eb24f000-c413-11e9-823b-7d99ca3cc82b.png) 



**-Conceptos de Agregación y de Composición**

Tanto en agregación como en composición existe tanto un contenedor como contenidos.

**Agregación:** Relación débil. Si el contenedor deja de existir, los contenidos pueden seguir existiendo.

**Composición:** Relación fuerte. Si el contenedor deja de existir, todo tanto el contenedor como los contenidos desaparecen.



**-Otros conceptos…**


**Generalización:** Relación de herencia (padre e hijo) no se crean objetos a partir del padre.


**Realización:** Relación de dependencia, en el cual se debe definir cual es la información que se debe presentar. Buscar ejemplos en internet.


**Herramientas para crear diagramas de clases:**

•	Windows Vision 

•	Lucio Chart

•	IBM Rational Software Architect

•	Plugins para eclipse
