# Dominio: Planificación

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Nomenclatura:** «Partida presupuestaria» es el nombre funcional; «Partida» la abreviatura usada en el catálogo (`PLA-001`).
**Requisitos cubiertos:** `PLA-001`..`PLA-014` (`14` requisitos vigentes: maestro de `Partida`s `PLA-001`..`PLA-003`; planificación, consumo e indicadores `PLA-004`..`PLA-014`).

## Propósito

Proveer el maestro único de `Partida`s presupuestarias (modelo **D′**), gobernar la planificación de ciclo y el borrador anticipado, controlar la exclusividad de destinos y la generación asistida de transferencias pendientes, y calcular en vivo el consumo neto por `Partida`, las sugerencias `P/N` y de gasto histórico, los márgenes de planificación y el seguimiento presupuestario de Comida en un único ciclo.

## Entidades y conceptos del dominio

- **Partida presupuestaria (`Partida`):** identidad estable, `Nombre` editable, `Estado` (`Activa` / `Inactiva`) y comportamiento **D′** (`Single`, `Padre`, `Hija`), independiente de `CLA` (`PLA-001`, `PLA-002`).
- **Modalidad operativa:** `Gasto real` o `Asignación de fondos` (`PLA-005`).
- **Planificación de ciclo:** máximo una por ciclo, con identidad estable, estado (`Borrador` / `Confirmada`), importes planificados, previsiones por `Mes financiado` y destinos exclusivos (`PLA-006`..`PLA-008`, `PLA-010`).
- **Borrador anticipado:** único borrador sin ciclo asignado previo al siguiente ciclo (`PLA-013`).
- **Estimación de gasto:** sugerencia anual o mensual por `Partida`, derivada en vivo de gasto registrado e histórico conocido con cobertura explícita (`PLA-014`).
- **Indicadores derivados en vivo:** consumo neto por `Partida` (`PLA-004`), ejecución real de financiación presupuestaria (`PLA-009`, `PLA-010`), vista anual derivada y sugerencias `P/N` (`PLA-007`), márgenes (`PLA-011`) y seguimiento presupuestario de Comida (`PLA-012`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/planificacion.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Planning.CreateBudgetItem` | Crear `Partida` | Alta de `Partida` en el maestro único bajo modelo D′ | `PLA-001`..`PLA-003` |
| `Planning.UpdateBudgetItem` | Editar `Partida` | Edición de `Nombre` y relación `Padre`–`Hija` preservando identidad y restricciones | `PLA-001`..`PLA-003` |
| `Planning.SetBudgetItemStatus` | Gestionar estado de `Partida` | Activar o desactivar sin borrado físico previa verificación de dependencias | `PLA-002`, `PLA-003` |
| `Planning.GetBudgetItem` | Consultar `Partida` | Consulta reutilizable de atributos, comportamiento **D′**, estado y elegibilidad del maestro de `Partida`s sin calcular consumos ni derivados | `PLA-001`, `PLA-002` |
| `Planning.GetCyclePlan` | Consultar planificación de ciclo | Consulta reutilizable de solo lectura del plan de ciclo, modalidades, importes, destinos, previsiones y vista anual derivada (excluyendo borrador anticipado) | `PLA-005`..`PLA-008`, `PLA-010`, `PLA-013` |
| `Planning.ManageCyclePlan` | Gestionar borrador de planificación de ciclo | Alta, copia y edición del `Borrador` del ciclo abierto (modalidades, importes, previsiones y destinos exclusivos) | `PLA-005`..`PLA-008`, `PLA-010` |
| `Planning.ConfirmPlan` | Confirmar planificación | Cierre del plan del ciclo abierto, advertencia previa de duplicados y generación de pendientes | `PLA-005`, `PLA-008`..`PLA-010` |
| `Planning.ReopenDraft` | Retornar a borrador | Reversión controlada en ciclo abierto anulando pendientes nunca confirmados | `PLA-008`, `PLA-009` |
| `Planning.BudgetItemConsumption` | Calcular consumo | Consumo neto en vivo por `Partida` en ciclo real de ejecución | `PLA-001`, `PLA-004` |
| `Planning.FundingExecution` | Consultar ejecución real de financiación | Cálculo y consulta en vivo de la ejecución real de financiación presupuestaria atribuida a `Partida`s raíz `Asignación de fondos` | `PLA-009`, `PLA-010` |
| `Planning.SuggestAmount` | Sugerir importe `P/N` | Seguimiento de previsiones y cálculo en vivo de la sugerencia `P/N` para `Asignación de fondos` | `PLA-005`, `PLA-007`, `PLA-010` |
| `Planning.PlanMargins` | Calcular márgenes | Cálculo en vivo del margen base y del margen de ciclo | `PLA-006`, `PLA-011` |
| `Planning.FoodBudgetTracking` | Seguimiento de Comida | Recursos presupuestarios, consumo propio en perímetro de caja, ritmo semanal y proyección en un único ciclo | `PLA-012` |
| `Planning.ManageAdvanceDraft` | Gestionar borrador anticipado | Alta, copia del ciclo actual, edición y descarte manual del borrador sin ciclo | `PLA-006`, `PLA-013` |
| `Planning.ResolveAdvanceDraft` | Resolver borrador anticipado | Aplicación o descarte atómico del borrador anticipado al crear o abrir ciclo | `PLA-006`..`PLA-010`, `PLA-013` |
| `Planning.EstimateExpenseForecast` | Sugerir previsión de gasto | Estimar en vivo gasto anual y mensual por `Partida` desde histórico conocido y gasto real, declarando cobertura y agregando jerarquía D′ sin doble cómputo | `GAS-002`, `GAS-005`, `PLA-001`, `PLA-014`, `INF-001` |

### `Planning.CreateBudgetItem`

- **ID semántico estable y propósito:** `Planning.CreateBudgetItem` — Dar de alta una `Partida` en el maestro único bajo el modelo **D′** (`PLA-001`..`PLA-003`).
- **Entradas y resultado:** Recibe `Nombre`, comportamiento **D′** y `Padre` cuando proceda; devuelve la `Partida` creada (con advertencia aplicable) o rechazo íntegro (`PLA-001`..`PLA-003`).
- **Validaciones locales:** Validez de `Nombre` (`PLA-001`, `PLA-003`), coherencia del modelo **D′** y del `Padre` (`PLA-001`..`PLA-003`), independencia respecto a `CLA` (`PLA-001`) y rechazo íntegro (`PLA-003`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `PLA-001`..`PLA-003`.

### `Planning.UpdateBudgetItem`

- **ID semántico estable y propósito:** `Planning.UpdateBudgetItem` — Modificar el `Nombre` o las relaciones permitidas de una `Partida` preservando su identidad e integridad **D′** (`PLA-001`..`PLA-003`).
- **Entradas y resultado:** Recibe el identificador de la `Partida` y los cambios solicitados; devuelve la `Partida` actualizada (con advertencia aplicable) o rechazo íntegro (`PLA-001`..`PLA-003`).
- **Validaciones locales:** Identidad inmutable (`PLA-001`, `PLA-002`), validez de `Nombre` (`PLA-001`, `PLA-003`), coherencia del modelo **D′** (`PLA-001`..`PLA-003`) y rechazo íntegro (`PLA-003`).
- **Dependencias de otros dominios:** **Préstamos y Deudas** (`DEU`, `DEU-004`) mediante `Debts.GetObligation` y **Movimientos** (`MOV`, `MOV-017`) mediante `Movements.Query` para verificar la compatibilidad entre `Partida`–`Deuda` `Externa` e imputación a `Agrupador` (`PLA-001`).
- **Requisitos asociados:** `PLA-001`..`PLA-003`.

### `Planning.SetBudgetItemStatus`

- **ID semántico estable y propósito:** `Planning.SetBudgetItemStatus` — Activar o desactivar una `Partida` sin borrado físico ni fusión, previa verificación de dependencias activas (`PLA-002`, `PLA-003`).
- **Entradas y resultado:** Recibe el identificador de la `Partida` y el estado destino; devuelve la `Partida` actualizada o rechazo íntegro (`PLA-002`, `PLA-003`).
- **Validaciones locales:** Ciclo de vida sin borrado ni fusión (`PLA-002`), integridad jerárquica **D′** (`PLA-002`) y rechazo íntegro (`PLA-003`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`) mediante `Movements.Query` y **Préstamos y Deudas** (`DEU`, `DEU-004`) mediante `Debts.GetObligation`, así como otros dominios con dependencias activas vinculadas (`PLA-002`).
- **Requisitos asociados:** `PLA-002`, `PLA-003`.

