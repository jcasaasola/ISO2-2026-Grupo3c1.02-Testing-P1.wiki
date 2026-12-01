# Ingeniería del Software II – Segundo ejercicio de teoría
 
*Problema 1: cálculo del coste de estancia en un aparcamiento*
 
Grupo 3C1.02 · Componentes: Rubén Alamino, Javier Casasola, Raúl Martínez, Silviu-Daniel Zamfir, Álvaro Martínez y Álvaro Meléndez.
 
| **Paso**                                                | **Pareja responsable**               |
|---------------------------------------------------------|--------------------------------------|
| **Paso 1 – Implementación (Pareja 1)**                  | Rubén Alamino y Javier Casasola      |
| **Paso 2 – Casos de prueba (este documento, Pareja 2)** | Raúl Martínez y Silviu-Daniel Zamfir |
| **Paso 3 – Implementación en JUnit (Pareja 3)**         | Álvaro Martínez y Álvaro Meléndez    |
 
# 1. Pseudocódigo de los métodos identificados.
 
## 1.1 Constructor TicketEstancia(fechaEntrada, fechaSalida)
 
```text
ALGORITMO ConstruirTicketEstancia(fechaEntrada: LocalDateTime, fechaSalida: LocalDateTime)
INICIO
    SI (fechaEntrada == NULO) O (fechaSalida == NULO) ENTONCES
        LANZAR TicketInvalidoException("Las fechas de entrada y salida no pueden ser nulas.")
    FIN SI
 
    SI (fechaSalida < fechaEntrada) ENTONCES
        LANZAR TicketInvalidoException("La fecha de salida no puede ser anterior a la fecha de entrada.")
    FIN SI
    ESTE.fechaEntrada <- fechaEntrada
    ESTE.fechaSalida  <- fechaSalida
FIN
```
 
## 1.2 Método TicketEstancia.getDuracionEnMinutos()
 
```text
ALGORITMO getDuracionEnMinutos() : EnteroLargo
INICIO
    DEVOLVER diferenciaEnMinutos(ESTE.fechaEntrada, ESTE.fechaSalida)
FIN
```
 
## 1.3 Método CalculadoraTarifaEstancia.calcularCoste(entrada, salida)
 
```text
ALGORITMO calcularCoste(entrada: LocalDateTime, salida: LocalDateTime) : Real
INICIO
    ticket <- NUEVO TicketEstancia(entrada, salida)
    DEVOLVER calcularCoste(ticket)
FIN
```
 
## 1.4 Método CalculadoraTarifaEstancia.calcularCoste(ticket)
 
```text
ALGORITMO calcularCoste(ticket: TicketEstancia) : Real
CONSTANTES
    MINUTOS_GRATIS     <- 30
    PRECIO_POR_MINUTO  <- 0.05
    TOPE_MAXIMO_DIARIO <- 20.00
    MINUTOS_POR_DIA    <- 1440
INICIO
 
    SI (ticket == NULO) ENTONCES
        LANZAR TicketInvalidoException("El ticket de estancia no puede ser nulo.")
    FIN SI
 
    minutosTotales <- ticket.getDuracionEnMinutos()
 
    SI (minutosTotales <= MINUTOS_GRATIS) ENTONCES
        DEVOLVER 0.0
    FIN SI
 
    diasCompletos       <- minutosTotales DIV MINUTOS_POR_DIA
    minutosRestantes    <- minutosTotales MOD MINUTOS_POR_DIA
    costeDiasCompletos  <- diasCompletos * TOPE_MAXIMO_DIARIO
 
    SI (diasCompletos == 0) ENTONCES
        minutosFacturables <- minutosRestantes - MINUTOS_GRATIS
        costeTramoRestante <- MINIMO(minutosFacturables * PRECIO_POR_MINUTO, TOPE_MAXIMO_DIARIO)
 
    SINO
 
        costeTramoRestante <- MINIMO(minutosRestantes * PRECIO_POR_MINUTO, TOPE_MAXIMO_DIARIO)
 
    FIN SI
 
    costeTotal <- costeDiasCompletos + costeTramoRestante
    DEVOLVER redondearDosDecimalesHalfUp(costeTotal)
FIN
```
 
## 1.5 Método ConsolaParking.iniciar()
 
```text
ALGORITMO iniciar()
INICIO
    mostrarMensaje("=== SISTEMA DE GESTIÓN DE APARCAMIENTO ===")
    INTENTAR
        entrada <- leerFechaHora("Introduzca fecha y hora de entrada (dd/MM/yyyy HH:mm): ")
        salida  <- leerFechaHora("Introduzca fecha y hora de salida (dd/MM/yyyy HH:mm): ")
        importe <- calculadora.calcularCoste(entrada, salida)
        mostrarMensaje("El importe total de la estancia es: " + formato2Decimales(importe) + " €")   // flujo normal
    CAPTURAR TicketInvalidoException e      // D8
        mostrarError("Error en los datos del ticket: " + e.mensaje)
    CAPTURAR DateTimeParseException         // D9
        mostrarError("Formato de fecha/hora inválido. Use exactamente dd/MM/yyyy HH:mm.")
    FIN INTENTAR
FIN
```
 
## 1.6 Método ConsolaParking.leerFechaHora(mensaje)
 
```text
ALGORITMO leerFechaHora(mensaje: Cadena) : LocalDateTime
INICIO
    escribirPantalla(mensaje)
    texto <- scanner.leerLinea().recortarEspacios()
    DEVOLVER parsear(texto, "dd/MM/yyyy HH:mm")   // puede lanzar DateTimeParseException
FIN
```
 
# 2. Unidades de prueba
 
