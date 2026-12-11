# Ciclos (`CIC`)

Requisitos funcionales y reglas financieras vigentes del área de Ciclos y su validación.

---

## CIC-001 — Validación operativa independiente de cada ciclo
El cierre de un ciclo es una validación operativa humana, no una fotografía persistida de sus cifras. Cada ciclo se valida de forma independiente, sin concepto de «cierre fuera de orden» ni dependencia del estado de validación de otros ciclos.

- [x] Revisado y aprobado por el propietario

## CIC-002 — Revisión previa de solo lectura antes de validar
Antes de validar un ciclo existe una revisión previa de solo lectura que muestra las condiciones de validación y las incidencias del ciclo, sin modificar datos. El detalle de qué se muestra se define en el diseño.

- [x] Revisado y aprobado por el propietario

## CIC-003 — Condiciones para validar un ciclo
Para validar un ciclo se exige que el ciclo esté finalizado con ventana temporal determinada, que su fecha de fin haya transcurrido realmente y coherencia financiera de sus datos. Si el ciclo carece de planificación o su planificación quedó en estado `Borrador` al finalizar el ciclo (conservada en `Borrador` bloqueada en solo lectura y sin efectos ejecutivos ni retroactividad conforme a `PLA-007`), se permite validar con advertencia explícita de planificación no confirmada (`CIC-004`). El estado `Borrador` de otro ciclo no bloquea la validación. La creación de un ciclo no habilita la validación de otro ciclo antes de que su fecha de fin haya transcurrido.

- [x] Revisado y aprobado por el propietario

## CIC-004 — Validación con ausencia de información no esencial
La ausencia de información no esencial no impide validar el ciclo, pero debe advertirse de forma visible sin presentar ninguna ausencia como cero ni como completa. No existe tratamiento especial para Comida ni se exige motivo manual obligatorio.

- [x] Revisado y aprobado por el propietario

## CIC-005 — Estados de validación de un ciclo y fallo ante error
Cada ciclo presenta un estado de validación (`Sin validar`, `Validado` o `Pendiente de revisión`) independiente de su estado `Abierto` o `Cerrado`. La revalidación voluntaria de un ciclo en estado `Validado` está permitida. El estado `Validado` se recupera únicamente mediante confirmación expresa del revisor autorizado; deshacer una modificación no elimina automáticamente la marca `Pendiente de revisión`. Si el estado de validación no puede determinarse de forma íntegra, se informa del error y nunca se presenta un estado inventado ni se asume el ciclo como validado.

- [x] Revisado y aprobado por el propietario

## CIC-006 — Historial de validaciones y revalidaciones
Se conserva únicamente el historial inmutable de los actos de validación y revalidación de cada ciclo, registrando ciclo, revisión, revisor autorizado, instante y, cuando proceda, el motivo de revalidación. Las modificaciones sobre hechos, clasificación, planificación o parámetros no generan evento propio en este historial.

- [x] Revisado y aprobado por el propietario

## CIC-007 — Modificación ordinaria de ciclos validados sin reapertura
Se permite modificar hechos, clasificación, planificación y parámetros de un ciclo validado por vía ordinaria, salvo su fecha de inicio, que solo puede rectificarse en el ciclo abierto (`CIC-017`), y su mes financiado, que es inmutable (`CIC-014`), sin reapertura ni re-cierre y respetando las reglas de integridad del maestro de ciclos; en particular, las altas, modificaciones y anulaciones directas de Movimientos están sujetas a la ventana permitida en `CIC-023` y la editabilidad de la planificación queda sujeta en todo caso a `PLA-007` (la validación o falta de validación de un ciclo nunca habilita la edición de la planificación de un ciclo finalizado ni de una planificación `Confirmada` de forma irreversible).

- [x] Revisado y aprobado por el propietario

## CIC-008 — Advertencia simple antes de modificar un ciclo validado
Antes de confirmar una modificación que afecte a un ciclo validado se muestra una advertencia sencilla y cancelable, sin cálculo anticipado ni comparación detallada del impacto financiero.

- [x] Revisado y aprobado por el propietario

## CIC-009 — Motivo obligatorio únicamente al revalidar
El motivo humano es obligatorio al revalidar un ciclo y se conserva en el historial de validaciones; no se solicita motivo durante las modificaciones.

- [x] Revisado y aprobado por el propietario

