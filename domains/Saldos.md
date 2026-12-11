# Dominio: Saldos

**Estado:** Ola 1 · unidad 1.2.
**Requisitos cubiertos:** `SAL-001`..`SAL-004`, `SAL-006`, `SAL-009`..`SAL-013`.
**Fuera de alcance:** `SAL-007` y `SAL-008` (posición, unidad 2.4); `SAL-014` (valoración, Inversiones, unidad 5.5); `SAL-005` (retirado).

## Propósito

Gestionar las cuentas del producto, su naturaleza, apertura, posición de efectivo y ciclo de vida.

## Entidades y conceptos del dominio

- **Saldo:** identidad, nombre, naturaleza y estado (`SAL-001`..`SAL-004`).
  - Atributos de control: `Liquidez`, `Bolsa`, `Permite salida a Exterior` y `Finalidad` (`SAL-004`).
- **Naturalezas:** `Efectivo`, `Cartera de inversión` y `Exterior` (`SAL-003`).
- **Apertura:** saldo y fecha de apertura (`SAL-006`).
- **Clasificación por naturaleza:** no es la jerarquía de `Categoría`/`Subcategoría` (`SAL-003`, `CLA`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Balances.Create` | Crear saldo | Alta de saldo ordinario | `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-013` |
| `Balances.Update` | Editar saldo | Edición de saldo ordinario | `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-012`, `SAL-013` |
| `Balances.SetStatus` | Gestionar estado | Activar o desactivar | `SAL-011` |
| `Balances.GetPosition` *(2.4)* | Consultar posición | Posición de un saldo | `SAL-006`, `SAL-009`, `SAL-013`; `SAL-007`, `SAL-008` *(2.4)* |

## Propiedad de cálculos

- **Posición de `Efectivo`:** `Balances.GetPosition` (unidad 2.4).
- **Posición de cartera:** Inversiones (`Investments.PortfolioPositionAtDate`). `Balances.GetPosition` la consume y no re-suma valoraciones ni duplica la completitud.
- **Valoraciones y existencia de activos:** Inversiones (`SAL-014`).

## Relaciones con otros dominios

- **Ciclos:** frontera del seguimiento (`CIC-012`, `CIC-016`) y referencia temporal (`CIC-021`).
- **Validación:** efectos sobre ciclos validados (`SAL-012`, `CIC-007`..`CIC-010`).
- **Movimientos:** operaciones, pendientes y flujos (`SAL-002`, `SAL-011`, `SAL-012`).
- **Planificación:** destinos de partidas presupuestarias (`SAL-011`, `PLA-009`).
- **Inversiones:** provee `Investments.PortfolioPositionAtDate`.
- **Análisis financiero:** posición, liquidez y bolsas (`SAL-004`, `SAL-013`).
- **Puesta en marcha:** Guía Operativa y migración de datos, fuera del Process Map.

## Invariantes (por referencia)

- Identidad y naturaleza: `SAL-001`..`SAL-004`.
- Apertura e histórico: `SAL-006`, `SAL-009`.
- Precisión y ausencia: `SAL-010`, `SAL-013`.
- Ciclo de vida y edición: `SAL-011`, `SAL-012`.