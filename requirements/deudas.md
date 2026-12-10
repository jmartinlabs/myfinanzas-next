# Deudas (`DEU`)

Requisitos funcionales y reglas financieras vigentes del área de Deudas. `DEU` define el maestro de `Deuda`s, su vínculo híbrido con `Partida` (`PLA`), las reglas de cálculo en vivo del capital pendiente y las particularidades de cuotas ordinarias y amortizaciones extraordinarias, reutilizando las capacidades generales de `MOV`, `PLA`, `SAL`, `CLA`, `REF`, `CIC` e `INF` sin duplicarlas.

La preservación o el traspaso de deudas históricas anteriores al inicio del seguimiento (`R5`) se difiere al área de Traspaso (`TRA`).

---

## DEU-001 — Naturaleza de la Deuda, identidad estable y estado
Una `Deuda` representa una obligación financiera pasiva (préstamo, hipoteca u otra financiación) fuera del maestro de Saldos (`SAL-001`). Posee una identidad única, estable e inmutable que nunca se reutiliza, un `Nombre` obligatorio y editable (que no actúa como clave; los nombres duplicados advierten sin bloquear) y un `Estado` (`Activa` o `Inactiva`), sin borrado físico ni estados maestros adicionales.

- [x] Revisado y aprobado por el propietario

## DEU-002 — Condiciones financieras informativas opcionales
Una `Deuda` puede registrar opcionalmente condiciones financieras puramente informativas: tipo de deuda, `TIN`, `TAE`, cuota habitual y vencimiento. Estos datos no generan automáticamente movimientos, cuadros de amortización, previsiones de gasto ni recálculos financieros, y su ausencia se conserva sin rellenarse automáticamente (`SAL-013`).

- [x] Revisado y aprobado por el propietario

## DEU-003 — Capital de apertura, fecha de inicio y frontera de control
Una `Deuda` puede registrar `Capital de apertura` (el principal pendiente inmediatamente antes del inicio del seguimiento, no el importe original del préstamo; estrictamente positivo cuando se informe, con exactitud al céntimo y sin redondeo silencioso) y `Fecha inicio` (obligatoria cuando se informe `Capital de apertura`). Ambos campos son editables únicamente mientras no existan movimientos vinculados en estado `Activo` (ni cuotas ordinarias ni amortizaciones extraordinarias); en cuanto exista al menos un movimiento en estado `Activo` vinculado, quedan bloqueados para edición, y vuelven a ser editables si todos los movimientos vinculados pasan a estado `Anulado`. Ningún movimiento vinculado puede registrarse ni modificarse con `Fecha` anterior a la `Fecha inicio` informada (`CIC-023`, análogo a `MOV-012`).

- **Por qué:** Protege la coherencia del punto de partida de la deuda cuando ya existen hechos en estado `Activo` que amortizan capital.

- [x] Revisado y aprobado por el propietario

## DEU-004 — Vínculo híbrido: asociación Partida–Deuda y protección histórica
Una `Partida` (`CLA-006` en `PLA`) imputable en `Gasto` (`Single` o `Hija`, nunca `Padre`) puede asociarse como máximo a una `Deuda` (`0..1`), mientras que una `Deuda` puede tener cero, una o varias `Partida`s asociadas. Para proteger las relaciones históricas sin almacenar datos derivados en el Movimiento ni añadir estructuras paralelas, una `Partida` que ya tenga algún movimiento histórico imputado (`Gasto` en estado `Activo` o `Anulado`) no puede adquirir, cambiar ni eliminar después su asociación con una `Deuda`; esta restricción recae únicamente sobre la asociación `Partida`–`Deuda`, no sobre la `Partida` existente, y cuando corresponda incorporar o cambiar una asociación a `Deuda` debe crearse una `Partida` nueva y desactivar la anterior cuando proceda (`PLA-001`).

- **Por qué:** Garantiza que la atribución histórica de las cuotas pasadas no se reescriba por cambios posteriores en la asociación, manteniendo la derivación directa desde `Partida` sin duplicar relaciones.

- [x] Revisado y aprobado por el propietario

## DEU-005 — Cuotas ordinarias mediante Gasto y desglose de capital
Todo `Gasto` (`MOV-008`) que lleve una `Partida` asociada a una `Deuda` tiene consideración de cuota ordinaria de esa `Deuda`, sin atributos adicionales. Se registra con su `Subcategoría` obligatoria (`CLA-001`) y seleccionando la `Partida` asociada; el sistema determina automáticamente la `Deuda` a partir de la `Partida` y la muestra en un campo no editable. Es obligatorio informar el desglose en `Capital amortizado`, `Intereses` y `Otros costes` (donde se incluyen las comisiones o penalizaciones de la cuota ordinaria dentro de ese mismo `Gasto`), con importes no negativos al céntimo cuya suma coincida exactamente con el `Importe` total del `Gasto`; todo `Gasto` sobre una `Partida` asociada a una `Deuda` sin dicho desglose válido se rechaza (`MOV-015`). El `Gasto` íntegro (incluidos intereses, comisiones y penalizaciones de cuota) computa como gasto económico y resta su importe del Saldo `Origen`, mientras que únicamente el `Capital amortizado` reduce el capital pendiente de la `Deuda`.

