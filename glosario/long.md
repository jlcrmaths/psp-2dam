---
nombre: long
---

## Qué es

Tipo de dato para números enteros más grandes que `int`. Un `int` llega a unos 2 000 millones; un `long`, a más de 9 trillones.

## Para qué sirve

Guardar números que no caben en un `int`, como la hora actual en milisegundos que devuelve `System.currentTimeMillis()`.

## Ejemplo mínimo

```java
long inicio = System.currentTimeMillis();
```
