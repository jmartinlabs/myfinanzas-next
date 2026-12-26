# PF-005 — Registrar gasto con financiación coordinada

**Dominios implicados:** `GAS` (propietario); `MOV`, `TRA`, `DEU`, `CIC`.
**Capacidades empleadas:** `Expenses.RegisterWithFinancing`, `Expenses.Recognize`, `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Transfers.ExecuteOrdinary`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`.
**Requisitos aplicables:** `GAS-001`, `GAS-005`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `TRA-001`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-017`, `CIC-022`.

## Objetivo

Coordinar de forma atómica (`Expenses.RegisterWithFinancing`, `GAS-005`) el ciclo de vida de un `Gasto` ordinario propio (`Activo`) y su `Transferencia` ordinaria de financiación asociada (`Activo` o `Pendiente`), preservando sus relaciones funcionales derivadas (`MOV-014`) y la exclusión mutua en `DEU · Interna` (`DEU-004`):

- **Alta coordinada:** registra conjuntamente el `Gasto` ordinario propio (`Pagado por` vacío, nunca padre `Split` ni `Amortización extraordinaria`, `GAS-001`) y su `Transferencia` ordinaria de financiación (`TRA-001`, sin `Agrupador`, `Cuenta Destino` fijada automáticamente a la `Cuenta Origen` del `Gasto`, importe elegido por el usuario y casilla opcional `Anticipo` excluyente con `A reponer` en el `Gasto`), delegando la escritura atómica única en `PF-002` (`Movements.Register`). Si la `Transferencia` nace `Pendiente`, carece de efecto financiero hasta su confirmación posterior en `PF-006`.
- **Corrección del par coordinado:** aplica los bloqueos específicos del par (`Tipo`, `Subtipo` y `Cuenta Origen` en el `Gasto`; `Cuenta Destino`, relación de origen, `Tipo` y `Subtipo` en la `Transferencia` `Activo`, `GAS-005`), las protecciones de `DEU · Interna` (`DEU-008`) y la ventana temporal (`CIC-022`), delegando la escritura única en `PF-003` (`Movements.Correct`).
- **Anulación del par o de la financiación:** gobierna la anulación conjunta confirmada cuando la `Transferencia` esté `Pendiente` (incluida la **anulación triple atómica** con préstamo en espera, `GAS-005`, `DEU-008`), la anulación aislada de la `Transferencia` `Pendiente` y la preservación con advertencia no bloqueante cuando la `Transferencia` ya esté `Activo`, delegando la escritura única en `PF-004` (`Movements.Annull`).

La confirmación posterior de la `Transferencia` `Pendiente` (posible con una fecha bancaria real en `CIC-022` incluso si el `Gasto` ya reside en un ciclo bloqueado, activando el préstamo ya creado sin crear uno nuevo, `GAS-005`, `DEU-009`) reside exclusivamente en `PF-006` y no se duplica aquí. Tampoco se duplica aquí la gestión de reposiciones (`PF-007`).

## Entradas

