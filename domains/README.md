# Domain Map

Mapa de dominios funcionales de MyFinanzas Next. **No es normativo**: nombra responsabilidades, capacidades y propietarios de cálculos, y referencia requisitos; no reproduce reglas, fórmulas ni invariantes.

## Estado

Reconciliado con el catálogo normativo vigente en `main@723aaef9`: **12 dominios y 1 único subdominio (`GAS-CMP`)**, con **121 requisitos activos** (`requirements/README.md`).

- **Fase 1 (piloto detallado):** [**Ciclos**](Ciclos.md) (`CIC`) y [**Cuentas**](Cuentas.md) (`CUE`) detallados para validación de formato y granularidad de capacidades.
- **Pendientes de Fase 2:** los otros 11 dominios y subdominio (`MOV`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`, `CLA`, `PLA`, `NOM`, `INF`), incluidos los borradores previos [`Clasificacion.md`](Clasificacion.md) y [`Planificacion.md`](Planificacion.md), que **no se modifican en Fase 1** y se reconciliarán y detallarán tras validar `CIC` y `CUE`. Sus capacidades listadas aquí son **candidatas** y no implican correspondencia 1:1 con requisitos.

## Dominios y subdominios

| Dominio / Subdominio | Estado | Responsabilidad | Capacidades | Cálculos propios | Relaciones | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| [**Ciclos**](Ciclos.md) (`CIC`) | Fase 1 (piloto) | Tiempo financiero y validación de ciclos: maestro único, primer ciclo, cierre y apertura conjunta (reutilizando `Cycles.ValidateCycle`), validación/revalidación e historial (incluida la declaración independiente de ciclo sin hechos `CIC-021`), marcado pendiente de revisión, resolución por fecha, ventana de modificación, línea temporal (solo lógica temporal) y parámetros globales | `Cycles.CreateCycle`, `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Cycles.MarkPending`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline`, `Cycles.ConfigureParameters` | Fecha de fin derivada, mes financiado, línea temporal (duración real y provisional, corte, días transcurridos/restantes e indicador de superación en `Cycles.CycleTimeline`), ciclo actual, asignación por fecha, ventana de modificación, estado de validación y declaración independiente de ciclo sin hechos (`CIC-021`, cubierta en `Cycles.ValidateCycle`) | `CUE`, `MOV`, `GAS`, `GAS-CMP`, `INV`, `DEU`, `CLA`, `PLA`, `NOM`, `INF` | `CIC-001`..`CIC-022` (22) |
| [**Cuentas**](Cuentas.md) (`CUE`) | Fase 1 (piloto) | Cuentas del producto, contraparte `Exterior`, naturalezas, atributos de control, catálogo auxiliar de `Entidad financiera`, apertura, consulta de datos/atributos sin posición, posición financiera única a cualquier fecha, `Liquidez` derivada en vivo y ciclo de vida | `Accounts.Create`, `Accounts.Update`, `Accounts.SetStatus`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`, `Accounts.ManageFinancialEntities` | Posición financiera de `Efectivo` a cualquier fecha (`Accounts.GetPosition`) y `Liquidez` derivada en vivo reutilizando `Accounts.GetPosition` (`Accounts.GetLiquidity`); la posición de `Cartera de inversión` se consume de `INV` | `CIC`, `MOV`, `GAS`, `ING`, `TRA`, `INV`, `DEU`, `PLA`, `INF` | `CUE-001`..`CUE-010` (10) |
| **Movimientos** (`MOV`) | Pendiente de Fase 2 | Mecánica común del hecho financiero: identidad, fecha e importe, estructura común, catálogo de tipos y subtipos, estados, relaciones de origen, corrección, anulación lógica, atomicidad, duplicados, marca `Pendiente de revisar`, última actividad, `Agrupador`es (`Normal` y `Compartido`) y maestro auxiliar de `Participantes` | `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Movements.Confirm`, `Movements.DetectPossibleDuplicate`, `Movements.ToggleReviewFlag`, `Movements.LastActivity`, `Movements.ManageGroupers`, `Movements.ManageParticipants` *(candidatas)* | Estados, detección de posibles duplicados y fecha de última actividad | `CIC`, `CUE`, `CLA`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`, `PLA`, `NOM`, `INF` | `MOV-001`..`MOV-018` (18) |
| **Gastos** (`GAS`) | Pendiente de Fase 2 | Estructura y reconocimiento del gasto (incluidas compras de terceros y `Split`), fuente única del gasto neto, devoluciones de gasto y registro coordinado de gasto con financiación asociada | `Expenses.NetByClassification`, `Expenses.ReturnCapacity`, `Expenses.RegisterReturn`, `Expenses.RegisterWithFinancing` *(candidatas)* | Gasto neto (fórmula única por clasificación en ciclo real) y capacidad devuelta pendiente | `MOV`, `CUE`, `CLA`, `CIC`, `GAS-CMP`, `TRA`, `DEU`, `PLA`, `INF` | `GAS-001`..`GAS-003`, `GAS-005` (4) |
| ↳ **Gastos compartidos** (`GAS-CMP`, subdominio de `GAS`) | Pendiente de Fase 2 | Único subdominio vigente, dependiente de `GAS`: caso compartido sobre `Agrupador` `Compartido`, coste común, reparto mixto determinista y resto por asignar, devoluciones comerciales, ajuste del acuerdo y cierre/reapertura en cascada *(liquidación delegada en `DEU · Compartida`)* | `SharedExpenses.AllocateShares`, `SharedExpenses.ApplyCommercialReturn`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase` *(candidatas)* | Coste común, reparto determinista al céntimo, `Importe asignado` y `Resto por asignar` | `GAS`, `MOV`, `CUE`, `CLA`, `CIC`, `DEU`, `PLA`, `INF` | `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007` (4) |
| **Ingresos** (`ING`) | Pendiente de Fase 2 | Estructura, identificación funcional por subtipo, reconocimiento y efecto económico de los ingresos | `Income.Recognize` *(candidata)* | — *(reconocimiento económico consumido por `NOM` e `INF`)* | `MOV`, `CUE`, `NOM`, `PLA`, `INF` | `ING-001` (1) |
| **Transferencias** (`TRA`) | Pendiente de Fase 2 | Estructura y efecto financiero de la transferencia ordinaria entre cuentas propias de `Efectivo` (incluida la elegibilidad de la casilla booleana `Anticipo`, cuyas reglas de obligación residen en `DEU`) | `Transfers.ExecuteOrdinary` *(candidata)* | — *(traslado interno; posiciones en `CUE` y flujo en `INF`)* | `MOV`, `CUE`, `GAS`, `DEU`, `PLA`, `INF` | `TRA-001` (1) |
| **Inversiones** (`INV`) | Pendiente de Fase 2 | Operaciones de inversión y recuperación, derivación y existencia de posiciones, valoraciones manuales fechadas, capital neto aportado anterior, resultado económico, rentabilidad, agregación/completitud y catálogo auxiliar mínimo de `Activos` | `Investments.RecordValuation`, `Investments.SetPriorCapital`, `Investments.AssetValuationAtDate`, `Investments.PortfolioPositionAtDate`, `Investments.Result`, `Investments.ManageAssets` *(candidatas)* | Existencia de posiciones, valoraciones, capital neto aportado, resultado económico, rentabilidad, posición agregada de cartera y completitud | `CUE`, `MOV`, `CIC`, `INF` | `INV-001`..`INV-007` (7) |
| **Préstamos y Deudas** (`DEU`) | Pendiente de Fase 2 | Obligaciones de naturalezas `Externa`, `Interna` y `Compartida`, condiciones y caducidad operativa, apertura, vínculos de origen y `Partida`–`Deuda`, cuotas ordinarias, amortizaciones extraordinarias, saldos/pendientes/excesos por fecha, correcciones/anulaciones, situaciones derivadas, protección de cuentas y operativas contextuales (`Devolución de préstamo`, `Aportación a gasto`, `Reembolso a participante`) | `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`, `Debts.PositionsAtDate`, `Debts.RegisterInternalRepayment`, `Debts.RegisterSharedSettlement`, `Debts.ValidateAccountDependencies` *(candidatas)* | Capital pendiente, pendientes internos, coberturas, excesos y situaciones derivadas en vivo a cualquier fecha | `MOV`, `CUE`, `CIC`, `GAS`, `GAS-CMP`, `TRA`, `CLA`, `PLA`, `INF` | `DEU-001`..`DEU-012` (12) |
| [**Clasificación**](Clasificacion.md) (`CLA`) *(borrador previo)* | Pendiente de Fase 2 | Organización exclusiva del gasto en `Categoría` → `Subcategoría` y tercer nivel opcional condicionado `Detalle`, reorganización en vivo, ciclo de vida sin borrado ni fusión y consulta de uso de `Detalle` | `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `Classification.GetHierarchy`, `Classification.ManageDetails` *(candidatas)* | — *(exclusivamente organizativa; gasto neto en `GAS` y agregaciones en `INF`)* | `MOV`, `GAS`, `GAS-CMP`, `DEU`, `CIC`, `PLA`, `INF` | `CLA-001`..`CLA-007` (7) |
| [**Planificación**](Planificacion.md) (`PLA`) *(borrador previo)* | Pendiente de Fase 2 | Maestro de `Partida`s presupuestarias (modelo D′), modalidades operativas, planificación de ciclo, previsiones y vista anual, generación de pendientes, exclusividad de destino, márgenes, seguimiento presupuestario de Comida y borrador anticipado | `Planning.CreateBudgetItem`, `Planning.UpdateBudgetItem`, `Planning.SetBudgetItemStatus`, `Planning.ManageCyclePlan`, `Planning.ConfirmPlan`, `Planning.ReopenDraft`, `Planning.BudgetItemConsumption`, `Planning.SuggestAmount`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` *(candidatas)* | Consumo neto por `Partida`, sugerencia `P/N`, márgenes de planificación e indicadores presupuestarios de Comida | `CIC`, `CUE`, `MOV`, `GAS`, `TRA`, `DEU`, `NOM`, `INF` | `PLA-001`..`PLA-013` (13) |
| **Nómina** (`NOM`) | Pendiente de Fase 2 | Estructura salarial y fiscal de pagas, separación entre mes salarial y ciclo bancario, asociación bancaria 1:1 con `Ingreso`, neto histórico y neto desde ingreso activo, derivados salariales y seguimiento fiscal anual | `Payroll.RegisterPayslip`, `Payroll.LinkIncome`, `Payroll.NetAndDerived`, `Payroll.AnnualTaxSummary` *(candidatas)* | Neto resuelto de paga, retención IRPF, deducciones no IRPF, neto estructural y seguimiento fiscal anual | `MOV`, `ING`, `CIC`, `PLA`, `INF` | `NOM-001`..`NOM-009` (9) |
| **Informes** (`INF`) | Pendiente de Fase 2 | Composición en vivo de informes, vistas y seguimiento financiero (cobertura, ejes, aditividad, año financiado, Comida, Inversiones, vista transversal de pendientes, colchón, flujo de caja, resumen de posiciones y consultas dinámicas) | `Reports.CycleAndPeriodSummary`, `Reports.CashFlow`, `Reports.CoverageMonths`, `Reports.PositionsSummary`, `Reports.PendingOverview`, `Reports.FoodTrackingView`, `Reports.InvestmentsView`, `Reports.DynamicQuery` *(candidatas)* | Composición y métricas agregadas: flujo de caja, meses de cobertura y agregaciones compatibles de periodo | `CIC`, `CUE`, `MOV`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`, `CLA`, `PLA`, `NOM` | `INF-001`..`INF-005`, `INF-007`..`INF-014` (13) |

Partida presupuestaria (`Partida`) es el nombre funcional del maestro de Planificación (`PLA-001`). En Cuentas (`CUE`), `Cuenta` es la entidad y `Saldo` designa exclusivamente la magnitud financiera (`CUE-001`, `CUE-006`).

## Propiedad de cálculos y responsabilidades

Cada cálculo o responsabilidad tiene un único dominio propietario; los consumidores lo reutilizan sin duplicarlo (`INF-010`):

- **`CIC`:** tiempo financiero, asignación por fecha, ventana de modificación, línea temporal, parámetros globales y validación de ciclos (`CIC-001`..`CIC-022`).
- **`CUE`:** posición financiera de `Efectivo`, `Liquidez` derivada en vivo y consumo delegado de `Cartera de inversión` (`CUE-006`).
- **`MOV`:** mecánica común de estados, catálogo de tipos y subtipos, relaciones de origen, duplicados, última actividad, `Agrupador`es y maestro auxiliar de `Participantes` (`MOV-001`..`MOV-018`).
- **`GAS`:** gasto neto (fórmula única) y capacidad devuelta (`GAS-002`, `GAS-003`).
- **`GAS-CMP`:** coste común, reparto mixto determinista, `Importe asignado` y `Resto por asignar` (`GAS-CMP-001`, `GAS-CMP-005`, `GAS-CMP-007`).
- **`INV`:** existencia de posiciones, valoraciones, capital neto aportado, resultado económico, rentabilidad, agregación/completitud y catálogo auxiliar mínimo de `Activos` (`INV-002`..`INV-007`).
- **`DEU`:** capital pendiente, pendientes internos, coberturas, excesos, situaciones derivadas y protección de dependencias de cuentas (`DEU-007`, `DEU-009`, `DEU-010`).
- **`CLA`:** organización exclusivamente clasificatoria del gasto, incluido `Detalle` condicionado por `Categoría` (`CLA-001`, `CLA-004`, `CLA-007`).
- **`PLA`:** consumo por `Partida` (`PLA-004`), sugerencias `P/N` (`PLA-007`), márgenes (`PLA-011`) y seguimiento presupuestario de Comida (`PLA-012`).
- **`NOM`:** magnitudes salariales y fiscales (`NOM-006`..`NOM-009`).
- **`INF`:** composición en vivo de vistas, informes, flujo de caja, meses de cobertura y consultas dinámicas (`INF-001`..`INF-005`, `INF-007`..`INF-014`).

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

- **Validación de ciclos:** capacidad propia de **Ciclos** (`CIC-001`..`CIC-012`).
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

Los **121 requisitos activos** del catálogo vigente (`12` dominios y `1` subdominio `GAS-CMP`) quedan referenciados por su dominio o subdominio propietario: `CIC` (22), `CUE` (10), `MOV` (18), `GAS` (4), `GAS-CMP` (4), `ING` (1), `TRA` (1), `INV` (7), `DEU` (12), `CLA` (7), `PLA` (13), `NOM` (9) e `INF` (13). La comprobación mecánica de cobertura y referencias se ejecuta al cerrar cada fase; este documento no mantiene una matriz manual.
