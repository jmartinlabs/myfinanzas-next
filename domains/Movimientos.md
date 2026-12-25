# Dominio: Movimientos

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Requisitos cubiertos:** `MOV-001`..`MOV-018` (`18` requisitos vigentes).

## Propósito

Definir y operar la mecánica común de los hechos financieros del producto —identidad estable, fecha civil e importe, estructura común, catálogo cerrado de tipos y subtipos, estados, relaciones funcionales de origen y pertenencia, corrección, anulación lógica irreversible, atomicidad, advertencia de posibles duplicados, marca opcional `Pendiente de revisar`, fecha de última actividad, `Agrupador`es (`Normal` y `Compartido`) y maestro auxiliar de `Participante`s—, delegando el significado económico y los cálculos particulares en los dominios propietarios (`GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`).

## Entidades y conceptos del dominio

- **Movimiento:** hecho económico real (o registro diferenciado `Split` padre / compra de tercero) con identidad estable, fecha civil, importe, `Tipo`, `Subtipo` opcional, estado (`Pendiente` / `Activo` / `Anulado`), `Excluido del gasto general`, `Concepto` libre opcional, marca `Pendiente de revisar` y relaciones de origen y pertenencia (`MOV-001`..`MOV-006`, `MOV-013`..`MOV-015`).
- **Catálogo de `Tipo`s y `Subtipo`s:** taxonomía cerrada del sistema y matriz de vínculos permitidos (`MOV-006`).
- **Relaciones funcionales de origen y pertenencia:** vínculos automáticos e históricos diferenciados (`MOV-014`).
- **`Agrupador`:** entidad organizativa propia de `MOV`, de naturaleza `Normal` o `Compartido`, con identidad estable y estado operativo (`Abierto` / `Cerrado` / `Anulado`) (`MOV-017`).
- **`Participante`:** maestro auxiliar propio de `MOV`, sin dominio independiente, con identidad estable, `Nombre` único y estado (`Activo` / `Inactivo`) (`MOV-018`).
- **Fecha de última actividad:** indicador informativo derivado en vivo desde `Movimiento`s `Activo`s (`MOV-016`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/movimientos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Movements.Register` | Registrar movimiento | Alta atómica de movimiento individual, `Split` o contextual (`Activo` o `Pendiente`) | `MOV-001`..`MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018` |
| `Movements.Correct` | Corregir movimiento | Edición atómica de un `Movimiento` `Activo` (incluidos cambios permitidos y `Split`) | `MOV-001`..`MOV-007`, `MOV-009`..`MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018` |
| `Movements.Annull` | Anular movimiento | Anulación lógica irreversible individual o completa de `Split` sin borrado físico | `MOV-002`, `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014` |
| `Movements.Confirm` | Confirmar pendiente | Paso atómico de `Pendiente` a `Activo` informando `Cuenta Origen` si procede y fijando fecha bancaria real | `MOV-002`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014` |
| `Movements.DetectPossibleDuplicate` | Detectar posible duplicado | Advertencia no bloqueante por coincidencia frente a movimientos `Activo`s | `MOV-011` |
| `Movements.ToggleReviewFlag` | Alternar marca de revisión | Activación/desactivación no financiera de `Pendiente de revisar` | `MOV-008`, `MOV-010`, `MOV-013`, `MOV-015` |
| `Movements.Query` | Consultar movimientos y catálogo | Consulta de hechos, catálogo cerrado, filtros y metadatos de presentación jerárquica | `MOV-003`..`MOV-006`, `MOV-008`, `MOV-012`..`MOV-015`, `MOV-017`, `MOV-018` |
| `Movements.LastActivity` | Consultar última actividad | Derivación en vivo de la fecha civil más reciente con actividad real | `MOV-013`, `MOV-016` |
| `Movements.ManageGroupers` | Gestionar agrupadores | Alta, edición, cierre, reapertura, anulación, alta contextual de aportación voluntaria (`Normal`), totales derivados y uso de `Agrupador`es | `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017` |
| `Movements.ManageParticipants` | Gestionar participantes | Maestro auxiliar de `Participante`s, asociaciones a `Agrupador`es y consulta de uso | `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018` |

### `Movements.Register`

- **ID semántico estable y propósito:** `Movements.Register` — Dar de alta de forma atómica un `Movimiento` (individual, `Split` o contextual en estado `Activo` o `Pendiente`, incluida el alta contextual de `Aportación a gasto` voluntaria en `Agrupador Normal` sin obligación `DEU · Compartida`) aplicando la mecánica común, el catálogo cerrado y las relaciones de origen y pertenencia (`MOV-001`..`MOV-006`, `MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`).
- **Entradas y resultado:** Recibe los datos del movimiento (o grupo `Split`), referencias aplicables, contexto de origen (incluido el vínculo opcional explícito al alta de una `Aportación a gasto` con un `DEU · Interna` existente de origen `Gasto` `A reponer`, `MOV-014`, `MOV-017`, `DEU-004`, `DEU-012`) y confirmación ante advertencia de duplicado; devuelve el movimiento creado con identidad estable y estado inicial, o rechazo íntegro (`MOV-001`..`MOV-006`, `MOV-010`, `MOV-011`, `MOV-013`).
- **Validaciones locales:** Naturaleza e identidad estable (`MOV-001`), validez civil, no futuridad respecto a la referencia temporal de `CIC` e importe monetario (`MOV-002`), estructura común (`MOV-003`..`MOV-005`), elegibilidad y matriz del catálogo cerrado (`MOV-006`), integridad de `Split` (`MOV-001`..`MOV-003`, `MOV-006`), pertenencia y elegibilidad local de `Agrupador` y `Participante` —incluida la `Aportación a gasto` voluntaria en `Agrupador Normal` con alta o asociación automática del `Participante` (`MOV-014`, `MOV-017`, `MOV-018`)—, estado inicial (`MOV-013`) y atomicidad (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-017`, `CIC-020`, `CIC-022`): `Cycles.ResolveCycle` provee la referencia temporal del sistema y la resolución de ciclo (`MOV-002`), `Cycles.ValidateModificationWindow` la ventana permitida y `Cycles.MarkPending` (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`) el marcado de ciclos validados afectados; **Cuentas** (`CUE`, `CUE-002`..`CUE-005`, `CUE-008`): `Accounts.GetAccount` para cuentas implicadas y apertura (`MOV-007`); **Clasificación** (`CLA`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`) mediante `Classification.GetHierarchy` y **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-006`, `PLA-009`) mediante `Planning.GetBudgetItem` para vigencia de referencias y contexto de generación; dominios propietarios **Gastos** (`GAS`, `GAS-001`..`GAS-003`, `GAS-005`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-007`), **Ingresos** (`ING`, `ING-001`), **Transferencias** (`TRA`, `TRA-001`), **Inversiones** (`INV`, `INV-001`, `INV-007`) y **Préstamos y Deudas** (`DEU`, `DEU-003`..`DEU-009`, `DEU-011`, `DEU-012`) para sus reglas económicas, protecciones, creación y sincronización automática de obligaciones `DEU · Compartida` —incluidas compras reales pagadas por participantes que todavía no tengan cuota asignada en el acuerdo (`DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-007`)— y validación/reflejo del vínculo opcional al alta con `DEU · Interna` de origen `Gasto` `A reponer` en `Aportación a gasto` voluntaria en `Agrupador Normal` mediante `Debts.RegisterInternalRepayment` (sin pasar por `Debts.RegisterSharedSettlement`, `DEU-004`, `DEU-008`, `DEU-012`). *Reutilización interna:* `Movements.DetectPossibleDuplicate` (`MOV-011`). *Invocada por:* `Movements.ManageGroupers` (`MOV-017`), `GAS` (`GAS-003`, `GAS-005`), `PLA` (`PLA-009`) y `DEU` (`DEU-011`, `DEU-012`).
- **Requisitos asociados:** `MOV-001`..`MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`.

### `Movements.Correct`

- **ID semántico estable y propósito:** `Movements.Correct` — Modificar de forma atómica los atributos permitidos de un `Movimiento` `Activo`, incluidos cambios admitidos de `Tipo`/`Subtipo`, vinculación con `Agrupador` y edición estructural de `Split` (`MOV-009`, `MOV-010`).
- **Entradas y resultado:** Recibe el identificador del movimiento (o padre `Split`), los cambios propuestos y la confirmación ante advertencias aplicables; devuelve el movimiento o `Split` actualizado preservando identidad y estado, o rechazo íntegro (`MOV-009`..`MOV-011`).
- **Validaciones locales:** Elegibilidad de estado `Activo` (`MOV-009`, `MOV-013`), validez civil, no futuridad respecto a la referencia temporal de `CIC` e importe (`MOV-002`), preservación de atributos inmutables y relaciones —incluida la inmutabilidad del vínculo opcional `Aportación a gasto → DEU · Interna` en `Agrupador Normal` o `Compartido` (`MOV-003`..`MOV-005`, `MOV-009`, `MOV-014`, `MOV-017`)—, cambios admitidos de `Tipo`/`Subtipo` (`MOV-006`, `MOV-009`), integridad de `Split` (`MOV-001`..`MOV-003`, `MOV-009`), pertenencia a `Agrupador` y `Participante` (`MOV-017`, `MOV-018`) y atomicidad (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-008`..`CIC-012`, `CIC-017`, `CIC-020`, `CIC-022`): `Cycles.ResolveCycle` provee la referencia temporal del sistema y la resolución de ciclo (`MOV-002`), `Cycles.ValidateModificationWindow` la ventana permitida y `Cycles.MarkPending` la advertencia y marcado de ciclos validados; **Cuentas** (`CUE`, `CUE-002`..`CUE-005`, `CUE-008`): `Accounts.GetAccount` para apertura (`MOV-007`), naturaleza y elegibilidad; **Clasificación** (`CLA`, `CLA-001`, `CLA-005`, `CLA-007`) mediante `Classification.GetHierarchy`, **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-009`) mediante `Planning.GetBudgetItem`, **Ingresos** (`ING`, `ING-001`), **Nómina** (`NOM`, `NOM-005`), **Gastos** (`GAS`, `GAS-002`, `GAS-003`, `GAS-005`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`, `GAS-CMP-007`), **Transferencias** (`TRA`, `TRA-001`), **Inversiones** (`INV`, `INV-001`, `INV-007`) y **Préstamos y Deudas** (`DEU`, `DEU-003`..`DEU-009`, `DEU-011`, `DEU-012`) para sus protecciones y reglas específicas (incluida la coherencia, mediante `Debts.RegisterInternalRepayment` y sin pasar por `Debts.RegisterSharedSettlement`, de una `Aportación a gasto` voluntaria en `Agrupador Normal` vinculada a `DEU · Interna`, `DEU-004`, `DEU-008`, `DEU-012`). *Reutilización interna:* `Movements.DetectPossibleDuplicate` (`MOV-011`).
- **Requisitos asociados:** `MOV-001`..`MOV-007`, `MOV-009`..`MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`.

