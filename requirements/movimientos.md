# Movimientos (`MOV`)

Requisitos funcionales y reglas económicas vigentes del área de Movimientos (modelo del hecho económico y tratamiento por tipo; Referencias, devoluciones de compras y conciliación quedan fuera de esta ola).

---

## MOV-001 — Naturaleza del Movimiento e identidad estable
Un Movimiento representa un hecho económico real ya ejecutado (entrada, salida, traslado entre saldos propios o flujo de inversión). No representa una planificación, una previsión, una simulación, un cobro automático ni la posición inicial de apertura de un Saldo (`SAL-006`). Todo Movimiento posee una identidad única, estable e inmutable que nunca se reutiliza.

- [ ] Revisado y aprobado por el propietario

## MOV-002 — Fecha civil real e importe monetario del Movimiento
Todo Movimiento registra una fecha civil real del hecho económico (no futura respecto a la fecha civil actual de referencia), a partir de la cual se determina automáticamente su asignación a un ciclo (`CIC-016`), y un importe en euros (`EUR`) estrictamente positivo con exactitud al céntimo y sin redondeo silencioso.

- [ ] Revisado y aprobado por el propietario

## MOV-003 — Tipo, estado y referencias estructurales del Movimiento
Todo Movimiento registra un `Tipo de movimiento`, un estado (`Vigente` o `Anulado`), un Saldo de origen, un Saldo de destino y, según su tipo, la `Partida` (`CLA-001`) o el `Subtipo` correspondiente. Cuando incluye `Partida`, su `Subcategoría` y `Categoría` se derivan de ella sin duplicarse.

- [ ] Revisado y aprobado por el propietario

## MOV-004 — Texto informativo libre (`Concepto` y `Nota`)
Un Movimiento puede incluir `Concepto` y `Nota` como texto libre informativo. El texto libre nunca clasifica el hecho económico ni modifica su tipo o tratamiento económico.

- [ ] Revisado y aprobado por el propietario

## MOV-005 — Tratamiento económico determinado por el Tipo de movimiento
El tratamiento económico de un Movimiento lo determina exclusivamente su `Tipo de movimiento` junto con las reglas financieras vigentes, nunca su `Categoría`, `Subcategoría` (`CLA-004`) ni el texto libre de `Concepto` o `Nota` (`MOV-004`).

- [ ] Revisado y aprobado por el propietario

## MOV-006 — Tipos de movimiento del modelo económico
El modelo económico de Movimientos comprende los tipos `Ingreso`, `Gasto`, `Transferencia`, `Inversión` y `Recuperación de inversión`. La operativa específica de devoluciones de compras, referencias y operaciones de deuda se define en sus alcances y áreas correspondientes.

- [ ] Revisado y aprobado por el propietario

## MOV-007 — Ingreso: estructura y efecto económico
Un `Ingreso` representa una entrada real de dinero desde `Exterior` (`SAL-002`) hacia un Saldo ordinario receptor activo de naturaleza `Efectivo`. Exige seleccionar un `Subtipo` obligatorio (`Nómina`, `Bonus`, `Intereses` o `Promoción`) y no admite `Partida`. Computa como ingreso económico y suma su importe al saldo del receptor.

- [ ] Revisado y aprobado por el propietario

