# Ciclos (`CIC`)

Requisitos funcionales y reglas financieras vigentes del área de Ciclos y su validación.

---

## CIC-001 — Validación operativa obligatoria al cerrar un ciclo
El cierre del ciclo abierto exige obligatoriamente su validación operativa humana y nunca genera una fotografía persistida de sus cifras. Cada ciclo se valida y revalida de forma independiente, sin concepto de «cierre fuera de orden» ni dependencia del estado de validación de otros ciclos.

## CIC-002 — Revisión previa de solo lectura antes de validar
Antes de validar un ciclo existe una revisión previa de solo lectura que muestra las condiciones de validación y las incidencias del ciclo, sin modificar datos. El detalle de qué se muestra se define en el diseño.

## CIC-003 — Condiciones para validar un ciclo
En operativa ordinaria, la validación se ejecuta antes de cerrar el ciclo abierto y abrir el siguiente (`CIC-014`); si existen incidencias bloqueantes, no se continúa con el cierre. La validación exige coherencia financiera de los datos del ciclo y, una vez determinada la fecha de inicio del siguiente ciclo, la validación definitiva corresponde al periodo realmente cerrado (`CIC-014`). Para validar un ciclo ya cerrado (en particular, ciclos históricos migrados en estado `Cerrado` / `Sin validar`) o revalidar un ciclo cerrado (`CIC-006`), el ciclo debe contar con su ventana temporal cerrada ya transcurrida, sin reabrirse. Si el ciclo carece de planificación o su planificación se encuentra en estado `Borrador` (conservada al cerrarse en `Borrador` bloqueada definitivamente en solo lectura y sin efectos ejecutivos ni retroactividad conforme a `PLA-008`), se permite cerrar y validar con advertencia explícita de planificación no confirmada (`CIC-004`). El estado `Borrador` de otro ciclo no bloquea la validación.

## CIC-004 — Validación con ausencia de información no esencial
La ausencia de información no esencial no impide validar el ciclo, pero debe advertirse de forma visible sin presentar ninguna ausencia como cero ni como completa. No existe tratamiento especial para Comida ni se exige motivo manual obligatorio.

## CIC-005 — Comprobación manual de saldos bancarios al validar o revalidar un ciclo
Durante la validación y la revalidación de un ciclo, se consultan las `Cuenta`s de naturaleza `Efectivo` configuradas con el atributo `Comprobar al validar ciclo = Sí` (`CUE-004`) y se solicita introducir sus importes bancarios reales para contrastarlos con los saldos calculados (`CUE-006`). Los importes bancarios solicitados y los saldos calculados con los que se contrastan corresponden siempre a la **misma fecha de corte**: en la validación inicial de un ciclo abierto, el corte es el día anterior a la fecha civil del sistema (`CIC-020`), es decir, el fin que resultaría si el ciclo siguiente empezara en la fecha del sistema (`CIC-014`); en la revalidación de un ciclo cerrado, el corte es su fecha de fin histórica. Las diferencias detectadas y las comprobaciones incompletas se presentan como advertencias no bloqueantes (`CIC-002`, `CIC-004`), permitiendo cancelar la operación o continuar expresamente. Los importes bancarios introducidos no se persisten, no generan ajustes automáticos y nunca modifican los saldos calculados.

## CIC-006 — Estados de un ciclo y fallo ante error
Cada ciclo presenta un estado temporal (`Abierto` o `Cerrado`) y un estado de validación (`Sin validar`, `Validado` o `Pendiente de revisión`). En operativa ordinaria únicamente se admiten las combinaciones `Abierto` / `Sin validar`, `Cerrado` / `Validado` y `Cerrado` / `Pendiente de revisión`; un ciclo cerrado nunca se reabre. La combinación `Cerrado` / `Sin validar` se admite exclusivamente como consecuencia de la migración inicial de ciclos históricos: esos ciclos pueden validarse posteriormente sin reabrirse y, mientras no exista un acto expreso de validación, permanecen en `Sin validar` incluso ante correcciones financieras, sin añadir un estado nuevo, ni mecanismos de procedencia, ni validaciones históricas inventadas. Se conserva la revalidación expresa e independiente de los ciclos cerrados, incluida la revalidación voluntaria de un ciclo en estado `Validado`. El estado `Validado` se adquiere o recupera únicamente mediante confirmación expresa del revisor autorizado; deshacer una modificación no elimina automáticamente la marca `Pendiente de revisión`. Si el estado de validación no puede determinarse de forma íntegra, se informa del error y nunca se presenta un estado inventado ni se asume el ciclo como validado.

## CIC-007 — Historial de validaciones y revalidaciones
Se conserva únicamente el historial inmutable de los actos de validación y revalidación de cada ciclo, registrando ciclo, revisión, revisor autorizado, instante y, cuando proceda, el motivo de revalidación. Las modificaciones sobre hechos, clasificación, planificación o parámetros no generan evento propio en este historial.

