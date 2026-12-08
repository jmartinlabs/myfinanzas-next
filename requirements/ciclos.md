# Ciclos (`CIC`)

Requisitos funcionales y reglas financieras vigentes del área de Ciclos y su validación.

---

## CIC-001 — Validación operativa independiente de cada ciclo
El cierre de un ciclo es una validación operativa humana, no una fotografía persistida de sus cifras. Cada ciclo se valida de forma independiente, sin concepto de «cierre fuera de orden» ni dependencia del estado de validación de otros ciclos.

- [ ] Revisado y aprobado por el propietario

## CIC-002 — Revisión previa de solo lectura antes de validar
Antes de validar un ciclo existe una revisión previa de solo lectura que muestra las condiciones de validación y las incidencias del ciclo, sin modificar datos. El detalle de qué se muestra se define en el diseño.

- [ ] Revisado y aprobado por el propietario

## CIC-003 — Condiciones para validar un ciclo
Para validar un ciclo se exige que el ciclo esté finalizado con ventana temporal determinada, coherencia financiera de sus datos y planificación consistente cuando exista. No se exige saldo inicial de Comida ni se introduce manualmente al abrir el ciclo, ya que su saldo se controla mediante Movimientos.

- [ ] Revisado y aprobado por el propietario

## CIC-004 — Validación con ausencia de información no esencial
La ausencia de información no esencial no impide validar el ciclo, pero debe advertirse de forma visible sin presentar ninguna ausencia como cero ni como completa. No existe tratamiento especial para Comida ni se exige motivo manual obligatorio.

- [ ] Revisado y aprobado por el propietario

## CIC-005 — Estados de validación de un ciclo y fallo ante error
Cada ciclo presenta un estado de validación (`Sin validar`, `Validado` o `Pendiente de revisión`) independiente de su estado `Abierto` o `Cerrado`. La revalidación voluntaria de un ciclo en estado `Validado` está permitida. El estado `Validado` se recupera únicamente mediante confirmación expresa del revisor autorizado; deshacer una modificación no elimina automáticamente la marca `Pendiente de revisión`. Si el estado de validación no puede determinarse de forma íntegra, se informa del error y nunca se presenta un estado inventado ni se asume el ciclo como validado.

- [ ] Revisado y aprobado por el propietario

## CIC-006 — Historial de validaciones y revalidaciones
Se conserva únicamente el historial inmutable de los actos de validación y revalidación de cada ciclo, registrando ciclo, revisión, revisor autorizado, instante y, cuando proceda, el motivo de revalidación. Las modificaciones sobre hechos, clasificación, planificación o parámetros no generan evento propio en este historial.

- [ ] Revisado y aprobado por el propietario

## CIC-007 — Modificación ordinaria de ciclos validados sin reapertura
Se permite modificar hechos, clasificación, planificación y parámetros de un ciclo validado por vía ordinaria, sin reapertura ni re-cierre y respetando las reglas de integridad del maestro de ciclos.

- [ ] Revisado y aprobado por el propietario

## CIC-008 — Advertencia simple antes de modificar un ciclo validado
Antes de confirmar una modificación que afecte a un ciclo validado se muestra una advertencia sencilla y cancelable, sin cálculo anticipado ni comparación detallada del impacto financiero.

- [ ] Revisado y aprobado por el propietario

## CIC-009 — Motivo obligatorio únicamente al revalidar
El motivo humano se solicita únicamente al revalidar un ciclo y se conserva en el historial de validaciones; no se solicita motivo durante las modificaciones.

- [ ] Revisado y aprobado por el propietario

## CIC-010 — Marca pendiente de revisión por modificaciones financieras
Una modificación de información financiera marca como `Pendiente de revisión` todos los ciclos validados afectados, directa o indirectamente. Las modificaciones sin efecto financiero no alteran el estado de validación del ciclo. No se comparan los resultados financieros completos antes y después de cada operación.

- [ ] Revisado y aprobado por el propietario

## CIC-011 — Estado pendiente no bloqueante y comportamiento ante incertidumbre
El estado `Pendiente de revisión` es informativo y no bloquea operaciones ni consultas. Ante incertidumbre sobre el impacto de una modificación, se marcan como `Pendiente de revisión` los ciclos potencialmente afectados y se advierte al usuario, respetando siempre las reglas de integridad.

- [ ] Revisado y aprobado por el propietario
