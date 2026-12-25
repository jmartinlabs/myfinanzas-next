# Dominio: Informes

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Requisitos cubiertos:** `INF-001`..`INF-005`, `INF-007`..`INF-014` (`13` requisitos vigentes).

## Propósito

Componer en vivo los informes, vistas, consultas dinámicas y métricas agregadas propias de seguimiento financiero del producto —resúmenes de ciclo y periodo por año financiado, flujo de caja en doble perímetro, meses de cobertura del colchón financiero, resumen de posiciones, vista transversal de pendientes, seguimiento de Comida y seguimiento de Inversiones— reutilizando exclusivamente los cálculos propietarios de los demás dominios sin duplicar reglas ni persistir instantáneas (`INF-003`, `INF-010`).

## Entidades y conceptos del dominio

- **Informe de ciclo o periodo:** composición calculada en vivo sobre hechos `Activo`s sin instantáneas persistidas ni estado de validación propio (`INF-003`).
- **Cobertura simplificada:** distinción entre ausencia de ciclos, cobertura `Parcial`, `No disponible`, `No aplicable` y cero real acreditado (`INF-001`, `CUE-010`).
- **Ejes y magnitudes diferenciadas:** separación semántica entre `GRE registrado`, `histórico conocido`, `Ejecutado`, `coste común del evento`, `recursos presupuestarios de Comida` y `flujo de caja`, y entre flujos aditivos y saldos/posiciones no aditivos (`INF-002`, `INF-004`).
- **Año financiado:** agrupación de ciclos íntegros por `Mes financiado`, reservando el año natural únicamente para excepciones propias como el seguimiento fiscal de Nómina (`INF-005`, `CIC-015`, `NOM-009`).
- **Flujo de caja:** variación neta de efectivo en doble perímetro (`global` frente a `Exterior` y por `Cuenta` `Efectivo`), diferenciada de `GRE` neto y resultado económico (`INF-012`).
- **Meses de cobertura:** indicador de colchón financiero limitado exclusivamente a la situación actual (`INF-011`).
- **Resumen de posiciones:** perspectivas actuales no acumulables sobre cuentas ordinarias `Activa`s (`INF-013`).
- **Vista transversal de pendientes:** agrupación viva en exactamente cuatro bloques funcionales sin almacenamiento derivado (`INF-009`).
- **Consulta dinámica:** combinación en vivo de filtros, periodos y agrupaciones compatibles bajo las reglas de semántica, cobertura y no duplicidad del catálogo (`INF-014`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/informes.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Reports.CycleAndPeriodSummary` | Consultar resumen de ciclo y periodo | Composición en vivo de magnitudes compatibles por ciclo, periodo o año financiado con cobertura simplificada | `INF-001`..`INF-005`, `INF-010` |
| `Reports.CashFlow` | Consultar flujo de caja | Cálculo en vivo de la variación neta de efectivo en perímetro global y por `Cuenta` `Efectivo` | `INF-001`..`INF-005`, `INF-010`, `INF-012` |
| `Reports.CoverageMonths` | Calcular meses de cobertura | Indicador vivo del colchón financiero en la situación actual a partir de `CUE` y `PLA` | `INF-010`, `INF-011` |
| `Reports.PositionsSummary` | Consultar resumen de posiciones | Perspectivas actuales en vivo de cuentas ordinarias `Activa`s sin doble cómputo | `INF-003`, `INF-004`, `INF-010`, `INF-013` |
| `Reports.PendingOverview` | Consultar vista transversal de pendientes | Reunión en vivo de los cuatro bloques de elementos pendientes sin persistencia derivada | `INF-003`, `INF-009`, `INF-010` |
| `Reports.FoodTrackingView` | Consultar seguimiento de Comida | Integración viva del ciclo sobre la `Cuenta` de Comida reutilizando `PLA`, `CUE`, `CIC` y `DEU` | `INF-003`, `INF-007`, `INF-010` |
| `Reports.InvestmentsView` | Consultar seguimiento de Inversiones | Integración viva por fecha de carteras, posiciones, métricas y accesos contextuales de `INV` | `INF-003`, `INF-008`, `INF-010` |
| `Reports.DynamicQuery` | Ejecutar consulta dinámica | Composición en vivo de filtros, periodos y agrupaciones compatibles sobre dimensiones vigentes | `INF-001`..`INF-005`, `INF-010`, `INF-014` |

### `Reports.CycleAndPeriodSummary`

- **ID semántico estable y propósito:** `Reports.CycleAndPeriodSummary` — Componer en vivo el resumen financiero de un ciclo o periodo agregado (incluido el año financiado), separando magnitudes incompatibles, respetando aditividad de flujos y no aditividad de posiciones, y declarando explícitamente la cobertura (`INF-001`..`INF-005`, `INF-010`).
- **Entradas y resultado:** Recibe el ámbito temporal (ciclo o periodo por año financiado / rango consultado) y las vistas solicitadas; devuelve en vivo los agregados compatibles (gastos netos, ingresos, `Agrupador`es, amortizaciones extraordinarias, obligaciones `DEU` separadas por naturaleza, posiciones a corte, resultado económico y contraste con `flujo de caja`) junto con su calificación de cobertura o ausencia (`INF-001`..`INF-005`, `INF-010`).
- **Validaciones locales:** Compatibilidad de ejes y separación de magnitudes distintas (`INF-002`), cálculo en vivo sin instantáneas persistidas ni validación propia de periodos (`INF-003`), aditividad de flujos frente a no aditividad de saldos y posiciones (`INF-004`), agrupación por año financiado con excepción de año natural (`INF-005`), cobertura simplificada y distinción entre ausencia de ciclos, `Parcial`, `No disponible` y cero real (`INF-001`), y no duplicación de cálculos propietarios (`INF-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `CIC-020`, `Cycles.ResolveCycle`, `Cycles.CycleTimeline`) para frontera inicial, delimitación temporal, `Mes financiado` y línea temporal; **Cuentas** (`CUE`, `CUE-006`, `CUE-010`, `Accounts.GetPosition`, `Accounts.GetLiquidity`) para posiciones a fecha de corte y `Liquidez`; **Movimientos** (`MOV`, `MOV-013`, `MOV-017`) para hechos en estado `Activo` y eje de `Agrupador`es; **Gastos** (`GAS`, `GAS-002`) para gasto neto propio; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`) para `coste común` y reparto; **Ingresos** (`ING`, `ING-001`) para agregación por `Subtipo`; **Inversiones** (`INV`, `INV-003`, `INV-006`) para valoraciones y completitud; **Préstamos y Deudas** (`DEU`, `DEU-006`, `DEU-010`) para amortizaciones extraordinarias y bloques separados por naturaleza; **Clasificación** (`CLA`, `CLA-001`, `CLA-007`) para jerarquía `Categoría` → `Subcategoría` → `Detalle`; **Planificación** (`PLA`, `PLA-004`, `PLA-006`, `PLA-011`, `PLA-012`) para referencias presupuestarias; **Nómina** (`NOM`, `NOM-008`, `NOM-009`) para magnitudes salariales y seguimiento fiscal en año natural. *Reutilización interna:* `Reports.CashFlow` provee el `flujo de caja` para su contraste con `GRE registrado` y resultado económico (`INF-002`, `INF-012`).
- **Requisitos asociados:** `INF-001`..`INF-005`, `INF-010`.

### `Reports.CashFlow`

- **ID semántico estable y propósito:** `Reports.CashFlow` — Calcular en vivo la variación neta de efectivo (`flujo de caja`) en el perímetro global (`Efectivo` frente a `Exterior`) y en el perímetro por `Cuenta` `Efectivo`, diferenciándola de `GRE` neto y resultado económico (`INF-001`..`INF-005`, `INF-010`, `INF-012`).
- **Entradas y resultado:** Recibe el periodo consultado (ciclo o rango/año financiado) y el perímetro solicitado (global o una `Cuenta` de `Efectivo` concreta); devuelve en vivo la variación neta de efectivo del periodo con su calificación de cobertura o ausencia y, cuando proceda, el contraste con `GRE` neto y resultado económico (`INF-001`..`INF-005`, `INF-012`).
- **Validaciones locales:** Delimitación del perímetro global frente al perímetro por `Cuenta`, exclusión de elementos no computables en el flujo (`INF-002`, `INF-012`), cálculo en vivo sin instantáneas (`INF-003`), aditividad en el periodo (`INF-004`), año financiado y cobertura simplificada (`INF-001`, `INF-005`), y separación semántica respecto a `GRE` neto y resultado económico (`INF-002`, `INF-012`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `Cycles.ResolveCycle`) para inicio del seguimiento, imputación por fecha civil real y `Mes financiado`; **Cuentas** (`CUE`, `CUE-002`, `CUE-003`, `CUE-008`, `Accounts.GetAccount`) para naturaleza `Efectivo`, contraparte `Exterior` y conservación histórica de cuentas inactivas; **Movimientos** (`MOV`, `MOV-006`, `MOV-013`, `MOV-017`) para hechos en estado `Activo` y exclusión de padres `Split`, `Agrupador`es y compras de terceros; **Transferencias** (`TRA`, `TRA-001`) para traslados internos; **Inversiones** (`INV`, `INV-001`) para flujos de `Inversión` y `Recuperación de inversión`; **Préstamos y Deudas** (`DEU`, `DEU-006`, `DEU-011`, `DEU-012`) para devoluciones internas/desde `Exterior`, aportaciones, reembolsos y amortizaciones extraordinarias; **Gastos** (`GAS`, `GAS-002`) e **Ingresos** (`ING`, `ING-001`) cuando se solicite el contraste con `GRE` neto y resultado económico (`INF-010`, `INF-012`).
- **Requisitos asociados:** `INF-001`..`INF-005`, `INF-010`, `INF-012`.

### `Reports.CoverageMonths`

- **ID semántico estable y propósito:** `Reports.CoverageMonths` — Calcular en vivo los `Meses de cobertura` del colchón financiero exclusivamente para la situación actual reutilizando `Liquidez` de `CUE` y el `Importe esencial mensual` del ciclo en curso de `PLA` (`INF-010`, `INF-011`).
- **Entradas y resultado:** Recibe la solicitud de cálculo de la situación actual (sin consultas históricas a fechas pasadas); devuelve el indicador `Meses de cobertura` o la declaración explícita `No disponible`, sin umbral objetivo configurable (`INF-011`).
- **Validaciones locales:** Restricción del alcance a la situación actual, tratamiento de datos faltantes, denominador cero, liquidez cero y signo negativo sin suelo en cero, y ausencia de parámetro de objetivo configurable (`INF-011`, `CUE-010`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-006`, `CUE-010`, `Accounts.GetLiquidity`) para la magnitud `Liquidez` vigente y su disponibilidad; **Ciclos** (`CIC`, `CIC-006`, `CIC-020`, `Cycles.ResolveCycle`) para identificar el ciclo abierto en curso; **Planificación** (`PLA`, `PLA-006`, `PLA-008`, `PLA-013`) para obtener el `Importe esencial mensual` de la planificación del ciclo en curso (excluyendo el borrador anticipado).
- **Requisitos asociados:** `INF-010`, `INF-011`.

