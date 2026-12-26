# PF-007 — Gestionar préstamo interno y devolución de préstamo

**Dominios implicados:** `DEU` (propietario); `MOV`, `CUE`, `TRA`, `GAS`, `PLA`, `CIC`.
**Capacidades empleadas:** `Debts.ManageObligation`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Debts.RegisterInternalRepayment`, `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`.
**Requisitos aplicables:** `DEU-001`..`004`, `DEU-007`..`009`, `DEU-011`, `MOV-002`, `MOV-006`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `CUE-008`, `TRA-001`, `GAS-001`, `GAS-003`, `GAS-005`, `PLA-004`, `PLA-009`, `PLA-010`, `PLA-012`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`.

## Objetivo

Unificar en un único proceso de `DEU · Interna` las dos operativas propias de los préstamos internos generados desde `Gasto` (`A reponer`) o `Transferencia` (`Anticipo`):

- **Ciclo de vida de la obligación `DEU · Interna` (`Debts.ManageObligation`):** nacimiento o marcado de las casillas `A reponer`/`Anticipo`, ajuste de la regla de caducidad operativa (`Sin caducidad`, `Al cierre del ciclo asociado` o `Fecha concreta`), reactivación explícita por caducidad (`Caducado -> Pendiente`), desmarcado lógico independiente (`Vigente -> Anulado`) y reactivación lógica (`Anulado -> Vigente`) sobre la misma identidad estable, preservando la exclusión mutua en financiación coordinada (`GAS-005`), las protecciones de cuentas (`CUE-008`) y el cese o restauración del tratamiento presupuestario especial (`PLA-009`, `PLA-010`, `PLA-012`).
- **Reposición contextual (`Devolución de préstamo`, `Debts.RegisterInternalRepayment`):** punto de entrada contextual unidireccional de `DEU` para el alta (únicamente en situación `Pendiente`), la corrección y la anulación de `Devolución de préstamo` (válidas también si el préstamo quedó `Liquidado`), con validación en solo lectura de obligación, saldos/exceso sobrevenido, cuentas y ventana temporal (`CIC-022`), delegando en un solo sentido la escritura atómica única del `Movimiento` en `PF-002`/`Movements.Register`, `PF-003`/`Movements.Correct` o `PF-004`/`Movements.Annull` sin re-invocación recursiva.

El registro directo del `Gasto` o `Transferencia` original reside en `PF-002` (y su financiación coordinada en `PF-005`); la liquidación de obligaciones `DEU · Compartida` —incluida la `Aportación a gasto` con vínculo opcional al alta a un `DEU · Interna` de origen `Gasto` `A reponer`— permanece separada en `PF-016` (y la aportación voluntaria en `Agrupador` `Normal` en `PF-008`/`PF-002`).

## Entradas

- **Operación sobre el ciclo de vida de `DEU · Interna`:**
  - identificador de la obligación interna (o referencia del movimiento original `Gasto` o `Transferencia` elegible);
  - acción solicitada: marcar/nacer (cuando proceda desde el original en el ciclo actual o coordinado en `PF-005`), modificar regla de caducidad operativa (`DEU-002`, incluyendo reactivación `Caducado -> Pendiente`), desmarcar (`Vigente -> Anulado`) o volver a marcar (`Anulado -> Vigente`, `DEU-003`, `DEU-008`, `DEU-009`).
- **Operación contextual sobre `Devolución de préstamo`:**
  - acción solicitada (`Alta`, `Corrección` o `Anulación`), identificador de la obligación interna (en `Alta`) o de la `Devolución de préstamo` existente (en `Corrección`/`Anulación`);
  - datos de ejecución en `Alta`/`Corrección`: `Fecha` civil no futura (`MOV-002`), no anterior a la del original y dentro de la ventana permitida (`CIC-022`), `Importe` positivo al céntimo, `Concepto` libre opcional y, únicamente en origen `Gasto` (`A reponer`), `Cuenta Origen` (otra `Cuenta` ordinaria `Activa` de naturaleza `Efectivo` distinta de la cuenta a reponer —conservando la existente si está `Inactiva` en corrección— o `Exterior`, `CUE-002`, `CUE-004`, `DEU-011`). En origen `Transferencia` (`Anticipo`), ambas cuentas quedan fijadas en inversión estricta `Efectivo -> Efectivo` sin `Exterior`.