Para probar el sistema de aparcamiento se dividen los componentes del proyecto en unidades que sí requieren pruebas (porque contienen validaciones, cálculos o control de flujo) y componentes excluidos por ser triviales.
 
**A. Unidades de prueba principales (Lógica de negocio)**
 
- **Clase TicketEstancia**:
  - **Constructor** TicketEstancia(fechaEntrada, fechaSalida): Es unidad de prueba porque aquí es donde se valida si alguna fecha es null o si la salida es anterior a la entrada, lanzando TicketInvalidoException.
  - **Método** getDuracionEnMinutos**()**: Es una unidad de prueba porque calcula el tiempo total de estancia en minutos, dato base para cobrar luego.
- **Clase CalculadoraTarifaEstancia**:
  - **Método** calcularCoste(LocalDateTime, LocalDateTime): Es el punto de entrada principal que pide el enunciado para obtener el precio desde dos fechas.
  - **Método** calcularCoste(TicketEstancia): Es la unidad más crítica porque contiene toda la lógica de negocio (comprobación de ticket nulo, los 30 minutos gratis, la tarifa de 0,05 €/minuto, el tope diario de 20 € y el redondeo).
**B. Unidades de prueba de la interfaz de usuario**
 
- **Clase ConsolaParking**:
  - **Métodos leerFechaHora(String) e iniciar():** se incluyen por dos motivos. Primero, convierten el texto tecleado (formato dd/MM/yyyy HH:mm) en fechas y capturan TicketInvalidoException y DateTimeParseException, es decir, contienen control de flujo y manejo de errores propio. Segundo, ConsolaParking y Main suponen casi la mitad de las líneas ejecutables del proyecto, de modo que sin probarlas no se alcanzaría el 80 % de cobertura en JaCoCo.
**C. Elementos excluidos de las pruebas (y justificación)**
 
- **Main**: Solo instancia el Scanner y arranca la consola, sin lógica de negocio.
- **ICalculadoraTarifa**: Es una interfaz sin implementación; su comportamiento se prueba directamente en CalculadoraTarifaEstancia.
- **TicketInvalidoException**: Solo hereda de Exception y pasa el mensaje al constructor padre, sin lógica propia.
- **Getters y métodos de impresión (getFechaEntrada, getFechaSalida, mostrarMensaje, mostrarError):** solo devuelven atributos o imprimen texto por pantalla sin tomar decisiones; no tienen casos propios, aunque mostrarMensaje y mostrarError quedan ejercitados al comprobar System.out y System.err en los casos de iniciar().
# 3. Variables a tener en cuenta para las pruebas
 
## 3.1 Variables de entrada (parámetros)
 
- **fechaEntrada (LocalDateTime):** instante de entrada. Puede ser una fecha/hora válida o null.
- **fechaSalida (LocalDateTime):** instante de salida. Puede ser null, anterior, igual o posterior a fechaEntrada; lo relevante es la duración Δt = fechaSalida − fechaEntrada.
- **ticket (TicketEstancia):** parámetro de calcularCoste(TicketEstancia). Puede ser null o una instancia válida (el constructor garantiza que sus fechas son coherentes).
- **entradaTxt / salidaTxt (String):** texto que el usuario teclea en ConsolaParking.iniciar(). Debe ajustarse a dd/MM/yyyy HH:mm; puede ser válido, tener formato incorrecto, estar vacío, llevar espacios sobrantes o representar una fecha/hora inexistente.
## 3.2 Variables internas derivadas
 
- **minutosTotales (long):** duración en minutos (trunca los segundos). Decide si se aplica el tramo gratuito (≤ 30) o el cálculo tarifario (\> 30).
- **diasCompletos (long):** minutosTotales DIV 1440. Distingue estancia intradía (0) de multidía (≥ 1).
- **minutosRestantes (long):** minutosTotales MOD 1440. Tramo parcial sobre el que se evalúa el tope de 20,00 €.
- **minutosFacturables (long):** minutosRestantes − 30; solo se calcula si diasCompletos = 0 y minutosTotales \> 30.
## 3.3 Constantes del dominio
 
- MINUTOS_GRATIS = 30 min · PRECIO_POR_MINUTO = 0,05 €/min · TOPE_MAXIMO_DIARIO = 20,00 € · MINUTOS_POR_DIA = 1440 min.
## 3.4 Variables de salida (oráculo)
 
- **costeTotal (double):** importe ≥ 0,00 € redondeado a 2 decimales (HALF_UP).
- **TicketInvalidoException:** salida excepcional cuando fechaEntrada o fechaSalida son null, cuando fechaSalida es anterior a fechaEntrada o cuando ticket es null.
- **Salida por consola (System.out / System.err):** mensaje con el importe («El importe total de la estancia es: X,XX €», que depende del Locale por defecto) o mensaje de error de ticket o de formato de fecha.
# 4. Identificación de valores de prueba
 
