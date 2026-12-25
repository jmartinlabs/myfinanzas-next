# Dominio: Inversiones

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Nomenclatura:** «Cartera de inversión» designa la `Cuenta` de `CUE` que agrupa posiciones (`CUE-003`); «Activo» designa el elemento del catálogo auxiliar mínimo propio de `INV` (`INV-007`).
**Requisitos cubiertos:** `INV-001`..`INV-007` (`7` requisitos vigentes).

## Propósito

Gobernar las reglas funcionales de las operaciones de inversión y recuperación, mantener el catálogo auxiliar mínimo de `Activo`s, derivar la existencia de posiciones (`Cartera` + `Activo`), registrar valoraciones manuales fechadas y declaraciones de capital neto aportado anterior, y calcular en vivo el resultado económico, la rentabilidad simple y la agregación con completitud por `Cartera de inversión` y por `Activo`.

## Entidades y conceptos del dominio

- **Operación de inversión / recuperación:** reglas propias de los movimientos `Inversión` y `Recuperación de inversión` vinculados a `Cartera de inversión` y `Activo` (`INV-001`).
- **Posición de inversión:** combinación derivada `Cartera` + identidad estable de `Activo`, sin maestro técnico de instrumentos, unidades, participaciones ni precios (`INV-001`, `INV-002`, `INV-007`).
- **Valoración manual fechada:** importe monetario histórico por combinación `Cartera` + `Activo` y fecha civil (`INV-003`).
- **Capital neto aportado anterior:** estado y, cuando corresponda, importe declarado por posición antes del inicio del seguimiento financiero (`INV-004`).
- **Activo de inversión:** catálogo auxiliar mínimo propio de `INV`, con identidad interna estable e inmutable, `Nombre` único editable y `Estado` (`Activo` / `Inactivo`), sin nuevo dominio ni maestro técnico de instrumentos (`INV-007`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/inversiones.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Investments.ValidateOperation` | Validar operación de inversión | Validar elegibilidad y atributos propios de `Inversión` y `Recuperación de inversión` | `INV-001`, `INV-002`, `INV-007` |
| `Investments.RecordValuation` | Gestionar valoraciones manuales | Registrar, corregir o eliminar valoraciones manuales fechadas por `(Cartera, Activo)` | `INV-002`, `INV-003`, `INV-007` |
| `Investments.SetPriorCapital` | Declarar capital anterior | Informar o actualizar el estado y valor de `Capital neto aportado anterior` por posición | `INV-002`, `INV-004`, `INV-007` |
| `Investments.AssetValuationAtDate` | Consultar valoración de posición | Derivar existencia y valoración vigente de una posición `(Cartera, Activo)` a fecha `D` | `INV-002`..`INV-004`, `INV-007` |
| `Investments.Result` | Calcular resultado y rentabilidad | Calcular en vivo magnitudes económicas y rentabilidad simple por posición a fecha `D` | `INV-001`..`INV-005` |
| `Investments.PortfolioPositionAtDate` | Agregar cartera o activo | Agregar valoraciones, completitud, subtotales parciales y métricas por `Cartera de inversión` o por `Activo` a fecha `D` | `INV-002`, `INV-003`, `INV-005`, `INV-006`, `INV-007` |
| `Investments.ManageAssets` | Gestionar catálogo de `Activo`s | Alta (incluida contextual), edición, ciclo de vida sin borrado físico y consulta de uso de `Activo`s | `INV-002`, `INV-007` |

### `Investments.ValidateOperation`

- **ID semántico estable y propósito:** `Investments.ValidateOperation` — Validar las reglas propias de `Inversión` y `Recuperación de inversión` en el alta o corrección, preservando la vinculación `Cartera` + `Activo` y su separación frente a ingresos, gastos y valoraciones (`INV-001`).
- **Entradas y resultado:** Recibe el tipo de operación, las cuentas implicadas, la `Cartera de inversión`, el `Activo` y el contexto (alta o corrección); devuelve la validación favorable o el rechazo íntegro con su motivo (`INV-001`, `INV-007`).
- **Validaciones locales:** Obligatoriedad de `Cartera` + `Activo` (`INV-001`), exclusión de atributos ajenos (`INV-001`), no modificación automática de valoraciones ni de capital anterior (`INV-001`, `INV-003`, `INV-004`), existencia del `Activo` en el catálogo local y regla de elegibilidad de estado del `Activo` —apoyada en `Investments.AssetValuationAtDate` para la excepción de posición ya existente— (`INV-001`, `INV-002`, `INV-007`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-002`..`CUE-004`, `CUE-008`) mediante `Accounts.GetAccount` para comprobar naturaleza, estado y `Permite salida a Exterior` de las cuentas implicadas y la condición `Activa` de la `Cartera de inversión`; **Movimientos** (`MOV`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-013`) para el marco común del hecho, relaciones previas en correcciones y rechazo íntegro. *Reutilización interna:* `Investments.AssetValuationAtDate` comprueba la existencia previa de la posición cuando interviene un `Activo` `Inactivo` (`INV-002`, `INV-007`). *Invocada por:* **Movimientos** (`MOV-006`, `MOV-009`) al registrar o corregir operaciones de inversión y recuperación.
- **Requisitos asociados:** `INV-001`, `INV-002`, `INV-007`.

### `Investments.RecordValuation`

- **ID semántico estable y propósito:** `Investments.RecordValuation` — Registrar, corregir o eliminar valoraciones manuales fechadas por combinación `Cartera` + `Activo`, sin valoración global manual paralela (`INV-003`).
- **Entradas y resultado:** Recibe la acción (alta, corrección o eliminación), la `Cartera de inversión`, el `Activo`, la fecha civil, el importe monetario y, cuando proceda, la confirmación tras advertencia previa; devuelve la valoración actualizada o eliminada, o rechazo íntegro (`INV-003`).
- **Validaciones locales:** Validez monetaria y precisión de la valoración (`INV-003`, `CUE-007`), validez civil de la fecha (`INV-003`), existencia del `Activo` en el catálogo local —apoyada en `Investments.AssetValuationAtDate` cuando esté `Inactivo` para verificar posición existente— (`INV-002`, `INV-003`, `INV-007`), unicidad de enfoque por posición sin valoración global paralela (`INV-003`) y no bloqueo por la ventana de modificación de Movimientos (`INV-003`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-003`, `CUE-008`) mediante `Accounts.GetAccount` para verificar la `Cartera de inversión`; **Ciclos** (`CIC`, `CIC-009`, `CIC-011`, `CIC-017`) mediante `Cycles.ResolveCycle` para determinar el ciclo afectado y `Cycles.MarkPending` para la advertencia previa cancelable y el marcado de ciclos validados afectados por corrección o eliminación (sin quedar bloqueada por `Cycles.ValidateModificationWindow`, `CIC-022`). *Reutilización interna:* `Investments.AssetValuationAtDate` comprueba la existencia previa de la posición cuando el `Activo` está `Inactivo` (`INV-002`, `INV-007`).
- **Requisitos asociados:** `INV-002`, `INV-003`, `INV-007`.

