# PF-004 — Anular un movimiento

**Dominios implicados:** `MOV` (propietario); `CIC`, `GAS`, `GAS-CMP`, `DEU`, `NOM`.
**Capacidades empleadas:** `Movements.Annull`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`, `Debts.GetObligation`, `Debts.ManageObligation`.
**Requisitos aplicables:** `MOV-002`, `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`, `CIC-008`..`012`, `CIC-022`, `GAS-002`, `GAS-003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-005`, `DEU-008`, `DEU-011`, `DEU-012`, `NOM-005`.

## Objetivo

Ejecutar la anulación lógica irreversible sin borrado físico (`Movements.Annull`, `MOV-008`, `MOV-010`, `MOV-013`) de un `Movimiento` en estado `Activo` o `Pendiente`, o de un `Split` completo, conservando sus datos históricos y relaciones funcionales (`MOV-014`):

- **Movimiento `Pendiente`:** permite su anulación en cualquier momento con independencia de su antigüedad y sin ventana `CIC-022`, sin efecto financiero ni marcado `CIC-011` (`MOV-008`, `MOV-013`). Si el pendiente origina una obligación `DEU · Interna` en espera (`GAS-005`), exige confirmación explícita para anular ambos de forma atómica (`DEU-008`).
- **Movimiento `Activo` o `Split`:** exige ventana temporal `CIC-022`, comprueba en solo lectura las protecciones de dominio y obligaciones (`GAS-003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-005`, `DEU-008`, `DEU-011`, `DEU-012`, `NOM-005`), distingue la anulación individual de un hijo `Split` frente al último hijo restante (que exige confirmar la anulación atómica completa del `Split`, `MOV-008`), solicita las confirmaciones de cascada o advertencias aplicables y evalúa sin marcar aún la afectación a ciclos validados (`CIC-009`, sin motivo humano por `CIC-010` y excluyendo compras de terceros y sus devoluciones de `CIC-011`).

Las reglas orquestadas específicas de financiación coordinada (`PF-005`), confirmación o anulación de pendientes (`PF-006`), préstamos internos (`PF-007`), devoluciones comerciales (`PF-009`) y liquidaciones compartidas (`PF-016`) delegan aquí la escritura única de anulación en `MOV`.

## Entradas

- **Identificador y alcance:** identificador estable del `Movimiento` (`Activo` o `Pendiente`) o del padre `Split`, y alcance solicitado (anulación individual de hijo `Split` o anulación completa del `Split`, `MOV-008`, `MOV-013`, `MOV-014`).
- **Confirmaciones explícitas (cuando procedan):**
  - confirmación de irreversibilidad de la anulación (`MOV-008`);
  - confirmación de cascada atómica cuando exista: anulación completa del `Split`, anulación de `DEU · Interna` `Vigente` sin liquidaciones activas vinculadas o anulación conjunta de financiación `GAS-005` `Pendiente` (incluida la triple anulación atómica `Gasto` + `Transferencia Pendiente` + `Préstamo interno`, `MOV-008`, `GAS-005`, `DEU-008`);
  - continuación tras advertencia no bloqueante cuando se anule un `Gasto` cuya financiación `GAS-005` ya esté `Activo` (se preservan intactos la `Transferencia` y su préstamo, `GAS-005`, `DEU-008`);
  - confirmación previa a modificar un ciclo validado computable (`CIC-009`, sin motivo humano por `CIC-010`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - La verificación de ventana (`B`), alcance de `Split` (`B`), protecciones de dominio (`C`, consultando `Debts.GetObligation` sin modificar obligaciones), cascadas/advertencias (`D`) y afectación previa a ciclo validado (`G`, `CIC-009`) se realizan en **solo lectura sin mutar datos**.
  - Toda mutación se concentra en un **único paso final (`H`)**, ejecutado una sola vez dentro de la **misma operación atómica (`MOV-010`)**: pasar el movimiento (o padre e hijos `Activo`s del `Split`, o el conjunto en cascada) a estado `Anulado` sin borrado físico (`Movements.Annull`), actualizar en cascada la obligación derivada cuando corresponda (`Debts.ManageObligation`) y aplicar el marcado informativo `Pendiente de revisión` sobre ciclos validados afectados cuando sea `Activo` y computable (`Cycles.MarkPending`, `CIC-008`, `CIC-011`, `CIC-012`).
- **Irreversibilidad y preservación histórica:** un movimiento `Anulado` conserva intactos sus datos y relaciones (`MOV-014`) y no admite edición, confirmación ni reactivación (`MOV-008`, `MOV-013`). El borrado físico y la creación de movimientos compensatorios ficticios quedan rechazados íntegramente (`MOV-008`, `MOV-010`).
- **Anulación de `Pendiente` y compras de terceros:** anular un `Pendiente` nunca exige `CIC-022` ni dispara `CIC-009`/`CIC-011` (`MOV-008`, `MOV-013`). Anular una compra pagada por tercero o su devolución comercial sí exige `CIC-022`, pero no altera cuentas propias ni gasto neto (`GAS-002`) y no dispara `CIC-011`.
- **Protecciones bloqueantes sin efectos parciales:** en particular, se rechaza de forma íntegra anular el único hijo `Activo` restante de un `Split` de forma aislada (`MOV-008`), anular un `Gasto` (o un `Split` con algún hijo) con `Devolución de gasto` `Activo` (`GAS-003`), anular un original con `DEU · Interna` que tenga `Devolución de préstamo` `Activo` o `Aportación a gasto` `Activo` vinculada (`DEU-008`, `DEU-011`, `DEU-012`), o anular una `Aportación a gasto` o compra de tercero que deje `Cobertura neta < 0` o agrave un déficit sobrevenido (`DEU-008`, `DEU-012`, `GAS-CMP-004`, `GAS-CMP-005`).
- **Grafo acíclico `MOV ↔ DEU`:** `Movements.Annull` escribe el cambio de estado una sola vez e invoca exclusivamente `Debts.GetObligation` y `Debts.ManageObligation` (nunca `Debts.RegisterInternalRepayment` ni `Debts.RegisterSharedSettlement`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Anular movimiento"]) --> S{"¿Estado actual del movimiento?"}

  S -- "Anulado" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  S -- "Pendiente" --> P["Comprobar alcance del pendiente<br/>(sin ventana temporal ni efecto financiero)"]
  P --> P1{"¿Origina deuda en espera?"}
  P1 -- "Sí" --> P2{"¿Confirmar anulación conjunta<br/>irreversible?"}
  P1 -- "No" --> P3{"¿Confirmar anulación irreversible<br/>del pendiente?"}
  P2 -- "No" --> Z1(["Cancelado sin cambios"])
  P3 -- "No" --> Z1
  P2 -- "Sí" --> H["Ejecutar anulación atómica: pasar a Anulado,<br/>aplicar cascada y marcar ciclos si aplica"]
  P3 -- "Sí" --> H

  S -- "Activo" --> B["Validar ventana temporal y alcance<br/>individual o de Split completo"]
  B --> B1{"¿Ventana y alcance válidos?"}
  B1 -- "No" --> E1

  B1 -- "Sí" --> C["Comprobar en solo lectura protecciones<br/>de dominio y obligaciones"]
  C --> C1{"¿Sin bloqueos de protección?"}
  C1 -- "No" --> E1

  C1 -- "Sí" --> D["Evaluar cascadas confirmables,<br/>preservaciones y advertencias"]
  D --> D1{"¿Implica cascada o aviso<br/>de financiación activa?"}
  D1 -- "Sí" --> D2{"¿Confirmar anulación irreversible,<br/>cascada o preservación?"}
  D1 -- "No" --> D3{"¿Confirmar anulación irreversible?"}
  D2 -- "No" --> Z1
  D3 -- "No" --> Z1
  D2 -- "Sí" --> G["Evaluar afectación a ciclo validado<br/>(sin marcar todavía y sin motivo)"]
  D3 -- "Sí" --> G

  G --> G1{"¿Afecta a ciclo validado<br/>computable?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H
  G1 -- "No" --> H

  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Movimiento anulado"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class P,B,C,D,G,H activity;
  class S,P1,P2,P3,B1,C1,D1,D2,D3,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar anulación lógica de un movimiento o `Split` (`A`) | `Movements.Annull` | `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014` |
| Bifurcar por estado actual del movimiento (`Activo`, `Pendiente` o `Anulado`, `S`) | — | `MOV-008`, `MOV-013` |
| Comprobar alcance de anulación de un `Pendiente` —sin ventana `CIC-022` ni efecto financiero ni `CIC-011`— y detectar si origina un préstamo en espera (`P`, `P1`) | `Movements.Annull`, `Debts.GetObligation` *(si procede)* | `MOV-008`, `MOV-013`, `MOV-014`, `CIC-011`, `CIC-022`, `GAS-005`, `DEU-008` |
| Confirmar anulación irreversible del `Pendiente` y, si origina `DEU · Interna` en espera, la anulación conjunta atómica (`P2`, `P3`) | — | `MOV-008`, `MOV-010`, `GAS-005`, `DEU-008` |
| Validar ventana temporal y alcance individual o completo de `Split` —rechazando anular de forma aislada el último hijo `Activo` restante— (`B`, `B1`) | `Movements.Annull`, `Cycles.ValidateModificationWindow` | `MOV-002`, `MOV-008`, `MOV-010`, `CIC-022` |
| Comprobar en solo lectura protecciones de dominio y obligaciones: `Devolución de gasto` `Activo`, `DEU · Interna` con liquidaciones activas, invariante de cobertura en `DEU · Compartida`, caso compartido y efectos de asociación salarial 1:1 (`C`, `C1`) | `Debts.GetObligation` | `GAS-002`, `GAS-003`, `GAS-005`, `GAS-CMP-004`, `GAS-CMP-005`, `DEU-008`, `DEU-011`, `DEU-012`, `NOM-005` |
| Evaluar cascadas confirmables (`DEU · Interna` sin liquidaciones activas, financiación `GAS-005` `Pendiente` incluida triple anulación, `Split` completo) y advertencia no bloqueante con financiación `GAS-005` `Activo` preservada (`D`, `D1`, `D2`, `D3`) | `Debts.GetObligation` *(consulta previa, sin mutar)* | `MOV-008`, `MOV-010`, `GAS-005`, `DEU-008` |
| Evaluar afectación a ciclo validado sin marcar todavía y sin motivo —sin marcado en compras de terceros ni sus devoluciones— (`G`, `G1`, `G2`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`..`012`, `GAS-002` |
| Rechazar de forma íntegra sin efectos parciales (`E1`, `Z0`) | — | `MOV-008`, `MOV-010`, `CIC-022` |
| Ejecutar anulación atómica única: pasar movimiento(s) a `Anulado` preservando datos y relaciones, actualizar cascada en `DEU` y aplicar marcado `Pendiente de revisión` sobre ciclos validados computables cuando proceda (`H`, `Z2`) | `Movements.Annull`, `Debts.ManageObligation`, `Cycles.MarkPending` *(marcado efectivo solo en `Activo` computable)* | `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`, `GAS-002`, `GAS-005`, `GAS-CMP-005`, `DEU-008`, `CIC-008`, `CIC-011`, `CIC-012` |
| Revertir sin efectos parciales ante fallo o cancelación (`E2`, `Z1`) | — | `MOV-008`, `MOV-010`, `CIC-009` |

