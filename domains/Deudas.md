# Dominio: Préstamos y Deudas

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Naturalezas:** `Externa`, `Interna` y `Compartida` (fijas, inmutables y nunca mezcladas entre sí).
**Requisitos cubiertos:** `DEU-001`..`DEU-012` (`12` requisitos vigentes).

## Propósito

Gobernar las obligaciones de naturalezas `Externa`, `Interna` y `Compartida` sin crear un nuevo tipo base de `Movimiento`: estructura e identidad estable, condiciones y caducidad operativa, apertura y vínculos, validación de cuotas ordinarias y amortizaciones extraordinarias, cálculo único en vivo de saldos/pendientes/excesos/situaciones por fecha de corte, operativas contextuales (`Devolución de préstamo`, `Aportación a gasto` y `Reembolso a participante`), correcciones/anulaciones y protección de dependencias de cuentas.

## Entidades y conceptos del dominio

- **Obligación (`DEU`):** entidad con identidad estable e inmutable y naturaleza fija (`Externa`, `Interna` o `Compartida`) (`DEU-001`).
- **Deuda `Externa`:** pasivo financiero fuera del maestro de Cuentas (`DEU-001`..`DEU-004`, `DEU-009`).
- **Préstamo `Interno` (`DEU · Interna`):** obligación operativa automática entre cuentas propias con estado lógico (`Vigente` / `Anulado`) y caducidad operativa configurable (`DEU-001`..`DEU-004`, `DEU-009`).
- **Obligación `Compartida` (`DEU · Compartida`):** padre único por `Agrupador` `Compartido` e hijo único estable por `(Agrupador, Participante)` (`DEU-001`, `DEU-003`, `DEU-004`, `DEU-009`).
- **Cuota ordinaria y `Amortización extraordinaria`:** gastos asociados a `Deuda` `Externa` (`DEU-005`, `DEU-006`).
- **Operativas contextuales de `Transferencia`:** `Devolución de préstamo` (`DEU-011`), `Aportación a gasto` y `Reembolso a participante` (`DEU-012`).
- **Magnitudes derivadas en vivo por fecha de corte:** `Capital pendiente`, `Pendiente interno`, `Coste común(D)`, `Cuota(D)`, `Cobertura neta(D)`, `Importe a cobrar(D)`, `Importe a devolver(D)`, excesos sobrevenidos y situaciones derivadas (`DEU-007`, `DEU-009`, `DEU-010`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/deudas.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Debts.ManageObligation` | Gestionar obligación | Ciclo de vida, condiciones, apertura, vínculos, caducidad, reactivación y protecciones de obligaciones en las tres naturalezas | `DEU-001`..`DEU-004`, `DEU-008`, `DEU-009` |
| `Debts.ValidateInstallment` | Validar cuota ordinaria | Validar vinculación, desglose exacto, corrección y revalidación de capital en cuotas de `Deuda` `Externa` | `DEU-004`, `DEU-005`, `DEU-007`, `DEU-008` |
| `Debts.ValidateExtraordinaryAmortization` | Validar amortización extraordinaria | Validar vinculación, exclusiones, corrección y revalidación de capital en amortizaciones extraordinarias | `DEU-004`, `DEU-006`..`DEU-008` |
| `Debts.PositionsAtDate` | Consultar saldos y situaciones | Fuente única en vivo de saldos, pendientes, coberturas, excesos y situaciones derivadas por fecha de corte en tres bloques separados | `DEU-007`, `DEU-009`, `DEU-010` |
| `Debts.RegisterInternalRepayment` | Registrar devolución de préstamo | Gestionar el alta, corrección y anulación de `Devolución de préstamo` en `DEU · Interna` y validar/reflejar el vínculo opcional al alta de una `Aportación a gasto` (incluida la voluntaria en `Agrupador Normal`) con `DEU · Interna` de origen `Gasto` `A reponer` | `DEU-004`, `DEU-007`..`DEU-009`, `DEU-011`, `DEU-012` |
| `Debts.RegisterSharedSettlement` | Registrar liquidación compartida | Gestionar el alta, corrección y anulación de `Aportación a gasto` y `Reembolso a participante` | `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012` |
| `Debts.ValidateAccountDependencies` | Validar dependencias de cuentas | Comprobar si una obligación `DEU` bloquea la desactivación de una `Cuenta` en `CUE-008` | `DEU-009` |

### `Debts.ManageObligation`

- **ID semántico estable y propósito:** `Debts.ManageObligation` — Gobernar la creación (incluida la creación y sincronización automática de obligaciones `DEU · Compartida`, también para compras reales pagadas por participantes que todavía no tengan cuota asignada en el acuerdo, `DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-007`), edición, vínculos, condiciones, apertura, caducidad, estados, reactivación y protecciones —incluida la comprobación de actividad histórica con hechos `Activo` y `Anulado` en `DEU · Compartida` (`DEU-008`, `GAS-CMP-007`, `MOV-017`, `MOV-018`)— de obligaciones en las tres naturalezas (`DEU-001`..`DEU-004`, `DEU-008`, `DEU-009`).
- **Entradas y resultado:** Recibe la naturaleza y la acción sobre la obligación o su vínculo (o el evento de sincronización automática o comprobación de actividad histórica de `DEU · Compartida`); devuelve la obligación actualizada con identidad estable (con advertencias aplicables) o rechazo íntegro (`DEU-001`..`DEU-004`, `DEU-008`, `DEU-009`).
- **Validaciones locales:** Identidad y naturaleza inmutables sin borrado físico (`DEU-001`), condiciones y caducidad (`DEU-002`), apertura y creación/sincronización automática de obligaciones compartidas (`DEU-003`, `GAS-CMP-001`, `GAS-CMP-007`), vínculos y exclusiones propias (`DEU-004`) y transiciones, protecciones (incluida la protección histórica frente a eliminación cuando existan hechos `Activo` o `Anulado`, `DEU-008`, `GAS-CMP-007`, `MOV-017`, `MOV-018`) y reglas de corrección/anulación (`DEU-008`, `DEU-009`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`) mediante `Movements.Query` para movimientos originales, estados (`Activo` y `Anulado`), `Agrupador`es y `Participante`s; **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-009`, `PLA-010`, `PLA-012`) mediante `Planning.GetBudgetItem` para asociación `Partida`–`Deuda` y efectos presupuestarios; **Gastos** (`GAS`, `GAS-001`, `GAS-003`, `GAS-005`) y **Transferencias** (`TRA`, `TRA-001`) para elegibilidad y coordinación de origen; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-007`) mediante `SharedExpenses.AllocateShares` para sincronización de hijos y coherencia al cierre en cascada; **Cuentas** (`CUE`, `CUE-008`, `CUE-010`) mediante `Accounts.GetAccount` para cuentas protegidas y tratamiento de ausencias; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-013`, `CIC-014`, `CIC-017`, `CIC-020`, `CIC-022`) mediante `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`. *Reutilización interna:* `Debts.PositionsAtDate` (`DEU-007`..`DEU-009`). *Invocada por:* **Movimientos** (`MOV`, `MOV-017`, `MOV-018`) mediante `Movements.ManageGroupers` y `Movements.ManageParticipants`, y **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`, `GAS-CMP-007`) mediante `SharedExpenses.AdjustAgreement` y `SharedExpenses.CloseAndReopenCase`.
- **Requisitos asociados:** `DEU-001`..`DEU-004`, `DEU-008`, `DEU-009`.

