# Dominio: Préstamos y Deudas

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Naturalezas:** `Externa`, `Interna` y `Compartida` (fijas, inmutables y nunca mezcladas entre sí).
**Requisitos cubiertos:** `DEU-001`..`DEU-012` (`12` requisitos vigentes).

## Propósito

Gobernar las obligaciones de naturalezas `Externa`, `Interna` y `Compartida` sin crear un nuevo tipo base de `Movimiento`: estructura e identidad estable, condiciones y caducidad operativa, apertura y vínculos, validación de cuotas ordinarias y amortizaciones extraordinarias, cálculo único en vivo de saldos/pendientes/excesos/situaciones por fecha de corte, operativas contextuales (`Devolución de préstamo`, `Aportación a gasto` y `Reembolso a participante`), correcciones/anulaciones y protección de dependencias de cuentas.

## Entidades y conceptos del dominio

- **Obligación (`DEU`):** entidad con identidad interna estable e inmutable y naturaleza fija (`Externa`, `Interna` o `Compartida`), sin eliminación física (`DEU-001`).
- **Deuda `Externa`:** pasivo financiero real fuera del maestro de Cuentas, con estado maestro `Activa`/`Inactiva`, condiciones informativas opcionales, apertura opcional y asociación híbrida con `Partida`s (`DEU-001`..`DEU-004`, `DEU-009`).
- **Préstamo `Interno` (`DEU · Interna`):** obligación operativa automática entre cuentas propias originada por las casillas `A reponer` (`Gasto`) o `Anticipo` (`Transferencia`), con estado lógico (`Vigente`/`Anulado`), caducidad operativa configurable y situación económica derivada (`DEU-001`..`DEU-004`, `DEU-009`).
- **Obligación `Compartida` (`DEU · Compartida`):** padre único por `Agrupador` `Compartido` e hijo único estable por par `(Agrupador, Participante)` (sin obligación del propietario ni nodos intermedios en `Movimientos`), con situación derivada independiente del cierre del caso (`DEU-001`, `DEU-003`, `DEU-004`, `DEU-009`).
- **Cuota ordinaria y `Amortización extraordinaria`:** gastos de `Deuda` `Externa` con reglas específicas de vinculación y reducción de capital (`DEU-005`, `DEU-006`).
- **Operativas contextuales de `Transferencia`:** `Devolución de préstamo` (`DEU-011`), `Aportación a gasto` y `Reembolso a participante` (`DEU-012`).
- **Magnitudes derivadas en vivo por fecha de corte:** `Capital pendiente`, `Pendiente interno`, `Coste común(D)`, `Cuota(D)`, `Cobertura neta(D)`, `Importe a cobrar(D)`, `Importe a devolver(D)`, excesos sobrevenidos y situaciones derivadas (`DEU-007`, `DEU-009`, `DEU-010`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/deudas.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Debts.ManageObligation` | Gestionar obligación | Ciclo de vida, condiciones, apertura, vínculos, caducidad, reactivación y protecciones de obligaciones en las tres naturalezas | `DEU-001`..`DEU-004`, `DEU-008`, `DEU-009` |
| `Debts.ValidateInstallment` | Validar cuota ordinaria | Validar vinculación, desglose exacto, corrección y revalidación de capital en cuotas de `Deuda` `Externa` | `DEU-004`, `DEU-005`, `DEU-007`, `DEU-008` |
| `Debts.ValidateExtraordinaryAmortization` | Validar amortización extraordinaria | Validar vinculación, exclusiones, corrección y revalidación de capital en amortizaciones extraordinarias | `DEU-004`, `DEU-006`..`DEU-008` |
| `Debts.PositionsAtDate` | Consultar saldos y situaciones | Fuente única en vivo de saldos, pendientes, coberturas, excesos y situaciones derivadas por fecha de corte en tres bloques separados | `DEU-007`, `DEU-009`, `DEU-010` |
| `Debts.RegisterInternalRepayment` | Registrar devolución de préstamo | Gestionar el alta, corrección y anulación de `Devolución de préstamo` en `DEU · Interna` | `DEU-007`..`DEU-009`, `DEU-011` |
| `Debts.RegisterSharedSettlement` | Registrar liquidación compartida | Gestionar el alta, corrección y anulación de `Aportación a gasto` y `Reembolso a participante` | `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012` |
| `Debts.ValidateAccountDependencies` | Validar dependencias de cuentas | Comprobar si una obligación `DEU` bloquea la desactivación de una `Cuenta` en `CUE-008` | `DEU-009` |

### `Debts.ManageObligation`

- **ID semántico estable y propósito:** `Debts.ManageObligation` — Gobernar la creación, edición, vínculos, condiciones informativas, apertura, reglas de caducidad, estado maestro (`Externa`), activación/desmarcado/reactivación lógica (`Interna`), reactivación explícita por caducidad, sincronización automática de hijos (`Compartida`) y protecciones sobre el movimiento original e hijos con histórico (`DEU-001`..`DEU-004`, `DEU-008`, `DEU-009`).
- **Entradas y resultado:** Recibe la naturaleza y la acción sobre la obligación o su vínculo (alta/edición de `Externa`, cambio de estado maestro, configuración de caducidad, marcado/desmarcado/reactivación de `A reponer` o `Anticipo`, anulación/corrección del original, o sincronización de hijo `Compartida`); devuelve la obligación actualizada con su identidad estable (con advertencias aplicables) o rechazo íntegro (`DEU-001`..`DEU-004`, `DEU-008`, `DEU-009`).
- **Validaciones locales:** Inmutabilidad de naturaleza e identidad sin borrado físico (`DEU-001`), condiciones aplicables por naturaleza (`DEU-002`), apertura y editabilidad según actividad vinculada (`DEU-003`), exclusividad `Partida`–`Deuda` frente a `Agrupador`, unicidad de origen interno, exclusión mutua `A reponer`/`Anticipo` y unicidad `(Agrupador, Participante)` sin deuda del propietario (`DEU-004`), reglas de desmarcado/reactivación, anulación triple atómica y protecciones de corrección del original y de hijos con histórico (`DEU-008`, `DEU-009`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`) para los movimientos originales, estados, atomicidad, `Agrupador`es y `Participante`s; **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-009`, `PLA-010`, `PLA-012`) para la asociación `Partida`–`Deuda` y efectos de estado sobre presupuesto; **Gastos** (`GAS`, `GAS-001`, `GAS-003`, `GAS-005`) para elegibilidad del gasto original, devoluciones `Activo`s y coordinación de financiación; **Transferencias** (`TRA`, `TRA-001`) para elegibilidad de la casilla `Anticipo`; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-007`) para sincronización de hijos y cierre en cascada; **Cuentas** (`CUE`, `CUE-008`, `CUE-010`) para cuentas protegidas `Activa`s al reactivar y tratamiento de ausencias; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-013`, `CIC-014`, `CIC-017`, `CIC-020`, `CIC-022`) mediante `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` para ciclo actual, caducidad derivada al cierre y marcado selectivo. *Reutilización interna:* `Debts.PositionsAtDate` aporta el capital pendiente para la advertencia al desactivar `Externa`, la situación derivada al reactivar `Interna` y los límites de corrección del original (`DEU-007`..`DEU-009`).
- **Requisitos asociados:** `DEU-001`..`DEU-004`, `DEU-008`, `DEU-009`.

### `Debts.ValidateInstallment`

- **ID semántico estable y propósito:** `Debts.ValidateInstallment` — Validar las cuotas ordinarias de `Deuda` `Externa` (alta y corrección), garantizando la elegibilidad de `Partida`–`Deuda`, la exactitud del desglose y la preservación de `Capital pendiente >= 0` (`DEU-004`, `DEU-005`, `DEU-007`, `DEU-008`).
- **Entradas y resultado:** Recibe el `Gasto` ordinario propio propuesto o en corrección con su `Partida` y desglose (`Capital amortizado`, `Intereses`, `Otros costes`); devuelve la `Deuda` derivada no editable y la validación íntegra o rechazo atómico (`DEU-005`, `DEU-008`).
- **Validaciones locales:** Derivación de la `Deuda` desde la `Partida` asociada, exclusión de operaciones no elegibles (`Agrupador`, `Pagado por`, padre `Split`, `Amortización extraordinaria`), exactitud al céntimo y suma exacta del desglose, y conservación de `Deuda`/`Partida` existente en corrección frente a nueva selección `Activa` (`DEU-004`, `DEU-005`, `DEU-008`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-001`, `GAS-002`) para elegibilidad del gasto ordinario y cómputo íntegro como gasto económico; **Planificación** (`PLA`, `PLA-001`) para la `Partida` imputada; **Clasificación** (`CLA`, `CLA-001`) para la obligatoriedad de `Subcategoría`; **Movimientos** (`MOV`, `MOV-009`, `MOV-010`) para atomicidad y corrección; **Ciclos** (`CIC`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` para la ventana de modificación. *Reutilización interna:* `Debts.PositionsAtDate` revalida en vivo `Capital pendiente >= 0` en todas las fechas afectadas (`DEU-007`, `DEU-008`).
- **Requisitos asociados:** `DEU-004`, `DEU-005`, `DEU-007`, `DEU-008`.

### `Debts.ValidateExtraordinaryAmortization`

- **ID semántico estable y propósito:** `Debts.ValidateExtraordinaryAmortization` — Validar el alta y la corrección de una `Amortización extraordinaria` sobre una `Deuda` `Externa`, excluyendo desglose de intereses, `Agrupador`, devoluciones y préstamos internos (`DEU-004`, `DEU-006`..`DEU-008`).
- **Entradas y resultado:** Recibe el `Gasto` con `Subtipo = Amortización extraordinaria`, `Deuda` directa o `Partida` asociada y datos de ejecución; devuelve la validación con la `Deuda` vinculada o rechazo íntegro (`DEU-006`, `DEU-008`).
- **Validaciones locales:** Reglas de vinculación directa o derivada por `Partida` (rechazando `Partida` sin `Deuda` asociada), prohibición de `Agrupador`, `Devolución de gasto`, financiación asociada y `DEU · Interna`, y conservación de `Deuda`/`Partida` ya presente en corrección (`DEU-004`, `DEU-006`, `DEU-008`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-001`..`GAS-003`, `GAS-005`) para la variante de gasto, exclusión de devoluciones y de financiación asociada; **Movimientos** (`MOV`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-017`) para `Subtipo`, atomicidad y prohibición de `Agrupador`; **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount` para validar `Cuenta Origen` `Efectivo` `Activa` con `Permite salida a Exterior`; **Clasificación** (`CLA`, `CLA-001`) para `Subcategoría` obligatoria; **Planificación** (`PLA`, `PLA-001`, `PLA-004`) para `Partida` opcional y consumo presupuestario; **Ciclos** (`CIC`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` para la ventana de modificación. *Reutilización interna:* `Debts.PositionsAtDate` revalida en vivo `Capital pendiente >= 0` (`DEU-007`, `DEU-008`).
- **Requisitos asociados:** `DEU-004`, `DEU-006`..`DEU-008`.

### `Debts.PositionsAtDate`

- **ID semántico estable y propósito:** `Debts.PositionsAtDate` — Proveer la fuente única en vivo de saldos, pendientes, coberturas, excesos sobrevenidos y situaciones derivadas a cualquier fecha de corte `D` para las tres naturalezas, exponiéndolos en tres bloques estrictamente separados sin mezclarlos ni sumar entre ciclos (`DEU-007`, `DEU-009`, `DEU-010`).
- **Entradas y resultado:** Recibe la naturaleza (o solicitud completa), el identificador opcional de obligación y la fecha de corte `D` (con la convención de inicio de ciclo cuando proceda); devuelve las magnitudes derivadas en vivo (o `Sin informar` / `No disponible` explícitos), la situación derivada, el ciclo de origen separado de la fecha real de caja y la navegación relacional no aditiva (`DEU-007`, `DEU-009`, `DEU-010`).
- **Validaciones locales:** Exactitud al céntimo sin redondeo silencioso, corte temporal consistente sin mezcla temporal en `Compartida`, no compensación entre hijos del padre compartido, no suma entre las tres naturalezas ni entre ciclos, y terminología única de situaciones derivadas por naturaleza (`DEU-007`, `DEU-009`, `DEU-010`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`) para los hechos en estado `Activo` y las relaciones funcionales; **Gastos** (`GAS`, `GAS-003`) para devoluciones comerciales elegibles; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-005`) mediante `SharedExpenses.AllocateShares` para `Coste común(D)` y `Cuota(D)` sin versionado histórico del acuerdo; **Cuentas** (`CUE`, `CUE-006`, `CUE-010`) para la convención de corte y la declaración explícita de ausencias; **Ciclos** (`CIC`, `CIC-017`, `CIC-020`) mediante `Cycles.ResolveCycle` para la referencia temporal y distinción entre ciclo de origen y fecha real. *Invocada por:* `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`, `Debts.RegisterInternalRepayment`, `Debts.RegisterSharedSettlement` y `Debts.ValidateAccountDependencies` (reutilización interna), e **Informes** (`INF`, `INF-002`, `INF-004`, `INF-009`, `INF-010`, `INF-014`).
- **Requisitos asociados:** `DEU-007`, `DEU-009`, `DEU-010`.

### `Debts.RegisterInternalRepayment`

- **ID semántico estable y propósito:** `Debts.RegisterInternalRepayment` — Gestionar el alta, la corrección y la anulación de la `Transferencia` contextual `Devolución de préstamo` sobre un préstamo interno `Vigente` en situación `Pendiente` (`DEU-011`, `DEU-008`).
- **Entradas y resultado:** Recibe la obligación interna objetivo (o devolución existente) y los datos de ejecución (`Fecha`, `Importe`, `Concepto` y `Cuenta Origen` cuando el origen sea `Gasto`); devuelve la devolución validada o rechazo íntegro (`DEU-008`, `DEU-011`).
- **Validaciones locales:** Admisibilidad exclusiva en situación `Pendiente` (nunca `Pendiente de desembolso`, `Liquidado`, `Caducado` ni `Anulado`), fijación de cuentas según el origen (`Transferencia` frente a `Gasto`), ausencia de `Subcategoría`, `Partida` y `Agrupador`, cota de importe contra `Pendiente interno` (y tolerancia sin empeoramiento ante exceso sobrevenido en corrección) y atributos editables/inmutables (`DEU-008`, `DEU-009`, `DEU-011`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-017`) para mecánica común, atomicidad, corrección, anulación y prohibición de `Agrupador`; **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount` para validar `Cuenta Origen` en origen `Gasto`; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` para la ventana de modificación y marcado de ciclos validados; **Planificación** (`PLA`, `PLA-004`, `PLA-012`) para no afectar al consumo de `Partida` y restaurar recursos de Comida cuando proceda. *Reutilización interna:* `Debts.PositionsAtDate` aporta en vivo `Pendiente interno` y situación derivada (`DEU-007`, `DEU-009`).
- **Requisitos asociados:** `DEU-007`..`DEU-009`, `DEU-011`.

