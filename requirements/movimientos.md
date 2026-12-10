# Movimientos (`MOV`)

Requisitos funcionales y reglas económicas vigentes del área de Movimientos (modelo del hecho económico, tipos, subtipos y tratamiento por tipo; regularizaciones y conciliación quedan fuera de este alcance).

---

## MOV-001 — Naturaleza del Movimiento e identidad estable
Un Movimiento representa un hecho económico real ya ejecutado (entrada, salida, traslado entre saldos propios, flujo de inversión u operación de deuda). No representa una planificación, una previsión, una simulación, un cobro automático ni la posición inicial de apertura de un Saldo (`SAL-006`). Todo Movimiento posee una identidad única, estable e inmutable que nunca se reutiliza.

- [x] Revisado y aprobado por el propietario

## MOV-002 — Fecha civil real e importe monetario del Movimiento
Todo Movimiento registra una fecha civil real del hecho económico (no futura respecto a la fecha civil del sistema en la zona horaria configurada para MyFinanzas, `Europe/Madrid` en esta instalación) con un ciclo asignable (`CIC-016`), rechazándose todo Movimiento sin ciclo asignable, y un importe en euros (`EUR`) estrictamente positivo con exactitud al céntimo y sin redondeo silencioso.

- [x] Revisado y aprobado por el propietario

## MOV-003 — Tipo, subtipo, estado y referencias estructurales del Movimiento
Todo Movimiento referencia por su código identificativo único, estable e inmutable un `Tipo de movimiento` y, opcionalmente, un `Subtipo` perteneciente a ese `Tipo` (`MOV-006`, cuya ausencia representa el comportamiento estándar), nunca su texto descriptivo; registra además un estado (`Vigente` o `Anulado`), un Saldo de origen, un Saldo de destino y, según su tipo y subtipo: la `Subcategoría` (`CLA-001`) —únicamente en `Gasto` (seleccionada) y, por derivación de la relación con el `Gasto` original sin duplicar el dato, en `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante`—, la `Partida` opcional exclusivamente en `Gasto` (`PLA`) y como máximo una `Referencia` (`REF-009`, `REF-011`). Los `Ingresos`, las demás `Transferencias`, las inversiones y las amortizaciones de deuda no llevan `Subcategoría`. Cuando incluye o deriva `Subcategoría`, su `Categoría` se deriva de ella sin duplicarse.

- [x] Revisado y aprobado por el propietario

## MOV-004 — Texto informativo libre (`Concepto`) frente a `Subtipo` estructurado
Un Movimiento puede incluir `Concepto` como único texto libre informativo opcional. El texto libre nunca clasifica el hecho económico ni modifica su `Tipo de movimiento`, su `Subtipo` ni su tratamiento económico. El `Subtipo` (`MOV-006`) es un campo estructurado opcional de valores cerrados definidos por el sistema, distinto e independiente de `Concepto`.

- [x] Revisado y aprobado por el propietario

## MOV-005 — Tratamiento económico determinado por la identidad de Tipo y Subtipo
Las reglas funcionales y el tratamiento económico del hecho dependen exclusivamente de la identidad estable del `Tipo de movimiento` y, cuando exista, de su `Subtipo` (`MOV-006`), nunca de su nombre visible ni de texto descriptivo; renombrar un `Tipo` o `Subtipo` no altera el comportamiento ni la clasificación (`CLA-002`, `REF-003`, `SAL-001`). La imputación clasificatoria (`Subcategoría` → `Categoría`, `CLA-001`) aplica únicamente a los gastos (y por derivación en `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante`); la especialización funcional de los ingresos y demás tipos se expresa mediante `Subtipo`, y la imputación planificada (`Partida`, `PLA`) aplica opcionalmente solo a `Gasto`. El `Subtipo` es independiente de `Categoría`, `Subcategoría` y `Partida`. El texto libre de `Concepto` (`MOV-004`) y la `Referencia` (`REF-001`) nunca alteran el tratamiento económico ni la imputación.

- [x] Revisado y aprobado por el propietario