| **Parámetro** | **Clases de equivalencia** | **Valores seleccionados** | **Nº** |
|---|---|---|---|
| **fechaEntrada** | CE_E1: fecha/hora válida<br>CE_E2: null | E1: 2026-05-10 10:00<br>E2: null<br>E3: 2024-02-28 23:30 (conjetura: año bisiesto)<br>E4: 2026-12-31 23:45 (conjetura: cambio de año) | 4 |
| **fechaSalida (expresada como Δt sobre la entrada)** | CS1: null<br>CS2: (−∞, 0)<br>CS3: [0, 30]<br>CS4: [31, 430]<br>CS5: [431, 1439]<br>CS6: [1440, +∞) | S1: null<br>S2: −60<br>S3: −1<br>S4: 0<br>S5: 1<br>S6: 15<br>S7: 29<br>S8: 30<br>S9: 31<br>S10: 120<br>S11: 429<br>S12: 430<br>S13: 431<br>S14: 1439<br>S15: 1440<br>S16: 1500<br>S17: 30 min 59 s (conjetura: truncamiento de segundos)<br>S18: 900<br>S19: 1441<br>S20: 1839<br>S21: 1841<br>S22: 3000 | 22 |
| **ticket** | CE_T1: null<br>CE_T2: instancia válida | T1: null<br>T2: new TicketEstancia(entrada, salida) válido | 2 |
| **entradaTxt (UI: texto tecleado como entrada)** | CT1: texto con formato válido<br>CT2: texto con formato inválido (incluye vacío)<br>CT3: formato válido pero fecha/hora inexistente (31/02, 24:00) | UE1: "10/05/2026 10:00"<br>UE2: "2026-05-10 10:00"<br>UE3: "" (conjetura: cadena vacía)<br>UE4: " 10/05/2026 10:00 " (conjetura: espacios, trim)<br>UE5: "31/02/2026 10:00" (conjetura: día inexistente) | 5 |
| **salidaTxt (UI: texto tecleado como salida)** | CT1: válido con Δt ≥ 0<br>CT2: válido con Δt < 0<br>CT3: formato inválido | US1: "10/05/2026 12:00"<br>US2: "10/05/2026 09:00"<br>US3: "10/05/2026 10:30"<br>US4: "abc"<br>US5: "10/05/2026 24:00" (conjetura: hora 24) | 5 |
 
**Aplicación a las salidas:** los casos cubren todas las clases de salida: 0,00 € (gratuito), importe intermedio (0,00; 20,00) €, importe acotado exactamente a 20,00 € (tope) e importe multidía \> 20,00 €, además de la excepción TicketInvalidoException (evento excepcional, que también forma parte del conjunto de salidas).
 
**Hallazgos de la conjetura de errores en la UI (comprobados ejecutando el parser):** DateTimeFormatter.ofPattern usa ResolverStyle.SMART, así que "10/05/2026 24:00" se acepta como 11/05/2026 00:00 y "31/02/2026 10:00" se ajusta en silencio a 28/02/2026 10:00 (casos UE5 y US5). Además, String.format sin Locale escribe 4,50 o 4.50 según el Locale de la JVM. Los resultados esperados de los casos de UI se han escrito según el comportamiento actual del código.
 
# 5. Número máximo de casos de prueba (combinatoria)
 
El producto cartesiano de los valores de cada método es:
 
- **calcularCoste(entrada, salida):** 4 × 22 = 88 casos.
- **calcularCoste(ticket):** T1 aporta 1 caso. T2 es un ticket construido con fechas válidas: como el constructor impide crear tickets con E2, S1, S2 o S3, las combinaciones instanciables son 3 × 19 = 57.
- **ConsolaParking.iniciar():** entradaTxt × salidaTxt = 5 × 5 = 25 casos.
**Máximo total del dominio = 88 + 1 + 57 = 146 casos de prueba; con la capa de UI el máximo del proyecto es 146 + 25 = 171.**
 
Si se tratase T2 como un único valor, el máximo del dominio bajaría a 88 + 2 = 90. Sin la validación en el constructor habría 88 + 88 + 1 = 177 casos de dominio. Para ejecutar los 146 casos habría que invertir un esfuerzo enorme para un resultado muy redundante (p. ej. E2 = null combinado con los 22 valores de salida, cuando el primer if ya aborta; o, en la UI, una entrada con formato inválido que impide leer la salida).
 
# 6. Casos de prueba para cobertura Each Use
 
Each Use exige que cada valor aparezca al menos una vez. El mínimo teórico es 24 casos: 22 (los 22 valores de salida, cada uno emparejado con una entrada) más T1 y T2. Se propone 1 caso adicional (25): E2 = null enmascara cualquier valor de salida con el que se empareje (el constructor aborta antes de evaluar la duración), así que se empareja con S6 y S6 se prueba además con una entrada válida, para no perder ese valor.
 
| **Caso**     | **Método**            | **fechaEntrada**      | **fechaSalida**            | **Resultado esperado**  |
|--------------|-----------------------|-----------------------|----------------------------|-------------------------|
| **CP-EU-01** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S1 (null)                  | TicketInvalidoException |
| **CP-EU-02** | calcularCoste(e, s)   | E2 (null)             | S6 (2026-05-10 10:15)      | TicketInvalidoException |
| **CP-EU-03** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S2 (2026-05-10 09:00)      | TicketInvalidoException |
| **CP-EU-04** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S3 (2026-05-10 09:59)      | TicketInvalidoException |
| **CP-EU-05** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S4 (2026-05-10 10:00)      | 0.00 €                  |
| **CP-EU-06** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S5 (2026-05-10 10:01)      | 0.00 €                  |
| **CP-EU-07** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S6 (2026-05-10 10:15)      | 0.00 €                  |
| **CP-EU-08** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S7 (2026-05-10 10:29)      | 0.00 €                  |
| **CP-EU-09** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S8 (2026-05-10 10:30)      | 0.00 €                  |
| **CP-EU-10** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S9 (2026-05-10 10:31)      | 0.05 €                  |
| **CP-EU-11** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S10 (2026-05-10 12:00)     | 4.50 €                  |
| **CP-EU-12** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S11 (2026-05-10 17:09)     | 19.95 €                 |
| **CP-EU-13** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S12 (2026-05-10 17:10)     | 20.00 €                 |
| **CP-EU-14** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S13 (2026-05-10 17:11)     | 20.00 €                 |
| **CP-EU-15** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S14 (2026-05-11 09:59)     | 20.00 €                 |
| **CP-EU-16** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S15 (2024-02-29 23:30)     | 20.00 €                 |
| **CP-EU-17** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S16 (2027-01-02 00:45)     | 23.00 €                 |
| **CP-EU-18** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S17 (2026-05-10 10:30:59)  | 0.00 €                  |
| **CP-EU-19** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S18 (2026-05-11 01:00)     | 20.00 €                 |
| **CP-EU-20** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S19 (2026-05-11 10:01)     | 20.05 €                 |
| **CP-EU-21** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S20 (2026-05-11 16:39)     | 39.95 €                 |
| **CP-EU-22** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S21 (2026-05-11 16:41)     | 40.00 €                 |
| **CP-EU-23** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S22 (2024-03-02 01:30)     | 46.00 €                 |
| **CP-EU-24** | calcularCoste(ticket) | T2: ticket(E1, S10)   | (2026-05-10 10:00 → 12:00) | 4.50 €                  |
| **CP-EU-25** | calcularCoste(ticket) | T1: ticket = null     | ---                        | TicketInvalidoException |
 