### `Debts.RegisterSharedSettlement`

- **ID semántico estable y propósito:** `Debts.RegisterSharedSettlement` — Gestionar el alta, la corrección y la anulación de las `Transferencia`s contextuales `Aportación a gasto` y `Reembolso a participante` en `DEU · Compartida`, incluido el vínculo opcional inmutable de una aportación a un `DEU · Interna` de origen `Gasto` (`DEU-012`, `DEU-004`, `DEU-008`).
- **Entradas y resultado:** Recibe la obligación hija `(Agrupador, Participante)` (o liquidación existente), la modalidad (`Aportación a gasto` o `Reembolso a participante`), los datos económicos (`Fecha`, `Importe`, `Concepto`, cuenta aplicable) y el vínculo opcional a `DEU · Interna` al alta en `Aportación a gasto`; devuelve la liquidación validada (con advertencia no bloqueante si la aportación supera el `Importe a cobrar`) o rechazo íntegro (`DEU-008`, `DEU-012`).
- **Validaciones locales:** Admisibilidad de ambas operaciones incluso con `Agrupador` cerrado, prohibición de `Reembolso a participante` en `Agrupador` `Normal` o sin `Importe a devolver > 0`, advertencia no bloqueante al superar `Importe a cobrar` en aportación, requisitos e inmutabilidad del vínculo opcional con `DEU · Interna` de origen `Gasto`, e invariante de cobertura y tolerancia sin empeoramiento ante excesos o coberturas negativas sobrevenidas (`DEU-004`, `DEU-008`, `DEU-012`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`) para mecánica común, herencia, atomicidad, corrección, anulación y variante voluntaria en `Agrupador` `Normal`; **Cuentas** (`CUE`, `CUE-002`, `CUE-004`) mediante `Accounts.GetAccount` para validar `Cuenta Destino` o `Cuenta Origen` `Efectivo` `Activa`; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`) para la admisibilidad con caso cerrado; **Gastos** (`GAS`, `GAS-002`) para el impacto en gasto neto propio; **Planificación** (`PLA`, `PLA-012`) para restauración de recursos de Comida en aportaciones vinculadas; **Ciclos** (`CIC`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`) mediante `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` para la ventana de modificación y el marcado de ciclos validados. *Reutilización interna:* `Debts.PositionsAtDate` provee en vivo `Cobertura neta`, `Importe a cobrar`, `Importe a devolver` y `Pendiente interno` vinculado (`DEU-007`, `DEU-009`).
- **Requisitos asociados:** `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012`.

### `Debts.ValidateAccountDependencies`

- **ID semántico estable y propósito:** `Debts.ValidateAccountDependencies` — Determinar si existen obligaciones `DEU` que bloqueen la desactivación de una `Cuenta` en `CUE-008` (`DEU-009`).
- **Entradas y resultado:** Recibe el identificador de la `Cuenta` evaluada; devuelve si está protegida por algún préstamo `DEU · Interna` `Vigente` en situación `Pendiente` (identificando la cuenta o cuentas protegidas según origen `Transferencia` o `Gasto`), confirmando que `DEU · Compartida` no bloquea cuentas (`DEU-009`).
- **Validaciones locales:** Regla de bloqueo selectivo por naturaleza, estado lógico y situación derivada (liberando el bloqueo en `Liquidado`, `Caducado` y `Anulado`, y manteniendo `Compartida` sin bloqueo de cuentas) (`DEU-009`).
- **Dependencias de otros dominios:** Ninguna adicional (en `Pendiente de desembolso`, la protección recae sobre la `Transferencia` `Pendiente` evaluada por `MOV`). *Reutilización interna:* `Debts.PositionsAtDate` determina la situación derivada vigente de los préstamos internos (`DEU-007`, `DEU-009`). *Invocada por:* **Cuentas** (`CUE`, `CUE-008`) mediante `Accounts.SetStatus`.
- **Requisitos asociados:** `DEU-009`.

## Propiedad de cálculos

- **`Capital pendiente` (`Externa`), `Pendiente interno` y exceso sobrevenido (`Interna`), `Cobertura neta(D)`, `Importe a cobrar(D)`, `Importe a devolver(D)` y totales separados del padre (`Compartida`):** `Debts.PositionsAtDate` (`DEU-007`, `DEU-010`).
- **Situaciones derivadas en vivo de las tres naturalezas:** `Debts.PositionsAtDate` (`DEU-009`, `DEU-010`).
- **No calcula `Coste común` ni cuotas del reparto compartido:** consume `SharedExpenses.AllocateShares` (`GAS-CMP-001`).
- **No calcula gasto neto ni saldos bancarios:** `Expenses.NetByClassification` (`GAS-002`) y `Accounts.GetPosition` (`CUE-006`).
- **No duplica las reglas propias de `Agrupador` `Normal`:** `MOV` (`MOV-017`) y `GAS` (`GAS-002`).

## Relaciones con otros dominios

- **Movimientos (`MOV`):** hechos base, estados, relaciones de origen, atomicidad, corrección, anulación, `Agrupador`es y `Participante`s sin crear nodos intermedios `DEU` (`MOV-002`, `MOV-006`, `MOV-008`..`MOV-010`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Cuentas (`CUE`):** elegibilidad y validación de cuentas (`Accounts.GetAccount`), impacto en posiciones (`Accounts.GetPosition`), tratamiento explícito de ausencias (`CUE-010`) y protección frente a desactivación (`Accounts.SetStatus`, `CUE-008`, `DEU-009`).
- **Ciclos (`CIC`):** ciclo actual (`Cycles.ResolveCycle`), ventana de modificación (`Cycles.ValidateModificationWindow`), marcado selectivo (`Cycles.MarkPending`) y caducidad derivada al cierre efectivo (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-013`, `CIC-014`, `CIC-017`, `CIC-020`, `CIC-022`).
- **Gastos (`GAS`):** gastos elegibles (`A reponer`, cuota ordinaria, `Amortización extraordinaria`), devoluciones comerciales (`GAS-003`), financiación asociada (`GAS-005`) y gasto neto (`GAS-002`).
- **Gastos compartidos (`GAS-CMP`):** consume `SharedExpenses.AllocateShares` para `Coste común(D)` y `Cuota(D)`, ejecuta la cascada de cierre (`GAS-CMP-004`) y asume la liquidación delegada del caso compartido (`GAS-CMP-001`, `GAS-CMP-005`, `GAS-CMP-007`).
- **Transferencias (`TRA`):** casilla `Anticipo` (`TRA-001`) y las tres modalidades contextuales propias (`Devolución de préstamo`, `Aportación a gasto`, `Reembolso a participante`).
- **Clasificación (`CLA`):** obligatoriedad de `Subcategoría` y `Detalle` heredado (`CLA-001`, `CLA-007`).
- **Planificación (`PLA`):** asociación híbrida `Partida`–`Deuda` (`PLA-001`, `PLA-002`), consumo presupuestario (`PLA-004`) y efectos de `Interna`/`Aportación a gasto` en planificación y Comida (`PLA-009`, `PLA-010`, `PLA-012`).
- **Ingresos (`ING`):** exclusión de `Devolución de préstamo` y `Aportación a gasto` (`ING-001`).
- **Informes (`INF`):** consumo en vivo de los tres bloques estrictamente separados sin suma entre naturalezas ni entre ciclos (`INF-002`, `INF-004`, `INF-009`, `INF-010`, `INF-012`, `INF-014`).

## Invariantes (por referencia)

- Naturalezas fijas sin mezcla, identidad estable y estructura sin nodos intermedios: `DEU-001`.
- Condiciones informativas y caducidad operativa: `DEU-002`.
- Apertura, importe inicial, fecha de inicio y ventana de alta: `DEU-003`.
- Vínculos de origen, exclusividad `Partida`–`Deuda` vs `Agrupador` y jerarquías no aditivas: `DEU-004`.
- Cuotas ordinarias y amortizaciones extraordinarias de deuda externa: `DEU-005`, `DEU-006`.
- Cálculo en vivo por fecha de corte y prohibición de mezcla temporal: `DEU-007`.
- Correcciones, anulaciones, excesos/coberturas negativas sobrevenidas y protecciones: `DEU-008`.
- Estados, situaciones derivadas, reactivaciones y protección de cuentas (`CUE-008`): `DEU-009`.
- Consultas en tres bloques estrictamente separados: `DEU-010`.
- Operativas contextuales (`Devolución de préstamo`, `Aportación a gasto`, `Reembolso a participante`): `DEU-011`, `DEU-012`.