### `Investments.SetPriorCapital`

- **ID semántico estable y propósito:** `Investments.SetPriorCapital` — Declarar o actualizar explícitamente el `Capital neto aportado anterior` al seguimiento de una posición `(Cartera, Activo)` sin inferirlo automáticamente de hechos ni valoraciones (`INV-004`).
- **Entradas y resultado:** Recibe la `Cartera de inversión`, el `Activo`, el estado objetivo (`Informado`, `Sin informar` o `No existía antes del seguimiento`) y el importe monetario cuando proceda; devuelve la declaración actualizada o rechazo íntegro (`INV-004`).
- **Validaciones locales:** Validez del estado solicitado (`INV-004`), precisión monetaria y signos admitidos en estado `Informado` (`INV-004`, `CUE-007`), existencia del `Activo` en el catálogo local —apoyada en `Investments.AssetValuationAtDate` cuando esté `Inactivo` para verificar posición existente— (`INV-002`, `INV-004`, `INV-007`) y ausencia de inferencia automática (`INV-004`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-003`) mediante `Accounts.GetAccount` para verificar la `Cartera de inversión`. *Reutilización interna:* `Investments.AssetValuationAtDate` comprueba la existencia previa de la posición cuando el `Activo` está `Inactivo` (`INV-002`, `INV-007`).
- **Requisitos asociados:** `INV-002`, `INV-004`, `INV-007`.

### `Investments.AssetValuationAtDate`

- **ID semántico estable y propósito:** `Investments.AssetValuationAtDate` — Derivar en vivo si una posición `(Cartera, Activo)` existe en una fecha consultada `D` y devolver su valoración manual efectiva conocida a dicha fecha (`INV-002`, `INV-003`).
- **Entradas y resultado:** Recibe la `Cartera de inversión`, el `Activo` y la fecha consultada `D`; devuelve el estado de presencia, la valoración efectiva con su fecha o la calificación explícita `No aplicable` / `No disponible` (`INV-002`, `INV-003`, `CUE-010`).
- **Validaciones locales:** Validez civil de la fecha consultada (`INV-002`, `INV-003`), criterios de presencia de la posición a partir de valoraciones locales y estado `Informado` de capital anterior (`INV-002`, `INV-004`), selección de la última valoración manual conocida hasta `D` sin usar futuras ni asumir cero (`INV-003`, `CUE-010`) y preservación de `No aplicable` / `No disponible` (`INV-002`, `INV-003`, `CUE-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para la frontera inicial del seguimiento y la referencia temporal del sistema; **Movimientos** (`MOV`, `MOV-013`) para comprobar la existencia de `Inversión` o `Recuperación de inversión` en estado `Activo` con fecha hasta `D` (`INV-002`). *Invocada por:* reutilización interna en `Investments.ValidateOperation`, `Investments.RecordValuation`, `Investments.SetPriorCapital`, `Investments.Result`, `Investments.PortfolioPositionAtDate` e `Investments.ManageAssets`.
- **Requisitos asociados:** `INV-002`..`INV-004`, `INV-007`.

### `Investments.Result`

- **ID semántico estable y propósito:** `Investments.Result` — Calcular en vivo para una posición `(Cartera, Activo)` y fecha `D` las magnitudes `Aportado`, `Recuperado`, `Capital neto aportado`, `Valoración`, `Resultado económico` y `Rentabilidad` simple (`INV-005`).
- **Entradas y resultado:** Recibe la `Cartera de inversión`, el `Activo` y la fecha consultada `D`; devuelve dichas magnitudes con su calificación explícita de disponibilidad (`No aplicable`, `Sin informar`, `No disponible`) sin anualizar ni proyectar (`INV-004`, `INV-005`, `CUE-010`).
- **Validaciones locales:** Validez civil de la fecha `D` (`INV-005`), elegibilidad y consistencia de las magnitudes económicas y de la rentabilidad simple (`INV-004`, `INV-005`) y preservación explícita de ausencias sin asumir cero ni convertir a `TIR`/`TWR` (`INV-005`, `CUE-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`) para obtener los importes de `Inversión` y `Recuperación de inversión` en estado `Activo` dentro del intervalo hasta `D` (`INV-001`, `INV-005`); **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para la frontera inicial del seguimiento y la referencia temporal del sistema (`INV-005`). *Reutilización interna:* `Investments.AssetValuationAtDate` provee la existencia y valoración efectiva de la posición en `D` (`INV-002`, `INV-003`).
- **Requisitos asociados:** `INV-001`..`INV-005`.

### `Investments.PortfolioPositionAtDate`

- **ID semántico estable y propósito:** `Investments.PortfolioPositionAtDate` — Agregar en vivo valoraciones, completitud, subtotales parciales y métricas económicas por `Cartera de inversión` o por `Activo` a cualquier fecha `D`, incluida la fecha actual (`INV-006`).
- **Entradas y resultado:** Recibe el eje de agregación (`Cartera de inversión` o `Activo`), su identificador y la fecha consultada `D`; devuelve la valoración agregada o subtotal `Parcial`, las métricas agregadas disponibles, la calificación de completitud (`No aplicable` / `No disponible`) y el detalle individual consultable (`INV-006`, `CUE-010`).
- **Validaciones locales:** Validez del eje de agregación y de la fecha `D` (`INV-006`), reglas de completitud y de subtotal `Parcial` sin asumir cero ante ausencia (`INV-006`, `CUE-010`), cálculo de rentabilidad agregada exclusivamente desde magnitudes agregadas (`INV-006`) y preservación de resultados individuales disponibles (`INV-006`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-020`) para la frontera inicial del seguimiento y la referencia temporal del sistema (`INV-002`, `INV-006`). *Reutilización interna:* `Investments.AssetValuationAtDate` provee la presencia y valoración efectiva de cada posición en `D` (`INV-002`, `INV-003`), e `Investments.Result` provee las magnitudes individuales y el estado de conocimiento de su capital (`INV-005`). *Invocada por:* **Cuentas** (`CUE`, `CUE-006`) desde `Accounts.GetPosition` para la posición y completitud de `Cartera de inversión`, e **Informes** (`INF`, `INF-008`, `INF-011`, `INF-013`).
- **Requisitos asociados:** `INV-002`, `INV-003`, `INV-005`, `INV-006`, `INV-007`.

### `Investments.ManageAssets`

- **ID semántico estable y propósito:** `Investments.ManageAssets` — Gestionar el catálogo auxiliar mínimo de `Activo`s (alta directa o contextual, renombrado, desactivación y reactivación sin borrado físico) y consultar su uso por identidad estable (`INV-007`).
- **Entradas y resultado:** Recibe la acción sobre el `Activo` (`Nombre`, estado destino o consulta de uso) y, al desactivar, la confirmación tras advertencia previa cuando proceda; devuelve el `Activo` creado o actualizado con su identidad estable, el detalle de uso separado por tipo y estado, o rechazo íntegro (`INV-007`).
- **Validaciones locales:** Identidad estable e inmutable (`INV-007`), obligatoriedad y unicidad normalizada de `Nombre` incluidos inactivos (`INV-007`, `CUE-004`), ausencia de posición creada por el mero alta (`INV-002`, `INV-007`), ciclo de vida sin borrado físico (`INV-007`), advertencia cancelable al desactivar según la valoración o ausencia de valoración de sus posiciones presentes mediante `Investments.AssetValuationAtDate` (`INV-007`, `CUE-008`, `CUE-010`) y rechazo íntegro (`INV-007`, `MOV-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-009`, `MOV-013`) para consultar los movimientos vinculados por identidad estable sin mezclar totales de `Inversión` y `Recuperación de inversión` (`INV-007`). *Reutilización interna:* `Investments.AssetValuationAtDate` evalúa las posiciones presentes al desactivar un `Activo` (`INV-002`, `INV-003`, `INV-007`). *Nota:* el mantenimiento del catálogo de `Activo`s está excluido de `Cycles.MarkPending` (`CIC-011`) y de `Cycles.ValidateModificationWindow` (`CIC-022`).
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
- **Ciclos (`CIC`):** frontera inicial del seguimiento (`CIC-013`), referencia temporal del sistema (`CIC-020`), marcado de ciclos validados mediante `Cycles.MarkPending` ante cambios en valoraciones manuales (`CIC-009`, `CIC-011`, `INV-003`), no bloqueo de valoraciones por `Cycles.ValidateModificationWindow` (`CIC-022`, `INV-003`), y exclusión del catálogo de `Activo`s de `CIC-011` y `CIC-022` (`INV-007`).
- **Clasificación (`CLA`) y Planificación (`PLA`):** las operaciones de inversión carecen de `Subcategoría` y de `Partida` (`CLA-001`, `PLA-001`, `INV-001`).
- **Informes (`INF`):** consumo en vivo de posiciones, valoraciones, completitud, resultado económico y rentabilidad sin duplicar cálculos (`INF-003`, `INF-008`, `INF-010`, `INF-011`, `INF-013`).

## Invariantes (por referencia)

- Operaciones de inversión y recuperación y ausencia de atributos ajenos: `INV-001`.
- Identificación y existencia temporal de posiciones `(Cartera, Activo)`: `INV-002`.
- Valoraciones manuales fechadas, histórico y no bloqueo por `CIC-022`: `INV-003`.
- Estados explícitos de `Capital neto aportado anterior` y prohibición de inferencia: `INV-004`.
- Resultado económico, rentabilidad simple y no anualización: `INV-005`.
- Agregación, completitud, subtotales `Parcial` y rentabilidad agregada: `INV-006`.
- Catálogo auxiliar mínimo, normalización, ciclo de vida sin borrado físico y rechazo íntegro: `INV-007`.
