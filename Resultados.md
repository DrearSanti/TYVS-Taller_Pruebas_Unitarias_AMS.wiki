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

La de todo menor de edad y todo adulto se complementan entre sí, hacen que la condición de los 18 años parte el rango 0..120 sin huecos ni solapes.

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

> **PENDIENTEEE**

## 3. Pruebas de mutación (PIT)

> **TAMBIÉN PENDIENTE**