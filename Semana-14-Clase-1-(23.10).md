 Se realizó el quiz # 8
### Epecificaciones generales de invesitgación
 - Tema general: Dev ops
 - Es en grupos 
 - Entrega: Semana 17
***

## Árboles de expresión 
Son una secuencia de tokens, son binarios 
Token: operador o palabras claves de un lenguaje de programación.
En un árbol de expresión las hojas son operandos la raíz y nodos internos son operadores. Cada subarbol es una subexpresion en la cual la raíz es un operador. En estos árboles se puede representar una expresión de un lenguaje de programación en memoria.

Existen varias maneras de recorrer un árbol:
* Infix (In-orden) : IRD 
* prefix (pre-orden) : IRD 
* posfix (pos-orden) : IRD 

### ¿Cómo crear un árbol a partir de una expresión?
**Se tiene:**
* Una cola de salida: Operandos (letras, números) 
* Un stack: Operadores (+,-,*,/)

**Pasos:**
* Cuando se lee la expresión y se lee un paréntesis que cierra, todo lo que está dentro del último parétesis que abre y el nuevo que cierra pasa a la cola de salida.
* Los operandos crean nuevos nodos y los operandos unen los últimos dos nodos o árboles creados.