### `Reports.PositionsSummary`

- **ID semántico estable y propósito:** `Reports.PositionsSummary` — Componer en vivo el resumen de posiciones financieras actuales de las cuentas ordinarias `Activa`s bajo perspectivas de agrupación no acumulables entre sí ni entre ciclos (`INF-003`, `INF-004`, `INF-010`, `INF-013`).
- **Entradas y resultado:** Recibe la perspectiva de agrupación solicitada (`Cuenta`, `Entidad`, `Naturaleza`, `Pocket`, `Finalidad` o atributo `Liquidez`); devuelve en vivo las posiciones agrupadas con sus estados de disponibilidad, completitud o `No aplicable`, sin sumar perspectivas al patrimonio total (`INF-003`, `INF-004`, `INF-013`).
- **Validaciones locales:** Cálculo en vivo sin instantáneas (`INF-003`), no aditividad de saldos y posiciones entre ciclos (`INF-004`), carácter no acumulable de las perspectivas respecto al patrimonio total, restricción de `Finalidad` a `Efectivo`, distinción entre atributo `Liquidez` y magnitud agregada homónima, e identificación explícita de cuentas sin `Entidad` (`INF-013`).
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-001`..`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`) para atributos, estado activo, exclusión de `Exterior`, posición en vivo y magnitud `Liquidez`; **Inversiones** (`INV`, `INV-003`, `INV-006`) para valoraciones y completitud de `Cartera de inversión` (integradas vía `Accounts.GetPosition` sin duplicar cálculo, `INF-010`).
- **Requisitos asociados:** `INF-003`, `INF-004`, `INF-010`, `INF-013`.

### `Reports.PendingOverview`

- **ID semántico estable y propósito:** `Reports.PendingOverview` — Reunir en vivo la vista transversal de elementos pendientes en exactamente cuatro bloques funcionales, sin almacenamiento adicional ni contadores persistidos (`INF-003`, `INF-009`, `INF-010`).
- **Entradas y resultado:** Recibe la solicitud de consulta transversal de pendientes; devuelve en vivo los cuatro bloques diferenciados (préstamos internos pendientes/caducados, obligaciones compartidas pendientes y repartos pendientes de ajustar, transferencias pendientes de ejecución y movimientos marcados `Pendiente de revisar`), preservando como `No disponible` cualquier elemento candidato con dato base ausente (`INF-009`, `CUE-010`).
- **Validaciones locales:** Delimitación estricta a los cuatro bloques autorizados (excluyendo `DEU · Externa`, conciliación bancaria y planificaciones en `Borrador`), no duplicidad de préstamos `Pendiente de desembolso` entre bloques, inclusión con `No disponible` ante ausencia de dato base, distinción entre bloque vacío real y `No disponible`, y ejecución en vivo sin persistencia derivada (`INF-003`, `INF-009`, `CUE-010`).
- **Dependencias de otros dominios:** **Préstamos y Deudas** (`DEU`, `DEU-007`, `DEU-009`, `DEU-010`, `DEU-012`) para situaciones derivadas de `DEU · Interna` y `DEU · Compartida`; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-005`) y **Movimientos** (`MOV`, `MOV-017`) para `Agrupador`es `Compartido`s con reparto pendiente de ajustar; **Movimientos** (`MOV`, `MOV-013`, `MOV-015`) para transferencias `Pendiente`s y marca `Pendiente de revisar`; **Planificación** (`PLA`, `PLA-008`, `PLA-009`) y **Gastos** (`GAS`, `GAS-005`) para identificar el origen de las transferencias pendientes y excluir borradores.
- **Requisitos asociados:** `INF-003`, `INF-009`, `INF-010`.

