# Matriz temporal de criterios — Ola 6a (`MOV`, Movimientos: modelo del hecho y tratamiento económico por tipo)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC04` (`33 AC`), las decisiones `Q1`–`Q6` de `04-movimientos-brainstorming.md`, las reglas de `functional-reference-v5.11.md` (`R1`, `R2`), los criterios de `SPEC38 §3` sobre impacto de operaciones, la evidencia del código V1 (`apps/api/src/movimientos.ts`, `movement-schema.ts`, `movement-ledger.ts`, `movement-impact.ts`), las decisiones transversales del ledger (`§8` y `§9`) y los diferidos de `SAL` y `CLA` aplicables a esta sub-ola, tras la consolidación de decisiones del propietario (`2026-12-09`).
>
> **Alcance de la Ola 6a:** Solo el hecho económico y su tratamiento (qué es un Movimiento, qué datos lo componen, qué tipos existen y qué efecto económico tiene cada uno). Quedan expresamente **fuera de esta sub-ola** y anotados como `DIFERIDO` el sistema de **Referencias**, las **devoluciones de compras**, las **regularizaciones** y la **conciliación**.

## Leyenda de clasificación

- **`CUBIERTO`**: recogido en un requisito de `requirements/movimientos.md` (`MOV-001`..`MOV-009`, `MOV-011`..`MOV-016`) o ya cubierto en áreas vigentes (`SAL`, `CLA`, `CIC`, `INF`).
- **`SUSTITUIDO`**: retirado o reemplazado por una especificación posterior aprobada (`SPEC38`) o por consolidación de requisitos (`MOV-010` retirado y sustituido por `MOV-008`, `MOV-009` y `PLA`).
- **`NO VIGENTE`**: criterio o regla descartada por decisión expresa del propietario (eliminación de `Terminal`, `No controlado`, `Subtipo` de ingreso, `Nota`, obligación de motivo en modificaciones, vista comparativa de impacto financiero, y la regla de admitir hechos anteriores a `Fecha apertura` sustituida por `MOV-012`).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo (`DEU`, `PLA`, `COM`, `INF`) o a una sub-ola posterior de `MOV` (Referencias, devoluciones de compras, regularizaciones y conciliación).
- **`FUERA DE MOV`**: detalle técnico, infraestructura, persistencia SQLite/DDL, idempotencia HTTP, concurrencia optimista, seguridad/MFA/CSRF, copias de seguridad o diseño de pantalla/UI.
- **`PENDIENTE DE DECISIÓN`**: cuestión abierta que requiere decisión expresa del propietario antes de quedar cerrada.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ola).

---