## MOV-006 — Tipos y subtipos de movimiento del modelo económico
El catálogo de `Tipo`s y `Subtipo`s de Movimiento es cerrado, definido por el sistema y no configurable por el usuario. Cada `Tipo` y cada `Subtipo` posee un código identificativo único, estable e inmutable y un nombre descriptivo para su presentación (`CLA`, `REF`, `SAL`). Cada `Subtipo` pertenece exclusivamente a un `Tipo` y la ausencia de `Subtipo` representa el comportamiento estándar del `Tipo`. Comprende seis tipos base y los siguientes subtipos cerrados:
- `Ingreso`: `Nómina`, `Bonus`, `Intereses` (o vacío para ingreso ordinario).
- `Gasto`: `Compartido` (o vacío para gasto ordinario).
- `Transferencia`: `Anticipo`, `Recuperación de anticipo`, `Recuperación de gasto compartido`, `Devolución de gasto`, `Reembolso a participante` (o vacío para transferencia ordinaria).
- `Inversión`, `Recuperación de inversión` y `Amortización de deuda`: únicamente vacío (sin subtipos).

La `Amortización de deuda` (amortización extraordinaria de deuda) no computa como gasto económico, no consume `Partida` y no admite clasificación (`Subcategoría`), `Subtipo` ni `Referencia`; debe poder reflejarse en los informes financieros que correspondan con independencia del agregado de gastos, y sus reglas operativas detalladas se definen en Deudas (`DEU`) e Informes (`INF`). Las reglas específicas de anticipos, gastos compartidos y referencias se desarrollan en sus áreas correspondientes (`ANT`, `CMP`, `REF`).

- [x] Revisado y aprobado por el propietario

## MOV-007 — Ingreso: estructura y efecto económico
Un `Ingreso` representa una entrada real de dinero con carácter de ingreso económico desde `Exterior` (`SAL-002`) hacia un Saldo ordinario receptor activo de naturaleza `Efectivo`. Carece de clasificación económica (no admite `Subcategoría` ni `Categoría`), no admite `Partida`, admite `Referencia` opcional (`REF-011`), computa como ingreso económico y suma su importe al saldo del receptor. Su identificación funcional se realiza mediante el `Subtipo` opcional `Nómina`, `Bonus` o `Intereses` (o vacío para ingreso ordinario). Los subtipos `Nómina` y `Bonus` mantienen el contrato 1:1 con Nómina (`NOM-006`), validando la compatibilidad estricta (`Nómina` solo con paga `Ordinaria`; `Bonus` solo con paga `Bonus`); `Intereses` y el `Subtipo` vacío no admiten asociación salarial. Quedan excluidas de `Ingreso` las entradas desde `Exterior` correspondientes a `Recuperación de inversión` (`MOV-011`), `Recuperación de gasto compartido` y `Devolución de gasto` (`MOV-009`).

- [x] Revisado y aprobado por el propietario

