# Dominio: Informes

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Requisitos cubiertos:** `INF-001`..`INF-013` (`13` requisitos vigentes).

## Propósito

Componer en vivo los informes, vistas, consultas dinámicas y métricas agregadas propias de seguimiento financiero del producto —resúmenes de ciclo y periodo por año financiado, flujo de caja en doble perímetro, meses de cobertura del colchón financiero, resumen de posiciones, vista transversal de pendientes, seguimiento de Comida y seguimiento de Inversiones— reutilizando exclusivamente los cálculos propietarios de los demás dominios sin duplicar reglas ni persistir instantáneas (`INF-003`, `INF-009`). Los resúmenes diferencian gasto registrado, gasto histórico conocido y sugerencias de previsión, usando los cálculos canónicos de `GAS` y `PLA` (`INF-001`, `INF-002`).

## Entidades y conceptos del dominio

- **Informe de ciclo o periodo:** composición en vivo sobre hechos `Activo`s sin instantáneas persistidas (`INF-003`).
- **Cobertura simplificada:** calificación explícita de cobertura y ausencia (`INF-001`, `CUE-010`).
- **Gasto histórico conocido y previsión sugerida:** magnitudes de `GAS-005` y `PLA-014`, distintas del gasto registrado (`GAS-002`, `INF-001`, `INF-002`).
- **Ejes y magnitudes diferenciadas:** separación semántica y aditividad aplicable (`INF-002`, `INF-004`).
- **Año financiado:** agrupación de ciclos por `Mes financiado` con sus excepciones de año natural (`INF-005`, `CIC-015`, `NOM-009`).
- **Flujo de caja:** variación neta de efectivo en doble perímetro (`INF-011`).
- **Meses de cobertura:** indicador de colchón financiero de la situación actual (`INF-010`).
- **Resumen de posiciones:** perspectivas actuales no acumulables sobre cuentas ordinarias `Activa`s (`INF-012`).
- **Vista transversal de pendientes:** agrupación viva en cuatro bloques funcionales (`INF-008`).
- **Consulta dinámica:** combinación en vivo de filtros, periodos y agrupaciones compatibles (`INF-013`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/informes.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Reports.CycleAndPeriodSummary` | Consultar resumen de ciclo y periodo | Composición en vivo de magnitudes compatibles por ciclo, periodo o año financiado con cobertura simplificada; distingue gasto registrado, histórico conocido y previsión sugerida | `INF-001`..`INF-005`, `INF-009` |
| `Reports.CashFlow` | Consultar flujo de caja | Cálculo en vivo de la variación neta de efectivo en perímetro global y por `Cuenta` `Efectivo` | `INF-001`..`INF-005`, `INF-009`, `INF-011` |
| `Reports.CoverageMonths` | Calcular meses de cobertura | Indicador vivo del colchón financiero en la situación actual a partir de `CUE` y `PLA` | `INF-009`, `INF-010` |
| `Reports.PositionsSummary` | Consultar resumen de posiciones | Perspectivas actuales en vivo de cuentas ordinarias `Activa`s sin doble cómputo | `INF-003`, `INF-004`, `INF-009`, `INF-012` |
| `Reports.PendingOverview` | Consultar vista transversal de pendientes | Reunión en vivo de los cuatro bloques de elementos pendientes sin persistencia derivada | `INF-003`, `INF-008`, `INF-009` |
| `Reports.FoodTrackingView` | Consultar seguimiento de Comida | Integración viva del ciclo sobre la `Cuenta` de Comida reutilizando `PLA`, `CUE`, `CIC` y `DEU` | `INF-003`, `INF-006`, `INF-009` |
| `Reports.InvestmentsView` | Consultar seguimiento de Inversiones | Integración viva por fecha de carteras, posiciones, métricas y accesos contextuales de `INV` | `INF-003`, `INF-007`, `INF-009` |
| `Reports.DynamicQuery` | Ejecutar consulta dinámica | Composición en vivo de filtros, periodos y agrupaciones compatibles sobre dimensiones vigentes | `INF-001`..`INF-005`, `INF-009`, `INF-013` |

### `Reports.CycleAndPeriodSummary`

- **ID semántico estable y propósito:** `Reports.CycleAndPeriodSummary` — Componer en vivo el resumen financiero de un ciclo o periodo agregado (`INF-001`..`INF-005`, `INF-009`).
- **Entradas y resultado:** Recibe el ámbito temporal y las vistas solicitadas; devuelve en vivo los agregados compatibles con su calificación de cobertura o ausencia (`INF-001`..`INF-005`, `INF-009`).
- **Validaciones locales:** Compatibilidad de ejes y aditividad (`INF-002`, `INF-004`), ejecución en vivo (`INF-003`), criterio de año financiado (`INF-005`), cobertura simplificada (`INF-001`) y reutilización sin duplicación (`INF-009`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `CIC-020`, `Cycles.ResolveCycle`, `Cycles.CycleTimeline`), **Cuentas** (`CUE`, `CUE-006`, `CUE-010`, `Accounts.GetPosition`, `Accounts.GetLiquidity`), **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `Movements.Query`), **Gastos** (`GAS`, `GAS-002`, `GAS-005`, `Expenses.NetByClassification`, `Expenses.ManageHistoricalExpense`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `SharedExpenses.AllocateShares`), **Ingresos** (`ING`, `ING-001`), **Inversiones** (`INV`, `INV-003`, `INV-006`, `Investments.PortfolioPositionAtDate`), **Préstamos y Deudas** (`DEU`, `DEU-006`, `DEU-010`, `Debts.PositionsAtDate`), **Clasificación** (`CLA`, `CLA-001`, `CLA-007`, `Classification.GetHierarchy`), **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-004`, `PLA-006`..`PLA-014`, `Planning.GetBudgetItem`, `Planning.GetCyclePlan`, `Planning.BudgetItemConsumption`, `Planning.FundingExecution`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`, `Planning.EstimateExpenseForecast`) y **Nómina** (`NOM`, `NOM-008`, `NOM-009`, `Payroll.NetAndDerived`, `Payroll.AnnualTaxSummary`). *Reutilización interna:* `Reports.CashFlow` (`INF-002`, `INF-011`).
- **Requisitos asociados:** `INF-001`..`INF-005`, `INF-009`.

### `Reports.CashFlow`

- **ID semántico estable y propósito:** `Reports.CashFlow` — Calcular en vivo la variación neta de efectivo (`flujo de caja`) en perímetro global y por `Cuenta` `Efectivo` (`INF-001`..`INF-005`, `INF-009`, `INF-011`).
- **Entradas y resultado:** Recibe el periodo y el perímetro solicitado; devuelve la variación neta en vivo con su cobertura y contraste aplicable (`INF-001`..`INF-005`, `INF-011`).
- **Validaciones locales:** Perímetro y exclusiones (`INF-002`, `INF-011`), ejecución en vivo (`INF-003`), aditividad (`INF-004`), año financiado y cobertura (`INF-001`, `INF-005`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `Cycles.ResolveCycle`), **Cuentas** (`CUE`, `CUE-002`, `CUE-003`, `CUE-008`, `Accounts.GetAccount`) y **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-017`, `Movements.Query`), aplicando las reglas normativas de los tipos y subtipos de hecho de tesorería consultados vía `Movements.Query` (`TRA-001`, `INV-001`, `ING-001`, `DEU-006`, `DEU-011`, `DEU-012`) (`INF-002`, `INF-009`, `INF-011`). *(No depende de `Expenses.NetByClassification` ni de posiciones de deuda de `DEU`.)*
- **Requisitos asociados:** `INF-001`..`INF-005`, `INF-009`, `INF-011`.

