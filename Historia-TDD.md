# Historia TDD

Esta página recoge los ciclos Red - Green - Refactor ejecutados sobre el dominio. Las iteraciones 1 y 2 vienen resueltas en el repositorio base del taller y no se documentan como trabajo propio.

## Iteración 3 - Regla de mayoría de edad (R5)

Responsable: Santiago Escobar. Rama `feature/edad`.

**Rojo**

Se escribió `shouldRejectUnderageAt17`: una persona viva de 17 años con documento válido debe devolver UNDERAGE.

El resultado de `mvn clean test` fue:

```text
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

```text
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

## Iteración 5 - Identificador válido (R2)

Responsable: Mateo. Rama `feature/identificador`.

**Rojo**

Se escribieron `shouldRejectWhenIdIsZero` y `shouldRejectWhenIdIsNegative`. Ambas usan personas vivas de 25 años, de modo que el identificador sea la condición que determina el rechazo.

El resultado de `mvn clean test` fue:

```text
[ERROR] RegistryTest.shouldRejectWhenIdIsNegative:172 expected: <INVALID> but was: <VALID>
[ERROR] RegistryTest.shouldRejectWhenIdIsZero:159 expected: <INVALID> but was: <VALID>
[ERROR] Tests run: 14, Failures: 2, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

Las pruebas compilaron y fallaron por aserción: el sistema aceptaba documentos que debía rechazar. El cero comprueba el límite excluido y el -5 representa un identificador negativo.

Commit: `test: reject non positive document id (RED)` — `bbd79ee`.

**Verde**

Se agregó la validación después de comprobar que la persona no fuera nula y antes de comprobar si estaba viva:

```java
if (p.getId() <= 0) {
    return RegisterResult.INVALID;
}
```

Esta posición respeta el orden R1 → R2 → R3 acordado por el equipo y documentado en la página Inicio del Wiki. Según ese orden, una persona con identificador inválido debe devolver INVALID aunque tampoco esté viva.

El resultado de `mvn clean test` fue:

```text
[INFO] Tests run: 14, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Commit: `feat: validate positive document id (GREEN)` — `3281578`.

**Refactor**

Se extrajo una constante que expresa el identificador mínimo permitido:

```java
private static final int MIN_VALID_ID = 1;
```

La condición quedó así:

```java
if (p.getId() < MIN_VALID_ID) {
    return RegisterResult.INVALID;
}
```

También se actualizó el comentario TODO para señalar que solo faltaba implementar duplicados.

Las 14 pruebas permanecieron en verde. Para identificadores enteros, comparar con `< 1` conserva el comportamiento de `<= 0`.

Aprendizaje: una prueba debe aislar la regla que quiere comprobar. Al usar personas vivas y adultas, los fallos mostraron específicamente la ausencia de validación del documento.

Commit: `refactor: extract MIN_VALID_ID constant (REFACTOR)` — `5936e29`.

## Iteración 6 - Identificadores duplicados (R6)

Responsable: Mateo. Rama `feature/identificador`.

**Rojo**

Se escribieron dos pruebas:

- `shouldRejectDuplicatedId`: después de registrar una persona con identificador 777, un segundo registro con ese identificador debe devolver DUPLICATED.
- `shouldAcceptDifferentIdAfterRegistration`: después de registrar el identificador 777, una persona válida con identificador 778 debe ser aceptada.

El resultado de `mvn clean test` fue:

```text
[ERROR] RegistryTest.shouldRejectDuplicatedId:187 expected: <DUPLICATED> but was: <VALID>
[ERROR] Tests run: 16, Failures: 1, Errors: 0, Skipped: 0
[INFO] BUILD FAILURE
```

Solo falló la prueba del duplicado. La prueba del documento diferente ya pasaba y permite comprobar que la solución no rechace indiscriminadamente todos los registros posteriores al primero.

Commit: `test: reject duplicated document id (RED)` — `95c2e26`.

**Verde**

Registry necesitaba conservar los identificadores aceptados entre llamadas. Se agregó un conjunto como atributo de instancia:

```java
private final Set<Integer> registrados = new HashSet<>();
```

Se incorporaron los imports `java.util.Set` y `java.util.HashSet`.

Después de las validaciones de edad y antes del retorno VALID se agregó:

```java
if (registrados.contains(p.getId())) {
    return RegisterResult.DUPLICATED;
}
registrados.add(p.getId());
return RegisterResult.VALID;
```

Solo se guarda el identificador cuando todas las validaciones anteriores han sido superadas, conforme a las decisiones de diseño documentadas en la página Inicio del Wiki. Así, un intento rechazado no ocupa el documento ni impide un registro válido posterior.

El resultado de `mvn clean test` fue:

```text
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Commit: `feat: track registered ids to detect duplicates (GREEN)` — `03c2bae`.

**Refactor**

Se conservó el método de preparación existente:

```java
@BeforeEach
void setUp() {
    registry = new Registry();
}
```

Se actualizó su documentación para explicar el estado que Registry ahora almacena y por qué cada prueba necesita una instancia nueva. No se introdujo `@BeforeEach` en esta etapa: ya existía y se verificó que continuara protegiendo la independencia de las pruebas.

Si las pruebas compartieran una instancia, los identificadores registrados por una podrían afectar a las siguientes y hacer que el resultado dependiera del orden de ejecución.

El conjunto es de instancia, no `static`. Un conjunto estático compartiría los identificadores incluso entre objetos Registry nuevos y rompería el aislamiento buscado. También comprometería la propiedad `elResultadoNoDependeDeLaInstancia`: registrar una persona válida en una instancia podría provocar que otra instancia la rechazara como duplicada.

La ejecución posterior al refactor mantuvo las 16 pruebas en verde, incluidas las tres propiedades de jqwik existentes en ese momento.

Aprendizaje: al incorporar estado, la preparación común deja de ser solo una forma de evitar código repetido; también garantiza que cada prueba empiece con un registro limpio. La revisión del refactor permitió hacer explícita esta condición de independencia.

Commit: `refactor: document state independence between tests (REFACTOR)` — `cd5a00f`.

## Cierre de las iteraciones 5 y 6

Se documentaron los defectos en `defectos.md` y se actualizaron comentarios y formato de las pruebas. Se comprobó que App y AppTest ya no estaban presentes y que JaCoCo no tenía una exclusión pendiente de App.

Al finalizar las iteraciones 5 y 6, la ejecución de `mvn clean test` terminó con:

```text
[INFO] Tests run: 16, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Commits de cierre:

- `docs: record defects and their verified fixes` — `ae07925`.
- `refactor: update test documentation and formatting` — `3f3e0db`.

## Verificación del cierre del equipo

Después de integrar las contribuciones posteriores de Antonio y Santiago, se actualizó la rama `master` al commit `f3b0bf0` y se ejecutó `mvn clean test` desde `registraduria`.

La ejecución del 6 de septiembre de 2026 terminó con:

- 14 pruebas por ejemplo en `RegistryTest`.
- 8 propiedades en `RegistryPropertiesTest`.
- 22 pruebas en total, sin fallos, errores ni pruebas omitidas.

```text
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Los totales de 14 y 16 pruebas registrados en las iteraciones 5 y 6 se conservan porque corresponden a sus ejecuciones históricas. El total de 22 refleja el estado del equipo en esta verificación de cierre.