**Casos para la capa de interfaz (ConsolaParking.iniciar()).** Aquí el máximo de 25 combinaciones se reduce a 9 casos, porque una entrada ilegible enmascara el valor de salida. Se prueban con un Scanner sobre un ByteArrayInputStream, la calculadora real y System.out / System.err redirigidos.
 
| **Caso**     | **Método** | **entradaTxt**           | **salidaTxt**           | **Resultado esperado**                                                                                   |
|--------------|------------|--------------------------|-------------------------|----------------------------------------------------------------------------------------------------------|
| **UI-EU-01** | iniciar()  | UE1 "10/05/2026 10:00"   | US1 "10/05/2026 12:00"  | stdout: importe 4,50 € (Locale es-ES)                                                                    |
| **UI-EU-02** | iniciar()  | UE1 "10/05/2026 10:00"   | US2 "10/05/2026 09:00"  | stderr: «Error en los datos del ticket: La fecha de salida no puede ser anterior a la fecha de entrada.» |
| **UI-EU-03** | iniciar()  | UE1 "10/05/2026 10:00"   | US3 "10/05/2026 10:30"  | stdout: importe 0,00 €                                                                                   |
| **UI-EU-04** | iniciar()  | UE1 "10/05/2026 10:00"   | US4 "abc"               | stderr: «Formato de fecha/hora inválido. Use exactamente dd/MM/yyyy HH:mm.»                              |
| **UI-EU-05** | iniciar()  | UE1 "10/05/2026 10:00"   | US5 "10/05/2026 24:00"  | stdout: importe 20,00 € (SMART la acepta como 11/05/2026 00:00; Δt = 840 min)                            |
| **UI-EU-06** | iniciar()  | UE2 "2026-05-10 10:00"   | US1 (no llega a leerse) | stderr: «Formato de fecha/hora inválido. Use exactamente dd/MM/yyyy HH:mm.»                              |
| **UI-EU-07** | iniciar()  | UE3 "" (vacía)           | US1 (no llega a leerse) | stderr: «Formato de fecha/hora inválido. Use exactamente dd/MM/yyyy HH:mm.»                              |
| **UI-EU-08** | iniciar()  | UE4 " 10/05/2026 10:00 " | US1 "10/05/2026 12:00"  | stdout: importe 4,50 € (el trim elimina los espacios)                                                    |
| **UI-EU-09** | iniciar()  | UE5 "31/02/2026 10:00"   | US1 "10/05/2026 12:00"  | stdout: importe 1.426,00 € (SMART ajusta la entrada a 28/02/2026 10:00; Δt = 102360 min)                 |
 
# 7. Cobertura Pairwise
 
Se consideran tres variables: ViaInvocacion {Directo = calcularCoste(entrada, salida); Ticket = calcularCoste(ticket)}, fechaEntrada (4 valores) y fechaSalida (22 valores), con una restricción: un ticket no puede construirse con E2, S1, S2 ni S3 (los rechaza el constructor). La capa de UI queda fuera del pairwise: al abortar la lectura de la entrada no hay interacción entre entradaTxt y salidaTxt, y basta con Each Use y decisiones.
 
Pares a cubrir con la restricción: Vía×Entrada = 4 (Directo) + 3 (Ticket) = 7; Vía×Salida = 22 + 19 = 41; Entrada×Salida = 4 × 22 = 88. Total: 136 pares (sin restricción serían 8 + 44 + 88 = 140).
 
Como Entrada×Salida ya exige 88 pares distintos y cada caso cubre exactamente uno, 88 es el mínimo posible. Siguiendo el algoritmo visto en clase (se parte del parámetro con más valores y cada nuevo caso debe visitar al menos un par aún no visitado), se asigna la vía Ticket a 19 combinaciones válidas que contienen a la vez las 3 entradas válidas y las 19 salidas válidas, y la vía Directo al resto. Se ha comprobado con un script que los 88 casos cubren los 136 pares. A ellos se suma el caso aislado T1, lo que da 89 casos.
 
**Modelo para PICT (parking.txt):**
 
```text
ViaInvocacion: Directo, Ticket
FechaEntrada:  E1, E2_null, E3_bisiesto, E4_finAnio
FechaSalida:   S1_null, S2_m60, S3_m1, S4_0, S5_1, S6_15, S7_29, S8_30, S9_31, S10_120, S11_429, S12_430, S13_431, S14_1439, S15_1440, S16_1500, S17_30m59s, S18_900, S19_1441, S20_1839, S21_1841, S22_3000
 
IF [ViaInvocacion] = "Ticket" THEN [FechaEntrada] <> "E2_null" AND [FechaSalida] NOT IN {"S1_null", "S2_m60", "S3_m1"};
```
 
