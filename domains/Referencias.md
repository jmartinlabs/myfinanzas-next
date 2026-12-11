# Dominio: Referencias

**Estado:** Profundización ola 1 (bloque 2), unidad 1.4.
**Requisitos cubiertos:** `REF-001`, `REF-003`..`REF-006`, `REF-009`..`REF-015`.
**Fuera de alcance:** `REF-002`, `REF-007`, `REF-008` (retirados).

## Propósito

Proveer un maestro transversal genérico de `Referencia` para identificar expedientes, casos o ámbitos operativos concretos vinculables a Movimientos, con identidad estable e inmutable, ciclo de vida sin borrado físico, conservación histórica en vivo y validación de su exigencia según tipo y subtipo de movimiento, sin alterar el tratamiento económico.

## Entidades y conceptos del dominio

- **Referencia:** maestro transversal único y genérico (sin `Tipo` ni ficha específica). Posee identidad única, estable e inmutable (nunca reutilizada), `Nombre` obligatorio editable (no actúa como clave ni exige unicidad global) y `Estado` (`Activa` por defecto al crearse, o `Inactiva`). No es clasificación, partida, saldo, `Tipo de movimiento` ni texto libre (`Concepto`), y nunca modifica el tratamiento económico ni la imputación del movimiento (`REF-001`, `REF-003`, `REF-004`).
- **Vínculo de Referencia en Movimiento:** asociación de cardinalidad `0..1` entre un Movimiento y una `Referencia` mediante su identidad estable; la ausencia se representa como ausencia real sin valores de relleno (`REF-009`, `REF-011`).

## Responsabilidades

- Mantener el maestro único y genérico de `Referencia` (sin `Tipo` ni fichas específicas), con identidad estable e inmutable y `Nombre` obligatorio editable (`REF-001`, `REF-003`, `REF-004`).
- Emitir advertencia no bloqueante ante nombres coincidentes al crear o renombrar y rechazar de forma íntegra cualquier operación inválida o intento de borrado físico (`REF-005`, `REF-013`, `REF-015`).
- Gestionar el ciclo de vida sin borrado físico mediante desactivación (`Inactiva`) y reactivación (`Activa`), habilitando además el alta directa desde el flujo de registro de movimientos seleccionables (`REF-005`, `REF-006`, `REF-014`).
- Conservar intactos los vínculos históricos ante renombrados, desactivaciones o cambios en Clasificación, reflejando el nombre vigente en vivo sin alterar hechos ni ciclos validados (`REF-010`).
- Validar existencia, cardinalidad, vigencia y compatibilidad de la `Referencia` según el `Tipo de movimiento` y `Subtipo` en altas y correcciones (`REF-009`, `REF-011`, `REF-012`).
- Proveer la consulta de uso de una `Referencia` por su identidad estable, exponiendo los movimientos vinculados por estado sin sumar importes de tipos distintos en un mismo total (`REF-009`).

## Capacidades

| ID | Capacidad | Descripción breve | Requisitos |
| --- | --- | --- | --- |
| `References.Create` | Crear Referencia | Alta de `Referencia` genérica con identidad estable, `Nombre` obligatorio y estado inicial `Activa` (desde maestros o integrada en el registro de movimientos); aviso no bloqueante por duplicado y rechazo íntegro de datos inválidos. | `REF-001`, `REF-003`, `REF-004`, `REF-013`, `REF-014`, `REF-015` |
| `References.Rename` | Renombrar Referencia | Cambio de `Nombre` conservando identidad estable y reflejo en vivo sin alterar hechos ni ciclos validados; aviso no bloqueante por duplicado y rechazo íntegro. | `REF-003`, `REF-010`, `REF-013`, `REF-015` |
| `References.SetStatus` | Gestionar estado de la Referencia | Transición entre `Activa` e `Inactiva` sin borrado físico ni creación o modificación de hechos; exclusión de nuevas selecciones en `Inactiva` preservando consultas, vínculos históricos y operaciones derivadas —incluidas recuperaciones pendientes de anticipos o gastos compartidos— o sobre activos existentes permitidas. | `REF-004`, `REF-005`, `REF-006`, `REF-010`, `REF-013` |
| `References.ValidateLink` | Validar vínculo de Referencia | Comprobación, desde Referencias, de existencia en el maestro, cardinalidad `0..1`, estado vigente (con sus excepciones de selección y herencia) y compatibilidad con `Tipo` y `Subtipo`; rechazo íntegro. No valida la corrección del Movimiento ni la existencia del activo de inversión: se rigen por Movimientos (`MOV-014`) e Inversiones. | `REF-009`, `REF-011`, `REF-012`, `REF-013` |
| `References.GetUsage` | Consultar uso de Referencia | Consulta por identidad estable de los movimientos vinculados (`Activo`s, `Pendiente`s y `Anulado`s) sin mezclar importes de tipos de movimiento distintos en un mismo total. | `REF-009`, `REF-010` |

## Propiedad de cálculos

Referencias **no posee cálculos financieros propios** (`REF-001`, `REF-009`). Su responsabilidad se limita a gestionar el maestro, validar vínculos y exponer la consulta de uso sin modificar importes ni agregar totales de tipos de movimiento heterogéneos.

No pertenecen a este dominio:

