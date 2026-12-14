# Dominio: Referencias

**Estado:** Alineado con el catálogo consolidado (#38).
**Requisitos cubiertos:** `REF-001`..`REF-007`.

## Propósito

Proveer el maestro transversal genérico de Referencias, gobernar su ciclo de vida y mantener la matriz única de exigencia y validación de vínculos con Movimientos.

## Entidades y conceptos del dominio

- **Referencia:** maestro genérico sin tipo ni ficha específica, con identidad estable, `Código` único normalizado (sin campo `Nombre`) y estado (`REF-001`, `REF-002`).
- **Vínculo:** relación `0..1` entre Movimiento y Referencia mediante identidad interna estable (`REF-004`).
- **Matriz de exigencia:** tabla normativa de obligatoriedad, herencia, opcionalidad o prohibición según `Tipo` y `Subtipo` de Movimiento (`REF-005`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `References.Create` | Crear Referencia | Alta genérica con `Código` único (en maestro o desde Movimientos) | `REF-001`, `REF-002`, `REF-006`, `REF-007` |
| `References.UpdateCode` | Editar código | Actualizar el `Código` único conservando identidad e histórico | `REF-002`, `REF-003`, `REF-006` |
| `References.SetStatus` | Gestionar estado | Activar o desactivar sin borrado físico | `REF-002`, `REF-003`, `REF-006` |
| `References.ValidateLink` | Validar vínculo | Exigencia y validación de `Referencia` por tipo y subtipo de Movimiento | `REF-004`..`REF-006` |
| `References.GetUsage` | Consultar uso | Movimientos vinculados a una `Referencia` | `REF-003`, `REF-004` |

## Propiedad de cálculos

- Referencias es propietaria exclusiva de la matriz de exigencia de `Referencia` por tipo y subtipo (`REF-005`).
- No calcula importes ni agregados: no calcula `Advances.Pending` (Anticipos), `SharedExpenses.*` (Gastos compartidos) ni `Investments.*` (Inversiones).

## Relaciones con otros dominios

- **Movimientos:** vínculo `0..1`, validación de exigencia y alta desde el registro (`REF-004`..`REF-007`, `MOV-003`, `MOV-006`, `MOV-009`).
- **Gastos:** `Referencia` opcional en gasto ordinario y `A reponer`, heredada si existe en devoluciones y reposiciones, y prohibida en `Amortización extraordinaria` (`REF-005`, `GAS-001`, `GAS-003`, `GAS-004`, `DEU-006`).
- **Gastos compartidos:** `Referencia` obligatoria en el gasto y heredada en recuperaciones y reembolsos; desactivación permitida (`REF-003`, `REF-005`, `GAS-CMP-001`, `GAS-CMP-003`, `GAS-CMP-004`, `GAS-CMP-006`).
- **Ingresos y Transferencias:** opcional en `Ingreso` y prohibida en `Transferencia` ordinaria (`REF-005`, `ING-001`, `TRA-001`).
- **Anticipos:** `Referencia` obligatoria en `Anticipo` y heredada en recuperaciones; desactivación permitida (`REF-003`, `REF-005`, `TRA-ANT-001`, `TRA-ANT-002`, `TRA-ANT-004`).
- **Inversiones:** identificación de activos (`Cartera` + `Referencia`) en operaciones, valoraciones y capital anterior (`REF-003`, `REF-005`, `REF-006`, `INV-001`..`INV-004`).
- **Clasificación:** ortogonal; la clasificación nunca determina la exigencia de `Referencia` (`REF-001`, `REF-005`, `CLA-003`).
- **Ciclos:** los cambios en el maestro no afectan a la validación de ciclos (`REF-003`, `CIC-011`); las correcciones sobre Movimientos se sujetan a `CIC-008`..`CIC-012` y `CIC-022` (`REF-006`).
- **Informes:** consultas históricas por `Referencia`, seguimiento de inversiones y consultas dinámicas (`REF-003`, `REF-004`, `INF-008`, `INF-014`).

## Invariantes (por referencia)

- Naturaleza, identidad, `Código` único y estado: `REF-001`, `REF-002`.
- Ciclo de vida y conservación histórica: `REF-003`.
- Vínculo y consulta de uso: `REF-004`.
- Matriz de exigencia, validación y rechazo íntegro: `REF-005`, `REF-006`.
- Alta desde Movimientos: `REF-007`.
