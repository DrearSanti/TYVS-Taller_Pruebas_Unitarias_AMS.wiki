# BDD (Given - When - Then)

## Propósito

Los escenarios BDD expresan el comportamiento esperado en lenguaje de negocio mediante tres partes: Dado, Cuando y Entonces.

Cada escenario de esta página corresponde a un método de `RegistryTest`, lo que permite relacionar los requisitos con su verificación automatizada.

Las reglas se evalúan en orden R1 → R7, tal como establece el README. La primera condición que impide el registro determina el resultado.

## Escenarios

**Escenario 1: Rechazar una solicitud sin persona**

- Dado que no se recibe ninguna persona en la solicitud
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID

Test: `shouldReturnInvalidWhenPersonIsNull`

**Escenario 2: Rechazar un documento con número cero**

- Dado que existe una persona viva de 25 años cuyo número de documento es 0
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID

Test: `shouldRejectWhenIdIsZero`

**Escenario 3: Rechazar un documento con número negativo**

- Dado que existe una persona viva de 25 años cuyo número de documento es -5
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID

Test: `shouldRejectWhenIdIsNegative`

**Escenario 4: Rechazar a una persona fallecida**

- Dado que existe una persona de 40 años con documento positivo que no está viva
- Cuando intento registrarla
- Entonces el resultado debe ser DEAD

Test: `shouldRejectDeadPerson`

**Escenario 5: La muerte tiene precedencia sobre la minoría de edad**

- Dado que existe una persona de 15 años con documento positivo que no está viva
- Cuando intento registrarla
- Entonces el resultado debe ser DEAD y no UNDERAGE

Test: `shouldReturnDeadWhenPersonIsDeadAndUnderage`

Este escenario verifica la precedencia R3 sobre R5 establecida en el enunciado y adoptada por el equipo.

**Escenario 6: Rechazar una edad negativa**

- Dado que existe una persona viva con documento positivo cuya edad registrada es -1
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID_AGE

Test: `shouldRejectInvalidAgeBelowZero`

**Escenario 7: Rechazar una edad biológicamente imposible**

- Dado que existe una persona viva con documento positivo de 121 años
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID_AGE

Test: `shouldRejectInvalidAgeOver120`

**Escenario 8: Rechazar a un recién nacido**

- Dado que existe una persona viva con documento positivo de 0 años
- Cuando intento registrarla
- Entonces el resultado debe ser UNDERAGE

Test: `shouldRejectUnderageAtZero`

**Escenario 9: Rechazar a quien aún no cumple la mayoría de edad**

- Dado que existe una persona viva con documento positivo de 17 años
- Cuando intento registrarla
- Entonces el resultado debe ser UNDERAGE

Test: `shouldRejectUnderageAt17`

**Escenario 10: Aceptar a quien acaba de alcanzar la mayoría de edad**

- Dado que existe una persona viva de 18 años con documento positivo que no ha sido registrado en esta instancia
- Cuando intento registrarla
- Entonces el resultado debe ser VALID

Test: `shouldAcceptAdultAt18`

**Escenario 11: Aceptar la edad máxima admisible**

- Dado que existe una persona viva de 120 años con documento positivo que no ha sido registrado en esta instancia
- Cuando intento registrarla
- Entonces el resultado debe ser VALID

Test: `shouldAcceptMaxAge120`

**Escenario 12: Registrar a una persona que cumple todas las reglas**

- Dado que existe una persona viva de 30 años con documento positivo que no ha sido registrado en esta instancia
- Cuando intento registrarla
- Entonces el resultado debe ser VALID

Test: `shouldRegisterValidPerson`

**Escenario 13: Rechazar una segunda inscripción con el mismo documento**

- Dado que una persona viva de 25 años con documento 777 ya quedó registrada
- Cuando intento registrar otra persona viva de 25 años con el mismo documento en la misma instancia
- Entonces el resultado debe ser DUPLICATED

Test: `shouldRejectDuplicatedId`

**Escenario 14: Aceptar un documento distinto después de un registro**

- Dado que una persona viva de 25 años con documento 777 ya quedó registrada
- Cuando intento registrar una persona viva de 30 años con documento 778, aún no registrado en esa instancia
- Entonces el resultado debe ser VALID

Test: `shouldAcceptDifferentIdAfterRegistration`

## Relación con las pruebas basadas en propiedades

Los escenarios anteriores describen entradas y secuencias concretas. Las propiedades de `RegistryPropertiesTest` expresan comportamientos esperados sobre rangos de datos.

Por ejemplo, el escenario 9 comprueba una persona de 17 años. La propiedad `todoMenorDeEdadEsRechazado` genera personas con edades entre 0 y 17, manteniendo válidas las demás condiciones.

Los ejemplos documentan casos específicos y las propiedades exploran combinaciones adicionales buscando contraejemplos. Esta exploración no equivale a probar exhaustivamente todas las entradas posibles.

## Código de referencia

Los enlaces corresponden al commit `f3b0bf0`, verificado con 22 pruebas pasando.

- [[RegistryTest: pruebas de los 14 escenarios](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java).
- [[RegistryPropertiesTest: pruebas basadas en propiedades](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java).