Resultado de PICT : 88 casos, que es el mínimo teórico, y todos los 136 pares del modelo quedan cubiertos. Los ficheros parking.txt (modelo) y la salida completa de PICT se adjuntan en el ZIP de entrega. PICT puede repartir las vías Directo/Ticket de otra forma; la tabla siguiente recoge nuestra asignación manual, que también cubre los 136 pares con 88 casos más T1.
 
| **Caso**  | **Método**            | **fechaEntrada**      | **fechaSalida**           | **Resultado esperado**  |
|-----------|-----------------------|-----------------------|---------------------------|-------------------------|
| **PW-01** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S1 (null)                 | TicketInvalidoException |
| **PW-02** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S2 (2026-05-10 09:00)     | TicketInvalidoException |
| **PW-03** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S3 (2026-05-10 09:59)     | TicketInvalidoException |
| **PW-04** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S4 (2026-05-10 10:00)     | 0.00 €                  |
| **PW-05** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S5 (2026-05-10 10:01)     | 0.00 €                  |
| **PW-06** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S6 (2026-05-10 10:15)     | 0.00 €                  |
| **PW-07** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S7 (2026-05-10 10:29)     | 0.00 €                  |
| **PW-08** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S8 (2026-05-10 10:30)     | 0.00 €                  |
| **PW-09** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S9 (2026-05-10 10:31)     | 0.05 €                  |
| **PW-10** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S10 (2026-05-10 12:00)    | 4.50 €                  |
| **PW-11** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S11 (2026-05-10 17:09)    | 19.95 €                 |
| **PW-12** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S12 (2026-05-10 17:10)    | 20.00 €                 |
| **PW-13** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S13 (2026-05-10 17:11)    | 20.00 €                 |
| **PW-14** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S14 (2026-05-11 09:59)    | 20.00 €                 |
| **PW-15** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S15 (2026-05-11 10:00)    | 20.00 €                 |
| **PW-16** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S16 (2026-05-11 11:00)    | 23.00 €                 |
| **PW-17** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S17 (2026-05-10 10:30:59) | 0.00 €                  |
| **PW-18** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S18 (2026-05-11 01:00)    | 20.00 €                 |
| **PW-19** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S19 (2026-05-11 10:01)    | 20.05 €                 |
| **PW-20** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S20 (2026-05-11 16:39)    | 39.95 €                 |
| **PW-21** | calcularCoste(e, s)   | E1 (2026-05-10 10:00) | S21 (2026-05-11 16:41)    | 40.00 €                 |
| **PW-22** | calcularCoste(ticket) | E1 (2026-05-10 10:00) | S22 (2026-05-12 12:00)    | 46.00 €                 |
| **PW-23** | calcularCoste(e, s)   | E2 (null)             | S1 (null)                 | TicketInvalidoException |
| **PW-24** | calcularCoste(e, s)   | E2 (null)             | S2 (2026-05-10 09:00)     | TicketInvalidoException |
| **PW-25** | calcularCoste(e, s)   | E2 (null)             | S3 (2026-05-10 09:59)     | TicketInvalidoException |
| **PW-26** | calcularCoste(e, s)   | E2 (null)             | S4 (2026-05-10 10:00)     | TicketInvalidoException |
| **PW-27** | calcularCoste(e, s)   | E2 (null)             | S5 (2026-05-10 10:01)     | TicketInvalidoException |
| **PW-28** | calcularCoste(e, s)   | E2 (null)             | S6 (2026-05-10 10:15)     | TicketInvalidoException |
| **PW-29** | calcularCoste(e, s)   | E2 (null)             | S7 (2026-05-10 10:29)     | TicketInvalidoException |
| **PW-30** | calcularCoste(e, s)   | E2 (null)             | S8 (2026-05-10 10:30)     | TicketInvalidoException |
| **PW-31** | calcularCoste(e, s)   | E2 (null)             | S9 (2026-05-10 10:31)     | TicketInvalidoException |
| **PW-32** | calcularCoste(e, s)   | E2 (null)             | S10 (2026-05-10 12:00)    | TicketInvalidoException |
| **PW-33** | calcularCoste(e, s)   | E2 (null)             | S11 (2026-05-10 17:09)    | TicketInvalidoException |
| **PW-34** | calcularCoste(e, s)   | E2 (null)             | S12 (2026-05-10 17:10)    | TicketInvalidoException |
| **PW-35** | calcularCoste(e, s)   | E2 (null)             | S13 (2026-05-10 17:11)    | TicketInvalidoException |
| **PW-36** | calcularCoste(e, s)   | E2 (null)             | S14 (2026-05-11 09:59)    | TicketInvalidoException |
| **PW-37** | calcularCoste(e, s)   | E2 (null)             | S15 (2026-05-11 10:00)    | TicketInvalidoException |
| **PW-38** | calcularCoste(e, s)   | E2 (null)             | S16 (2026-05-11 11:00)    | TicketInvalidoException |
| **PW-39** | calcularCoste(e, s)   | E2 (null)             | S17 (2026-05-10 10:30:59) | TicketInvalidoException |
| **PW-40** | calcularCoste(e, s)   | E2 (null)             | S18 (2026-05-11 01:00)    | TicketInvalidoException |
| **PW-41** | calcularCoste(e, s)   | E2 (null)             | S19 (2026-05-11 10:01)    | TicketInvalidoException |
| **PW-42** | calcularCoste(e, s)   | E2 (null)             | S20 (2026-05-11 16:39)    | TicketInvalidoException |
| **PW-43** | calcularCoste(e, s)   | E2 (null)             | S21 (2026-05-11 16:41)    | TicketInvalidoException |
| **PW-44** | calcularCoste(e, s)   | E2 (null)             | S22 (2026-05-12 12:00)    | TicketInvalidoException |
| **PW-45** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S1 (null)                 | TicketInvalidoException |
| **PW-46** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S2 (2024-02-28 22:30)     | TicketInvalidoException |
| **PW-47** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S3 (2024-02-28 23:29)     | TicketInvalidoException |
| **PW-48** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S4 (2024-02-28 23:30)     | 0.00 €                  |
| **PW-49** | calcularCoste(ticket) | E3 (2024-02-28 23:30) | S5 (2024-02-28 23:31)     | 0.00 €                  |
| **PW-50** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S6 (2024-02-28 23:45)     | 0.00 €                  |
| **PW-51** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S7 (2024-02-28 23:59)     | 0.00 €                  |
| **PW-52** | calcularCoste(ticket) | E3 (2024-02-28 23:30) | S8 (2024-02-29 00:00)     | 0.00 €                  |
| **PW-53** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S9 (2024-02-29 00:01)     | 0.05 €                  |
| **PW-54** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S10 (2024-02-29 01:30)    | 4.50 €                  |
| **PW-55** | calcularCoste(ticket) | E3 (2024-02-28 23:30) | S11 (2024-02-29 06:39)    | 19.95 €                 |
| **PW-56** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S12 (2024-02-29 06:40)    | 20.00 €                 |
| **PW-57** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S13 (2024-02-29 06:41)    | 20.00 €                 |
| **PW-58** | calcularCoste(ticket) | E3 (2024-02-28 23:30) | S14 (2024-02-29 23:29)    | 20.00 €                 |
| **PW-59** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S15 (2024-02-29 23:30)    | 20.00 €                 |
| **PW-60** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S16 (2024-03-01 00:30)    | 23.00 €                 |
| **PW-61** | calcularCoste(ticket) | E3 (2024-02-28 23:30) | S17 (2024-02-29 00:00:59) | 0.00 €                  |
| **PW-62** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S18 (2024-02-29 14:30)    | 20.00 €                 |
| **PW-63** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S19 (2024-02-29 23:31)    | 20.05 €                 |
| **PW-64** | calcularCoste(ticket) | E3 (2024-02-28 23:30) | S20 (2024-03-01 06:09)    | 39.95 €                 |
| **PW-65** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S21 (2024-03-01 06:11)    | 40.00 €                 |
| **PW-66** | calcularCoste(e, s)   | E3 (2024-02-28 23:30) | S22 (2024-03-02 01:30)    | 46.00 €                 |
| **PW-67** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S1 (null)                 | TicketInvalidoException |
| **PW-68** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S2 (2026-12-31 22:45)     | TicketInvalidoException |
| **PW-69** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S3 (2026-12-31 23:44)     | TicketInvalidoException |
| **PW-70** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S4 (2026-12-31 23:45)     | 0.00 €                  |
| **PW-71** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S5 (2026-12-31 23:46)     | 0.00 €                  |
| **PW-72** | calcularCoste(ticket) | E4 (2026-12-31 23:45) | S6 (2027-01-01 00:00)     | 0.00 €                  |
| **PW-73** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S7 (2027-01-01 00:14)     | 0.00 €                  |
| **PW-74** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S8 (2027-01-01 00:15)     | 0.00 €                  |
| **PW-75** | calcularCoste(ticket) | E4 (2026-12-31 23:45) | S9 (2027-01-01 00:16)     | 0.05 €                  |
| **PW-76** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S10 (2027-01-01 01:45)    | 4.50 €                  |
| **PW-77** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S11 (2027-01-01 06:54)    | 19.95 €                 |
| **PW-78** | calcularCoste(ticket) | E4 (2026-12-31 23:45) | S12 (2027-01-01 06:55)    | 20.00 €                 |
| **PW-79** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S13 (2027-01-01 06:56)    | 20.00 €                 |
| **PW-80** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S14 (2027-01-01 23:44)    | 20.00 €                 |
| **PW-81** | calcularCoste(ticket) | E4 (2026-12-31 23:45) | S15 (2027-01-01 23:45)    | 20.00 €                 |
| **PW-82** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S16 (2027-01-02 00:45)    | 23.00 €                 |
| **PW-83** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S17 (2027-01-01 00:15:59) | 0.00 €                  |
| **PW-84** | calcularCoste(ticket) | E4 (2026-12-31 23:45) | S18 (2027-01-01 14:45)    | 20.00 €                 |
| **PW-85** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S19 (2027-01-01 23:46)    | 20.05 €                 |
| **PW-86** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S20 (2027-01-02 06:24)    | 39.95 €                 |
| **PW-87** | calcularCoste(ticket) | E4 (2026-12-31 23:45) | S21 (2027-01-02 06:26)    | 40.00 €                 |
| **PW-88** | calcularCoste(e, s)   | E4 (2026-12-31 23:45) | S22 (2027-01-03 01:45)    | 46.00 €                 |
| **PW-89** | calcularCoste(ticket) | T1: ticket = null     | ---                       | TicketInvalidoException |
 
