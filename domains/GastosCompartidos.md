# Subdominio: Gastos compartidos

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Dependencia:** Subdominio único vigente dependiente de [Gastos](Gastos.md) (`GAS`).
**Requisitos cubiertos:** `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007` (`4` requisitos vigentes).

## Propósito

Gobernar el caso compartido sobre `Agrupador` de naturaleza `Compartido`: cálculo en vivo del coste común, reparto mixto determinista al céntimo (con presentación de `Importe asignado` y `Resto por asignar`), tratamiento de devoluciones comerciales, ajuste del acuerdo de reparto y cierre/reapertura en cascada. La liquidación económica, las obligaciones estables `(Agrupador, Participante)`, las coberturas y los saldos individuales quedan delegados íntegramente en `DEU · Compartida`.

## Entidades y conceptos del dominio

- **Caso compartido:** realidad funcional articulada sobre un `Agrupador` de naturaleza `Compartido` inmutable desde el alta, sin importe ni efecto financiero propio (`GAS-CMP-001`, `MOV-017`).
- **Acuerdo global de reparto:** único acuerdo por `Agrupador` que asigna a los participantes económicos (incluido el propietario) un importe fijo o partes ponderadas (`GAS-CMP-001`, `GAS-CMP-007`).
- **Coste común:** agregado neto en vivo de compras propias y de terceros menos devoluciones comerciales vinculadas al caso (`GAS-CMP-001`, `GAS-CMP-005`).
- **Importe asignado y Resto por asignar:** magnitudes vivas de presentación del reparto (informativo el `Resto por asignar`, sin constituir deuda ni obligación en `DEU`) (`GAS-CMP-001`).
- **Descuadre temporal («Reparto pendiente de ajustar»):** estado de incoherencia del acuerdo cuando la suma de importes fijos supera el coste común (`GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`).

## Capacidades

> Resumen de capacidades del subdominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/gastos-compartidos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `SharedExpenses.AllocateShares` | Calcular coste común y reparto | Calcular en vivo coste común, cuotas deterministas al céntimo, `Importe asignado`, `Resto por asignar` y coherencia del acuerdo | `GAS-CMP-001` |
| `SharedExpenses.ApplyCommercialReturn` | Aplicar devolución comercial | Evaluar el efecto de una `Devolución de gasto` comercial en el coste común, cuotas ponderadas y estado de coherencia del caso | `GAS-CMP-005` |
| `SharedExpenses.AdjustAgreement` | Ajustar acuerdo de reparto | Gestionar participantes económicos y parámetros del acuerdo con recálculo automático en vivo mientras el caso esté abierto | `GAS-CMP-007` |
| `SharedExpenses.CloseAndReopenCase` | Cerrar y reabrir caso | Ejecutar el cierre operativo en cascada sobre `DEU · Compartida` y permitir la reapertura explícita del caso compartido | `GAS-CMP-004` |

### `SharedExpenses.AllocateShares`

- **ID semántico estable y propósito:** `SharedExpenses.AllocateShares` — Calcular en vivo el `Coste común`, el reparto mixto determinista al céntimo (incluyendo al propietario), `Importe asignado`, `Resto por asignar` y la señal de descuadre temporal (`GAS-CMP-001`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y, opcionalmente, una fecha de corte `D` (para evaluación coherente sobre reglas vigentes sin versionado histórico); devuelve coste común, cuotas por participante económico, `Importe asignado`, `Resto por asignar` (o `No disponible` ante descuadre) y estado de coherencia del acuerdo (`GAS-CMP-001`).
- **Validaciones locales:** Naturaleza `Compartido` del caso, incompatibilidad de importes o cuotas negativas, determinismo y reconciliación exacta al céntimo, carácter exclusivamente informativo del `Resto por asignar`, cuota provisional de participantes aún sin asignación y detección de «Reparto pendiente de ajustar» (`GAS-CMP-001`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `MOV-018`) para el `Agrupador` `Compartido`, hechos en estado `Activo` e identidades estables de `Participante`; **Gastos** (`GAS`, `GAS-001`, `GAS-003`) para compras propias, compras de terceros y devoluciones comerciales; **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) y **Planificación** (`PLA`, `PLA-001`) para la estructura clasificatoria y de `Partida` del `Agrupador`; **Cuentas** (`CUE`, `CUE-010`) para la calificación explícita `No disponible`. *Invocada por:* `SharedExpenses.ApplyCommercialReturn`, `SharedExpenses.AdjustAgreement` y `SharedExpenses.CloseAndReopenCase` (reutilización interna), y **Préstamos y Deudas** (`DEU`, `DEU-007`) para obtener `Coste común(D)` y `Cuota(D)`.
- **Requisitos asociados:** `GAS-CMP-001`.

### `SharedExpenses.ApplyCommercialReturn`

