# Clases de Equivalencia y Valores Límite

## Por qué esta técnica

El espacio de entradas de `registerVoter(Person)` es enorme: cualquier combinación de nombre, identificador, edad, género y estado de vida. Probarlo exhaustivamente es imposible.

La partición en clases de equivalencia parte de que si un grupo de valores recibe el mismo tratamiento, basta probar un representante. A eso se suman los valores límite, porque los errores de programación se concentran en las fronteras entre clases: confundir `<` con `<=` desplaza el borde exactamente un valor y no afecta a ningún representante del centro de la clase.

## Particiones del dominio

**Nulidad**

- `person == null` conduce a INVALID por validación defensiva.

**Identificador**

- Formato inválido: id ≤ 0 conduce a INVALID. Límites: 0 y -1.
- Duplicado: id ya registrado conduce a DUPLICATED.
- Único: id no registrado, continúa la evaluación.

**Estado de vida**

- `alive = false` conduce a DEAD, con independencia de la edad.
- `alive = true` continúa la evaluación.

**Edad**

- Inválida por defecto: edad < 0 conduce a INVALID_AGE. Límite: -1.
- Menor de edad: 0 ≤ edad < 18 conduce a UNDERAGE. Límites: 0 y 17.
- Válida: 18 ≤ edad ≤ 120 contribuye a VALID. Límites: 18 y 120.
- Inválida por exceso: edad > 120 conduce a INVALID_AGE. Límite: 121.

## Matriz de pruebas

| # | Caso | Entrada | Esperado | Test que lo cubre | Regla |
|---|---|---|---|---|---|
| 1 | Persona nula | null | INVALID | shouldReturnInvalidWhenPersonIsNull | R1 |
| 2 | Id cero | id=0, edad=25, vivo | INVALID | shouldRejectWhenIdIsZero | R2 |
| 3 | Id negativo | id=-5, edad=25, vivo | INVALID | shouldRejectWhenIdIsNegative | R2 |
| 4 | Persona muerta | id=2, edad=40, no vivo | DEAD | shouldRejectDeadPerson | R3 |
| 5 | Muerta y menor de edad | id=3, edad=15, no vivo | DEAD | shouldReturnDeadWhenPersonIsDeadAndUnderage | R3 sobre R5 |
| 6 | Edad negativa | id=4, edad=-1, vivo | INVALID_AGE | shouldRejectInvalidAgeBelowZero | R4 |
| 7 | Edad sobre el máximo | id=5, edad=121, vivo | INVALID_AGE | shouldRejectInvalidAgeOver120 | R4 |
| 8 | Recién nacido | id=6, edad=0, vivo | UNDERAGE | shouldRejectUnderageAtZero | R5 |
| 9 | Menor por un año | id=7, edad=17, vivo | UNDERAGE | shouldRejectUnderageAt17 | R5 |
| 10 | Mayor de edad exacto | id=8, edad=18, vivo | VALID | shouldAcceptAdultAt18 | R5 |
| 11 | Edad máxima válida | id=9, edad=120, vivo | VALID | shouldAcceptMaxAge120 | R4 |
| 12 | Camino feliz | id=1, edad=30, vivo | VALID | shouldRegisterValidPerson | R7 |
| 13 | Mismo id dos veces | id=777, edad=25, vivo (dos veces) | DUPLICATED | shouldRejectDuplicatedId | R6 |
| 14 | Id distinto tras registro | id=778 después de 777 | VALID | shouldAcceptDifferentIdAfterRegistration | R6 |

Son 14 casos sobre 6 clases de equivalencia. La rúbrica exige un mínimo de 5 clases cubiertas.

## Justificación de los bordes

Los valores límite están elegidos en parejas que encierran cada frontera por ambos lados. Esa simetría es deliberada y tiene un efecto medible en las pruebas de mutación.

| Frontera | Par de valores | Casos |
|---|---|---|
| MIN_VALID_AGE = 0 | -1 y 0 | 6 y 8 |
| MIN_AGE = 18 | 17 y 18 | 9 y 10 |
| MAX_VALID_AGE = 120 | 120 y 121 | 11 y 7 |
| id > 0 | -1, 0 y 1 | 3, 2 y 12 |

Un mutante que reemplace `<` por `<=` en cualquiera de esas comparaciones desplaza la frontera un valor. Con solo uno de los dos extremos del par, el mutante sobrevive: la prueba sigue pasando porque su valor quedó lejos del borde desplazado. Con ambos, alguno de los dos cae del lado equivocado y la prueba falla, eliminando el mutante.

El caso 8 (edad 0) merece atención aparte. El valor 0 pertenece simultáneamente a dos descripciones informales: es no negativo y es menor de edad. La prueba fija cuál de las dos reglas gana, y el resultado depende directamente de la decisión de diseño del orden R4 antes que R5.

## Escenarios no cubiertos

- El campo `name` no participa en ninguna regla de negocio, por lo que no se particionó. Un nombre vacío o nulo no altera el resultado de `registerVoter`. Esto tiene una consecuencia en las pruebas de mutación, analizada en la página de Resultados.
- El campo `gender` tampoco interviene en ninguna regla. Las propiedades de jqwik lo generan sobre todos sus valores para verificar precisamente que no influye.
- El desbordamiento de `int` en la edad no se prueba con ejemplos; queda cubierto por la propiedad de totalidad.