## MOV-008 — Gasto: estructura y efecto económico
Un `Gasto` representa una salida real de dinero desde un Saldo ordinario origen activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` (`SAL-004`) hacia `Exterior`. Exige seleccionar una `Partida` obligatoria, no admite `Subtipo` y es válido aunque la `Partida` no tenga presupuesto asociado. Computa como gasto económico según `MOV-010` y resta su importe del saldo de origen.

- [ ] Revisado y aprobado por el propietario

## MOV-009 — Transferencia entre cuentas propias
Una `Transferencia` representa un traslado real de dinero entre dos Saldos ordinarios distintos y activos de naturaleza `Efectivo`, sin participación de `Exterior`. No admite `Partida` ni `Subtipo`. Resta su importe del saldo de origen y lo suma al saldo de destino, pero no computa como gasto ni como ingreso económico.

- [ ] Revisado y aprobado por el propietario

## MOV-010 — Reconocimiento del gasto frente a la financiación de cuentas
La financiación o provisión de una cuenta o bolsillo de `Efectivo` mediante una `Transferencia` mueve dinero real entre saldos propios sin generar gasto económico. El gasto se reconoce únicamente cuando ocurre el hecho de gasto real hacia `Exterior`, sin modelo de doble movimiento de terminales ni duplicación de compras.

- [ ] Revisado y aprobado por el propietario

## MOV-011 — Operaciones de inversión y saldos de inversión
Los Saldos de naturaleza `Inversión` se controlan mediante valoración global manual (`SAL-003`, `SAL-007`) y no reciben ni emiten Movimientos directamente. Los flujos de dinero asociados se registran sobre cuentas de `Efectivo` mediante dos tipos específicos:
- `Inversión`: salida real de dinero desde un Saldo ordinario activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` hacia `Exterior`.
- `Recuperación de inversión`: entrada real de dinero desde `Exterior` hacia un Saldo ordinario receptor activo de naturaleza `Efectivo`.

Ninguno de estos dos tipos admite `Partida` ni `Subtipo`, y ninguno computa como ingreso ni gasto económico ordinario.

- [ ] Revisado y aprobado por el propietario

## MOV-012 — Prohibición de movimientos anteriores a la fecha de apertura del Saldo
No se permite registrar ni modificar un Movimiento cuya fecha sea anterior a la `Fecha apertura` de cualquiera de sus Saldos de origen o destino, cuando dicha fecha esté informada (`SAL-006`).

- [ ] Revisado y aprobado por el propietario

## MOV-013 — Estados del movimiento y anulación lógica
Todo Movimiento se encuentra en estado `Vigente` o `Anulado`, sin borrado físico ni creación de movimientos compensatorios ficticios. Solo los movimientos `Vigentes` computan en el saldo actual e histórico (`SAL-007`, `SAL-008`), en el flujo económico y en la fecha de última actividad (`CIC-021`). Anular un Movimiento lo pasa de forma irreversible a `Anulado`, conservando su identidad y sus datos para consulta histórica sin exigir sustituir relaciones históricas ya inactivas. Cuando afecte a ciclos validados, se aplican las reglas de advertencia simple y marcado de ciclos afectados (`CIC-007`..`CIC-011`).

- [ ] Revisado y aprobado por el propietario

## MOV-014 — Corrección de un movimiento vigente
Se permite corregir un Movimiento en estado `Vigente` conservando su identidad estable e inmutable, revalidando íntegramente las reglas y relaciones del tipo resultante sin conversiones silenciosas ni comparación detallada de impacto financiero. Cuando la corrección afecte a ciclos validados, se aplican la advertencia simple y el marcado de ciclos afectados (`CIC-007`..`CIC-011`).

- [ ] Revisado y aprobado por el propietario

## MOV-015 — Rechazo íntegro de operaciones inválidas
Se rechaza de forma íntegra y sin efectos parciales, informando del motivo, cualquier registro o modificación de un Movimiento que incumpla las reglas de fecha e importe (`MOV-002`), la estructura o compatibilidad de saldos, `Partida` o `Subtipo` exigida por su tipo (`MOV-003`, `MOV-007`..`MOV-011`), la restricción de `Fecha apertura` (`MOV-012`), o que intente modificar o anular un Movimiento ya `Anulado` o eliminarlo físicamente (`MOV-013`).

- [ ] Revisado y aprobado por el propietario

## MOV-016 — Advertencia no bloqueante por posible duplicado
Dos hechos económicos reales distintos pueden coincidir en fecha, tipo, saldos, importe y clasificación (`Subtipo` o `Partida`). Ante una coincidencia con un movimiento vigente, el sistema muestra una advertencia revisable sin bloquear automáticamente el registro, permitiendo confirmar que se trata de un hecho distinto.

- [ ] Revisado y aprobado por el propietario
