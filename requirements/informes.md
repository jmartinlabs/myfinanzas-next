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

## INF-006 — Precondiciones bloqueantes para validar un ciclo
Para validar un ciclo se exige una ventana temporal finita (con inicio definido y fin acreditado por la existencia del ciclo siguiente), saldo inicial informado, núcleo consistente (Movimientos, clasificación y Referencias sin inconsistencias estructurales) y un plan verificable (admitiéndose expresamente la ausencia de plan como `SinPlan`, pero bloqueando ante líneas inconsistentes o no verificables). La ausencia de cualquiera de estas condiciones impide validar el ciclo.

- [ ] Revisado y aprobado por el propietario

## INF-007 — Cobertura parcial y ausencia de bloqueo por respaldo o cierre fuera de orden
La falta de respaldo operativo no bloquea la validación financiera del ciclo, ni existe bloqueo o concepto de «cierre fuera de orden» respecto a otros ciclos. Cuando falte el cálculo neto de Comida (`E3.5`), se permite validar el ciclo declarando cobertura parcial visible y registrando motivo explícito; cuando falten fuentes no bloqueantes de valoración, ventas, conciliaciones o proveedores auxiliares de anticipos, la cobertura se declara parcial o `No disponible` de forma visible y nunca se presenta como cero ni como completa.

- [ ] Revisado y aprobado por el propietario

## INF-008 — Estados de validación de un ciclo y fallo cerrado
Cada ciclo presenta un único estado de validación derivado: `Sin validar` (sin validación previa), `Validada` (validado y sin cambios materiales posteriores) o `Pendiente` (validado previamente y marcado para revisión tras un cambio material o una transición, incluidos los ciclos heredados sin nueva validación humana). Si el estado de validación no puede leerse de forma íntegra, el sistema falla de manera cerrada y nunca muestra el ciclo como `Sin validar` ni como `Validada`.

- [ ] Revisado y aprobado por el propietario

## INF-009 — Ausencia de estado de validación propio en periodos agregados
Los periodos agregados (trimestre o año) no tienen estado de validación ni marca `Pendiente` propios; sus resultados se recalculan en vivo a partir de los ciclos y hechos vigentes.

- [ ] Revisado y aprobado por el propietario

## INF-010 — Registro inmutable de validación y auditoría
Cada acto de validación, revalidación voluntaria, confirmación de revisión o marcado de cambio deja constancia en un registro inmutable de solo adición (sin modificación ni borrado) que conserva ciclo, revisión, acción, revisor autorizado autenticado, instante, motivo cuando sea exigible, cobertura declarada, procedencia y referencia de integridad.

- [ ] Revisado y aprobado por el propietario

## INF-011 — Prohibición de cifras financieras en el registro de validación
Queda prohibido almacenar en el registro de validación y auditoría importes monetarios, desgloses, series ni previsualizaciones que permitan reconstruir el estado financiero histórico del ciclo.

- **Por qué:** Permite auditar qué se validó o rectificó, quién lo hizo, cuándo y con qué resultado, sin recrear fotografías financieras encubiertas.

- [ ] Revisado y aprobado por el propietario

## INF-012 — Rectificación ordinaria con advertencia cancelable y motivo
Cualquier operación legítima sobre hechos, clasificación, planificación o parámetros de un ciclo ya validado se ejecuta por vía ordinaria, sin reapertura ni bloqueo por el estado de validación. Antes de confirmar una operación que afecte a ciclos validados, el sistema muestra una advertencia específica con los ciclos y las magnitudes potencialmente afectados y permite cancelar sin efectos; solo tras confirmar y guardar correctamente se recalcula y se marca lo realmente afectado. El motivo humano es obligatorio en las correcciones estructurales (inicio del ciclo o saldo inicial), en las reclasificaciones con efecto en agregados y en la validación o confirmación de revisión con cobertura parcial.

- **Por qué:** Elimina la complejidad y el bloqueo operativo de reabrir y volver a cerrar ciclos, manteniendo la trazabilidad de las rectificaciones.

- [ ] Revisado y aprobado por el propietario

## INF-013 — Marca pendiente por impacto material real y propagación
Una operación marca un ciclo validado como `Pendiente` (`dirty`) únicamente cuando esta operación altera el universo financiero del ciclo (ventana y saldo inicial, flujo, saldo y posiciones, o atribución y reparto), comparando el estado inmediatamente anterior y el posterior con los mismos criterios, e incluyendo los ciclos afectados indirectamente (por devoluciones, atribución, reparto o clasificación). Un ciclo ya `Pendiente` conserva su marca aunque la operación no cambie nada, y una edición sin efecto material no marca ni reitera la marca.

- [ ] Revisado y aprobado por el propietario

## INF-014 — Carácter no bloqueante de la marca pendiente y fallo explícito si el impacto no es medible
La marca `Pendiente` es informativa y no bloquea nuevas operaciones ni la consulta de informes. Si el impacto necesario para evaluar una operación no puede medirse por falta de una fuente requerida, el sistema falla de forma explícita y nunca declara el ciclo limpio.

