# PF-010 — Planificar un ciclo

**Dominios implicados:** `PLA` (propietario); `MOV`, `TRA`, `CUE`, `CIC`, `DEU`.
**Capacidades empleadas:** `Planning.GetCyclePlan`, `Planning.ManageCyclePlan`, `Planning.ConfirmPlan`, `Planning.ReopenDraft`, `Planning.FundingExecution`, `Planning.SuggestAmount`, `Planning.PlanMargins`, `Movements.Query`, `Movements.Register`, `Movements.Annull`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Cycles.ResolveCycle`, `Cycles.CycleTimeline`, `Debts.GetObligation`.
**Requisitos aplicables:** `PLA-004`..`011`, `MOV-002`, `MOV-006`, `MOV-008`, `MOV-013`, `MOV-014`, `TRA-001`, `CUE-003`, `CUE-006`, `CUE-008`, `CUE-010`, `CIC-001`, `CIC-006`, `CIC-013`..`015`, `CIC-017`, `CIC-020`, `DEU-008`, `DEU-011`.

## Objetivo

Gestionar el ciclo de vida completo de la planificación única del ciclo `Abierto` (`PLA-006`, `PLA-008`) —separada del cierre/validación del ciclo (`PF-001`) y de la ventana de modificación de movimientos— mediante tres acciones explícitas:

- **Gestionar `Borrador` (`Planning.ManageCyclePlan`):** crear, inicializar/copiar desde otro ciclo existente o editar `base mensual`, `esencial mensual`, importes de ciclo, modalidades (`Gasto real` / `Asignación de fondos`), previsiones por rango inclusivo de `Mes financiado` y destinos exclusivos, apoyándose en consultas de solo lectura de sugerencias `P/N`, márgenes y ejecución real de financiación (`PLA-004`..`007`, `PLA-010`, `PLA-011`).
- **Confirmar planificación (`Borrador -> Confirmada`, `Planning.ConfirmPlan`):** cerrar y bloquear la planificación del ciclo `Abierto`, evaluar en solo lectura la advertencia previa no bloqueante de duplicidad propia de `PLA-009` y delegar en `PF-002` (`Movements.Register`, rama `Pendiente`) el alta atómica de las `Transferencia`s ordinarias `Pendiente` sin `Cuenta Origen` determinada y por el importe planificado íntegro (`PLA-008`..`010`, `MOV-013`, `MOV-014`, `TRA-001`).
- **Retornar a `Borrador` (`Confirmada -> Borrador`, `Planning.ReopenDraft`):** revertir la planificación únicamente mientras el ciclo permanezca `Abierto` y ninguno de sus movimientos generados haya sido confirmado (`Activo`) en ningún momento, delegando en `PF-004` (`Movements.Annull`) la anulación lógica atómica de los `Pendiente` generados (`PLA-008`, `PLA-009`, `MOV-008`, `MOV-013`, `MOV-014`).

La gestión del borrador anticipado sin ciclo asignado reside en `PF-015` (su resolución al abrir un ciclo se ejecuta en `PF-001`), la confirmación o anulación individual de cada transferencia `Pendiente` reside en `PF-006`, el cierre/validación del ciclo en `PF-001` y la validación del catálogo de `Partida`s en `PLA`.

## Entradas

- **Ciclo objetivo:** identificador del ciclo `Abierto` actual (única planificación editable o confirmable; en ciclos `Cerrado` solo lectura, `CIC-001`, `CIC-006`, `CIC-013`, `PLA-006`, `PLA-008`).
- **Acción solicitada:** `Gestionar borrador`, `Confirmar` o `Retornar a borrador` (`PLA-008`).
- **Datos del `Borrador` (al crear, copiar o editar):** origen de copia opcional (otro ciclo existente, conservando identidad nueva propia), `base mensual`, `esencial mensual`, partidas incluidas con su modalidad operativa (`Gasto real` o `Asignación de fondos`), importe de ciclo, previsiones por rango inclusivo de `Mes financiado` sin solapes y `Cuenta` destino exclusiva (`Efectivo`, `Activa` al seleccionarse) para cada `Partida` raíz de `Asignación de fondos` (`PLA-005`..`007`, `PLA-010`, `CUE-003`, `CUE-008`, `CIC-015`).
- **Confirmaciones explícitas (cuando procedan):** continuación expresa ante la advertencia no bloqueante propia de `PLA-009` (al confirmar) o confirmación expresa del retorno a `Borrador` con anulación conjunta de sus `Pendiente`s (al reabrir).

## Límites de atomicidad

- **Separación estricta entre lectura/validación previa y ejecución atómica única:**
  - La lectura inicial del ciclo y plan (`B`), los cálculos de soporte (`Planning.SuggestAmount`, `Planning.PlanMargins`, `Planning.FundingExecution`, `Accounts.GetPosition`, `Cycles.CycleTimeline`), la revalidación de destinos y unicidad de `Pendiente`s (`F1`), la evaluación de la advertencia previa de `PLA-009` (`F3`, incluyendo `Debts.GetObligation`) y la verificación de ausencia de movimientos confirmados (`G1`) se realizan exclusivamente en **solo lectura y sin modificar datos**.
  - **Confirmar (`H2`):** la transición `Borrador -> Confirmada` (`Planning.ConfirmPlan`) y la delegación atómica en `PF-002` (`Movements.Register`, rama `Pendiente`) para crear las `Transferencia`s ordinarias `Pendiente` con relación de origen (`MOV-014`) ocurren en una única operación indivisible. Ante cancelación o fallo, el plan permanece en `Borrador` y no se crea ningún `Pendiente` (`PLA-008`, `PLA-009`).
  - **Retornar a `Borrador` (`H3`):** la transición `Confirmada -> Borrador` (`Planning.ReopenDraft`) y la delegación atómica en `PF-004` (`Movements.Annull`) para anular lógicamente (`Pendiente -> Anulado`) todos los movimientos `Pendiente` generados ocurren en una única operación indivisible, preservando relaciones de origen e historial (`MOV-008`, `MOV-013`, `MOV-014`, `PLA-008`). Reconfirmar posteriormente crea nuevos `Pendiente`s sin duplicar ni reactivar los `Anulado`s previos (`PLA-009`).
- **Diferenciación estricta de la advertencia de duplicidad de `PLA-009`:**
  - La comprobación `F3` detecta `Transferencia`s ordinarias `Activo` previas hacia la `Cuenta Destino` exclusiva en el ciclo abierto (excluyendo únicamente `Anticipo` con `DEU · Interna` en estado `Vigente` —no `Anulado`— y `Devolución de préstamo`, `DEU-008`, `DEU-011`). Es una **advertencia no bloqueante** previa a confirmar el plan que no descuenta importes automáticamente.
  - Es estrictamente distinta de la detección de posibles duplicados de ejecución al confirmar cada movimiento `Pendiente` como `Activo` (gestionada en `PF-006` con fecha bancaria real y `Cuenta Origen` informada; `Movements.DetectPossibleDuplicate` no se invoca en `PF-010`).
- **Editabilidad separada de la validación del ciclo y ausencia de sobrescrituras:** el bloqueo definitivo del plan depende exclusivamente del cierre efectivo del ciclo (`CIC-001`, `CIC-006`, `PLA-008`); un plan en `Borrador` de un ciclo ya cerrado queda en solo lectura permanente y nunca puede confirmarse ni generar `Pendiente`s retroactivos. Las sugerencias `P/N`, los márgenes y la ejecución real son cálculos en vivo (`PLA-004`, `PLA-007`, `PLA-010`, `PLA-011`) que preservan ausencias explícitas (`CUE-010`) y nunca sobrescriben importes manuales ni generan movimientos por sí mismos.

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Planificar un ciclo"]) --> B["Resolver ciclo, leer planificación e indicadores de soporte en solo lectura"]
  B --> B1{"¿Ciclo abierto y plan accesible?"}
  B1 -- "No" --> E1["Rechazar operación sin cambios"]
  E1 --> Z0(["Operación rechazada sin cambios"])

  B1 -- "Sí" --> C{"¿Acción solicitada sobre la planificación?"}

  C -- "Gestionar borrador" --> D1["Crear, copiar o editar borrador con soporte de sugerencias, márgenes y ejecución"]
  D1 --> D2{"¿Modalidades, previsiones y destinos exclusivos válidos?"}
  D2 -- "No" --> E1
  D2 -- "Sí" --> H1["Guardar borrador de planificación del ciclo"]
  H1 -- "Fallo" --> E2["Revertir íntegramente sin efectos parciales"]
  H1 -- "Éxito" --> Z2(["Borrador guardado"])

  C -- "Confirmar" --> F1["Revalidar destinos exclusivos, elegibilidad y unicidad de pendientes"]
  F1 --> F2{"¿Plan en Borrador y reglas válidas?"}
  F2 -- "No" --> E1
  F2 -- "Sí" --> F3["Evaluar advertencia previa de duplicidad en solo lectura"]
  F3 --> F4{"¿Transferencias ordinarias previas detectadas?"}
  F4 -- "Sí" --> F5{"¿Confirmar igualmente con importe íntegro?"}
  F5 -- "No" --> Z1(["Cancelado sin cambios"])
  F5 -- "Sí" --> H2["Confirmar plan y generar transferencias Pendiente en un paso atómico"]
  F4 -- "No" --> H2
  H2 -- "Fallo" --> E2
  H2 -- "Éxito" --> Z3(["Planificación confirmada con pendientes generados"])

  C -- "Retornar a borrador" --> G1["Comprobar en solo lectura ausencia de movimientos confirmados"]
  G1 --> G2{"¿Retorno a borrador elegible?"}
  G2 -- "No" --> E1
  G2 -- "Sí" --> G3{"¿Confirmar retorno y anulación de pendientes?"}
  G3 -- "No" --> Z1
  G3 -- "Sí" --> H3["Retornar a Borrador y anular pendientes asociados en un paso atómico"]
  H3 -- "Fallo" --> E2
  H3 -- "Éxito" --> Z4(["Planificación retornada a Borrador"])

  E2 --> Z1

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,D1,F1,F3,G1,H1,H2,H3 activity;
  class B1,C,D2,F2,F4,F5,G2,G3 decision;
  class A,Z0,Z1,Z2,Z3,Z4 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar acción sobre la planificación del ciclo (`A`) | `Planning.GetCyclePlan` | `PLA-006`, `PLA-008`, `CIC-013`, `CIC-020` |
| Resolver el ciclo objetivo, consultar estado temporal/de validación, leer la planificación vigente (y vista anual derivada cuando proceda) y verificar que el ciclo esté `Abierto` y sea accesible (`B`, `B1`) | `Cycles.ResolveCycle`, `Planning.GetCyclePlan` | `CIC-001`, `CIC-006`, `CIC-013`..`015`, `CIC-017`, `CIC-020`, `PLA-006`..`008` |
| Bifurcar por acción solicitada (`Gestionar borrador`, `Confirmar`, `Retornar a borrador`, `C`) | — | `PLA-008` |
| Crear, inicializar/copiar desde otro ciclo o editar `Borrador` (`base mensual`, `esencial mensual`, importes, modalidades, previsiones por `Mes financiado` y destinos exclusivos), consultando en solo lectura sugerencias `P/N`, márgenes base/ciclo, ejecución real de financiación, línea temporal y saldo al corte preservando ausencias (`D1`, rama `Gestionar borrador`) | `Planning.ManageCyclePlan`, `Planning.GetCyclePlan`, `Planning.SuggestAmount`, `Planning.PlanMargins`, `Planning.FundingExecution`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Cycles.CycleTimeline`, `Cycles.ResolveCycle` | `PLA-004`..`007`, `PLA-010`, `PLA-011`, `CUE-003`, `CUE-006`, `CUE-008`, `CUE-010`, `CIC-014`, `CIC-015`, `CIC-017`, `CIC-020` |
| Validar modalidades (`Gasto real`/`Asignación de fondos`), consistencia de rangos de `Mes financiado` y exclusividad/elegibilidad de cuentas destino `Efectivo` `Activa`s (`D2`, rama `Gestionar borrador`) | `Planning.ManageCyclePlan`, `Accounts.GetAccount` | `PLA-005`..`008`, `PLA-010`, `CUE-003`, `CUE-008`, `CIC-015` |
| Persistir el `Borrador` actualizado del ciclo abierto preservando su identidad estable (`H1`, `Z2`, rama `Gestionar borrador`) | `Planning.ManageCyclePlan` | `PLA-005`..`008`, `PLA-010` |
| Revalidar en solo lectura destinos exclusivos, elegibilidad de `Partida`s raíz `Asignación de fondos` con importe positivo y unicidad de `Pendiente`s activos por ciclo/partida/destino (`F1`, `F2`, rama `Confirmar`) | `Planning.ConfirmPlan`, `Planning.GetCyclePlan`, `Accounts.GetAccount`, `Movements.Query`, `Cycles.ResolveCycle` | `PLA-005`, `PLA-008`..`010`, `CUE-003`, `CUE-008`, `MOV-013`, `CIC-001`, `CIC-006`, `CIC-014`, `CIC-020` |
| Evaluar en solo lectura la advertencia previa no bloqueante propia de `PLA-009` (distinta de la de ejecución en `PF-006`): `Transferencia`s ordinarias `Activo` previas hacia la `Cuenta Destino` exclusiva en el ciclo abierto, excluyendo `Anticipo` con `DEU · Interna` `Vigente` y `Devolución de préstamo` (`F3`, `F4`, `F5`, rama `Confirmar`) | `Planning.FundingExecution`, `Movements.Query`, `Debts.GetObligation` | `PLA-009`, `PLA-010`, `TRA-001`, `MOV-006`, `MOV-013`, `DEU-008`, `DEU-011` |
| Ejecutar confirmación atómica única (`Borrador -> Confirmada`) y delegar en `PF-002` el alta de `Transferencia`s ordinarias `Pendiente` sin `Cuenta Origen` ni `Anticipo`, por el importe planificado íntegro, con relación de origen y fecha inicial igual al inicio del ciclo abierto (`H2`, `Z3`, rama `Confirmar`) | `Planning.ConfirmPlan`, `Movements.Register` *(delegada en `PF-002`, rama `Pendiente`)* | `PLA-005`, `PLA-008`..`010`, `MOV-002`, `MOV-006`, `MOV-013`, `MOV-014`, `TRA-001`, `CIC-014` |
| Comprobar en solo lectura que la planificación está `Confirmada`, el ciclo sigue `Abierto` y ninguno de sus movimientos generados fue confirmado (`Activo`) nunca (`G1`, `G2`, rama `Retornar a borrador`) | `Planning.ReopenDraft`, `Movements.Query`, `Cycles.ResolveCycle` | `PLA-008`, `PLA-009`, `MOV-013`, `MOV-014`, `CIC-001`, `CIC-006` |
| Confirmar explícitamente el retorno a `Borrador` y la anulación lógica de los `Pendiente`s generados (`G3`, rama `Retornar a borrador`) | — | `PLA-008`, `MOV-008` |
| Ejecutar retorno atómico único (`Confirmada -> Borrador`) y delegar en `PF-004` la anulación lógica irreversible (`Pendiente -> Anulado`) de los pendientes generados preservando origen e historial (`H3`, `Z4`, rama `Retornar a borrador`) | `Planning.ReopenDraft`, `Movements.Annull` *(delegada en `PF-004`)* | `PLA-008`, `PLA-009`, `MOV-008`, `MOV-013`, `MOV-014` |
| Rechazar íntegramente sin efectos parciales ante ciclo cerrado, estado inelegible o destinos inválidos (`E1`, `Z0`) | — | `PLA-008`, `PLA-010`, `CIC-001`, `CIC-006` |
| Revertir íntegramente sin efectos parciales ante cancelación o fallo (`E2`, `Z1`) | — | `PLA-008`, `PLA-009`, `MOV-008`, `MOV-013` |