### `Planning.GetBudgetItem`

- **ID semántico estable y propósito:** `Planning.GetBudgetItem` — Consultar de forma reutilizable los atributos, el comportamiento **D′**, el estado y la elegibilidad del maestro de `Partida`s sin calcular consumos ni importes derivados (`PLA-001`, `PLA-002`).
- **Entradas y resultado:** Recibe el identificador de la `Partida` (o filtros del maestro); devuelve identidad, `Nombre`, comportamiento **D′**, `Padre` cuando proceda, `Estado` y elegibilidad aplicable, o error explícito (`PLA-001`, `PLA-002`).
- **Validaciones locales:** Existencia e inmutabilidad de identidad (`PLA-001`, `PLA-002`), coherencia del modelo **D′** y visibilidad de estado (`PLA-001`, `PLA-002`).
- **Dependencias de otros dominios:** Ninguna. *Invocada por:* `Planning.BudgetItemConsumption`, `Planning.FundingExecution` y `Planning.SuggestAmount` (reutilización interna), **Movimientos** (`MOV`, `MOV-003`, `MOV-009`, `MOV-017`), **Gastos** (`GAS`, `GAS-001`, `GAS-002`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`), **Préstamos y Deudas** (`DEU`, `DEU-004`..`DEU-006`) e **Informes** (`INF`, `INF-002`, `INF-003`, `INF-013`).
- **Requisitos asociados:** `PLA-001`, `PLA-002`.

### `Planning.GetCyclePlan`

- **ID semántico estable y propósito:** `Planning.GetCyclePlan` — Consultar de forma reutilizable y en solo lectura el plan de ciclo (`identidad`, estado `Borrador`/`Confirmada`, modalidades, importes planificados, `Importe esencial mensual`, destinos exclusivos y previsiones por `Mes financiado`) y derivar la vista anual sin maestro separado, excluyendo explícitamente el borrador anticipado (`PLA-005`..`PLA-008`, `PLA-010`, `PLA-013`).
- **Entradas y resultado:** Recibe el identificador del ciclo o de la planificación (o rango de `Mes financiado` para la vista anual derivada); devuelve los datos del plan en solo lectura y/o la vista anual derivada (distinguiendo meses sin ciclo y preservando ausencias conforme a `CUE-010` e `INF-001`), sin incluir el borrador anticipado en la vista anual ni en cálculos (`PLA-005`..`PLA-008`, `PLA-010`, `PLA-013`).
- **Validaciones locales:** Unicidad e identidad estable del plan (`PLA-006`), visibilidad de estado y modalidades (`PLA-005`, `PLA-008`), exclusividad de destino (`PLA-010`), derivación de vista anual sin maestro separado (`PLA-007`), exclusión del borrador anticipado (`PLA-007`, `PLA-013`) y preservación explícita de ausencias (`CUE-010`, `INF-001`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` para la delimitación de ciclos y `Mes financiado`s en la vista anual derivada. *Invocada por:* `Planning.ManageCyclePlan`, `Planning.ConfirmPlan`, `Planning.FundingExecution`, `Planning.SuggestAmount`, `Planning.PlanMargins` y `Planning.ManageAdvanceDraft` (reutilización interna), **Ciclos** (`CIC`, `CIC-003`, `CIC-004`, `CIC-014`, `Cycles.ValidateCycle`, `Cycles.CloseAndOpen`), **Cuentas** (`CUE`, `CUE-008`, `PLA-010`, `Accounts.SetStatus`) e **Informes** (`INF`, `INF-001`..`INF-005`, `INF-008`..`INF-010`, `INF-013`, `Reports.CoverageMonths`, `Reports.CycleAndPeriodSummary`, `Reports.PendingOverview`, `Reports.DynamicQuery`).
- **Requisitos asociados:** `PLA-005`..`PLA-008`, `PLA-010`, `PLA-013`.

### `Planning.ManageCyclePlan`

- **ID semántico estable y propósito:** `Planning.ManageCyclePlan` — Crear, copiar o editar la planificación en `Borrador` del ciclo abierto (`PLA-005`..`PLA-008`, `PLA-010`), quedando separada de la consulta de solo lectura y de la vista anual derivada (`Planning.GetCyclePlan`).
- **Entradas y resultado:** Recibe el ciclo objetivo, la acción y el contenido de planificación; devuelve el `Borrador` actualizado o rechazo íntegro (`PLA-005`..`PLA-008`, `PLA-010`).
- **Validaciones locales:** Unicidad e identidad de la planificación por ciclo (`PLA-006`), editabilidad según estado (`PLA-008`), validez de modalidades (`PLA-005`), consistencia de previsiones por `Mes financiado` (`PLA-007`), exclusividad de destino (`PLA-010`) y tratamiento de ausencias (`PLA-007`, `CUE-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-006`, `CIC-013`, `CIC-015`, `CIC-020`) mediante `Cycles.ResolveCycle` y `Cycles.CycleTimeline` para ciclo abierto, bloqueo por cierre y `Mes financiado`s (independiente de `Cycles.ValidateModificationWindow`, `CIC-022`); **Cuentas** (`CUE`, `CUE-003`, `CUE-008`) mediante `Accounts.GetAccount` para elegibilidad de destinos (`PLA-010`). *Reutilización interna:* `Planning.GetCyclePlan` (`PLA-005`..`PLA-008`, `PLA-010`, para lectura del plan destino y copia desde otro ciclo). *Invocada por:* `Planning.ResolveAdvanceDraft` (reutilización interna).
- **Requisitos asociados:** `PLA-005`..`PLA-008`, `PLA-010`.

### `Planning.ConfirmPlan`

- **ID semántico estable y propósito:** `Planning.ConfirmPlan` — Confirmar la planificación del ciclo abierto (`Borrador → Confirmada`) y generar de forma atómica las transferencias `Pendiente` de `Asignación de fondos` con advertencia previa de duplicados (`PLA-008`..`PLA-010`).
- **Entradas y resultado:** Recibe el identificador de la planificación y la confirmación ante advertencias aplicables; devuelve la planificación `Confirmada` junto con los pendientes generados, o rechazo íntegro (`PLA-008`..`PLA-010`).
- **Validaciones locales:** Elegibilidad de estado `Borrador` (`PLA-008`), exclusividad de destinos y elegibilidad de `Partida`s `Asignación de fondos` (`PLA-005`, `PLA-009`, `PLA-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-006`, `CIC-014`, `CIC-020`) mediante `Cycles.ResolveCycle` para vigencia del ciclo abierto (separada de `Cycles.ValidateModificationWindow`, `CIC-022`) y fecha inicial prevista; **Cuentas** (`CUE`, `CUE-003`, `CUE-008`) mediante `Accounts.GetAccount` para revalidar cuentas destino; **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-013`, `MOV-014`) mediante `Movements.Query` y `Movements.Register`, y **Transferencias** (`TRA`, `TRA-001`) para comprobar la unicidad de movimientos `Pendiente` activos (`MOV-013`, `PLA-009`) y emitir las transferencias ordinarias `Pendiente` con relación de origen; **Préstamos y Deudas** (`DEU`, `DEU-008`, `DEU-011`) mediante `Debts.GetObligation` para aplicar las exclusiones lógicas (`Vigente`/`Anulado`) previstas en la advertencia de duplicidad (`PLA-009`). *Reutilización interna:* `Planning.GetCyclePlan` (`PLA-006`, `PLA-008`, `PLA-010`) y `Planning.FundingExecution` (`PLA-009`, `PLA-010`) para la advertencia previa de duplicidad.
- **Requisitos asociados:** `PLA-005`, `PLA-008`..`PLA-010`.

### `Planning.ReopenDraft`

- **ID semántico estable y propósito:** `Planning.ReopenDraft` — Devolver a `Borrador` una planificación `Confirmada` anulando sus pendientes nunca confirmados (`PLA-008`, `PLA-009`).
- **Entradas y resultado:** Recibe el identificador de la planificación confirmada; devuelve la planificación en `Borrador` con sus pendientes anulados, o rechazo íntegro (`PLA-008`, `PLA-009`).
- **Validaciones locales:** Estado actual y reglas de reversibilidad (`PLA-008`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-006`) mediante `Cycles.ResolveCycle` para vigencia del ciclo abierto (independiente de `Cycles.ValidateModificationWindow`, `CIC-022`); **Movimientos** (`MOV`, `MOV-008`, `MOV-013`, `MOV-014`) mediante `Movements.Query` y `Movements.Annull` para verificar ausencia de confirmaciones previas y anular atómicamente los `Pendiente` asociados (`PLA-008`, `PLA-009`).
- **Requisitos asociados:** `PLA-008`, `PLA-009`.

