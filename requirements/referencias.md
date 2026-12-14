# Referencias (`REF`)

Requisitos funcionales y reglas de negocio vigentes del área de Referencias y su vinculación con Movimientos.

---

## REF-001 — Naturaleza de la Referencia
Una `Referencia` es un maestro transversal único y genérico (sin `Tipo` ni ficha específica) que identifica un expediente, caso o ámbito operativo concreto al que pueden vincularse Movimientos. No es un `Tipo de movimiento`, una `Partida`, una `Categoría`, una `Subcategoría`, una `Cuenta` ni texto libre informativo como `Concepto`, y nunca modifica por sí misma el tratamiento económico ni la imputación de un Movimiento (`MOV-005`, `MOV-006`).

- [x] Revisado y aprobado por el propietario

## REF-002 — Identidad estable, código único editable y estado de la Referencia
Toda `Referencia` es genérica (sin `Tipo` ni ficha específica, `REF-001`) y dispone únicamente de:
- una identidad interna única, estable e inmutable que nunca se reutiliza;
- un `Código` obligatorio, único, editable y normalizado, sin campo `Nombre` independiente; y
- un `Estado` (`Activa` por defecto al crearse, o `Inactiva`).

La unicidad del `Código` tras normalización aplica en todo el maestro, incluidas las referencias en estado `Inactiva`: se rechaza de forma íntegra cualquier alta o edición cuyo código coincida con el de otra `Referencia` existente (`REF-006`), sin advertencia no bloqueante por duplicidad. Cambiar el `Código` conserva intacta la identidad interna y todas las relaciones de la `Referencia`.

- [x] Revisado y aprobado por el propietario

## REF-003 — Ciclo de vida sin borrado físico, reactivación y conservación histórica
Una `Referencia` nunca se elimina físicamente, ni siquiera cuando carece de movimientos asociados; su retiro operativo se realiza mediante desactivación (`Inactiva`):
- **Desactivación:** una `Referencia` `Inactiva` queda excluida de nuevas selecciones —incluidas nuevas operaciones de `Inversión` (`INV-001`)—, pero permanece consultable y conserva intactos todos sus vínculos históricos. Puede desactivarse incluso con operaciones pendientes de recuperación en `TRA-ANT` o `GAS-CMP`, sin impedir las recuperaciones, devoluciones de gasto ni reembolsos a participante vinculados (`TRA-ANT-004`, `GAS-CMP-004`, `GAS-003`), y permite registrar o actualizar valoraciones manuales (`INV-003`), declarar el `Capital neto aportado anterior` (`INV-004`) y registrar `Recuperación de inversión` (`INV-001`) sobre activos (`Cartera` + `Referencia`) ya existentes sin exigir su reactivación.
- **Reactivación:** reactivar una `Referencia` (`Activa`) únicamente la vuelve elegible para nuevos vínculos y nunca crea ni modifica movimientos.
- **Conservación histórica:** cambiar el `Código`, desactivar o reactivar una `Referencia` conserva intactos todos los vínculos históricos de los Movimientos existentes; las consultas e informes en vivo reflejan el `Código` vigente de la `Referencia` sin alterar los hechos financieros ni afectar a la validación de los ciclos (`CIC-011`). La conservación de vínculos inactivos al corregir un Movimiento en estado `Activo` se rige por `MOV-009` y `CIC-022`.

- [x] Revisado y aprobado por el propietario

## REF-004 — Relación entre Movimiento y Referencia y consulta de uso
Cada Movimiento puede vincular como máximo una única `Referencia` (cardinalidad `0..1`), realizada mediante su identidad interna estable (`REF-002`), nunca por copia de código ni texto provisional; la ausencia de `Referencia` se representa como ausencia real, sin valores de relleno ni referencias ficticias. La consulta de uso de una `Referencia` muestra los Movimientos vinculados por su identidad (permitiendo consultar `Activo`s, `Pendiente`s y `Anulado`s) y no suma importes de tipos de movimiento distintos en un mismo total.

- [x] Revisado y aprobado por el propietario

## REF-005 — Exigencia de Referencia por tipo y subtipo de Movimiento
La obligatoriedad, herencia, opcionalidad o prohibición de vincular una `Referencia` no depende de la `Categoría`, la `Subcategoría` ni la `Partida` (`CLA-003`, `MOV-005`), sino exclusivamente del `Tipo de movimiento` y su `Subtipo` (`MOV-006`). Este requisito constituye la única matriz normativa de exigencia de `Referencia`:

| Tipo / Subtipo | Exigencia de Referencia |
| --- | --- |
| `Ingreso` (ordinario y subtipos `Nómina`, `Bonus`, `Intereses`, `Promoción`) | Opcional |
| `Gasto` ordinario (`Subtipo` vacío) | Opcional |
| `Gasto` con subtipo `A reponer` | Opcional |
| `Gasto` con subtipo `Compartido` | Obligatoria |
| `Gasto` con subtipo `Amortización extraordinaria` | Prohibida |
| `Transferencia` ordinaria (`Subtipo` vacío) | Prohibida |
| `Transferencia` con subtipo `Anticipo` | Obligatoria |
| `Transferencia` con subtipo `Recuperación de anticipo` | Heredada |
| `Transferencia` con subtipo `Recuperación de gasto compartido` | Heredada |
| `Transferencia` con subtipo `Reembolso a participante` | Heredada |
| `Transferencia` con subtipo `Devolución de gasto` | Heredada, si existe en el `Gasto` original |
| `Transferencia` con subtipo `Reposición de fondos` | Heredada, si existe en el `Gasto` original |
| `Inversión` | Obligatoria (seleccionada, no heredada) |
| `Recuperación de inversión` | Obligatoria (seleccionada, no heredada) |