### `Debts.ValidateInstallment`

- **ID semántico estable y propósito:** `Debts.ValidateInstallment` — Validar las cuotas ordinarias de `Deuda` `Externa` (alta y corrección), su desglose y la preservación del capital pendiente (`DEU-004`, `DEU-005`, `DEU-007`, `DEU-008`).
- **Entradas y resultado:** Recibe el `Gasto` ordinario propio propuesto o en corrección con su `Partida` y desglose; devuelve la `Deuda` derivada y la validación íntegra o rechazo atómico (`DEU-005`, `DEU-008`).
- **Validaciones locales:** Elegibilidad de operación, exactitud del desglose y reglas de conservación en corrección (`DEU-004`, `DEU-005`, `DEU-008`).
- **Dependencias de otros dominios:** **Planificación** (`PLA`, `PLA-001`) mediante `Planning.GetBudgetItem` para la `Partida` imputada y la derivación de la `Deuda` `Externa` asociada (`DEU-004`, `DEU-005`); **Gastos** (`GAS`, `GAS-001`, `GAS-002`) para elegibilidad y cómputo del gasto; **Clasificación** (`CLA`, `CLA-001`) mediante `Classification.GetHierarchy` para obligatoriedad de `Subcategoría`; **Movimientos** (`MOV`, `MOV-009`, `MOV-010`) mediante `Movements.Query` para referencias de estado y atomicidad; **Ciclos** (`CIC`, `CIC-022`) mediante `Cycles.ValidateModificationWindow`. *Reutilización interna:* `Debts.PositionsAtDate` (`DEU-007`, `DEU-008`).
- **Requisitos asociados:** `DEU-004`, `DEU-005`, `DEU-007`, `DEU-008`.

