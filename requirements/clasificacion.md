# Clasificación (`CLA`)

Requisitos funcionales y reglas financieras vigentes del área de Clasificación, incluida la jerarquía `Categoría` → `Subcategoría` y el tercer nivel opcional condicionado `Detalle` (`CLA-007`).

---

## CLA-001 — Propósito y alcance de la clasificación
La clasificación responde exclusivamente a en qué se gasta el dinero y estructura los gastos (ordinarios —incluidas compras propias, compras de terceros con `Pagado por` e hijos de `Split`— y `Amortización extraordinaria`, `MOV-006`, `GAS-001`, `DEU-006`), junto con las operaciones derivadas de ellos (`Aportación a gasto`, `Devolución de gasto` y `Reembolso a participante`), mediante una jerarquía de dos niveles obligatorios (`Categoría` → `Subcategoría`) y un tercer nivel opcional condicionado por `Categoría` (`Detalle`, `CLA-007`). La `Subcategoría` es la unidad de imputación clasificatoria obligatoria de todo `Gasto` —incluida la `Amortización extraordinaria`— (el padre `Split` no lleva clasificación directa) y la `Categoría` organiza y agrupa. Al imputar un `Gasto` se navega por `Categoría` y `Subcategoría` (y `Detalle` si la `Categoría` lo requiere, `CLA-007`); el `Gasto` referencia únicamente a la `Subcategoría` (y al `Detalle` cuando proceda), mientras que los `Gasto`s vinculados a un `Agrupador` y las operaciones derivadas (`Aportación a gasto`, `Devolución de gasto`, `Reembolso a participante`) derivan su clasificación y `Detalle` del `Agrupador` o del `Gasto` original sin duplicar el dato. No se crea una clasificación específica para gastos compartidos ni un dominio paralelo de vehículos o similares. Los `Ingreso`s, las `Transferencia`s restantes (`Transferencia` ordinaria y `Devolución de préstamo`) y las operaciones de inversión (`Inversión` y `Recuperación de inversión`, `INV-001`) carecen de clasificación económica. La `Partida` es independiente de la clasificación y del `Detalle` (`PLA-001`, `CLA-007`). El texto libre y los nombres de las entidades nunca clasifican automáticamente.

## CLA-002 — Identidad estable, inmutable y nombres editables
Toda `Categoría`, `Subcategoría` y `Detalle` (`CLA-007`) posee una identidad única, estable e inmutable que nunca se reutiliza; el resto de atributos son modificables conforme a sus reglas funcionales. Las relaciones se establecen mediante identificadores, sin imponer formatos técnicos. Los nombres son editables, obligatorios y no actúan como clave identificativa; cambiar un nombre sin alterar su significado económico conserva intacta la identidad y todas sus relaciones.

## CLA-003 — Jerarquía y atributos de `Categoría`, `Subcategoría` y `Detalle`
Cada `Subcategoría` y cada `Detalle` (`CLA-007`) pertenecen exactamente a una `Categoría` padre inmediata, derivada automáticamente por referencia única sin duplicarse ni admitir edición independiente:
- **`Categoría`:** identidad (`CLA-002`), `Nombre` obligatorio, `Estado` (`Activa` o `Inactiva`), indicador booleano `Requiere Detalle` (por defecto `No`) y `Etiqueta de Detalle` visible configurable (obligatoria y no vacía cuando `Requiere Detalle = Sí`; no aplicable cuando `No`, `CLA-007`). Cumple una función exclusivamente organizativa y nunca determina el tratamiento económico (`MOV-005`) ni la pertenencia a `Agrupador` (`MOV-006`, `MOV-017`).
- **`Subcategoría`:** identidad (`CLA-002`), `Nombre` obligatorio, referencia única a su `Categoría` padre y `Estado` (`Activa` o `Inactiva`). Los nombres duplicados se advierten en todo el catálogo sin bloquear la operación.
- **`Detalle` (`CLA-007`):** identidad (`CLA-002`), `Nombre` obligatorio único dentro de su `Categoría`, referencia única a su `Categoría` padre y `Estado` (`Activo` o `Inactivo`).

