<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Resultados</span></h1><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>1. Verificación final</span></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Sobre la versión de<span class="Apple-converted-space"> </span></span><code><span>master</span></code><span><span class="Apple-converted-space"> </span>correspondiente al commit<span class="Apple-converted-space"> </span></span><code><span>f3b0bf0</span></code><span>, se ejecutaron:</span></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code><span>mvn clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage</span></code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Ambos comandos terminaron con<span class="Apple-converted-space"> </span></span><code><span>BUILD SUCCESS</span></code><span><span class="Apple-converted-space"> </span>el 6 de septiembre de 2026.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>La ejecución de pruebas terminó con 14 pruebas por ejemplo y 8 propiedades:</span></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code><span><span>[INFO]</span> Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
<span>[INFO]</span> BUILD SUCCESS</span></code></pre><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>2. Pruebas basadas en propiedades</span></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>El repositorio base traía tres propiedades de referencia:</span></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><p><code><span>unaPersonaNoVivaSiempreEsRechazada</span></code><span>.</span></p></li><li><p><code><span>nuncaDevuelveNullNiLanzaExcepcion</span></code><span>.</span></p></li><li><p><code><span>elResultadoNoDependeDeLaInstancia</span></code><span>.</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>El equipo escribió cinco adicionales:</span></p>
Propiedad | Tipo | Comportamiento comprobado
-- | -- | --
todoMenorDeEdadEsRechazado | Regla de negocio | Personas vivas con identificador positivo y edad entre 0 y 17 devuelven UNDERAGE.
todoAdultoValidoSeRegistra | Regla de negocio | Personas vivas con identificador positivo y edad entre 18 y 120 devuelven VALID en una instancia nueva.
todaEdadImposibleEsRechazada | Regla de negocio | Personas vivas con identificador positivo y edades generadas entre 121 y 1000 devuelven INVALID_AGE.
unRechazoNoDejaHuellaEnElRegistro | Estructural | Repetir el registro de la misma persona menor de edad en la misma instancia conserva el resultado.
todoIdNoPositivoEsRechazado | Regla de negocio | Identificadores generados entre -1000 y 0, con edad adulta válida y persona viva, devuelven INVALID.