- **Confirmaciones explícitas (cuando procedan):** continuación expresa tras advertencia no bloqueante por afectación a un ciclo validado (`CIC-009`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las consultas de estado lógico, vínculos, actividad histórica (`Activo` y `Anulado`), saldos/pendientes en vivo, cuentas y ventana temporal (`Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow`) son exclusivamente de **solo lectura y no mutan datos**.
  - La evaluación previa de afectación a ciclo validado (`B6` y `G`, advertencia no bloqueante `CIC-009`) **no marca todavía el ciclo** antes de recibir confirmación expresa.
  - En **ciclo de vida (`H1`)**, la actualización lógica de la obligación `DEU · Interna` (`Debts.ManageObligation`) y el eventual marcado `Pendiente de revisión` sobre ciclos validados afectados (`Cycles.MarkPending`, cuando proceda `CIC-011`; nunca en `Caducado -> Pendiente`) se ejecutan en una única operación atómica.
  - En **reposiciones (`H2`)**, toda escritura económica y derivada se concentra en la delegación atómica única hacia `MOV` (`Movements.Register`, `Movements.Correct` o `Movements.Annull`) junto con el marcado `Pendiente de revisión` sobre los ciclos validados afectados (origen y destino si cambia la fecha de una `Devolución de préstamo`, `Cycles.MarkPending`, `CIC-011`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier error de elegibilidad, exclusión mutua (`GAS-005`), intento de exceso voluntario (`DEU-008`, `DEU-011`), ventana cerrada (`CIC-022`), cuenta protegida inactiva (`CUE-008`) o falta de confirmación ante advertencia `CIC-009` rechaza o cancela la operación sin modificar la obligación, sin persistir/alterar devoluciones y sin marcar ciclos (`MOV-010`, `CIC-009`).
- **Grafo acíclico `MOV ↔ DEU`:** `Debts.RegisterInternalRepayment` actúa exclusivamente como **punto de entrada contextual unidireccional de `DEU` hacia `MOV`**: valida en solo lectura y delega la escritura única del `Movimiento` en `PF-002`/`Movements.Register`, `PF-003`/`Movements.Correct` o `PF-004`/`Movements.Annull`. Estas operaciones de `MOV` nunca re-invocan `Debts.RegisterInternalRepayment` (ni `Debts.RegisterSharedSettlement`). `Debts.ManageObligation` no escribe jamás en `MOV`.
- **Diferenciación de reactivaciones y ventanas:**
  - **Desmarcar (`Vigente -> Anulado`) y volver a marcar (`Anulado -> Vigente`):** restringidos al **ciclo actual** y únicamente sobre movimientos originales en estado **`Activo`** (`DEU-003`, `DEU-008`, `MOV-013`; nunca sobre un `Pendiente` ni `Anulado`), exigiendo ausencia de liquidaciones `Activo` al desmarcar y revalidación íntegra al reactivar (conservando caducidad previa y sin reclasificar aportaciones cobradas mientras estuvo `Anulado`).
  - **Reactivación explícita por caducidad (`Caducado -> Pendiente`):** operación independiente, **fuera de `CIC-022` y de `CIC-011`**, ejecutada mediante ajuste de la regla de caducidad (`DEU-002`) exigiendo cuentas protegidas `Activa`s (`CUE-008`).
- **Tolerancia a exceso sobrevenido (`DEU-008`):** una devolución comercial posterior (`GAS-003`) nunca se bloquea; ante un exceso sobrevenido preexistente (`Importe original < Total devuelto + Aportaciones vinculadas elegibles + Devoluciones comerciales elegibles`), la corrección admite cambios no monetarios válidos y reducciones/mantenimiento del importe, rechazando únicamente aumentos que empeoren el exceso.
- **Límites presupuestarios y de `Agrupador`:** la `Devolución de préstamo` no admite `Subcategoría`, `Partida` ni `Agrupador` (`MOV-017`), no computa como gasto ni ingreso (`PLA-004`), restaura recursos de Comida en `R_caja` cuando aplique (`PLA-012`), y un préstamo en estado `Anulado` cesa por completo su tratamiento presupuestario especial (`PLA-009`, `PLA-010`, `PLA-012`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Gestionar préstamo interno o devolución"]) --> S{"¿Tipo de operación solicitada?"}

  S -- "Ciclo de vida de la obligación" --> B["Consultar obligación, movimiento original<br/>y actividad histórica en solo lectura"]
  B --> B1{"¿Acción de ciclo de vida?"}
  B1 -- "Caducidad o reactivación por vencimiento" --> B2["Validar regla de caducidad y<br/>cuentas protegidas activas"]
  B2 --> B4{"¿Cambio de caducidad válido?"}
  B4 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])
  B4 -- "Sí" --> H1["Aplicar cambio lógico de obligación<br/>interna en operación atómica"]

  B1 -- "Marcar, desmarcar o reactivar estado lógico" --> B3["Validar ciclo actual, estado del original,<br/>exclusiones, cuentas y ausencia de liquidaciones"]
  B3 --> B5{"¿Elegible y sin bloqueo?"}
  B5 -- "No" --> E1
  B5 -- "Sí" --> B6["Evaluar afectación a ciclo validado<br/>si aplica (sin marcar todavía)"]
  B6 --> B7{"¿Confirmar cambio lógico?"}
  B7 -- "No" --> Z1(["Cancelado sin cambios"])
  B7 -- "Sí" --> H1

  S -- "Devolución de préstamo" --> C["Consultar obligación, saldos vivos,<br/>cuentas y ventana en solo lectura"]
  C --> C1{"¿Acción sobre la devolución?"}
  C1 -- "Alta" --> C2["Validar situación Pendiente, cuentas fijadas<br/>o elegibles, fecha e importe acotado"]
  C1 -- "Corrección" --> C3["Validar ventana, atributos editables,<br/>cuentas y tolerancia a exceso sobrevenido"]
  C1 -- "Anulación" --> C4["Validar estado y ventana temporal<br/>para anulación lógica irreversible"]
  C2 --> C5{"¿Validaciones de devolución válidas?"}
  C3 --> C5
  C4 --> C5
  C5 -- "No" --> E1

  C5 -- "Sí" --> G["Evaluar afectación a ciclo validado<br/>(sin marcar todavía)"]
  G --> G1{"¿Afecta a ciclo validado?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H2["Delegar escritura atómica única en movimiento<br/>y marcar ciclos validados si aplica"]
  G1 -- "No" --> H2

  H1 -- "Fallo" --> E2["Revertir sin efectos parciales"]
  H2 -- "Fallo" --> E2
  E2 --> Z1
  H1 -- "Éxito" --> Z2(["Operación interna completada"])
  H2 -- "Éxito" --> Z2

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,B2,B3,B6,H1,C,C2,C3,C4,G,H2 activity;
  class S,B1,B4,B5,B7,C1,C5,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar gestión de préstamo interno o `Devolución de préstamo` (`A`) | `Debts.ManageObligation`, `Debts.RegisterInternalRepayment` | `DEU-001`, `DEU-004`, `DEU-011` |
| Bifurcar entre ciclo de vida de la obligación y reposición contextual (`S`) | — | `DEU-001`, `DEU-008`, `DEU-009`, `DEU-011` |
| Consultar obligación interna, estado lógico, vínculos de origen y actividad histórica (`Activo`/`Anulado`) en solo lectura (`B`) | `Debts.GetObligation`, `Debts.PositionsAtDate` | `DEU-001`..`004`, `DEU-007`..`009`, `MOV-013`, `MOV-014` |
| Bifurcar según la acción solicitada sobre el ciclo de vida (`B1`) | — | `DEU-002`, `DEU-003`, `DEU-008`, `DEU-009` |
| Validar regla de caducidad operativa (`Sin caducidad`, `Al cierre del ciclo asociado` o `Fecha concreta`) y cuentas protegidas `Activa`s para reactivación `Caducado -> Pendiente` fuera de `CIC-022`/`CIC-011` (`B2`, `B4`) | `Debts.GetObligation`, `Accounts.GetAccount`, `Debts.PositionsAtDate` | `DEU-002`, `DEU-007`, `DEU-009`, `CUE-008` |
| Validar marcado, desmarcado (`Vigente -> Anulado`) o reactivación (`Anulado -> Vigente`) sobre original `Activo` en el ciclo actual: elegibilidad de `Gasto`/`Transferencia`, exclusión mutua en `GAS-005`, ausencia de liquidaciones `Activo` al desmarcar, re-derivación de `Importe`/`Fecha inicio`, devoluciones comerciales previas, cuentas protegidas `Activa`s y efectos presupuestarios (`B3`, `B5`) | `Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow` | `DEU-001`..`004`, `DEU-007`..`009`, `MOV-006`, `MOV-010`, `MOV-013`, `MOV-014`, `CUE-008`, `TRA-001`, `GAS-001`, `GAS-003`, `GAS-005`, `PLA-009`, `PLA-010`, `PLA-012`, `CIC-022` |
| Evaluar en solo lectura afectación a ciclo validado cuando corresponda por cambio lógico y recoger confirmación expresa (`B6`, `B7`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`, `CIC-011` |
| Aplicar atómicamente el cambio lógico de la obligación `DEU · Interna` y el marcado informativo `Pendiente de revisión` únicamente cuando proceda (`H1`) | `Debts.ManageObligation`, `Cycles.MarkPending` *(marcado efectivo solo cuando aplique)* | `DEU-001`..`004`, `DEU-008`, `DEU-009`, `MOV-010`, `MOV-014`, `PLA-009`, `PLA-010`, `PLA-012`, `CIC-008`, `CIC-011` |
| Consultar en solo lectura obligación interna, `Pendiente interno`, exceso sobrevenido, situación derivada, cuentas implicadas y ventana temporal (`C`) | `Debts.RegisterInternalRepayment`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow` | `DEU-001`, `DEU-004`, `DEU-007`..`009`, `DEU-011`, `CUE-002`, `CUE-004`, `CUE-008`, `CIC-022` |
| Bifurcar entre alta, corrección y anulación de `Devolución de préstamo` (`C1`) | — | `DEU-008`, `DEU-011`, `MOV-008`, `MOV-009` |
| Validar alta de `Devolución de préstamo`: préstamo `Vigente` en situación `Pendiente`, fijación de cuentas (inversión `Efectivo -> Efectivo` en origen `Transferencia`; otra `Efectivo` `Activa` o `Exterior` en origen `Gasto`), ausencia de `Subcategoría`/`Partida`/`Agrupador`, fecha civil no futura `>= Fecha` del original y `0 < Importe <= Pendiente interno` (`C2`) | `Debts.RegisterInternalRepayment`, `Accounts.GetAccount`, `Debts.PositionsAtDate`, `Cycles.ValidateModificationWindow` | `DEU-004`, `DEU-007`, `DEU-009`, `DEU-011`, `MOV-002`, `MOV-006`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `TRA-001`, `PLA-004`, `PLA-012`, `CIC-022` |
| Validar corrección de `Devolución de préstamo` (válida también si el préstamo quedó `Liquidado`): ventana `CIC-022`, inmutabilidad de vínculo/tipo/cuentas fijadas, `Cuenta Origen` editable solo en origen `Gasto` (conservando `Inactiva` o eligiendo `Efectivo` `Activa` / `Exterior`), `Fecha >= Fecha` del original y cota de `Importe` con tolerancia a exceso sobrevenido previo (`C3`) | `Debts.RegisterInternalRepayment`, `Accounts.GetAccount`, `Debts.PositionsAtDate`, `Cycles.ValidateModificationWindow` | `DEU-004`, `DEU-007`, `DEU-008`, `DEU-011`, `MOV-002`, `MOV-006`, `MOV-009`, `MOV-013`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `CIC-022` |
| Validar anulación lógica irreversible de `Devolución de préstamo` dentro de la ventana permitida (`C4`) | `Debts.RegisterInternalRepayment`, `Debts.GetObligation`, `Cycles.ValidateModificationWindow` | `DEU-008`, `DEU-011`, `MOV-002`, `MOV-008`, `MOV-013`, `MOV-014`, `CIC-022` |
| Comprobar validez de las validaciones previas de la reposición (`C5`) | — | `MOV-010`, `DEU-007`, `DEU-008`, `DEU-011`, `CIC-022` |
| Evaluar en solo lectura afectación a los ciclos validados afectados (origen y destino si cambia la fecha) sin marcar todavía y recoger confirmación expresa (`G`, `G1`, `G2`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`, `CIC-011` |
| Delegar en un solo sentido la escritura atómica única del `Movimiento` en `PF-002`, `PF-003` o `PF-004` y aplicar el marcado informativo `Pendiente de revisión` sobre los ciclos validados afectados (origen y destino si cambia la fecha) (`H2`) | `Debts.RegisterInternalRepayment`, `Movements.Register` *(alta)*, `Movements.Correct` *(corrección)*, `Movements.Annull` *(anulación)*, `Cycles.MarkPending` *(marcado efectivo solo si aplica)* | `DEU-007`, `DEU-008`, `DEU-011`, `MOV-006`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `MOV-017`, `PLA-004`, `PLA-012`, `CIC-008`, `CIC-011` |
| Rechazar íntegramente sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Revertir sin efectos parciales ante cancelación o fallo (`E2`, `Z1`) | — | `MOV-010`, `CIC-009` |
| Confirmar resultado de la operación interna o reposición (`Z2`) | — | `MOV-010`, `DEU-009`, `DEU-011` |

## Ejemplo

1. **Desmarcado y reactivación (`Vigente -> Anulado -> Vigente`) en el ciclo actual:** sobre un `Gasto` propio `Activo` de `60,00 EUR` marcado `A reponer` en el ciclo actual y sin `Devolución de préstamo` ni `Aportación a gasto` vinculada `Activo`, el usuario solicita desmarcarlo (`S` -> `B` -> `B1` -> `B3` -> `B5` -> `B6` -> `B7` -> `H1`). La obligación conserva su identidad estable y caducidad previa en estado `Anulado`, cesando su tratamiento presupuestario especial. Más adelante en el mismo ciclo, tras recibir una devolución comercial parcial de `20,00 EUR` en la cuenta a reponer, el usuario vuelve a marcar `A reponer`; `B3` revalida elegibilidad completa, cuentas protegidas `Activa`s y ausencia de `Anticipo` `Vigente` en financiación coordinada, y `H1` reactiva la misma identidad (`Anulado -> Vigente`) recalculando `Pendiente interno = 40,00 EUR` en vivo. Si hubiese existido una liquidación `Activo` al intentar desmarcar, `B5` rechaza sin cambios (`E1` -> `Z0`).
2. **Reactivación explícita por caducidad (`Caducado -> Pendiente`):** un préstamo `A reponer` de un ciclo ya cerrado pasa a situación derivada `Caducado` con `Pendiente interno = 50,00 EUR`. El usuario amplía la regla de caducidad a una `Fecha concreta` futura (`S` -> `B` -> `B1` -> `B2` -> `B4` -> `H1`). Al ser una operación fuera de `CIC-022` y de `CIC-011`, no exige confirmación de ciclo validado ni crea movimientos; únicamente verifica que la cuenta a reponer siga `Activa` y devuelve el préstamo a `Pendiente` en vivo.
3. **Alta y corrección de `Devolución de préstamo` con `Cuenta Origen = Exterior` y tolerancia a exceso sobrevenido:** desde un préstamo `A reponer` `Pendiente` de `100,00 EUR`, el usuario registra una `Devolución de préstamo` de `80,00 EUR` pagada desde `Exterior` (permitida solo en origen `Gasto`; en origen `Transferencia` habría sido obligatoria la inversión estricta `Efectivo -> Efectivo`). `C`..`C5` validan en solo lectura y `H2` delega el alta atómica única en `PF-002`/`Movements.Register`, dejando `Pendiente interno = 20,00 EUR` sin computar como gasto ni ingreso. Si una devolución comercial posterior de `35,00 EUR` en la cuenta a reponer genera un exceso sobrevenido de `15,00 EUR` (`Pendiente interno = 0,00 EUR`, `Liquidado`), el usuario puede corregir la devolución previa para bajar su importe de `80,00 EUR` a `65,00 EUR` (reduciendo/eliminando el exceso), mientras que intentar subirla a `85,00 EUR` se rechaza en `C5` por empeorar el exceso sobrevenido.
