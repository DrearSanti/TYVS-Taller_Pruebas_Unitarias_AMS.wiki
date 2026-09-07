# Reflexión Final

## 1. ¿Qué escenarios no se cubrieron y por qué?

**Los campos `name` y `gender` de `Person`.** Ninguna de las siete reglas de negocio los consulta: `registerVoter` decide a partir de `getId()`, `getAge()` e `isAlive()`.

Según los reportes de calidad documentados en la página Resultados:

- JaCoCo reporta `getName()` y `getGender()` en 0 % de cobertura, lo que deja a `Person` en 81 % y al proyecto en 95 %.
- PIT clasifica los dos mutantes de esos métodos como `NO_COVERAGE`. El reporte registra 0 mutantes con estado `SURVIVED`.

El equipo decidió priorizar las pruebas de las reglas de registro y no añadir pruebas directas de estos getters. Eso deja una limitación reconocida: su comportamiento no está verificado por la suite. Java no garantiza que un getter esté correctamente implementado; una prueba directa podría detectar, por ejemplo, que devolviera un valor equivocado.

Si en una versión futura el nombre o el género participaran en alguna regla —por ejemplo, rechazar inscripciones sin nombre— habría que ampliar las pruebas para proteger ese comportamiento.

**Valores extremos de edad.** No se añadieron pruebas por ejemplo específicas para los extremos del tipo `int`. La propiedad `nuncaDevuelveNullNiLanzaExcepcion` genera edades de tipo entero sin restringirlas al rango biológicamente válido y verifica que el método no lance excepciones ni devuelva null.

Esta exploración no equivale a comprobar exhaustivamente todos los enteros ni garantiza por sí sola que cada resultado corresponda a la regla correcta. Además, Registry compara la edad con límites; no realiza operaciones aritméticas sobre ella que puedan producir desbordamiento.

**Fuera del alcance por diseño del taller:** persistencia, concurrencia e interfaz de usuario. El conjunto de identificadores vive en memoria y pertenece a cada instancia. No se probó el registro simultáneo desde varios hilos ni la conservación de los datos después de finalizar el proceso.

## 2. ¿Qué defectos reales detectaron las pruebas?

**Defecto 01 — precedencia entre R4 y R5 (iteración 4, Santiago).**

La prueba `shouldRejectInvalidAgeBelowZero` esperaba `INVALID_AGE` para una edad de -1 y obtuvo `UNDERAGE`. Ninguna de las dos condiciones estaba mal escrita: el defecto estaba en el orden de evaluación. La guarda de mayoría de edad se evaluaba primero y, como -1 es menor que 18, capturaba el caso antes de que la validación del rango biológico pudiera actuar.

El fallo mostró que una regla correcta situada en el lugar equivocado puede producir un resultado incorrecto. En un método construido con guardas y retorno temprano, la posición de cada `if` forma parte de la lógica de negocio.

Se corrigió trasladando la guarda de R4 por encima de la de R5. Estado: **resuelto**.

**Defecto 02 — aceptación de identificadores no positivos (iteración 5, Mateo).**

Las pruebas `shouldRejectWhenIdIsZero` y `shouldRejectWhenIdIsNegative` usaron personas vivas de 25 años con identificadores 0 y -5. Se esperaba `INVALID`, pero ambas devolvieron `VALID` porque faltaba validar el identificador.

Se corrigió agregando la validación después de la comprobación de nulidad y antes de la condición de persona viva, respetando la precedencia de R2. Después se extrajo la constante `MIN_VALID_ID`.

Estado: **resuelto**, con ambas pruebas pasando.

**Defecto 03 — aceptación de documentos duplicados (iteración 6, Mateo).**

La prueba `shouldRejectDuplicatedId` registró una persona válida con identificador 777 y luego intentó registrar otra con el mismo identificador en la misma instancia. Se esperaba `DUPLICATED` en el segundo intento, pero se obtuvo `VALID`.

La causa era que Registry no conservaba los identificadores aceptados. Se corrigió incorporando un `Set` de instancia y consultándolo después de las demás validaciones. El identificador solo se almacena cuando el registro es válido.

Estado: **resuelto**; pasan tanto la prueba del duplicado como la de aceptación de un documento diferente.

**Un riesgo identificado: que un rechazo modifique el registro.**

La decisión del equipo establece que solo se almacenan los identificadores de personas efectivamente registradas. Guardar también los intentos rechazados podría impedir que una persona inicialmente rechazada se registrara después con datos válidos.

Ese defecto no se observó durante las iteraciones de Mateo, por lo que no se presenta como un incidente ocurrido.

La propiedad `unRechazoNoDejaHuellaEnElRegistro` verifica que repetir una llamada rechazada sobre la misma instancia conserve el resultado. Esto comprueba la estabilidad del rechazo, pero tiene un límite: un identificador almacenado indebidamente podría permanecer oculto si una validación anterior vuelve a rechazar la persona antes de consultar duplicados.

Para verificar directamente ese riesgo, una mejora sería probar esta secuencia: rechazar a una persona de 17 años y después aceptar a una persona de 18 años con el mismo identificador en la misma instancia.

