# Dominio: Clasificación

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Requisitos cubiertos:** `CLA-001`..`CLA-007` (`7` requisitos vigentes).

## Propósito

Estructurar de forma exclusivamente organizativa la clasificación del gasto mediante la jerarquía `Categoría` → `Subcategoría` y el tercer nivel opcional condicionado por `Categoría` (`Detalle`), gestionar su reorganización en vivo y su ciclo de vida sin borrado ni fusión, y proveer la consulta de uso de `Detalle` sin realizar cálculos financieros ni afectar a la validación de ciclos.

## Entidades y conceptos del dominio

- **`Categoría`:** entidad organizativa de agrupación con identidad estable, `Nombre` editable, `Estado` (`Activa` / `Inactiva`), indicador `Requiere Detalle` y `Etiqueta de Detalle` configurable (`CLA-002`, `CLA-003`, `CLA-007`).
- **`Subcategoría`:** unidad de imputación clasificatoria del gasto con identidad estable, `Nombre` editable, `Categoría` padre y `Estado` (`Activa` / `Inactiva`) (`CLA-001`..`CLA-003`).
- **`Detalle`:** tercer nivel opcional condicionado por `Categoría`, con identidad estable, `Nombre` único en su `Categoría`, `Categoría` padre y `Estado` (`Activo` / `Inactivo`) (`CLA-002`, `CLA-003`, `CLA-007`).
- **Relación de clasificación:** jerarquía exclusivamente organizativa `Categoría` → `Subcategoría` y `Detalle` transversal en su `Categoría` (`CLA-001`, `CLA-003`, `CLA-004`, `CLA-007`).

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

