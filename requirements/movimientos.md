# Movimientos (`MOV`)

Requisitos funcionales vigentes de la mecánica común del área de Movimientos (identidad, fecha, importe, estructura común, catálogo de tipos y subtipos, estados, relaciones de origen, corrección, anulación, atomicidad, duplicados, marca opcional de revisión y última actividad). El significado económico, las condiciones particulares y los cálculos de cada operación residen en sus dominios propietarios (`GAS`, `GAS-CMP`, `ING`, `TRA`, `TRA-ANT`, `INV`, `DEU`).

---

## MOV-001 — Naturaleza del Movimiento e identidad estable
Un `Movimiento` registrado directamente por el usuario representa un hecho económico real ya ejecutado (entrada, salida —incluidas cuotas y amortizaciones de deuda—, traslado entre cuentas propias o flujo de inversión) y nace en estado `Activo` (`MOV-013`). Únicamente las `Transferencia`s ordinarias generadas al confirmar una planificación (`PLA-009`, `MOV-013`) y las `Transferencia`s ordinarias o `Anticipo`s generados como aún no ejecutados mediante registro coordinado de gasto y financiación (`GAS-005`, `MOV-013`) nacen en estado `Pendiente` sin efecto económico hasta su confirmación. No representa una previsión, una simulación, un cobro automático ni el saldo de apertura de una `Cuenta` (`CUE-005`). Todo `Movimiento` posee una identidad única, estable e inmutable que nunca se reutiliza.

## MOV-002 — Fecha civil real e importe monetario del Movimiento
Todo `Movimiento` (incluidos los `Pendiente`s generados al confirmar la planificación del ciclo actual, `PLA-009`) registra una fecha civil —no futura respecto a la fecha civil del sistema (`CIC-020`)— con un ciclo asignable obtenido mediante consulta obligatoria a `CIC` (`CIC-017`), rechazándose todo `Movimiento` sin ciclo asignable (`MOV-010`), y un importe en euros (`EUR`) estrictamente positivo con exactitud al céntimo y sin redondeo silencioso. Los `Movimiento`s `Pendiente`s generados por planificación (`PLA-009`) nacen con fecha inicial igual a la `Fecha de inicio` del ciclo actual (`CIC-014`) y la mantienen como fecha prevista hasta su confirmación como `Activo` con la fecha civil real del hecho económico (`MOV-013`).

## MOV-003 — Estructura común del Movimiento
Todo `Movimiento` referencia por su identificador único, estable e inmutable un `Tipo de movimiento` y, opcionalmente, un `Subtipo` perteneciente a ese `Tipo` (`MOV-006`, cuya ausencia representa el comportamiento ordinario del `Tipo`), nunca su texto descriptivo. Registra además un estado (`Pendiente`, `Activo` o `Anulado`, `MOV-013`), las relaciones funcionales de origen automáticas cuando proceda (`MOV-014`), una `Cuenta Origen`, una `Cuenta Destino` y, según las condiciones particulares definidas por cada dominio propietario:
- la `Subcategoría` (`CLA-001`) —seleccionada únicamente en `Gasto` (`GAS-001`) y derivada automáticamente de la relación con el `Gasto` original, sin duplicar el dato, en `Recuperación de gasto compartido` (`GAS-CMP-003`), `Devolución de gasto` (`GAS-003`) y `Reembolso a participante` (`GAS-CMP-006`)—; cuando incluye o deriva `Subcategoría`, su `Categoría` se deriva de ella sin duplicarse (`CLA-003`);
- la `Partida` opcional exclusivamente en `Gasto` (`PLA-001`, `GAS-001`);
- la `Deuda` asociada cuando corresponda, derivada de la `Partida` o seleccionada directamente en `Amortización extraordinaria` (`DEU-005`, `DEU-006`, `GAS-001`);
- la `Cartera de inversión` asociada en operaciones de inversión (`INV-001`);
- como máximo una `Referencia`, cuya exigencia se rige exclusivamente por `REF-004` y `REF-005`.

Los `Ingreso`s, las demás `Transferencia`s y las operaciones de inversión no llevan `Subcategoría` ni `Partida`. Las condiciones particulares de obligatoriedad, opcionalidad, herencia o prohibición de cada relación residen en sus dominios propietarios (`GAS`, `GAS-CMP`, `ING`, `TRA`, `TRA-ANT`, `INV`, `DEU`, `CLA`, `PLA`, `REF`).

