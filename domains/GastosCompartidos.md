# Subdominio: Gastos compartidos

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Dependencia:** Subdominio único vigente dependiente de [Gastos](Gastos.md) (`GAS`).
**Requisitos cubiertos:** `GAS-CMP-001`..`GAS-CMP-004` (`4` requisitos vigentes).

## Propósito

Gobernar el caso compartido sobre `Agrupador` de naturaleza `Compartido`: cálculo en vivo del coste común, reparto mixto determinista al céntimo (con `Importe asignado` y `Resto por asignar`), recálculo tras devoluciones comerciales, ajuste del acuerdo de reparto y cierre/reapertura en cascada. La liquidación económica, las obligaciones estables `(Agrupador, Participante)`, las coberturas y los saldos individuales quedan delegados íntegramente en `DEU · Compartida`.

## Entidades y conceptos del dominio

- **Caso compartido:** realidad funcional articulada sobre un `Agrupador` `Compartido` (`GAS-CMP-001`, `MOV-017`).
- **Acuerdo global de reparto:** acuerdo único por `Agrupador` sobre los participantes económicos y sus parámetros de reparto (`GAS-CMP-001`, `GAS-CMP-004`).
- **Coste común:** magnitud agregada en vivo del caso compartido (`GAS-CMP-001`, `GAS-CMP-003`).
- **Importe asignado y Resto por asignar:** magnitudes vivas de presentación del reparto (`GAS-CMP-001`).
- **Descuadre temporal («Reparto pendiente de ajustar»):** estado de incoherencia del acuerdo de reparto (`GAS-CMP-001`, `GAS-CMP-002`, `GAS-CMP-003`).

## Capacidades

> Resumen de capacidades del subdominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/gastos-compartidos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `SharedExpenses.AllocateShares` | Calcular coste común y reparto | Calcular en vivo coste común, cuotas, `Importe asignado`, `Resto por asignar`, recálculo tras devoluciones comerciales y coherencia del acuerdo | `GAS-CMP-001`, `GAS-CMP-003` |
| `SharedExpenses.AdjustAgreement` | Ajustar acuerdo de reparto | Gestionar participantes económicos y parámetros del acuerdo con recálculo en vivo mientras el caso esté abierto | `GAS-CMP-004` |
| `SharedExpenses.CloseAndReopenCase` | Cerrar y reabrir caso | Ejecutar el cierre operativo en cascada sobre `DEU · Compartida` y la reapertura explícita del caso compartido | `GAS-CMP-002` |

### `SharedExpenses.AllocateShares`

