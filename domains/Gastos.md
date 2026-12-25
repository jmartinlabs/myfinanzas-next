# Dominio: Gastos

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Requisitos cubiertos:** `GAS-001`..`GAS-003`, `GAS-005` (`4` requisitos vigentes).

## Propósito

Definir la estructura económica y el reconocimiento específico del `Gasto` (incluidos el `Split`, la compra pagada por tercero y la `Amortización extraordinaria`), proveer la fuente normativa única del gasto neto por clasificación en ciclo real, gobernar las devoluciones de gasto y su capacidad devuelta pendiente, y coordinar el registro atómico de un gasto propio con su financiación asociada, sin duplicar la mecánica común de `MOV` ni las obligaciones de `DEU`.

## Entidades y conceptos del dominio

- **Gasto:** especialización económica de `Movimiento` (`MOV-006`) con las variantes de gasto ordinario propio, compra pagada por tercero (`Pagado por`), `Split` (padre sin efecto financiero e hijos ordinarios propios) y `Amortización extraordinaria`, y el atributo inmutable `Excluido del gasto general` (`GAS-001`).
- **Casilla `A reponer`:** marca booleana en gastos ordinarios propios elegibles que gobierna su vínculo con `DEU · Interna` sin crear un subtipo ni duplicar el gasto (`GAS-001`, `DEU-004`).
- **Gasto neto:** magnitud económica derivada en vivo por clasificación y ciclo real según la fórmula única del producto (`GAS-002`).
- **Devolución de gasto:** `Transferencia` contextual (`MOV-006`) vinculada a un gasto ordinario propio o de tercero, limitada al pagador original (`GAS-003`).
- **Capacidad devuelta pendiente:** importe disponible para devolver de un `Gasto`, derivado en vivo a partir del importe original y sus devoluciones `Activo`s (`GAS-003`).
- **Financiación asociada:** `Transferencia` ordinaria coordinada de forma atómica con el alta de un gasto ordinario propio, opcionalmente marcada con `Anticipo` (`GAS-005`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/gastos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Expenses.Recognize` | Reconocer gasto | Validar la estructura económica específica de cada variante de `Gasto` y determinar su tratamiento financiero | `GAS-001` |
| `Expenses.NetByClassification` | Calcular gasto neto | Proveer la fuente única en vivo del gasto neto por clasificación y ciclo real | `GAS-002` |
| `Expenses.ReturnCapacity` | Consultar capacidad devuelta | Calcular en vivo el importe devuelto y la capacidad devuelta pendiente de un `Gasto` | `GAS-003` |
| `Expenses.RegisterReturn` | Registrar devolución de gasto | Gestionar el alta, corrección y protecciones de `Devolución de gasto` reutilizando `Expenses.ReturnCapacity` | `GAS-003` |
| `Expenses.RegisterWithFinancing` | Registrar gasto con financiación | Coordinar atómicamente un gasto ordinario propio con su `Transferencia` de financiación asociada y su ciclo de vida | `GAS-005` |

### `Expenses.Recognize`

- **ID semántico estable y propósito:** `Expenses.Recognize` — Validar la estructura económica y el reconocimiento específico de cada variante de `Gasto` (ordinario propio, compra pagada por tercero, `Split` padre/hijos y `Amortización extraordinaria`), determinando su elegibilidad y su efecto económico (`GAS-001`).
- **Entradas y resultado:** Recibe la propuesta de `Gasto` (con variante, atributos estructurales, importes y vínculos aplicables); devuelve la calificación económica validada —incluida la asignación inmutable de `Excluido del gasto general` y la herencia cuando corresponda— o rechazo íntegro (`GAS-001`).
- **Validaciones locales:** Estructura y exclusiones propias de cada variante (`Subtipo`, `Pagado por`, `Split` de un solo nivel sin efecto financiero en el padre, `Amortización extraordinaria`), aplicabilidad de la casilla `A reponer`, inmutabilidad de `Excluido del gasto general` y `Pagado por`, y reglas del `Agrupador` `Normal` frente a `Compartido` (`GAS-001`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-003`, `MOV-005`, `MOV-006`, `MOV-010`, `MOV-013`, `MOV-017`, `MOV-018`) para la mecánica común, catálogo de tipos/subtipos, `Agrupador`es y `Participante`s; **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount` para validar `Cuenta Origen` y `Exterior`; **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) para `Subcategoría` y `Detalle` condicionado; **Planificación** (`PLA`, `PLA-001`) para la elegibilidad de `Partida`; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-017`, `CIC-022`) mediante `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` para ciclo único en `Split`, ventana de compras de terceros y marcado selectivo; **Préstamos y Deudas** (`DEU`, `DEU-003`..`DEU-006`, `DEU-008`) para `A reponer`, cuotas ordinarias y `Amortización extraordinaria`.
- **Requisitos asociados:** `GAS-001`.

