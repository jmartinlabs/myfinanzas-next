# Gastos compartidos (`CMP`)

Requisitos funcionales y reglas vigentes del área de Gastos compartidos. `CMP` organiza las reglas de dominio de gastos compartidos y sus recuperaciones **sin maestro independiente** ni tipos base propios, remitiendo a `MOV` (`MOV-006`, `MOV-008`, `MOV-009`, `MOV-013`, `MOV-014`) como fuente canónica de estructura, registro, anulación y corrección.

---

## CMP-001 — Gasto compartido sin maestro independiente y detalle de participantes
El dominio de Gastos compartidos carece de maestro propio y se articula sobre los Movimientos de tipo `Gasto` con subtipo `Compartido` y `Referencia` obligatoria (`MOV-006`, `MOV-008`, `REF-011`), sin crear una clasificación específica para gastos compartidos. Todo `Gasto compartido` registra el detalle de participantes con sus importes recuperables, cuya suma no puede superar el importe total del `Gasto` (siendo la diferencia la parte propia no recuperable).

- [x] Revisado y aprobado por el propietario

## CMP-002 — Identidad del participante por relación y cálculo vivo del pendiente
La identidad del participante de cada `Recuperación de gasto compartido` se obtiene exclusivamente de su relación con el participante del `Gasto compartido` original, sin duplicar un campo «Quién paga». Cada recuperación no puede superar el importe pendiente de recuperar del participante al que se vincula, calculado en vivo como `max(0, Importe recuperable ajustado - Recuperado vigente + Reembolsado vigente)`, donde el `Importe recuperable ajustado` es el importe recuperable original menos la reducción proporcional acumulada por `Devolución de gasto` vigentes (`CMP-006`, `CMP-007`), y el `exceso pendiente de reembolsar` se rige por `CMP-008`. El pendiente global del `Gasto compartido` es la suma de los pendientes individuales de recuperar de sus participantes, calculados en vivo a partir de las recuperaciones, devoluciones y reembolsos vigentes.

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

## CMP-006 — Reducción proporcional por devoluciones de gasto sin porcentajes almacenados
Toda `Devolución de gasto` en estado `Vigente` vinculada a un `Gasto compartido` reduce proporcionalmente los importes correspondientes a todas las partes del gasto original (la parte propia del propietario y la de cada participante), derivando las proporciones en vivo a partir de los importes originales sobre el importe total del `Gasto`, sin almacenar porcentajes y sin modificar el `Gasto compartido` original.

- [x] Revisado y aprobado por el propietario

## CMP-007 — Acumulación de devoluciones parciales y redondeo determinista al céntimo
La reducción acumulada de cada parte (parte propia y cada participante) ante una secuencia de devoluciones parciales se calcula en vivo aplicando el reparto proporcional sobre el importe total acumulado de las `Devolución de gasto` vigentes vinculadas al `Gasto compartido`, garantizando ausencia de doble cómputo, consistencia con una devolución única equivalente y ausencia de remanentes negativos. Cuando el reparto al céntimo genere resto, los céntimos restantes se asignan mediante regla determinista de resto mayor, desempatando por mayor importe original y, en caso de nuevo empate, por la parte propia del propietario seguida del orden estable de registro de los participantes en el `Gasto`, de modo que la suma de las reducciones acumuladas coincida exactamente al céntimo con el total devuelto vigente sin perder ni inventar céntimos y sin que ninguna parte supere su importe original.

- [x] Revisado y aprobado por el propietario

## CMP-008 — Exceso ya recuperado por participantes y Reembolso a participante
Cuando las `Devolución de gasto` vigentes reduzcan el importe recuperable ajustado de un participante (`Importe recuperable original - Reducción acumulada` según `CMP-007`) por debajo de lo ya recuperado neto de ese participante, la diferencia positiva constituye su **exceso pendiente de reembolsar**, calculado en vivo al céntimo sin almacenar importes derivados: `max(0, Recuperado vigente - Reembolsado vigente - Importe recuperable ajustado)`. Dicho exceso nunca se regulariza de forma automática y exige generar un movimiento `Reembolso a participante` (`MOV-009`) iniciado por el usuario desde ese participante cuando se produzca la devolución efectiva (`MOV-001`), cuyo importe no puede superar el exceso pendiente de reembolsar y sin modificar el `Gasto` original ni las recuperaciones o devoluciones anteriores.

- [x] Revisado y aprobado por el propietario
