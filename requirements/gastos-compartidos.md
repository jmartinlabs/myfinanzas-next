# Gastos compartidos (`CMP`)

Requisitos funcionales y reglas vigentes del área de Gastos compartidos. `CMP` organiza las reglas de dominio de gastos compartidos y sus recuperaciones **sin maestro independiente** ni tipos base propios, remitiendo a `MOV` (`MOV-006`, `MOV-008`, `MOV-009`, `MOV-013`, `MOV-014`) como fuente canónica de estructura, registro, anulación y corrección.

---

## CMP-001 — Gasto compartido sin maestro independiente y detalle de participantes
El dominio de Gastos compartidos carece de maestro propio y se articula sobre los Movimientos de tipo `Gasto` con subtipo `Compartido` y `Referencia` obligatoria (`MOV-006`, `MOV-008`, `REF-011`), sin crear una clasificación específica para gastos compartidos. Todo `Gasto compartido` registra el detalle de participantes con sus importes recuperables acordados, cuya suma no puede superar el importe total del `Gasto` (siendo la diferencia la parte propia no recuperable).

- [x] Revisado y aprobado por el propietario

## CMP-002 — Identidad del participante por relación y cálculo vivo del pendiente
La identidad del participante de cada `Recuperación de gasto compartido` se obtiene exclusivamente de su relación con el participante del `Gasto compartido` original (referenciado mediante `parentMovementId`, `MOV-022`), sin duplicar un campo «Quién paga». Para cada participante se deriva en vivo su `Recuperado neto` (`Recuperado Activo - Reembolsado Activo`), sin almacenar importes derivados. Cada recuperación no puede superar el importe pendiente de recuperar del participante al que se vincula, calculado en vivo como `max(0, Importe recuperable ajustado - Recuperado neto)`, donde el `Importe recuperable ajustado` es el importe recuperable acordado vigente menos la reducción proporcional acumulada por `Devolución de gasto` en estado `Activo` (`CMP-006`, `CMP-007`), y el `exceso pendiente de reembolsar` se rige por `CMP-008`. El pendiente global del `Gasto compartido` es la suma de los pendientes individuales de recuperar de sus participantes, calculados en vivo a partir de las recuperaciones, devoluciones y reembolsos en estado `Activo`.

- [x] Revisado y aprobado por el propietario

## CMP-003 — Recuperación vinculada al participante sin modificar el gasto original
La `Recuperación de gasto compartido` (`MOV-009`) se registra como `Transferencia` con origen `Exterior` (`SAL-002`) y destino `Efectivo` elegido por el usuario, generada desde un participante con importe pendiente y heredando la `Referencia` del gasto original (aunque esté `Inactiva`), sin modificar el gasto original aunque pertenezca a un ciclo bloqueado (`CIC-023`). Las reglas de validación de campos, fecha mínima y corrección residen en `MOV-009` y `MOV-014`.

- [x] Revisado y aprobado por el propietario

## CMP-004 — Reconocimiento íntegro del gasto y neteo por clasificación en el ciclo de cobro
El `Gasto compartido` se reconoce íntegramente como gasto en su clasificación (`Subcategoría`/`Categoría`) cuando se produce. Sus recuperaciones derivan automáticamente la clasificación económica de su relación con el `Gasto compartido` original (sin duplicar el dato ni aportar clasificación propia) y reducen el gasto neto **de esa misma clasificación** en el ciclo en que se reciben, sin computar como `Ingreso` (`MOV-007`), sin modificar el gasto original, sin recalcular retroactivamente el ciclo original y sin reducir artificialmente otras categorías o subcategorías. El gasto neto de cada clasificación admite resultados negativos con signo y sin suelo en cero.

- [x] Revisado y aprobado por el propietario

## CMP-005 — Desactivación permitida de Referencia y protecciones vigentes
Se permite desactivar la `Referencia` asociada a un `Gasto compartido` con importe pendiente (`REF-005`) sin impedir el registro ni la corrección de las recuperaciones vinculadas. La protección frente a anulación o modificación del `Gasto compartido` y sus recuperaciones en estado `Activo` se rige por `MOV-013` y `MOV-014`.

- [x] Revisado y aprobado por el propietario