## 1. Criterios de `SPEC04` (`33 AC`, `04-movimientos-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC04 AC-01 (Ingreso con Subtipo)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, consolidación 6a (`MOV-003`, `MOV-007`) | Eliminado `Subtipo`; `Ingreso` pasa a exigir `Partida` obligatoria (`MOV-007`). |
| `SPEC04 AC-01 (estructura de Ingreso)` | `Acceptance checks` | `CUBIERTO` | `MOV-007` | `Ingreso` desde `Exterior` a receptor `Efectivo` activo con `Partida` obligatoria. |
| `SPEC04 AC-02` | `Acceptance checks` | `CUBIERTO` | `MOV-008` | `Gasto` con `Partida` (`Single` o `Hija`, nunca `Padre`), salida a `Exterior` y sin exigir financiación planificada ni presupuesto. |
| `SPEC04 AC-03` | `Acceptance checks` | `CUBIERTO` | `MOV-008`, `MOV-015`, `SAL-004`, `SAL-013` | Bloqueo de salida a `Exterior` sin `Permite salida a Exterior = Sí`, sin inferir ni convertir ausencia en verdadero/falso. |
| `SPEC04 AC-04 (elegibilidad de Saldos)` | `Acceptance checks` | `CUBIERTO` | `MOV-007`, `MOV-008`, `MOV-009`, `MOV-011`, `MOV-015` | Reglas de origen/destino por tipo y selección exclusiva de Saldos activos de naturaleza `Efectivo` (y `Cartera de inversión` asociada en inversión). |
| `SPEC04 AC-04 (control No controlado)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`SAL-003`) | El control `No controlado` fue eliminado del modelo de Saldos. |
| `SPEC04 AC-05 (precisión e importe)` | `Acceptance checks` | `CUBIERTO` | `MOV-002`, `MOV-015` | Importe en EUR con exactitud al céntimo, sin redondeo ni valor cero por defecto. |
| `SPEC04 AC-05 (límite técnico JSON)` | `Acceptance checks` | `FUERA DE MOV` | `Infra / API` | Validación técnica de serialización JSON y límites numéricos de transporte. |
| `SPEC04 AC-06 (importe positivo)` | `Acceptance checks` | `CUBIERTO` | `MOV-002`, `MOV-015` | Rechazo de importe cero o negativo; los movimientos exigen importe estrictamente positivo. |
| `SPEC04 AC-06 (operativa de devolución)` | `Acceptance checks` | `DIFERIDO` | `MOV` (Devoluciones — Ola 6b) | La operativa específica de devoluciones de compras queda fuera de esta sub-ola. |
| `SPEC04 AC-07 (Referencia por Categoría)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-004`, `CLA-012`) | Eliminada la obligatoriedad de Referencia determinada por `Categoría`. |
| `SPEC04 AC-07 (exigencia de Referencia)` | `Acceptance checks` | `DIFERIDO` | `MOV` (Referencias — Ola 6b) | El sistema de Referencias y su obligatoriedad por operación quedan fuera de esta sub-ola. |
| `SPEC04 AC-08` | `Acceptance checks` | `CUBIERTO` | `MOV-003`, `MOV-015`, `CLA-001`, `CLA-003` | El hecho referencia únicamente la `Partida`; `Subcategoría`/`Categoría` se derivan (`Ingreso` también usa `Partida` tras eliminar `Subtipo`). |
| `SPEC04 AC-09` | `Acceptance checks` | `CUBIERTO` | `MOV-007`, `MOV-008`, `MOV-009`, `SAL-007` | Posición de `Efectivo` calculada en vivo a partir de apertura más entradas menos salidas vigentes. |
| `SPEC04 AC-10` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`MOV-012`, `SAL-007`) | La admisión de movimientos anteriores a `Fecha apertura` queda sustituida por su prohibición expresa (`MOV-012`). |
| `SPEC04 AC-11` | `Acceptance checks` | `CUBIERTO` | `SAL-006`, `SAL-007`, `SAL-013` | `Saldo apertura` ausente actúa como cero neutro solo en cálculo sin mutar el dato ausente. |
| `SPEC04 AC-12` | `Acceptance checks` | `CUBIERTO` | `MOV-011`, `SAL-002`, `SAL-003`, `SAL-007`, `SAL-013` | Los Saldos de `Cartera de inversión` y `Exterior` no adquieren saldo calculado por Movimientos; `Terminal` y `No controlado` son `NO VIGENTE` (`SAL-003`). |
| `SPEC04 AC-13` | `Acceptance checks` | `CUBIERTO` | `MOV-002`, `CIC-016` | Asignación automática al ciclo por intervalo `[Inicio, Fin]` desde el maestro completo. |
| `SPEC04 AC-14` | `Acceptance checks` | `CUBIERTO` | `MOV-002`, `MOV-015`, `CIC-016` | Bloqueo de fechas futuras (zona civil de referencia pendiente en §6); `Sin ciclo asignable` frente a `CIC-023` recogido en §6. |
| `SPEC04 AC-15` | `Acceptance checks` | `CUBIERTO` | `CIC-021`, `CIC-022` | Fuente Movimientos integrada para la fecha de última actividad. |
| `SPEC04 AC-16` | `Acceptance checks` | `CUBIERTO` | `MOV-013`, `SAL-007`, `CIC-021` | Los movimientos `Anulados` se excluyen del saldo calculado, listados ordinarios (consultables con filtro «Incluir anulados») y fecha máxima. |
| `SPEC04 AC-17 (Concepto)` | `Acceptance checks` | `CUBIERTO` | `MOV-004`, `MOV-005`, `CLA-001`, `CLA-008`, `SAL-012` | `Concepto` es el único texto libre opcional que no clasifica ni cambia el tipo; los nombres de maestros se reflejan en vivo. |
| `SPEC04 AC-17 (campo Nota)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, consolidación 6a (`MOV-004`) | Eliminado el campo `Nota`; se mantiene únicamente `Concepto`. |
| `SPEC04 AC-18` | `Acceptance checks` | `CUBIERTO` | `MOV-014`, `MOV-015`, `SAL-011`, `CLA-010` | Maestros inactivos excluidos de nuevas selecciones; en corrección se conservan relaciones existentes aunque estén inactivas (`MOV-014`). |
| `SPEC04 AC-19 (corrección con mismo ID)` | `Acceptance checks` | `CUBIERTO` | `MOV-014`, `CIC-023` | Corrección de cualquier dato excepto ID, incluido el Tipo, dentro de la ventana `CIC-023` y validando reglas del Tipo resultante. |
| `SPEC04 AC-19 (motivo y vista antes/después)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-008`, `CIC-009`) | Eliminados el motivo obligatorio y la comparación detallada de impacto en modificaciones. |
| `SPEC04 AC-20 (anulación lógica irreversible)` | `Acceptance checks` | `CUBIERTO` | `MOV-013`, `MOV-015`, `CIC-023` | Anulación lógica irreversible con confirmación previa, sin borrado físico ni compensación ficticia; exclusión de cómputos y listados ordinarios. |
| `SPEC04 AC-20 (motivo obligatorio en anulación)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-009`) | El motivo humano es obligatorio únicamente al revalidar un ciclo, no en modificaciones/anulaciones. |
| `SPEC04 AC-21` | `Acceptance checks` | `CUBIERTO` | `SAL-012`, `CLA-008`, `CIC-008`, `CIC-010` | Protección de maestros usados y marcado de ciclos validados afectados sin duplicar reglas de `SAL`/`CLA`/`CIC`. |
| `SPEC04 AC-22` | `Acceptance checks` | `FUERA DE MOV` | `Infra / Concurrencia` | Control de concurrencia optimista (`409`) y rollback atómico en base de datos. |
| `SPEC04 AC-23 (identidad única no reutilizable)` | `Acceptance checks` | `CUBIERTO` | `MOV-001` | Identidad única, estable e inmutable nunca reutilizada. |
| `SPEC04 AC-23 (idempotencia HTTP)` | `Acceptance checks` | `FUERA DE MOV` | `Infra / Idempotencia` | Clave de idempotencia HTTP ante doble envío o reintento de red. |
| `SPEC04 AC-24` | `Acceptance checks` | `CUBIERTO` | `MOV-016` | Advertencia no bloqueante ante coincidencia de contenido entre hechos vigentes; permite confirmar hecho distinto. |
| `SPEC04 AC-25` | `Acceptance checks` | `FUERA DE MOV` | `SEG / Seguridad API` | Protección MFA, sesión, Origin/CSRF y ocultación de detalles internos. |
| `SPEC04 AC-26` | `Acceptance checks` | `FUERA DE MOV` | `UI / Diseño de pantallas` | Disposición responsive 390/1440 px y accesibilidad de teclado. |
| `SPEC04 AC-27` | `Acceptance checks` | `FUERA DE MOV` | `UI / Infra` | Estados de vacío, carga y respuestas HTTP (`401`/`404`/`409`/`422`). |
| `SPEC04 AC-28` | `Acceptance checks` | `FUERA DE MOV` | `Infra / Migraciones` | Evolución de esquema SQLite y preservación en upgrade. |
| `SPEC04 AC-29` | `Acceptance checks` | `FUERA DE MOV` | `ADM / Infra` | Copia de seguridad cifrada y restauración aislada. |
| `SPEC04 AC-30` | `Acceptance checks` | `DIFERIDO` | `MOV` (Referencias — Ola 6b), `ANT`, `CMP`, `VIA`, `EVE`, `VEH` | Integración futura de Referencias y sus fichas específicas. |
| `SPEC04 AC-31 (Transferencias, Inversión y tipo Amortización)` | `Acceptance checks` | `CUBIERTO` | `MOV-001`, `MOV-006`, `MOV-009`, `MOV-011` | Seis tipos base incluidos en `MOV-006` (`Amortización de deuda` como tipo real en `MOV-001`/`MOV-006`). |
| `SPEC04 AC-31 (reglas específicas de deuda)` | `Acceptance checks` | `DIFERIDO` | `DEU` | Las reglas específicas de amortización de deuda (capital, intereses, vínculo deuda) se definen en `DEU`. |
| `SPEC04 AC-32` | `Acceptance checks` | `SUSTITUIDO` | `SPEC38`, `CIC-001`..`CIC-011`, `INF-005` | Sustituido el bloqueo rígido y fotografías inmutables por recálculo vivo y marcado pendiente; bloqueo directo de `MOV` en `CIC-023`. |
| `SPEC04 AC-33` | `Acceptance checks` | `DIFERIDO` | `SAL-008`, `PLA`, `COM` | Histórico mensual (`SAL-008`), ejecución presupuestaria (`PLA`) y seguimiento de `Comida` (`COM`). |

