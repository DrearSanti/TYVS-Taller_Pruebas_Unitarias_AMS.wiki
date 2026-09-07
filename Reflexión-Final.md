# Reflexión Final

## 1. ¿Qué escenarios no se cubrieron y por qué?

**Los campos `name` y `gender` de `Person`.** Ninguna de las siete reglas de negocio los consulta: `registerVoter` decide a partir de `getId()`, `getAge()` e `isAlive()`, y nada más. La consecuencia es medible en las dos herramientas de calidad y coincide en ambas:

- JaCoCo reporta `getName()` y `getGender()` en 0 % de cobertura, lo que deja a `Person` en 81 % y al proyecto en 95 % en vez de 100 %.
- PIT no elimina los dos mutantes de esos métodos, y los clasifica como `NO_COVERAGE` y no como `SURVIVED`. En todo el reporte, `SURVIVED` es 0.

La decisión del equipo fue no escribir pruebas para cubrirlos. Serían pruebas que verifican que un getter devuelve lo que recibió el constructor, algo que garantiza el lenguaje y no una regla del sistema. Subirían las dos cifras sin aumentar la confianza en el comportamiento verificado.

La lectura correcta de esos dos huecos no es "faltan pruebas" sino "existe código sin regla de negocio asociada". Si en una versión futura el nombre o el género participaran en alguna regla —por ejemplo, rechazar inscripciones sin nombre— entonces sí habría comportamiento que proteger y las pruebas tendrían sentido.

**El desbordamiento de `int` en la edad.** No se probó con casos por ejemplo. Queda cubierto por la propiedad de totalidad  nuncaDevuelveNullNiLanzaExcepcion`, que genera enteros sin restricción de rango y verifica que el método nunca lance excepción ni devuelva null.

**Fuera del alcance por diseño del taller:** no hay persistencia, ni concurrencia, ni interfaz de usuario. El `Set` de identificadores vive en memoria y muere con la instancia, de modo que no se probó qué ocurriría con varios hilos registrando simultáneamente.

## 2. ¿Qué defectos reales detectaron las pruebas?

**Defecto 01 — precedencia entre R4 y R5 (iteración 4, Santiago).**

La prueba `shouldRejectInvalidAgeBelowZero` esperaba `INVALID_AGE` para una edad de -1 y obtuvo `UNDERAGE`. Ninguna de las dos reglas estaba mal escrita: el defecto estaba en el orden de evaluación. La guarda de mayoría de edad se evaluaba primero, y como -1 es menor que 18, capturaba el caso antes de que la validación de rango biológico pudiera actuar.

Es el defecto más instructivo del taller porque el fallo no fue "falta una regla" sino "una regla correcta está en el lugar equivocado". En un método
construido con guardas y retorno temprano, la posición de cada `if` es lógica de negocio y no estilo. Se corrigió trasladando la guarda de R4 por encima de la de R5.

**Defecto 02 — PENDIENTE (Mateo).**
> Si durante la iteración 6 apareció algún defecto propio —por ejemplo si en algún momento el identificador se registró antes de validar las demás reglas, dejando que un intento rechazado ocupara su propio documento— documentarlo aquí con caso, esperado, obtenido, causa y estado.

**Un defecto que las pruebas previnieron antes de existir.** La propiedad `unRechazoNoDejaHuellaEnElRegistro` verifica que repetir una llamada rechazada sobre la misma instancia devuelva siempre el mismo resultado. Protege la Decisión 3 del equipo: solo se almacenan los identificadores de personas efectivamente registradas. Si la implementación de R6 hubiera guardado el id antes de evaluar las demás reglas, un menor de edad rechazado habría quedado ocupando su propio documento y no habría podido inscribirse al cumplir 18 años. Es un defecto sutil que ninguna prueba por ejemplo estaba buscando.

## 3. ¿Cómo mejorarían `Registry` para facilitar su prueba?

**Separar la decisión del efecto.** Hoy `registerVoter` hace dos cosas en el mismo método: decide qué regla falla y, si ninguna falla, registra el
identificador en el `Set`. Extraer la decisión a un método sin estado —algo como `evaluar(Person)` que devuelva el `RegisterResult` sin tocar el conjunto— permitiría probar las siete reglas sin necesidad de una instancia limpia por prueba, y dejaría el efecto de registro como una responsabilidad aparte y verificable por separado.

**Extraer el almacenamiento detrás de una interfaz.** El `Set<Integer>` está fijo dentro de la clase. Recibir en su lugar un colaborador con una operación del tipo "¿ya está registrado?" permitiría sustituirlo en pruebas y, más adelante, cambiar memoria por base de datos sin tocar las reglas.

**Hacer explícito el orden de evaluación.** Las tres decisiones de diseño del equipo viven hoy en la secuencia de guardas y en la documentación del Wiki. Una lista ordenada de reglas, cada una como un objeto con su condición y su resultado, haría que el orden fuera dato y no estructura de código. Es un cambio que el alcance de este taller no justifica, pero que valdría la pena si las reglas siguieran creciendo.

## 4. Qué nos llevamos del taller

**PENDIENTE — aporte de cada integrante.**

> **Santiago:** Lo que más me cambió la forma de trabajar fue ver que el rojo
> no es un trámite. En la iteración 4 la prueba de la edad -1 no falló con
> "esperaba INVALID_AGE y obtuve VALID", que era lo que yo daba por hecho,
> sino con "obtuve UNDERAGE": una regla que ya había escrito estaba
> capturando el caso antes de tiempo. Escribiendo el código primero habría
> obtenido el mismo resultado equivocado sin ninguna señal de que algo
> estaba mal, porque el método devolvía un valor razonable. El mensaje del
> fallo fue el que me dijo dónde mirar, y no era donde yo habría buscado.

> Lo segundo fue entender para qué sirven los valores límite. Al principio
> las pruebas de 18 y 120 me parecían de relleno, porque pasaron a la
> primera y no dirigieron ningún diseño. En el reporte de PIT quedó claro
> que son ellas las que matan los mutantes que corren la frontera un valor:
> con solo el 17 y el 121, un `<=` en lugar de `<` habría sobrevivido sin
> que nadie se enterara. Una prueba que pasa desde el primer intento puede
> no aportar nada al diseño y aun así ser la única que protege una regla.
>
> **Mateo:** [pendiente]
>
> **Antonio:** La diferencia entre cobertura y mutación fue lo más útil. Las dos cifras son parecidas en este proyecto (95 % y 92 %), pero miden cosas distintas: una dice qué código se ejecutó y la otra qué comportamiento se verificó. Una prueba sin aserciones sube la primera y deja la segunda intacta. Ver que `Registry` eliminaba sus 18 mutantes mientras `Person` dejaba dos sin cubrir mostró que la calidad de una suite no se lee en un solo número.

> Lo segundo fue el shrinking. Cuando `todoIdNoPositivoEsRechazado` falló, la entrada aleatoria (`id = -18, edad = 21, FEMALE`) no decía nada; la reducida (`id = 0, edad = 18, MALE`) señalaba el problema exacto. Es la ventaja concreta de las propiedades sobre las pruebas por ejemplo: no solo exploran más casos, sino que cuando encuentran uno malo lo entregan ya diagnosticado.