<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Ninguna prueba llama a esos métodos, por lo que sus modificaciones no llegan a ser observadas por una aserción.</span></p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Qué prueba detectaría la mutación de getName</span></h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Una prueba directa podría verificar el contrato del getter:</span></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><code><span>@Test
@DisplayName("El nombre devuelto es el mismo que se recibio al construir")
void shouldReturnTheNameGivenInConstructor() {
    // Arrange
    Person p = new Person("Luis", 777, 25, Gender.MALE, true);

    // Act
    String nombre = p.getName();

    // Assert
    assertEquals("Luis", nombre);
}</span></code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>El retorno mutado<span class="Apple-converted-space"> </span></span><code><span>""</span></code><span><span class="Apple-converted-space"> </span>contradice la aserción que espera<span class="Apple-converted-space"> </span></span><code><span>"Luis"</span></code><span>. De manera equivalente, una prueba que espere<span class="Apple-converted-space"> </span></span><code><span>Gender.MALE</span></code><span>al consultar<span class="Apple-converted-space"> </span></span><code><span>getGender()</span></code><span><span class="Apple-converted-space"> </span>detectaría el retorno mutado<span class="Apple-converted-space"> </span></span><code><span>null</span></code><span>.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Estas pruebas se presentan como propuestas de mejora y no forman parte de las 22 pruebas ni de las métricas reportadas.</span></p><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Interpretación de Test Strength</span></h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>El 100 % de Test Strength significa que se eliminaron todos los mutantes cubiertos de esta ejecución: 22 de 22.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Es evidencia favorable sobre las mutaciones generadas y alcanzadas. No demuestra ausencia de defectos ni cobertura de todos los comportamientos posibles.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Código de referencia:<span class="Apple-converted-space"> </span></span><a href="https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java"><span>Registry</span></a><span>.</span></p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>5. Cobertura frente a mutación</span></h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Las dos métricas responden preguntas diferentes:</span></p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><p><strong><span>Cobertura:</span></strong><span><span class="Apple-converted-space"> </span>qué instrucciones, líneas o ramas se ejecutaron.</span></p></li><li><p><strong><span>Mutación:</span></strong><span><span class="Apple-converted-space"> </span>qué alteraciones del código fueron detectadas por las pruebas.</span></p></li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Una prueba puede ejecutar código del dominio y después comprobar únicamente<span class="Apple-converted-space"> </span></span><code><span>assertTrue(true)</span></code><span>. En ese caso, la cobertura del dominio aumenta por el código ejecutado, pero esa aserción no comprueba su resultado.<span class="Apple-converted-space"> </span></span><code><span>assertTrue(true)</span></code><span><span class="Apple-converted-space"> </span>por sí solo no aumenta la cobertura del dominio.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Una prueba sin aserciones explícitas todavía podría detectar ciertos mutantes si provocan una excepción inesperada. Por eso no se puede concluir automáticamente que su resultado de mutación será cero.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>En este proyecto, el 95 % de cobertura de instrucciones de JaCoCo y el 92 % de mutación de PIT muestran resultados favorables, pero no se restan ni se interpretan como la misma medida. PIT también informa cobertura de líneas sobre las clases que muta, con un alcance diferente al resumen de instrucciones de JaCoCo.</span></p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>Ambos reportes coinciden en una limitación concreta: los getters<span class="Apple-converted-space"> </span></span><code><span>getName()</span></code><span><span class="Apple-converted-space"> </span>y<span class="Apple-converted-space"> </span></span><code><span>getGender()</span></code><span><span class="Apple-converted-space"> </span>no son ejecutados por la suite.</span></p><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><span>6. Límites de la evidencia</span></h2><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-line: none; text-decoration-thickness: auto; text-decoration-style: solid;"><li><p><span>Las 22 pruebas pasan sobre la versión verificada.</span></p></li><li><p><span>Las métricas superan los umbrales del taller.</span></p></li><li><p><span>Los rangos de las propiedades son los definidos en sus generadores.</span></p></li><li><p><span>La estabilidad de un rechazo no demuestra por sí sola ausencia de cambios internos.</span></p></li><li><p><span>La cobertura completa de Registry y sus 18 mutantes eliminados no prueban exhaustivamente todas las secuencias posibles.</span></p></li><li><p><span>Los getters sin cobertura quedan identificados junto con pruebas propuestas para verificarlos.</span></p></li></ul># Resultados

## 1. Verificación final

Sobre la versión de `master` correspondiente al commit `f3b0bf0`, se ejecutaron:

```bash
mvn clean verify
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

Ambos comandos terminaron con `BUILD SUCCESS` el 6 de septiembre de 2026.

La ejecución de pruebas terminó con 14 pruebas por ejemplo y 8 propiedades:

```text
[INFO] Tests run: 22, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

## 2. Pruebas basadas en propiedades

El repositorio base traía tres propiedades de referencia:

- `unaPersonaNoVivaSiempreEsRechazada`.
- `nuncaDevuelveNullNiLanzaExcepcion`.
- `elResultadoNoDependeDeLaInstancia`.

El equipo escribió cinco adicionales:

| Propiedad | Tipo | Comportamiento comprobado |
|---|---|---|
| `todoMenorDeEdadEsRechazado` | Regla de negocio | Personas vivas con identificador positivo y edad entre 0 y 17 devuelven UNDERAGE. |
| `todoAdultoValidoSeRegistra` | Regla de negocio | Personas vivas con identificador positivo y edad entre 18 y 120 devuelven VALID en una instancia nueva. |
| `todaEdadImposibleEsRechazada` | Regla de negocio | Personas vivas con identificador positivo y edades generadas entre 121 y 1000 devuelven INVALID_AGE. |
| `unRechazoNoDejaHuellaEnElRegistro` | Estructural | Repetir el registro de la misma persona menor de edad en la misma instancia conserva el resultado. |
| `todoIdNoPositivoEsRechazado` | Regla de negocio | Identificadores generados entre -1000 y 0, con edad adulta válida y persona viva, devuelven INVALID. |

Las propiedades de menores y adultos comprueban los dos lados de la frontera de 18 años. Los generadores exploran combinaciones dentro de sus rangos; no equivalen a verificar exhaustivamente todas las entradas posibles.

La propiedad de rechazo reutiliza una instancia para observar el comportamiento entre llamadas. Las pruebas por ejemplo de duplicados también reutilizan una instancia dentro de cada prueba.

### Alcance de la propiedad de rechazo

