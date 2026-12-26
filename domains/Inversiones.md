# Dominio: Inversiones

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Nomenclatura:** «Cartera de inversión» designa la `Cuenta` de `CUE` que agrupa posiciones (`CUE-003`); «Activo» designa el elemento del catálogo auxiliar mínimo propio de `INV` (`INV-007`).
**Requisitos cubiertos:** `INV-001`..`INV-007` (`7` requisitos vigentes).

## Propósito

Gobernar las reglas funcionales de las operaciones de inversión y recuperación, mantener el catálogo auxiliar mínimo de `Activo`s, derivar la existencia de posiciones (`Cartera` + `Activo`), registrar valoraciones manuales fechadas y declaraciones de capital neto aportado anterior, y calcular en vivo el resultado económico, la rentabilidad simple y la agregación con completitud por `Cartera de inversión` y por `Activo`.

## Entidades y conceptos del dominio

- **Operación de inversión / recuperación:** reglas propias de `Inversión` y `Recuperación de inversión` vinculadas a `Cartera de inversión` y `Activo` (`INV-001`).
- **Posición de inversión:** combinación derivada `Cartera` + identidad estable de `Activo` (`INV-001`, `INV-002`, `INV-007`).
- **Valoración manual fechada:** importe monetario histórico por combinación `Cartera` + `Activo` y fecha civil (`INV-003`).
- **Capital neto aportado anterior:** estado e importe declarado, cuando corresponda, por posición antes del inicio del seguimiento (`INV-004`).
- **Activo de inversión:** catálogo auxiliar mínimo propio de `INV`, con identidad estable, `Nombre` único editable y `Estado` (`Activo` / `Inactivo`) (`INV-007`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/inversiones.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Investments.ValidateOperation` | Validar operación de inversión | Validar elegibilidad y atributos propios de `Inversión` y `Recuperación de inversión` | `INV-001`, `INV-002`, `INV-007` |
| `Investments.RecordValuation` | Gestionar valoraciones manuales | Registrar, corregir o eliminar valoraciones manuales fechadas por `(Cartera, Activo)` | `INV-002`, `INV-003`, `INV-007` |
| `Investments.SetPriorCapital` | Declarar capital anterior | Informar o actualizar el estado y valor de `Capital neto aportado anterior` por posición | `INV-002`, `INV-004`, `INV-007` |
| `Investments.AssetValuationAtDate` | Consultar valoración de posición | Derivar existencia y valoración vigente de una posición `(Cartera, Activo)` a fecha `D` y consultar valoraciones manuales fechadas en un intervalo civil | `INV-002`..`INV-004`, `INV-007` |
| `Investments.Result` | Calcular resultado y rentabilidad | Calcular en vivo magnitudes económicas y rentabilidad simple por posición a fecha `D` | `INV-001`..`INV-005` |
| `Investments.PortfolioPositionAtDate` | Agregar cartera o activo | Agregar valoraciones, completitud, subtotales parciales y métricas por `Cartera de inversión` o por `Activo` a fecha `D` | `INV-002`, `INV-003`, `INV-005`, `INV-006`, `INV-007` |
| `Investments.ManageAssets` | Gestionar catálogo de `Activo`s | Alta (incluida contextual), edición, ciclo de vida sin borrado físico y consulta de uso de `Activo`s | `INV-002`, `INV-007` |

### `Investments.ValidateOperation`

- **ID semántico estable y propósito:** `Investments.ValidateOperation` — Validar las reglas propias de `Inversión` y `Recuperación de inversión` en el alta o corrección (`INV-001`).
- **Entradas y resultado:** Recibe el tipo de operación, las cuentas implicadas, la `Cartera de inversión`, el `Activo` y el contexto; devuelve la validación favorable o el rechazo íntegro (`INV-001`, `INV-007`).
- **Validaciones locales:** Vínculos y atributos propios (`INV-001`), independencia frente a valoraciones y capital anterior (`INV-001`, `INV-003`, `INV-004`) y elegibilidad del `Activo` en el catálogo local (`INV-001`, `INV-002`, `INV-007`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-002`..`CUE-004`, `CUE-008`) mediante `Accounts.GetAccount` para elegibilidad de cuentas y `Cartera de inversión`; **Movimientos** (`MOV`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-013`) para el marco común, relaciones previas y rechazo íntegro. *Reutilización interna:* `Investments.AssetValuationAtDate` (`INV-002`, `INV-007`). *Invocada por:* **Movimientos** (`MOV-006`, `MOV-009`).
- **Requisitos asociados:** `INV-001`, `INV-002`, `INV-007`.

### `Investments.RecordValuation`

- **ID semántico estable y propósito:** `Investments.RecordValuation` — Registrar, corregir o eliminar valoraciones manuales fechadas por combinación `(Cartera, Activo)` (`INV-003`).
- **Entradas y resultado:** Recibe la acción, la `Cartera de inversión`, el `Activo`, la fecha civil, el importe y la confirmación aplicable; devuelve la valoración actualizada o eliminada, o rechazo íntegro (`INV-003`).
- **Validaciones locales:** Validez monetaria y civil (`INV-003`, `CUE-007`), elegibilidad del `Activo` (`INV-002`, `INV-003`, `INV-007`) y modelo de valoración por posición (`INV-003`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-003`, `CUE-008`) mediante `Accounts.GetAccount` para verificar la `Cartera de inversión`; **Ciclos** (`CIC`, `CIC-009`, `CIC-011`, `CIC-017`) mediante `Cycles.ResolveCycle` y `Cycles.MarkPending` para advertencia y marcado de ciclos validados (no bloqueada por `Cycles.ValidateModificationWindow`, `CIC-022`). *Reutilización interna:* `Investments.AssetValuationAtDate` (`INV-002`, `INV-007`).
- **Requisitos asociados:** `INV-002`, `INV-003`, `INV-007`.

