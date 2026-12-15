# Process Map

Inventario de los procesos funcionales de MyFinanzas Next. Un proceso tiene un objetivo de negocio con decisiones o cambios de estado. Las consultas y vistas del dominio Informes se cubren como capacidades y vistas; una consulta compleja con decisiones o composición relevante puede tratarse como proceso cuando aporte valor documental.

Este índice conserva todos los procesos. El documento individual y el diagrama Mermaid se crean solo cuando el proceso cruza varias entidades, cambia estados o exige atomicidad.

## Procesos

| ID | Proceso | Objetivo | Dominios | Capacidades | Requisitos | Documento |
| --- | --- | --- | --- | --- | --- | --- |
| `PF-002` | Cerrar y abrir ciclo | Cerrar y validar el ciclo actual, abrir el siguiente y resolver el borrador anticipado en una operación indivisible | Ciclos, Cuentas, Planificación | `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Accounts.GetPosition`, `Planning.ResolveAdvanceDraft` | `CIC-001..007`, `CIC-013..015`, `CIC-017..022`, `CUE-004`, `CUE-006`, `PLA-008`, `PLA-013` | [PF-002-gestionar-ciclos.md](PF-002-gestionar-ciclos.md) |
| `PF-003` | Registrar un movimiento | Registrar un hecho económico con sus validaciones y efectos | Movimientos, Ciclos, Cuentas, Gastos, Ingresos, Transferencias, Inversiones, Deudas, Clasificación, Referencias, Planificación | `Movements.Register`, `Movements.DetectPossibleDuplicate` | `MOV-001..007`, `MOV-010`, `MOV-011`, `MOV-013`, `GAS-001`, `ING-001`, `TRA-001`, `INV-001`, `DEU-005`, `DEU-006`, `CLA-001`, `REF-005..007`, `CIC-017`, `CIC-022` | — |
| `PF-004` | Corregir un movimiento | Corregir un hecho activo respetando protecciones y ventana | Movimientos, Ciclos, Cuentas, Referencias | `Movements.Correct` | `MOV-007`, `MOV-009`, `MOV-010`, `REF-006`, `CIC-008..012`, `CIC-022` | — |
| `PF-005` | Anular un movimiento | Anular un movimiento y resolver sus derivados | Movimientos, Ciclos | `Movements.Annull` | `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`, `CIC-008..012`, `CIC-022` | — |
| `PF-006` | Registrar gasto con financiación coordinada | Crear gasto y financiación en una sola operación atómica | Gastos, Movimientos, Transferencias, Anticipos (`TRA-ANT`), Ciclos | `Movements.Register` | `GAS-001`, `GAS-005`, `TRA-001`, `TRA-ANT-001`, `MOV-010`, `MOV-013`, `MOV-014`, `CIC-022` | — |
| `PF-007` | Confirmar o anular pendientes | Resolver pendientes de planificación y de financiación | Movimientos, Planificación, Gastos, Transferencias, Anticipos (`TRA-ANT`), Ciclos | `Movements.Confirm`, `Movements.Annull` | `MOV-008`, `MOV-010`, `MOV-013`, `PLA-009`, `GAS-005`, `TRA-001`, `TRA-ANT-001`, `CIC-022` | — |
| `PF-008` | Gestionar anticipo y recuperación | Registrar anticipo y recuperarlo hasta el pendiente | Anticipos (`TRA-ANT`), Transferencias, Movimientos, Cuentas, Referencias | `Advances.Pending` | `TRA-ANT-001..004`, `TRA-001`, `MOV-014`, `REF-005` | — |
| `PF-009` | Gestionar gasto compartido | Registrar participantes, recuperar, ajustar y reembolsar | Gastos compartidos (`GAS-CMP`), Gastos, Movimientos, Referencias | `SharedExpenses.ParticipantPending`, `SharedExpenses.AdjustShare` | `GAS-CMP-001..007`, `GAS-001..003`, `MOV-014`, `REF-005` | — |
| `PF-010` | Gestionar devolución y reposición | Devolver un gasto y reponer fondos según capacidad | Gastos, Movimientos, Ciclos | `Expenses.ReturnCapacity`, `Expenses.ReplenishPending` | `GAS-001..004`, `MOV-014`, `CIC-022` | — |
| `PF-011` | Planificar un ciclo | Definir partidas presupuestarias, importes y destinos, y generar pendientes | Planificación, Movimientos, Transferencias, Cuentas, Ciclos | `Planning.BudgetItemConsumption`, `Planning.SuggestAmount` | `PLA-004..010`, `MOV-010`, `MOV-013`, `MOV-014`, `TRA-001` | — |
| `PF-012` | Gestionar inversión y valoración | Registrar operaciones de inversión, gestionar valoraciones fechadas y capital anterior, y consultar indicadores | Inversiones, Movimientos, Cuentas, Referencias, Ciclos | `Investments.AssetValuationAtDate`, `Investments.PortfolioPositionAtDate`, `Investments.Result` | `INV-001..006`, `CUE-003`, `CUE-006`, `REF-003`, `REF-005`, `CIC-009`, `CIC-011` | — |
| `PF-013` | Gestionar deuda | Alta, cuotas con desglose y amortización extraordinaria | Deudas, Gastos, Planificación, Movimientos, Clasificación, Ciclos | `Debts.OutstandingPrincipal` | `DEU-001..010`, `GAS-001`, `PLA-001`, `CLA-001`, `CIC-022` | — |
| `PF-014` | Registrar nómina y asociar ingreso | Registrar pagas y asociar su ingreso 1:1 | Nómina, Ingresos, Movimientos, Ciclos | `Payroll.NetAndDerived` | `NOM-001..009`, `ING-001`, `MOV-006`, `MOV-013` | — |
| `PF-015` | Validar o revalidar un ciclo | Revisar, validar ciclos cerrados migrados o revalidar ciclos cerrados sin reabrirlos, conservando historial | Ciclos, Cuentas | `Cycles.ValidateCycle`, `Accounts.GetPosition` | `CIC-001..012`, `CIC-021`, `CUE-004`, `CUE-006` | — |
| `PF-017` | Preparar borrador anticipado | Editar o descartar el borrador de presupuesto sin ciclo | Planificación | `Planning.ManageAdvanceDraft` | `PLA-013` | — |

> `PF-001` y `PF-016` quedan retirados. La puesta en marcha se rige por la Guía Operativa y la migración de datos; la gestión de maestros se cubre con las capacidades de cada dominio. Asimismo, queda retirada la rectificación de la fecha de inicio de ciclos (`CIC-018`) y `PF-002` cubre exclusivamente el cierre y apertura conjunta (`CIC-014`); la creación manual del primer ciclo cuando no exista ninguno se cubre como capacidad del dominio Ciclos (`CIC-013`). No se renumeran los procesos restantes.

## Cobertura

Los requisitos que no constituyen proceso —invariantes, cálculos, políticas y vistas de Informes— quedan cubiertos por su dominio natural (Ciclos, Cuentas, Movimientos, Gastos, Ingresos, Transferencias, Inversiones, Deudas, Clasificación, Referencias, Planificación, Nómina, Informes y los subdominios Gastos compartidos y Anticipos). La comprobación de que todo requisito vigente está referenciado se ejecuta de forma verificable contra el catálogo, sin matriz manual.
