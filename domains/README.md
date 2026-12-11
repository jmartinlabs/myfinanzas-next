# Domain Map

Mapa de dominios funcionales de MyFinanzas Next. **No es normativo**: nombra responsabilidades, capacidades y propietarios de cálculos, y referencia requisitos; no reproduce reglas, fórmulas ni invariantes.

## Estado

Semilla v0 (2026-12-11). Los dominios son **candidatos** y sus límites permanecen abiertos a revisión durante el bloque 2. Se actualiza al cerrar cada ola.

## Dominios candidatos

| Dominio | Responsabilidad | Capacidades candidatas | Cálculos propios | Relaciones | Requisitos |
| --- | --- | --- | --- | --- | --- |
| [**Ciclos**](Ciclos.md) | Tiempo financiero: maestro, asignación por fecha, ventana de modificación, mes financiado y fecha del sistema | `Cycles.CreateCycle`, `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline` | Asignación de ciclo, ventana, mes financiado, duración y corte | Movimientos, Validación, Saldos, Planificación, Deudas, Nómina, Inversiones, Análisis financiero | `CIC-012..019`, `CIC-021`, `CIC-023` |
| **Validación** | Acto de validar y revalidar: estados, historial, motivo, marca pendiente | `Validation.ValidateCycle`, `Validation.MarkPending` | Estado de validación | Ciclos, Movimientos, Saldos, Clasificación, Referencias, Planificación, Anticipos, Gastos compartidos, Deudas, Nómina, Inversiones, Análisis financiero | `CIC-001..011`, `CIC-022` |
| [**Saldos**](Saldos.md) | Cuentas y posición: naturaleza, apertura, posición de efectivo, ausencia y cero, ciclo de vida | `Balances.Create`, `Balances.Update`, `Balances.SetStatus`, `Balances.GetPosition` *(2.4)* | Posición de `Efectivo` *(2.4)*; la cartera se delega a Inversiones | Ciclos, Validación, Movimientos (lectura), Planificación, Inversiones, Análisis financiero | `SAL-001..004`, `SAL-006`, `SAL-009..013` *(1.2)*; `SAL-007`, `SAL-008` *(2.4)* |
| **Inversiones** | Flujos de inversión, valoraciones por activo, capital anterior, presencia, posición agregada de cartera, resultado y rentabilidad | `Investments.AssetValuationAtDate`, `Investments.PortfolioPositionAtDate`, `Investments.Result` | Valoración, presencia, posición de cartera, resultado, rentabilidad | Referencias, Saldos, Movimientos | `MOV-011`, `SAL-007` (parte cartera), `SAL-008` (parte cartera), `SAL-014`, `INF-013` |
| **Movimientos** | Hecho económico: identidad, fecha, importe, tipo, estado, corrección, anulación, duplicados, relaciones y registro coordinado | `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Movements.Confirm`, `Movements.DetectPossibleDuplicate`, `Movements.LastActivity` | Detección de duplicados; mecánica de estados; última actividad | Ciclos, Saldos, Clasificación, Referencias, Planificación, Gastos, Anticipos, Gastos compartidos, Inversiones, Deudas, Nómina, Análisis financiero, Validación | `MOV-001..009`, `MOV-011..016`, `MOV-018`, `MOV-021..024`, `CIC-021` |
| **Gastos** | Reconocimiento del gasto, capacidad devuelta, reposición, gasto neto por clasificación | `Expenses.NetByClassification`, `Expenses.ReturnCapacity`, `Expenses.ReplenishPending` | Gasto neto, capacidad devuelta, pendiente de reponer | Clasificación, Movimientos, Análisis financiero, Planificación | `MOV-008` (parte), `MOV-017`, `MOV-019`, `MOV-020`, `CMP-004`, `INF-010` |
| **Gastos compartidos** | Participantes, recuperaciones, reducción proporcional, ajuste y reembolso | `SharedExpenses.ParticipantPending`, `SharedExpenses.AdjustShare` | Pendiente por participante, exceso, reparto al céntimo | Gastos, Movimientos, Referencias | `CMP-001..009` |
| **Anticipos** | Anticipo, recuperación y pendiente vivo | `Advances.Pending` | Pendiente de anticipo | Movimientos, Saldos | `ANT-001..005` |
| [**Clasificación**](Clasificacion.md) | Categorías y subcategorías: jerarquía, ciclo de vida y reclasificación histórica | `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `Classification.GetHierarchy` | — | Movimientos, Gastos, Gastos compartidos, Análisis financiero, Validación, Planificación | `CLA-001..005`, `CLA-008..010`, `CLA-013` |
| [**Referencias**](Referencias.md) | Maestro genérico: identidad, ciclo de vida y exigencia por tipo | `References.Create`, `References.Rename`, `References.SetStatus`, `References.ValidateLink`, `References.GetUsage` | — | Movimientos, Inversiones, Gastos compartidos, Anticipos | `REF-001`, `REF-003..006`, `REF-009..015` |
| [**Planificación**](Planificacion.md) | Partidas presupuestarias D′, presupuestos, ciclo de vida, generación de pendientes, consumo, indicadores y borrador anticipado | `Planning.CreateBudgetItem`, `Planning.UpdateBudgetItem`, `Planning.SetBudgetItemStatus`, `Planning.BudgetItemConsumption`, `Planning.SuggestAmount`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` | Consumo, sugerencia `P/N` *(ola 4)* | Movimientos, Saldos, Deudas, Ciclos | `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` *(1.5)*; `PLA-003..011` *(ola 4)* |
| **Deudas** | Maestro, capital pendiente, cuotas y amortización extraordinaria | `Debts.OutstandingPrincipal` | Capital pendiente | Planificación, Movimientos, Análisis financiero | `DEU-001..010` |
| **Nómina** | Pagas, asociación 1:1, neto, derivados fiscales y año fiscal | `Payroll.NetAndDerived` | Neto, derivados, acumulado fiscal | Movimientos, Ciclos, Planificación, Análisis financiero | `NOM-001..011`, `NOM-014` |
| **Análisis financiero** | Cobertura, agregación, neteo agregado, flujo bancario, colchón y vistas | `Analysis.BankFlow`, `Analysis.CoverageMonths` | Flujo bancario, meses de cobertura | Ciclos, Saldos, Clasificación, Referencias, Movimientos, Gastos, Gastos compartidos, Anticipos, Inversiones, Planificación, Deudas, Nómina, Validación | `INF-002..017` |

