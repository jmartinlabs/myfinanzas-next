# Clasificación (`CLA`)

Requisitos funcionales y reglas financieras vigentes del área de Clasificación.

---

## CLA-001 — Propósito y alcance de la clasificación
La clasificación responde exclusivamente a en qué se gasta el dinero y estructura los gastos (ordinarios, `Compartido`, `A reponer` y `Amortización extraordinaria`, `MOV-006`, `GAS-001`, `DEU-006`), junto con las operaciones derivadas de ellos (`Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante`), mediante una jerarquía única de dos niveles (`Categoría` → `Subcategoría`). La `Subcategoría` es la unidad de imputación clasificatoria obligatoria de todo `Gasto` —incluida la `Amortización extraordinaria`— y la `Categoría` organiza y agrupa. Al imputar un `Gasto` se puede navegar por cualquiera de los dos niveles, filtrando las subcategorías o completando automáticamente su `Categoría`; el `Gasto` referencia únicamente a la `Subcategoría`, mientras que `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante` derivan su clasificación de la relación con el `Gasto` original (ordinario, `Compartido` o `A reponer`, según corresponda) sin duplicar el dato. No se crea una clasificación específica para gastos compartidos. Los `Ingreso`s (identificados funcionalmente por `Subtipo`), las `Transferencia`s restantes (`Transferencia` ordinaria, `Anticipo`, `Recuperación de anticipo` y `Reposición de fondos`) y las operaciones de inversión (`Inversión` y `Recuperación de inversión`, `INV-001`) carecen de clasificación económica. La `Partida` es independiente de la clasificación y se gestiona en Planificación (`PLA-001`). El texto libre y los nombres de las entidades nunca clasifican automáticamente ni crean catálogos paralelos.

- [x] Revisado y aprobado por el propietario

## CLA-002 — Identidad estable, inmutable y nombres editables
Toda `Categoría` y `Subcategoría` posee una identidad única, estable e inmutable que nunca se reutiliza; el resto de atributos son modificables conforme a sus reglas funcionales. Las relaciones se establecen mediante identificadores, sin imponer formatos técnicos. Los nombres son editables, obligatorios y no actúan como clave identificativa; cambiar un nombre sin alterar su significado económico conserva intacta la identidad y todas sus relaciones.

- [x] Revisado y aprobado por el propietario

## CLA-003 — Jerarquía única de dos niveles y atributos de Categoría y Subcategoría
Cada `Subcategoría` pertenece exactamente a una `Categoría`. La pertenencia se establece por referencia única al padre inmediato; la `Categoría` de una `Subcategoría` se deriva automáticamente de esa relación sin duplicarse ni admitir edición independiente:
- **`Categoría`:** dispone únicamente de identidad (`CLA-002`), `Nombre` obligatorio y `Estado` (`Activa` o `Inactiva`). Cumple una función exclusivamente organizativa y no determina el tratamiento económico (`MOV-005`) ni la obligatoriedad de referencias (`REF-005`).
- **`Subcategoría`:** dispone de identidad (`CLA-002`), `Nombre` obligatorio, referencia única a su `Categoría` padre y `Estado` (`Activa` o `Inactiva`). Se favorecen nombres descriptivos con significado propio. Los nombres duplicados se advierten en todo el catálogo sin bloquear la operación.

- [x] Revisado y aprobado por el propietario

## CLA-004 — Carácter organizativo, reorganización y conservación histórica
La clasificación es exclusivamente organizativa y el catálogo no mantiene versionado histórico ni fotografías de nombres ni jerarquías:
- Renombrar una `Categoría` o `Subcategoría` sin cambiar su significado económico conserva su identidad y relaciones (`CLA-002`), reflejándose el nombre vigente en vivo en consultas e informes sin alterar los hechos registrados ni afectar a la validación de ciclos.
- Reorganizar una `Subcategoría` moviéndola a otra `Categoría` activa conserva su identidad y reclasifica en vivo los resultados históricos en consultas e informes, sin modificar los hechos registrados ni afectar a la validación de ciclos.
- Desactivar elementos del catálogo (`CLA-005`) tampoco afecta a la validación de ciclos.
- Ninguna de estas operaciones organizativas (renombrar, mover o desactivar) genera advertencias de revalidación ni marcado `Pendiente de revisión` sobre ciclos validados.
- Por el contrario, cambiar la `Subcategoría` imputada a un `Movimiento` concreto sí constituye una corrección del movimiento sujeta a las reglas de Movimientos (`MOV-009`) y Ciclos (`CIC-008`..`CIC-012`, `CIC-022`).
- Cuando cambia el significado económico de una `Subcategoría`, se crea una nueva `Subcategoría` (y la `Categoría` necesaria) y se desactiva la anterior cuando proceda (`CLA-005`).

- [x] Revisado y aprobado por el propietario

## CLA-005 — Ciclo de vida sin eliminación ni fusión
Las `Categoría`s y `Subcategoría`s nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`) y reactivación (`Activa`):
- La desactivación se bloquea si existen descendientes activos (debe desactivarse de abajo arriba, sin cascadas ocultas) o dependencias activas en otros dominios que quedarían inoperables.
- Un elemento inactivo permanece consultable en el histórico y en los informes correspondientes al uso existente, pero queda excluido de nuevas selecciones y de nuevas relaciones `Categoría` → `Subcategoría`.
- La creación o reactivación bajo un padre inactivo queda bloqueada, y reactivar un padre nunca reactiva automáticamente a sus descendientes.
- Editar el nombre de un elemento cuyo padre esté inactivo no obliga a sustituir dicho padre.

- [x] Revisado y aprobado por el propietario

## CLA-006 — Rechazo íntegro de clasificaciones inválidas o incompletas
Se rechaza de forma íntegra y sin efectos parciales cualquier operación sobre el catálogo de clasificación con datos estructuralmente inválidos o incompletos, incluyendo nombres vacíos, padres inexistentes o valores ajenos a los dominios vigentes. Los nombres duplicados advierten sin bloquear.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### CLA-004 — Atributos propios de Categoría
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `CLA-004` integrado en el requisito de jerarquía única y atributos.
- **Sustituto:** `CLA-003`.

### CLA-005 — Atributos propios y unicidad advertida de Subcategoría
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `CLA-005` integrado en el requisito de jerarquía única y atributos.
- **Sustituto:** `CLA-003`.

### CLA-008 — Conservación histórica ante renombrados y cambios estructurales
- **Motivo:** Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `CLA-008` integrado en el requisito de carácter organizativo, reorganización y conservación histórica, retirando la remisión a Ciclos al declararse la clasificación exclusivamente organizativa.
- **Sustituto:** `CLA-004`.

### CLA-011 — Efecto de la clasificación en agregados e informes
- **Motivo:** Decisión del propietario, revisión de Clasificación, 2026-12-09: eliminados los métodos de cálculo configurables por `Categoría`; las reglas económicas y de agregación residen en Movimientos, Gastos, Informes y las áreas correspondientes.
- **Sustituto:** `MOV-005`, `GAS-002`, `INF-002`.

### CLA-012 — Herencia de exigencia de Referencia
- **Motivo:** Decisión del propietario, revisión de Clasificación, 2026-12-09: eliminada la obligatoriedad de referencias determinada por `Categoría`; la exigencia de referencia reside en `REF`.
- **Sustituto:** `REF-005`.

### CLA-014 — Preservación de ausencias históricas
- **Motivo:** Decisión del propietario, revisión de Clasificación, 2026-12-09: retirado sin sustituto al desaparecer los atributos cuya ausencia regulaba.
- **Sustituto:** —
