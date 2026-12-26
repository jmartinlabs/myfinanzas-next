# PF-003 — Corregir un movimiento

**Dominios implicados:** `MOV` (propietario); `CIC`, `CUE`, `CLA`, `PLA`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`, `NOM`.
**Capacidades empleadas:** `Movements.Correct`, `Movements.DetectPossibleDuplicate`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`, `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Expenses.Recognize`, `Income.Recognize`, `Transfers.ExecuteOrdinary`, `Investments.ValidateOperation`, `Debts.GetObligation`, `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`.
**Requisitos aplicables:** `MOV-001`..`007`, `MOV-009`..`011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`, `CIC-008`..`012`, `CIC-017`, `CIC-020`, `CIC-022`, `CUE-002`..`005`, `CUE-008`, `CLA-001`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `PLA-009`, `GAS-001`..`003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-007`, `ING-001`, `TRA-001`, `INV-001`, `INV-007`, `DEU-003`..`009`, `DEU-011`, `DEU-012`, `NOM-005`.

## Objetivo

Ejecutar la corrección atómica de un `Movimiento` existente en estado `Activo` (`Movements.Correct`, `MOV-009`, `MOV-010`, `MOV-013`) preservando su identidad estable, sus elementos inmutables y las protecciones de cada dominio propietario:

- **Corrección ordinaria y cambios permitidos:** modifica fecha civil, importe, `Concepto`, cuentas, clasificación (`Subcategoría`/`Detalle`), `Partida`, `Activo` de inversión o `Tipo`/`Subtipo` únicamente dentro de las combinaciones admitidas por el catálogo cerrado y la ventana temporal (`MOV-006`, `MOV-009`, `CIC-022`). No solicita motivo humano (`CIC-010`).
- **Vinculación a `Agrupador` y edición estructural de `Split`:** gobierna la vinculación o desvinculación de un `Gasto` ordinario propio independiente con un `Agrupador` `Abierto` (`MOV-009`, `MOV-017`) y la edición estructural de un `Split` `Activo` (adición de nuevos hijos, corrección o redistribución de importes entre hijos existentes y propagación atómica de `Fecha` y `Cuenta Origen` comunes desde el padre, `MOV-002`, `MOV-009`, `MOV-010`).
- **Gestión de obligaciones `DEU` vinculadas y casillas contextuales:** ejecuta comprobaciones previas de solo lectura sobre cuotas ordinarias, `Amortización extraordinaria`, excesos/coberturas sobrevenidas y el ciclo de vida de las casillas `A reponer` / `Anticipo` (marcar, desmarcar `Vigente → Anulado` o volver a marcar `Anulado → Vigente` exclusivamente en el ciclo actual sobre movimientos `Activo`s, `DEU-003`, `DEU-008`, `DEU-009`, `CIC-022`), aplicando advertencias no bloqueantes y concentrando toda mutación en un único paso atómico final.

Las particularidades orquestadas de ciclo de vida en financiación coordinada (`PF-005`), préstamos internos y reposiciones (`PF-007`), devoluciones comerciales (`PF-009`) y liquidaciones compartidas (`PF-016`) conservan su propia definición y delegan aquí la escritura única de corrección en `MOV`. La anulación lógica irreversible (`PF-004`) y la confirmación o anulación de movimientos `Pendiente` (`PF-006`) no se duplican en este proceso.

## Entradas