### `Reports.CoverageMonths`

- **ID semántico estable y propósito:** `Reports.CoverageMonths` — Calcular en vivo los `Meses de cobertura` del colchón financiero para la situación actual reutilizando `CUE` y `PLA` (`INF-009`, `INF-010`).
- **Entradas y resultado:** Recibe la solicitud de cálculo de la situación actual; devuelve el indicador `Meses de cobertura` o `No disponible` (`INF-010`, `CUE-010`).
- **Validaciones locales:** Alcance limitado a la situación actual y criterios de cálculo y disponibilidad conforme a `INF-010` y `CUE-010`.
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-006`, `CUE-010`, `Accounts.GetLiquidity`) para la magnitud `Liquidez` vigente; **Ciclos** (`CIC`, `CIC-006`, `CIC-020`, `Cycles.ResolveCycle`) para el ciclo abierto en curso; **Planificación** (`PLA`, `PLA-006`, `PLA-008`, `PLA-013`, `Planning.GetCyclePlan`) para consultar en solo lectura el `Importe esencial mensual` del plan de ciclo en curso.
- **Requisitos asociados:** `INF-009`, `INF-010`.

### `Reports.PositionsSummary`

- **ID semántico estable y propósito:** `Reports.PositionsSummary` — Componer en vivo el resumen de posiciones actuales de cuentas ordinarias `Activa`s bajo perspectivas no acumulables (`INF-003`, `INF-004`, `INF-009`, `INF-012`).
- **Entradas y resultado:** Recibe la perspectiva de agrupación solicitada; devuelve en vivo las posiciones agrupadas con su calificación de disponibilidad o completitud (`INF-003`, `INF-004`, `INF-012`).
- **Validaciones locales:** Ejecución en vivo (`INF-003`), no aditividad entre ciclos (`INF-004`) y reglas de perspectiva, aplicabilidad y distinción de atributos conforme a `INF-012`.
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-001`..`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`) e **Inversiones** (`INV`, `INV-003`, `INV-006`, integradas vía `Accounts.GetPosition` según `INF-009`).
- **Requisitos asociados:** `INF-003`, `INF-004`, `INF-009`, `INF-012`.