## CMP-006 — Reducción proporcional por devoluciones de gasto sin porcentajes almacenados
Toda `Devolución de gasto` en estado `Activo` vinculada a un `Gasto compartido` (mediante `parentMovementId`, `MOV-022`) reduce proporcionalmente los importes correspondientes a todas las partes del gasto (la parte propia vigente del propietario y la aportación acordada vigente de cada participante), derivando las proporciones en vivo a partir de dichos importes vigentes sobre el importe total del `Gasto`, sin almacenar porcentajes y sin modificar el `Gasto compartido` original.

- [x] Revisado y aprobado por el propietario

## CMP-007 — Acumulación de devoluciones parciales y propiedades del reparto al céntimo
La reducción acumulada de cada parte (parte propia y cada participante) ante una secuencia de devoluciones parciales se calcula en vivo sobre el importe total acumulado de las `Devolución de gasto` en estado `Activo` vinculadas al `Gasto compartido`. El reparto al céntimo debe ser determinista, exacto al céntimo (de modo que la suma de las reducciones acumuladas coincida exactamente con el total devuelto en estado `Activo` sin perder ni inventar céntimos), independiente de cómo se fraccionen las devoluciones, acotado de forma que ninguna parte supere su importe vigente ni genere remanentes negativos, y monótono (ante un incremento del total devuelto en estado `Activo` con las mismas aportaciones vigentes, ninguna parte ve reducida su reducción ya asignada). El algoritmo concreto de reparto se define en la especificación técnica.

- [x] Revisado y aprobado por el propietario

## CMP-008 — Exceso ya recuperado por participantes y Reembolso a participante
Cuando el `Importe recuperable ajustado` de un participante (`Importe recuperable acordado vigente - Reducción acumulada` según `CMP-007`) quede por debajo de su `Recuperado neto` (`Recuperado Activo - Reembolsado Activo`), ya sea por `Devolución de gasto` en estado `Activo` o por ajuste de su aportación acordada (`CMP-009`), la diferencia positiva constituye su **exceso pendiente de reembolsar**, calculado en vivo al céntimo sin almacenar importes derivados: `max(0, Recuperado neto - Importe recuperable ajustado)`. Dicho exceso nunca se regulariza de forma automática y exige generar un movimiento `Reembolso a participante` (`MOV-009`, vinculado mediante `parentMovementId` y conservando el vínculo de participante según `MOV-022`) iniciado por el usuario desde ese participante cuando se produzca la devolución efectiva (`MOV-001`), sin depender necesariamente de una `Devolución de gasto`, cuyo importe no puede superar el exceso pendiente de reembolsar. El `Reembolso a participante` (al igual que cualquier `Recuperación de gasto compartido` posterior) se reconoce en su ciclo real de ejecución (`INF-010`, `CMP-004`), sin modificar el `Gasto` original ni las recuperaciones o devoluciones anteriores.

- [x] Revisado y aprobado por el propietario

## CMP-009 — Ajuste de la aportación acordada de un participante
Se permite modificar el importe recuperable acordado de un participante de un `Gasto compartido` en estado `Activo`, incluso cuando el participante ya haya realizado recuperaciones (`Recuperado Activo > 0`), aunque el nuevo importe quede por debajo de su `Recuperado neto` (generando en ese caso un `exceso pendiente de reembolsar` conforme a `CMP-008`, sin requerir una `Devolución de gasto`), e incluso cuando el `Gasto compartido` original pertenezca a un ciclo bloqueado por `CIC-023`. Este ajuste no constituye una excepción a `CIC-023` ni un hecho bancario (`MOV-001`), sino una modificación del acuerdo entre participantes sin crear entidades adicionales, movimientos ficticios ni mecanismos de reapertura: no modifica los `Movimiento`s originales ni sus importes totales, fechas, saldos o resultados económicos (`GRE` del ciclo original), ni marca automáticamente el ciclo original como `Pendiente de revisión` (aplicándose `CIC-010` únicamente cuando exista impacto financiero sobre los resultados de algún ciclo). Los reembolsos y recuperaciones posteriores derivados del nuevo reparto se reconocen en su ciclo real de ejecución (`INF-010`, `CMP-004`). El ajuste respeta en todo caso que la suma de aportaciones acordadas no supere el importe total del `Gasto` (`CMP-001`) y que no se eliminen participantes con recuperaciones o reembolsos en estado `Activo` (`MOV-014`); nunca bloquea ni invalida los reembolsos ya ejecutados, y la diferencia resultante respecto al `Importe recuperable ajustado` se deriva en vivo como importe pendiente de recuperar (`CMP-002`) o exceso pendiente de reembolsar (`CMP-008`).

- [x] Revisado y aprobado por el propietario
