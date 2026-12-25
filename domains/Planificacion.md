# Dominio: Planificación

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Nomenclatura:** «Partida presupuestaria» es el nombre funcional; «Partida» la abreviatura usada en el catálogo (`PLA-001`).
**Requisitos cubiertos:** `PLA-001`..`PLA-013` (`13` requisitos vigentes: maestro de `Partida`s `PLA-001`..`PLA-003`; planificación, consumo e indicadores `PLA-004`..`PLA-013`).

## Propósito

Proveer el maestro único de `Partida`s presupuestarias (modelo **D′**), gobernar la planificación de ciclo y el borrador anticipado, controlar la exclusividad de destinos y la generación asistida de transferencias pendientes, y calcular en vivo el consumo neto por `Partida`, las sugerencias `P/N`, los márgenes de planificación y el seguimiento presupuestario de Comida en un único ciclo.

## Entidades y conceptos del dominio

- **Partida presupuestaria (`Partida`):** identidad estable e inmutable, `Nombre` obligatorio editable, `Estado` (`Activa` / `Inactiva`) y comportamiento **D′** (`Single`, `Padre`, `Hija`), independiente de `CLA` (`PLA-001`, `PLA-002`).
- **Modalidad operativa:** `Gasto real` o `Asignación de fondos` (`PLA-005`).
- **Planificación de ciclo:** máximo una por ciclo, con identidad estable e inmutable, estado (`Borrador` / `Confirmada`), importes base y esencial mensuales, importes de ciclo, gastos previstos por periodo de `Mes financiado` y destinos exclusivos (`PLA-006`..`PLA-008`, `PLA-010`).
- **Borrador anticipado:** único borrador sin ciclo asignado para preparar cambios antes de abrir el siguiente ciclo (`PLA-013`).
- **Indicadores derivados en vivo:** consumo neto por `Partida` (`PLA-004`), vista anual derivada y sugerencias `P/N` (`PLA-007`), márgenes base y de ciclo (`PLA-011`) y seguimiento presupuestario de Comida (`PLA-012`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/planificacion.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Planning.CreateBudgetItem` | Crear `Partida` | Alta de `Partida` en el maestro único bajo modelo D′ | `PLA-001`..`PLA-003` |
| `Planning.UpdateBudgetItem` | Editar `Partida` | Edición de `Nombre` y relación `Padre`–`Hija` preservando identidad y restricciones | `PLA-001`..`PLA-003` |
| `Planning.SetBudgetItemStatus` | Gestionar estado de `Partida` | Activar o desactivar sin borrado físico previa verificación de dependencias | `PLA-002`, `PLA-003` |
| `Planning.ManageCyclePlan` | Gestionar planificación de ciclo | Alta, copia, edición en `Borrador`, modalidades, previsiones, destinos exclusivos y vista anual derivada | `PLA-005`..`PLA-008`, `PLA-010` |
| `Planning.ConfirmPlan` | Confirmar planificación | Cierre del plan del ciclo abierto, advertencia previa de duplicados y generación de pendientes | `PLA-005`, `PLA-008`..`PLA-010` |
| `Planning.ReopenDraft` | Retornar a borrador | Reversión controlada en ciclo abierto anulando pendientes nunca confirmados | `PLA-008`, `PLA-009` |
| `Planning.BudgetItemConsumption` | Calcular consumo | Consumo neto en vivo por `Partida` en ciclo real de ejecución | `PLA-001`, `PLA-004` |
| `Planning.SuggestAmount` | Sugerir importe `P/N` | Seguimiento de previsiones y cálculo en vivo de la sugerencia `P/N` para `Asignación de fondos` | `PLA-005`, `PLA-007`, `PLA-010` |
| `Planning.PlanMargins` | Calcular márgenes | Cálculo en vivo del margen base y del margen de ciclo | `PLA-006`, `PLA-011` |
| `Planning.FoodBudgetTracking` | Seguimiento de Comida | Recursos presupuestarios, consumo propio en perímetro de caja, ritmo semanal y proyección en un único ciclo | `PLA-012` |
| `Planning.ManageAdvanceDraft` | Gestionar borrador anticipado | Alta, copia del ciclo actual, edición y descarte manual del borrador sin ciclo | `PLA-006`, `PLA-013` |
| `Planning.ResolveAdvanceDraft` | Resolver borrador anticipado | Aplicación o descarte atómico del borrador anticipado al crear o abrir ciclo | `PLA-006`..`PLA-010`, `PLA-013` |

### `Planning.CreateBudgetItem`

- **ID semántico estable y propósito:** `Planning.CreateBudgetItem` — Dar de alta una `Partida` en el maestro único con identidad estable, `Nombre`, comportamiento **D′** (`Single`, `Padre` o `Hija`) y relación `Padre` opcional (`PLA-001`..`PLA-003`).
- **Entradas y resultado:** Recibe `Nombre`, comportamiento **D′** y `Padre` cuando proceda; devuelve la `Partida` creada en estado inicial `Activa` (con aviso no bloqueante si el nombre está duplicado) o rechazo íntegro (`PLA-001`..`PLA-003`).
- **Validaciones locales:** Obligatoriedad del `Nombre` y aviso por duplicado (`PLA-001`, `PLA-003`), validez del comportamiento **D′** (`PLA-001`), existencia y estado `Activa` del `Padre` cuando proceda (`PLA-002`, `PLA-003`), independencia respecto a clasificación (`PLA-001`) y rechazo íntegro (`PLA-003`).
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `PLA-001`..`PLA-003`.

### `Planning.UpdateBudgetItem`

- **ID semántico estable y propósito:** `Planning.UpdateBudgetItem` — Modificar el `Nombre` o las relaciones organizativas permitidas de una `Partida` preservando su identidad estable y la integridad del modelo **D′** (`PLA-001`..`PLA-003`).
- **Entradas y resultado:** Recibe el identificador de la `Partida` y los cambios solicitados; devuelve la `Partida` actualizada (con aviso no bloqueante ante nombre duplicado) o rechazo íntegro (`PLA-001`..`PLA-003`).
- **Validaciones locales:** Preservación de identidad inmutable (`PLA-001`, `PLA-002`), obligatoriedad de `Nombre` y aviso por duplicado (`PLA-001`, `PLA-003`), coherencia del modelo **D′** y del estado del `Padre` (`PLA-001`..`PLA-003`), y rechazo íntegro (`PLA-003`).
- **Dependencias de otros dominios:** **Préstamos y Deudas** (`DEU`, `DEU-004`) y **Movimientos** (`MOV`, `MOV-017`) cuando sea necesario preservar la exclusión mutua entre la asociación `Partida`–`Deuda` `Externa` y la imputación a `Agrupador` (`PLA-001`).
- **Requisitos asociados:** `PLA-001`..`PLA-003`.

### `Planning.SetBudgetItemStatus`

- **ID semántico estable y propósito:** `Planning.SetBudgetItemStatus` — Activar o desactivar una `Partida` sin borrado físico ni fusión, verificando dependencias activas (`PLA-002`, `PLA-003`).
- **Entradas y resultado:** Recibe el identificador de la `Partida` y el estado destino; devuelve la `Partida` con su estado actualizado o rechazo íntegro (`PLA-002`, `PLA-003`).
- **Validaciones locales:** Prohibición de borrado físico o fusión (`PLA-002`), bloqueo ante `Partida`s `Hija` activas al desactivar (`PLA-002`), bloqueo al reactivar bajo un `Padre` inactivo sin reactivación en cascada (`PLA-002`) y rechazo íntegro (`PLA-003`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`) para impedir la desactivación cuando exista un `Agrupador` en estado `Abierto` imputado a la `Partida` (conservando el vínculo histórico en `Cerrado`), y **Préstamos y Deudas** (`DEU`, `DEU-004`) u otros dominios con dependencias activas vinculadas (`PLA-002`).
- **Requisitos asociados:** `PLA-002`, `PLA-003`.

