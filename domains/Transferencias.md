# Dominio: Transferencias

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Requisitos cubiertos:** `TRA-001` (`1` requisito vigente).

## Propósito

Definir la estructura, el registro y el efecto financiero de la `Transferencia` ordinaria entre dos cuentas propias de `Efectivo` —incluida la elegibilidad de la casilla booleana `Anticipo`, cuyas reglas de obligación residen en `DEU`—, delimitando sus fronteras frente a pagos a terceros y frente a las cuatro modalidades contextuales de `Transferencia`, sin duplicar la mecánica común de `MOV`.

## Entidades y conceptos del dominio

- **Transferencia ordinaria:** especialización de `Movimiento` (`MOV-006`) de traslado interno entre cuentas propias de `Efectivo` (`TRA-001`).
- **Casilla `Anticipo`:** marca booleana en transferencias ordinarias elegibles vinculada a `DEU · Interna` (`TRA-001`, `DEU-004`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/transferencias.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Transfers.ExecuteOrdinary` | Ejecutar transferencia ordinaria | Validar estructura, cuentas, efecto financiero neutro y elegibilidad de la casilla `Anticipo` | `TRA-001` |

### `Transfers.ExecuteOrdinary`

- **ID semántico estable y propósito:** `Transfers.ExecuteOrdinary` — Validar la estructura, el efecto financiero interno neutro y la elegibilidad de la casilla `Anticipo` de una `Transferencia` ordinaria (`TRA-001`).
- **Entradas y resultado:** Recibe la propuesta de `Transferencia` ordinaria y su marca opcional `Anticipo`; devuelve el traslado interno validado o rechazo íntegro (`TRA-001`).
- **Validaciones locales:** Estructura, atributos excluidos, neutralidad económica y elegibilidad de la casilla `Anticipo` conforme a `TRA-001`.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-017`) para mecánica común, estados y restricciones de `Agrupador`; **Cuentas** (`CUE`, `CUE-002`..`CUE-004`) mediante `Accounts.GetAccount` para elegibilidad de cuentas propias y exclusión de `Exterior`; **Préstamos y Deudas** (`DEU`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`) para el ciclo de vida y efectos de `Anticipo` en `DEU · Interna`. *Invocada o consumida por:* **Gastos** (`GAS`, `GAS-004`), **Planificación** (`PLA`, `PLA-009`, `PLA-010`, `PLA-012`) e **Informes** (`INF`, `INF-011`).
- **Requisitos asociados:** `TRA-001`.

## Propiedad de cálculos

- No posee cálculos propios: es un traslado interno neutro (`TRA-001`).
- **No calcula saldos ni posiciones de cuentas:** `Accounts.GetPosition` (`CUE-006`).
- **No calcula pendientes internos ni situaciones de `Anticipo`:** `Debts.PositionsAtDate` (`DEU-007`, `DEU-009`).
- **No calcula el flujo de caja:** `INF` (`INF-011`).

## Relaciones con otros dominios

- **Movimientos (`MOV`):** mecánica común, catálogo de tipos y subtipos, estado `Pendiente` y prohibición de `Agrupador` (`MOV-006`, `MOV-013`, `MOV-017`).
- **Cuentas (`CUE`):** validación de cuentas propias `Efectivo` `Activa`s y exclusión de `Exterior` (`Accounts.GetAccount`), e impacto simétrico en posiciones (`Accounts.GetPosition`) (`CUE-002`..`CUE-004`, `CUE-006`).
- **Clasificación (`CLA`) y Planificación (`PLA`):** excluidas como atributos propios de la transferencia (`CLA-001`, `PLA-001`); `PLA-009`, `PLA-010` y `PLA-012` interactúan con las transferencias generadas al confirmar planificación y con la casilla `Anticipo`.
- **Gastos (`GAS`) e Ingresos (`ING`):** no computa como gasto ni ingreso (`GAS-001`, `GAS-002`, `ING-001`); `GAS-004` coordina transferencias de financiación asociada; `GAS-003` gobierna la modalidad contextual `Devolución de gasto`.
- **Inversiones (`INV`):** distinción frente a pagos a terceros con finalidad de inversión (`INV-001`).
- **Préstamos y Deudas (`DEU`):** gobierna las reglas de la casilla `Anticipo` (`DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`) y las modalidades contextuales `Devolución de préstamo` (`DEU-011`), `Aportación a gasto` y `Reembolso a participante` (`DEU-012`).
- **Ciclos (`CIC`):** ventana de modificación aplicable al ciclo de vida de la casilla `Anticipo` (`CIC-022`).
- **Informes (`INF`):** reflejo neutro global en flujo de caja (`INF-011`).

## Invariantes (por referencia)

- Estructura, cuentas elegibles, neutralidad económica, distinción frente a pagos a terceros, casilla `Anticipo` y delegación de modalidades contextuales: `TRA-001`.