### `Debts.ValidateExtraordinaryAmortization`

- **ID semántico estable y propósito:** `Debts.ValidateExtraordinaryAmortization` — Validar el alta y la corrección de una `Amortización extraordinaria` sobre `Deuda` `Externa` (`DEU-004`, `DEU-006`..`DEU-008`).
- **Entradas y resultado:** Recibe el `Gasto` de `Amortización extraordinaria` y su referencia de `Deuda` o `Partida`; devuelve la validación con la `Deuda` vinculada o rechazo íntegro (`DEU-006`, `DEU-008`).
- **Validaciones locales:** Reglas de vinculación, exclusiones propias y conservación en corrección (`DEU-004`, `DEU-006`, `DEU-008`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-001`..`GAS-003`, `GAS-005`), **Movimientos** (`MOV`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-017`) mediante `Movements.Query`, **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount`, **Clasificación** (`CLA`, `CLA-001`) mediante `Classification.GetHierarchy`, **Planificación** (`PLA`, `PLA-001`, `PLA-004`) mediante `Planning.GetBudgetItem` y **Ciclos** (`CIC`, `CIC-022`) mediante `Cycles.ValidateModificationWindow`. *Reutilización interna:* `Debts.PositionsAtDate` (`DEU-007`, `DEU-008`).
- **Requisitos asociados:** `DEU-004`, `DEU-006`..`DEU-008`.

### `Debts.PositionsAtDate`

- **ID semántico estable y propósito:** `Debts.PositionsAtDate` — Proveer la fuente única en vivo de saldos, pendientes, coberturas, excesos y situaciones derivadas por fecha de corte `D` en tres bloques estrictamente separados (`DEU-007`, `DEU-009`, `DEU-010`), incluidas las obligaciones `DEU · Compartida` creadas y sincronizadas automáticamente ante compras reales pagadas por participantes sin cuota asignada en el acuerdo (`DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-007`).
- **Entradas y resultado:** Recibe la naturaleza (o solicitud completa), el identificador opcional y la fecha de corte `D`; devuelve las magnitudes derivadas (o calificación explícita de ausencia), la situación derivada, el ciclo de origen y la navegación relacional no aditiva (`DEU-007`, `DEU-009`, `DEU-010`).
- **Validaciones locales:** Reglas de exactitud, corte temporal, no mezcla ni aditividad entre naturalezas o ciclos, y terminología de situaciones derivadas (`DEU-007`, `DEU-009`, `DEU-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`) mediante `Movements.Query` para hechos `Activo`s y relaciones; **Gastos** (`GAS`, `GAS-003`) para las reglas aplicables a devoluciones comerciales consultadas vía `Movements.Query`; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-005`) mediante `SharedExpenses.AllocateShares` para `Coste común(D)` y `Cuota(D)`; **Cuentas** (`CUE`, `CUE-006`, `CUE-010`) para corte y ausencias; **Ciclos** (`CIC`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle`. *Invocada por:* `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`, `Debts.RegisterInternalRepayment`, `Debts.RegisterSharedSettlement` y `Debts.ValidateAccountDependencies` (reutilización interna), **Movimientos** (`MOV`, `MOV-017`), **Gastos** (`GAS`, `GAS-002`, `GAS-003`, `GAS-005`), **Planificación** (`PLA`, `PLA-004`, `PLA-009`, `PLA-010`, `PLA-012`, `Planning.BudgetItemConsumption`, `Planning.FundingExecution`, `Planning.FoodBudgetTracking`) e **Informes** (`INF`, `INF-002`, `INF-004`, `INF-009`, `INF-010`, `INF-014`).
- **Requisitos asociados:** `DEU-007`, `DEU-009`, `DEU-010`.

### `Debts.RegisterInternalRepayment`

- **ID semántico estable y propósito:** `Debts.RegisterInternalRepayment` — Gestionar el alta de `Devolución de préstamo` sobre un préstamo interno `Vigente` en situación `Pendiente` (`DEU-011`), así como su corrección y anulación —válidas también si el préstamo ya quedó `Liquidado` (`DEU-008`)—, y validar y reflejar el vínculo opcional al alta de una `Aportación a gasto` (incluida la variante voluntaria en `Agrupador Normal` sin obligación en `DEU · Compartida`, `MOV-017`) con un préstamo interno `DEU · Interna` existente (`Vigente` y `Pendiente`, origen `Gasto` `A reponer`, `DEU-004`, `DEU-007`, `DEU-008`, `DEU-012`).
- **Entradas y resultado:** Recibe la obligación interna y la `Devolución de préstamo` (nueva o existente) con los datos de ejecución, o bien la `Aportación a gasto` vinculada a validar/corregir/anular junto con la referencia del `DEU · Interna` implicado; devuelve la devolución o la validación y reflejo del vínculo en `DEU · Interna`, o rechazo íntegro (`DEU-004`, `DEU-008`, `DEU-011`, `DEU-012`).
- **Validaciones locales:** Elegibilidad diferenciada entre alta (`DEU-011`) y corrección/anulación (`DEU-008`), elegibilidad e inmutabilidad del vínculo opcional al alta de una `Aportación a gasto` con un `DEU · Interna` existente (`Vigente` y `Pendiente`, origen `Gasto` `A reponer`, sin reclasificación retroactiva ni movimientos adicionales, `DEU-004`, `DEU-007`, `DEU-008`, `DEU-012`), fijación de cuentas y atributos permitidos, cota de importe y tolerancia ante exceso sobrevenido (`DEU-008`, `DEU-009`, `DEU-011`, `DEU-012`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`) mediante `Movements.Register`, `Movements.Correct` y `Movements.Annull` para mecánica común, atomicidad, corrección, anulación, relaciones e inmutabilidad y restricciones de `Agrupador`; **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount` para validar `Cuenta Origen` cuando proceda; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; **Planificación** (`PLA`, `PLA-004`, `PLA-012`) para efectos presupuestarios y restauración de recursos de Comida. *Reutilización interna:* `Debts.PositionsAtDate` (`DEU-007`, `DEU-009`). *Invocada por:* **Movimientos** (`MOV`, `MOV-014`, `MOV-017`) mediante `Movements.Register`, `Movements.Correct` y `Movements.Annull`, y `Debts.RegisterSharedSettlement` (reutilización interna) cuando una `Aportación a gasto` incluya el vínculo opcional a `DEU · Interna` (`DEU-004`, `DEU-008`, `DEU-012`).
- **Requisitos asociados:** `DEU-004`, `DEU-007`..`DEU-009`, `DEU-011`, `DEU-012`.

### `Debts.RegisterSharedSettlement`

- **ID semántico estable y propósito:** `Debts.RegisterSharedSettlement` — Gestionar el alta, la corrección y la anulación de `Aportación a gasto` y `Reembolso a participante` pertenecientes a `DEU · Compartida` (`DEU-004`, `DEU-008`, `DEU-012`). *(La `Aportación a gasto` voluntaria en `Agrupador Normal`, `MOV-017`, `GAS-002`, no genera obligación `DEU · Compartida` ni pasa por `Debts.RegisterSharedSettlement`; se tramita desde `MOV` mediante `Movements.Register`, invocando únicamente `Debts.RegisterInternalRepayment` cuando se informe el vínculo opcional al alta con un `DEU · Interna` existente de origen `Gasto` `A reponer`, `DEU-004`, `DEU-008`, `DEU-012`.)*
- **Entradas y resultado:** Recibe la obligación hija de `DEU · Compartida` (o liquidación compartida existente), la modalidad, los datos económicos y el vínculo opcional cuando proceda; devuelve la liquidación validada (con advertencia aplicable) o rechazo íntegro (`DEU-008`, `DEU-012`).
- **Validaciones locales:** Elegibilidad y restricciones de ambas modalidades en `DEU · Compartida`, vínculo opcional al alta con `DEU · Interna` existente de origen `Gasto` `A reponer` (reutilizando internamente `Debts.RegisterInternalRepayment` cuando la aportación compartida lleve dicho vínculo), advertencias aplicables, invariante de cobertura y tolerancia ante excesos o déficits sobrevenidos (`DEU-004`, `DEU-007`, `DEU-008`, `DEU-012`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`) mediante `Movements.Register`, `Movements.Correct` y `Movements.Annull`, **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount`, **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`), **Gastos** (`GAS`, `GAS-002`), **Planificación** (`PLA`, `PLA-012`) y **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`. *Reutilización interna:* `Debts.PositionsAtDate` (`DEU-007`, `DEU-009`) y `Debts.RegisterInternalRepayment` (`DEU-004`, `DEU-008`, `DEU-012`, cuando la aportación compartida lleve vínculo opcional a `DEU · Interna`).
- **Requisitos asociados:** `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012`.

### `Debts.ValidateAccountDependencies`

- **ID semántico estable y propósito:** `Debts.ValidateAccountDependencies` — Determinar si existen obligaciones `DEU` que bloqueen la desactivación de una `Cuenta` en `CUE-008` (`DEU-009`).
- **Entradas y resultado:** Recibe el identificador de la `Cuenta`; devuelve si está protegida por obligaciones `DEU` vigentes según las reglas aplicables (`DEU-009`).
- **Validaciones locales:** Criterios de bloqueo selectivo por naturaleza, estado lógico y situación derivada conforme a `DEU-009`.
- **Dependencias de otros dominios:** Ninguna adicional. *Reutilización interna:* `Debts.PositionsAtDate` (`DEU-007`, `DEU-009`). *Invocada por:* **Cuentas** (`CUE`, `CUE-008`) mediante `Accounts.SetStatus`.
- **Requisitos asociados:** `DEU-009`.

## Propiedad de cálculos

- **`Capital pendiente` (`Externa`), `Pendiente interno` y exceso sobrevenido (`Interna`), `Cobertura neta(D)`, `Importe a cobrar(D)`, `Importe a devolver(D)` y totales separados del padre (`Compartida`):** `Debts.PositionsAtDate` (`DEU-007`, `DEU-010`).
- **Situaciones derivadas en vivo de las tres naturalezas:** `Debts.PositionsAtDate` (`DEU-009`, `DEU-010`).
- **No calcula `Coste común` ni cuotas del reparto compartido:** consume `SharedExpenses.AllocateShares` (`GAS-CMP-001`).
- **No calcula gasto neto ni saldos bancarios:** `Expenses.NetByClassification` (`GAS-002`) y `Accounts.GetPosition` (`CUE-006`).
- **No duplica las reglas propias de `Agrupador` `Normal` ni de la `Aportación a gasto` voluntaria:** residen en `MOV` (`MOV-017`) y `GAS` (`GAS-002`) sin generar obligación en `DEU · Compartida`; `DEU` únicamente valida y refleja el vínculo opcional al alta con un `DEU · Interna` existente de origen `Gasto` `A reponer` (`DEU-004`, `DEU-007`, `DEU-008`, `DEU-012`).

## Relaciones con otros dominios

- **Movimientos (`MOV`):** hechos base (`Movements.Query`, `Movements.Register`, `Movements.Correct`, `Movements.Annull`), estados, relaciones de origen, atomicidad, `Agrupador`es y `Participante`s sin crear nodos intermedios `DEU` (`MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`). La `Aportación a gasto` voluntaria en `Agrupador Normal` reside en `MOV` sin obligación `DEU · Compartida`, interviniendo `DEU` solo para validar y reflejar su vínculo opcional al alta con un `DEU · Interna` existente de origen `Gasto` `A reponer` (`DEU-004`, `DEU-007`, `DEU-008`, `DEU-012`).
- **Cuentas (`CUE`):** elegibilidad y validación de cuentas (`Accounts.GetAccount`), impacto en posiciones (`Accounts.GetPosition`), tratamiento explícito de ausencias (`CUE-010`) y protección frente a desactivación (`Accounts.SetStatus`, `CUE-008`, `DEU-009`).
- **Ciclos (`CIC`):** ciclo actual (`Cycles.ResolveCycle`), ventana de modificación (`Cycles.ValidateModificationWindow`), marcado selectivo (`Cycles.MarkPending`) y caducidad derivada al cierre efectivo (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-013`, `CIC-014`, `CIC-017`, `CIC-020`, `CIC-022`).
- **Gastos (`GAS`):** gastos elegibles (`A reponer`, cuota ordinaria, `Amortización extraordinaria`), devoluciones comerciales (`GAS-003`), financiación asociada (`GAS-005`) y gasto neto (`GAS-002`).
- **Gastos compartidos (`GAS-CMP`):** consume `SharedExpenses.AllocateShares` para `Coste común(D)` y `Cuota(D)`, ejecuta la cascada de cierre (`GAS-CMP-004`) y asume la liquidación delegada del caso compartido con creación y sincronización automática de obligaciones `DEU · Compartida`, incluidas compras reales pagadas por participantes sin cuota asignada en el acuerdo (`DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-005`, `GAS-CMP-007`).
- **Transferencias (`TRA`):** casilla `Anticipo` (`TRA-001`) y las tres modalidades contextuales propias (`Devolución de préstamo`, `Aportación a gasto` de `DEU · Compartida` y `Reembolso a participante`).
- **Clasificación (`CLA`):** obligatoriedad de `Subcategoría` y `Detalle` heredado (`Classification.GetHierarchy`, `CLA-001`, `CLA-007`).
- **Planificación (`PLA`):** consulta de `Partida` (`Planning.GetBudgetItem`), asociación híbrida `Partida`–`Deuda` (`PLA-001`, `PLA-002`), consumo presupuestario (`PLA-004`) y efectos de `Interna`/`Aportación a gasto` en ejecución de financiación (`Planning.FundingExecution`, `PLA-009`, `PLA-010`) y Comida (`PLA-012`).
- **Ingresos (`ING`):** exclusión de `Devolución de préstamo` y `Aportación a gasto` (`ING-001`).
- **Informes (`INF`):** consumo en vivo de los tres bloques estrictamente separados sin suma entre naturalezas ni entre ciclos (`INF-002`, `INF-004`, `INF-009`, `INF-010`, `INF-012`, `INF-014`).

## Invariantes (por referencia)

- Naturalezas fijas sin mezcla, identidad estable y estructura sin nodos intermedios: `DEU-001`.
- Condiciones informativas y caducidad operativa: `DEU-002`.
- Apertura, importe inicial, fecha de inicio y ventana de alta: `DEU-003`.
- Vínculos de origen, exclusividad `Partida`–`Deuda` vs `Agrupador` y jerarquías no aditivas: `DEU-004`.
- Cuotas ordinarias y amortizaciones extraordinarias de deuda externa: `DEU-005`, `DEU-006`.
- Cálculo en vivo por fecha de corte y prohibición de mezcla temporal: `DEU-007`.
- Correcciones, anulaciones, excesos/coberturas negativas sobrevenidas y protecciones: `DEU-008`.
- Estados, situaciones derivadas, reactivaciones y protección de cuentas (`CUE-008`): `DEU-009`.
- Consultas en tres bloques estrictamente separados: `DEU-010`.
- Operativas contextuales (`Devolución de préstamo`, `Aportación a gasto`, `Reembolso a participante`): `DEU-011`, `DEU-012`.
