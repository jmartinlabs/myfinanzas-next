# Database Foundations

MyFinanzas Next consolida en este documento los fundamentos de persistencia del bloque *Database Foundations*: modelo conceptual, modelo lógico y diseño físico aprobados sobre SQLite. Las reglas, invariantes y cálculos financieros permanecen en el [catálogo de requisitos](../requirements/README.md); los propietarios y capacidades en el [mapa de dominios](../domains/README.md); los procesos en el [mapa de procesos](../process-flows/README.md); y los principios técnicos en [Architecture Foundations](README.md) (`D1`–`D6`). Este documento referencia esos IDs y no duplica ni redefine reglas financieras.

El motor aprobado es **SQLite** para el escenario confirmado: aplicación privada y monousuario, un único servidor con almacenamiento persistente local, accesible desde varios dispositivos a través de ese servidor. El diseño conserva **30 entidades conceptuales y lógicas**, **52 relaciones conceptuales**, **123 requisitos activos** (`NOM-012` excluido por `D6`), **86 capacidades** y **18 Process Flows**. `GASTO_HISTORICO` es propiedad de `GAS`; `INF` sigue sin entidades de dominio.

## 1. Decisiones aprobadas

### 1.1 Decisiones conceptuales (`DM-1..DM-9`)

| ID | Decisión | Acuerdo aprobado | Referencias y concreción |
| --- | --- | --- | --- |
| `DM-1` | Núcleo `MOVIMIENTO` y ubicación de `DESGLOSE_CUOTA_EXTERNA` | **Opción A:** núcleo unificado `MOVIMIENTO` + entidad acotada `DESGLOSE_CUOTA_EXTERNA` (`1:0..1`). | `MOV-001`, `MOV-003`, `DEU-005`, `D2` |
| `DM-2` | Modelado de transferencias y vínculos `MOV-014` | **Opción A:** hecho único en `MOVIMIENTO` + relaciones conceptuales tipadas por vínculo `MOV-014`. | `TRA-001`, `MOV-014` |
| `DM-3` | Estructura de obligaciones `DEU` | **Opción A:** entidades diferenciadas (`DEUDA_EXTERNA`, `PRESTAMO_INTERNO`, `OBLIGACION_COMPARTIDA_PADRE`, `OBLIGACION_COMPARTIDA_HIJA`). | `DEU-001`..`DEU-004`, `DEU-009` *(concretado en el modelo lógico: `DL-B1`)* |
| `DM-4` | Participación del propietario en el acuerdo compartido | **Opción A:** `PARTICIPANTE` representa solo terceros; la regla del propietario en `REGLA_REPARTO_PARTICIPANTE` no referencia `ASOCIACION_AGRUPADOR_PARTICIPANTE`. | `GAS-CMP-001`, `DEU-001`, `MOV-018` *(concretado en el modelo lógico: unicidad condicional de la regla del propietario por `AGRUPADOR` `Compartido`)* |
| `DM-5a` | Modelado del borrador anticipado en `PLA` | **Ajuste aprobado (reutilización):** eliminar las 4 entidades duplicadas de borrador anticipado (`BORRADOR_ANTICIPADO`, `LINEA_BORRADOR_ANTICIPADO`, `PREVISION_BORRADOR_ANTICIPADO`, `LINEA_PREVISION_BORRADOR`); reutilizar `PLANIFICACION_CICLO` + `LINEA_PLANIFICACION` (`CICLO` opcional `0..1 : 0..1` con unicidad de instancia global sin ciclo) y `PREVISION_PARTIDA_PADRE` + `LINEA_PREVISION_HIJA` (vínculo opcional `PLANIFICACION_CICLO → (0..1 : 0..*) PREVISION_PARTIDA_PADRE` exclusivo de la instancia borrador sin `CICLO`). | `PLA-006`..`PLA-009`, `PLA-011`, `PLA-013`, `CIC-013`, `CIC-014`, `INF-010` *(concretado en el modelo lógico: `DL-B2`, `DL-B3` — unicidad condicional sin `CICLO`, aislamiento vigente e incorporación atómica con actualización sin duplicidades ni solapamientos)* |
| `DM-5b` | Anclaje de `PREVISION_PARTIDA_PADRE` vigente | **Opción A:** anclar la previsión vigente a `PARTIDA` + `Mes financiado`, sin vínculo a `PLANIFICACION_CICLO`. | `PLA-007`, `CIC-015` |
| `DM-6` | Ubicación de `Exterior` y estado de validación vigente | **6a-A y 6b-A:** `Exterior` como instancia reservada dentro de `CUENTA`; estado de validación vigente en `CICLO` separado del historial `REGISTRO_VALIDACION_CICLO`. | `CUE-002`, `CIC-006`, `CIC-007`, `CIC-011` |
| `DM-7` | Cabecera explícita `(Cartera, Activo)` vs derivación implícita | **Opción A:** sin entidad `POSICION_INVERSION`; `VALORACION_MANUAL` y `CAPITAL_ANTERIOR_POSICION` se anclan al par `(CUENTA Cartera, ACTIVO_INVERSION)` y la posición se deriva de sus tres fuentes. | `INV-002`..`INV-004` |
| `DM-8a` | Agrupadores, participantes y eje compartido de operaciones | **Ajuste aprobado (asociación única como eje compartido):** mantener `PARTICIPANTE` y `ASOCIACION_AGRUPADOR_PARTICIPANTE` única `(AGRUPADOR, PARTICIPANTE)`; compras de tercero (`Pagado por`), `Aportación a gasto` (`Normal` y `Compartido`) y `Reembolso a participante` referencian exclusivamente `ASOCIACION_AGRUPADOR_PARTICIPANTE`; eliminar `OBLIGACION_COMPARTIDA_HIJA → (0..1 : 0..*) MOVIMIENTO` (la obligación hija `1:0..1` se alcanza por la misma asociación); gastos propios directos mantienen `AGRUPADOR → (0..1 : 0..*) MOVIMIENTO` mutuamente excluyente; devoluciones comerciales derivan pertenencia y pagador vía `MOVIMIENTO → (0..1 : 0..*) MOVIMIENTO`; se conserva `PRESTAMO_INTERNO → (0..1 : 0..*) MOVIMIENTO` (`DEU-011` y vínculo opcional `DEU-012`). | `MOV-014`, `MOV-017`, `MOV-018`, `GAS-003`, `DEU-004`, `DEU-011`, `DEU-012` *(concretado en el modelo lógico: exclusividad condicional entre `AGRUPADOR`, `ASOCIACION_AGRUPADOR_PARTICIPANTE` y `MOVIMIENTO` origen según modalidad; `DL-A2`, `DL-A3`)* |
| `DM-8b` | Unificación de `PAGA` | **Opción A:** entidad única `PAGA`. | `NOM-001`, `NOM-005`..`NOM-007` |
| `DM-9` | Persistencia del catálogo cerrado de `TIPO_MOVIMIENTO` / `SUBTIPO_MOVIMIENTO` | **Opción A:** persistir el catálogo como referencia de sistema dentro del almacén ACID. | `MOV-006` |

### 1.2 Decisiones lógicas (`DL-A1..DL-A4`, `DL-B1..DL-B5`)

| ID | Decisión cerrada | Concreción aplicada | Referencias |
| --- | --- | --- | --- |
| `DL-A1` | `MOVIMIENTO.fecha` obligatoria en todo movimiento, incluidos los `Pendiente` de `PLA-009` y `GAS-004`; actualizable al confirmar conforme a los requisitos aplicables. | `MOVIMIENTO.fecha` con obligatoriedad incondicional en el modelo lógico, sin nulabilidad condicional; obligatoria también en los `Pendiente` de `PLA-009` y `GAS-004`. | `MOV-002`, `MOV-009`, `MOV-013`, `PLA-009`, `GAS-004`, `CIC-017`, `CIC-020` |
| `DL-A2` | Marcas `A reponer` y `Anticipo` derivadas en vivo de la existencia de una instancia `PRESTAMO_INTERNO` con `estado_logico = Vigente` vinculada mediante `movimiento_origen_id`; cero booleanos redundantes en `MOVIMIENTO` y sin conflicto con la exclusividad `DM-8a`. | Aplicada en `PRESTAMO_INTERNO` (`movimiento_origen_id` y `estado_logico` como único soporte lógico), en la derivación de `MOVIMIENTO` y en el mapeo de `GAS` y `TRA`; `0` atributos nuevos. | `MOV-005`, `DEU-004`, `DEU-008`, `DEU-009`, `DM-8a` |
| `DL-A3` | Máximo una transferencia de financiación por gasto mediante la autorreferencia `movimiento_origen_financiacion_id` con cardinalidad `0..1 : 0..1` y clave candidata condicional de máximo `1` fila informada por gasto apuntado; las reposiciones posteriores múltiples siguen siendo `PRESTAMO_INTERNO → MOVIMIENTO` `0..1 : 0..*`. | Aplicada en `MOVIMIENTO.movimiento_origen_financiacion_id` y en la relación entrante `liquida_interno` de `PRESTAMO_INTERNO`; `PF-005` y `PF-016` alineadas. | `GAS-004`, `MOV-006`, `MOV-014`, `DEU-011`, `DEU-012` |
| `DL-A4` | `PARAMETROS_CICLO.dia_limite_mes_financiado` entero obligatorio editable con dominio `[1..31]`; `CUENTA.fecha_apertura` opcional para `naturaleza = Cartera de inversión` y condicional según naturaleza en los demás casos. | Dominio `[1..31]` concretado en `PARAMETROS_CICLO`; aplicabilidad de `fecha_apertura` concretada en `CUENTA`; sin cambio estructural en los demás dominios. | `CIC-015`, `CUE-002`, `CUE-005`, `CUE-007`, `MOV-007` |
| `DL-B1` | Espacio lógico único global de emisión de `id` de `DEU` en el puerto `D3`, sin entidad adicional de registro. | Aplicada en `DEUDA_EXTERNA`, `PRESTAMO_INTERNO`, `OBLIGACION_COMPARTIDA_PADRE` y `OBLIGACION_COMPARTIDA_HIJA`, sin fusionarlas ni eliminarlas físicamente. | `DEU-001`, `DM-3`, `D3` |
| `DL-B2` | Reutilización de las entidades de planificación; borrador anticipado aislado exclusivamente por relación; incorporación atómica al crear el primer ciclo (`Cycles.CreateCycle`) o en `PF-001` al cerrar y abrir uno posterior, con actualización de las previsiones existentes sin duplicidades ni solapamientos; sin discriminador ni estructura innecesaria. Cualquier solapamiento parcial con una previsión vigente rechaza íntegramente la incorporación antes de escribir, sin dividir importes ni actualizar previsiones automáticamente, conservando el borrador y las previsiones vigentes. | Aplicada en `PLANIFICACION_CICLO` y `PREVISION_PARTIDA_PADRE`: inmutabilidad estricta de `ciclo_id` y `planificacion_borrador_id`, recreación atómica + eliminación del borrador y actualización de previsiones sin duplicidades ni solapamientos. La regla de conflicto de previsiones se concreta en §4.7. | `PLA-007`, `PLA-013`, `DM-5a`, `DM-5b`, `D4` |
| `DL-B3` | Casilla de exclusión manual única, sin atributo de motivo. | Aplicada en `LINEA_PREVISION_HIJA`: solo `excluida_manualmente` (`Boolean`); `motivo_exclusion` excluido del modelo. | `PLA-007`, `PLA-013` |
| `DL-B4` | Unicidad funcional lógica sobre `norm(nombre)` sin persistir campo derivado redundante. | Aplicada en `ACTIVO_INVERSION`: clave candidata única funcional `norm(nombre)` global; sin `nombre_normalizado` persistido. | `INV-007`, `CUE-004` |
| `DL-B5` | Única valoración por `(cartera, activo, fecha)`. | Aplicada en `VALORACION_MANUAL`: clave candidata única `(cartera_cuenta_id, activo_inversion_id, fecha_valoracion)`. | `INV-003` |

## 2. Modelo conceptual

### 2.1 Criterios de modelado

- **Fuente única de verdad sin duplicación:** se persisten únicamente hechos económicos, maestros, catálogos, configuraciones y actos funcionales exigidos por `requirements/`. Los resultados calculados, posiciones, saldos, coberturas financieras derivadas, situaciones derivadas e informes se obtienen en vivo y no se persisten (`CUE-006`, `DEU-007`, `DEU-009`, `GAS-002`, `GAS-CMP-001`, `INV-005`, `INV-006`, `PLA-004`, `PLA-007`, `PLA-012`, `NOM-008`, `NOM-009`, `INF-003`). La cobertura declarada de la fuente por ámbito de importación es metadato técnico de `PF-017`; la confirmación del propietario de un intervalo histórico completo se conserva como declaración técnica. El estado de cobertura de una consulta se deriva en vivo, no se persiste como agregado financiero.
- **Propiedad por dominio y aciclicidad (`D1`):** cada entidad conceptual tiene un único dominio propietario. Los consumidores interactúan a través de las capacidades del propietario, sin cruzar límites modulares.
- **Granularidad pragmática (`D2`):** el modelo no asume una entidad por dominio ni replica estructuras heredadas. `ING`, `TRA` e `INF` carecen de entidades persistidas propias; `GAS-CMP` es submódulo de `GAS`; los catálogos auxiliares residen en su dominio propietario (`Entidad financiera` en `CUE`, `Agrupador` y `Participante` en `MOV`, `Activo` en `INV`, `Detalle` en `CLA`).
- **Identidad y ciclo de vida por referencia:** la identidad estable, la conservación histórica y la política de desactivación o eliminación de cada entidad se rigen por el catálogo normativo (`CIC-018`, `CUE-001`, `CUE-004`, `CUE-008`, `MOV-001`, `MOV-008`, `MOV-017`, `MOV-018`, `INV-003`, `INV-007`, `DEU-001`, `CLA-002`, `CLA-005`, `PLA-001`, `PLA-002`, `PLA-006`, `PLA-013`, `NOM-001`).
- **Fronteras temporales, monetarias y transaccionales (`D3`, `D4`, `D5`):** los vínculos temporales derivables no se duplican como relaciones persistidas (`CIC-015`, `CIC-017`, `PLA-007`, `NOM-003`); la referencia temporal y su zona horaria pertenecen al puerto de reloj/configuración de aplicación (`CIC-020`, `D3`, `D5`), distinguiendo fecha civil e instante UTC (`D5`) y ausencia explícita frente a cero real (`CUE-010`, `INF-001`). Se asume un único almacén ACID con transacciones de caso de uso (`D4`), materializado en SQLite conforme a la sección 4.
- **Alcance vigente (`D6`):** cero entidades anticipadas para `NOM-012` (aplazado y excluido), cero instantáneas materializadas (`INF-003`), y el modelo conceptual no prescribe atributos físicos, columnas, tipos de datos, claves físicas, índices ni migraciones; el diseño físico se detalla en la sección 4.

### 2.2 Entidades conceptuales persistidas

Se definen **30 entidades conceptuales persistidas** (conforme a las decisiones aprobadas `DM-1..DM-9` y a `GAS-005`):

