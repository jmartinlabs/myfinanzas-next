# Dominio: Cuentas

**Estado:** Alineado con el catálogo consolidado (#38).
**Nomenclatura:** «Cuenta» es la entidad del dominio; «Saldo» designa exclusivamente la magnitud financiera de una cuenta.
**Requisitos cubiertos:** `CUE-001`..`CUE-010`.

## Propósito

Gestionar las cuentas del producto, su naturaleza, sus atributos de control, el catálogo auxiliar de entidades financieras, la apertura, la consulta única de posición financiera a cualquier fecha y su ciclo de vida.

## Entidades y conceptos del dominio

- **Cuenta:** identidad estable, nombre, naturaleza y estado (`CUE-001`..`CUE-004`, `CUE-008`).
  - Atributos de control en cuentas ordinarias: `Liquidez`, `Pockets`, `Permite salida a Exterior`, `Comprobar al validar ciclo` (solo `Efectivo`), `Finalidad` (solo `Efectivo`) y relación opcional con `Entidad financiera` (`CUE-004`).
- **Naturalezas:** `Efectivo`, `Cartera de inversión` y contraparte `Exterior` (`CUE-002`, `CUE-003`).
- **Entidad financiera:** catálogo auxiliar propio de `CUE` —sin dominio, subdominio ni maestro independiente—, con identidad estable y nombre único editable (`CUE-004`).
- **Apertura:** saldo de apertura y fecha de apertura (`CUE-005`).
- **Saldo / Posición financiera:** magnitud derivada en vivo a cualquier fecha; el saldo actual es su caso particular a la fecha del sistema (`CUE-006`, `CUE-010`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Accounts.Create` | Crear cuenta | Alta de cuenta ordinaria | `CUE-001`, `CUE-003`..`CUE-005`, `CUE-007`, `CUE-010` |
| `Accounts.Update` | Editar cuenta | Edición de cuenta ordinaria y sus atributos | `CUE-001`, `CUE-003`..`CUE-005`, `CUE-007`, `CUE-009`, `CUE-010` |
| `Accounts.SetStatus` | Gestionar estado | Activar o desactivar verificando dependencias | `CUE-008` |
| `Accounts.GetPosition` | Consultar posición | Consulta única de posición financiera a cualquier fecha | `CUE-002`, `CUE-003`, `CUE-005`, `CUE-006`, `CUE-010` |
| `Accounts.ManageFinancialEntities` | Gestionar entidades financieras | Mantenimiento del catálogo auxiliar de `Entidad financiera` en `CUE` | `CUE-004`, `CUE-007` |

## Propiedad de cálculos

- **Posición de `Efectivo`:** `Accounts.GetPosition` (`CUE-006`), incluida la posición actual a la fecha civil del sistema (`CIC-020`).
- **`Liquidez`:** magnitud derivada en vivo de la posición vigente de las cuentas elegibles (`CUE-004`, `CUE-006`).
- **Posición y valoración de `Cartera de inversión`:** Inversiones (`Investments.PortfolioPositionAtDate`, `INV-002`, `INV-003`, `INV-006`). `Accounts.GetPosition` consume directamente la posición, valoración agregada, disponibilidad, completitud y subtotales parciales de `INV`, sin duplicar cálculos ni asumir cero ante ausencias (`CUE-006`, `CUE-010`).
- **`Exterior`:** sin saldo calculable (`CUE-002`, `CUE-006`).

## Relaciones con otros dominios

- **Ciclos:** frontera inicial del seguimiento (`CIC-013`, `CIC-017`), referencia temporal del sistema (`CIC-020`), comprobación manual de saldos bancarios al validar (`CIC-005`, `CUE-004`) y marcado de ciclos validados ante modificaciones financieras (`CIC-008`..`CIC-011`, `CUE-009`).
- **Movimientos:** `Cuenta Origen`, `Cuenta Destino`, coherencia con la fecha de apertura y movimientos `Pendiente` como dependencia activa (`CUE-005`, `CUE-006`, `CUE-008`, `MOV-003`, `MOV-007`, `MOV-013`).
- **Gastos, Ingresos, Transferencias y Anticipos:** elegibilidad de cuentas por naturaleza y `Permite salida a Exterior`, y protección frente a desactivación con anticipos pendientes (`CUE-002`..`CUE-004`, `CUE-008`, `GAS-001`, `ING-001`, `TRA-001`, `TRA-ANT-004`).
- **Planificación:** destinos exclusivos de partidas de `Asignación de fondos`, saldo al corte en sugerencia `P/N` y `Cuenta` de seguimiento de Comida (`CUE-006`, `CUE-008`, `PLA-007`, `PLA-010`, `PLA-012`).
- **Inversiones:** provee la valoración, completitud y posición agregada de cada `Cartera de inversión` (`CUE-003`, `CUE-006`, `INV-001`..`INV-003`, `INV-006`).
- **Informes:** resumen de posiciones financieras por cuenta, entidad, naturaleza, `Pockets`, finalidad y liquidez, meses de cobertura y flujo de caja (`CUE-004`, `CUE-006`, `CUE-010`, `INF-004`, `INF-011`..`INF-013`).

## Invariantes (por referencia)

- Identidad, `Exterior`, naturaleza, atributos y catálogo auxiliar de `Entidad financiera`: `CUE-001`..`CUE-004`.
- Apertura y posición financiera única a cualquier fecha: `CUE-005`, `CUE-006`.
- Precisión monetaria y declaración explícita ante ausencia: `CUE-007`, `CUE-010`.
- Ciclo de vida, dependencias activas y modificación ordinaria: `CUE-008`, `CUE-009`.