### `Reports.FoodTrackingView`

- **ID semántico estable y propósito:** `Reports.FoodTrackingView` — Componer en vivo la vista específica de seguimiento de Comida para un ciclo sobre una `Cuenta` ordinaria de `Efectivo`, reutilizando los indicadores de `PLA`, el saldo real de `CUE`, la línea temporal de `CIC`, la exposición de `DEU · Interna` y las operaciones de `MOV`/`DEU` (`INF-003`, `INF-007`, `INF-010`).
- **Entradas y resultado:** Recibe el identificador del ciclo y la `Cuenta` ordinaria de `Efectivo` de Comida; devuelve en vivo el saldo de apertura y cierre/corte separados de los recursos presupuestarios, la exposición viva de obligaciones `DEU · Interna`, el desglose presupuestario en el perímetro de caja de la `Cuenta`, el ritmo semanal, la previsión lineal de cierre y la evolución diaria real frente a proyección y límite, además del acceso contextual a movimientos y reposiciones (`INF-007`).
- **Validaciones locales:** Composición en vivo para un único ciclo sin maestro independiente ni almacenamiento paralelo, separación explícita entre saldo bancario real, recursos presupuestarios y exposición de `DEU · Interna`, delimitación estricta al perímetro de caja de la `Cuenta`, y no duplicación de fórmulas presupuestarias ni temporales (`INF-003`, `INF-007`, `INF-010`).
- **Dependencias de otros dominios:** **Planificación** (`PLA`, `PLA-009`, `PLA-010`, `PLA-012`) para recursos presupuestarios, financiación ordinaria neta, consumo propio en caja, ritmo semanal y previsión lineal de cierre; **Cuentas** (`CUE`, `CUE-001`, `CUE-003`, `CUE-006`, `CUE-010`, `Accounts.GetAccount`, `Accounts.GetPosition`) para elegibilidad de la `Cuenta`, apertura y saldo real al corte; **Ciclos** (`CIC`, `CIC-016`, `CIC-020`, `Cycles.CycleTimeline`) para la línea temporal y días transcurridos/duración; **Préstamos y Deudas** (`DEU`, `DEU-010`..`DEU-012`) para exposición viva y acceso contextual a reposiciones; **Movimientos** (`MOV`, `MOV-013`, `MOV-017`), **Gastos** (`GAS`, `GAS-002`), **Transferencias** (`TRA`, `TRA-001`) y **Clasificación** (`CLA`, `CLA-001`) para la consulta de movimientos del ciclo y contraste con el ámbito global.
- **Requisitos asociados:** `INF-003`, `INF-007`, `INF-010`.