| # | Entidad conceptual | Dominio propietario | Qué representa conceptualmente | Ciclo de vida / pertenencia | Referencias (`requirements/` · `domains/`) |
| --- | --- | --- | --- | --- | --- |
| 1 | `CICLO` | `CIC` | Periodo financiero del maestro único de ciclos | Según `CIC-001`, `CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`, `CIC-019` | `CIC-001`, `CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`, `CIC-019` · `Cycles.CreateCycle`, `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Cycles.MarkPending`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline` |
| 2 | `REGISTRO_VALIDACION_CICLO` | `CIC` | Acto histórico de validación o revalidación asociado a un `CICLO` | Asociado a `CICLO` según `CIC-007`, `CIC-010` | `CIC-006`, `CIC-007`, `CIC-010`, `D5` · `Cycles.ValidateCycle`, `Cycles.CloseAndOpen` |
| 3 | `PARAMETROS_CICLO` | `CIC` | Parámetros globales de negocio de `CIC` (día límite del mes financiado y duración provisional) | Instancia global según `CIC-015`, `CIC-016`, `CIC-019` | `CIC-015`, `CIC-016`, `CIC-019` · `Cycles.ConfigureParameters` |
| 4 | `ENTIDAD_FINANCIERA` | `CUE` | Catálogo auxiliar de entidades financieras de `CUE` (`D2`) | Según `CUE-004`, `CUE-007` | `CUE-004`, `CUE-007` · `Accounts.ManageFinancialEntities` |
| 5 | `CUENTA` | `CUE` | Cuenta del perímetro financiero y contraparte reservada `Exterior` | Según `CUE-001`..`CUE-005`, `CUE-007`..`CUE-010` *(`DM-6a`)* | `CUE-001`..`CUE-005`, `CUE-007`..`CUE-010` · `Accounts.Create`, `Accounts.Update`, `Accounts.SetStatus`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Accounts.GetLiquidity` |
| 6 | `TIPO_MOVIMIENTO` | `MOV` | Entrada del catálogo cerrado de tipos base de movimiento | Catálogo de sistema según `MOV-006` *(`DM-9`)* | `MOV-003`, `MOV-005`, `MOV-006` · `Movements.Query` |
| 7 | `SUBTIPO_MOVIMIENTO` | `MOV` | Entrada del catálogo cerrado de subtipos vinculada a `TIPO_MOVIMIENTO` | Catálogo de sistema según `MOV-006` *(`DM-9`)* | `MOV-003`, `MOV-005`, `MOV-006`, `MOV-012` · `Movements.Query` |
| 8 | `MOVIMIENTO` | `MOV` | Hecho económico registrado en `MOV` (incluidas las modalidades diferenciadas de `MOV-001` y `MOV-006`) | Según `MOV-001`, `MOV-008`, `MOV-009`, `MOV-013` *(`DM-1`, `DM-2`)* | `MOV-001`..`MOV-015`, `GAS-001`, `GAS-003`, `GAS-004`, `ING-001`, `TRA-001`, `INV-001`, `DEU-005`, `DEU-006`, `DEU-011`, `DEU-012`, `PLA-009` · `Movements.Register`, `Movements.Correct`, `Movements.Annull`, `Movements.Confirm`, `Movements.DetectPossibleDuplicate`, `Movements.ToggleReviewFlag`, `Movements.Query`, `Movements.LastActivity` |
| 9 | `AGRUPADOR` | `MOV` | Agrupación organizativa multiciclo de gastos y operaciones asociadas | Según `MOV-017`, `GAS-CMP-002` | `MOV-006`, `MOV-014`, `MOV-017`, `GAS-CMP-001`, `GAS-CMP-002` · `Movements.ManageGroupers`, `SharedExpenses.AllocateShares`, `SharedExpenses.AdjustAgreement`, `SharedExpenses.CloseAndReopenCase` |
| 10 | `PARTICIPANTE` | `MOV` | Catálogo auxiliar de personas de `MOV` (`D2`) | Según `MOV-018` *(`DM-4`, `DM-8a`)* | `MOV-018` · `Movements.ManageParticipants` |
| 11 | `ASOCIACION_AGRUPADOR_PARTICIPANTE` | `MOV` | Asociación única entre `AGRUPADOR` y `PARTICIPANTE` (eje compartido para operaciones con tercero) | Según `MOV-018`, `DEU-008` *(`DM-8a`)* | `MOV-014`, `MOV-017`, `MOV-018`, `DEU-004`, `DEU-008`, `DEU-012` · `Movements.ManageParticipants` |
| 12 | `REGLA_REPARTO_PARTICIPANTE` | `GAS-CMP` | Parámetro vigente del acuerdo de reparto de un `AGRUPADOR` `Compartido` | Según `GAS-CMP-001`, `GAS-CMP-004` *(`DM-4`)* | `GAS-CMP-001`, `GAS-CMP-004`, `DEU-007`, `MOV-018` · `SharedExpenses.AllocateShares`, `SharedExpenses.AdjustAgreement` |
| 13 | `ACTIVO_INVERSION` | `INV` | Catálogo auxiliar de activos de inversión de `INV` (`D2`) | Según `INV-007` | `INV-001`, `INV-002`, `INV-007` · `Investments.ManageAssets` |
| 14 | `VALORACION_MANUAL` | `INV` | Valoración manual fechada por par `(CUENTA Cartera, ACTIVO_INVERSION)` | Según `INV-003` *(`DM-7`)* | `INV-002`, `INV-003`, `CIC-009`, `CIC-011`, `CIC-022` · `Investments.RecordValuation`, `Investments.AssetValuationAtDate` |
| 15 | `CAPITAL_ANTERIOR_POSICION` | `INV` | Declaración de capital neto aportado anterior por par `(CUENTA Cartera, ACTIVO_INVERSION)` | Según `INV-004` *(`DM-7`)* | `INV-002`, `INV-004` · `Investments.SetPriorCapital` |
| 16 | `DEUDA_EXTERNA` | `DEU` | Obligación financiera real de naturaleza `Externa` | Según `DEU-001`..`DEU-003`, `DEU-009` *(`DM-3`)* | `DEU-001`..`DEU-004`, `DEU-007`..`DEU-009` · `Debts.ManageObligation`, `Debts.GetObligation`, `Debts.PositionsAtDate` |
| 17 | `DESGLOSE_CUOTA_EXTERNA` | `DEU` | Desglose asociado a un `MOVIMIENTO` cuota ordinaria de `DEUDA_EXTERNA` | Ligado `1:1` a su `MOVIMIENTO` (`DEU-005`, `DM-1`, `DM-3`) | `DEU-005`, `DEU-007`, `DEU-008` · `Debts.ValidateInstallment` |
| 18 | `PRESTAMO_INTERNO` | `DEU` | Obligación operativa `DEU · Interna` vinculada a un `MOVIMIENTO` origen | Según `DEU-001`..`DEU-004`, `DEU-008`, `DEU-009` *(`DM-3`)* | `DEU-001`..`DEU-004`, `DEU-007`..`DEU-009`, `DEU-011`, `DEU-012` · `Debts.ManageObligation`, `Debts.GetObligation`, `Debts.RegisterInternalRepayment` |
| 19 | `OBLIGACION_COMPARTIDA_PADRE` | `DEU` | Cabecera `DEU · Compartida` vinculada a un `AGRUPADOR` `Compartido` | Ligada a `AGRUPADOR` según `DEU-001`, `DEU-004`, `DEU-009` *(`DM-3`)* | `DEU-001`, `DEU-004`, `DEU-009`, `GAS-CMP-002` · `Debts.ManageObligation`, `Debts.GetObligation` |
| 20 | `OBLIGACION_COMPARTIDA_HIJA` | `DEU` | Obligación individual `DEU · Compartida` por par `(AGRUPADOR, PARTICIPANTE)` | Ligada `1:0..1` a `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`DEU-001`, `DEU-003`, `DEU-008`, `DEU-009`, `DM-3`, `DM-8a`) | `DEU-001`, `DEU-003`, `DEU-004`, `DEU-007`..`DEU-009`, `DEU-012` · `Debts.ManageObligation`, `Debts.GetObligation`, `Debts.RegisterSharedSettlement` |
| 21 | `CATEGORIA` | `CLA` | Nivel superior de la clasificación organizativa del gasto | Según `CLA-002`, `CLA-003`, `CLA-005`, `CLA-007` | `CLA-001`..`CLA-007` · `Classification.Create`, `Classification.Rename`, `Classification.SetStatus`, `Classification.GetHierarchy` |
| 22 | `SUBCATEGORIA` | `CLA` | Unidad de imputación clasificatoria perteneciente a una `CATEGORIA` | Según `CLA-002`..`CLA-006` | `CLA-001`..`CLA-007` · `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `Classification.GetHierarchy` |
| 23 | `DETALLE` | `CLA` | Catálogo auxiliar opcional de tercer nivel perteneciente a una `CATEGORIA` (`D2`) | Según `CLA-002`, `CLA-003`, `CLA-005`..`CLA-007` | `CLA-002`, `CLA-003`, `CLA-005`..`CLA-007` · `Classification.ManageDetails`, `Classification.GetHierarchy` |
| 24 | `PARTIDA` | `PLA` | Maestro único de partidas presupuestarias (modelo `D′`) | Según `PLA-001`..`PLA-003` | `PLA-001`..`PLA-003`, `DEU-004` · `Planning.CreateBudgetItem`, `Planning.UpdateBudgetItem`, `Planning.SetBudgetItemStatus`, `Planning.GetBudgetItem` |
| 25 | `PLANIFICACION_CICLO` | `PLA` | Planificación presupuestaria de un `CICLO`, o instancia global única sin `CICLO` para borrador anticipado | Según `PLA-006`, `PLA-008`, `PLA-013` *(`DM-5a`)* | `PLA-006`, `PLA-008`, `PLA-009`, `PLA-013`, `CIC-013`, `CIC-014`, `INF-010` · `Planning.GetCyclePlan`, `Planning.ManageCyclePlan`, `Planning.ConfirmPlan`, `Planning.ReopenDraft`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` |
| 26 | `LINEA_PLANIFICACION` | `PLA` | Línea de planificación por `PARTIDA` dentro de una `PLANIFICACION_CICLO` (vigente o borrador anticipado) | Pertenece a `PLANIFICACION_CICLO` (`PLA-005`, `PLA-006`, `PLA-008`, `PLA-010`, `PLA-013`, `DM-5a`) | `PLA-005`, `PLA-006`, `PLA-009`, `PLA-010`, `PLA-013` · `Planning.ManageCyclePlan`, `Planning.GetCyclePlan`, `Planning.ConfirmPlan`, `Planning.FundingExecution`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` |
| 27 | `PREVISION_PARTIDA_PADRE` | `PLA` | Previsión agrupada de una `PARTIDA` `Padre` por periodo de aplicación (vigente o propuesta en borrador anticipado) | Vigente anclada a `PARTIDA` y `Mes financiado` (`PLA-007`, `CIC-015`, `DM-5b`); propuesta vinculada a la instancia borrador de `PLANIFICACION_CICLO` sin `CICLO` (`PLA-013`, `DM-5a`) | `PLA-001`, `PLA-007`, `PLA-013`, `CIC-015` · `Planning.GetCyclePlan`, `Planning.ManageCyclePlan`, `Planning.SuggestAmount`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` |
| 28 | `LINEA_PREVISION_HIJA` | `PLA` | Línea de previsión por `PARTIDA` `Hija` dentro de una `PREVISION_PARTIDA_PADRE` (vigente o borrador anticipado) | Pertenece a `PREVISION_PARTIDA_PADRE` (`PLA-007`, `PLA-013`, `DM-5a`) | `PLA-001`, `PLA-007`, `PLA-013` · `Planning.GetCyclePlan`, `Planning.ManageCyclePlan`, `Planning.SuggestAmount`, `Planning.ManageAdvanceDraft`, `Planning.ResolveAdvanceDraft` |
| 29 | `PAGA` | `NOM` | Registro salarial y fiscal de una nómina | Según `NOM-001`, `NOM-002`, `NOM-006`, `NOM-007` *(`DM-8b`)* | `NOM-001`..`NOM-007` · `Payroll.RegisterPayslip`, `Payroll.LinkIncome`, `Payroll.NetAndDerived` |
| 30 | `GASTO_HISTORICO` | `GAS` | Gasto acreditado anterior al inicio del seguimiento, sin cuenta, ciclo ni efecto sobre posiciones | Según `GAS-005` | `GAS-005`, `CIC-013`, `CLA-001`, `CLA-007`, `PLA-001`, `INF-001`, `INF-002` · `Expenses.ManageHistoricalExpense` |

> **Fronteras de no persistencia relacional y configuración técnica:**
> - No existen vínculos persistidos `CICLO`–`MOVIMIENTO`, `CICLO`–`PREVISION_PARTIDA_PADRE` ni ciclo propio almacenado en `PRESTAMO_INTERNO`: sus asociaciones temporales se resuelven en vivo (`CIC-014`, `CIC-015`, `CIC-017`, `PLA-007`, `DEU-002`, `NOM-003`).
> - La zona horaria configurable de referencia temporal del sistema (`CIC-020`) corresponde a configuración técnica/puerto de reloj de la aplicación (`D3`, `D5`), **no** a la entidad de dominio `PARAMETROS_CICLO` (`CIC-015`, `CIC-016`, `CIC-019`).
> - El origen conceptual de un `MOVIMIENTO` `Pendiente` generado al confirmar una planificación corresponde a `PLANIFICACION_CICLO` con `CICLO` asignado (no a `LINEA_PLANIFICACION` ni a la instancia de borrador anticipado sin `CICLO`), conforme a `MOV-014`, `PLA-006`, `PLA-009`, `PLA-013` y `PF-010`.

### 2.3 Relaciones y cardinalidades

Correspondencia 1:1 exacta con el diagrama `erDiagram` de la §2.5 (**52 relaciones**; `PARAMETROS_CICLO` no mantiene relaciones con otras entidades).

| Entidad origen | Relación conceptual | Cardinalidad | Entidad destino | Propietario de la integridad | Referencias |
| --- | --- | --- | --- | --- | --- |
| `CICLO` | registra validaciones/revalidaciones | `1 : 0..*` | `REGISTRO_VALIDACION_CICLO` | `CIC` | `CIC-006`, `CIC-007`, `CIC-010` |
| `CICLO` | posee planificación *(ausente en la instancia global única de borrador anticipado; ver `DM-5a` e invariantes)* | `0..1 : 0..1` | `PLANIFICACION_CICLO` | `PLA` *(coordinado con `CIC` en `PF-001`, `PF-010`)* | `PLA-006`, `PLA-008`, `PLA-013`, `CIC-013`, `CIC-014` |
| `ENTIDAD_FINANCIERA` | agrupa cuentas | `0..1 : 0..*` | `CUENTA` | `CUE` | `CUE-004` |
| `TIPO_MOVIMIENTO` | contiene subtipos | `1 : 0..*` | `SUBTIPO_MOVIMIENTO` | `MOV` | `MOV-006` |
| `TIPO_MOVIMIENTO` | tipifica | `1 : 0..*` | `MOVIMIENTO` | `MOV` | `MOV-003`, `MOV-006` |
| `SUBTIPO_MOVIMIENTO` | especializa | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` | `MOV-003`, `MOV-006` |
| `CUENTA` | actúa como origen | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(elegibilidad vía `CUE`)* | `MOV-003`, `MOV-006`, `MOV-007`, `CUE-002`..`CUE-004` |
| `CUENTA` | actúa como destino | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(elegibilidad vía `CUE`)* | `MOV-003`, `MOV-006`, `MOV-007`, `CUE-002`..`CUE-004` |
| `CUENTA` | identifica cartera | `0..1 : 0..*` | `MOVIMIENTO` | `INV` *(persistencia en `MOV`)* | `INV-001`, `MOV-003`, `CUE-003` |
| `CUENTA` | acota valoraciones manuales | `1 : 0..*` | `VALORACION_MANUAL` | `INV` | `INV-002`, `INV-003`, `CUE-003` |
| `CUENTA` | acota capital anterior | `1 : 0..*` | `CAPITAL_ANTERIOR_POSICION` | `INV` | `INV-002`, `INV-004`, `CUE-003` |
| `CUENTA` | destino en línea de plan *(o propuesto en borrador anticipado)* | `0..1 : 0..*` | `LINEA_PLANIFICACION` | `PLA` | `PLA-005`, `PLA-010`, `PLA-013`, `CUE-008` |
| `ACTIVO_INVERSION` | identifica activo operado | `0..1 : 0..*` | `MOVIMIENTO` | `INV` | `INV-001`, `INV-007`, `MOV-003` |
| `ACTIVO_INVERSION` | identifica activo valorado | `1 : 0..*` | `VALORACION_MANUAL` | `INV` | `INV-002`, `INV-003`, `INV-007` |
| `ACTIVO_INVERSION` | identifica activo con capital anterior | `1 : 0..*` | `CAPITAL_ANTERIOR_POSICION` | `INV` | `INV-002`, `INV-004`, `INV-007` |
| `CATEGORIA` | organiza | `1 : 0..*` | `SUBCATEGORIA` | `CLA` | `CLA-001`, `CLA-003`, `CLA-005` |
| `CATEGORIA` | habilita | `1 : 0..*` | `DETALLE` | `CLA` | `CLA-003`, `CLA-005`, `CLA-007` |
| `SUBCATEGORIA` | clasifica | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(validez en `CLA`)* | `CLA-001`, `MOV-003`, `GAS-001` |
| `SUBCATEGORIA` | clasifica gasto histórico | `1 : 0..*` | `GASTO_HISTORICO` | `GAS` *(validez en `CLA`)* | `GAS-005`, `CLA-001` |
| `SUBCATEGORIA` | clasifica (heredable) | `1 : 0..*` | `AGRUPADOR` | `MOV` *(validez en `CLA`)* | `MOV-017`, `CLA-001` |
| `DETALLE` | detalla | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(compatibilidad en `CLA`)* | `CLA-007`, `MOV-003`, `GAS-001` |
| `DETALLE` | clasifica gasto histórico | `0..1 : 0..*` | `GASTO_HISTORICO` | `GAS` *(compatibilidad en `CLA`)* | `GAS-005`, `CLA-007` |
| `DETALLE` | detalla (heredable) | `0..1 : 0..*` | `AGRUPADOR` | `MOV` *(compatibilidad en `CLA`)* | `MOV-017`, `CLA-007` |
| `PARTIDA` | jerarquía `D′` | `0..1 : 0..*` | `PARTIDA` | `PLA` | `PLA-001`..`PLA-003` |
| `PARTIDA` | imputa | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(elegibilidad en `PLA`)* | `PLA-001`, `MOV-003`, `GAS-001` |
| `PARTIDA` | imputa gasto histórico | `0..1 : 0..*` | `GASTO_HISTORICO` | `GAS` *(elegibilidad en `PLA`)* | `GAS-005`, `PLA-001` |
| `PARTIDA` | imputa (heredable) | `0..1 : 0..*` | `AGRUPADOR` | `MOV` *(elegibilidad en `PLA`/`DEU`)* | `MOV-017`, `PLA-001`, `PLA-002`, `DEU-004` |
| `PARTIDA` | asocia pasivo externo | `0..* : 0..1` | `DEUDA_EXTERNA` | `DEU` *(reglas en `DEU-004`, `PLA-001`)* | `DEU-004`, `DEU-005`, `PLA-001`, `PLA-002` |
| `PARTIDA` | referenciada en línea de plan *(o borrador anticipado)* | `1 : 0..*` | `LINEA_PLANIFICACION` | `PLA` | `PLA-001`, `PLA-005`, `PLA-006`, `PLA-010`, `PLA-013` |
| `PARTIDA` | origina previsión agrupada *(vigente o propuesta en borrador)* | `1 : 0..*` | `PREVISION_PARTIDA_PADRE` | `PLA` | `PLA-001`, `PLA-007`, `PLA-013`, `CIC-015` |
| `PARTIDA` | referenciada en línea prevista *(vigente o propuesta en borrador)* | `1 : 0..*` | `LINEA_PREVISION_HIJA` | `PLA` | `PLA-001`, `PLA-007`, `PLA-013` |
| `PLANIFICACION_CICLO` | incluye | `1 : 0..*` | `LINEA_PLANIFICACION` | `PLA` | `PLA-006`, `PLA-008`, `PLA-013` |
| `PLANIFICACION_CICLO` | incluye previsiones propuestas *(solo instancia borrador anticipado sin `CICLO`; ausente en previsiones vigentes; ver `DM-5a`, `DM-5b` e invariantes)* | `0..1 : 0..*` | `PREVISION_PARTIDA_PADRE` | `PLA` | `PLA-007`, `PLA-013`, `CIC-015` |
| `PLANIFICACION_CICLO` | origina movimientos `Pendiente` *(solo con `CICLO` asignado)* | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(coordinado con `PLA` en `PF-010`)* | `PLA-006`, `PLA-008`, `PLA-009`, `PLA-013`, `MOV-013`, `MOV-014` |
| `PREVISION_PARTIDA_PADRE` | desglosa | `1 : 0..*` | `LINEA_PREVISION_HIJA` | `PLA` | `PLA-007`, `PLA-013` |
| `MOVIMIENTO` | agrupa hijos de `Split` *(ver nota de `erDiagram`)* | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` | `MOV-001`, `MOV-002`, `MOV-006`, `MOV-014` |
| `MOVIMIENTO` | origina `Devolución de gasto` | `0..1 : 0..*` | `MOVIMIENTO` | `GAS` *(persistencia en `MOV`)* | `GAS-003`, `MOV-006`, `MOV-014` |
| `MOVIMIENTO` | origina financiación coordinada *(`DL-A3`)* | `0..1 : 0..1` | `MOVIMIENTO` | `GAS` *(persistencia en `MOV`)* | `GAS-004`, `MOV-006`, `MOV-014` |
| `MOVIMIENTO` | desglosa cuota externa | `1 : 0..1` | `DESGLOSE_CUOTA_EXTERNA` | `DEU` *(validado en `PF-002`, `PF-003`)* | `DEU-005`, `DEU-007`, `DEU-008` |
| `MOVIMIENTO` | origina obligación interna | `1 : 0..1` | `PRESTAMO_INTERNO` | `DEU` *(coordinado con `MOV`)* | `DEU-001`, `DEU-003`, `DEU-004`, `MOV-014` |
| `DEUDA_EXTERNA` | vinculada a amortización extraordinaria | `0..1 : 0..*` | `MOVIMIENTO` | `DEU` *(persistencia en `MOV`)* | `DEU-004`, `DEU-006`, `MOV-003` |
| `PRESTAMO_INTERNO` | recibe movimientos de liquidación *(`Devolución de préstamo` y vínculo opcional de `Aportación a gasto`)* | `0..1 : 0..*` | `MOVIMIENTO` | `DEU` *(persistencia en `MOV`; reglas en `DEU-004`, `DEU-011`, `DEU-012`)* | `DEU-004`, `DEU-011`, `DEU-012`, `MOV-014` |
| `AGRUPADOR` | agrupa *(fuente única persistida exclusiva para gastos propios imputados directamente; ver invariantes y `DM-8a`)* | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` | `MOV-006`, `MOV-014`, `MOV-017` |
| `AGRUPADOR` | asocia | `1 : 0..*` | `ASOCIACION_AGRUPADOR_PARTICIPANTE` | `MOV` | `MOV-017`, `MOV-018` |
| `PARTICIPANTE` | participa | `1 : 0..*` | `ASOCIACION_AGRUPADOR_PARTICIPANTE` | `MOV` | `MOV-018` |
| `ASOCIACION_AGRUPADOR_PARTICIPANTE` | identifica pagador o participante en operación *(fuente única persistida para compras de tercero `Pagado por`, `Aportación a gasto` en `Normal` y `Compartido`, y `Reembolso a participante`, derivando `AGRUPADOR` y resolviendo vía `1:0..1` la obligación hija en `Compartido`; ver `DM-8a` e invariantes)* | `0..1 : 0..*` | `MOVIMIENTO` | `MOV` *(reglas compartidas en `DEU-012`)* | `MOV-003`, `MOV-014`, `MOV-017`, `MOV-018`, `DEU-004`, `DEU-012` |
| `AGRUPADOR` | mantiene acuerdo de reparto *(unicidad de regla del propietario; ver invariantes)* | `1 : 0..*` | `REGLA_REPARTO_PARTICIPANTE` | `GAS-CMP` | `GAS-CMP-001`, `GAS-CMP-004` |
| `ASOCIACION_AGRUPADOR_PARTICIPANTE` | titular tercero de regla *(mismo `AGRUPADOR`; ver `DM-4` e invariantes)* | `0..1 : 0..1` | `REGLA_REPARTO_PARTICIPANTE` | `GAS-CMP` | `GAS-CMP-001`, `GAS-CMP-004`, `MOV-018` |
| `AGRUPADOR` | sustenta padre compartido *(`1:1` cuando naturaleza = `Compartido`, ver nota en §2.5)* | `1 : 0..1` | `OBLIGACION_COMPARTIDA_PADRE` | `DEU` | `DEU-001`, `DEU-004`, `GAS-CMP-002` |
| `OBLIGACION_COMPARTIDA_PADRE` | agrupa obligaciones hijas *(mismo `AGRUPADOR` que la asociación; ver invariantes)* | `1 : 0..*` | `OBLIGACION_COMPARTIDA_HIJA` | `DEU` | `DEU-001`, `DEU-003`, `DEU-009` |
| `ASOCIACION_AGRUPADOR_PARTICIPANTE` | corresponde a obligación hija *(mismo `AGRUPADOR`, unicidad por par en `DEU-001`, `DEU-003`, `MOV-018`, eje de acceso a `DEU-012`)* | `1 : 0..1` | `OBLIGACION_COMPARTIDA_HIJA` | `DEU` | `DEU-001`, `DEU-003`, `DEU-004`, `DEU-012`, `MOV-018` |
| `PAGA` | asocia ingreso bancario | `0..1 : 0..1` | `MOVIMIENTO` | `NOM` *(compatibilidad con `ING`/`MOV`)* | `NOM-005`, `NOM-007`, `ING-001`, `MOV-009` |

> **Invariantes conceptuales de coherencia y unicidad (concretados lógicamente en la sección 3):**
> - **Aislamiento y unicidad del borrador anticipado en `PLA` (`PLA-006`..`PLA-009`, `PLA-011`, `PLA-013`, `DM-5a`, `DM-5b`):**
>   - `PLANIFICACION_CICLO` admite como máximo una instancia por `CICLO` asignado (`PLA-006`) y como máximo **una única instancia global sin `CICLO`** para el borrador anticipado (`PLA-013`), reservando la relación `PLANIFICACION_CICLO |o--o{ MOVIMIENTO` a instancias con `CICLO` asignado (`PLA-008`, `PLA-009`, `PLA-013`).
>   - `PREVISION_PARTIDA_PADRE` vigente (`DM-5b`) **no** referencia `PLANIFICACION_CICLO` (anclada a `PARTIDA` y `Mes financiado`, `PLA-007`, `CIC-015`). El vínculo opcional `PLANIFICACION_CICLO |o--o{ PREVISION_PARTIDA_PADRE` se reserva **exclusivamente** a la instancia sin `CICLO`, manteniendo su aislamiento funcional hasta su incorporación atómica al crear el primer ciclo (`Cycles.CreateCycle`) o al cerrar y abrir un ciclo posterior (`PF-001`, `Cycles.CloseAndOpen`), con actualización de las previsiones existentes sin duplicidades ni solapamientos (`PLA-007`, `PLA-011`, `PLA-013`, `DL-B2`).
> - **Fuente única persistida y exclusividad mutua de pertenencia a `AGRUPADOR` en `MOVIMIENTO` (`MOV-014`, `MOV-017`, `MOV-018`, `GAS-003`, `DEU-004`, `DEU-012`, `DM-8a`):** se elimina todo vínculo persistido directo `OBLIGACION_COMPARTIDA_HIJA`–`MOVIMIENTO`; los dos caminos hacia agrupadores/participantes son **mutuamente excluyentes por modalidad**, evitando duplicar `AGRUPADOR` o referencias de `DEU`: (a) `AGRUPADOR |o--o{ MOVIMIENTO` es la fuente persistida exclusiva para gastos propios imputados directamente a un `AGRUPADOR` sin tercero (`MOV-014`, `MOV-017`); (b) `ASOCIACION_AGRUPADOR_PARTICIPANTE |o--o{ MOVIMIENTO` es la fuente persistida única para compras de tercero (`Pagado por`), `Aportación a gasto` (tanto voluntarias en `Normal` como en `Compartido`) y `Reembolso a participante`, derivando `AGRUPADOR` y `PARTICIPANTE` sin duplicarlos y resolviendo de forma unívoca la obligación hija en `Compartido` vía `ASOCIACION_AGRUPADOR_PARTICIPANTE ||--o| OBLIGACION_COMPARTIDA_HIJA` (`MOV-014`, `MOV-018`, `DEU-004`, `DEU-012`); (c) en operaciones derivadas de otro `MOVIMIENTO` (`Devolución de gasto`, `GAS-003`), la fuente persistida única es el enlace `MOVIMIENTO |o--o{ MOVIMIENTO`, derivando pertenencia a `AGRUPADOR` y pagador/asociación del `Gasto` original sin duplicarlos (`MOV-014`, `GAS-003`). *(Independientemente, `PRESTAMO_INTERNO |o--o{ MOVIMIENTO` se conserva para `Devolución de préstamo`, `DEU-011`, y el vínculo explícito opcional de `Aportación a gasto` a `DEU · Interna`, `DEU-012`.)*
> - **Coherencia de mismo `AGRUPADOR` y unicidad en `REGLA_REPARTO_PARTICIPANTE` (`GAS-CMP-001`, `DM-4`):** cuando la regla referencia `ASOCIACION_AGRUPADOR_PARTICIPANTE`, ambas deben pertenecer al mismo `AGRUPADOR` `Compartido` (`0..1 : 0..1`, unicidad por asociación de tercero); cuando no referencia asociación de tercero (regla del propietario), existe como máximo una regla por `AGRUPADOR` `Compartido`.
> - **Coherencia de mismo `AGRUPADOR` y unicidad en `OBLIGACION_COMPARTIDA_HIJA` y asociaciones (`DEU-001`, `DEU-004`, `MOV-018`):** `ASOCIACION_AGRUPADOR_PARTICIPANTE` es única por par `(AGRUPADOR, PARTICIPANTE)`; en `OBLIGACION_COMPARTIDA_HIJA`, el `AGRUPADOR` de `OBLIGACION_COMPARTIDA_PADRE` y el de `ASOCIACION_AGRUPADOR_PARTICIPANTE` deben coincidir, manteniendo una única obligación hija estable por par `(AGRUPADOR, PARTICIPANTE)`.
> - **Financiación coordinada frente a reposiciones internas (`GAS-004`, `DEU-011`, `DEU-012`, `DL-A3`):** `MOVIMIENTO |o--o| MOVIMIENTO` (`origen_financiacion`, `0..1 : 0..1`) admite como máximo una transferencia de financiación por gasto; `PRESTAMO_INTERNO |o--o{ MOVIMIENTO` (`liquida_interno`, `0..1 : 0..*`) permite múltiples reposiciones posteriores.
> - En el modelo lógico (sección 3) estos invariantes se concretan mediante claves/restricciones compuestas, exclusividad condicional, unicidad condicional o invariantes equivalentes de integridad dentro del almacén ACID (`D4`).

### 2.4 Datos persistidos frente a resultados derivados y efímeros