## 3. ¿Cómo mejorarían `Registry` para facilitar su prueba?

**Separar la decisión del efecto.**

Actualmente `registerVoter` decide qué regla falla y, si ninguna falla, agrega el identificador al conjunto.

Podrían extraerse las validaciones que dependen únicamente de los datos de la persona a una función sin efectos secundarios. La comprobación de duplicados seguiría necesitando conocer los identificadores registrados: no puede evaluar R6 a partir de Person solamente.

Otra opción sería que la evaluación recibiera explícitamente el estado necesario, sin modificarlo, y que el registro del identificador ocurriera en una operación separada. Así podrían probarse la decisión y el cambio de estado por separado.

**Extraer el almacenamiento detrás de una interfaz.**

El `Set<Integer>` está definido dentro de la clase. Recibir un colaborador con operaciones para consultar y registrar identificadores permitiría sustituirlo en pruebas y, más adelante, cambiar memoria por persistencia sin reescribir las validaciones de la persona.

Esto también permitiría comprobar directamente que un intento rechazado no solicita almacenar su identificador.

**Hacer explícito el orden de evaluación.**

Las decisiones de diseño del equipo están expresadas en la secuencia de guardas y en el Wiki. Si las reglas crecieran, una lista ordenada de reglas podría facilitar su organización.

Para el tamaño actual del taller, las guardas son sencillas y legibles. Una estructura más compleja debería introducirse solo si facilita cambios reales y conserva las pruebas de precedencia.

## 4. Qué nos llevamos del taller

### Santiago

Lo que más me cambió la forma de trabajar fue ver que el rojo no es un trámite. En la iteración 4 la prueba de la edad -1 no falló con “esperaba INVALID_AGE y obtuve VALID”, que era lo que yo daba por hecho, sino con “obtuve UNDERAGE”: una regla que ya había escrito estaba capturando el caso antes de tiempo. Escribiendo el código primero habría obtenido el mismo resultado equivocado sin ninguna señal de que algo estaba mal, porque el método devolvía un valor razonable. El mensaje del fallo fue el que me dijo dónde mirar, y no era donde yo habría buscado.

Lo segundo fue entender para qué sirven los valores límite. Al principio las pruebas de 18 y 120 me parecían de relleno, porque pasaron a la primera y no dirigieron ningún diseño. En el reporte de PIT quedó claro que son ellas las que matan los mutantes que corren la frontera un valor: con solo el 17 y el 121, un `<=` en lugar de `<` habría sobrevivido sin que nadie se enterara. Una prueba que pasa desde el primer intento puede no aportar nada al diseño y aun así ser la única que protege una regla.

### Mateo

Al implementar identificadores y duplicados entendí por qué se escribe primero una prueba que falle. Las pruebas del identificador devolvieron VALID cuando esperaban INVALID, y la de duplicados devolvió VALID cuando esperaba DUPLICATED. Esos fallos mostraron qué comportamiento faltaba antes de modificar la implementación.

También aprendí a distinguir un fallo de aserción de un error de preparación: ejecutar Maven fuera de la carpeta del proyecto o colocar las pruebas en la clase equivocada impedía comprobar la regla.

Incorporar el Set me ayudó a entender la importancia del estado. Registry empezó a recordar los documentos aceptados, por lo que compartir una instancia entre pruebas podía hacer que una afectara a otra. El `@BeforeEach` ya existente y el conjunto de instancia permiten que cada prueba empiece con un registro limpio.

El refactor sirvió para documentar esa condición y comprobar que las pruebas continuaran pasando. Conservar los commits RED, GREEN y REFACTOR también permitió explicar el proceso a partir de evidencia concreta.

### Antonio

La diferencia entre cobertura y mutación fue lo más útil. Las dos cifras son parecidas en este proyecto (95 % y 92 %), pero miden cosas distintas: una dice qué código se ejecutó y la otra qué comportamiento se verificó. Una prueba sin aserciones sube la primera y deja la segunda intacta. Ver que `Registry` eliminaba sus 18 mutantes mientras `Person` dejaba dos sin cubrir mostró que la calidad de una suite no se lee en un solo número.

Lo segundo fue el shrinking. Cuando `todoIdNoPositivoEsRechazado` falló, la entrada aleatoria (`id = -18, edad = 21, FEMALE`) no decía nada; la reducida (`id = 0, edad = 18, MALE`) señalaba el problema exacto. Es la ventaja concreta de las propiedades sobre las pruebas por ejemplo: no solo exploran más casos, sino que cuando encuentran uno malo lo entregan ya diagnosticado.

## 5. Estado verificado al cierre

En la ejecución de `mvn clean test` del 6 de septiembre de 2026, sobre `master` en el commit `f3b0bf0`, se obtuvieron:

- 14 pruebas por ejemplo.
- 8 propiedades.
- 22 pruebas en total, sin fallos ni errores.

```text
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

Este resultado corresponde a las pruebas ejecutadas con Maven. Las cifras de cobertura y mutación se documentan por separado en la página Resultados.