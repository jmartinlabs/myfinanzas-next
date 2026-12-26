# PF-002 — Registrar movimiento

**Dominios implicados:** `MOV` (propietario); `CIC`, `CUE`, `CLA`, `PLA`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`.
**Capacidades empleadas:** `Movements.Register`, `Movements.DetectPossibleDuplicate`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`, `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Expenses.Recognize`, `Income.Recognize`, `Transfers.ExecuteOrdinary`, `Investments.ValidateOperation`, `Debts.GetObligation`, `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`.
**Requisitos aplicables:** `MOV-001`..`007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`, `CIC-017`, `CIC-020`, `CIC-022`, `CUE-002`..`005`, `CUE-008`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `PLA-006`, `PLA-009`, `GAS-001`, `GAS-CMP-001`, `GAS-CMP-007`, `ING-001`, `TRA-001`, `INV-001`, `INV-002`, `INV-007`, `DEU-003`..`009`, `DEU-012`.

## Objetivo

Ejecutar el alta atómica de un hecho económico en `MOV` —individual, padre e hijos `Split`, compra pagada por tercero o variante contextual delegada en `MOV`, incluida la `Aportación a gasto` voluntaria en `Agrupador` `Normal`— aplicando las validaciones comunes, las reglas del dominio propietario, las advertencias no bloqueantes y la sincronización de obligaciones derivadas en `DEU` sin romper el grafo acíclico entre ambos dominios.

Los flujos específicos que orquestan y delegan su escritura única en `PF-002` —financiación coordinada (`PF-005`), préstamo interno y devolución de préstamo (`PF-007`), devolución de gasto (`PF-009`), planificación (`PF-010`) y liquidación de obligación compartida (`PF-016`)— conservan su propia definición y no se duplican aquí.

## Entradas

- **Contexto de invocación y datos comunes del hecho:** origen (alta directa o delegación contextual hacia `MOV`), fecha civil, importe positivo al céntimo, `Tipo`, `Subtipo` opcional, estado inicial aplicable, `Concepto` libre opcional y marca opcional de revisión (`MOV-001`..`006`, `MOV-013`, `MOV-014`).
- **Cuentas implicadas:** `Cuenta Origen`, `Cuenta Destino` y/o `Cartera de inversión` según exijan el `Tipo`/`Subtipo` y la presencia o ausencia de `Pagado por` (`MOV-003`, `MOV-006`, `MOV-007`, `CUE-002`..`005`, `CUE-008`).
- **Estructura simple o `Split`:** hecho único o composición de un padre `Split` con uno o varios hijos `Gasto` ordinario propio compartiendo fecha y `Cuenta Origen` (`MOV-001`..`003`, `MOV-006`).
- **Atributos específicos según tipo o subtipo:**
  - clasificación (`Subcategoría` y `Detalle` cuando proceda, `CLA-001`, `CLA-007`) y `Partida` opcional (`PLA-001`, `PLA-002`);
  - `Agrupador` (`Normal` o `Compartido`) y `Participante` (`Pagado por` o vínculo de aportación voluntaria, `MOV-017`, `MOV-018`);
  - `Activo` de inversión (`INV-001`, `INV-007`);
  - marcas y vínculos contextuales: casillas `A reponer` o `Anticipo`, referencia y desglose de `Deuda` `Externa`, origen en planificación o gasto, o vínculo opcional al alta de `Aportación a gasto` con un `DEU · Interna` existente (`GAS-001`, `TRA-001`, `PLA-009`, `DEU-003`..`006`, `DEU-012`).
- **Confirmaciones explícitas (cuando procedan):** continuación expresa tras advertencia de posible duplicado (`MOV-011`) y confirmación previa a afectar un ciclo validado (`CIC-009`).

## Límites de atomicidad

