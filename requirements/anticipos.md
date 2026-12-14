# Anticipos (`TRA-ANT`)

Requisitos funcionales y reglas económicas vigentes del subdominio de Anticipos (dependiente de `TRA`). `TRA-ANT` gobierna el ciclo de vida del anticipo, sus recuperaciones, el cálculo en vivo del pendiente por fecha y la protección de dependencias **sin maestro independiente** ni tipos base propios, apoyándose en `MOV` para la mecánica común.

---

## TRA-ANT-001 — Anticipo: registro, estructura y protección del anticipo original
El subdominio de Anticipos carece de maestro propio y se articula sobre los `Movimiento`s de tipo `Transferencia` con `Subtipo = Anticipo` (`MOV-006`, alta directa), entre dos `Cuenta`s ordinarias distintas y activas de naturaleza `Efectivo` (`CUE-003`, `CUE-004`), sin participación de `Exterior` (`CUE-002`), sin `Subcategoría` (`CLA-001`), sin `Partida` (`PLA-001`) y con `Referencia` obligatoria (`REF-005`). Resta su importe del saldo de la `Cuenta Origen`, lo suma al saldo de la `Cuenta Destino` (`CUE-006`) y no computa como gasto (`GAS-002`), como ingreso económico (`ING-001`) ni como financiación o ejecución presupuestaria (`PLA-009`, `PLA-012`). Puede generarse también como financiación asociada a un gasto conforme a `GAS-005`.

- **Protección del `Anticipo` original:** no se permite anular un `Anticipo` mientras tenga `Recuperación de anticipo` en estado `Activo` vinculadas a él (`MOV-008`). Mientras existan recuperaciones en estado `Activo` vinculadas: se bloquea el cambio de `Tipo de movimiento` y de `Subtipo`; se protegen sus dos cuentas (`Cuenta Origen` y `Cuenta Destino`) y su `Referencia`; no se permite modificar su `Fecha` si el cambio dejara alguna recuperación en estado `Activo` vinculada con fecha anterior a la del `Anticipo` original; se permite corregir `Concepto` dentro de `CIC-022`; y dentro de `CIC-022` solo se permite corregir su `Importe` si el nuevo importe no queda por debajo del importe ya recuperado en estado `Activo` (`TRA-ANT-003`).

## TRA-ANT-002 — Recuperación de anticipo: registro, límite, corrección y anulación
La `Recuperación de anticipo` es una `Transferencia` con `Subtipo = Recuperación de anticipo` (sin alta directa, `MOV-006`), sin `Subcategoría` (`CLA-001`), sin `Partida` (`PLA-001`) y sin participación de `Exterior`. Se genera exclusivamente desde un `Anticipo` en estado `Activo` con importe pendiente positivo (`TRA-ANT-003`), vinculada al `Anticipo` original mediante su relación funcional de origen (`MOV-014`), nunca de forma independiente.

- **Registro y límite estricto:** invierte automáticamente las cuentas del `Anticipo` original (`Cuenta Origen` y `Cuenta Destino` invertidas) y hereda su `Referencia` (aunque esté `Inactiva`, `REF-005`, `TRA-ANT-004`). Al registrarla se informan únicamente `Fecha` (no anterior a la fecha del `Anticipo` original) e `Importe` (estrictamente positivo). El importe de la recuperación **no puede superar el importe pendiente** del `Anticipo` original (`TRA-ANT-003`); no se admite exceso recuperado en anticipos y cualquier traslado de fondos por encima del pendiente corresponde a una `Transferencia` ordinaria independiente (`TRA-001`). Resta su importe del saldo de su `Cuenta Origen`, lo suma al saldo de su `Cuenta Destino` en su fecha real (`CUE-006`), no modifica el `Anticipo` original (incluso cuando pertenezca a un ciclo bloqueado por `CIC-022`) y no computa como gasto (`GAS-002`) ni como ingreso económico (`ING-001`).
- **Corrección y anulación:** al corregir dentro de `CIC-022` una `Recuperación de anticipo` en estado `Activo`, solo son editables `Fecha` (no anterior a la fecha del `Anticipo` original) e `Importe` (estrictamente positivo y sin superar el pendiente del `Anticipo` excluyendo la propia recuperación editada); no se puede cambiar el `Tipo`, el `Subtipo`, el `Anticipo` original vinculado, la inversión de cuentas ni la `Referencia` heredada. Su anulación lógica irreversible se rige por `MOV-008` y `CIC-022`, recalculando en vivo el importe recuperado y pendiente (`TRA-ANT-003`).

## TRA-ANT-003 — Cálculo en vivo del importe recuperado y pendiente por fecha
No existen anticipos anteriores al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-013`, `CIC-017`); todos los anticipos pertenecen a ciclos existentes. El cálculo del importe recuperado y del pendiente de anticipos computa exclusivamente `Anticipo`s y `Recuperación de anticipo` en estado `Activo` (nunca `Pendiente` ni `Anulado`, `MOV-013`).

Una misma capacidad de cálculo en vivo determina el importe recuperado y el importe pendiente de cada `Anticipo` `Activo` en cualquier fecha consultada del seguimiento financiero —incluidos el pendiente actual, el pendiente al inicio de un ciclo y el pendiente al cierre o fecha de corte—: el importe recuperado es la suma de sus `Recuperación de anticipo` en estado `Activo` vinculadas con fecha igual o anterior a la fecha consultada, y el importe pendiente es el importe del `Anticipo` original menos dicha suma, sin almacenamiento autónomo editable, sin importes de apertura manuales, sin fotografías por ciclo, sin cálculos paralelos y sin redondeos silenciosos. Sin el importe del `Anticipo` original no existe pendiente calculable (`CUE-010`).

## TRA-ANT-004 — Protección de dependencias de cuentas y desactivación permitida de Referencia
Mientras un `Anticipo` tenga importe pendiente positivo (`TRA-ANT-003`), se bloquea la desactivación de cualquiera de sus dos `Cuenta`s de `Efectivo` implicadas como dependencia activa (`CUE-008`). En cambio, se permite desactivar la `Referencia` asociada (`REF-003`) sin impedir el registro ni la corrección de las `Recuperación de anticipo` vinculadas. Las protecciones económicas de anulación y corrección del `Anticipo` y sus recuperaciones residen en `TRA-ANT-001` y `TRA-ANT-002`.

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes. Esta sección no es normativa y esos IDs no se reutilizan.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `ANT-005` | Cálculo en vivo del pendiente sin histórico, apertura manual ni fotografías por ciclo | Decisión del propietario en la revisión funcional de ING, TRA y TRA-ANT (`2026-12-13`, Misión #38): retirado como requisito independiente e integrado en la capacidad única de cálculo en vivo del pendiente por fecha (`TRA-ANT-003`). | `TRA-ANT-003`. |
