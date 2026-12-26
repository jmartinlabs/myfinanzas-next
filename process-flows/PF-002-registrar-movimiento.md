# PF-002 — Registrar movimiento

**Dominios implicados:** `MOV` (propietario); `CIC`, `CUE`, `CLA`, `PLA`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`.
**Capacidades empleadas:** `Movements.Register`, `Movements.DetectPossibleDuplicate`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`, `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Expenses.Recognize`, `Income.Recognize`, `Transfers.ExecuteOrdinary`, `Investments.ValidateOperation`, `Debts.GetObligation`, `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`.
**Requisitos aplicables:** `MOV-001`..`007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`, `CIC-017`, `CIC-020`, `CIC-022`, `CUE-002`..`005`, `CUE-008`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `PLA-006`, `PLA-009`, `GAS-001`, `GAS-CMP-001`, `GAS-CMP-007`, `ING-001`, `TRA-001`, `INV-001`, `INV-002`, `INV-007`, `DEU-003`..`009`, `DEU-012`.

## Objetivo

Ejecutar el alta atómica de un hecho económico en `MOV` diferenciando explícitamente su estado inicial (`MOV-001`, `MOV-013`):

- **Alta `Activo` (alta directa o delegación contextual ejecutada):** registra un hecho individual, padre e hijos `Split`, compra pagada por tercero o variante contextual delegada en `MOV` —incluida la `Aportación a gasto` voluntaria en `Agrupador` `Normal`—, aplicando las validaciones completas de ejecución, comprobaciones previas de solo lectura en `DEU`, advertencias no bloqueantes (`MOV-011`, `CIC-009`) y persistencia/sincronización atómica final.
- **Alta `Pendiente` (delegada exclusivamente desde planificación `PLA-009` en `PF-010` o financiación coordinada aún no ejecutada en `PF-005`):** registra una `Transferencia` ordinaria sin efecto financiero (`MOV-013`), sin disparar `MOV-011` ni `CIC-009`/`CIC-011` y posponiendo hasta `PF-006` (`Movements.Confirm`) las validaciones dependientes de ejecución bancaria. Cuando proceda de `PF-005` con `Anticipo`, comprueba en solo lectura la elegibilidad en `DEU` y persiste conjuntamente el pendiente y su obligación en espera (`Pendiente de desembolso`, `DEU-003`, `DEU-009`).

Los flujos específicos que orquestan y delegan su escritura única en `PF-002` —financiación coordinada (`PF-005`), préstamo interno y devolución de préstamo (`PF-007`), devolución de gasto (`PF-009`), planificación (`PF-010`) y liquidación de obligación compartida (`PF-016`)— conservan su propia definición y no se duplican aquí. Tampoco se duplica aquí la confirmación posterior de pendientes (`PF-006`).

## Entradas

- **Contexto de invocación y datos comunes del hecho:** origen (alta directa o delegación contextual hacia `MOV`), estado inicial solicitado (`Activo` o `Pendiente`, `MOV-001`, `MOV-013`), fecha civil (o fecha inicial prevista en `PLA-009`), importe positivo al céntimo, `Tipo`, `Subtipo` opcional, `Concepto` libre opcional y marca opcional de revisión (`MOV-001`..`006`, `MOV-013`, `MOV-014`).
- **Cuentas implicadas:**
  - en **altas `Activo`:** `Cuenta Origen`, `Cuenta Destino` y/o `Cartera de inversión` según exijan el `Tipo`/`Subtipo` y la presencia o ausencia de `Pagado por` (`MOV-003`, `MOV-006`, `MOV-007`, `CUE-002`..`005`, `CUE-008`);
  - en **altas `Pendiente` de planificación (`PLA-009`):** `Cuenta Destino` exclusiva del ciclo, sin exigir `Cuenta Origen` determinada (que se informa y valida en `PF-006` al confirmar); en `Pendiente` de `PF-005`, las cuentas determinadas por el flujo orquestador.
