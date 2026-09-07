# Resultados

## 1. Pruebas basadas en propiedades

El repositorio base traía tres propiedades de referencia
(`unaPersonaNoVivaSiempreEsRechazada`, `nuncaDevuelveNullNiLanzaExcepcion`,
`elResultadoNoDependeDeLaInstancia`). El equipo escribió cinco adicionales.

| Propiedad | Tipo | Regla o invariante que cubre |
|---|---|---|
| `todoMenorDeEdadEsRechazado` | Regla de negocio | R5 — toda edad 0..17 devuelve UNDERAGE |
| `todoAdultoValidoSeRegistra` | Regla de negocio | R5 y R7 — toda edad 18..120 con datos válidos devuelve VALID |
| `todaEdadImposibleEsRechazada` | Regla de negocio | R4 — toda edad > 120 devuelve INVALID_AGE |
| `unRechazoNoDejaHuellaEnElRegistro` | Estructural | Idempotencia del rechazo: repetir una llamada rechazada sobre la misma instancia da el mismo resultado |
| `todoIdNoPositivoEsRechazado` | Regla de negocio | R2 — todo id ≤ 0 devuelve INVALID |

La de todo menor de edad y todo adulto se complementan entre sí, hacen que la condición de los 18 años parta el rango 0..120 sin huecos ni solapes.

`unRechazoNoDejaHuellaEnElRegistro` es la única prueba que reutiliza la misma instancia de `Registry` en vez de crear una nueva cada vez, y por eso es la única que detecta un efecto de borde en el estado interno. Protege la Decisión 3: solo se almacenan los documentos de personas registradas. Si al implementar la regla 6 el identificador se llega a guardad antes de evaluar las demás reglas, una persona rechazada quedaría ocupando su propio documento y esta propiedad lo delataría.

### Por qué los rangos de id empiezan en 1??

En las propiedades que verifican reglas de edad, el identificador se genera desde 1 y no desde 0. La razón es el orden de evaluación: R2 (identificador) se evalúa antes que las reglas de edad, y así un id no positivo devolvería INVALID y refutaría la propiedad sin que haya ningún defecto real. Restringir el rango mantiene la propiedad enfocada en la regla que se quiere verificar.

### Contraejemplo reducido (shrinking)

Esta propiedad se escribió antes de implementar la regla 2, siguiendo el mismo ciclo TDD. Al ejecutarla, jqwik la refutó:

```
org.opentest4j.AssertionFailedError:
  expected: <INVALID> but was: <VALID>

Shrunk Sample (3 steps)          Original Sample
-----------------------          ---------------
  arg0: 0                          arg0: -18
  arg1: 18                         arg1: 21
  arg2: MALE                       arg2: FEMALE

seed = -6928938760090880197
```

**Por qué la muestra reducida es más útil que la original?** 
La entrada que rompió la propiedad fue id = -18, edad = 21, genero = FEMALE. Con esos tres valores no se puede saber cuál causó el fallo: si fue el signo del id, el numero, la edad o el genero. 

La muestra reducida es id = 0, edad = 18, genero = MALE. jqwik llevó cada parámetro al valor más simple mientras el fallo siguiera reproduciéndose, y en tres pasos dejó solo lo esencial. De ahí se lee directamente que el defecto está en el valor del id (0, que es el primer valor no positivo) y que ni la edad ni el género son los causantes: la edad 18 es el mínimo válido y MALE es el primer valor del enum, osea, los valores más neutros posibles. El diagnóstico pasa de cuatro hipótesis a una sola.

*Además falló en el primer intento (`tries = 1`), lo que indica que ninguna entrada con id no positivo pasaba*

## 2. Cobertura (JaCoCo)

| Ámbito | Instrucciones | Ramas |
|---|---|---|
| Total del proyecto | 95 % | 100 % |
| `edu.unisabana.tyvs.domain.service` | 100 % | 100 % |
| `edu.unisabana.tyvs.domain.model` | 93 % | n/a |

<img width="959" height="151" alt="image" src="https://github.com/user-attachments/assets/05eec640-c238-479b-829f-0ec69dca5e6b" />


Ambos umbrales (80 % global y 80 % en dominio) quedan superados. `Registry`, donde estan las siete reglas de negocio, alcanza 100 % de
instrucciones y ramas: no queda ninguna guarda sin ejercitar en sus dos salidas.

### Líneas no cubiertas y por qué

Las únicas seis instrucciones sin cubrir están en `Person`, que queda en 81 %. Corresponden a dos métodos completos, `getName()` y `getGender()`:

No es un descuido de las pruebas. `Registry.registerVoter` consulta `getId()`, `getAge()` e `isAlive()` porque las reglas 2 a 7 dependen de esos tres campos, pero ninguna consulta el nombre ni el género. Esos dos getters no se ejecutan porque no hay comportamiento que los invoque.

