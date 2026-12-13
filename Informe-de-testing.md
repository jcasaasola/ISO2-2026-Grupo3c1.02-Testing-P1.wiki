# Informe de Ejecución de Pruebas y Cobertura — Problema 2 (Paso 3)

* **Repositorio:** `ISO2-2026-Grupo3C1.02-Testing-P2`
* **Rama de pruebas:** `hotfix`
* **Pareja responsable (Paso 3):** Pareja 1 (Rubén Alaminos Borrallo, Javier Casasola Indiano)
* **Framework y herramientas:** JUnit 5 (`5.11.4`), Maven Surefire (`3.5.2`) y JaCoCo (`0.8.12`)

---

## 1. Estructura de la Suite de Pruebas (`src/test`)

Siguiendo el diseño teórico elaborado por la Pareja 3 (`ISO2-2026-Grupo3C1.02-Testing-P2.pdf`), se han implementado tres clases de prueba en `src/test/java/es/uclm/esi/iso2/becas/`:

1. **`EstudianteTest` (Unidad U1):** Verifica la construcción válida y los *getters* (`MC-1`), los valores límite e inválidos de los cinco atributos (`EU-16` a `EU-33`, `DC-8` a `DC-12`, `MC-18` a `MC-24`) y los casos de conjetura de errores con valores no finitos (`EU-20`, `EU-23`, `EU-26`, `EU-31`).
2. **`GestorBecasImplTest` (Unidad U2):** Cubre el estudiante nulo (`EU-34`, `DC-1`, `MC-16`), las 5 salidas simples (`S-1` a `S-5`), las 7 combinaciones de ambigüedad (`S-6` a `S-12` verificando `BecaAmbiguaException` y `getBecasCompatibles()`), los casos *Each Use* válidos (`EU-1` a `EU-15`), cobertura de decisiones (`DC-2` a `DC-7`), cobertura MC/DC completa (`MC-1` a `MC-17`) y casos representativos de *Pairwise*.
3. **`MainTest` (Unidad U3):** Redirige `System.in`, `System.out` y `System.err` fijando `Locale("es", "ES")` para verificar el flujo completo por consola (`CLI-1` a `CLI-6`).

---

## 2. Resumen de Ejecución (Maven Surefire)

| Métrica Surefire | Resultado |
| :--- | :--- |
| **Total de tests ejecutados** | **76** |
| **Tests superados (Passed)** | **69** |
| **Tests fallidos por defectos documentados (Failures / Errors)** | **7** (5 *Failures* por Defecto 2 + 2 *Errors* por Defecto 4) |

### Trazabilidad de los 7 fallos detectados (Defectos documentados en Anexo B)
* **Defecto 2 (`Double.NaN` / `Double.POSITIVE_INFINITY` no rechazados en `Estudiante`):**
  * `EstudianteTest.testDefecto2NotaNaN` (`EU-20`): Esperaba `IllegalArgumentException`, pero el constructor aceptó `NaN`.
  * `EstudianteTest.testDefecto2RentaNaN` (`EU-23`): Esperaba `IllegalArgumentException`, pero el constructor aceptó `NaN`.
  * `EstudianteTest.testDefecto2DistanciaInfinita` (`EU-26`): Esperaba `IllegalArgumentException`, pero el constructor aceptó `+Infinity`.
  * `EstudianteTest.testDefecto2DiscapacidadNaN` (`EU-31`): Esperaba `IllegalArgumentException`, pero el constructor aceptó `NaN`.
  * `MainTest.testCli6Defecto2NaNConsola` (`CLI-6`): Al introducir `NaN` por consola, el sistema devolvió `SIN_BECA` en lugar de un mensaje de error.
* **Defecto 4 (`InputMismatchException` no capturada en `Main`):**
  * `MainTest.testCli4Defecto4EntradaTexto` (`CLI-4`): Introducir texto (`ocho`) provoca `InputMismatchException` sin capturar en `Scanner.nextDouble()`.
  * `MainTest.testCli5Defecto4SeparadorPunto` (`CLI-5`): Introducir punto decimal (`8.5`) bajo configuración regional española provoca `InputMismatchException`.

---

## 3. Informe de Cobertura de Código (JaCoCo)

La cobertura alcanzada supera ampliamente el umbral mínimo del **80%** exigido para la certificación del producto:

| Clase | Cobertura de Instrucciones | Cobertura de Ramas | Métodos Cubiertos |
| :--- | :---: | :---: | :---: |
| `Estudiante` | **100%** | **100%** | 6 / 6 |
| `GestorBecasImpl` | **100%** | **100%** | 2 / 2 |
| `BecaAmbiguaException` | **100%** | n/a | 2 / 2 |
| `TipoBeca` | **100%** | n/a | 4 / 4 |
| `Main` | **94%** | n/a | 2 / 2 |
| **TOTAL PROYECTO** | **~98%** | **100%** | **16 / 16** |
