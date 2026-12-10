# Referencias (`REF`)

Requisitos funcionales y reglas de negocio vigentes del área de Referencias y su vinculación con Movimientos.

---

## REF-001 — Naturaleza de la Referencia
Una `Referencia` es un maestro transversal único que identifica un expediente, caso o ámbito operativo concreto al que pueden vincularse Movimientos. No es un `Tipo de movimiento`, una `Partida`, una `Categoría`, una `Subcategoría`, un `Saldo` ni texto libre informativo como `Concepto`, y nunca modifica por sí misma el tratamiento económico ni la imputación de un Movimiento (`MOV-005`, `MOV-006`).

- [x] Revisado y aprobado por el propietario

## REF-003 — Identidad estable y nombre editable de la Referencia
Toda `Referencia` posee una identidad única, estable e inmutable que nunca se reutiliza. Dispone de un `Nombre` obligatorio y editable; no se exige unicidad global sobre los nombres y los posibles homónimos se distinguen mediante su identidad estable.

- [x] Revisado y aprobado por el propietario

## REF-004 — Estado de la Referencia
Toda `Referencia` es genérica (sin `Tipo` ni ficha específica) y dispone únicamente de identidad, `Nombre` obligatorio (`REF-003`) y `Estado` (`Activa` por defecto al crearse, o `Inactiva`).

- [x] Revisado y aprobado por el propietario

## REF-005 — Prohibición de borrado físico y desactivación
Una `Referencia` nunca se elimina físicamente, ni siquiera cuando carece de movimientos asociados; su retiro operativo se realiza mediante desactivación (`Inactiva`). Una `Referencia` `Inactiva` queda excluida de nuevas selecciones —incluidas nuevas operaciones de `Inversión`—, pero permanece consultable, conserva intactos sus vínculos históricos, puede desactivarse incluso con recuperaciones pendientes en `ANT` o `CMP` sin impedir las recuperaciones, devoluciones de gasto ni reembolsos a participante vinculados, y permite registrar valoraciones manuales (`SAL-014`) y `Recuperación de inversión` (`MOV-011`) sobre activos (`Cartera` + `Referencia`) ya existentes sin exigir su reactivación.

- [x] Revisado y aprobado por el propietario

## REF-006 — Reactivación sin creación ni modificación de hechos
Reactivar una `Referencia` (`Activa`) únicamente la vuelve elegible para nuevos vínculos y nunca crea ni modifica movimientos.

- [x] Revisado y aprobado por el propietario

## REF-009 — Relación entre Movimiento y Referencia y consulta de uso
Cada Movimiento puede vincular como máximo una única `Referencia` (cardinalidad `0..1`), realizada mediante su identidad estable, nunca por copia de nombre ni texto provisional; la ausencia de `Referencia` se representa como ausencia real, sin valores de relleno ni referencias ficticias. La consulta de uso de una `Referencia` muestra los Movimientos vinculados por su identidad (permitiendo consultar `Activo`s, `Pendiente`s y `Anulado`s) y no suma importes de tipos de movimiento distintos en un mismo total.

- [x] Revisado y aprobado por el propietario

## REF-010 — Conservación histórica ante cambios de la Referencia o de Clasificación
Renombrar o desactivar una `Referencia` conserva intactos todos los vínculos históricos de los Movimientos existentes: las consultas e informes en vivo reflejan el nombre vigente de la Referencia sin alterar los hechos ni los ciclos ya validados (`CIC-010`). Los cambios en la jerarquía de Clasificación (`CLA-004`, `CLA-008`) no invalidan referencias históricas de Movimientos ya registrados. La conservación de vínculos inactivos al corregir un Movimiento en estado `Activo` se rige por `MOV-014` y `CIC-023`.

- [x] Revisado y aprobado por el propietario

## REF-011 — Exigencia de Referencia por tipo y subtipo de Movimiento
La obligatoriedad, opcionalidad o prohibición de vincular una `Referencia` no depende de la `Categoría`, la `Subcategoría` ni la `Partida` (`CLA-004`, `MOV-005`), sino del `Tipo de movimiento` y su `Subtipo` (`MOV-006`):
- **Obligatoria:** `Transferencia` con subtipo `Anticipo`, `Gasto` con subtipo `Compartido`, `Inversión` y `Recuperación de inversión` (seleccionada, no heredada).
- **Heredada (conservada automáticamente de la operación original, aunque esté `Inactiva`):** `Transferencia` con subtipo `Recuperación de anticipo`, `Recuperación de gasto compartido`, `Reembolso a participante`, `Devolución de gasto` y `Reposición de fondos` (en estas dos últimas cuando el `Gasto` original tenga `Referencia`; sin `Referencia` si el `Gasto` original carece de ella).
- **Opcional:** `Ingreso` (ordinario o con cualquiera de sus subtipos) y `Gasto` ordinario (`Subtipo` vacío) o con subtipo `Reponible`.
- **No aplicable (prohibida):** `Transferencia` ordinaria (`Subtipo` vacío) y `Amortización de deuda`.

