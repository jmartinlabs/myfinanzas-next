# Dominio: Planificación

**Estado:** Profundización parcial ola 1 (bloque 2), unidad 1.5 (maestro de Partida presupuestaria).
**Nomenclatura:** «Partida presupuestaria» es el nombre funcional; «Partida» la abreviatura; `BudgetItem` el nombre técnico. El catálogo usa «Partida» como abreviatura.
**Requisitos cubiertos en esta unidad:** `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002`.
**Fuera de alcance (ola 4):** `PLA-003`..`PLA-011`.

## Propósito

Proveer el maestro único de Partidas presupuestarias (`Partida`, `BudgetItem`) y su relación estructural, separado de la clasificación y de la planificación por ciclo.

## Entidades y conceptos del dominio

- **Partida presupuestaria** (abreviatura `Partida`; nombre técnico `BudgetItem`): identidad, nombre, estado y comportamiento D′ (`CLA-006`, `PLA-001`).
- **Comportamientos D′:** `Single`, `Padre` e `Hija` (`CLA-006`).
- **Relación `Padre`–`Hija`:** gestionada en Planificación (`CLA-006`, `PLA-001`).

## Responsabilidades

- Mantener el maestro único de Partidas presupuestarias (`CLA-006`, `CLA-007`, `PLA-001`).
- Garantizar su independencia de la clasificación (`CLA-006`).
- Gestionar el ciclo de vida sin borrado ni fusión (`PLA-001`).
- Rechazar operaciones inválidas y advertir duplicados (`PLA-002`).
- Reservar presupuestos, consumo, indicadores y borrador anticipado para la ola 4 (`PLA-003`..`PLA-011`).

## Capacidades

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Planning.CreateBudgetItem` | Crear Partida | Alta en el maestro | `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` |
| `Planning.UpdateBudgetItem` | Editar Partida | Nombre, comportamiento D′ o padre | `CLA-006`, `PLA-001`, `PLA-002` |
| `Planning.SetBudgetItemStatus` | Gestionar estado | Activar o desactivar | `PLA-001`, `PLA-002` |
| `Planning.BudgetItemConsumption` *(ola 4)* | Calcular consumo | Consumo de Partida | `PLA-003` *(ola 4)* |
| `Planning.SuggestAmount` *(ola 4)* | Sugerir importe | Sugerencia `P/N` | `PLA-006` *(ola 4)* |
| `Planning.ManageAdvanceDraft` *(ola 4)* | Gestionar borrador | Borrador anticipado | `PLA-011` *(ola 4)* |
| `Planning.ResolveAdvanceDraft` *(ola 4)* | Resolver borrador | Uso al crear ciclo | `PLA-011` *(ola 4)* |

## Propiedad de cálculos

En esta unidad, Planificación **no define cálculos financieros**. Presupuestos, consumo, indicadores y borrador anticipado quedan en la ola 4 (`PLA-003`..`PLA-011`).

No pertenecen a este dominio:

- La jerarquía de Clasificación (`CLA-001`..`CLA-010`, `CLA-013`).
- Las reglas de vinculación con Deudas (`DEU`, ola 5; `CLA-006`).

## Relaciones con otros dominios

- **Clasificación:** maestros independientes (`CLA-006`).
- **Movimientos:** imputación opcional en `Gasto` (`CLA-006`, `MOV-008`).
- **Ciclos:** frontera del seguimiento (`CIC-012`, `CIC-016`).
- **Saldos:** ciclo de vida de maestros y destinos (`PLA-009`, ola 4).
- **Deudas:** vinculación con Partida (`CLA-006`, `DEU`).
- **Puesta en marcha:** Guía Operativa y migración de datos, fuera del Process Map.

## Decisiones de diseño

- Acotar la unidad 1.5 al maestro de Partidas presupuestarias (`CLA-006`, `CLA-007`, `PLA-001`, `PLA-002`).
- Separar `Planning.CreateBudgetItem`, `Planning.UpdateBudgetItem` y `Planning.SetBudgetItemStatus` por intención, sin `Manage`.
- Adoptar «Partida presupuestaria», «Partida» y `BudgetItem`.
- Independencia de la clasificación: `CLA-006`.

## Invariantes (por referencia)

- Partida presupuestaria y D′: `CLA-006`.
- Maestro único y separación: `CLA-007`.
- Identidad y ciclo de vida: `PLA-001`.
- Rechazo: `PLA-002`.