### `Expenses.NetByClassification`

- **ID semántico estable y propósito:** `Expenses.NetByClassification` — Proveer la fuente normativa única del cálculo en vivo del gasto neto por clasificación económica (`Categoría`/`Subcategoría` y `Detalle` cuando proceda) y ciclo real de ejecución (`GAS-002`).
- **Entradas y resultado:** Recibe el ciclo real (o periodo compatible) y el eje de clasificación opcional; devuelve el gasto neto calculado en vivo —admitiendo valores negativos con signo sin suelo en cero— conforme a la fórmula única del catálogo (`GAS-002`).
- **Validaciones locales:** Criterio de inclusión y exclusión de conceptos económicos del gasto neto, preservación de valores negativos con signo y no duplicación de neteos por vínculos con `DEU` (`GAS-002`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-014`, `MOV-017`) para los hechos en estado `Activo` y la herencia de clasificación; **Ciclos** (`CIC`, `CIC-017`) mediante `Cycles.ResolveCycle` para la atribución al ciclo real de ejecución; **Préstamos y Deudas** (`DEU`, `DEU-012`) para identificar `Aportación a gasto` y `Reembolso a participante` computables. *Reutilización interna:* `Expenses.Recognize` (`GAS-001`) y `Expenses.RegisterReturn` (`GAS-003`) delimitan la elegibilidad de gastos brutos propios y devoluciones propias. *Invocada por:* **Planificación** (`PLA`, `PLA-004`, `PLA-012`) e **Informes** (`INF`, `INF-002`, `INF-004`, `INF-007`, `INF-012`).
- **Requisitos asociados:** `GAS-002`.

### `Expenses.ReturnCapacity`

- **ID semántico estable y propósito:** `Expenses.ReturnCapacity` — Calcular en vivo el importe devuelto acumulado y la capacidad devuelta pendiente de un `Gasto` (`GAS-003`).
- **Entradas y resultado:** Recibe el identificador del `Gasto` (y, en corrección, la devolución a excluir opcionalmente); devuelve el importe devuelto `Activo` y la capacidad devuelta pendiente con exactitud al céntimo, o error explícito si el gasto no es elegible (`GAS-003`).
- **Validaciones locales:** Elegibilidad del gasto consultado (excluidos padre `Split` y `Amortización extraordinaria`) y exactitud monetaria sin redondeo silencioso (`GAS-003`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-014`) para obtener las `Devolución de gasto` en estado `Activo` vinculadas al gasto original. *Invocada por:* `Expenses.RegisterReturn` (reutilización interna).
- **Requisitos asociados:** `GAS-003`.

### `Expenses.RegisterReturn`

- **ID semántico estable y propósito:** `Expenses.RegisterReturn` — Gestionar el registro, la corrección, la anulación y las protecciones sobre el gasto original de las `Devolución de gasto` (de compra propia y de tercero), reutilizando `Expenses.ReturnCapacity` (`GAS-003`).
- **Entradas y resultado:** Recibe el `Gasto` original (o la devolución existente) y los datos de la operación (`Fecha`, `Importe`, `Concepto` y `Cuenta Destino` solo en compra propia); devuelve la devolución validada o rechazo íntegro (`GAS-003`).
- **Validaciones locales:** Admisibilidad contextual exclusiva desde gasto ordinario `Activo` (nunca `Amortización extraordinaria` ni padre `Split`), restricción al pagador original, coherencia de fecha respecto al gasto original, cota de importe contra la capacidad devuelta pendiente, atributos editables/inmutables y protecciones del gasto original mientras existan devoluciones `Activo`s (`GAS-003`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`) para la mecánica común, herencia, estados, atomicidad, corrección y anulación; **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount` para validar `Cuenta Destino` en compras propias; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` para la ventana de modificación y el marcado de ciclos validados; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`, `GAS-CMP-005`) para la admisibilidad con `Agrupador` cerrado y la consistencia del coste común; **Préstamos y Deudas** (`DEU`, `DEU-007`..`DEU-009`) para el reflejo en pendientes y coberturas sin bloquear devoluciones reales. *Reutilización interna:* `Expenses.ReturnCapacity` aporta en vivo la capacidad devuelta pendiente (`GAS-003`).
- **Requisitos asociados:** `GAS-003`.

