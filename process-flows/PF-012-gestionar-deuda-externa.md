# PF-012 — Gestionar deuda externa

**Dominios implicados:** `DEU` (propietario); `GAS`, `PLA`, `CLA`, `CUE`, `MOV`, `CIC`.
**Capacidades empleadas:** `Debts.ManageObligation`, `Debts.GetObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization`, `Debts.PositionsAtDate`, `Planning.GetBudgetItem`, `Classification.GetHierarchy`, `Accounts.GetAccount`, `Movements.Query`, `Cycles.ValidateModificationWindow`.
**Requisitos aplicables:** `DEU-001`..`009`, `GAS-001`, `GAS-002`, `PLA-001`, `PLA-002`, `PLA-004`, `CLA-001`, `CUE-002`, `CUE-004`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-017`, `CIC-022`.

## Objetivo

Gobernar el ciclo de vida de las obligaciones de naturaleza `DEU · Externa` —pasivos financieros reales fuera del maestro de `Cuenta`s—, sus vínculos híbridos `Partida`–`Deuda` y las validaciones de solo lectura consumidas por los procesos de movimiento:

- **Gestión maestra (`Debts.ManageObligation`):** alta, edición de `Nombre` y condiciones informativas opcionales, apertura (`Capital de apertura` y `Fecha inicio`), asociación o retirada del vínculo `Partida`–`Deuda` (mutuamente excluyente con `Agrupador` y bloqueado si la `Partida` ya tuvo gastos históricos `Activo` o `Anulado`), y desactivación/reactivación sin borrado físico.
- **Validación de solo lectura para `PF-002` y `PF-003`:** validación de cuotas ordinarias con desglose exacto (`Debts.ValidateInstallment`: `Capital amortizado + Intereses + Otros costes = Importe`) y de amortizaciones extraordinarias (`Debts.ValidateExtraordinaryAmortization`: cuenta `Efectivo` con `Permite salida a Exterior = Sí`, destino `Exterior`, `Agrupador` prohibido y derivación o selección directa de `Deuda`), garantizando en ambos casos `Capital pendiente >= 0` en todo corte histórico.
- **Consulta en vivo (`Debts.GetObligation`, `Debts.PositionsAtDate`):** exposición de atributos maestros, vínculos, actividad histórica y `Capital pendiente` / situación derivada (`Liquidada` cuando `Capital pendiente = 0`, sin desactivar automáticamente la deuda), estrictamente separado de `DEU · Interna` y `DEU · Compartida`.

Este proceso **no registra, corrige ni anula `Movimiento`s**: la escritura atómica de cuotas ordinarias y amortizaciones extraordinarias reside exclusivamente en `PF-002` (`Movements.Register`) y `PF-003` (`Movements.Correct`), que consumen aquí las capacidades de validación en solo lectura.

## Entradas

- **Operación maestra sobre `Deuda` `Externa`:** acción (`Alta`, `Editar`, `Vincular/Desvincular Partida`, `Desactivar`, `Reactivar`), identificador de la obligación (cuando exista), `Nombre` obligatorio y editable (`DEU-001`), condiciones informativas opcionales (tipo de deuda, `TIN`, `TAE`, cuota habitual y vencimiento, `DEU-002`), datos de apertura opcionales (`Capital de apertura` positivo al céntimo y `Fecha inicio` obligatoria si se informa capital, `DEU-003`) y `Partida` opcional (`Single`/`Hija`, `PLA-001`, `DEU-004`).
- **Solicitud de validación en solo lectura de cuota ordinaria (`PF-002` / `PF-003`):** `Gasto` ordinario propio propuesto o en corrección, `Subcategoría` obligatoria (`CLA-001`), `Partida` asociada a `Deuda` `Externa`, desglose en `Capital amortizado`, `Intereses` y `Otros costes` (no negativos al céntimo), `Fecha` civil y contexto de alta o corrección (`DEU-005`, `DEU-008`, `CIC-022`).
- **Solicitud de validación en solo lectura de amortización extraordinaria (`PF-002` / `PF-003`):** `Gasto` con `Subtipo = Amortización extraordinaria`, `Cuenta Origen`, `Exterior`, `Subcategoría` obligatoria (`CLA-001`), `Partida` opcional o `Deuda` `Externa` directa, `Fecha` civil e `Importe`, en contexto de alta o corrección (`DEU-006`, `DEU-008`, `CUE-002`, `CUE-004`, `CIC-022`).
- **Solicitud de consulta:** identificador de `Deuda` `Externa` (o filtro del maestro) y fecha de corte `D` opcional (`DEU-007`, `DEU-009`).
- **Confirmaciones explícitas (cuando procedan en gestión maestra):** continuación expresa ante advertencia no bloqueante por `Nombre` duplicado (`DEU-001`) o por desactivar una `Deuda` `Externa` con `Capital pendiente > 0` (`DEU-009`).

## Límites de atomicidad

- **Separación estricta entre validación previa (solo lectura) y ejecución atómica (`MOV-010`):**
  - Las consultas (`Q`, `B`), las validaciones maestras (`B1`) y las validaciones de cuotas ordinarias y amortizaciones extraordinarias (`C`, `D`) operan exclusivamente en **solo lectura sin mutar obligaciones ni movimientos**.
  - Las advertencias no bloqueantes (`W`, `W1`: `Nombre` duplicado o desactivación con `Capital pendiente > 0`) exigen confirmación expresa antes de persistir cualquier cambio.
  - La única mutación de este proceso es el paso atómico **`H`** (`Debts.ManageObligation`) sobre el maestro de `DEU · Externa` y sus vínculos `Partida`–`Deuda`.
- **Rechazo íntegro y cancelación sin efectos parciales:** cualquier incompatibilidad de `Partida`–`Deuda` `Externa` (ya usada en un `Agrupador` o con gastos históricos `Activo`/`Anulado`), error en desglose o falta de `Capital de apertura`, `Capital pendiente < 0` en cualquier corte histórico, intento de vincular un `Agrupador` o ventana cerrada (`CIC-022`) produce rechazo íntegro sin efectos parciales (`MOV-010`).
- **Sin mezcla de naturalezas ni automatismos bancarios:** no se crean cuadros de amortización, movimientos programados ni obligaciones de `DEU · Interna` o `DEU · Compartida`; el vencimiento informativo no extingue el pasivo y `Capital pendiente = 0` expresa `Liquidada` sin desactivar automáticamente la deuda (`DEU-002`, `DEU-009`).
- **Protección de `Fecha inicio` y `Capital de apertura`:** ambos campos solo son editables cuando no existe ningún movimiento vinculado en estado `Activo` (recuperando editabilidad si todos pasan a `Anulado`), y ningún movimiento vinculado puede tener `Fecha < Fecha inicio` (`DEU-003`).
- **Conservación en corrección (`PF-003`):** al validar la corrección de una cuota o amortización existente dentro de `CIC-022`, se permite conservar una `Deuda` o `Partida` ya presente aunque esté `Inactiva`; toda nueva selección exige estado `Activa` (`DEU-008`, `PLA-002`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Gestionar o consultar deuda externa"]) --> S{"¿Tipo de solicitud?"}

  S -- "Consulta y capital pendiente" --> Q["Consultar obligación, vínculos, capital<br/>pendiente y situación derivada en solo lectura"]
  Q --> Z3(["Consulta presentada sin cambios"])

  S -- "Gestión maestra y vínculos" --> B["Consultar deuda, partidas y actividad<br/>histórica en solo lectura"]
  B --> B1["Validar atributos, condiciones, apertura,<br/>vínculo Partida-Deuda y exclusiones"]
  B1 --> B2{"¿Validación maestra válida?"}
  B2 -- "No" --> E1["Rechazar sin efectos parciales"]
  E1 --> Z0(["Operación rechazada sin cambios"])
  B2 -- "Sí" --> W{"¿Advertencia cancelable<br/>detectada?"}
  W -- "Sí" --> W1{"¿Confirmar continuación?"}
  W1 -- "No" --> Z1(["Cancelado sin cambios"])
  W1 -- "Sí" --> H["Persistir cambio maestro o vínculo<br/>en operación atómica"]
  W -- "No" --> H
  H -- "Fallo" --> E2["Revertir sin efectos parciales"]
  E2 --> Z1
  H -- "Éxito" --> Z2(["Deuda externa actualizada"])

  S -- "Validar cuota ordinaria" --> C["Validar elegibilidad, partida, clasificación,<br/>desglose exacto, ventana y capital pendiente"]
  C --> C1{"¿Cuota ordinaria válida?"}
  C1 -- "No" --> E1
  C1 -- "Sí" --> Z4(["Validación conforme para el flujo de movimiento"])

  S -- "Validar amortización extraordinaria" --> D["Validar cuentas, clasificación, exclusiones,<br/>vínculo, ventana y capital pendiente"]
  D --> D1{"¿Amortización extraordinaria válida?"}
  D1 -- "No" --> E1
  D1 -- "Sí" --> Z4

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class Q,B,B1,H,C,D activity;
  class S,B2,W,W1,C1,D1 decision;
  class A,Z0,Z1,Z2,Z3,Z4 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar gestión, validación o consulta de `Deuda` `Externa` (`A`) | `Debts.ManageObligation`, `Debts.GetObligation`, `Debts.ValidateInstallment`, `Debts.ValidateExtraordinaryAmortization` | `DEU-001`, `DEU-005`, `DEU-006` |
| Bifurcar entre consulta, gestión maestra, validación de cuota ordinaria y validación de amortización extraordinaria (`S`) | — | `DEU-001`, `DEU-005`..`007`, `DEU-009` |
| Consultar en solo lectura atributos maestros, condiciones, apertura, vínculos `Partida`–`Deuda`, actividad histórica (`Activo`/`Anulado`), `Capital pendiente` (o `Sin informar`) y situación derivada (`Liquidada` si `0,00 EUR`) (`Q`, `Z3`) | `Debts.GetObligation`, `Debts.PositionsAtDate`, `Movements.Query` | `DEU-001`..`004`, `DEU-007`, `DEU-009` |
| Consultar en solo lectura la `Deuda` `Externa` existente, el catálogo de `Partida`s candidatas y los gastos/agrupadores históricos vinculados (`B`) | `Debts.GetObligation`, `Planning.GetBudgetItem`, `Movements.Query` | `DEU-001`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`, `PLA-001`, `PLA-002`, `MOV-017` |
| Validar en solo lectura identidad estable, `Nombre`, condiciones informativas, apertura (`Capital de apertura`/`Fecha inicio` editable solo sin movimientos `Activo`), exclusividad del vínculo `Partida`–`Deuda` (sin `Agrupador` y sin gastos históricos `Activo`/`Anulado`), desactivación/reactivación sin borrado físico y `Capital pendiente` (`B1`, `B2`) | `Debts.ManageObligation`, `Debts.PositionsAtDate`, `Planning.GetBudgetItem`, `Movements.Query` | `DEU-001`..`004`, `DEU-007`..`009`, `PLA-001`, `PLA-002`, `MOV-010`, `MOV-017` |
| Emitir advertencia no bloqueante por `Nombre` duplicado o por desactivar con `Capital pendiente > 0` y recoger confirmación expresa (`W`, `W1`) | `Debts.PositionsAtDate` | `DEU-001`, `DEU-007`, `DEU-009` |
| Persistir atómicamente el alta, edición, vínculo `Partida`–`Deuda` o cambio de estado maestro de la `Deuda` `Externa` (`H`, `Z2`) | `Debts.ManageObligation` | `DEU-001`..`004`, `DEU-008`, `DEU-009`, `MOV-010` |
| Validar en solo lectura una cuota ordinaria para `PF-002`/`PF-003`: `Gasto` ordinario propio sin `Agrupador`/`Pagado por`/padre `Split`, `Subcategoría` obligatoria, `Partida` asociada a `Deuda` `Externa` (conservando `Inactiva` solo en corrección), desglose exacto (`Capital amortizado + Intereses + Otros costes = Importe`), `Fecha >= Fecha inicio`, ventana `CIC-022`, ausencia de `Capital de apertura` sin informar y `Capital pendiente >= 0` en todo corte histórico (`C`, `C1`) | `Debts.ValidateInstallment`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Planning.GetBudgetItem`, `Classification.GetHierarchy`, `Cycles.ValidateModificationWindow` | `DEU-003`..`005`, `DEU-007`, `DEU-008`, `GAS-001`, `GAS-002`, `PLA-001`, `PLA-002`, `PLA-004`, `CLA-001`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-017`, `CIC-022` |
| Validar en solo lectura una `Amortización extraordinaria` para `PF-002`/`PF-003`: cuenta `Efectivo` `Activa` con `Permite salida a Exterior = Sí`, destino `Exterior`, `Subcategoría` obligatoria, `Agrupador` prohibido, exclusión de devolución/financiación/`DEU · Interna`, derivación desde `Partida` asociada o selección directa de `Deuda` (`Activa` en alta, `Inactiva` permitida si se conserva en corrección), `Fecha >= Fecha inicio`, ventana `CIC-022` y `Capital pendiente >= 0` (`D`, `D1`) | `Debts.ValidateExtraordinaryAmortization`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Accounts.GetAccount`, `Planning.GetBudgetItem`, `Classification.GetHierarchy`, `Cycles.ValidateModificationWindow` | `DEU-003`, `DEU-004`, `DEU-006`..`008`, `GAS-001`, `GAS-002`, `PLA-001`, `PLA-002`, `PLA-004`, `CLA-001`, `CUE-002`, `CUE-004`, `MOV-006`, `MOV-009`, `MOV-010`, `MOV-017`, `CIC-022` |
| Devolver validación conforme al flujo invocador de `MOV` sin mutar datos (`Z4`) | — | `DEU-005`, `DEU-006`, `DEU-007` |
| Rechazar íntegramente sin efectos parciales (`E1`, `Z0`) | — | `MOV-010`, `CIC-022` |
| Revertir sin efectos parciales ante cancelación o fallo (`E2`, `Z1`) | — | `MOV-010` |

## Ejemplo

1. **Alta de `Deuda` `Externa` y vínculo `Partida`–`Deuda`:** el propietario registra «Préstamo vehículo» (`S` -> `B` -> `B1` -> `B2` -> `W` -> `H`) con `Capital de apertura = 12.000,00 EUR`, `Fecha inicio = 2026-01-01` y condiciones informativas opcionales, vinculándola a una `Partida` `Single` nueva sin gastos históricos ni imputación a ningún `Agrupador`. Si intentara vincular una `Partida` ya imputada a un `Agrupador` `Normal` o con un `Gasto` `Anulado` previo, `B2` rechaza íntegramente (`E1` -> `Z0`).
2. **Validación de cuota ordinaria desde `PF-002`:** al registrar un `Gasto` ordinario propio de `300,00 EUR` sobre esa `Partida`, `PF-002` invoca la rama de solo lectura (`S` -> `C` -> `C1` -> `Z4`). Se comprueba `Capital amortizado = 250,00 EUR`, `Intereses = 45,00 EUR` y `Otros costes = 5,00 EUR` (suma exacta `300,00 EUR`), `Fecha >= 2026-01-01`, ventana `CIC-022` y `Capital pendiente = 11.750,00 EUR >= 0`. El `Gasto` íntegro (`300,00 EUR`) computa en gasto neto (`GAS-002`) y consumo de `Partida` (`PLA-004`), mientras que solo `250,00 EUR` reducen `Capital pendiente` (`DEU-007`) cuando `PF-002` ejecute el alta atómica.
3. **Validación de `Amortización extraordinaria` y desactivación con advertencia:** el propietario solicita una amortización extraordinaria de `1.000,00 EUR` desde una cuenta `Efectivo` con `Permite salida a Exterior = Sí` hacia `Exterior` sin `Agrupador` (`S` -> `D` -> `D1` -> `Z4`). Si posteriormente intentase desactivar la `Deuda` mientras `Capital pendiente = 10.750,00 EUR > 0`, `W` muestra la advertencia cancelable con dicho importe (`W1`); solo tras confirmación expresa `H` cambia el estado maestro a `Inactiva` sin borrar histórico ni modificar movimientos.