Para cubrirlos habria que escribir pruebas que verifiquen que un getter devuelve lo que se le pasó al constructor, sin ninguna regla detrás. Serían pruebas de acceso a datos, no de comportamiento, y decidimos mas bien no ponerlas, ya que la cifra subiría, pero la calidad verificada del sistema no.

## 3. Pruebas de mutación (PIT)

| Ámbito | Line Coverage | Mutation Coverage | Test Strength |
|---|---|---|---|
| Total del proyecto | 93 % | 92 % (22/24) | 100 % (22/22) |
| `edu.unisabana.tyvs.domain.service` | 100 % | 100 % (18/18) | 100 % |
| `edu.unisabana.tyvs.domain.model` | 83 % | 67 % (4/6) | 100 % |

<img width="957" height="287" alt="image" src="https://github.com/user-attachments/assets/cb171d93-abbf-431b-a865-181c5901ff69" />


El umbral del enunciado es 60 % y el `pom.xml` lo tiene configurado como `mutationThreshold`, de modo que un valor menor haría fallar el build.

`Registry` elimina sus 18 mutantes: cada operador relacional, frontera y retorno que PIT alteró fue detectado por alguna prueba.

### Análisis del mutante sobreviviente

**Mutación introducida.** PIT aplicó al método `getName()` de `Person` la mutación *replaced return value with ""* (sustituir el valor de retorno por la cadena vacía). Esa mutación tembien esta en `getGender()`, cambiando el valor devuelto por `null`.

**Por qué ninguna prueba lo detectó?** Un mutante muere cuando alguna prueba observa una diferencia de comportamiento entre el código original y el mutado. Aquí no hay ninguna prueba que llame a `getName()`, ni directa ni indirectamente: `Registry` no lo invoca en ninguna de sus siete reglas. El
método mutado nunca llega a ejecutarse durante la suite, así que ninguna aserción puede notar el cambio. Coincide exactamente con lo que ya reportaba
JaCoCo: ese método está en 0 % de cobertura.

**Qué prueba lo eliminaría?** Una prueba directa sobre el getter:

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

Con ella, el mutante que devuelve `""` produciría un fallo y quedaría eliminado.

**Por qué el equipo decidió no escribirla?** Esa prueba verificaría el comportamiento del lenguaje, no una regla del sistema: comprueba que un campo asignado en el constructor se devuelve intacto, algo que Java garantiza. El mutante sobrevive porque `getName()` no participa en ninguna decisión del
dominio, y por lo tanto no hay comportamiento de negocio que proteger. Matarlo subiría la cifra sin aumentar la confianza en el sistema.

La lectura correcta de este sobreviviente no es "faltan pruebas", sino "existe código sin regla de negocio asociada".

El desglose por mutador confirma la naturaleza de los dos mutantes no eliminados. PIT los clasifica como NO_COVERAGE y no como SURVIVED: en todo el reporte, SURVIVED es 0. La distinción es exactamente la que sostiene el análisis anterior — un mutante SURVIVED es código que las pruebas ejecutan y cuya alteración no detectan; un mutante NO_COVERAGE es código que las pruebas nunca alcanzan. Los mutadores implicados son NullReturnValsMutator (8 generados, 7 eliminados) sobre getGender() y EmptyObjectReturnValsMutator (1 generado, 0 eliminados) sobre getName(). Todos los mutadores que atacan la lógica de decisión —ConditionalsBoundaryMutator (4/4), NegateConditionalsMutator (7/7), PrimitiveReturnsMutator (2/2)— quedaron eliminados al 100 %.

### Cobertura frente a mutación

Los dos números miden cosas distintas:

- **La cobertura mide qué código se ejecutó.** Una prueba que llama a un método y no afirma nada sobre el resultado lo cuenta como cubierto.
- **La mutación mide qué comportamiento se verificó.** Solo cuenta como eliminado el mutante que hace fallar alguna aserción.

De ahí que la cobertura sea inflable y la mutación no: `assertTrue(true)` sube la primera y deja la segunda intacta.

En este proyecto los dos números son cercanos (95 % y 92 %) y eso es una buena señal: indica que las pruebas no solo recorren el código, sino que verifican lo que hace. La diferencia entre ambas cifras se explica enteramente por los dos getters de `Person`.

El dato más informativo es la separación entre **Mutation Coverage (92 %)** y **Test Strength (100 %)**. Test Strength calcula el porcentaje de mutantes eliminados considerando únicamente el código que las pruebas ejecutan. Que sea 100 % significa que, de todo lo que la suite recorre, no se le escapa ni una mutación. Los dos mutantes que sobreviven están en código que la suite nunca alcanza, no en código mal verificado. Es la diferencia entre pruebas débiles y código sin razón de negocio para ser probado, y en este proyecto es lo segundo.