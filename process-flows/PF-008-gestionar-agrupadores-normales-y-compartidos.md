# PF-008 — Gestionar agrupadores normales y compartidos

**Dominios implicados:** `MOV` (propietario) y `GAS-CMP` (subdominio propietario del reparto compartido); `GAS`, `DEU`, `CLA`, `PLA`, `CUE`.
**Capacidades empleadas:** `Movements.ManageGroupers`, `Movements.ManageParticipants`, `Movements.Query`, `Movements.Register`, `Expenses.NetByClassification`, `Debts.PositionsAtDate`, `SharedExpenses.AllocateShares`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase`, `Debts.GetObligation`, `Debts.ManageObligation`, `Classification.GetHierarchy`, `Planning.GetBudgetItem`.
**Requisitos aplicables:** `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007`, `GAS-002`, `DEU-003`, `DEU-004`, `DEU-007`..`010`, `DEU-012`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `CUE-010`.

## Objetivo

Administrar de forma coherente los `Agrupador`es (`Normal` y `Compartido`) y el maestro auxiliar de `Participante`s con sus asociaciones muchos-a-muchos, diferenciando explícitamente las particularidades de cada naturaleza (`MOV-017`, `MOV-018`):

- **Maestro auxiliar de `Participante`s y asociaciones (`Movements.ManageParticipants`):** alta, renombrado (unicidad insensible a mayúsculas y espacios exteriores), activación/desactivación sin borrado físico y gestión de vínculos `(Agrupador, Participante)` con protección histórica ante retiradas (`Movements.Query`, `Debts.GetObligation`).
- **`Agrupador Normal` (`Movements.ManageGroupers`):** ciclo de vida (`Abierto`, `Cerrado`, `Anulado`), atributos heredables (`Subcategoría`, `Detalle` condicionado y `Partida` opcional excluyente con `Deuda` `Externa`), **alta contextual de `Aportación a gasto` voluntaria** (sin obligación `DEU · Compartida`, admitiendo alta/asociación contextual del `Participante` y vínculo opcional al alta con `DEU · Interna` de origen `Gasto` `A reponer`, delegando la escritura atómica única en `PF-002`/`Movements.Register`), cierre/reapertura, anulación sin actividad histórica y consulta en vivo de totales compatibles (`Expenses.NetByClassification`).
- **`Agrupador Compartido` (`Movements.ManageGroupers` y `GAS-CMP`):** gestión del acuerdo global de reparto y su ajuste (`SharedExpenses.AdjustAgreement`), cálculo determinista en vivo de coste común, cuotas, `Importe asignado` y `Resto por asignar` (`SharedExpenses.AllocateShares`), sincronización automática de obligaciones `DEU · Compartida` (`Debts.ManageObligation`, incluidas compras reales pagadas por participantes aún sin cuota asignada), cierre en cascada y reapertura explícita (`SharedExpenses.CloseAndReopenCase`), protecciones históricas sobre registros `Activo` y `Anulado` (`Debts.GetObligation`) y consulta en vivo de saldos delegados (`Debts.PositionsAtDate`).

La gestión organizativa de `Agrupador`es, `Participante`s y ajustes del acuerdo de reparto no modifica hechos financieros ni marca ciclos validados como pendientes de revisión. La liquidación económica de obligaciones compartidas (`Aportación a gasto` y `Reembolso a participante` en `DEU · Compartida`) permanece expresamente separada en `PF-016` (sin invocar desde aquí las capacidades contextuales de liquidación ni de devolución de préstamo de `DEU`).

## Entradas

- **Operación sobre `Participante` o asociación `(Agrupador, Participante)`:** acción (`Alta`, `Renombrar`, `Cambiar estado`, `Asociar`, `Retirar asociación` o `Consultar uso`), identificador del `Participante` y/o `Agrupador`, y `Nombre` único cuando proceda (`MOV-018`).
- **Operación sobre `Agrupador` (`Normal` o `Compartido`):** acción (`Alta`, `Editar`, `Cerrar`, `Reabrir`, `Anular`, `Consultar totales y saldos`), `Concepto` obligatorio, `Naturaleza` inmutable en el alta (`Normal` o `Compartido`), `Subcategoría` obligatoria (`CLA-001`), `Detalle` cuando lo exija la `Categoría` (`CLA-007`) y `Partida` opcional (`Single`/`Hija`, excluyente con `Deuda` `Externa`, `PLA-001`, `DEU-004`).
- **Operación contextual exclusiva de `Agrupador Normal`:** alta de `Aportación a gasto` voluntaria indicando `Participante` existente o nuevo (asociación automática si no lo estaba), datos económicos de la aportación (fecha, importe, `Cuenta Destino` efectiva activa y `Concepto`) y, opcionalmente al alta, referencia a un préstamo `DEU · Interna` `Vigente` y `Pendiente` de origen `Gasto` `A reponer` (`MOV-017`, `DEU-004`, `DEU-012`).
- **Operación específica de `Agrupador Compartido`:** alta o ajuste del acuerdo global de reparto (participantes económicos —incluido el propietario— con importes fijos o partes ponderadas), solicitud de cierre en cascada o reapertura explícita (`GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-007`) y fecha de corte `D` opcional en consultas de saldos vivos (`DEU-007`, `DEU-010`).
- **Confirmación explícita (cuando proceda):** continuación expresa ante la advertencia no bloqueante por `Concepto` duplicado en `Agrupador` (`MOV-017`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las consultas previas de uso, actividad histórica (`Activo` y `Anulado`), jerarquía de clasificación, `Partida` y obligaciones vinculadas (`Movements.Query`, `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Debts.GetObligation`) se ejecutan en **solo lectura sin mutar datos**.
  - Las advertencias no bloqueantes (p. ej., `Concepto` duplicado en `Agrupador`, `MOV-017`) permiten cancelar antes de persistir cambios.
  - Cada mutación se consolida en un **único paso atómico**:
    - `H1` para el maestro auxiliar de `Participante`s y asociaciones (`Movements.ManageParticipants`);
    - `H2` para el alta contextual de `Aportación a gasto` voluntaria en `Agrupador Normal`, agrupando en una misma transacción indivisible el alta o asociación automática del `Participante` cuando proceda (`Movements.ManageParticipants`), el contexto del agrupador (`Movements.ManageGroupers`), la delegación de escritura única en `PF-002`/`Movements.Register` y el vínculo opcional al alta con `DEU · Interna` (`Debts.ManageObligation`), revirtiéndose todo conjuntamente ante fallo o cancelación (`MOV-010`, `MOV-017`, `MOV-018`);
    - `H3` para los cambios de ciclo de vida y atributos heredables del `Agrupador Normal` (`Movements.ManageGroupers`);
    - `H4` para los cambios del `Agrupador Compartido`, ajuste del acuerdo y cierre/reapertura en cascada (`Movements.ManageGroupers`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase`) junto con la sincronización automática de obligaciones `DEU · Compartida` (`Debts.ManageObligation`).
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier duplicado de `Nombre` en `Participante`, intento de retirar una asociación o anular un `Agrupador` con actividad histórica (`Activo` o `Anulado`), incompatibilidad `Partida`–`Deuda` `Externa`, cierre compartido con acuerdo incoherente («Reparto pendiente de ajustar») o cancelación ante aviso no bloqueante rechaza o cancela íntegramente sin dejar cambios parciales (`MOV-010`, `MOV-017`, `MOV-018`, `GAS-CMP-004`, `DEU-004`, `DEU-008`).
- **Grafo acíclico `MOV ↔ DEU`:** el alta contextual de `Aportación a gasto` voluntaria en `Normal` delega la escritura única en `PF-002`/`Movements.Register` (nunca en `PF-016` ni en las capacidades contextuales de liquidación compartida o devolución de préstamo de `DEU`). La sincronización automática de `DEU · Compartida` desde `GAS-CMP` utiliza exclusivamente `Debts.GetObligation` y `Debts.ManageObligation`, sin escribir movimientos en `MOV`.
- **Diferencias e invariantes entre naturalezas:**
  - `Normal`: sus restricciones, aportaciones voluntarias sin obligación compartida y efecto en gasto neto se rigen por `GAS-002` y `MOV-017`.
  - `Compartido`: la identidad y estabilidad de obligaciones hijas, el tratamiento de reparto y descuadres temporales, el comportamiento ante devoluciones comerciales y las reglas de cierre y reapertura se rigen por `DEU-001`, `DEU-003`, `DEU-009`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007` y `CUE-010`.
- **Separación explícita respecto a `PF-016`:** las operaciones de `Aportación a gasto` y `Reembolso a participante` vinculadas a obligaciones `DEU · Compartida` se tramitan exclusivamente en `PF-016`.

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Gestionar agrupador o participante"]) --> S{"¿Ámbito de la operación?"}

  S -- "Participante o asociación" --> P["Validar datos del participante,<br/>unicidad de nombre o vínculo"]
  P --> P1{"¿Solicita retirar asociación?"}
  P1 -- "Sí" --> P2["Comprobar ausencia de actividad económica histórica<br/>en movimientos y obligación compartida vinculada"]
  P2 --> P3{"¿Gestión de participante válida?"}
  P1 -- "No" --> P3
  P3 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])
  P3 -- "Sí" --> H1["Persistir cambio de participante o<br/>asociación en operación atómica"]

  S -- "Agrupador y casos" --> B["Consultar agrupador, uso, clasificación<br/>y partida en solo lectura"]
  B --> B1{"¿Naturaleza y operación?"}

  B1 -- "Consulta de totales y saldos" --> Q["Derivar totales compatibles, reparto<br/>y saldos vivos sin modificar datos"]
  Q --> Z3(["Consulta presentada sin cambios"])

  B1 -- "Ciclo de vida o edición (Normal)" --> N1["Validar atributos heredables, exclusión<br/>de deuda externa, uso y aviso de concepto"]
  N1 --> N2{"¿Resultado de validación Normal?"}
  N2 -- "Rechazo" --> E1
  N2 -- "Cancelado" --> Z1(["Cancelado sin cambios"])
  N2 -- "Sí" --> H3["Aplicar cambio de agrupador Normal<br/>en operación atómica"]

  B1 -- "Aportación voluntaria (Normal)" --> N3["Validar aportación voluntaria, participante<br/>y vínculo opcional interno en solo lectura"]
  N3 --> N4{"¿Aportación voluntaria elegible?"}
  N4 -- "No" --> E1
  N4 -- "Sí" --> H2["Ejecutar en transacción única: alta o asociación<br/>de participante si procede, contexto de agrupador,<br/>delegación en movimiento y vínculo interno opcional"]

  B1 -- "Acuerdo, cascada o edición (Compartido)" --> C1["Validar acuerdo, coherencia de reparto,<br/>cascada, protección histórica y aviso de concepto"]
  C1 --> C2{"¿Resultado de validación Compartido?"}
  C2 -- "Rechazo" --> E1
  C2 -- "Cancelado" --> Z1
  C2 -- "Sí" --> H4["Aplicar cambio compartido y sincronizar<br/>obligaciones en operación atómica"]

  H1 -- "Fallo" --> E2["Revertir sin efectos parciales"]
  H2 -- "Fallo" --> E2
  H3 -- "Fallo" --> E2
  H4 -- "Fallo" --> E2
  E2 --> Z1
  H1 -- "Éxito" --> Z2(["Gestión completada"])
  H2 -- "Éxito" --> Z2
  H3 -- "Éxito" --> Z2
  H4 -- "Éxito" --> Z2

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class P,P2,H1,B,Q,N1,N3,H2,H3,C1,H4 activity;
  class S,P1,P3,B1,N2,N4,C2 decision;
  class A,Z0,Z1,Z2,Z3 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar gestión o consulta de `Agrupador` (`Normal`/`Compartido`) o `Participante` (`A`) | `Movements.ManageGroupers`, `Movements.ManageParticipants` | `MOV-017`, `MOV-018` |
| Bifurcar entre maestro auxiliar de `Participante`s y operaciones de `Agrupador` (`S`) | — | `MOV-017`, `MOV-018` |
| Validar alta, renombrado (unicidad insensible a mayúsculas/espacios), estado o nueva asociación `(Agrupador, Participante)` (`P`) | `Movements.ManageParticipants`, `Movements.Query` | `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018` |
| Determinar si la operación solicita retirar una asociación existente (`P1`) | — | `MOV-018` |
| Comprobar en solo lectura ausencia de actividad económica histórica (`Activo` o `Anulado`, movimientos o liquidaciones históricas en la obligación `DEU · Compartida` vinculada, sin exigir ausencia de la propia obligación hija cuando aún no registra actividad económica) antes de retirar la asociación (`P2`) | `Movements.Query`, `Debts.GetObligation` | `MOV-014`, `MOV-017`, `MOV-018`, `DEU-003`, `DEU-008`, `DEU-009`, `DEU-012` |
| Decidir validez de la operación sobre `Participante` o asociación (`P3`) | — | `MOV-010`, `MOV-018` |
| Persistir atómicamente el cambio en el maestro auxiliar de `Participante`s o asociaciones (`H1`) | `Movements.ManageParticipants` | `MOV-010`, `MOV-014`, `MOV-018` |
| Consultar en solo lectura `Agrupador`, estado operativo, uso, jerarquía de clasificación y `Partida` (`B`) | `Movements.Query`, `Classification.GetHierarchy`, `Planning.GetBudgetItem` | `MOV-014`, `MOV-017`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002` |
| Bifurcar por naturaleza y modalidad de operación sobre el `Agrupador` (`B1`) | — | `MOV-017`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-007` |
| Derivar en solo lectura totales compatibles, `Coste común`, `Importe asignado`, `Resto por asignar` (o `No disponible` ante descuadre) y saldos vivos delegados de `DEU · Compartida` sin aditividad entre naturalezas (`Q`, `Z3`) | `Movements.Query`, `Expenses.NetByClassification`, `SharedExpenses.AllocateShares`, `Debts.PositionsAtDate` | `MOV-017`, `GAS-002`, `GAS-CMP-001`, `GAS-CMP-005`, `DEU-007`, `DEU-009`, `DEU-010`, `CUE-010` |
| Validar en `Agrupador Normal`: atributos heredables (`Subcategoría`/`Detalle`/`Partida`), exclusión mutua `Partida`–`Deuda` `Externa`, inmutabilidad tras actividad, cierre/reapertura, anulación sin histórico (`Activo`/`Anulado`) y advertencia no bloqueante por `Concepto` duplicado (`N1`, `N2`) | `Movements.ManageGroupers`, `Movements.Query`, `Classification.GetHierarchy`, `Planning.GetBudgetItem`, `Debts.GetObligation` | `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`, `PLA-001`, `PLA-002`, `DEU-004`, `DEU-008` |
| Validar en `Agrupador Normal` el alta contextual de `Aportación a gasto` voluntaria (prohibido `Reembolso a participante` y sin obligación `DEU · Compartida`), selección o alta/asociación contextual del `Participante` y vínculo opcional al alta con `DEU · Interna` `Vigente` y `Pendiente` de origen `Gasto` `A reponer` (`N3`, `N4`) | `Movements.ManageGroupers`, `Movements.ManageParticipants`, `Debts.GetObligation` | `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`, `GAS-002`, `DEU-004`, `DEU-008`, `DEU-012` |
| Ejecutar en una misma transacción indivisible el alta o asociación automática del `Participante` cuando proceda, el contexto del `Agrupador Normal`, la delegación en `PF-002` de la escritura única de la `Aportación a gasto` voluntaria y el vínculo opcional al alta con `DEU · Interna`, revirtiéndose todo conjuntamente ante fallo o cancelación (`H2`) | `Movements.ManageParticipants` *(cuando proceda)*, `Movements.ManageGroupers`, `Movements.Register`, `Debts.ManageObligation` *(solo cuando exista vínculo opcional con `DEU · Interna`)* | `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`, `GAS-002`, `DEU-004`, `DEU-008`, `DEU-012` |
| Aplicar atómicamente los cambios organizativos y de ciclo de vida del `Agrupador Normal` (`H3`) | `Movements.ManageGroupers` | `MOV-010`, `MOV-014`, `MOV-017` |
| Validar en `Agrupador Compartido`: atributos heredables y exclusión `Partida`–`Deuda` `Externa`, acuerdo global y ajuste en estado `Abierto` (incluidas compras previas sin cuota asignada y protección histórica `Activo`/`Anulado`), recálculo tras devoluciones comerciales, cierre en cascada bloqueado ante descuadre temporal, reapertura explícita, anulación sin histórico y advertencia por `Concepto` duplicado (`C1`, `C2`) | `Movements.ManageGroupers`, `Movements.ManageParticipants`, `Movements.Query`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase`, `SharedExpenses.AllocateShares`, `Debts.GetObligation` | `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007`, `DEU-003`, `DEU-004`, `DEU-007`..`009`, `CUE-010` |
| Aplicar atómicamente los cambios del `Agrupador Compartido`, ajuste del acuerdo o cierre/reapertura en cascada y sincronizar obligaciones únicas `DEU · Compartida` (`H4`) | `Movements.ManageGroupers`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase`, `Debts.ManageObligation` | `MOV-010`, `MOV-014`, `MOV-017`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-007`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009` |
| Rechazar íntegramente sin efectos parciales (`E1`, `Z0`) | — | `MOV-010` |
| Revertir sin efectos parciales ante cancelación o fallo (`E2`, `Z1`) | — | `MOV-010`, `MOV-017` |
| Confirmar gestión completada (`Z2`) | — | `MOV-010`, `MOV-017`, `MOV-018` |

## Ejemplo

1. **`Agrupador Normal` con `Aportación a gasto` voluntaria y vínculo opcional a `DEU · Interna`:** el propietario crea un `Agrupador Normal` para un regalo colectivo (`S` -> `B` -> `B1` -> `N1` -> `N2` -> `H3`) con `Subcategoría` válida y sin `Partida` asociada a `Deuda` `Externa`. Tras registrar en `PF-002` un `Gasto` propio de `80,00 EUR` marcado `A reponer`, abre el `Agrupador Normal` y registra una `Aportación a gasto` voluntaria de `40,00 EUR` creando al vuelo al `Participante` «Marta» y vinculando explícitamente la aportación al `DEU · Interna` de origen `Gasto` (`B1` -> `N3` -> `N4` -> `H2`). No se crea ninguna obligación `DEU · Compartida`; `PF-002`/`Movements.Register` persiste la aportación una sola vez y `Debts.ManageObligation` refleja el vínculo inmutable reduciendo el pendiente interno sin generar `Devolución de préstamo` adicional.
2. **`Agrupador Compartido` con compra previa sin cuota asignada y ajuste del acuerdo:** en un viaje `Compartido` (`Abierto`), un `Participante` asociado «Lucas» aún no tiene importe fijo ni partes ponderadas en el acuerdo, pero ya pagó una compra real de `60,00 EUR` (registrada desde `PF-002`, generando automáticamente su obligación hija única con cuota provisional `0,00 EUR`). Posteriormente el propietario ajusta el acuerdo (`S` -> `B` -> `B1` -> `C1` -> `C2` -> `H4`) asignando `1` parte ponderada al propietario y `1` parte a «Lucas»; `SharedExpenses.AdjustAgreement` y `Debts.ManageObligation` sincronizan en vivo su única obligación estable sin duplicados ni préstamos inversos. Si una devolución comercial posterior dejase `Σ Importes fijos > Coste común`, la consulta `Q` muestra `Resto por asignar` como `No disponible` («Reparto pendiente de ajustar») y `C1` bloquea el cierre operativo hasta reabrir si procede y ajustar el acuerdo.
3. **Protección histórica al retirar asociación o anular:** el propietario intenta retirar del viaje compartido a «Lucas» (`S` -> `P` -> `P1` -> `P2` -> `P3`). Aunque su cuota sea `0`, `Movements.Query` y `Debts.GetObligation` detectan actividad histórica vinculada (`Activo` o `Anulado`), por lo que `P3` rechaza íntegramente sin efectos parciales (`E1` -> `Z0`); solo cabe ajustar su cuota a cero en el acuerdo.