`unRechazoNoDejaHuellaEnElRegistro` comprueba que dos rechazos consecutivos produzcan el mismo resultado. No demuestra por sí sola que el conjunto interno permanezca intacto: una validación anterior podría seguir rechazando a la persona y ocultar una modificación indebida del conjunto.

Para comprobar directamente que un rechazo no ocupa el documento, una mejora sería rechazar a una persona de 17 años y luego aceptar a otra de 18 años con el mismo identificador en la misma instancia.

### Por qué los identificadores empiezan en 1 en las propiedades de edad

R2 se evalúa antes que las reglas de edad. Por tanto, un identificador no positivo produciría INVALID y desviaría la prueba del comportamiento que busca comprobar.

Restringir el identificador a valores positivos permite evaluar las reglas de edad con las demás condiciones válidas.

### Contraejemplo reducido: shrinking

Antonio documentó este contraejemplo histórico para `todoIdNoPositivoEsRechazado`:

```text
org.opentest4j.AssertionFailedError:
  expected: <INVALID> but was: <VALID>

Shrunk Sample (3 steps)          Original Sample
-----------------------          ---------------
  arg0: 0                          arg0: -18
  arg1: 18                         arg1: 21
  arg2: MALE                       arg2: FEMALE

seed = -6928938760090880197
```

La muestra original utilizaba identificador -18, edad 21 y género FEMALE. jqwik redujo la entrada hasta identificador 0, edad 18 y género MALE conservando el fallo.

La muestra reducida facilita el diagnóstico: presenta el límite inválido del identificador junto con una edad adulta válida. La interpretación se completa con las reglas del dominio, que no consultan el género.

El shrinking simplifica un contraejemplo; no demuestra por sí solo cuál es la causa ni garantiza encontrar un mínimo global.

Que la ejecución histórica fallara en el primer intento (`tries = 1`) significa que la primera entrada evaluada refutó la propiedad. No demuestra que todas las entradas del rango fallen.

En la ejecución final, esta propiedad pasa.

Código de referencia: [[RegistryPropertiesTest](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java)](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/test/java/edu/unisabana/tyvs/domain/service/RegistryPropertiesTest.java).

## 3. Cobertura de código: JaCoCo

El reporte se generó con `mvn clean verify` en `registraduria/target/site/jacoco/index.html`.

| Ámbito | Instrucciones | Ramas |
|---|---|---|
| Total del proyecto | 95 % | 100 % |
| `edu.unisabana.tyvs.domain.service` | 100 % | 100 % |
| `edu.unisabana.tyvs.domain.model` | 93 % | No aplica |

<img width="959" height="151" alt="Resumen de cobertura JaCoCo" src="https://github.com/user-attachments/assets/05eec640-c238-479b-829f-0ec69dca5e6b" />

El reporte final registra 143 instrucciones cubiertas de 149 y 14 ramas cubiertas de 14. Se supera el umbral de 80 % global y en el dominio.

Registry alcanza 100 % de instrucciones y ramas. Esto indica que se ejecutaron ambas salidas de sus condiciones, pero no demuestra que se hayan probado todas las combinaciones o secuencias posibles.

### Código sin cobertura

Las seis instrucciones sin cubrir corresponden a `getName()` y `getGender()` en Person, cuya cobertura de instrucciones es 81 %.

Registry consulta el identificador, la edad y el estado de vida. Ninguna regla de registro utiliza el nombre o el género, y la suite tampoco llama directamente a sus getters.

El equipo priorizó las reglas de registro y dejó esos accesos sin pruebas directas. Es una limitación reconocida: Java no garantiza que el programador haya implementado correctamente un getter.

Código de referencia: [[Person](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Person.java)](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/main/java/edu/unisabana/tyvs/domain/model/Person.java).

## 4. Pruebas de mutación: PIT

El reporte se generó con:

```bash
mvn test-compile org.pitest:pitest-maven:mutationCoverage
```

Ubicación: `registraduria/target/pit-reports/index.html`.

| Ámbito | Line Coverage | Mutation Coverage | Test Strength |
|---|---|---|---|
| Total analizado por PIT | 93 % | 92 % (22/24) | 100 % (22/22) |
| `edu.unisabana.tyvs.domain.service` | 100 % | 100 % (18/18) | 100 % |
| `edu.unisabana.tyvs.domain.model` | 83 % | 67 % (4/6) | 100 % |