### `Investments.SetPriorCapital`

- **ID semántico estable y propósito:** `Investments.SetPriorCapital` — Declarar o actualizar explícitamente el `Capital neto aportado anterior` de una posición `(Cartera, Activo)` (`INV-004`).
- **Entradas y resultado:** Recibe la `Cartera de inversión`, el `Activo`, el estado objetivo y el importe cuando proceda; devuelve la declaración actualizada o rechazo íntegro (`INV-004`).
- **Validaciones locales:** Validez de estado e importe (`INV-004`, `CUE-007`), elegibilidad del `Activo` (`INV-002`, `INV-004`, `INV-007`) y declaración explícita sin inferencia (`INV-004`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-003`) mediante `Accounts.GetAccount` para verificar la `Cartera de inversión`. *Reutilización interna:* `Investments.AssetValuationAtDate` (`INV-002`, `INV-007`).
- **Requisitos asociados:** `INV-002`, `INV-004`, `INV-007`.

### `Investments.AssetValuationAtDate`

- **ID semántico estable y propósito:** `Investments.AssetValuationAtDate` — Derivar en vivo la existencia de una posición `(Cartera, Activo)` y su valoración manual efectiva a fecha `D`, y consultar en solo lectura valoraciones manuales fechadas en un intervalo civil (global o filtrado por `Cartera`/`Activo`) para verificar hechos afectados en `CIC-014` (`INV-002`, `INV-003`).
- **Entradas y resultado:** Recibe la `Cartera de inversión`, el `Activo` y la fecha `D` (o un intervalo civil con filtro opcional por `Cartera de inversión`/`Activo`); devuelve el estado de presencia y la valoración efectiva con su fecha (o calificación explícita de ausencia), o las valoraciones manuales fechadas comprendidas en el intervalo (`INV-002`, `INV-003`, `CUE-010`).
- **Validaciones locales:** Validez civil de `D` o del intervalo consultado (`INV-002`, `INV-003`), presencia a partir de datos locales (`INV-002`, `INV-004`), selección de valoración efectiva o filtrado por rango civil (`INV-003`, `CUE-010`) y tratamiento de ausencias (`INV-002`, `INV-003`, `CUE-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para frontera inicial y referencia temporal del sistema; **Movimientos** (`MOV`, `MOV-013`) para operaciones en estado `Activo` hasta `D` (`INV-002`). *Invocada por:* reutilización interna en `Investments.ValidateOperation`, `Investments.RecordValuation`, `Investments.SetPriorCapital`, `Investments.Result`, `Investments.PortfolioPositionAtDate` e `Investments.ManageAssets`, y **Ciclos** (`CIC`, `CIC-014`, `Cycles.CloseAndOpen`).
- **Requisitos asociados:** `INV-002`..`INV-004`, `INV-007`.

### `Investments.Result`

- **ID semántico estable y propósito:** `Investments.Result` — Calcular en vivo las magnitudes económicas y la rentabilidad simple de una posición `(Cartera, Activo)` a fecha `D` (`INV-005`).
- **Entradas y resultado:** Recibe la `Cartera de inversión`, el `Activo` y la fecha `D`; devuelve las magnitudes económicas con su calificación explícita de disponibilidad (`INV-004`, `INV-005`, `CUE-010`).
- **Validaciones locales:** Validez civil de `D` (`INV-005`), elegibilidad y cálculo de magnitudes y rentabilidad simple (`INV-004`, `INV-005`) y tratamiento de ausencias (`INV-005`, `CUE-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`) para importes de operaciones `Activo`s hasta `D` (`INV-001`, `INV-005`); **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para frontera inicial y referencia temporal (`INV-005`). *Reutilización interna:* `Investments.AssetValuationAtDate` (`INV-002`, `INV-003`).
- **Requisitos asociados:** `INV-001`..`INV-005`.

### `Investments.PortfolioPositionAtDate`

- **ID semántico estable y propósito:** `Investments.PortfolioPositionAtDate` — Agregar en vivo valoraciones, completitud, subtotales parciales y métricas económicas por `Cartera de inversión` o por `Activo` a fecha `D` (`INV-006`).
- **Entradas y resultado:** Recibe el eje de agregación, su identificador y la fecha `D`; devuelve la valoración agregada o subtotal `Parcial`, métricas disponibles, calificación de completitud y detalle individual (`INV-006`, `CUE-010`).
- **Validaciones locales:** Validez del eje y de `D` (`INV-006`), reglas de completitud y subtotales (`INV-006`, `CUE-010`) y agregación de métricas (`INV-006`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para frontera inicial y referencia temporal (`INV-002`, `INV-006`). *Reutilización interna:* `Investments.AssetValuationAtDate` (`INV-002`, `INV-003`) e `Investments.Result` (`INV-005`). *Invocada por:* **Cuentas** (`CUE`, `CUE-006`) desde `Accounts.GetPosition` e **Informes** (`INF`, `INF-007`, `INF-010`, `INF-012`).
- **Requisitos asociados:** `INV-002`, `INV-003`, `INV-005`, `INV-006`, `INV-007`.

### `Investments.ManageAssets`

- **ID semántico estable y propósito:** `Investments.ManageAssets` — Gestionar el catálogo auxiliar mínimo de `Activo`s y su consulta de uso por identidad estable (`INV-007`).
- **Entradas y resultado:** Recibe la acción sobre el `Activo` y la confirmación aplicable; devuelve el `Activo` actualizado, el detalle de uso o rechazo íntegro (`INV-007`).
- **Validaciones locales:** Identidad estable, unicidad de `Nombre` y ciclo de vida sin borrado físico (`INV-002`, `INV-007`, `CUE-004`), advertencia al desactivar (`INV-007`, `CUE-008`, `CUE-010`) y rechazo íntegro (`INV-007`, `MOV-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-009`, `MOV-013`) para consultar los movimientos vinculados por identidad estable (`INV-007`). *Reutilización interna:* `Investments.AssetValuationAtDate` (`INV-002`, `INV-003`, `INV-007`). *(Fuera de `CIC-011` y `CIC-022`.)*
- **Requisitos asociados:** `INV-002`, `INV-007`.

## Propiedad de cálculos

- **Existencia y presencia de posiciones `(Cartera, Activo)` a fecha `D`:** `Investments.AssetValuationAtDate` (`INV-002`).
- **Valoración efectiva por posición a fecha `D`:** `Investments.AssetValuationAtDate` (`INV-003`).
- **Capital neto aportado anterior (estado e importe declarado):** `Investments.SetPriorCapital` (`INV-004`).
- **`Aportado`, `Recuperado`, `Capital neto aportado`, `Resultado económico` y `Rentabilidad` simple por posición:** `Investments.Result` (`INV-005`).
- **Agregación, completitud, subtotales `Parcial` y rentabilidad agregada por `Cartera de inversión` y por `Activo`:** `Investments.PortfolioPositionAtDate` (`INV-006`).
- **Catálogo auxiliar mínimo y consulta de uso de `Activo`s:** `Investments.ManageAssets` (`INV-007`).
- No calcula saldos de `Efectivo` ni `Liquidez`: `Accounts.GetPosition` y `Accounts.GetLiquidity` (`CUE-006`).

## Relaciones con otros dominios

- **Cuentas (`CUE`):** consumo de atributos y elegibilidad de `Cuenta`s y `Cartera de inversión` (`Accounts.GetAccount`, `CUE-002`..`CUE-004`, `CUE-008`), y entrega a `Accounts.GetPosition` de la posición agregada, disponibilidad, completitud y subtotales parciales de cada `Cartera de inversión` (`CUE-006`, `INV-006`).
- **Movimientos (`MOV`):** registro, corrección, anulación y consulta de `Inversión` y `Recuperación de inversión` (`MOV-006`, `MOV-009`, `MOV-010`, `MOV-013`), y exclusión de `Agrupador` (`MOV-017`).
- **Ciclos (`CIC`):** frontera inicial del seguimiento (`CIC-013`), referencia temporal del sistema (`CIC-020`), consulta de valoraciones manuales fechadas en un intervalo civil mediante `Investments.AssetValuationAtDate` para verificar hechos afectados en `Cycles.CloseAndOpen` (`CIC-014`, `INV-003`), marcado de ciclos validados mediante `Cycles.MarkPending` ante cambios en valoraciones manuales (`CIC-009`, `CIC-011`, `INV-003`), no bloqueo de valoraciones por `Cycles.ValidateModificationWindow` (`CIC-022`, `INV-003`), y exclusión del catálogo de `Activo`s de `CIC-011` y `CIC-022` (`INV-007`).
- **Clasificación (`CLA`) y Planificación (`PLA`):** las operaciones de inversión carecen de `Subcategoría` y de `Partida` (`CLA-001`, `PLA-001`, `INV-001`).
- **Informes (`INF`):** consumo en vivo de posiciones, valoraciones, completitud, resultado económico y rentabilidad sin duplicar cálculos (`INF-003`, `INF-007`, `INF-009`, `INF-010`, `INF-012`).

## Invariantes (por referencia)

- Operaciones de inversión y recuperación y ausencia de atributos ajenos: `INV-001`.
- Identificación y existencia temporal de posiciones `(Cartera, Activo)`: `INV-002`.
- Valoraciones manuales fechadas, histórico y no bloqueo por `CIC-022`: `INV-003`.
- Estados explícitos de `Capital neto aportado anterior` y prohibición de inferencia: `INV-004`.
- Resultado económico, rentabilidad simple y no anualización: `INV-005`.
- Agregación, completitud, subtotales `Parcial` y rentabilidad agregada: `INV-006`.
- Catálogo auxiliar mínimo, normalización, ciclo de vida sin borrado físico y rechazo íntegro: `INV-007`.
