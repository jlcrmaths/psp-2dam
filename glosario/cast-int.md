---
nombre: (int)
---

## Qué es

Conversión de tipo. Escrito delante de un valor decimal, lo convierte en entero (int) y descarta los decimales, sin redondear.

## Para qué sirve

Conseguir un número entero al azar a partir de `Math.random()`. El paréntesis de la multiplicación es necesario: `(int) (Math.random() * 5)` da de 0 a 4, pero `(int) (Math.random()) * 5` da siempre 0.

## Ejemplo mínimo

```java
int segundos = (int) (Math.random() * 5) + 1;   // de 1 a 5
```
