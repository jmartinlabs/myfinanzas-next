# Dominio: Clasificación

**Estado:** Alineado con el catálogo consolidado (#38).
**Requisitos cubiertos:** `CLA-001`..`CLA-006`.

## Propósito

Estructurar de forma exclusivamente organizativa el catálogo de clasificación del gasto (`Categoría` → `Subcategoría`) y su ciclo de vida.

## Entidades y conceptos del dominio

- **Categoría:** entidad organizativa de agrupación con identidad estable, nombre y estado (`CLA-002`, `CLA-003`).
- **Subcategoría:** unidad de imputación del gasto con identidad estable, nombre, `Categoría` padre y estado (`CLA-001`..`CLA-003`).
- **Relación de clasificación:** jerarquía única de dos niveles (`Categoría` → `Subcategoría`) (`CLA-003`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Classification.Create` | Crear elemento | Alta de `Categoría` o `Subcategoría` | `CLA-001`..`CLA-003`, `CLA-006` |
| `Classification.Rename` | Renombrar elemento | Actualizar el nombre conservando identidad e histórico | `CLA-002`..`CLA-004`, `CLA-006` |
| `Classification.ChangeParent` | Reorganizar Subcategoría | Cambio de `Categoría` padre en vivo | `CLA-003`, `CLA-004`, `CLA-006` |
| `Classification.SetStatus` | Gestionar estado | Activar o desactivar sin borrado ni fusión | `CLA-004`..`CLA-006` |
| `Classification.GetHierarchy` | Consultar jerarquía | Jerarquía y estado vigentes | `CLA-001`, `CLA-003`..`CLA-005` |

## Propiedad de cálculos

- Clasificación es exclusivamente organizativa y no calcula importes (`CLA-004`).
- No calcula el gasto neto por clasificación: `Expenses.NetByClassification` (`GAS-002`).
- No calcula agregaciones ni informes por clasificación: Informes (`INF-002`, `INF-004`).

## Relaciones con otros dominios

- **Movimientos:** `Subcategoría` en `Gasto` y derivación automática de `Categoría` (`CLA-001`, `CLA-003`, `MOV-003`); cambiar la `Subcategoría` imputada a un movimiento concreto se rige por Movimientos y Ciclos (`CLA-004`, `MOV-009`, `CIC-022`).
- **Gastos:** consumo de la jerarquía en el gasto neto y derivación en `Devolución de gasto` (`CLA-001`, `CLA-004`, `GAS-001`..`GAS-003`).
- **Gastos compartidos:** clasificación derivada del `Gasto compartido` original en recuperaciones y reembolsos (`CLA-001`, `GAS-CMP-003`, `GAS-CMP-006`).
- **Deudas:** usan la clasificación en cuotas ordinarias y en `Amortización extraordinaria`; la exigencia se rige por `CLA-001`, `DEU-005` y `DEU-006`.
- **Planificación:** independiente del maestro de `Partida` (`CLA-001`, `PLA-001`).
- **Ciclos:** las operaciones organizativas del catálogo no afectan a la validación de ciclos (`CLA-004`, `CIC-011`).
- **Informes:** consultas y agregaciones en vivo por `Categoría` y `Subcategoría` (`CLA-001`, `CLA-004`, `INF-002`, `INF-004`, `INF-014`).

## Invariantes (por referencia)

- Alcance, identidad y jerarquía: `CLA-001`..`CLA-003`.
- Carácter organizativo, reorganización y conservación histórica: `CLA-004`.
- Ciclo de vida y rechazo íntegro: `CLA-005`, `CLA-006`.