## Ejemplo

1. **Edición de `Borrador` con sugerencia `P/N` y validación de exclusividad de destino:** en el ciclo `Abierto` iniciado el `2026-04-01`, el usuario copia la planificación del ciclo anterior (`D1`). Para una `Partida` `Padre` de modalidad `Asignación de fondos` con destino exclusivo `Cuenta viaje` (cuenta `Efectivo` `Activa`), `Planning.SuggestAmount` muestra una sugerencia `P/N` calculada en vivo usando el saldo real firmado al corte `2026-03-31` (`Accounts.GetPosition`), los periodos restantes del rango de `Mes financiado` (`Cycles.CycleTimeline`) y el consumo neto elegible (`PLA-004`). El usuario ajusta manualmente el importe a `180,00 EUR` (sin sobrescritura posterior). Si intenta asignar la misma `Cuenta viaje` a otra `Partida` raíz de `Asignación de fondos` en el mismo ciclo, `D2` → `E1` rechaza el cambio íntegramente (`Z0`). Al usar un destino distinto y activo, `H1` guarda el `Borrador` (`Z2`).
2. **Confirmación con advertencia previa no bloqueante de `PLA-009`:** antes de confirmar el plan anterior, `F3` detecta una `Transferencia` ordinaria `Activo` de `50,00 EUR` ya realizada hacia `Cuenta viaje` en el ciclo abierto (sin `Anticipo` con `DEU · Interna` `Vigente` ni `Devolución de préstamo`). El sistema muestra la advertencia no bloqueante propia de `PLA-009` sin descontar esos `50,00 EUR`. El usuario decide continuar (`F5` → `H2`): se confirma el plan (`Confirmada`) y se delega en `PF-002` (rama `Pendiente`) el alta atómica de la `Transferencia` ordinaria `Pendiente` por los `180,00 EUR` íntegros, sin `Cuenta Origen` determinada, `Cuenta Destino` = `Cuenta viaje`, relación de origen con la planificación y fecha inicial `2026-04-01`. Más tarde, la ejecución bancaria real y el control de duplicados de ejecución se resolverán en `PF-006`.
3. **Retorno a `Borrador` vs bloqueo por confirmación previa:** mientras el ciclo siga `Abierto` y el `Pendiente` de `180,00 EUR` no haya sido confirmado nunca, el usuario puede ejecutar `Retornar a borrador` (`G1` → `G3` → `H3`): la planificación vuelve a `Borrador` y el pendiente pasa a `Anulado` conservando su relación de origen (`MOV-014`). En cambio, si el pendiente ya hubiera pasado a `Activo` en `PF-006` (aunque posteriormente se anulara), `G1` → `G2` → `E1` rechaza irreversiblemente el retorno a `Borrador` (`Z0`).
