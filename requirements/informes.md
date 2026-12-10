# Informes (`INF`)

Requisitos funcionales y reglas financieras vigentes del área de Informes y Seguimiento. El diseño de pantallas y la presentación de los informes quedan diferidos hasta contar con los dominios que los alimentan.

---

## INF-002 — Cobertura simplificada por periodo y seguimiento
Los indicadores habituales de seguimiento financiero se calculan desde el inicio del periodo consultado o desde el inicio del seguimiento financiero —definido como la `Fecha de inicio` del primer ciclo del maestro (`CIC-012`, `CIC-013`)—, si esta fecha es posterior. Si no existen ciclos en el maestro, no hay inicio del seguimiento financiero definido y los informes declaran explícitamente la ausencia de ciclos. Por ejemplo, si el primer ciclo comienza en agosto, el gasto anual del primer ejercicio se calcula desde agosto: es un resultado válido dentro de su periodo de seguimiento, no un resultado parcial por falta de datos de enero a julio. La condición `Parcial` o `No disponible` solo se aplica cuando un indicador necesita expresamente información que no está disponible para su intervalo de cálculo. El histórico anterior complementa únicamente los indicadores que lo necesitan, como el seguimiento fiscal anual de Nómina o determinadas partidas de planificación. Los datos históricos y los Movimientos no se suman dos veces: cada hecho financiero se cuenta una sola vez en el cálculo. No se exige reconstruir el pasado ni introducir mecanismos innecesariamente complejos de cobertura histórica. Cuando un indicador cruce el inicio y necesite histórico no disponible para el tramo anterior, se muestra `Parcial` o `No disponible` con subtotal cuando proceda, nunca cero. En cualquier informe de periodo se distinguen de forma explícita la ausencia de ciclos en el periodo, la existencia de ciclos con falta de información verificada (declarando cobertura parcial, nunca completa) y un cero real acreditado, sin añadir mecanismos complejos de cobertura ni presentar ninguna ausencia como cero.

- **Por qué:** Simplifica el seguimiento desde el inicio controlado sin exigir reconstrucción histórica global ni confundir la ausencia de datos con un valor de cero.

- [x] Revisado y aprobado por el propietario

## INF-003 — Magnitudes distintas y ejes de agregación en informes
`GRE registrado`, `histórico conocido`, `Ejecutado` y `flujo bancario` tienen significados financieros distintos y estables, y no se identifican entre sí ni pueden etiquetarse de forma que los confunda. Se pueden sumar magnitudes compatibles cuando la semántica financiera lo permita, sin mezclar ejes ni sumar magnitudes incompatibles, y sin obligar a mostrar siempre todas las cifras por separado:
- **Gastos:** se agregan por `Subcategoría` y `Categoría` (`CLA-001`), derivando la clasificación de las `Recuperaciones de gasto compartido`, las `Devoluciones de gasto` y los `Reembolsos a participante` desde la relación con el `Gasto` original sin duplicar el dato (`MOV-009`, `CMP-004`, `INF-010`).
- **Ingresos:** se agregan por `Subtipo` (`MOV-006`, `MOV-007`), sin clasificación económica (`Subcategoría`/`Categoría`).
- **Amortización extraordinaria de deuda (`Amortización de deuda`, `MOV-006`):** no forma parte del agregado de gastos, pero debe poder reflejarse en los informes financieros que correspondan.

- [x] Revisado y aprobado por el propietario

## INF-004 — Inicio distingue GRE y flujo
Inicio debe distinguir `GRE registrado` y `flujo bancario` y no tratarlos ni etiquetarlos como el mismo indicador. El protagonismo de cada indicador y su forma de presentación se deciden en el diseño de informes.

- [x] Revisado y aprobado por el propietario

## INF-005 — Cálculo en vivo de los informes de ciclo
Los informes de ciclo se calculan en vivo a partir de los hechos en estado `Activo` (excluyendo `Pendiente` y `Anulado`, `MOV-021`) y sus relaciones actuales, sin utilizar fotografías persistidas ni crear un libro auxiliar o archivo paralelo de resultados históricos.

