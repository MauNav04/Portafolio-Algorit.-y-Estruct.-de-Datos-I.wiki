Se realizaron exposiciones sobre patrones de diseño.

## Continuación ... Patrones de Diseño

### Patrones Creacionales
-	**Singleton:**
Se asegura que exista un punto de acceso local, solo se pude acceder al sistema desde una entrada. 
Una sola clase con un método que se asegura de que ya la instancia por la que el usuario pregunta existe, de lo contrario, la crea.

  **¿Cuándo aplica?**
 
  Cuando ocupamos que exista un único punto de acceso a dicha clase.

-	**Abstract factory:**
Crear una interfaz para crear familias de objetos relacionados o dependientes mediante la especificación de clases concretas. Ejemplo de carros. Permite establecer familias de productos para simplificar el proceso.

**¿Cuándo aplica?**

Cuando necesito configurar el sistema con múltiples familias de productos.
Cuando se quiere dar una familia de productos, pero solo se revela la interfaz y no la lógica de cómo crear los productos.

### Patrones Estructurales
-	**Facade:** 
Provee una única interfaz de alto nivel para un conjunto de interfaces en un sistema complejo. Fomenta la cohesión.

**¿Cuándo aplica?**

Cuando se quiere definir un único punto de entrada a un sistema.

-	**Adapter:**
Creado por dos clases, logra establecer comunicación entre clases que son incompatibles.

**¿Cuándo aplica?**

Cuando ya se tiene una clase en uso, pero no es funcional para comunicarlo con otra clase.

### Patrones de Comportamiento
-	**Observer:**
Crear una dependencia de uno a muchos, la cual notifica cuando el o los objetos observados cambian su estado.

**¿Cuándo aplica?**

Cuando hay objetos que dependan de otro objeto, cuando se necesite informar a un objeto si ocurren cambios sobre otro, es recomendable utilizar un observer.

**Consecuencias:** Desacopla el sujeto del observer. 

**Ventajas:** Permite una comunicación masiva.

### Conceptos:

**ACOPLAMINETO:** Dependencia entre módulos.

**COHESIÓN:** Alta relación entre módulos.