En los subtipos con `Referencia` heredada, esta se conserva automáticamente de la operación original aunque esté `Inactiva`; en `Devolución de gasto` y `Reposición de fondos`, el movimiento carece de `Referencia` si el `Gasto` original no la tiene. La obligatoriedad de `Referencia` nunca puede eludirse mediante texto libre en `Concepto` (`MOV-004`).

- [x] Revisado y aprobado por el propietario

## REF-006 — Validación de Referencias en Movimientos y rechazo íntegro
Al registrar o corregir (`MOV-009`) un Movimiento que informe una `Referencia`, se valida que exista como máximo una única `Referencia` (`REF-004`), que conste en el maestro con `Código` válido (`REF-002`), que sea compatible con el `Tipo` y `Subtipo` del Movimiento (`REF-005`) y que cumpla las reglas de estado vigente: `Activa` en nuevas selecciones, salvo conservación permitida en correcciones (`MOV-009`), herencia automática de la `Referencia` —aunque esté `Inactiva`— en los subtipos heredados (`REF-005`) y selección permitida de `Referencia` `Inactiva` en `Recuperación de inversión` únicamente cuando corresponda a un activo `Cartera` + `Referencia` ya existente conforme a `INV-001` y `REF-003` (exigiéndose `Referencia` `Activa` cuando la recuperación identifique por primera vez el activo). Cuando la `Referencia` sea obligatoria se valida que esté informada; cuando esté prohibida se rechaza su inclusión; y la protección de la `Referencia` en operaciones originales con movimientos derivados en estado `Activo` se rige por `MOV-009` y los dominios propietarios (`TRA-ANT`, `GAS-CMP`, `GAS`).

Se rechaza de forma íntegra y sin efectos parciales, informando claramente del motivo, cualquier operación sobre el maestro o sobre Movimientos que incumpla `REF-001`..`REF-005`, presente un `Código` vacío o duplicado tras normalización (`REF-002`), o intente eliminar físicamente una `Referencia` (`REF-003`). Cuando una corrección sobre un Movimiento afecte a ciclos validados, se aplican `CIC-008`..`CIC-012` y `CIC-022`.

- [x] Revisado y aprobado por el propietario

## REF-007 — Alta de Referencia desde el registro de Movimientos
Durante el flujo de registro de un `Movimiento` cuyo `Tipo` y `Subtipo` admitan selección directa de `Referencia` (`REF-005`: obligatoria en `Anticipo`, `Gasto` `Compartido`, `Inversión` y `Recuperación de inversión`, y opcional en `Ingreso` y `Gasto` ordinario o `A reponer`), se permite crear una nueva `Referencia` directamente sin abandonar dicho flujo, solicitando únicamente su `Código` (obligatorio, único y normalizado conforme a `REF-002`, sin campo `Nombre`). La nueva `Referencia` se crea en estado `Activa` (`REF-002`) y queda seleccionada automáticamente en el `Movimiento` en curso (`REF-006`). En los tipos y subtipos con `Referencia` heredada o prohibida (`REF-005`), esta acción de alta y selección directa no está disponible.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### REF-002 — Tipos de Referencia del dominio
- **Motivo:** Decisión del propietario, consolidación del modelo simplificado (`2026-12-09`): la `Referencia` es genérica y carece de atributo `Tipo` y de fichas específicas.
- **Sustituto:** `REF-001`, `REF-002`.

### REF-004 — Estado de la Referencia
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `REF-004` integrado en el requisito de identidad, código único y estado de la Referencia.
- **Sustituto:** `REF-002`.

### REF-006 — Reactivación sin creación ni modificación de hechos
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `REF-006` integrado en el requisito de ciclo de vida, reactivación y conservación histórica.
- **Sustituto:** `REF-003`.

### REF-007 — Protección del Tipo de Referencia
- **Motivo:** Decisión del propietario, consolidación del modelo simplificado (`2026-12-09`): al desaparecer el `Tipo` de Referencia, no existe atributo `Tipo` que proteger.
- **Sustituto:** `REF-002`.

### REF-008 — Exigencia de ficha específica en tipos con área propia
- **Motivo:** Decisión del propietario, consolidación del modelo simplificado (`2026-12-09`): las referencias carecen de fichas específicas; las reglas operativas de anticipos y gastos compartidos residen en `TRA-ANT`, `GAS-CMP`, `GAS` y `TRA`.
- **Sustituto:** `GAS-001`, `TRA-001`, `TRA-ANT`, `GAS-CMP`.

### REF-010 — Conservación histórica ante cambios de la Referencia o de Clasificación
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `REF-010` integrado en el requisito de ciclo de vida y conservación histórica, pasando la cláusula relativa a Clasificación a `CLA`.
- **Sustituto:** `REF-003`, `CLA-004`.

### REF-013 — Rechazo íntegro de operaciones inválidas
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `REF-013` integrado en el requisito de validación de Referencias en Movimientos y rechazo íntegro.
- **Sustituto:** `REF-006`.

### REF-015 — Aviso no bloqueante por nombre duplicado
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38, decisión 5.19): al definirse la `Referencia` con `Código` único obligatorio normalizado y sin campo `Nombre`, desaparece la advertencia no bloqueante por nombres duplicados y los códigos duplicados se rechazan.
- **Sustituto:** `REF-002`.
