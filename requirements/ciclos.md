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
Cada ciclo presenta un estado de validación (`Sin validar`, `Validado` o `Pendiente de revisión`) independiente de su estado `Abierto` o `Cerrado`. Si el estado de validación no puede determinarse de forma íntegra, se informa del error y nunca se presenta un estado inventado ni se asume el ciclo como validado.

- [ ] Revisado y aprobado por el propietario
