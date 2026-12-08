# Informes (`INF`)

Requisitos funcionales y reglas financieras vigentes del área de Informes y Seguimiento. El diseño de pantallas y la presentación de los informes quedan diferidos hasta contar con los dominios que los alimentan.

---

## INF-001 — Inicio configurable del seguimiento de flujo
El sistema conserva el parámetro configurable «Inicio del seguimiento de flujo». Su valor se define en la configuración de cada instalación y no se publica en el repositorio; el producto no fija una fecha personal como valor inicial. El parámetro no es exclusivo de Deudas y separa el periodo previo al seguimiento del periodo con Movimientos registrados desde el inicio, incluido el propio día, sin exigir la reconstrucción de la realidad financiera anterior.

- **Por qué:** Permite delimitar desde qué fecha existe seguimiento controlado mediante Movimientos sin obligar a reconstruir toda la historia previa.

- [x] Revisado y aprobado por el propietario

## INF-002 — Cobertura simplificada por periodo y seguimiento
Los indicadores habituales de seguimiento financiero se calculan desde el inicio del periodo consultado o desde la fecha de inicio del seguimiento (`INF-001`), si esta es posterior. Por ejemplo, si el seguimiento comienza en agosto, el gasto anual del primer ejercicio se calcula desde agosto: es un resultado válido dentro de su periodo de seguimiento, no un resultado parcial por falta de datos de enero a julio. La condición `Parcial` o `No disponible` solo se aplica cuando un indicador necesita expresamente información que no está disponible para su intervalo de cálculo. El histórico anterior complementa únicamente los indicadores que lo necesitan, como el seguimiento fiscal anual de Nómina o determinadas partidas de planificación. Los datos históricos y los Movimientos no se suman dos veces: cada hecho financiero se cuenta una sola vez en el cálculo. No se exige reconstruir el pasado ni introducir mecanismos innecesariamente complejos de cobertura histórica. Cuando un indicador cruce el inicio y necesite histórico no disponible para el tramo anterior, se muestra `Parcial` o `No disponible` con subtotal cuando proceda, nunca cero.

- **Por qué:** Simplifica el seguimiento desde el inicio controlado sin exigir reconstrucción histórica global ni confundir la ausencia de datos con un valor de cero.

- [x] Revisado y aprobado por el propietario

## INF-003 — Magnitudes distintas en informes
`GRE registrado`, `histórico conocido`, `Ejecutado` y `flujo bancario` tienen significados financieros distintos y estables, y no se identifican entre sí ni pueden etiquetarse de forma que los confunda. Se pueden sumar magnitudes compatibles cuando la semántica financiera lo permita, sin obligar a mostrar siempre todas las cifras por separado.

- [x] Revisado y aprobado por el propietario

## INF-004 — Inicio distingue GRE y flujo
Inicio debe distinguir `GRE registrado` y `flujo bancario` y no tratarlos ni etiquetarlos como el mismo indicador. El protagonismo de cada indicador y su forma de presentación se deciden en el diseño de informes.

- [x] Revisado y aprobado por el propietario

## INF-005 — Cierre de ciclo como validación operativa sin fotografía persistida
El cierre de un ciclo es una validación operativa humana que acredita la revisión del ciclo, sin congelar ni almacenar fotografías persistidas de sus cifras financieras. Todos los informes de ciclo y de periodo se calculan en vivo a partir de los hechos vigentes y sus relaciones actuales, sin crear un libro auxiliar ni un archivo paralelo de resultados históricos.

- **Por qué:** Evita mantener instantáneas financieras congeladas que queden obsoletas o contradigan los hechos vigentes tras una rectificación.

- [ ] Revisado y aprobado por el propietario

## INF-006 — Condiciones para validar un ciclo
Para validar un ciclo se exige una ventana temporal finita (con inicio definido y fin acreditado por la existencia del ciclo siguiente), saldo inicial informado, consistencia de los datos núcleo y un plan verificable (admitiéndose expresamente la ausencia de plan como `SinPlan`). La falta de siguiente inicio, la ausencia de saldo inicial o un plan no verificable impiden validar el ciclo. La ausencia de una fuente auxiliar no bloqueante no impide validar, pero obliga a declarar cobertura parcial con motivo explícito. No existe bloqueo ni concepto de «cierre fuera de orden» respecto a otros ciclos.

- [ ] Revisado y aprobado por el propietario

## INF-007 — Estados de validación de un ciclo
Cada ciclo presenta un único estado de validación derivado: `Sin validar` (sin validación previa), `Validada` (validado y sin cambios materiales posteriores) o `Pendiente` (validado previamente y marcado como pendiente de revisión tras un cambio material o transición). Si el estado de validación no puede leerse de forma íntegra, el sistema falla de manera cerrada y nunca muestra el ciclo como `Sin validar` ni como `Validada`. Los periodos agregados (trimestre o año) no tienen estado de validación ni marca pendiente propios.

- [ ] Revisado y aprobado por el propietario