### `Movements.Annull`

- **ID semántico estable y propósito:** `Movements.Annull` — Ejecutar la anulación lógica irreversible de un `Movimiento` `Pendiente` o `Activo` (o de un `Split` completo) sin borrado físico (`MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`).
- **Entradas y resultado:** Recibe el identificador del movimiento (o padre `Split`), el alcance y las confirmaciones explícitas aplicables; devuelve el movimiento o grupo en estado `Anulado` conservando datos y relaciones, o rechazo íntegro (`MOV-008`, `MOV-010`, `MOV-014`).
- **Validaciones locales:** Elegibilidad de estado (`MOV-008`, `MOV-013`), preservación de datos y relaciones (`MOV-014`), reglas de anulación individual y de `Split` (`MOV-002`, `MOV-008`, `MOV-010`), alcance de `Pendiente` (`MOV-008`, `MOV-013`) y atomicidad (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-008`..`CIC-012`, `CIC-022`): `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` según corresponda; **Gastos** (`GAS`, `GAS-002`, `GAS-003`, `GAS-005`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`, `GAS-CMP-005`), **Préstamos y Deudas** (`DEU`, `DEU-008`, `DEU-011`, `DEU-012`) —incluido el reflejo en `DEU · Interna`, mediante `Debts.RegisterInternalRepayment` y sin pasar por `Debts.RegisterSharedSettlement`, si se anula una `Aportación a gasto` voluntaria vinculada en `Agrupador Normal` (`MOV-014`, `MOV-017`, `DEU-008`, `DEU-012`)— y **Nómina** (`NOM`, `NOM-005`) para protecciones y cascadas confirmadas. *Invocada por:* `PLA` (`PLA-008`, `PLA-009`) y `GAS` (`GAS-005`).
- **Requisitos asociados:** `MOV-002`, `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`.

