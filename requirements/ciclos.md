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
Para validar un ciclo se exige que el ciclo esté finalizado con ventana temporal determinada, coherencia financiera de sus datos y planificación consistente cuando exista.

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
Se permite modificar hechos, clasificación, planificación y parámetros de un ciclo validado por vía ordinaria, sin reapertura ni re-cierre y respetando las reglas de integridad del maestro de ciclos.

- [x] Revisado y aprobado por el propietario

## CIC-008 — Advertencia simple antes de modificar un ciclo validado
Antes de confirmar una modificación que afecte a un ciclo validado se muestra una advertencia sencilla y cancelable, sin cálculo anticipado ni comparación detallada del impacto financiero.

- [x] Revisado y aprobado por el propietario

## CIC-009 — Motivo obligatorio únicamente al revalidar
El motivo humano es obligatorio al revalidar un ciclo y se conserva en el historial de validaciones; no se solicita motivo durante las modificaciones.

- [x] Revisado y aprobado por el propietario

## CIC-010 — Marca pendiente de revisión por modificaciones financieras
Una modificación de información financiera marca como `Pendiente de revisión` todos los ciclos validados afectados, directa o indirectamente. Las modificaciones sin efecto financiero no alteran el estado de validación del ciclo. No se comparan los resultados financieros completos antes y después de cada operación.

- [x] Revisado y aprobado por el propietario

## CIC-011 — Estado pendiente no bloqueante y comportamiento ante incertidumbre
El estado `Pendiente de revisión` es informativo y no bloquea operaciones ni consultas. Ante incertidumbre sobre el impacto de una modificación, se marcan como `Pendiente de revisión` los ciclos potencialmente afectados y se advierte al usuario, respetando siempre las reglas de integridad.

- [x] Revisado y aprobado por el propietario

## CIC-012 — Maestro único y creación manual de ciclos
El maestro único de ciclos es la única fuente para delimitar los periodos financieros del producto. Cada ciclo se crea de forma manual: por alta ordinaria posterior al último inicio existente (incluso antes del cobro de la nómina o con fecha futura) o, de forma excepcional, registrando un ciclo omitido antes del primero o entre inicios ya existentes. Ningún ciclo se crea automáticamente por el cobro de una nómina, por el cambio de mes natural ni al validar otro ciclo.

- **Por qué:** Separa la delimitación de los ciclos financieros del calendario natural y de los hechos salariales, manteniendo un único maestro sin catálogos paralelos.

- [ ] Revisado y aprobado por el propietario

## CIC-013 — Fecha de inicio manual y fin derivado
La única entrada temporal manual de un ciclo es su fecha de inicio, expresada como fecha civil real del calendario (incluidos los años bisiestos). La fecha de fin nunca se introduce ni edita manualmente: se deriva automáticamente como el día civil inmediatamente anterior a la fecha de inicio del ciclo cronológicamente siguiente en el maestro completo, con independencia del orden de creación. El último ciclo permanece en estado temporal `Abierto` y sin fecha de fin hasta que exista un ciclo posterior; su fin no se completa con el reloj del sistema, con la fecha de referencia financiera ni por cambio de mes natural. Crear un ciclo posterior o un ciclo omitido deriva o actualiza el fin del ciclo inmediatamente anterior sin alterar su identidad ni su mes financiado; los efectos sobre el estado de validación de los ciclos afectados se rigen por `CIC-010`.

- [ ] Revisado y aprobado por el propietario

## CIC-014 — Mes financiado derivado y único
El mes financiado identifica el mes y año naturales a los que da cobertura financiera el ciclo y se deriva automáticamente como el primer día del mes natural inmediatamente siguiente al de su fecha de inicio, sin edición manual. Cada combinación de mes y año financiado es única en todo el maestro: no pueden coexistir dos ciclos con el mismo mes financiado, aunque sus fechas de inicio sean distintas. No se exige continuidad mensual obligatoria ni se crean ciclos automáticos para rellenar meses sin ciclo.

- [ ] Revisado y aprobado por el propietario

