# PF-016 — Liquidar obligación compartida

**Dominios implicados:** `DEU` (propietario); `GAS-CMP`, `GAS`, `MOV`, `CUE`, `PLA`, `CIC`.
**Capacidades empleadas:** `Debts.RegisterSharedSettlement`, `Debts.GetObligation`, `Debts.ManageObligation`, `Debts.PositionsAtDate`, `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow`, `Cycles.MarkPending`.
**Requisitos aplicables:** `DEU-001`, `DEU-004`, `DEU-007`..`009`, `DEU-012`, `GAS-CMP-004`, `GAS-002`, `MOV-002`, `MOV-006`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `PLA-012`, `CIC-008`, `CIC-009`, `CIC-011`, `CIC-022`.

## Objetivo

Gestionar de forma independiente (separada de `PF-008`) el alta, la corrección y la anulación de las dos `Transferencia`s contextuales de liquidación pertenecientes a obligaciones hijas `(Agrupador, Participante)` de `DEU · Compartida`:

- **`Aportación a gasto` (cobro desde participante):** `Cuenta Origen = Exterior`, `Cuenta Destino` = `Cuenta` ordinaria `Activa` de naturaleza `Efectivo`, permitida incluso antes de la primera compra y con el `Agrupador` `Compartido` `Cerrado` (`GAS-CMP-004`), con advertencia no bloqueante si supera el `Importe a cobrar` (generando `Importe a devolver` en vivo sin reembolso automático), y con vínculo opcional e inmutable al alta exclusivamente hacia un `DEU · Interna` `Vigente` y `Pendiente` de origen `Gasto` `A reponer` (`DEU-004`, `DEU-008`, `DEU-012`).
- **`Reembolso a participante` (devolución de exceso al participante):** `Cuenta Origen` = `Cuenta` ordinaria `Activa` de naturaleza `Efectivo` con `Permite salida a Exterior = Sí`, `Cuenta Destino = Exterior`, disponible únicamente cuando el hijo presente `Importe a devolver > 0` (también con el `Agrupador` `Compartido` `Cerrado`, `GAS-CMP-004`), acotado al `Importe a devolver` y sin exigir que el participante hubiese entregado efectivo previamente (`DEU-012`).

`Debts.RegisterSharedSettlement` actúa como punto de entrada contextual unidireccional de `DEU`: ejecuta todas las comprobaciones en solo lectura y delega en un solo sentido la escritura atómica única del `Movimiento` en `PF-002`/`Movements.Register`, `PF-003`/`Movements.Correct` o `PF-004`/`Movements.Annull` (con sincronización atómica del vínculo interno opcional vía `Debts.ManageObligation` y marcado `Cycles.MarkPending` solo tras confirmación aplicable), sin re-invocación recursiva.

La **`Aportación a gasto` voluntaria en `Agrupador` `Normal`** (donde está prohibido el `Reembolso a participante` y no existe obligación `DEU · Compartida`) no entra en este proceso: permanece en `PF-008`/`PF-002`.

## Entradas

- **Contexto y acción:** modalidad (`Aportación a gasto` o `Reembolso a participante`), operación (`Alta`, `Corrección` o `Anulación`) e identificador de la obligación hija `(Agrupador, Participante)` de `DEU · Compartida` (en `Alta`) o de la liquidación compartida existente (en `Corrección`/`Anulación`) (`DEU-001`, `DEU-004`, `DEU-012`).
- **Datos económicos de alta o corrección:**
  - `Fecha` civil no futura (`MOV-002`) dentro de la ventana `CIC-022` (en `Aportación a gasto`, permitida antes de la primera compra salvo que exista vínculo con `DEU · Interna`, en cuyo caso exige `Fecha >= Fecha inicio` del préstamo interno);
  - `Importe` estrictamente positivo al céntimo;
  - `Cuenta Destino` en `Aportación a gasto` o `Cuenta Origen` en `Reembolso a participante` (conservando la existente si está `Inactiva` en corrección, salvo inmutabilidad de `Cuenta Destino` cuando exista vínculo con `DEU · Interna`);
  - `Concepto` libre opcional.