## MOV-008 — Gasto: estructura, reconocimiento y efecto económico
Un `Gasto` representa una salida real de dinero desde un Saldo ordinario origen activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` (`SAL-004`) hacia `Exterior`. Exige seleccionar una `Subcategoría` obligatoria (`CLA-001`) y admite opcionalmente una `Partida` de comportamiento `Single` o `Hija`, nunca `Padre` (`CLA-006` en `PLA`), sin exigir financiación planificada ni disponibilidad presupuestaria. Las cuotas ordinarias de préstamos e hipotecas computan íntegramente como `Gasto` (con su `Subcategoría`), a diferencia de la amortización extraordinaria de deuda (`Amortización de deuda` en `MOV-006`, que va sin clasificación). El gasto se reconoce íntegramente cuando ocurre el hecho real hacia `Exterior`, sin modelo de doble movimiento de terminales ni duplicación de compras, y resta su importe del saldo de origen:
- **Gasto ordinario (`Subtipo` vacío):** admite `Referencia` opcional (`REF-011`).
- **Gasto compartido (`Subtipo = Compartido`):** exige `Referencia` obligatoria (`REF-011`) y el detalle de participantes con sus importes recuperables, cuya suma no puede superar el importe total del `Gasto`, sin crear una clasificación específica para gastos compartidos. Se reconoce íntegramente como gasto en su clasificación (`Subcategoría`/`Categoría`) cuando se produce; las recuperaciones reales vinculadas (`MOV-009`) derivan esa `Subcategoría` de la relación con el gasto original y reducen el gasto neto de esa misma clasificación en el ciclo en que se reciben, sin modificar el gasto original, sin recalcular retroactivamente el ciclo original y sin reducir otras clasificaciones (`CMP`).

- [x] Revisado y aprobado por el propietario

## MOV-009 — Transferencia y subtipos de anticipo y recuperación
Una `Transferencia` mueve dinero real y no admite `Partida`. Como regla general tampoco admite `Subcategoría`, con la excepción de los subtipos `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante`, cuya clasificación económica (`Subcategoría`, y por tanto `Categoría`) se deriva automáticamente de la relación con el `Gasto` original a efectos de neteo, sin duplicar el dato ni elegir una `Subcategoría` al registrarla. Según su `Subtipo` (`MOV-006`), comprende:
- **Transferencia ordinaria (`Subtipo` vacío):** traslado real de dinero entre dos Saldos ordinarios distintos y activos de naturaleza `Efectivo`, sin participación de `Exterior`, sin `Subcategoría` y sin `Referencia` (`REF-011`). Resta su importe del saldo de origen, lo suma al saldo de destino y no computa como gasto ni como ingreso económico. La provisión o financiación de un saldo de `Efectivo` se rige por Planificación (`PLA`).
- **Anticipo (`Subtipo = Anticipo`):** `Transferencia` entre dos Saldos ordinarios distintos y activos de naturaleza `Efectivo`, sin participación de `Exterior`, sin `Subcategoría` y con `Referencia` obligatoria (`REF-011`). Resta su importe del saldo de origen, lo suma al saldo de destino y no computa como gasto ni como ingreso económico (`ANT`).
- **Recuperación de anticipo (`Subtipo = Recuperación de anticipo`):** `Transferencia` generada desde un `Anticipo` vigente con importe pendiente, sin `Subcategoría`, que invierte automáticamente los Saldos del anticipo original y conserva su `Referencia` (aunque esté `Inactiva`). Al registrarla se informan únicamente `Fecha` (no anterior a la fecha del anticipo original) e `Importe` (dentro del pendiente), sin modificar el anticipo original ni computar como gasto ni ingreso económico (`ANT`).
- **Recuperación de gasto compartido (`Subtipo = Recuperación de gasto compartido`):** modalidad específica de `Transferencia` con origen `Exterior` (`SAL-002`) y destino un Saldo ordinario activo de naturaleza `Efectivo` elegido por el usuario, generada desde un participante con importe pendiente de un `Gasto compartido` vigente (`MOV-008`, `CMP`), de cuya relación obtiene el participante (sin campo «Quién paga») y hereda su `Referencia` (aunque esté `Inactiva`). **Excepción explícita de clasificación:** no aporta clasificación propia ni se elige una `Subcategoría` al registrarla, sino que **deriva automáticamente la `Subcategoría` (y por tanto la `Categoría`) de la relación con el `Gasto compartido` original** a efectos de neteo. Para su registro se selecciona el participante del `Gasto compartido` (o se genera directamente desde su línea pendiente) y se informan `Fecha` (no anterior a la fecha del gasto original), `Importe` (sin superar el pendiente de ese participante) y Saldo `Destino`; suma su importe al saldo de destino, **no computa como `Ingreso` (`MOV-007`)**, **no modifica el gasto original ni recalcula retroactivamente su ciclo**, y **reduce el gasto neto de esa misma clasificación en el ciclo en que se recibe**, admitiendo resultados negativos en esa clasificación y sin reducir artificialmente otras categorías o subcategorías (`CMP`, `INF`).
- **Devolución de gasto (`Subtipo = Devolución de gasto`):** `Transferencia` con origen `Exterior` (`SAL-002`) y destino un Saldo ordinario activo de naturaleza `Efectivo` elegido por el usuario, generada exclusivamente desde un `Gasto` vigente con capacidad devuelta pendiente (`MOV-017`) y nunca de forma independiente. Deriva automáticamente la `Subcategoría` (y por tanto la `Categoría`) de la relación con el `Gasto` original a efectos de neteo, hereda su `Referencia` si existe (aunque esté `Inactiva`) y no admite `Partida`. Al registrarla se informan `Fecha` (no anterior a la fecha del `Gasto` original), `Importe` (estrictamente positivo y sin superar la capacidad devuelta pendiente) y Saldo `Destino`; suma su importe al saldo de destino en su fecha real, no computa como `Ingreso` (`MOV-007`), no modifica el `Gasto` original ni recalcula retroactivamente su ciclo (incluso si este pertenece a un ciclo bloqueado por `CIC-023`), y reduce el gasto neto de esa misma clasificación en el ciclo de cobro (`INF-010`).
- **Reembolso a participante (`Subtipo = Reembolso a participante`):** `Transferencia` con origen un Saldo ordinario activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` (`SAL-004`) y destino `Exterior` (`SAL-002`), generada exclusivamente desde un participante con exceso pendiente de reembolsar de un `Gasto compartido` vigente (`CMP-008`), sin crear maestro adicional y sin admitir registro independiente. Obtiene el participante de la relación, hereda automáticamente la `Referencia` (aunque esté `Inactiva`) y deriva la `Subcategoría` (y `Categoría`) del `Gasto compartido` original, sin admitir `Partida`. Al registrarla se informan `Fecha` (no anterior a la del `Gasto` original), `Importe` (estrictamente positivo y sin superar el exceso pendiente de reembolsar de ese participante) y Saldo `Origen`; resta su importe del saldo de origen en su fecha real, no modifica el `Gasto` original ni las recuperaciones o devoluciones anteriores (incluso en ciclos bloqueados por `CIC-023`), y se reconoce incrementando el gasto neto de esa misma clasificación en su ciclo real de ejecución (`INF-010`).