## CIC-010 — Marca pendiente de revisión por modificaciones financieras
Una modificación de información financiera marca como `Pendiente de revisión` todos los ciclos validados afectados, directa o indirectamente. Confirmar o devolver a `Borrador` la planificación de un ciclo `Validado` (`PLA-007`) marca dicho ciclo como `Pendiente de revisión`. Las modificaciones sin efecto financiero no alteran el estado de validación del ciclo; en particular, anular un movimiento `Pendiente` (`MOV-021`) sin efecto financiero no altera el estado de validación. No se comparan los resultados financieros completos antes y después de cada operación.

- [x] Revisado y aprobado por el propietario

## CIC-011 — Estado pendiente no bloqueante y comportamiento ante incertidumbre
El estado `Pendiente de revisión` es informativo y no bloquea operaciones ni consultas. Ante incertidumbre sobre el impacto de una modificación, se marcan como `Pendiente de revisión` los ciclos potencialmente afectados y se advierte al usuario, respetando siempre las reglas de integridad.

- [x] Revisado y aprobado por el propietario

## CIC-012 — Maestro único y creación manual sin fechas futuras
El maestro único de ciclos es la única fuente para delimitar los periodos financieros del producto. La creación de cada ciclo es exclusivamente manual y solo mediante alta con fecha de inicio posterior al último inicio existente y no posterior a la fecha civil del sistema (`CIC-021`), y siempre que no altere la asignación de movimientos `Activo` o `Pendiente` ni devuelva editabilidad a movimientos bloqueados (`CIC-023`). No se admite la inserción de ciclos omitidos antes del primero ni entre inicios existentes, y ningún ciclo se crea automáticamente por el cobro de una nómina, por el cambio de mes natural ni al validar otro ciclo. La existencia de un borrador anticipado de planificación se rige por `PLA-011` y no altera estas reglas.

- **Por qué:** Separa la delimitación de los ciclos financieros del calendario natural y de los hechos salariales, manteniendo un único maestro cronológico sin catálogos paralelos.

- [x] Revisado y aprobado por el propietario

## CIC-013 — Fecha de inicio manual y fin derivado
La fecha de inicio de cada ciclo se introduce manualmente como una fecha civil real del calendario (incluidos los años bisiestos). La fecha de fin nunca se introduce ni edita manualmente: se deriva automáticamente como el día civil inmediatamente anterior a la fecha de inicio del ciclo cronológicamente siguiente en el maestro completo. El último ciclo permanece en estado temporal `Abierto` y sin fecha de fin hasta que exista un ciclo posterior; su fin no se completa con el reloj del sistema, con la fecha de última actividad ni por cambio de mes natural. Al crear o editar un ciclo se muestran la fecha de inicio, la fecha de fin resultante y el mes financiado resultante (`CIC-014`). Crear un ciclo posterior deriva el fin del ciclo inmediatamente anterior sin alterar su identidad ni su mes financiado; los efectos sobre el estado de validación de los ciclos afectados se rigen por `CIC-010`.

- [x] Revisado y aprobado por el propietario

## CIC-014 — Mes financiado automático, inmutable y único
El mes financiado identifica el mes y año naturales a los que da cobertura financiera el ciclo. Se determina automáticamente y exclusivamente en el momento de creación del ciclo y es inmutable: no se recalcula al rectificar la fecha de inicio del ciclo abierto ni por cambios de configuración. Si la fecha de inicio es igual o anterior al día límite global configurable (por defecto, el día 10 del mes), el ciclo financia el mes natural de su fecha de inicio; si es posterior, financia el mes natural siguiente. Cada combinación de mes y año financiado es única en todo el maestro (no pueden coexistir dos ciclos con el mismo mes financiado) y la secuencia de meses financiados debe respetar el orden cronológico de los ciclos; si la determinación automática produjera duplicidad o desorden, el alta se rechaza (`CIC-019`). El día límite es un parámetro global del producto; su cambio no recalcula ni modifica el mes financiado de ningún ciclo existente, incluido el abierto, no altera el estado de validación de los ciclos (`CIC-010`) y solo afecta a los ciclos creados después. No se exige continuidad mensual obligatoria ni se crean ciclos automáticos para rellenar meses sin ciclo.

- [x] Revisado y aprobado por el propietario

## CIC-015 — Duración real, duración provisional y aviso de superación
La duración real de un ciclo con fin temporal queda determinada exclusivamente por el intervalo cerrado entre su fecha de inicio y su fecha de fin derivada (`[Inicio, Fin]`), sin duración mínima fija ni coincidencia obligatoria con el mes natural. Para el último ciclo en estado `Abierto`, que carece de fecha de fin derivada, se utiliza una duración provisional configurable, con 30 días como valor predeterminado, para proyectar el fin del ciclo abierto y realizar previsiones. Superar la duración provisional no provoca el cierre automático del ciclo ni la apertura del siguiente; se muestra un aviso informativo y no bloqueante, los días restantes previstos nunca son negativos y esta duración provisional no condiciona la validación del ciclo ni la asignación de movimientos.