- **Operación solicitada sobre el par coordinado:** alta coordinada, corrección (del `Gasto` o de la `Transferencia` `Activo`) o anulación (del `Gasto` con financiación o solo de la `Transferencia` `Pendiente`, `GAS-005`, `MOV-008`, `MOV-009`).
- **Datos del `Gasto` ordinario propio (`GAS-001`):** fecha civil, importe, `Cuenta Origen` y atributos elegibles de gasto (incluida la casilla opcional `A reponer`).
- **Datos de la `Transferencia` ordinaria de financiación (`TRA-001`, `GAS-005`):** estado inicial (`Activo` o `Pendiente`), `Cuenta Origen`, importe propio elegido (igual o distinto del `Gasto`), fecha civil (cuando nazca `Activo`), `Concepto` opcional y casilla opcional `Anticipo` (elegible solo al alta coordinada si la `Transferencia` nace `Pendiente` o `Activo` en el ciclo actual, `DEU-003`, `DEU-004`). La `Cuenta Destino` queda derivada y fijada a la `Cuenta Origen` del `Gasto`.
- **Confirmaciones explícitas (cuando procedan):** anulación conjunta atómica (con o sin préstamo en espera), continuación con advertencia no bloqueante al anular un `Gasto` cuya financiación ya esté `Activo`, y modificación de ciclo validado (`CIC-009`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las comprobaciones previas de elegibilidad del par (`B`, `K`, `M`), ventana temporal (`CIC-022`), exclusión mutua `A reponer` ↔ `Anticipo` (`DEU-004`), estado lógico/vínculos y situaciones derivadas en `DEU` (`C`, `K2`, `M` mediante `Debts.GetObligation` y `Debts.PositionsAtDate` en solo lectura) y advertencia de ciclo validado (`G`, `CIC-009`) **no modifican datos ni marcan ciclos todavía**.
  - Toda persistencia se delega en una **única ejecución atómica final (`H`)** invocando la operación correspondiente en `MOV` (`Movements.Register` / `PF-002` en alta, `Movements.Correct` / `PF-003` en corrección o `Movements.Annull` / `PF-004` en anulación) junto con el marcado informativo de ciclos validados afectados cuando proceda (`Cycles.MarkPending`, `CIC-008`, `CIC-011`).
- **Jerarquía y exclusión mutua (`GAS-005`, `DEU-004`):** sin `Anticipo`, la relación funcional es `Gasto → Transferencia`; con `Anticipo` (`DEU · Interna` vigente originado por la `Transferencia`), la relación es `Gasto → Transferencia de financiación → Reposiciones`, incluso si el `Gasto` pertenece a un `Agrupador`. Un `Gasto` y su `Transferencia` `GAS-005` (`Pendiente` o `Activo`) nunca pueden mantener simultáneamente dos `DEU · Interna` en estado `Vigente`.
- **Restricciones del estado `Pendiente` (`MOV-013`, `GAS-005`):** mientras la `Transferencia` permanezca `Pendiente`, carece de efecto financiero, no admite marcar/desmarcar/volver a marcar `Anticipo` ni ser editada en corrección, y solo admite las tres acciones de `MOV-013` (confirmar en `PF-006`, anular en cualquier momento sin `CIC-022` ni `CIC-011`, o alternar la marca `Pendiente de revisar`).
- **Anulación selectiva y preservación:** anular un `Gasto` con financiación `Pendiente` sin préstamo exige confirmación conjunta; con préstamo en espera exige confirmación de la **triple anulación atómica** (`Gasto` + `Transferencia Pendiente` + `Préstamo interno`, `DEU-008`). Anular un `Gasto` con financiación `Activo` advierte sin bloquear y preserva intactos la `Transferencia` y su préstamo.
- **Rechazo íntegro:** cualquier error de elegibilidad, exclusión mutua, bloqueo de campo o falta de confirmación rechaza o cancela toda la operación sin efectos parciales (`MOV-010`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Gestionar gasto con financiación"]) --> S{"¿Operación sobre el par coordinado?"}

  S -- "Alta coordinada" --> B["Validar gasto propio, financiación ordinaria,<br/>destino fijado y ventana"]
  B --> B1{"¿Estructura del par y<br/>ventana válidas?"}
  B1 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])
  B1 -- "Sí" --> C["Comprobar en solo lectura exclusión mutua<br/>y elegibilidad de deuda"]
  C --> C1{"¿Exclusión y deuda válidas?"}
  C1 -- "No" --> E1
  C1 -- "Sí" --> G["Evaluar afectación a ciclos validados<br/>(sin marcar todavía)"]

  S -- "Corrección" --> K["Validar bloqueos de edición del par,<br/>ciclo y ventana temporal"]
  K --> K1{"¿Atributos editables y<br/>ventana válidos?"}
  K1 -- "No" --> E1
  K1 -- "Sí" --> K2["Comprobar en solo lectura estado,<br/>exclusiones y cotas de deuda"]
  K2 --> K3{"¿Coherencia con deuda válida?"}
  K3 -- "No" --> E1
  K3 -- "Sí" --> G

  S -- "Anulación" --> M["Consultar estado de financiación y deuda<br/>y validar ventana aplicable"]
  M --> M1{"¿Alcance y estado de la<br/>financiación?"}
  M1 -- "Inválido o bloqueado" --> E1
  M1 -- "Solo transferencia Pendiente" --> M2{"¿Confirmar anulación conjunta<br/>con préstamo si aplica?"}
  M2 -- "No" --> Z1(["Cancelado sin cambios"])
  M2 -- "Sí" --> H["Ejecutar operación atómica delegada en el movimiento<br/>y marcar ciclos validados si aplica"]
  M1 -- "Gasto con financiación Pendiente" --> M3{"¿Confirmar anulación conjunta<br/>o triple atómica?"}
  M3 -- "No" --> Z1
  M3 -- "Sí" --> G
  M1 -- "Gasto con financiación Activa" --> M4{"¿Confirmar anulación preservando<br/>la financiación activa?"}
  M4 -- "No" --> Z1
  M4 -- "Sí" --> G

  G --> G1{"¿Afecta a ciclo validado<br/>computable?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H
  G1 -- "No" --> H

  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Operación coordinada completada"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C,K,K2,M,G,H activity;
  class S,B1,C1,K1,K3,M1,M2,M3,M4,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar alta coordinada, corrección o anulación del par gasto y financiación (`A`, `S`) | `Expenses.RegisterWithFinancing` | `GAS-005`, `MOV-008`, `MOV-009`, `MOV-013`, `MOV-014` |
| Validar el `Gasto` ordinario propio, la `Transferencia` ordinaria (sin `Agrupador`, `Cuenta Destino` fijada a la `Cuenta Origen` del gasto), los ciclos y la ventana temporal en el alta (`B`, `B1`) | `Expenses.RegisterWithFinancing`, `Expenses.Recognize`, `Transfers.ExecuteOrdinary`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `GAS-001`, `GAS-005`, `TRA-001`, `MOV-013`, `MOV-014`, `CIC-017`, `CIC-022` |
| Comprobar en solo lectura la exclusión mutua `A reponer` ↔ `Anticipo` y la elegibilidad de `DEU · Interna` en el alta (`C`, `C1`) | `Debts.GetObligation`, `Debts.PositionsAtDate` *(solo lectura, si procede)* | `DEU-003`, `DEU-004`, `DEU-009`, `GAS-005` |
| Validar los bloqueos específicos del par en corrección (`Tipo`, `Subtipo` y `Cuenta Origen` en el gasto; `Cuenta Destino`, relación de origen, `Tipo` y `Subtipo` en la financiación `Activo`), ciclo y ventana (`K`, `K1`) | `Expenses.RegisterWithFinancing`, `Expenses.Recognize`, `Transfers.ExecuteOrdinary`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `GAS-001`, `GAS-005`, `TRA-001`, `MOV-009`, `MOV-014`, `CIC-017`, `CIC-022` |
| Comprobar en solo lectura estado lógico, exclusiones mutuas y cotas de deuda en corrección (`K2`, `K3`) | `Debts.GetObligation`, `Debts.PositionsAtDate` | `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`, `GAS-005` |
| Consultar en solo lectura estado de la financiación y obligaciones vinculadas, y validar ventana aplicable en anulación —sin `CIC-022` al anular únicamente la financiación `Pendiente`— (`M`, `M1`) | `Expenses.RegisterWithFinancing`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Cycles.ValidateModificationWindow` *(no aplicable a pendiente aislado)* | `GAS-005`, `MOV-008`, `MOV-013`, `DEU-008`, `DEU-009`, `CIC-022` |
| Confirmar anulación irreversible del pendiente aislado (con cascada si tiene préstamo en espera), anulación conjunta o triple atómica al anular el gasto con financiación `Pendiente`, o preservación con aviso al anular el gasto con financiación `Activo` (`M2`, `M3`, `M4`) | — | `GAS-005`, `MOV-008`, `MOV-010`, `DEU-008` |
| Evaluar afectación a ciclo(s) validado(s) sin marcar todavía —excluyendo la financiación `Pendiente`— (`G`, `G1`, `G2`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`, `CIC-011`, `GAS-005`, `MOV-013` |
| Rechazar de forma íntegra sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `GAS-005`, `DEU-004`, `CIC-022` |
| Ejecutar la operación atómica única delegando en `PF-002`, `PF-003` o `PF-004` y marcando ciclos validados afectados cuando proceda (`H`, `Z2`) | `Movements.Register` *(alta)*, `Movements.Correct` *(corrección)*, `Movements.Annull` *(anulación)*, `Cycles.MarkPending` *(marcado efectivo cuando proceda)* | `GAS-005`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `DEU-003`, `DEU-008`, `DEU-009`, `CIC-008`, `CIC-011` |
| Revertir sin efectos parciales ante fallo o cancelación (`E2`, `Z1`) | — | `MOV-010`, `CIC-009` |

## Ejemplo

1. **Alta coordinada con `Transferencia` `Pendiente` y casilla `Anticipo`:** el usuario registra un `Gasto` ordinario propio `Activo` de `120,00 EUR` en el ciclo actual (sin marcar `A reponer`) junto con su `Transferencia` de financiación ordinaria en estado `Pendiente` por `120,00 EUR` con casilla `Anticipo` y `Cuenta Destino` fijada a la `Cuenta Origen` del gasto. En `B`..`C1` se valida la exclusión mutua (`DEU-004`) y la elegibilidad del par en solo lectura. Tras confirmar `G` si el ciclo está validado, `H` delega en `PF-002` (`Movements.Register`), creando de forma atómica el `Gasto` `Activo`, la `Transferencia` `Pendiente` (sin efecto financiero) y el `DEU · Interna` en espera (`Pendiente de desembolso`, `DEU-003`, `DEU-009`). La posterior confirmación bancaria corresponde a `PF-006`.
2. **Rechazo por exclusión mutua `A reponer` ↔ `Anticipo`:** si el usuario intenta marcar `A reponer` en el `Gasto` mientras su `Transferencia` de financiación `GAS-005` (`Pendiente` o `Activo`) ya mantiene un `DEU · Interna` `Vigente` por `Anticipo`, `C`/`C1` o `K2`/`K3` detecta el conflicto en solo lectura (`DEU-004`) y `E1` rechaza toda la operación sin efectos parciales (`Z0`).
3. **Anulación del `Gasto` con financiación `Pendiente` con préstamo en espera vs `Activo`:** si la `Transferencia` de financiación sigue `Pendiente` con préstamo en espera, `M1` → `M3` exige confirmación expresa de la triple anulación atómica (`Gasto` + `Transferencia Pendiente` + `Préstamo interno`) y `H` delega en `PF-004` (`Movements.Annull`). Si la `Transferencia` ya está `Activo`, `M1` → `M4` muestra advertencia no bloqueante y `H` anula únicamente el `Gasto`, preservando intactos la `Transferencia` y su préstamo (`GAS-005`, `DEU-008`).