| Dominio / Subdominio | Datos persistidos (fuente única de verdad) | Resultados derivados en vivo (nunca persistidos) | Entradas / estados efímeros (no persistidos) |
| --- | --- | --- | --- |
| `CIC` | `CICLO`, `REGISTRO_VALIDACION_CICLO`, `PARAMETROS_CICLO` *(zona horaria de `CIC-020` en configuración técnica/puerto de reloj, `D3`/`D5`)* | Fin derivado (`CIC-014`), línea temporal (`CIC-016`, `CIC-020`), ciclo actual y asignación por fecha (`CIC-017`, `CIC-020`), ventana de modificación (`CIC-022`), declaración de ciclo sin hechos (`CIC-021`) | Contraste bancario manual (`CIC-005`), diagnóstico previo (`CIC-002`), lectura del reloj del sistema (`CIC-020`, `D3`/`D5`) |
| `CUE` | `ENTIDAD_FINANCIERA`, `CUENTA` | Posición financiera / `Saldo` y `Liquidez` (`CUE-006`, `CUE-010`) | Advertencias previas (`CUE-008`) |
| `MOV` | `TIPO_MOVIMIENTO`, `SUBTIPO_MOVIMIENTO`, `MOVIMIENTO`, `AGRUPADOR`, `PARTICIPANTE`, `ASOCIACION_AGRUPADOR_PARTICIPANTE` | Importe de padre `Split` (`MOV-002`), fecha de última actividad (`MOV-016`), totales de `AGRUPADOR` (`MOV-017`), atributos heredados (`MOV-003`, `MOV-014`, `MOV-017`), `AGRUPADOR` heredado desde `ASOCIACION_AGRUPADOR_PARTICIPANTE` o `MOVIMIENTO` origen según modalidad (`MOV-014`, `GAS-003`, `DEU-004`, `DEU-012`), pagador/asociación derivados desde `MOVIMIENTO` origen en `Devolución de gasto` (`GAS-003`, `MOV-014`), marcas `A reponer` y `Anticipo` derivadas de la existencia de `PRESTAMO_INTERNO` en estado lógico `Vigente` sin booleanos redundantes en `MOVIMIENTO` (`DEU-004`, `DEU-008`, `DEU-009`, `DL-A2`) | Detección/confirmación de posibles duplicados (`MOV-011`), filtros de consulta (`MOV-012`, `MOV-015`) |
| `GAS` | `GASTO_HISTORICO`; el resto de operaciones se expresa en `MOVIMIENTO` y sus vínculos (`MOV-014`); `DESGLOSE_CUOTA_EXTERNA` pertenece a `DEU` | Gasto neto (`Expenses.NetByClassification`, `GAS-002`), capacidad devuelta (`Expenses.ReturnCapacity`, `GAS-003`) | Prevalidaciones y confirmaciones previas (`PF-005`, `PF-009`, `PF-017`, `PF-018`) |
| `GAS-CMP` | `REGLA_REPARTO_PARTICIPANTE` | `Coste común`, `Remanente`, cuotas e indicadores de reparto (`GAS-CMP-001`, `GAS-CMP-003`, `DEU-007`) | Previsualizaciones previas al ajuste o cierre (`PF-008`) |
| `ING` | Ninguno propio (`D2`; `Income.Recognize` se expresa en `MOVIMIENTO`) | Reconocimiento económico y compatibilidad (`ING-001`) | — |
| `TRA` | Ninguno propio (`D2`; `Transfers.ExecuteOrdinary` se expresa en `MOVIMIENTO`) | Reconocimiento de traslado interno (`TRA-001`) | — |
| `INV` | `ACTIVO_INVERSION`, `VALORACION_MANUAL`, `CAPITAL_ANTERIOR_POSICION`; `Investments.ValidateOperation` se expresa en `MOVIMIENTO` y usa el catálogo `ACTIVO_INVERSION` | Existencia de posiciones (`INV-002`), valoración efectiva (`INV-003`), resultado económico y rentabilidad (`Investments.Result`, `INV-005`), agregación y completitud (`Investments.PortfolioPositionAtDate`, `INV-006`) | Valoración por fecha (`Investments.AssetValuationAtDate`, `INV-002`..`INV-004`), catálogo de activos (`Investments.ManageAssets`, `INV-007`) y advertencias previas (`INV-007`) |
| `DEU` | `DEUDA_EXTERNA`, `DESGLOSE_CUOTA_EXTERNA`, `PRESTAMO_INTERNO`, `OBLIGACION_COMPARTIDA_PADRE`, `OBLIGACION_COMPARTIDA_HIJA`, relación `PARTIDA`–`DEUDA_EXTERNA`; `Debts.ValidateExtraordinaryAmortization` valida el vínculo de `MOVIMIENTO` con `DEUDA_EXTERNA` y su estado | `Capital pendiente`, `Pendiente interno`, `Cobertura neta`, importes y situaciones derivadas —incluidas `A reponer` y `Anticipo` desde `PRESTAMO_INTERNO` en estado lógico `Vigente`, sin booleanos redundantes en `MOVIMIENTO`— (`Debts.PositionsAtDate`, `DEU-004`, `DEU-007`..`DEU-010`, `DL-A2`), navegación de liquidaciones (`Debts.RegisterInternalRepayment`, `Debts.RegisterSharedSettlement`, `DEU-011`, `DEU-012`) vía `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`1:0..1`) | Evaluaciones previas (`CUE-008`, `CIC-014`, `DEU-008`, `DEU-012`); dependencias para desactivar cuentas (`Debts.ValidateAccountDependencies`, `DEU-009`) |
| `CLA` | `CATEGORIA`, `SUBCATEGORIA`, `DETALLE` | `CATEGORIA` derivada desde `SUBCATEGORIA` (`CLA-003`), consulta de uso de `DETALLE` (`CLA-007`) | Prevalidaciones de reorganización (`CLA-004`, `CLA-007`) |
| `PLA` | `PARTIDA`, `PLANIFICACION_CICLO` *(incluye la instancia global única sin `CICLO` para borrador anticipado, `PLA-006`, `PLA-013`)*, `LINEA_PLANIFICACION`, `PREVISION_PARTIDA_PADRE` *(vigentes sin vínculo a `PLANIFICACION_CICLO`, y propuestas vinculadas a la instancia borrador sin `CICLO`, `PLA-007`, `PLA-013`)*, `LINEA_PREVISION_HIJA` | Consumo neto por `PARTIDA` (`Planning.BudgetItemConsumption`, `PLA-004`), vista anual derivada y sugerencia `P/N` (`PLA-007`, `PLA-013`), ejecución real de financiación (`PLA-009`, `PLA-010`), márgenes de planificación (`Planning.PlanMargins`, `PLA-011`), seguimiento presupuestario de Comida (`Planning.FoodBudgetTracking`, `PLA-012`), estimación de gasto histórico y real (`Planning.EstimateExpenseForecast`, `PLA-014`) | Advertencia previa de `PLA-009` en `PF-010`, selección de resolución del borrador anticipado en `PF-001` (`PLA-013`) |
| `NOM` | `PAGA` (incluido el neto histórico acreditado cuando aplica, `NOM-006`) y relación `1:1` con `MOVIMIENTO` (`NOM-005`) | Neto resuelto (`NOM-006`, `NOM-007`), derivados salariales/fiscales (`NOM-008`) y seguimiento fiscal anual (`Payroll.AnnualTaxSummary`, `NOM-009`) | — |
| `INF` | **Ninguno** (`INF-003`, `INF-009`, `D3`) | Resumen de ciclo y periodo (`Reports.CycleAndPeriodSummary`, `INF-001`..`INF-005`, `INF-009`), flujo de caja (`Reports.CashFlow`, `INF-011`), meses de cobertura (`Reports.CoverageMonths`, `INF-009`, `INF-010`), resumen de posiciones (`Reports.PositionsSummary`, `INF-003`, `INF-004`, `INF-009`, `INF-012`), vista de pendientes (`Reports.PendingOverview`, `INF-003`, `INF-008`, `INF-009`), seguimiento de Comida (`Reports.FoodTrackingView`, `INF-006`), seguimiento de inversiones (`Reports.InvestmentsView`, `INF-007`) y consultas dinámicas (`Reports.DynamicQuery`, `INF-001`..`INF-005`, `INF-009`, `INF-013`), todo derivado en vivo | Filtros y parámetros de consulta (`INF-013`) |

*(Las confirmaciones humanas intermedias entre la prevalidación en solo lectura y la transacción atómica final son siempre efímeras conforme a `D4`.)*

### 2.5 Diagrama Entidad-Relación conceptual

Diagrama estrictamente conceptual (**30 entidades**, **52 relaciones**, sin atributos, columnas, tipos, claves físicas ni índices).

```mermaid
erDiagram
    CICLO ||--o{ REGISTRO_VALIDACION_CICLO : "registra"
    CICLO |o--o| PLANIFICACION_CICLO : "planifica"
    PARAMETROS_CICLO {}

    ENTIDAD_FINANCIERA |o--o{ CUENTA : "agrupa"

    TIPO_MOVIMIENTO ||--o{ SUBTIPO_MOVIMIENTO : "contiene"
    TIPO_MOVIMIENTO ||--o{ MOVIMIENTO : "tipifica"
    SUBTIPO_MOVIMIENTO |o--o{ MOVIMIENTO : "especializa"

    CUENTA |o--o{ MOVIMIENTO : "origen"
    CUENTA |o--o{ MOVIMIENTO : "destino"
    CUENTA |o--o{ MOVIMIENTO : "cartera_inversion"
    CUENTA ||--o{ VALORACION_MANUAL : "valora_cartera"
    CUENTA ||--o{ CAPITAL_ANTERIOR_POSICION : "declara_cartera"
    CUENTA |o--o{ LINEA_PLANIFICACION : "destino_exclusivo"

    ACTIVO_INVERSION |o--o{ MOVIMIENTO : "activo_operado"
    ACTIVO_INVERSION ||--o{ VALORACION_MANUAL : "valora_activo"
    ACTIVO_INVERSION ||--o{ CAPITAL_ANTERIOR_POSICION : "declara_activo"

    CATEGORIA ||--o{ SUBCATEGORIA : "organiza"
    CATEGORIA ||--o{ DETALLE : "habilita"
    SUBCATEGORIA |o--o{ MOVIMIENTO : "clasifica"
    SUBCATEGORIA ||--o{ GASTO_HISTORICO : "clasifica_historico"
    SUBCATEGORIA ||--o{ AGRUPADOR : "clasifica_heredable"
    DETALLE |o--o{ MOVIMIENTO : "detalla"
    DETALLE |o--o{ GASTO_HISTORICO : "detalle_historico"
    DETALLE |o--o{ AGRUPADOR : "detalla_heredable"

    PARTIDA |o--o{ PARTIDA : "padre_hija"
    PARTIDA |o--o{ MOVIMIENTO : "imputa"
    PARTIDA |o--o{ GASTO_HISTORICO : "imputa_historico"
    PARTIDA |o--o{ AGRUPADOR : "imputa_heredable"
    PARTIDA }o--o| DEUDA_EXTERNA : "asocia_externa"
    PARTIDA ||--o{ LINEA_PLANIFICACION : "planifica"
    PARTIDA ||--o{ PREVISION_PARTIDA_PADRE : "preve_padre"
    PARTIDA ||--o{ LINEA_PREVISION_HIJA : "preve_hija"

    PLANIFICACION_CICLO ||--o{ LINEA_PLANIFICACION : "incluye"
    PLANIFICACION_CICLO |o--o{ PREVISION_PARTIDA_PADRE : "propone_prevision_borrador"
    PLANIFICACION_CICLO |o--o{ MOVIMIENTO : "origina_pendiente"
    PREVISION_PARTIDA_PADRE ||--o{ LINEA_PREVISION_HIJA : "desglosa"

    MOVIMIENTO |o--o{ MOVIMIENTO : "padre_split"
    MOVIMIENTO |o--o{ MOVIMIENTO : "origen_devolucion_gasto"
    MOVIMIENTO |o--o| MOVIMIENTO : "origen_financiacion"
    MOVIMIENTO ||--o| DESGLOSE_CUOTA_EXTERNA : "desglosa_cuota"
    MOVIMIENTO ||--o| PRESTAMO_INTERNO : "origina_interno"
    DEUDA_EXTERNA |o--o{ MOVIMIENTO : "amortizacion_extraordinaria"
    PRESTAMO_INTERNO |o--o{ MOVIMIENTO : "liquida_interno"

    AGRUPADOR |o--o{ MOVIMIENTO : "agrupa"
    AGRUPADOR ||--o{ ASOCIACION_AGRUPADOR_PARTICIPANTE : "asocia"
    PARTICIPANTE ||--o{ ASOCIACION_AGRUPADOR_PARTICIPANTE : "participa"
    ASOCIACION_AGRUPADOR_PARTICIPANTE |o--o{ MOVIMIENTO : "pagador_o_operacion_participante"

    AGRUPADOR ||--o{ REGLA_REPARTO_PARTICIPANTE : "acuerdo_reparto"
    ASOCIACION_AGRUPADOR_PARTICIPANTE |o--o| REGLA_REPARTO_PARTICIPANTE : "cuota_tercero"

    AGRUPADOR ||--o| OBLIGACION_COMPARTIDA_PADRE : "padre_compartido"
    OBLIGACION_COMPARTIDA_PADRE ||--o{ OBLIGACION_COMPARTIDA_HIJA : "agrupa_hijos"
    ASOCIACION_AGRUPADOR_PARTICIPANTE ||--o| OBLIGACION_COMPARTIDA_HIJA : "obligacion_por_par"

    PAGA |o--o| MOVIMIENTO : "asocia_ingreso"
```

> **Notas de cardinalidad condicional e invariantes conceptuales:**
> - **Cardinalidad condicional en `padre_split` (`MOV-002`):** la cardinalidad general sobre `MOVIMIENTO` es `0..1 : 0..*`; la cardinalidad condicional aplicable a un `Split` en estado `Activo` se rige por `MOV-002`.
> - **Cardinalidad condicional en `padre_compartido` (`DEU-004`):** la cardinalidad general sobre `AGRUPADOR` es `1 : 0..1`, siendo **`1:1` para todo `AGRUPADOR` de naturaleza `Compartido`** (`DEU-004`; ausente cuando es `Normal`, `MOV-017`). Las demás restricciones de elegibilidad por tipo/subtipo o naturaleza de entidad se rigen por `MOV-003`, `MOV-006`, `MOV-014`, `MOV-017`, `DEU-001`, `DEU-004` y `PLA-001`.
> - **Aislamiento condicional del borrador anticipado (`PLA-006`..`PLA-009`, `PLA-011`, `PLA-013`, `DM-5a`, `DM-5b`, `DL-B2`):** en `CICLO |o--o| PLANIFICACION_CICLO` existe como máximo una instancia global sin `CICLO` (borrador anticipado), sujeta a aislamiento funcional y sin relación `PLANIFICACION_CICLO |o--o{ MOVIMIENTO` (`PLA-008`, `PLA-009`, `PLA-013`). En `PLANIFICACION_CICLO |o--o{ PREVISION_PARTIDA_PADRE`, el vínculo se reserva exclusivamente a esa instancia sin `CICLO` y permanece ausente en las previsiones vigentes (`DM-5b`), manteniendo el aislamiento hasta su incorporación atómica al crear el primer ciclo en la operativa ordinaria (`Cycles.CreateCycle`) o durante la importación inicial (`PF-017`, `Cycles.ImportHistoricalCycle`), y al cerrar y abrir un ciclo posterior (`PF-001`, `Cycles.CloseAndOpen`), con actualización de las previsiones existentes sin duplicidades ni solapamientos (`PLA-007`, `PLA-013`, `DL-B2`).
> - **Invariante de fuente única persistida y exclusividad mutua de pertenencia a `AGRUPADOR` en `MOVIMIENTO` (`MOV-014`, `MOV-017`, `MOV-018`, `GAS-003`, `DEU-004`, `DEU-012`, `DM-8a`):** `AGRUPADOR |o--o{ MOVIMIENTO` y `ASOCIACION_AGRUPADOR_PARTICIPANTE |o--o{ MOVIMIENTO` son **mutuamente excluyentes por modalidad**, sin relación directa `OBLIGACION_COMPARTIDA_HIJA`–`MOVIMIENTO`: `AGRUPADOR |o--o{ MOVIMIENTO` solo para gastos propios imputados directamente sin tercero (`MOV-014`, `MOV-017`); `ASOCIACION_AGRUPADOR_PARTICIPANTE |o--o{ MOVIMIENTO` solo para compras de tercero (`Pagado por`), `Aportación a gasto` (`Normal` y `Compartido`) y `Reembolso a participante`, derivando `AGRUPADOR` y resolviendo de forma única la obligación hija en `Compartido` vía `ASOCIACION_AGRUPADOR_PARTICIPANTE ||--o| OBLIGACION_COMPARTIDA_HIJA` (`MOV-014`, `MOV-018`, `DEU-004`, `DEU-012`); y `MOVIMIENTO |o--o{ MOVIMIENTO` (`origen_devolucion_gasto`) como fuente única para `Devolución de gasto`, derivando pertenencia a `AGRUPADOR` y pagador/asociación del `Gasto` original sin duplicarlos (`MOV-014`, `GAS-003`). `PRESTAMO_INTERNO |o--o{ MOVIMIENTO` se conserva para `Devolución de préstamo` (`DEU-011`) y el vínculo explícito opcional de `Aportación a gasto` a `DEU · Interna` (`DEU-012`).
> - **Invariante de coherencia y unicidad en el modelo compartido (`GAS-CMP-001`, `DEU-001`, `MOV-018`, `DM-4`):** (a) `ASOCIACION_AGRUPADOR_PARTICIPANTE` es única por par `(AGRUPADOR, PARTICIPANTE)`; (b) en `REGLA_REPARTO_PARTICIPANTE`, cuando referencia `ASOCIACION_AGRUPADOR_PARTICIPANTE` ambas pertenecen al mismo `AGRUPADOR` `Compartido` (`0..1 : 0..1`), y cuando no referencia asociación de tercero (regla del propietario) existe como máximo una regla por `AGRUPADOR` `Compartido`; (c) en `OBLIGACION_COMPARTIDA_HIJA`, el `AGRUPADOR` de `OBLIGACION_COMPARTIDA_PADRE` y el de `ASOCIACION_AGRUPADOR_PARTICIPANTE` coinciden, con una única obligación hija estable por par `(AGRUPADOR, PARTICIPANTE)`.
> - **Distinción `origen_financiacion` frente a `liquida_interno` (`GAS-004`, `DEU-011`, `DEU-012`, `DL-A3`):** `MOVIMIENTO |o--o| MOVIMIENTO : "origen_financiacion"` (`0..1 : 0..1`) limita a como máximo una transferencia de financiación por gasto (`GAS-004`, `DL-A3`), mientras que `PRESTAMO_INTERNO |o--o{ MOVIMIENTO : "liquida_interno"` (`0..1 : 0..*`) se mantiene para múltiples reposiciones posteriores (`DEU-011`, `DEU-012`).
> - En el modelo lógico (sección 3) estos invariantes se concretan mediante claves/restricciones compuestas, exclusividad condicional, unicidad condicional o invariantes equivalentes de integridad dentro del almacén ACID (`D4`).

### 2.6 Cobertura de dominios y entidades conceptuales

Cobertura de `12` dominios + `GAS-CMP`: `123` requisitos activos, `86` capacidades, `18` Process Flows y `30` entidades conceptuales persistidas.

| Prefijo | Dominio / Subdominio | Requisitos activos | Capacidades | Procesos principales | Entidades conceptuales persistidas | Resultados solo derivados en vivo | Estado |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `CIC` | Ciclos | 22 (`CIC-001`..`CIC-022`) | 9 | `PF-001`, `PF-014`, `PF-017` *(y soporte transversal)* | `CICLO`, `REGISTRO_VALIDACION_CICLO`, `PARAMETROS_CICLO` | `CIC-014`, `CIC-016`, `CIC-017`, `CIC-020`..`CIC-022` *(efímero `CIC-005`)* | Cubierto |
| `CUE` | Cuentas | 10 (`CUE-001`..`CUE-010`) | 7 | `PF-001`, `PF-002`, `PF-006`, `PF-010`, `PF-011` | `ENTIDAD_FINANCIERA`, `CUENTA` | `CUE-006`, `CUE-010` | Cubierto |
| `MOV` | Movimientos | 18 (`MOV-001`..`MOV-018`) | 10 | `PF-002`..`PF-004`, `PF-006`, `PF-008` | `TIPO_MOVIMIENTO`, `SUBTIPO_MOVIMIENTO`, `MOVIMIENTO`, `AGRUPADOR`, `PARTICIPANTE`, `ASOCIACION_AGRUPADOR_PARTICIPANTE` | `MOV-002`, `MOV-011`, `MOV-016`, `MOV-017` | Cubierto |
| `GAS` | Gastos | 5 (`GAS-001`..`GAS-005`) | 6 | `PF-002`..`PF-005`, `PF-009`, `PF-017`, `PF-018` | `GASTO_HISTORICO`, `MOVIMIENTO` | `GAS-002`, `GAS-003`, `GAS-005` | Cubierto |
| `GAS-CMP` | Gastos compartidos *(submódulo de `GAS`)* | 4 (`GAS-CMP-001`..`GAS-CMP-004`) | 3 | `PF-002`..`PF-004`, `PF-008`, `PF-009`, `PF-016` | `REGLA_REPARTO_PARTICIPANTE` | `GAS-CMP-001`, `GAS-CMP-003` | Cubierto |
| `ING` | Ingresos *(módulo ligero)* | 1 (`ING-001`) | 1 | `PF-002`, `PF-003`, `PF-013` | Ninguna propia (`D2`) | `ING-001` | Cubierto |
| `TRA` | Transferencias *(módulo ligero)* | 1 (`TRA-001`) | 1 | `PF-002`, `PF-005`, `PF-006`, `PF-010` | Ninguna propia (`D2`) | `TRA-001` | Cubierto |
| `INV` | Inversiones | 7 (`INV-001`..`INV-007`) | 7 | `PF-001`..`PF-003`, `PF-011` | `ACTIVO_INVERSION`, `VALORACION_MANUAL`, `CAPITAL_ANTERIOR_POSICION` | `INV-002`, `INV-003`, `INV-005`, `INV-006` | Cubierto |
| `DEU` | Préstamos y Deudas | 12 (`DEU-001`..`DEU-012`) | 8 | `PF-001`..`PF-010`, `PF-012`, `PF-016` | `DEUDA_EXTERNA`, `DESGLOSE_CUOTA_EXTERNA`, `PRESTAMO_INTERNO`, `OBLIGACION_COMPARTIDA_PADRE`, `OBLIGACION_COMPARTIDA_HIJA` | `DEU-007`, `DEU-009`, `DEU-010` | Cubierto |
| `CLA` | Clasificación | 7 (`CLA-001`..`CLA-007`) | 6 | `PF-002`, `PF-003`, `PF-008`, `PF-012` | `CATEGORIA`, `SUBCATEGORIA`, `DETALLE` | `CLA-003`, `CLA-007` | Cubierto |
| `PLA` | Planificación | 14 (`PLA-001`..`PLA-014`) | 16 | `PF-001`, `PF-002`, `PF-006`, `PF-010`, `PF-015` | `PARTIDA`, `PLANIFICACION_CICLO`, `LINEA_PLANIFICACION`, `PREVISION_PARTIDA_PADRE`, `LINEA_PREVISION_HIJA` | `PLA-004`, `PLA-007`, `PLA-009`..`PLA-012`, `PLA-014` | Cubierto |
| `NOM` | Nómina | 9 (`NOM-001`..`NOM-009`) | 4 | `PF-003`, `PF-004`, `PF-013` | `PAGA` | `NOM-006`..`NOM-009` | Cubierto |
| `INF` | Informes | 13 (`INF-001`..`INF-013`) | 8 | Consultas en vivo (`INF-003`, `INF-009`) | Ninguna propia (`INF-003`, `D3`) | `INF-001`..`INF-013` | Cubierto |

*(Los 5 procesos solo presentes en el índice —`PF-011`, `PF-013`, `PF-014`, `PF-015`, `PF-018`— quedan cubiertos por sus dominios propietarios.)*

## 3. Modelo lógico

Modelo lógico de las **30 entidades** persistentes, agnóstico de motor en sus tipos y restricciones lógicas, con nomenclatura `snake_case` de atributos y claves foráneas. Incluye la confirmación de **0 entidades persistidas propias** para `ING`, `TRA` e `INF`; `GAS` conserva su entidad `GASTO_HISTORICO` y la exclusión explícita de `NOM-012` por `D6`.

### 3.1 Vocabulario, tipos lógicos y convenciones

Tipos lógicos: `Id` · `Code` · `Text` · `MoneyEUR` · `Decimal` · `Integer` · `Boolean` · `CivilDate` · `YearMonth` · `InstantUTC` · `Enum(...)`.

- **Identidad y puerto `D3`:** todo `Id` primario es estable, inmutable y no reutilizable, emitido mediante el puerto de generación de identificadores (`D3`).
- **Ausencia explícita (`D5`, `CUE-010`, `INF-001`):** todo atributo `Opcional` o `Condicional` admite ausencia explícita distinta de cero, de `false` y de cadena vacía.
- **Tipos lógicos y temporales (`D5`):** `MoneyEUR` preserva exactitud al céntimo; `CivilDate` y `YearMonth` permanecen separados de `InstantUTC`.
- **Notación `norm(x)`:** operador lógico versionado (`CUE-004`, `CLA-007`, `MOV-018`). `norm-v1` acepta texto UTF-8 válido, devuelve `NULL` para `NULL`, recorta únicamente tabulación, LF, VT, FF, CR y espacio ASCII (`U+0009`–`U+000D`, `U+0020`) en los extremos, normaliza el resultado a NFD, aplica Unicode Default Full Case Folding independiente del locale, elimina únicamente `U+0301` (acento agudo combinante) y normaliza el resultado a NFC. Por ejemplo, `U+01F0` → `U+006A U+030C` → NFC `U+01F0`; `U+00E9` y `U+0065 U+0301` producen `U+0065`; `José` y `Jose` producen `jose`; `Málaga` y `Malaga` producen `malaga`; `Peña` y `Pena` producen respectivamente `peña` y `pena`; la `ñ`, la diéresis y los demás signos diacríticos se conservan. `U+03B1 U+0345 U+0301` y `U+03B1 U+0301 U+0345` producen ambas `U+03B1 U+03B9` tras la secuencia completa. Los espacios interiores se conservan. `norm()` solo genera una representación interna para comparar y no sustituye el texto original almacenado o presentado. La implementación y su versión de los datos Unicode forman parte de `norm-v1` y quedan fijadas e identificadas; una salida distinta requiere un ID nuevo, migración y reconstrucción de los índices afectados. La unicidad funcional sobre `norm(nombre)` no persiste una columna derivada redundante (`DL-B4`).
- **Convención de superclaves:** los pares compuestos que incluyen una clave primaria (`(subcategoria_id, categoria_id)`, `(detalle_id, categoria_id)`, `(tipo_movimiento_code, subtipo_movimiento_code)`, `(asociacion_id, agrupador_id)`, `(obligacion_padre_id, asociacion_participante_id)`) son **superclaves** —mecanismo opcional del diseño físico, **no** claves candidatas mínimas ni referencias compuestas exigidas por el modelo lógico—. La coherencia de ámbito se expresa como invariante lógico explícito.
- **Nomenclatura y coherencia:** todos los atributos y claves foráneas usan `snake_case`; las claves primarias son `<entidad>_id` y las referencias `<entidad_referenciada>_id`. `PRESTAMO_INTERNO` incluye `movimiento_origen_id` y `estado_logico`; `MOVIMIENTO.confirmado_en` (`InstantUTC`, `Opcional`, inmutable una vez fijado; `MOV-013`, `PLA-008`, `D5`) es la base literal de la irreversibilidad `PLA-008`; el invariante lógico de coincidencia de `agrupador_id` vincula `ASOCIACION_AGRUPADOR_PARTICIPANTE` con `REGLA_REPARTO_PARTICIPANTE` y `OBLIGACION_COMPARTIDA_HIJA`. Las decisiones `DL-B1..DL-B5` no añaden atributos ni entidades.

### 3.2 Dominio `CIC` (3 entidades)

#### `CICLO`

- **Identificadores y claves candidatas:**
  - PK: `ciclo_id` (`Id`, estable, inmutable, no reutilizable; `CIC-018`, `D3`).
  - Clave candidata única 1: `fecha_inicio` (`CivilDate`; `CIC-018`).
  - Clave candidata única 2: `mes_financiado` (`YearMonth`; `CIC-015`).
  - Cardinalidad condicional de apertura: si `CICLO` no está vacío, existe **exactamente una** instancia con `estado_temporal = Abierto` (la de mayor `fecha_inicio`) y el resto permanece en `estado_temporal = Cerrado` (`CIC-014`, `CIC-018`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `ciclo_id` | `Id` | Obligatorio | Inmutable | `CIC-018`, `D3` |
| `fecha_inicio` | `CivilDate` | Obligatorio | Inmutable | `CIC-014`, `CIC-018` |
| `mes_financiado` | `YearMonth` | Obligatorio | Inmutable | `CIC-015`, `CIC-018` |
| `estado_temporal` | `Enum(Abierto, Cerrado)` | Obligatorio | Condicional según `CIC-006` | `CIC-006`, `CIC-014` |
| `estado_validacion` | `Enum(Sin validar, Validado, Pendiente de revisión)` | Obligatorio | Condicional según `CIC-006`, `CIC-011`, `CIC-012` | `CIC-006`, `CIC-011`, `CIC-012`, `DM-6` |

- **Referencias, cardinalidades y política de borrado:**
  - Entrante `1 : 0..*` desde `REGISTRO_VALIDACION_CICLO` (`ciclo_id`, sin borrado en cascada; `CIC-007`).
  - Entrante `0..1 : 0..1` desde `PLANIFICACION_CICLO` (según el modelo lógico; `DM-5a`, `PLA-006`, `PLA-013`).
  - Sin vínculo persistido hacia `MOVIMIENTO`, `PREVISION_PARTIDA_PADRE` ni `PRESTAMO_INTERNO` (`CIC-015`, `CIC-017`, `PLA-007`, `DEU-002`, `NOM-003`).
  - Borrado físico **prohibido** (`CIC-018`). Transiciones de `estado_temporal` según `CIC-006`.
- **Restricciones de integridad y concurrencia (`D4`):**
  - Combinaciones admitidas de `(estado_temporal, estado_validacion)` y ausencia de atributo de procedencia conforme a `CIC-006`.
  - Invariante entre filas (`CIC-014`, `CIC-015`, `CIC-018`): monotonía estricta de `mes_financiado` respecto a `fecha_inicio`; cuando `CICLO` no está vacío, **exactamente** la instancia con mayor `fecha_inicio` tiene `estado_temporal = Abierto` y todas las demás tienen `estado_temporal = Cerrado` (`CIC-014`, `CIC-018`).
  - Concurrencia (`D4`, `CIC-013`, `CIC-014`, `PF-001`): `Cycles.CreateCycle` protege la consulta de ausencia (`CICLO` vacío, *phantom read*); `Cycles.CloseAndOpen` serializa la instancia `Abierto`, `PARAMETROS_CICLO` (`dia_limite_mes_financiado`), `PLANIFICACION_CICLO` (`PLA-013`) y las consultas de ausencia en el intervalo de corte (`CIC-014`) sobre `MOVIMIENTO`, `VALORACION_MANUAL`, `CUENTA`, `DEUDA_EXTERNA`/`PRESTAMO_INTERNO` y `PLANIFICACION_CICLO` (*phantom reads*); `Cycles.MarkPending` y `Cycles.ValidateCycle` serializan actualizaciones sobre `estado_validacion` (`CIC-006`, `CIC-011`, `CIC-012`).
- **Fuente única de verdad:** no persiste `fecha_fin` (`CIC-014`), `duracion_real` ni proyección (`CIC-016`), `ciclo_actual` (`CIC-020`), `numero_revision` vigente (`CIC-007`), declaración sin hechos (`CIC-021`), ventana de modificación (`CIC-022`), ni contrastes bancarios (`CIC-005`).

#### `REGISTRO_VALIDACION_CICLO`

- **Identificadores y claves candidatas:**
  - PK: `registro_validacion_id` (`Id`, estable, inmutable, no reutilizable; `CIC-007`, `D3`).
  - Clave candidata única: `(ciclo_id, numero_revision)` (`CIC-007`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `registro_validacion_id` | `Id` | Obligatorio | Inmutable | `CIC-007`, `D3` |
| `ciclo_id` | `Id` | Obligatorio | Inmutable | `CIC-007`, `CIC-018` |
| `numero_revision` | `Integer` | Obligatorio | Inmutable | `CIC-007` |
| `revisor_id` | `Text` | Obligatorio | Inmutable | `CIC-007`, `D5` |
| `instante_validacion` | `InstantUTC` | Obligatorio | Inmutable | `CIC-007`, `D5` |
| `motivo_revalidacion` | `Text` | Condicional según `CIC-006`, `CIC-007`, `CIC-010` | Inmutable | `CIC-007`, `CIC-010` |

- **Referencias, cardinalidades y política de borrado:**
  - Saliente `1 : 0..*` (`ciclo_id` → `CICLO`, restricción referencial estricta; `CIC-007`, `CIC-018`).
  - **Append-only estrictamente inmutable:** prohibida toda actualización, anulación o borrado físico (`CIC-007`).
- **Restricciones de integridad y concurrencia (`D4`):**
  - `numero_revision >= 1` (`CIC-007`); obligatoriedad, ausencia y no vacuidad de `motivo_revalidacion` condicionadas según `CIC-006`, `CIC-007` y `CIC-010`.
  - Concurrencia (`D4`): serialización por `ciclo_id` en `Cycles.ValidateCycle` / `Cycles.CloseAndOpen` para asignación correlativa de `numero_revision` sin colisiones ni *phantom reads*.
- **Fuente única de verdad:** no persiste `tipo_acto`, copias de `fecha_inicio`/`fecha_fin` (`CIC-014`, `CIC-018`), importes bancarios de contraste (`CIC-005`), ni modificaciones de hechos/catálogos (`CIC-007`).

#### `PARAMETROS_CICLO`

- **Identificadores y claves candidatas:**
  - PK: `parametros_id` (`Code`, singleton global fijo; `CIC-015`, `CIC-016`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `parametros_id` | `Code` | Obligatorio | Inmutable | `CIC-015`, `CIC-016` |
| `dia_limite_mes_financiado` | `Integer` | Obligatorio | Editable | `CIC-015`, `DL-A4` |
| `duracion_provisional_dias` | `Integer` | Obligatorio | Editable | `CIC-016` |

- **Referencias, cardinalidades y política de borrado:**
  - Sin relaciones con otras entidades (§2.3). Borrado físico **prohibido**.
- **Restricciones de integridad y concurrencia (`D4`):**
  - Singleton único (`1` sola fila); dominio entero `[1..31]` y valor por defecto de `dia_limite_mes_financiado` según `CIC-015` y `DL-A4`; dominio entero y valor por defecto de `duracion_provisional_dias` según `CIC-016`.
  - Concurrencia (`D4`): `Cycles.CreateCycle` y `Cycles.CloseAndOpen` leen `dia_limite_mes_financiado` dentro de la transacción ACID frente a `Cycles.ConfigureParameters` (`CIC-015`, `CIC-019`).
- **Fuente única de verdad:** no contiene la zona horaria del sistema (`CIC-020`, `D3`, `D5`), ni `mes_financiado` o proyecciones de ciclos existentes (`CIC-015`, `CIC-016`).

### 3.3 Dominio `CUE` (2 entidades)

#### `ENTIDAD_FINANCIERA`

- **Identificadores y claves candidatas:**
  - PK: `entidad_financiera_id` (`Id`, estable, inmutable, no reutilizable; `CUE-004`, `D3`).
  - Clave candidata única funcional: `norm(nombre)` global (`CUE-004`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `entidad_financiera_id` | `Id` | Obligatorio | Inmutable | `CUE-004`, `D3` |
| `nombre` | `Text` | Obligatorio | Editable | `CUE-004`, `CUE-007` |

- **Referencias, cardinalidades y política de borrado:**
  - Entrante `0..1 : 0..*` desde `CUENTA` (`entidad_financiera_id`, sin borrado en cascada; `CUE-004`).
  - Catálogo sin atributo de estado operativo (`CUE-004`); restricción referencial ante borrado mientras existan cuentas asociadas.
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre` no vacío tras recorte (`CUE-004`, `CUE-007`); unicidad persistente sobre `norm(nombre)` frente a *phantom reads* (`CUE-004`, `D4`).
- **Fuente única de verdad:** no persiste `nombre_normalizado` redundante, recuentos ni saldos agregados (`CUE-006`).

#### `CUENTA`

- **Identificadores y claves candidatas:**
  - PK: `cuenta_id` (`Id`, estable, inmutable, no reutilizable; `CUE-001`, `D3`).
  - Unicidad condicional de sistema: exactamente **1** instancia reservada con `naturaleza = Exterior` (`CUE-002`, `DM-6`).
  - `nombre` **no** es clave única (`CUE-001`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `cuenta_id` | `Id` | Obligatorio | Inmutable | `CUE-001`, `CUE-002`, `D3` |
| `nombre` | `Text` | Obligatorio | Condicional según `CUE-002` | `CUE-001`, `CUE-002` |
| `naturaleza` | `Enum(Efectivo, Cartera de inversión, Exterior)` | Obligatorio | Condicional según `CUE-002`, `CUE-009` | `CUE-002`, `CUE-003`, `CUE-009` |
| `estado` | `Enum(Activa, Inactiva)` | Condicional según `CUE-002` | Condicional según `CUE-002` | `CUE-002`, `CUE-004`, `CUE-008` |
| `liquidez` | `Boolean` | Condicional según `CUE-002`, `CUE-004` | Condicional según `CUE-002` | `CUE-002`, `CUE-004` |
| `pockets` | `Boolean` | Condicional según `CUE-002`, `CUE-004` | Condicional según `CUE-002` | `CUE-002`, `CUE-004` |
| `permite_salida_exterior` | `Boolean` | Condicional según `CUE-002`, `CUE-004` | Condicional según `CUE-002` | `CUE-002`, `CUE-004` |
| `comprobar_al_validar_ciclo` | `Boolean` | Condicional según `CUE-002`, `CUE-004` | Condicional según `CUE-002` | `CUE-004`, `CIC-005` |
| `finalidad` | `Enum(Ahorro, Gastos planificados, Inversión)` | Opcional | Condicional según `CUE-002`, `CUE-004` | `CUE-004`, `CUE-010` |
| `entidad_financiera_id` | `Id` | Opcional | Condicional según `CUE-002` | `CUE-004` |
| `saldo_apertura` | `MoneyEUR` | Opcional | Condicional según `CUE-002`, `CUE-005` | `CUE-005`, `CUE-007`, `CUE-010` |
| `fecha_apertura` | `CivilDate` | Condicional según `CUE-002`, `CUE-005` (Opcional en `naturaleza = Cartera de inversión`; `DL-A4`) | Condicional según `CUE-002`, `CUE-005` | `CUE-005`, `CUE-007`, `MOV-007`, `CUE-010`, `DL-A4` |

- **Referencias, cardinalidades y política de borrado:**
  - Saliente `0..1 : 0..*` (`entidad_financiera_id` → `ENTIDAD_FINANCIERA`; `CUE-004`).
  - Entrantes desde `MOVIMIENTO`: `cuenta_origen_id` (`0..1 : 0..*`), `cuenta_destino_id` (`0..1 : 0..*`), `cartera_inversion_id` (`0..1 : 0..*`).
  - Entrantes desde otros dominios del modelo lógico: `VALORACION_MANUAL` (`1 : 0..*`), `CAPITAL_ANTERIOR_POSICION` (`1 : 0..*`), `LINEA_PLANIFICACION` (`0..1 : 0..*`).
  - Borrado físico **prohibido** (`CUE-008`). Restricciones de gestión de la instancia reservada `Exterior` según `CUE-002`.
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre` no vacío tras recorte (`CUE-001`, `CUE-007`).
  - Aplicabilidad y ausencia de atributos operativos, informativos y de apertura por `naturaleza` según `CUE-002`, `CUE-004`, `CUE-005` y `CUE-006`; dominio y precisión de `saldo_apertura` según `CUE-007`; aplicabilidad de `fecha_apertura` con `Opcional` explícita en `naturaleza = Cartera de inversión` (`DL-A4`) y condicional según `naturaleza` en los demás casos (`CUE-002`, `CUE-005`).
  - Concurrencia (`D4`): `Accounts.SetStatus` protege consultas de ausencia (*phantom reads*) sobre `MOVIMIENTO`, `LINEA_PLANIFICACION` (`PLA-010`) y `PRESTAMO_INTERNO` (`CUE-008`, `DEU-009`); `Accounts.Update` protege consultas de ausencia (*phantom reads*) sobre `MOVIMIENTO` respecto a `fecha_apertura` (`CUE-005`, `MOV-007`) y sobre usos previos en `MOV`/`INV` antes de mutar `naturaleza` (`CUE-009`).
- **Fuente única de verdad:** no persiste `saldo_actual`, posiciones históricas, `liquidez`, `pockets` calculados ni historial de estados operativos (`CUE-006`, `CUE-008`, `CUE-010`).

### 3.4 Dominio `CLA` (3 entidades)

#### `CATEGORIA`

- **Identificadores y claves candidatas:**
  - PK: `categoria_id` (`Id`, estable, inmutable, no reutilizable; `CLA-002`, `D3`).
  - `nombre` **no** actúa como clave única (`CLA-002`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `categoria_id` | `Id` | Obligatorio | Inmutable | `CLA-002`, `D3` |
| `nombre` | `Text` | Obligatorio | Editable | `CLA-002`, `CLA-003`, `CLA-006` |
| `estado` | `Enum(Activa, Inactiva)` | Obligatorio | Editable | `CLA-003`, `CLA-005` |
| `requiere_detalle` | `Boolean` | Obligatorio | Condicional según `CLA-006`, `CLA-007` | `CLA-003`, `CLA-007` |
| `etiqueta_detalle` | `Text` | Condicional según `CLA-003`, `CLA-007` | Editable | `CLA-003`, `CLA-004`, `CLA-007` |

- **Referencias, cardinalidades y política de borrado:**
  - Entrante `1 : 0..*` desde `SUBCATEGORIA` (`categoria_id`; `CLA-001`, `CLA-003`, `CLA-005`).
  - Entrante `1 : 0..*` desde `DETALLE` (`categoria_id`; `CLA-003`, `CLA-005`, `CLA-007`).
  - Borrado físico y fusión **prohibidos**; sin cascada al desactivar (`CLA-005`).
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre` no vacío tras recorte (`CLA-003`, `CLA-006`); obligatoriedad/ausencia y no vacuidad de `etiqueta_detalle` condicionadas a `requiere_detalle` (`CLA-003`, `CLA-006`, `CLA-007`).
  - Valor inicial y bloqueo de conmutación de `requiere_detalle` según `CLA-003`, `CLA-006` y `CLA-007`.
  - Concurrencia (`D4`): serializar con `CATEGORIA` y proteger consultas de ausencia (*phantom reads*) sobre `SUBCATEGORIA`/`DETALLE` activos y sobre dependencias activas de otros dominios (`MOVIMIENTO`, `AGRUPADOR`, etc.) al desactivar (`CLA-005`, `D4`), así como sobre `MOVIMIENTO`/`AGRUPADOR` dependientes al conmutar `requiere_detalle` (`CLA-007`, `D4`).
- **Fuente única de verdad:** no persiste versionado histórico de nombres ni contadores/totales derivados (`CLA-004`).

#### `SUBCATEGORIA`

- **Identificadores y claves candidatas:**
  - PK: `subcategoria_id` (`Id`, estable, inmutable, no reutilizable; `CLA-002`, `D3`).
  - **Superclave** *(mecanismo opcional del diseño físico; no clave candidata mínima)*: `(subcategoria_id, categoria_id)` (`CLA-003`, `CLA-007`).
  - `nombre` **no** es único (`CLA-002`, `CLA-003`, `CLA-006`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `subcategoria_id` | `Id` | Obligatorio | Inmutable | `CLA-002`, `D3` |
| `categoria_id` | `Id` | Obligatorio | Condicional según `CLA-004`, `CLA-006`, `CLA-007` | `CLA-003`, `CLA-004`, `CLA-007` |
| `nombre` | `Text` | Obligatorio | Editable | `CLA-002`, `CLA-003`, `CLA-006` |
| `estado` | `Enum(Activa, Inactiva)` | Obligatorio | Editable | `CLA-003`, `CLA-005` |

- **Referencias, cardinalidades y política de borrado:**
  - Saliente `1 : 0..*` (`categoria_id` → `CATEGORIA`; `CLA-001`, `CLA-003`).
  - Entrante `0..1 : 0..*` desde `MOVIMIENTO` (`subcategoria_id`; `CLA-001`, `MOV-003`, `GAS-001`).
  - Entrante `1 : 0..*` desde `AGRUPADOR` (`subcategoria_id`; `MOV-017`, `CLA-001`).
  - Borrado físico y fusión **prohibidos** (`CLA-005`).
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre` no vacío tras recorte (`CLA-003`, `CLA-006`); elegibilidad de `CATEGORIA` destino en alta, reactivación y cambio de padre según `CLA-005` y `CLA-006`.
  - Reorganización (`Classification.ChangeParent`) condicionada según `CLA-004`, `CLA-006` y `CLA-007`.
  - Concurrencia (`D4`): mantener la integridad de la reorganización de `SUBCATEGORIA` entre `CATEGORIA`s y proteger las consultas de ausencia sobre `MOVIMIENTO`/`AGRUPADOR` asociados durante esa operación (`CLA-004`, `CLA-007`, `D4`); al desactivar, proteger asimismo las consultas de ausencia sobre dependencias activas de otros dominios (`MOVIMIENTO`, `AGRUPADOR`, etc.) (`CLA-005`, `D4`). El mecanismo concreto de concurrencia se concreta en el diseño físico (§4.6).
- **Fuente única de verdad:** no persiste jerarquía histórica ni `nombre_categoria` ni totales (`CLA-003`, `CLA-004`).

#### `DETALLE`

- **Identificadores y claves candidatas:**
  - PK: `detalle_id` (`Id`, estable, inmutable, no reutilizable; `CLA-002`, `CLA-007`, `D3`).
  - Clave candidata única funcional: `(categoria_id, norm(nombre))` (`CLA-003`, `CLA-006`, `CLA-007`).
  - **Superclave** *(mecanismo opcional del diseño físico; no clave candidata mínima)*: `(detalle_id, categoria_id)` (`CLA-007`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `detalle_id` | `Id` | Obligatorio | Inmutable | `CLA-002`, `CLA-007`, `D3` |
| `categoria_id` | `Id` | Obligatorio | Condicional según `CLA-002`, `CLA-003`, `CLA-007` | `CLA-002`, `CLA-003`, `CLA-007` |
| `nombre` | `Text` | Obligatorio | Editable | `CLA-002`, `CLA-003`, `CLA-007` |
| `estado` | `Enum(Activo, Inactivo)` | Obligatorio | Editable | `CLA-003`, `CLA-005`, `CLA-007` |

- **Referencias, cardinalidades y política de borrado:**
  - Saliente `1 : 0..*` (`categoria_id` → `CATEGORIA`; `CLA-003`, `CLA-007`).
  - Entrante `0..1 : 0..*` desde `MOVIMIENTO` (`detalle_id`; `CLA-007`, `MOV-003`, `GAS-001`).
  - Entrante `0..1 : 0..*` desde `AGRUPADOR` (`detalle_id`; `MOV-017`, `CLA-007`).
  - Borrado físico y fusión **prohibidos** (`CLA-005`).
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre` no vacío tras recorte; unicidad persistente sobre `(categoria_id, norm(nombre))` según `CLA-003`, `CLA-006` y `CLA-007`.
  - Elegibilidad de `CATEGORIA` padre en alta y reactivación según `CLA-005` y `CLA-006`.
  - Invariante ante cambio de `DETALLE.categoria_id` (`CLA-002`, `CLA-003`, `CLA-007`): toda actualización de `categoria_id` preserva la correspondencia `CLA-007` respecto de las referencias existentes en `MOVIMIENTO` y `AGRUPADOR` que referencien ese `detalle_id` (junto con su `subcategoria_id`).
  - Concurrencia (`D4`): restricción persistente sobre `(categoria_id, norm(nombre))` contra *phantom reads* (`CLA-007`, `D4`); lectura consistente de `CATEGORIA.estado` (`CLA-005`, `CLA-006`, `D4`); serialización transaccional y protección de consultas de ausencia (*phantom reads*, `D4`) al actualizar `DETALLE.categoria_id` frente a referencias existentes o escrituras concurrentes en `MOVIMIENTO` y `AGRUPADOR` que referencien ese `detalle_id` (`CLA-002`, `CLA-003`, `CLA-007`, `D4`); protección de consultas de ausencia (*phantom reads*) sobre dependencias activas de otros dominios (`MOVIMIENTO`, `AGRUPADOR`, etc.) al desactivar (`CLA-005`, `D4`).
- **Fuente única de verdad:** no persiste `nombre_normalizado` redundante, ni lista/conteo de usos (`CLA-007`).

### 3.5 Dominio `MOV` (6 entidades)

#### `TIPO_MOVIMIENTO`

- **Identificadores y claves candidatas:**
  - PK: `tipo_movimiento_code` (`Code`, estable, inmutable, catálogo cerrado de sistema; `MOV-006`, `DM-9`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `tipo_movimiento_code` | `Code` | Obligatorio | Inmutable | `MOV-006`, `DM-9` |
| `nombre_presentacion` | `Text` | Obligatorio | Editable | `MOV-005`, `MOV-006`, `MOV-012` |
| `permite_alta_directa` | `Boolean` | Obligatorio | Inmutable | `MOV-006` |

- **Referencias, cardinalidades y política de borrado:**
  - Entrante `1 : 0..*` desde `SUBTIPO_MOVIMIENTO` (`tipo_movimiento_code`; `MOV-006`).
  - Entrante `1 : 0..*` desde `MOVIMIENTO` (`tipo_movimiento_code`; `MOV-003`, `MOV-006`).
  - Catálogo cerrado de sistema (`MOV-006`, `DM-9`); sin CRUD de usuario ni borrado físico.
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre_presentacion` no vacío; estabilidad de comportamiento conforme a `MOV-005` y `MOV-006`.
- **Fuente única de verdad:** no persiste reglas dinámicas derivables ni agregados de uso.

#### `SUBTIPO_MOVIMIENTO`

- **Identificadores y claves candidatas:**
  - PK: `subtipo_movimiento_code` (`Code`, estable, inmutable, catálogo cerrado de sistema; `MOV-006`, `DM-9`).
  - **Superclave** *(mecanismo opcional del diseño físico; no clave candidata mínima)*: `(tipo_movimiento_code, subtipo_movimiento_code)` (`MOV-003`, `MOV-006`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `subtipo_movimiento_code` | `Code` | Obligatorio | Inmutable | `MOV-006`, `DM-9` |
| `tipo_movimiento_code` | `Code` | Obligatorio | Inmutable | `MOV-006` |
| `nombre_presentacion` | `Text` | Obligatorio | Editable | `MOV-005`, `MOV-006`, `MOV-012` |
| `permite_alta_directa` | `Boolean` | Obligatorio | Inmutable | `MOV-006` |
| `excluido_gasto_general_fijo` | `Enum(No, Sí, No aplicable)` | Obligatorio | Inmutable | `MOV-006` |

- **Referencias, cardinalidades y política de borrado:**
  - Saliente `1 : 0..*` (`tipo_movimiento_code` → `TIPO_MOVIMIENTO`; `MOV-006`).
  - Entrante `0..1 : 0..*` desde `MOVIMIENTO` (`tipo_movimiento_code`, `subtipo_movimiento_code`; invariante de pertenencia de `subtipo_movimiento_code` a `tipo_movimiento_code` conforme a `MOV-003`, `MOV-006`).
  - Catálogo cerrado de sistema (`MOV-006`, `DM-9`); sin CRUD de usuario ni borrado físico.
- **Restricciones de integridad y concurrencia (`D4`):**
  - Dominio y no retroactividad de `excluido_gasto_general_fijo` según `MOV-005` y `MOV-006`.
- **Fuente única de verdad:** no duplica el valor asignado a cada `MOVIMIENTO` ni agregados de uso.

#### `MOVIMIENTO`

- **Identificadores y claves candidatas:**
  - PK: `movimiento_id` (`Id`, estable, inmutable, no reutilizable; `MOV-001`, `D3`).
  - Unicidad condicional: máximo **1** fila con `estado = Pendiente` por `(planificacion_ciclo_origen_id, cuenta_destino_id)` cuando `planificacion_ciclo_origen_id` está informado (`PLA-009`, `PLA-010`).
  - Clave candidata condicional (`DL-A3`): máximo **1** fila con `movimiento_origen_financiacion_id` informado por cada `MOVIMIENTO` apuntado como gasto de origen (`GAS-004`, `MOV-014`); la autorreferencia `movimiento_origen_financiacion_id` tiene cardinalidad `0..1 : 0..1` y las reposiciones posteriores múltiples a un mismo `PRESTAMO_INTERNO` siguen siendo `PRESTAMO_INTERNO → MOVIMIENTO` `0..1 : 0..*` (`DEU-011`, `DEU-012`, según el modelo lógico).
  - Sin unicidad sobre atributos económicos de ejecución (`MOV-011`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `movimiento_id` | `Id` | Obligatorio | Inmutable | `MOV-001`, `D3` |
| `tipo_movimiento_code` | `Code` | Obligatorio | Condicional según `MOV-009` | `MOV-003`, `MOV-005`, `MOV-006`, `MOV-009` |
| `subtipo_movimiento_code` | `Code` | Opcional | Condicional según `MOV-009` | `MOV-003`, `MOV-005`, `MOV-006`, `MOV-009` |
| `estado` | `Enum(Pendiente, Activo, Anulado)` | Obligatorio | Condicional según `MOV-008`, `MOV-013` | `MOV-008`, `MOV-013` |
| `confirmado_en` | `InstantUTC` | Opcional | Inmutable una vez fijado | `MOV-013`, `PLA-008`, `D5` |
| `fecha` | `CivilDate` | Obligatorio | Condicional según `MOV-009`, `MOV-013` | `MOV-002`, `CIC-017`, `CIC-020`, `PLA-009`, `GAS-004`, `DL-A1` |
| `importe` | `MoneyEUR` | Condicional según `MOV-002` | Condicional según `MOV-009`, `GAS-003`, `DEU-008` | `MOV-002`, `GAS-003`, `DEU-008` |
| `excluido_gasto_general` | `Enum(No, Sí, No aplicable)` | Obligatorio | Inmutable | `MOV-003`, `MOV-005`, `MOV-006`, `MOV-009` |
| `concepto` | `Text` | Opcional | Condicional según `MOV-008`, `MOV-009`, `MOV-013` | `MOV-004`, `MOV-008`, `MOV-009` |
| `pendiente_revisar` | `Boolean` | Obligatorio | Condicional según `MOV-008`, `MOV-015` | `MOV-008`, `MOV-013`, `MOV-015` |
| `cuenta_origen_id` | `Id` | Condicional según `MOV-003`, `MOV-006`, `PLA-009` | Condicional según `MOV-009`, `MOV-013`, `GAS-004` | `MOV-003`, `MOV-006`, `MOV-007`, `CUE-002`..`CUE-004`, `PLA-009` |
| `cuenta_destino_id` | `Id` | Condicional según `MOV-003`, `MOV-006` | Condicional según `MOV-009`, `MOV-013`, `GAS-004` | `MOV-003`, `MOV-006`, `MOV-007`, `CUE-002`..`CUE-004` |
| `cartera_inversion_id` | `Id` | Condicional según `INV-001` | Condicional según `MOV-009` | `MOV-003`, `INV-001`, `CUE-003` |
| `activo_inversion_id` | `Id` | Condicional según `INV-001` | Condicional según `MOV-009` | `MOV-003`, `INV-001`, `INV-007` |
| `subcategoria_id` | `Id` | Condicional según `CLA-001`, `MOV-003`, `MOV-014` | Condicional según `MOV-009` | `CLA-001`, `MOV-003`, `GAS-001`, `MOV-014` |
| `detalle_id` | `Id` | Condicional según `CLA-007`, `MOV-014` | Condicional según `MOV-009` | `CLA-007`, `MOV-003`, `GAS-001`, `MOV-014` |
| `partida_id` | `Id` | Opcional | Condicional según `MOV-009`, `DEU-004`, `DEU-006` | `PLA-001`, `MOV-003`, `GAS-001`, `DEU-004`, `DEU-006` |
| `planificacion_ciclo_origen_id` | `Id` | Opcional | Inmutable | `PLA-006`, `PLA-009`, `MOV-014`, `DM-5a` |
| `padre_split_id` | `Id` | Opcional | Inmutable | `MOV-001`, `MOV-002`, `MOV-006`, `MOV-014` |
| `movimiento_origen_devolucion_id` | `Id` | Opcional | Inmutable | `GAS-003`, `MOV-006`, `MOV-014`, `DM-8a` |
| `movimiento_origen_financiacion_id` | `Id` | Opcional | Inmutable | `GAS-004`, `MOV-006`, `MOV-014`, `DL-A3` |
| `deuda_externa_amortizacion_id` | `Id` | Condicional según `DEU-006` | Condicional según `MOV-009`, `DEU-006`, `DEU-008` | `DEU-004`, `DEU-006`, `MOV-003` |
| `prestamo_interno_liquidado_id` | `Id` | Condicional según `DEU-011`, `DEU-012` | Inmutable | `DEU-004`, `DEU-011`, `DEU-012`, `MOV-014` |
| `agrupador_id` | `Id` | Opcional | Condicional según `MOV-009`, `MOV-014` | `MOV-006`, `MOV-014`, `MOV-017`, `DM-8a` |
| `asociacion_agrupador_participante_id` | `Id` | Opcional | Inmutable | `MOV-003`, `MOV-014`, `MOV-017`, `MOV-018`, `DEU-004`, `DEU-012`, `DM-8a` |

- **Referencias, cardinalidades y política de borrado:**
  - Salientes dentro del modelo lógico: `TIPO_MOVIMIENTO` (`1 : 0..*`), `SUBTIPO_MOVIMIENTO` (`0..1 : 0..*`), `CUENTA` (`cuenta_origen_id`, `cuenta_destino_id`, `cartera_inversion_id`; cada una `0..1 : 0..*`), `SUBCATEGORIA` (`0..1 : 0..*`), `DETALLE` (`0..1 : 0..*`), autorreferencias `padre_split_id` (`0..1 : 0..*`), `movimiento_origen_devolucion_id` (`0..1 : 0..*`) y `movimiento_origen_financiacion_id` (`0..1 : 0..1`, `GAS-004`, `MOV-014`, `DL-A3`), `AGRUPADOR` (`0..1 : 0..*`), `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`0..1 : 0..*`).
  - Salientes hacia otros dominios del modelo lógico: `ACTIVO_INVERSION` (`0..1 : 0..*`, `INV-001`), `PARTIDA` (`0..1 : 0..*`, `PLA-001`), `PLANIFICACION_CICLO` (`0..1 : 0..*`, `PLA-009`, `DM-5a`), `DEUDA_EXTERNA` (`0..1 : 0..*`, `DEU-006`), `PRESTAMO_INTERNO` (`0..1 : 0..*`, `DEU-011`, `DEU-012`).
  - Entrantes desde otros dominios del modelo lógico (FKs alojadas en las entidades correspondientes): `DESGLOSE_CUOTA_EXTERNA` (`1 : 0..1`, `DEU-005`), `PRESTAMO_INTERNO` origen (`1 : 0..1`, `DEU-004`), `PAGA` (`0..1 : 0..1`, `NOM-005`).
  - **Sin referencia directa** `MOVIMIENTO → OBLIGACION_COMPARTIDA_HIJA` (`DM-8a`), **sin** `MOVIMIENTO → CICLO` (`CIC-017`) y **sin** `MOVIMIENTO → CATEGORIA` (`CLA-003`).
  - Política de borrado y anulación: regida por `MOV-008`, `MOV-013` y `MOV-014`.
- **Restricciones de integridad y concurrencia (`D4`):**
  - **Trazabilidad de confirmación (`confirmado_en`, `MOV-013`, `PLA-008`):** ausente en `estado = Pendiente` y en anulaciones directas `Pendiente → Anulado`; fijado una única vez (inmutable posteriormente) en el alta directa con `estado = Activo` o en la transición `Pendiente → Activo`. En `estado = Anulado`, `confirmado_en` está informado si y solo si transitó previamente por `Activo`.
  - **Exclusividad mutua `DM-8a`:** a lo sumo uno de `agrupador_id`, `asociacion_agrupador_participante_id` y `movimiento_origen_devolucion_id` informado; elegibilidad por combinación según `MOV-003`, `MOV-006`, `MOV-014`, `MOV-017`, `MOV-018`, `GAS-003`, `DEU-012` y `DM-8a`.
  - **Exclusividad `DEU-006`:** exclusión mutua entre `deuda_externa_amortizacion_id` y `partida_id` según `DEU-004` y `DEU-006`.
  - **Integridad estructural `Split`:** autorreferencia `padre_split_id` de un solo nivel; aplicabilidad de atributos y coherencia padre–hijos según `MOV-001`, `MOV-002`, `MOV-006`, `MOV-008` y `MOV-009`.
  - **Herencia sin duplicación:** cuando se informa `agrupador_id`, `asociacion_agrupador_participante_id` o `movimiento_origen_devolucion_id`, permanecen ausentes `subcategoria_id`, `detalle_id` y `partida_id` (`MOV-003`, `MOV-014`, `MOV-017`, `GAS-003`, `DEU-012`, `CLA-007`); aplicabilidad en el resto de modalidades según `MOV-003`, `MOV-006`, `CLA-001` y `PLA-001`.
  - **Coherencia referencial `CLA-007`:** invariante de pertenencia de `detalle_id` a la `CATEGORIA` de `subcategoria_id` y obligatoriedad/ausencia según `CLA-003` y `CLA-007`.
  - **Coherencia estructural transversal:** pertenencia de `(tipo_movimiento_code, subtipo_movimiento_code)` al catálogo (`MOV-006`); dominios de `importe`, `fecha`, cuentas y `planificacion_ciclo_origen_id` según `MOV-002`, `MOV-006`, `MOV-007`, `CIC-017`, `CIC-020`, `TRA-001`, `DEU-011`, `PLA-009`, `PLA-013` y `DM-5a`.
  - **Puntos de protección TOCTOU / *phantom reads* (`D4`, `MOV-010`, `CIC-014`):**
    - Operaciones sobre `estado = Activo` (alta, corrección y anulación): validar `CIC-020`, `CIC-017`, ventana `CIC-022`, `CUENTA` (`CUE-005`, `CUE-008`), `SUBCATEGORIA`/`DETALLE` (`CLA-005`, `CLA-007`) y `PARTIDA` (`PLA-002`, `DEU-004`) dentro de la transacción.
    - Transiciones desde `estado = Pendiente` (`Movements.Confirm` y `Movements.Annull`, `D4`): serializar ambas operaciones aplicando las validaciones de ventana temporal y elegibilidad estrictamente al subconjunto de transiciones sujetas a cada requisito (`MOV-008`, `MOV-013`, `CIC-022`, `PLA-009`, `GAS-004`), sin imponer validaciones globales que bloqueen operaciones permitidas por `MOV-008` y `MOV-013`.
    - Irreversibilidad `PLA-008`: `Planning.ReopenDraft` serializa con `Movements.Confirm` la consulta de ausencia (*phantom read*) de `MOVIMIENTO` con `planificacion_ciclo_origen_id` y `confirmado_en` informado (`PLA-008`, `MOV-013`, `D4`).
    - `Split`: preservar la integridad concurrente de la relación padre–hijos según `MOV-002`, `MOV-008`, `MOV-010` y `D4`; el mecanismo se concreta en el diseño físico (§4.6).
    - `GAS-003`: preservar la integridad concurrente de la devolución respecto al gasto de origen (`GAS-003`, `D4`); el mecanismo se concreta en el diseño físico (§4.6).
    - `GAS-004` / `DEU-004`: preservar la integridad concurrente de la coordinación entre gasto y transferencia (`GAS-004`, `DEU-004`, `D4`); el mecanismo se concreta en el diseño físico (§4.6).
    - `PLA-009`: restricción condicional persistente `(planificacion_ciclo_origen_id, cuenta_destino_id)` en `estado = Pendiente` (`PLA-009`, `PLA-010`, `D4`).
    - `DEU-007` / `DEU-008` / `DEU-011` / `DEU-012` / `GAS-003`: serializar la obligación `DEUDA_EXTERNA` / `PRESTAMO_INTERNO` / `AGRUPADOR` implicada para aplicar las validaciones de `DEU-007`, `DEU-008`, `DEU-011`, `DEU-012` y `GAS-003` sin añadir restricciones de modelo más estrictas que dichos requisitos.
    - `CIC-014`: serializar altas/cambios de `fecha` con el cierre de ciclo sobre el intervalo de corte (`CIC-014`, `D4`).
- **Fuente única de verdad:** no persiste `ciclo_id` (`CIC-017`), `categoria_id` (`CLA-003`), `importe` en padre `Split` (`MOV-002`), `agrupador_id` ni `participante_id` redundantes en modalidades derivadas (`DM-8a`), `obligacion_compartida_hija_id` (`DM-8a`), `deuda_externa_id` en cuotas ordinarias (`DEU-005`), atributos clasificatorios/presupuestarios heredados (`MOV-003`, `MOV-014`), banderas booleanas `a_reponer`/`anticipo` (derivadas en vivo de la instancia `PRESTAMO_INTERNO` con `estado_logico = Vigente` vinculada mediante `movimiento_origen_id`: `DEU-004`, `DEU-008`, `DL-A2`), `paga_id` (`NOM-005`), `capacidad_devuelta_pendiente` (`GAS-003`), `fecha_ultima_actividad` (`MOV-016`), ni advertencias `MOV-011`.

#### `AGRUPADOR`

- **Identificadores y claves candidatas:**
  - PK: `agrupador_id` (`Id`, estable, inmutable, no reutilizable; `MOV-017`, `D3`).
  - `concepto` **no** es único (`MOV-017`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `agrupador_id` | `Id` | Obligatorio | Inmutable | `MOV-017`, `D3` |
| `concepto` | `Text` | Obligatorio | Editable | `MOV-017` |
| `naturaleza` | `Enum(Normal, Compartido)` | Obligatorio | Inmutable | `MOV-017`, `GAS-CMP-001` |
| `estado` | `Enum(Abierto, Cerrado, Anulado)` | Obligatorio | Condicional según `MOV-017` | `MOV-017`, `GAS-CMP-002` |
| `subcategoria_id` | `Id` | Obligatorio | Condicional según `MOV-017` | `MOV-017`, `CLA-001` |
| `detalle_id` | `Id` | Condicional según `CLA-007`, `MOV-017` | Condicional según `MOV-017` | `MOV-017`, `CLA-007` |
| `partida_id` | `Id` | Opcional | Condicional según `MOV-017` | `MOV-017`, `PLA-001`, `DEU-004` |

- **Referencias, cardinalidades y política de borrado:**
  - Salientes: `subcategoria_id` → `SUBCATEGORIA` (`1 : 0..*`), `detalle_id` → `DETALLE` (`0..1 : 0..*`), `partida_id` → `PARTIDA` (`0..1 : 0..*`, otro dominio del modelo lógico).
  - Entrantes: `MOVIMIENTO` (`0..1 : 0..*`, `DM-8a`), `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`1 : 0..*`), `REGLA_REPARTO_PARTICIPANTE` (`1 : 0..*`, otro dominio del modelo lógico), `OBLIGACION_COMPARTIDA_PADRE` (`1 : 0..1`, otro dominio del modelo lógico; `DEU-004`).
  - Borrado físico **prohibido**; condiciones de transición a `Anulado` y alternancia de `estado` según `MOV-017` y `GAS-CMP-002`.
- **Restricciones de integridad y concurrencia (`D4`):**
  - `concepto` no vacío tras recorte (`MOV-017`); coherencia referencial entre `subcategoria_id` y `detalle_id` según `CLA-003` y `CLA-007`.
  - Elegibilidad de `partida_id` según `PLA-001`, `MOV-017` y `DEU-004`.
  - Condición de inmutabilidad de `subcategoria_id`, `detalle_id` y `partida_id` según `MOV-017`.
  - Concurrencia (`D4`): preservar la integridad de `AGRUPADOR` y de los `MOVIMIENTO`s vinculados al anular o modificar atributos heredables (`MOV-017`), ante una asociación concurrente `PARTIDA`–`DEUDA_EXTERNA` (`DEU-004`) y durante el cierre de un `Compartido` (`GAS-CMP-002`); el mecanismo se concreta en el diseño físico (§4.6).
- **Fuente única de verdad:** no persiste `fecha`, `importe`, `ciclo_id`, `categoria_id` (`CLA-003`), totales derivados (`MOV-017`), ni derivados de reparto (`GAS-CMP-001`).

#### `PARTICIPANTE`

- **Identificadores y claves candidatas:**
  - PK: `participante_id` (`Id`, estable, inmutable, no reutilizable; `MOV-018`, `D3`).
  - Clave candidata única funcional: `norm(nombre)` en todo el maestro (`MOV-018`, `CUE-004`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `participante_id` | `Id` | Obligatorio | Inmutable | `MOV-018`, `D3` |
| `nombre` | `Text` | Obligatorio | Editable | `MOV-018` |
| `estado` | `Enum(Activo, Inactivo)` | Obligatorio | Editable | `MOV-018` |

- **Referencias, cardinalidades y política de borrado:**
  - Entrante `1 : 0..*` desde `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`participante_id`; `MOV-018`).
  - Exclusión del propietario conforme a `DM-4` y `GAS-CMP-001`.
  - Borrado físico **prohibido** (`MOV-018`).
- **Restricciones de integridad y concurrencia (`D4`):**
  - `nombre` no vacío tras recorte; unicidad persistente sobre `norm(nombre)` frente a *phantom reads* (`MOV-018`, `CUE-004`, `D4`).
- **Fuente única de verdad:** no persiste `nombre_normalizado` redundante, saldos, cuotas ni listados de uso (`MOV-018`, `DEU-007`).

#### `ASOCIACION_AGRUPADOR_PARTICIPANTE`

- **Identificadores y claves candidatas:**
  - PK: `asociacion_id` (`Id`, estable, inmutable, no reutilizable; `MOV-018`, `D3`, `DM-8a`).
  - Clave candidata única: `(agrupador_id, participante_id)` (`MOV-018`, `DEU-001`, `DEU-003`, `DM-8a`).
  - **Superclave** *(mecanismo opcional del diseño físico; no clave candidata mínima ni referencia compuesta declarada en el modelo lógico)*: `(asociacion_id, agrupador_id)` (`DM-4`, `DM-8a`, `GAS-CMP-001`, `DEU-001`).
- **Atributos lógicos:**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `asociacion_id` | `Id` | Obligatorio | Inmutable | `MOV-018`, `DM-8a`, `D3` |
| `agrupador_id` | `Id` | Obligatorio | Inmutable | `MOV-017`, `MOV-018` |
| `participante_id` | `Id` | Obligatorio | Inmutable | `MOV-018` |

- **Referencias, cardinalidades y política de borrado:**
  - Salientes: `agrupador_id` → `AGRUPADOR` (`1 : 0..*`), `participante_id` → `PARTICIPANTE` (`1 : 0..*`).
  - Entrantes: `MOVIMIENTO` (`0..1 : 0..*`, `asociacion_agrupador_participante_id`, `DM-8a`); `REGLA_REPARTO_PARTICIPANTE` (`0..1 : 0..1`, modelo lógico, referencia simple a `asociacion_id` bajo el invariante lógico de coincidencia de `agrupador_id`, `DM-4`, `GAS-CMP-001`); `OBLIGACION_COMPARTIDA_HIJA` (`1 : 0..1`, modelo lógico, referencia simple a `asociacion_id` bajo el invariante lógico de coincidencia de `agrupador_id` con su `OBLIGACION_COMPARTIDA_PADRE`, `DM-8a`, `DEU-001`, `DEU-003`).
  - Política de retirada condicionada según `MOV-018`, `DEU-008` y `PF-008`.
- **Restricciones de integridad y concurrencia (`D4`):**
  - Elegibilidad en alta según `MOV-018`; invariante lógico de coincidencia de `agrupador_id` con `REGLA_REPARTO_PARTICIPANTE` y `OBLIGACION_COMPARTIDA_HIJA` (modelo lógico; `DM-4`, `DM-8a`, `GAS-CMP-001`, `DEU-001`, `DEU-003`).
  - Concurrencia (`D4`): restricción única `(agrupador_id, participante_id)` contra *phantom reads*; retirada serializada sobre `asociacion_id` protegiendo consultas de ausencia (*phantom reads*) de dependencias históricas (`MOV-018`, `DEU-008`).
- **Fuente única de verdad:** entidad puramente relacional; no duplica `naturaleza`, `nombre`, cuota, `Cobertura neta` ni situación de `DEU · Compartida` (`MOV-018`, `GAS-CMP-001`, `DEU-007`, `DEU-009`).

### 3.6 Dominio `GAS` (1 entidad)

#### `GASTO_HISTORICO`
- **Dominio propietario:** `GAS` (`GAS-005`).
- **Identificadores:** primario `gasto_historico_id` (`Id`, estable e inmutable; `GAS-005`, `D3`). No tiene clave candidata adicional.

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `gasto_historico_id` | `Id` | Obligatorio | Inmutable | `GAS-005`, `D3` |
| `fecha` | `CivilDate` | Obligatorio | Editable dentro de la frontera anterior al seguimiento | `GAS-005`, `CIC-013`, `D5` |
| `importe` | `MoneyEUR` | Obligatorio | Editable | `GAS-005`, `D5` |
| `concepto` | `Text` | Opcional | Editable | `GAS-005` |
| `subcategoria_id` | `Id` | Obligatorio | Editable | `GAS-005`, `CLA-001` |
| `detalle_id` | `Id` | Condicional según `CLA-007` | Editable | `GAS-005`, `CLA-007` |
| `partida_id` | `Id` | Opcional | Editable | `GAS-005`, `PLA-001` |

- **Referencias y cardinalidades:** salientes a `SUBCATEGORIA` (`1 : 0..*`, `clasifica_historico`, `GAS-005`, `CLA-001`), `DETALLE` (`0..1 : 0..*`, `detalle_historico`, `GAS-005`, `CLA-007`) y `PARTIDA` (`0..1 : 0..*`, `imputa_historico`, `GAS-005`, `PLA-001`). Sin cuenta, ciclo ni referencia a `MOVIMIENTO`.
- **Restricciones de integridad:** identidad estable; fecha estrictamente anterior al inicio de seguimiento definido por el primer `CICLO`; importe exacto; clasificación y `Partida` opcional conforme a los requisitos citados. Alta, corrección y eliminación son operaciones de GAS (`GAS-005`, `PF-018`).
- **Fuente única de verdad:** no es `MOVIMIENTO` ni participa en `GAS-002`, saldos, flujo de caja, posiciones, ciclos o patrimonio. GAS la expone a PLA para `PLA-014` y a consultas de movimientos como histórico explícitamente diferenciado (`INF-001`, `INF-002`).

### 3.7 Dominio `GAS-CMP` (submódulo de `GAS`, 1 entidad)

#### `REGLA_REPARTO_PARTICIPANTE`
- **Dominio propietario:** `GAS-CMP` *(submódulo de `GAS`, `D2`)*.
- **Identificadores:** primario `regla_reparto_participante_id` (`D3`, `GAS-CMP-001`). Claves candidatas condicionales mínimas (en particiones disjuntas): (a) única `(asociacion_participante_id)` cuando `asociacion_participante_id` está informado (`0..1 : 0..1`, `GAS-CMP-001`); (b) única `(agrupador_id)` cuando `asociacion_participante_id` está ausente (regla del propietario por `AGRUPADOR` `Compartido`, `DM-4`, `GAS-CMP-001`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `regla_reparto_participante_id` | `Id` | Obligatorio | Inmutable | `GAS-CMP-001`, `D3` |
| `agrupador_id` | `Id` | Obligatorio | Inmutable | `GAS-CMP-001`, `MOV-017` |
| `asociacion_participante_id` | `Id` | Condicional según `DM-4` | Inmutable | `GAS-CMP-001`, `MOV-018`, `DM-4` |
| `modalidad_reparto` | `Enum(ImporteFijo, PartesPonderadas)` | Obligatorio (inicialización por defecto del propietario según `GAS-CMP-001`) | Editable | `GAS-CMP-001`, `GAS-CMP-004` |
| `importe_fijo` | `MoneyEUR` | Condicional según `GAS-CMP-001` | Editable | `GAS-CMP-001`, `GAS-CMP-004`, `D5` |
| `partes_ponderadas` | `Decimal` | Condicional según `GAS-CMP-001` (inicialización por defecto del propietario según `GAS-CMP-001`) | Editable | `GAS-CMP-001`, `GAS-CMP-004` |

- **Referencias y cardinalidades:** saliente a `AGRUPADOR` (`1 : 0..*` desde `AGRUPADOR`, `acuerdo_reparto`, solo naturaleza `Compartido`); saliente a `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`0..1 : 0..1` desde `ASOCIACION_AGRUPADOR_PARTICIPANTE`, `cuota_tercero`, `DM-4`). Sin referencias entrantes.
- **Restricciones de integridad y concurrencia (`D4`):** **inicialización por defecto de la regla del propietario** (`asociacion_participante_id` ausente) al crear el acuerdo de un `AGRUPADOR` `Compartido` conforme a `GAS-CMP-001` (`DM-4`, `PF-008`). Alineado con el modelo lógico (`agrupador_id`): cuando `asociacion_participante_id` está informado, invariante lógico de coincidencia exacta entre `REGLA_REPARTO_PARTICIPANTE.agrupador_id` y `ASOCIACION_AGRUPADOR_PARTICIPANTE.agrupador_id` (`DM-4`, `MOV-018`). Exclusividad mutua, dominio de valores, edición y retirada regidos por `GAS-CMP-001`, `GAS-CMP-002`, `GAS-CMP-004`, `DEU-008` y `MOV-018`. Protección `D4` frente a alta concurrente duplicada de la regla del propietario (*phantom read*) y frente a carrera con cierre en cascada (`PF-008`, `GAS-CMP-002`).
- **Fuente única de verdad:** no persiste magnitudes derivadas del reparto ni indicadores de ajuste (`GAS-CMP-001`, `GAS-CMP-003`, `DEU-007`).

### 3.8 Dominio `INV` (3 entidades)

#### `ACTIVO_INVERSION`
- **Dominio propietario:** `INV` *(`D2`)*.
- **Identificadores:** primario `activo_inversion_id` (`INV-007`, `D3`). Clave candidata única funcional: `norm(nombre)` global (`INV-007`, `CUE-004`, `DL-B4`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `activo_inversion_id` | `Id` | Obligatorio | Inmutable | `INV-007`, `D3` |
| `nombre` | `Text` | Obligatorio | Editable | `INV-007`, `CUE-004` |
| `estado` | `Enum(Activo, Inactivo)` | Obligatorio (por defecto `Activo`) | Editable | `INV-007` |

- **Referencias y cardinalidades:** entrante desde `MOVIMIENTO` (`0..1 : 0..*`, `activo_operado`, `INV-001`); entrante desde `VALORACION_MANUAL` (`1 : 0..*`, `valora_activo`, `INV-003`); entrante desde `CAPITAL_ANTERIOR_POSICION` (`1 : 0..*`, `declara_activo`, `INV-004`). Sin referencias salientes.
- **Restricciones de integridad y concurrencia (`D4`):** ciclo de vida sin eliminación física, unicidad funcional global sobre `norm(nombre)` (`INV-007`, `CUE-004`, `DL-B4`) y elegibilidad operativa por estado según `INV-001`, `INV-007`, `CUE-004` y `MOV-010`. Protección `D4` frente a alta/renombrado concurrente duplicado (*phantom read*) y carrera con desactivación simultánea a `PF-002` (`INV-007`).
- **Fuente única de verdad:** no persiste `nombre_normalizado` redundante (`DL-B4`), existencia de posiciones, instrumentos técnicos, valoraciones ni recuentos de uso (`INV-002`, `INV-007`).

#### `VALORACION_MANUAL`
- **Dominio propietario:** `INV`.
- **Identificadores:** primario `valoracion_manual_id` (`INV-003`, `D3`). Clave candidata única: `(cartera_cuenta_id, activo_inversion_id, fecha_valoracion)` (`DL-B5`; unicidad no exigida literalmente por `INV-003`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `valoracion_manual_id` | `Id` | Obligatorio | Inmutable | `INV-003`, `D3` |
| `cartera_cuenta_id` | `Id` | Obligatorio | Inmutable | `INV-002`, `INV-003`, `CUE-003`, `DM-7` |
| `activo_inversion_id` | `Id` | Obligatorio | Inmutable | `INV-002`, `INV-003`, `INV-007`, `DM-7` |
| `fecha_valoracion` | `CivilDate` | Obligatorio | Editable | `INV-003`, `D5` |
| `importe_valoracion` | `MoneyEUR` | Obligatorio | Editable | `INV-003`, `CUE-007`, `D5` |

- **Referencias y cardinalidades:** saliente a `CUENTA` (`1 : 0..*` desde `CUENTA`, `valora_cartera`, solo naturaleza `Cartera de inversión`); saliente a `ACTIVO_INVERSION` (`1 : 0..*` desde `ACTIVO_INVERSION`, `valora_activo`). Sin referencias entrantes.
- **Restricciones de integridad y concurrencia (`D4`):** unicidad lógica por `(cartera_cuenta_id, activo_inversion_id, fecha_valoracion)` (`DL-B5`); dominio de importe, elegibilidad de `CUENTA` y `ACTIVO_INVERSION`, y reglas de corrección/eliminación según `INV-002`, `INV-003`, `INV-007`, `CUE-003`, `CIC-009`, `CIC-011` y `CIC-022`. Protección `D4` frente a inserción concurrente duplicada sobre dicha unicidad en la ventana de `PF-001` (`CIC-014`, `DL-B5`).
- **Fuente única de verdad:** no persiste posición materializada, valoración efectiva resuelta, resultado económico, rentabilidad ni agregados de cartera (`INV-002`, `INV-005`, `INV-006`, `DM-7`).

#### `CAPITAL_ANTERIOR_POSICION`
- **Dominio propietario:** `INV`.
- **Identificadores:** primario `capital_anterior_posicion_id` (`INV-004`, `D3`). Clave candidata única: `(cartera_cuenta_id, activo_inversion_id)` (`INV-004`, `DM-7`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `capital_anterior_posicion_id` | `Id` | Obligatorio | Inmutable | `INV-004`, `D3` |
| `cartera_cuenta_id` | `Id` | Obligatorio | Inmutable | `INV-002`, `INV-004`, `CUE-003`, `DM-7` |
| `activo_inversion_id` | `Id` | Obligatorio | Inmutable | `INV-002`, `INV-004`, `INV-007`, `DM-7` |
| `estado_capital_anterior` | `Enum(SinInformar, Informado, NoExistiaAntes)` | Obligatorio (por defecto `SinInformar`) | Editable | `INV-004`, `CUE-010` |
| `importe_capital_anterior` | `MoneyEUR` | Condicional según `INV-004` | Editable | `INV-004`, `CUE-007`, `D5` |

- **Referencias y cardinalidades:** saliente a `CUENTA` (`1 : 0..*` desde `CUENTA`, `declara_cartera`, solo naturaleza `Cartera de inversión`); saliente a `ACTIVO_INVERSION` (`1 : 0..*` desde `ACTIVO_INVERSION`, `declara_activo`). Sin referencias entrantes.
- **Restricciones de integridad y concurrencia (`D4`):** unicidad `(cartera_cuenta_id, activo_inversion_id)` (`INV-004`); coherencia entre `estado_capital_anterior` e `importe_capital_anterior`, tratamiento de ausencia y elegibilidad de `CUENTA` y `ACTIVO_INVERSION` según `INV-002`, `INV-004`, `INV-007`, `CUE-003`, `CUE-007` y `CUE-010`. Protección `D4` frente a doble alta concurrente para el mismo par (*phantom read*).
- **Fuente única de verdad:** no persiste métricas de aportación, recuperación, capital neto, resultado, rentabilidad ni posición materializada (`INV-002`, `INV-005`, `INV-006`, `DM-7`).

### 3.9 Dominio `DEU` (5 entidades)

> **Identidad global `DEU-001` bajo `DM-3` y `DL-B1`:** `DEUDA_EXTERNA`, `PRESTAMO_INTERNO`, `OBLIGACION_COMPARTIDA_PADRE` y `OBLIGACION_COMPARTIDA_HIJA` comparten un espacio lógico único global de emisión de `id` en el puerto `D3` de `DEU`, sin entidad adicional de registro (sin fusionarlas ni eliminarlas físicamente, `DEU-001`, `DM-3`, `DL-B1`). La naturaleza queda fijada por la entidad propietaria.

#### `DEUDA_EXTERNA`
- **Dominio propietario:** `DEU`.
- **Identificadores:** primario `deuda_externa_id` global único de `DEU` (`DEU-001`, `DM-3`, `D3`, `DL-B1`). Sin clave natural única (`DEU-001`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `deuda_externa_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DM-3`, `D3`, `DL-B1` |
| `nombre` | `Text` | Obligatorio | Editable | `DEU-001` |
| `estado_maestro` | `Enum(Activa, Inactiva)` | Obligatorio (por defecto `Activa`) | Editable | `DEU-009` |
| `capital_apertura` | `MoneyEUR` | Opcional | Condicional según `DEU-003` | `DEU-003`, `D5` |
| `fecha_inicio` | `CivilDate` | Condicional según `DEU-003` | Condicional según `DEU-003` | `DEU-003`, `D5` |
| `tipo_deuda_info` | `Text` | Opcional | Editable | `DEU-002` |
| `tin_info` | `Decimal` | Opcional | Editable | `DEU-002` |
| `tae_info` | `Decimal` | Opcional | Editable | `DEU-002` |
| `cuota_habitual_info` | `MoneyEUR` | Opcional | Editable | `DEU-002`, `D5` |
| `fecha_vencimiento_info` | `CivilDate` | Opcional | Editable | `DEU-002`, `D5` |

- **Referencias y cardinalidades:** entrante desde `PARTIDA` (`0..* : 0..1` en `PARTIDA` hacia `DEUDA_EXTERNA`, `asocia_externa`, `DEU-004`, `PLA-001`); entrante desde `MOVIMIENTO` (`0..1 : 0..*`, `amortizacion_extraordinaria`, `DEU-006`). Sin referencias salientes directas.
- **Restricciones de integridad y concurrencia (`D4`):** identidad global sin eliminación física (`DL-B1`); dominio, obligatoriedad condicional, editabilidad de apertura, cotas temporales y límites de capital conforme a `DEU-001`, `DEU-003`, `DEU-007`, `DEU-008`, `DEU-009` y `MOV-010`. Protección `D4` frente a concurrencia entre cambios de apertura, cuotas/amortizaciones y `fecha_inicio` (`PF-001`, `PF-012`, `CIC-014`).
- **Fuente única de verdad:** no persiste capital pendiente, situación derivada ni cuadros de amortización (`DEU-002`, `DEU-007`, `DEU-009`, `DEU-010`).

#### `DESGLOSE_CUOTA_EXTERNA`
- **Dominio propietario:** `DEU` *(`DM-1`)*.
- **Identificadores:** primario `desglose_cuota_externa_id` (`DEU-005`, `DM-1`, `D3`). Clave candidata única: `(movimiento_id)` (`1 : 0..1` desde `MOVIMIENTO`, `DEU-005`, `DM-1`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `desglose_cuota_externa_id` | `Id` | Obligatorio | Inmutable | `DEU-005`, `DM-1`, `D3` |
| `movimiento_id` | `Id` | Obligatorio | Inmutable | `DEU-005`, `DM-1` |
| `capital_amortizado` | `MoneyEUR` | Obligatorio | Editable | `DEU-005`, `DEU-008`, `D5` |
| `intereses` | `MoneyEUR` | Obligatorio | Editable | `DEU-005`, `DEU-008`, `D5` |
| `otros_costes` | `MoneyEUR` | Obligatorio | Editable | `DEU-005`, `DEU-008`, `D5` |

- **Referencias y cardinalidades:** saliente a `MOVIMIENTO` (`1 : 0..1` desde `MOVIMIENTO`, `desglosa_cuota`, `DEU-005`, `DM-1`). Sin referencias entrantes ni FK redundante a `DEUDA_EXTERNA` (derivada vía `MOVIMIENTO` → `PARTIDA` → `DEUDA_EXTERNA`, `DEU-004`, `DEU-005`).
- **Restricciones de integridad y concurrencia (`D4`):** unicidad de `movimiento_id`; dominio de componentes, conciliación con el `MOVIMIENTO` asociado, elegibilidad de `MOVIMIENTO` y límites de edición regidos por `DEU-004`, `DEU-005`, `DEU-007`, `DEU-008`, `MOV-010` y `CIC-022`. Protección `D4`: escritura atómica junto a `MOVIMIENTO` serializada por `DEUDA_EXTERNA` (`PF-002`, `PF-003`, `PF-012`).
- **Fuente única de verdad:** no persiste `deuda_externa_id`, importe total ni capital pendiente (`DEU-005`, `DEU-007`).

#### `PRESTAMO_INTERNO`
- **Dominio propietario:** `DEU`.
- **Identificadores:** primario `prestamo_interno_id` global único de `DEU` (`DEU-001`, `DM-3`, `D3`, `DL-B1`). Clave candidata única: `(movimiento_origen_id)` (`1 : 0..1` desde `MOVIMIENTO`, `DEU-003`, `DEU-004`, `DEU-008`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `prestamo_interno_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DM-3`, `D3`, `DL-B1` |
| `movimiento_origen_id` | `Id` | Obligatorio | Inmutable | `DEU-004` |
| `estado_logico` | `Enum(Vigente, Anulado)` | Obligatorio (por defecto `Vigente`) | Editable | `DEU-008`, `DEU-009` |
| `regla_caducidad` | `Enum(SinCaducidad, AlCierreCicloAsociado, FechaConcreta)` | Obligatorio | Editable | `DEU-002`, `DEU-009` |
| `fecha_caducidad` | `CivilDate` | Condicional según `DEU-002` | Editable | `DEU-002`, `DEU-009`, `D5` |

- **Referencias y cardinalidades:** saliente a `MOVIMIENTO` (`1 : 0..1` desde `MOVIMIENTO`, `origina_interno`, `DEU-004`); entrante desde `MOVIMIENTO` (`0..1 : 0..*`, `liquida_interno`, `DEU-011`, `DEU-012`), cardinalidad que preserva las múltiples reposiciones posteriores conforme a `DL-A3`.
- **Restricciones de integridad y concurrencia (`D4`):** identidad global sin eliminación física (`DL-B1`); unicidad de `movimiento_origen_id` (`DEU-004`); coherencia de caducidad, exclusión mutua en `GAS-004`, transiciones de `estado_logico`, protección de cuentas y elegibilidad de liquidaciones según `DEU-001`..`DEU-004`, `DEU-007`..`DEU-009`, `DEU-011`, `DEU-012`, `GAS-004` y `CUE-008`. Protección `D4` frente a carrera en `GAS-004`, liquidaciones concurrentes y desactivación de `CUENTA` (`PF-005`, `PF-007`, `PF-016`).
- **Fuente única de verdad:** no persiste `nombre`, `agrupador_id`, `ciclo_id`, importe inicial, `fecha_inicio`, derivados de pendiente/exceso ni situación derivada (`DEU-001`..`DEU-004`, `DEU-007`, `DEU-009`). Las marcas `A reponer` y `Anticipo` se derivan en vivo exclusivamente de la instancia `PRESTAMO_INTERNO` con `estado_logico = Vigente` vinculada mediante `movimiento_origen_id`, sin persistirse booleanos redundantes en `MOVIMIENTO` (`DL-A2`, `DEU-004`, `DEU-008`, `DEU-009`).

#### `OBLIGACION_COMPARTIDA_PADRE`
- **Dominio propietario:** `DEU`.
- **Identificadores:** primario `obligacion_compartida_padre_id` global único de `DEU` (`DEU-001`, `DM-3`, `D3`, `DL-B1`). Clave candidata única: `(agrupador_id)` (`1 : 0..1` desde `AGRUPADOR`, `DEU-004`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `obligacion_compartida_padre_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DM-3`, `D3`, `DL-B1` |
| `agrupador_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DEU-004`, `MOV-017` |

- **Referencias y cardinalidades:** saliente a `AGRUPADOR` (`1 : 0..1` desde `AGRUPADOR`, `padre_compartido`, solo naturaleza `Compartido`, `DEU-004`); entrante desde `OBLIGACION_COMPARTIDA_HIJA` (`1 : 0..*`, `agrupa_hijos`, `DEU-001`).
- **Restricciones de integridad y concurrencia (`D4`):** identidad global sin eliminación física (`DL-B1`); unicidad de `agrupador_id` de naturaleza `Compartido` (`DEU-004`, `MOV-017`); creación atómica conjunta con el `AGRUPADOR` `Compartido` y la regla por defecto del propietario (`PF-008`, `GAS-CMP-001`, `DM-4`). Protección `D4` frente a doble padre concurrente (*phantom read*) y cierre en cascada concurrente (`GAS-CMP-002`, `GAS-CMP-004`).
- **Fuente única de verdad:** no persiste totales, situación derivada, estado operativo (reside en `AGRUPADOR`, `GAS-CMP-002`) ni principal (`DEU-001`, `DEU-007`, `DEU-009`).

#### `OBLIGACION_COMPARTIDA_HIJA`
- **Dominio propietario:** `DEU`.
- **Identificadores:** primario `obligacion_compartida_hija_id` global único de `DEU` (`DEU-001`, `DM-3`, `D3`, `DL-B1`). Única clave candidata natural: `(asociacion_participante_id)` (`1 : 0..1` desde `ASOCIACION_AGRUPADOR_PARTICIPANTE`, `DM-8a`). El par `(obligacion_padre_id, asociacion_participante_id)` **no** es clave candidata: constituye una **superclave** redundante respecto a la clave candidata mínima `(asociacion_participante_id)` (mecanismo opcional del diseño físico, conforme a la convención de superclaves del modelo lógico).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `obligacion_compartida_hija_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DM-3`, `D3`, `DL-B1` |
| `obligacion_padre_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DEU-004` |
| `asociacion_participante_id` | `Id` | Obligatorio | Inmutable | `DEU-001`, `DEU-004`, `MOV-018`, `DM-8a` |

- **Referencias y cardinalidades:** saliente a `OBLIGACION_COMPARTIDA_PADRE` (`1 : 0..*` desde `OBLIGACION_COMPARTIDA_PADRE`, `agrupa_hijos`); saliente a `ASOCIACION_AGRUPADOR_PARTICIPANTE` (`1 : 0..1` desde `ASOCIACION_AGRUPADOR_PARTICIPANTE`, `obligacion_por_par`, `DM-8a`). **Sin referencia directa con `MOVIMIENTO` (`DM-8a`):** la vinculación de operaciones con tercero se resuelve vía `ASOCIACION_AGRUPADOR_PARTICIPANTE` (modelo lógico).
- **Restricciones de integridad y concurrencia (`D4`):** identidad global sin eliminación física (`DL-B1`); alineado con el modelo lógico (`agrupador_id`): invariante lógico de coincidencia exacta de `agrupador_id` entre `OBLIGACION_COMPARTIDA_PADRE.agrupador_id` y `ASOCIACION_AGRUPADOR_PARTICIPANTE.agrupador_id` (naturaleza `Compartido`, `DEU-001`, `DEU-004`, `MOV-018`, `DM-8a`); exclusión del propietario (`DEU-001`, `DM-4`); reglas de conservación histórica según `DEU-008` y `MOV-018`. Protección `D4` frente a doble creación concurrente al coincidir `PF-002` y `PF-008` (*phantom read*), y serialización en `PF-016` bajo las reglas de cobertura, exceso y excepción de déficit sobrevenido (por devolución comercial y correcciones admitidas) de `DEU-008`, `DEU-012` y `GAS-003`.
- **Fuente única de verdad:** no persiste `agrupador_id` ni `participante_id` redundantes (`DM-8a`), ni magnitudes derivadas, estado operativo o situación derivada (`DEU-001`, `DEU-007`, `DEU-009`).

### 3.10 Dominio `PLA` (5 entidades)

#### `PARTIDA`
- **Dominio propietario:** `PLA`.
- **Identificadores:** primario `partida_id` (`PLA-001`, `PLA-002`, `D3`). Sin clave natural única (`PLA-003`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `partida_id` | `Id` | Obligatorio | Inmutable | `PLA-001`, `PLA-002`, `D3` |
| `nombre` | `Text` | Obligatorio | Editable | `PLA-001`, `PLA-003` |
| `estado` | `Enum(Activa, Inactiva)` | Obligatorio (por defecto `Activa`) | Editable | `PLA-002` |
| `comportamiento_dprima` | `Enum(Single, Padre, Hija)` | Obligatorio | Condicional según `PLA-001` | `PLA-001` |
| `padre_partida_id` | `Id` | Condicional según `PLA-001` | Condicional según `PLA-001`, `PLA-002` | `PLA-001`, `PLA-002` |
| `deuda_externa_id` | `Id` | Opcional | Condicional según `DEU-004` | `DEU-004`, `PLA-001` |

- **Referencias y cardinalidades:** saliente autorreferencial a `PARTIDA` (`0..1 : 0..*`, `padre_hija`); saliente a `DEUDA_EXTERNA` (`0..* : 0..1`, `asocia_externa`, `DEU-004`). Entrantes desde `MOVIMIENTO` (`0..1 : 0..*`, `imputa`), `AGRUPADOR` (`0..1 : 0..*`, `imputa_heredable`), `LINEA_PLANIFICACION` (`1 : 0..*`, `planifica`), `PREVISION_PARTIDA_PADRE` (`1 : 0..*`, `preve_padre`) y `LINEA_PREVISION_HIJA` (`1 : 0..*`, `preve_hija`).
- **Restricciones de integridad y concurrencia (`D4`):** sin eliminación física ni fusión, estructura jerárquica `D′`, reglas de estado/dependencias y exclusión mutua e inmutabilidad de `deuda_externa_id` regidas por `PLA-001`, `PLA-002`, `PLA-003`, `DEU-004` y `MOV-017`. Protección `D4` frente a carreras `PF-002`/`PF-008`/`PF-012` (*phantom reads* sobre dependencias activas o uso incompatible).
- **Fuente única de verdad:** no persiste consumo neto, ejecución real, modalidad por ciclo ni referencias a `CLA` (`CLA-001`, `PLA-001`, `PLA-004`).

#### `PLANIFICACION_CICLO`
- **Dominio propietario:** `PLA` *(`DM-5a`, `DL-B2`)*.
- **Identificadores:** primario `planificacion_ciclo_id` (`PLA-006`, `MOV-014`, `D3`). Claves candidatas condicionales mínimas (`DL-B2`): (a) única `(ciclo_id)` cuando `ciclo_id` está informado (`PLA-006`); (b) unicidad global condicional de como máximo una instancia con `ciclo_id` ausente (borrador anticipado, `PLA-013`, `DM-5a`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `planificacion_ciclo_id` | `Id` | Obligatorio | Inmutable | `PLA-006`, `MOV-014`, `D3` |
| `ciclo_id` | `Id` | Condicional según `DM-5a` | Inmutable | `PLA-006`, `PLA-013`, `DM-5a`, `DL-B2` |
| `estado_plan` | `Enum(Borrador, Confirmada)` | Obligatorio (por defecto `Borrador`) | Editable | `PLA-008`, `PLA-013` |
| `importe_base_mensual` | `MoneyEUR` | Opcional | Editable | `PLA-006`, `CUE-010`, `D5` |
| `importe_esencial_mensual` | `MoneyEUR` | Opcional | Editable | `PLA-006`, `INF-010`, `CUE-010`, `D5` |

- **Referencias y cardinalidades:** saliente a `CICLO` (`0..1 : 0..1` desde `CICLO`, `planifica`, `DM-5a`). Entrantes desde `LINEA_PLANIFICACION` (`1 : 0..*`, `incluye`), `PREVISION_PARTIDA_PADRE` (`0..1 : 0..*`, `propone_prevision_borrador`, exclusivo de la instancia sin `ciclo_id`, `DM-5a`, `DM-5b`, `DL-B2`) y `MOVIMIENTO` (`0..1 : 0..*`, `origina_pendiente`, exclusivo de instancias con `ciclo_id`, `MOV-014`, `PLA-008`, `PLA-009`, `PLA-013`).
- **Restricciones de integridad y concurrencia (`D4`):** ámbito y aislamiento de la instancia sin `ciclo_id` conforme a `PLA-007`, `PLA-008`, `PLA-009`, `PLA-011`, `PLA-013`, `INF-008` e `INF-010` (`DL-B2`). **Base lógica de irreversibilidad `PLA-008`:** la elegibilidad de retorno a `Borrador` y la irreversibilidad se evalúan sobre el atributo lógico **`MOVIMIENTO.confirmado_en`** (`InstantUTC`, `Opcional`, inmutable una vez fijado; según el modelo lógico, `MOV-013`) de los `MOVIMIENTO` vinculados por `origina_pendiente` —preservando la evidencia aunque un movimiento confirmado sea anulado posteriormente (`MOV-008`, `PLA-008`)— y sobre el cierre efectivo del `CICLO` (`CIC-001`, `CIC-006`, `PLA-008`). **Transición lógica de incorporación atómica (`PLA-013`, `PLA-007`, `DL-B2`):** respetando la inmutabilidad de `ciclo_id`, `planificacion_borrador_id`, `LINEA_PLANIFICACION.planificacion_ciclo_id` y `LINEA_PREVISION_HIJA.prevision_padre_id`, al crear el primer ciclo (`Cycles.CreateCycle`, `CIC-001`) o al cerrar y abrir un ciclo posterior (`PF-001`, `Cycles.CloseAndOpen`, `CIC-013`, `CIC-014`), dentro de la misma transacción `D4` se resuelve la opción elegida: al utilizar el borrador, se crea la nueva `PLANIFICACION_CICLO` con `ciclo_id` asignado —recreando sus `LINEA_PLANIFICACION` bajo la nueva identidad y creando las `PREVISION_PARTIDA_PADRE` vigentes sin `planificacion_borrador_id`, con validación de `PLA-007`, actualización de las previsiones existentes sin duplicidades ni solapamientos y sus nuevas `LINEA_PREVISION_HIJA`—; al empezar de cero, se crea una `PLANIFICACION_CICLO` vacía. En ambos casos se elimina atómicamente la instancia borrador sin `ciclo_id` y sus dependientes (`PLA-013`). Protección `D4` frente a doble borrador anticipado (*phantom read*) y carreras entre la edición o el descarte concurrente del borrador y `Cycles.CreateCycle`, `PF-001`, `PF-006` y `PF-010`.
- **Fuente única de verdad:** no persiste márgenes, ejecución real, coberturas ni histórico de borradores anticipados (`PLA-009`, `PLA-011`, `PLA-013`, `INF-010`).

#### `LINEA_PLANIFICACION`
- **Dominio propietario:** `PLA` *(`DM-5a`)*.
- **Identificadores:** primario `linea_planificacion_id` (`PLA-006`, `D3`). Claves candidatas: (a) única `(planificacion_ciclo_id, partida_id)`; (b) única condicional `(planificacion_ciclo_id, cuenta_destino_id)` cuando `cuenta_destino_id` está informado (`PLA-010`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `linea_planificacion_id` | `Id` | Obligatorio | Inmutable | `PLA-006`, `D3` |
| `planificacion_ciclo_id` | `Id` | Obligatorio | Inmutable | `PLA-006`, `PLA-013`, `DM-5a` |
| `partida_id` | `Id` | Obligatorio | Inmutable | `PLA-001`, `PLA-006` |
| `modalidad_operativa` | `Enum(GastoReal, AsignacionFondos)` | Obligatorio | Editable | `PLA-005`, `PLA-008` |
| `importe_ciclo` | `MoneyEUR` | Opcional | Editable | `PLA-006`, `CUE-010`, `D5` |
| `cuenta_destino_id` | `Id` | Condicional según `PLA-010` | Editable | `PLA-008`, `PLA-010`, `CUE-003` |

- **Referencias y cardinalidades:** saliente a `PLANIFICACION_CICLO` (`1 : 0..*` desde `PLANIFICACION_CICLO`, `incluye`); saliente a `PARTIDA` (`1 : 0..*` desde `PARTIDA`, `planifica`); saliente a `CUENTA` (`0..1 : 0..*` desde `CUENTA`, `destino_exclusivo`, solo naturaleza `Efectivo`, `PLA-010`). Sin referencias entrantes.
- **Restricciones de integridad y concurrencia (`D4`):** unicidad `(planificacion_ciclo_id, partida_id)`; exclusividad condicional de `cuenta_destino_id` por planificación (`PLA-010`); elegibilidad de `PARTIDA`, `modalidad_operativa`, `importe_ciclo` y `cuenta_destino_id` conforme a `PLA-001`, `PLA-005`, `PLA-006`, `PLA-008`, `PLA-010`, `CUE-003` y `CUE-008`. Protección `D4` frente a asignación duplicada concurrente de `cuenta_destino_id` y desactivación concurrente de `CUENTA` (`PF-010`, `CUE-008`).
- **Fuente única de verdad:** no persiste sugerencias, consumo neto, ejecución real ni movimientos derivados (`PLA-004`, `PLA-007`, `PLA-009`, `PLA-010`).

#### `PREVISION_PARTIDA_PADRE`
- **Dominio propietario:** `PLA` *(`DM-5a`, `DM-5b`, `DL-B2`)*.
- **Identificadores:** primario `prevision_partida_padre_id` (`PLA-007`, `D3`). Sin clave natural puntual suficiente para intervalos: restricción de no solape por `partida_padre_id` dentro de cada ámbito (`planificacion_borrador_id` ausente frente a informado, `PLA-007`, `PLA-013`, `DM-5a`, `DM-5b`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `prevision_partida_padre_id` | `Id` | Obligatorio | Inmutable | `PLA-007`, `D3` |
| `partida_padre_id` | `Id` | Obligatorio | Inmutable | `PLA-001`, `PLA-007` |
| `planificacion_borrador_id` | `Id` | Condicional según `DM-5a`, `DM-5b` | Inmutable | `PLA-007`, `PLA-013`, `DM-5a`, `DM-5b`, `DL-B2` |
| `mes_inicio` | `YearMonth` | Obligatorio | Editable | `PLA-007`, `CIC-015`, `PLA-013` |
| `mes_fin` | `YearMonth` | Obligatorio | Editable | `PLA-007`, `CIC-015`, `PLA-013` |

- **Referencias y cardinalidades:** saliente a `PARTIDA` (`1 : 0..*` desde `PARTIDA`, `preve_padre`, solo `comportamiento_dprima = Padre`); saliente a `PLANIFICACION_CICLO` (`0..1 : 0..*` desde `PLANIFICACION_CICLO`, `propone_prevision_borrador`, exclusivo de la instancia sin `ciclo_id`, `DM-5a`, `DM-5b`, `DL-B2`); entrante desde `LINEA_PREVISION_HIJA` (`1 : 0..*`, `desglosa`).
- **Restricciones de integridad y concurrencia (`D4`):** orden y no solape del rango `[mes_inicio, mes_fin]` por `partida_padre_id` y ámbito conforme a `PLA-007` y `CIC-015`; ámbito condicional de `planificacion_borrador_id` solo hacia la instancia sin `ciclo_id` (`DM-5a`, `DM-5b`, `DL-B2`); aislamiento funcional de propuestas de borrador respecto a consultas vigentes y vista anual (`PLA-007`, `PLA-013`). **Incorporación atómica (`PLA-013`, `PLA-007`, `DL-B2`):** en `Cycles.CreateCycle` para el primer ciclo o `PF-001` para cierre/apertura posterior, creación atómica de nuevas instancias vigentes (con `planificacion_borrador_id` ausente, validando no solape `PLA-007` y actualización de las previsiones existentes sin duplicidades ni solapamientos) y recreación de sus `LINEA_PREVISION_HIJA`, junto con la eliminación atómica de las instancias borrador y sus dependientes en la misma transacción `D4`. Protección `D4` frente a rangos solapados concurrentes (*phantom read* de predicado de rango) y carreras con `Cycles.CreateCycle` o `PF-001`.
- **Fuente única de verdad:** no persiste `ciclo_id`, magnitudes calculadas, sugerencias ni vista anual (`PLA-007`, `CIC-015`, `DM-5b`).

#### `LINEA_PREVISION_HIJA`
- **Dominio propietario:** `PLA` *(`DM-5a`)*.
- **Identificadores:** primario `linea_prevision_hija_id` (`PLA-007`, `D3`). Clave candidata única: `(prevision_padre_id, partida_hija_id)` (`PLA-007`).

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `linea_prevision_hija_id` | `Id` | Obligatorio | Inmutable | `PLA-007`, `D3` |
| `prevision_padre_id` | `Id` | Obligatorio | Inmutable | `PLA-007` |
| `partida_hija_id` | `Id` | Obligatorio | Inmutable | `PLA-001`, `PLA-007` |
| `importe_previsto` | `MoneyEUR` | Opcional | Editable | `PLA-007`, `CUE-010`, `D5` |
| `excluida_manualmente` | `Boolean` | Obligatorio (por defecto `false`) | Editable | `PLA-007`, `PLA-013`, `DL-B3` |

- **Referencias y cardinalidades:** saliente a `PREVISION_PARTIDA_PADRE` (`1 : 0..*` desde `PREVISION_PARTIDA_PADRE`, `desglosa`); saliente a `PARTIDA` (`1 : 0..*` desde `PARTIDA`, `preve_hija`, solo `Hija`). Sin referencias entrantes.
- **Restricciones de integridad y concurrencia (`D4`):** unicidad `(prevision_padre_id, partida_hija_id)`; coherencia jerárquica entre `partida_hija_id` y `PREVISION_PARTIDA_PADRE.partida_padre_id` (`PLA-001`, `PLA-007`); dominio de `importe_previsto` conforme a `PLA-007` y `CUE-010`; casilla de exclusión manual `excluida_manualmente` como único soporte de la exclusión explícita, sin atributo de motivo (`PLA-007`, `DL-B3`). Protección `D4` frente a duplicado concurrente y carrera con reparentado/desactivación de `PARTIDA` (`PLA-002`).
- **Fuente única de verdad:** no persiste estado propio de línea ni magnitudes calculadas (`PLA-007`).

### 3.11 Dominio `NOM` (1 entidad; `NOM-012` excluido conforme a `D6`)

#### `PAGA`
- **Dominio propietario:** `NOM` *(`DM-8b`)*.
- **Identificadores:** primario `paga_id` (`NOM-001`, `D3`). Clave candidata condicional mínima: única `(movimiento_ingreso_id)` cuando `movimiento_ingreso_id` está informado (`1 : 0..1`, `NOM-005`). **Sin unicidad por `(mes_salarial, tipo_paga)` (`NOM-002`).**

| Atributo lógico | Tipo lógico | Obligatoriedad | Mutabilidad | Referencia |
| --- | --- | --- | --- | --- |
| `paga_id` | `Id` | Obligatorio | Inmutable | `NOM-001`, `D3` |
| `mes_salarial` | `YearMonth` | Obligatorio | Editable | `NOM-001`, `NOM-003` |
| `tipo_paga` | `Enum(Ordinaria, Bonus)` | Obligatorio | Condicional según `NOM-005` | `NOM-001`, `NOM-005` |
| `indicador_guardia` | `Boolean` | Opcional | Editable | `NOM-001`, `NOM-004` |
| `devengo` | `MoneyEUR` | Opcional | Editable | `NOM-001`, `CUE-010`, `D5` |
| `base_irpf` | `MoneyEUR` | Opcional | Editable | `NOM-001`, `CUE-010`, `D5` |
| `tipo_irpf` | `Decimal` | Opcional | Editable | `NOM-001`, `NOM-008`, `CUE-010` |
| `importe_variable` | `MoneyEUR` | Opcional | Editable | `NOM-001`, `CUE-010`, `D5` |
| `neto_historico` | `MoneyEUR` | Condicional según `NOM-006`, `NOM-007` | Condicional según `NOM-006`, `NOM-007` | `NOM-006`, `NOM-007`, `D5` |
| `movimiento_ingreso_id` | `Id` | Opcional | Editable | `NOM-005`, `NOM-007` |
| `nota` | `Text` | Opcional | Editable | `NOM-001` |
| `procedencia` | `Text` | Opcional | Editable | `NOM-001` |
| `revision` | `Text` | Opcional | Editable | `NOM-001` |

- **Referencias y cardinalidades:** saliente a `MOVIMIENTO` (`0..1 : 0..1` desde `PAGA`, `asocia_ingreso`, `NOM-005`). Sin referencias entrantes.
- **Restricciones de integridad y concurrencia (`D4`):** ausencia de unicidad sobre `(mes_salarial, tipo_paga)` (`NOM-002`); unicidad condicional de `movimiento_ingreso_id` (`1 : 0..1`, `NOM-005`); compatibilidad `tipo_paga`–`SUBTIPO_MOVIMIENTO` conforme a `NOM-005`, `MOV-006` e `ING-001`; separación de régimen y exclusiones entre `neto_historico` y `movimiento_ingreso_id` regidas por `NOM-006`, `NOM-007` y `CIC-013`. Protección `D4` frente a doble asociación concurrente del mismo `MOVIMIENTO` (*phantom read*), cambio concurrente de `subtipo_movimiento_code`/anulación en `PF-003` y fijación concurrente de frontera `CIC-013` en `PF-001`.
- **Fuente única de verdad:** `neto_historico` responde exclusivamente al régimen de `NOM-006`; la resolución de neto en seguimiento sigue `NOM-007` y `CUE-010`. No persiste derivados (`NOM-008`) ni acumulados anuales (`NOM-009`). **Exclusión explícita:** cero atributos ni entidades diseñadas para `NOM-012` (`D6`).

### 3.12 Dominio `INF` (0 entidades — confirmación explícita)

Confirmación explícita: el dominio **`INF` tiene cero (0) entidades persistidas**, cero instantáneas materializadas, cero agregados persistidos y cero estados propios de periodo (`INF-003`, `INF-009`, `D3`, `D6`). Todas sus vistas e indicadores se calculan en vivo consumiendo capacidades de solo lectura de los dominios propietarios.

### 3.13 Mapeo sin persistencia propia: `ING`, `TRA` (`D2`, `DM-1`, `DM-2`, `DM-8a`)

| Dominio | Entidades propias persistidas | Expresión estructural en `MOVIMIENTO` y vínculos | Derivados en vivo / reglas propietarias |
| --- | --- | --- | --- |
| `ING` | Ninguna (`D2`) | `MOVIMIENTO` (`tipo_movimiento_code`, `subtipo_movimiento_code`, `cuenta_origen_id`, `cuenta_destino_id`; `MOV-003`, `MOV-006`, `ING-001`); vínculo salarial `0..1 : 0..1` alojado en `PAGA` (según el modelo lógico, `NOM-005`) | `ING-001` |
| `TRA` | Ninguna (`D2`) | `MOVIMIENTO` (`tipo_movimiento_code`, `subtipo_movimiento_code`, `cuenta_origen_id`, `cuenta_destino_id`; `MOV-003`, `MOV-006`, `TRA-001`), enlaces opcionales `planificacion_ciclo_origen_id` (`PLA-009`, `MOV-014`), `movimiento_origen_financiacion_id` (`0..1 : 0..1`, `GAS-004`, `MOV-014`, `DL-A3`), `movimiento_origen_devolucion_id` (`GAS-003`), `prestamo_interno_liquidado_id` (`DEU-011`, `DEU-012`) y `asociacion_agrupador_participante_id` (`DM-2`, `DM-8a`, `MOV-014`); marca `Anticipo` derivada en vivo de la instancia `PRESTAMO_INTERNO` con `estado_logico = Vigente` vinculada por `movimiento_origen_id` (modelo lógico; `DEU-004`, `DEU-008`, `DL-A2`) | `TRA-001` |

`GAS` conserva `GASTO_HISTORICO`, la entidad de gasto anterior al seguimiento definida en §3.6. Sus operaciones financieras durante el seguimiento siguen expresándose sobre `MOVIMIENTO` y sus vínculos. `ING` y `TRA` no tienen entidades persistidas propias: sus operaciones se expresan sobre `MOVIMIENTO` y sus vínculos. Las reglas y cálculos permanecen en sus dominios propietarios.

### 3.14 Matriz transversal de invariantes lógicos de concurrencia, TOCTOU y *phantom reads* (`D4`)

| Proceso / ámbito | Entidades involucradas | Riesgo TOCTOU / *phantom read* | Invariante lógico protegido | Alcance de serialización lógica (`D4`) |
| --- | --- | --- | --- | --- |
| `CIC-001` / `PF-001` (`Cycles.CreateCycle`, `Cycles.CloseAndOpen`, `Planning.ResolveAdvanceDraft`) | `CICLO`, `PLANIFICACION_CICLO`, `LINEA_PLANIFICACION`, `PREVISION_PARTIDA_PADRE`, `LINEA_PREVISION_HIJA`, `VALORACION_MANUAL`, `DEUDA_EXTERNA`, `PRESTAMO_INTERNO`, `PAGA`, `MOVIMIENTO`, `GASTO_HISTORICO`, `IMPORTACION_INICIAL`, `REGISTRO_ORIGEN_IMPORTADO`, `DECLARACION_COBERTURA_GASTO_HISTORICO` | Inserción concurrente de valoración, movimiento o apertura en el intervalo de cierre tras lectura previa; mutación, alta o descarte concurrente del borrador anticipado durante la creación del primer ciclo o el cierre/apertura posterior (`PLA-013`, `DL-B2`); fijación inicial de frontera `CIC-013` concurrente con gastos históricos o importación; carrera con `MOVIMIENTO.confirmado_en` (`MOV-013`) | `CIC-001`, `CIC-013`, `CIC-014`, `INV-003`, `DEU-003`, `DEU-009`, `GAS-005`, `PLA-007`, `PLA-008`, `PLA-013`, `MOV-013`, `NOM-006`, `PF-017` | Transacción atómica con protección de rango sobre el intervalo de cierre y serialización de la resolución del borrador con `Cycles.CreateCycle` o `PF-001`; fijar y revalidar la frontera de seguimiento antes de aceptar registros/importación históricos; exclusión sobre `CICLO` abierto + borrador anticipado único y recreación/eliminación atómica del borrador con actualización de previsiones sin duplicidades ni solapamientos (`PLA-013`, `DL-B2`) |
| `PF-002` (`Movements.Register`) | `MOVIMIENTO`, `DESGLOSE_CUOTA_EXTERNA`, `DEUDA_EXTERNA`, `PRESTAMO_INTERNO`, `OBLIGACION_COMPARTIDA_HIJA`, `ACTIVO_INVERSION`, `PARTIDA` | *Phantom read* al crear primera `OBLIGACION_COMPARTIDA_HIJA`; escritura concurrente sobre `DEUDA_EXTERNA`; alta concurrente con desactivación de `ACTIVO_INVERSION`/`PARTIDA`/`DEUDA_EXTERNA` o vínculo `PARTIDA`–`DEUDA_EXTERNA` | `MOV-010`, `INV-007`, `PLA-002`, `DEU-001`, `DEU-003`..`DEU-007`, `DEU-009`, `DM-8a` | Transacción atómica revalidando estado de catálogos/maestros y serializando por `DEUDA_EXTERNA` o par `(AGRUPADOR, PARTICIPANTE)` |
| `PF-005` (`Expenses.RegisterWithFinancing`) | `MOVIMIENTO`, `PRESTAMO_INTERNO` | *Phantom read* de doble `PRESTAMO_INTERNO` concurrente en el par coordinado `GAS-004`; anulación coordinada concurrente con confirmación en `PF-006` | `GAS-004`, `DEU-004`, `DEU-008`, `MOV-010`, `MOV-013`, `DL-A3` | Transacción atómica con serialización sobre el par coordinado y sus `PRESTAMO_INTERNO` |
| `PF-006` (`Movements.Confirm`, `Movements.Annull`) | `MOVIMIENTO`, `PLANIFICACION_CICLO`, `PRESTAMO_INTERNO` | Carrera entre confirmación (`MOVIMIENTO.confirmado_en` fijado de forma inmutable una vez informado), anulación posterior y retorno a `Borrador` en `PF-010` | `MOV-008`, `MOV-013`, `PLA-008`, `PLA-009`, `GAS-004`, `DEU-009` | Transacción atómica serializando por `PLANIFICACION_CICLO` origen y `MOVIMIENTO` afectado, revalidando `MOVIMIENTO.confirmado_en` |
| `PF-007` (`Debts.ManageObligation`, `Debts.RegisterInternalRepayment`) | `PRESTAMO_INTERNO`, `MOVIMIENTO`, `CUENTA` | Cambio de estado lógico concurrente con alta de liquidación; doble liquidación concurrente; reactivación concurrente con desactivación de `CUENTA` | `DEU-002`, `DEU-007`..`DEU-009`, `DEU-011`, `CUE-008` | Transacción atómica serializando por `PRESTAMO_INTERNO` y revalidando `CUENTA` protegida |
| `PF-008` (`ManageGroupers`, `ManageParticipants`, `AdjustAgreement`, `CloseAndReopenCase`) | `AGRUPADOR`, `PARTICIPANTE`, `ASOCIACION_AGRUPADOR_PARTICIPANTE`, `REGLA_REPARTO_PARTICIPANTE`, `OBLIGACION_COMPARTIDA_PADRE`, `OBLIGACION_COMPARTIDA_HIJA`, `PARTIDA`, `MOVIMIENTO` | Doble regla inicial del propietario (*phantom read*); cierre en cascada concurrente con operación o ajuste; retirada de asociación concurrente con primera actividad; imputación de `PARTIDA` concurrente con vínculo `DEU` | `DM-4`, `DM-8a`, `GAS-CMP-001`, `GAS-CMP-002`, `GAS-CMP-004`, `DEU-004`, `DEU-008`, `MOV-018` | Transacción atómica serializando por `AGRUPADOR` (y por `PARTIDA` cuando cambia imputación) |
| `PF-010` (`ManageCyclePlan`, `ConfirmPlan`, `ReopenDraft`) y `PF-015` | `PLANIFICACION_CICLO`, `LINEA_PLANIFICACION`, `PREVISION_PARTIDA_PADRE`, `LINEA_PREVISION_HIJA`, `MOVIMIENTO`, `CUENTA`, `CICLO` | Dos borradores anticipados simultáneos (*phantom read*); `cuenta_destino_id` duplicada; solape de rangos en `PREVISION_PARTIDA_PADRE` (*phantom read*); `ConfirmPlan` frente a `PF-001`; `ReopenDraft` frente a confirmación en `PF-006` (evaluado vía `MOVIMIENTO.confirmado_en`, incluso tras anulación posterior) | `DM-5a`, `DM-5b`, `PLA-006`..`PLA-010`, `PLA-013`, `MOV-013`, `CUE-008` | Transacción atómica con exclusión sobre `PLANIFICACION_CICLO` (ciclo o borrador global), rango por `partida_padre_id`, unicidad de destino y lectura consistente de `MOVIMIENTO.confirmado_en` |
| `PF-012` (`Debts.ManageObligation`) | `DEUDA_EXTERNA`, `PARTIDA`, `DESGLOSE_CUOTA_EXTERNA`, `MOVIMIENTO`, `AGRUPADOR` | Cambio de apertura concurrente con primer movimiento; vínculo `PARTIDA`–`DEUDA_EXTERNA` concurrente con imputación incompatible (*phantom read*); cuotas/amortizaciones concurrentes sobre el saldo de la deuda | `DEU-003`..`DEU-007`, `PLA-001`, `PLA-002`, `MOV-010` | Transacción atómica serializando por `DEUDA_EXTERNA` y por `PARTIDA` |
| `PF-016` (`Debts.RegisterSharedSettlement`) | `OBLIGACION_COMPARTIDA_HIJA`, `ASOCIACION_AGRUPADOR_PARTICIPANTE`, `REGLA_REPARTO_PARTICIPANTE`, `PRESTAMO_INTERNO`, `MOVIMIENTO` | Escrituras concurrentes de liquidaciones, devoluciones (`GAS-003`), ajustes (`GAS-CMP-004`) y vínculo opcional a `PRESTAMO_INTERNO` sobre la misma obligación compartida (`DEU-007`, `DEU-008`, `DEU-012`, `GAS-003`, `GAS-CMP-003`, `GAS-CMP-004`) | `DEU-007`, `DEU-008`, `DEU-012`, `GAS-003`, `GAS-CMP-003`, `GAS-CMP-004`, `DM-8a` | Transacción atómica serializando por `AGRUPADOR` `Compartido` / `OBLIGACION_COMPARTIDA_HIJA` y por `PRESTAMO_INTERNO` si hay vínculo opcional |
| `INV` y `NOM` (`ManageAssets`, `RecordValuation`, `SetPriorCapital`, `LinkIncome`) | `ACTIVO_INVERSION`, `VALORACION_MANUAL`, `CAPITAL_ANTERIOR_POSICION`, `PAGA`, `MOVIMIENTO` | Duplicado concurrente de `nombre` normalizado (`norm(nombre)`, *phantom read*, `INV-007`, `DL-B4`); colisión concurrente sobre la unicidad `(cartera_cuenta_id, activo_inversion_id, fecha_valoracion)` en `VALORACION_MANUAL` (`INV-003`, `DL-B5`); colisión en `CAPITAL_ANTERIOR_POSICION`; doble asociación de un `MOVIMIENTO` a `PAGA` o cambio concurrente de `subtipo_movimiento_code` en `PF-003` | `INV-003`, `INV-004`, `INV-007`, `NOM-005`..`NOM-007` | Transacción atómica con restricciones de unicidad lógica y revalidación de `MOVIMIENTO` asociado |
| `PF-017` (importación inicial asistida) | `IMPORTACION_INICIAL`, `REGISTRO_ORIGEN_IMPORTADO`, `PLANIFICACION_CICLO`, `LINEA_PLANIFICACION`, `PREVISION_PARTIDA_PADRE`, `LINEA_PREVISION_HIJA` y destinos de capacidades canónicas (`CICLO`, `CUENTA`, `MOVIMIENTO`, `PRESTAMO_INTERNO`, `GASTO_HISTORICO`, `CAPITAL_ANTERIOR_POSICION`, `PAGA`) | Reanudación concurrente de una fila; cambio de huella entre lectura y aplicación; secuencia inicial de ciclos incompleta o parcial; mutación o descarte concurrente del borrador anticipado y conflicto de previsiones al resolverlo; resultado canónico creado sin correspondencia de origen o correspondencia sin resultado; eliminación manual concurrente con reanudación; conciliación de un lote incompleto como completo; elegibilidad de préstamos inconsistente con el orden temporal reproducido | `CIC-006`, `CIC-013`, `CIC-014`, `CIC-015`, `CIC-017`, `CIC-020`, `CUE-005`, `CUE-006`, `DEU-002`, `DEU-003`, `DEU-004`, `DEU-009`, `DEU-011`, `GAS-005`, `INV-004`, `NOM-006`, `INF-001`, `INF-002`, `PLA-006`, `PLA-007`, `PLA-013`, `PF-017` | Validar e incorporar la secuencia completa inicial de ciclos y sus correspondencias como unidad atómica antes de reproducir movimientos; no exponer un maestro parcial. Si existe borrador anticipado, resolver la decisión explícita con `Planning.ResolveAdvanceDraft` para el ciclo abierto final dentro de esa misma unidad; un fallo conserva el borrador y revierte el maestro. Verificar huella y clave estable de origen dentro de cada unidad de escritura; crear cada resultado mediante la capacidad propietaria y su correspondencia técnica de forma atómica; al cambiar el archivo, detener y requerir revisión; persistir cobertura declarada por ámbito y no cerrar como conciliado mientras haya diferencias. Reproducir originaciones y reposiciones mediante capacidades canónicas con el reloj aislado en la fecha real del hecho; `Debts.PositionsAtDate` usa como corte el instante simulado y solo aplica el cierre efectivo al alcanzar el inicio del ciclo siguiente; no importar estados de obligación ni adelantarlos por haber precargado ciclos cerrados. La eliminación manual de un destino importado conserva atómicamente la correspondencia con disposición `Eliminado manualmente`; reanudarla no recrea el destino. Una correspondencia `Presente` cuyo destino ya no existe requiere revisión, no reproducción silenciosa. La correspondencia técnica no añade atributo ni historial de validación a `CICLO` (`CIC-006`) |
| `PF-018` (gasto histórico) | `GASTO_HISTORICO`, `SUBCATEGORIA`, `DECLARACION_COBERTURA_GASTO_HISTORICO` | Confirmación o retirada concurrente de una declaración frente a una consulta de cobertura del mismo intervalo y ámbito | `GAS-005`, `INF-001`, `PF-018` | Escritura atómica de la declaración por ámbito; la consulta lee datos y declaraciones en una vista coherente y deriva `Completa`, `Parcial` o `No disponible` para ese ámbito |

### 3.15 Frontera de referencias cruzadas del modelo lógico

> **Frontera de referencias cruzadas entre dominios:**
> - `CICLO` ← `PLANIFICACION_CICLO` (`planifica`, `0..1 : 0..1`, `DM-5a`).
> - `CUENTA` ← `VALORACION_MANUAL` (`valora_cartera`, `1 : 0..*`), ← `CAPITAL_ANTERIOR_POSICION` (`declara_cartera`, `1 : 0..*`) y ← `LINEA_PLANIFICACION` (`destino_exclusivo`, `0..1 : 0..*`, `PLA-010`).
> - `MOVIMIENTO` ← `DESGLOSE_CUOTA_EXTERNA` (`desglosa_cuota`, `1 : 0..1`, `DEU-005`), ← `PRESTAMO_INTERNO` (`origina_interno`, `1 : 0..1`, `DEU-004`) y ← `PAGA` (`asocia_ingreso`, `0..1 : 0..1`, `NOM-005`) — FKs alojadas en las entidades correspondientes.
> - `MOVIMIENTO` → `ACTIVO_INVERSION` (`activo_operado`, `0..1 : 0..*`, `INV-001`), → `PARTIDA` (`imputa`, `0..1 : 0..*`, `PLA-001`), → `PLANIFICACION_CICLO` (`origina_pendiente`, `0..1 : 0..*`, `PLA-009`, `DM-5a`), → `DEUDA_EXTERNA` (`amortizacion_extraordinaria`, `0..1 : 0..*`, `DEU-006`) y → `PRESTAMO_INTERNO` (`liquida_interno`, `0..1 : 0..*`, `DEU-011`, `DEU-012`, `DL-A3`).
> - `AGRUPADOR` ← `REGLA_REPARTO_PARTICIPANTE` (`acuerdo_reparto`, `1 : 0..*`) y ← `OBLIGACION_COMPARTIDA_PADRE` (`padre_compartido`, `1 : 0..1`, `DEU-004`); `PARTIDA` ← `AGRUPADOR` (`imputa_heredable`, `0..1 : 0..*`, `MOV-017`).
> - `ASOCIACION_AGRUPADOR_PARTICIPANTE` ← `REGLA_REPARTO_PARTICIPANTE` (`cuota_tercero`, `0..1 : 0..1`, `DM-4`) y ← `OBLIGACION_COMPARTIDA_HIJA` (`obligacion_por_par`, `1 : 0..1`, `DM-8a`).
> - Referencias de `MOVIMIENTO` a claves de entidades de otros dominios: `activo_inversion_id` → `ACTIVO_INVERSION.activo_inversion_id`, `partida_id` → `PARTIDA.partida_id`, `planificacion_ciclo_origen_id` → `PLANIFICACION_CICLO.planificacion_ciclo_id`, `deuda_externa_amortizacion_id` → `DEUDA_EXTERNA.deuda_externa_id` y `prestamo_interno_liquidado_id` → `PRESTAMO_INTERNO.prestamo_interno_id`.

## 4. Diseño físico SQLite

### 4.1 Decisión, escenario y alcance

SQLite es el motor aprobado para el escenario confirmado: aplicación privada y monousuario, un único servidor y almacenamiento persistente local, accesible desde varios dispositivos a través de ese servidor. PostgreSQL queda como alternativa futura si cambian las necesidades. No se incorpora una capa de portabilidad ni se diseña para migrar.

El diseño físico concreta el modelo lógico aprobado de **30 entidades** en un único archivo SQLite local al servidor. No incorpora entidades o atributos de dominio. La integración con Ruby, Rails y Active Record se especifica en [Backend Foundations](backend-foundations.md). Los nombres físicos de tabla y columna de dominio siguen los identificadores `snake_case` del modelo lógico. Rails mantiene además `schema_migrations` y `ar_internal_metadata` como tablas técnicas internas; no son entidades de dominio ni amplían el modelo lógico. Este documento no contiene código de aplicación, DDL ejecutable ni migraciones ejecutables; las referencias a `PRAGMA`, `STRICT`, `CHECK`, índices o triggers describen el diseño aprobado, no scripts listos para ejecutar.

### 4.2 Versión mínima y política de versiones de SQLite

- **Base `STRICT`:** las 30 tablas de dominio son `STRICT`, lo que exige SQLite **3.37.0 o posterior**. Las tablas técnicas internas que Rails mantiene para migraciones y protección de entorno quedan fuera de este requisito de tipado y no cuentan como entidades de dominio.
- **Corrección del WAL-reset bug:** el bug de corrupción de SQLite en modo WAL con dos o más conexiones simultáneas sobre el mismo archivo afecta a versiones desde 3.7.0 hasta 3.51.2; está corregido en **3.51.3** y en **3.53.0 o posterior** (la versión 3.52.0 fue retirada y no se admite). Existen backports del arreglo para 3.44.6 y 3.50.7.
- **Política mínima soportada:** la versión mínima soportada es **SQLite 3.51.3** (o **3.53.0 o posterior**), que satisface el requisito de `STRICT` (`>= 3.37.0`) e incorpora la corrección del WAL-reset bug. No se admite 3.52.0. Un backport anterior solo se acepta si acredita explícitamente la corrección del WAL-reset bug. Se recomienda 3.53.0 o posterior.
- **Comprobación y modo de diario:** cada conexión verifica la versión de SQLite al abrirse y se rechaza la escritura y las migraciones si no cumple esta política. El modo de diario (`WAL` o rollback) y su configuración de proceso y copia se concretan en la estrategia operativa; si se usa `WAL`, el archivo y los ficheros auxiliares permanecen en el mismo host y nunca en un filesystem de red.

### 4.3 Tablas y representación de tipos

Una tabla por entidad lógica existente: `ciclo`, `registro_validacion_ciclo`, `parametros_ciclo`, `entidad_financiera`, `cuenta`, `tipo_movimiento`, `subtipo_movimiento`, `movimiento`, `agrupador`, `participante`, `asociacion_agrupador_participante`, `regla_reparto_participante`, `activo_inversion`, `valoracion_manual`, `capital_anterior_posicion`, `categoria`, `subcategoria`, `detalle`, `partida`, `planificacion_ciclo`, `linea_planificacion`, `prevision_partida_padre`, `linea_prevision_hija`, `deuda_externa`, `desglose_cuota_externa`, `prestamo_interno`, `obligacion_compartida_padre`, `obligacion_compartida_hija`, `paga` y `gasto_historico`.
Se añaden dos tablas técnicas justificadas por `PF-017`: `importacion_inicial` conserva la huella del archivo, estado y cobertura declarada por ámbito; `registro_origen_importado` conserva la correspondencia estable fila-origen/destino. No contienen hechos financieros ni añaden entidades de dominio.
`declaracion_cobertura_gasto_historico` conserva las fechas inclusivas y el ámbito de las coberturas completas confirmadas expresamente por el propietario (`GAS-005`, `INF-001`). El ámbito es todo el histórico (`subcategoria_id` nulo) o una `Subcategoría` existente; no se configura cobertura por `Partida`. Dos índices únicos parciales impiden duplicar una declaración: `(fecha_desde, fecha_hasta)` cuando `subcategoria_id IS NULL`, y `(subcategoria_id, fecha_desde, fecha_hasta)` cuando no es nulo. Se exige `fecha_hasta >= fecha_desde`; retirar una declaración elimina esa confirmación. Una fila representa cobertura completa incluso si no hay gastos en ese ámbito e intervalo. Los informes combinan intervalos contiguos o solapados solo para el mismo ámbito; una declaración global cubre los ámbitos de subcategoría, pero una declaración específica no se amplía a otras subcategorías ni al total. La cobertura de cada consulta se calcula en vivo. Esta tabla técnica no añade entidades de dominio ni configuración por `Partida`.
Rails mantiene también `schema_migrations` y `ar_internal_metadata` para su funcionamiento interno; son tablas técnicas distintas y no fuentes de versionado paralelas.

Las 30 tablas de dominio y las tres tablas técnicas de importación/cobertura son `STRICT`. Esto requiere SQLite **3.37.0 o posterior** y la política mínima de la §4.2. Las tablas técnicas `schema_migrations` y `ar_internal_metadata` que Rails crea no son tablas del modelo de dominio ni están sujetas a `STRICT`. Las tablas `STRICT` de dominio admiten un conjunto limitado de nombres de almacenamiento; la conversión física aprobada es:

| Tipo lógico | Almacenamiento SQLite | Regla de representación |
| --- | --- | --- |
| `Id`, `Code`, `Text`, `Enum(...)` | `TEXT` | IDs estables; códigos, textos y estados conservan sus valores lógicos. Los valores de un enum cerrado se restringen a los valores vigentes de su requisito. |
| `MoneyEUR` | `INTEGER` | Número de céntimos, con signo cuando el requisito lo permita. El intervalo físico es `−2^63`..`2^63−1` céntimos, el rango de `INTEGER` SQLite. Se valida antes de convertir; se rechazan fracciones inferiores a un céntimo y desbordamientos. Nunca se redondea silenciosamente. |
| `Decimal` | `TEXT` | Cadena decimal canónica en base 10, sin exponente ni separadores locales: `0` o `-?(0\|[1-9][0-9]*)(\.[0-9]*[1-9])?`, sin signo `+`, ceros iniciales ni ceros fraccionarios finales; el cero negativo se normaliza a `0`. Se usa para `partes_ponderadas`, `tin_info`, `tae_info` y `tipo_irpf`; no se impone escala ni precisión máxima porque el catálogo no establece una común. `STRICT` garantiza aquí la clase de almacenamiento `TEXT`, no la sintaxis decimal: el límite de entrada valida y serializa esta forma; los cálculos se hacen con aritmética decimal/racional exacta, nunca con `REAL`. |
| `Integer` | `INTEGER` | Entero con signo. |
| `Boolean` | `INTEGER` | Solo `0` o `1`, mediante `CHECK`. |
| `CivilDate` | `TEXT` | Forma fija `YYYY-MM-DD`; se aceptan años `0001`..`9999` que existan en calendario gregoriano proléptico, incluidos días bisiestos válidos. Se rechazan año `0000`, fechas imposibles, horas o zona horaria. |
| `YearMonth` | `TEXT` | Forma fija `YYYY-MM`; se aceptan años `0001`..`9999` y meses `01`..`12`. Su orden lexicográfico coincide con el cronológico. |
| `InstantUTC` | `TEXT` | Forma canónica UTC con sufijo `Z` y precisión fija, para mantener comparaciones cronológicas estables. |

La aplicación registra y calcula los `Decimal` con aritmética decimal/racional exacta en su dominio propietario. No se usa `REAL` para importes ni para estos cuatro decimales. Para importes persistidos o salidas monetarias que vuelvan a una columna `MoneyEUR`, se comprueba el rango de céntimos con aritmética entera exacta antes del enlace; los agregados derivados que puedan superar ese rango se calculan fuera de `sum()` de SQLite con aritmética entera exacta. La validación funcional de rangos y reglas permanece en `requirements/`; SQLite `STRICT` controla la clase de almacenamiento y los `CHECK` simples pueden controlar forma/rango cuando sean expresables sin repetir reglas financieras. La validación de calendario y la sintaxis decimal canónica se validan en el límite de entrada. No se añade `nombre_normalizado` ni otro atributo duplicado.

### 4.4 Claves, integridad y unicidad

- Cada identificador primario lógico se almacena como `TEXT PRIMARY KEY NOT NULL`. Las claves foráneas usan el mismo tipo de almacenamiento y conservan la obligatoriedad, nulabilidad y cardinalidad definidas para cada relación en el modelo lógico. La generación de identificadores continúa detrás del puerto `D3`, sin tabla de IDs.
- Toda relación lógica se materializa como FK obligatoria u opcional según el modelo lógico. Las FKs usan `ON DELETE RESTRICT` por defecto. Los ciclos, movimientos, obligaciones, catálogos y demás identidades conservadas se desactivan o anulan según sus requisitos, no se borran físicamente. El descarte/incorporación de borrador elimina explícitamente sus filas dependientes, en orden y dentro de la misma transacción.
- Cada conexión activa FKs antes de iniciar cualquier transacción y comprueba que `PRAGMA foreign_keys` devuelve `1`. Si no puede activarlas, la conexión no atiende escrituras. Tras restaurar o migrar se ejecuta `PRAGMA foreign_key_check`; antes de cada commit de migración también debe superarlo (§4.8).
- Se aplican como `PRIMARY KEY`, `UNIQUE` o índice único todas las claves candidatas aprobadas en el modelo lógico: identidades por tabla, líneas por padre/partida, destinos exclusivos, valoraciones por `(cartera, activo, fecha)`, vínculo de financiación único, asociaciones únicas y demás pares indicados en las entidades lógicas.
- La instancia única de borrador anticipado se garantiza con un índice único parcial sobre una expresión constante cuando `ciclo_id IS NULL`; las planificaciones de ciclo tienen índice único parcial sobre `ciclo_id` cuando no es `NULL`.
- `DL-B1` exige que los IDs de las cuatro entidades de obligación compartan un espacio único. Sin añadir una entidad registradora, triggers `BEFORE INSERT/UPDATE` comprueban que el ID no exista en las otras tres tablas. La transacción de escritura única de SQLite evita la carrera entre comprobación e inserción.
- **Importación inicial (`PF-017`):** `importacion_inicial` guarda una identidad técnica, la huella SHA-256 del archivo, ámbito, cobertura declarada (`Completa`, `Parcial`, `No disponible`), intervalo declarado y estado (`En curso`, `Detenida`, `Completada` o `Revisión requerida`). `registro_origen_importado` guarda la clave estable del registro de origen, el tipo de destino, su ID y su disposición (`Presente` o `Eliminado manualmente`); la unicidad de `(importacion_id, clave_origen, destino_tipo)` evita mapear dos veces la misma fila al mismo tipo de destino. El registro de destino se valida con la capacidad canónica propietaria y se escribe atómicamente con su correspondencia. Al reanudar se omiten las correspondencias `Presente` solo si su destino existe; la disposición `Eliminado manualmente` suprime intencionalmente esa fila y evita recrear el gasto eliminado. Si una correspondencia `Presente` carece de destino, el proceso requiere revisión en vez de reproducir la fila. La eliminación manual de `GASTO_HISTORICO` importado elimina el destino y cambia la disposición de la correspondencia en la misma transacción; la correspondencia técnica se conserva para reanudación idempotente. Una huella distinta detiene el proceso hasta revisar diferencias, sin reproducir silenciosamente filas modificadas. No se usa fecha+importe como clave de idempotencia ni se infiere cobertura completa por ausencia. Estas dos tablas de importación no contienen reglas financieras ni agregados.
- Las invariantes de coincidencia entre `agrupador_id` de la regla de reparto o asociación y el agrupador de la obligación compartida se protegen con triggers de validación en altas/cambios, además de la validación del dominio, sin copiar el ID a una nueva columna.
- La unicidad normalizada del nombre del activo (`DL-B4`) y otras claves lógicas que usan `norm(x)` se expresan mediante índices únicos de expresión sobre `norm(nombre)`. `norm()` debe ser determinista y registrada en cada conexión. Para `norm-v1`, UTF-8 inválido se rechaza; `NULL` devuelve `NULL`; se recortan solo `U+0009`–`U+000D` y `U+0020` en los extremos; se aplica NFD, Unicode Default Full Case Folding sin locale, se elimina únicamente `U+0301` y se aplica NFC. La `ñ`, la diéresis y los demás signos diacríticos se conservan, igual que los espacios interiores. `norm()` solo produce una clave interna de comparación, sin sustituir el nombre original. La implementación y versión de datos Unicode quedan fijadas e identificadas como parte del ID. Cualquier cambio de salida requiere un ID nuevo, migración y reconstrucción del índice. No se materializa la normalización en una columna.
- **Disponibilidad de `norm()` en comprobaciones, migraciones y restauraciones:** una implementación Ruby versionada de `norm()` se registra como función determinista mediante la API de funciones de `sqlite3-ruby` en cada conexión Active Record, antes de preparar o ejecutar SQL que dependa de los índices de expresión. La API permite registrar una función definida por la aplicación con la bandera determinista de SQLite; no se necesita una extensión SQLite compilada aparte. Las conexiones de migración, verificación y restauración comprueban que `norm()` está disponible y opera correctamente antes de evaluar los índices de expresión, ejecutar `PRAGMA integrity_check` o atender escrituras. Si falta o falla, se aplica cierre seguro: la conexión no atiende escrituras, la migración se revierte y la restauración no se acepta. Las migraciones que cambian la semántica de normalización reconstruyen los índices afectados.
- Las restricciones condicionales se implementan con índices únicos parciales (por ejemplo, FKs opcionales informados) y `CHECK`/triggers solo donde el modelo lógico ya exige la invariancia. Las validaciones de dos fases de `D4` se reejecutan en la transacción final, no se reemplazan por checks de esquema.

### 4.5 Índices justificados

Los índices únicos anteriores son integridad, no optimización especulativa. Para lectura y comprobación de dependencias, el conjunto inicial se limita a estas consultas de requisitos/procesos:

| Índice físico | Justificación funcional |
| --- | --- |
| `movimiento(cuenta_origen_id, estado, fecha)` y `movimiento(cuenta_destino_id, estado, fecha)` | Posiciones y flujo de efectivo por cuenta/fecha (`CUE-006`, `INF-004`, `INF-011`). |
| `movimiento(partida_id, estado, fecha)` | Consumo de planificación y consultas por partida/periodo (`PLA-004`, `PLA-012`). |
| `gasto_historico(partida_id, fecha)` | Lectura del histórico conocido por `Partida` dentro de ventanas de estimación (`GAS-005`, `PLA-014`). |
| `movimiento(agrupador_id, estado, fecha)` y `movimiento(asociacion_agrupador_participante_id, estado, fecha)` | Coste común, cobertura y navegación compartida por agrupador/participante (`GAS-CMP-001`, `DEU-007`, `DEU-012`, `MOV-018`). |
| `movimiento(movimiento_origen_devolucion_id)` y `movimiento(planificacion_ciclo_origen_id, confirmado_en)` | Dependencias para devoluciones, origen de pendientes y reversibilidad de planificación (`GAS-003`, `MOV-014`, `PLA-008`, `PLA-013`). |
| `prevision_partida_padre(partida_padre_id, planificacion_borrador_id, mes_inicio, mes_fin)` | Búsqueda del conjunto de rangos de una partida y ámbito al validar no solapamiento (`PLA-007`, `PLA-013`). |
| `registro_origen_importado(importacion_id, clave_origen, destino_tipo)` | Reanudación idempotente por fila sin confundir coincidencias legítimas de fecha e importe (`PF-017`, `D4`). |
| Índices sobre FKs de tablas hijas | Facilitan lectura de hijos y comprobación de referencias cuando se restringe un borrado o cambio de clave (`PLA-002`, `PLA-007`, `DEU-001`..`DEU-012`, `CLA-005`..`CLA-007`). SQLite no crea estos índices automáticamente: se incluye cada FK hija salvo que una clave o índice existente ya empiece por la misma secuencia de columnas; se documenta esa cobertura para evitar índices duplicados. |

No se añaden índices para cada columna por costumbre, ni índices de métricas derivadas. Tras disponer de consultas implementadas, cualquier índice adicional debe justificarse con un proceso/requisito y plan de consulta observado; no se usa un benchmark hipotético para añadirlos ahora.

### 4.6 Transacción y protección D4

SQLite admite varias lecturas simultáneas y un único escritor simultáneo. Esto es suficiente para el escenario de una sola persona y un único servidor si todas las escrituras pasan por la misma base local. La garantía `D4` se aplica así:

1. Las prevalidaciones y la espera de confirmación humana ocurren sin una transacción abierta.
2. Al iniciar la operación final, se abre una transacción de escritura (`BEGIN IMMEDIATE`) antes de leer por última vez las filas y predicados afectados. Tras obtener el turno de escritura se vuelven a validar invariantes, consultas de ausencia y el conjunto completo de advertencias ligado a la confirmación. Si ese conjunto difiere en cualquier aspecto —por aparición, desaparición o cambio de una advertencia— se ejecuta `ROLLBACK` sin escribir, se solicita una nueva confirmación fuera de la transacción y luego se vuelve a iniciar la fase final con una lectura y validación nuevas. Solo si el conjunto coincide exactamente se escriben juntas las modificaciones participantes y se confirma una sola vez. Un rechazo o error hace `ROLLBACK` íntegro.
3. Las conexiones mantienen transacciones cortas. Si no se obtiene el turno por contención, se espera un límite acotado y se reintenta la operación completa releyendo y revalidando; nunca se continúa con la prevalidación vieja ni se espera una interacción humana dentro de la transacción.
4. Triggers protegen invariantes físicas que cruzan filas/tablas y la ausencia de intervalos solapados. La serialización de escritores impide que otra escritura se cuele entre la consulta del predicado y su escritura. Los errores/abortos de SQLite se traducen en rechazo o reintento seguro de toda la unidad de caso de uso.

El modo de diario (`WAL` o rollback) queda para concretar con la configuración de proceso y copia; no altera el requisito de un escritor y no autoriza colocar una base WAL en filesystem de red. La versión mínima y la corrección del WAL-reset bug se rigen por la §4.2. El archivo, los ficheros auxiliares de SQLite y las operaciones de checkpoint/copia se mantienen en el mismo host. La aplicación no abre una transacción mientras muestra advertencias o solicita una decisión.

### 4.7 Incorporación del borrador y conflicto de previsiones

Precisión aprobada de `PLA-013`/`PLA-007` sin nuevas entidades ni atributos:

- El conjunto preparado que puede afectar a previsiones vigentes se define por cada fila propuesta del borrador: `(partida_padre_id, [mes_inicio, mes_fin])` y sus líneas hijas preparadas. Solo se consideran previsiones vigentes de la misma `partida_padre_id` cuyo rango inclusivo se intersecte con ese intervalo. Previsiones de otras partidas o rangos disjuntos quedan intactas.
- **Detección del conjunto completo antes de escribir:** dentro de la transacción de creación/apertura, y antes de cualquier escritura, se compara el conjunto completo de intervalos del borrador con el conjunto vigente de la misma `partida_padre_id` para todas las partidas afectadas. No se parte automáticamente una previsión vigente que cruce el límite de un intervalo preparado: el importe de sus líneas corresponde al rango completo y `PLA-007` no define una regla para repartirlo entre fragmentos. Duplicar el importe en dos fragmentos cambiaría `T`; repartirlo proporcionalmente inventaría una regla financiera.
- **Conflictos y rechazo íntegro:** una previsión vigente disjunta queda intacta. Las previsiones vigentes completamente contenidas en la unión de intervalos preparados se sustituyen por las filas del borrador. **Cualquier solapamiento parcial** —una previsión vigente que intersecta el rango preparado y no queda completamente contenida en esa unión, cruza su límite o solapa parcialmente con ella— es un conflicto de periodo. Detectado cualquier conflicto, **se rechaza íntegramente la incorporación completa del borrador antes de escribir**, incluidas las demás partidas preparadas: no se escribe ningún cambio, no se divide ni se reparte ningún importe, no se actualizan previsiones automáticamente y **tanto el borrador como las previsiones vigentes permanecen intactos** para que el usuario ajuste explícitamente la preparación y pueda reintentar.
- La propuesta completa se valida antes de confirmar: para la misma `partida_padre_id` dentro de cada ámbito aprobado por el modelo lógico (vigente frente a borrador), los rangos inclusivos finales son válidos, no se duplican y no se solapan. Un trigger `BEFORE INSERT/UPDATE` rechaza solapamientos dentro de un ámbito; en la comparación del ámbito usa semántica que equipara `NULL` con `NULL` para identificar las filas vigentes (`IS`, no `=`). Las propuestas de borrador y las previsiones vigentes pueden coexistir solapadas porque la primera es un ámbito aislado y no participa en las consultas de previsión vigente. Al incorporarse, las filas dejan de pertenecer al ámbito de borrador y deben cumplir el no solapamiento vigente antes del commit.
- Solo si no hay conflictos, en la misma transacción se eliminan las filas vigentes contenidas y sus líneas, y se insertan las filas y líneas preparadas bajo el ámbito vigente; así el trigger de no solapamiento puede mantener su garantía inmediata en cada escritura. Las líneas se toman del borrador con sus importes y `excluida_manualmente`, sin recalcularlos. Las filas de otras partidas padre y los intervalos disjuntos, con sus líneas, no se modifican. La operación también recrea las líneas bajo la nueva planificación del ciclo, elimina el borrador y sus dependientes, y crea/abre el ciclo en el mismo commit conforme a `DL-B2`. Si cualquier validación o trigger falla, se revierte todo y el borrador permanece intacto.

Esta regla acota el efecto al rango y a la partida explícitamente preparados; no implica sincronizar otras previsiones ni borrar rangos disjuntos. Aplica `PLA-007`/`PLA-013` y `DL-B2` sin añadir entidades ni atributos; las reglas financieras permanecen en `requirements/`.

### 4.8 Evolución, respaldo y restauración

- Rails Active Record usa su migrador nativo y la tabla `schema_migrations` como **única fuente de versiones del esquema**; no se usa `PRAGMA user_version` ni un runner propio. `ar_internal_metadata` permanece habilitada para registrar el entorno y mantener las protecciones nativas de Rails frente a operaciones destructivas accidentales en producción; no es una fuente de versiones. Estas dos tablas técnicas de Rails son las únicas excepciones al requisito `STRICT` de las 30 tablas de dominio.
- Las migraciones Rails son inmutables una vez aplicadas, se ejecutan hacia delante y no desactivan la transacción DDL. SQLite con el adaptador elegido admite transacciones DDL; Rails registra la versión aplicada en `schema_migrations` dentro de la misma transacción de cada migración. **Antes de que cada migración retorne y de que Rails registre su versión**, deben ejecutarse `PRAGMA integrity_check` y `PRAGMA foreign_key_check` dentro de la migración; la primera debe devolver únicamente `ok` y la segunda cero infracciones. Ante cualquier fallo se revierte la migración y el registro de versión. Las conexiones de migración deben cumplir los controles de versión SQLite, FKs y `norm()` de §§4.2 y 4.4.
- Las bases vacías se reconstruyen ejecutando desde cero el migrador nativo de Rails (`db:create` seguido de `db:migrate`); no se cargan desde `structure.sql`. Se conserva ese volcado SQL generado por Rails para inspección y comparación de las 30 tablas de dominio `STRICT` y las tres tablas técnicas de importación/cobertura, además de sus FKs, restricciones, índices y triggers, ya que el formato Ruby no los representa fielmente. `structure.sql` no es una ruta de reconstrucción ni otra fuente de versionado. Se evita usar `db:setup`, `db:prepare` y `db:schema:load` para reconstruir una base vacía, porque pueden cargar el volcado en vez de ejecutar todas las migraciones. Tras la migración desde cero se verifica la semántica de `norm()`, el estado de `schema_migrations`, `ar_internal_metadata`, `PRAGMA integrity_check` y `PRAGMA foreign_key_check` antes de aceptar la base para escrituras. No se adapta el cargador de esquema ni se añade un runner propio.
- Una reconstrucción desde base vacía nunca sustituye ni sobrescribe una base activa que contenga datos persistidos, aunque el candidato supere la barrera. La barrera solo permite la activación inicial cuando no existe una base activa con datos; las migraciones sobre datos persistidos siguen su propia ruta y requieren la copia consistente verificada antes de modificarla. Esta prohibición no prescribe el mecanismo operativo de copias ni de activación.
- Antes de cada migración aplicada a una base con datos persistidos se crea y verifica una copia consistente. No se exige copia previa para crear el esquema inicial en un archivo nuevo vacío, que todavía no contiene datos persistidos. Una migración fallida se revierte; una transición ya confirmada se corrige con migración nueva, no reescribiendo la historia.
- Las copias en línea usan la SQLite Online Backup API para obtener una instantánea coherente, no una copia ingenua del archivo mientras está abierto. Se cifra el artefacto con una herramienta/servicio de cifrado externa a SQLite, se guarda fuera del único dispositivo/host y se verifica la restauración periódicamente en un entorno aislado con comprobaciones de integridad (`PRAGMA integrity_check`, `PRAGMA foreign_key_check`) y de disponibilidad de `norm()` antes de abrir la base restaurada a escrituras. La restauración solo se acepta con una versión de SQLite conforme a la §4.2 y con las mismas condiciones de integridad; si falla, no se atiende con ella. La clave no se guarda junto a la copia. La elección del destino y la gestión de claves se concretan en la estrategia operativa, sin cambiar el esquema.

### 4.9 Límites de persistencia

No se persisten posiciones, saldos, consumo, cuotas, coberturas financieras derivadas, márgenes, resúmenes ni magnitudes de `INF`; se calculan en los dominios propietarios y consultas en vivo conforme al modelo conceptual y lógico y a `D1`/`D6`. Sí se conserva la cobertura declarada de cada ámbito de la fuente en `IMPORTACION_INICIAL` como metadato técnico requerido por `PF-017`, y la declaración expresa del propietario sobre intervalos completos en `DECLARACION_COBERTURA_GASTO_HISTORICO` conforme a `GAS-005` e `INF-001`; la calificación resultante se deriva en vivo y no se persisten coberturas derivadas de informes. `NOM-012` sigue excluido. No hay vistas materializadas ni cachés de cálculo en esta propuesta.

`DECLARACION_COBERTURA_GASTO_HISTORICO` es la única tabla técnica añadida a las dos de seguimiento de importación, necesaria para conservar intervalos completos confirmados incluso cuando no contienen filas de gastos. No constituye una entidad de dominio, no almacena cobertura derivada y no incluye configuración por `Partida`. Se evita una tabla de IDs, una columna de nombre normalizado, columnas de periodo redundantes y representaciones duplicadas de `A reponer`/`Anticipo`. `schema_migrations` y `ar_internal_metadata` son tablas técnicas nativas de Rails; no registran estado financiero ni crean entidades de dominio. Las estructuras de índice y trigger indicadas existen únicamente para las claves, exclusiones y concurrencia ya aprobadas.

### 4.10 Fuentes técnicas primarias

- [`STRICT` tables (desde 3.37.0)](https://www.sqlite.org/stricttables.html)
- [Tipos SQLite y aritmética de punto flotante](https://www.sqlite.org/datatype3.html) y [aritmética de coma flotante](https://www.sqlite.org/floatingpoint.html)
- [Soporte y activación de claves foráneas por conexión](https://www.sqlite.org/foreignkeys.html)
- [Índices parciales](https://www.sqlite.org/partialindex.html) y [índices sobre expresiones deterministas](https://www.sqlite.org/expridx.html)
- [Transacciones y un solo escritor](https://www.sqlite.org/lang_transaction.html) y [WAL, concurrencia y WAL-reset bug](https://www.sqlite.org/wal.html)
- [Online Backup API](https://www.sqlite.org/backup.html) y [comprobaciones PRAGMA](https://www.sqlite.org/pragma.html)
- [Rails Active Record Migrations](https://guides.rubyonrails.org/active_record_migrations.html) y [SQLite3Adapter](https://api.rubyonrails.org/v8.1.3/classes/ActiveRecord/ConnectionAdapters/SQLite3Adapter.html)
- [Rails DatabaseTasks 8.1.3](https://github.com/rails/rails/blob/v8.1.3/activerecord/lib/active_record/tasks/database_tasks.rb)
- [sqlite3-ruby: SQLite3::Database#create_function](https://sparklemotion.github.io/sqlite3-ruby/SQLite3/Database.html)

## 5. Alcance y exclusiones

- `requirements/` es la única fuente de reglas, invariantes y cálculos financieros. Este documento solo los referencia por ID, sin duplicarlos ni parafrasearlos.
- Sin diseño anticipado de `NOM-012` (aplazado y excluido conforme a `D6`), sin instantáneas materializadas (`INF-003`), sin conciliación documental salarial (`NOM-007`) y sin persistencia de importes bancarios de contraste (`CIC-005`).
- El modelo conceptual y lógico no prescribe columnas, tipos de datos, claves físicas, índices ni migraciones; el diseño físico de la sección 4 se limita a SQLite y a lo aprobado.
- Quedan fuera de este bloque la implementación de código de aplicación, las migraciones ejecutables y el DDL ejecutable. Las convenciones de backend e integración tecnológica se documentan en [Backend Foundations](backend-foundations.md); el diseño del Bloque 6 (Frontend & UI Foundations) sigue fuera de alcance.
- Sin datos financieros reales. Las pruebas usan datos sintéticos.