- **Estructura simple o `Split`:** hecho único o composición de un padre `Split` con uno o varios hijos `Gasto` ordinario propio compartiendo fecha y `Cuenta Origen` (solo en altas `Activo`, `MOV-001`..`003`, `MOV-006`).
- **Atributos específicos según tipo o subtipo:**
  - clasificación (`Subcategoría` y `Detalle` cuando proceda, `CLA-001`, `CLA-007`) y `Partida` opcional (`PLA-001`, `PLA-002`);
  - `Agrupador` (`Normal` o `Compartido`) y `Participante` (`Pagado por` o vínculo de aportación voluntaria, `MOV-017`, `MOV-018`);
  - `Activo` de inversión (`INV-001`, `INV-007`);
  - marcas y vínculos contextuales: casillas `A reponer` o `Anticipo`, referencia y desglose de `Deuda` `Externa`, origen en planificación (`PLA-006`, `PLA-009`) o gasto, o vínculo opcional al alta de `Aportación a gasto` con un `DEU · Interna` existente (`GAS-001`, `TRA-001`, `PLA-009`, `DEU-003`..`006`, `DEU-012`).
- **Confirmaciones explícitas (cuando procedan en altas `Activo`):** continuación expresa tras advertencia de posible duplicado de ejecución (`MOV-011`) y confirmación previa a afectar un ciclo validado (`CIC-009`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las comprobaciones previas de `DEU` son exclusivamente de **solo lectura y no modifican datos**: tanto en `D1` (cuota ordinaria o `Amortización extraordinaria` mediante `Debts.ValidateInstallment` y `Debts.ValidateExtraordinaryAmortization`) como en `D5` y la rama `Pendiente` `P3` (mediante `Debts.GetObligation`), solo se verifican elegibilidad, vigencia, exclusiones y vínculos sin crear ni mutar obligaciones.
  - La evaluación previa de afectación a ciclo validado (`G`, advertencia no bloqueante `CIC-009` en altas `Activo`) **no marca todavía el ciclo** antes de recibir confirmación expresa.
  - Toda mutación se concentra en un **único paso final (`H`)**, ejecutado una sola vez tras superar todas las validaciones y confirmaciones aplicables y dentro de la **misma operación atómica (`MOV-010`)**: persistir el movimiento o `Split` (`Movements.Register`), crear o sincronizar obligaciones y vínculos derivados en `DEU` cuando proceda (`Debts.ManageObligation`) y aplicar el marcado informativo `Pendiente de revisión` sobre ciclos validados afectados cuando el alta sea `Activo` y corresponda (`Cycles.MarkPending`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier error de validación, ventana cerrada (`CIC-022`), incoherencia de referencias o falta de confirmación ante advertencias no bloqueantes rechaza o cancela toda la operación sin persistir movimientos, hijos `Split`, asociaciones contextuales, obligaciones derivadas ni cambios de estado en ciclos (`MOV-010`, `MOV-011`, `CIC-009`).
- **Altas `Pendiente` sin efecto financiero ni duplicidad de ejecución:** un alta `Pendiente` carece de efecto financiero (`MOV-013`), no dispara la advertencia `MOV-011` ni el marcado `CIC-011` de ciclos validados, y pospone a `PF-006` (`Movements.Confirm`) las validaciones de ejecución bancaria (`Cuenta Origen` vigente/habilitada y distinta de destino, `MOV-007` sobre `Cuenta Origen`, fecha bancaria real en `CIC-022`, `MOV-011` y `CIC-009`/`CIC-011`).
- **Diferenciación de advertencias de duplicidad (`PLA-009` vs `MOV-011`):**
  - **`PLA-009` (en `PF-010`, antes de confirmar la planificación):** advertencia no bloqueante por transferencias ordinarias `Activo` previas hacia la `Cuenta Destino` exclusiva en el ciclo abierto (excluyendo `Anticipo` con `DEU · Interna` `Vigente` y `Devolución de préstamo`). No pertenece a `Movements.DetectPossibleDuplicate` y no bloquea la generación del `Pendiente`.
  - **`MOV-011` (`Movements.DetectPossibleDuplicate`, en `PF-002` para altas `Activo` y en `PF-006` al confirmar un `Pendiente`):** advertencia no bloqueante por coincidencia exacta de datos de ejecución frente a `Movimiento`s `Activo`s existentes.
- **Grafo acíclico `MOV ↔ DEU`:** `Movements.Register` escribe el `Movimiento` una sola vez e invoca exclusivamente capacidades de `DEU` no recursivas (`Debts.GetObligation`, `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`). Nunca invoca `Debts.RegisterInternalRepayment` ni `Debts.RegisterSharedSettlement`, que actúan como puntos de entrada unidireccionales desde `DEU` hacia `MOV`.

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Registrar movimiento"]) --> S{"¿Estado inicial del alta?"}

  S -- "Activo" --> B["Validar estructura común, cuentas,<br/>fecha civil, ciclo y ventana"]
  B --> B1{"¿Estructura, cuentas y<br/>ventana válidas?"}
  B1 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  B1 -- "Sí" --> C["Validar clasificación, Partida<br/>y Agrupador o Participante"]
  C --> C1{"¿Referencias y vínculos<br/>elegibles?"}
  C1 -- "No" --> E1

  C1 -- "Sí" --> D{"¿Tipo económico del hecho?"}
  D -- "Gasto / Split / deuda externa" --> D1["Reconocer gasto y validar cuota o<br/>amortización en solo lectura"]
  D -- "Ingreso" --> D2["Reconocer ingreso y<br/>compatibilidad de subtipo"]
  D -- "Transferencia" --> D3["Validar transferencia ordinaria<br/>o variante contextual"]
  D -- "Inversión / Recuperación" --> D4["Validar cartera, Activo<br/>y operación de inversión"]

  D1 --> D6{"¿Reglas del tipo<br/>económico válidas?"}
  D2 --> D6
  D3 --> D6
  D4 --> D6
  D6 -- "No" --> E1

  D6 -- "Sí" --> D7{"¿Implica obligación<br/>o vínculo de deuda?"}
  D7 -- "Sí" --> D5["Comprobar elegibilidad y vínculos<br/>de deuda (solo lectura, sin mutar)"]
  D5 --> D8{"¿Comprobaciones de<br/>deuda válidas?"}
  D8 -- "No" --> E1

  D7 -- "No" --> F["Evaluar posibles duplicados<br/>frente a hechos Activos"]
  D8 -- "Sí" --> F
  F --> F1{"¿Posible duplicado<br/>detectado?"}
  F1 -- "Sí" --> F2{"¿Confirmar hecho<br/>distinto?"}
  F2 -- "No" --> Z1(["Cancelado sin cambios"])
  F2 -- "Sí" --> G["Evaluar afectación a ciclo validado<br/>(sin marcar todavía)"]
  F1 -- "No" --> G

  G --> G1{"¿Afecta a ciclo<br/>validado?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H["Ejecutar alta atómica: persistir hecho,<br/>sincronizar deuda y marcar ciclos si aplica"]
  G1 -- "No" --> H

  S -- "Pendiente" --> P["Validar estructura, origen y destino<br/>previsto (ejecución pospuesta a confirmación)"]
  P --> P1{"¿Origen y datos del<br/>pendiente válidos?"}
  P1 -- "No" --> E1
  P1 -- "Sí" --> P2{"¿Implica obligación de<br/>deuda en espera?"}
  P2 -- "Sí" --> P3["Comprobar vínculo y reglas de deuda<br/>en espera (solo lectura, sin mutar)"]
  P3 --> P4{"¿Comprobación de deuda<br/>en espera válida?"}
  P4 -- "No" --> E1
  P2 -- "No" --> H
  P4 -- "Sí" --> H

  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Movimiento registrado"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C,D1,D2,D3,D4,D5,F,G,P,P3,H activity;
  class S,B1,C1,D,D6,D7,D8,F1,F2,G1,G2,P1,P2,P4 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar registro de movimiento (`A`) | `Movements.Register` | `MOV-001`, `MOV-006`, `MOV-013`, `MOV-014` |
| Bifurcar por estado inicial del alta (`Activo` vs `Pendiente`, `S`) | — | `MOV-001`, `MOV-013`, `PLA-009` |
| Validar estructura común, cuentas implicadas, apertura, fecha civil, ciclo y ventana temporal (`B`, `B1`, rama `Activo`) | `Movements.Register`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `MOV-001`..`007`, `MOV-013`, `CUE-002`..`005`, `CUE-008`, `CIC-017`, `CIC-020`, `CIC-022` |
| Validar clasificación, `Partida` y pertenencia a `Agrupador`/`Participante` (`C`, `C1`, rama `Activo`) | `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Movements.Register` | `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `PLA-006`, `MOV-017`, `MOV-018` |
| Bifurcar por tipo económico del hecho (`D`, rama `Activo`) | — | `MOV-006` |
| Reconocer `Gasto` / `Split` y validar en solo lectura cuota ordinaria o `Amortización extraordinaria` sin mutar obligaciones (`D1`) | `Expenses.Recognize`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization` | `GAS-001`, `DEU-004`..`006` |
| Reconocer `Ingreso` (`D2`) | `Income.Recognize` | `ING-001` |
| Validar `Transferencia` ordinaria o variante contextual delegada en `MOV` (`D3`) | `Transfers.ExecuteOrdinary` *(cuando proceda)* | `TRA-001`, `MOV-006`, `MOV-014`, `MOV-017` |
| Validar `Inversión` / `Recuperación de inversión` (`D4`) | `Investments.ValidateOperation` | `INV-001`, `INV-002`, `INV-007` |
| Comprobar validez de las reglas del tipo económico (`D6`) | — | `MOV-010`, `GAS-001`, `ING-001`, `TRA-001`, `INV-001`, `INV-002`, `INV-007`, `DEU-004`..`006`, `MOV-006`, `MOV-014`, `MOV-017` |
| Evaluar si el alta `Activo` implica obligación o vínculo `DEU` (`D7`) | — | `DEU-003`..`009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-007`, `MOV-014`, `MOV-017` |
| Comprobar en solo lectura `A reponer`, `Anticipo`, `Agrupador` `Compartido` o vínculo opcional de `Aportación a gasto` voluntaria en `DEU`, sin crear ni mutar obligaciones (`D5`) | `Debts.GetObligation` | `DEU-003`..`009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-007`, `MOV-014`, `MOV-017` |
| Comprobar validez de las comprobaciones previas de `DEU` (`D8`) | — | `MOV-010`, `DEU-003`..`009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-007` |
| Detectar posibles duplicados de ejecución frente a hechos `Activo`s y decidir continuación —distinto del aviso previo `PLA-009` en `PF-010`— (`F`, `F1`, `F2`, rama `Activo`) | `Movements.DetectPossibleDuplicate` | `MOV-011` |
| Evaluar afectación a ciclo validado sin marcar todavía y confirmar advertencia no bloqueante (`G`, `G1`, `G2`, rama `Activo`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`, `CIC-011`, `CIC-012` |
| Validar estructura, origen permitido (`PF-010`/`PLA-009` o `PF-005`), `Cuenta Destino` (exclusiva del ciclo y sin exigir `Cuenta Origen` en `PLA-009`, o la fijada por el flujo orquestador en `PF-005`), relación de origen y fecha inicial prevista del alta `Pendiente`, posponiendo validaciones de ejecución, `MOV-011` y `CIC-009`/`CIC-011` a `PF-006` (`P`, `P1`, rama `Pendiente`) | `Movements.Register`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Transfers.ExecuteOrdinary` | `MOV-001`..`004`, `MOV-006`, `MOV-013`, `MOV-014`, `CUE-002`..`004`, `CUE-008`, `CIC-017`, `CIC-020`, `PLA-006`, `PLA-009`, `TRA-001` |
| Evaluar si el alta `Pendiente` implica obligación `DEU` en espera —p. ej., `Anticipo` desde `PF-005`; nunca en `PLA-009`— (`P2`) | — | `MOV-013`, `PLA-009`, `DEU-003`, `DEU-004`, `DEU-009` |
| Comprobar en solo lectura elegibilidad, exclusiones y vínculos de la obligación `DEU` en espera sin crear ni mutar datos (`P3`) | `Debts.GetObligation` | `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009` |
| Comprobar validez de las comprobaciones previas de la obligación en espera (`P4`) | — | `MOV-010`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009` |
| Rechazar de forma íntegra sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Ejecutar alta atómica única: persistir el movimiento o `Split`, crear o sincronizar obligaciones/vínculos derivados en `DEU` (incluyendo `Pendiente de desembolso` en `PF-005`) y aplicar marcado `Pendiente de revisión` sobre ciclos validados afectados cuando sea `Activo` y corresponda (`H`, `Z2`) | `Movements.Register`, `Debts.ManageObligation`, `Cycles.MarkPending` *(marcado efectivo solo en `Activo`)* | `MOV-010`, `MOV-013`, `DEU-003`, `DEU-004`, `DEU-009`, `DEU-012`, `CIC-008`, `CIC-011`, `CIC-012` |
| Revertir sin efectos parciales ante fallo o cancelación (`E2`, `Z1`) | — | `MOV-010`, `MOV-011`, `CIC-009` |

## Ejemplo

1. **Alta `Activo` de `Split` con advertencia de posible duplicado (`MOV-011`):** el usuario registra un `Gasto` padre `Split` con dos hijos ordinarios de distinta `Subcategoría`, compartiendo fecha y `Cuenta Origen` dentro de la ventana permitida (`S` → `B`..`D6`). Superadas las validaciones de cuentas, clasificación y `Expenses.Recognize` sin necesidad de comprobaciones `DEU`, `Movements.DetectPossibleDuplicate` (`F`) detecta coincidencia en fecha, `Cuenta Origen` e importe total derivado con un gasto `Activo` previo. Si el usuario cancela, no se persiste el padre ni ninguno de los hijos; si confirma que se trata de un hecho distinto y no afecta a un ciclo validado, `H` persiste padre y ambos hijos en una única operación atómica.
2. **Alta `Activo` sobre ciclo validado y sincronización de obligación derivada (`DEU`):** en un `Gasto` ordinario propio con fecha del ciclo anterior ya `Validado` (dentro de `CIC-022`, sin obligación `DEU`), `G` emite la advertencia `CIC-009` sin marcar todavía el ciclo y, tras confirmación, `H` persiste el movimiento (`Movements.Register`) y aplica `Cycles.MarkPending` (`CIC-011`) en una única operación atómica (sin crear obligación `DEU`). En un `Gasto` propio marcado `A reponer` en el ciclo actual (`DEU-003`) —o en una compra pagada por un `Participante` sin cuota asignada en un `Agrupador` `Compartido` (sujeta a `CIC-022`, pero excluida de `CIC-011` por no afectar a cuentas propias)—, `D5` comprueba previamente en solo lectura (`Debts.GetObligation`) sin modificar datos y, solo tras superar validaciones y confirmaciones aplicables, `H` persiste el movimiento (`Movements.Register`) y crea o sincroniza la obligación derivada (`Debts.ManageObligation`) en la misma operación atómica (aplicando `Cycles.MarkPending` únicamente cuando el hecho afecte a un ciclo validado y no esté excluido de `CIC-011`). Ante cancelación o fallo, todo se revierte sin rastros parciales.
3. **Alta `Pendiente` desde planificación (`PLA-009`) sin `Cuenta Origen` determinada:** antes de confirmar la planificación del ciclo abierto en `PF-010`, el sistema muestra la advertencia no bloqueante propia de `PLA-009` porque ya existe una `Transferencia` ordinaria `Activo` hacia la `Cuenta Destino` exclusiva (distinta de un `Anticipo` con `DEU · Interna` `Vigente` y de una `Devolución de préstamo`). El usuario decide confirmar igualmente y `PF-010` delega el alta en `PF-002` por la rama `Pendiente` (`S` → `P` → `P1` → `P2` → `H`): la operación nace con `Tipo = Transferencia` ordinaria, `Cuenta Destino` exclusiva del ciclo, `Importe` planificado íntegro (sin descontar la transferencia previa), relación de origen con la planificación (`MOV-014`), `Fecha` inicial prevista igual al inicio del ciclo abierto y sin `Anticipo` ni `DEU · Interna`, **sin `Cuenta Origen` determinada**. Al ser `Pendiente`, carece de efecto financiero (`MOV-013`), **no** ejecuta `MOV-011` ni `CIC-009`/`CIC-011`, y pospone hasta `PF-006` (`Movements.Confirm`) las validaciones de ejecución bancaria (`Cuenta Origen` vigente/habilitada y distinta de destino, `MOV-007` sobre `Cuenta Origen`, fecha bancaria real dentro de `CIC-022`, advertencia `MOV-011` frente a hechos `Activo`s y marcado `CIC-009`/`CIC-011`).
