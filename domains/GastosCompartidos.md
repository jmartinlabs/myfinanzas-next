# Subdominio: Gastos compartidos

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Dependencia:** Subdominio único vigente dependiente de [Gastos](Gastos.md) (`GAS`).
**Requisitos cubiertos:** `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007` (`4` requisitos vigentes).

## Propósito

Gobernar el caso compartido sobre `Agrupador` de naturaleza `Compartido`: cálculo en vivo del coste común, reparto mixto determinista al céntimo (con `Importe asignado` y `Resto por asignar`), recálculo tras devoluciones comerciales, ajuste del acuerdo de reparto y cierre/reapertura en cascada. La liquidación económica, las obligaciones estables `(Agrupador, Participante)`, las coberturas y los saldos individuales quedan delegados íntegramente en `DEU · Compartida`.

## Entidades y conceptos del dominio

- **Caso compartido:** realidad funcional articulada sobre un `Agrupador` `Compartido` (`GAS-CMP-001`, `MOV-017`).
- **Acuerdo global de reparto:** acuerdo único por `Agrupador` sobre los participantes económicos y sus parámetros de reparto (`GAS-CMP-001`, `GAS-CMP-007`).
- **Coste común:** magnitud agregada en vivo del caso compartido (`GAS-CMP-001`, `GAS-CMP-005`).
- **Importe asignado y Resto por asignar:** magnitudes vivas de presentación del reparto (`GAS-CMP-001`).
- **Descuadre temporal («Reparto pendiente de ajustar»):** estado de incoherencia del acuerdo de reparto (`GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`).

## Capacidades

> Resumen de capacidades del subdominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/gastos-compartidos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `SharedExpenses.AllocateShares` | Calcular coste común y reparto | Calcular en vivo coste común, cuotas, `Importe asignado`, `Resto por asignar`, recálculo tras devoluciones comerciales y coherencia del acuerdo | `GAS-CMP-001`, `GAS-CMP-005` |
| `SharedExpenses.AdjustAgreement` | Ajustar acuerdo de reparto | Gestionar participantes económicos y parámetros del acuerdo con recálculo en vivo mientras el caso esté abierto | `GAS-CMP-007` |
| `SharedExpenses.CloseAndReopenCase` | Cerrar y reabrir caso | Ejecutar el cierre operativo en cascada sobre `DEU · Compartida` y la reapertura explícita del caso compartido | `GAS-CMP-004` |

### `SharedExpenses.AllocateShares`

- **ID semántico estable y propósito:** `SharedExpenses.AllocateShares` — Calcular en vivo el `Coste común`, el reparto mixto determinista al céntimo, `Importe asignado`, `Resto por asignar`, el recálculo tras devoluciones comerciales y la señal de descuadre temporal (`GAS-CMP-001`, `GAS-CMP-005`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y, opcionalmente, una fecha de corte `D`; devuelve el coste común, las cuotas por participante económico, `Importe asignado`, `Resto por asignar` (o `No disponible`) y el estado de coherencia del acuerdo (`GAS-CMP-001`, `GAS-CMP-005`).
- **Validaciones locales:** Naturaleza `Compartido` del caso, criterios de reparto mixto determinista y coherencia del acuerdo (`GAS-CMP-001`), y reglas de recálculo ante devoluciones comerciales (`GAS-CMP-005`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `MOV-018`) para el `Agrupador` `Compartido`, hechos en estado `Activo` e identidades de `Participante`; **Gastos** (`GAS`, `GAS-001`..`GAS-003`) para compras propias, compras de terceros y devoluciones comerciales; **Préstamos y Deudas** (`DEU`, `DEU-007`, `DEU-009`) para el reflejo en cobertura neta y eventual reactivación de pendientes tras devoluciones comerciales (`GAS-CMP-005`); **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) y **Planificación** (`PLA`, `PLA-001`) para la estructura del `Agrupador`; **Cuentas** (`CUE`, `CUE-010`) para la calificación explícita `No disponible`. *Invocada por:* `SharedExpenses.AdjustAgreement` y `SharedExpenses.CloseAndReopenCase` (reutilización interna), y **Préstamos y Deudas** (`DEU`, `DEU-007`) para obtener `Coste común(D)` y `Cuota(D)`.
- **Requisitos asociados:** `GAS-CMP-001`, `GAS-CMP-005`.

### `SharedExpenses.AdjustAgreement`