La obligatoriedad de `Referencia` nunca puede eludirse mediante texto libre en `Concepto` (`MOV-004`).

- [x] Revisado y aprobado por el propietario

## REF-012 — Validación de Referencias en Movimientos
Al registrar o corregir (`MOV-014`) un Movimiento que informe una `Referencia`, se valida que exista como máximo una única `Referencia`, que conste en el maestro, que cumpla las reglas de estado vigente (`Activa` en nuevas selecciones, salvo conservación permitida por `MOV-014`, herencia automática de la `Referencia` —aunque esté `Inactiva`— en `Recuperación de anticipo`, `Recuperación de gasto compartido`, `Reembolso a participante` y, cuando exista en el `Gasto` original, en `Devolución de gasto` y `Reposición de fondos`, y selección permitida de `Referencia` `Inactiva` en `Recuperación de inversión` únicamente cuando corresponda a un activo `Cartera` + `Referencia` ya existente conforme a `MOV-011` y `REF-005`, exigiéndose `Referencia` `Activa` cuando la recuperación cree el activo) y que sea compatible con el `Tipo` y `Subtipo` del Movimiento (`REF-011`). Cuando sea obligatoria, se valida que esté informada; cuando no sea aplicable, se rechaza su inclusión; y cuando la operación original tenga recuperaciones, devoluciones de gasto, reembolsos a participante o reposiciones de fondos en estado `Activo`, su `Referencia` queda protegida conforme a `MOV-014`.

- [x] Revisado y aprobado por el propietario

## REF-013 — Rechazo íntegro de operaciones inválidas
Se rechaza de forma íntegra y sin efectos parciales, informando claramente del motivo, cualquier operación que incumpla las reglas `REF-003`..`REF-006` y `REF-009`..`REF-012` o intente eliminar físicamente una `Referencia`. Cuando una corrección sobre un Movimiento afecte a ciclos validados, se aplican `CIC-007`..`CIC-011` y `CIC-023`.

- [x] Revisado y aprobado por el propietario

## REF-014 — Alta de Referencia desde el registro de Movimientos
Durante el flujo de registro de un `Movimiento` en el que el usuario selecciona la `Referencia` (`REF-011`: obligatoria en `Anticipo`, `Gasto compartido`, `Inversión` y `Recuperación de inversión`, y opcional en `Ingreso` y `Gasto` ordinario o `Reponible`), se permite crear una nueva `Referencia` directamente sin abandonar dicho flujo. La nueva `Referencia` se crea en estado `Activa` (`REF-004`) y queda seleccionada automáticamente en el `Movimiento` en curso (`REF-012`). En `Recuperación de anticipo`, `Recuperación de gasto compartido`, `Devolución de gasto`, `Reembolso a participante` y `Reposición de fondos`, la `Referencia` se hereda automáticamente de la operación original (`REF-011`) y no puede crearse ni seleccionarse durante el registro.

- [x] Revisado y aprobado por el propietario

## REF-015 — Aviso no bloqueante por nombre duplicado
Dado que no existe unicidad global de `Nombre` (`REF-003`), al crear o renombrar una `Referencia` con un `Nombre` coincidente con el de otra `Referencia` existente, se muestra una advertencia no bloqueante informando de la coincidencia, sin impedir el alta ni el cambio de nombre.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### REF-002 — Tipos de Referencia del dominio
- **Motivo:** Decisión del propietario, consolidación del modelo simplificado (`2026-12-09`): la `Referencia` es genérica y carece de atributo `Tipo` y de fichas específicas.
- **Sustituto:** `REF-001`, `REF-004`.

### REF-007 — Protección del Tipo de Referencia
- **Motivo:** Decisión del propietario, consolidación del modelo simplificado (`2026-12-09`): al desaparecer el `Tipo` de Referencia (`REF-002`, `REF-004`), no existe atributo `Tipo` que proteger.

### REF-008 — Exigencia de ficha específica en tipos con área propia
- **Motivo:** Decisión del propietario, consolidación del modelo simplificado (`2026-12-09`): las referencias carecen de fichas específicas; las reglas operativas de anticipos y gastos compartidos residen en `ANT`, `CMP` y `MOV`.
- **Sustituto:** `MOV-008`, `MOV-009`, `ANT`, `CMP`.