### `Movements.Confirm`

- **ID semántico estable y propósito:** `Movements.Confirm` — Confirmar un `Movimiento` en estado `Pendiente` (`Pendiente -> Activo`) informando la `Cuenta Origen` cuando no esté determinada previamente (p. ej., en transferencias `Pendiente` originadas en planificación `PLA-009`) y fijando la `Fecha` bancaria real de ejecución, preservando su relación de origen y la `Cuenta Destino` derivada no editable (`MOV-002`, `MOV-007`, `MOV-010`, `MOV-013`, `MOV-014`, `PLA-009`, `GAS-005`, `TRA-001`).
- **Entradas y resultado:** Recibe el identificador del movimiento `Pendiente`, la `Cuenta Origen` cuando no esté determinada previamente, la `Fecha` bancaria real (fecha civil real de ejecución) y la confirmación ante advertencia de duplicado si procede; devuelve el movimiento en estado `Activo` con ciclo asignado, relación de origen y `Cuenta Destino` derivada preservadas, o rechazo íntegro (`MOV-002`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`).
- **Validaciones locales:** Elegibilidad de estado `Pendiente` (`MOV-013`), validez civil, no futuridad respecto a la referencia temporal de `CIC` e importe (`MOV-002`), preservación de relaciones de origen y de la `Cuenta Destino` derivada no editable (`MOV-013`, `MOV-014`) y atomicidad (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-008`..`CIC-012`, `CIC-017`, `CIC-020`, `CIC-022`): `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; **Cuentas** (`CUE`, `CUE-002`..`CUE-005`, `CUE-008`): `Accounts.GetAccount` para validar la `Cuenta Origen` (cuando se informa al confirmar), la apertura (`MOV-007`), el estado y la naturaleza; **Transferencias** (`TRA`, `TRA-001`), **Planificación** (`PLA`, `PLA-009`), **Gastos** (`GAS`, `GAS-005`) y **Préstamos y Deudas** (`DEU`, `DEU-003`, `DEU-008`, `DEU-011`) para restricciones específicas de confirmación. *Reutilización interna:* `Movements.DetectPossibleDuplicate` (`MOV-011`).
- **Requisitos asociados:** `MOV-002`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`.