- [ ] Revisado y aprobado por el propietario

## INF-015 — Limpieza exclusiva por revisión humana y conservación ante reversión
Únicamente una confirmación explícita del revisor autorizado sobre un ciclo limpia la marca `Pendiente` y deja el ciclo en estado `Validada`, incrementando su revisión y registrando una nueva referencia de integridad. Si una operación posterior revierte un cambio material y el ciclo vuelve a coincidir con la última referencia validada, el ciclo permanece en estado `Pendiente` (indicando que no existe divergencia actual) hasta confirmación expresa; del mismo modo, si tras una reversión o transición la referencia histórica no es comparable, el ciclo permanece en estado `Pendiente` hasta revisión explícita.

- [ ] Revisado y aprobado por el propietario

## INF-016 — Preservación de hechos históricos con significado financiero propio
La retirada de fotografías de cierre no elimina ni altera los hechos históricos con significado propio de cada dominio: se conservan el neto de anticipos al inicio del ciclo, las posiciones de inversión, los archivos históricos de precontrol y las auditorías propias de cada dominio. Cuando cambia la definición o el punto de corte de un dato asociado a un ciclo, estos hechos históricos se preservan con trazabilidad explícita sin reescribir el pasado ni sustituirlos por saldos pendientes actuales; el procedimiento operativo de reanclaje o reacreditación de anticipos corresponde a su área (`ANT`).

- **Por qué:** Distingue los metadatos temporales de validación (que no guardan cifras) de los datos de negocio con valor histórico propio que deben conservarse íntegros.

- [ ] Revisado y aprobado por el propietario

## INF-017 — Consulta viva de periodos sin instantáneas agregadas ni aditividad de saldos
Los informes de trimestre y año se calculan en vivo sobre los hechos vigentes, sin generar ni persistir instantáneas agregadas de periodo. En combinación con la cobertura simplificada de `INF-002`, distinguen la ausencia de ciclos o de datos verificados de un cero real, suman únicamente flujos dentro del mismo ámbito y nunca suman saldos o posiciones entre ciclos (mostrando el saldo a fin del último corte aplicable).

- **Por qué:** Sustituye las fotografías agregadas de periodo por consultas vivas coherentes con el recálculo permanente, evitando mezclar ámbitos o sumar magnitudes no aditivas.

- [ ] Revisado y aprobado por el propietario

## INF-018 — Dos ámbitos anuales explícitos y reglas de pertenencia
El informe anual se limita a dos ámbitos explícitos y no intercambiables: el ámbito financiado por ciclos íntegros (cada ciclo según su mes financiado, con el gasto neto de sus compras) y el ámbito económico de año natural (gasto neto por fecha de compra, con las devoluciones elegibles imputadas a la compra original, y el bloque bancario separado por fecha real del movimiento). No se promete igualdad entre ambos ámbitos ni se añade un tercer informe anual reexpresado.

- [ ] Revisado y aprobado por el propietario

---

## Requisitos pendientes de definición o aplazados

### INF-019 — Obligatoriedad de motivo en rectificaciones de hechos no estructurales sobre ciclos validados
Exigencia de motivo humano al registrar, anular o modificar importes de hechos en un ciclo ya validado cuando la operación no sea una corrección estructural (`Inicio` o saldo inicial), una reclasificación ni una revisión con cobertura parcial.

- **Qué queda pendiente:** definir si las rectificaciones de hechos con impacto material distinto de los tres supuestos anteriores exigen motivo obligatorio o si el motivo es opcional.
- **Motivo:** `SPEC38` menciona las rectificaciones de forma general en el contrato de auditoría, pero solo concreta la obligatoriedad explícita para correcciones estructurales, reclasificaciones y revisiones con cobertura parcial.

---

## Procedencia de la semilla (temporal)

Esta primera semilla (`INF-001`..`INF-004`) se apoya en las decisiones aprobadas **F4.1**, **F4.2.1** y **F4.2.2** en `jmartinlabs/myfinanzas-app#627`, y en la decisión del propietario sobre el inicio del seguimiento, cuyos detalles no se publican. **INF-002 simplifica la cobertura de F4.2.2 por decisión posterior del propietario; conserva el tratamiento `Parcial`/`No disponible` y la prohibición de presentar un tramo sin histórico como cero.**

La ampliación `INF-005`..`INF-018` (y `INF-019` en pendientes de definición) recupera la decisión aprobada **F1** en `jmartinlabs/myfinanzas-app#627`, junto con las reglas funcionales de `#547`, `#548` y las épicas V1 `27`, `28`, `29` y `38` bajo la precedencia aprobada en `jmartinlabs/myfinanzas-next#4`.

Las referencias detalladas viven en #3, #4 y `#627`; no forman parte permanente de los requisitos. Al concluir la transición, esta sección se archiva.