### `Planning.ManageCyclePlan`

- **ID semántico estable y propósito:** `Planning.ManageCyclePlan` — Crear, inicializar por copia o editar la planificación en `Borrador` del ciclo abierto (importes base y esencial, modalidades, importes de ciclo, destinos exclusivos y gastos previstos por periodo de `Mes financiado`), y derivar la vista anual sin maestro separado (`PLA-005`..`PLA-008`, `PLA-010`).
- **Entradas y resultado:** Recibe el ciclo objetivo (o consulta de vista anual), la acción (alta, copia, edición o consulta) y el contenido de planificación; devuelve la planificación en `Borrador` actualizada, la planificación en solo lectura si está bloqueada, la vista anual derivada o rechazo íntegro (`PLA-005`..`PLA-008`, `PLA-010`).
- **Validaciones locales:** Unicidad e identidad estable de la planificación por ciclo (`PLA-006`), editabilidad exclusiva en estado `Borrador` (`PLA-008`), validez de modalidades operativas (`PLA-005`), no solape de rangos de `Mes financiado` por `Partida` `Padre` (`PLA-007`), exclusividad de destino entre `Partida`s raíz de `Asignación de fondos` en el mismo ciclo (`PLA-010`), ausencia de simulación en periodos sin ciclo y distinción explícita ante ausencia (`PLA-007`, `CUE-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-006`, `CIC-013`, `CIC-015`, `CIC-020`) mediante `Cycles.ResolveCycle` y `Cycles.CycleTimeline` para determinar el ciclo abierto, el bloqueo por cierre efectivo y los `Mes financiado`s cubiertos (independiente de `Cycles.ValidateModificationWindow`, `CIC-022`); **Cuentas** (`CUE`, `CUE-003`, `CUE-008`) mediante `Accounts.GetAccount` para validar la elegibilidad de cada `Cuenta` destino de `Asignación de fondos` (`PLA-010`). *Invocada por:* reutilización interna en `Planning.ResolveAdvanceDraft`, y consumida en lectura por **Informes** (`INF`, `INF-001`, `INF-003`, `INF-011`).
- **Requisitos asociados:** `PLA-005`..`PLA-008`, `PLA-010`.

