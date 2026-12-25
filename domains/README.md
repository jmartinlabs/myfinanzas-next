# Domain Map

Mapa de dominios funcionales de MyFinanzas Next. **No es normativo**: nombra responsabilidades, capacidades y propietarios de cálculos, y referencia requisitos; no reproduce reglas, fórmulas ni invariantes.

## Estado

Reconciliado con el catálogo normativo vigente en `main@723aaef9`: **12 dominios y 1 único subdominio (`GAS-CMP`)**, con **121 requisitos vigentes** (`requirements/README.md`) y **81 capacidades detalladas** distribuidas en los 13 documentos de dominio y subdominio:

- **Fase 1 (piloto aprobado):** [**Ciclos**](Ciclos.md) (`CIC`, 8 capacidades) y [**Cuentas**](Cuentas.md) (`CUE`, 7 capacidades).
- **Fase 2 (detallado):** los 11 dominios y subdominio restantes ([**Movimientos**](Movimientos.md), [**Gastos**](Gastos.md), [**Gastos compartidos**](GastosCompartidos.md), [**Ingresos**](Ingresos.md), [**Transferencias**](Transferencias.md), [**Inversiones**](Inversiones.md), [**Préstamos y Deudas**](Deudas.md), [**Clasificación**](Clasificacion.md), [**Planificación**](Planificacion.md), [**Nómina**](Nomina.md) e [**Informes**](Informes.md)) completados con **66 capacidades**, pendientes de revisión/validación antes de pasar a Fase 3 — Process Flows. Las capacidades no implican correspondencia 1:1 con requisitos.

## Dominios y subdominios

