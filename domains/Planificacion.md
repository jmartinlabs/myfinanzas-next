# Dominio: Planificación

**Estado:** Alineado con el catálogo consolidado (#38) · unidad 1.5 (maestro de Partida) y marco general del dominio (ola 4).
**Nomenclatura:** «Partida presupuestaria» es el nombre funcional; «Partida» la abreviatura; `BudgetItem` el nombre técnico. El catálogo usa «Partida» como abreviatura.
**Requisitos cubiertos:** `PLA-001`..`PLA-013` (maestro de Partida: `PLA-001`..`PLA-003`; planificación, consumo e indicadores: `PLA-004`..`PLA-013`).

## Propósito

Proveer el maestro de Partidas presupuestarias (modelo D′), gobernar la planificación de ciclo, la generación de pendientes de asignación de fondos, el borrador anticipado, el cálculo en vivo del consumo por Partida, los márgenes de planificación y el seguimiento presupuestario de Comida.

## Entidades y conceptos del dominio

- **Partida presupuestaria:** identidad estable, nombre, estado y comportamiento D′ (`Single`, `Padre` e `Hija`), con relación `Padre`–`Hija` gestionada en `PLA` (`PLA-001`, `PLA-002`).
- **Modalidades operativas:** `Gasto real` y `Asignación de fondos` (`PLA-005`).
- **Planificación de ciclo:** máximo una por ciclo, con identidad estable, estado (`Borrador` o `Confirmada`), importes base y esencial mensuales, importes de ciclo, destinos exclusivos y gastos previstos por periodos de aplicación (`PLA-006`..`PLA-008`, `PLA-010`).
- **Borrador anticipado:** único borrador sin ciclo asignado para preparar cambios antes de la apertura del siguiente ciclo (`PLA-013`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Planning.CreateBudgetItem` | Crear Partida | Alta en el maestro | `PLA-001`..`PLA-003` |
| `Planning.UpdateBudgetItem` | Editar Partida | Edición del maestro | `PLA-001`..`PLA-003` |
| `Planning.SetBudgetItemStatus` | Gestionar estado de Partida | Activar o desactivar verificando dependencias | `PLA-002`, `PLA-003` |
| `Planning.ManageCyclePlan` *(ola 4)* | Gestionar planificación de ciclo | Alta, copia, edición de importes, previsiones, destinos y vista anual | `PLA-005`..`PLA-008`, `PLA-010` |
| `Planning.ConfirmPlan` *(ola 4)* | Confirmar planificación | Bloqueo del plan del ciclo abierto y generación de pendientes | `PLA-008`..`PLA-010` |
| `Planning.ReopenDraft` *(ola 4)* | Retornar a borrador | Reversión controlada en ciclo abierto anulando pendientes | `PLA-008`, `PLA-009` |
| `Planning.BudgetItemConsumption` *(ola 4)* | Calcular consumo | Consumo neto por `Partida` en ciclo real | `PLA-001`, `PLA-004` |
| `Planning.SuggestAmount` *(ola 4)* | Sugerir importe | Sugerencia `P/N` para `Asignación de fondos` | `PLA-007`, `PLA-010` |
| `Planning.PlanMargins` *(ola 4)* | Calcular márgenes | Margen base y margen de ciclo | `PLA-006`, `PLA-011` |
| `Planning.FoodBudgetTracking` *(ola 4)* | Seguimiento de Comida | Recursos presupuestarios del ciclo, ritmo semanal y previsión de cierre | `PLA-012` |
| `Planning.ManageAdvanceDraft` *(ola 4)* | Gestionar borrador anticipado | Crear, editar o descartar el borrador sin ciclo | `PLA-013` |
| `Planning.ResolveAdvanceDraft` *(ola 4)* | Resolver borrador anticipado | Uso o descarte atómico al crear o abrir ciclo | `PLA-013` |

## Propiedad de cálculos

- **Consumo neto por `Partida`:** `Planning.BudgetItemConsumption` (`PLA-004`), consumiendo la fórmula única de gasto neto de Gastos (`GAS-002`) sin duplicarla.
- **Sugerencia `P/N` y seguimiento de previsiones:** `Planning.SuggestAmount` (`PLA-007`), consumiendo posiciones de `CUE` (`CUE-006`) y consumo de `PLA-004`.
- **Márgenes de planificación (base y de ciclo):** `Planning.PlanMargins` (`PLA-011`), consumiendo magnitudes salariales de Nómina (`NOM-006`, `NOM-007`).
- **Indicadores presupuestarios de Comida:** `Planning.FoodBudgetTracking` (`PLA-012`), consumiendo posiciones de `CUE` (`CUE-006`), gasto neto de `GAS` (`GAS-002`), anticipos pendientes de `TRA-ANT` (`TRA-ANT-003`) y tiempo de `CIC` (`CIC-016`, `CIC-020`).

## Relaciones con otros dominios

- **Clasificación:** independiente de `Categoría` y `Subcategoría` (`PLA-001`, `CLA-001`).
- **Ciclos:** pertenencia por ciclo y `Mes financiado`, separación de editabilidad frente a validación y resolución atómica del borrador anticipado al crear o abrir ciclo (`CIC-003`, `CIC-008`, `CIC-014`, `CIC-015`, `CIC-017`, `PLA-006`..`PLA-008`, `PLA-013`).
- **Cuentas:** destinos exclusivos de `Asignación de fondos`, saldo al corte y `Cuenta` de seguimiento de Comida (`CUE-003`, `CUE-006`, `CUE-008`, `PLA-005`, `PLA-007`, `PLA-010`, `PLA-012`).
- **Movimientos y Transferencias:** generación y confirmación de transferencias `Pendiente`, atribución automática y relación funcional de origen (`MOV-003`, `MOV-013`, `MOV-014`, `TRA-001`, `PLA-008`..`PLA-010`).
- **Gastos:** imputación opcional de `Partida` en `Gasto` y consumo de la fórmula única de gasto neto (`GAS-001`..`GAS-004`, `PLA-001`, `PLA-004`, `PLA-012`).
- **Anticipos:** exclusión de anticipos de la financiación presupuestaria y consumo del pendiente en Comida (`TRA-ANT-001`..`TRA-ANT-003`, `PLA-009`, `PLA-012`).
- **Deudas:** vínculo híbrido `Partida`–`Deuda` y protección histórica (`DEU-004`..`DEU-006`, `PLA-001`, `PLA-004`).
- **Nómina:** consumo de magnitudes salariales válidas para márgenes (`NOM-005`..`NOM-007`, `ING-001`, `PLA-011`).
- **Informes:** vista de seguimiento de Comida, importe esencial mensual para `Meses de cobertura` y reutilización de capacidades (`INF-007`, `INF-010`, `INF-011`, `PLA-006`, `PLA-012`).

## Invariantes (por referencia)

- Maestro de `Partida`, modelo D′, ciclo de vida y rechazo íntegro: `PLA-001`..`PLA-003`.
- Consumo neto por `Partida` y modalidades operativas: `PLA-004`, `PLA-005`.
- Planificación de ciclo, previsiones, `P/N` y vista anual: `PLA-006`, `PLA-007`.
- Ciclo de vida, generación de pendientes y exclusividad de destino: `PLA-008`..`PLA-010`.
- Márgenes, Comida y borrador anticipado: `PLA-011`..`PLA-013`.