---

## 2. Decisiones `Q1`–`Q6` de `04-movimientos-brainstorming.md`

| Decisión | Fuente | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `Q1`: Elegibilidad de Saldos por dirección, estado activo y permiso Exterior | `04-movimientos-brainstorming.md` | `CUBIERTO` | `MOV-007`, `MOV-008`, `MOV-009`, `MOV-011`, `MOV-015` | `No controlado` eliminado (`NO VIGENTE` en `SAL-003`). |
| `Q2`: Importe estrictamente positivo; cero/negativos rechazados | `04-movimientos-brainstorming.md` | `CUBIERTO` | `MOV-002`, `MOV-015` | La operativa específica de devoluciones queda `DIFERIDO` a Ola 6b. |
| `Q3`: Apertura ausente como cero neutro solo en cálculo de `Efectivo` | `04-movimientos-brainstorming.md` | `CUBIERTO` | `SAL-006`, `SAL-007` | Ya cubierto en Saldos. |
| `Q4`: Permitir hechos sin ciclo (`Sin ciclo asignable`) y bloquear fechas futuras | `04-movimientos-brainstorming.md` | `CUBIERTO` | `MOV-002`, `MOV-015`, `CIC-016` | Bloqueo de fecha futura (zona pendiente en §6); `Sin ciclo asignable` frente a `CIC-023` en §6. |
| `Q5 (corrección y anulación irreversible sin DELETE)` | `04-movimientos-brainstorming.md` | `CUBIERTO` | `MOV-013`, `MOV-014` | Mismo ID, anulación irreversible sin borrado físico ni compensación ficticia; relaciones existentes inactivas conservables. |
| `Q5 (motivo obligatorio y vista comparativa)` | `04-movimientos-brainstorming.md` | `NO VIGENTE` | Decisión del propietario (`CIC-008`, `CIC-009`) | Sin motivo obligatorio ni comparación financiera en modificaciones. |
| `Q6`: Advertencia no bloqueante ante coincidencia de contenido | `04-movimientos-brainstorming.md` | `CUBIERTO` | `MOV-016` | Permite confirmar hechos reales distintos sin imponer unicidad de contenido. |