# 8. Cobertura de decisiones
 
Hay nueve decisiones en el código (D6 y D7 son implícitas: se implementan con Math.min):
 
- D1 (constructor): fechaEntrada == null \|\| fechaSalida == null
- D2 (constructor): fechaSalida.isBefore(fechaEntrada)
- D3 (calcularCoste(ticket)): ticket == null
- D4 (calcularCoste(ticket)): minutosTotales \<= MINUTOS_GRATIS
- D5 (calcularCoste(ticket)): diasCompletos == 0
- **D6 (calcularCoste(ticket), intradía):** minutosFacturables × PRECIO_POR_MINUTO \> TOPE_MAXIMO_DIARIO (se aplica el tope)
- **D7 (calcularCoste(ticket), multidía):** minutosRestantes × PRECIO_POR_MINUTO \> TOPE_MAXIMO_DIARIO (se aplica el tope)
- **D8 (ConsolaParking.iniciar()):** rama catch de TicketInvalidoException
- **D9 (ConsolaParking.iniciar()):** rama catch de DateTimeParseException
**Conjunto mínimo para 100 % de cobertura de decisiones: 8 casos de dominio (CP-DEC-01 a 08) y 3 de interfaz (UI-DEC-01 a 03).**
 
| **Caso**      | **Decisión (rama)**                   | **Valores de entrada**                                            | **Resultado esperado**                              |
|---------------|---------------------------------------|-------------------------------------------------------------------|-----------------------------------------------------|
| **CP-DEC-01** | D1 = true                             | entrada = null, salida = 2026-05-10 10:00                         | TicketInvalidoException                             |
| **CP-DEC-02** | D1 = false, D2 = true                 | entrada = 2026-05-10 10:00, salida = 2026-05-10 09:00             | TicketInvalidoException                             |
| **CP-DEC-03** | D3 = true                             | calcularCoste((TicketEstancia) null)                              | TicketInvalidoException                             |
| **CP-DEC-04** | D2 = false, D3 = false, D4 = true     | entrada = 2026-05-10 10:00, salida = 2026-05-10 10:20 (Δt = 20)   | 0.00 €                                              |
| **CP-DEC-05** | D4 = false, D5 = true, D6 = false     | entrada = 2026-05-10 10:00, salida = 2026-05-10 11:00 (Δt = 60)   | 1.50 €                                              |
| **CP-DEC-06** | D5 = false, D7 = false                | entrada = 2026-05-10 10:00, salida = 2026-05-11 11:00 (Δt = 1500) | 23.00 €                                             |
| **CP-DEC-07** | D6 = true                             | entrada = 2026-05-10 10:00, salida = 2026-05-10 17:11 (Δt = 431)  | 20.00 €                                             |
| **CP-DEC-08** | D7 = true                             | entrada = 2026-05-10 10:00, salida = 2026-05-11 16:41 (Δt = 1841) | 40.00 €                                             |
| **UI-DEC-01** | D8 = false, D9 = false (flujo normal) | entradaTxt = "10/05/2026 10:00", salidaTxt = "10/05/2026 12:00"   | stdout: importe 4,50 €                              |
| **UI-DEC-02** | D8 = true                             | entradaTxt = "10/05/2026 10:00", salidaTxt = "10/05/2026 09:00"   | stderr: error de ticket (salida anterior a entrada) |
| **UI-DEC-03** | D9 = true                             | entradaTxt = "2026-05-10 10:00" (la salida no llega a leerse)     | stderr: formato de fecha/hora inválido              |
 
