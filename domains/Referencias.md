# Dominio: Referencias

**Estado:** Profundización ola 1 (bloque 2), unidad 1.4.
**Requisitos cubiertos:** `REF-001`, `REF-003`..`REF-006`, `REF-009`..`REF-015`.
**Fuera de alcance:** `REF-002`, `REF-007`, `REF-008` (retirados).

## Propósito

Proveer un maestro transversal genérico para identificar expedientes o ámbitos operativos vinculables a Movimientos, con identidad estable y conservación histórica.

## Entidades y conceptos del dominio

- **Referencia:** maestro genérico (`REF-001`, `REF-004`), con identidad, nombre y estado (`REF-003`).
- **Vínculo:** relación entre Movimiento y Referencia (`REF-009`).

## Responsabilidades

- Mantener el maestro único y genérico (`REF-001`, `REF-003`, `REF-004`).
- Renombrar y conservar los vínculos históricos (`REF-010`, `REF-015`).
- Gestionar el ciclo de vida sin borrado (`REF-005`, `REF-006`).
- Validar el vínculo con el movimiento (`REF-009`, `REF-011`, `REF-012`).
- Exponer la consulta de uso (`REF-009`).

## Capacidades

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `References.Create` | Crear Referencia | Alta genérica | `REF-001`, `REF-003`, `REF-004`, `REF-013`..`REF-015` |
| `References.Rename` | Renombrar Referencia | Cambio de nombre | `REF-003`, `REF-010`, `REF-013`, `REF-015` |
| `References.SetStatus` | Gestionar estado | Activar o desactivar | `REF-004`..`REF-006`, `REF-010`, `REF-013` |
| `References.ValidateLink` | Validar vínculo | Validación del vínculo desde Referencias | `REF-009`, `REF-011`..`REF-013` |
| `References.GetUsage` | Consultar uso | Movimientos vinculados | `REF-009`, `REF-010` |

## Propiedad de cálculos

Referencias **no posee cálculos financieros**. Solo gestiona el maestro, valida el vínculo y expone su uso.

No pertenecen a este dominio:

- El tratamiento y la corrección del movimiento (`MOV-014`), que corresponden a **Movimientos**.
- El pendiente de anticipos (`Advances.Pending`), que corresponde a **Anticipos**.
- El pendiente de compartidos (`SharedExpenses.*`), que corresponde a **Gastos compartidos**.
- La valoración, existencia y posición de cartera (`Investments.*`), que corresponden a **Inversiones**.

## Relaciones con otros dominios

- **Movimientos:** vínculo y validación (`REF-009`, `REF-012`).
- **Anticipos:** uso de Referencia (`REF-011`).
- **Gastos compartidos:** uso de Referencia (`REF-011`).
- **Gastos:** Referencia en operaciones derivadas (`REF-011`).
- **Inversiones:** identificación de activos (`MOV-011`, `SAL-014`).
- **Clasificación:** ortogonal (`REF-001`, `REF-010`).
- **Análisis financiero:** consultas históricas (`REF-009`, `REF-010`).
- **Validación:** impacto en ciclos validados (`REF-010`, `REF-013`).
- **Proceso relacionado:** `PF-003` (*Registrar un movimiento*).

## Invariantes (por referencia)

- Maestro genérico: `REF-001`.
- Identidad y nombre: `REF-003`.
- Estructura mínima: `REF-004`.
- Ciclo de vida: `REF-005`, `REF-006`.
- Vínculo y uso: `REF-009`.
- Conservación histórica: `REF-010`.
- Exigencia por tipo: `REF-011`.
- Validación: `REF-012`.
- Rechazo: `REF-013`.
- Alta desde movimientos: `REF-014`.
- Duplicados: `REF-015`.