### `Movements.DetectPossibleDuplicate`

- **ID semántico estable y propósito:** `Movements.DetectPossibleDuplicate` — Detectar coincidencias no bloqueantes entre un movimiento o `Split` propuesto y los `Movimiento`s `Activo`s existentes (`MOV-011`).
- **Entradas y resultado:** Recibe los datos candidatos (y, en corrección, el identificador excluido); devuelve el aviso revisable y los movimientos coincidentes (`MOV-011`).
- **Validaciones locales:** Criterios de coincidencia y carácter estrictamente no bloqueante conforme a `MOV-011`.
- **Dependencias de otros dominios:** Ninguna. *Invocada internamente por:* `Movements.Register`, `Movements.Correct` y `Movements.Confirm`.
- **Requisitos asociados:** `MOV-011`.

### `Movements.ToggleReviewFlag`

- **ID semántico estable y propósito:** `Movements.ToggleReviewFlag` — Activar o desactivar la marca opcional no financiera `Pendiente de revisar` conforme a `MOV-015`.
- **Entradas y resultado:** Recibe el identificador del movimiento y el valor destino de la marca; devuelve el movimiento actualizado sin alterar estado ni efecto económico, o rechazo íntegro (`MOV-010`, `MOV-013`, `MOV-015`).
- **Validaciones locales:** Elegibilidad de estado (`MOV-008`, `MOV-013`, `MOV-015`), independencia individual en `Split` (`MOV-015`) y atomicidad (`MOV-010`).
- **Dependencias de otros dominios:** Ninguna (no afecta a `CIC-011` ni a `CIC-022`).
- **Requisitos asociados:** `MOV-008`, `MOV-010`, `MOV-013`, `MOV-015`.

### `Movements.Query`