- **Vínculo opcional al alta (exclusivo de `Aportación a gasto`):** referencia explícita e inmutable tras guardar a un préstamo `DEU · Interna` `Vigente` y `Pendiente` originado por un `Gasto` marcado `A reponer` (`DEU-004`, `DEU-008`, `DEU-012`).
- **Confirmaciones explícitas (cuando procedan):** continuación expresa si una `Aportación a gasto` supera el `Importe a cobrar` (`DEU-008`, `DEU-012`) y confirmación previa a afectar un ciclo validado (`CIC-009`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - La consulta de la obligación hija, sus vínculos, estado del caso compartido, `Cobertura neta`, `Importe a cobrar`, `Importe a devolver`, eventual vínculo `DEU · Interna`, cuentas y ventana temporal (`Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow`) se ejecuta íntegramente en **solo lectura sin mutar datos**.
  - Las advertencias no bloqueantes (aportación superior a `Importe a cobrar` en `W`/`W1`, y afectación a ciclo validado en `G`/`G1`/`G2`) **no persisten ni marcan ciclos** antes de recibir confirmación expresa.
  - Toda persistencia y efecto derivado se concentra en el único paso atómico **`H`**: delegación en `MOV` (`Movements.Register`, `Movements.Correct` o `Movements.Annull`), sincronización del vínculo opcional con `DEU · Interna` cuando aplique (`Debts.ManageObligation`) y marcado informativo `Pendiente de revisión` sobre ciclos validados afectados (`Cycles.MarkPending`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier intento de operar sobre un `Agrupador Normal`, infracción de la invariante de cobertura (`Cobertura neta < 0` voluntaria o empeoramiento de un déficit sobrevenido), exceso voluntario en `Reembolso a participante` o en `Aportación a gasto` vinculada a `DEU · Interna`, ventana cerrada (`CIC-022`) o falta de confirmación ante advertencias rechaza o cancela íntegramente sin efectos parciales (`MOV-010`, `CIC-009`).
- **Grafo acíclico `MOV ↔ DEU`:** `Debts.RegisterSharedSettlement` es un punto de entrada contextual unidireccional de `DEU` hacia `MOV`. Delega una sola vez la escritura del `Movimiento` en `PF-002`/`Movements.Register`, `PF-003`/`Movements.Correct` o `PF-004`/`Movements.Annull`, que nunca re-invocan `Debts.RegisterSharedSettlement` (ni `Debts.RegisterInternalRepayment`). `Debts.ManageObligation` nunca escribe en `MOV`.
- **Invariante de cobertura y tolerancia a exceso/déficit sobrevenido (`DEU-008`):** las devoluciones comerciales reales (`GAS-CMP-005`) y ajustes válidos del reparto nunca se bloquean; si provocan una cobertura negativa sobrevenida (`Cobertura neta < 0`) o un exceso en un reembolso previo, se permiten cambios no monetarios válidos y correcciones monetarias que mantengan o reduzcan la magnitud del déficit/exceso, rechazándose las acciones manuales que creen o agraven la situación.
- **Efectos transversales sin duplicación:** ambos subtipos heredan automáticamente `Agrupador`, `Participante`, hijo `DEU`, clasificación, `Detalle` y `Partida` (`MOV-014`, `DEU-012`); `Aportación a gasto` reduce el gasto neto propio y `Reembolso a participante` lo incrementa (`GAS-002`), sin alterar `Coste común` ni cuotas (`DEU-007`). Con vínculo opcional a `DEU · Interna`, sigue siendo una **única** `Aportación a gasto` sin crear `Devolución de préstamo` adicional, reduciendo el `Pendiente interno` y restaurando recursos de Comida vía `R_caja` cuando proceda (`PLA-012`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Liquidar obligación compartida"]) --> B["Consultar obligación hija, saldos vivos,<br/>cuentas y ventana en solo lectura"]
  B --> B1{"¿Naturaleza compartida y<br/>precondiciones válidas?"}
  B1 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  B1 -- "Sí" --> S{"¿Modalidad y operación solicitada?"}
  S -- "Alta de aportación a gasto" --> C1["Validar aportación, cuenta destino y<br/>vínculo interno opcional en solo lectura"]
  S -- "Alta de reembolso a participante" --> C2["Validar importe a devolver,<br/>cuenta origen y límites en solo lectura"]
  S -- "Corrección de liquidación" --> C3["Validar atributos editables, inmutabilidad<br/>de vínculo, cobertura y tolerancia"]
  S -- "Anulación de liquidación" --> C4["Validar estado, ventana temporal<br/>e invariante de cobertura"]

  C1 --> D1{"¿Reglas de la liquidación válidas?"}
  C2 --> D1
  C3 --> D1
  C4 --> D1
  D1 -- "No" --> E1

  D1 -- "Sí" --> W{"¿Aportación supera o agrava<br/>exceso sobre importe a cobrar?"}
  W -- "Sí" --> W1{"¿Confirmar generación de<br/>importe a devolver?"}
  W1 -- "No" --> Z1(["Cancelado sin cambios"])
  W1 -- "Sí" --> G["Evaluar afectación a ciclo validado<br/>(sin marcar todavía)"]
  W -- "No" --> G

  G --> G1{"¿Afecta a ciclo validado?"}
  G1 -- "Sí" --> G2{"¿Confirmar modificación<br/>del ciclo validado?"}
  G2 -- "No" --> Z1
  G2 -- "Sí" --> H["Delegar escritura atómica única, sincronizar<br/>vínculo interno si aplica y marcar ciclos"]
  G1 -- "No" --> H

  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Liquidación compartida ejecutada"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C1,C2,C3,C4,G,H activity;
  class B1,S,D1,W,W1,G1,G2 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar liquidación sobre obligación hija `DEU · Compartida` (`A`) | `Debts.RegisterSharedSettlement` | `DEU-001`, `DEU-004`, `DEU-012` |
| Consultar en solo lectura obligación hija `(Agrupador, Participante)`, estado operativo del caso (`Abierto` o `Cerrado`), `Cobertura neta`, `Importe a cobrar`, `Importe a devolver`, cuentas implicadas y ventana temporal (`B`) | `Debts.RegisterSharedSettlement`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow` | `DEU-001`, `DEU-004`, `DEU-007`..`009`, `DEU-012`, `GAS-CMP-004`, `CUE-002`, `CUE-004`, `CIC-022` |
| Comprobar naturaleza `DEU · Compartida` (excluyendo `Agrupador Normal`), admisión en caso cerrado y ventana temporal (`B1`) | — | `DEU-001`, `DEU-004`, `DEU-012`, `GAS-CMP-004`, `MOV-017`, `CIC-022` |
| Bifurcar por modalidad y acción (`Alta`/`Corrección`/`Anulación`) (`S`) | — | `DEU-008`, `DEU-012`, `MOV-008`, `MOV-009` |
| Validar alta de `Aportación a gasto`: `Exterior -> Efectivo Activa`, fecha no futura (permitida antes de la primera compra), herencia de atributos y, si se informa vínculo opcional al alta con `DEU · Interna`, validar `Vigente` y `Pendiente` de origen `Gasto` `A reponer`, `Cuenta Destino` coincidente, `Fecha >= Fecha inicio` e `Importe <= Pendiente interno` (`C1`) | `Debts.RegisterSharedSettlement`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow` | `DEU-004`, `DEU-007`..`009`, `DEU-012`, `MOV-002`, `MOV-006`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `GAS-002`, `PLA-012`, `CIC-022` |
| Validar alta de `Reembolso a participante`: `Efectivo Activa` con `Permite salida a Exterior = Sí -> Exterior`, hijo con `Importe a devolver > 0`, fecha no futura, herencia de atributos y `0 < Importe <= Importe a devolver` (`C2`) | `Debts.RegisterSharedSettlement`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow` | `DEU-004`, `DEU-007`, `DEU-009`, `DEU-012`, `MOV-002`, `MOV-006`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `GAS-002`, `CIC-022` |
| Validar corrección de liquidación compartida: ventana `CIC-022`, inmutabilidad de tipo/subtipo/hijo/atributos heredados y del vínculo opcional `DEU · Interna` (y su `Cuenta Destino`), conservación de `Cuenta` `Inactiva`, invariante de cobertura y tolerancia ante exceso o déficit sobrevenido previo (`C3`) | `Debts.RegisterSharedSettlement`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Cycles.ValidateModificationWindow` | `DEU-004`, `DEU-007`, `DEU-008`, `DEU-012`, `MOV-002`, `MOV-006`, `MOV-009`, `MOV-013`, `MOV-014`, `MOV-017`, `CUE-002`, `CUE-004`, `CIC-022` |
| Validar anulación lógica irreversible dentro de `CIC-022`, comprobando invariante de cobertura (`Cobertura neta >= 0` sin agravar déficit sobrevenido) y liberación del `Pendiente interno` si estaba vinculada (`C4`) | `Debts.RegisterSharedSettlement`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Cycles.ValidateModificationWindow` | `DEU-007`..`009`, `DEU-012`, `MOV-002`, `MOV-008`, `MOV-013`, `MOV-014`, `CIC-022` |
| Decidir validez de las reglas de la liquidación (`D1`) | — | `MOV-010`, `DEU-007`, `DEU-008`, `DEU-012`, `CIC-022` |
| Emitir advertencia no bloqueante cuando una `Aportación a gasto` (alta o aumento) supere el `Importe a cobrar` y recoger confirmación expresa (`W`, `W1`) | `Debts.PositionsAtDate` | `DEU-007`, `DEU-008`, `DEU-012` |
| Evaluar en solo lectura afectación a ciclo validado sin marcar todavía y recoger confirmación expresa (`G`, `G1`, `G2`) | `Cycles.MarkPending` *(solo evaluación previa de advertencia, sin mutar)* | `CIC-009`, `CIC-011` |
| Delegar en un solo sentido la escritura atómica única del `Movimiento` en `PF-002`, `PF-003` o `PF-004`, reflejar vínculo opcional con `DEU · Interna` y aplicar marcado informativo `Pendiente de revisión` sobre ciclos validados afectados (`H`, `Z2`) | `Debts.RegisterSharedSettlement`, `Movements.Register` *(alta)*, `Movements.Correct` *(corrección)*, `Movements.Annull` *(anulación)*, `Debts.ManageObligation` *(solo si existe vínculo opcional con `DEU · Interna`)*, `Cycles.MarkPending` *(marcado efectivo solo si aplica)* | `DEU-004`, `DEU-007`..`009`, `DEU-012`, `MOV-006`, `MOV-008`..`010`, `MOV-013`, `MOV-014`, `MOV-017`, `GAS-002`, `PLA-012`, `CIC-008`, `CIC-011` |
| Rechazar íntegramente sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Revertir sin efectos parciales ante cancelación o fallo (`E2`, `Z1`) | — | `MOV-010`, `CIC-009` |

## Ejemplo

1. **`Aportación a gasto` en exceso con caso compartido `Cerrado`:** en un `Agrupador Compartido` ya `Cerrado` (`GAS-CMP-004`), la hija «Sofía» presenta `Importe a cobrar = 50,00 EUR`. El propietario registra una `Aportación a gasto` de `70,00 EUR` desde `Exterior` a su cuenta `Efectivo` `Activa` (`A` -> `B` -> `B1` -> `S` -> `C1` -> `D1` -> `W`). Al superar los `50,00 EUR`, `W` advierte sin bloquear que se generará un `Importe a devolver = 20,00 EUR` en vivo; tras confirmar (`W1`) y superar la comprobación de ciclo validado (`G`..`G2`), `H` delega el alta única en `PF-002`/`Movements.Register`. El gasto neto propio se reduce en `70,00 EUR` sin modificar `Coste común` ni cuotas.
2. **`Aportación a gasto` vinculada al alta con `DEU · Interna` (`A reponer`):** con un `Gasto` propio `A reponer` `Vigente` y `Pendiente` de `60,00 EUR` en la `Cuenta` de Comida, se registra desde `DEU · Compartida` una única `Aportación a gasto` de `40,00 EUR` con `Cuenta Destino` igual a la cuenta de Comida y vínculo explícito al alta hacia ese préstamo interno (`C1` -> `D1` -> `H`). `Movements.Register` persiste una sola operación y `Debts.ManageObligation` refleja el vínculo inmutable reduciendo el `Pendiente interno` a `20,00 EUR` y restaurando recursos de Comida vía `R_caja` (`PLA-012`), sin crear una `Devolución de préstamo` adicional.
3. **`Reembolso a participante` con cobertura negativa sobrevenida posterior:** un participante realizó una compra directa de `100,00 EUR` y recibió un `Reembolso a participante` de `80,00 EUR` (`Cobertura neta = 20,00 EUR`). Una devolución comercial posterior de `50,00 EUR` deja `Cobertura neta = −30,00 EUR` sin bloquear el hecho real. Si el usuario intenta corregir el reembolso subiéndolo a `90,00 EUR`, `C3` -> `D1` rechaza íntegramente (`E1` -> `Z0`) por agravar el déficit sobrevenido; si en cambio lo reduce a `50,00 EUR`, se admite y `H` delega la corrección atómica única en `PF-003`/`Movements.Correct`.