- **Por qué:** Evita mantener instantáneas financieras congeladas que queden obsoletas o contradigan los hechos en estado `Activo` tras una rectificación.

- [x] Revisado y aprobado por el propietario

## INF-006 — Consulta viva de periodos sin instantáneas agregadas ni validación propia
Los informes de trimestre y año se calculan en vivo sobre los hechos en estado `Activo` (excluyendo `Pendiente` y `Anulado`, `MOV-021`), sin generar ni persistir instantáneas agregadas de periodo y sin estado de validación propio.

- **Por qué:** Sustituye las fotografías agregadas de periodo por consultas vivas coherentes con el recálculo permanente.

- [x] Revisado y aprobado por el propietario

## INF-007 — Aditividad de flujos dentro del mismo ámbito en periodos
Dentro del mismo ámbito temporal, los informes de periodo suman los flujos de los ciclos o hechos que los componen, sin doble cómputo, y reconcilian sus particiones con el total del ejercicio. En particular, el gasto neto de cada clasificación (`Subcategoría` y `Categoría`) admite resultados negativos con signo y sin suelo en cero cuando las recuperaciones de gasto compartido y/o las devoluciones de gasto netas de reembolsos a participante recibidas en el periodo superan el gasto bruto de esa clasificación, y el gasto neto total del periodo es la suma de los gastos netos por clasificación, incluidos los negativos (`CMP-004`).

- [x] Revisado y aprobado por el propietario

## INF-008 — No aditividad de saldos ni posiciones entre ciclos en periodos
Los informes de periodo nunca suman saldos o posiciones entre ciclos; muestran el valor en la fecha de corte correspondiente.

- [x] Revisado y aprobado por el propietario

## INF-009 — Año financiado para seguimiento financiero y año natural excepcional
Para los informes de seguimiento financiero se utiliza exclusivamente el año financiado, agrupando los ciclos íntegros según su mes financiado. El año natural se mantiene únicamente para los cálculos que lo requieren por su propia naturaleza, como el seguimiento fiscal de Nómina.

- [x] Revisado y aprobado por el propietario

## INF-010 — Neteo de devoluciones de gasto y reembolsos a participante en su ciclo
Toda `Devolución de gasto` en estado `Activo` reduce el gasto neto (`GRE` neto) de su clasificación económica derivada (`Subcategoría` y `Categoría`, `MOV-009`) en el ciclo correspondiente a su propia fecha civil real de cobro (`CIC-016`), sin estados de conciliación bancaria, sin modificar el `Gasto` original y sin recalcular retroactivamente el ciclo de compra. Del mismo modo, todo `Reembolso a participante` en estado `Activo` —derive su exceso de una `Devolución de gasto` o de un ajuste de aportación (`CMP-008`, `CMP-009`)— se reconoce incrementando el gasto neto (`GRE` neto) de su clasificación económica derivada en el ciclo correspondiente a su propia fecha civil real de ejecución (`CIC-016`), sin modificar el `Gasto` original ni las recuperaciones o devoluciones anteriores. En ambos casos, el gasto neto resultante por clasificación admite valores negativos con signo y sin suelo en cero (`INF-007`).

- [x] Revisado y aprobado por el propietario

## INF-011 — Seguimiento de gastos reponibles y reposiciones en informes de ciclo
Las `Reposición de fondos` en estado `Activo` (`MOV-009`) nunca computan como `Gasto` ni como `Ingreso` ni alteran `GRE` neto (`INF-003`, `INF-007`, `INF-010`); únicamente afectan a las posiciones y flujos de los Saldos `Efectivo` implicados en su fecha civil real (`SAL-007`, `SAL-008`). En el seguimiento por ciclo, los gastos con `Subtipo = Reponible` y su `pendiente de reponer` calculado en vivo (`MOV-019`) pertenecen exclusivamente al ciclo del `Gasto` original, sin arrastre entre ciclos. Todo indicador de «total repuesto» asociado al pendiente de un ciclo corresponde a las `Reposición de fondos` en estado `Activo` vinculadas a los gastos reponibles de ese ciclo, distinguiéndose explícitamente de las entradas de flujo recibidas en el ciclo cuando existan reposiciones ejecutadas en el ciclo siguiente.