- **ID semántico estable y propósito:** `SharedExpenses.AllocateShares` — Calcular en vivo el `Coste común`, el reparto mixto determinista al céntimo, `Importe asignado`, `Resto por asignar`, el recálculo tras devoluciones comerciales y la señal de descuadre temporal (`GAS-CMP-001`, `GAS-CMP-003`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y, opcionalmente, una fecha de corte `D`; devuelve el coste común —incluyendo las compras reales pagadas por participantes que todavía no tengan cuota asignada en el acuerdo (`GAS-CMP-001`, `DEU-003`, `DEU-007`)—, las cuotas por participante económico, `Importe asignado`, `Resto por asignar` (o `No disponible`) y el estado de coherencia del acuerdo (`GAS-CMP-001`, `GAS-CMP-003`).
- **Validaciones locales:** Criterios de reparto mixto determinista y coherencia del acuerdo (`GAS-CMP-001`), y reglas de recálculo ante devoluciones comerciales (`GAS-CMP-003`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `MOV-018`) mediante `Movements.Query` para comprobar la naturaleza `Compartido` del `Agrupador`, hechos en estado `Activo` e identidades de `Participante`; **Gastos** (`GAS`, `GAS-001`..`GAS-003`) para las reglas aplicables a compras propias, compras de terceros y devoluciones comerciales consultadas vía `Movements.Query`; **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) mediante `Classification.GetHierarchy` y **Planificación** (`PLA`, `PLA-001`) mediante `Planning.GetBudgetItem` para la estructura del `Agrupador`; **Cuentas** (`CUE`, `CUE-010`) para la calificación explícita `No disponible`. *(Las compras reales pagadas por participantes sin cuota asignada en el acuerdo generan la creación y sincronización automática de su obligación en `DEU · Compartida` desde la operación de registro en `MOV`/`DEU`, `DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-004`.)* *Invocada por:* `SharedExpenses.AdjustAgreement` y `SharedExpenses.CloseAndReopenCase` (reutilización interna), **Movimientos** (`MOV`, `MOV-017`), **Préstamos y Deudas** (`DEU`, `DEU-007`, `DEU-009`, `GAS-CMP-003`, `Debts.PositionsAtDate`) e **Informes** (`INF`, `INF-002`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `GAS-CMP-001`, `GAS-CMP-003`.

### `SharedExpenses.AdjustAgreement`

- **ID semántico estable y propósito:** `SharedExpenses.AdjustAgreement` — Editar el acuerdo global de reparto mientras el `Agrupador` `Compartido` esté abierto o reabierto, desencadenando recálculo automático en vivo (`GAS-CMP-004`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y las modificaciones del acuerdo; devuelve el acuerdo actualizado y su reparto recalculado en vivo, o rechazo íntegro (`GAS-CMP-004`).
- **Validaciones locales:** Validez de parámetros del acuerdo e independencia frente a movimientos de liquidación (`GAS-CMP-004`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`, `MOV-018`) mediante `Movements.Query` para comprobar externamente el estado `Abierto` del `Agrupador` `Compartido` (`MOV-017`) y la verificación de movimientos históricos (`Activo` y `Anulado`), y mediante `Movements.ManageParticipants` para la asociación de `Participante`s (`GAS-CMP-004`); **Préstamos y Deudas** (`DEU`, `DEU-001`, `DEU-003`, `DEU-007`..`DEU-009`) mediante `Debts.GetObligation` para la protección histórica de hijos incluidos hechos `Activo` y `Anulado` (`DEU-008`, `GAS-CMP-004`) y `Debts.ManageObligation` para la creación y sincronización automática de obligaciones hijas únicas —incluidas las ya originadas por compras reales de participantes que todavía no tenían cuota asignada en el acuerdo (`DEU-003`, `DEU-007`, `GAS-CMP-001`, `GAS-CMP-004`)—. *(Fuera de `CIC-011` y `CIC-022`.)* *Reutilización interna:* `SharedExpenses.AllocateShares` (`GAS-CMP-001`, `GAS-CMP-003`).
- **Requisitos asociados:** `GAS-CMP-004`.

### `SharedExpenses.CloseAndReopenCase`

- **ID semántico estable y propósito:** `SharedExpenses.CloseAndReopenCase` — Ejecutar el cierre operativo en cascada del caso compartido sobre `DEU · Compartida` y gestionar su reapertura explícita (`GAS-CMP-002`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y la acción (`Cerrar` o `Reabrir`); devuelve el estado operativo actualizado en cascada o rechazo íntegro (`GAS-CMP-002`).
- **Validaciones locales:** Reglas de coherencia del caso compartido y alcance operativo en estado cerrado conforme a `GAS-CMP-002`.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`) mediante `Movements.Query` para comprobar externamente la elegibilidad de transición del estado operativo del `Agrupador` `Compartido` (`MOV-017`); **Préstamos y Deudas** (`DEU`, `DEU-001`, `DEU-004`, `DEU-009`, `DEU-012`) mediante `Debts.ManageObligation` para la cascada sobre `DEU · Compartida` y las operaciones admitidas con caso cerrado. *Reutilización interna:* `SharedExpenses.AllocateShares` (`GAS-CMP-001`, `GAS-CMP-003`).
- **Requisitos asociados:** `GAS-CMP-002`.

## Propiedad de cálculos

- **Coste común, reparto mixto determinista al céntimo, `Importe asignado` y `Resto por asignar`:** `SharedExpenses.AllocateShares` (`GAS-CMP-001`, `GAS-CMP-003`, `GAS-CMP-004`).
- **No calcula coberturas netas, importes a cobrar/devolver, excesos ni situaciones derivadas:** delegado en `Debts.PositionsAtDate` (`DEU · Compartida`, `DEU-007`, `DEU-009`).
- **No calcula el gasto neto propio:** `Expenses.NetByClassification` (`GAS-002`).
- **No gestiona la identidad ni las asociaciones base de `Participante`:** `MOV` (`MOV-018`).

## Relaciones con otros dominios

- **Gastos (`GAS`):** dominio propietario del que depende `GAS-CMP`; aporta compras propias, compras de terceros y devoluciones comerciales (`GAS-001`, `GAS-003`), y posee el gasto neto propio (`GAS-002`).
- **Movimientos (`MOV`):** aporta el `Agrupador` `Compartido` y el maestro auxiliar de `Participante`s con identidad estable (`MOV-013`, `MOV-017`, `MOV-018`).
- **Préstamos y Deudas (`DEU`):** consume `Coste común(D)`, `Cuota(D)` y el reparto recalculado en vivo desde `SharedExpenses.AllocateShares`, y recibe la delegación íntegra de la liquidación del caso compartido en `DEU · Compartida`, incluida la creación y sincronización automática de obligaciones compartidas ante compras reales pagadas por participantes sin cuota asignada en el acuerdo (`DEU-001`, `DEU-003`, `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012`, `GAS-CMP-001`, `GAS-CMP-003`, `GAS-CMP-004`).
- **Cuentas (`CUE`):** calificación explícita `No disponible` ante descuadre temporal y no alteración de posiciones propias por compras o devoluciones de terceros (`CUE-006`, `CUE-010`).
- **Clasificación (`CLA`) y Planificación (`PLA`):** clasificación obligatoria, `Detalle` condicionado (`Classification.GetHierarchy`) y `Partida` opcional (`Planning.GetBudgetItem`) del `Agrupador` `Compartido`, excluyendo `Partida`s asociadas a `Deuda` `Externa` (`CLA-001`, `CLA-007`, `PLA-001`, `DEU-004`).
- **Ciclos (`CIC`):** los ajustes del acuerdo no constituyen excepción a `CIC-022` ni marcan por sí mismos ciclos validados como `Pendiente de revisión` (`CIC-011`).
- **Informes (`INF`):** consume el estado del caso compartido, coste común y reparto sin duplicar cálculos (`INF-002`, `INF-009`).

## Invariantes (por referencia)

- Caso compartido, coste común, reparto mixto determinista al céntimo, `Importe asignado`, `Resto por asignar` informativo y descuadre temporal: `GAS-CMP-001`.
- Cierre en cascada, operaciones permitidas en estado cerrado y reapertura explícita: `GAS-CMP-002`.
- Devoluciones comerciales, preservación de importes fijos y reactivación de pendientes tras cierre: `GAS-CMP-003`.
- Ajuste del acuerdo, recálculo automático en vivo y protección del histórico: `GAS-CMP-004`.
