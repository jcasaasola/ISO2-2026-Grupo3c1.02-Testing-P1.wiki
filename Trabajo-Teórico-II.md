# Trabajo de Teoría 2 — Diseño de Casos de Prueba (ET.02.01)
## Sistema de Control de Riego para Invernaderos

* **Asignatura:** Ingeniería del Software II · Grado en Ingeniería Informática · Curso 2026/2027
* **Equipo:** `3C1.02`
* **Fecha:** 30 de Noviembre de 2026
* **Repositorio:** [github.com/Alvaro63374/ISO2-2026-Grupo3C1-Testing-P3](https://github.com/Alvaro63374/ISO2-2026-Grupo3C1-Testing-P3)

### Integrantes y Reparto de Roles
* **Rubén Alaminos Borrallo** (`Ruben.alaminos@alu.uclm.es`) — Pareja 1 *(Paso 2: Diseño de Casos de Prueba)*
* **Javier Casasola Indiano** (`Javier.casasola@alu.uclm.es`) — Pareja 1 *(Paso 2: Diseño de Casos de Prueba)*
* **Raúl Martínez Villacañas** (`Raul.martinez30@alu.uclm.es`) — Pareja 2 *(Paso 3: Pruebas JUnit y JaCoCo)*
* **Silviu-Daniel Zamfir** (`SilviuDaniel.zamfir1@alu.uclm.es`) — Pareja 2 *(Paso 3: Pruebas JUnit y JaCoCo)*
* **Álvaro Meléndez Rodriguez** (`Alvaro.melendez@alu.uclm.es`) — Pareja 3 *(Paso 1: Implementación Java/Maven)*
* **Álvaro Martínez Gutierrez** (`Alvaro.martinez43@alu.uclm.es`) — Pareja 3 *(Paso 1: Implementación Java/Maven)*

---

## Índice

1. [Pseudocódigo de los métodos identificados](#1-pseudocódigo-de-los-métodos-identificados)
   * [1.1 Constructor DatosInvernadero(humedadSuelo, temperaturaAmbiente, previsionLluvia, hora)](#11-constructor-datosinvernadero)
   * [1.2 Método GestorRiegoImpl.evaluarCicloRiego(datos)](#12-método-gestorriegoimplevaluarcicloriego)
2. [Identificación de las unidades de prueba](#2-identificación-de-las-unidades-de-prueba)
3. [Variables a tener en cuenta para probar los métodos](#3-variables-a-tener-en-cuenta-para-probar-los-métodos)
4. [Valores de prueba por técnica (CE, VL y Conjetura de Errores)](#4-valores-de-prueba-por-técnica-ce-vl-y-conjetura-de-errores)
   * [4.1 Variable datos (DatosInvernadero)](#41-variable-datos-datosinvernadero)
   * [4.2 Variable humedadSuelo (H)](#42-variable-humedadsuelo-h)
   * [4.3 Variable temperaturaAmbiente (T)](#43-variable-temperaturaambiente-t)
   * [4.4 Variable previsionLluvia (L)](#44-variable-previsionlluvia-l)
   * [4.5 Variable hora (F)](#45-variable-hora-f)
5. [Número máximo posible de casos de prueba (Combinatoria)](#5-número-máximo-posible-de-casos-de-prueba-combinatoria)
6. [Conjunto de casos de prueba para cobertura Each Use](#6-conjunto-de-casos-de-prueba-para-cobertura-each-use)
7. [Cobertura Pairwise (combinación por pares / PICT)](#7-cobertura-pairwise-combinación-por-pares--pict)
8. [Cobertura de decisiones (Ramas)](#8-cobertura-de-decisiones-ramas)
9. [Cobertura MC/DC (Modified Condition/Decision Coverage)](#9-cobertura-mcdc-modified-conditiondecision-coverage)
10. [Análisis de resultados, cobertura e influencia de la implementación](#10-análisis-de-resultados-cobertura-e-influencia-de-la-implementación)
    * [10.1 Comparativa del número de casos (Apartados 4, 5 y 6) y cobertura alcanzada](#101-comparativa-del-número-de-casos-apartados-4-5-y-6-y-cobertura-alcanzada)
    * [10.2 Influencia de la implementación en el diseño e implementación de los casos de prueba](#102-influencia-de-la-implementación-en-el-diseño-e-implementación-de-los-casos-de-prueba)

---

## 1. Pseudocódigo de los métodos identificados

A partir del análisis del código fuente implementado por la Pareja 3 en el repositorio del Problema 3 (paquete `es.uclm.esi.iso2.riego`), la lógica de negocio y la validación de invariantes del dominio se concentran en dos métodos críticos: el constructor de la clase inmutable `DatosInvernadero` y el método `evaluarCicloRiego` de la clase `GestorRiegoImpl`.

### 1.1 Constructor DatosInvernadero

```text
ALGORITMO ConstruirDatosInvernadero(humedadSuelo: Real, temperaturaAmbiente: Real,
                                    previsionLluvia: Booleano, hora: Hora)
INICIO
    SI (humedadSuelo < 0.0) O (humedadSuelo > 100.0) ENTONCES
        LANZAR ExcepcionArgumentoIlegal("La humedad del suelo debe estar entre 0% y 100%.")
    FIN SI

    SI (temperaturaAmbiente < -50.0) O (temperaturaAmbiente > 70.0) ENTONCES
        LANZAR ExcepcionArgumentoIlegal("La temperatura ambiente está fuera de rango [-50, 70] ºC.")
    FIN SI

    SI (hora = NULO) ENTONCES
        LANZAR ExcepcionArgumentoIlegal("La hora no puede ser nula.")
    FIN SI

    ESTE.humedadSuelo <- humedadSuelo
    ESTE.temperaturaAmbiente <- temperaturaAmbiente
    ESTE.previsionLluvia <- previsionLluvia
    ESTE.hora <- hora
FIN
```

### 1.2 Método GestorRiegoImpl.evaluarCicloRiego

```text
ALGORITMO evaluarCicloRiego(datos: DatosInvernadero) : RecomendacionRiego
CONSTANTES
    INICIO_INSOLACION <- 12:00
    FIN_INSOLACION <- 16:00
INICIO
    SI (datos = NULO) ENTONCES
        LANZAR ExcepcionArgumentoIlegal("Los datos del invernadero no pueden ser nulos.")
    FIN SI

    humedad <- datos.getHumedadSuelo()
    temp <- datos.getTemperaturaAmbiente()
    lluvia <- datos.isPrevisionLluvia()
    hora <- datos.getHora()

    // Decisión 1: Emergencia por helada
    SI (humedad > 60.0) Y (temp < 5.0) ENTONCES
        DEVOLVER DRENAJE_EMERGENCIA
    FIN SI

    // Decisión 2: Franja de máxima insolación
    esMaximaInsolacion <- NO (hora < INICIO_INSOLACION) Y NO (hora > FIN_INSOLACION)
    SI (esMaximaInsolacion) ENTONCES
        // Decisión 2.1
        SI (humedad < 10.0) ENTONCES
            DEVOLVER RIEGO_CRITICO
        FIN SI
        DEVOLVER POSPONER_RIEGO
    FIN SI

    // Decisión 3: Previsión de lluvia con humedad baja
    SI (humedad < 40.0) Y (lluvia = VERDADERO) ENTONCES
        DEVOLVER NO_REGAR
    FIN SI

    // Decisión 4: Riego intenso
    SI (humedad < 20.0) Y (temp > 25.0) Y (NO lluvia) ENTONCES
        DEVOLVER RIEGO_INTENSO
    FIN SI

    // Decisión 5: Riego ligero
    SI (humedad >= 20.0) Y (humedad <= 40.0) Y (temp > 25.0) Y (NO lluvia) ENTONCES
        DEVOLVER RIEGO_LIGERO
    FIN SI

    // Caso por defecto
    DEVOLVER SIN_ACCION
FIN
```

---

## 2. Identificación de las unidades de prueba

Analizando la arquitectura del sistema en el paquete `es.uclm.esi.iso2.riego`, se identifican las siguientes unidades de prueba:

* **Unidad `DatosInvernadero` (Clase de modelo / DTO validado):** El método bajo prueba es su constructor `DatosInvernadero(double, double, boolean, LocalTime)`, junto con sus métodos consultores (`getHumedadSuelo`, `getTemperaturaAmbiente`, `isPrevisionLluvia`, `getHora`). Esta unidad encapsula la programación defensiva y garantiza el cumplimiento de las restricciones de dominio antes de instanciar el objeto.
* **Unidad `GestorRiegoImpl` (Clase de servicio / lógica de negocio):** El método bajo prueba es `evaluarCicloRiego(DatosInvernadero)`. Concentra el motor de reglas y las estructuras condicionales que determinan la recomendación de riego.
* **Elementos excluidos de pruebas unitarias de lógica:** La interfaz `IGestorRiego` (sin código ejecutable), el enumerado `RecomendacionRiego` (constantes estáticas y *getter* trivial) y la clase `Main` (capa de entrada/salida por consola acoplada a `System.in` y `System.out`).

---

## 3. Variables a tener en cuenta para probar los métodos

Para verificar exhaustivamente tanto la construcción del objeto de estado como la evaluación de las reglas de riego, se identifican cinco variables de entrada:

| Variable | Tipo Java | Dominio Válido | Unidad donde se evalúa |
| :--- | :--- | :--- | :--- |
| **`datos`** | `DatosInvernadero` | Objeto válido / `null` | `GestorRiegoImpl.evaluarCicloRiego` |
| **`humedadSuelo` (H)** | `double` | `[0.0, 100.0]` (%) | `DatosInvernadero` (constructor) y `evaluarCicloRiego` |
| **`temperaturaAmbiente` (T)** | `double` | `[-50.0, 70.0]` (ºC) | `DatosInvernadero` (constructor) y `evaluarCicloRiego` |
| **`previsionLluvia` (L)** | `boolean` | `{true, false}` | `GestorRiegoImpl.evaluarCicloRiego` |
| **`hora` (F)** | `LocalTime` | `[00:00, 23:59]` (`HH:mm`) | `DatosInvernadero` (constructor) y `evaluarCicloRiego` |

---

## 4. Valores de prueba por técnica (CE, VL y Conjetura de Errores)

A continuación se detallan las particiones de equivalencia y los valores concretos obtenidos aplicando **Clases de Equivalencia (CE)**, **Análisis de Valores Límite (VL)** y **Conjetura de Errores (Err)**.

### 4.1 Variable datos (DatosInvernadero)

* **CE1 (Válida):** Referencia a una instancia correctamente construida → Valor: `new DatosInvernadero(...)` **[Técnica: CE]**.
* **CE2 (Inválida) / Conjetura de errores:** Referencia nula → Valor: `null` **[Técnicas: CE, Err]**.

### 4.2 Variable humedadSuelo (H)

Particiones derivadas de las restricciones del constructor `[0.0, 100.0]` y los umbrales de negocio (`10.0`, `20.0`, `40.0` y `60.0`):

| Clase / Técnica | Condición | Valores Identificados (Técnica) | Selección Combinatoria (14) |
| :--- | :--- | :--- | :--- |
| **CE1 (Inválida - inferior)** | `H < 0.0` | `-10.0` (CE), `-0.01` (VL) | `-0.01` |
| **CE2 (Válida - crítica)** | `0.0 <= H < 10.0` | `0.0` (VL), `5.0` (CE), `9.99` (VL) | `0.0`, `5.0`, `9.99` |
| **CE3 (Válida - muy seca)** | `10.0 <= H < 20.0` | `10.0` (VL), `15.0` (CE), `19.99` (VL) | `10.0`, `15.0`, `19.99` |
| **CE4 (Válida - seca moderada)** | `20.0 <= H < 40.0` | `20.0` (VL), `30.0` (CE), `39.99` (VL) | `20.0`, `30.0` |
| **CE5 (Válida - frontera superior)** | `H = 40.0` | `40.0` (VL) | `40.0` |
| **CE6 (Válida - normal)** | `40.0 < H <= 60.0` | `40.01` (VL), `50.0` (CE), `60.0` (VL) | `50.0`, `60.0` |
| **CE7 (Válida - alta / helada)** | `60.0 < H <= 100.0` | `60.01` (VL), `80.0` (CE), `100.0` (VL) | `60.01` |
| **CE8 (Inválida - superior)** | `H > 100.0` | `100.01` (VL), `120.0` (CE) | `100.01` |
| **Conjetura de Errores** | IEEE 754 especiales | `Double.NaN`, `Double.POSITIVE_INFINITY` (Err) | *(Prueba específica)* |

### 4.3 Variable temperaturaAmbiente (T)

Particiones derivadas de las restricciones del constructor `[-50.0, 70.0]` y los umbrales de negocio (`5.0 ºC` y `25.0 ºC`):

| Clase / Técnica | Condición | Valores Identificados (Técnica) | Selección Combinatoria (8) |
| :--- | :--- | :--- | :--- |
| **CE1 (Inválida - inferior)** | `T < -50.0` | `-60.0` (CE), `-50.01` (VL) | `-50.01` |
| **CE2 (Válida - riesgo helada)** | `-50.0 <= T < 5.0` | `-50.0` (VL), `0.0` (CE), `4.99` (VL) | `-50.0`, `4.99` |
| **CE3 (Válida - templada)** | `5.0 <= T <= 25.0` | `5.0` (VL), `18.0` (CE), `25.0` (VL) | `5.0`, `18.0`, `25.0` |
| **CE4 (Válida - calor)** | `25.0 < T <= 70.0` | `25.01` (VL), `35.0` (CE), `70.0` (VL) | `25.01` |
| **CE5 (Inválida - superior)** | `T > 70.0` | `70.01` (VL), `85.0` (CE) | `70.01` |
| **Conjetura de Errores** | IEEE 754 especiales | `Double.NaN` (Err) | *(Prueba específica)* |

### 4.4 Variable previsionLluvia (L)

* **CE1 (Con previsión de lluvia):** `true` **[Técnica: CE]**.
* **CE2 (Sin previsión de lluvia):** `false` **[Técnica: CE]**. *(Total: 2 valores)*.

### 4.5 Variable hora (F)

Particiones derivadas de la nulidad y la franja horaria de máxima insolación `[12:00, 16:00]`:

| Clase / Técnica | Condición | Valores Identificados (Técnica) | Selección Combinatoria (6) |
| :--- | :--- | :--- | :--- |
| **CE1 (Inválida - nula)** | `F = null` | `null` (CE, Err) | `null` |
| **CE2 (Válida - previa insolación)** | `00:00 <= F < 12:00` | `08:00` (CE), `11:59` (VL) | `11:59` |
| **CE3 (Válida - insolación)** | `12:00 <= F <= 16:00` | `12:00` (VL), `14:00` (CE), `16:00` (VL) | `12:00`, `14:00`, `16:00` |
| **CE4 (Válida - post insolación)** | `16:00 < F <= 23:59` | `16:01` (VL), `20:00` (CE) | `16:01` |

---

## 5. Número máximo posible de casos de prueba (Combinatoria)

Considerando los valores clave seleccionados en el apartado anterior para los cuatro atributos de `DatosInvernadero`, más el caso independiente en que el objeto `datos` es `null`:

* **`humedadSuelo`:** 14 valores (`-0.01`, `0.0`, `5.0`, `9.99`, `10.0`, `15.0`, `19.99`, `20.0`, `30.0`, `40.0`, `50.0`, `60.0`, `60.01`, `100.01`).
* **`temperaturaAmbiente`:** 8 valores (`-50.01`, `-50.0`, `4.99`, `5.0`, `18.0`, `25.0`, `25.01`, `70.01`).
* **`previsionLluvia`:** 2 valores (`true`, `false`).
* **`hora`:** 6 valores (`null`, `11:59`, `12:00`, `14:00`, `16:00`, `16:01`).
* **`datos` nulo:** 1 caso adicional (`datos = null`).

**Total Combinatoria Exhaustiva = `(14 × 8 × 2 × 6) + 1 = 1.344 + 1 = 1.345 casos de prueba`.**

> **Nota arquitectónica:** Dado que el constructor de `DatosInvernadero` rechaza parámetros inválidos antes de invocar a `evaluarCicloRiego`, si se combinan únicamente los valores válidos para el servicio (`12 × 6 × 2 × 5 = 720` casos válidos) y se suman los `5` casos límite inválidos del constructor y el caso `datos = null`, el espacio efectivo sin enmascaramiento es de **726 casos**.

---

## 6. Conjunto de casos de prueba para cobertura Each Use

El criterio *Each Use* (cada valor una vez) exige que cada valor de prueba seleccionado aparezca al menos una vez en la suite. El número mínimo de casos queda determinado por la variable de mayor cardinalidad (14 valores de humedad) más 1 caso para `datos = null`, obteniendo **15 casos de prueba**:

| ID | `datos` | `humedad` (%) | `temp` (ºC) | `lluvia` | `hora` | Resultado Esperado |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **EU-01** | `null` | — | — | — | — | `IllegalArgumentException` (`datos` nulo) |
| **EU-02** | Válido | `-0.01` | `-50.0` | `true` | `11:59` | `IllegalArgumentException` (humedad < 0) |
| **EU-03** | Válido | `0.0` | `-50.01` | `false` | `12:00` | `IllegalArgumentException` (temp < -50) |
| **EU-04** | Válido | `5.0` | `4.99` | `true` | `null` | `IllegalArgumentException` (hora nula) |
| **EU-05** | Válido | `9.99` | `5.0` | `false` | `14:00` | `RIEGO_CRITICO` |
| **EU-06** | Válido | `10.0` | `18.0` | `true` | `16:00` | `POSPONER_RIEGO` |
| **EU-07** | Válido | `15.0` | `25.0` | `false` | `16:01` | `SIN_ACCION` |
| **EU-08** | Válido | `19.99` | `25.01` | `true` | `11:59` | `NO_REGAR` |
| **EU-09** | Válido | `20.0` | `70.01` | `false` | `12:00` | `IllegalArgumentException` (temp > 70) |
| **EU-10** | Válido | `30.0` | `25.01` | `false` | `16:01` | `RIEGO_LIGERO` |
| **EU-11** | Válido | `40.0` | `18.0` | `true` | `11:59` | `SIN_ACCION` |
| **EU-12** | Válido | `50.0` | `25.0` | `false` | `14:00` | `POSPONER_RIEGO` |
| **EU-13** | Válido | `60.0` | `4.99` | `true` | `16:01` | `SIN_ACCION` |
| **EU-14** | Válido | `60.01` | `4.99` | `false` | `12:00` | `DRENAJE_EMERGENCIA` |
| **EU-15** | Válido | `100.01` | `18.0` | `true` | `16:00` | `IllegalArgumentException` (humedad > 100) |

---

## 7. Cobertura Pairwise (combinación por pares / PICT)

Para evitar el enmascaramiento de excepciones en el constructor de `DatosInvernadero` (donde un primer argumento inválido aborta la ejecución antes de validar los siguientes), el diseño *Pairwise* se estructura en dos bloques:

* **Bloque A (Pruebas aisladas de excepción — 6 casos):** Los 5 valores límite inválidos del constructor (`humedad = -0.01`, `humedad = 100.01`, `temp = -50.01`, `temp = 70.01`, `hora = null`) más el caso `datos = null` en `evaluarCicloRiego`.
* **Bloque B (Modelo *Pairwise* en PICT sobre dominio válido — 72 casos):** Combinación por pares de todos los valores válidos de los 4 parámetros de entrada.

```text
# Modelo de entrada para PICT (archivo: riego_model.txt)
Humedad: 0.0, 5.0, 9.99, 10.0, 15.0, 19.99, 20.0, 30.0, 40.0, 50.0, 60.0, 60.01
Temperatura: -50.0, 4.99, 5.0, 18.0, 25.0, 25.01
Lluvia: true, false
Hora: 11:59, 12:00, 14:00, 16:00, 16:01
```

El límite inferior teórico viene determinado por el producto de los dos parámetros de mayor cardinalidad: `12 × 6 = 72` casos de prueba válidos. Al ejecutar PICT se cubren los **208 pares distintos** posibles entre cualquier pareja de variables con exactamente **72 casos** (reduciendo los 720 casos válidos en un 90%). Sumando los 6 casos de excepción del Bloque A, la suite completa consta de **78 casos de prueba**.

---

## 8. Cobertura de decisiones (Ramas)

Para garantizar el **100% de cobertura de decisiones (ramas)**, cada sentencia condicional debe evaluarse a `true` y a `false` al menos una vez:

* **Decisiones en `DatosInvernadero`:** `D1` (`humedad < 0 || humedad > 100`), `D2` (`temp < -50 || temp > 70`), `D3` (`hora == null`).
* **Decisiones en `GestorRiegoImpl`:** `D4` (`datos == null`), `D5` (`humedad > 60 && temp < 5`), `D6` (`esMaximaInsolacion`), `D7` (`humedad < 10` dentro de D6), `D8` (`humedad < 40 && lluvia`), `D9` (`humedad < 20 && temp > 25 && !lluvia`), `D10` (`humedad >= 20 && humedad <= 40 && temp > 25 && !lluvia`).

| ID | Entrada `(humedad, temp, lluvia, hora)` | Ramas Evaluadas | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **CD-01** | `(-1.0, 20.0, false, 10:00)` | `D1=T` | `IllegalArgumentException` |
| **CD-02** | `(50.0, -55.0, false, 10:00)` | `D1=F, D2=T` | `IllegalArgumentException` |
| **CD-03** | `(50.0, 20.0, false, null)` | `D1=F, D2=F, D3=T` | `IllegalArgumentException` |
| **CD-04** | `datos = null` | `D4=T` | `IllegalArgumentException` |
| **CD-05** | `(70.0, 2.0, false, 10:00)` | `D1..D4=F, D5=T` | `DRENAJE_EMERGENCIA` |
| **CD-06** | `(5.0, 30.0, false, 14:00)` | `D1..D5=F, D6=T, D7=T` | `RIEGO_CRITICO` |
| **CD-07** | `(25.0, 30.0, false, 14:00)` | `D1..D5=F, D6=T, D7=F` | `POSPONER_RIEGO` |
| **CD-08** | `(25.0, 30.0, true, 10:00)` | `D1..D6=F, D8=T` | `NO_REGAR` |
| **CD-09** | `(15.0, 30.0, false, 10:00)` | `D1..D8=F, D9=T` | `RIEGO_INTENSO` |
| **CD-10** | `(30.0, 30.0, false, 10:00)` | `D1..D9=F, D10=T` | `RIEGO_LIGERO` |
| **CD-11** | `(50.0, 20.0, false, 10:00)` | `D1..D10=F` | `SIN_ACCION` |

---

## 9. Cobertura MC/DC (Modified Condition/Decision Coverage)

La cobertura **MC/DC** exige demostrar que cada condición atómica dentro de cada decisión compuesta toma los valores `true` y `false` y afecta de manera independiente al resultado global de la decisión:

* **D1 (`C1 || C2`):** `C1`: `humedad < 0.0` | `C2`: `humedad > 100.0`
* **D2 (`C3 || C4`):** `C3`: `temp < -50.0` | `C4`: `temp > 70.0`
* **D3 (`C5`) y D4 (`C6`):** `C5`: `hora == null` | `C6`: `datos == null`
* **D5 (`C7 && C8`):** `C7`: `humedad > 60.0` | `C8`: `temp < 5.0`
* **D6 (`C9 && C10`) y D7 (`C11`):** `C9`: `!hora.isBefore(12:00)` | `C10`: `!hora.isAfter(16:00)` | `C11`: `humedad < 10.0`
* **D8 (`C12 && C13`):** `C12`: `humedad < 40.0` | `C13`: `lluvia`
* **D9 (`C14 && C15 && C16`):** `C14`: `humedad < 20.0` | `C15`: `temp > 25.0` | `C16`: `!lluvia`
* **D10 (`C17 && C18 && C19 && C20`):** `C17`: `humedad >= 20.0` | `C18`: `humedad <= 40.0` | `C19`: `temp > 25.0` | `C20`: `!lluvia`

> **Nota sobre dependencia estructural en D9 y D10:** Debido a que `D8` captura previamente todos los casos con `humedad < 40.0 && lluvia == true`, cuando el flujo alcanza `D9` con `humedad < 20.0` la subcondición `!lluvia` siempre es `true`. Sin embargo, en el punto frontera `humedad == 40.0 && lluvia == true`, `D8` evalúa a `false` (por `C12`) y permite demostrar la independencia de `C20` (`!lluvia = false`) en `D10`.

| ID | Entrada `(humedad, temp, lluvia, hora)` | Condiciones Atómicas Cubiertas | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| **MC-01** | `(-1.0, 20.0, false, 10:00)` | `D1: C1=T, C2=F => T` (indep. `C1`) | `IllegalArgumentException` |
| **MC-02** | `(101.0, 20.0, false, 10:00)` | `D1: C1=F, C2=T => T` (indep. `C2`) | `IllegalArgumentException` |
| **MC-03** | `(50.0, -51.0, false, 10:00)` | `D1=F; D2: C3=T, C4=F => T` (indep. `C3`) | `IllegalArgumentException` |
| **MC-04** | `(50.0, 71.0, false, 10:00)` | `D1=F; D2: C3=F, C4=T => T` (indep. `C4`) | `IllegalArgumentException` |
| **MC-05** | `(50.0, 20.0, false, null)` | `D1=F, D2=F; D3: C5=T => T` | `IllegalArgumentException` |
| **MC-06** | `datos = null` | `D4: C6=T => T` | `IllegalArgumentException` |
| **MC-07** | `(70.0, 2.0, false, 10:00)` | `D5: C7=T, C8=T => T` (base `D5`) | `DRENAJE_EMERGENCIA` |
| **MC-08** | `(50.0, 2.0, false, 10:00)` | `D5: C7=F, C8=T => F` (indep. `C7`) | `SIN_ACCION` |
| **MC-09** | `(70.0, 10.0, false, 10:00)` | `D5: C7=T, C8=F => F` (indep. `C8`) | `SIN_ACCION` |
| **MC-10** | `(5.0, 20.0, false, 14:00)` | `D6: C9=T, C10=T => T; D7: C11=T` | `RIEGO_CRITICO` |
| **MC-11** | `(25.0, 20.0, false, 14:00)` | `D6: C9=T, C10=T => T; D7: C11=F` | `POSPONER_RIEGO` |
| **MC-12** | `(25.0, 20.0, false, 11:00)` | `D6: C9=F, C10=T => F` (indep. `C9`) | `SIN_ACCION` |
| **MC-13** | `(25.0, 20.0, false, 17:00)` | `D6: C9=T, C10=F => F` (indep. `C10`) | `SIN_ACCION` |
| **MC-14** | `(25.0, 20.0, true, 10:00)` | `D8: C12=T, C13=T => T` (base `D8`) | `NO_REGAR` |
| **MC-15** | `(50.0, 20.0, true, 10:00)` | `D8: C12=F, C13=T => F` (indep. `C12`) | `SIN_ACCION` |
| **MC-16** | `(15.0, 30.0, false, 10:00)` | `D9: C14=T, C15=T, C16=T => T` | `RIEGO_INTENSO` |
| **MC-17** | `(15.0, 20.0, false, 10:00)` | `D9: C14=T, C15=F, C16=T => F` (indep. `C15`) | `SIN_ACCION` |
| **MC-18** | `(30.0, 30.0, false, 10:00)` | `D9: C14=F` (indep. `C14`); `D10: T&&T&&T&&T` | `RIEGO_LIGERO` |
| **MC-19** | `(45.0, 30.0, false, 10:00)` | `D10: T&&F&&T&&T => F` (indep. `C18`) | `SIN_ACCION` |
| **MC-20** | `(30.0, 20.0, false, 10:00)` | `D10: T&&T&&F&&T => F` (indep. `C19`) | `SIN_ACCION` |
| **MC-21** | `(40.0, 30.0, true, 10:00)` | `D8: C12=F; D10: T&&T&&T&&F => F` (indep. `C20`) | `SIN_ACCION` |

---

## 10. Análisis de resultados, cobertura e influencia de la implementación

### 10.1 Comparativa del número de casos (Apartados 4, 5 y 6) y cobertura alcanzada

* **Combinatoria completa (Apartado 5 — 1.345 casos):** Resulta inviable y altamente redundante en costes de ejecución y mantenimiento, ya que cientos de combinaciones ejercitan exactamente las mismas ramas del código sin descubrir defectos nuevos.
* **Each Use (Apartado 6 — 15 casos):** Reduce el número de pruebas en un 98,9% respecto a la combinatoria total y garantiza el 100% de cobertura de valores de entrada definidos en el Apartado 4. No obstante, su cobertura estructural es insuficiente: al no contemplar combinaciones específicas entre variables, no garantiza la cobertura de decisiones compuestas ni la independencia MC/DC.
* **Pairwise (Apartado 7 — 78 casos):** Ofrece el mejor compromiso en pruebas de caja negra, reduciendo en un ~94% el esfuerzo combinatorio mientras detecta cualquier defecto causado por la interacción entre dos parámetros cualesquiera.
* **Caja Blanca — Decisiones (11 casos) y MC/DC (21 casos):** Aseguran el 100% de cobertura de sentencias, ramas y condiciones atómicas independientes en JaCoCo, verificando que no existen operadores lógicos erróneos ni ramas inalcanzables.

### 10.2 Influencia de la implementación en el diseño e implementación de los casos de prueba

1. **Encapsulamiento y validación en el constructor (`DatosInvernadero`):** Validar los rangos físicos en el constructor lanzando `IllegalArgumentException` limpia el método `evaluarCicloRiego` de comprobaciones defensivas repetitivas. En JUnit, esto obliga a dividir las pruebas en dos clases de test (`DatosInvernaderoTest` y `GestorRiegoImplTest`) y a emplear `assertThrows`, impidiendo además agrupar múltiples valores inválidos en un mismo caso debido al cortocircuito de la primera excepción.
2. **Jerarquía de prioridad entre reglas de negocio:** Ante posibles solapamientos del enunciado (por ejemplo, franja de máxima insolación frente a riesgo de congelación), la implementación prioriza `DRENAJE_EMERGENCIA` (Decisión 1) sobre la franja `12:00-16:00` (Decisión 2). Esto condiciona directamente los oráculos de prueba: un escenario con `humedad = 70%`, `temp = 2 ºC` y `hora = 14:00` debe devolver `DRENAJE_EMERGENCIA` y no `POSPONER_RIEGO`.
3. **Desacoplamiento mediante interfaz y ausencia de E/S en el dominio:** Separar la lectura por consola en `Main` de la lógica en `GestorRiegoImpl` (implementando `IGestorRiego`) permite que las pruebas unitarias en JUnit alcancen una cobertura superior al 95–100% en las clases de dominio sin necesidad de simular flujos de entrada estándar (`System.in`), superando holgadamente el umbral mínimo del 80% exigido en JaCoCo.