- [x] Revisado y aprobado por el propietario

## INF-012 — Pantalla específica de seguimiento de Comida
El producto ofrece una pantalla específica de seguimiento de Comida para un ciclo sobre un `Saldo` ordinario de naturaleza `Efectivo` (`SAL-001`, `SAL-003`), sin maestro independiente, sin almacenamiento paralelo, sin saldo inicial manual por ciclo, sin clasificación específica ni fórmula temporal propia (`CIC-004`, `CIC-015`, `CIC-021`). Reutilizando exclusivamente las capacidades generales de `SAL`, `MOV`, `CLA`, `CIC` e `INF`, muestra en vivo para el ciclo consultado:
- Saldo de apertura y saldo bancario real de cierre o corte del `Saldo` (`SAL-008`), mostrados explícitamente separados de los **recursos presupuestarios del ciclo** (`PLA-010`), señalando el importe de `Anticipo`s pendientes o recuperados en el ciclo (`ANT-003`, `ANT-005`, `MOV-009`) para que la diferencia entre ambas magnitudes sea trazable sin duplicar datos.
- Financiación ordinaria neta recibida en el `Saldo`, recursos presupuestarios del ciclo y efecto neto de gastos `Reponible`s y `Reposición de fondos` integrados desde `PLA-010`, derivados exclusivamente de hechos reales en estado `Activo` (`SAL-007`, `MOV-009`, `MOV-021`, `INF-011`), sin duplicar devoluciones ni reposiciones y sin mezclar el gasto propio de Comida con otros gastos.
- Gasto bruto, devoluciones de gasto (`INF-010`) y gasto neto (`GRE` neto, `INF-007`).
- Gastos con `Subtipo = Reponible`, total repuesto y pendiente de reponer (`MOV-019`, `INF-011`), reflejando la regla de devoluciones en el saldo original frente a otros saldos receptores.
- Ritmo semanal de gasto calculado con los días reales transcurridos del ciclo (`CIC-021`), mostrado como `No disponible` cuando los días transcurridos sean cero (sin división por cero ni valores ficticios) y visible cuando el ciclo abierto supere su duración provisional.
- Previsión lineal de cierre integrada desde `PLA-010`, basada en el ritmo real de gasto (`CIC-021`, días reales transcurridos) y la duración del ciclo (`CIC-015`: duración real en ciclos con fin o provisional configurable en el ciclo abierto; `No disponible` si los días transcurridos son cero o si el ciclo abierto supera su duración provisional sin fecha de fin conocida), junto con una barra de progreso como indicador rápido y un gráfico de evolución diaria con gasto real acumulado, proyección de gasto acumulado (visualmente diferenciada de la realidad) y límite de recursos del ciclo, excluyendo explícitamente movimientos `Pendiente`s y reposiciones no ejecutadas (`MOV-021`).

Desde esta misma pantalla y reutilizando exclusivamente las capacidades generales de `MOV`, sin diseño visual propio, se permite consultar los `Movimientos` de Comida del ciclo y gestionar las `Reposición de fondos` generándolas desde el `Gasto` `Reponible` con pendiente (`MOV-009`, `MOV-019`, `MOV-020`), sin alta independiente.

Los indicadores de presupuesto, recursos presupuestarios y margen quedan definidos en `PLA` (`PLA-010`), integrándose desde allí cuando proceda sin duplicarse en `INF`.

- [x] Revisado y aprobado por el propietario