### `Planning.ConfirmPlan`

- **ID semántico estable y propósito:** `Planning.ConfirmPlan` — Confirmar la planificación del ciclo abierto (`Borrador → Confirmada`), bloquear su edición y generar de forma atómica las transferencias `Pendiente` de `Asignación de fondos`, advirtiendo sin bloquear ante posibles duplicados (`PLA-008`..`PLA-010`).
- **Entradas y resultado:** Recibe el identificador de la planificación del ciclo abierto y, cuando proceda, la confirmación tras advertencia de duplicados; devuelve la planificación en estado `Confirmada` junto con los movimientos `Pendiente` generados, o rechazo íntegro (`PLA-008`..`PLA-010`).
- **Validaciones locales:** Estado `Borrador` elegible (`PLA-008`), exclusividad de destinos y modalidades `Asignación de fondos` con importe positivo (`PLA-005`, `PLA-009`, `PLA-010`) y unicidad de `Pendiente` activo por ciclo, `Partida` raíz y destino (`PLA-009`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-006`, `CIC-014`, `CIC-020`) mediante `Cycles.ResolveCycle` para comprobar que el ciclo sigue abierto (separado de `Cycles.ValidateModificationWindow`, `CIC-022`) y fijar la fecha inicial prevista; **Cuentas** (`CUE`, `CUE-003`, `CUE-008`) mediante `Accounts.GetAccount` para revalidar las cuentas destino; **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-013`, `MOV-014`) y **Transferencias** (`TRA`, `TRA-001`) para emitir las transferencias ordinarias `Pendiente` con relación de origen y detectar transferencias previas en el ciclo abierto; **Préstamos y Deudas** (`DEU`, `DEU-008`, `DEU-011`) para excluir de la advertencia de duplicidad únicamente las transferencias con `DEU · Interna` `Vigente` y las `Devolución de préstamo`.
- **Requisitos asociados:** `PLA-005`, `PLA-008`..`PLA-010`.

### `Planning.ReopenDraft`

