# Dominio: Gastos

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Requisitos cubiertos:** `GAS-001`..`005` (`5` requisitos vigentes).

## Propósito

Definir la estructura económica y el reconocimiento específico del `Gasto` (incluidos el `Split`, la compra pagada por tercero y la `Amortización extraordinaria`), proveer el propietario funcional único del cálculo en vivo del gasto neto por clasificación en ciclo real, gobernar las devoluciones de gasto y su capacidad devuelta pendiente, coordinar el registro atómico de un gasto propio con su financiación asociada y gestionar declaraciones de cobertura completa del gasto histórico por intervalo y ámbito (todo el histórico o una `Subcategoría`), sin duplicar la mecánica común de `MOV` ni las obligaciones de `DEU`.

## Entidades y conceptos del dominio

- **Gasto:** especialización económica de `Movimiento` (`MOV-006`) en sus variantes normativas, con atributo inmutable `Excluido del gasto general` (`GAS-001`).
- **Gasto histórico (`GASTO_HISTORICO`):** gasto acreditado anterior al inicio del seguimiento, propiedad de `GAS`, sin cuenta, ciclo financiero ni efecto sobre saldos (`GAS-005`).
- **Casilla `A reponer`:** marca booleana en gastos elegibles vinculada a `DEU · Interna` (`GAS-001`, `DEU-004`).
- **Gasto neto:** magnitud derivada en vivo según la fórmula única del producto (`GAS-002`).
- **Devolución de gasto:** `Transferencia` contextual vinculada a un gasto ordinario (`GAS-003`).
- **Capacidad devuelta pendiente:** magnitud derivada en vivo sobre un `Gasto` elegible (`GAS-003`).
- **Financiación asociada:** `Transferencia` ordinaria coordinada con el alta de un gasto ordinario propio (`GAS-004`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/gastos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Expenses.Recognize` | Reconocer gasto | Validar la estructura económica específica de cada variante de `Gasto` y determinar su tratamiento financiero | `GAS-001` |
| `Expenses.NetByClassification` | Calcular gasto neto | Proveer la fuente única en vivo del gasto neto por clasificación, `Partida` o `Agrupador` en ciclo real | `GAS-002` |
| `Expenses.ReturnCapacity` | Consultar capacidad devuelta | Calcular en vivo el importe devuelto y la capacidad devuelta pendiente de un `Gasto` | `GAS-003` |
| `Expenses.RegisterReturn` | Registrar devolución de gasto | Gestionar el alta, corrección y protecciones de `Devolución de gasto` reutilizando `Expenses.ReturnCapacity` | `GAS-003` |
| `Expenses.RegisterWithFinancing` | Registrar gasto con financiación | Coordinar atómicamente un gasto ordinario propio con su `Transferencia` de financiación asociada y su ciclo de vida | `GAS-004` |
| `Expenses.ManageHistoricalExpense` | Gestionar gasto histórico | Dar de alta, corregir, eliminar y consultar gastos acreditados anteriores al seguimiento, y confirmar o retirar la cobertura completa de un intervalo para todo el histórico o una `Subcategoría` | `GAS-005`, `INF-001` |

### `Expenses.Recognize`

- **ID semántico estable y propósito:** `Expenses.Recognize` — Validar la estructura económica y el reconocimiento específico de cada variante de `Gasto` (`GAS-001`).
- **Entradas y resultado:** Recibe la propuesta de `Gasto` y sus atributos y vínculos; devuelve la calificación económica validada o rechazo íntegro (`GAS-001`).
- **Validaciones locales:** Estructura, exclusiones, atributos inmutables y elegibilidad de variantes y `A reponer` conforme a `GAS-001`.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-005`, `MOV-006`, `MOV-010`, `MOV-013`, `MOV-017`, `MOV-018`) mediante `Movements.Query`, **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount`, **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) mediante `Classification.GetHierarchy`, **Planificación** (`PLA`, `PLA-001`) mediante `Planning.GetBudgetItem`, **Ciclos** (`CIC`, `CIC-017`, `CIC-022`) mediante `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow` *(el marcado de ciclos validados, `CIC-008`, `CIC-009`, `CIC-011`, corresponde a las operaciones de modificación en `MOV` y `GAS`, no a esta validación económica)*, y **Préstamos y Deudas** (`DEU`, `DEU-003`..`DEU-006`, `DEU-008`) para elegibilidad y protecciones aplicables.
- **Requisitos asociados:** `GAS-001`.

### `Expenses.NetByClassification`

- **ID semántico estable y propósito:** `Expenses.NetByClassification` — Proveer el propietario funcional único del cálculo en vivo del gasto neto por clasificación, `Partida` o `Agrupador` en ciclo real (`GAS-002`).
- **Entradas y resultado:** Recibe el ciclo real (o periodo compatible) y el ámbito opcional de consulta (eje de clasificación, `Partida` o `Agrupador`); devuelve el gasto neto calculado en vivo conforme a `GAS-002` (`MOV-017`, `PLA-004`).
- **Validaciones locales:** Criterios de inclusión, exclusión, signo y no duplicación de la fórmula única (`GAS-002`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-014`, `MOV-017`) mediante `Movements.Query` para hechos `Activo`s, aportaciones voluntarias en `Agrupador Normal` (`MOV-017`, `GAS-002`) y los subtipos de movimiento `Aportación a gasto` y `Reembolso a participante` referenciados normativamente en `DEU-012`, **Ciclos** (`CIC`, `CIC-017`) mediante `Cycles.ResolveCycle`, **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) mediante `Classification.GetHierarchy` y **Planificación** (`PLA`, `PLA-001`) mediante `Planning.GetBudgetItem` cuando el ámbito sea por `Partida` (solo lectura). *(No depende de posiciones de deuda de `DEU`.)* *Invocada por:* **Movimientos** (`MOV`, `MOV-017`), **Planificación** (`PLA`, `PLA-004`, `Planning.BudgetItemConsumption`) e **Informes** (`INF`, `INF-002`, `INF-004`, `INF-006`).
- **Requisitos asociados:** `GAS-002`.

