# Dominio: Clasificación

**Estado:** Profundización ola 1 (bloque 2), unidad 1.3.
**Requisitos cubiertos:** `CLA-001`..`CLA-005`, `CLA-008`..`CLA-010`, `CLA-013`.
**Fuera de alcance:** `CLA-006`, `CLA-007` (Partida presupuestaria, Planificación, unidad 1.5); `CLA-011`, `CLA-012`, `CLA-014` (retirados).

## Propósito

Estructurar en qué se gasta el dinero mediante una jerarquía única de dos niveles, con identidad estable y conservación histórica en vivo.

## Entidades y conceptos del dominio

- **Categoría:** nivel organizativo con identidad, nombre y estado (`CLA-004`).
- **Subcategoría:** unidad de imputación del gasto con identidad, nombre, padre y estado (`CLA-005`).
- **Jerarquía de dos niveles:** `Categoría` → `Subcategoría` (`CLA-003`).

## Responsabilidades

- Mantener el catálogo único de clasificación (`CLA-001`..`CLA-005`).
- Garantizar la jerarquía y la derivación de la Categoría (`CLA-003`).
- Conservar el histórico en vivo ante renombrados y reorganizaciones (`CLA-008`, `CLA-009`).
- Gestionar el ciclo de vida sin borrado ni fusión (`CLA-010`).
- Rechazar operaciones inválidas y advertir duplicados (`CLA-013`).

## Capacidades

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Classification.Create` | Crear elemento | Alta de Categoría o Subcategoría | `CLA-001`..`CLA-005`, `CLA-013` |
| `Classification.Rename` | Renombrar elemento | Cambio de nombre | `CLA-002`, `CLA-005`, `CLA-008`, `CLA-013` |
| `Classification.ChangeParent` | Reorganizar Subcategoría | Cambio de Categoría padre | `CLA-003`, `CLA-008`, `CLA-009`, `CLA-013` |
| `Classification.SetStatus` | Gestionar estado | Activar o desactivar | `CLA-010`, `CLA-013` |
| `Classification.GetHierarchy` | Consultar jerarquía | Jerarquía y estado vigentes | `CLA-001`, `CLA-003`..`CLA-005`, `CLA-008`, `CLA-010` |

## Propiedad de cálculos

Clasificación **no posee cálculos financieros**. Solo provee la jerarquía y el estado vigentes:

- El gasto neto por clasificación es de **Gastos** (`Expenses.NetByClassification`).
- La agregación e informes por clasificación son de **Análisis financiero**.
- La Partida presupuestaria es de **Planificación** y es independiente.
- El marcado de ciclos validados es de **Validación**.

## Relaciones con otros dominios

- **Movimientos:** Subcategoría en el Gasto y derivación de la Categoría (`CLA-001`, `CLA-003`).
- **Gastos:** consumo de la jerarquía en el neteo (`CLA-001`, `CLA-008`, `CLA-009`).
- **Gastos compartidos:** clasificación derivada del gasto original (`CLA-001`).
- **Análisis financiero:** consultas e informes por clasificación (`CLA-001`, `CLA-008`).
- **Validación:** impacto financiero de cambios estructurales (`CLA-008`).
- **Planificación:** Partida presupuestaria independiente (`CLA-001`, `CLA-006`).
- **Proceso relacionado:** `PF-003` (*Registrar un movimiento*).

## Decisiones de diseño

- Cinco capacidades por intención, sin `Manage`.
- `ChangeParent`: `CLA-009`.
- `SetStatus`: `CLA-010`.
- Categoría organizativa: `CLA-004`.
- Partida presupuestaria independiente: `CLA-006`.

## Invariantes (por referencia)

- Alcance y jerarquía: `CLA-001`, `CLA-003`.
- Identidad y nombres: `CLA-002`, `CLA-005`.
- Categoría organizativa: `CLA-004`.
- Conservación histórica: `CLA-008`.
- Reorganización y significado: `CLA-009`.
- Ciclo de vida: `CLA-010`.
- Rechazo: `CLA-013`.