# Movimientos (`MOV`)

Requisitos funcionales y reglas económicas vigentes del área de Movimientos (modelo del hecho económico y tratamiento por tipo; Referencias, devoluciones de compras, regularizaciones y conciliación quedan fuera de esta ola).

---

## MOV-001 — Naturaleza del Movimiento e identidad estable
Un Movimiento representa un hecho económico real ya ejecutado (entrada, salida, traslado entre saldos propios, flujo de inversión u operación de deuda). No representa una planificación, una previsión, una simulación, un cobro automático ni la posición inicial de apertura de un Saldo (`SAL-006`). Todo Movimiento posee una identidad única, estable e inmutable que nunca se reutiliza.

- [x] Revisado y aprobado por el propietario

## MOV-002 — Fecha civil real e importe monetario del Movimiento
Todo Movimiento registra una fecha civil real del hecho económico (no futura respecto a la fecha civil del sistema en la zona horaria configurada para MyFinanzas, `Europe/Madrid` en esta instalación) con un ciclo asignable (`CIC-016`), rechazándose todo Movimiento sin ciclo asignable, y un importe en euros (`EUR`) estrictamente positivo con exactitud al céntimo y sin redondeo silencioso.

- [x] Revisado y aprobado por el propietario

## MOV-003 — Tipo, estado y referencias estructurales del Movimiento
Todo Movimiento registra un `Tipo de movimiento`, un estado (`Vigente` o `Anulado`), un Saldo de origen, un Saldo de destino y, según su tipo, la `Partida` correspondiente (`CLA-001`). Cuando incluye `Partida`, su `Subcategoría` y `Categoría` se derivan de ella sin duplicarse.

- [x] Revisado y aprobado por el propietario

## MOV-004 — Texto informativo libre (`Concepto`)
Un Movimiento puede incluir `Concepto` como único texto libre informativo opcional. El texto libre nunca clasifica el hecho económico ni modifica su tipo o tratamiento económico.

- [x] Revisado y aprobado por el propietario

## MOV-005 — Tratamiento económico determinado por el Tipo de movimiento
El `Tipo de movimiento` junto con las reglas financieras vigentes determina el tratamiento económico del hecho, mientras que la `Partida` determina su imputación (`CLA-001`, `CLA-004`). El texto libre de `Concepto` (`MOV-004`) nunca altera ni el tratamiento económico ni la imputación.

- [x] Revisado y aprobado por el propietario

## MOV-006 — Tipos de movimiento del modelo económico
El modelo económico de Movimientos comprende seis tipos base no configurables libremente por el usuario: `Ingreso`, `Gasto`, `Transferencia`, `Inversión`, `Recuperación de inversión` y `Amortización de deuda`. La operativa específica de devoluciones de compras, regularizaciones, referencias y las reglas de deuda se definen en sus alcances y áreas correspondientes.

- [x] Revisado y aprobado por el propietario

## MOV-007 — Ingreso: estructura y efecto económico
Un `Ingreso` representa una entrada real de dinero desde `Exterior` (`SAL-002`) hacia un Saldo ordinario receptor activo de naturaleza `Efectivo`. Exige seleccionar una `Partida` obligatoria, computa como ingreso económico y suma su importe al saldo del receptor. Debe preservarse la identificación inequívoca de los ingresos de nómina y bonus sin depender del nombre de la `Partida`; el mecanismo concreto se define en el diseño.

- [x] Revisado y aprobado por el propietario

