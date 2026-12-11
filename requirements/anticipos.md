# Anticipos (`ANT`)

Requisitos funcionales y reglas vigentes del área de Anticipos. `ANT` organiza las reglas de dominio de anticipos y sus recuperaciones **sin maestro independiente** ni tipos base propios, remitiendo a `MOV` (`MOV-006`, `MOV-009`, `MOV-013`, `MOV-014`) como fuente canónica de estructura, registro, anulación y corrección.

---

## ANT-001 — Anticipo como modalidad de Transferencia sin maestro independiente
El dominio de Anticipos carece de maestro propio y se articula sobre los Movimientos de tipo `Transferencia` con subtipo `Anticipo` y `Referencia` obligatoria (`MOV-006`, `MOV-009`, `REF-011`), sin `Subcategoría`, `Partida` ni salida a `Exterior`.

- [x] Revisado y aprobado por el propietario

## ANT-002 — Generación de recuperaciones desde el Anticipo original
Cada recuperación de anticipo se genera desde un `Anticipo` en estado `Activo` con importe pendiente mediante una `Transferencia` con subtipo `Recuperación de anticipo` (`MOV-009`), vinculada al `Anticipo` original mediante `parentMovementId` (`MOV-022`), que invierte automáticamente los Saldos del anticipo original, conserva su `Referencia` (aunque esté `Inactiva`), admite únicamente `Fecha` e `Importe` dentro del pendiente y no modifica el anticipo original aunque pertenezca a un ciclo bloqueado (`CIC-023`). Las reglas de validación y corrección residen en `MOV-009` y `MOV-014`.

- [x] Revisado y aprobado por el propietario

## ANT-003 — Cálculo en vivo del importe recuperado y pendiente
El cálculo del pendiente de anticipos computa exclusivamente `Anticipo`s en estado `Activo` (nunca `Pendiente` ni `Anulado`, `MOV-021`). El importe recuperado de cada `Anticipo` `Activo` es la suma de sus recuperaciones en estado `Activo` vinculadas a él, y su importe pendiente es el importe del `Anticipo` original menos la suma de esas recuperaciones en estado `Activo`, calculados en vivo sin almacenamiento autónomo editable ni redondeos silenciosos. Sin el importe del `Anticipo` original no existe pendiente calculable.

- [x] Revisado y aprobado por el propietario

## ANT-004 — Protección de Saldos y desactivación permitida de Referencia
Mientras un `Anticipo` tenga importe pendiente calculado (`ANT-003`), se bloquea la desactivación de cualquiera de sus dos Saldos `Efectivo` implicados como dependencia activa (`SAL-011`). En cambio, se permite desactivar la `Referencia` asociada (`REF-005`) sin impedir el registro ni la corrección de las recuperaciones vinculadas. La protección ante anulación o modificación del `Anticipo` con recuperaciones en estado `Activo` se rige por `MOV-013` y `MOV-014`.

- [x] Revisado y aprobado por el propietario

## ANT-005 — Cálculo en vivo del pendiente sin histórico, apertura manual ni fotografías por ciclo
No existen anticipos anteriores al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-012`, `CIC-016`); todos los anticipos pertenecen a ciclos existentes. Tanto el pendiente actual como el pendiente al inicio de cada ciclo se calculan en vivo a partir de los Movimientos en estado `Activo` (`ANT-003`: importe del anticipo original menos sus recuperaciones en estado `Activo` hasta la fecha correspondiente), sin importes de apertura manuales, sin fotografías por ciclo y sin dato histórico paralelo.

- [x] Revisado y aprobado por el propietario
