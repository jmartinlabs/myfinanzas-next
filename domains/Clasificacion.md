# Dominio: Clasificación

**Estado:** Ola 1 · unidad 1.3.
**Requisitos cubiertos:** `CLA-001`..`CLA-005`, `CLA-008`..`CLA-010`, `CLA-013`.
**Fuera de alcance:** `CLA-006`, `CLA-007` (Partida presupuestaria, Planificación, unidad 1.5); `CLA-011`, `CLA-012`, `CLA-014` (retirados).

## Propósito

Estructurar el catálogo de clasificación del gasto y su ciclo de vida.

## Entidades y conceptos del dominio

- **Categoría:** entidad de clasificación (`CLA-004`).
- **Subcategoría:** entidad de clasificación con identidad, nombre, padre y estado (`CLA-005`).
- **Relación de clasificación:** vínculo entre Categoría y Subcategoría (`CLA-003`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Classification.Create` | Crear elemento | Alta de Categoría o Subcategoría | `CLA-001`..`CLA-005`, `CLA-013` |
| `Classification.Rename` | Renombrar elemento | Actualizar el nombre | `CLA-002`, `CLA-005`, `CLA-008`, `CLA-013` |
| `Classification.ChangeParent` | Reorganizar Subcategoría | Cambio de Categoría padre | `CLA-003`, `CLA-008`, `CLA-009`, `CLA-013` |
| `Classification.SetStatus` | Gestionar estado | Activar o desactivar | `CLA-010`, `CLA-013` |
| `Classification.GetHierarchy` | Consultar jerarquía | Jerarquía y estado vigentes | `CLA-001`, `CLA-003`..`CLA-005`, `CLA-008`, `CLA-010` |

## Propiedad de cálculos

- No calcula el gasto neto por clasificación: `Expenses.NetByClassification` (Gastos).
- No calcula la agregación por clasificación: Análisis financiero.

## Relaciones con otros dominios

- **Movimientos:** Subcategoría en el Gasto y derivación de la Categoría (`CLA-001`, `CLA-003`).
- **Gastos:** consumo de la jerarquía en el neteo (`CLA-001`, `CLA-008`, `CLA-009`).
- **Gastos compartidos:** clasificación derivada del gasto original (`CLA-001`).
- **Análisis financiero:** consultas e informes por clasificación (`CLA-001`, `CLA-008`).
- **Validación:** impacto financiero de cambios estructurales (`CLA-008`).
- **Planificación:** Partida presupuestaria (`CLA-006`).

## Invariantes (por referencia)

- Alcance y relación: `CLA-001`, `CLA-003`.
- Identidad y nombres: `CLA-002`, `CLA-005`.
- Organización: `CLA-004`.
- Histórico y reorganización: `CLA-008`, `CLA-009`.
- Ciclo de vida y rechazo: `CLA-010`, `CLA-013`.