## CIC-015 — Duración del ciclo determinada por su ventana
La duración de un ciclo con fin temporal queda determinada exclusivamente por el intervalo cerrado entre su fecha de inicio y su fecha de fin derivada (`[Inicio, Fin]`), sin duración mínima fija ni coincidencia obligatoria con el mes natural. El último ciclo en estado `Abierto` carece de duración cerrada mientras no exista un ciclo posterior.

- [ ] Revisado y aprobado por el propietario

## CIC-016 — Asignación derivada de hechos con fecha a su ciclo
La pertenencia de un hecho económico con fecha a un ciclo es siempre derivada de su fecha civil real y del maestro completo de ciclos, sin almacenarse como un vínculo manual ni una copia paralela en el hecho. Un hecho con fecha civil `F` pertenece al único ciclo cuya ventana lo contiene de forma inclusiva (`Inicio <= F <= Fin`, o `Inicio <= F` en el último ciclo `Abierto`). En los límites de ventana, un hecho fechado exactamente en el `Inicio` o en el `Fin` de un ciclo pertenece a ese ciclo; un hecho fechado en la víspera de un `Inicio` pertenece al ciclo inmediatamente anterior si existe, y un hecho anterior al primer `Inicio` del maestro queda `Sin ciclo asignable`.

- [ ] Revisado y aprobado por el propietario

## CIC-017 — Reasignación derivada al modificar o insertar inicios sin alterar los hechos
Al corregir la fecha de inicio de un ciclo o insertar un ciclo omitido, la pertenencia de los hechos afectados se recalcula automáticamente según sus fechas originales y las nuevas ventanas del maestro. Los identificadores, fechas reales e importes de los hechos originales permanecen intactos; la reasignación solo modifica el ciclo al que pertenecen y su inclusión en los informes y en el estado de validación de los ciclos afectados.

- [ ] Revisado y aprobado por el propietario

## CIC-018 — Identidad estable y orden temporal del maestro
Cada ciclo conserva un identificador estable e inmutable y una única fecha de inicio; no se eliminan, fusionan ni renumeran ciclos. Las ventanas de los ciclos son contiguas y nunca se solapan: al rectificar la fecha de inicio de un ciclo existente, el nuevo inicio debe mantenerse estrictamente entre las fechas de inicio de sus ciclos vecinos (posterior al predecesor y anterior al sucesor, si existen), sin cruzarlos para reordenar ciclos.

- [ ] Revisado y aprobado por el propietario

## CIC-019 — Rechazo de operaciones inválidas sobre el maestro
Se rechaza de forma íntegra cualquier operación sobre el maestro de ciclos que: omita la fecha de inicio o proponga una fecha civil inexistente; duplique un inicio o un mes financiado ya existente; intente un alta ordinaria con inicio anterior o igual al último ciclo; intente rectificar un inicio cruzando a un ciclo vecino; o intente modificar campos derivados o el identificador del ciclo.

- [ ] Revisado y aprobado por el propietario

## CIC-020 — Vista previa estructural y confirmación al modificar inicios
Antes de confirmar una rectificación de inicio o la inserción de un ciclo omitido se muestra una vista previa estructural con únicamente lo verificable: las ventanas afectadas antes y después y los hechos que cambian de ciclo. Esta comprobación es estructural y no constituye un cálculo ni una comparación del impacto financiero, que se rigen por `CIC-008` y `CIC-010`. Si el estado de los ciclos o de los hechos cambia entre la vista previa y la confirmación, la operación se rechaza sin efectos parciales.

- [ ] Revisado y aprobado por el propietario

## CIC-021 — Referencia financiera, ciclo actual y corte del ciclo abierto
La fecha de referencia financiera se deriva como la fecha civil más reciente entre los hechos económicos reales disponibles, sin utilizar el reloj del sistema, fechas de auditoría ni fechas de nómina como sustituto. El ciclo actual es el único ciclo cuya ventana contiene esa fecha de referencia; si la referencia es anterior al primer inicio, no existe ciclo actual, y si no hay referencia disponible, el ciclo actual figura como no disponible. En el último ciclo `Abierto`, el corte aplicable coincide con la fecha de referencia cuando esta es igual o posterior a su inicio; si es anterior o no existe referencia, el ciclo abierto carece de corte aplicable sin generar fechas inventadas ni duraciones negativas.

- [ ] Revisado y aprobado por el propietario