## Ejemplo

1. **Último hijo `Activo` de un `Split` y anulación completa con cascada:** un `Split` `Activo` del ciclo actual conserva un único hijo `Gasto` ordinario propio marcado `A reponer` (sin devoluciones ni aportaciones vinculadas activas). Intentar anular ese hijo de forma aislada se rechaza en `B`/`B1` (`E1` → `Z0`) para no dejar un padre `Split` sin hijos (`MOV-008`). Al solicitar la anulación completa del `Split`, `C` confirma que no existen bloqueos, `D`/`D2` solicita confirmación explícita para anular conjuntamente padre, hijo y `DEU · Interna` (`DEU-008`), y `H` aplica la anulación lógica atómica de los tres elementos preservando su histórico bajo «Incluir anulados».
2. **Triple anulación atómica en financiación coordinada `GAS-005` `Pendiente`:** un `Gasto` propio `Activo` originó una `Transferencia` de financiación `Pendiente` con casilla `Anticipo` (`DEU · Interna` en `Pendiente de desembolso`). Al anular el `Gasto` dentro de `CIC-022`, `D`/`D2` exige confirmación explícita de la triple anulación atómica (`Gasto` + `Transferencia Pendiente` + `Préstamo interno`). Si el ciclo del `Gasto` está `Validado`, `G` muestra la advertencia `CIC-009` (sin motivo por `CIC-010`) y `H` anula los tres elementos y marca el ciclo validado en una única operación atómica. Si la `Transferencia` ya hubiera estado `Activo`, `D`/`D2` advertiría sin bloquear y `H` anularía únicamente el `Gasto` preservando intactos la `Transferencia` y su préstamo (`GAS-005`, `DEU-008`).
3. **Anulación de `Movimiento` `Pendiente` antiguo sin efecto en ciclos:** el usuario anula una `Transferencia` `Pendiente` originada en planificación de un ciclo anterior ya `Cerrado` y `Validado`. Por la rama `S` → `P` → `P1` → `P3`, no se aplica `CIC-022`, no se evalúa `CIC-009` ni se marca `CIC-011`, y tras confirmación irreversible `H` la pasa a `Anulado` conservando su relación de origen (`MOV-014`).