- **ID semántico estable y propósito:** `Movements.Query` — Consultar hechos y el catálogo cerrado de `Tipo`s/`Subtipo`s con filtros y metadatos de presentación jerárquica (`MOV-003`..`MOV-006`, `MOV-012`..`MOV-015`, `MOV-017`, `MOV-018`).
- **Entradas y resultado:** Recibe criterios de filtro o solicitud del catálogo; devuelve movimientos con sus relaciones y metadatos de presentación, o entradas del catálogo (`MOV-006`, `MOV-012`..`MOV-015`, `MOV-017`, `MOV-018`).
- **Validaciones locales:** Reglas de filtrado de estado y revisión (`MOV-008`, `MOV-013`, `MOV-015`) y metadatos de presentación y relaciones del catálogo (`MOV-003`..`MOV-006`, `MOV-012`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Dependencias de otros dominios:** Ninguna (los consumidores resuelven denominaciones ajenas a `MOV` en sus respectivos propietarios). *Invocada por:* **Ciclos** (`CIC`, `CIC-014`, `CIC-021`), **Cuentas** (`CUE`, `CUE-005`, `CUE-006`, `CUE-008`, `CUE-009`), **Clasificación** (`CLA`, `CLA-004`, `CLA-007`), **Gastos** (`GAS`, `GAS-002`, `GAS-003`, `Expenses.NetByClassification`, `Expenses.ReturnCapacity`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-005`, `SharedExpenses.AllocateShares`), **Inversiones** (`INV`, `INV-002`, `INV-006`), **Préstamos y Deudas** (`DEU`, `DEU-007`..`DEU-010`, `Debts.PositionsAtDate`), **Planificación** (`PLA`, `PLA-004`, `PLA-009`..`PLA-012`, `Planning.BudgetItemConsumption`, `Planning.FundingExecution`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`), **Nómina** (`NOM`, `NOM-005`, `NOM-007`) e **Informes** (`INF`, `INF-003`, `INF-009`, `INF-012`, `INF-014`).
- **Requisitos asociados:** `MOV-003`..`MOV-006`, `MOV-008`, `MOV-012`..`MOV-015`, `MOV-017`, `MOV-018`.

### `Movements.LastActivity`

- **ID semántico estable y propósito:** `Movements.LastActivity` — Derivar en vivo la fecha civil más reciente con actividad real como indicador informativo (`MOV-016`).
- **Entradas y resultado:** Recibe la solicitud de consulta; devuelve la fecha civil de última actividad o la declaración explícita de ausencia (`MOV-016`).
- **Validaciones locales:** Reglas de cómputo en vivo, elegibilidad de hechos e independencia temporal conforme a `MOV-013` y `MOV-016`.
- **Dependencias de otros dominios:** Ninguna. *Invocada por:* **Ciclos** (`CIC`, `CIC-020`) e **Informes** (`INF`, `INF-001`, `INF-003`).
- **Requisitos asociados:** `MOV-013`, `MOV-016`.

### `Movements.ManageGroupers`

- **ID semántico estable y propósito:** `Movements.ManageGroupers` — Administrar el ciclo de vida, los atributos heredables, el alta contextual de `Aportación a gasto` voluntaria en `Agrupador Normal` (sin generar obligación en `DEU · Compartida`), los totales derivados y la consulta de uso de `Agrupador`es (`Normal` y `Compartido`) (`MOV-014`, `MOV-017`, `MOV-018`).
- **Entradas y resultado:** Recibe la operación y los datos del `Agrupador` (o el alta contextual de `Aportación a gasto` voluntaria en `Agrupador Normal`, con su vínculo opcional explícito al alta a un `DEU · Interna` existente de origen `Gasto` `A reponer`, `MOV-014`, `MOV-017`, `DEU-004`, `DEU-012`); devuelve el `Agrupador` resultante (con advertencia aplicable), el alta delegada, la consulta de uso con totales derivados o rechazo íntegro (`MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Validaciones locales:** Identidad, atributos, inmutabilidad y perímetro permitido (`MOV-006`, `MOV-014`, `MOV-017`), ciclo de vida operativo (`MOV-017`), elegibilidad contextual de `Aportación a gasto` voluntaria en `Agrupador Normal` —sin `Reembolso a participante` ni obligación en `DEU · Compartida`, y con selección o alta/asociación automática del `Participante` (`MOV-017`, `MOV-018`)—, consulta de uso (`MOV-017`) y atomicidad (`MOV-010`).
- **Dependencias de otros dominios:** **Clasificación** (`CLA`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`) mediante `Classification.GetHierarchy` para vigencia de `Subcategoría` y aplicabilidad de `Detalle`; **Planificación** (`PLA`, `PLA-001`, `PLA-002`) mediante `Planning.GetBudgetItem` para elegibilidad y vigencia de `Partida` según la operación sobre el `Agrupador` (`MOV-017`, `PLA-002`); **Préstamos y Deudas** (`DEU`, `DEU-004`, `DEU-007`..`DEU-010`, `DEU-012`) mediante `Debts.ManageObligation` para incompatibilidades de `Partida` (`DEU-004`) y protección histórica sobre obligaciones `DEU · Compartida` (incluidos registros con hechos históricos `Activo` o `Anulado`, `DEU-008`, `DEU-009`) al anular un `Agrupador`, y `Debts.PositionsAtDate` exclusivamente para resultados y saldos vivos delegados (`DEU-007`, `DEU-010`) —mientras que el vínculo opcional al alta con `DEU · Interna` de origen `Gasto` `A reponer` en `Aportación a gasto` voluntaria se valida y refleja vía `Movements.Register` → `Debts.RegisterInternalRepayment`, sin pasar por `Debts.RegisterSharedSettlement`—; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`) mediante `SharedExpenses.AllocateShares` para resultados delegados y `SharedExpenses.CloseAndReopenCase` para cierre/reapertura en cascada; **Gastos** (`GAS`, `GAS-002`) mediante `Expenses.NetByClassification` para totales derivados compatibles. *(La gestión propia del `Agrupador` queda fuera de `CIC-011`; las operaciones económicas contextuales delegadas en `Movements.Register` aplican sus validaciones propias.)* *Reutilización interna:* `Movements.Register` (para el alta contextual de `Aportación a gasto` voluntaria en `Agrupador Normal`), `Movements.Query` (incluida la verificación histórica de movimientos `Activo` y `Anulado` al anular un `Agrupador`, `MOV-017`) y `Movements.ManageParticipants`.
- **Requisitos asociados:** `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`.

### `Movements.ManageParticipants`

- **ID semántico estable y propósito:** `Movements.ManageParticipants` — Administrar el maestro auxiliar de `Participante`s, la asociación muchos-a-muchos `Agrupador`–`Participante` y su consulta de uso (`MOV-010`, `MOV-018`).
- **Entradas y resultado:** Recibe la operación y los datos del `Participante` o del vínculo `(Agrupador, Participante)`; devuelve el resultado, la consulta de uso o rechazo íntegro (`MOV-010`, `MOV-018`).
- **Validaciones locales:** Identidad estable, unicidad de `Nombre`, ciclo de vida sin borrado físico, elegibilidad de asociaciones, restricciones de retirada por actividad en `MOV` y consulta de uso conforme a `MOV-010`, `MOV-014`, `MOV-017` y `MOV-018`.
- **Dependencias de otros dominios:** **Préstamos y Deudas** (`DEU`, `DEU-008`, `DEU-009`, `DEU-012`) mediante `Debts.ManageObligation` para la protección histórica sobre obligaciones `DEU · Compartida` (incluidos registros con hechos históricos `Activo` o `Anulado`) antes de retirar una asociación `(Agrupador, Participante)` (`MOV-018`). *(Fuera de `CIC-011` y `CIC-022`.)* *Reutilización interna:* `Movements.Query` para verificar actividad histórica de movimientos (`Activo` y `Anulado`, `MOV-017`, `MOV-018`).
- **Requisitos asociados:** `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`.

## Propiedad de cálculos

- **Estado del `Movimiento` y sus transiciones:** `MOV-013`, `MOV-008`, `MOV-009`.
- **Importe derivado en vivo de un padre `Split`:** derivación en vivo a partir de sus hijos (`MOV-002`).
- **Detección de posibles duplicados:** `Movements.DetectPossibleDuplicate` (`MOV-011`).
- **Fecha de última actividad:** `Movements.LastActivity` (`MOV-016`), sin sustituir la fecha civil del sistema (`CIC-020`).
- **Totales compatibles de `Agrupador`:** derivación en vivo sin doble cómputo (`MOV-017`), consumiendo los resultados delegados de `Expenses.NetByClassification` (`GAS`), `SharedExpenses.AllocateShares` (`GAS-CMP`) y `Debts.PositionsAtDate` (`DEU`) cuando proceda.
- **No calcula posiciones bancarias ni `Liquidez`:** `Accounts.GetPosition` y `Accounts.GetLiquidity` (`CUE-006`).
- **No calcula gasto neto, coste común, reparto, obligaciones ni indicadores agregados:** `GAS` (`GAS-002`), `GAS-CMP` (`GAS-CMP-001`), `INV` (`INV-002`..`INV-006`), `DEU` (`DEU-007`), `PLA` (`PLA-004`), `NOM` (`NOM-006`..`NOM-009`), `INF` (`INF-003`, `INF-010`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** consume `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; provee `Movements.LastActivity` y la verificación de hechos en ciclo para `Cycles.CloseAndOpen` y `Cycles.ValidateCycle` (`CIC-003`, `CIC-011`, `CIC-014`, `CIC-017`, `CIC-020`..`CIC-022`, `MOV-002`, `MOV-008`, `MOV-009`, `MOV-016`, `MOV-017`). Los cambios organizativos en `Agrupador`es y `Participante`s no marcan ciclos validados (`CIC-011`).
- **Cuentas (`CUE`):** consume `Accounts.GetAccount` para validar cuentas implicadas y fecha de apertura (`MOV-007`, `CUE-002`..`CUE-005`, `CUE-008`); provee movimientos computables y dependencias activas para `CUE` (`CUE-005`, `CUE-006`, `CUE-008`, `CUE-009`).
- **Clasificación (`CLA`):** `Subcategoría` y `Detalle` en `Gasto`, heredados en `Agrupador` y derivados; provee consulta de uso y verificación de incompatibilidad al reorganizar `Subcategoría`s o cambiar `Requiere Detalle` (`CLA-001`, `CLA-003`..`CLA-007`, `MOV-003`, `MOV-017`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** reconocimiento, gasto neto, devoluciones, financiación coordinada y reparto sobre `Agrupador Compartido` (`GAS-001`..`GAS-003`, `GAS-005`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007`, `MOV-006`, `MOV-017`, `MOV-018`).
- **Ingresos (`ING`) y Transferencias (`TRA`):** reglas económicas y operativas propias sobre la mecánica común (`ING-001`, `TRA-001`, `MOV-006`).
- **Inversiones (`INV`):** operaciones de inversión/recuperación sobre `Cartera de inversión` y `Activo` (`INV-001`, `INV-002`, `INV-006`, `INV-007`, `MOV-003`, `MOV-006`).
- **Préstamos y Deudas (`DEU`):** obligaciones `Externa`, `Interna` y `Compartida` (incluida su creación y sincronización automática ante compras reales de participantes sin cuota asignada en `Agrupador Compartido`, `DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-007`), cuotas, amortizaciones, reposiciones, reembolsos y liquidaciones de `DEU · Compartida`, además de la validación/reflejo del vínculo opcional al alta con `DEU · Interna` de origen `Gasto` `A reponer` desde una `Aportación a gasto` voluntaria en `Agrupador Normal` (que no genera obligación en `DEU · Compartida`), sin introducir nodos `DEU` en `Movimientos` (`DEU-001`, `DEU-003`..`DEU-012`, `MOV-001`, `MOV-006`, `MOV-012`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Planificación (`PLA`):** consulta de `Partida` (`Planning.GetBudgetItem`, `PLA-001`, `PLA-002`) en `Gasto` y `Agrupador`, generación/anulación de pendientes y exclusividad de destino (`PLA-001`, `PLA-002`, `PLA-004`, `PLA-006`, `PLA-009`, `PLA-010`, `PLA-012`, `MOV-003`, `MOV-013`, `MOV-014`, `MOV-017`).
- **Nómina (`NOM`):** asociación bancaria 1:1 de paga con `Ingreso` (`NOM-005`, `NOM-007`, `MOV-006`, `MOV-009`).
- **Informes (`INF`):** consumo en vivo de movimientos, relaciones, `Agrupador`es, `Participante`s, marca `Pendiente de revisar` y última actividad (`INF-001`, `INF-003`, `INF-009`, `INF-012`, `INF-014`, `MOV-012`, `MOV-015`..`MOV-018`).

## Invariantes (por referencia)

- Naturaleza, identidad estable, fecha civil, importe y estructura común: `MOV-001`..`MOV-005`.
- Catálogo cerrado, exclusión del gasto general y matriz de vínculos: `MOV-006`.
- Coherencia con apertura de cuentas: `MOV-007`.
- Anulación lógica, corrección y atomicidad: `MOV-008`..`MOV-010`.
- Advertencia de posibles duplicados y presentación: `MOV-011`, `MOV-012`.
- Estados, relaciones de origen y pertenencia, marca `Pendiente de revisar` y última actividad: `MOV-013`..`MOV-016`.
- `Agrupador`es (`Normal` y `Compartido`) y maestro auxiliar de `Participante`s: `MOV-017`, `MOV-018`.