## CIC-008 — Modificación ordinaria de ciclos validados sin reapertura
Se permite modificar por vía ordinaria los datos permitidos por cada dominio que afecten a un ciclo cerrado o validado, sin reapertura ni re-cierre y respetando la inmutabilidad de la fecha de inicio (`CIC-018`) y del mes financiado (`CIC-015`), así como las reglas de integridad propias de cada dominio; en particular, las altas, modificaciones y anulaciones directas de Movimientos están sujetas a la ventana permitida en `CIC-022` y la editabilidad de la planificación queda sujeta en todo caso a `PLA-008` (la validación o falta de validación de un ciclo nunca habilita la edición de la planificación de un ciclo cerrado ni de una planificación `Confirmada` de forma irreversible).

## CIC-009 — Advertencia simple antes de modificar un ciclo validado
Antes de confirmar una modificación que afecte a un ciclo validado se muestra una advertencia sencilla y cancelable, sin cálculo anticipado ni comparación detallada del impacto financiero.

## CIC-010 — Motivo obligatorio únicamente al revalidar
El motivo humano es obligatorio al revalidar un ciclo y se conserva en el historial de validaciones; no se solicita motivo durante las modificaciones.

## CIC-011 — Marca pendiente de revisión por modificaciones financieras
Una modificación de información financiera marca como `Pendiente de revisión` todos los ciclos validados afectados, directa o indirectamente. Las modificaciones sin efecto financiero no alteran el estado de validación del ciclo; en particular, anular un movimiento `Pendiente` (`MOV-013`) sin efecto financiero no altera el estado de validación. No se comparan los resultados financieros completos antes y después de cada operación.

## CIC-012 — Estado pendiente no bloqueante y comportamiento ante incertidumbre
El estado `Pendiente de revisión` es informativo y no bloquea operaciones ni consultas. Ante incertidumbre sobre el impacto de una modificación, se marcan como `Pendiente de revisión` los ciclos potencialmente afectados y se advierte al usuario, respetando siempre las reglas de integridad.

## CIC-013 — Maestro único y vías de creación de ciclos
El maestro único de ciclos es la única fuente para delimitar los periodos financieros del producto. Un ciclo solo puede crearse mediante tres vías únicas:
- **Migración inicial:** incorporación de los ciclos históricos al iniciar el producto.
- **Creación manual del primer ciclo:** cuando no exista ningún ciclo en el maestro, con una fecha de inicio civil real no posterior a la fecha civil del sistema (`CIC-020`).
- **Apertura conjunta al cerrar el ciclo actual:** apertura automática del ciclo siguiente como parte indivisible del cierre y validación del ciclo abierto (`CIC-014`).

No se admiten altas independientes posteriores, inserciones de ciclos omitidos antes del primero ni entre inicios existentes, ni aperturas automáticas por el cobro de una nómina, por el cambio de mes natural ni por el transcurso del tiempo. Ninguna creación puede tener fecha de inicio posterior a la fecha civil del sistema (`CIC-020`), alterar la asignación de movimientos `Activo` o `Pendiente` ni devolver editabilidad a movimientos bloqueados (`CIC-022`). La existencia de un borrador anticipado de planificación se rige por `PLA-013` y no altera estas reglas.

- **Por qué:** Separa la delimitación de los ciclos financieros del calendario natural y de los hechos salariales, manteniendo un único maestro cronológico sin catálogos paralelos.

## CIC-014 — Cierre y apertura conjunta de ciclos, fecha de inicio limpia y fin derivado
La fecha de inicio de cada ciclo es una fecha civil real del calendario (incluidos los años bisiestos). La fecha de fin nunca se introduce ni edita manualmente: se deriva automáticamente como el día civil inmediatamente anterior a la fecha de inicio del ciclo cronológicamente siguiente en el maestro completo. El último ciclo permanece en estado temporal `Abierto` y sin fecha de fin hasta que se cierre y se abra el ciclo siguiente; su fin no se completa con el reloj del sistema, con la fecha de última actividad (`MOV-016`) ni por cambio de mes natural. Al crear el primer ciclo se muestran la fecha de inicio y el mes financiado resultante (`CIC-015`).