---

## 3. Reglas de `functional-reference-v5.11.md` (`R1` y `R2`)

| Regla | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| Sistema EUR, continuidad entre ejercicios y separación hechos/maestros/cálculo | `R1` | `CUBIERTO` | `MOV-001`, `MOV-002`, `SAL-007`, `INF-005` | Movimientos como hechos reales en EUR; cálculo en vivo. |
| Identidades únicas y estables sin reutilización; nombres editables no son clave | `R1` | `CUBIERTO` | `MOV-001`, `SAL-001`, `CLA-002` | Identidad inmutable de Movimientos, Saldos y Clasificación. |
| `Partida` determina `Subcategoría` y `Categoría`; gasto válido sin Presupuesto | `R1` | `CUBIERTO` | `MOV-003`, `MOV-005`, `MOV-008`, `CLA-001`, `CLA-003` | Sin copias paralelas de jerarquía. |
| `Concepto` como texto libre que nunca clasifica (`Nota` eliminada) | `R1`, `R2` | `CUBIERTO` | `MOV-004`, `MOV-005`, `CLA-001` | Sin `tblConceptos` ni clasificación por descripción; `Nota` es `NO VIGENTE`. |
| Referencias (`Anticipo`, `Gasto compartido`, `Viaje`, `Evento`, `Vehículo`) | `R1` | `DIFERIDO` | `MOV` (Referencias — Ola 6b), `ANT`, `CMP`, `VIA`, `EVE`, `VEH` | Fuera del alcance de la Ola 6a. |
| `Ingreso`: `Exterior` → receptor `Efectivo`, `Subtipo` obligatorio | `R2` | `NO VIGENTE` | Decisión del propietario, consolidación 6a (`MOV-007`) | Eliminado `Subtipo`; sustituido por `Partida` obligatoria (`MOV-007`). |
| `Gasto`: origen `Efectivo` con permiso Exterior → `Exterior`, `Partida` obligatoria | `R2` | `CUBIERTO` | `MOV-008` | `Partida` `Single` o `Hija`, nunca `Padre`; reconocido al ocurrir el hecho. |
| `Transferencia`: origen/destino distintos, sin `Partida`, sin ingreso ni gasto económico | `R2` | `CUBIERTO` | `MOV-009` | Mueve dinero real entre cuentas propias `Efectivo`. |
| `Cuota ordinaria` de préstamos e hipotecas computa íntegramente como gasto | `R2` | `CUBIERTO` | `MOV-008` | El desglose de capital/intereses sobre principal corresponde a `DEU`. |
| `Amortización deuda` (reglas de principal, intereses y vínculo deuda) | `R2` | `DIFERIDO` | `DEU` | El tipo base está en `MOV-006`; las reglas de deuda corresponden a `DEU`. |
| `Terminal`: financiación por Transferencia y Gasto desde terminal; no duplicar compras | `R2` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`MOV-008`, `SAL-003`) | Eliminado `Terminal` y el doble movimiento; regla integrada en `MOV-008` y `MOV-009`. |
| Validación previa de IDs, relaciones e importes; errores bloquean, avisos no | `R2` | `CUBIERTO` | `MOV-015`, `MOV-016` | Rechazo íntegro de inválidos; advertencia revisable en coincidencias. |
| Conciliación de posiciones frente a validez transaccional | `R2` | `DIFERIDO` | `MOV` (Conciliación — Ola 6b) / `INF` | La conciliación queda fuera de esta sub-ola. |

