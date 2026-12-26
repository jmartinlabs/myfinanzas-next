# PF-009 — Gestionar devolución de gasto

**Dominios implicados:** `GAS` (propietario); `MOV`, `CUE`, `GAS-CMP`, `DEU`, `CIC`.
**Capacidades empleadas:** `Expenses.RegisterReturn`, `Expenses.ReturnCapacity`, `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Accounts.GetAccount`, `SharedExpenses.AllocateShares`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`.
**Requisitos aplicables:** `GAS-003`, `MOV-002`, `MOV-006`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `CUE-002`, `CUE-004`, `GAS-CMP-004`, `GAS-CMP-005`, `DEU-007`..`009`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`.

## Objetivo

Gestionar de forma atómica el alta, la corrección y la anulación de una `Devolución de gasto` comercial (`Expenses.RegisterReturn`, `GAS-003`, `MOV-006` con `Permite alta directa = No`) vinculada a un `Gasto` ordinario `Activo` elegible:

- **Devolución de compra propia (`Pagado por` vacío):** `Transferencia` contextual con `Cuenta Origen = Exterior` (`CUE-002`) y `Cuenta Destino` propia `Activa` de naturaleza `Efectivo` (`CUE-004`), con impacto en saldos propios y gasto neto en su ciclo real, sujeta a `CIC-022` y a `CIC-009`/`CIC-011`. Si el gasto originó un `DEU · Interna` `Vigente`, reduce su pendiente solo cuando `Cuenta Destino` coincide con la cuenta a reponer, incluso si está `Caducado` (`DEU-007`, `DEU-009`).
- **Devolución de compra de tercero (`Pagado por` informado):** vinculada al mismo `Gasto` y al mismo `Pagado por` original, sin cuenta propia ficticia ni efecto en saldos propios o gasto neto, sujeta a `CIC-022` pero **excluida de `CIC-009`/`CIC-011`**. Reduce el coste común y la cobertura del pagador original (`GAS-CMP-005`, `DEU-007`).
- **Capacidad devuelta, herencia y no bloqueo por exceso sobrevenido:** calcula en vivo la capacidad devuelta pendiente (`Expenses.ReturnCapacity`, `GAS-003`), hereda `Agrupador` y clasificación/`Detalle` del gasto original sin editarlos (`MOV-014`), se admite incluso si el `Agrupador` está `Cerrado` (`GAS-CMP-004`) y **nunca queda bloqueada** aunque provoque un exceso sobrevenido o una cobertura negativa sobrevenida o «Reparto pendiente de ajustar» (`DEU-008`, `GAS-CMP-005`).

La escritura atómica única del `Movimiento` se delega en `PF-002` (`Movements.Register`), `PF-003` (`Movements.Correct`) o `PF-004` (`Movements.Annull`). No se duplica aquí el cierre/reapertura ni el ajuste del acuerdo del caso compartido (`PF-008`), ni las reglas de devolución de préstamo o liquidaciones compartidas (`PF-007`, `PF-016`).

## Entradas

- **Operación solicitada:** alta de nueva `Devolución de gasto`, corrección de devolución `Activo` o anulación lógica de devolución `Activo` (`GAS-003`, `MOV-008`, `MOV-009`).
- **Identificador de contexto:** `Gasto` ordinario `Activo` original (en alta; nunca `Amortización extraordinaria` ni padre `Split`) o `Devolución de gasto` `Activo` existente (en corrección/anulación, `MOV-006`, `MOV-014`).
- **Datos editables de la devolución (`GAS-003`, `MOV-002`):**
  - `Fecha` civil no futura, `>= Fecha` del `Gasto` original y dentro de `CIC-022`;
  - `Importe` estrictamente positivo al céntimo y `<= capacidad devuelta pendiente` (en corrección, excluyendo la propia devolución);
  - `Cuenta Destino` ordinaria `Efectivo` `Activa` (solo en devolución de compra propia; en corrección puede conservarse la existente si está `Inactiva`) y `Concepto` opcional.
