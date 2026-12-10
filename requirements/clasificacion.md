# Clasificación (`CLA`)

Requisitos funcionales y reglas financieras vigentes del área de Clasificación.

---

## CLA-001 — Propósito y alcance de la clasificación
La clasificación responde exclusivamente a en qué se gasta el dinero y estructura los gastos (junto con las operaciones derivadas de ellos: `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante`) mediante una jerarquía única de dos niveles (`Categoría` → `Subcategoría`). La `Subcategoría` es la unidad de imputación clasificatoria del gasto y la `Categoría` organiza y agrupa. Al imputar un `Gasto` se puede navegar por cualquiera de los dos niveles, filtrando las subcategorías o completando automáticamente su `Categoría`; el `Gasto` referencia únicamente a la `Subcategoría`, mientras que `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante` derivan su clasificación de la relación con el `Gasto` original (ordinario o `Compartido`, según corresponda) sin duplicar el dato. No se crea una clasificación específica para gastos compartidos. Los `Ingresos` (identificados funcionalmente por `Subtipo`), las `Transferencias` restantes, las inversiones y las amortizaciones extraordinarias de deuda carecen de clasificación económica. La `Partida` es independiente de la clasificación y se gestiona en Planificación (`PLA`). El texto libre y los nombres de las entidades nunca clasifican automáticamente ni crean catálogos paralelos.

- [x] Revisado y aprobado por el propietario

## CLA-002 — Identidad estable, inmutable y nombres editables
Toda `Categoría` y `Subcategoría` posee una identidad única, estable e inmutable que nunca se reutiliza; el resto de atributos son modificables conforme a sus reglas funcionales. Las relaciones se establecen mediante identificadores, sin imponer formatos técnicos. Los nombres son editables, obligatorios y no actúan como clave identificativa; cambiar un nombre sin alterar su significado económico conserva intacta la identidad y todas sus relaciones.

- [x] Revisado y aprobado por el propietario

## CLA-003 — Jerarquía única de dos niveles
Cada `Subcategoría` pertenece exactamente a una `Categoría`. La pertenencia se establece por referencia única al padre inmediato; la `Categoría` de una `Subcategoría` se deriva automáticamente de esa relación sin duplicarse ni admitir edición independiente.

- [x] Revisado y aprobado por el propietario

## CLA-004 — Atributos propios de Categoría
Cada `Categoría` dispone únicamente de identidad, `Nombre` obligatorio y `Estado` (`Activa` o `Inactiva`). La `Categoría` cumple una función organizativa y no determina el tratamiento económico ni la obligatoriedad de referencias.

- [x] Revisado y aprobado por el propietario

## CLA-005 — Atributos propios y unicidad advertida de Subcategoría
Cada `Subcategoría` dispone de identidad, `Nombre` obligatorio, referencia única a su `Categoría` padre y `Estado` (`Activa` o `Inactiva`). Se favorecen nombres descriptivos con significado propio. Los nombres duplicados se advierten en todo el catálogo sin bloquear la operación.

- [x] Revisado y aprobado por el propietario

## CLA-008 — Conservación histórica ante renombrados y cambios estructurales
El catálogo no mantiene versionado general ni fotografías históricas de nombres. Al renombrar una entidad de clasificación sin cambiar su significado económico, los informes y consultas en vivo reflejan el nombre vigente sin alterar el estado de validación de los ciclos. Cuando se modifica la jerarquía o la configuración de un elemento ya utilizado, la nueva definición reclasifica y recalcula en vivo los resultados históricos sin modificar los hechos registrados, rigiéndose por las reglas de Ciclos (`CIC-007`..`CIC-010`) cuando exista impacto financiero.

- [x] Revisado y aprobado por el propietario

## CLA-009 — Reorganización frente a cambio de significado económico
Reorganizar una `Subcategoría` dentro de la jerarquía conserva su identidad y reclasifica el histórico en vivo; cuando cambia el significado económico de una `Subcategoría`, se crea una nueva `Subcategoría` (y la `Categoría` necesaria) y se desactiva la anterior cuando proceda.

- [x] Revisado y aprobado por el propietario

## CLA-010 — Ciclo de vida sin eliminación ni fusión
Las `Categoría`s y `Subcategoría`s nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`) y reactivación (`Activa`):
- La desactivación se bloquea si existen descendientes activos (debe desactivarse de abajo arriba, sin cascadas ocultas) o dependencias activas en otros dominios que quedarían inoperables.
- Un elemento inactivo permanece consultable en el histórico y en los informes correspondientes al uso existente, pero queda excluido de nuevas selecciones y de nuevas relaciones `Categoría` → `Subcategoría`.
- La creación o reactivación bajo un padre inactivo queda bloqueada, y reactivar un padre nunca reactiva automáticamente a sus descendientes.
- Editar el nombre de un elemento cuyo padre esté inactivo no obliga a sustituir dicho padre.

- [x] Revisado y aprobado por el propietario

## CLA-013 — Rechazo íntegro de clasificaciones inválidas o incompletas
Se rechaza de forma íntegra y sin efectos parciales cualquier operación sobre el catálogo de clasificación con datos estructuralmente inválidos o incompletos, incluyendo nombres vacíos, padres inexistentes o valores ajenos a los dominios vigentes. Los nombres duplicados advierten sin bloquear.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### CLA-011 — Efecto de la clasificación en agregados e informes
- **Motivo:** Decisión del propietario, revisión de Clasificación, 2026-12-09: eliminados los métodos de cálculo configurables por `Categoría`; las reglas económicas y de agregación se definirán en Movimientos, Informes y las áreas correspondientes.

### CLA-012 — Herencia de exigencia de Referencia
- **Motivo:** Decisión del propietario, revisión de Clasificación, 2026-12-09: eliminada la obligatoriedad de referencias determinada por `Categoría`; se traslada a Movimientos y a las áreas funcionales correspondientes.

### CLA-014 — Preservación de ausencias históricas
- **Motivo:** Decisión del propietario, revisión de Clasificación, 2026-12-09: retirado sin sustituto al desaparecer los atributos cuya ausencia regulaba.
