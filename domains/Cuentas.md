# Dominio: Cuentas

**Estado:** Fase 1 (piloto detallado para validación de formato y granularidad), alineado con `main@723aaef9`.
**Nomenclatura:** «Cuenta» es la entidad del dominio; «Saldo» designa exclusivamente la magnitud financiera de una cuenta.
**Requisitos cubiertos:** `CUE-001`..`CUE-010` (`10` requisitos vigentes).

## Propósito

Gestionar las cuentas del producto, su naturaleza, sus atributos de control, el catálogo auxiliar propio de entidades financieras, la apertura, la consulta única en vivo de posición financiera a cualquier fecha (incluida `Liquidez`) y su ciclo de vida sin borrado físico.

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
| `Accounts.GetPosition` | Consultar posición | Consulta única en vivo de la posición financiera a cualquier fecha y de `Liquidez` | `CUE-002`..`CUE-006`, `CUE-008`, `CUE-010` |
| `Accounts.ManageFinancialEntities` | Gestionar entidades financieras | Alta y mantenimiento del catálogo auxiliar propio de `Entidad financiera` | `CUE-004`, `CUE-007` |

### `Accounts.Create`

- **ID semántico estable y propósito:** `Accounts.Create` — Dar de alta una cuenta ordinaria con su identidad estable, naturaleza, atributos independientes, datos de apertura opcionales y relación opcional con una entidad financiera.
- **Entradas y resultado:** Recibe nombre, naturaleza (`Efectivo` o `Cartera de inversión`), atributos de control aplicables, relación opcional con `Entidad financiera`, saldo y fecha de apertura opcionales; devuelve la cuenta creada con identidad estable (más advertencia no bloqueante ante nombre duplicado) o rechazo íntegro.
- **Validaciones locales:** Nombre no vacío; exclusión de creación de `Exterior`; aplicabilidad de `Finalidad` y `Comprobar al validar ciclo` según naturaleza; existencia de la `Entidad financiera` si se informa; exactitud monetaria al céntimo y validez de fecha civil; obligatoriedad de fecha de apertura cuando se informa saldo de apertura; preservación explícita de ausencias sin rellenar con cero ni fecha actual.
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CUE-001`..`CUE-005`, `CUE-007`, `CUE-010`.

### `Accounts.Update`

- **ID semántico estable y propósito:** `Accounts.Update` — Modificar el nombre, los atributos de control, los datos de apertura o la relación con entidad financiera de una cuenta ordinaria existente, preservando su identidad e historial.
- **Entradas y resultado:** Recibe el identificador de la cuenta y los atributos a actualizar; devuelve la cuenta actualizada (con advertencia no bloqueante ante nombre duplicado) o rechazo íntegro sin efectos parciales.
- **Validaciones locales:** Prohibición de modificar `Exterior`; nombre no vacío; aplicabilidad de atributos según naturaleza; existencia de la `Entidad financiera` si se informa; exactitud monetaria y validez civil; obligatoriedad de fecha de apertura si existe saldo de apertura; preservación de ausencias; no modificación de naturaleza cuando exista uso registrado.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-007`, `MOV-013`) para comprobar que cambiar la fecha de apertura no deje movimientos `Activo` o `Pendiente` anteriores y para detectar uso previo antes de permitir cambiar la naturaleza; **Inversiones** (`INV`, `INV-001`) para detectar operaciones de inversión previas que impidan cambiar la naturaleza; **Ciclos** (`CIC`, `CIC-008`..`CIC-011`) para emitir advertencia simple y marcar ciclos validados ante cambios con efecto financiero.
- **Requisitos asociados:** `CUE-001`..`CUE-005`, `CUE-007`, `CUE-009`, `CUE-010`.

### `Accounts.SetStatus`

- **ID semántico estable y propósito:** `Accounts.SetStatus` — Activar o desactivar una cuenta ordinaria sin borrado físico ni movimientos ficticios, protegiendo las dependencias activas que quedarían inoperables.
- **Entradas y resultado:** Recibe el identificador de la cuenta, el estado destino (`Activa` / `Inactiva`) y, al desactivar con saldo no nulo, la confirmación humana tras la advertencia cancelable; devuelve la cuenta con su nuevo estado preservando identidad, apertura, historial y último valor conocido, o rechazo íntegro.
- **Validaciones locales:** Prohibición de desactivar o gestionar `Exterior`; consulta del último valor conocido mediante `Accounts.GetPosition` para advertir de forma cancelable si es distinto de cero; conservación íntegra de identidad e historial sin generar movimientos compensatorios ni historial paralelo de estados.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`) para verificar ausencia de movimientos `Pendiente` vinculados; **Planificación** (`PLA`, `PLA-010`) para verificar si es destino exclusivo de una planificación; **Préstamos y Deudas** (`DEU`, `DEU-009`) para verificar protecciones de cuentas con obligaciones vigentes y dependencias activas; y cualquier otra relación operativa vigente que quedaría inoperable (`CUE-008`).
- **Requisitos asociados:** `CUE-002`, `CUE-006`, `CUE-008`.

### `Accounts.GetPosition`

- **ID semántico estable y propósito:** `Accounts.GetPosition` — Proveer la consulta única en vivo de la posición financiera de una cuenta a cualquier fecha `D` (incluido el saldo actual y el corte de inicio de ciclo) y de la magnitud derivada `Liquidez`, declarando explícitamente ausencias y no aplicabilidad.
- **Entradas y resultado:** Recibe el identificador de la cuenta (o solicitud agregada de `Liquidez`), la fecha consultada `D` (o la referencia de corte de inicio de ciclo / fecha actual); devuelve la posición en vivo o su calificación explícita (`No aplicable`, `Sin informar`, `No disponible`), junto con la disponibilidad, completitud y subtotales parciales en carteras de inversión.
- **Validaciones locales:** Validez civil de la fecha consultada; selección de regla según naturaleza (`Efectivo`, `Cartera de inversión`, `Exterior`); frontera de fecha de apertura y corte de inicio de ciclo; elegibilidad de `Liquidez` (`Activa` y `Liquidez = Sí`) y rechazo de cálculo sobre subtotales parciales; distinción explícita entre ausencia y cero real.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-017`) para obtener exclusivamente movimientos reales en estado `Activo` con impacto propio (y sus exclusiones declaradas en `CUE-006`); **Inversiones** (`INV`, `INV-002`, `INV-003`, `INV-006`, `INV-007`) para consumir directamente la valoración agregada, disponibilidad, completitud y subtotales parciales de `Cartera de inversión`; **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para la fecha civil del sistema en consultas de saldo actual y el inicio del primer ciclo en consultas de carteras.
- **Requisitos asociados:** `CUE-002`..`CUE-006`, `CUE-008`, `CUE-010`.