### `Reports.InvestmentsView`

- **ID semántico estable y propósito:** `Reports.InvestmentsView` — Componer en vivo la consulta y seguimiento de Inversiones por fecha consultada reutilizando las posiciones, valoraciones, métricas y catálogo de `Activos` de `INV`, sin maestro paralelo ni almacenamiento propio (`INF-003`, `INF-008`, `INF-010`).
- **Entradas y resultado:** Recibe la fecha consultada y el ámbito opcional (`Cartera de inversión`, `Activo` o posición individual); devuelve en vivo las carteras, detalle por posición, agregaciones por `Cartera` y `Activo`, indicadores y completitud calculados por `INV`, evolución histórica en vivo y movimientos asociados, además del acceso contextual a operaciones de `INV` (`INF-008`).
- **Validaciones locales:** Ejecución en vivo sin maestro de instrumentos ni fotografías persistidas, preservación explícita de los estados `No aplicable`, `Sin informar`, `No disponible` y subtotales `Parcial`es provistos por `INV`, y no duplicación del registro de movimientos ni de la gestión del catálogo de `Activos` (`INF-003`, `INF-008`, `INF-010`).
- **Dependencias de otros dominios:** **Inversiones** (`INV`, `INV-001`..`INV-007`) para operaciones, existencia de posiciones, valoraciones manuales fechadas, capital neto aportado anterior, resultado económico, rentabilidad, agregaciones/completitud y acceso a sus operaciones; **Cuentas** (`CUE`, `CUE-003`, `CUE-010`, `Accounts.GetAccount`) para identificar las `Cartera de inversión`; **Movimientos** (`MOV`, `MOV-013`) para los movimientos asociados; **Ciclos** (`CIC`, `CIC-013`, `CIC-020`, `Cycles.ResolveCycle`) para inicio del seguimiento y referencia temporal actual.
- **Requisitos asociados:** `INF-003`, `INF-008`, `INF-010`.

