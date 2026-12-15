# Domain Map

Mapa de dominios funcionales de MyFinanzas Next. **No es normativo**: nombra responsabilidades, capacidades y propietarios de cálculos, y referencia requisitos; no reproduce reglas, fórmulas ni invariantes.

## Estado

Arquitectura definitiva de **13 dominios y 2 subdominios**, alineada con el catálogo normativo consolidado (131 requisitos activos, Misión #38). Las capacidades son **propuestas candidatas** cuya granularidad e identificadores se confirman al profundizar en cada ola del bloque 2.

## Dominios y subdominios

| Dominio / Subdominio | Responsabilidad | Capacidades candidatas | Cálculos propios | Relaciones | Requisitos |
| --- | --- | --- | --- | --- | --- |
| [**Ciclos**](Ciclos.md) (`CIC`) | Tiempo financiero y validación de ciclos: maestro único, creación del primer ciclo, cierre y apertura conjunta, asignación por fecha, ventana de modificación, mes financiado, referencia temporal del sistema, validación, comprobación bancaria, revalidación, historial y marcado pendiente | `Cycles.CreateCycle`, `Cycles.CloseAndOpen`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline`, `Cycles.ValidateCycle`, `Cycles.MarkPending` | Tiempo financiero: fecha de fin derivada, mes financiado, duración y proyección, asignación por fecha, ciclo actual y corte, ventana de modificación y estado de validación | Cuentas, Movimientos, Gastos, Planificación, Inversiones, Deudas, Nómina, Informes | `CIC-001`..`CIC-022` |
| [**Cuentas**](Cuentas.md) (`CUE`) | Cuentas del producto, contraparte `Exterior`, naturalezas, atributos de control (`Liquidez`, `Pockets`, `Permite salida a Exterior`, `Comprobar al validar ciclo`, `Finalidad`), catálogo auxiliar de `Entidad financiera`, apertura, posición y ciclo de vida | `Accounts.Create`, `Accounts.Update`, `Accounts.SetStatus`, `Accounts.GetPosition`, `Accounts.ManageFinancialEntities` | Posición financiera de cuentas `Efectivo` a cualquier fecha; la posición de `Cartera de inversión` se consume de Inversiones | Ciclos, Movimientos, Gastos, Ingresos, Transferencias, Anticipos, Planificación, Inversiones, Informes | `CUE-001`..`CUE-010` |
| **Movimientos** (`MOV`) | Mecánica común del hecho financiero: identidad, fecha civil e importe, estructura común, catálogo de tipos y subtipos, estados (`Pendiente`, `Activo`, `Anulado`), relaciones de origen, corrección, anulación lógica, atomicidad, duplicados, marca `Pendiente de revisar` y última actividad | `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Movements.Confirm`, `Movements.DetectPossibleDuplicate`, `Movements.ToggleReviewFlag`, `Movements.LastActivity` | Mecánica común: estados, detección de posibles duplicados y fecha de última actividad | Ciclos, Cuentas, Clasificación, Referencias, Gastos, Gastos compartidos, Ingresos, Transferencias, Anticipos, Inversiones, Deudas, Planificación, Nómina, Informes | `MOV-001`..`MOV-016` |
| **Gastos** (`GAS`) | Estructura y reconocimiento del gasto, fuente única del gasto neto, devoluciones de gasto, gastos a reponer y reposiciones de fondos, y registro coordinado de gasto con financiación asociada | `Expenses.NetByClassification`, `Expenses.ReturnCapacity`, `Expenses.RegisterReturn`, `Expenses.ReplenishPending`, `Expenses.RegisterReplenishment`, `Expenses.RegisterWithFinancing` | Gasto neto (fórmula única por clasificación en ciclo real), capacidad devuelta pendiente, capacidad de reposición, total repuesto, pendiente de reponer y situación derivada de reposición | Movimientos, Cuentas, Clasificación, Referencias, Planificación, Deudas, Gastos compartidos, Transferencias, Anticipos, Informes | `GAS-001`..`GAS-005` |
| ↳ **Gastos compartidos** (`GAS-CMP`, subdominio de `GAS`) | Subdominio de Gastos sin maestro propio: participantes, modalidades de reparto, aportaciones acordadas, recuperaciones, reparto proporcional de devoluciones al céntimo, ajuste de aportaciones y reembolsos a participantes | `SharedExpenses.AllocateShares`, `SharedExpenses.ParticipantPending`, `SharedExpenses.RegisterRecovery`, `SharedExpenses.DistributeReturn`, `SharedExpenses.AdjustShare`, `SharedExpenses.RegisterReimbursement` | Recuperado neto, importe recuperable ajustado, pendiente de recuperar, exceso pendiente de reembolsar y reparto proporcional al céntimo | Gastos, Movimientos, Cuentas, Referencias, Planificación, Informes | `GAS-CMP-001`..`GAS-CMP-007` |
| **Ingresos** (`ING`) | Estructura, identificación funcional por subtipo, reconocimiento y efecto económico de los ingresos, diferenciándolos de otras entradas bancarias | `Income.Recognize` | — *(reconocimiento económico consumido por Nómina e Informes)* | Movimientos, Cuentas, Referencias, Nómina, Planificación, Informes | `ING-001` |
| **Transferencias** (`TRA`) | Estructura y efecto financiero de la transferencia ordinaria entre cuentas propias de `Efectivo`, sin efecto en ingreso ni gasto económico | `Transfers.ExecuteOrdinary` | — *(traslado interno; las posiciones residen en Cuentas y el flujo en Informes)* | Movimientos, Cuentas, Planificación, Gastos, Anticipos, Informes | `TRA-001` |
| ↳ **Anticipos** (`TRA-ANT`, subdominio de `TRA`) | Subdominio de Transferencias sin maestro propio: ciclo de vida del anticipo entre cuentas propias, recuperaciones con límite estricto, pendiente por fecha y protección de dependencias de cuentas | `Advances.Pending`, `Advances.RegisterRecovery`, `Advances.ValidateDependencies` | Importe recuperado y pendiente de anticipo en vivo a cualquier fecha | Transferencias, Movimientos, Cuentas, Referencias, Gastos, Planificación, Informes | `TRA-ANT-001`..`TRA-ANT-004` |
| **Inversiones** (`INV`) | Operaciones de inversión y recuperación, derivación y existencia de activos (`Cartera` + `Referencia`), valoraciones manuales fechadas, capital neto aportado anterior, resultado económico, rentabilidad, agregación y completitud | `Investments.RecordValuation`, `Investments.SetPriorCapital`, `Investments.AssetValuationAtDate`, `Investments.PortfolioPositionAtDate`, `Investments.Result` | Existencia de activos, valoraciones, capital neto aportado, resultado económico, rentabilidad simple, posición agregada de cartera y completitud | Cuentas, Movimientos, Referencias, Ciclos, Informes | `INV-001`..`INV-006` |
| **Deudas** (`DEU`) | Maestro de deudas, condiciones informativas, apertura, vínculo híbrido con `Partida`, cuotas ordinarias con desglose, amortizaciones extraordinarias, liquidación y ciclo de vida | `Debts.Create`, `Debts.Update`, `Debts.SetStatus`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`, `Debts.OutstandingPrincipal` | Capital pendiente en vivo a cualquier fecha y situación derivada de liquidación | Planificación, Movimientos, Gastos, Cuentas, Ciclos, Informes | `DEU-001`..`DEU-010` |
| [**Clasificación**](Clasificacion.md) (`CLA`) | Organización exclusiva del gasto en jerarquía única de dos niveles (`Categoría` → `Subcategoría`), reorganización en vivo y ciclo de vida sin borrado ni fusión | `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `Classification.GetHierarchy` | — *(exclusivamente organizativa; el gasto neto reside en Gastos y las agregaciones en Informes)* | Movimientos, Gastos, Gastos compartidos, Deudas, Informes | `CLA-001`..`CLA-006` |
| [**Referencias**](Referencias.md) (`REF`) | Maestro transversal genérico de Referencias (`Código` único normalizado sin campo `Nombre`), ciclo de vida sin borrado, consulta de uso, matriz única de exigencia y alta desde Movimientos | `References.Create`, `References.UpdateCode`, `References.SetStatus`, `References.ValidateLink`, `References.GetUsage` | — *(matriz única normativa de exigencia por tipo y subtipo; sin cálculos monetarios)* | Movimientos, Gastos, Gastos compartidos, Ingresos, Anticipos, Inversiones, Informes | `REF-001`..`REF-007` |
| [**Planificación**](Planificacion.md) (`PLA`) | Maestro de Partidas presupuestarias (modelo D′), modalidades operativas, planificación de ciclo, previsiones y vista anual, generación de pendientes, exclusividad de destino, márgenes, Comida y borrador anticipado | `Planning.CreateBudgetItem`, `Planning.UpdateBudgetItem`, `Planning.SetBudgetItemStatus`, `Planning.ManageCyclePlan`, `Planning.ConfirmPlan`, `Planning.ReopenDraft`, `Planning.BudgetItemConsumption`, `Planning.SuggestAmount`, `Planning.PlanMargins`, `Planning.FoodBudgetTracking`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` | Consumo neto por `Partida`, sugerencia `P/N`, márgenes de planificación e indicadores presupuestarios de Comida | Ciclos, Cuentas, Movimientos, Gastos, Transferencias, Anticipos, Deudas, Nómina, Informes | `PLA-001`..`PLA-013` |
| **Nómina** (`NOM`) | Estructura salarial y fiscal de pagas, separación entre mes salarial y ciclo bancario, asociación bancaria 1:1 con `Ingreso`, neto histórico y neto desde ingreso activo, derivados salariales y seguimiento fiscal anual | `Payroll.RegisterPayslip`, `Payroll.LinkIncome`, `Payroll.NetAndDerived`, `Payroll.AnnualTaxSummary` | Magnitudes salariales y fiscales: neto resuelto de paga, retención IRPF, deducciones no IRPF, neto estructural y seguimiento fiscal anual | Movimientos, Ingresos, Ciclos, Planificación, Informes | `NOM-001`..`NOM-009` |
| **Informes** (`INF`) | Composición en vivo de informes, vistas y seguimiento financiero (cobertura, ejes, aditividad, año financiado, reposiciones, Comida, Inversiones, vista transversal de pendientes, colchón, flujo de caja, resumen de posiciones y consultas dinámicas) | `Reports.CycleAndPeriodSummary`, `Reports.CashFlow`, `Reports.CoverageMonths`, `Reports.PositionsSummary`, `Reports.PendingOverview`, `Reports.FoodTrackingView`, `Reports.InvestmentsView`, `Reports.DynamicQuery` | Composición y métricas agregadas: flujo de caja, resultado económico, meses de cobertura y agregaciones compatibles de periodo | Ciclos, Cuentas, Movimientos, Gastos, Gastos compartidos, Ingresos, Transferencias, Anticipos, Inversiones, Deudas, Clasificación, Referencias, Planificación, Nómina | `INF-001`..`INF-014` |

Partida presupuestaria (`Partida`, `BudgetItem`) es el nombre funcional del maestro de Planificación (`PLA-001`). En Cuentas (`CUE`), `Cuenta` es la entidad y `Saldo` designa exclusivamente la magnitud financiera (`CUE-001`, `CUE-006`).

Las capacidades son **propuestas iniciales**; su granularidad e identificadores se confirman al profundizar en cada ola. No hay correspondencia 1:1 entre requisito y capacidad.

## Propiedad de cálculos y responsabilidades

Cada cálculo o responsabilidad transversal tiene un único dominio propietario; los consumidores lo reutilizan sin duplicarlo (`INF-010`):

- **`GAS`:** gasto neto (`GAS-002`), capacidad devuelta (`GAS-003`) y reposiciones (`GAS-004`); **`GAS-CMP`:** pendientes, reparto proporcional y excesos de gastos compartidos (`GAS-CMP-002`, `GAS-CMP-005`, `GAS-CMP-006`).
- **`PLA`:** consumo por `Partida` (`PLA-004`), sugerencias `P/N` (`PLA-007`), márgenes (`PLA-011`) y seguimiento presupuestario de Comida (`PLA-012`).
- **`INV`:** existencia de activos, valoraciones, resultado económico, rentabilidad, agregación y completitud (`INV-002`..`INV-006`).
- **`NOM`:** magnitudes salariales y fiscales (`NOM-006`..`NOM-009`).
- **`DEU`:** capital pendiente a cualquier fecha (`DEU-007`, `DEU-010`).
- **`CUE`:** posición financiera de `Efectivo` y consumo delegado de `Cartera de inversión` (`CUE-006`).
- **`CIC`:** tiempo financiero, asignación por fecha, ventana de modificación y validación de ciclos (`CIC-001`..`CIC-022`).
- **`MOV`:** mecánica común de estados, catálogo de tipos y subtipos, relaciones de origen, duplicados y última actividad (`MOV-001`..`MOV-016`).
- **`TRA-ANT`:** importe recuperado y pendiente de anticipos por fecha (`TRA-ANT-003`).
- **`REF`:** matriz única de exigencia de `Referencia` por tipo y subtipo (`REF-005`).
- **`CLA`:** organización exclusivamente clasificatoria del gasto (`CLA-001`, `CLA-004`).
- **`INF`:** composición en vivo de vistas, informes, flujo de caja, meses de cobertura y consultas dinámicas (`INF-001`..`INF-014`).

## Transversales

Convenciones comunes, solo nombradas y referenciadas:

- Identidad estable: `CUE-001`, `CUE-004`, `CLA-002`, `REF-002`, `MOV-001`, `CIC-018`, `DEU-001`, `PLA-001`, `PLA-002`, `PLA-006`, `NOM-001`.
- Ausencia y cero: `CUE-010`, `INF-001`.
- Precisión monetaria: `CUE-007`, `MOV-002`.
- Atomicidad y rechazo íntegro: `MOV-010`, `CIC-014`, `CIC-019`, `CLA-006`, `PLA-003`, `PLA-008`, `PLA-013`, `REF-006`, `GAS-005`.
- Ciclo de vida sin borrado: `CUE-008`, `CLA-005`, `REF-003`, `PLA-002`, `DEU-009`, `MOV-008`.
- Conservación histórica: `CLA-004`, `REF-003`, `CUE-008`, `CUE-009`.
- Dependencias activas: `CUE-008`, `CLA-005`, `PLA-002`, `TRA-ANT-004`, `DEU-009`.
- Reutilización sin duplicación de cálculos: `INF-010`.

Responsabilidades técnicas: fecha civil y zona horaria (`CIC-020`, `MOV-002`), transaccionalidad, errores, representación de importes y fechas (`CUE-007`).

No se crea `Shared`. Ningún cálculo o regla financiera se aloja aquí; cada uno tiene su dominio propietario.

## Fronteras cerradas

- **Validación de ciclos:** capacidad propia de **Ciclos** (`CIC-001`..`CIC-012`).
- **Subdominios:** **Gastos compartidos** (`GAS-CMP`) y **Anticipos** (`TRA-ANT`) son subdominios definitivos de `GAS` y `TRA`, respectivamente, sin maestro independiente.
- **Informes** (`INF`): dominio único de composición, vistas y seguimiento financiero (`INF-010`).
- **Cuentas** (`CUE`): dominio de cuentas (con `Saldo` como magnitud financiera), integrando el catálogo auxiliar de `Entidad financiera` (`CUE-004`).

## Cobertura

Los **131 requisitos activos** del catálogo consolidado (13 dominios y 2 subdominios) quedan referenciados por su dominio o subdominio propietario y, cuando corresponda, por los procesos aplicables. La comprobación mecánica de cobertura y referencias se ejecuta al cerrar cada unidad u ola; este documento no mantiene una matriz manual.