- **ID semántico estable y propósito:** `Classification.Create` — Dar de alta una `Categoría` (con su configuración de `Detalle`) o una `Subcategoría` (`CLA-001`..`CLA-003`, `CLA-007`).
- **Entradas y resultado:** Recibe el tipo de elemento, `Nombre` y la configuración o `Categoría` padre aplicable; devuelve el elemento creado con identidad estable (con advertencia aplicable si procede) o rechazo íntegro (`CLA-002`, `CLA-003`, `CLA-006`, `CLA-007`).
- **Validaciones locales:** Identidad estable (`CLA-002`), validez de `Nombre` (`CLA-003`, `CLA-006`), elegibilidad de `Categoría` padre (`CLA-003`, `CLA-005`, `CLA-006`), consistencia de configuración de `Detalle` (`CLA-003`, `CLA-006`, `CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** Ninguna (no afecta a `CIC-011`).
- **Requisitos asociados:** `CLA-001`..`CLA-003`, `CLA-005`..`CLA-007`.

### `Classification.Rename`

- **ID semántico estable y propósito:** `Classification.Rename` — Actualizar el `Nombre` o la `Etiqueta de Detalle` preservando identidad e histórico (`CLA-002`..`CLA-004`, `CLA-007`).
- **Entradas y resultado:** Recibe el identificador y tipo del elemento junto con el nuevo `Nombre` y/o `Etiqueta de Detalle`; devuelve el elemento actualizado (con advertencia aplicable si procede) o rechazo íntegro (`CLA-002`..`CLA-004`, `CLA-006`, `CLA-007`).
- **Validaciones locales:** Existencia del elemento (`CLA-002`), validez de `Nombre` y alcance de edición (`CLA-003`, `CLA-005`, `CLA-006`), unicidad de `Detalle` en su `Categoría` (`CLA-003`, `CLA-006`, `CLA-007`), consistencia de `Etiqueta de Detalle` (`CLA-003`, `CLA-006`, `CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** Ninguna (fuera de `CIC-011`).
- **Requisitos asociados:** `CLA-002`..`CLA-007`.

### `Classification.ChangeParent`

- **ID semántico estable y propósito:** `Classification.ChangeParent` — Reorganizar en vivo una `Subcategoría` bajo otra `Categoría` destino preservando identidad y compatibilidad con `Detalle` (`CLA-003`, `CLA-004`, `CLA-006`, `CLA-007`).
- **Entradas y resultado:** Recibe el identificador de la `Subcategoría` y de la `Categoría` destino; devuelve la `Subcategoría` reorganizada o rechazo íntegro (`CLA-003`, `CLA-004`, `CLA-006`, `CLA-007`).
- **Validaciones locales:** Existencia de `Subcategoría` y `Categoría` destino, elegibilidad de destino (`CLA-003`, `CLA-005`, `CLA-006`), compatibilidad de `Requiere Detalle` (`CLA-004`, `CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-008`, `MOV-013`, `MOV-014`, `MOV-017`) para verificar compatibilidad histórica de la `Subcategoría` en movimientos y `Agrupador`es cuando proceda (`CLA-004`, `CLA-006`, `CLA-007`). *(Fuera de `CIC-011`.)*
- **Requisitos asociados:** `CLA-003`..`CLA-007`.

### `Classification.SetStatus`

- **ID semántico estable y propósito:** `Classification.SetStatus` — Activar o desactivar una `Categoría`, `Subcategoría` o `Detalle` conforme al ciclo de vida sin borrado ni fusión (`CLA-005`, `CLA-007`).
- **Entradas y resultado:** Recibe el identificador y tipo del elemento y el estado destino; devuelve el elemento actualizado o rechazo íntegro (`CLA-005`, `CLA-006`).
- **Validaciones locales:** Existencia del elemento (`CLA-002`), reglas del ciclo de vida jerárquico sin borrado, fusión ni cascadas ocultas (`CLA-005`, `CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-013`, `MOV-017`), **Gastos** (`GAS`, `GAS-001`, `GAS-003`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-002`) y **Préstamos y Deudas** (`DEU`, `DEU-005`, `DEU-006`, `DEU-008`) para verificar dependencias activas (`CLA-005`). *(Fuera de `CIC-011`.)*
- **Requisitos asociados:** `CLA-004`..`CLA-007`.

### `Classification.GetHierarchy`

- **ID semántico estable y propósito:** `Classification.GetHierarchy` — Consultar la jerarquía organizativa vigente (`Categoría` → `Subcategoría` y `Detalle`s), sus estados y configuración sin calcular importes (`CLA-001`, `CLA-003`..`CLA-005`, `CLA-007`).
- **Entradas y resultado:** Recibe filtros opcionales; devuelve la jerarquía con identidades, estados y configuración de `Detalle`, o error explícito (`CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`).
- **Validaciones locales:** Existencia del identificador consultado (`CLA-002`), derivación de `Categoría` padre (`CLA-003`) y visibilidad de estados (`CLA-005`).
- **Dependencias de otros dominios:** Ninguna. *Invocada por:* **Movimientos** (`MOV`, `MOV-003`, `MOV-009`, `MOV-017`), **Gastos** (`GAS`, `GAS-001`, `GAS-002`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`), **Préstamos y Deudas** (`DEU`, `DEU-005`, `DEU-006`, `DEU-012`) e **Informes** (`INF`, `INF-002`, `INF-003`, `INF-013`).
- **Requisitos asociados:** `CLA-001`..`CLA-005`, `CLA-007`.

### `Classification.ManageDetails`

- **ID semántico estable y propósito:** `Classification.ManageDetails` — Gestionar la configuración `Requiere Detalle`, el alta de `Detalle`s y la consulta de uso por `Detalle` (`CLA-002`, `CLA-003`, `CLA-005`..`CLA-007`).
- **Entradas y resultado:** Recibe la operación y los datos de `Categoría` o `Detalle`; devuelve la configuración actualizada, el `Detalle` creado o la consulta de uso, o rechazo íntegro (`CLA-002`, `CLA-003`, `CLA-005`..`CLA-007`).
- **Validaciones locales:** Elegibilidad de `Categoría` (`CLA-005`, `CLA-006`), consistencia de `Etiqueta de Detalle` y unicidad de `Nombre` (`CLA-003`, `CLA-006`, `CLA-007`), perímetro de alta propio de `CLA` (`CLA-007`) y rechazo íntegro (`CLA-006`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-008`, `MOV-012`, `MOV-013`, `MOV-017`) para verificar compatibilidad histórica antes de cambiar `Requiere Detalle` y resolver la consulta de uso de un `Detalle` (`CLA-006`, `CLA-007`). *Reutilización interna:* `Classification.Rename` y `Classification.SetStatus`.
- **Requisitos asociados:** `CLA-002`, `CLA-003`, `CLA-005`..`CLA-007`.

## Propiedad de cálculos

- Clasificación es exclusivamente organizativa y no calcula importes ni agregaciones (`CLA-004`).
- No calcula el gasto neto por clasificación: `GAS` (`GAS-002`).
- No calcula agregaciones ni informes por clasificación o `Detalle`: `INF` (`INF-002`, `INF-003`, `INF-013`).

## Relaciones con otros dominios

- **Movimientos (`MOV`):** `Subcategoría` y `Detalle` obligatorio cuando proceda en `Gasto` y `Agrupador`, derivación de `Categoría` sin duplicación, herencia en operaciones asociadas y verificación de historial/uso para reorganizaciones, cambios de `Requiere Detalle` y consulta de uso de `Detalle` (`CLA-001`, `CLA-003`, `CLA-004`, `CLA-007`, `MOV-003`, `MOV-009`, `MOV-017`).
- **Gastos (`GAS`):** consumo de la jerarquía y `Detalle` en el gasto neto y derivación automática en `Devolución de gasto` (`CLA-001`, `CLA-004`, `CLA-007`, `GAS-001`..`GAS-003`).
- **Gastos compartidos (`GAS-CMP`):** herencia de clasificación y `Detalle` desde el `Agrupador Compartido` o `Gasto` original (`CLA-001`, `CLA-007`, `GAS-CMP-001`, `GAS-CMP-002`).
- **Préstamos y Deudas (`DEU`):** uso de clasificación en cuotas ordinarias y `Amortización extraordinaria`, y derivación en `Aportación a gasto` y `Reembolso a participante` (`CLA-001`, `CLA-007`, `DEU-005`, `DEU-006`, `DEU-008`, `DEU-012`).
- **Planificación (`PLA`):** independencia completa entre `Partida` presupuestaria y la clasificación/`Detalle` (`CLA-001`, `CLA-007`, `PLA-001`).
- **Ciclos (`CIC`):** las operaciones organizativas del catálogo no marcan ciclos validados ni entran en la ventana de modificación (`CLA-004`, `CLA-007`, `CIC-011`, `CIC-022`); cambiar la imputación de un movimiento concreto se rige por `MOV-009` y `CIC-008`..`CIC-012`, `CIC-022`.
- **Informes (`INF`):** consultas y agregaciones en vivo por `Categoría`, `Subcategoría` y `Detalle` (`CLA-001`, `CLA-004`, `CLA-007`, `INF-002`, `INF-003`, `INF-013`).

## Invariantes (por referencia)

- Alcance, identidad estable y jerarquía: `CLA-001`..`CLA-003`.
- Carácter organizativo, reorganización y conservación histórica: `CLA-004`.
- Ciclo de vida sin borrado ni fusión y rechazo íntegro: `CLA-005`, `CLA-006`.
- `Detalle` condicionado por `Categoría`: `CLA-007`.