### `Reports.DynamicQuery`

- **ID semántico estable y propósito:** `Reports.DynamicQuery` — Ejecutar en vivo consultas dinámicas combinando filtros, periodos y agrupaciones compatibles sobre hechos `Activo`s y dimensiones vigentes de los dominios, reutilizando sus cálculos propietarios (`INF-001`..`INF-005`, `INF-010`, `INF-014`).
- **Entradas y resultado:** Recibe filtros, ámbito temporal y ejes de agrupación solicitados; devuelve en vivo los agregados o vistas relacionales no aditivas compatibles con su calificación de cobertura o ausencia explícita, o rechazo íntegro ante combinaciones incompatibles (`INF-001`..`INF-005`, `INF-014`).
- **Validaciones locales:** Compatibilidad semántica y temporal de la combinación (separación de ejes y magnitudes incompatibles, no duplicación de hechos vinculados simultáneamente a `Split` y `Agrupador`, no aditividad de saldos/posiciones entre ciclos, respeto del año financiado frente a excepciones de año natural y carácter no aditivo de las vistas relacionales), preservación de ausencia, `Parcial`, `No disponible`, `No aplicable` y cero real, cálculo en vivo y exclusión de cubo multidimensional y capacidades BI (`INF-001`..`INF-005`, `INF-010`, `INF-014`, `CUE-010`).
- **Dependencias de otros dominios:** Consume selectivamente según la consulta a **Ciclos** (`CIC`, `CIC-013`, `CIC-015`, `CIC-017`, `CIC-020`, `Cycles.ResolveCycle`, `Cycles.CycleTimeline`), **Cuentas** (`CUE`, `CUE-001`..`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`), **Movimientos** (`MOV`, `MOV-013`, `MOV-017`, `MOV-018`), **Gastos** (`GAS`, `GAS-002`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`), **Ingresos** (`ING`, `ING-001`), **Transferencias** (`TRA`, `TRA-001`), **Inversiones** (`INV`, `INV-006`, `INV-007`), **Préstamos y Deudas** (`DEU`, `DEU-004`, `DEU-010`..`DEU-012`), **Clasificación** (`CLA`, `CLA-001`, `CLA-007`), **Planificación** (`PLA`, `PLA-004`, `PLA-012`) y **Nómina** (`NOM`, `NOM-008`, `NOM-009`). *Reutilización interna:* `Reports.CashFlow` cuando la consulta incluya `flujo de caja` (`INF-012`).
- **Requisitos asociados:** `INF-001`..`INF-005`, `INF-010`, `INF-014`.

## Propiedad de cálculos

- **Composición en vivo de informes, resúmenes de periodo y consultas dinámicas compatibles:** `Reports.CycleAndPeriodSummary` y `Reports.DynamicQuery` (`INF-001`..`INF-005`, `INF-010`, `INF-014`).
- **Flujo de caja (perímetro global y por `Cuenta` `Efectivo`):** `Reports.CashFlow` (`INF-012`).
- **Meses de cobertura del colchón financiero:** `Reports.CoverageMonths` (`INF-011`).
- **No duplica cálculos propietarios (`INF-010`):** reutiliza sin redefinir los resultados de `CIC` (`Cycles.ResolveCycle`, `Cycles.CycleTimeline`), `CUE` (`Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity`), `MOV` (`MOV-013`, `MOV-017`, `MOV-018`), `GAS` (`GAS-002`), `GAS-CMP` (`GAS-CMP-001`, `GAS-CMP-005`), `ING` (`ING-001`), `TRA` (`TRA-001`), `INV` (`INV-001`..`INV-007`), `DEU` (`DEU-006`, `DEU-007`, `DEU-009`..`DEU-012`), `CLA` (`CLA-001`, `CLA-007`), `PLA` (`PLA-004`, `PLA-006`, `PLA-008`..`PLA-013`) y `NOM` (`NOM-008`, `NOM-009`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** frontera inicial del seguimiento, ciclo abierto en curso, delimitación por fecha civil, `Mes financiado` y línea temporal (`CIC-006`, `CIC-013`, `CIC-015`..`CIC-017`, `CIC-020`, `INF-001`, `INF-005`, `INF-007`, `INF-008`, `INF-011`, `INF-012`).
- **Cuentas (`CUE`):** atributos, estado activo, exclusión de `Exterior`, posición en vivo, `Liquidez` y declaración de ausencias (`CUE-001`..`CUE-004`, `CUE-006`, `CUE-008`, `CUE-010`, `INF-004`, `INF-007`, `INF-008`, `INF-011`..`INF-013`).
- **Movimientos (`MOV`):** hechos en estado `Activo`, exclusión de padres `Split` y compras de terceros, marca `Pendiente de revisar`, `Agrupador`es y `Participante`s (`MOV-006`, `MOV-013`, `MOV-015`, `MOV-017`, `MOV-018`, `INF-002`, `INF-003`, `INF-007`..`INF-009`, `INF-012`, `INF-014`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** gasto neto propio, financiación coordinada `GAS-005`, `coste común` y advertencia de reparto pendiente de ajustar (`GAS-002`, `GAS-005`, `GAS-CMP-001`, `GAS-CMP-005`, `INF-002`, `INF-007`, `INF-009`, `INF-012`, `INF-014`).
- **Ingresos (`ING`) y Transferencias (`TRA`):** ingresos por `Subtipo`, resultado económico y traslados internos (`ING-001`, `TRA-001`, `INF-002`, `INF-007`, `INF-012`).
- **Inversiones (`INV`):** flujos de inversión/recuperación, existencia de posiciones, valoraciones manuales fechadas, capital neto aportado anterior, resultado económico, rentabilidad, agregación/completitud y catálogo de `Activos` (`INV-001`..`INV-007`, `INF-004`, `INF-008`, `INF-012`..`INF-014`).
- **Préstamos y Deudas (`DEU`):** amortizaciones extraordinarias, bloques separados por naturaleza (`Externa`, `Interna`, `Compartida`), situaciones derivadas y operativas contextuales (`DEU-004`, `DEU-006`, `DEU-007`, `DEU-009`..`DEU-012`, `INF-002`, `INF-007`, `INF-009`, `INF-012`, `INF-014`).
- **Clasificación (`CLA`):** jerarquía organizativa `Categoría` → `Subcategoría` → `Detalle` (`CLA-001`, `CLA-007`, `INF-002`, `INF-007`, `INF-014`).
- **Planificación (`PLA`):** consumo por `Partida`, `Importe esencial mensual` del ciclo en curso (excluyendo borrador anticipado), transferencias pendientes de `PLA-009` y seguimiento presupuestario de Comida (`PLA-004`, `PLA-006`, `PLA-008`..`PLA-013`, `INF-007`, `INF-009`, `INF-011`, `INF-014`).
- **Nómina (`NOM`):** magnitudes salariales y seguimiento fiscal anual en año natural (`NOM-008`, `NOM-009`, `INF-001`, `INF-005`, `INF-010`, `INF-014`).

## Invariantes (por referencia)

- Cobertura simplificada y declaración explícita de ausencias: `INF-001`, `CUE-010`.
- Magnitudes distintas, ejes de agregación y no duplicación entre `Split` y `Agrupador`: `INF-002`, `MOV-017`.
- Cálculo en vivo sin instantáneas persistidas ni validación propia de periodos: `INF-003`, `MOV-013`.
- Aditividad de flujos y no aditividad de saldos y posiciones entre ciclos: `INF-004`, `GAS-002`, `CUE-006`, `INV-006`.
- Año financiado para seguimiento financiero y año natural excepcional: `INF-005`, `CIC-015`, `NOM-009`.
- Vistas específicas de Comida, Inversiones y vista transversal de cuatro bloques pendientes: `INF-007`..`INF-009`.
- Principio transversal de reutilización sin duplicación de cálculos propietarios: `INF-010`.
- Meses de cobertura del colchón financiero, flujo de caja, resumen de posiciones y consultas dinámicas compatibles: `INF-011`..`INF-014`.