# 9. Cobertura MC/DC
 
Solo D1 es una decisión compuesta (dos condiciones unidas por \|\|): A = (fechaEntrada == null), B = (fechaSalida == null).
 
| **Fila** | **A** | **B** | **A ∨ B** | **Condición dominante** | **Seleccionada** | **Caso**   |
|----------|-------|-------|-----------|-------------------------|------------------|------------|
| **1**    | 0     | 0     | 0         | A, B                    | Sí               | CP-MCDC-01 |
| **2**    | 0     | 1     | 1         | B                       | Sí               | CP-MCDC-02 |
| **3**    | 1     | 0     | 1         | A                       | Sí               | CP-MCDC-03 |
| **4**    | 1     | 1     | 1         | A, B (cortocircuito)    | No (redundante)  | —          |
 
- El par (fila 1, fila 3) demuestra el efecto independiente de A (B = 0 fija; la decisión pasa de 0 a 1).
- El par (fila 1, fila 2) demuestra el efecto independiente de B (A = 0 fija).
- La fila 4 se descarta: no aporta independencia adicional.
D2 (C: fechaSalida \< fechaEntrada), D3 (D: ticket == null), D4 (E: minutosTotales ≤ 30), D5 (F: diasCompletos == 0), D6 (G: coste intradía \> tope) y D7 (H: coste del tramo restante \> tope) tienen una sola condición, que es siempre dominante; MC/DC coincide con cobertura de decisiones (0 y 1 en cada una). D8 y D9 son rutas de excepción de iniciar(), sin condiciones booleanas; se cubren con UI-DEC-01 a 03.
 
| **Caso**       | **Condición demostrada** | **fechaEntrada** | **fechaSalida**  | **ticket** | **Resultado** |
|----------------|--------------------------|------------------|------------------|------------|---------------|
| **CP-MCDC-01** | A=0, B=0, C=0, D=0, E=1  | 2026-05-10 10:00 | 2026-05-10 10:20 | (vía e, s) | 0.00 €        |
| **CP-MCDC-02** | B=1 (D1)                 | 2026-05-10 10:00 | null             | (vía e, s) | Excepción     |
| **CP-MCDC-03** | A=1 (D1)                 | null             | 2026-05-10 10:20 | (vía e, s) | Excepción     |
| **CP-MCDC-04** | C=1 (D2)                 | 2026-05-10 10:00 | 2026-05-10 09:59 | (vía e, s) | Excepción     |
| **CP-MCDC-05** | D=1 (D3)                 | —                | —                | null       | Excepción     |
| **CP-MCDC-06** | E=0, F=1, G=0            | 2026-05-10 10:00 | 2026-05-10 11:00 | válido     | 1.50 €        |
| **CP-MCDC-07** | E=0, F=0, H=0            | 2026-05-10 10:00 | 2026-05-11 11:00 | válido     | 23.00 €       |
| **CP-MCDC-08** | G=1 (D6)                 | 2026-05-10 10:00 | 2026-05-10 17:11 | válido     | 20.00 €       |
| **CP-MCDC-09** | H=1 (D7)                 | 2026-05-10 10:00 | 2026-05-11 16:41 | válido     | 40.00 €       |
 
