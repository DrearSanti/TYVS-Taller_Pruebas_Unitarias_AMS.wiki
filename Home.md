# Taller de Pruebas Unitarias - Registraduría

Testing y Validación de Software - Universidad de La Sabana - 2026-2

## El dominio

El caso modela el servicio de una registraduría que inscribe personas con intención de votar en las próximas elecciones. El núcleo del dominio es el método `registerVoter(Person)` de la clase `Registry`, que decide si una persona queda registrada y, si no, por qué motivo.

El alcance del taller es exclusivamente el dominio: no hay base de datos, ni HTTP, ni frameworks. Las dependencias apuntan hacia adentro, según el enfoque de arquitectura limpia, y todas las pruebas ejercitan reglas de negocio de forma aislada.

## Reglas de negocio

| # | Regla | Resultado |
|---|---|---|
| R1 | La persona no puede ser nula | INVALID |
| R2 | El número de documento debe ser positivo (id > 0) | INVALID |
| R3 | La persona debe estar viva | DEAD |
| R4 | La edad debe ser biológicamente posible (0 ≤ edad ≤ 120) | INVALID_AGE |
| R5 | La persona debe ser mayor de edad (edad ≥ 18) | UNDERAGE |
| R6 | Solo se permite una inscripción por número de documento | DUPLICATED |
| R7 | Si cumple todas las anteriores, queda registrada | VALID |

## Decisiones de diseño

Estas tres decisiones no vienen impuestas por el enunciado como verdades únicas: son elecciones del equipo, y cambian el resultado esperado de varias pruebas. Documentarlas es lo que permite que tres personas escriban pruebas coherentes entre sí.

**1. Las reglas se evalúan en orden R1 a R7 y la primera que falla determina el resultado.**

Consecuencia visible: una persona muerta de 15 años devuelve DEAD, no UNDERAGE. La implementación traduce esta decisión a una secuencia de guardas con retorno temprano, donde la posición de cada `if` es parte de la lógica de negocio y no un detalle de estilo.

**2. R2 (identificador) se evalúa antes que R3 (persona viva).**

Consecuencia menos obvia: una persona muerta con id = 0 devuelve INVALID, no DEAD. Esta decisión explica por qué la propiedad de referencia `unaPersonaNoVivaSiempreEsRechazada` genera identificadores en el rango 1 a 100000: si generara ids desde 0, fallaría sin que el código tuviera ningún defecto.

**3. Solo se almacenan los identificadores de personas efectivamente registradas (resultado VALID).**

Si se guardaran también los intentos rechazados, un intento fallido de una persona menor de edad bloquearía su registro legítimo al cumplir 18 años. Esta decisión mantiene el conjunto de ids como un registro de inscripciones reales, no de intentos.

## Equipo

| Integrante | Responsabilidad |
|---|---|
| Santiago Escobar | Reglas de edad (R4, R5), matriz de clases de equivalencia, páginas de dominio y BDD |
| Mateo Ramírez | Reglas de identificador (R2, R6), gestión de defectos, calidad de código |
| Antonio Benítez | Cobertura (JaCoCo), mutación (PIT), pruebas basadas en propiedades (jqwik) |

## Navegación

- Clases de Equivalencia y Valores Límite
- BDD (Given-When-Then)
- Historia TDD
- Patrón AAA
- Resultados

## Código

- [Registry.java](../blob/master/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)
- [RegistryTest.java](../blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryTest.java)
- [RegistryPropertiesTest.java](../blob/master/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)