### `Expenses.RegisterWithFinancing`

- **ID semántico estable y propósito:** `Expenses.RegisterWithFinancing` — Coordinar de forma atómica el alta de un `Gasto` ordinario propio junto con su `Transferencia` de financiación asociada (con o sin casilla `Anticipo`) y gobernar sus reglas específicas de confirmación, corrección y anulación (`GAS-005`).
- **Entradas y resultado:** Recibe la solicitud del gasto ordinario propio y los datos de su financiación asociada (importe elegido, estado inicial `Activo` o `Pendiente`, cuenta de origen y marca opcional `Anticipo`); devuelve el par vinculado con su jerarquía de origen derivada o rechazo íntegro (`GAS-005`).
- **Validaciones locales:** Elegibilidad del gasto (ordinario propio con `Pagado por` vacío, nunca padre `Split` ni `Amortización extraordinaria`), fijación de `Cuenta Destino` de la financiación a la `Cuenta Origen` del gasto, jerarquía de origen derivada, ausencia de `Agrupador` en la financiación y restricciones propias de corrección y anulación del par (`GAS-005`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`) para atomicidad, estado `Pendiente`, sus tres acciones admitidas y relaciones funcionales de origen; **Transferencias** (`TRA`, `TRA-001`) mediante `Transfers.ExecuteOrdinary` para la financiación ordinaria; **Préstamos y Deudas** (`DEU`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`) para la casilla opcional `Anticipo`, la exclusión mutua con `A reponer`, la situación mientras esté `Pendiente` y la anulación triple atómica; **Ciclos** (`CIC`, `CIC-017`, `CIC-022`) mediante `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow` para el ciclo actual y la ventana de confirmación, corrección y anulación. *Reutilización interna:* `Expenses.Recognize` valida la estructura económica del `Gasto` ordinario propio (`GAS-001`).
- **Requisitos asociados:** `GAS-005`.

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
- **Clasificación (`CLA`):** obligatoriedad de `Subcategoría` y `Detalle` condicionado (`CLA-001`, `CLA-007`).
- **Ciclos (`CIC`):** resolución del ciclo real (`Cycles.ResolveCycle`), ventana de modificación (`Cycles.ValidateModificationWindow`) y marcado de ciclos validados (`Cycles.MarkPending`) (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-017`, `CIC-022`).
- **Gastos compartidos (`GAS-CMP`):** subdominio dependiente de `GAS`; consume gastos propios, compras de terceros y devoluciones comerciales para calcular el coste común y el reparto (`GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`).
- **Transferencias (`TRA`):** financiación ordinaria en `GAS-005` (`TRA-001`) y distinción frente a `Devolución de gasto` (`GAS-003`).
- **Préstamos y Deudas (`DEU`):** `A reponer`, exclusión mutua con `Anticipo`, cuotas ordinarias, `Amortización extraordinaria`, `Aportación a gasto`, `Reembolso a participante`, pendientes y protecciones (`DEU-003`..`DEU-009`, `DEU-011`, `DEU-012`).
- **Planificación (`PLA`) e Informes (`INF`):** consumen `Expenses.NetByClassification` sin duplicar la fórmula (`PLA-001`, `PLA-004`, `PLA-012`, `INF-002`, `INF-004`, `INF-007`, `INF-009`, `INF-012`).
- **Ingresos (`ING`):** excluye `Devolución de gasto` y `Aportación a gasto` del concepto de ingreso económico (`ING-001`).

## Invariantes (por referencia)

- Estructura, variantes (`Split`, compra de tercero, `Amortización extraordinaria`), herencia y `Excluido del gasto general`: `GAS-001`.
- Fórmula única del gasto neto, ciclo real, valores negativos y exclusiones: `GAS-002`.
- Capacidad devuelta pendiente, limitación al pagador original y protecciones de devolución: `GAS-003`.
- Atomicidad, jerarquía derivada, estado `Pendiente` y reglas de edición/anulación con financiación asociada: `GAS-005`.