## MOV-004 — Texto informativo libre (`Concepto`) frente a `Subtipo` estructurado
Un `Movimiento` puede incluir `Concepto` como único texto libre informativo opcional. El texto libre nunca clasifica el hecho económico ni modifica su `Tipo de movimiento`, su `Subtipo` ni su tratamiento económico. El `Subtipo` (`MOV-006`) es un campo estructurado opcional de valores cerrados definidos por el sistema, distinto e independiente de `Concepto`.

## MOV-005 — Comportamiento determinado por la identidad de Tipo y Subtipo
Las reglas funcionales y el tratamiento económico del hecho dependen exclusivamente de la identidad estable del `Tipo de movimiento` y, cuando exista, de su `Subtipo` (`MOV-006`), nunca de su nombre visible ni de texto descriptivo; renombrar un `Tipo` o `Subtipo` no altera el comportamiento ni la clasificación (`CLA-002`, `REF-002`, `CUE-001`). El `Subtipo` es independiente de `Categoría`, `Subcategoría` y `Partida`. El texto libre de `Concepto` (`MOV-004`) y la `Referencia` (`REF-001`) nunca alteran el tratamiento económico ni la imputación. El significado económico y las reglas particulares de cada combinación residen en su dominio propietario (`ING`, `GAS`, `GAS-CMP`, `TRA`, `TRA-ANT`, `INV`, `DEU`).

## MOV-006 — Catálogo de tipos y subtipos de Movimiento
Este requisito es la única fuente normativa del catálogo de `Tipo`s y `Subtipo`s de `Movimiento`. El catálogo es cerrado, definido por el sistema y no configurable por el usuario. Cada `Tipo` y cada `Subtipo` posee un código identificativo único, estable e inmutable y un nombre descriptivo para su presentación (`CLA-002`, `REF-002`, `CUE-001`). Cada `Subtipo` pertenece exclusivamente a un `Tipo`, la ausencia de `Subtipo` representa el comportamiento ordinario del `Tipo`, y cada subtipo dispone del atributo funcional booleano **`Permite alta directa`**, definido por el sistema y no configurable por el usuario.

El catálogo comprende **cinco tipos base** y **trece subtipos explícitos** (ocho de alta directa y cinco de generación contextual):

| Tipo | Subtipo | Permite alta directa |
| --- | --- | --- |
| `Ingreso` | `Nómina` | Sí |
| `Ingreso` | `Bonus` | Sí |
| `Ingreso` | `Intereses` | Sí |
| `Ingreso` | `Promoción` | Sí |
| `Gasto` | `Compartido` | Sí |
| `Gasto` | `A reponer` | Sí |
| `Gasto` | `Amortización extraordinaria` | Sí |
| `Transferencia` | `Anticipo` | Sí |
| `Transferencia` | `Recuperación de anticipo` | No |
| `Transferencia` | `Recuperación de gasto compartido` | No |
| `Transferencia` | `Devolución de gasto` | No |
| `Transferencia` | `Reembolso a participante` | No |
| `Transferencia` | `Reposición de fondos` | No |

Los tipos `Inversión` y `Recuperación de inversión` carecen de subtipos (únicamente `Subtipo` vacío) y admiten alta directa. Asimismo, la ausencia de `Subtipo` en `Ingreso`, `Gasto` y `Transferencia` admite alta directa.

Los subtipos con `Permite alta directa = No` se generan únicamente desde su contexto autorizado —gobernado por el dominio propietario correspondiente—, no aparecen como opciones de creación directa y no pueden asignarse mediante corrección para eludir la restricción (`MOV-009`); siguen siendo consultables, filtrables y corregibles conforme a sus reglas. Esta restricción se aplica tanto en interfaz como en validación funcional, sin prescribir su implementación física. Las reglas económicas de cada tipo y subtipo residen en sus dominios propietarios (`ING`, `GAS`, `GAS-CMP`, `TRA`, `TRA-ANT`, `INV`, `DEU`), y la matriz de exigencia de `Referencia` reside exclusivamente en `REF-005`.

## MOV-007 — Coherencia con la fecha de apertura de las Cuentas implicadas
No se permite registrar ni modificar un `Movimiento` cuya fecha sea anterior a la `Fecha apertura` de cualquiera de las `Cuenta`s implicadas (`Cuenta Origen`, `Cuenta Destino` o `Cartera de inversión` asociada), cuando dicha fecha esté informada (`CUE-005`). La protección frente a modificaciones de la `Fecha apertura` de una `Cuenta` que dejaran movimientos anteriores a ella reside en `CUE-005`.