Partida presupuestaria (`Partida`, `BudgetItem`) es el nombre funcional del maestro de Planificación.

Las capacidades son **propuestas iniciales**; su granularidad e identificadores se confirman al profundizar en cada ola. No hay correspondencia 1:1 entre requisito y capacidad.

## Transversales

Convenciones comunes, solo nombradas y referenciadas:

- Identidad estable: `SAL-001`, `CLA-002`, `REF-003`, `MOV-001`, `CIC-018`, `DEU-001`, `PLA-001`, `NOM-001`.
- Ausencia y cero: `SAL-013`.
- Precisión monetaria: `SAL-010`.
- Atomicidad: `MOV-015`, `CIC-019`, `CLA-013`, `PLA-002`, `REF-013`.
- Ciclo de vida sin borrado: `SAL-011`, `CLA-010`, `REF-005`, `REF-006`, `PLA-001`, `DEU-009`.
- Conservación histórica: `CLA-008`, `REF-010`, `SAL-012`.
- Dependencias activas: `SAL-011`, `CLA-010`, `PLA-001`, `ANT-004`, `DEU-009`.

Responsabilidades técnicas: fecha civil y zona horaria (`CIC-021`, `MOV-002`), transaccionalidad, errores, representación de importes y fechas (`SAL-010`).

No se crea `Shared`. Ningún cálculo o regla financiera se aloja aquí; cada uno tiene su dominio propietario.

## Fronteras abiertas

- **Validación** como dominio propio o capacidad de Ciclos.
- **Anticipos** y **Gastos compartidos** como dominios o subdominios de Movimientos/Gastos.
- **Análisis financiero** como dominio o conjunto de capacidades de lectura.
- **Valoración de inversiones** en Inversiones o en Saldos.
- **Propiedad del gasto neto**: se propone Gastos, consumido por Planificación y Análisis financiero.

## Cobertura

Los 144 requisitos quedan referenciados por un dominio o un proceso. La comprobación mecánica de cobertura y referencias se ejecuta al cerrar cada ola; este documento no mantiene una matriz.