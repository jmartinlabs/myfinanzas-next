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

## INF-006 — Consulta de precontrol previa a la validación
Antes de validar un ciclo existe una consulta de precontrol de solo lectura que muestra ventana y saldo inicial, movimientos, plan, inversión, fuentes disponibles, duplicados, integridad estructural, cobertura y avisos, sin modificar datos ni generar validaciones ni cierres.

- [ ] Revisado y aprobado por el propietario

## INF-007 — Precondiciones bloqueantes para validar un ciclo
Para validar un ciclo se exige una ventana temporal finita (con inicio definido y fin acreditado por la existencia del ciclo siguiente), saldo inicial informado, núcleo consistente (integrado exactamente por Movimientos, clasificación y Referencias sin inconsistencias estructurales) y un plan verificable (admitiéndose expresamente la ausencia de plan como `SinPlan`, pero bloqueando ante líneas inconsistentes o no verificables). La ausencia de cualquiera de estas condiciones impide validar el ciclo.

- [ ] Revisado y aprobado por el propietario

## INF-008 — Ausencia de bloqueo por respaldo operativo en la validación
La falta de respaldo operativo no bloquea la validación financiera del ciclo; las garantías de copia de seguridad y restauración pertenecen a los controles operativos de migración y despliegue.

- [ ] Revisado y aprobado por el propietario

## INF-009 — Ausencia de bloqueo por «cierre fuera de orden»
No existe bloqueo ni concepto de «cierre fuera de orden» respecto a otros ciclos al validar un ciclo.

- [ ] Revisado y aprobado por el propietario

## INF-010 — Validación con cálculo neto de Comida no disponible
Cuando falte el cálculo neto de Comida, se permite validar el ciclo declarando cobertura parcial visible y registrando un motivo explícito, sin presentar la ausencia como cero ni como cobertura completa.

- [ ] Revisado y aprobado por el propietario

## INF-011 — Cobertura parcial o no disponible de otras fuentes no bloqueantes
Cuando falten fuentes no bloqueantes de valoración, ventas, conciliaciones o el consumidor de Anticipos sin proveedor real, la cobertura se declara parcial o `No disponible` de forma visible y nunca se presenta como cero ni como completa.

- [ ] Revisado y aprobado por el propietario

## INF-012 — Estados de validación de un ciclo y fallo cerrado
Cada ciclo presenta un único estado de validación derivado: `Sin validar` (sin validación previa), `Validada` (validado, sin marca pendiente y con referencia humana vigente y comparable con el conjunto actual) o `Pendiente` (con marca pendiente tras un cambio material, por una transición —incluidos los ciclos heredados sin nueva validación humana— o por tener una referencia histórica no comparable con el conjunto actual). Si el estado de validación no puede leerse de forma íntegra, el sistema falla de manera cerrada y nunca muestra el ciclo como `Sin validar` ni como `Validada`.

- [ ] Revisado y aprobado por el propietario

## INF-013 — Ausencia de estado de validación propio en periodos agregados
Los periodos agregados (trimestre o año) no tienen estado de validación ni marca `Pendiente` propios; sus resultados se recalculan en vivo a partir de los ciclos y hechos vigentes.

- [ ] Revisado y aprobado por el propietario

## INF-014 — Registro inmutable de validación y auditoría
Cada acto de validación, revalidación voluntaria, confirmación de revisión, marcado de cambio y toda rectificación que modifique hechos, clasificación, planificación o parámetros —aunque no produzca una nueva marca `Pendiente`— deja constancia en un registro inmutable de solo adición (sin modificación ni borrado), conservando íntegramente los eventos anteriores. Conserva ciclo, revisión, acción, actor autenticado («revisor autorizado» para validar, revalidar o confirmar revisión; «quien ejecuta la operación» para el marcado de cambio y las rectificaciones), instante, motivo cuando sea exigible, cobertura declarada, procedencia y referencia de integridad.

- [ ] Revisado y aprobado por el propietario

## INF-015 — Prohibición de cifras financieras en el registro de validación
Queda prohibido almacenar en el registro de validación y auditoría importes monetarios, desgloses, series ni previsualizaciones que permitan reconstruir el estado financiero histórico del ciclo.