- **ID semántico estable y propósito:** `SharedExpenses.AdjustAgreement` — Editar el acuerdo global de reparto mientras el `Agrupador` `Compartido` esté abierto o reabierto, desencadenando recálculo automático en vivo (`GAS-CMP-007`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y las modificaciones del acuerdo; devuelve el acuerdo actualizado y su reparto recalculado en vivo, o rechazo íntegro (`GAS-CMP-007`).
- **Validaciones locales:** Elegibilidad de estado abierto del caso, validez de parámetros del acuerdo e independencia frente a movimientos de liquidación (`GAS-CMP-007`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`, `MOV-018`) para la asociación y verificación de actividad histórica de `Participante`s (`GAS-CMP-007`); **Préstamos y Deudas** (`DEU`, `DEU-001`, `DEU-003`, `DEU-007`..`DEU-009`) para la sincronización de obligaciones hijas únicas y la comprobación de actividad histórica de participantes (`GAS-CMP-007`). *(Fuera de `CIC-011` y `CIC-022`.)* *Reutilización interna:* `SharedExpenses.AllocateShares` (`GAS-CMP-001`, `GAS-CMP-005`).
- **Requisitos asociados:** `GAS-CMP-007`.

### `SharedExpenses.CloseAndReopenCase`

- **ID semántico estable y propósito:** `SharedExpenses.CloseAndReopenCase` — Ejecutar el cierre operativo en cascada del caso compartido sobre `DEU · Compartida` y gestionar su reapertura explícita (`GAS-CMP-004`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y la acción (`Cerrar` o `Reabrir`); devuelve el estado operativo actualizado en cascada o rechazo íntegro (`GAS-CMP-004`).
- **Validaciones locales:** Elegibilidad de cierre y reapertura y alcance operativo en estado cerrado conforme a `GAS-CMP-004`.
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`) para el estado operativo del `Agrupador` `Compartido`; **Préstamos y Deudas** (`DEU`, `DEU-001`, `DEU-004`, `DEU-009`, `DEU-012`) para la cascada sobre `DEU · Compartida` y las operaciones admitidas con caso cerrado. *Reutilización interna:* `SharedExpenses.AllocateShares` (`GAS-CMP-001`, `GAS-CMP-005`).
- **Requisitos asociados:** `GAS-CMP-004`.

## Propiedad de cálculos

- **Coste común, reparto mixto determinista al céntimo, `Importe asignado` y `Resto por asignar`:** `SharedExpenses.AllocateShares` (`GAS-CMP-001`, `GAS-CMP-005`, `GAS-CMP-007`).
- **No calcula coberturas netas, importes a cobrar/devolver, excesos ni situaciones derivadas:** delegado en `Debts.PositionsAtDate` (`DEU · Compartida`, `DEU-007`, `DEU-009`).
- **No calcula el gasto neto propio:** `Expenses.NetByClassification` (`GAS-002`).
- **No gestiona la identidad ni las asociaciones base de `Participante`:** `MOV` (`MOV-018`).

## Relaciones con otros dominios

- **Gastos (`GAS`):** dominio propietario del que depende `GAS-CMP`; aporta compras propias, compras de terceros y devoluciones comerciales (`GAS-001`, `GAS-003`), y posee el gasto neto propio (`GAS-002`).
- **Movimientos (`MOV`):** aporta el `Agrupador` `Compartido` y el maestro auxiliar de `Participante`s con identidad estable (`MOV-013`, `MOV-017`, `MOV-018`).
- **Préstamos y Deudas (`DEU`):** recibe la delegación íntegra de la liquidación del caso compartido en `DEU · Compartida` (obligación hija única estable por `(Agrupador, Participante)` sin cuota del propietario, `Aportación a gasto`, `Reembolso a participante`, coberturas, pendientes/excesos y situaciones derivadas) (`DEU-001`, `DEU-003`, `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012`).
- **Cuentas (`CUE`):** calificación explícita `No disponible` ante descuadre temporal y no alteración de posiciones propias por compras o devoluciones de terceros (`CUE-006`, `CUE-010`).
- **Clasificación (`CLA`) y Planificación (`PLA`):** clasificación obligatoria, `Detalle` condicionado y `Partida` opcional del `Agrupador` `Compartido`, excluyendo `Partida`s asociadas a `Deuda` `Externa` (`CLA-001`, `CLA-007`, `PLA-001`, `DEU-004`).
- **Ciclos (`CIC`):** los ajustes del acuerdo no constituyen excepción a `CIC-022` ni marcan por sí mismos ciclos validados como `Pendiente de revisión` (`CIC-011`).
- **Informes (`INF`):** consume el estado del caso compartido, coste común y reparto sin duplicar cálculos (`INF-002`, `INF-010`).

## Invariantes (por referencia)

- Caso compartido, coste común, reparto mixto determinista al céntimo, `Importe asignado`, `Resto por asignar` informativo y descuadre temporal: `GAS-CMP-001`.
- Cierre en cascada, operaciones permitidas en estado cerrado y reapertura explícita: `GAS-CMP-004`.
- Devoluciones comerciales, preservación de importes fijos y reactivación de pendientes tras cierre: `GAS-CMP-005`.
- Ajuste del acuerdo, recálculo automático en vivo y protección del histórico: `GAS-CMP-007`.
