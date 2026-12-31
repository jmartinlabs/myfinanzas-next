# Dominio: Ciclos

**Estado:** Fase 1 (piloto aprobado, ampliado en cierre de Fase 2), alineado con el catálogo normativo vigente (`requirements/`).
**Requisitos cubiertos:** `CIC-001`..`CIC-022` (`22` requisitos vigentes).

## Propósito

Delimitar los periodos financieros del producto mediante un maestro único, proveer la referencia temporal del sistema y sus parámetros globales, gobernar el cierre y apertura conjunta de ciclos, admitir la importación inicial de ciclos históricos sin inventar validaciones, resolver la pertenencia de hechos por fecha, evaluar la ventana de modificación y ejecutar la validación, revalidación y marcado informativo de revisión.

## Entidades y conceptos del dominio

- **Ciclo:** identidad estable, fecha de inicio inmutable, fecha de fin derivada, estado temporal (`Abierto` / `Cerrado`), estado de validación (`Sin validar` / `Validado` / `Pendiente de revisión`) y mes financiado (`CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`).
- **Historial de validaciones:** registro inmutable de actos de validación y revalidación (`CIC-007`, `CIC-010`).
- **Referencia temporal del sistema:** fecha civil y zona horaria del producto (`CIC-020`).
- **Parámetros globales de ciclo:** día límite para el mes financiado (`CIC-015`) y duración provisional del ciclo abierto (`CIC-016`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/ciclos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Cycles.CreateCycle` | Crear primer ciclo | Alta manual del primer ciclo en el maestro vacío | `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020` |
| `Cycles.ImportHistoricalCycle` | Importar ciclo histórico | Incorporación inicial de la secuencia completa: ciclos anteriores `Cerrado` / `Sin validar` y último ciclo `Abierto` / `Sin validar`, sin crear actos de validación | `CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020` |
| `Cycles.CloseAndOpen` | Cerrar y abrir ciclo | Cierre del ciclo abierto, validación definitiva (reutilizando `Cycles.ValidateCycle`) y apertura atómica del siguiente | `CIC-001`..`CIC-007`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`, `CIC-022` |
| `Cycles.ValidateCycle` | Validar o revalidar ciclo | Revisión previa de solo lectura, comprobación bancaria, validación de cerrados migrados, revalidación, historial y declaración independiente de ciclo sin hechos | `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021` |
| `Cycles.MarkPending` | Evaluar y marcar pendiente de revisión | Advertencia previa cancelable y marcado informativo de ciclos validados afectados por cambios financieros | `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012` |
| `Cycles.ResolveCycle` | Resolver ciclo | Resolución y consulta de ciclo por fecha civil, ciclo actual, identificador, `Mes financiado` (o rango/año) o frontera inicial, con atributos temporales y de estado | `CIC-013`..`CIC-015`, `CIC-017`, `CIC-018`, `CIC-020` |
| `Cycles.ValidateModificationWindow` | Validar ventana | Evaluación de la ventana permitida para operaciones económicas directas sobre Movimientos | `CIC-017`, `CIC-020`, `CIC-022` |
| `Cycles.CycleTimeline` | Consultar línea temporal | Lógica temporal del ciclo: ventana, duración real o provisional, corte, días transcurridos y restantes previstos e indicador de superación | `CIC-016`, `CIC-020` |
| `Cycles.ConfigureParameters` | Configurar parámetros globales | Actualización del día límite del mes financiado y de la duración provisional del ciclo abierto | `CIC-015`, `CIC-016`, `CIC-019` |

### `Cycles.CreateCycle`

- **ID semántico estable y propósito:** `Cycles.CreateCycle` — Dar de alta manualmente el primer ciclo cuando el maestro está vacío, fijando el inicio del seguimiento financiero (`CIC-013`).
- **Entradas y resultado:** Recibe la fecha civil de inicio y, si procede, la decisión sobre el borrador anticipado; devuelve el primer ciclo creado en estado inicial con su mes financiado derivado, o rechazo íntegro (`CIC-013`..`CIC-015`, `CIC-019`).
- **Validaciones locales:** Elegibilidad del maestro para el alta inicial (`CIC-013`), validez temporal de la fecha de inicio (`CIC-014`, `CIC-020`), validez del mes financiado (`CIC-015`), inmutabilidad de identidad e inicio (`CIC-018`) y rechazo íntegro ante invalidez (`CIC-019`).
- **Dependencias de otros dominios:** **Planificación** (`PLA`, `PLA-013`) para resolver de forma atómica el borrador anticipado si existe.
- **Requisitos asociados:** `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`.

### `Cycles.ImportHistoricalCycle`

- **ID semántico estable y propósito:** `Cycles.ImportHistoricalCycle` — Incorporar durante la migración inicial la secuencia completa de ciclos del origen, sin registrar validaciones inventadas (`CIC-006`, `CIC-013`). Los ciclos anteriores al último quedan `Cerrado` / `Sin validar`; el último queda `Abierto` / `Sin validar`, sin fecha de fin, conforme a `CIC-014`.
- **Entradas y resultado:** Recibe el conjunto ordenado de fechas reales de inicio y `Mes financiado` de los ciclos del origen; devuelve la secuencia íntegra incorporada o rechazo íntegro. La operación valida el conjunto y persiste ciclos y correspondencias de origen de forma atómica; no expone una secuencia parcial.
- **Validaciones locales:** Integridad temporal, orden y unicidad del conjunto, fechas civiles y `Mes financiado` según `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`; fecha de fin derivada del inicio siguiente; estado temporal del último ciclo abierto; no crea historial de validaciones. No se usa `Cycles.CreateCycle` ni `Cycles.CloseAndOpen` para reproducir ciclos de origen.
- **Dependencias de otros dominios:** Se invoca únicamente desde la importación inicial (`PF-017`), que conserva por separado su correspondencia técnica de origen; no agrega procedencia ni estado de importación al modelo de `CICLO`.
- **Requisitos asociados:** `CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`.

### `Cycles.CloseAndOpen`

- **ID semántico estable y propósito:** `Cycles.CloseAndOpen` — Ejecutar en una única operación indivisible la validación definitiva y cierre del ciclo abierto junto con la apertura del ciclo siguiente (`CIC-001`, `CIC-014`), reutilizando las comprobaciones de `Cycles.ValidateCycle`.
- **Entradas y resultado:** Recibe la solicitud de cierre del ciclo abierto, la confirmación de validación (con datos de contraste bancario y decisión sobre advertencias), la fecha de inicio del siguiente ciclo y, si procede, la decisión sobre el borrador anticipado; devuelve el ciclo anterior cerrado y validado con su registro de historial y el nuevo ciclo abierto (informando el fin derivado, el mes financiado y el aviso sobre la nueva ventana de modificación), o rechazo íntegro (`CIC-001`, `CIC-007`, `CIC-014`, `CIC-019`, `CIC-022`).
- **Validaciones locales:** Existencia de ciclo abierto y elegibilidad de cierre (`CIC-001`, `CIC-013`, `CIC-014`), validez temporal de la fecha de inicio y del fin derivado (`CIC-014`, `CIC-018`, `CIC-020`), validez del mes financiado (`CIC-015`), atomicidad con rechazo íntegro (`CIC-014`, `CIC-019`) y reutilización interna de `Cycles.ValidateCycle` para las comprobaciones de validación y contraste bancario —incluida su recomprobación si varía el corte— (`CIC-001`..`CIC-007`, `CIC-014`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-016`, `MOV-017`) mediante `Movements.Query` para verificar la limpieza del intervalo respecto a movimientos `Activo` (incluidas compras de terceros con `Pagado por`) y `Pendiente` (`CIC-014`); **Inversiones** (`INV`, `INV-003`) mediante `Investments.AssetValuationAtDate` para comprobar valoraciones manuales fechadas afectadas en el intervalo (`CIC-014`); **Cuentas** (`CUE`, `CUE-005`, `CUE-006`) mediante `Accounts.GetAccount` para comprobar fechas de apertura de cuentas afectadas en el intervalo (`CIC-014`); **Préstamos y Deudas** (`DEU`, `DEU-002`, `DEU-003`, `DEU-009`) mediante `Debts.GetObligation` y `Debts.PositionsAtDate` para comprobar fechas de inicio/apertura de obligaciones afectadas en el intervalo, advertir sobre `DEU · Interna` pendientes con caducidad al cierre y activar la caducidad derivada al cierre efectivo (`CIC-014`); **Planificación** (`PLA`, `PLA-008`, `PLA-009`, `PLA-013`) mediante `Planning.GetCyclePlan` y `Planning.ResolveAdvanceDraft` para verificar hechos/planificación vinculados al ciclo que se cierra y resolver de forma atómica el borrador anticipado (`CIC-014`). *Reutilización interna:* `Cycles.ValidateCycle` ejecuta las comprobaciones de validación, advertencias de planificación y contraste bancario al corte aplicable —incluida su recomprobación si varía la fecha de fin derivada— (`CIC-001`..`CIC-007`, `CIC-014`), sin duplicar aquí sus dependencias directas.
- **Requisitos asociados:** `CIC-001`..`CIC-007`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`, `CIC-022`.

### `Cycles.ValidateCycle`

- **ID semántico estable y propósito:** `Cycles.ValidateCycle` — Preparar la revisión previa de solo lectura y registrar la validación inicial (incluida la de ciclos cerrados migrados) o la revalidación independiente de un ciclo, manteniendo su historial inmutable (`CIC-001`..`CIC-007`) y cubriendo la comprobación independiente de existencia de hechos registrados (`CIC-021`).
- **Entradas y resultado:** Recibe el identificador del ciclo, la modalidad (revisión previa, validación o revalidación), los datos de contraste bancario aplicables, la confirmación del revisor y el motivo cuando proceda; devuelve el diagnóstico de revisión previa (incluida la declaración de ciclo sin hechos cuando proceda, independiente de `Cycles.CycleTimeline`) o el estado de validación actualizado junto con la entrada del historial, o error explícito (`CIC-002`, `CIC-004`..`CIC-007`, `CIC-010`, `CIC-021`).
- **Validaciones locales:** Elegibilidad de estado y ventana temporal del ciclo (`CIC-001`, `CIC-003`, `CIC-006`), exigencia de motivo según modalidad (`CIC-010`), reglas de corte y de contraste bancario propias del ciclo (`CIC-005`), integridad de la determinación del estado (`CIC-006`) y criterios de declaración de ciclo sin hechos de forma independiente a `Cycles.CycleTimeline` (`CIC-021`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-004`, `CUE-006`) mediante `Accounts.GetAccount` y `Accounts.GetPosition` para la comprobación bancaria al corte (`CIC-005`); **Planificación** (`PLA`, `PLA-008`) mediante `Planning.GetCyclePlan` para las advertencias de planificación (`CIC-003`, `CIC-004`); **Movimientos** (`MOV`, `MOV-017`) mediante `Movements.Query` (solo lectura) y demás fuentes aplicables para la coherencia financiera y la determinación independiente de ciclo sin hechos (`CIC-003`, `CIC-021`).
- **Requisitos asociados:** `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021`.

### `Cycles.MarkPending`

- **ID semántico estable y propósito:** `Cycles.MarkPending` — Emitir la advertencia previa a modificaciones sobre ciclos validados y aplicar el marcado informativo `Pendiente de revisión` a los ciclos afectados (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`).
- **Entradas y resultado:** Recibe la calificación de la operación y el conjunto de ciclos afectados; devuelve la advertencia previa o actualiza el estado de validación de los ciclos elegibles (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`).
- **Validaciones locales:** Elegibilidad de la operación para disparar el marcado (`CIC-011`), preservación de estado y no reapertura (`CIC-008`, `CIC-011`), advertencia previa (`CIC-009`), alcance ante incertidumbre y carácter no bloqueante (`CIC-012`).
- **Dependencias de otros dominios:** Ninguna (no consume datos ni cálculos externos para evaluar o aplicar su lógica). *Invocada por:* **Cuentas** (`CUE-009`), **Movimientos** (`MOV-008`, `MOV-009`), **Gastos** (`GAS-002`, `GAS-003`), **Inversiones** (`INV-003`), **Préstamos y Deudas** (`DEU-007`, `DEU-008`, `DEU-011`, `DEU-012`) y **Planificación** (`PLA-004`, `PLA-009`, `PLA-010`, `PLA-012`).
- **Requisitos asociados:** `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`.

### `Cycles.ResolveCycle`

- **ID semántico estable y propósito:** `Cycles.ResolveCycle` — Resolver y consultar en solo lectura el/los ciclo(s) por fecha civil, ciclo actual, identificador de ciclo, `Mes financiado` (o rango/año) o frontera inicial del seguimiento, devolviendo sus atributos temporales y de estado (`CIC-013`..`CIC-015`, `CIC-017`, `CIC-018`, `CIC-020`).
- **Entradas y resultado:** Recibe fecha civil, solicitud del ciclo actual, identificador de ciclo, `Mes financiado` (o rango/año) o solicitud de frontera inicial del seguimiento; devuelve el/los ciclo(s) resuelto(s) con sus atributos completos (`identidad`, `Fecha de inicio`, `Fecha de fin derivada`, `Mes financiado`, estado temporal `Abierto`/`Cerrado`, estado de validación `Sin validar`/`Validado`/`Pendiente de revisión`), la frontera inicial del seguimiento (`CIC-013`) y la referencia temporal del sistema (`CIC-020`), o la ausencia explícita de ciclo asignable (`CIC-013`..`CIC-015`, `CIC-017`, `CIC-018`, `CIC-020`).
- **Validaciones locales:** Validez civil de la fecha o criterio consultado (`CIC-017`), integridad y unicidad de `Mes financiado` e identidad (`CIC-015`, `CIC-018`) y resolución sobre el maestro de ciclos, la frontera inicial y la referencia temporal del sistema (`CIC-013`, `CIC-014`, `CIC-017`, `CIC-020`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CIC-013`..`CIC-015`, `CIC-017`, `CIC-018`, `CIC-020`.

### `Cycles.ValidateModificationWindow`

- **ID semántico estable y propósito:** `Cycles.ValidateModificationWindow` — Evaluar si la fecha (o el par origen/destino) de una operación económica directa sobre Movimientos cae dentro de la ventana temporal permitida (`CIC-022`).
- **Entradas y resultado:** Recibe la fecha afectada (o fechas de origen y destino) y la modalidad de ventana aplicable; devuelve la autorización o rechazo con su motivo y la fecha de corte vigente (`CIC-022`).
- **Validaciones locales:** Resolución temporal de las fechas implicadas (`CIC-017`, `CIC-020`) y cumplimiento de la ventana de modificación aplicable (`CIC-022`).
- **Dependencias de otros dominios:** Ninguna (no consume datos ni cálculos externos para evaluar su lógica). *Invocada o delimitada por:* **Movimientos** (`MOV-008`, `MOV-009`, `MOV-013`, `MOV-015`, `MOV-017`, `MOV-018`), **Gastos** (`GAS-003`, `GAS-004`), **Gastos compartidos** (`GAS-CMP-004`), **Préstamos y Deudas** (`DEU-002`, `DEU-008`, `DEU-009`, `DEU-011`, `DEU-012`), **Clasificación** (`CLA-007`), **Inversiones** (`INV-003`, `INV-007`) y **Planificación** (`PLA-008`, `PLA-009`).
- **Requisitos asociados:** `CIC-017`, `CIC-020`, `CIC-022`.

### `Cycles.CycleTimeline`

- **ID semántico estable y propósito:** `Cycles.CycleTimeline` — Calcular y exponer exclusivamente la lógica temporal del ciclo: ventana, duración real o provisional, corte, días transcurridos y restantes previstos e indicador de superación (`CIC-016`, `CIC-020`).
- **Entradas y resultado:** Recibe el identificador del ciclo (o la solicitud sobre el ciclo actual); devuelve su ventana, duración real o provisional, corte, días transcurridos y restantes previstos e indicador de superación, o error explícito (`CIC-016`, `CIC-020`).
- **Validaciones locales:** Determinación del corte y de la duración aplicable según el estado temporal del ciclo y la referencia temporal del sistema (`CIC-016`, `CIC-020`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CIC-016`, `CIC-020`.

### `Cycles.ConfigureParameters`

- **ID semántico estable y propósito:** `Cycles.ConfigureParameters` — Consultar y actualizar los parámetros globales de `CIC` (día límite del mes financiado y duración provisional del ciclo abierto) con el alcance temporal definido en `CIC-015` y `CIC-016`.
- **Entradas y resultado:** Recibe el nuevo valor del día límite global y/o de la duración provisional del ciclo abierto; devuelve la configuración vigente actualizada o rechazo íntegro (`CIC-015`, `CIC-016`, `CIC-019`).
- **Validaciones locales:** Validez de parámetros y alcance temporal no retroactivo conforme a `CIC-015`, `CIC-016` y `CIC-019`.
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CIC-015`, `CIC-016`, `CIC-019`.

## Propiedad de cálculos

- Fecha de fin derivada (`CIC-014`).
- Mes financiado en la creación (`CIC-015`).
- Duración real, proyección provisional, corte, días transcurridos y restantes previstos e indicador de superación: `Cycles.CycleTimeline` (`CIC-016`, `CIC-020`), sin dependencias externas.
- Asignación de ciclo por fecha y determinación del ciclo actual (`CIC-017`, `CIC-020`).
- Ventana de modificación y fecha de corte (`CIC-022`).
- Estado de validación (`CIC-006`, `CIC-011`, `CIC-012`).
- Declaración de ciclo sin hechos registrados (`CIC-021`): comprobación independiente de `Cycles.CycleTimeline`, cubierta en `Cycles.ValidateCycle` consultando `MOV` y las fuentes aplicables.
- No calcula la fecha de última actividad: `MOV` (`MOV-016`, `CIC-020`).
- No calcula saldos bancarios ni posiciones: `Accounts.GetPosition` (`CUE-006`, `CIC-005`).

## Relaciones con otros dominios

- **Cuentas (`CUE`):** frontera inicial del seguimiento (`CIC-013`, `CIC-017`, `CUE-005`), fechas de apertura afectadas en el intervalo limpio de cierre (`CIC-014`, `CUE-005`, `CUE-006`, `Accounts.GetAccount`), cuentas `Efectivo` sujetas a comprobación bancaria al validar o revalidar (`CIC-005`, `CUE-004`, `CUE-006`, `Accounts.GetPosition`) y marcado ante modificaciones financieras (`CUE-009`).
- **Movimientos (`MOV`):** consume `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; provee `MOV-016` y la verificación de solo lectura de hechos en ciclo cerrado/abierto (`Movements.Query`), incluidas compras de terceros (`CIC-011`, `CIC-014`, `CIC-017`, `CIC-020`..`CIC-022`, `MOV-013`, `MOV-017`). Los cambios organizativos en `Agrupador`es (`MOV-017`) y `Participantes` (`MOV-018`) no marcan ciclos validados (`CIC-011`).
- **Planificación (`PLA`):** ventana, línea temporal, separación de editabilidad frente a validación, advertencia por planificación ausente o en `Borrador` y verificación de hechos/planificación vinculados al ciclo que se cierra (`Planning.GetCyclePlan`, `CIC-003`, `CIC-008`, `CIC-014`, `PLA-008`, `PLA-009`) y resolución atómica del borrador anticipado al crear o abrir ciclo (`Planning.ResolveAdvanceDraft`, `CIC-014`, `PLA-013`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** consumen `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow`, y notifican cambios financieros mediante `Cycles.MarkPending` (`GAS-002`, `GAS-003`, `GAS-004`, `CIC-011`, `CIC-022`). Los ajustes del acuerdo de reparto (`GAS-CMP-004`) no marcan ciclos validados (`CIC-011`).
- **Préstamos y Deudas (`DEU`):** ventana para operaciones sobre `DEU · Interna` y derivadas (`CIC-022`, `DEU-008`, `DEU-011`, `DEU-012`), comprobación de fechas de inicio/apertura de obligaciones afectadas en el intervalo limpio (`CIC-014`, `DEU-003`, `Debts.GetObligation`, `Debts.PositionsAtDate`), advertencia y paso a situación derivada `Caducado` al cierre efectivo del ciclo (`CIC-014`, `DEU-002`, `DEU-009`) y marcado selectivo según tipo de cambio (`CIC-011`).
- **Inversiones (`INV`):** consumo de inicio del seguimiento (`CIC-013`), verificación de valoraciones manuales fechadas afectadas en el intervalo limpio de cierre (`CIC-014`, `INV-003`, `Investments.AssetValuationAtDate`), valoraciones manuales sujetas a `CIC-009` y `CIC-011` (`INV-003`), y catálogo auxiliar de `Activos` excluido de `CIC-011` y `CIC-022` (`INV-007`).
- **Clasificación (`CLA`):** los cambios organizativos en `Categoría`, `Subcategoría` y `Detalle` no marcan ciclos validados ni entran en `CIC-022` (`CLA-004`, `CLA-007`, `CIC-011`, `CIC-022`).
- **Nómina (`NOM`) e Informes (`INF`):** consumen delimitación temporal, ciclo actual, mes financiado, línea temporal y estados de validación (`CIC-015`, `CIC-016`, `CIC-020`, `NOM-003`, `NOM-006`, `INF-001`, `INF-003`, `INF-005`).

## Invariantes (por referencia)

- Validación, comprobación bancaria, estados e historial: `CIC-001`..`CIC-007`, `CIC-010`.
- Declaración de ciclo sin hechos registrados (independiente de `Cycles.CycleTimeline`): `CIC-021`.
- Modificaciones en ciclos validados y marcado pendiente: `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`.
- Maestro, vías de creación, cierre y apertura conjunta, inmutabilidad y fechas: `CIC-013`..`CIC-015`, `CIC-018`.
- Rechazo íntegro: `CIC-019`.
- Tiempo, duración y asignación: `CIC-016`, `CIC-017`, `CIC-020`.
- Ventana de modificación: `CIC-022`.