## MOV-008 — Gasto: estructura, reconocimiento y efecto económico
Un `Gasto` representa una salida real de dinero desde un Saldo ordinario origen activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí` (`SAL-004`) hacia `Exterior`. Exige seleccionar una `Partida` obligatoria de comportamiento `Single` o `Hija`, nunca `Padre` (`CLA-006`), y no exige financiación planificada ni disponibilidad presupuestaria. Las cuotas ordinarias de préstamos e hipotecas computan íntegramente como gasto. El gasto se reconoce únicamente cuando ocurre el hecho real hacia `Exterior`, sin modelo de doble movimiento de terminales ni duplicación de compras, y resta su importe del saldo de origen.

- [x] Revisado y aprobado por el propietario

## MOV-009 — Transferencia entre cuentas propias
Una `Transferencia` representa un traslado real de dinero entre dos Saldos ordinarios distintos y activos de naturaleza `Efectivo`, sin participación de `Exterior`. No admite `Partida`. Resta su importe del saldo de origen y lo suma al saldo de destino, pero no computa como gasto ni como ingreso económico. La financiación o provisión de una cuenta o bolsillo de `Efectivo` mediante una `Transferencia` mueve dinero real entre saldos propios sin generar gasto económico; las particularidades de financiación se definen en Planificación (`PLA`).

- [x] Revisado y aprobado por el propietario

## MOV-011 — Operaciones de inversión y carteras de inversión
Los Saldos de naturaleza `Cartera de inversión` se controlan mediante valoración global manual opcional (`SAL-003`, `SAL-007`), sin crear un maestro adicional. En `Inversión` y `Recuperación de inversión`, la `Cartera de inversión` asociada es una relación adicional obligatoria y nunca actúa como origen ni destino del Movimiento; su valoración global es manual, opcional e independiente de las aportaciones y recuperaciones:
- `Inversión`: salida real de dinero desde cualquier Saldo ordinario activo de naturaleza `Efectivo` con `Permite salida a Exterior = Sí`, con independencia de su `Finalidad` (`SAL-004`), hacia `Exterior`, con una `Cartera de inversión` asociada.
- `Recuperación de inversión`: entrada real de dinero desde `Exterior` hacia un Saldo ordinario receptor activo de naturaleza `Efectivo`, con una `Cartera de inversión` asociada.

Ninguno de estos dos tipos admite `Partida` y ninguno computa como ingreso ni gasto económico ordinario.

- [x] Revisado y aprobado por el propietario

## MOV-012 — Coherencia con la fecha de apertura de los Saldos implicados
No se permite registrar ni modificar un Movimiento cuya fecha sea anterior a la `Fecha apertura` de cualquiera de los Saldos implicados (origen, destino o `Cartera de inversión` asociada), cuando dicha fecha esté informada (`SAL-006`). Tampoco se permite modificar la `Fecha apertura` de un Saldo si ello dejara movimientos vigentes anteriores a la nueva apertura.

- [x] Revisado y aprobado por el propietario

## MOV-013 — Estados del movimiento y anulación lógica irreversible
Todo Movimiento se encuentra en estado `Vigente` o `Anulado`, sin borrado físico ni creación de movimientos compensatorios ficticios. Solo los movimientos `Vigentes` computan en los cálculos económicos, en los listados ordinarios y en la fecha de última actividad (`CIC-021`). La anulación es irreversible y requiere confirmación previa; los movimientos `Anulados` conservan su información y se consultan mediante el filtro «Incluir anulados», sin admitir edición ni reactivación. Cuando afecte a ciclos validados, se aplican las reglas de advertencia simple y marcado de ciclos afectados (`CIC-007`..`CIC-011`), dentro de la ventana permitida (`CIC-023`).

- [x] Revisado y aprobado por el propietario

## MOV-014 — Corrección de un movimiento vigente
Se permite corregir cualquier dato de un Movimiento en estado `Vigente` excepto su identidad, incluido el `Tipo de movimiento`, dentro de la ventana permitida (`CIC-023`). Al corregir un movimiento existente pueden conservarse las relaciones ya presentes aunque estén inactivas, mientras que toda relación nueva seleccionada debe estar activa; las reglas del tipo resultante se validan íntegramente sobre las relaciones vigentes tras la corrección, sin reactivaciones artificiales, movimientos compensatorios ficticios ni comparación detallada de impacto financiero. El estado `Anulado` solo puede alcanzarse mediante el procedimiento de anulación de `MOV-013`, nunca por edición ordinaria. Cuando la corrección afecte a ciclos validados, se aplican la advertencia simple y el marcado de ciclos afectados (`CIC-007`..`CIC-011`).

- [x] Revisado y aprobado por el propietario

## MOV-015 — Rechazo íntegro de operaciones inválidas
Se rechaza de forma íntegra y sin efectos parciales, informando del motivo, cualquier registro o modificación de un Movimiento que incumpla las reglas vigentes de este catálogo sin duplicarlas (`MOV-002`, `MOV-003`, `MOV-007`..`MOV-009`, `MOV-011`..`MOV-014`, `CIC-016`, `CIC-023`), así como cualquier intento de borrado físico.

- [x] Revisado y aprobado por el propietario

## MOV-016 — Advertencia no bloqueante por posible duplicado
Dos hechos económicos reales distintos pueden coincidir en fecha, tipo, saldos, importe y `Partida` cuando proceda. Ante una coincidencia con un movimiento vigente, el sistema muestra una advertencia revisable sin bloquear automáticamente el registro, permitiendo confirmar que se trata de un hecho distinto.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### MOV-010 — Reconocimiento del gasto frente a la financiación de cuentas
- **Motivo:** Decisión del propietario en la consolidación de Movimientos 6a (`2026-12-09`): retirado como requisito independiente integrando sus reglas en `Gasto` (`MOV-008`) y `Transferencia` (`MOV-009`); las particularidades de financiación pertenecen a Planificación (`PLA`).
- **Sustituto:** `MOV-008`, `MOV-009`, `PLA`.