---

## 4. Criterios de `SPEC38 §3` que afectan al impacto de operaciones

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| Universo financiero canónico: inclusión de hechos, atribución por IDs y exclusión de texto literal | `SPEC38 §3.1` | `CUBIERTO` | `MOV-003`, `MOV-004`, `MOV-005`, `CLA-001`, `INF-005` | Atribución y flujo por IDs y tipo, nunca por texto libre (`Concepto`). |
| Traspaso interno (`Transferencia`) sin cambio de total ni atribución no altera flujo económico | `SPEC38 §3.1` | `CUBIERTO` | `MOV-009`, `CIC-010` | Las transferencias mueven saldo entre cuentas sin generar ingreso ni gasto. |
| Devolución tardía atribuida a compra de ciclo anterior | `SPEC38 §3.1`, `§3.3` | `DIFERIDO` | `MOV` (Devoluciones — Ola 6b) | Fuera de esta sub-ola. |
| Comparación de huellas (`H_v`) y motivos cerrados de `dirty` | `SPEC38 §3.2` | `NO VIGENTE` | Decisión del propietario (`CIC-008`..`CIC-011`) | Sin huellas ni comparaciones de impacto financiero; advertencia simple y marcado directo de ciclos afectados. |
| Secuencia técnica preview/confirmación, `SAVEPOINT`, `BEGIN IMMEDIATE`, `409 IMPACT_CHANGED` | `SPEC38 §3.4` | `FUERA DE MOV` | `Infra / Transaccionalidad` | Mecánica transaccional e idempotencia técnica. |

---

## 5. Evidencia del código V1 (`apps/api/src/movimientos.ts`, `movement-*.ts`)

