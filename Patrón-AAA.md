## ¿Qué es el patrón AAA?

El patrón AAA organiza una prueba en tres fases para que sea fácil identificar qué prepara, qué ejecuta y qué comprueba:

- **Arrange:** prepara los datos, los objetos y el estado inicial.
- **Act:** ejecuta la acción cuyo comportamiento se quiere comprobar.
- **Assert:** compara el resultado obtenido con el esperado.

## Ejemplo del proyecto

La prueba `shouldRejectDuplicatedId` comprueba que un documento previamente registrado sea rechazado:

```java
@Test
@DisplayName("Un documento ya registrado se rechaza con DUPLICATED")
void shouldRejectDuplicatedId() {
    // Arrange: ya hay una persona registrada con este documento
    Person primera = new Person("Luis", 777, 25, Gender.MALE, true);
    Person segunda = new Person("Luis", 777, 25, Gender.MALE, true);
    registry.registerVoter(primera);

    // Act
    RegisterResult result = registry.registerVoter(segunda);

    // Assert
    assertEquals(RegisterResult.DUPLICATED, result);
}
```

En el **Arrange**, se construyen las dos personas y se registra la primera. Esta llamada previa a `registerVoter` prepara el escenario “ya hay alguien registrado con ese documento”.

En el **Act**, se intenta registrar a la segunda persona con el mismo identificador.

En el **Assert**, se verifica que ese segundo intento devuelva `DUPLICATED`.

Este ejemplo muestra que Arrange no se limita a construir objetos: también puede ejecutar operaciones necesarias para establecer el estado inicial. Aunque el método se llama dos veces, solo la segunda llamada es la acción bajo prueba.

## Pautas aplicadas

- Separar las fases con comentarios explícitos.
- Mantener una sola acción bajo evaluación en la fase Act.
- Usar `@BeforeEach` para la preparación común.
- Usar nombres descriptivos que expresen el comportamiento esperado y, cuando corresponda, su condición mediante la estructura `shouldXWhenY`. Por ejemplo, `shouldRejectWhenIdIsZero`. Se conservaron los nombres acordados en la matriz del equipo, como `shouldRejectDuplicatedId`.
- Verificar resultados concretos mediante aserciones como `assertEquals`.

## Preparación común e independencia

En `RegistryTest`, cada prueba recibe una instancia nueva:

```java
@BeforeEach
void setUp() {
    registry = new Registry();
}
```

Esto evita repetir la construcción de Registry en cada prueba y garantiza que ninguna herede identificadores registrados por otra.

Esta independencia es especialmente importante desde la implementación de duplicados: Registry guarda los identificadores aceptados en un `Set` de instancia. Si varias pruebas compartieran el mismo Registry, sus resultados podrían depender del orden de ejecución.

El conjunto tampoco debe ser `static`, porque entonces los identificadores se compartirían entre distintas instancias y crear un Registry nuevo no bastaría para aislar las pruebas.