- [x] Revisado y aprobado por el propietario

## CIC-016 — Asignación automática de movimientos por fecha
La pertenencia de cada hecho económico con fecha a su ciclo se determina automáticamente a partir de su fecha civil real y de las ventanas del maestro completo de ciclos, sin almacenarse como un vínculo manual ni una copia paralela en el hecho. Un hecho con fecha civil `F` pertenece al único ciclo cuya ventana lo contiene de forma inclusiva (`Inicio <= F <= Fin`, o `Inicio <= F` en el último ciclo `Abierto`). En los límites, un hecho fechado en el `Inicio` o en el `Fin` de un ciclo pertenece a ese ciclo; un hecho fechado en la víspera de un `Inicio` pertenece al ciclo inmediatamente anterior si existe, y los hechos con fecha anterior al primer `Inicio` del maestro carecen de ciclo asignable y no pueden registrarse como Movimientos (`MOV-002`): los hechos anteriores al inicio del seguimiento financiero se representan mediante saldos de apertura (`SAL-006`).

- [x] Revisado y aprobado por el propietario

## CIC-017 — Rectificación del inicio del ciclo abierto
Solo se permite modificar la fecha de inicio del ciclo abierto, y únicamente cuando la nueva fecha no sea posterior a la fecha civil del sistema y la nueva ventana resultante no altere la asignación de ningún movimiento (`Activo` o `Pendiente`), incluidos los de los ciclos vecinos, ni devuelva editabilidad a movimientos ya bloqueados conforme a `CIC-023`. Los ciclos cerrados conservan su fecha de inicio y no admiten rectificación. La rectificación del inicio no altera el mes financiado (`CIC-014`). No se permite insertar ciclos intermedios ni reasignar hechos de forma masiva al mover inicios. Las correcciones de movimientos individuales se rigen por las reglas de modificación ya aprobadas (`CIC-007`, `CIC-023`), y únicamente los cambios con impacto financiero marcan ciclos como `Pendiente de revisión` (`CIC-010`).

- [x] Revisado y aprobado por el propietario

## CIC-018 — Integridad temporal del maestro
Cada ciclo conserva un identificador estable e inmutable y una única fecha de inicio; no se eliminan, fusionan ni renumeran ciclos. Las ventanas de los ciclos son contiguas y nunca se solapan: al rectificar la fecha de inicio del ciclo abierto, el nuevo inicio debe mantenerse estrictamente entre las fechas de inicio de sus ciclos vecinos (posterior al predecesor y anterior al sucesor, si existen), sin cruzarlos para reordenar ciclos ni romper la coherencia cronológica del maestro.

- [x] Revisado y aprobado por el propietario

## CIC-019 — Rechazo de operaciones inválidas sin correcciones automáticas
Se rechaza de forma íntegra cualquier operación inválida sobre el maestro de ciclos, informando claramente del motivo y sin aplicar correcciones automáticas ni efectos parciales. En particular, se rechaza: omitir la fecha de inicio, proponer una fecha civil inexistente o una fecha de inicio posterior a la fecha del sistema, en alta o rectificación; duplicar un inicio o un mes financiado o romper el orden cronológico de meses financiados; intentar un alta con inicio anterior o igual al último ciclo o insertar un ciclo intermedio; rectificar el inicio de un ciclo cerrado, cruzar a un ciclo vecino o alterar la asignación de algún movimiento; o intentar modificar el mes financiado, otros campos derivados o el identificador del ciclo.

- [x] Revisado y aprobado por el propietario

## CIC-021 — Referencia temporal del sistema y fecha de última actividad
La referencia temporal del producto es la fecha civil del sistema en la zona horaria configurada para MyFinanzas (`Europe/Madrid` en esta instalación), común para Movimientos y Ciclos, que determina el ciclo actual, el corte del ciclo abierto, los días transcurridos y el ritmo de gasto; el ritmo de gasto utiliza los días transcurridos reales desde el inicio del ciclo hasta la fecha del sistema, sin limitarlos a la duración provisional. El ciclo actual es el único ciclo cuya ventana contiene la fecha del sistema; si esta es anterior al primer inicio, no existe ciclo actual, y en el último ciclo `Abierto` el corte aplicable coincide con la fecha del sistema cuando es igual o posterior a su inicio. De forma independiente, se mantiene la fecha de última actividad (la fecha civil más reciente entre los hechos económicos reales en estado `Activo` disponibles, `MOV-021`) como indicador de actualidad de los datos, sin sustituir nunca a la fecha del sistema.