| Evidencia V1 | Fuente | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| Esquema e invariantes de fila (`id` inmutable, sin `DELETE`, `anulado` inmutable) | `movement-schema.ts:L5-26` | `CUBIERTO` | `MOV-001`, `MOV-013`, `MOV-015` | Respalda inmutabilidad de identidad, no borrado y estado `Anulado` irreversible. |
| Bloqueo de fecha futura según fecha civil de referencia (`spanishToday`) | `movimientos.ts:L90,145-148` | `CUBIERTO` | `MOV-002`, `MOV-015` | Rechazo de fechas futuras en servidor (zona horaria pendiente en §6). |
| Validación estricta por `tipo` y exclusión de `subtipo` | `movimientos.ts:L169-240` | `CUBIERTO` | `MOV-006`..`MOV-009`, `MOV-015` | Evidencia de estructura cerrada por tipo (`Subtipo` eliminado en consolidación 6a). |
| `Transferencia`: origen ≠ destino, ambos distintos de `S000` | `movimientos.ts:L270-290` | `CUBIERTO` | `MOV-009`, `MOV-015` | Evidencia de traslado entre cuentas propias. |
| Cálculo de posición en vivo (`positionCents`) excluyendo `anulado=1` | `movement-ledger.ts:L42-56` | `CUBIERTO` | `MOV-013`, `SAL-007` | Suma entradas y resta salidas solo de movimientos vigentes. |
| Uso de `Concepto` sin crear catálogos y advertencia de coincidencia sin veto | `movimientos.ts` / `04-movimientos-specification.md` | `CUBIERTO` | `MOV-004`, `MOV-016` | Texto libre informativo; duplicados advierten sin bloquear (`Nota` eliminada). |
| Tabla de auditoría `movement_audit` y `movement_attempts` | `movement-schema.ts:L27-35` | `FUERA DE MOV` | `Infra / Auditoría` | Detalle técnico de persistencia e idempotencia. |
| Guard de clasificación (`classificationMovementImpact`) y validación de `Referencia` | `movement-impact.ts:L19-102` | `DIFERIDO` | `MOV` (Referencias — Ola 6b), `CLA-008` | La revalidación de Referencias queda fuera de esta sub-ola. |

---

## 6. Decisiones transversales del ledger (`§8` y `§9`), diferidos desde `SAL`/`CLA` y pendientes de decisión

| Origen | Regla / Decisión | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `Ledger §8` (Saldos, 2026-12-09) | Eliminar modelo de doble movimiento de los terminales | `CUBIERTO` | `MOV-008` | Sin `Terminal` ni doble movimiento. |
| `Ledger §8` (Saldos, 2026-12-09) | Transferencias entre cuentas propias como movimientos reales de dinero | `CUBIERTO` | `MOV-009` | Mueve dinero real entre saldos `Efectivo` sin gasto ni ingreso. |
| `Ledger §8` (Saldos, 2026-12-09) | Los gastos se reconocen cuando ocurren realmente, no al financiar una cuenta | `CUBIERTO` | `MOV-008`, `MOV-009` | Regla integrada en `MOV-008` y `MOV-009` tras retirar `MOV-010`; particularidades de financiación en `PLA`. |
| `Ledger §8` (Saldos, 2026-12-09) | Nuevos tipos de movimiento: `Inversión` y `Recuperación de inversión` | `CUBIERTO` | `MOV-006`, `MOV-011` | Flujos entre `Efectivo` y `Exterior` asociados a una `Cartera de inversión`, sin computar como ingreso ni gasto ordinario. |
| `Ledger §8` (Saldos, 2026-12-09) | Prohibición de registrar o modificar un Movimiento con fecha anterior a `Fecha apertura` de cualquier Saldo implicado (origen, destino o cartera) | `CUBIERTO` | `MOV-012`, `MOV-015` | Rechazo motivado cuando exista `Fecha apertura`. |
| `Ledger §8` (Saldos, 2026-12-09) | No permitir modificar `Fecha apertura` de un Saldo si deja movimientos vigentes anteriores a la nueva apertura | `CUBIERTO` | `MOV-012` | Recogido en `MOV-012` en coherencia con la prohibición de movimientos anteriores a la apertura. |
| `Ledger §9` (Clasificación, 2026-12-09) | El tratamiento económico lo determina el `Tipo de movimiento`, y la imputación la `Partida` (`CLA-011` retirado) | `CUBIERTO` | `MOV-005` | Independencia respecto a `Categoría`. |
| `Ledger §9` (Clasificación, 2026-12-09) | Obligatoriedad de Referencia por operación y caso funcional (`CLA-012` retirado) | `DIFERIDO` | `MOV` (Referencias — Ola 6b) | Se recupera en la ola de Referencias. |
| `matriz-sal.md` (`SPEC01 AC-09`, `R2`) | Compras sin duplicar y reglas operativas de Movimientos | `CUBIERTO` | `MOV-006`..`MOV-009` | Cubierto en el modelo de hechos; reglas específicas de deuda diferidas a `DEU`. |
| `matriz-cla.md` (`SPEC02 AC-08`, `AC-09`) | Reglas económicas y de agregación retiradas de `Categoría` | `CUBIERTO` | `MOV-005`..`MOV-011` | La parte de agregación en informes corresponde a `INF`. |
| `matriz-cla.md` (`SPEC02 AC-22`, `AC-24`, `R1`) | Exigencia y reglas de Referencias en operaciones | `DIFERIDO` | `MOV` (Referencias — Ola 6b) | Fuera de la Ola 6a. |
| Consolidación `MOV` 6a (cuestión abierta 1) | Identificación inequívoca de nóminas y bonus en `Ingreso` sin `Subtipo` y sin depender del nombre de la `Partida`: las fuentes V1 dependían de `Subtipo` y no acreditan mecanismo alternativo cuando el ingreso aún no tiene paga asociada | `PENDIENTE DE DECISIÓN` | Propietario (`MOV-007`, `NOM`) | Afecta a `MOV-007` y la trazabilidad con `NOM-006`. |
| Consolidación `MOV` 6a (cuestión abierta 2) | Fecha civil de referencia y su zona horaria para bloquear fechas futuras (`Europe/Madrid` de V1 vs. zona configurable) | `PENDIENTE DE DECISIÓN` | Propietario (`MOV-002`, `CIC-021`) | Sigue sin decisión expresa del propietario. |
| Consolidación `MOV` 6a (cuestión abierta 3) | Movimientos `Sin ciclo asignable` (`CIC-016`, `SPEC04 AC-14`) frente al bloqueo directo de altas, modificaciones y anulaciones en `CIC-023` (solo ciclo actual y anterior, sin excepciones) | `PENDIENTE DE DECISIÓN` | Propietario (`CIC-016`, `CIC-023`) | Contradicción/ambigüedad pendiente sobre si los hechos anteriores al primer inicio quedan bloqueados. |
| Consolidación `MOV` 6a (cuestión abierta 4) | Efectos indirectos sobre ciclos antiguos (p. ej. cambios de `SAL`/`CLA` o futuras devoluciones tardías) frente al bloqueo de cambios directos en `CIC-023` | `PENDIENTE DE DECISIÓN` | Propietario (`CIC-010`, `CIC-023`) | Confirmar que los cambios indirectos siguen marcando ciclos antiguos como `Pendiente de revisión` aunque estén bloqueados para cambios directos. |