- [x] Revisado y aprobado por el propietario

## DEU-006 — Amortización extraordinaria (`Amortización de deuda`) y costes asociados
Las amortizaciones extraordinarias de una `Deuda` se registran mediante el tipo `Amortización de deuda` (`MOV-006`, sin `Subtipo`), seleccionando directamente una `Deuda` `Activa` sin `Partida`, sin `Subcategoría` (`CLA-001`) y sin `Referencia` (`REF-011`), con salida desde un Saldo ordinario activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` (`SAL-004`) hacia `Exterior` (`SAL-002`). Su `Importe` íntegro reduce el capital pendiente de la `Deuda` y no computa como `Gasto`. Cualquier comisión o penalización asociada a una amortización extraordinaria se registra como un `Gasto` independiente (`MOV-008`) sin `Partida` asociada a la `Deuda` y no reduce el capital pendiente de la `Deuda`.

- [x] Revisado y aprobado por el propietario

## DEU-007 — Cálculo en vivo del capital pendiente y prohibición de capital negativo
El capital pendiente de una `Deuda` se calcula en vivo, nunca se edita manualmente ni se persiste como verdad autónoma: cuando `Capital de apertura` está informado, es dicho `Capital de apertura` menos la suma del `Capital amortizado` de los `Gasto`s en estado `Activo` vinculados a través de su `Partida` y del `Importe` de las `Amortización de deuda` en estado `Activo` vinculadas a la `Deuda` (con fecha igual o posterior a `Fecha inicio`), sin doble cómputo; si `Capital de apertura` no está informado, el capital pendiente consta como `Sin informar` (`SAL-013`) y no admite operaciones de amortización. Se rechaza de forma íntegra y sin efectos parciales (`MOV-015`) cualquier operación (alta, corrección de importe, desglose, `Partida`, `Deuda`, `Fecha` o `Tipo de movimiento`, incluidas las correcciones de fecha) que deje el capital pendiente de cualquier `Deuda` por debajo de cero (`Capital pendiente < 0`) en cualquier fecha o fecha de corte histórica, siendo válido alcanzar exactamente cero (`Capital pendiente = 0`).

- [x] Revisado y aprobado por el propietario

## DEU-008 — Correcciones, anulaciones y ventana CIC-023
La anulación (`MOV-013`) y la corrección (`MOV-014`) de cuotas ordinarias y de `Amortización de deuda` se rigen por las reglas generales de `MOV` y la ventana de `CIC-023`, aplicando `CIC-007`..`CIC-011` cuando afecten a ciclos validados. La anulación lógica revierte en vivo el efecto sobre el capital pendiente; en correcciones de movimientos en estado `Activo` dentro de `CIC-023` puede conservarse una `Deuda` o `Partida` ya presente aunque esté `Inactiva`, mientras que toda nueva selección exige estado `Activa` y debe preservar la suma exacta del desglose (en cuotas) y `Capital pendiente >= 0` (`DEU-007`).

- [x] Revisado y aprobado por el propietario

## DEU-009 — Liquidación (capital pendiente cero) y ciclo de vida
Alcanzar `Capital pendiente = 0` expresa una situación derivada calculada en vivo, sin crear un estado maestro adicional ni desactivar automáticamente la `Deuda`; cualquier nueva operación que reduzca capital queda rechazada por `DEU-007`, y una anulación o corrección posterior dentro de `CIC-023` recalcula el capital pendiente en vivo por encima de cero. La desactivación (`Inactiva`) de una `Deuda` la excluye de nuevas `Amortización de deuda` y de nuevos `Gasto`s sobre sus `Partida`s asociadas, conservando su identidad, historial y consulta en informes para el periodo en que estuvo activa (`SAL-011`); si se desactiva con `Capital pendiente > 0`, se muestra una advertencia cancelable con el importe pendiente. La reactivación (`Activa`) devuelve su elegibilidad operativa sin crear ni modificar movimientos (`REF-006`).

- [x] Revisado y aprobado por el propietario

## DEU-010 — Reflejo en informes
En los informes (`INF`), las cuotas ordinarias computan íntegramente en `Gasto` según su clasificación (`INF-003`), las `Amortización de deuda` se muestran fuera del agregado de gastos (`MOV-006`, `INF-003`), y el capital pendiente se consulta en vivo a la fecha de corte correspondiente sin sumarse entre ciclos (`INF-008`), sin mostrar posiciones anteriores a `Fecha inicio` ni rellenar ausencias como cero (`SAL-009`, `SAL-013`).

- [x] Revisado y aprobado por el propietario
