# Dominio: Clasificación

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Requisitos cubiertos:** `CLA-001`..`CLA-007` (`7` requisitos vigentes).

## Propósito

Estructurar de forma exclusivamente organizativa la clasificación del gasto mediante la jerarquía `Categoría` → `Subcategoría` y el tercer nivel opcional condicionado por `Categoría` (`Detalle`), gestionar su reorganización en vivo y su ciclo de vida sin borrado ni fusión, y proveer la consulta de uso de `Detalle` sin realizar cálculos financieros ni afectar a la validación de ciclos.

## Entidades y conceptos del dominio

- **`Categoría`:** entidad organizativa de agrupación con identidad estable, `Nombre` obligatorio editable, `Estado` (`Activa` / `Inactiva`), indicador `Requiere Detalle` y `Etiqueta de Detalle` visible configurable (`CLA-002`, `CLA-003`, `CLA-007`).
- **`Subcategoría`:** unidad de imputación clasificatoria obligatoria del gasto con identidad estable, `Nombre` obligatorio editable, referencia única a su `Categoría` padre y `Estado` (`Activa` / `Inactiva`) (`CLA-001`..`CLA-003`).
- **`Detalle`:** tercer nivel opcional condicionado por `Categoría`, con identidad estable, `Nombre` obligatorio único dentro de su `Categoría`, referencia única a su `Categoría` padre y `Estado` (`Activo` / `Inactivo`) (`CLA-002`, `CLA-003`, `CLA-007`).
- **Relación de clasificación:** jerarquía única `Categoría` → `Subcategoría` (con `Detalle` transversal reutilizable entre las `Subcategoría`s de su `Categoría` cuando `Requiere Detalle = Sí`), exclusivamente organizativa (`CLA-001`, `CLA-003`, `CLA-004`, `CLA-007`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/clasificacion.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Classification.Create` | Crear Categoría o Subcategoría | Alta de `Categoría` (con configuración inicial de `Detalle`) o `Subcategoría` | `CLA-001`..`CLA-003`, `CLA-005`..`CLA-007` |
| `Classification.Rename` | Renombrar elemento | Actualización de `Nombre` o `Etiqueta de Detalle` conservando identidad e histórico | `CLA-002`..`CLA-007` |
| `Classification.ChangeParent` | Reorganizar Subcategoría | Cambio de `Categoría` padre en vivo previa validación de compatibilidad con `Detalle` | `CLA-003`..`CLA-007` |
| `Classification.SetStatus` | Gestionar estado | Activar o desactivar `Categoría`, `Subcategoría` o `Detalle` sin borrado ni fusión | `CLA-004`..`CLA-007` |
| `Classification.GetHierarchy` | Consultar jerarquía | Consulta de la jerarquía, estados y configuración de `Detalle` vigentes | `CLA-001`..`CLA-005`, `CLA-007` |
| `Classification.ManageDetails` | Gestionar `Detalle` | Conmutación de `Requiere Detalle`, alta de `Detalle` y consulta de uso por `Detalle` | `CLA-002`, `CLA-003`, `CLA-005`..`CLA-007` |

### `Classification.Create`

- **ID semántico estable y propósito:** `Classification.Create` — Dar de alta una `Categoría` (con su configuración inicial `Requiere Detalle` y `Etiqueta de Detalle`) o una `Subcategoría` bajo una `Categoría` `Activa` (`CLA-001`..`CLA-003`, `CLA-007`).
- **Entradas y resultado:** Recibe el tipo de elemento (`Categoría` o `Subcategoría`), su `Nombre`, la configuración inicial de `Detalle` si es `Categoría` o la `Categoría` padre si es `Subcategoría`; devuelve el elemento creado con identidad estable en estado activo (con advertencia no bloqueante ante nombre duplicado de `Subcategoría` si procede) o rechazo íntegro (`CLA-002`, `CLA-003`, `CLA-006`, `CLA-007`).
- **Validaciones locales:** Identidad estable (`CLA-002`), obligatoriedad de `Nombre` y advertencia no bloqueante por duplicado en `Subcategoría` (`CLA-003`, `CLA-006`), existencia y estado `Activa` de la `Categoría` padre (`CLA-003`, `CLA-005`, `CLA-006`), consistencia entre `Requiere Detalle` y `Etiqueta de Detalle` (`CLA-003`, `CLA-006`, `CLA-007`) y rechazo íntegro ante invalidez (`CLA-006`).
- **Dependencias de otros dominios:** Ninguna (no consume datos externos ni afecta a `CIC-011`).
- **Requisitos asociados:** `CLA-001`..`CLA-003`, `CLA-005`..`CLA-007`.

### `Classification.Rename`

- **ID semántico estable y propósito:** `Classification.Rename` — Actualizar el `Nombre` de una `Categoría`, `Subcategoría` o `Detalle`, o la `Etiqueta de Detalle` de una `Categoría`, preservando identidad e histórico sin alterar la validación de ciclos (`CLA-002`..`CLA-004`, `CLA-007`).
- **Entradas y resultado:** Recibe el identificador y tipo del elemento, el nuevo `Nombre` y/o la nueva `Etiqueta de Detalle` (cuando proceda); devuelve el elemento actualizado (con advertencia no bloqueante ante duplicado en `Subcategoría` si procede) o rechazo íntegro (`CLA-002`..`CLA-004`, `CLA-006`, `CLA-007`).
- **Validaciones locales:** Existencia del elemento (`CLA-002`), obligatoriedad de `Nombre` y permiso de edición aunque la `Categoría` padre esté inactiva (`CLA-005`, `CLA-006`), unicidad estricta de `Nombre` de `Detalle` dentro de su `Categoría` incluidos inactivos (`CLA-003`, `CLA-006`, `CLA-007`), advertencia no bloqueante de duplicado en `Subcategoría` (`CLA-003`, `CLA-006`), exigencia de `Etiqueta de Detalle` cuando `Requiere Detalle = Sí` (`CLA-003`, `CLA-006`, `CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** Ninguna (operación exclusivamente organizativa; no marca ciclos validados según `CIC-011`).
- **Requisitos asociados:** `CLA-002`..`CLA-007`.

### `Classification.ChangeParent`

- **ID semántico estable y propósito:** `Classification.ChangeParent` — Reorganizar en vivo una `Subcategoría` moviéndola a otra `Categoría` `Activa`, preservando su identidad y bloqueando reorganizaciones incompatibles con `Detalle` (`CLA-003`, `CLA-004`, `CLA-006`, `CLA-007`).
- **Entradas y resultado:** Recibe el identificador de la `Subcategoría` y el de la `Categoría` destino; devuelve la `Subcategoría` reorganizada conservando identidad e histórico, o rechazo íntegro (`CLA-003`, `CLA-004`, `CLA-006`, `CLA-007`).
- **Validaciones locales:** Existencia de `Subcategoría` y `Categoría` destino, estado `Activa` de la `Categoría` destino (`CLA-003`, `CLA-005`, `CLA-006`), evaluación de `Requiere Detalle` en origen y destino (`CLA-004`, `CLA-007`) y rechazo íntegro ante incompatibilidad (`CLA-006`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-008`, `MOV-013`, `MOV-014`, `MOV-017`) para verificar ausencia de movimientos (`Activo` o `Anulado`) y `Agrupador`es (`Abierto`, `Cerrado` o `Anulado`) imputados a la `Subcategoría` cuando cualquiera de las `Categoría`s implicadas tenga `Requiere Detalle = Sí` (`CLA-004`, `CLA-006`, `CLA-007`). *(No marca ciclos validados según `CIC-011`.)*
- **Requisitos asociados:** `CLA-003`..`CLA-007`.

### `Classification.SetStatus`

- **ID semántico estable y propósito:** `Classification.SetStatus` — Activar o desactivar una `Categoría`, `Subcategoría` o `Detalle` conforme al ciclo de vida sin borrado físico ni fusión (`CLA-005`, `CLA-007`).
- **Entradas y resultado:** Recibe el identificador y tipo del elemento y el estado destino (`Activa`/`Inactiva` o `Activo`/`Inactivo`); devuelve el elemento con estado actualizado o rechazo íntegro (`CLA-005`, `CLA-006`).
- **Validaciones locales:** Existencia del elemento (`CLA-002`), ciclo de vida sin borrado ni fusión (`CLA-005`), bloqueo de desactivación de `Categoría` con `Subcategoría`s o `Detalle`s activos sin cascadas ocultas (`CLA-005`, `CLA-007`), bloqueo de reactivación bajo `Categoría` inactiva sin reactivación automática de descendientes (`CLA-005`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-013`, `MOV-017`), **Gastos** (`GAS`, `GAS-001`, `GAS-003`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-004`) y **Préstamos y Deudas** (`DEU`, `DEU-005`, `DEU-006`, `DEU-008`) para verificar ausencia de dependencias activas que quedarían inoperables al desactivar (`CLA-005`). *(No marca ciclos validados según `CIC-011`.)*
- **Requisitos asociados:** `CLA-004`..`CLA-007`.

### `Classification.GetHierarchy`

- **ID semántico estable y propósito:** `Classification.GetHierarchy` — Consultar la jerarquía organizativa vigente (`Categoría` → `Subcategoría` y `Detalle`s configurados), su estado y la configuración de `Detalle` por `Categoría`, sin calcular importes (`CLA-001`, `CLA-003`..`CLA-005`, `CLA-007`).
- **Entradas y resultado:** Recibe filtros opcionales (inclusión de inactivos, identificador de `Categoría` o `Subcategoría`); devuelve la jerarquía con identidades estables, nombres, estados, `Requiere Detalle`, `Etiqueta de Detalle` y `Detalle`s asociados, o error explícito (`CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`).
- **Validaciones locales:** Existencia del identificador consultado si se informa (`CLA-002`), derivación automática de la `Categoría` padre desde `Subcategoría` o `Detalle` (`CLA-003`) y tratamiento de elementos inactivos frente a nuevas selecciones (`CLA-005`).
- **Dependencias de otros dominios:** Ninguna. *Invocada por:* **Movimientos** (`MOV`, `MOV-003`, `MOV-009`, `MOV-017`), **Gastos** (`GAS`, `GAS-001`, `GAS-002`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`), **Préstamos y Deudas** (`DEU`, `DEU-005`, `DEU-006`, `DEU-012`) e **Informes** (`INF`, `INF-002`, `INF-003`, `INF-014`).
- **Requisitos asociados:** `CLA-001`..`CLA-005`, `CLA-007`.

### `Classification.ManageDetails`

- **ID semántico estable y propósito:** `Classification.ManageDetails` — Gestionar desde el espacio propio de `CLA` la configuración `Requiere Detalle` de una `Categoría`, el alta de valores de `Detalle` y la consulta de uso de un `Detalle` a través de las `Subcategoría`s de su `Categoría` (`CLA-002`, `CLA-003`, `CLA-005`..`CLA-007`).
- **Entradas y resultado:** Recibe la operación (conmutación de `Requiere Detalle`, alta de `Detalle` o consulta de uso) junto con el identificador de `Categoría` o `Detalle` y los datos aplicables; devuelve la configuración actualizada, el `Detalle` creado con identidad estable o los movimientos vinculados sin sumar tipos distintos, o rechazo íntegro (`CLA-002`, `CLA-003`, `CLA-005`..`CLA-007`).
- **Validaciones locales:** Existencia y estado `Activa` de la `Categoría` en el alta de `Detalle` (`CLA-005`, `CLA-006`), exigencia de `Etiqueta de Detalle` cuando `Requiere Detalle = Sí` (`CLA-003`, `CLA-006`, `CLA-007`), unicidad estricta de `Nombre` dentro de su `Categoría` incluidos inactivos (`CLA-003`, `CLA-006`, `CLA-007`), prohibición de alta contextual desde el registro de gasto (`CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-008`, `MOV-012`, `MOV-013`, `MOV-017`) para verificar ausencia de movimientos o `Agrupador`es bajo la `Categoría` antes de cambiar `Requiere Detalle`, y para resolver la consulta de uso de un `Detalle` sin sumar importes de tipos distintos (`CLA-006`, `CLA-007`). *Reutilización interna:* `Classification.Rename` (renombrado y edición de `Etiqueta de Detalle`) y `Classification.SetStatus` (desactivación/reactivación de `Detalle`).
- **Requisitos asociados:** `CLA-002`, `CLA-003`, `CLA-005`..`CLA-007`.

## Propiedad de cálculos

- Clasificación es exclusivamente organizativa y no calcula importes ni agregaciones (`CLA-004`).
- No calcula el gasto neto por clasificación: `GAS` (`GAS-002`).
- No calcula agregaciones ni informes por clasificación o `Detalle`: `INF` (`INF-002`, `INF-003`, `INF-014`).

## Relaciones con otros dominios

- **Movimientos (`MOV`):** `Subcategoría` y `Detalle` obligatorio cuando proceda en `Gasto` y `Agrupador`, derivación de `Categoría` sin duplicación, herencia en operaciones asociadas y verificación de historial/uso para reorganizaciones, cambios de `Requiere Detalle` y consulta de uso de `Detalle` (`CLA-001`, `CLA-003`, `CLA-004`, `CLA-007`, `MOV-003`, `MOV-009`, `MOV-017`).
- **Gastos (`GAS`):** consumo de la jerarquía y `Detalle` en el gasto neto y derivación automática en `Devolución de gasto` (`CLA-001`, `CLA-004`, `CLA-007`, `GAS-001`..`GAS-003`).
- **Gastos compartidos (`GAS-CMP`):** herencia de clasificación y `Detalle` desde el `Agrupador Compartido` o `Gasto` original (`CLA-001`, `CLA-007`, `GAS-CMP-001`, `GAS-CMP-004`).
- **Préstamos y Deudas (`DEU`):** uso de clasificación en cuotas ordinarias y `Amortización extraordinaria`, y derivación en `Aportación a gasto` y `Reembolso a participante` (`CLA-001`, `CLA-007`, `DEU-005`, `DEU-006`, `DEU-008`, `DEU-012`).
- **Planificación (`PLA`):** independencia completa entre `Partida` presupuestaria y la clasificación/`Detalle` (`CLA-001`, `CLA-007`, `PLA-001`).
- **Ciclos (`CIC`):** las operaciones organizativas del catálogo no marcan ciclos validados ni entran en la ventana de modificación (`CLA-004`, `CLA-007`, `CIC-011`, `CIC-022`); cambiar la imputación de un movimiento concreto se rige por `MOV-009` y `CIC-008`..`CIC-012`, `CIC-022`.
- **Informes (`INF`):** consultas y agregaciones en vivo por `Categoría`, `Subcategoría` y `Detalle` (`CLA-001`, `CLA-004`, `CLA-007`, `INF-002`, `INF-003`, `INF-014`).

## Invariantes (por referencia)

- Alcance, identidad estable y jerarquía: `CLA-001`..`CLA-003`.
- Carácter organizativo, reorganización y conservación histórica: `CLA-004`.
- Ciclo de vida sin borrado ni fusión y rechazo íntegro: `CLA-005`, `CLA-006`.
- `Detalle` condicionado por `Categoría`: `CLA-007`.
