# Clasificación (`CLA`)

Requisitos funcionales y reglas financieras vigentes del área de Clasificación.

---

## CLA-001 — Propósito y alcance de la clasificación
La clasificación estructura los hechos económicos (ingresos, gastos y amortizaciones) mediante una jerarquía única de tres niveles (`Categoría` → `Subcategoría` → `Partida`). La `Partida` es la unidad de imputación económica y los niveles superiores organizan y agrupan. Al imputar un hecho económico se puede navegar por cualquiera de los tres niveles, filtrando los inferiores y completando automáticamente los superiores; el hecho referencia únicamente a la `Partida`. El texto libre y los nombres de las entidades nunca clasifican automáticamente ni crean catálogos paralelos.

- [x] Revisado y aprobado por el propietario

## CLA-002 — Identidad estable, inmutable y nombres editables
Toda `Categoría`, `Subcategoría` y `Partida` posee una identidad única, estable e inmutable que nunca se reutiliza; el resto de atributos son modificables conforme a sus reglas funcionales. Las relaciones se establecen mediante identificadores, sin imponer formatos técnicos. Los nombres son editables, obligatorios y no actúan como clave identificativa; cambiar un nombre sin alterar su significado económico conserva intacta la identidad y todas sus relaciones.

- [x] Revisado y aprobado por el propietario

## CLA-003 — Jerarquía única de tres niveles
Cada `Subcategoría` pertenece exactamente a una `Categoría` y cada `Partida` pertenece exactamente a una `Subcategoría`. La pertenencia se establece por referencia única al padre inmediato; la `Categoría` de una `Partida` y sus atributos superiores se derivan automáticamente de esa cadena sin duplicarse ni admitir edición independiente.

- [x] Revisado y aprobado por el propietario

## CLA-004 — Atributos propios de Categoría
Cada `Categoría` dispone únicamente de identidad, `Nombre` obligatorio y `Estado` (`Activa` o `Inactiva`). La `Categoría` cumple una función organizativa y no determina el tratamiento económico ni la obligatoriedad de referencias.

- [x] Revisado y aprobado por el propietario

## CLA-005 — Atributos propios y unicidad advertida de Subcategoría
Cada `Subcategoría` dispone de identidad, `Nombre` obligatorio, referencia única a su `Categoría` padre y `Estado` (`Activa` o `Inactiva`). Se favorecen nombres descriptivos con significado propio. Los nombres duplicados se advierten en todo el catálogo sin bloquear la operación.

- [x] Revisado y aprobado por el propietario

## CLA-006 — Atributos propios de Partida y modelo D′
Cada `Partida` dispone de identidad, `Nombre` obligatorio, referencia única a su `Subcategoría` padre y `Estado` (`Activa` o `Inactiva`). Este requisito fija la semántica general del modelo **D′** como maestro único de `Partida`s y Presupuestos con tres comportamientos posibles, cuya relación `Padre`–`Hija` es independiente de la jerarquía `Categoría` → `Subcategoría` → `Partida`, mientras que Planificación (`PLA`) desarrolla sus reglas operativas:
- `Single`: recibe financiación y admite consumo directo.
- `Padre`: recibe financiación y agrega el consumo de sus hijas, sin consumo directo.
- `Hija`: consume los recursos de su `Padre` mediante los movimientos imputados, sin financiación directa.

Las reglas de vinculación con Deudas se definen en el área de Deudas (`DEU`).

- [x] Revisado y aprobado por el propietario

## CLA-007 — Separación de planificación y cálculo del consumo
Planificación (`PLA`) desarrolla las reglas operativas y atributos de financiación, consumo y planificación de las `Partida`s, sin duplicar el maestro de `Partida`s. El consumo es siempre calculado a partir de los hechos imputados, nunca introducido manualmente, y no se contabiliza dos veces.

- [x] Revisado y aprobado por el propietario

## CLA-008 — Conservación histórica ante renombrados y cambios estructurales
El catálogo no mantiene versionado general ni fotografías históricas de nombres. Al renombrar una entidad de clasificación sin cambiar su significado económico, los informes y consultas en vivo reflejan el nombre vigente sin alterar el estado de validación de los ciclos. Cuando se modifica la jerarquía o la configuración de un elemento ya utilizado, la nueva definición reclasifica y recalcula en vivo los resultados históricos sin modificar los hechos registrados, rigiéndose por las reglas de Ciclos (`CIC-007`..`CIC-010`) cuando exista impacto financiero.

- [x] Revisado y aprobado por el propietario

## CLA-009 — Reorganización frente a cambio de significado económico
Reorganizar una entidad dentro de la jerarquía conserva su identidad y reclasifica el histórico en vivo; cuando cambia el significado económico de una `Partida`, se crea una nueva `Partida` (y los padres necesarios) y se desactiva la anterior cuando proceda. Las reglas de vinculación con Deudas se definen en el área de Deudas (`DEU`).

- [x] Revisado y aprobado por el propietario

## CLA-010 — Ciclo de vida sin eliminación ni fusión
Las `Categoría`s, `Subcategoría`s y `Partida`s nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`) y reactivación (`Activa`):
- La desactivación se bloquea si existen descendientes activos (debe desactivarse de abajo arriba, sin cascadas ocultas) o dependencias activas en otros dominios que quedarían inoperables.
- Un elemento inactivo permanece consultable en el histórico y en los informes correspondientes al uso existente, pero queda excluido de nuevas selecciones y de nuevas relaciones padre-hijo.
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