## INF-013 — Pantalla específica de seguimiento de Inversiones
El producto ofrece una pantalla específica de seguimiento de Inversiones sin maestro de instrumentos ni almacenamiento paralelo (`SAL-003`, `INF-005`), reutilizando exclusivamente las capacidades generales de `SAL`, `MOV`, `REF` y `CIC`. La vista lista todas las `Carteras de inversión` (`SAL-003`), permite consultar el detalle de cada activo (`Cartera` + `Referencia`, `SAL-014`) y ofrece agregaciones por `Cartera` y por `Referencia`, mostrando en vivo para la fecha consultada:
- `Aportado` (suma de `Inversión` en estado `Activo`) y `Recuperado` (suma de `Recuperación de inversión` en estado `Activo`) desde el inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-012`), incluido el propio día (`MOV-011`). Si no existen ciclos en el maestro, la consulta por fecha de estos indicadores consta como `No aplicable` (`SAL-013`).
- `Capital neto aportado anterior` al seguimiento, mostrando explícitamente su estado (`Informado` con importe en euros, `No existía antes del seguimiento` equivalente a cero conocido, o `Sin informar` cuando se desconozca, `SAL-014`).
- `Capital neto aportado`: cuando el `Capital neto aportado anterior` sea conocido (`Informado` o `No existía antes del seguimiento`), se calcula como `Capital neto aportado anterior` (o cero si no existía antes) + `Aportado` − `Recuperado`; cuando el `Capital neto aportado anterior` esté `Sin informar`, el `Capital neto aportado` se muestra como `Sin informar` sin asumir cero (`SAL-013`, `SAL-014`).
- `Valoración`: última valoración manual conocida en o antes de la fecha consultada con indicación de su fecha (`SAL-007`, `SAL-008`, `SAL-014`).
- `Resultado económico`: `Valoración − Capital neto aportado`, admitiendo resultados negativos en euros, únicamente cuando exista valoración y el `Capital neto aportado` sea conocido; si el `Capital neto aportado anterior` está `Sin informar` o falta valoración, el resultado económico acumulado se muestra como `No disponible`, manteniendo visibles `Aportado`, `Recuperado` y `Valoración`.
- `Rentabilidad`: `Resultado económico / Capital neto aportado` únicamente cuando el `Capital neto aportado` sea conocido y estrictamente positivo (`> 0`) y exista valoración suficiente; cuando el `Capital neto aportado anterior` esté `Sin informar`, el `Capital neto aportado` sea cero o negativo, o falte valoración, el porcentaje se muestra como `No disponible` (conservando el `Resultado económico` en euros cuando la valoración exista y el `Capital neto aportado` sea conocido), y sin presentar nunca la rentabilidad como TIR ni TWR.

Cuando falte la valoración de algún activo presente en una `Cartera` (o en una agregación por `Referencia`), la valoración global completa, el resultado económico agregado y la rentabilidad agregada se muestran como `No disponible`, pudiendo mostrarse el subtotal de valoración conocido identificado explícitamente como `Parcial` y manteniendo consultables los resultados individuales de los activos que sí dispongan de valoración (`SAL-007`, `SAL-013`). Cuando todos los activos presentes tengan valoración pero alguno tenga `Capital neto aportado anterior` `Sin informar`, la `Valoración` agregada es completa y computa en el patrimonio, mientras que el resultado económico agregado y la rentabilidad agregada se muestran como `No disponible`, manteniendo consultables los resultados individuales de los activos con capital conocido.

Desde esta pantalla se permite consultar la evolución histórica calculada en vivo (`INF-005`) y los `Movimientos` asociados (`MOV-011`, `REF-009`), así como registrar, editar o eliminar valoraciones manuales fechadas (fecha e importe en euros `>= 0`) e informar o actualizar el `Capital neto aportado anterior` por `Cartera` + `Referencia` —incluidos activos existentes cuya `Referencia` esté `Inactiva` (`REF-005`)—, sin duplicar el registro de `Movimientos` (`MOV`) ni la gestión del maestro de `Referencia`s (`REF`).

- [x] Revisado y aprobado por el propietario

## INF-014 — Vista transversal de elementos pendientes
El producto ofrece una vista transversal en `INF` que reúne en vivo, sin almacenamiento adicional ni contadores o tablas derivadas persistidas (`INF-005`), exclusivamente los cinco bloques siguientes:

1. **Anticipos pendientes de recuperación:** `Transferencia`s en estado `Activo` con `Subtipo = Anticipo` cuyo importe pendiente calculado en vivo (`Importe original − suma de Recuperación de anticipo en estado Activo vinculadas`, `ANT-001`, `ANT-003`, `MOV-009`) sea positivo (`> 0`).
2. **Gastos compartidos pendientes de cobro o reembolso:** `Gasto`s en estado `Activo` con `Subtipo = Compartido` que presenten en vivo al menos un participante con importe pendiente de recuperar positivo (`CMP-002`) o con exceso pendiente de reembolsar positivo (`CMP-008`, `CMP-009`).
3. **Gastos pendientes de reposición:** `Gasto`s en estado `Activo` con `Subtipo = Reponible` cuyo pendiente de reponer calculado en vivo (`max(0, Capacidad reponible − Total repuesto)`, `MOV-019`, `MOV-020`, `INF-011`) sea positivo (`> 0`).
4. **Transferencias pendientes de ejecución:** `Transferencia`s ordinarias en estado `Pendiente` generadas al confirmar la planificación de un ciclo (`MOV-021`, `PLA-008`).
5. **Movimientos pendientes de revisión:** `Movimiento`s (`Pendiente` o `Activo`, excluyendo `Anulado`s) que tengan activa la marca opcional `Pendiente de revisar` (`MOV-023`), sin alterar su efecto financiero.

Esta vista no incorpora bloques de conciliación bancaria, saldos declarados ni capitales pendientes de deuda (`DEU-007`), ni anticipa planificaciones en `Borrador` (`PLA-007`). La misma regla de pertenencia aplica a los cinco bloques calculados: todo elemento candidato cuyo importe pendiente o condición de pertenencia no pueda calcularse por falta de dato base necesario en la fuente (por ejemplo, ausencia del dato base necesario conforme a `SAL-013` o `ANT-003`) **sí pertenece y aparece** en su bloque mostrando el importe afectado como `No disponible` (`SAL-013`), sin rellenarse con cero, sin omitirse en silencio y sin bloquear la consulta del resto de elementos o bloques con datos completos. Un bloque se muestra vacío (cero elementos reales, sin considerarse `No disponible`) únicamente cuando no contiene ningún elemento que cumpla la condición de pendiente ni ningún elemento con dato base ausente. El diseño visual concreto queda diferido.

- [x] Revisado y aprobado por el propietario

## INF-015 — Área central de informes, seguimiento y reutilización de capacidades
`INF` es el área central para los informes, resúmenes, indicadores y seguimiento financiero del producto. Cada dominio (`SAL`, `MOV`, `CLA`, `REF`, `CIC`, `PLA`, `NOM`, `ANT`, `CMP`, `DEU`) conserva sus propias reglas de negocio, definiciones y cálculos de dominio, sin trasladarlos ni duplicarlos en `INF`. `INF` y `PLA` reutilizan las mismas capacidades de cálculo financiero sobre los hechos en estado `Activo` (`INF-005`, `INF-006`, `MOV-021`), sin duplicar reglas ni introducir dependencias innecesarias entre áreas. La organización técnica de estas capacidades se decide en Arquitectura.

- [x] Revisado y aprobado por el propietario

## INF-016 — Meses de cobertura del colchón financiero
El seguimiento financiero calcula en vivo el indicador `Meses de cobertura` como:

`Meses de cobertura = Liquidez / Importe esencial mensual`

- **Fuente de `Liquidez`:** suma en vivo de la posición vigente de todos los `Saldo`s ordinarios con `Liquidez = Sí` (`SAL-004`) que estén en estado `Activa` en la situación actual (`SAL-007`, `SAL-011`), admitiendo valores positivos, cero y negativos reales (`SAL-010`).
- **Fuente de `Importe esencial mensual`:** valor definido en la planificación (`PLA-005`) del ciclo en curso (el ciclo actual según `CIC-021`), esté dicha planificación en estado `Borrador` o `Confirmada` (`PLA-007`), sin tomarlo nunca del borrador del ciclo siguiente.
- **Alcance limitado a la situación actual:** este indicador refleja únicamente la situación actual (liquidez vigente y planificación del ciclo en curso); las consultas históricas a fechas de corte pasadas no forman parte de este indicador sin una decisión expresa del propietario.
- **Casos y ausencia de información (`SAL-013`):**
  - **Datos faltantes:** si no existe ningún `Saldo` elegible computable con `Liquidez = Sí`, si la posición de cualquier `Saldo` elegible con `Liquidez = Sí` no está disponible —por ejemplo, porque falta la valoración de algún activo en una `Cartera de inversión` incluida en `Liquidez` (`SAL-007`) o por cualquier otro estado que impida calcularla (`SAL-013`)—, la `Liquidez` y `Meses de cobertura` se muestran como `No disponible` sin calcular un resultado parcial; del mismo modo, si no existe ciclo en curso o planificación aplicable, o si el `Importe esencial mensual` está sin informar, `Meses de cobertura` se muestra como `No disponible`.
  - **Disponibilidad parcial:** si `Liquidez` incluye una `Cartera de inversión` cuya valoración global es `No disponible` aunque muestre un subtotal `Parcial` (`SAL-007`), `Meses de cobertura` permanece como `No disponible` y nunca se calcula a partir de un subtotal parcial.
  - **Denominador cero:** si el `Importe esencial mensual` es cero (`0,00 EUR`), `Meses de cobertura` se muestra como `No disponible` (sin división por cero).
  - **Liquidez cero con importe esencial positivo:** cuando exista al menos un `Saldo` elegible computable con `Liquidez = Sí`, su suma completa sea `0,00 EUR` y el `Importe esencial mensual` sea estrictamente positivo (`> 0`), `Meses de cobertura` es `0` (cero real acreditado, nunca `No disponible`).
  - **Liquidez negativa con importe esencial positivo:** cuando exista al menos un `Saldo` elegible computable con `Liquidez = Sí`, su suma completa sea negativa (`< 0`) y el `Importe esencial mensual` sea estrictamente positivo (`> 0`), `Meses de cobertura` conserva el signo negativo del cociente sin suelo en cero (`SAL-010`).
- **Sin objetivo configurable:** no existe ningún parámetro ni umbral configurable de objetivo de meses de cobertura.

- [x] Revisado y aprobado por el propietario

## INF-017 — Perímetro, operaciones computables y fórmula del flujo bancario
El `flujo bancario` mide en vivo la variación neta de efectivo a partir exclusivamente de los `Movimiento`s en estado `Activo` (`MOV-021`, excluyendo `Pendiente` y `Anulado`) en su fecha civil real (`CIC-016`) dentro del periodo consultado (`INF-002`), distinguiendo dos perímetros:

- **Perímetro global (conjunto de Saldos `Efectivo` frente a `Exterior`):** mide las entradas y salidas reales de dinero que cruzan la frontera entre los `Saldo`s ordinarios de naturaleza `Efectivo` (`SAL-003`, con independencia de su `Finalidad` o atributo `Liquidez`) y `Exterior` (`SAL-002`), excluyendo las `Cartera de inversión` (cuya incidencia en el flujo bancario se recoge únicamente mediante `Inversión` y `Recuperación de inversión` en `Efectivo`):
  - **Fórmula global:** `Flujo bancario global = Entradas desde Exterior − Salidas hacia Exterior`.
  - **Entradas computables (`+`):** `Ingreso` (`Nómina`, `Bonus`, `Intereses` o vacío, `MOV-007`), `Recuperación de inversión` (`MOV-011`), `Recuperación de gasto compartido` (`MOV-009`) y `Devolución de gasto` (`MOV-009`).
  - **Salidas computables (`−`):** `Gasto` (vacío, `Compartido` o `Reponible`, `MOV-008`), `Amortización de deuda` (`MOV-006`, `DEU-006`), `Inversión` (`MOV-011`) y `Reembolso a participante` (`MOV-009`).
  - **Transferencias internas excluidas del flujo global (`0`):** `Transferencia` ordinaria, `Anticipo`, `Recuperación de anticipo` y `Reposición de fondos` (`MOV-009`, `INF-011`) se realizan entre `Saldo`s ordinarios `Efectivo` sin cruzar `Exterior`, por lo que nunca alteran el flujo bancario global.
- **Perímetro por `Saldo` (`Efectivo`):** mide la variación neta de tesorería de un `Saldo` `Efectivo` concreto en el periodo (`Entradas al Saldo − Salidas del Saldo`), incluyendo tanto los flujos con `Exterior` como las transferencias internas (`Transferencia` ordinaria, `Anticipo`, `Recuperación de anticipo` y `Reposición de fondos`) en las que dicho `Saldo` actúe como origen (`−`) o destino (`+`). En ambos perímetros, un `Saldo` desactivado (`Inactiva`) conserva en los informes históricos los movimientos del periodo en que estuvo activo (`SAL-011`).
- **Diferencia entre `GRE` neto, resultado económico y `flujo bancario` (`INF-003`, `INF-004`, `INF-007`, `INF-010`):**
  - **`GRE` neto:** gasto real neto por clasificación (`Subcategoría` y `Categoría`), formado exclusivamente por los `Gasto`s neteados con las `Devolución de gasto`, `Recuperación de gasto compartido` y `Reembolso a participante` en su ciclo real (`INF-007`, `INF-010`), sin incluir `Ingreso`s, `Inversión`, `Recuperación de inversión`, `Amortización de deuda` ni transferencias internas.
  - **Resultado económico:** diferencia entre los ingresos económicos (`Ingreso`, `MOV-007`) y los gastos económicos netos (`GRE` neto) del periodo, excluyendo `Inversión`, `Recuperación de inversión`, `Amortización de deuda` y transferencias internas.
  - **`Flujo bancario`:** variación neta de efectivo en sus dos perímetros (`global` y por `Saldo`), que además de los movimientos económicos (`Ingreso`, `Gasto`, `Devolución de gasto`, `Recuperación de gasto compartido` y `Reembolso a participante`) sí computa en el perímetro global `Inversión`, `Recuperación de inversión` y `Amortización de deuda` como salidas o entradas reales de efectivo y, en el perímetro por `Saldo`, refleja también las transferencias internas entre cuentas `Efectivo`.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### INF-001 — Inicio configurable del seguimiento de flujo
- **Motivo:** Decisión del propietario (`2026-12-10`, bloque `TRA`): se elimina el parámetro independiente «Inicio del seguimiento de flujo». El inicio del seguimiento financiero se deriva automáticamente de la `Fecha de inicio` del primer ciclo del maestro (`CIC-012`, `CIC-016`), preservando independientes el histórico previo de Nómina (`NOM-007`) y las fechas particulares de apertura de Saldos (`SAL-006`) y Deudas (`DEU-003`).
- **Sustituto:** `CIC-012`, `CIC-016`, `INF-002`.

---

## Procedencia de la semilla (temporal)

Esta primera semilla (`INF-002`..`INF-004`, junto con el retirado `INF-001`) se apoya en las decisiones aprobadas **F4.1**, **F4.2.1** y **F4.2.2** en `jmartinlabs/myfinanzas-app#627`; `INF-001` fue retirado el `2026-12-10` al derivarse el inicio del seguimiento financiero del primer ciclo (`CIC-012`). **INF-002 simplifica la cobertura de F4.2.2 por decisión posterior del propietario; conserva el tratamiento `Parcial`/`No disponible`, la distinción entre ausencia de ciclos, falta de información y cero real, y la prohibición de presentar un tramo sin histórico como cero.**

La ampliación `INF-005`..`INF-009` (pendiente de revisión inicial) recupera la decisión aprobada **F1** en `jmartinlabs/myfinanzas-app#627`, junto con las reglas funcionales de `#547`, `#548` y las épicas V1 `27`, `28`, `29` y `38` bajo la precedencia aprobada en `jmartinlabs/myfinanzas-next#4` y las decisiones del propietario de los bloques 1, 2, 3 y 4: las reglas de validación, modificación y marca pendiente de ciclo se trasladan a `CIC-001`..`CIC-011` (en `ANT` no existen anticipos históricos).

Las referencias detalladas viven en #3, #4 y `#627`; no forman parte permanente de los requisitos. Al concluir la transición, esta sección se archiva.
