# Historia TDD

Esta página recoge los ciclos Red - Green - Refactor ejecutados sobre el dominio. Las iteraciones 1 y 2 vienen resueltas en el repositorio base del taller y no se documentan como trabajo propio.

## Iteración 3 - Regla de mayoría de edad (R5)

Responsable: Santiago Escobar. Rama `feature/edad`.

**Rojo**

Se escribió `shouldRejectUnderageAt17`: una persona viva de 17 años con documento válido debe devolver UNDERAGE.

El resultado de `mvn clean test` fue:

```
[ERROR] RegistryTest.shouldRejectUnderageAt17:83
        expected: <UNDERAGE> but was: <VALID>
```

La constante UNDERAGE ya existía en el enum del repositorio base, de modo que el fallo no fue de compilación sino de aserción. Esta forma de rojo es más informativa: demuestra que la prueba ejecuta el código real y que el comportamiento actual contradice la regla.

Se eligió 17 y no un valor cualquiera del rango porque 17 es el borde superior de la clase "menor de edad". Una prueba con 15 años pasaría igual con una implementación correcta y con una que use `<=` en lugar de `<`, y por tanto no distinguiría entre ambas.

Commit: `test: reject underage person at 17 (RED)`

**Verde**

Se agregó una única guarda al final de la cadena de validaciones:

```java
if (p.getAge() < 18) {
    return RegisterResult.UNDERAGE;
}
```

El número 18 quedó deliberadamente escrito en el código. En TDD la implementación solo debe ser tan general como lo exijan las pruebas existentes, y en ese momento solo existía una prueba que obligara a esta regla.

Commit: `feat: minimal underage check (GREEN)`

**Refactor**

Se extrajo la constante `MIN_AGE`, se actualizó el comentario TODO que seguía refiriéndose a la iteración 2 y se documentó el orden de evaluación en el Javadoc de la clase. Las siete pruebas existentes permanecieron en verde, que es la condición que define un refactor: el código cambia de forma, el comportamiento no.

Commit: `refactor: extract MIN_AGE constant (REFACTOR)`

## Iteración 4 - Rango biológico de la edad (R4)

Responsable: Santiago Escobar. Rama `feature/edad`.

**Rojo**

Se escribió `shouldRejectInvalidAgeBelowZero`: una persona viva con documento válido y edad -1 debe devolver INVALID_AGE.

El resultado de `mvn clean test` fue:

```
[ERROR] RegistryTest.shouldRejectInvalidAgeBelowZero:95
        expected: <INVALID_AGE> but was: <UNDERAGE>
```

Este es el fallo más informativo de todo el taller. El código no devolvió VALID por ausencia de una regla: devolvió UNDERAGE porque una regla ya implementada capturó el caso antes de tiempo. El valor -1 es menor que 18, de modo que la guarda escrita en la iteración 3 lo clasificó como menor de edad.

Commit: `test: reject biologically impossible age (RED)`

**Verde**

La solución no consistió en añadir una guarda al final, sino en insertarla en la posición correcta de la secuencia, antes de la validación de mayoría de edad:

```java
if (p.getAge() < MIN_VALID_AGE || p.getAge() > MAX_VALID_AGE) {
    return RegisterResult.INVALID_AGE;
}
if (p.getAge() < MIN_AGE) {
    return RegisterResult.UNDERAGE;
}
```

Una guarda equivalente colocada después de la de UNDERAGE deja la prueba en rojo, porque el valor -1 nunca llega a evaluarse contra el rango biológico.

Aprendizaje registrado: en un método construido con guardas y retorno temprano, el orden de las condiciones es lógica de negocio, no estilo. Una regla correcta situada en el lugar equivocado produce respuestas incorrectas sin que ninguna de las dos reglas esté mal escrita por separado. Este es exactamente el tipo de defecto que el ciclo TDD expone de inmediato y que una implementación escrita de corrido tiende a esconder.

Commit: `feat: validate biological age range (GREEN)`

**Refactor**

Refactor vacío. Las constantes `MIN_VALID_AGE` y `MAX_VALID_AGE` se introdujeron directamente en el paso verde, porque el problema del número escrito en el código ya se había tratado en la iteración anterior y repetir el error para volver a corregirlo no habría aportado información. Un refactor sin cambios es una respuesta válida del ciclo.

## Cierre de bordes

Tras las dos iteraciones se añadieron en un solo commit las pruebas de los bordes restantes: 121, 0, 18 y 120. Ninguna falló, porque el comportamiento ya estaba implementado.

Este commit no lleva sufijo RED ni GREEN de forma deliberada: no corresponde a un ciclo TDD, sino al cierre de la matriz de valores límite sobre comportamiento existente. Su valor no está en dirigir el diseño sino en las pruebas de mutación, ya que completa las parejas que encierran cada frontera.

Commit: `test: cover age boundary values (17/18, 0/-1, 120/121)`

## Iteraciones 5 y 6
 Penditendes