## CLA-004 — Carácter organizativo, reorganización y conservación histórica
La clasificación es exclusivamente organizativa y el catálogo no mantiene versionado histórico ni fotografías de nombres ni jerarquías:
- Renombrar una `Categoría`, `Subcategoría` o `Detalle`, o editar la `Etiqueta de Detalle` de una `Categoría` (`CLA-007`), conserva identidad y relaciones (`CLA-002`), reflejándose en vivo en consultas e informes sin alterar los hechos registrados ni afectar a la validación de ciclos (`CIC-011`).
- Reorganizar una `Subcategoría` moviéndola a otra `Categoría` `Activa` conserva su identidad y reclasifica en vivo los resultados históricos **únicamente si no deja movimientos (`Activo` o `Anulado`) ni `Agrupador`es con `Detalle`s incompatibles** conforme a `CLA-007`; cuando cumpla esta condición, no altera la validación de ciclos (`CIC-011`). En caso contrario se rechaza íntegramente (`CLA-006`).
- Desactivar elementos del catálogo (`CLA-005`) tampoco afecta a la validación de ciclos (`CIC-011`).
- Ninguna de estas operaciones organizativas válidas genera advertencias de revalidación ni marcado `Pendiente de revisión` sobre ciclos validados.
- Por el contrario, cambiar la `Subcategoría` o el `Detalle` imputado a un `Movimiento` concreto sí constituye una corrección sujeta a `MOV-009` y `CIC-008`..`CIC-012`, `CIC-022`.
- Cuando cambia el significado económico de una `Subcategoría`, se crea una nueva y se desactiva la anterior cuando proceda (`CLA-005`).

## CLA-005 — Ciclo de vida sin eliminación ni fusión
Las `Categoría`s, `Subcategoría`s y `Detalle`s (`CLA-007`) nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`/`Inactivo`) y reactivación (`Activa`/`Activo`):
- La desactivación se bloquea si existen descendientes activos (una `Categoría` no puede desactivarse mientras conserve `Subcategoría`s **o** `Detalle`s activos; de abajo arriba, sin cascadas ocultas) o dependencias activas en otros dominios que quedarían inoperables.
- Un elemento inactivo permanece consultable en el histórico y en los informes del uso existente (y puede conservarse en correcciones según `MOV-009`), pero queda excluido de nuevas selecciones y de nuevas relaciones bajo esa `Categoría`.
- La creación o reactivación bajo una `Categoría` inactiva queda bloqueada, y reactivar una `Categoría` nunca reactiva automáticamente sus `Subcategoría`s ni sus `Detalle`s.
- Editar el nombre de un elemento cuya `Categoría` esté inactiva no obliga a sustituirla.

## CLA-006 — Rechazo íntegro de clasificaciones inválidas o incompletas
Se rechaza de forma íntegra y sin efectos parciales cualquier operación sobre el catálogo de clasificación con datos estructuralmente inválidos o incompletos: nombres vacíos, padres inexistentes o inactivos (salvo editar el nombre de un elemento existente cuya `Categoría` esté inactiva, `CLA-005`), `Etiqueta de Detalle` vacía cuando `Requiere Detalle = Sí`, nombres de `Detalle` duplicados dentro de la misma `Categoría` (`CLA-007`), cambio de `Requiere Detalle` con movimientos o `Agrupador`es existentes bajo esa `Categoría` (`CLA-007`), reorganizaciones de `Subcategoría` que dejen movimientos históricos o `Agrupador`es con `Detalle`s incompatibles (`CLA-004`, `CLA-007`), o valores ajenos a los dominios vigentes. Los nombres duplicados de `Subcategoría` advierten sin bloquear (`CLA-003`).

## CLA-007 — `Detalle` condicionado por `Categoría`
> *Nota de trazabilidad no normativa: el código `CLA-007` figura como etiqueta histórica pre-`#38` retirada en [`planificacion.md`](planificacion.md) (sustituida por `PLA-004`). Conforme a [`README.md`](README.md), ambos espacios son distintos; este requisito es el único `CLA-007` vigente.*

