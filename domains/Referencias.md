# Dominio: Referencias

**Estado:** Ola 1 · unidad 1.4.
**Requisitos cubiertos:** `REF-001`, `REF-003`..`REF-006`, `REF-009`..`REF-015`.
**Fuera de alcance:** `REF-002`, `REF-007`, `REF-008` (retirados).

## Propósito

Proveer el maestro transversal de Referencias, que identifica expedientes o ámbitos operativos vinculables a Movimientos.

## Entidades y conceptos del dominio

- **Referencia:** maestro genérico (`REF-001`, `REF-004`), con identidad, nombre y estado (`REF-003`).
- **Vínculo:** relación entre Movimiento y Referencia (`REF-009`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `References.Create` | Crear Referencia | Alta genérica | `REF-001`, `REF-003`, `REF-004`, `REF-013`..`REF-015` |
| `References.Rename` | Renombrar Referencia | Actualizar el nombre | `REF-003`, `REF-010`, `REF-013`, `REF-015` |
| `References.SetStatus` | Gestionar estado | Activar o desactivar | `REF-004`..`REF-006`, `REF-010`, `REF-013` |
| `References.ValidateLink` | Validar vínculo | Validación desde Referencias | `REF-009`, `REF-011`..`REF-013` |
| `References.GetUsage` | Consultar uso | Movimientos vinculados | `REF-009`, `REF-010` |

## Propiedad de cálculos

Referencias no calcula importes ni agregados. No calcula `Advances.Pending` (Anticipos), `SharedExpenses.*` (Gastos compartidos) ni `Investments.*` (Inversiones).

## Relaciones con otros dominios

- **Movimientos:** vínculo y validación (`REF-009`, `REF-012`); el tratamiento y la corrección del movimiento son de Movimientos (`MOV-014`).
- **Anticipos:** uso de Referencia (`REF-011`).
- **Gastos compartidos:** uso de Referencia (`REF-011`).
- **Gastos:** Referencia en operaciones derivadas (`REF-011`).
- **Inversiones:** identificación de activos (`MOV-011`, `SAL-014`).
- **Clasificación:** ortogonal (`REF-001`, `REF-010`).
- **Análisis financiero:** consultas históricas (`REF-009`, `REF-010`).
- **Validación:** impacto en ciclos validados (`REF-010`, `REF-013`).

## Invariantes (por referencia)

- Maestro y estructura: `REF-001`, `REF-004`.
- Identidad y nombre: `REF-003`.
- Ciclo de vida: `REF-005`, `REF-006`.
- Vínculo y uso: `REF-009`.
- Conservación histórica: `REF-010`.
- Exigencia y validación: `REF-011`, `REF-012`.
- Rechazo: `REF-013`.
- Alta desde movimientos: `REF-014`.
- Duplicados: `REF-015`.