# BDD (Given - When - Then)

## Propósito

Las pruebas unitarias se leen en el lenguaje del código: instancias, métodos, aserciones. Los escenarios BDD expresan lo mismo en el lenguaje del negocio, de forma que una persona ajena al equipo de desarrollo pueda verificar si la regla implementada es la regla que pidió.

Cada escenario de esta página corresponde exactamente a un método de prueba de `RegistryTest`. Esa correspondencia uno a uno es lo que da trazabilidad entre el requisito y su verificación automatizada.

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

- Dado que existe una persona de 40 años que no está viva
- Cuando intento registrarla
- Entonces el resultado debe ser DEAD

Test: `shouldRejectDeadPerson`

**Escenario 5: La muerte tiene precedencia sobre la minoría de edad**

- Dado que existe una persona de 15 años que no está viva
- Cuando intento registrarla
- Entonces el resultado debe ser DEAD y no UNDERAGE

Test: `shouldReturnDeadWhenPersonIsDeadAndUnderage`

Este escenario documenta una decisión de diseño, no una regla del enunciado. Con un orden de evaluación distinto, el resultado esperado sería otro.

**Escenario 6: Rechazar una edad negativa**

- Dado que existe una persona viva con documento válido cuya edad registrada es -1
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID_AGE

Test: `shouldRejectInvalidAgeBelowZero`

**Escenario 7: Rechazar una edad biológicamente imposible**

- Dado que existe una persona viva con documento válido de 121 años
- Cuando intento registrarla
- Entonces el resultado debe ser INVALID_AGE

Test: `shouldRejectInvalidAgeOver120`

**Escenario 8: Rechazar a un recién nacido**

- Dado que existe una persona viva con documento válido de 0 años
- Cuando intento registrarla
- Entonces el resultado debe ser UNDERAGE

Test: `shouldRejectUnderageAtZero`

**Escenario 9: Rechazar a quien aún no cumple la mayoría de edad**

- Dado que existe una persona viva con documento válido de 17 años
- Cuando intento registrarla
- Entonces el resultado debe ser UNDERAGE

Test: `shouldRejectUnderageAt17`

**Escenario 10: Aceptar a quien acaba de alcanzar la mayoría de edad**

- Dado que existe una persona viva con documento válido de 18 años
- Cuando intento registrarla
- Entonces el resultado debe ser VALID

Test: `shouldAcceptAdultAt18`

**Escenario 11: Aceptar la edad máxima admisible**

- Dado que existe una persona viva con documento válido de 120 años
- Cuando intento registrarla
- Entonces el resultado debe ser VALID

Test: `shouldAcceptMaxAge120`

**Escenario 12: Registrar a una persona que cumple todas las reglas**

- Dado que existe una persona viva de 30 años con documento válido y no registrada antes
- Cuando intento registrarla
- Entonces el resultado debe ser VALID

Test: `shouldRegisterValidPerson`

**Escenario 13: Rechazar una segunda inscripción con el mismo documento**

- Dado que una persona con documento 777 ya quedó registrada
- Cuando intento registrar otra solicitud con el mismo documento
- Entonces el resultado debe ser DUPLICATED

Test: `shouldRejectDuplicatedId`

**Escenario 14: Aceptar un documento distinto después de un registro**

- Dado que una persona con documento 777 ya quedó registrada
- Cuando intento registrar a otra persona válida con documento 778
- Entonces el resultado debe ser VALID

Test: `shouldAcceptDifferentIdAfterRegistration`

## Relación con las pruebas basadas en propiedades

Los escenarios anteriores describen puntos concretos del espacio de entradas. Las propiedades de `RegistryPropertiesTest` describen rangos completos: donde el escenario 9 dice "una persona de 17 años", la propiedad correspondiente dice "toda persona entre 0 y 17 años".

Ambas formas son necesarias y no se sustituyen. El escenario concreto documenta el comportamiento esperado y se lee como especificación de negocio; la propiedad explora el rango buscando el caso que el equipo no anticipó. Un requisito importante merece las dos.
