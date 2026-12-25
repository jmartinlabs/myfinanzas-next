# Dominio: Ingresos

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Requisitos cubiertos:** `ING-001` (`1` requisito vigente).

## Propósito

Definir la estructura, la identificación funcional por `Subtipo` opcional, el reconocimiento y el efecto económico del `Ingreso`, delimitando sus exclusiones frente a otras entradas reales y su compatibilidad con la asociación bancaria salarial 1:1 en `NOM`, sin duplicar la mecánica común de `MOV`.

## Entidades y conceptos del dominio

- **Ingreso:** especialización económica de `Movimiento` (`MOV-006`) que representa una entrada real desde `Exterior` hacia una cuenta propia de `Efectivo` con carácter de ingreso económico (`ING-001`).
- **Subtipo funcional de ingreso:** clasificación opcional (`Nómina`, `Bonus`, `Intereses`, `Promoción` o vacío) procedente del catálogo común (`ING-001`, `MOV-006`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/ingresos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Income.Recognize` | Reconocer ingreso | Validar estructura, subtipo funcional, compatibilidad salarial y efecto económico del `Ingreso` | `ING-001` |

### `Income.Recognize`

- **ID semántico estable y propósito:** `Income.Recognize` — Validar la estructura, el `Subtipo` funcional opcional, las exclusiones frente a otras entradas y el reconocimiento económico de un `Ingreso`, preservando la compatibilidad salarial cuando esté asociado a una paga (`ING-001`).
- **Entradas y resultado:** Recibe la propuesta de `Ingreso` (o corrección de uno `Activo`) con `Cuenta Origen`, `Cuenta Destino` y `Subtipo` opcional; devuelve la calificación económica validada o rechazo íntegro (`ING-001`).
- **Validaciones locales:** Admisión exclusiva de los subtipos funcionales vigentes (o ausencia de subtipo), prohibición de `Subcategoría`, `Categoría`, `Partida` y `Agrupador`, distinción entre `Promoción` y devolución comercial, y exclusión de entradas que no constituyen ingreso económico (`ING-001`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-006`, `MOV-009`, `MOV-017`) para la mecánica común, el catálogo de subtipos y la prohibición de `Agrupador`; **Cuentas** (`CUE`, `CUE-002`..`CUE-004`) mediante `Accounts.GetAccount` para validar `Exterior` y `Cuenta Destino` `Efectivo` `Activa`; **Nómina** (`NOM`, `NOM-005`) para la compatibilidad estricta de asociación bancaria 1:1 en `Nómina` y `Bonus`, incluida su preservación en corrección. *Invocada o consumida por:* **Nómina** (`NOM`, `NOM-005`, `NOM-007`) e **Informes** (`INF`, `INF-002`, `INF-004`, `INF-012`).
- **Requisitos asociados:** `ING-001`.

## Propiedad de cálculos

- No posee cálculos agregados propios: define el reconocimiento económico de `Ingreso` (`ING-001`).
- **No calcula saldos ni posiciones de cuentas:** `Accounts.GetPosition` (`CUE-006`).
- **No calcula magnitudes salariales ni fiscales:** `NOM` (`NOM-006`..`NOM-009`).
- **No calcula agregaciones de periodo ni flujo de caja:** `INF` (`INF-002`, `INF-004`, `INF-012`).

## Relaciones con otros dominios

- **Movimientos (`MOV`):** aporta la mecánica común, el catálogo de subtipos, la corrección en estado `Activo` y la prohibición de `Agrupador` (`MOV-006`, `MOV-009`, `MOV-017`).
- **Cuentas (`CUE`):** validación de `Exterior` y de `Cuenta Destino` `Efectivo` `Activa` (`Accounts.GetAccount`), e impacto en saldo (`Accounts.GetPosition`) (`CUE-002`..`CUE-004`, `CUE-006`).
- **Clasificación (`CLA`) y Planificación (`PLA`):** excluidas expresamente en `Ingreso` (`CLA-001`, `PLA-001`).
- **Nómina (`NOM`):** asociación bancaria 1:1 exclusiva para los subtipos `Nómina` y `Bonus` y derivación de neto desde el ingreso asociado (`NOM-005`, `NOM-007`).
- **Gastos (`GAS`), Inversiones (`INV`), Transferencias (`TRA`) y Préstamos y Deudas (`DEU`):** delimitación explícita que excluye del concepto de `Ingreso` a `Devolución de gasto` (`GAS-003`), `Recuperación de inversión` (`INV-001`), transferencias ordinarias (`TRA-001`), `Devolución de préstamo` (`DEU-011`) y `Aportación a gasto` (`DEU-012`, `GAS-002`).
- **Informes (`INF`):** consumo del reconocimiento económico de ingresos en agregaciones y flujo de caja (`INF-002`, `INF-004`, `INF-012`).

## Invariantes (por referencia)

- Estructura, subtipos funcionales, compatibilidad salarial, reconocimiento económico y exclusiones del `Ingreso`: `ING-001`.