- **Escritura única e indivisible:** el alta del `Movimiento` (o del padre `Split` junto con todos sus hijos), los efectos derivados de obligación en `DEU` y el marcado informativo `Pendiente de revisión` sobre los ciclos validados afectados se confirman como una única operación atómica (`MOV-010`, `DEU-003`, `DEU-004`, `DEU-012`, `CIC-008`, `CIC-011`, `CIC-012`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier error de validación, ventana cerrada (`CIC-022`), incoherencia de referencias o falta de confirmación ante advertencias no bloqueantes rechaza o cancela toda la operación sin persistir movimientos, hijos `Split`, asociaciones contextuales, obligaciones derivadas ni cambios de estado en ciclos (`MOV-010`, `MOV-011`, `CIC-009`).
- **Grafo acíclico `MOV ↔ DEU`:** `Movements.Register` escribe el `Movimiento` una sola vez e invoca exclusivamente capacidades de `DEU` no recursivas (`Debts.GetObligation`, `Debts.ManageObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`). Nunca invoca `Debts.RegisterInternalRepayment` ni `Debts.RegisterSharedSettlement`, que actúan como puntos de entrada unidireccionales desde `DEU` hacia `MOV`.

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Registrar movimiento<br/>(alta directa o delegación contextual)"]) --> B["Validar estructura común, cuentas y vigencia temporal<br/>Movements.Register · Accounts.GetAccount · Cycles.ResolveCycle · Cycles.ValidateModificationWindow<br/>MOV-001..007 · MOV-013 · CUE-002..005 · CUE-008 · CIC-017 · CIC-020 · CIC-022"]
  B --> B1{"¿Estructura, cuentas y ventana válidas?"}
  B1 -- No --> E1["Rechazar de forma íntegra sin efectos parciales<br/>MOV-010 · CIC-022"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  B1 -- Sí --> C["Validar clasificación, Partida y Agrupador / Participante según aplique<br/>Classification.GetHierarchy · Planning.GetBudgetItem · Movements.Register<br/>CLA-001 · CLA-003 · CLA-005 · CLA-007 · PLA-001 · PLA-002 · PLA-006 · PLA-009 · MOV-017 · MOV-018"]
  C --> C1{"¿Referencias y vínculos elegibles?"}
  C1 -- No --> E1

  C1 -- Sí --> D{"¿Tipo económico del hecho?"}
  D -- "Gasto / Split / deuda externa" --> D1["Reconocer gasto y, si aplica, validar cuota o amortización<br/>Expenses.Recognize · Debts.ValidateInstallment · Debts.ValidateExtraordinaryAmortization<br/>GAS-001 · DEU-004..006"]
  D -- "Ingreso" --> D2["Reconocer ingreso y compatibilidad de subtipo<br/>Income.Recognize<br/>ING-001"]
  D -- "Transferencia" --> D3["Validar transferencia ordinaria o variante contextual delegada en MOV<br/>Transfers.ExecuteOrdinary (cuando proceda)<br/>TRA-001 · MOV-006 · MOV-014 · MOV-017"]
  D -- "Inversión / Recuperación" --> D4["Validar cartera, Activo y operación de inversión<br/>Investments.ValidateOperation<br/>INV-001 · INV-002 · INV-007"]

  D1 --> D6{"¿Reglas del tipo económico válidas?"}
  D2 --> D6
  D3 --> D6
  D4 --> D6
  D6 -- No --> E1

  D6 -- Sí --> D7{"¿Implica obligación o vínculo DEU?"}
  D7 -- Sí --> D5["Validar A reponer, Anticipo, Agrupador Compartido o vínculo opcional de Aportación a gasto voluntaria<br/>Debts.GetObligation · Debts.ManageObligation<br/>DEU-003..009 · DEU-012 · GAS-CMP-001 · GAS-CMP-007 · MOV-014 · MOV-017"]
  D5 --> D8{"¿Reglas de obligación DEU válidas?"}
  D8 -- No --> E1

  D7 -- No --> F["Evaluar posibles duplicados frente a hechos Activos<br/>Movements.DetectPossibleDuplicate<br/>MOV-011"]
  D8 -- Sí --> F
  F --> F1{"¿Coincidencia de posible duplicado?"}
  F1 -- Sí --> F2{"¿Confirmar hecho distinto?"}
  F2 -- No --> Z1(["Cancelado sin cambios"])
  F2 -- Sí --> G["Evaluar afectación a ciclo validado<br/>Cycles.MarkPending<br/>CIC-009 · CIC-011 · CIC-012"]
  F1 -- No --> G

  G --> G1{"¿Afecta a ciclo validado?"}
  G1 -- Sí --> G2{"¿Confirmar advertencia no bloqueante?"}
  G2 -- No --> Z1
  G2 -- Sí --> H["Ejecutar alta atómica: persistir hecho o Split, sincronizar DEU y marcar ciclos<br/>Movements.Register · Debts.ManageObligation · Cycles.MarkPending<br/>MOV-010 · DEU-003 · DEU-004 · DEU-012 · CIC-008 · CIC-011 · CIC-012"]
  G1 -- No --> H

  H -- Fallo --> E2["Revertir sin efectos parciales<br/>MOV-010"]
  E2 --> Z1
  H --> Z2(["Movimiento registrado"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C,D1,D2,D3,D4,D5,F,G,H activity;
  class B1,C1,D,D6,D7,D8,F1,F2,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar registro de movimiento (`A`) | `Movements.Register` | `MOV-001`, `MOV-006`, `MOV-013`, `MOV-014` |
| Validar estructura común, cuentas, fecha civil, ciclo y ventana temporal (`B`, `B1`) | `Movements.Register`, `Accounts.GetAccount`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `MOV-001`..`007`, `MOV-013`, `CUE-002`..`005`, `CUE-008`, `CIC-017`, `CIC-020`, `CIC-022` |
| Validar clasificación, `Partida` y pertenencia a `Agrupador`/`Participante` (`C`, `C1`) | `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Movements.Register` | `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `PLA-006`, `PLA-009`, `MOV-017`, `MOV-018` |
| Bifurcar por tipo económico del hecho (`D`) | — | `MOV-006` |
| Reconocer `Gasto` / `Split` y validar cuota ordinaria o `Amortización extraordinaria` (`D1`) | `Expenses.Recognize`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization` | `GAS-001`, `DEU-004`..`006` |
| Reconocer `Ingreso` (`D2`) | `Income.Recognize` | `ING-001` |
| Validar `Transferencia` ordinaria o variante contextual delegada en `MOV` (`D3`) | `Transfers.ExecuteOrdinary` *(cuando proceda)* | `TRA-001`, `MOV-006`, `MOV-014`, `MOV-017` |
| Validar `Inversión` / `Recuperación de inversión` (`D4`) | `Investments.ValidateOperation` | `INV-001`, `INV-002`, `INV-007` |
| Comprobar validez de las reglas del tipo económico (`D6`) | — | `MOV-010`, `GAS-001`, `ING-001`, `TRA-001`, `INV-001`, `INV-002`, `INV-007`, `DEU-004`..`006`, `MOV-006`, `MOV-014`, `MOV-017` |
| Evaluar si implica obligación o vínculo `DEU` (`D7`) | — | `DEU-003`..`009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-007`, `MOV-014`, `MOV-017` |
| Validar `A reponer`, `Anticipo`, `Agrupador` `Compartido` o vínculo opcional de `Aportación a gasto` voluntaria en `DEU` (`D5`) | `Debts.GetObligation`, `Debts.ManageObligation` | `DEU-003`..`009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-007`, `MOV-014`, `MOV-017` |
| Comprobar validez de las reglas de obligación `DEU` (`D8`) | — | `MOV-010`, `DEU-003`..`009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-007` |
| Rechazar de forma íntegra sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Detectar posibles duplicados y decidir continuación (`F`, `F1`, `F2`) | `Movements.DetectPossibleDuplicate` | `MOV-011` |
| Evaluar afectación a ciclo validado y confirmar advertencia no bloqueante (`G`, `G1`, `G2`) | `Cycles.MarkPending` | `CIC-009`, `CIC-011`, `CIC-012` |
| Ejecutar alta atómica, sincronizar `DEU` y marcar ciclos validados afectados (`H`, `Z2`) | `Movements.Register`, `Debts.ManageObligation`, `Cycles.MarkPending` | `MOV-010`, `DEU-003`, `DEU-004`, `DEU-012`, `CIC-008`, `CIC-011`, `CIC-012` |
| Revertir sin efectos parciales ante fallo o cancelación (`E2`, `Z1`) | — | `MOV-010`, `MOV-011`, `CIC-009` |

## Ejemplo

1. **Registro de `Split` con advertencia de posible duplicado:** el usuario registra un `Gasto` padre `Split` con dos hijos ordinarios de distinta `Subcategoría`, compartiendo fecha y `Cuenta Origen` dentro de la ventana permitida. Superadas las validaciones de cuentas, clasificación y `Expenses.Recognize`, `Movements.DetectPossibleDuplicate` detecta coincidencia en fecha, `Cuenta Origen` e importe total derivado con un gasto `Activo` previo. Si el usuario cancela, no se persiste el padre ni ninguno de los hijos; si confirma que se trata de un hecho distinto y no afecta a un ciclo validado, el padre y ambos hijos se guardan en una única operación atómica.
2. **Registro sobre ciclo validado y sincronización de obligación derivada:** al registrar un `Gasto` ordinario propio con fecha del ciclo anterior ya `Validado` (dentro de la ventana `CIC-022`), el proceso emite la advertencia no bloqueante de afectación a ciclo validado (`CIC-009`) y, tras confirmación, persiste el hecho y aplica el marcado informativo `Pendiente de revisión` (`CIC-011`) en una única operación atómica. De igual modo, al registrar un `Gasto` propio marcado `A reponer` en el ciclo actual (`DEU-003`) —o una compra pagada por un `Participante` sin cuota asignada en un `Agrupador` `Compartido`, sujeta a `CIC-022` pero excluida del marcado `CIC-011` por no afectar a cuentas propias—, el alta del movimiento y la creación o sincronización de la obligación derivada en `DEU` (`Debts.GetObligation`, `Debts.ManageObligation`) se ejecutan de forma indivisible; ante cancelación o fallo, todo se revierte sin dejar rastros parciales.