- **ID semántico estable y propósito:** `SharedExpenses.ApplyCommercialReturn` — Evaluar y reflejar en vivo una `Devolución de gasto` comercial (`GAS-003`) dentro del caso compartido, preservando importes fijos, recalculando cuotas ponderadas y detectando posibles descuadres incluso con el caso cerrado (`GAS-CMP-005`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y la devolución comercial `Activo` vinculada; devuelve el estado actualizado del reparto en vivo —incluida la advertencia «Reparto pendiente de ajustar» si procede— sin alterar liquidaciones previas ni gasto neto propio cuando sea compra de tercero (`GAS-CMP-005`).
- **Validaciones locales:** Preservación de importes fijos, no aplicación de reparto proporcional por compra individual, no bloqueo del hecho real ante descuadre temporal y exigencia de reapertura cuando un caso cerrado requiera ajuste manual (`GAS-CMP-005`).
- **Dependencias de otros dominios:** **Gastos** (`GAS`, `GAS-002`, `GAS-003`) para la devolución vinculada y la exclusión del gasto neto propio en compras de terceros; **Préstamos y Deudas** (`DEU`, `DEU-007`, `DEU-009`) para el reflejo en cobertura neta y eventual reactivación de pendientes en `DEU · Compartida`. *Reutilización interna:* `SharedExpenses.AllocateShares` recalcula en vivo coste común, cuotas, `Importe asignado`, `Resto por asignar` y coherencia del acuerdo (`GAS-CMP-001`).
- **Requisitos asociados:** `GAS-CMP-005`.

### `SharedExpenses.AdjustAgreement`

- **ID semántico estable y propósito:** `SharedExpenses.AdjustAgreement` — Permitir la edición del acuerdo global de reparto (alta de participantes económicos, cambio de pesos o importes fijos, retirada sin histórico o fijación de cuota a cero con histórico) mientras el `Agrupador` `Compartido` esté abierto o reabierto, desencadenando recálculo automático en vivo (`GAS-CMP-007`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y las modificaciones sobre el acuerdo de reparto; devuelve el acuerdo actualizado y su reparto recalculado en vivo, o rechazo íntegro si el caso está cerrado o incumple las restricciones aplicables (`GAS-CMP-007`).
- **Validaciones locales:** Exigencia de estado abierto del caso, admisión de parámetros válidos, preservación del histórico (prohibición de eliminar participantes con actividad histórica, permitiendo únicamente cuota cero) e independencia del acuerdo frente a movimientos de liquidación (`GAS-CMP-007`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`, `MOV-018`) para la asociación y verificación de actividad histórica de `Participante`s; **Préstamos y Deudas** (`DEU`, `DEU-001`, `DEU-003`, `DEU-007`..`DEU-009`) para la sincronización de obligaciones hijas únicas y la protección frente a borrado con actividad histórica. *(Conforme a `GAS-CMP-007`, ajustar el acuerdo no constituye excepción a `CIC-022` ni dispara `Cycles.MarkPending`, `CIC-011`.)* *Reutilización interna:* `SharedExpenses.AllocateShares` recalcula en vivo el reparto actualizado (`GAS-CMP-001`).
- **Requisitos asociados:** `GAS-CMP-007`.

### `SharedExpenses.CloseAndReopenCase`

- **ID semántico estable y propósito:** `SharedExpenses.CloseAndReopenCase` — Ejecutar el cierre operativo en cascada del caso compartido sobre `DEU · Compartida` (sin liquidar obligaciones pendientes) y gestionar su reapertura explícita (`GAS-CMP-004`).
- **Entradas y resultado:** Recibe el identificador del `Agrupador` `Compartido` y la acción (`Cerrar` o `Reabrir`); devuelve el estado operativo actualizado en cascada o rechazo íntegro ante descuadre temporal en el cierre (`GAS-CMP-004`).
- **Validaciones locales:** Elegibilidad de cierre y reapertura, bloqueo del cierre ante acuerdo incoherente, preservación de operaciones admitidas en estado cerrado (`Aportación a gasto`, `Reembolso a participante` y `Devolución de gasto` comercial) y bloqueo de nuevas compras y ajustes de reparto mientras permanezca cerrado (`GAS-CMP-004`).
- **Dependencias de otros dominios:** **Movimientos** (`MOV`, `MOV-017`) para el estado operativo del `Agrupador` `Compartido` (y la referencia de reapertura aplicable a `Agrupador`es `Normal`es); **Préstamos y Deudas** (`DEU`, `DEU-001`, `DEU-004`, `DEU-009`, `DEU-012`) para la cascada sobre el padre e hijos de `DEU · Compartida` sin extinguir pendientes y las operaciones de liquidación permitidas con caso cerrado. *Reutilización interna:* `SharedExpenses.AllocateShares` verifica la coherencia del acuerdo antes de autorizar el cierre (`GAS-CMP-001`).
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