- **Confirmaciones explícitas (cuando procedan):** confirmación irreversible en anulación (`MOV-008`) y confirmación previa a afectar ciclos validados únicamente en devolución de compra propia (`CIC-009`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las validaciones de elegibilidad del original, capacidad devuelta (`Expenses.ReturnCapacity`), ventana `CIC-022` (`Cycles.ValidateModificationWindow`), inmutabilidades, cuentas (`Accounts.GetAccount`) y evaluación informativa de impacto en obligaciones y caso compartido (`D` mediante `Debts.GetObligation`, `Debts.PositionsAtDate` y `SharedExpenses.AllocateShares`) se ejecutan en **solo lectura sin mutar datos**.
  - La advertencia previa de ciclos validados (`G`, `CIC-009`, solo en devoluciones de compra propia) **no marca todavía ningún ciclo** antes de recibir confirmación expresa.
  - Toda mutación se concentra en un **único paso final (`H`)**, delegando de forma atómica en `Movements.Register` (`PF-002`), `Movements.Correct` (`PF-003`) o `Movements.Annull` (`PF-004`) junto con el marcado informativo `Pendiente de revisión` sobre todos los ciclos validados afectados de la propia devolución cuando sea compra propia (tanto el de origen como el de destino cuando una corrección modifique la fecha, `Cycles.MarkPending`, `CIC-008`, `CIC-011`, sin marcar el ciclo histórico del `Gasto` original).
- **No bloqueo por exceso sobrevenido ni por `Agrupador` `Cerrado`:** una devolución comercial real se permite con el `Agrupador` `Cerrado` (`GAS-CMP-004`) y no se bloquea si genera exceso sobrevenido en `DEU · Interna`, cobertura negativa sobrevenida en `DEU · Compartida`, reactivación de pendientes tras cierre o descuadre «Reparto pendiente de ajustar» (`GAS-CMP-005`, `DEU-008`, `DEU-009`).
- **Exclusión de `CIC-011` en devoluciones de terceros:** las devoluciones comerciales de compras pagadas por terceros no afectan a cuentas propias ni a gasto neto propio y no disparan `CIC-009` ni `CIC-011`, aunque siguen sujetas a `CIC-022`.
- **Rechazo íntegro:** superar la capacidad devuelta pendiente, intentar devolver desde una `Amortización extraordinaria` o padre `Split`, cambiar de pagador o incumplir `CIC-022` rechaza toda la operación sin efectos parciales (`MOV-010`, `GAS-003`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Gestionar devolución de gasto"]) --> S{"¿Operación sobre devolución?"}

  S -- "Alta" --> B["Validar gasto original elegible, capacidad<br/>pendiente y ventana temporal"]
  B --> B1{"¿Gasto elegible, capacidad<br/>y ventana válidas?"}
  B1 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])
  B1 -- "Sí" --> C["Validar pagador original, herencia de atributos,<br/>fecha e importe y cuenta propia si aplica"]

  S -- "Corrección" --> K["Validar estado Activo, inmutabilidades, capacidad<br/>excluyendo la propia devolución y ventana"]
  K --> K1{"¿Inmutabilidades, capacidad<br/>y ventana válidas?"}
  K1 -- "No" --> E1
  K1 -- "Sí" --> C

  C --> C1{"¿Pagador, cuenta y<br/>datos válidos?"}
  C1 -- "No" --> E1
  C1 -- "Sí" --> D["Evaluar en solo lectura impacto informativo<br/>en deuda y caso compartido (sin bloquear)"]

  S -- "Anulación" --> M["Validar estado Activo y ventana temporal"]
  M --> M1{"¿Estado y ventana válidos?"}
  M1 -- "No" --> E1
  M1 -- "Sí" --> M2{"¿Confirmar anulación irreversible?"}
  M2 -- "No" --> Z1(["Cancelado sin cambios"])
  M2 -- "Sí" --> D

  D --> D1{"¿Compra propia o de tercero?"}
  D1 -- "De tercero" --> H["Ejecutar operación atómica delegada en el<br/>movimiento y marcar ciclos si aplica"]
  D1 -- "Propia" --> G["Evaluar afectación a ciclo validado<br/>(sin marcar todavía)"]
  G --> G1{"¿Afecta a ciclo validado?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H
  G1 -- "No" --> H

  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Devolución gestionada"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,K,C,M,D,G,H activity;
  class S,B1,K1,C1,M1,M2,D1,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar alta, corrección o anulación de una `Devolución de gasto` (`A`, `S`) | `Expenses.RegisterReturn` | `GAS-003`, `MOV-006`, `MOV-008`, `MOV-009`, `MOV-013`, `MOV-014` |
| Validar `Gasto` ordinario `Activo` elegible (admitiendo `Agrupador` `Cerrado`), calcular capacidad devuelta pendiente en vivo y comprobar ventana `CIC-022` de la devolución en alta (`B`, `B1`) | `Expenses.RegisterReturn`, `Expenses.ReturnCapacity`, `Cycles.ValidateModificationWindow` | `GAS-003`, `GAS-CMP-004`, `MOV-002`, `MOV-006`, `MOV-013`, `MOV-014`, `CIC-022` |
| Validar estado `Activo`, atributos inmutables, capacidad devuelta excluyendo la propia devolución y ventana `CIC-022` en corrección (`K`, `K1`) | `Expenses.RegisterReturn`, `Expenses.ReturnCapacity`, `Cycles.ValidateModificationWindow` | `GAS-003`, `MOV-002`, `MOV-009`, `MOV-013`, `MOV-014`, `CIC-022` |
| Validar limitación al pagador original, herencia de `Agrupador`/clasificación/`Detalle`, `Fecha >= Fecha` del original e importe positivo, y `Cuenta Origen = Exterior` / `Cuenta Destino` `Efectivo` solo en compras propias (`C`, `C1`) | `Expenses.RegisterReturn`, `Accounts.GetAccount` *(solo compras propias)* | `GAS-003`, `MOV-002`, `MOV-006`, `MOV-014`, `CUE-002`, `CUE-004` |
| Validar estado `Activo` y ventana `CIC-022` en anulación y solicitar confirmación irreversible (`M`, `M1`, `M2`) | `Expenses.RegisterReturn`, `Cycles.ValidateModificationWindow` | `GAS-003`, `MOV-008`, `MOV-013`, `CIC-022` |
| Evaluar en solo lectura y sin bloquear el impacto informativo en `DEU · Interna` (incluido `Caducado` y exceso sobrevenido), `DEU · Compartida` (cobertura negativa sobrevenida o reactivación tras cierre) y recálculo del reparto (`D`) | `Debts.GetObligation`, `Debts.PositionsAtDate`, `SharedExpenses.AllocateShares` *(cuando proceda)* | `GAS-003`, `GAS-CMP-004`, `GAS-CMP-005`, `DEU-007`..`009` |
| Bifurcar por pagador original: devolver compra de tercero omite `CIC-009`/`CIC-011` (`D1`) | — | `GAS-003`, `CIC-011` |
| Evaluar afectación a los ciclos validados afectados de la devolución propia (origen y destino si cambia la fecha) sin marcar todavía —sin afectar al ciclo histórico del original— (`G`, `G1`, `G2`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`, `CIC-011` |
| Rechazar de forma íntegra sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `GAS-003`, `CIC-022` |
| Ejecutar la operación atómica única delegando en `PF-002`, `PF-003` o `PF-004` y marcando todos los ciclos validados afectados de la devolución (origen y destino si cambia la fecha) cuando sea compra propia y proceda (`H`, `Z2`) | `Movements.Register` *(alta)*, `Movements.Correct` *(corrección)*, `Movements.Annull` *(anulación)*, `Cycles.MarkPending` *(marcado efectivo solo en compras propias)* | `GAS-003`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `GAS-CMP-005`, `DEU-007`..`009`, `CIC-008`, `CIC-011` |
| Revertir sin efectos parciales ante fallo o cancelación (`E2`, `Z1`) | — | `MOV-010`, `CIC-009` |

## Ejemplo

1. **Devolución comercial propia sobre `Gasto` con `DEU · Interna` en `Agrupador` `Cerrado`:** un `Gasto` ordinario propio de `100,00 EUR` en un `Agrupador` `Compartido` ya `Cerrado` originó un préstamo interno `Vigente` (`Caducado`, con `40,00 EUR` aún pendientes). El usuario registra una `Devolución de gasto` de `50,00 EUR` en el ciclo actual hacia la misma cuenta a reponer. En `B`..`C1` se admite pese al `Agrupador` `Cerrado` (`GAS-CMP-004`) y se valida la capacidad devuelta (`100,00 EUR`). En `D` se informa en solo lectura que la devolución reduce el `Pendiente interno` a `0,00 EUR` (`Liquidado`) con un exceso informativo de `10,00 EUR` y que el reparto del caso compartido queda pendiente de ajustar si los fijos superan el nuevo coste común, sin bloquear el hecho real (`GAS-CMP-005`, `DEU-008`, `DEU-009`). Tras confirmar `G` si el ciclo actual está validado, `H` delega en `PF-002` (`Movements.Register`) y marca únicamente el ciclo actual (`CIC-011`), dejando intacto el ciclo histórico del gasto.
2. **Devolución comercial de compra de tercero (`Pagado por` informado):** sobre una compra de tercero `Activo` de `80,00 EUR` en un `Agrupador` `Compartido`, se registra una devolución de `30,00 EUR` vinculada al mismo `Pagado por` original (`B`..`C1`, sin `Cuenta Destino` propia). `D` evalúa en solo lectura la reducción de coste común y cobertura neta del pagador (`GAS-CMP-005`, `DEU-007`). Por `D1` («De tercero»), se omiten `CIC-009` y `CIC-011` y `H` delega directamente en `PF-002` (`Movements.Register`).
3. **Rechazo por exceso de capacidad devuelta en corrección:** sobre una compra con `100,00 EUR` originales y dos devoluciones `Activo` de `40,00 EUR` y `50,00 EUR`, intentar corregir la primera devolución a `60,00 EUR` supera la capacidad devuelta pendiente excluyendo la propia devolución (`100,00 − 50,00 = 50,00 EUR`). `K`/`K1` rechaza la corrección íntegramente (`E1` → `Z0`) sin alterar ninguno de los movimientos (`GAS-003`, `MOV-010`).