### `Reports.PendingOverview`

- **ID semántico estable y propósito:** `Reports.PendingOverview` — Reunir en vivo la vista transversal de elementos pendientes en cuatro bloques funcionales (`INF-003`, `INF-008`, `INF-009`).
- **Entradas y resultado:** Recibe la solicitud de consulta; devuelve en vivo los cuatro bloques diferenciados con su calificación de disponibilidad conforme a `INF-008` y `CUE-010`.
- **Validaciones locales:** Delimitación de bloques, exclusiones, no duplicidad, tratamiento de ausencias y ejecución en vivo conforme a `INF-003`, `INF-008` y `CUE-010`.
- **Dependencias de otros dominios:** **Préstamos y Deudas** (`DEU`, `DEU-007`, `DEU-009`, `DEU-010`, `DEU-012`, `Debts.PositionsAtDate`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-003`, `SharedExpenses.AllocateShares`), **Movimientos** (`MOV`, `MOV-013`, `MOV-015`, `MOV-017`, `Movements.Query`), **Planificación** (`PLA`, `PLA-008`, `PLA-009`, `Planning.GetCyclePlan` —para la lectura del estado del plan de ciclo y la exclusión de planificaciones en borrador conforme a `INF-008`, `PLA-008`, `PLA-009`—) y **Gastos** (`GAS`, `GAS-004`).
- **Requisitos asociados:** `INF-003`, `INF-008`, `INF-009`.

### `Reports.FoodTrackingView`

- **ID semántico estable y propósito:** `Reports.FoodTrackingView` — Componer en vivo la vista de seguimiento de Comida para un ciclo sobre una `Cuenta` ordinaria de `Efectivo` (`INF-003`, `INF-006`, `INF-009`).
- **Entradas y resultado:** Recibe el ciclo y la `Cuenta` de Comida; devuelve la vista integrada del ciclo y los accesos contextuales conforme a `INF-006`.
- **Validaciones locales:** Composición en vivo para un único ciclo, separación de magnitudes y reutilización sin duplicación (`INF-003`, `INF-006`, `INF-009`).
- **Dependencias de otros dominios:** **Planificación** (`PLA`, `PLA-009`, `PLA-010`, `PLA-012`, `Planning.FundingExecution`, `Planning.FoodBudgetTracking`), **Cuentas** (`CUE`, `CUE-001`, `CUE-003`, `CUE-006`, `CUE-010`, `Accounts.GetAccount`, `Accounts.GetPosition`), **Ciclos** (`CIC`, `CIC-016`, `CIC-020`, `Cycles.CycleTimeline`), **Préstamos y Deudas** (`DEU`, `DEU-010`..`DEU-012`, `Debts.PositionsAtDate`), **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `Movements.Query`), **Gastos** (`GAS`, `GAS-002`, `Expenses.NetByClassification`), **Transferencias** (`TRA`, `TRA-001`) y **Clasificación** (`CLA`, `CLA-001`, `Classification.GetHierarchy`).
- **Requisitos asociados:** `INF-003`, `INF-006`, `INF-009`.

### `Reports.InvestmentsView`

- **ID semántico estable y propósito:** `Reports.InvestmentsView` — Componer en vivo la vista de seguimiento de Inversiones a fecha consultada reutilizando `INV` (`INF-003`, `INF-007`, `INF-009`).
- **Entradas y resultado:** Recibe la fecha consultada y el ámbito opcional; devuelve la vista integrada y accesos contextuales conforme a `INF-007`.
- **Validaciones locales:** Ejecución en vivo, preservación de estados y completitud de `INV` y reutilización sin duplicación (`INF-003`, `INF-007`, `INF-009`).
- **Dependencias de otros dominios:** **Inversiones** (`INV`, `INV-001`..`INV-007`, `Investments.AssetValuationAtDate`, `Investments.Result`, `Investments.PortfolioPositionAtDate`), **Cuentas** (`CUE`, `CUE-003`, `CUE-010`, `Accounts.GetAccount`), **Movimientos** (`MOV`, `MOV-013`, `Movements.Query`) y **Ciclos** (`CIC`, `CIC-013`, `CIC-020`, `Cycles.ResolveCycle`).
- **Requisitos asociados:** `INF-003`, `INF-007`, `INF-009`.

### `Reports.DynamicQuery`

- **ID semántico estable y propósito:** `Reports.DynamicQuery` — Ejecutar en vivo consultas dinámicas combinando filtros, periodos y agrupaciones compatibles (`INF-001`..`INF-005`, `INF-009`, `INF-013`).
- **Entradas y resultado:** Recibe filtros, ámbito temporal y ejes de agrupación; devuelve agregados o vistas relacionales compatibles con su calificación de cobertura, o rechazo íntegro (`INF-001`..`INF-005`, `INF-013`).
- **Validaciones locales:** Compatibilidad semántica y temporal, cobertura, ejecución en vivo y límites de alcance conforme a `INF-001`..`INF-005`, `INF-009`, `INF-013` y `CUE-010`.
- **Dependencias de otros dominios:** Consume selectivamente según la consulta a **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `CIC-020`, `Cycles.ResolveCycle`, `Cycles.CycleTimeline`), **Cuentas** (`CUE`, `CUE-001`..`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`), **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `MOV-018`, `Movements.Query`, `Movements.LastActivity`), **Gastos** (`GAS`, `GAS-002`, `GAS-005`, `Expenses.NetByClassification`, `Expenses.ManageHistoricalExpense`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `SharedExpenses.AllocateShares`), **Ingresos** (`ING`, `ING-001`), **Transferencias** (`TRA`, `TRA-001`), **Inversiones** (`INV`, `INV-006`, `INV-007`, `Investments.AssetValuationAtDate`, `Investments.Result`, `Investments.PortfolioPositionAtDate`), **Préstamos y Deudas** (`DEU`, `DEU-004`, `DEU-010`..`DEU-012`, `Debts.PositionsAtDate`), **Clasificación** (`CLA`, `CLA-001`, `CLA-007`, `Classification.GetHierarchy`), **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-004`, `PLA-006`..`PLA-014`, `Planning.GetBudgetItem`, `Planning.GetCyclePlan`, `Planning.BudgetItemConsumption`, `Planning.FundingExecution`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`, `Planning.EstimateExpenseForecast`) y **Nómina** (`NOM`, `NOM-008`, `NOM-009`, `Payroll.NetAndDerived`, `Payroll.AnnualTaxSummary`). *Reutilización interna:* `Reports.CashFlow` (`INF-011`).
- **Requisitos asociados:** `INF-001`..`INF-005`, `INF-009`, `INF-013`.

## Propiedad de cálculos

- **Composición en vivo de informes, resúmenes de periodo y consultas dinámicas compatibles:** `Reports.CycleAndPeriodSummary` y `Reports.DynamicQuery` (`INF-001`..`INF-005`, `INF-009`, `INF-013`), distinguiendo gasto registrado (`Expenses.NetByClassification`, `GAS-002`), histórico conocido (`Expenses.ManageHistoricalExpense`, `GAS-005`) y previsión sugerida (`Planning.EstimateExpenseForecast`, `PLA-014`).
- **Flujo de caja (perímetro global y por `Cuenta` `Efectivo`):** `Reports.CashFlow` (`INF-011`).
- **Meses de cobertura del colchón financiero:** `Reports.CoverageMonths` (`INF-010`).
- **No duplica cálculos propietarios (`INF-009`):** reutiliza exclusivamente capacidades de consulta/cálculo —sin invocar operaciones de modificación— de `CIC` (`Cycles.ResolveCycle`, `Cycles.CycleTimeline`), `CUE` (`Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`), `MOV` (`Movements.Query`, `Movements.LastActivity`), `GAS` (`Expenses.NetByClassification`, `Expenses.ManageHistoricalExpense`), `GAS-CMP` (`SharedExpenses.AllocateShares`), `ING` (`ING-001`), `TRA` (`TRA-001`), `INV` (`Investments.AssetValuationAtDate`, `Investments.Result`, `Investments.PortfolioPositionAtDate`), `DEU` (`Debts.PositionsAtDate`), `CLA` (`Classification.GetHierarchy`), `PLA` (`Planning.GetBudgetItem`, `Planning.GetCyclePlan`, `Planning.BudgetItemConsumption`, `Planning.FundingExecution`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`, `Planning.EstimateExpenseForecast`) y `NOM` (`Payroll.NetAndDerived`, `Payroll.AnnualTaxSummary`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** frontera inicial del seguimiento, ciclo abierto en curso, delimitación por fecha civil, `Mes financiado` y línea temporal (`CIC-006`, `CIC-013`, `CIC-015`..`CIC-017`, `CIC-020`, `INF-001`, `INF-005`, `INF-006`, `INF-007`, `INF-010`, `INF-011`).
- **Cuentas (`CUE`):** atributos, estado activo, exclusión de `Exterior`, posición en vivo, `Liquidez` y declaración de ausencias (`CUE-001`..`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`, `INF-004`, `INF-006`, `INF-007`, `INF-010`..`INF-012`).
- **Movimientos (`MOV`):** hechos elegibles, estado operativo, marca `Pendiente de revisar`, `Agrupador`es y `Participante`s (`MOV-006`, `MOV-013`, `MOV-015`, `MOV-017`, `MOV-018`, `INF-002`, `INF-003`, `INF-006`..`INF-008`, `INF-011`, `INF-013`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** gasto registrado y gasto neto (`GAS-002`), histórico conocido de `GASTO_HISTORICO` (`GAS-005`), financiación coordinada `GAS-004`, `coste común` y advertencia de reparto pendiente de ajustar (`GAS-CMP-001`, `GAS-CMP-003`, `INF-001`, `INF-002`, `INF-006`, `INF-008`, `INF-011`, `INF-013`).
- **Ingresos (`ING`) y Transferencias (`TRA`):** ingresos por `Subtipo`, resultado económico y traslados internos (`ING-001`, `TRA-001`, `INF-002`, `INF-006`, `INF-011`).
- **Inversiones (`INV`):** flujos de inversión/recuperación, existencia de posiciones, valoraciones manuales fechadas, capital neto aportado anterior, resultado económico, rentabilidad, agregación/completitud y catálogo de `Activos` (`INV-001`..`INV-007`, `INF-004`, `INF-007`, `INF-011`..`INF-013`).
- **Préstamos y Deudas (`DEU`):** amortizaciones extraordinarias, bloques separados por naturaleza (`Externa`, `Interna`, `Compartida`), situaciones derivadas y operativas contextuales (`DEU-004`, `DEU-006`, `DEU-007`, `DEU-009`..`DEU-012`, `INF-002`, `INF-006`, `INF-008`, `INF-011`, `INF-013`).
- **Clasificación (`CLA`):** estructura de clasificación (`Categoría`, `Subcategoría` y `Detalle` dependiente de `Categoría` y transversal a sus subcategorías, `CLA-001`, `CLA-003`, `CLA-007`, `INF-002`, `INF-006`, `INF-013`).
- **Planificación (`PLA`):** consulta del maestro de `Partida` (`Planning.GetBudgetItem`, `PLA-001`, `PLA-002`), consulta de planificación de ciclo y vista anual derivada (`Planning.GetCyclePlan`, `PLA-005`..`PLA-008`, `PLA-010`, `PLA-013`), consumo por `Partida` (`Planning.BudgetItemConsumption`, `PLA-004`), ejecución real de financiación presupuestaria (`Planning.FundingExecution`, `PLA-009`, `PLA-010`), márgenes (`Planning.PlanMargins`, `PLA-011`), transferencia pendiente de `PLA-009` (vía `Movements.Query`), seguimiento de Comida (`Planning.FoodBudgetTracking`, `PLA-012`) y estimaciones de gasto (`Planning.EstimateExpenseForecast`, `PLA-014`) (`INF-001`, `INF-002`, `INF-006`, `INF-008`, `INF-010`, `INF-013`).
- **Nómina (`NOM`):** magnitudes salariales y seguimiento fiscal anual en año natural (`NOM-008`, `NOM-009`, `INF-001`, `INF-005`, `INF-009`, `INF-013`).

## Invariantes (por referencia)

- Cobertura simplificada y declaración explícita de ausencias: `INF-001`, `CUE-010`.
- Magnitudes distintas, ejes de agregación y no duplicación entre `Split` y `Agrupador`: `INF-002`, `MOV-017`.
- Cálculo en vivo sin instantáneas persistidas ni validación propia de periodos: `INF-003`, `MOV-013`.
- Aditividad de flujos y no aditividad de saldos y posiciones entre ciclos: `INF-004`, `GAS-002`, `CUE-006`, `INV-006`.
- Año financiado para seguimiento financiero y año natural excepcional: `INF-005`, `CIC-015`, `NOM-009`.
- Vistas específicas de Comida, Inversiones y vista transversal de cuatro bloques pendientes: `INF-006`..`INF-008`.
- Principio transversal de reutilización sin duplicación de cálculos propietarios: `INF-009`.
- Meses de cobertura del colchón financiero, flujo de caja, resumen de posiciones y consultas dinámicas compatibles: `INF-010`..`INF-013`.
