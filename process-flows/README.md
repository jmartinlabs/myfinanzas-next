# Process Map

Inventario de los procesos funcionales de MyFinanzas Next. Un proceso tiene un objetivo de negocio con decisiones o cambios de estado. Las consultas e informes se cubren como capacidades y vistas; una consulta compleja con decisiones o composición relevante puede tratarse como proceso cuando aporte valor documental.

Este índice conserva todos los procesos. El documento individual y el diagrama Mermaid se crean solo cuando el proceso cruza varias entidades, cambia estados o exige atomicidad.

## Procesos

| ID | Proceso | Objetivo | Dominios | Capacidades | Requisitos | Documento |
| --- | --- | --- | --- | --- | --- | --- |
| `PF-001` | Iniciar el seguimiento | Abrir saldos, primer ciclo y partidas iniciales | Saldos, Ciclos, Planificación | `Balances.Create`, `Cycles.CreateCycle`, `Cycles.ResolveCycle`, `Planning.DefinePartida` | `SAL-001..004`, `SAL-006`, `SAL-010`, `SAL-013`, `CIC-012..014`, `CIC-016`, `CIC-018`, `CIC-019`, `CIC-023`, `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` | [PF-001-iniciar-seguimiento.md](PF-001-iniciar-seguimiento.md) |
| `PF-002` | Gestionar ciclos | Crear o rectificar ciclos y resolver el borrador anticipado | Ciclos, Planificación | `Cycles.CreateCycle`, `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline`, `Planning.ResolveAdvanceDraft` | `CIC-012..019`, `CIC-021`, `CIC-023`, `PLA-011` | [PF-002-gestionar-ciclos.md](PF-002-gestionar-ciclos.md) |
| `PF-003` | Registrar un movimiento | Registrar un hecho económico con sus validaciones y efectos | Movimientos, Saldos, Ciclos, Clasificación, Referencias, Planificación | `Movements.Register`, `Movements.DetectPossibleDuplicate` | `MOV-001..009`, `MOV-011`, `MOV-012`, `MOV-015`, `MOV-016`, `MOV-018`, `MOV-021` | — |
| `PF-004` | Corregir un movimiento | Corregir un hecho activo respetando protecciones y ventana | Movimientos, Ciclos | `Movements.Correct` | `MOV-014`, `CIC-023` | — |
| `PF-005` | Anular un movimiento | Anular un movimiento y resolver sus derivados | Movimientos | `Movements.Annull` | `MOV-013`, `MOV-021` | — |
| `PF-006` | Registrar gasto con financiación coordinada | Crear gasto y financiación en una sola operación | Movimientos, Gastos, Anticipos | `Movements.Register` | `MOV-024`, `MOV-008`, `MOV-009` | — |
| `PF-007` | Confirmar o anular pendientes | Resolver pendientes de planificación y de financiación | Movimientos, Planificación | `Movements.Confirm`, `Movements.Annull` | `MOV-021`, `PLA-008`, `CIC-023` | — |
| `PF-008` | Gestionar anticipo y recuperación | Registrar anticipo y recuperarlo hasta el pendiente | Anticipos, Movimientos | `Advances.Pending` | `ANT-001..005`, `MOV-009` | — |
| `PF-009` | Gestionar gasto compartido | Registrar participantes, recuperar, ajustar y reembolsar | Gastos compartidos, Gastos, Movimientos | `SharedExpenses.ParticipantPending` | `CMP-001..009` | — |
| `PF-010` | Gestionar devolución y reposición | Devolver un gasto y reponer fondos según capacidad | Gastos, Movimientos | `Expenses.ReturnCapacity`, `Expenses.ReplenishPending` | `MOV-017`, `MOV-019`, `MOV-020` | — |
| `PF-011` | Planificar un ciclo | Definir partidas, importes y destinos, y generar pendientes | Planificación, Movimientos | `Planning.PartidaConsumption`, `Planning.SuggestAmount` | `PLA-005..009` | — |
| `PF-012` | Gestionar inversión y valoración | Registrar flujos y valorar activos por fecha | Inversiones, Movimientos | `Investments.AssetValuationAtDate` | `MOV-011`, `SAL-014` | — |
| `PF-013` | Gestionar deuda | Alta, cuotas con desglose y amortización extraordinaria | Deudas, Planificación, Movimientos | `Debts.OutstandingPrincipal` | `DEU-001..010` | — |
| `PF-014` | Registrar nómina y asociar ingreso | Registrar pagas y asociar su ingreso 1:1 | Nómina, Movimientos | `Payroll.NetAndDerived` | `NOM-001..011`, `NOM-014` | — |
| `PF-015` | Validar o revalidar un ciclo | Revisar, validar y conservar historial | Validación | `Validation.ValidateCycle` | `CIC-001..011`, `CIC-022` | — |
| `PF-016` | Gestionar maestros | Crear, editar, reorganizar, retirar y reactivar maestros resolviendo dependencias | Saldos, Clasificación, Referencias, Planificación | `Balances.Create`, `Balances.Update`, `Balances.SetStatus`, `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `References.Create`, `References.Rename`, `References.SetStatus`, `Planning.DefinePartida`, `Planning.SetPartidaStatus` | `SAL-001..004`, `SAL-006`, `SAL-010..013`, `CLA-001..010`, `CLA-013`, `REF-001`, `REF-003..006`, `REF-010`, `REF-013..015`, `PLA-001`, `PLA-002` | [PF-016-gestionar-maestros.md](PF-016-gestionar-maestros.md) |
| `PF-017` | Preparar borrador anticipado | Editar o descartar el borrador de presupuesto sin ciclo | Planificación | `Planning.ManageAdvanceDraft` | `PLA-011` | — |

## Cobertura

Los requisitos que no constituyen proceso —invariantes, cálculos, políticas y vistas— quedan cubiertos por su dominio natural. La comprobación de que todo requisito vigente está referenciado se ejecuta al cerrar cada ola, sin matriz manual.