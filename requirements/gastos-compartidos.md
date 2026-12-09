# Gastos compartidos (`CMP`)

Requisitos funcionales y reglas vigentes del área de Gastos compartidos. `CMP` organiza las reglas de dominio de gastos compartidos y sus recuperaciones **sin maestro independiente** ni tipos base propios, remitiendo a `MOV` (`MOV-006`, `MOV-008`, `MOV-009`, `MOV-013`, `MOV-014`) como fuente canónica de estructura, registro, anulación y corrección.

---

## CMP-001 — Gasto compartido sin maestro independiente y detalle de participantes
El dominio de Gastos compartidos carece de maestro propio y se articula sobre los Movimientos de tipo `Gasto` con subtipo `Compartido` y `Referencia` obligatoria (`MOV-006`, `MOV-008`, `REF-011`), sin crear una clasificación específica para gastos compartidos. Todo `Gasto compartido` registra el detalle de participantes con sus importes recuperables, cuya suma no puede superar el importe total del `Gasto` (siendo la diferencia la parte propia no recuperable).

- [x] Revisado y aprobado por el propietario

## CMP-002 — Identidad del participante por relación y cálculo vivo del pendiente
La identidad del participante de cada `Recuperación de gasto compartido` se obtiene exclusivamente de su relación con el participante del `Gasto compartido` original, sin duplicar un campo «Quién paga». Cada recuperación no puede superar el importe pendiente del participante al que se vincula, y el pendiente global del `Gasto compartido` es la suma de los pendientes individuales de sus participantes, calculados en vivo a partir de las recuperaciones vigentes.

- [x] Revisado y aprobado por el propietario

## CMP-003 — Recuperación vinculada al participante sin modificar el gasto original
La `Recuperación de gasto compartido` (`MOV-009`) se registra como `Transferencia` con origen `Exterior` (`SAL-002`) y destino `Efectivo` elegido por el usuario, generada desde un participante con importe pendiente y heredando la `Referencia` del gasto original (aunque esté `Inactiva`), sin modificar el gasto original aunque pertenezca a un ciclo bloqueado (`CIC-023`). Las reglas de validación de campos, fecha mínima y corrección residen en `MOV-009` y `MOV-014`.

- [x] Revisado y aprobado por el propietario

## CMP-004 — Reconocimiento íntegro del gasto y neteo por clasificación en el ciclo de cobro
El `Gasto compartido` se reconoce íntegramente como gasto en su clasificación (`Subcategoría`/`Categoría`) cuando se produce. Sus recuperaciones derivan automáticamente la clasificación económica de su relación con el `Gasto compartido` original (sin duplicar el dato ni aportar clasificación propia) y reducen el gasto neto **de esa misma clasificación** en el ciclo en que se reciben, sin computar como `Ingreso` (`MOV-007`), sin modificar el gasto original, sin recalcular retroactivamente el ciclo original y sin reducir artificialmente otras categorías o subcategorías. El gasto neto de cada clasificación admite resultados negativos con signo y sin suelo en cero.

- [x] Revisado y aprobado por el propietario

## CMP-005 — Desactivación permitida de Referencia y protecciones vigentes
Se permite desactivar la `Referencia` asociada a un `Gasto compartido` con importe pendiente (`REF-005`) sin impedir el registro ni la corrección de las recuperaciones vinculadas. La protección frente a anulación o modificación del `Gasto compartido` y sus recuperaciones vigentes se rige por `MOV-013` y `MOV-014`.

- [x] Revisado y aprobado por el propietario