El cierre del ciclo abierto y la apertura del ciclo siguiente se ejecutan mediante una única operación indivisible:
1. El usuario solicita cerrar el ciclo actual y se ejecutan las comprobaciones de validación (`CIC-002`, `CIC-003`, `CIC-005`). Si existen incidencias bloqueantes, no se continúa.
2. Superada la validación inicial, se propone la fecha de inicio del siguiente ciclo, por defecto la fecha civil del sistema (`CIC-020`), mostrando la fecha de inicio, la fecha de fin resultante del ciclo que se cierra y el mes financiado resultante del nuevo ciclo (`CIC-015`). Se admite elegir una fecha anterior —siempre posterior al inicio del ciclo que se cierra— únicamente si el intervalo cerrado entre esa fecha y la fecha del sistema, ambos incluidos, está limpio y no provoca reasignación de movimientos `Activo`, movimientos `Pendiente` ni otros hechos afectados. Si la fecha de inicio elegida produce una fecha de fin derivada **distinta** del corte ya comprobado (`CIC-005`), se revisan antes de confirmar las comprobaciones bancarias afectadas sobre el nuevo corte; con la fecha propuesta por defecto (la fecha del sistema) el fin derivado coincide con el corte ya comprobado y no hay re-chequeo.
3. Antes de confirmar definitivamente, se advierte sobre la nueva ventana de modificación (`CIC-022`) y se resuelve, cuando exista, el borrador anticipado de planificación conforme a `PLA-013`.
4. Tras la confirmación definitiva, se completan conjuntamente el cierre del ciclo anterior (derivando su fecha de fin sin alterar su identidad ni su mes financiado), el registro de su validación definitiva correspondiente al periodo realmente cerrado (`CIC-007`) y la apertura del nuevo ciclo.

La operación es indivisible: ante cancelación o fallo, el ciclo actual sigue `Abierto` y `Sin validar`, no se crea el ciclo siguiente y el borrador anticipado, si existía, se conserva intacto (`PLA-013`).

## CIC-015 — Mes financiado automático, inmutable y único
El mes financiado identifica el mes y año naturales a los que da cobertura financiera el ciclo. Se determina automáticamente y exclusivamente en el momento de creación del ciclo y es inmutable: no se modifica ni se recalcula por cambios de configuración. Si la fecha de inicio es igual o anterior al día límite global configurable (por defecto, el día 10 del mes), el ciclo financia el mes natural de su fecha de inicio; si es posterior, financia el mes natural siguiente. Cada combinación de mes y año financiado es única en todo el maestro (no pueden coexistir dos ciclos con el mismo mes financiado) y la secuencia de meses financiados debe respetar el orden cronológico de los ciclos; si la determinación automática produjera duplicidad o desorden, el alta se rechaza (`CIC-019`). El día límite es un parámetro global del producto; su cambio no recalcula ni modifica el mes financiado de ningún ciclo existente, incluido el abierto, no altera el estado de validación de los ciclos (`CIC-011`) y solo afecta a los ciclos creados después. No se exige continuidad mensual obligatoria ni se crean ciclos automáticos para rellenar meses sin ciclo.

## CIC-016 — Duración real, duración provisional y aviso de superación
La duración real de un ciclo con fin temporal queda determinada exclusivamente por el intervalo cerrado entre su fecha de inicio y su fecha de fin derivada (`[Inicio, Fin]`), sin duración mínima fija ni coincidencia obligatoria con el mes natural. Para el último ciclo en estado `Abierto`, que carece de fecha de fin derivada, se utiliza una duración provisional configurable, con 30 días como valor predeterminado, para proyectar el fin del ciclo abierto y realizar previsiones. Superar la duración provisional no provoca el cierre automático del ciclo ni la apertura del siguiente; se muestra un aviso informativo y no bloqueante, los días restantes previstos nunca son negativos y esta duración provisional no condiciona la validación del ciclo ni la asignación de movimientos.

## CIC-017 — Asignación automática de movimientos por fecha
La pertenencia de cada hecho económico con fecha a su ciclo se determina automáticamente a partir de su fecha civil real y de las ventanas del maestro completo de ciclos, sin vínculo manual. Un hecho con fecha civil `F` pertenece al único ciclo cuya ventana lo contiene de forma inclusiva (`Inicio <= F <= Fin`, o `Inicio <= F` en el último ciclo `Abierto`). En los límites, un hecho fechado en el `Inicio` o en el `Fin` de un ciclo pertenece a ese ciclo; un hecho fechado en la víspera de un `Inicio` pertenece al ciclo inmediatamente anterior si existe, y los hechos con fecha anterior al primer `Inicio` del maestro carecen de ciclo asignable y no pueden registrarse como Movimientos (`MOV-002`): los hechos anteriores al inicio del seguimiento financiero se representan mediante saldos de apertura (`CUE-005`).

## CIC-018 — Integridad e inmutabilidad temporal del maestro
Cada ciclo conserva un identificador estable e inmutable y una única fecha de inicio inmutable una vez creado, incluso mientras permanece `Abierto`; no se rectifican fechas de inicio ni se eliminan, fusionan o renumeran ciclos. Las ventanas de los ciclos son estrictamente cronológicas, contiguas y nunca se solapan: cada ciclo posterior comienza estrictamente después del inicio de su predecesor.