| Dominio / Subdominio | Estado | Responsabilidad | Capacidades | Cálculos propios | Relaciones | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| [**Ciclos**](Ciclos.md) (`CIC`) | Fase 1 (piloto aprobado) | Tiempo financiero y validación de ciclos: maestro único, primer ciclo, cierre y apertura conjunta (reutilizando `Cycles.ValidateCycle`), validación/revalidación e historial (incluida la declaración independiente de ciclo sin hechos `CIC-021`), marcado pendiente de revisión, resolución por fecha, ventana de modificación, línea temporal (solo lógica temporal) y parámetros globales | `Cycles.CreateCycle`, `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Cycles.MarkPending`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline`, `Cycles.ConfigureParameters` | Fecha de fin derivada, mes financiado, línea temporal (duración real y provisional, corte, días transcurridos/restantes e indicador de superación en `Cycles.CycleTimeline`), ciclo actual, asignación por fecha, ventana de modificación, estado de validación y declaración independiente de ciclo sin hechos (`CIC-021`, cubierta en `Cycles.ValidateCycle`) | `CUE`, `MOV`, `GAS`, `GAS-CMP`, `INV`, `DEU`, `CLA`, `PLA`, `NOM`, `INF` | `CIC-001`..`CIC-022` (22) |
| [**Cuentas**](Cuentas.md) (`CUE`) | Fase 1 (piloto aprobado) | Cuentas del producto, contraparte `Exterior`, naturalezas, atributos de control, catálogo auxiliar de `Entidad financiera`, apertura, consulta de datos/atributos sin posición, posición financiera única a cualquier fecha, `Liquidez` derivada en vivo y ciclo de vida | `Accounts.Create`, `Accounts.Update`, `Accounts.SetStatus`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`, `Accounts.ManageFinancialEntities` | Posición financiera de `Efectivo` a cualquier fecha (`Accounts.GetPosition`) y `Liquidez` derivada en vivo reutilizando `Accounts.GetPosition` (`Accounts.GetLiquidity`); la posición de `Cartera de inversión` se consume de `INV` | `CIC`, `MOV`, `GAS`, `ING`, `TRA`, `INV`, `DEU`, `PLA`, `INF` | `CUE-001`..`CUE-010` (10) |
| [**Movimientos**](Movimientos.md) (`MOV`) | Fase 2 (detallado) | Mecánica común del hecho financiero: identidad, fecha e importe, estructura común, catálogo cerrado de tipos y subtipos, estados, confirmación de pendientes (`Cuenta Origen` si procede y fecha bancaria real), relaciones de origen, corrección, anulación lógica, atomicidad, duplicados, marca `Pendiente de revisar`, consulta de hechos y catálogo, última actividad, `Agrupador`es (`Normal` y `Compartido`, incluida `Aportación a gasto` voluntaria en `Normal`) y maestro auxiliar de `Participantes` | `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Movements.Confirm`, `Movements.DetectPossibleDuplicate`, `Movements.ToggleReviewFlag`, `Movements.Query`, `Movements.LastActivity`, `Movements.ManageGroupers`, `Movements.ManageParticipants` | Estado del `Movimiento` y transiciones, importe derivado en vivo de padre `Split`, detección de posibles duplicados, fecha de última actividad (`Movements.LastActivity`) y totales compatibles de `Agrupador` | `CIC`, `CUE`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`, `CLA`, `PLA`, `NOM`, `INF` | `MOV-001`..`MOV-018` (18) |
| [**Gastos**](Gastos.md) (`GAS`) | Fase 2 (detallado) | Estructura y reconocimiento del gasto (incluidas compras de terceros, `Split` y `Amortización extraordinaria`), fuente única del gasto neto, devoluciones de gasto y registro coordinado de gasto con financiación asociada | `Expenses.Recognize`, `Expenses.NetByClassification`, `Expenses.ReturnCapacity`, `Expenses.RegisterReturn`, `Expenses.RegisterWithFinancing` | Gasto neto (fórmula única por clasificación en ciclo real, `Expenses.NetByClassification`), importe devuelto y capacidad devuelta pendiente (`Expenses.ReturnCapacity`) | `CIC`, `CUE`, `MOV`, `GAS-CMP`, `ING`, `TRA`, `DEU`, `CLA`, `PLA`, `INF` | `GAS-001`..`GAS-003`, `GAS-005` (4) |
| ↳ [**Gastos compartidos**](GastosCompartidos.md) (`GAS-CMP`, subdominio de `GAS`) | Fase 2 (detallado) | Único subdominio vigente, dependiente de `GAS`: caso compartido sobre `Agrupador` `Compartido`, coste común, reparto mixto determinista y resto por asignar, devoluciones comerciales, ajuste del acuerdo y cierre/reapertura en cascada *(liquidación delegada en `DEU · Compartida`)* | `SharedExpenses.AllocateShares`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase` | Coste común, reparto mixto determinista al céntimo, `Importe asignado` y `Resto por asignar` (`SharedExpenses.AllocateShares`) | `CIC`, `CUE`, `MOV`, `GAS`, `DEU`, `CLA`, `PLA`, `INF` | `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007` (4) |
| [**Ingresos**](Ingresos.md) (`ING`) | Fase 2 (detallado) | Estructura, identificación funcional por subtipo, reconocimiento y efecto económico de los ingresos | `Income.Recognize` | — *(reconocimiento económico consumido por `NOM` e `INF`)* | `CUE`, `MOV`, `GAS`, `TRA`, `INV`, `DEU`, `CLA`, `PLA`, `NOM`, `INF` | `ING-001` (1) |
| [**Transferencias**](Transferencias.md) (`TRA`) | Fase 2 (detallado) | Estructura y efecto financiero de la transferencia ordinaria entre cuentas propias de `Efectivo` (incluida la elegibilidad de la casilla booleana `Anticipo`, cuyas reglas de obligación residen en `DEU`) | `Transfers.ExecuteOrdinary` | — *(traslado interno neutro; posiciones en `CUE` y flujo en `INF`)* | `CIC`, `CUE`, `MOV`, `GAS`, `ING`, `INV`, `DEU`, `CLA`, `PLA`, `INF` | `TRA-001` (1) |
| [**Inversiones**](Inversiones.md) (`INV`) | Fase 2 (detallado) | Operaciones de inversión y recuperación, derivación y existencia de posiciones, valoraciones manuales fechadas, capital neto aportado anterior, resultado económico, rentabilidad, agregación/completitud y catálogo auxiliar mínimo de `Activos` | `Investments.ValidateOperation`, `Investments.RecordValuation`, `Investments.SetPriorCapital`, `Investments.AssetValuationAtDate`, `Investments.Result`, `Investments.PortfolioPositionAtDate`, `Investments.ManageAssets` | Existencia y presencia de posiciones, valoración efectiva a fecha `D`, capital neto aportado anterior, resultado económico y rentabilidad simple por posición, agregación/completitud/subtotales `Parcial` y rentabilidad agregada, y catálogo auxiliar de `Activos` | `CIC`, `CUE`, `MOV`, `CLA`, `PLA`, `INF` | `INV-001`..`INV-007` (7) |
| [**Préstamos y Deudas**](Deudas.md) (`DEU`) | Fase 2 (detallado) | Obligaciones de naturalezas `Externa`, `Interna` y `Compartida` (incluida creación y sincronización automática ante compras de participantes sin cuota asignada), condiciones y caducidad operativa, apertura, vínculos de origen y `Partida`–`Deuda`, cuotas ordinarias, amortizaciones extraordinarias, saldos/pendientes/excesos por fecha, correcciones/anulaciones, situaciones derivadas, protección de cuentas y operativas contextuales (`Devolución de préstamo`, `Aportación a gasto` y `Reembolso a participante` de `DEU · Compartida`; vínculo opcional en `Aportación a gasto` voluntaria de `MOV`) | `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`, `Debts.PositionsAtDate`, `Debts.RegisterInternalRepayment`, `Debts.RegisterSharedSettlement`, `Debts.ValidateAccountDependencies` | `Capital pendiente` (`Externa`), `Pendiente interno` y exceso sobrevenido (`Interna`), `Cobertura neta(D)`, `Importe a cobrar(D)`, `Importe a devolver(D)` y totales separados del padre (`Compartida`), y situaciones derivadas en vivo (`Debts.PositionsAtDate`) | `CIC`, `CUE`, `MOV`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `CLA`, `PLA`, `INF` | `DEU-001`..`DEU-012` (12) |
| [**Clasificación**](Clasificacion.md) (`CLA`) | Fase 2 (detallado) | Organización exclusiva del gasto en `Categoría` → `Subcategoría` y tercer nivel opcional condicionado `Detalle`, reorganización en vivo, ciclo de vida sin borrado ni fusión y consulta de uso de `Detalle` | `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `Classification.GetHierarchy`, `Classification.ManageDetails` | — *(exclusivamente organizativa; gasto neto en `GAS` y agregaciones en `INF`)* | `CIC`, `MOV`, `GAS`, `GAS-CMP`, `DEU`, `PLA`, `INF` | `CLA-001`..`CLA-007` (7) |
| [**Planificación**](Planificacion.md) (`PLA`) | Fase 2 (detallado) | Maestro de `Partida`s presupuestarias (modelo D′) y su consulta reutilizable (`Planning.GetBudgetItem`), modalidades operativas, planificación de ciclo, previsiones y vista anual, generación de pendientes, exclusividad de destino, ejecución real de financiación (`Planning.FundingExecution`), márgenes, seguimiento presupuestario de Comida y borrador anticipado | `Planning.CreateBudgetItem`, `Planning.UpdateBudgetItem`, `Planning.SetBudgetItemStatus`, `Planning.GetBudgetItem`, `Planning.ManageCyclePlan`, `Planning.ConfirmPlan`, `Planning.ReopenDraft`, `Planning.BudgetItemConsumption`, `Planning.FundingExecution`, `Planning.SuggestAmount`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` | Consumo neto por `Partida` (`Planning.BudgetItemConsumption`), ejecución real de financiación presupuestaria (`Planning.FundingExecution`), seguimiento de previsiones, vista anual derivada y sugerencia `P/N` (`Planning.ManageCyclePlan`, `Planning.SuggestAmount`), márgenes de planificación (`Planning.PlanMargins`) e indicadores presupuestarios de Comida (`Planning.FoodBudgetTracking`) | `CIC`, `CUE`, `MOV`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `DEU`, `CLA`, `NOM`, `INF` | `PLA-001`..`PLA-013` (13) |
| [**Nómina**](Nomina.md) (`NOM`) | Fase 2 (detallado) | Estructura salarial y fiscal de pagas, separación entre mes salarial y ciclo bancario, asociación bancaria 1:1 con `Ingreso`, neto histórico y neto desde ingreso activo, derivados salariales y seguimiento fiscal anual | `Payroll.RegisterPayslip`, `Payroll.LinkIncome`, `Payroll.NetAndDerived`, `Payroll.AnnualTaxSummary` | Neto resuelto de paga, retención IRPF total, deducciones no IRPF y neto estructural (`Payroll.NetAndDerived`), y seguimiento fiscal anual por año natural con calificación `Parcial` (`Payroll.AnnualTaxSummary`) | `CIC`, `MOV`, `ING`, `PLA`, `INF` | `NOM-001`..`NOM-009` (9) |
| [**Informes**](Informes.md) (`INF`) | Fase 2 (detallado) | Composición en vivo de informes, vistas y seguimiento financiero (cobertura, ejes, aditividad, año financiado, Comida, Inversiones, vista transversal de pendientes, colchón, flujo de caja, resumen de posiciones y consultas dinámicas) | `Reports.CycleAndPeriodSummary`, `Reports.CashFlow`, `Reports.CoverageMonths`, `Reports.PositionsSummary`, `Reports.PendingOverview`, `Reports.FoodTrackingView`, `Reports.InvestmentsView`, `Reports.DynamicQuery` | Composición en vivo de informes, resúmenes de periodo y consultas dinámicas compatibles (`Reports.CycleAndPeriodSummary`, `Reports.DynamicQuery`), flujo de caja (`Reports.CashFlow`) y meses de cobertura (`Reports.CoverageMonths`) | `CIC`, `CUE`, `MOV`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`, `CLA`, `PLA`, `NOM` | `INF-001`..`INF-005`, `INF-007`..`INF-014` (13) |

Partida presupuestaria (`Partida`) es el nombre funcional del maestro de Planificación (`PLA-001`). En Cuentas (`CUE`), `Cuenta` es la entidad y `Saldo` designa exclusivamente la magnitud financiera (`CUE-001`, `CUE-006`).

## Propiedad de cálculos y responsabilidades

Cada cálculo o responsabilidad tiene un único dominio propietario; los consumidores lo reutilizan sin duplicarlo (`INF-010`):

- **`CIC`:** tiempo financiero, asignación por fecha, ventana de modificación, línea temporal, parámetros globales y validación de ciclos (`CIC-001`..`CIC-022`).
- **`CUE`:** posición financiera de `Efectivo`, `Liquidez` derivada en vivo y consumo delegado de `Cartera de inversión` (`CUE-006`).
- **`MOV`:** mecánica común de estados, importe derivado en vivo de padre `Split`, catálogo cerrado de tipos y subtipos, relaciones de origen, duplicados, última actividad, totales compatibles de `Agrupador` y maestro auxiliar de `Participantes` (`MOV-001`..`MOV-018`).
- **`GAS`:** gasto neto (fórmula única) y capacidad devuelta pendiente (`GAS-002`, `GAS-003`).
- **`GAS-CMP`:** coste común, reparto mixto determinista, `Importe asignado` y `Resto por asignar` (`GAS-CMP-001`, `GAS-CMP-005`, `GAS-CMP-007`).
- **`INV`:** existencia de posiciones, valoraciones, capital neto aportado anterior, resultado económico, rentabilidad, agregación/completitud y catálogo auxiliar mínimo de `Activos` (`INV-002`..`INV-007`).
- **`DEU`:** `Capital pendiente`, `Pendiente interno`, coberturas, excesos, situaciones derivadas y protección de dependencias de cuentas (`DEU-007`, `DEU-009`, `DEU-010`).
- **`CLA`:** organización exclusivamente clasificatoria del gasto, incluido `Detalle` condicionado por `Categoría` (`CLA-001`, `CLA-004`, `CLA-007`).
- **`PLA`:** consulta reutilizable del maestro de `Partida`s (`Planning.GetBudgetItem`, `PLA-001`, `PLA-002`), consumo por `Partida` (`PLA-004`), ejecución real de financiación presupuestaria (`Planning.FundingExecution`, `PLA-009`, `PLA-010`), seguimiento de previsiones, vista anual derivada y sugerencias `P/N` (`PLA-007`), márgenes (`PLA-011`) y seguimiento presupuestario de Comida (`PLA-012`).
- **`NOM`:** magnitudes salariales y fiscales (`NOM-006`..`NOM-009`).
- **`INF`:** composición en vivo de vistas, informes, flujo de caja, meses de cobertura y consultas dinámicas (`INF-001`..`INF-005`, `INF-007`..`INF-014`).

`ING` y `TRA` no poseen cálculos agregados propios (`ING-001`, `TRA-001`).

## Transversales

Según las tres categorías de [`METHODOLOGY.md`](../METHODOLOGY.md), sin crear `Shared` ni alojar reglas financieras fuera de su dominio propietario:

1. **Capacidades funcionales de un dominio (consumidas por otros):**
   - Delimitación temporal, ventana de modificación y validación/marcado de ciclos: `CIC` (`CIC-001`..`CIC-022`).
   - Posición financiera única a cualquier fecha y `Liquidez`: `CUE` (`CUE-006`).
   - Mecánica común de hechos financieros, `Agrupador`es y `Participantes`: `MOV` (`MOV-001`..`MOV-018`).
   - Gasto neto (fórmula única): `GAS` (`GAS-002`).
   - Valoración agregada y completitud de carteras de inversión: `INV` (`INV-006`).
   - Saldos, pendientes, excesos y protección de cuentas de obligaciones: `DEU` (`DEU-007`, `DEU-009`).
   - Jerarquía organizativa del gasto y `Detalle`: `CLA` (`CLA-001`, `CLA-007`).
   - Consumo por `Partida`, `Importe esencial mensual` y seguimiento presupuestario de Comida: `PLA` (`PLA-004`, `PLA-006`, `PLA-012`).
   - Magnitudes salariales y fiscales: `NOM` (`NOM-006`..`NOM-009`).
   - Composición de informes y vistas reutilizando cálculos propietarios: `INF` (`INF-010`).

2. **Capacidades genuinamente comunes, con dueño y uso real (convenciones compartidas referenciadas por requisito):**
   - Identidad estable e inmutable: `CIC-018`, `CUE-001`, `CUE-004`, `MOV-001`, `MOV-017`, `MOV-018`, `INV-007`, `DEU-001`, `CLA-002`, `PLA-001`, `PLA-002`, `PLA-006`, `NOM-001`.
   - Distinción explícita entre ausencia y cero real: `CUE-010`, `INF-001`.
   - Precisión monetaria sin redondeo silencioso: `CUE-007`, `MOV-002`.
   - Atomicidad y rechazo íntegro: `CIC-014`, `CIC-019`, `MOV-010`, `GAS-005`, `CLA-006`, `PLA-003`, `PLA-008`, `PLA-013`.
   - Ciclo de vida sin borrado físico: `CUE-008`, `MOV-008`, `CLA-005`, `PLA-002`, `DEU-009`.
   - Conservación histórica ante cambios de catálogo u organización: `CUE-008`, `CUE-009`, `CLA-004`, `MOV-017`, `MOV-018`, `INV-007`.
   - Protección frente a dependencias activas: `CUE-008`, `CLA-005`, `PLA-002`, `DEU-008`, `DEU-009`.
   - Reutilización sin duplicación de cálculos: `INF-010`.

3. **Responsabilidades técnicas (sin reglas financieras):**
   - Seguridad, autenticación, autorización, auditoría técnica, protección de datos y respaldo (a definir en el bloque de fundamentos de arquitectura).
   - Representación técnica de dinero y precisión decimal (`CUE-007`, `MOV-002`), fecha civil y zona horaria (`CIC-020`, `MOV-002`), transaccionalidad, errores e identificadores técnicos.

No se crea `Shared`. Ningún cálculo o regla financiera se aloja aquí.

## Fronteras cerradas

- **Validación de ciclos:** capacidad propia de **Ciclos** (`CIC-001`..`CIC-012`, `CIC-021`).
- **Subdominio único:** **Gastos compartidos** (`GAS-CMP`) es el único subdominio vigente, dependiente de `GAS`, sin maestro independiente; la liquidación de casos compartidos reside en `DEU · Compartida`.
- **Préstamos y Deudas (`DEU`):** unifica las naturalezas `Externa`, `Interna` y `Compartida` (`DEU-001`..`DEU-012`).
- **Catálogos auxiliares por dominio propietario:** `Entidad financiera` reside en `CUE` (`CUE-004`), `Agrupador`es y `Participantes` en `MOV` (`MOV-017`, `MOV-018`), `Activos` de inversión en `INV` (`INV-007`) y `Detalle` condicionado por `Categoría` en `CLA` (`CLA-007`).
- **Informes (`INF`):** dominio único de composición, vistas y seguimiento financiero (`INF-010`).

## Retiradas (#46, PR #48)

*Nota no normativa de trazabilidad. El historial íntegro permanece en Git y en [`requirements/README.md`](../requirements/README.md).*

- Se retira el dominio **`REF`** (`Referencias`; se elimina `domains/Referencias.md`): sus capacidades vigentes se distribuyeron entre `MOV` (`MOV-017`, `MOV-018`), `INV` (`INV-007`) y `CLA` (`CLA-007`).
- Se retira el subdominio **`TRA-ANT`** (`Anticipos`): el seguimiento de préstamos entre cuentas propias se unifica en `DEU · Interna` (`DEU-001`..`DEU-011`), distinto de la casilla booleana vigente **`Anticipo`** en transferencias ordinarias elegibles (`TRA-001`).
- Se retiran del catálogo vigente los requisitos `GAS-004`, `GAS-CMP-002`, `GAS-CMP-003`, `GAS-CMP-006` e `INF-006`, cuyas reglas vigentes o sustituciones constan en `requirements/README.md` y en los documentos de cada área.

## Cobertura

Los **121 requisitos vigentes** del catálogo (`12` dominios y `1` subdominio `GAS-CMP`) quedan referenciados por su dominio o subdominio propietario, y las **81 capacidades detalladas** quedan alineadas 1:1 con los 13 documentos: `CIC` (22 reqs / 8 caps), `CUE` (10 / 7), `MOV` (18 / 10), `GAS` (4 / 5), `GAS-CMP` (4 / 3), `ING` (1 / 1), `TRA` (1 / 1), `INV` (7 / 7), `DEU` (12 / 7), `CLA` (7 / 6), `PLA` (13 / 14), `NOM` (9 / 4) e `INF` (13 / 8). La comprobación mecánica de cobertura y referencias se ejecuta al cerrar cada fase; este documento no mantiene una matriz manual.
