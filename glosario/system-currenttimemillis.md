---
nombre: currentTimeMillis() de System
---

## Qué es

Método de la clase `System` que devuelve la hora actual en milisegundos, como un `long`.

## Para qué sirve

Medir cuánto tiempo pasa entre dos puntos del programa: se guarda la hora al empezar, otra al terminar y se restan. Dividiendo entre 1000 se obtienen segundos.

## Ejemplo mínimo

```java
long inicio = System.currentTimeMillis();
// ... lo que se quiere medir ...
long fin = System.currentTimeMillis();
int segundos = (int) ((fin - inicio) / 1000);
```
