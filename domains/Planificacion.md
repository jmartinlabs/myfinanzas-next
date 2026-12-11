# Dominio: Planificación

**Estado:** Ola 1 · unidad 1.5 (maestro de Partida presupuestaria).
**Nomenclatura:** «Partida presupuestaria» es el nombre funcional; «Partida» la abreviatura; `BudgetItem` el nombre técnico. El catálogo usa «Partida» como abreviatura.
**Requisitos cubiertos:** `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002`.
**Fuera de alcance (ola 4):** `PLA-003`..`PLA-011`.

## Propósito

Proveer el maestro de Partidas presupuestarias y su relación estructural.

## Entidades y conceptos del dominio

- **Partida presupuestaria:** identidad, nombre, estado y comportamiento D′ (`CLA-006`, `PLA-001`).
- **Comportamientos D′:** `Single`, `Padre` e `Hija` (`CLA-006`).
- **Relación `Padre`–`Hija`:** gestionada en Planificación (`CLA-006`, `PLA-001`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Planning.CreateBudgetItem` | Crear Partida | Alta en el maestro | `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` |
| `Planning.UpdateBudgetItem` | Editar Partida | Edición del maestro | `CLA-006`, `PLA-001`, `PLA-002` |
| `Planning.SetBudgetItemStatus` | Gestionar estado | Activar o desactivar | `PLA-001`, `PLA-002` |
| `Planning.BudgetItemConsumption` *(ola 4)* | Calcular consumo | Consumo de Partida | `PLA-003` *(ola 4)* |
| `Planning.SuggestAmount` *(ola 4)* | Sugerir importe | Sugerencia `P/N` | `PLA-006` *(ola 4)* |
| `Planning.ManageAdvanceDraft` *(ola 4)* | Gestionar borrador | Borrador anticipado | `PLA-011` *(ola 4)* |
| `Planning.ResolveAdvanceDraft` *(ola 4)* | Resolver borrador | Uso al crear ciclo | `PLA-011` *(ola 4)* |

## Propiedad de cálculos

Esta unidad no calcula importes.

Propietario previsto (ola 4): `Planning.BudgetItemConsumption` (consumo, `PLA-003`) y `Planning.SuggestAmount` (sugerencia `P/N`, `PLA-006`).

## Relaciones con otros dominios

- **Clasificación:** `CLA-006`.
- **Movimientos:** imputación en `Gasto` (`CLA-006`, `MOV-008`).
- **Ciclos:** frontera del seguimiento (`CIC-012`, `CIC-016`).
- **Saldos:** ciclo de vida de maestros y destinos (`PLA-009`, ola 4).
- **Deudas:** vinculación con Partida (`CLA-006`, `DEU`).
- **Puesta en marcha:** Guía Operativa y migración de datos, fuera del Process Map.

## Invariantes (por referencia)

- Partida y D′: `CLA-006`.
- Maestro y separación: `CLA-007`.
- Identidad y ciclo de vida: `PLA-001`.
- Rechazo: `PLA-002`.