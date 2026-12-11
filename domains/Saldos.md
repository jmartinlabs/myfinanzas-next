# Dominio: Saldos

**Estado:** Profundización ola 1 (bloque 2), unidad 1.2.
**Requisitos cubiertos:** `SAL-001`..`SAL-004`, `SAL-006`, `SAL-009`..`SAL-013`.
**Fuera de alcance:** `SAL-007` y `SAL-008` (posición, unidad 2.4); `SAL-014` (valoración, Inversiones, unidad 5.5); `SAL-005` (retirado).

## Propósito

Gestionar las cuentas del producto, su naturaleza, apertura, posición de efectivo y ciclo de vida, distinguiendo la ausencia de información del cero real.

## Entidades y conceptos del dominio

- **Saldo:** identidad estable, nombre editable, naturaleza, estado y atributos de control (`SAL-001`..`SAL-004`).
- **Naturalezas:** `Efectivo`, `Cartera de inversión` y `Exterior` (`SAL-003`).
- **Atributos de control:** `Estado`, `Liquidez`, `Bolsa`, `Permite salida a Exterior` y `Finalidad` (`SAL-004`).
- **Apertura:** saldo y fecha de apertura (`SAL-006`).

## Responsabilidades

- Mantener el maestro de saldos y su identidad (`SAL-001`..`SAL-004`).
- Gestionar la apertura y la ausencia de información (`SAL-006`, `SAL-009`, `SAL-013`).
- Proveer la posición de `Efectivo` y delegar la de cartera (`SAL-007`/`SAL-008`, unidad 2.4).
- Gestionar el ciclo de vida sin borrado (`SAL-011`).
- Editar sin reescribir la historia y proteger la naturaleza (`SAL-012`).
- Aplicar precisión monetaria y rechazo íntegro (`SAL-010`).

## Capacidades

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Balances.Create` | Crear saldo | Alta de saldo ordinario | `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-013` |
| `Balances.Update` | Editar saldo | Edición de nombre, atributos y apertura | `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-012`, `SAL-013` |
| `Balances.SetStatus` | Gestionar estado | Activar o desactivar | `SAL-011` |
| `Balances.GetPosition` *(2.4)* | Consultar posición | Efectivo; cartera delegada a Inversiones | `SAL-006`, `SAL-009`, `SAL-013` *(+ `SAL-007`/`SAL-008` en 2.4)* |

## Propiedad de cálculos

- **Posición de `Efectivo`:** `Balances.GetPosition` (unidad 2.4; `SAL-007`/`SAL-008` fuera de alcance).
- **Posición de `Cartera de inversión`:** `Investments.PortfolioPositionAtDate` (Inversiones, unidad 5.5). `Balances.GetPosition` la consume y no re-suma valoraciones ni duplica la completitud.
- **Valoraciones y existencia de activos:** Inversiones (`SAL-014`).

No pertenecen a este dominio:

- La jerarquía de Clasificación (`CLA`).
- La asignación de ciclos y la frontera temporal (`CIC-012`, `CIC-016`).
- El marcado de ciclos validados (`CIC-007`..`CIC-010`), que corresponde a Validación.

## Relaciones con otros dominios

- **Ciclos:** frontera del seguimiento y referencia temporal (`CIC-012`, `CIC-021`).
- **Validación:** efectos sobre ciclos validados (`SAL-012`, `CIC-007`..`CIC-010`).
- **Movimientos:** operaciones, pendientes y flujos (`SAL-002`, `SAL-011`, `SAL-012`).
- **Planificación:** destinos de partidas presupuestarias (`SAL-011`, `PLA-009`).
- **Inversiones:** posición agregada de cartera (`Investments.PortfolioPositionAtDate`).
- **Análisis financiero:** posición, liquidez y bolsas (`SAL-004`, `SAL-013`).
- **Puesta en marcha:** Guía Operativa y migración de datos, fuera del Process Map.

## Decisiones de diseño

- `Exterior`: `SAL-002`.
- Ciclo de vida en `Balances.SetStatus`: `SAL-011`.
- Posición de cartera delegada en Inversiones: `SAL-007`/`SAL-008` (2.4), `SAL-014`.
- Valoraciones en Inversiones: `SAL-014`.

## Invariantes (por referencia)

- Identidad y naturaleza: `SAL-001`..`SAL-004`.
- Apertura: `SAL-006`.
- Histórico: `SAL-009`.
- Precisión: `SAL-010`.
- Ciclo de vida: `SAL-011`.
- Edición: `SAL-012`.
- Ausencia y cero: `SAL-013`.