### `Expenses.ReturnCapacity`

- **ID semántico estable y propósito:** `Expenses.ReturnCapacity` — Calcular en vivo el importe devuelto acumulado y la capacidad devuelta pendiente de un `Gasto` (`GAS-003`).
- **Entradas y resultado:** Recibe el identificador del `Gasto` (y, en corrección, la devolución excluida); devuelve ambas magnitudes o error explícito (`GAS-003`).
- **Validaciones locales:** Elegibilidad del gasto y exactitud monetaria conforme a `GAS-003`.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-014`) mediante `Movements.Query` para `Devolución de gasto` `Activo`s vinculadas. *Invocada por:* `Expenses.RegisterReturn` (reutilización interna).
- **Requisitos asociados:** `GAS-003`.

### `Expenses.RegisterReturn`

- **ID semántico estable y propósito:** `Expenses.RegisterReturn` — Gestionar el alta, la corrección, la anulación y las protecciones de las `Devolución de gasto` reutilizando `Expenses.ReturnCapacity` (`GAS-003`).
- **Entradas y resultado:** Recibe el `Gasto` original (o la devolución existente) y los datos de la operación; devuelve la devolución validada o rechazo íntegro (`GAS-003`).
- **Validaciones locales:** Elegibilidad contextual, límites de pagador, fecha e importe, atributos editables/inmutables y protecciones del original (`GAS-003`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`) mediante `Movements.Register`, `Movements.Correct` y `Movements.Annull`, **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount`, **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`, **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-002`, `GAS-CMP-003`) mediante `SharedExpenses.AllocateShares` para el recálculo y estado de coherencia del caso compartido, y **Préstamos y Deudas** (`DEU`, `DEU-007`..`DEU-009`) mediante `Debts.GetObligation` (para estado lógico `Vigente`/`Anulado`, vínculos de origen y protecciones) y `Debts.PositionsAtDate` (para magnitudes y situaciones derivadas cuando proceda). *Reutilización interna:* `Expenses.ReturnCapacity` (`GAS-003`).
- **Requisitos asociados:** `GAS-003`.

### `Expenses.RegisterWithFinancing`

- **ID semántico estable y propósito:** `Expenses.RegisterWithFinancing` — Coordinar de forma atómica un `Gasto` ordinario propio con su `Transferencia` de financiación asociada y su ciclo de vida (`GAS-004`).
- **Entradas y resultado:** Recibe la solicitud del gasto ordinario propio y los datos de financiación asociada; devuelve el par vinculado o rechazo íntegro (`GAS-004`).
- **Validaciones locales:** Elegibilidad del gasto, estructura del par vinculado y restricciones de corrección y anulación conforme a `GAS-004`.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`) mediante `Movements.Register`, `Movements.Correct` y `Movements.Annull`, **Transferencias** (`TRA`, `TRA-001`) mediante `Transfers.ExecuteOrdinary`, **Préstamos y Deudas** (`DEU`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`) mediante `Debts.GetObligation` (para estado lógico `Vigente`/`Anulado`, vínculos de origen y exclusiones mutuas de `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`) y `Debts.PositionsAtDate` (para magnitudes y situaciones derivadas cuando proceda), y **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-017`, `CIC-022`) mediante `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`. *Reutilización interna:* `Expenses.Recognize` (`GAS-001`).
- **Requisitos asociados:** `GAS-004`.

### `Expenses.ManageHistoricalExpense`