En total, 9 casos de prueba.
 
# 10. Análisis de resultados e influencia de la implementación
 
## 10.1 Número de casos y cobertura (criterio MINIMAX)
 
| **Técnica**                         | **Casos**                      | **Cobertura**                                 | **Valoración**                                                                                                                                                              |
|-------------------------------------|--------------------------------|-----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Combinatoria completa (apdo. 5)** | 146 (88 + 1 + 57); con UI, 171 | 100 % de combinaciones                        | Ineficiente: muchos casos redundantes (E2 = null con los 22 valores de salida; en la UI, una entrada ilegible enmascara la salida).                                         |
| **Each Use (apdo. 6)**              | 25 (+ 9 de UI = 34)            | 100 % de los valores                          | Equilibrada: prueba todos los límites (−1, 0, 1, 29, 30, 31, 429, 430, 431, 1439, 1440, 1441, 1839, 1841) con muy pocos casos, pero no cubre interacciones entre variables. |
| **Pairwise (apdo. 7)**              | 89 (88 + T1)                   | 100 % de los pares (136)                      | Coincide con el producto 4 × 22 porque solo hay dos variables de dominio relevantes; PICT también genera 88 casos. Solo aporta al cruzar la vía de invocación.              |
| **Decisiones (apdo. 8)**            | 8 de dominio + 3 de UI = 11    | 100 % de ramas (D1–D9)                        | Mínimo estructural: ejecuta todas las ramas, pero no detecta errores en operadores (&& frente a \|\|) ni de frontera (\< frente a \<=).                                     |
| **MC/DC (apdo. 9)**                 | 9                              | 100 % de decisiones y condiciones del dominio | Solo D1 es compuesta; con un caso más que decisiones simples verifica el efecto independiente de cada condición de D1 y comprueba D6 y D7 como condiciones únicas.          |
 
**Conclusión:** la combinación más rentable según MINIMAX es unir los 9 casos de MC/DC y los 3 de decisiones de UI con los valores límite de Each Use (−1, 0, 30, 31, 430, 431, 1439, 1440, 1441, 1839, 1841) y los casos de conjetura (S17, S22, bisiesto, cambio de año, UE4, UE5, US5). Así se cubre el dominio al 100 % de instrucciones y ramas y se debería superar con holgura el 80 % global de JaCoCo, con protección frente a errores off-by-one, con unas pocas decenas de casos.
 
Los criterios de caja negra (valores de prueba, Each Use, pairwise) y de caja blanca (decisiones, MC/DC) son complementarios: los primeros detectan fallos en fronteras y datos, los segundos garantizan que se ejercita toda la lógica.
 
## 10.2 Influencia de la implementación
 
- **Desacoplamiento UI / dominio:** ConsolaParking depende de la interfaz ICalculadoraTarifa y recibe el Scanner por constructor, por lo que los tests del dominio invocan directamente calcularCoste(...) sin simular System.in, y los de la UI pueden inyectar un Scanner sobre un ByteArrayInputStream. Como leerFechaHora escribe en System.out y mostrarError en System.err, hay que redirigirlos (System.setOut / System.setErr) para comprobar los mensajes. El dominio solo no basta para el 80 % de JaCoCo, porque ConsolaParking y Main suman casi la mitad de las líneas ejecutables; Main puede ejercitarse con System.setIn si hace falta.
- **Validación en el constructor de TicketEstancia:** nunca existe un ticket incoherente, lo que simplifica las precondiciones de calcularCoste(ticket) y reduce las combinaciones ejecutables (146 en lugar de 177).
- **Delegación:** calcularCoste(entrada, salida) delega en el constructor y en calcularCoste(ticket), evitando duplicar los if de tarificación y reduciendo las ramas a cubrir.
- **Redondeo:** el cálculo se hace en double y solo se redondea al final con BigDecimal (HALF_UP). Funciona, pero en JUnit conviene comparar con un pequeño margen (assertEquals(esperado, real, 0.001)).
- **Regla de negocio a vigilar:** en estancias multidía no se descuentan los 30 minutos gratuitos del tramo restante (p. ej. Δt = 1441 min da 20,05 €, mientras que Δt = 1439 da 20,00 €), mientras que en estancias intradía sí.
- **Math.min y JaCoCo:** el tope diario se implementa con Math.min, que no genera ramas en el bytecode. JaCoCo no medirá D6 ni D7, así que esa regla solo queda protegida por los casos de caja negra (S11–S13, S20, S21) y por CP-DEC-07 y 08; no conviene fiarse del porcentaje de ramas para ella.
- **Análisis de fechas en la UI:** DateTimeFormatter.ofPattern usa ResolverStyle.SMART, que acepta 24:00 y ajusta 31/02/2026 a 28/02/2026 sin error (UI-EU-05 y UI-EU-09; en este último el importe calculado es de 1.426,00 € por un error de tecleo)
- **Locale en el importe:** String.format("%.2f €", …) usa el Locale por defecto de la JVM (4,50 con es-ES, 4.50 con en-US), de modo que los tests de UI deben fijar Locale.setDefault(...) antes de comparar.
 