## MOV-008 — Anulación lógica irreversible del Movimiento
Todo `Movimiento` se gestiona mediante anulación lógica, sin borrado físico ni creación de movimientos compensatorios ficticios; los estados y sus efectos se rigen por `MOV-013`. La anulación es irreversible y requiere confirmación previa; los movimientos `Anulado`s conservan su información y relaciones de origen (`MOV-014`) y se consultan mediante el filtro «Incluir anulados», sin admitir edición, confirmación ni reactivación.

Cuando la anulación de un `Movimiento` en estado `Activo` afecte a ciclos validados, se aplican las reglas de advertencia simple y marcado de ciclos afectados (`CIC-008`..`CIC-012`), dentro de la ventana permitida (`CIC-022`). Por el contrario, la anulación de un `Movimiento` en estado `Pendiente` carece de efecto financiero, no marca ciclos (`CIC-011`) y se admite en cualquier momento con independencia de su antigüedad (`CIC-022`, `MOV-013`).

Toda anulación respeta adicionalmente las restricciones, confirmaciones y efectos particulares definidos por el dominio propietario de cada operación: devoluciones de gasto (`GAS-003`), reposiciones de fondos (`GAS-004`), financiación asociada (`GAS-005`), gastos compartidos y sus operaciones derivadas (`GAS-CMP-001`, `GAS-CMP-003`, `GAS-CMP-006`), anticipos y sus recuperaciones (`TRA-ANT-001`, `TRA-ANT-002`) y deudas (`DEU-008`).

## MOV-009 — Corrección de un Movimiento en estado Activo
Se permite corregir cualquier dato de un `Movimiento` en estado `Activo` excepto su identidad y sus relaciones funcionales de origen automáticas (`MOV-014`), dentro de la ventana permitida (`CIC-022`). El estado `Anulado` solo puede alcanzarse mediante el procedimiento de anulación de `MOV-008`, nunca por edición ordinaria.

Se permite modificar el `Tipo de movimiento` y su `Subtipo`, excepto cuando ello eluda la restricción de alta directa (`MOV-006`: no puede asignarse un subtipo con `Permite alta directa = No` mediante corrección) o cuando lo impida una protección del dominio propietario. En un `Movimiento` originado en una planificación (`MOV-014`, `PLA-009`), no se permite modificar su `Fecha` fuera de la ventana `[Inicio, Fin]` del ciclo de su planificación origen (`CIC-017`).

Al corregir un `Movimiento` en estado `Activo` pueden conservarse las relaciones ya presentes aunque estén inactivas, mientras que toda relación nueva seleccionada debe estar `Activa` (salvo las excepciones previstas en `REF-003` e `INV-001`); las reglas del tipo y subtipo resultantes se validan íntegramente sobre las relaciones vigentes tras la corrección, sin reactivaciones artificiales, movimientos compensatorios ficticios ni comparación detallada de impacto financiero. Cuando la corrección afecte a ciclos validados, se aplican la advertencia simple y el marcado de ciclos afectados (`CIC-008`..`CIC-012`).

Toda corrección respeta adicionalmente las restricciones y protecciones particulares definidas por cada dominio propietario: ingresos con asociación salarial (`ING-001`, `NOM-005`), devoluciones de gasto (`GAS-003`), gastos a reponer y reposiciones (`GAS-004`), financiación asociada (`GAS-005`), gastos compartidos (`GAS-CMP-001`, `GAS-CMP-003`, `GAS-CMP-006`, `GAS-CMP-007`), anticipos (`TRA-ANT-001`, `TRA-ANT-002`), deudas (`DEU-006`, `DEU-007`, `DEU-008`) y referencias (`REF-006`).

## MOV-010 — Rechazo íntegro y atomicidad de operaciones inválidas
Toda operación de registro, confirmación, corrección o anulación sobre `Movimiento`s —incluidas las operaciones conjuntas que afectan a más de un movimiento, como el registro o anulación coordinados de gasto y financiación (`GAS-005`) y la generación o anulación conjunta de pendientes desde planificación (`PLA-008`, `PLA-009`)— es atómica: se rechaza de forma íntegra y sin efectos parciales, informando claramente del motivo, cualquier operación que incumpla las reglas vigentes de este catálogo o intente un borrado físico.

## MOV-011 — Advertencia no bloqueante por posible duplicado
Dos hechos económicos reales distintos pueden coincidir en fecha, tipo, subtipo, cuentas, importe, `Subcategoría` cuando proceda y `Referencia` cuando exista. Ante una coincidencia con un `Movimiento` en estado `Activo`, el sistema muestra una advertencia revisable sin bloquear automáticamente el registro, permitiendo confirmar que se trata de un hecho distinto.