## INF-008 — Registro inmutable de validación y auditoría sin cifras financieras
Cada acto de validación, revalidación voluntaria, confirmación de revisión o marcado de cambio deja constancia en un registro inmutable de solo adición (sin modificación ni borrado). El registro conserva exclusivamente metadatos de control: ciclo, revisión, acción, actor autenticado, instante, motivo cuando sea exigible, correlación de operación, cobertura declarada, referencias de procedencia y huellas técnicas de integridad. Queda prohibido almacenar en este registro importes monetarios, desgloses, series ni previsualizaciones que permitan reconstruir el estado financiero histórico del ciclo.

- **Por qué:** Permite auditar qué se validó o rectificó, quién lo hizo, cuándo y con qué resultado, sin recrear fotografías financieras encubiertas.

- [ ] Revisado y aprobado por el propietario

## INF-009 — Rectificación ordinaria sin reapertura
Cualquier operación legítima sobre hechos, clasificación, planificación o parámetros de un ciclo ya validado se ejecuta por vía ordinaria, sin exigir un mecanismo de reapertura ni de re-cierre y sin bloquear la operación por el estado de validación. Antes de confirmar una operación que afecte a ciclos validados, el sistema previsualiza en memoria los ciclos afectados y los motivos de impacto; al confirmar, registra el motivo cuando sea exigible y la auditoría correspondiente.

- **Por qué:** Elimina la complejidad y el bloqueo operativo de reabrir y volver a cerrar ciclos, manteniendo la trazabilidad de las rectificaciones.

- [ ] Revisado y aprobado por el propietario

## INF-010 — Marca pendiente no bloqueante por impacto material real
Una operación marca un ciclo validado como `Pendiente` (`dirty`) únicamente cuando altera de forma material alguna magnitud financiera del ciclo (flujo, saldo a fin, posiciones, atribución, reparto, comida, ventana o saldo inicial del ciclo), comparando el estado inmediatamente anterior y posterior a la operación. Las ediciones sin efecto material (como correcciones de texto o renombres con identidad estable que no alteran cálculos ni atribución) no marcan ni reiteran la marca pendiente. La marca `Pendiente` es informativa y no bloquea nuevas operaciones ni la consulta de informes.

- [ ] Revisado y aprobado por el propietario

## INF-011 — Limpieza exclusiva por revisión humana y conservación ante reversión
Únicamente una confirmación explícita de revisión humana sobre un ciclo limpia la marca `Pendiente` y deja el ciclo en estado `Validada`, incrementando su revisión y registrando la nueva referencia de integridad. Si una operación posterior revierte un cambio material y el ciclo vuelve a coincidir con la última referencia validada, el ciclo permanece en estado `Pendiente` (indicando que no existe divergencia actual) hasta que el propietario confirme expresamente su revisión.

- [ ] Revisado y aprobado por el propietario

## INF-012 — Preservación de hechos históricos con significado financiero propio
La ausencia de fotografías de cierre no elimina ni altera los hechos financieros ni los datos históricos con significado propio de cada dominio, como el neto de anticipos al inicio del ciclo, las posiciones de inversión, los archivos históricos de precontrol o las auditorías propias de cada dominio. Cuando cambia la definición o el punto de corte de un dato asociado a un ciclo, los hechos con significado propio se preservan y se reanclan o reacreditan con evidencia y trazabilidad explícita, sin reescribir el pasado ni sustituir declaraciones históricas por saldos pendientes actuales.

- **Por qué:** Distingue los metadatos temporales de validación (que no guardan cifras) de los datos de negocio con valor histórico propio que deben conservarse íntegros.

- [ ] Revisado y aprobado por el propietario

## INF-013 — Consulta viva de periodos sin instantáneas agregadas
Los informes de trimestre y año se calculan en vivo sobre los hechos vigentes, sin generar ni persistir instantáneas agregadas de periodo. Cada consulta declara explícitamente su ámbito temporal (financiado por ciclos íntegros o año natural económico), distingue la ausencia de ciclos o de datos verificados de un cero real, suma únicamente flujos dentro del mismo ámbito y nunca suma saldos o posiciones entre ciclos (mostrando el saldo a fin del último corte aplicable).

- **Por qué:** Sustituye las fotografías agregadas de periodo por consultas vivas coherentes con el recálculo permanente, evitando mezclar ámbitos o sumar magnitudes no aditivas.

- [ ] Revisado y aprobado por el propietario

---

## Procedencia de la semilla (temporal)

Esta primera semilla (`INF-001`..`INF-004`) se apoya en las decisiones aprobadas **F4.1**, **F4.2.1** y **F4.2.2** en `jmartinlabs/myfinanzas-app#627`, y en la decisión del propietario sobre el inicio del seguimiento, cuyos detalles no se publican. **INF-002 simplifica la cobertura de F4.2.2 por decisión posterior del propietario; conserva el tratamiento `Parcial`/`No disponible` y la prohibición de presentar un tramo sin histórico como cero.**

La ampliación `INF-005`..`INF-013` (pendiente de revisión inicial) recupera la decisión aprobada **F1** en `jmartinlabs/myfinanzas-app#627`, junto con las reglas funcionales de `#547`, `#548` y las épicas V1 `27`, `28`, `29` y `38` bajo la precedencia aprobada en `jmartinlabs/myfinanzas-next#4`.

Las referencias detalladas viven en #3, #4 y `#627`; no forman parte permanente de los requisitos. Al concluir la transición, esta sección se archiva.
