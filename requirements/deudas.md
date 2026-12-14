# Deudas (`DEU`)

Requisitos funcionales y reglas financieras vigentes del área de Deudas. `DEU` define el maestro de `Deuda`s, su vínculo híbrido con `Partida` (`PLA`), las reglas de cálculo en vivo del capital pendiente y las particularidades de cuotas ordinarias y amortizaciones extraordinarias, reutilizando las capacidades generales de `MOV`, `PLA`, `CUE`, `CLA`, `REF`, `CIC` e `INF` sin duplicarlas.

---

## DEU-001 — Naturaleza de la Deuda, identidad estable y estado
Una `Deuda` representa una obligación financiera pasiva (préstamo, hipoteca u otra financiación) fuera del maestro de Cuentas (`CUE-001`). Posee una identidad única, estable e inmutable que nunca se reutiliza, un `Nombre` obligatorio y editable (que no actúa como clave; los nombres duplicados advierten sin bloquear) y un `Estado` (`Activa` o `Inactiva`), sin borrado físico ni estados maestros adicionales.

- [x] Revisado y aprobado por el propietario

## DEU-002 — Condiciones financieras informativas opcionales
Una `Deuda` puede registrar opcionalmente condiciones financieras puramente informativas: tipo de deuda, `TIN`, `TAE`, cuota habitual y vencimiento. Estos datos no generan automáticamente movimientos, cuadros de amortización, previsiones de gasto ni recálculos financieros, y su ausencia se conserva sin rellenarse automáticamente (`CUE-010`).

- [x] Revisado y aprobado por el propietario

## DEU-003 — Capital de apertura, fecha de inicio y frontera de control
Una `Deuda` puede registrar `Capital de apertura` (el principal pendiente inmediatamente antes del inicio del seguimiento, no el importe original del préstamo; estrictamente positivo cuando se informe, con exactitud al céntimo y sin redondeo silencioso) y `Fecha inicio` (obligatoria cuando se informe `Capital de apertura`). Ambos campos son editables únicamente mientras no existan movimientos vinculados en estado `Activo` (ni cuotas ordinarias ni amortizaciones extraordinarias); en cuanto exista al menos un movimiento en estado `Activo` vinculado, quedan bloqueados para edición, y vuelven a ser editables si todos los movimientos vinculados pasan a estado `Anulado`. Ningún movimiento vinculado puede registrarse ni modificarse con `Fecha` anterior a la `Fecha inicio` informada (`CIC-022`, análogo a `MOV-007`).

- **Por qué:** Protege la coherencia del punto de partida de la deuda cuando ya existen hechos en estado `Activo` que amortizan capital.

- [x] Revisado y aprobado por el propietario

## DEU-004 — Vínculo híbrido: asociación Partida–Deuda y protección histórica
Una `Partida` (`PLA-001`) imputable en `Gasto` (`Single` o `Hija`, nunca `Padre`) puede asociarse como máximo a una `Deuda` (`0..1`), mientras que una `Deuda` puede tener cero, una o varias `Partida`s asociadas. Para proteger las relaciones históricas sin almacenar datos derivados en el Movimiento ni añadir estructuras paralelas, una `Partida` que ya tenga algún movimiento histórico imputado (`Gasto` en estado `Activo` o `Anulado`) no puede adquirir, cambiar ni eliminar después su asociación con una `Deuda`; esta restricción recae únicamente sobre la asociación `Partida`–`Deuda`, no sobre la `Partida` existente, y cuando corresponda incorporar o cambiar una asociación a `Deuda` debe crearse una `Partida` nueva y desactivar la anterior cuando proceda (`PLA-002`).

- **Por qué:** Garantiza que la atribución histórica de las cuotas pasadas no se reescriba por cambios posteriores en la asociación, manteniendo la derivación directa desde `Partida` sin duplicar relaciones.

- [x] Revisado y aprobado por el propietario