- **Por qué:** Permite auditar qué se validó o rectificó, quién lo hizo, cuándo y con qué resultado, sin recrear fotografías financieras encubiertas.

- [ ] Revisado y aprobado por el propietario

## INF-016 — Rectificación ordinaria sin reapertura e integridad del maestro
Cualquier operación legítima sobre hechos, clasificación, planificación o parámetros de un ciclo ya validado se ejecuta por vía ordinaria, sin reapertura ni re-cierre y sin bloqueo por el estado de validación. Se entiende por operación legítima aquella que preserva la integridad del maestro de ciclos (ventanas sin solapamiento, inicio único, mes financiado único, sin cruzar ciclos vecinos y coherente con sus dependencias); toda operación que vulnere esa integridad se rechaza.

- **Por qué:** Elimina la complejidad y el bloqueo operativo de reabrir y volver a cerrar ciclos, manteniendo la integridad estructural y la trazabilidad.

- [ ] Revisado y aprobado por el propietario

## INF-017 — Advertencia cancelable y revalidación al confirmar una rectificación
Antes de confirmar una operación que afecte a ciclos validados, el sistema muestra una advertencia específica con los ciclos y las magnitudes potencialmente afectados y permite cancelar sin efectos. Al confirmar, vuelve a comprobar que el contexto y el impacto siguen siendo los advertidos; si han cambiado, rechaza la operación sin efectos y repite la advertencia, y solo tras guardar correctamente recalcula y marca lo realmente afectado.

- [ ] Revisado y aprobado por el propietario

## INF-018 — Motivo humano obligatorio en rectificaciones sobre ciclos validados
El motivo humano es obligatorio en toda rectificación de hechos, clasificación, planificación o parámetros estructurales (inicio del ciclo o saldo inicial) sobre un ciclo validado.

- [ ] Revisado y aprobado por el propietario

## INF-019 — Motivo humano obligatorio en validación o revisión con cobertura parcial
El motivo humano es obligatorio al validar o confirmar la revisión de un ciclo cuando exista cobertura parcial por falta de alguna fuente no bloqueante que lo exija.

- [ ] Revisado y aprobado por el propietario

## INF-020 — Marca pendiente por impacto material real y propagación
Una operación marca un ciclo validado como `Pendiente` (`dirty`) únicamente cuando esta operación altera el universo financiero del ciclo (ventana y saldo inicial, flujo, saldo y posiciones, o atribución y reparto), comparando el estado inmediatamente anterior y el posterior con los mismos criterios, e incluyendo los ciclos afectados indirectamente (por devoluciones, atribución, reparto o clasificación). Un ciclo ya `Pendiente` conserva su marca aunque la operación no cambie nada, y una edición sin efecto material no marca ni reitera la marca.

- [ ] Revisado y aprobado por el propietario

## INF-021 — Carácter no bloqueante de la marca pendiente y fallo explícito si el impacto no es medible
La marca `Pendiente` es informativa y no bloquea nuevas operaciones ni la consulta de informes. Si el impacto necesario para evaluar una operación no puede medirse por falta de una fuente requerida, el sistema falla de forma explícita y nunca declara el ciclo limpio.

- [ ] Revisado y aprobado por el propietario

## INF-022 — Confirmación de revisión, revalidación voluntaria y permanencia en Pendiente
Un ciclo en estado `Validada` puede revalidarse voluntariamente, registrando una nueva referencia de integridad comparable con el conjunto actual, incrementando su revisión y conservando los eventos anteriores. Únicamente una confirmación explícita del revisor autorizado sobre un ciclo `Pendiente` limpia la marca `Pendiente` y deja el ciclo en estado `Validada`, incrementando su revisión y registrando una nueva referencia de integridad comparable con el conjunto actual. Si una operación posterior revierte un cambio material y el ciclo vuelve a coincidir con la última referencia validada, o si la referencia histórica no es comparable con el conjunto actual, el ciclo permanece en estado `Pendiente` hasta confirmación expresa.