- **Identificador y cambios propuestos:** identificador estable del `Movimiento` (o padre `Split`) en estado `Activo` y conjunto de atributos propuestos a modificar (fecha civil, importe positivo al céntimo, `Concepto`, `Tipo`/`Subtipo`, cuentas implicadas y/o `Cartera de inversión` y `Activo`, `MOV-001`..`006`, `MOV-009`, `MOV-013`, `MOV-014`).
- **Estructura `Split` (cuando proceda):** nuevos hijos `Gasto` ordinario propio a añadir, ajustes o redistribución de importes entre hijos existentes o actualización común de `Fecha` y/o `Cuenta Origen` desde el `Split` (`MOV-001`..`003`, `MOV-006`, `MOV-009`).
- **Referencias y vínculos editables:**
  - `Subcategoría`, `Detalle` y `Partida` (`CLA-001`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`) cuando no sean heredados ni inmutables;
  - vinculación o desvinculación de un `Agrupador` `Abierto` en `Gasto` ordinario propio independiente (`MOV-009`, `MOV-017`, `MOV-018`);
  - referencia o desglose de `Deuda` `Externa` (`DEU-004`..`006`, `DEU-008`) y cambio solicitado sobre las casillas booleanas `A reponer` o `Anticipo` (`DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`, `CIC-022`).
- **Confirmaciones explícitas (cuando procedan):** continuación expresa tras advertencia no bloqueante de posible duplicado (`MOV-011`) y confirmación previa a modificar un ciclo validado (`CIC-009`, sin motivo humano por `CIC-010`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las comprobaciones de ventana y ciclo (`B`), inmutabilidades (`C`), referencias (`D`), reglas del tipo económico (`T1`..`T4`) y `DEU` (`T1` mediante `Debts.ValidateInstallment`/`Debts.ValidateExtraordinaryAmortization` y `U1` mediante `Debts.GetObligation`) son estrictamente de **solo lectura y no modifican datos**.
  - La detección de posibles duplicados (`F`) excluye el identificador del propio movimiento corregido (`MOV-011`).
  - La evaluación previa de afectación a ciclo(s) validado(s) (`G`, `CIC-009`, sin solicitar motivo por `CIC-010`) **no marca todavía ningún ciclo** antes de recibir confirmación expresa. Tampoco dispara marcado en compras de terceros con `Pagado por` ni en sus devoluciones comerciales (`CIC-011`).
  - Toda mutación se concentra en un **único paso final (`H`)**, ejecutado una sola vez dentro de la **misma operación atómica (`MOV-010`)**: persistir las modificaciones del movimiento o `Split` (`Movements.Correct`), sincronizar obligaciones/estados en `DEU` cuando proceda (`Debts.ManageObligation`) y aplicar el marcado informativo `Pendiente de revisión` sobre los ciclos validados afectados de origen y/o destino cuando corresponda (`Cycles.MarkPending`, `CIC-008`, `CIC-011`, `CIC-012`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier incumplimiento de estado `Activo`, ventana cerrada en ciclo de origen o destino (`CIC-022`), violación de inmutabilidad (`MOV-009`, `MOV-014`), incoherencia en hijos `Split` o protecciones de dominio (`GAS-003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-007`, `DEU-008`, `NOM-005`), o falta de confirmación ante advertencias no bloqueantes, rechaza o cancela toda la operación sin cambios parciales (`MOV-010`, `MOV-011`, `CIC-009`).
- **Conservación de relaciones existentes frente a selecciones nuevas:** en corrección pueden conservarse referencias ya presentes aunque estén `Inactiva`s o `Cerrado` (`Cuenta`, `Partida`, `Deuda`, `Agrupador`, `Participante`, `Detalle`, `Activo`), mientras que toda relación **nueva** seleccionada debe estar `Activa`/`Abierta` (salvo la excepción de `INV-001` para `Recuperación de inversión` sobre posición existente, `MOV-009`, `CUE-008`, `CLA-005`, `PLA-002`, `INV-007`).
- **Tolerancia de excesos y coberturas negativas sobrevenidos:** las correcciones legítimas sobre operaciones asociadas a excesos o coberturas negativas sobrevenidas se admiten en cambios no monetarios y ajustes monetarios que mantengan o reduzcan la magnitud previa; únicamente se bloquean cambios voluntarios que creen un exceso/déficit nuevo o empeoren uno existente (`DEU-008`). En `Aportación a gasto` de `DEU · Compartida`, superar `Importe a cobrar` genera advertencia no bloqueante (`DEU-012`).
- **Grafo acíclico `MOV ↔ DEU`:** `Movements.Correct` escribe el `Movimiento` una sola vez e invoca exclusivamente capacidades de `DEU` no recursivas (`Debts.GetObligation`, `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`). Nunca invoca `Debts.RegisterInternalRepayment` ni `Debts.RegisterSharedSettlement`, que delegan en sentido único hacia `MOV`.

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Corregir movimiento"]) --> B["Comprobar estado Activo, fecha civil,<br/>ciclos origen/destino y ventana"]
  B --> B1{"¿Estado Activo, ciclos<br/>y ventana válidos?"}
  B1 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  B1 -- "Sí" --> C["Validar inmutabilidades, cambios de tipo/subtipo<br/>y restricciones de origen"]
  C --> C1{"¿Inmutabilidades y cambio<br/>propuesto permitidos?"}
  C1 -- "No" --> E1

  C1 -- "Sí" --> D["Validar cuentas, apertura, clasificación, Partida,<br/>Agrupador y edición de Split"]
  D --> D1{"¿Referencias y estructura<br/>válidas?"}
  D1 -- "No" --> E1

  D1 -- "Sí" --> T{"¿Tipo económico resultante?"}
  T -- "Gasto / Split / deuda externa" --> T1["Reconocer gasto y validar cuota o<br/>amortización en solo lectura"]
  T -- "Ingreso" --> T2["Reconocer ingreso y<br/>compatibilidad salarial"]
  T -- "Transferencia" --> T3["Validar transferencia ordinaria<br/>o variante contextual"]
  T -- "Inversión / Recuperación" --> T4["Validar cartera, Activo<br/>y operación de inversión"]

  T1 --> T5{"¿Reglas del tipo<br/>económico válidas?"}
  T2 --> T5
  T3 --> T5
  T4 --> T5
  T5 -- "No" --> E1

  T5 -- "Sí" --> U{"¿Implica obligación o<br/>protección de deuda?"}
  U -- "Sí" --> U1["Comprobar protecciones, casillas y límites<br/>de deuda (solo lectura, sin mutar)"]
  U1 --> U2{"¿Comprobaciones de<br/>deuda válidas?"}
  U2 -- "No" --> E1

  U -- "No" --> F["Evaluar posibles duplicados excluyendo<br/>el propio movimiento"]
  U2 -- "Sí" --> F
  F --> F1{"¿Posible duplicado<br/>detectado?"}
  F1 -- "Sí" --> F2{"¿Confirmar hecho<br/>distinto?"}
  F2 -- "No" --> Z1(["Cancelado sin cambios"])
  F2 -- "Sí" --> G["Evaluar afectación a ciclos validados<br/>(sin marcar todavía y sin motivo)"]
  F1 -- "No" --> G

  G --> G1{"¿Afecta a ciclo validado<br/>computable?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H["Ejecutar corrección atómica: persistir cambios,<br/>sincronizar deuda y marcar ciclos si aplica"]
  G1 -- "No" --> H

  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Movimiento corregido"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C,D,T1,T2,T3,T4,U1,F,G,H activity;
  class B1,C1,D1,T,T5,U,U2,F1,F2,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar corrección de movimiento `Activo` (`A`) | `Movements.Correct` | `MOV-001`, `MOV-009`, `MOV-013`, `MOV-014` |
| Verificar estado `Activo`, validez civil e importe, resolución de ciclo(s) de origen y destino, ventana temporal y cota de planificación origen (`B`, `B1`) | `Movements.Correct`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `MOV-002`, `MOV-009`, `MOV-013`, `CIC-017`, `CIC-020`, `CIC-022`, `PLA-009` |
| Validar inmutabilidades, relaciones protegidas, cambios permitidos/prohibidos de `Tipo`/`Subtipo`, protecciones de `Gasto` con `Devolución de gasto` o `GAS-005`, `Fecha`/`Cuenta Origen` en hijo `Split` y compatibilidad salarial (`C`, `C1`) | `Movements.Correct` | `MOV-003`..`006`, `MOV-009`, `MOV-014`, `GAS-003`, `GAS-005`, `PLA-009`, `NOM-005` |
| Validar cuentas implicadas, apertura, preservación de relaciones existentes inactivas/cerradas frente a nuevas activas/abiertas, clasificación/`Detalle`, `Partida`, vinculación o desvinculación de `Agrupador` `Abierto` y edición estructural de `Split` (`D`, `D1`) | `Movements.Correct`, `Accounts.GetAccount`, `Classification.GetHierarchy`, `Planning.GetBudgetItem` | `MOV-001`..`005`, `MOV-007`, `MOV-009`, `MOV-010`, `MOV-017`, `MOV-018`, `CUE-002`..`005`, `CUE-008`, `CLA-001`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `GAS-CMP-004`, `GAS-CMP-007` |
| Bifurcar por tipo económico resultante (`T`) | — | `MOV-006`, `MOV-009` |
| Reconocer `Gasto` / `Split` y validar en solo lectura cuota ordinaria o `Amortización extraordinaria` sin mutar obligaciones (`T1`) | `Expenses.Recognize`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization` | `GAS-001`, `GAS-002`, `DEU-004`..`008` |
| Reconocer `Ingreso` y validar compatibilidad de `Subtipo` con asociación salarial 1:1 (`T2`) | `Income.Recognize` | `ING-001`, `NOM-005` |
| Validar `Transferencia` ordinaria o variante contextual delegada en `MOV` (`T3`) | `Transfers.ExecuteOrdinary` *(cuando proceda)* | `TRA-001`, `MOV-006`, `MOV-009`, `MOV-014`, `GAS-003`, `GAS-005`, `DEU-011`, `DEU-012` |
| Validar `Inversión` / `Recuperación de inversión`, cartera y `Activo` —incluyendo preservación de `Activo` `Inactivo` ya presente— (`T4`) | `Investments.ValidateOperation` | `INV-001`, `INV-007` |
| Comprobar validez de las reglas del tipo económico resultante (`T5`) | — | `MOV-010`, `GAS-001`, `GAS-002`, `ING-001`, `TRA-001`, `INV-001`, `INV-007`, `DEU-004`..`008`, `NOM-005` |
| Evaluar si la corrección implica obligación, casilla `A reponer`/`Anticipo` o protección en `DEU` (`U`) | — | `DEU-003`..`009`, `DEU-011`, `DEU-012`, `GAS-003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-007` |
| Comprobar en solo lectura protecciones de `DEU`, exclusiones mutuas, desmarcado/reactivación de casillas en ciclo actual, cotas de fecha/importe, tolerancia de exceso o cobertura negativa sobrevenida y recálculo en vivo sin mutar obligaciones (`U1`) | `Debts.GetObligation` | `DEU-003`..`009`, `DEU-011`, `DEU-012`, `GAS-003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-007`, `CIC-022` |
| Comprobar validez de las comprobaciones previas de `DEU` (`U2`) | — | `MOV-010`, `DEU-003`..`009`, `DEU-011`, `DEU-012` |
| Detectar posibles duplicados frente a otros hechos `Activo`s excluyendo el propio movimiento y decidir continuación (`F`, `F1`, `F2`) | `Movements.DetectPossibleDuplicate` | `MOV-011` |
| Evaluar afectación a ciclo(s) validado(s) de origen/destino sin marcar todavía y sin solicitar motivo —excluyendo compras de terceros y sus devoluciones— (`G`, `G1`, `G2`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`..`012` |
| Rechazar de forma íntegra sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Ejecutar corrección atómica única: persistir el movimiento o `Split` (incluyendo propagación a hijos o redistribución), sincronizar obligaciones/estados derivados en `DEU` y aplicar marcado `Pendiente de revisión` en los ciclos validados afectados cuando corresponda (`H`, `Z2`) | `Movements.Correct`, `Debts.ManageObligation`, `Cycles.MarkPending` *(marcado efectivo solo cuando proceda)* | `MOV-009`, `MOV-010`, `MOV-013`, `MOV-014`, `DEU-003`, `DEU-008`, `DEU-009`, `DEU-012`, `GAS-002`, `GAS-CMP-007`, `CIC-008`, `CIC-011`, `CIC-012` |
| Revertir sin efectos parciales ante fallo o cancelación (`E2`, `Z1`) | — | `MOV-010`, `MOV-011`, `CIC-009` |

## Ejemplo

1. **Edición estructural de `Split` con propagación de fecha y cuota de `Deuda` `Externa`:** el usuario corrige un `Split` `Activo` del ciclo actual para añadir un nuevo hijo `Gasto` ordinario propio y cambiar la `Fecha` común al día anterior (también dentro de `CIC-022`, afectando al ciclo anterior ya `Validado`). En `B`..`D1` se comprueba la ventana de origen y destino, la apertura de la `Cuenta Origen` y la elegibilidad del nuevo hijo; en `T1` y `U1` se validan en solo lectura la cuota ordinaria existente (`Debts.ValidateInstallment`, `Fecha >= Fecha inicio` y suma exacta del desglose) y la ausencia de conflicto con `Devolución de gasto` (`GAS-003`). Sin duplicado en `F`, `G` advierte sobre el ciclo validado sin marcarlo ni pedir motivo (`CIC-009`, `CIC-010`). Tras confirmar, `H` propaga la fecha, crea el hijo, recalcula el importe derivado del padre y marca el ciclo validado afectado en una única operación atómica.
2. **Cambio de `Subtipo` en `Ingreso` vinculado a nómina (`NOM-005`) rechazado vs compatible:** intentar cambiar un `Ingreso` `Activo` con `Subtipo = Nómina` asociado a una paga `Ordinaria` hacia `Subtipo = Bonus` se rechaza íntegramente en `C`/`C1` y `T2`/`T5` (`E1` → `Z0`), preservando intacta la asociación 1:1. En cambio, un `Ingreso` sin asociación salarial sí admite cambiar entre subtipos compatibles dentro de `CIC-022`.
3. **Reactivación de casilla `A reponer` (`Anulado → Vigente`) en el ciclo actual:** sobre un `Gasto` ordinario propio `Activo` del ciclo actual cuya obligación `DEU · Interna` se había desmarcado previamente sin liquidaciones activas, el usuario vuelve a marcar `A reponer`. En `B`..`U1` se revalida íntegramente la elegibilidad en solo lectura: estado `Activo`, pertenencia al ciclo actual (`CIC-022`), ausencia de `Anticipo` `Vigente` en una financiación `GAS-005` asociada (`DEU-004`) y cuenta a reponer `Activa` (`CUE-008`). Tras las confirmaciones aplicables, `H` reactiva la **misma identidad estable** (`Debts.ManageObligation`) re-derivando `Importe`, `Fecha inicio` y devoluciones comerciales elegibles recibidas mientras estuvo `Anulado` (`DEU-007`, `DEU-008`, `DEU-009`), sin vincular aportaciones anteriores.
