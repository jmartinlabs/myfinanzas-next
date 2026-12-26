# PF-006 — Confirmar o anular pendientes

**Dominios implicados:** `MOV` (propietario); `CUE`, `PLA`, `GAS`, `TRA`, `DEU`, `CIC`.
**Capacidades empleadas:** `Movements.Confirm`, `Movements.Annull`, `Movements.DetectPossibleDuplicate`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`, `Debts.GetObligation`, `Debts.ManageObligation`.
**Requisitos aplicables:** `MOV-002`, `MOV-007`, `MOV-008`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `CUE-002`..`005`, `CUE-008`, `PLA-009`, `GAS-005`, `TRA-001`, `DEU-003`, `DEU-008`, `DEU-011`, `CIC-008`..`012`, `CIC-017`, `CIC-020`, `CIC-022`.

## Objetivo

Resolver `Transferencia`s ordinarias en estado `Pendiente` (`MOV-013`, `TRA-001`) originadas exclusivamente en planificación (`PLA-009`, `PF-010`) o en financiación coordinada de gasto (`GAS-005`, `PF-005`), diferenciando las dos transiciones terminales de estado:

- **Confirmar (`Pendiente -> Activo`, `Movements.Confirm`):** completa la `Cuenta Origen` cuando no estaba determinada al alta (transferencias `Pendiente` de `PLA-009`), fija la fecha bancaria real dentro del ciclo y ventana aplicables (respetando la restricción de ciclo de origen de `PLA-009` o la independencia del ciclo del `Gasto` en `GAS-005`), preserva la `Cuenta Destino` derivada no editable y la relación de origen (`MOV-014`), comprueba en solo lectura el préstamo interno en espera cuando exista (`DEU-003`, `DEU-008`, `GAS-005`), evalúa advertencias no bloqueantes de ejecución (`MOV-011`, `CIC-009`) y ejecuta el paso a `Activo`, la activación en `DEU` y el marcado `CIC-011` en una única operación atómica.
- **Anular (`Pendiente -> Anulado`, `Movements.Annull`):** delega la ejecución lógica irreversible en `PF-004` (`Movements.Annull`) en cualquier momento con independencia de la antigüedad (`CIC-022`), sin efecto financiero ni marcado `CIC-011` (`MOV-008`, `MOV-013`), preservando datos y relación de origen (`MOV-014`). Si la transferencia `Pendiente` de `GAS-005` llevaba asociado un préstamo interno en espera, exige confirmación explícita y anula ambos conjuntamente en el paso atómico único delegado (`DEU-008`, `GAS-005`).

La alternancia de la marca opcional no financiera `Pendiente de revisar` queda fuera de este flujo de cambio de estado (no altera estado, efecto financiero ni `CIC-022`). Mientras una transferencia permanezca `Pendiente`, no admite edición de atributos ni marcado/desmarcado de `Anticipo` (`MOV-013`, `GAS-005`). Las reglas generales de anulación (tanto de movimientos `Activo` como la ejecución lógica irreversible de `Pendiente` delegada desde esta rama) residen en `PF-004` y las reposiciones contextuales posteriores (`DEU-011`) en `PF-007`; aquí no se duplican.

## Entradas

- **Movimiento `Pendiente` objetivo:** identificador de una `Transferencia` ordinaria en estado `Pendiente` originada en `PLA-009` o en `GAS-005` (`MOV-013`, `MOV-014`, `TRA-001`).
- **Acción solicitada:** `Confirmar` o `Anular` (`MOV-008`, `MOV-013`).
- **Datos de ejecución (solo al confirmar):**
  - `Cuenta Origen` cuando no estaba determinada al alta (obligatoria en `PLA-009`; en `GAS-005` se utiliza la ya definida o elegible según su alta coordinada, `CUE-002`..`004`, `CUE-008`, `TRA-001`);
  - `Fecha` bancaria civil real de ejecución (`MOV-002`, `CIC-017`, `CIC-020`, `CIC-022`).
- **Confirmaciones explícitas (cuando procedan):** continuación ante posible duplicado de ejecución (`MOV-011`), confirmación previa antes de modificar un ciclo validado (`CIC-009`) o confirmación expresa de la anulación lógica irreversible (incluida la anulación conjunta del préstamo interno en espera si aplica, `MOV-008`, `DEU-008`, `GAS-005`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica única (`MOV-010`):**
  - Todas las comprobaciones previas —estado `Pendiente` y origen (`B`), cuentas, apertura, ciclo y ventana (`C2`), consulta de obligación en espera en `DEU` (`C5` y `G1` mediante `Debts.GetObligation`), detección de duplicados de ejecución (`D` mediante `Movements.DetectPossibleDuplicate`) y evaluación de afectación a ciclo validado (`F`, advertencia `CIC-009` sin marcar todavía)— son de **solo lectura y no modifican datos**.
  - En **confirmación (`H1`)**, toda mutación se ejecuta una sola vez y de forma indivisible: transición `Pendiente -> Activo` con persistencia de `Cuenta Origen` (si procede) y fecha bancaria real (`Movements.Confirm`), activación/sincronización del `DEU · Interna` ya creado sin crear una obligación nueva si aplica (`Debts.ManageObligation`, `DEU-003`, `DEU-008`, `GAS-005`) y marcado informativo `Pendiente de revisión` sobre los ciclos validados afectados cuando corresponda (`Cycles.MarkPending`, `CIC-008`, `CIC-011`, `CIC-012`).
  - En **anulación (`H2`)**, se delega en `PF-004` la ejecución atómica única de la transición `Pendiente -> Anulado` (`Movements.Annull`) y, si existía préstamo interno en espera de `GAS-005`, su anulación lógica conjunta (`Debts.ManageObligation`, `DEU-008`), **sin invocar `Cycles.MarkPending`** ni generar efecto financiero (`MOV-008`, `MOV-013`, `CIC-011`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier error de estado (p. ej. intentar confirmar un movimiento `Anulado` o `Activo`), incoherencia de cuentas o fechas, ventana cerrada (`CIC-022`), restricción de ciclo de origen (`PLA-009`), falta de confirmación o fallo en la transacción final deja intactos el movimiento `Pendiente`, la obligación en espera y el estado de validación de los ciclos (`MOV-010`, `MOV-011`, `CIC-009`).
- **Diferenciación respecto a la advertencia de `PLA-009`:** en `PF-006`, `Movements.DetectPossibleDuplicate` (`MOV-011`) evalúa coincidencias de ejecución frente a `Movimiento`s `Activo`s existentes con la `Cuenta Origen` y `Fecha` bancaria reales ya informadas. Es independiente de la advertencia previa por transferencias ordinarias hacia la `Cuenta Destino` exclusiva mostrada antes de confirmar la planificación en `PF-010` (`PLA-009`).
- **Sin motivo obligatorio en modificaciones:** las confirmaciones y anulaciones sobre ciclos validados no solicitan motivo manual; este queda reservado exclusivamente a la revalidación de ciclos en `PF-014` (`CIC-010`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Resolver movimiento Pendiente"]) --> B["Verificar estado Pendiente y relación de origen"]
  B --> B1{"¿Es un Pendiente válido?"}
  B1 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  B1 -- "Sí" --> C{"¿Acción solicitada?"}

  C -- "Confirmar" --> C1["Informar Cuenta Origen si falta y fecha bancaria real preservando destino y origen"]
  C1 --> C2["Validar cuentas, apertura, ciclo, ventana y restricción de ciclo de origen"]
  C2 --> C3{"¿Datos de ejecución y ventana válidos?"}
  C3 -- "No" --> E1

  C3 -- "Sí" --> C4{"¿Tiene préstamo interno en espera?"}
  C4 -- "Sí" --> C5["Comprobar obligación en espera (solo lectura, sin mutar)"]
  C5 --> C6{"¿Obligación en espera elegible?"}
  C6 -- "No" --> E1

  C4 -- "No" --> D["Evaluar posibles duplicados frente a hechos Activos"]
  C6 -- "Sí" --> D
  D --> D1{"¿Posible duplicado detectado?"}
  D1 -- "Sí" --> D2{"¿Confirmar hecho distinto?"}
  D2 -- "No" --> Z1(["Cancelado sin cambios"])
  D2 -- "Sí" --> F["Evaluar afectación a ciclo validado (sin marcar todavía)"]
  D1 -- "No" --> F

  F --> F1{"¿Afecta a ciclo validado?"}
  F1 -- "Sí" --> F2{"¿Confirmar modificación del ciclo validado?"}
  F2 -- "No" --> Z1
  F2 -- "Sí" --> H1["Confirmar de forma atómica: pasar a Activo, activar deuda si aplica y marcar ciclos si aplica"]
  F1 -- "No" --> H1

  H1 -- "Fallo" --> E2["Revertir íntegramente sin efectos parciales"]
  E2 --> Z1
  H1 -- "Éxito" --> Z2(["Pendiente confirmado como Activo"])

  C -- "Anular" --> G1["Comprobar en solo lectura si existe préstamo interno en espera"]
  G1 --> G2{"¿Confirmar anulación irreversible y cascada si aplica?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H2["Delegar anulación atómica: pasar a Anulado y anular deuda en espera si aplica"]

  H2 -- "Fallo" --> E2
  H2 -- "Éxito" --> Z3(["Pendiente anulado sin efecto financiero"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C1,C2,C5,D,F,G1,H1,H2 activity;
  class B1,C,C3,C4,C6,D1,D2,F1,F2,G2 decision;
  class A,Z0,Z1,Z2,Z3 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar resolución de un movimiento `Pendiente` (`A`) | `Movements.Confirm`, `Movements.Annull` | `MOV-013`, `MOV-014` |
| Verificar elegibilidad de estado `Pendiente`, `Tipo` `Transferencia` ordinaria e integridad de origen (`PLA-009` o `GAS-005`) (`B`, `B1`) | `Movements.Confirm`, `Movements.Annull` | `MOV-008`, `MOV-013`, `MOV-014`, `TRA-001`, `PLA-009`, `GAS-005` |
| Bifurcar por acción solicitada (`Confirmar` vs `Anular`, `C`) | — | `MOV-008`, `MOV-013` |
| Informar `Cuenta Origen` cuando no estaba determinada (`PLA-009`) y fecha bancaria real, preservando `Cuenta Destino` derivada no editable y relación funcional de origen (`C1`, rama `Confirmar`) | `Movements.Confirm` | `MOV-002`, `MOV-013`, `MOV-014`, `PLA-009`, `GAS-005`, `TRA-001` |
| Validar `Cuenta Origen` y `Cuenta Destino` (distintas, `Efectivo`, `Activa`, sin `Exterior`), coherencia con `Fecha apertura`, fecha no futura, ciclo asignable, ventana temporal y restricción de ciclo de origen (`PLA-009` mismo ciclo; `GAS-005` independiente del ciclo del `Gasto`) (`C2`, `C3`, rama `Confirmar`) | `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `MOV-002`, `MOV-007`, `MOV-013`, `CUE-002`..`005`, `CUE-008`, `TRA-001`, `PLA-009`, `GAS-005`, `CIC-017`, `CIC-020`, `CIC-022` |
| Evaluar si la transferencia `Pendiente` de `GAS-005` origina un préstamo interno en espera (`C4`, rama `Confirmar`) | — | `GAS-005`, `DEU-003`, `DEU-008` |
| Comprobar en solo lectura la obligación `DEU · Interna` en espera para verificar elegibilidad de activación sin crear duplicados ni mutar datos (`C5`, `C6`, rama `Confirmar`) | `Debts.GetObligation` | `DEU-003`, `DEU-008`, `DEU-011`, `GAS-005` |
| Detectar posibles duplicados de ejecución frente a hechos `Activo`s (distinto del aviso previo `PLA-009` de `PF-010`) y confirmar continuación si procede (`D`, `D1`, `D2`, rama `Confirmar`) | `Movements.DetectPossibleDuplicate` | `MOV-011` |
| Evaluar afectación a ciclo validado sin marcar todavía y mostrar advertencia cancelable sin motivo obligatorio (`F`, `F1`, `F2`, rama `Confirmar`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-008`..`012` |
| Ejecutar confirmación atómica única: pasar a `Activo` (persistiendo `Cuenta Origen` si procede y fecha bancaria real), activar el préstamo interno en espera sin crear uno nuevo (habilitando futuras `Devolución de préstamo` en `PF-007`) y marcar ciclos validados afectados como `Pendiente de revisión` si aplica (`H1`, `Z2`, rama `Confirmar`) | `Movements.Confirm`, `Debts.ManageObligation`, `Cycles.MarkPending` | `MOV-002`, `MOV-010`, `MOV-013`, `MOV-014`, `DEU-003`, `DEU-008`, `DEU-011`, `GAS-005`, `CIC-008`, `CIC-011`, `CIC-012` |
| Comprobar en solo lectura origen y existencia de préstamo interno en espera en `GAS-005` antes de anular, sin restricción de `CIC-022` ni evaluación de `CIC-011` (`G1`, rama `Anular`) | `Debts.GetObligation` | `MOV-008`, `MOV-013`, `MOV-014`, `GAS-005`, `DEU-003`, `DEU-008`, `CIC-022` |
| Confirmar anulación lógica irreversible (y cascada conjunta sobre el préstamo interno en espera cuando exista, `G2`, rama `Anular`) | — | `MOV-008`, `DEU-008`, `GAS-005` |
| Delegar en `PF-004` la ejecución atómica única de la anulación: pasar a `Anulado` preservando datos y origen (sin efecto financiero ni marcado de ciclos) y anular lógicamente el préstamo interno en espera si aplica (`H2`, `Z3`, rama `Anular`) | `Movements.Annull`, `Debts.ManageObligation` | `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`, `DEU-008`, `GAS-005`, `CIC-011` |
| Rechazar íntegramente sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Revertir íntegramente sin efectos parciales ante cancelación o fallo (`E2`, `Z1`) | — | `MOV-010`, `MOV-011`, `CIC-009` |

## Ejemplo

1. **Confirmación de `Pendiente` originado en planificación (`PLA-009`):** al confirmar el plan del ciclo abierto `2026-04-01` en `PF-010`, nació una `Transferencia` ordinaria `Pendiente` de `400,00 EUR` hacia la `Cuenta Destino` exclusiva `Cuenta gastos comunes`, sin `Cuenta Origen` determinada y con fecha inicial prevista `2026-04-01`. Al ejecutar la transferencia bancaria el `2026-04-03`, el usuario invoca `Confirmar` (`C` → `C1`), selecciona la `Cuenta Origen` activa `Cuenta principal` e introduce la fecha real `2026-04-03` (la `Cuenta Destino` y el vínculo al plan permanecen no editables). `C2` verifica que ambas cuentas son `Efectivo` `Activa`s distintas, `2026-04-03` es posterior a su apertura y pertenece al mismo ciclo de la planificación origen. No hay préstamo interno (`C4` → `D`); `Movements.DetectPossibleDuplicate` no encuentra coincidencia y el ciclo sigue `Sin validar` (`F1` → `H1`). `H1` confirma el movimiento a `Activo` en una única operación atómica (y desde ese instante el cierre del plan del ciclo pasa a ser irreversible conforme a las reglas de `PF-010`). Si el usuario hubiera intentado confirmar con fecha del ciclo siguiente, `C3` → `E1` habría rechazado la operación sin cambios (`Z0`).
2. **Confirmación de financiación coordinada (`GAS-005`) con préstamo interno en espera:** un `Gasto` propio del ciclo anterior (ya `Cerrado` y `Validado`) nació coordinado con una `Transferencia` `Pendiente` de `150,00 EUR` con casilla `Anticipo` y su `DEU · Interna` en espera (`DEU-003`). En el ciclo actual, el usuario confirma la transferencia con la fecha bancaria real de hoy (`C2` admite la confirmación aunque el `Gasto` origen esté en un ciclo anterior bloqueado). `C5` comprueba en solo lectura la obligación en espera sin mutarla; `F` advierte si el ciclo de la fecha real estuviera `Validado` sin marcarlo aún; tras confirmación, `H1` pasa la transferencia a `Activo`, activa el `DEU · Interna` existente sin crear duplicados (habilitando futuras `Devolución de préstamo` en `PF-007`) y marca el ciclo de la fecha real si correspondía (`CIC-011`).
3. **Anulación de `Pendiente` con préstamo interno en espera:** antes de ejecutar la transferencia anterior, el usuario decide no realizarla y elige `Anular` (`C` → `G1`). La anulación se permite en cualquier momento sin bloqueo de `CIC-022`. `G1` detecta en solo lectura la obligación `DEU · Interna` en espera, `G2` solicita confirmación explícita de la anulación conjunta y `H2` delega en `PF-004` (`Movements.Annull`) la anulación atómica de la transferencia (`Pendiente -> Anulado`, preservando su origen `MOV-014` bajo «Incluir anulados») y de su obligación en espera, sin efecto financiero ni marcado `CIC-011`.