- **ID semántico estable y propósito:** `Planning.ReopenDraft` — Devolver a `Borrador` una planificación `Confirmada` mientras el ciclo permanezca abierto y ningún movimiento generado haya sido confirmado, anulando automáticamente sus pendientes (`PLA-008`, `PLA-009`).
- **Entradas y resultado:** Recibe el identificador de la planificación confirmada; devuelve la planificación en estado `Borrador` con sus movimientos `Pendiente` anulados conservando su relación de origen, o rechazo íntegro (`PLA-008`, `PLA-009`).
- **Validaciones locales:** Estado actual `Confirmada` y carácter reversible según las reglas de irreversibilidad (`PLA-008`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-006`) mediante `Cycles.ResolveCycle` para verificar que el ciclo permanece abierto (independiente de `Cycles.ValidateModificationWindow`, `CIC-022`); **Movimientos** (`MOV`, `MOV-008`, `MOV-013`, `MOV-014`) para comprobar que ningún movimiento generado ha sido confirmado en ningún momento y anular de forma atómica los `Pendiente` asociados preservando su vínculo histórico.
- **Requisitos asociados:** `PLA-008`, `PLA-009`.

### `Planning.BudgetItemConsumption`

- **ID semántico estable y propósito:** `Planning.BudgetItemConsumption` — Calcular en vivo el consumo neto por `Partida` (directo en `Single` o agregado desde sus `Hija`s en `Padre`) en el ciclo real de ejecución, reutilizando la fórmula única de gasto neto de `GAS` (`PLA-001`, `PLA-004`).
- **Entradas y resultado:** Recibe la `Partida` y el ciclo o ventana temporal consultada; devuelve el consumo neto calculado en vivo admitiendo valores negativos, sin almacenamiento manual ni doble cómputo (`PLA-004`).
- **Validaciones locales:** Aplicación del modelo **D′** (`Single`, `Padre`, `Hija`), exclusión de nodos agrupadores y prohibición de doble cómputo (`PLA-001`, `PLA-004`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-001`..`GAS-003`) para reutilizar la fórmula única de gasto neto sin duplicarla; **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-014`, `MOV-017`) para los hechos `Activo`s, la herencia de `Partida` desde `Agrupador` (`Normal` o `Compartido`) y las exclusiones de compras de terceros, padres `Split` y `Agrupador`es; **Préstamos y Deudas** (`DEU`, `DEU-006`, `DEU-011`, `DEU-012`) para incluir amortizaciones extraordinarias con `Partida` y operaciones de neteo elegibles y excluir obligaciones y movimientos internos de préstamo; **Ciclos** (`CIC`, `CIC-017`) mediante `Cycles.ResolveCycle` para la pertenencia al ciclo real. *Invocada por:* reutilización interna en `Planning.SuggestAmount`, y consumida por **Informes** (`INF`, `INF-002`, `INF-003`, `INF-010`).
- **Requisitos asociados:** `PLA-001`, `PLA-004`.

### `Planning.SuggestAmount`

- **ID semántico estable y propósito:** `Planning.SuggestAmount` — Evaluar en vivo las líneas de gastos previstos y calcular la sugerencia editable `P/N` para `Partida`s raíz de modalidad `Asignación de fondos` al corte de apertura del ciclo consultado (`PLA-007`, `PLA-010`).
- **Entradas y resultado:** Recibe la `Partida` raíz y el ciclo consultado ya iniciado; devuelve los importes de seguimiento de sus líneas y la sugerencia `P/N` (o `No aplicable`, `Parcial` / `No disponible`) sin sobrescribir ajustes manuales ni generar movimientos (`PLA-007`, `CUE-010`).
- **Validaciones locales:** Aplicabilidad exclusiva a `Partida`s raíz `Asignación de fondos` (`PLA-005`, `PLA-007`), ausencia de cálculo provisional en ciclos no iniciados ni en borrador anticipado (`PLA-007`, `PLA-013`), exclusividad de destino en el ciclo (`PLA-010`), reglas de completitud, subtotal `Parcial` y tratamiento explícito de ausencias (`PLA-007`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-006`, `CUE-010`) mediante `Accounts.GetPosition` para el saldo real firmado de la `Cuenta` exclusiva al corte de apertura del ciclo; **Ciclos** (`CIC`, `CIC-014`, `CIC-015`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` y `Cycles.CycleTimeline` para los ciclos cubiertos por `Mes financiado`, la ventana de ejecución, el corte de apertura y los periodos restantes. *Reutilización interna:* `Planning.BudgetItemConsumption` provee el gasto neto acumulado elegible dentro de la ventana hasta el corte (`PLA-004`).
- **Requisitos asociados:** `PLA-005`, `PLA-007`, `PLA-010`.

### `Planning.PlanMargins`

- **ID semántico estable y propósito:** `Planning.PlanMargins` — Calcular en vivo el margen base mensual y el margen de ciclo a partir de hechos reales acreditados, excluyendo simulaciones del borrador anticipado (`PLA-006`, `PLA-011`).
- **Entradas y resultado:** Recibe el mes o ciclo consultado; devuelve el margen base (con calificación de cobertura `Parcial` o `No disponible` cuando proceda) y el margen de ciclo (o `No disponible` si falta nómina ordinaria real) (`PLA-011`, `CUE-010`, `INF-001`).
- **Validaciones locales:** Selección exclusiva de hechos reales sin previsiones ni datos del borrador anticipado (`PLA-011`, `PLA-013`), independencia de amortizaciones extraordinarias respecto a los márgenes (`PLA-011`) y tratamiento explícito de ausencias y cobertura parcial (`PLA-011`, `CUE-010`, `INF-001`).
- **Dependencias de otros dominios:** **Nómina** (`NOM`, `NOM-001`, `NOM-002`, `NOM-005`..`NOM-007`) para las pagas ordinarias elegibles y sus netos resueltos por mes salarial; **Ingresos** (`ING`, `ING-001`) y **Movimientos** (`MOV`, `MOV-006`, `MOV-013`) para la nómina ordinaria real en estado `Activo` del ciclo; **Ciclos** (`CIC`, `CIC-013`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` para la delimitación temporal consultada. *Reutilización interna:* `Planning.ManageCyclePlan` provee el presupuesto base mensual y el presupuesto del ciclo (`PLA-006`).
- **Requisitos asociados:** `PLA-006`, `PLA-011`.

### `Planning.FoodBudgetTracking`

- **ID semántico estable y propósito:** `Planning.FoodBudgetTracking` — Calcular en vivo el seguimiento presupuestario de Comida sobre una `Cuenta` ordinaria de `Efectivo` en un único ciclo: recursos presupuestarios del ciclo, consumo propio en perímetro de caja, ritmo semanal y proyección de cierre (`PLA-012`).
- **Entradas y resultado:** Recibe la `Cuenta` de seguimiento y un único ciclo consultado; devuelve recursos del ciclo, consumo propio en el perímetro de caja, ritmo semanal, proyección y margen de cierre (o `No aplicable` / `No disponible` según apertura, días transcurridos y superación provisional), manteniendo diferenciados el saldo real y la exposición viva de préstamos internos (`PLA-012`, `CUE-010`).
- **Validaciones locales:** Cálculo estrictamente acotado a un único ciclo sin arrastres ni instantáneas (`PLA-012`), separación entre recursos presupuestarios, consumo propio en perímetro de caja, saldo real y exposición de préstamos internos (`PLA-012`), invariante de conciliación cuando resulte aplicable (`PLA-012`) y calificación explícita ante apertura posterior, días transcurridos nulos o superación provisional (`PLA-012`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-001`, `CUE-003`, `CUE-005`, `CUE-006`, `CUE-010`) mediante `Accounts.GetAccount` para validar la `Cuenta` y su `Fecha apertura`, y `Accounts.GetPosition` para la posición al corte de inicio y al corte actual del ciclo; **Ciclos** (`CIC`, `CIC-016`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` y `Cycles.CycleTimeline` para pertenencia al ciclo, duración real o provisional, días transcurridos e indicador de superación; **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-014`, `MOV-017`), **Gastos** (`GAS`, `GAS-001`..`GAS-003`) y **Transferencias** (`TRA`, `TRA-001`) para los hechos `Activo`s dentro del perímetro de caja de la `Cuenta` (excluyendo padres `Split`, `Agrupador`es y compras de terceros); **Préstamos y Deudas** (`DEU`, `DEU-004`, `DEU-007`..`DEU-012`) para distinguir el tratamiento especial de `DEU · Interna` en estado `Vigente` frente a `Anulado`, las `Devolución de préstamo`, las `Aportación a gasto` vinculadas o no vinculadas, los `Reembolso a participante` y la exposición viva separada (`DEU-010`). *Invocada por:* **Informes** (`INF`, `INF-003`, `INF-007`, `INF-010`).
- **Requisitos asociados:** `PLA-012`.

### `Planning.ManageAdvanceDraft`

- **ID semántico estable y propósito:** `Planning.ManageAdvanceDraft` — Gestionar el borrador anticipado único sin ciclo asignado (crear, inicializar copiando el ciclo actual, editar o descartar manualmente) sin confirmar ni generar movimientos `Pendiente` (`PLA-013`).
- **Entradas y resultado:** Recibe la acción sobre el borrador anticipado y, cuando proceda, su contenido; devuelve el borrador anticipado actualizado o confirma su descarte, o rechazo íntegro (`PLA-013`).
- **Validaciones locales:** Unicidad del borrador anticipado sin ciclo asignado (`PLA-006`, `PLA-013`), prohibición de confirmación, de generación de pendientes, de cálculo de sugerencias `P/N` o márgenes propios y de inclusión en la vista anual (`PLA-007`, `PLA-011`, `PLA-013`), y ausencia de histórico o plantillas (`PLA-013`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-020`) mediante `Cycles.ResolveCycle` únicamente cuando se solicite inicializar desde el ciclo actual o mostrar sus indicadores como referencia informativa (`PLA-013`). *Reutilización interna:* `Planning.ManageCyclePlan` y `Planning.PlanMargins` únicamente como referencia informativa del ciclo actual (`PLA-006`, `PLA-011`, `PLA-013`).
- **Requisitos asociados:** `PLA-006`, `PLA-013`.

### `Planning.ResolveAdvanceDraft`

- **ID semántico estable y propósito:** `Planning.ResolveAdvanceDraft` — Resolver de forma atómica el borrador anticipado al crear el primer ciclo o cerrar y abrir un nuevo ciclo, trasladando su contenido al `Borrador` del nuevo ciclo o descartándolo (`PLA-013`).
- **Entradas y resultado:** Recibe el identificador del nuevo ciclo abierto y la decisión explícita (utilizar el borrador o empezar de cero); devuelve el estado inicial del `Borrador` del nuevo ciclo tras eliminar el borrador anticipado, o revierte íntegramente preservando el borrador anticipado intacto ante fallo o cancelación (`PLA-013`).
- **Validaciones locales:** Atomicidad de la resolución sin estados parciales (`PLA-013`), conservación de importes introducidos manualmente al trasladar (`PLA-013`) y eliminación del borrador anticipado únicamente tras éxito (`PLA-013`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-001`, `CIC-013`, `CIC-014`, `CIC-019`) como límite transaccional común. *Reutilización interna:* `Planning.ManageCyclePlan` aplica los cálculos y validaciones ordinarias sobre la planificación en `Borrador` del nuevo ciclo (`PLA-006`..`PLA-010`). *Invocada por:* `Cycles.CreateCycle` (`CIC-013`) y `Cycles.CloseAndOpen` (`CIC-014`).
- **Requisitos asociados:** `PLA-006`..`PLA-010`, `PLA-013`.

## Propiedad de cálculos

- **Consumo neto por `Partida` en ciclo real:** `Planning.BudgetItemConsumption` (`PLA-004`), reutilizando la fórmula única de gasto neto de `GAS` (`GAS-002`) sin duplicarla.
- **Seguimiento de previsiones, vista anual derivada y sugerencia `P/N`:** `Planning.ManageCyclePlan` y `Planning.SuggestAmount` (`PLA-007`), reutilizando `Planning.BudgetItemConsumption` y `Accounts.GetPosition` (`CUE-006`).
- **Márgenes de planificación (base y de ciclo):** `Planning.PlanMargins` (`PLA-011`), consumiendo magnitudes salariales de `NOM` (`NOM-006`, `NOM-007`) e ingresos reales de `ING` (`ING-001`).
- **Indicadores presupuestarios de Comida en un único ciclo:** `Planning.FoodBudgetTracking` (`PLA-012`), reutilizando `Accounts.GetPosition` (`CUE-006`), `Cycles.CycleTimeline` (`CIC-016`, `CIC-020`) y los estados/hechos de `MOV`, `GAS`, `TRA` y `DEU`, sin duplicar el gasto neto global de `GAS` (`GAS-002`) ni los saldos de `DEU` (`DEU-007`, `DEU-010`).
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
- **Informes (`INF`):** vista de seguimiento de Comida (`INF-007`), importe esencial mensual para `Meses de cobertura` (`INF-011`), vista transversal de pendientes (`INF-009`) y reutilización de cálculos propietarios (`INF-001`, `INF-003`, `INF-010`).

## Invariantes (por referencia)

- Maestro de `Partida`, modelo **D′**, independencia, ciclo de vida y rechazo íntegro: `PLA-001`..`PLA-003`.
- Consumo neto por `Partida` en ciclo real y modalidades operativas: `PLA-004`, `PLA-005`.
- Planificación de ciclo, previsiones, vista anual derivada y sugerencia `P/N`: `PLA-006`, `PLA-007`.
- Ciclo de vida, editabilidad separada de `CIC`, generación de pendientes y exclusividad de destino: `PLA-008`..`PLA-010`.
- Márgenes de planificación, seguimiento presupuestario de Comida y borrador anticipado: `PLA-011`..`PLA-013`.