---

## 7. Recuento de cobertura

| Clasificación | Filas |
| --- | ---: |
| `CUBIERTO` | 53 |
| `SUSTITUIDO` | 1 |
| `NO VIGENTE` | 11 |
| `DIFERIDO` | 12 |
| `FUERA DE MOV` | 10 |
| `PENDIENTE DE DECISIÓN` | 4 |
| `HUECO` | 0 |
| **Total** | **91** |

- **Criterios diferidos (`12` filas):**
  - `MOV` (Ola 6b — Referencias): `SPEC04 AC-07`, `SPEC04 AC-30`, `R1 Referencias`, `movement-impact.ts` (validación de Referencia), `Ledger §9` (obligatoriedad de Referencia), `matriz-cla.md` (`SPEC02 AC-22`, `AC-24`, `R1 Referencias`).
  - `MOV` (Ola 6b — Devoluciones de compras): `SPEC04 AC-06`, `SPEC38 §3.1/§3.3` (devolución tardía).
  - `MOV` (Ola 6b — Conciliación): `R2` (conciliación de posiciones).
  - `DEU`: `SPEC04 AC-31` (reglas específicas de deuda), `R2` (`Amortización deuda`).
  - `PLA` / `COM` / `SAL-008`: `SPEC04 AC-33` (histórico mensual, ejecución presupuestaria y seguimiento de Comida).
- **Pendientes de decisión (`4` filas):** identificación inequívoca de nóminas y bonus sin `Subtipo` ni dependencia del nombre de la `Partida` (`MOV-007`), fecha civil de referencia y su zona horaria (`MOV-002`), tratamiento de movimientos `Sin ciclo asignable` bajo `CIC-023`, y alcance de efectos indirectos sobre ciclos antiguos frente a `CIC-023`.
- **Huecos:** `0`.