### `Planning.BudgetItemConsumption`

- **ID semántico estable y propósito:** `Planning.BudgetItemConsumption` — Calcular en vivo el consumo neto por `Partida` en el ciclo real de ejecución reutilizando la fórmula única de `GAS` (`PLA-001`, `PLA-004`).
- **Entradas y resultado:** Recibe la `Partida` y el ciclo o ventana consultada; devuelve el consumo neto calculado en vivo (`PLA-004`).
- **Validaciones locales:** Aplicación del modelo **D′** y prevención de doble cómputo (`PLA-001`, `PLA-004`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-001`..`GAS-003`) mediante `Expenses.NetByClassification` para la fórmula única de gasto neto; **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-014`, `MOV-017`) mediante `Movements.Query` para hechos `Activo`s, herencia de `Partida` y exclusiones —incluidas las elegibilidades/exclusiones de los subtipos normativos `DEU-006`, `DEU-011` y `DEU-012` derivadas de los propios hechos consultados—; **Ciclos** (`CIC`, `CIC-017`) mediante `Cycles.ResolveCycle` para pertenencia al ciclo real. *(No depende de posiciones de deuda de `DEU`.)* *Reutilización interna:* `Planning.GetBudgetItem` (`PLA-001`, `PLA-002`). *Invocada por:* `Planning.SuggestAmount` (reutilización interna) e **Informes** (`INF`, `INF-002`, `INF-003`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `PLA-001`, `PLA-004`.

### `Planning.FundingExecution`

- **ID semántico estable y propósito:** `Planning.FundingExecution` — Calcular y consultar en vivo la ejecución real de financiación presupuestaria (atribución automática de transferencias ordinarias `Activo` a `Partida`s raíz `Asignación de fondos` con destino exclusivo en el ciclo), estrictamente independiente del consumo neto por `Partida` (`Planning.BudgetItemConsumption`, `PLA-004`) y de los recursos de Comida (`Planning.FoodBudgetTracking`, `PLA-012`) (`PLA-009`, `PLA-010`).
- **Entradas y resultado:** Recibe el ciclo y, opcionalmente, la `Partida` raíz `Asignación de fondos` o su `Cuenta` destino exclusiva; devuelve en vivo la ejecución real atribuida (y las transferencias ordinarias computables para la comprobación de duplicidad en el ciclo abierto) (`PLA-009`, `PLA-010`).
- **Validaciones locales:** Delimitación a `Partida`s raíz `Asignación de fondos` y destino exclusivo del ciclo (`PLA-005`, `PLA-010`), atribución automática sin imputación manual (`PLA-010`), exclusiones aplicables y estricta separación frente a asignación planificada, consumo neto (`PLA-004`) y recursos de Comida (`PLA-009`, `PLA-012`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-017`) mediante `Cycles.ResolveCycle` para pertenencia al ciclo real; **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-014`) mediante `Movements.Query` y **Transferencias** (`TRA`, `TRA-001`) para transferencias ordinarias `Activo` elegibles; **Préstamos y Deudas** (`DEU`, `DEU-007`..`DEU-009`, `DEU-011`) mediante `Debts.GetObligation` para el estado lógico (`Vigente`/`Anulado`) de `DEU · Interna` y las exclusiones vigentes. *Reutilización interna:* `Planning.GetBudgetItem` (`PLA-001`, `PLA-002`) y `Planning.GetCyclePlan` (`PLA-005`, `PLA-006`, `PLA-010`). *Invocada por:* `Planning.ConfirmPlan` (advertencia previa de duplicidad `PLA-009`), `Planning.FoodBudgetTracking` (cuando proceda, `PLA-012`) e **Informes** (`INF`, `INF-002`, `INF-003`, `INF-006`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `PLA-009`, `PLA-010`.

### `Planning.SuggestAmount`

- **ID semántico estable y propósito:** `Planning.SuggestAmount` — Evaluar en vivo las previsiones y calcular la sugerencia editable `P/N` para `Partida`s raíz `Asignación de fondos` (`PLA-007`, `PLA-010`).
- **Entradas y resultado:** Recibe la `Partida` raíz y el ciclo consultado; devuelve el seguimiento de previsiones y la sugerencia `P/N` con su calificación de disponibilidad (`PLA-007`, `CUE-010`).
- **Validaciones locales:** Aplicabilidad por modalidad (`PLA-005`, `PLA-007`, `PLA-013`), exclusividad de destino (`PLA-010`), completitud y tratamiento de ausencias (`PLA-007`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-006`, `CUE-010`) mediante `Accounts.GetPosition` para la posición real al corte; **Ciclos** (`CIC`, `CIC-014`, `CIC-015`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` y `Cycles.CycleTimeline` para estado del ciclo, ciclos cubiertos, ventana y corte. *Reutilización interna:* `Planning.GetBudgetItem` (`PLA-001`, `PLA-002`), `Planning.GetCyclePlan` (`PLA-005`..`PLA-007`, `PLA-010`) y `Planning.BudgetItemConsumption` (`PLA-004`).
- **Requisitos asociados:** `PLA-005`, `PLA-007`, `PLA-010`.

### `Planning.PlanMargins`

- **ID semántico estable y propósito:** `Planning.PlanMargins` — Calcular en vivo el margen base mensual y el margen de ciclo sobre hechos reales acreditados (`PLA-006`, `PLA-011`).
- **Entradas y resultado:** Recibe el mes o ciclo consultado; devuelve ambos márgenes con su calificación de cobertura o disponibilidad (`PLA-011`, `CUE-010`, `INF-001`).
- **Validaciones locales:** Delimitación a hechos reales y consulta del estado de planificación del ciclo (`PLA-006`, `PLA-011`, `PLA-013`), y tratamiento explícito de ausencias y cobertura parcial (`PLA-011`, `CUE-010`, `INF-001`).
- **Dependencias de otros dominios:** **Nómina** (`NOM`, `NOM-001`, `NOM-002`, `NOM-005`..`NOM-007`) mediante `Payroll.NetAndDerived` para pagas ordinarias elegibles y netos resueltos; **Ingresos** (`ING`, `ING-001`) y **Movimientos** (`MOV`, `MOV-006`, `MOV-013`) mediante `Movements.Query` para nómina ordinaria real; **Ciclos** (`CIC`, `CIC-013`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` para delimitación temporal. *Reutilización interna:* `Planning.GetCyclePlan` (`PLA-006`, `PLA-011`, `PLA-013`, solo lectura). *Invocada por:* **Informes** (`INF`, `INF-002`, `INF-003`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `PLA-006`, `PLA-011`.

### `Planning.FoodBudgetTracking`

- **ID semántico estable y propósito:** `Planning.FoodBudgetTracking` — Calcular en vivo el seguimiento presupuestario de Comida sobre una `Cuenta` ordinaria de `Efectivo` en un único ciclo (`PLA-012`).
- **Entradas y resultado:** Recibe la `Cuenta` de seguimiento y un único ciclo; devuelve los recursos del ciclo, el consumo propio en perímetro de caja, ritmo semanal, proyección y margen de cierre con su calificación de disponibilidad (`PLA-012`, `CUE-010`).
- **Validaciones locales:** Alcance a un único ciclo, separación conceptual de magnitudes, conciliación aplicable y tratamiento de ausencias (`PLA-012`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-001`, `CUE-003`, `CUE-005`, `CUE-006`, `CUE-010`) mediante `Accounts.GetAccount` y `Accounts.GetPosition`; **Ciclos** (`CIC`, `CIC-016`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` y `Cycles.CycleTimeline`; **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-014`, `MOV-017`) mediante `Movements.Query`, **Gastos** (`GAS`, `GAS-001`..`GAS-003`) y **Transferencias** (`TRA`, `TRA-001`) para los hechos del perímetro de caja; **Préstamos y Deudas** (`DEU`, `DEU-004`, `DEU-007`..`DEU-012`) mediante `Debts.GetObligation` para el estado lógico (`Vigente`/`Anulado`) de obligaciones internas y mediante `Debts.PositionsAtDate` exclusivamente para la exposición viva separada (`DEU-010`). *Reutilización interna:* `Planning.FundingExecution` cuando proceda (`PLA-009`, `PLA-010`). *Invocada por:* **Informes** (`INF`, `INF-003`, `INF-006`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `PLA-012`.

### `Planning.ManageAdvanceDraft`

- **ID semántico estable y propósito:** `Planning.ManageAdvanceDraft` — Gestionar el borrador anticipado único sin ciclo asignado (`PLA-013`).
- **Entradas y resultado:** Recibe la acción sobre el borrador anticipado y, cuando proceda, su contenido; devuelve el borrador actualizado, confirma su descarte o rechazo íntegro (`PLA-013`).
- **Validaciones locales:** Unicidad del borrador anticipado (`PLA-006`, `PLA-013`) y restricciones operativas y de alcance respecto a confirmación, pendientes, cálculos y vista anual (`PLA-007`, `PLA-011`, `PLA-013`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-020`) mediante `Cycles.ResolveCycle` únicamente cuando se solicite inicializar o referenciar el ciclo actual (`PLA-013`). *Reutilización interna:* `Planning.GetCyclePlan` (solo lectura del plan de ciclo actual al copiar o inicializar) y `Planning.PlanMargins` como referencia informativa del ciclo actual (`PLA-006`, `PLA-011`, `PLA-013`).
- **Requisitos asociados:** `PLA-006`, `PLA-013`.

### `Planning.ResolveAdvanceDraft`

- **ID semántico estable y propósito:** `Planning.ResolveAdvanceDraft` — Resolver de forma atómica el borrador anticipado al crear el primer ciclo o cerrar y abrir un nuevo ciclo (`PLA-013`).
- **Entradas y resultado:** Recibe el identificador del nuevo ciclo abierto y la decisión explícita sobre el borrador; devuelve el `Borrador` inicial del nuevo ciclo o revierte íntegramente (`PLA-013`).
- **Validaciones locales:** Atomicidad, conservación de contenido y eliminación condicionada al éxito (`PLA-013`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-013`, `CIC-014`, `CIC-019`) como límite transaccional común. *Reutilización interna:* `Planning.ManageCyclePlan` (`PLA-006`..`PLA-010`). *Invocada por:* `Cycles.CreateCycle` (`CIC-013`), `Cycles.CloseAndOpen` (`CIC-014`) y `PF-017` al habilitar el ciclo abierto final de la migración inicial (`Cycles.ImportHistoricalCycle`, `CIC-013`).
- **Requisitos asociados:** `PLA-006`..`PLA-010`, `PLA-013`.

### `Planning.EstimateExpenseForecast`

- **ID semántico estable y propósito:** `Planning.EstimateExpenseForecast` — Proveer en vivo una sugerencia editable de gasto anual y mensual por `Partida` (`PLA-014`).
- **Entradas y resultado:** recibe el ámbito de consulta, `Partida` y horizonte solicitados; devuelve los datos observados, cobertura (`Completa`, `Parcial` o `No disponible`), limitaciones y sugerencia cuando la cobertura relevante la permita (`PLA-014`, `INF-001`).
- **Validaciones locales:** usa los 12 meses calendario completos para la sugerencia anual y meses equivalentes de años anteriores para la mensual; calcula las hijas por separado y agrega en el padre sin doble cómputo; con cobertura incompleta expone datos y advertencia sin extrapolar automáticamente (`PLA-001`, `PLA-014`). No es `Planning.SuggestAmount` (`PLA-007`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-002`, `GAS-005`) mediante `Expenses.NetByClassification` y `Expenses.ManageHistoricalExpense`/consulta histórica para reutilizar los hechos y clasificación canónicos. *Consumida por:* `INF` para presentar el resultado sin duplicar el cálculo.
- **Requisitos asociados:** `GAS-002`, `GAS-005`, `PLA-001`, `PLA-014`, `INF-001`.

## Propiedad de cálculos

- **Consulta de planificación de ciclo y vista anual derivada:** `Planning.GetCyclePlan` (`PLA-005`..`PLA-008`, `PLA-010`, `PLA-013`), excluyendo el borrador anticipado en la vista anual y en cálculos.
- **Consumo neto por `Partida` en ciclo real:** `Planning.BudgetItemConsumption` (`PLA-004`), reutilizando la fórmula única de gasto neto de `GAS` (`Expenses.NetByClassification`, `GAS-002`) sin duplicarla y sin depender de posiciones de deuda de `DEU`.
- **Ejecución real de financiación presupuestaria:** `Planning.FundingExecution` (`PLA-009`, `PLA-010`), atribución automática en vivo de transferencias ordinarias `Activo` a `Partida`s raíz `Asignación de fondos` con destino exclusivo en el ciclo, estrictamente independiente de `Planning.BudgetItemConsumption` (`PLA-004`) y de `Planning.FoodBudgetTracking` (`PLA-012`).
- **Seguimiento de previsiones y sugerencia `P/N`:** `Planning.GetCyclePlan` y `Planning.SuggestAmount` (`PLA-007`), reutilizando `Planning.GetBudgetItem`, `Planning.BudgetItemConsumption` y `Accounts.GetPosition` (`CUE-006`).
- **Márgenes de planificación (base y de ciclo):** `Planning.PlanMargins` (`PLA-011`), reutilizando `Planning.GetCyclePlan` y consumiendo magnitudes salariales de `NOM` (`Payroll.NetAndDerived`, `NOM-006`, `NOM-007`), `Movements.Query` (`MOV-006`, `MOV-013`) e ingresos reales de `ING` (`ING-001`).
- **Indicadores presupuestarios de Comida en un único ciclo:** `Planning.FoodBudgetTracking` (`PLA-012`), reutilizando `Accounts.GetPosition` (`CUE-006`), `Cycles.CycleTimeline` (`CIC-016`, `CIC-020`), `Movements.Query`, `Debts.GetObligation` (`Vigente`/`Anulado`), `Debts.PositionsAtDate` (exclusivamente para la exposición viva separada `DEU-010`) y `Planning.FundingExecution` cuando proceda (`PLA-009`, `PLA-010`), sin duplicar el gasto neto global de `GAS` (`GAS-002`) ni los saldos de `DEU` (`DEU-007`, `DEU-010`).
- **Estimación de gasto anual y mensual:** `Planning.EstimateExpenseForecast` (`PLA-014`), reutilizando el gasto neto real de `Expenses.NetByClassification` y los gastos históricos de `Expenses.ManageHistoricalExpense`; INF consume este resultado sin recalcularlo.
- No calcula saldos bancarios ni posiciones: `Accounts.GetPosition` (`CUE-006`).
- No calcula saldos ni pendientes de obligaciones: `DEU` (`DEU-007`, `DEU-010`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** asignación por fecha y ciclo abierto (`Cycles.ResolveCycle`, `CIC-017`, `CIC-020`), `Mes financiado` (`CIC-015`), línea temporal (`Cycles.CycleTimeline`, `CIC-016`), separación de editabilidad frente a `Cycles.ValidateModificationWindow` (`CIC-008`, `CIC-022`, `PLA-008`), advertencia por planificación ausente o en `Borrador` al validar (`CIC-003`, `CIC-004`, `Cycles.ValidateCycle`), marcado de ciclos validados por cambios financieros en hechos asociados (`Cycles.MarkPending`, `CIC-008`, `CIC-009`, `CIC-011`) y resolución atómica del borrador anticipado desde `Cycles.CreateCycle` y `Cycles.CloseAndOpen` (`CIC-013`, `CIC-014`, `PLA-013`).
- **Cuentas (`CUE`):** elegibilidad y estado de cuentas destino exclusivas y de la `Cuenta` de seguimiento de Comida (`Accounts.GetAccount`, `CUE-003`, `CUE-005`, `CUE-008`, `PLA-005`, `PLA-010`, `PLA-012`), protección frente a desactivación de destinos exclusivos (`CUE-008`, `PLA-010`) y saldo real al corte (`Accounts.GetPosition`, `CUE-006`, `PLA-007`, `PLA-012`).
- **Movimientos (`MOV`):** generación y ciclo de vida de pendientes con relación funcional de origen (`MOV-003`, `MOV-013`, `MOV-014`), atribución automática (`PLA-010`), `Agrupador`es `Normal` y `Compartido` con herencia de `Partida` y protección de `Agrupador` `Abierto` frente a desactivación (`MOV-017`, `PLA-001`, `PLA-002`, `PLA-004`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** imputación opcional de `Partida` en `Gasto` (`GAS-001`), reutilización de la fórmula única de gasto neto (`GAS-002`) y devoluciones comerciales dentro y fuera del perímetro de caja de Comida (`GAS-003`, `PLA-004`, `PLA-012`).
- **Transferencias (`TRA`):** transferencias ordinarias (`TRA-001`) como vehículo de `Asignación de fondos` y financiación `F`, y tratamiento de la casilla booleana `Anticipo` vinculada a `DEU · Interna` (`PLA-009`, `PLA-010`, `PLA-012`).
- **Préstamos y Deudas (`DEU`):** asociación `Partida`–`Deuda` `Externa` mutuamente excluyente con `Agrupador` (`DEU-004`, `DEU-006`, `PLA-001`), exclusión presupuestaria de `DEU · Interna` únicamente en estado `Vigente` (`DEU-008`, `PLA-009`, `PLA-010`, `PLA-012`), `Devolución de préstamo` (`DEU-011`), `Aportación a gasto` y `Reembolso a participante` (`DEU-012`) y exposición viva separada (`DEU-010`).
- **Clasificación (`CLA`):** independencia total entre `Partida` y la jerarquía `Categoría` → `Subcategoría` / `Detalle` (`CLA-001`, `CLA-007`, `PLA-001`).
- **Nómina (`NOM`) e Ingresos (`ING`):** consumo de pagas ordinarias elegibles y nómina ordinaria real para los márgenes de planificación (`NOM-001`, `NOM-002`, `NOM-005`..`NOM-007`, `ING-001`, `PLA-011`).
- **Informes (`INF`):** consulta de planificación de ciclo y vista anual derivada (`Planning.GetCyclePlan`, `PLA-005`..`PLA-008`, `PLA-010`, `PLA-013`, sin invocar `Planning.ManageCyclePlan`), consulta de `Partida` (`Planning.GetBudgetItem`), ejecución real de financiación (`Planning.FundingExecution`, `PLA-009`, `PLA-010`), consumo por `Partida` (`Planning.BudgetItemConsumption`, `PLA-004`), márgenes (`Planning.PlanMargins`, `PLA-011`), vista de seguimiento de Comida (`Planning.FoodBudgetTracking`, `INF-006`), importe esencial mensual para `Meses de cobertura` (`INF-010`), vista transversal de pendientes (`INF-008`) y reutilización de cálculos propietarios (`INF-001`, `INF-003`, `INF-009`, `INF-013`).

## Invariantes (por referencia)

- Maestro de `Partida`, modelo **D′**, independencia, ciclo de vida y rechazo íntegro: `PLA-001`..`PLA-003`.
- Consumo neto por `Partida` en ciclo real y modalidades operativas: `PLA-004`, `PLA-005`.
- Planificación de ciclo, previsiones, vista anual derivada y sugerencia `P/N`: `PLA-006`, `PLA-007`.
- Ciclo de vida, editabilidad separada de `CIC`, generación de pendientes y exclusividad de destino: `PLA-008`..`PLA-010`.
- Márgenes de planificación, seguimiento presupuestario de Comida y borrador anticipado: `PLA-011`..`PLA-013`.
- Sugerencias de gasto anual y estacional, cobertura y agregación de `Partida`s padre/hija: `PLA-014`.
