# Dominio: Cuentas

**Estado:** Fase 1 (piloto aprobado, ampliado en cierre de Fase 2), alineado con el catálogo normativo vigente (`requirements/`).
**Nomenclatura:** «Cuenta» es la entidad del dominio; «Saldo» designa exclusivamente la magnitud financiera de una cuenta.
**Requisitos cubiertos:** `CUE-001`..`CUE-010` (`10` requisitos vigentes).

## Propósito

Gestionar las cuentas del producto, su naturaleza, sus atributos de control, el catálogo auxiliar propio de entidades financieras, la apertura, la consulta de datos y atributos sin cálculo de posición, la consulta única en vivo de posición financiera a cualquier fecha, la magnitud derivada `Liquidez` y su ciclo de vida sin borrado físico.

## Entidades y conceptos del dominio

- **Cuenta:** identidad estable, nombre editable, naturaleza (`Efectivo`, `Cartera de inversión` o contraparte `Exterior`) y estado (`Activa` / `Inactiva`) (`CUE-001`..`CUE-003`, `CUE-008`).
  - Atributos de control en cuentas ordinarias: `Liquidez`, `Pockets`, `Permite salida a Exterior`, `Comprobar al validar ciclo` (solo `Efectivo`), `Finalidad` opcional (solo `Efectivo`) y relación opcional con `Entidad financiera` (`CUE-004`).