<img width="957" height="287" alt="Resumen de pruebas de mutación PIT" src="https://github.com/user-attachments/assets/cb171d93-abbf-431b-a865-181c5901ff69" />

La salida final confirma:

```text
>> Line Coverage (for mutated classes only): 26/28 (93%)
>> Generated 24 mutations Killed 22 (92%)
>> Mutations with no coverage 2. Test strength 100%
[INFO] BUILD SUCCESS
```

Se supera el umbral de mutación de 60 % configurado en el proyecto.

Registry elimina los 18 mutantes generados sobre su código. Person elimina 4 de 6; los otros dos corresponden a métodos sin cobertura.

### Análisis de los mutantes no eliminados

PIT distingue dos situaciones:

- `SURVIVED`: el código mutado fue ejecutado, pero las pruebas no detectaron el cambio.
- `NO_COVERAGE`: ninguna prueba alcanzó el código mutado.

En esta ejecución hay **0 SURVIVED y 2 NO_COVERAGE**. Se analizan estos dos mutantes no eliminados sin atribuirles un estado distinto al reportado.

| Método | Mutación | Estado |
|---|---|---|
| `Person.getName()` | Sustituir el retorno por `""`. | NO_COVERAGE |
| `Person.getGender()` | Sustituir el retorno por `null`. | NO_COVERAGE |

Ninguna prueba llama a esos métodos, por lo que sus modificaciones no llegan a ser observadas por una aserción.

### Qué prueba detectaría la mutación de getName

Una prueba directa podría verificar el contrato del getter:

```java
@Test
@DisplayName("El nombre devuelto es el mismo que se recibio al construir")
void shouldReturnTheNameGivenInConstructor() {
    // Arrange
    Person p = new Person("Luis", 777, 25, Gender.MALE, true);

    // Act
    String nombre = p.getName();

    // Assert
    assertEquals("Luis", nombre);
}
```

El retorno mutado `""` contradice la aserción que espera `"Luis"`. De manera equivalente, una prueba que espere `Gender.MALE` al consultar `getGender()` detectaría el retorno mutado `null`.

Estas pruebas se presentan como propuestas de mejora y no forman parte de las 22 pruebas ni de las métricas reportadas.

### Interpretación de Test Strength

El 100 % de Test Strength significa que se eliminaron todos los mutantes cubiertos de esta ejecución: 22 de 22.

Es evidencia favorable sobre las mutaciones generadas y alcanzadas. No demuestra ausencia de defectos ni cobertura de todos los comportamientos posibles.

Código de referencia: [[Registry](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)](https://github.com/DrearSanti/TYVS-Taller_Pruebas_Unitarias_AMS/blob/f3b0bf045ed3b9e5a7bd7a1aa5a2bacd82efbbf7/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java).

## 5. Cobertura frente a mutación

Las dos métricas responden preguntas diferentes:

- **Cobertura:** qué instrucciones, líneas o ramas se ejecutaron.
- **Mutación:** qué alteraciones del código fueron detectadas por las pruebas.

Una prueba puede ejecutar código del dominio y después comprobar únicamente `assertTrue(true)`. En ese caso, la cobertura del dominio aumenta por el código ejecutado, pero esa aserción no comprueba su resultado. `assertTrue(true)` por sí solo no aumenta la cobertura del dominio.

Una prueba sin aserciones explícitas todavía podría detectar ciertos mutantes si provocan una excepción inesperada. Por eso no se puede concluir automáticamente que su resultado de mutación será cero.

En este proyecto, el 95 % de cobertura de instrucciones de JaCoCo y el 92 % de mutación de PIT muestran resultados favorables, pero no se restan ni se interpretan como la misma medida. PIT también informa cobertura de líneas sobre las clases que muta, con un alcance diferente al resumen de instrucciones de JaCoCo.

Ambos reportes coinciden en una limitación concreta: los getters `getName()` y `getGender()` no son ejecutados por la suite.

## 6. Límites de la evidencia

- Las 22 pruebas pasan sobre la versión verificada.
- Las métricas superan los umbrales del taller.
- Los rangos de las propiedades son los definidos en sus generadores.
- La estabilidad de un rechazo no demuestra por sí sola ausencia de cambios internos.
- La cobertura completa de Registry y sus 18 mutantes eliminados no prueban exhaustivamente todas las secuencias posibles.
- Los getters sin cobertura quedan identificados junto con pruebas propuestas para verificarlos.