## CIC-019 — Rechazo de operaciones inválidas sin correcciones automáticas
Se rechaza de forma íntegra cualquier operación inválida sobre el maestro de ciclos, informando claramente del motivo y sin aplicar correcciones automáticas ni efectos parciales. En particular, se rechaza omitir la fecha de inicio, proponer una fecha civil inexistente o incumplir las vías y condiciones de creación o cierre (`CIC-013`, `CIC-014`), la unicidad y orden cronológico del mes financiado (`CIC-015`) o la inmutabilidad de la fecha de inicio, el mes financiado, los campos derivados y el identificador del ciclo (`CIC-018`).

## CIC-020 — Referencia temporal del sistema
La referencia temporal del producto es la fecha civil del sistema en la zona horaria configurada para MyFinanzas (`Europe/Madrid` en esta instalación), común para Movimientos y Ciclos, que determina el ciclo actual, el corte del ciclo abierto y los días transcurridos reales del ciclo: contados hasta la **fecha de fin** del ciclo cuando está **cerrado**, y hasta la **fecha del sistema** en el ciclo **abierto**, sin limitarlos a la duración provisional. El ciclo actual es el único ciclo cuya ventana contiene la fecha del sistema; si esta es anterior al primer inicio o no existen ciclos en el maestro, no existe ciclo actual, y en el último ciclo `Abierto` el corte aplicable coincide con la fecha del sistema cuando es igual o posterior a su inicio. La fecha de última actividad de los hechos económicos se rige de forma independiente por `MOV-016` y nunca sustituye a la fecha del sistema.

## CIC-021 — Declaración de ciclo sin hechos registrados
Un ciclo solo se declara sin hechos registrados cuando todas las fuentes aplicables se han consultado correctamente y ninguna contiene hechos asociados al ciclo. No se requieren certificaciones manuales ni mecanismos adicionales, y nunca se declara sin hechos cuando alguna fuente aplicable ha fallado o no ha podido consultarse.

## CIC-022 — Ventana permitida para operaciones económicas directas sobre Movimientos
Las altas, modificaciones y anulaciones de Movimientos en estado `Activo`, así como todas las operaciones con efecto financiero directo sobre Movimientos, se admiten únicamente en el ciclo actual y en el inmediatamente anterior, bloqueando operaciones económicas directas sobre Movimientos en ciclos anteriores al inmediatamente anterior. Si se modifica la fecha de un Movimiento `Activo`, tanto el ciclo de origen como el de destino deben pertenecer a esa ventana permitida.

La ventana se determina a partir del ciclo al que pertenece la fecha del Movimiento (`CIC-017`) y la fecha civil del sistema en el momento de la operación (`CIC-020`), y ninguna operación sobre el maestro de ciclos la amplía ni devuelve editabilidad a movimientos ya bloqueados. Antes de confirmar el cierre del ciclo actual y la apertura del siguiente (`CIC-014`) se advierte claramente de la fecha de corte a partir de la cual los movimientos anteriores dejarán de admitir altas, modificaciones y anulaciones; este nuevo bloqueo se hace efectivo al completar correctamente la operación conjunta de cierre y apertura. No existen excepciones económicas, reaperturas, duración mínima ni periodos de gracia fuera de las reglas explícitas de cada dominio:
- Las excepciones sin efecto financiero directo sobre Movimientos —en particular, la anulación de movimientos `Pendiente` (`MOV-013`) y la marca opcional `Pendiente de revisar` (`MOV-015`)—, así como la confirmación de financiación coordinada (`MOV-013`, `GAS-005`), se rigen por sus requisitos propios sin ampliar esta ventana económica.
- La confirmación de la planificación y la confirmación de sus movimientos `Pendiente` conservan sus restricciones específicas en Planificación (`PLA-008`, `PLA-009`).
- Los ciclos validados afectados por operaciones financieras permitidas, así como por cambios con impacto financiero procedentes de otras áreas, quedan en estado `Pendiente de revisión` conforme a `CIC-008`..`CIC-012`, sin constituir una excepción al bloqueo.
- Los informes permanecen vivos (`INF-003`): el bloqueo protege frente a cambios directos y no implica fotografías inmutables.

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes. Esta sección no es normativa y esos IDs no se reutilizan.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `CIC-017` | Rectificación del inicio del ciclo abierto | Decisión del propietario, Misión #38 (2026-12-13): con el modelo de cierre y apertura conjunta la fecha de inicio de cada ciclo es inmutable una vez creado, incluso mientras está abierto; se eliminan las reglas y flujos de rectificación del inicio. | `CIC-014`, `CIC-018`. |
| `CIC-020` | Vista previa estructural y confirmación al modificar inicios | Decisión del propietario, ola 3: se elimina la vista previa de impacto estructural; basta con mostrar las fechas resultantes al crear el primer ciclo o cerrar el ciclo actual (`CIC-014`). | `CIC-014`. |