## MOV-012 — Presentación del Subtipo en listados
En cualquier listado o vista donde aparezca un `Movimiento`, si tiene `Subtipo`, se muestra su denominación funcional específica y no el `Tipo` genérico, de modo que el usuario distinga directamente, sin abrir el detalle, una `Devolución de gasto`, una `Recuperación de anticipo`, una `Recuperación de gasto compartido`, un `Reembolso a participante`, una `Nómina`, un `Bonus`, una `Promoción`, una `Amortización extraordinaria`, etc. Si no hay `Subtipo`, se muestra el `Tipo`. La denominación mostrada es el nombre de presentación del `Subtipo` (`MOV-004`, `MOV-006`), nunca su código estable. No cambia la identidad ni el tratamiento económico del `Tipo` o `Subtipo` (`MOV-005`), no duplica atributos ni exige almacenar nada nuevo; el diseño visual concreto queda diferido.

## MOV-013 — Estados del Movimiento (`Pendiente`, `Activo`, `Anulado`), acciones y efectos
Todo `Movimiento` posee uno de tres estados: `Pendiente`, `Activo` o `Anulado`. El estado es informativo y nunca se edita directamente:
- **Nacimiento:** todo `Movimiento` registrado directamente por el usuario nace en estado `Activo`; únicamente las `Transferencia`s ordinarias generadas al confirmar una planificación (`PLA-009`) y las `Transferencia`s ordinarias o `Anticipo`s generados como aún no ejecutados mediante registro coordinado (`GAS-005`) nacen en estado `Pendiente`.
- **Efectos financieros:** únicamente los `Movimiento`s en estado `Activo` producen efectos financieros (posiciones de cuentas `CUE-006`, gasto neto `GAS-002`, consumo presupuestario `PLA-004`, capital de deudas `DEU-007`, informes en vivo `INF-003` y fecha de última actividad `MOV-016`). Los `Movimiento`s `Pendiente` y `Anulado` carecen de efecto financiero.
- **Acciones sobre `Pendiente`:** en cuanto a ciclo de vida y efecto económico, admite exclusivamente **Confirmar** (`Pendiente -> Activo`) y **Anular** (`Pendiente -> Anulado`, irreversible); además admite activar o desactivar la marca opcional no financiera `Pendiente de revisar` (`MOV-015`), sin alterar sus efectos ni su ausencia de impacto financiero.
  - **Confirmar** abre el formulario de confirmación con los datos conocidos prerrellenados (incluyendo la `Cuenta Destino` derivada y no editable cuando proceda de planificación `PLA-009` o de registro coordinado `GAS-005`) para revisar y ajustar `Cuenta Origen`, `Fecha` bancaria real, `Importe` y `Concepto`, aplicando íntegramente las validaciones ordinarias de Movimientos (`MOV-002`, `MOV-007`, `MOV-010`, `CIC-022`), las reglas del tipo y subtipo (`TRA-001`, `TRA-ANT-001`) y las restricciones de fecha del proceso de origen (`PLA-009` o `GAS-005`).
  - **Anular** pasa el `Movimiento` a `Anulado` de forma irreversible (`MOV-008`), conservando sus datos y relaciones de origen (`MOV-014`), sin efecto financiero ni marcado de ciclos (`CIC-011`), y se admite en cualquier momento con independencia de su antigüedad (`CIC-022`).
- **Presentación:** los `Movimiento`s `Pendiente` se muestran en los listados operativos de `MOV` con su estado diferenciado; los `Anulado`s se consultan mediante el filtro «Incluir anulados» (`MOV-008`).

## MOV-014 — Relaciones funcionales de origen
Sin utilizar el maestro de `Referencia`s (`REF-004`), el sistema conserva de forma automática, inmutable y preservada tras cualquier anulación (`MOV-008`, `PLA-008`) las relaciones funcionales de origen de cada `Movimiento`:
- **Origen en planificación:** vincula cada `Movimiento` generado al confirmar una planificación (`PLA-009`) con la identidad única, estable e inmutable de su planificación origen (`PLA-006`).
- **Origen en movimiento:** vincula cada `Movimiento` derivado con la identidad única, estable e inmutable del `Movimiento` original del que procede. Aplica a `Recuperación de anticipo` (`TRA-ANT-002`), `Recuperación de gasto compartido` (`GAS-CMP-003`), `Devolución de gasto` (`GAS-003`), `Reembolso a participante` (`GAS-CMP-006`) y `Reposición de fondos` (`GAS-004`), así como a la `Transferencia` ordinaria o `Anticipo` generado como financiación asociada en un registro coordinado (`GAS-005`), conservando cuando corresponda la relación específica con el participante (`GAS-CMP-002`) sin duplicar atributos derivables (`Subcategoría`, `Referencia` ni `Partida`).

