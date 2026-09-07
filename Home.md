# Taller de Pruebas Unitarias (TDD) — Registraduría

**Curso:** Testing y Validación de Software
**Programa:** Maestría en Ingeniería de Software – Universidad de La Sabana

## Resumen del dominio

El ejercicio simula el servicio de inscripción de votantes de una registraduría. La clase `Registry` ([código](../blob/main/registraduria/src/main/java/edu/unisabana/tyvs/domain/service/Registry.java)) expone un único método de negocio:

```java
RegisterResult registerVoter(Person p)
```

que decide si una persona (`Person`) queda registrada como votante, aplicando siete reglas de negocio evaluadas en orden estricto (la primera que falla determina el resultado):

| # | Regla | Resultado |
|---|-------|-----------|
| R1 | La persona no puede ser nula | `INVALID` |
| R2 | El id debe ser positivo (`id > 0`) | `INVALID` |
| R3 | La persona debe estar viva | `DEAD` |
| R4 | La edad debe ser biológicamente posible (`0 ≤ edad ≤ 120`) | `INVALID_AGE` |
| R5 | La persona debe ser mayor de edad (`edad ≥ 18`) | `UNDERAGE` |
| R6 | Solo una inscripción por documento | `DUPLICATED` |
| R7 | Si cumple todo lo anterior | `VALID` |

## Alcance del taller

- Dominio puro: sin bases de datos, sin HTTP, sin frameworks externos (Arquitectura Limpia).
- Desarrollo guiado por pruebas (**TDD**, Red → Green → Refactor) para construir las reglas R2, R4, R5 y R6 sobre el punto de partida que entrega el profesor (R1 y R3 ya implementadas).
- Pruebas por ejemplo (JUnit 5, patrón **AAA**) y pruebas basadas en propiedades (**jqwik**).
- Medición de calidad de las pruebas con **cobertura (JaCoCo)** y **mutación (PIT)**.
- Trazabilidad de cada regla de negocio a un escenario **BDD (Given–When–Then)**.