## DEU-005 — Cuotas ordinarias mediante Gasto y desglose de capital
Todo `Gasto` (`GAS-001`), a excepción del subtipo `Amortización extraordinaria` (`DEU-006`), que lleve una `Partida` asociada a una `Deuda` tiene consideración de cuota ordinaria de esa `Deuda`, sin atributos adicionales. Se registra con su `Subcategoría` obligatoria (`CLA-001`) y seleccionando la `Partida` asociada; el sistema determina automáticamente la `Deuda` a partir de la `Partida` y la muestra en un campo no editable. Es obligatorio informar el desglose en `Capital amortizado`, `Intereses` y `Otros costes` (donde se incluyen las comisiones o penalizaciones de la cuota ordinaria dentro de ese mismo `Gasto`), con importes no negativos al céntimo cuya suma coincida exactamente con el `Importe` total del `Gasto`; toda cuota ordinaria sobre una `Partida` asociada a una `Deuda` sin dicho desglose válido se rechaza (`MOV-010`). El `Gasto` íntegro (incluidos intereses, comisiones y penalizaciones de cuota) computa como gasto económico y resta su importe de la `Cuenta Origen`, mientras que únicamente el `Capital amortizado` reduce el capital pendiente de la `Deuda` (`DEU-007`). Las amortizaciones extraordinarias se rigen por `DEU-006`, no exigen desglose y nunca computan doblemente su reducción de capital.

- [x] Revisado y aprobado por el propietario