## MOV-015 — Marca opcional «Pendiente de revisar» en Movimientos
Todo `Movimiento` en estado `Pendiente` o `Activo` admite una marca opcional `Pendiente de revisar`, activable y desactivable explícitamente por el usuario con independencia del ciclo al que pertenezca el `Movimiento` (incluso fuera de la ventana `CIC-022`). Esta marca es completamente independiente de los estados del `Movimiento` (`Pendiente`, `Activo`, `Anulado`, `MOV-013`) y del estado `Pendiente de revisión` de los ciclos (`CIC-008`..`CIC-012`), sin crear un cuarto estado ni estructuras de conciliación bancaria (no existen actas de conciliación, saldos declarados ni fechas de comprobación).

- **Efecto financiero nulo:** activar o desactivar `Pendiente de revisar` no produce efecto económico ni altera el cómputo en `CUE`, `GAS`, `GAS-CMP`, `PLA`, `DEU`, `TRA-ANT` ni en los informes vivos (`INF-003`, `INF-007`, `INF-008`). Un `Gasto` en estado `Activo` marcado como `Pendiente de revisar` sigue computando íntegro; un `Movimiento` en estado `Pendiente` marcado sigue sin tener efecto financiero (`MOV-013`). Tampoco marca ciclos validados como `Pendiente de revisión` (`CIC-011`) ni amplía la ventana económica de `CIC-022`.
- **Filtro y vista de pendientes:** los listados de `MOV` permiten filtrar los movimientos marcados como `Pendiente de revisar` con independencia del filtro de estado (`Pendiente`, `Activo`, `Anulado`) y de la situación derivada de reposición (`GAS-004`). Los movimientos marcados (excluyendo `Anulado`s) alimentan en vivo el bloque correspondiente de la vista transversal de pendientes (`INF-009`).
- **Relación con ciclo de vida:** la confirmación (`MOV-013`) o corrección (`MOV-009`) conserva o permite actualizar la marca sin alterar las reglas de validación ni la ventana `CIC-022` aplicables a los datos económicos. La anulación lógica irreversible (`MOV-008`) deja el `Movimiento` `Anulado` en solo lectura (sin admitir cambios en la marca) y lo excluye de `INF-009`. Las discrepancias detectadas frente a saldos bancarios o capitales pendientes se resuelven exclusivamente mediante altas, correcciones (`MOV-009`) y anulaciones (`MOV-008`) dentro de `CIC-022`, sin movimientos artificiales de ajuste o regularización.

## MOV-016 — Fecha de última actividad
El sistema deriva en vivo la **fecha de última actividad** como la fecha civil más reciente entre los `Movimiento`s en estado `Activo` disponibles (`MOV-013`, excluyendo `Pendiente` y `Anulado`), sin almacenamiento autónomo editable. Actúa únicamente como indicador informativo de actualidad de los datos y nunca sustituye a la fecha civil del sistema (`CIC-020`) para determinar el ciclo actual, el corte del ciclo abierto, los días transcurridos ni el cierre de un ciclo. Cuando no existan `Movimiento`s en estado `Activo`, se declara explícitamente la ausencia de actividad sin presentar una fecha inventada (`CUE-010`).

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes. Esta sección no es normativa y esos IDs no se reutilizan.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `MOV-010` | Reconocimiento del gasto frente a la financiación de cuentas | Decisión del propietario en la consolidación de Movimientos 6a (`2026-12-09`): retirado como requisito independiente integrando sus reglas en `Gasto` (`GAS-001`) y `Transferencia` (`TRA-001`); las particularidades de financiación pertenecen a Planificación (`PLA`). | `GAS-001`, `TRA-001`, `PLA`. |
| `MOV-020` | Situación derivada de reposición en listados y detalle | Decisión del propietario en la revisión funcional de Movimientos (`2026-12-13`, Misión #38): retirado como requisito independiente e integrado en el requisito de gastos a reponer y reposiciones de fondos (`GAS-004`). | `GAS-004`. |