- [ ] Revisado y aprobado por el propietario

## INF-023 — Preservación de hechos históricos con significado financiero propio
La retirada de fotografías de cierre no elimina ni altera los hechos históricos con significado propio de cada dominio: se conservan el neto de anticipos al inicio del ciclo, las posiciones de inversión, los archivos históricos de precontrol y las auditorías propias de cada dominio. Cuando cambia la definición o el punto de corte de un dato asociado a un ciclo, estos hechos históricos se preservan con trazabilidad explícita sin reescribir el pasado ni sustituirlos por saldos pendientes actuales; el procedimiento operativo de reanclaje o reacreditación de anticipos corresponde a su área (`ANT`).

- **Por qué:** Distingue los metadatos temporales de validación (que no guardan cifras) de los datos de negocio con valor histórico propio que deben conservarse íntegros.

- [ ] Revisado y aprobado por el propietario

## INF-024 — Consulta viva de periodos sin instantáneas agregadas
Los informes de trimestre y año se calculan en vivo sobre los hechos vigentes, sin generar ni persistir instantáneas agregadas de periodo.

- **Por qué:** Sustituye las fotografías agregadas de periodo por consultas vivas coherentes con el recálculo permanente.

- [ ] Revisado y aprobado por el propietario

## INF-025 — Distinción entre ausencia de ciclos, falta de datos y cero real en periodos
En combinación con la cobertura simplificada de `INF-002`, los informes de periodo distinguen de forma explícita y no intercambiable tres situaciones: (1) ausencia de ciclos en el periodo, (2) existencia de ciclos con falta de información verificada de alguna fuente, y (3) un cero real acreditado. Cuando falte información de una fuente en el periodo, se declara cobertura parcial visible (nunca completa) y ninguna ausencia se presenta ni rellena como cero.

- [ ] Revisado y aprobado por el propietario

## INF-026 — Aditividad de flujos dentro del mismo ámbito en periodos
Dentro del mismo ámbito temporal, los informes de periodo suman los flujos de los ciclos o hechos que los componen y reconcilian sus particiones con el total del ejercicio.

- [ ] Revisado y aprobado por el propietario

## INF-027 — No aditividad de saldos ni posiciones entre ciclos en periodos
Los informes de periodo nunca suman saldos o posiciones entre ciclos; muestran el saldo a fin del último ciclo o corte aplicable.

- [ ] Revisado y aprobado por el propietario

## INF-028 — Dos ámbitos anuales explícitos y reglas de pertenencia
El informe anual se limita a dos ámbitos explícitos y no intercambiables: el ámbito financiado por ciclos íntegros (cada ciclo según su mes financiado, con el gasto neto de sus compras) y el ámbito económico de año natural (gasto neto por fecha de compra, con las devoluciones elegibles imputadas a la compra original, y el bloque bancario separado por fecha real del movimiento). No se promete igualdad entre ambos ámbitos ni se añade un tercer informe anual reexpresado.

- [ ] Revisado y aprobado por el propietario

---

## Procedencia de la semilla (temporal)

Esta primera semilla (`INF-001`..`INF-004`) se apoya en las decisiones aprobadas **F4.1**, **F4.2.1** y **F4.2.2** en `jmartinlabs/myfinanzas-app#627`, y en la decisión del propietario sobre el inicio del seguimiento, cuyos detalles no se publican. **INF-002 simplifica la cobertura de F4.2.2 por decisión posterior del propietario; conserva el tratamiento `Parcial`/`No disponible` y la prohibición de presentar un tramo sin histórico como cero.**

La ampliación `INF-005`..`INF-028` (pendiente de revisión inicial) recupera la decisión aprobada **F1** en `jmartinlabs/myfinanzas-app#627`, junto con las reglas funcionales de `#547`, `#548` y las épicas V1 `27`, `28`, `29` y `38` bajo la precedencia aprobada en `jmartinlabs/myfinanzas-next#4`.

Las referencias detalladas viven en #3, #4 y `#627`; no forman parte permanente de los requisitos. Al concluir la transición, esta sección se archiva.