## DEU-006 — Amortización extraordinaria (`Gasto` con subtipo `Amortización extraordinaria`) y costes asociados
Las amortizaciones extraordinarias de una `Deuda` se registran con alta directa mediante `Gasto` con subtipo `Amortización extraordinaria` (`MOV-006`, `GAS-001`), con salida desde una `Cuenta ordinaria` activa de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` (`CUE-004`) hacia `Exterior` (`CUE-002`), `Subcategoría` obligatoria (`CLA-001`), `Partida` opcional, `Deuda` obligatoria y `Referencia` prohibida (`REF-005`). La vinculación con la `Deuda` sigue tres reglas:
- sin `Partida`, el usuario selecciona directamente una `Deuda` `Activa`;
- con una `Partida` asociada a una `Deuda` (`DEU-004`), la `Deuda` se deriva automáticamente de la `Partida` garantizando la coherencia de ambas relaciones;
- una `Partida` sin `Deuda` asociada no es elegible para este subtipo.

La `Amortización extraordinaria` no exige desglose de intereses ni costes: su `Importe` íntegro computa como gasto económico (`GAS-001`, `GAS-002`), resta su importe de la `Cuenta Origen`, consume presupuesto cuando se imputa a una `Partida` (`PLA-004`) y reduce íntegramente el capital pendiente de la `Deuda` (`DEU-007`). No admite generar `Devolución de gasto` vinculada (`GAS-003`). Las correcciones dentro de `CIC-022` pueden modificar la relación con la `Deuda` o la `Partida`, revalidando íntegramente el capital pendiente de todas las deudas afectadas (`DEU-007`, `DEU-008`). Cualquier comisión o penalización asociada a una amortización extraordinaria se registra como un `Gasto` independiente (`GAS-001`) sin subtipo `Amortización extraordinaria` ni `Partida` asociada a la `Deuda`, y no reduce el capital pendiente de la `Deuda`.

- [x] Revisado y aprobado por el propietario

## DEU-007 — Cálculo en vivo del capital pendiente y prohibición de capital negativo
`DEU` es la única fuente normativa del capital pendiente de una `Deuda`, que se calcula en vivo y nunca se edita manualmente ni se persiste como verdad autónoma: cuando `Capital de apertura` está informado (`DEU-003`), es dicho `Capital de apertura` menos la suma del `Capital amortizado` de las cuotas ordinarias en estado `Activo` vinculadas a través de su `Partida` (`DEU-005`) y del `Importe` íntegro de los `Gasto`s con subtipo `Amortización extraordinaria` en estado `Activo` vinculados a la `Deuda` (`DEU-006`), con fecha igual o posterior a `Fecha inicio` y sin doble cómputo; si `Capital de apertura` no está informado, el capital pendiente consta como `Sin informar` (`CUE-010`) y no admite operaciones de amortización. Se rechaza de forma íntegra y sin efectos parciales (`MOV-010`) cualquier operación (alta, corrección de importe, desglose, `Partida`, `Deuda`, `Fecha`, `Tipo de movimiento` o `Subtipo`, incluidas las correcciones de fecha o de relación entre deudas) que deje el capital pendiente de cualquier `Deuda` afectada por debajo de cero (`Capital pendiente < 0`) en cualquier fecha o fecha de corte histórica, siendo válido alcanzar exactamente cero (`Capital pendiente = 0`).

- [x] Revisado y aprobado por el propietario

## DEU-008 — Correcciones, anulaciones y ventana de modificación
La anulación (`MOV-008`) y la corrección (`MOV-009`) de cuotas ordinarias (`DEU-005`) y de amortizaciones extraordinarias (`DEU-006`) se rigen por las reglas generales de `MOV` y la ventana de modificación de `CIC-022`, aplicando `CIC-008`..`CIC-012` cuando afecten a ciclos validados. La anulación lógica revierte en vivo el efecto sobre el capital pendiente. En correcciones de movimientos en estado `Activo` dentro de `CIC-022` puede conservarse una `Deuda` o `Partida` ya presente aunque esté `Inactiva`, mientras que toda nueva selección exige estado `Activa` (y en amortizaciones extraordinarias con `Partida`, que dicha `Partida` esté asociada a una `Deuda` conforme a `DEU-006`), debe preservar la suma exacta del desglose en cuotas ordinarias (`DEU-005`) y debe revalidar íntegramente `Capital pendiente >= 0` en todas las deudas afectadas (`DEU-007`).

- [x] Revisado y aprobado por el propietario

## DEU-009 — Liquidación (capital pendiente cero) y ciclo de vida
Alcanzar `Capital pendiente = 0` expresa una situación derivada calculada en vivo, sin crear un estado maestro adicional ni desactivar automáticamente la `Deuda`; cualquier nueva operación que reduzca capital queda rechazada por `DEU-007`, y una anulación o corrección posterior dentro de `CIC-022` recalcula el capital pendiente en vivo por encima de cero. La desactivación (`Inactiva`) de una `Deuda` la excluye de nuevas amortizaciones extraordinarias (`DEU-006`) y de nuevos `Gasto`s sobre sus `Partida`s asociadas (`DEU-005`), conservando su identidad, historial y consulta en informes (`CUE-008`); no se mantiene un historial de estados operativos. Si se desactiva con `Capital pendiente > 0`, se muestra una advertencia cancelable con el importe pendiente. La reactivación (`Activa`) devuelve su elegibilidad operativa sin crear ni modificar movimientos (`REF-003`).

- [x] Revisado y aprobado por el propietario

## DEU-010 — Consulta de capital pendiente por fecha y reflejo en informes
`DEU` gobierna la consulta en vivo del capital pendiente de cada `Deuda` a cualquier fecha de corte (`DEU-007`), que los informes (`INF`) consumen sin duplicar el cálculo ni sumar posiciones entre ciclos (`INF-004`). La frontera histórica del capital pendiente corresponde a `DEU`: no se presentan posiciones anteriores a la `Fecha inicio` informada (`DEU-003`), y la ausencia de información se declara explícitamente sin rellenarse como cero (`CUE-010`). En los informes (`INF-002`, `GAS-002`), tanto las cuotas ordinarias (`DEU-005`) como las amortizaciones extraordinarias (`DEU-006`) computan íntegramente como `Gasto` según su clasificación económica (`CLA-001`).

- [x] Revisado y aprobado por el propietario