- **Entidad financiera:** catálogo auxiliar propio de `CUE`, sin dominio ni subdominio independiente, con identidad estable y nombre único editable (`CUE-004`).
- **Apertura:** saldo de apertura y fecha de apertura (`CUE-005`).
- **Saldo / Posición financiera:** magnitud derivada en vivo a cualquier fecha (el saldo actual es su caso particular a la fecha civil del sistema) (`CUE-006`, `CUE-010`).
- **Liquidez:** magnitud derivada en vivo a partir de la posición de las cuentas elegibles (`CUE-004`, `CUE-006`, `CUE-010`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/cuentas.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Accounts.Create` | Crear cuenta | Alta de cuenta ordinaria con naturaleza, atributos, apertura y entidad financiera opcional | `CUE-001`..`CUE-005`, `CUE-007`, `CUE-010` |
| `Accounts.Update` | Editar cuenta | Modificación ordinaria de nombre, atributos, apertura y relación con entidad financiera | `CUE-001`..`CUE-005`, `CUE-007`, `CUE-009`, `CUE-010` |
| `Accounts.SetStatus` | Gestionar estado | Activar o desactivar sin borrado físico previa verificación de dependencias activas | `CUE-002`, `CUE-006`, `CUE-008` |
| `Accounts.GetAccount` | Consultar cuenta(s) | Consulta de solo lectura de una cuenta por identificador o filtrado por atributos sin calcular posiciones financieras | `CUE-001`..`CUE-005`, `CUE-008`, `CUE-010` |
| `Accounts.GetPosition` | Consultar posición | Consulta única en vivo de la posición financiera de una cuenta a cualquier fecha | `CUE-002`, `CUE-003`, `CUE-005`, `CUE-006`, `CUE-010` |
| `Accounts.GetLiquidity` | Consultar liquidez | Cálculo en vivo de `Liquidez` reutilizando `Accounts.GetPosition` sobre cuentas elegibles | `CUE-004`, `CUE-006`, `CUE-008`, `CUE-010` |
| `Accounts.ManageFinancialEntities` | Gestionar entidades financieras | Alta y mantenimiento del catálogo auxiliar propio de `Entidad financiera` | `CUE-004`, `CUE-007` |

### `Accounts.Create`

- **ID semántico estable y propósito:** `Accounts.Create` — Dar de alta una cuenta ordinaria con identidad estable, naturaleza, atributos de control, apertura opcional y relación opcional con `Entidad financiera` (`CUE-001`..`CUE-005`).
- **Entradas y resultado:** Recibe nombre, naturaleza, atributos de control, relación opcional con `Entidad financiera` y datos de apertura opcionales; devuelve la cuenta creada con su identidad estable (con aviso ante nombre duplicado si procede) o rechazo íntegro (`CUE-001`, `CUE-004`, `CUE-005`, `CUE-007`).
- **Validaciones locales:** Validez del nombre (`CUE-001`), restricción sobre `Exterior` (`CUE-002`), naturaleza y aplicabilidad de atributos (`CUE-003`, `CUE-004`), existencia de `Entidad financiera` si se informa (`CUE-004`), consistencia de apertura (`CUE-005`), precisión monetaria y validez civil (`CUE-007`), y tratamiento de ausencias (`CUE-010`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CUE-001`..`CUE-005`, `CUE-007`, `CUE-010`.

### `Accounts.Update`

- **ID semántico estable y propósito:** `Accounts.Update` — Modificar el nombre, los atributos de control, los datos de apertura, la relación con `Entidad financiera` o la naturaleza (cuando sea elegible, `CUE-009`) de una cuenta ordinaria existente, preservando su identidad e historial.
- **Entradas y resultado:** Recibe el identificador de la cuenta y los cambios solicitados; devuelve la cuenta actualizada (con aviso ante nombre duplicado si procede) o rechazo íntegro (`CUE-001`, `CUE-007`, `CUE-009`).
- **Validaciones locales:** Restricción sobre `Exterior` (`CUE-002`), validez del nombre (`CUE-001`), aplicabilidad de atributos según naturaleza (`CUE-003`, `CUE-004`), existencia de `Entidad financiera` si se informa (`CUE-004`), consistencia de apertura (`CUE-005`), precisión monetaria y validez civil (`CUE-007`), y tratamiento de ausencias (`CUE-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-007`, `MOV-013`) para comprobar compatibilidad con la fecha de apertura (`CUE-005`) y detectar uso previo para aplicar la restricción de cambio de naturaleza (`CUE-009`); **Inversiones** (`INV`, `INV-001`) para detectar operaciones previas que apliquen la restricción de cambio de naturaleza (`CUE-009`); **Ciclos** (`CIC`, `CIC-008`..`CIC-011`) para la advertencia previa y el marcado de ciclos validados ante cambios con efecto financiero (`CUE-009`).
- **Requisitos asociados:** `CUE-001`..`CUE-005`, `CUE-007`, `CUE-009`, `CUE-010`.

### `Accounts.SetStatus`

- **ID semántico estable y propósito:** `Accounts.SetStatus` — Activar o desactivar una cuenta ordinaria conforme al ciclo de vida sin borrado físico (`CUE-008`).
- **Entradas y resultado:** Recibe el identificador de la cuenta, el estado destino y, cuando proceda, la confirmación tras la advertencia previa; devuelve la cuenta con el estado actualizado o rechazo íntegro (`CUE-008`).
- **Validaciones locales:** Restricción sobre `Exterior` (`CUE-002`), advertencia por posición mediante `Accounts.GetPosition` (`CUE-006`, `CUE-008`) y reglas del ciclo de vida sin borrado físico (`CUE-008`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`) mediante `Movements.Query`, **Planificación** (`PLA`, `PLA-010`) mediante `Planning.GetCyclePlan` y **Préstamos y Deudas** (`DEU`, `DEU-009`) mediante `Debts.ValidateAccountDependencies`, así como cualquier otra relación operativa vigente, para verificar dependencias activas (`CUE-008`).
- **Requisitos asociados:** `CUE-002`, `CUE-006`, `CUE-008`.

### `Accounts.GetAccount`

- **ID semántico estable y propósito:** `Accounts.GetAccount` — Consultar en solo lectura los datos y atributos de una cuenta por identificador individual o listar cuentas filtrando por sus atributos (identidad, nombre, naturaleza, estado, atributos de control, apertura y relación opcional con `Entidad financiera`) sin calcular posiciones financieras (`CUE-001`..`CUE-005`, `CUE-008`, `CUE-010`).
- **Entradas y resultado:** Recibe el identificador de la cuenta o filtros por atributos (`Estado`, `Naturaleza`, `Liquidez`, `Pockets`, `Permite salida a Exterior`, `Comprobar al validar ciclo`, `Finalidad`, `Entidad financiera` e inclusión/exclusión de `Exterior`); devuelve la(s) cuenta(s) coincidente(s) con sus datos de identidad, nombre, naturaleza, estado, atributos de control, datos de apertura y relación opcional con `Entidad financiera` (preservando la distinción explícita ante ausencias), o error explícito si un identificador concreto no existe (`CUE-001`..`CUE-005`, `CUE-008`, `CUE-010`).
- **Validaciones locales:** Existencia del identificador consultado o validez de los filtros de atributo (`CUE-001`..`CUE-004`), aplicabilidad de atributos según naturaleza y condición/inclusión de `Exterior` (`CUE-002`..`CUE-004`), reflejo del estado vigente (`CUE-008`) y preservación explícita de ausencias en datos opcionales o apertura (`CUE-005`, `CUE-010`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CUE-001`..`CUE-005`, `CUE-008`, `CUE-010`.

### `Accounts.GetPosition`

- **ID semántico estable y propósito:** `Accounts.GetPosition` — Proveer la consulta única en vivo de la posición financiera de una cuenta a cualquier fecha `D`, incluido el saldo actual a la fecha civil del sistema y el corte de inicio de ciclo (`CUE-006`, `CUE-010`).
- **Entradas y resultado:** Recibe el identificador de la cuenta y la fecha consultada `D` (o referencia de fecha actual / corte de inicio de ciclo); devuelve su posición financiera en vivo, con calificación explícita de disponibilidad o ausencia y metadatos de completitud aplicables (`CUE-006`, `CUE-010`).
- **Validaciones locales:** Validez civil de la fecha consultada (`CUE-006`), selección de cálculo por naturaleza (`CUE-002`, `CUE-003`, `CUE-006`), tratamiento de apertura y corte (`CUE-005`, `CUE-006`) y distinción explícita ante ausencia (`CUE-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-017`) para los movimientos computables de `Efectivo` (`CUE-006`); **Inversiones** (`INV`, `INV-002`, `INV-003`, `INV-006`, `INV-007`) para la valoración agregada, disponibilidad y completitud de `Cartera de inversión` (`CUE-003`, `CUE-006`, `CUE-010`); **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para la referencia temporal actual y la frontera inicial del seguimiento (`CUE-006`).
- **Requisitos asociados:** `CUE-002`, `CUE-003`, `CUE-005`, `CUE-006`, `CUE-010`.

### `Accounts.GetLiquidity`

- **ID semántico estable y propósito:** `Accounts.GetLiquidity` — Calcular en vivo la magnitud derivada `Liquidez` sobre las cuentas elegibles reutilizando `Accounts.GetPosition` (`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`).
- **Entradas y resultado:** Recibe la solicitud de cálculo agregado de `Liquidez` (con la referencia temporal aplicable); devuelve la magnitud derivada en vivo o la declaración explícita de no disponibilidad ante ausencia de cuentas elegibles o falta de posición en alguna de ellas (`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`).
- **Validaciones locales:** Elegibilidad de cuentas activas con atributo `Liquidez` (`CUE-004`, `CUE-008`), reutilización interna de `Accounts.GetPosition` sin duplicar el cálculo de posición (`CUE-006`) y tratamiento explícito de ausencias y no disponibilidad conforme a `CUE-006` y `CUE-010`.
- **Dependencias de otros dominios:** Ninguna (no duplica el cálculo de posición ni sus dependencias directas en `MOV`, `INV` o `CIC`). *Reutilización interna:* `Accounts.GetPosition` provee la posición en vivo y su estado de disponibilidad para cada cuenta elegible (`CUE-006`, `CUE-010`).
- **Requisitos asociados:** `CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`.

### `Accounts.ManageFinancialEntities`

- **ID semántico estable y propósito:** `Accounts.ManageFinancialEntities` — Gestionar el catálogo auxiliar propio de `Entidad financiera` (alta y edición de nombre) para su uso opcional en cuentas ordinarias (`CUE-004`).
- **Entradas y resultado:** Recibe los datos de alta o renombrado de una `Entidad financiera`; devuelve la entidad creada o actualizada con su identidad estable, o rechazo íntegro (`CUE-004`, `CUE-007`).
- **Validaciones locales:** Obligatoriedad y unicidad de nombre y preservación de identidad estable conforme a `CUE-004`, y rechazo íntegro ante invalidez (`CUE-004`, `CUE-007`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CUE-004`, `CUE-007`.

## Propiedad de cálculos

- **Posición de `Efectivo`:** `Accounts.GetPosition` (`CUE-006`), incluido el saldo actual a la fecha civil del sistema (`CIC-020`) y el corte de inicio de ciclo.
- **`Liquidez`:** `Accounts.GetLiquidity` (`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`), magnitud derivada en vivo que reutiliza `Accounts.GetPosition` sobre las cuentas elegibles sin duplicar el cálculo de posición ni sus dependencias directas.
- **Posición y valoración de `Cartera de inversión`:** propiedad de Inversiones (`INV-002`, `INV-003`, `INV-006`, `INV-007`). `Accounts.GetPosition` consume directamente su resultado, disponibilidad, completitud y subtotales parciales sin duplicar cálculos ni asumir cero ante ausencias (`CUE-006`, `CUE-010`).
- **`Exterior`:** sin saldo calculable (`CUE-002`, `CUE-006`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** frontera inicial del seguimiento (`CIC-013`, `CIC-017`), referencia temporal del sistema (`CIC-020`), comprobación manual de saldos bancarios al validar o revalidar (`CIC-005`, `CUE-004`) y marcado de ciclos validados ante modificaciones financieras (`CIC-008`..`CIC-011`, `CUE-009`).
- **Movimientos (`MOV`):** cuentas origen y destino, coherencia con fecha de apertura y movimientos `Pendiente` como dependencia activa (`CUE-005`, `CUE-006`, `CUE-008`, `MOV-003`, `MOV-007`, `MOV-013`, `MOV-017`).
- **Gastos (`GAS`), Ingresos (`ING`) y Transferencias (`TRA`):** elegibilidad de cuentas por naturaleza y `Permite salida a Exterior` (`CUE-002`..`CUE-004`, `GAS-001`, `GAS-003`, `ING-001`, `TRA-001`).
- **Préstamos y Deudas (`DEU`):** protección frente a desactivación ante obligaciones vigentes y dependencias activas, y reflejo real de liquidaciones y cuotas en la posición (`CUE-006`, `CUE-008`, `DEU-005`, `DEU-009`, `DEU-011`, `DEU-012`).
- **Planificación (`PLA`):** destinos exclusivos de `Asignación de fondos`, saldo al corte en sugerencia `P/N` y `Cuenta` de seguimiento de Comida (`CUE-006`, `CUE-008`, `PLA-007`, `PLA-010`, `PLA-012`).
- **Inversiones (`INV`):** provee valoración, completitud y posición agregada de cada `Cartera de inversión` (`CUE-003`, `CUE-006`, `INV-001`..`INV-003`, `INV-006`, `INV-007`).
- **Informes (`INF`):** resumen de posiciones financieras por cuenta, entidad, naturaleza, `Pockets`, finalidad y liquidez, meses de cobertura y flujo de caja (`CUE-004`, `CUE-006`, `CUE-010`, `INF-004`, `INF-010`..`INF-012`).

## Invariantes (por referencia)

- Identidad, `Exterior`, naturaleza, atributos y catálogo auxiliar de `Entidad financiera`: `CUE-001`..`CUE-004`.
- Apertura, posición financiera única a cualquier fecha y `Liquidez`: `CUE-005`, `CUE-006`.
- Precisión monetaria y declaración explícita ante ausencia: `CUE-007`, `CUE-010`.
- Ciclo de vida, dependencias activas y modificación ordinaria: `CUE-008`, `CUE-009`.