- **ID semántico estable y propósito:** `Expenses.ManageHistoricalExpense` — Dar de alta, corregir, eliminar y consultar `GASTO_HISTORICO` acreditados antes del inicio del seguimiento, y registrar o retirar una declaración de cobertura completa de un intervalo inclusivo para todo el histórico o una `Subcategoría` (`GAS-005`, `INF-001`).
- **Entradas y resultado:** recibe una acción y los datos del gasto histórico, filtros de consulta o los límites y ámbito de una declaración de cobertura; devuelve el registro, conjunto consultado o cobertura aplicable, o rechazo íntegro (`GAS-005`, `INF-001`).
- **Validaciones locales:** identidad estable, fecha estrictamente anterior al inicio del seguimiento, importe exacto, clasificación requerida, `Detalle` condicionado por `Categoría` y `Partida` opcional; una declaración cubre un intervalo inclusivo anterior al inicio del seguimiento para todo el histórico o una `Subcategoría` existente y solo existe tras confirmación expresa del propietario (`GAS-005`, `INF-001`, `CLA-001`, `CLA-007`, `PLA-001`). No requiere justificante adjunto.
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-014`) mediante `Cycles.ResolveCycle` solo para consultar el inicio del seguimiento; **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) mediante `Classification.GetHierarchy`; **Planificación** (`PLA`, `PLA-001`) mediante `Planning.GetBudgetItem` para una `Partida` opcional. En la importación inicial se invoca desde `PF-017` sin automatizar interacción de usuario.
- **Requisitos asociados:** `GAS-005`, `INF-001`.

## Propiedad de cálculos

- **Gasto neto (fórmula única por clasificación en ciclo real):** `Expenses.NetByClassification` (`GAS-002`).
- **Importe devuelto y capacidad devuelta pendiente:** `Expenses.ReturnCapacity` (`GAS-003`).
- **No calcula el coste común ni el reparto de casos compartidos:** `SharedExpenses.AllocateShares` (`GAS-CMP-001`).
- **No calcula saldos, pendientes ni excesos de obligaciones:** `Debts.PositionsAtDate` (`DEU-007`).
- **No calcula posiciones de cuentas:** `Accounts.GetPosition` (`CUE-006`).
- **No calcula el consumo por `Partida` ni indicadores propios de Comida:** `PLA` (`PLA-004`, `PLA-012`), que consumen `GAS-002`.

## Relaciones con otros dominios

- **Movimientos (`MOV`):** aporta la mecánica común de registro, estados, relaciones de origen, corrección, anulación, atomicidad, `Agrupador`es y `Participante`s (`MOV-002`, `MOV-003`, `MOV-005`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Cuentas (`CUE`):** elegibilidad de `Cuenta Origen`, `Cuenta Destino` y `Exterior` vía `Accounts.GetAccount`, e impacto real en posiciones vía `Accounts.GetPosition` (`CUE-002`, `CUE-004`, `CUE-006`).
- **Clasificación (`CLA`):** obligatoriedad de `Subcategoría` y `Detalle` condicionado (`Classification.GetHierarchy`, `CLA-001`, `CLA-007`).
- **Ciclos (`CIC`):** resolución del ciclo real (`Cycles.ResolveCycle`), ventana de modificación (`Cycles.ValidateModificationWindow`) y marcado de ciclos validados en las operaciones de modificación (`Cycles.MarkPending`) (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-017`, `CIC-022`).
- **Gastos compartidos (`GAS-CMP`):** subdominio dependiente de `GAS`; consume gastos propios, compras de terceros y devoluciones comerciales para calcular el coste común y el reparto (`GAS-CMP-001`, `GAS-CMP-002`, `GAS-CMP-003`).
- **Transferencias (`TRA`):** financiación ordinaria en `GAS-004` (`TRA-001`) y distinción frente a `Devolución de gasto` (`GAS-003`).
- **Préstamos y Deudas (`DEU`):** `A reponer`, exclusión mutua con `Anticipo`, cuotas ordinarias, `Amortización extraordinaria`, `Aportación a gasto` (incluyendo la distinción entre la voluntaria de `Agrupador Normal` en `MOV-017`/`GAS-002` y la liquidación de `DEU · Compartida`), `Reembolso a participante`, pendientes y protecciones (`DEU-003`..`DEU-009`, `DEU-011`, `DEU-012`).
- **Planificación (`PLA`) e Informes (`INF`):** consulta de `Partida` (`Planning.GetBudgetItem`, `PLA-001`) y consumo de `Expenses.NetByClassification` sin duplicar la fórmula (`PLA-001`, `PLA-004`, `PLA-012`, `INF-002`, `INF-004`, `INF-006`, `INF-008`, `INF-011`).
- **Ingresos (`ING`):** excluye `Devolución de gasto` y `Aportación a gasto` del concepto de ingreso económico (`ING-001`).

## Invariantes (por referencia)

- Estructura, variantes (`Split`, compra de tercero, `Amortización extraordinaria`), herencia y `Excluido del gasto general`: `GAS-001`.
- Fórmula única del gasto neto, ciclo real, valores negativos y exclusiones: `GAS-002`.
- Capacidad devuelta pendiente, limitación al pagador original y protecciones de devolución: `GAS-003`.
- Atomicidad, jerarquía derivada, estado `Pendiente` y reglas de edición/anulación con financiación asociada: `GAS-004`.
- Identidad, fecha anterior al seguimiento, clasificación y separación de saldos/cálculos registrados para `GASTO_HISTORICO`: `GAS-005`.