- [x] Revisado y aprobado por el propietario

## MOV-011 — Operaciones de inversión y carteras de inversión
Los Saldos de naturaleza `Cartera de inversión` se controlan mediante valoración global manual opcional (`SAL-003`, `SAL-007`), sin crear un maestro adicional. En `Inversión` y `Recuperación de inversión`, la `Cartera de inversión` asociada es una relación adicional obligatoria y nunca actúa como origen ni destino del Movimiento; su valoración global es manual, opcional e independiente de las aportaciones y recuperaciones:
- `Inversión`: salida real de dinero desde cualquier Saldo ordinario activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí`, con independencia de su `Finalidad` (`SAL-004`), hacia `Exterior`, con una `Cartera de inversión` asociada.
- `Recuperación de inversión`: entrada real de dinero desde `Exterior` hacia un Saldo ordinario receptor activo de naturaleza `Efectivo`, con una `Cartera de inversión` asociada.

Ninguno de estos dos tipos admite `Subcategoría` (`CLA-001`), `Partida` (`PLA`), `Subtipo` (`MOV-006`) ni `Referencia` (`REF-011`), y ninguno computa como ingreso ni gasto económico ordinario.

- [x] Revisado y aprobado por el propietario

## MOV-012 — Coherencia con la fecha de apertura de los Saldos implicados
No se permite registrar ni modificar un Movimiento cuya fecha sea anterior a la `Fecha apertura` de cualquiera de los Saldos implicados (origen, destino o `Cartera de inversión` asociada), cuando dicha fecha esté informada (`SAL-006`). Tampoco se permite modificar la `Fecha apertura` de un Saldo si ello dejara movimientos vigentes anteriores a la nueva apertura.

- [x] Revisado y aprobado por el propietario

## MOV-013 — Estados del movimiento y anulación lógica irreversible
Todo Movimiento se encuentra en estado `Vigente` o `Anulado`, sin borrado físico ni creación de movimientos compensatorios ficticios. Solo los movimientos `Vigentes` computan en los cálculos económicos, en los listados ordinarios y en la fecha de última actividad (`CIC-021`). La anulación es irreversible y requiere confirmación previa; los movimientos `Anulados` conservan su información y se consultan mediante el filtro «Incluir anulados», sin admitir edición ni reactivación. No se permite anular una `Transferencia` con subtipo `Anticipo` ni un `Gasto` con subtipo `Compartido` mientras tenga recuperaciones en estado `Vigente` vinculadas a él. Tampoco se permite anular un `Gasto` (ordinario o `Compartido`) mientras tenga `Devolución de gasto` o `Reembolso a participante` en estado `Vigente` vinculados a él, ni anular una `Recuperación de gasto compartido` o una `Devolución de gasto` si ello dejara el total `Reembolsado vigente` del participante afectado por encima del máximo reembolsable resultante (`max(0, Recuperado vigente - Importe recuperable ajustado)`). Cuando afecte a ciclos validados, se aplican las reglas de advertencia simple y marcado de ciclos afectados (`CIC-007`..`CIC-011`), dentro de la ventana permitida (`CIC-023`).

- [x] Revisado y aprobado por el propietario

## MOV-014 — Corrección de un movimiento vigente
Se permite corregir cualquier dato de un Movimiento en estado `Vigente` excepto su identidad, incluido el `Tipo de movimiento` y su `Subtipo`, dentro de la ventana permitida (`CIC-023`). Al corregir un movimiento existente pueden conservarse las relaciones ya presentes aunque estén inactivas, mientras que toda relación nueva seleccionada debe estar activa; las reglas del tipo y subtipo resultantes se validan íntegramente sobre las relaciones vigentes tras la corrección, sin reactivaciones artificiales, movimientos compensatorios ficticios ni comparación detallada de impacto financiero. El estado `Anulado` solo puede alcanzarse mediante el procedimiento de anulación de `MOV-013`, nunca por edición ordinaria.

Cuando un `Anticipo` o un `Gasto compartido` tenga recuperaciones vigentes vinculadas: se bloquea el cambio de `Tipo de movimiento` y de `Subtipo`; se protegen las relaciones necesarias para la coherencia de las recuperaciones (Saldos y `Referencia` en `Anticipo`; en `Gasto compartido`, la `Referencia` y los participantes con recuperaciones o reembolsos vigentes vinculados, que no pueden eliminarse aunque dichas recuperaciones sean parciales); no se permite modificar la `Fecha` si el cambio dejara alguna recuperación vigente vinculada con fecha anterior a la de la operación original; se permite corregir `Concepto` dentro de la ventana de `CIC-023`; y dentro de `CIC-023` se permite corregir importes del `Anticipo` únicamente si su nuevo importe no queda por debajo de lo ya recuperado, y en `Gasto compartido` únicamente si el `Importe` total del `Gasto` no queda por debajo de la suma de aportaciones acordadas de sus participantes (`CMP-001`), pudiendo ajustarse la aportación acordada de un participante incluso por debajo de su `Recuperado neto` y aunque el `Gasto compartido` pertenezca a un ciclo bloqueado por `CIC-023` conforme a `CMP-009` (sin modificar el `Movimiento` original). Las recuperaciones se vinculan a la operación original sin modificarla, incluso cuando esta pertenezca a un ciclo bloqueado por `CIC-023`. Del mismo modo, cuando un `Gasto` (ordinario o `Compartido`) tenga `Devolución de gasto` o `Reembolso a participante` vigentes vinculados: se bloquea el cambio de `Tipo de movimiento` y de `Subtipo`; se protege la `Referencia` (cuando exista); no se permite modificar la `Fecha` si dejara algún movimiento derivado vigente con fecha anterior a la del `Gasto` original; no se permite reducir el `Importe` del `Gasto` por debajo de la suma de `Devolución de gasto` vigentes vinculadas; y no se permite modificar aportaciones acordadas de `Gasto compartido`, ni importes de `Recuperación de gasto compartido` o `Devolución de gasto`, si ello dejara el total `Reembolsado vigente` de algún participante afectado por encima del máximo reembolsable resultante (`max(0, Recuperado vigente - Importe recuperable ajustado)`).

Al corregir dentro de `CIC-023` una recuperación ya registrada (`Recuperación de anticipo` o `Recuperación de gasto compartido`), una `Devolución de gasto` o un `Reembolso a participante`: la nueva `Fecha` no puede ser anterior a la fecha de la operación original vinculada; el nuevo `Importe` no puede superar el pendiente correspondiente (excluyendo la propia recuperación, devolución o reembolso editado); no se puede cambiar el `Tipo`, `Subtipo`, la operación original vinculada, el participante en su caso, la `Subcategoría` derivada, la `Referencia` heredada ni la inversión de Saldos en `Recuperación de anticipo`. En `Recuperación de anticipo` solo son editables `Fecha` e `Importe`; en `Recuperación de gasto compartido` solo son editables `Fecha`, `Importe` y Saldo `Destino` (`Efectivo`); en `Devolución de gasto` solo son editables `Fecha` (no anterior a la del `Gasto` original), `Importe` (sin superar la capacidad devuelta pendiente, excluyendo la propia devolución) y Saldo `Destino` (`Efectivo`); y en `Reembolso a participante` solo son editables `Fecha` (no anterior a la del `Gasto` original), `Importe` (sin superar el exceso pendiente de reembolsar del participante, excluyendo el propio reembolso) y Saldo `Origen` (`Efectivo` con `Permite salida a Exterior = Sí`). En `Devolución de gasto` y `Reembolso a participante`, cambiar el `Gasto` original vinculado exige anular el movimiento (`MOV-013`) y registrarlo de nuevo desde el `Gasto` o participante correspondiente. En `Ingreso` asociado a una paga (`NOM-006`), cualquier cambio de `Subtipo` debe mantener la compatibilidad con el tipo de paga.

Cuando la corrección afecte a ciclos validados, se aplican la advertencia simple y el marcado de ciclos afectados (`CIC-007`..`CIC-011`).

- [x] Revisado y aprobado por el propietario

## MOV-015 — Rechazo íntegro de operaciones inválidas
Se rechaza de forma íntegra y sin efectos parciales, informando del motivo, cualquier registro o modificación de un Movimiento que incumpla las reglas vigentes de este catálogo sin duplicarlas (`MOV-002`, `MOV-003`, `MOV-006`..`MOV-009`, `MOV-011`..`MOV-014`, `REF-011`, `REF-012`, `NOM-006`, `CIC-016`, `CIC-023`), así como cualquier intento de borrado físico.

- [x] Revisado y aprobado por el propietario

## MOV-016 — Advertencia no bloqueante por posible duplicado
Dos hechos económicos reales distintos pueden coincidir en fecha, tipo, subtipo, saldos, importe, `Subcategoría` cuando proceda y `Referencia` cuando exista. Ante una coincidencia con un movimiento vigente, el sistema muestra una advertencia revisable sin bloquear automáticamente el registro, permitiendo confirmar que se trata de un hecho distinto.

- [x] Revisado y aprobado por el propietario

## MOV-017 — Capacidad devuelta y cálculo en vivo en devoluciones de gasto
El importe devuelto de un `Gasto` es la suma de los importes de las `Devolución de gasto` en estado `Vigente` vinculadas a él, y su capacidad devuelta pendiente es el importe original del `Gasto` menos dicha suma, calculados en vivo sin contadores almacenados editables ni redondeos silenciosos. Solo puede generarse una `Devolución de gasto` desde un `Gasto` en estado `Vigente` con capacidad pendiente positiva, y la suma de devoluciones vigentes vinculadas nunca puede superar el importe del `Gasto` original.

- [x] Revisado y aprobado por el propietario

## MOV-018 — Presentación del Subtipo en listados
En cualquier listado o vista donde aparezca un `Movimiento`, si tiene `Subtipo`, se muestra su denominación funcional específica y no el `Tipo` genérico, de modo que el usuario distinga directamente, sin abrir el detalle, una `Devolución de gasto`, una `Recuperación de anticipo`, una `Recuperación de gasto compartido`, un `Reembolso a participante`, una `Nómina`, un `Bonus`, etc. Si no hay `Subtipo`, se muestra el `Tipo`. La denominación mostrada es el nombre de presentación del `Subtipo` (`MOV-004`, `MOV-006`), nunca su código estable. No cambia la identidad ni el tratamiento económico del `Tipo` o `Subtipo` (`MOV-005`), no duplica atributos ni exige almacenar nada nuevo; el diseño visual concreto queda diferido.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### MOV-010 — Reconocimiento del gasto frente a la financiación de cuentas
- **Motivo:** Decisión del propietario en la consolidación de Movimientos 6a (`2026-12-09`): retirado como requisito independiente integrando sus reglas en `Gasto` (`MOV-008`) y `Transferencia` (`MOV-009`); las particularidades de financiación pertenecen a Planificación (`PLA`).
- **Sustituto:** `MOV-008`, `MOV-009`, `PLA`.