Una `Categoría` puede habilitar opcionalmente una lista cerrada de valores llamada **`Detalle`**, reutilizable transversalmente entre todas las `Subcategoría`s de esa `Categoría` (ejemplo sintético: `Categoría` «Vehículos» con `Etiqueta de Detalle` = «Vehículo» y valores «Vehículo A», «Vehículo B» compartidos entre «Gasolina», «Seguro», «Mantenimiento» e «ITV», sin duplicar listas ni crear un dominio específico):
- **Configuración en la `Categoría`:** `Requiere Detalle` (`No` por defecto) y `Etiqueta de Detalle` visible configurable (obligatoria y no vacía si `Requiere Detalle = Sí`; no aplicable si `No`). Una vez exista **cualquier** `Movimiento` (`Activo` o `Anulado`) o `Agrupador` (`Abierto`, `Cerrado` o `Anulado`) bajo alguna `Subcategoría` de esa `Categoría`, queda **bloqueado** cambiar `Requiere Detalle` (`No -> Sí` o `Sí -> No`, `CLA-006`).
- **Identidad, unicidad y ciclo de vida:** cada `Detalle` pertenece exclusivamente a una `Categoría` y posee identidad estable (`CLA-002`), `Estado` (`Activo` por defecto o `Inactivo`, `CLA-005`) y `Nombre` obligatorio y editable, **único dentro de su `Categoría` ignorando diferencias de mayúsculas y espacios exteriores** (criterio consistente con `CUE-004`), incluidos los `Detalle`s `Inactivo`s. El mismo `Nombre` en `Categoría`s distintas sí está permitido. Los duplicados dentro de la misma `Categoría` se rechazan de forma íntegra (`CLA-006`).
- **Obligatoriedad y cardinalidad:** si la `Categoría` de la `Subcategoría` seleccionada tiene `Requiere Detalle = Sí`, es obligatorio seleccionar exactamente **un** `Detalle` `Activo` de esa misma `Categoría` (máximo uno; nunca opcional ni multivalor); si `Requiere Detalle = No`, el campo no aparece ni se admite su valor.
- **Sin alta contextual desde el formulario de gasto:** los `Detalle`s se crean y gestionan exclusivamente desde el espacio de Clasificación (`CLA`), nunca de forma contextual desde el formulario de registro de gasto.
- **Herencia e independencia de `Partida`:** los hijos de un `Split` pueden llevar `Detalle`s distintos (según su propia `Subcategoría` o su propio `Agrupador`); todo `Gasto` vinculado a un `Agrupador` y toda `Devolución de gasto`, `Aportación a gasto` o `Reembolso a participante` heredan automáticamente el `Detalle` de su `Agrupador` o `Gasto` original sin duplicar el dato ni admitir edición independiente. `Detalle` y `Partida` (`PLA-001`) son completamente independientes.
- **Bloqueo de reorganización incompatible (`CLA-004`):** mover una `Subcategoría` de una `Categoría A` a otra `Categoría B` (`Activa`) se **rechaza de forma íntegra** (`CLA-006`) cuando exista algún `Movimiento` (`Activo` o `Anulado`) o `Agrupador` (`Abierto`, `Cerrado` o `Anulado`) imputado a esa `Subcategoría` y **cualquiera** de las dos `Categoría`s (`A` o `B`) tenga `Requiere Detalle = Sí`:
  - `A = Sí → B = No` con historial: incompatible (`Detalle` presente donde no se admite) → **Bloqueado**.
  - `A = No → B = Sí` con historial: incompatible (`Detalle` ausente donde es obligatorio) → **Bloqueado**.
  - `A = Sí → B = Sí` con historial: incompatible (los `Detalle`s existentes pertenecen a `A`, no a `B`) → **Bloqueado**.
  - `A = No → B = No` con o sin historial: compatible → **Permitido**.
  - Cualquier `A → B` sin movimientos ni `Agrupador`es asociados: compatible → **Permitido**.
- **Consulta de uso:** permite consultar los `Movimiento`s vinculados a un `Detalle` a través de las `Subcategoría`s de su `Categoría` (incluidos `Activo`s y `Anulado`s —y `Pendiente`s cuando aplique—), sin sumar importes de tipos de movimiento distintos en un mismo total.

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes. Esta sección no es normativa y esos IDs no se reutilizan.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `CLA-004` | Atributos propios de Categoría | Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `CLA-004` integrado en el requisito de jerarquía única y atributos. | `CLA-003`. |
| `CLA-005` | Atributos propios y unicidad advertida de Subcategoría | Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `CLA-005` integrado en el requisito de jerarquía única y atributos. | `CLA-003`. |
| `CLA-008` | Conservación histórica ante renombrados y cambios estructurales | Consolidación normativa del catálogo (`2026-12-14`, #38): ID original `CLA-008` integrado en el requisito de carácter organizativo, reorganización y conservación histórica, retirando la remisión a Ciclos al declararse la clasificación exclusivamente organizativa. | `CLA-004`. |
| `CLA-011` | Efecto de la clasificación en agregados e informes | Decisión del propietario, revisión de Clasificación, 2026-12-09: eliminados los métodos de cálculo configurables por `Categoría`; las reglas económicas y de agregación residen en Movimientos, Gastos, Informes y las áreas correspondientes. | `MOV-005`, `GAS-002`, `INF-002`. |
| `CLA-012` | Herencia de exigencia de Referencia | Decisión del propietario, revisión de Clasificación, 2026-12-09: eliminada la obligatoriedad de referencias determinada por `Categoría`; la exigencia de referencia reside en `REF`. | `REF-005`. |
| `CLA-014` | Preservación de ausencias históricas | Decisión del propietario, revisión de Clasificación, 2026-12-09: retirado sin sustituto al desaparecer los atributos cuya ausencia regulaba. | — |