- [x] Revisado y aprobado por el propietario

## CIC-022 — Declaración de ciclo sin hechos registrados
Un ciclo solo se declara sin hechos registrados cuando todas las fuentes aplicables se han consultado correctamente y ninguna contiene hechos asociados al ciclo. No se requieren certificaciones manuales ni mecanismos adicionales, y nunca se declara sin hechos cuando alguna fuente aplicable ha fallado o no ha podido consultarse.

- [x] Revisado y aprobado por el propietario

## CIC-023 — Ventana permitida para altas, modificaciones y anulaciones de Movimientos
Las altas, modificaciones y anulaciones de Movimientos en estado `Activo`, así como todas las operaciones con efecto financiero directo sobre Movimientos, se admiten únicamente en el ciclo actual y en el inmediatamente anterior (bloqueando operaciones económicas directas sobre Movimientos en ciclos anteriores al inmediatamente anterior); la confirmación de planificación con generación de `Pendiente`s (`PLA-007`, `PLA-008`) se admite **únicamente en el ciclo actual** (bloqueando confirmar planificaciones de ciclos futuros o ya finalizados, incluido el ciclo inmediatamente anterior). Si se modifica la fecha de un Movimiento `Activo`, tanto el ciclo de origen como el de destino deben estar dentro de esa ventana permitida. Para los Movimientos en estado `Pendiente` (`MOV-021`), rige el mismo mecanismo único con las siguientes reglas acotadas:
- **Anulación de `Pendiente`s (`Pendiente -> Anulado`):** por carecer de efecto financiero (`MOV-021`), un Movimiento en estado `Pendiente` puede anularse en cualquier momento, con independencia de su antigüedad, sin reabrir ciclos ni activar `CIC-010`.
- **Confirmación de financiación coordinada (`MOV-024`):** la confirmación (`Pendiente -> Activo`) de una `Transferencia` ordinaria o `Anticipo` generado por registro coordinado se admite siempre que su **fecha bancaria real** pertenezca a la ventana permitida (`[ciclo inmediatamente anterior, ciclo actual]`), aunque el `Gasto` original pertenezca a un ciclo anterior ya bloqueado; esta operación imputa el movimiento confirmado al ciclo de su fecha bancaria real y nunca modifica ni reabre el ciclo histórico del `Gasto`.
- **Confirmación de `Pendiente`s de planificación (`PLA-008`):** conservan sin relajación su restricción específica, exigiendo que la fecha bancaria real pertenezca al ciclo de la planificación origen (`MOV-021`, `PLA-008`) dentro de la ventana permitida.

La ventana se determina por el ciclo al que pertenece el Movimiento y la fecha civil del sistema en el momento de la operación (`CIC-021`), y ninguna modificación del maestro de ciclos la amplía ni devuelve editabilidad a movimientos ya bloqueados. Los ciclos validados afectados quedan en estado `Pendiente de revisión` conforme a `CIC-007`..`CIC-011`. Antes de confirmar la creación de un nuevo ciclo se advierte claramente de la fecha de corte a partir de la cual los movimientos anteriores dejarán de admitir altas, modificaciones y anulaciones; este bloqueo se hace efectivo al completar correctamente la creación del nuevo ciclo. No existen excepciones, reaperturas, duración mínima ni periodos de gracia fuera de lo anterior. Este bloqueo restringe únicamente las operaciones directas sobre datos y efectos económicos de Movimientos; activar o desactivar la marca opcional no financiera `Pendiente de revisar` (`MOV-023`) no constituye una modificación económica (no altera importes, fechas, saldos ni resultados), queda fuera de esta ventana y no amplía la ventana de modificación económica ni crea excepción económica ni reapertura ni marca el ciclo con `CIC-010`. Asimismo, los cambios de otras áreas (Saldos, Clasificación o futuras devoluciones tardías) siguen marcando los ciclos afectados como `Pendiente de revisión` conforme a `CIC-010`, sin constituir una excepción al bloqueo. Los informes siguen siendo vivos (`INF-005`): el bloqueo protege frente a cambios directos y no implica fotografías inmutables.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### CIC-020 — Vista previa estructural y confirmación al modificar inicios
- **Motivo:** Decisión del propietario, ola 3: se elimina la vista previa de impacto estructural; basta con mostrar las fechas resultantes al crear o editar (`CIC-013`).
- **Sustituto:** `CIC-013`.