- El tratamiento económico de los movimientos, su ciclo de estados y su corrección (`MOV-014`), que pertenecen a **Movimientos**.
- El pendiente vivo de anticipos (`Advances.Pending`, `ANT-001`..`ANT-005`), que pertenece a **Anticipos**.
- El pendiente por participante, el exceso y el reparto al céntimo (`SharedExpenses.ParticipantPending`, `SharedExpenses.AdjustShare`, `CMP-001`..`CMP-009`), que pertenecen a **Gastos compartidos**.
- Las valoraciones manuales por activo (`Cartera` + `Referencia`), la existencia de activos de inversión y la posición agregada de cartera (`Investments.AssetValuationAtDate`, `Investments.PortfolioPositionAtDate`, `SAL-014`, `MOV-011`), que pertenecen a **Inversiones**.
- La advertencia y el marcado de ciclos validados afectados por correcciones (`CIC-007`..`CIC-011`, `CIC-023`), que pertenecen a **Validación** (ola 5).

## Relaciones con otros dominios y procesos

- **Movimientos:** vincula hasta una `Referencia` (`0..1`) por identidad estable, invoca `References.ValidateLink` en altas y correcciones, habilita el alta integrada (`References.Create`) en flujos con selección y deja en `MOV-014` la corrección y la protección de la Referencia con derivadas activas (`REF-009`, `REF-011`, `REF-012`, `REF-014`).
- **Anticipos:** utiliza la `Referencia` obligatoria del `Anticipo` y su herencia en `Recuperación de anticipo`, manteniendo operativas las recuperaciones aunque la `Referencia` pase a `Inactiva` (`REF-005`, `REF-011`, `REF-012`).
- **Gastos compartidos:** utiliza la `Referencia` obligatoria del `Gasto compartido` y su herencia en `Recuperación de gasto compartido` y `Reembolso a participante`, sin impedirlos tras desactivación (`REF-005`, `REF-011`, `REF-012`).
- **Gastos:** hereda en `Devolución de gasto` y `Reposición de fondos` la `Referencia` del gasto original cuando exista (`REF-005`, `REF-011`, `REF-012`).
- **Inversiones:** identifica activos de inversión mediante la combinación `Cartera` + `Referencia` (`MOV-011`, `SAL-014`), admitiendo valoraciones y recuperaciones sobre activos existentes con `Referencia` `Inactiva` (`REF-005`, `REF-011`, `REF-012`).
- **Clasificación:** es ortogonal a Referencias; la exigencia de `Referencia` no depende de `Categoría` ni `Subcategoría` y los cambios en Clasificación no invalidan referencias históricas (`REF-001`, `REF-010`, `REF-011`).
- **Análisis financiero:** consume el maestro y los vínculos para vistas y consultas históricas en vivo (`REF-009`, `REF-010`).
- **Validación** *(ola 5)*: recibe la coordinación cuando una corrección de movimiento con impacto en `Referencia` afecta a ciclos validados (`REF-010`, `REF-013`).
- **Procesos relacionados** *(sin documento de proceso en esta unidad; unidades 1.5 / 2.1)*: `PF-003` (*Registrar un movimiento*) y `PF-016` (*Gestionar maestros*).

## Decisiones de diseño

- Mantener `Referencia` como maestro genérico único (sin `Tipo` ni fichas específicas), dejando las reglas operativas y los cálculos propios en **Movimientos**, **Anticipos**, **Gastos compartidos** e **Inversiones** (`REF-001`, `REF-004`; `REF-002`, `REF-007` y `REF-008` retirados).
- Separar `References.Create`, `References.Rename`, `References.SetStatus`, `References.ValidateLink` y `References.GetUsage` por intención funcional explícita, en coherencia con el Domain Map y sin un genérico `Manage`.
- Unificar desactivación y reactivación en `References.SetStatus` como transiciones de estado sin borrado físico ni creación o modificación de hechos (`REF-005`, `REF-006`).
- Centralizar en `References.ValidateLink` la comprobación de exigencia, compatibilidad, cardinalidad y vigencia desde Referencias, sin duplicar la corrección de Movimientos (`MOV-014`) ni la existencia de activos de Inversiones (`REF-009`, `REF-011`, `REF-012`).
- Exponer en `References.GetUsage` los movimientos vinculados por estado sin agregar importes heterogéneos, preservando a Referencias libre de cálculos económicos (`REF-009`).

## Invariantes (por referencia)

- Maestro transversal genérico sin efecto económico ni imputación: `REF-001`.
- Identidad única, estable e inmutable; nombre obligatorio editable sin unicidad global: `REF-003`.
- Estructura mínima (`Identidad`, `Nombre`, `Estado`) sin `Tipo` ni ficha específica: `REF-004`.
- Prohibición de borrado físico, retiro por desactivación y alcance de `Inactiva`: `REF-005`.
- Reactivación limitada a elegibilidad futura sin crear ni modificar hechos: `REF-006`.
- Cardinalidad `0..1` por identidad estable sin relleno y consulta de uso sin mezcla de importes: `REF-009`.
- Conservación histórica en vivo ante cambios de Referencia o Clasificación: `REF-010`.
- Exigencia, herencia, opcionalidad o prohibición según `Tipo` y `Subtipo` de Movimiento: `REF-011`.
- Validación de existencia, cardinalidad, estado, compatibilidad y protección en Movimientos: `REF-012`.
- Rechazo íntegro sin efectos parciales de operaciones inválidas y enlace con ciclos validados: `REF-013`.
- Alta directa en estado `Activa` e inyección en curso desde el registro de Movimientos seleccionables: `REF-014`.
- Advertencia no bloqueante ante coincidencia de nombres en alta o renombrado: `REF-015`.