### `Accounts.ManageFinancialEntities`

- **ID semántico estable y propósito:** `Accounts.ManageFinancialEntities` — Gestionar el catálogo auxiliar propio de `Entidad financiera` (alta y edición de nombre) usado de forma opcional e informativa en las cuentas ordinarias.
- **Entradas y resultado:** Recibe los datos de alta o cambio de nombre de una `Entidad financiera`; devuelve la entidad creada o actualizada con su identidad estable, o rechazo íntegro ante invalidez o duplicidad.
- **Validaciones locales:** Nombre obligatorio no vacío; unicidad insensible a mayúsculas y espacios exteriores dentro del catálogo auxiliar; preservación de la identidad estable al renombrar; rechazo íntegro sin efectos parciales.
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CUE-004`, `CUE-007`.

## Propiedad de cálculos

- **Posición de `Efectivo`:** `Accounts.GetPosition` (`CUE-006`), incluido el saldo actual a la fecha civil del sistema (`CIC-020`) y el corte de inicio de ciclo.
- **`Liquidez`:** magnitud derivada en vivo dentro de `Accounts.GetPosition` (`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`), sin fragmentarse en una capacidad separada ni duplicar el cálculo de posición.
- **Posición y valoración de `Cartera de inversión`:** propiedad de Inversiones (`INV-002`, `INV-003`, `INV-006`, `INV-007`). `Accounts.GetPosition` consume directamente su resultado, disponibilidad, completitud y subtotales parciales sin duplicar cálculos ni asumir cero ante ausencias (`CUE-006`, `CUE-010`).
- **`Exterior`:** sin saldo calculable (`CUE-002`, `CUE-006`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** frontera inicial del seguimiento (`CIC-013`, `CIC-017`), referencia temporal del sistema (`CIC-020`), comprobación manual de saldos bancarios al validar o revalidar (`CIC-005`, `CUE-004`) y marcado de ciclos validados ante modificaciones financieras (`CIC-008`..`CIC-011`, `CUE-009`).
- **Movimientos (`MOV`):** cuentas origen y destino, coherencia con fecha de apertura y movimientos `Pendiente` como dependencia activa (`CUE-005`, `CUE-006`, `CUE-008`, `MOV-003`, `MOV-007`, `MOV-013`, `MOV-017`).
- **Gastos (`GAS`), Ingresos (`ING`) y Transferencias (`TRA`):** elegibilidad de cuentas por naturaleza y `Permite salida a Exterior` (`CUE-002`..`CUE-004`, `GAS-001`, `GAS-003`, `ING-001`, `TRA-001`).
- **Préstamos y Deudas (`DEU`):** protección frente a desactivación ante obligaciones vigentes y dependencias activas, y reflejo real de liquidaciones y cuotas en la posición (`CUE-006`, `CUE-008`, `DEU-005`, `DEU-009`, `DEU-011`, `DEU-012`).
- **Planificación (`PLA`):** destinos exclusivos de `Asignación de fondos`, saldo al corte en sugerencia `P/N` y `Cuenta` de seguimiento de Comida (`CUE-006`, `CUE-008`, `PLA-007`, `PLA-010`, `PLA-012`).
- **Inversiones (`INV`):** provee valoración, completitud y posición agregada de cada `Cartera de inversión` (`CUE-003`, `CUE-006`, `INV-001`..`INV-003`, `INV-006`, `INV-007`).
- **Informes (`INF`):** resumen de posiciones financieras por cuenta, entidad, naturaleza, `Pockets`, finalidad y liquidez, meses de cobertura y flujo de caja (`CUE-004`, `CUE-006`, `CUE-010`, `INF-004`, `INF-011`..`INF-013`).

## Invariantes (por referencia)

- Identidad, `Exterior`, naturaleza, atributos y catálogo auxiliar de `Entidad financiera`: `CUE-001`..`CUE-004`.
- Apertura y posición financiera única a cualquier fecha (incluida `Liquidez`): `CUE-005`, `CUE-006`.
- Precisión monetaria y declaración explícita ante ausencia: `CUE-007`, `CUE-010`.
- Ciclo de vida, dependencias activas y modificación ordinaria: `CUE-008`, `CUE-009`.
