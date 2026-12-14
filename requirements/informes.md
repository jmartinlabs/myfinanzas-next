# Informes (`INF`)

Requisitos funcionales y reglas financieras vigentes del dominio de Informes y Seguimiento. El diseño de pantallas y la presentación visual de los informes quedan diferidos hasta contar con los dominios que los alimentan.

---

## INF-001 — Cobertura simplificada por periodo y seguimiento
Los indicadores habituales de seguimiento financiero se calculan desde el inicio del periodo consultado o desde el inicio del seguimiento financiero —definido como la `Fecha de inicio` del primer ciclo del maestro (`CIC-013`, `CIC-014`)—, si esta fecha es posterior. Si no existen ciclos en el maestro, no hay inicio del seguimiento financiero definido y los informes declaran explícitamente la ausencia de ciclos. Por ejemplo, si el primer ciclo comienza en agosto, el gasto anual del primer ejercicio se calcula desde agosto: es un resultado válido dentro de su periodo de seguimiento, no un resultado parcial por falta de datos de enero a julio. La condición `Parcial` o `No disponible` solo se aplica cuando un indicador necesita expresamente información que no está disponible para su intervalo de cálculo. El histórico anterior complementa únicamente los indicadores que lo necesitan, como el seguimiento fiscal anual de Nómina o determinadas partidas de planificación. Los datos históricos y los Movimientos no se suman dos veces: cada hecho financiero se cuenta una sola vez en el cálculo. No se exige reconstruir el pasado ni introducir mecanismos innecesariamente complejos de cobertura histórica. Cuando un indicador cruce el inicio y necesite histórico no disponible para el tramo anterior, se muestra `Parcial` o `No disponible` con subtotal cuando proceda, nunca cero. En cualquier informe de periodo se distinguen de forma explícita la ausencia de ciclos en el periodo, la existencia de ciclos con falta de información verificada (declarando cobertura parcial, nunca completa) y un cero real acreditado, sin añadir mecanismos complejos de cobertura ni presentar ninguna ausencia como cero.

- **Por qué:** Simplifica el seguimiento desde el inicio controlado sin exigir reconstrucción histórica global ni confundir la ausencia de datos con un valor de cero.

- [x] Revisado y aprobado por el propietario

## INF-002 — Magnitudes distintas y ejes de agregación en informes
`GRE registrado`, `histórico conocido`, `Ejecutado` y `flujo de caja` (`INF-012`) tienen significados financieros distintos y estables, y no se identifican entre sí ni pueden etiquetarse de forma que los confunda. En particular, la vista de Inicio debe distinguir `GRE registrado` y `flujo de caja` y no tratarlos ni etiquetarlos como el mismo indicador; el protagonismo de cada indicador y su forma de presentación se deciden en el diseño de informes. Se pueden sumar magnitudes compatibles cuando la semántica financiera lo permita, sin mezclar ejes ni sumar magnitudes incompatibles, y sin obligar a mostrar siempre todas las cifras por separado:
- **Gastos:** se agregan por `Subcategoría` y `Categoría` (`CLA-001`), consumiendo el gasto neto de `GAS` (`GAS-002`) e incluyendo las amortizaciones extraordinarias de deuda como subtipo de `Gasto` (`MOV-006`, `GAS-001`, `DEU-006`); las `Recuperación de gasto compartido`, `Devolución de gasto` y `Reembolso a participante` derivan su clasificación desde su relación funcional con el `Gasto` original sin duplicar el dato (`CLA-001`, `GAS-002`, `MOV-014`).
- **Ingresos:** se agregan por `Subtipo` (`MOV-006`, `ING-001`), sin clasificación económica (`Subcategoría`/`Categoría`).
- **Amortización extraordinaria de deuda (`Gasto` con `Subtipo = Amortización extraordinaria`, `MOV-006`, `DEU-006`):** forma parte del agregado de gastos y de su clasificación económica (`CLA-001`) y reduce además el capital pendiente de la deuda (`DEU-007`), representando una única salida de efectivo en el flujo de caja (`INF-012`) sin doble cómputo.

- [x] Revisado y aprobado por el propietario

## INF-003 — Cálculo en vivo de informes de ciclo y de periodo
Los informes de ciclo y los informes de periodo (trimestre, año y demás ámbitos consultados) se calculan siempre en vivo a partir de los hechos en estado `Activo` (excluyendo `Pendiente` y `Anulado`, `MOV-013`) y sus relaciones actuales, sin utilizar fotografías persistidas, sin generar ni persistir instantáneas agregadas de periodo, sin estado de validación propio para los periodos agregados y sin crear un libro auxiliar o archivo paralelo de resultados históricos.

- **Por qué:** Evita mantener instantáneas financieras congeladas o agregados persistidos que queden obsoletos o contradigan los hechos en estado `Activo` tras una rectificación, garantizando coherencia con el recálculo permanente.

- [x] Revisado y aprobado por el propietario

## INF-004 — Aditividad de flujos y no aditividad de saldos y posiciones en periodos
Los informes de periodo diferencian de forma estricta los **flujos** (aditivos en el periodo) de los **saldos y posiciones** (no aditivos entre ciclos):
- **Aditividad de flujos:** dentro del mismo ámbito temporal, los informes de periodo suman los flujos de los ciclos o hechos en estado `Activo` que los componen, sin doble cómputo, y reconcilian sus particiones con el total del ejercicio. En particular, el gasto neto de cada clasificación (`Subcategoría` y `Categoría`, `GAS-002`) conserva resultados negativos con signo y sin suelo en cero, y el gasto neto total del periodo es la suma de los gastos netos por clasificación, incluidos los negativos.
- **No aditividad de saldos y posiciones:** los informes de periodo nunca suman saldos ni posiciones financieras entre ciclos; muestran siempre el valor en la fecha de corte correspondiente (`CUE-006`, `INV-003`, `INV-006`).

- [x] Revisado y aprobado por el propietario

## INF-005 — Año financiado para seguimiento financiero y año natural excepcional
Para los informes de seguimiento financiero se utiliza exclusivamente el año financiado, agrupando los ciclos íntegros según su `Mes financiado` (`CIC-015`). El año natural se mantiene únicamente para los cálculos que lo requieren por su propia naturaleza, como el seguimiento fiscal anual de Nómina (`NOM-009`).

- [x] Revisado y aprobado por el propietario

## INF-006 — Seguimiento de gastos a reponer y reposiciones en informes de ciclo
Los informes de ciclo consumen y presentan los resultados de `GAS` para los gastos con `Subtipo = A reponer` y las `Reposición de fondos` en estado `Activo` (`GAS-002`, `GAS-004`), sin duplicar sus cálculos ni alterar el gasto neto (`GRE` neto, `INF-002`, `INF-004`); en las posiciones y flujos de las `Cuenta`s de `Efectivo` implicadas, cada `Reposición de fondos` repercute en su fecha civil real (`CUE-006`, `INF-012`). En el seguimiento por ciclo, los gastos con `Subtipo = A reponer`, su `total repuesto` y su `pendiente de reponer` calculados en vivo (`GAS-004`) pertenecen exclusivamente al ciclo del `Gasto` original, sin arrastre entre ciclos. Todo indicador de «total repuesto» asociado al pendiente de un ciclo corresponde a las `Reposición de fondos` en estado `Activo` vinculadas a los gastos `A reponer` de ese ciclo, distinguiéndose explícitamente de las entradas de flujo recibidas en el ciclo cuando existan reposiciones ejecutadas en un ciclo posterior.

- [x] Revisado y aprobado por el propietario

## INF-007 — Pantalla específica de seguimiento de Comida
El producto ofrece una pantalla específica de seguimiento de Comida para un ciclo sobre una `Cuenta` ordinaria de naturaleza `Efectivo` (`CUE-001`, `CUE-003`), sin maestro independiente, sin almacenamiento paralelo, sin saldo inicial manual por ciclo, sin clasificación específica ni fórmula temporal propia (`CIC-004`, `CIC-016`, `CIC-020`). Reutilizando exclusivamente las capacidades generales de `CUE`, `MOV`, `GAS`, `TRA`, `TRA-ANT`, `CLA`, `CIC`, `PLA` e `INF`, consume y presenta en vivo para el ciclo consultado:
- Saldo de apertura y saldo bancario real de cierre o corte de la `Cuenta` (`CUE-006`), mostrados explícitamente separados de los **recursos presupuestarios del ciclo** (`PLA-012`), señalando el importe de `Anticipo`s pendientes o recuperados en el ciclo (`TRA-ANT-001`, `TRA-ANT-002`, `TRA-ANT-003`) para que la diferencia entre ambas magnitudes sea trazable sin duplicar datos.
- Financiación ordinaria neta recibida en la `Cuenta` (`TRA-001`), recursos presupuestarios del ciclo y efecto neto de gastos `A reponer` y `Reposición de fondos` integrados desde `PLA-012`, derivados exclusivamente de hechos reales en estado `Activo` (`CUE-006`, `MOV-013`, `GAS-004`, `INF-006`), sin duplicar devoluciones ni reposiciones y sin mezclar el gasto propio de Comida con otros gastos.
- Gasto bruto, devoluciones de gasto (`GAS-002`, `GAS-003`) y gasto neto (`GRE` neto, `INF-004`).
- Gastos con `Subtipo = A reponer`, total repuesto y pendiente de reponer (`GAS-004`, `INF-006`), reflejando la regla de devoluciones en la `Cuenta` pagadora frente a otras `Cuenta`s receptoras.
- Ritmo semanal de gasto integrado desde `PLA-012` (calculado con `CIC-020`; `No disponible` cuando los días transcurridos sean cero, sin división por cero ni valores ficticios, y visible cuando el ciclo abierto supere su duración provisional).
- Previsión lineal de cierre integrada desde `PLA-012` (`No disponible` si los días transcurridos son cero o si el ciclo abierto supera su duración provisional sin fecha de fin conocida), junto con una barra de progreso como indicador rápido de consumo frente a los recursos del ciclo y un gráfico de evolución diaria con gasto real acumulado, proyección de gasto acumulado (visualmente diferenciada de la realidad) y límite de recursos del ciclo, excluyendo explícitamente movimientos `Pendiente`s y reposiciones no ejecutadas (`MOV-013`).

Desde esta misma pantalla y reutilizando exclusivamente las capacidades generales de `MOV` y `GAS`, sin diseño visual propio, se permite consultar los `Movimiento`s de Comida del ciclo y gestionar las `Reposición de fondos` generándolas desde el `Gasto` `A reponer` con pendiente (`GAS-004`), sin alta independiente.

Los indicadores de presupuesto, recursos presupuestarios, ritmo semanal y proyección quedan definidos en `PLA` (`PLA-012`), integrándose desde allí sin duplicarse en `INF`.

- [x] Revisado y aprobado por el propietario

## INF-008 — Consulta y seguimiento de Inversiones
El producto ofrece capacidades de consulta y seguimiento de Inversiones sin maestro de instrumentos ni almacenamiento paralelo (`CUE-003`, `INV-002`, `INF-003`), reutilizando exclusivamente las capacidades generales de `CUE`, `INV`, `MOV`, `REF` y `CIC` y dejando diferida su organización visual concreta. Permite consultar en vivo para la fecha consultada:
- Todas las `Cartera de inversión` (`CUE-003`), el detalle individual de cada activo (`Cartera` + `Referencia`, `INV-002`) y las agregaciones por `Cartera` y por `Referencia` (`INV-006`).
- Los indicadores calculados en vivo por `INV`, sin reproducir sus fórmulas ni sus reglas de disponibilidad y completitud: `Aportado`, `Recuperado`, `Capital neto aportado anterior` con su estado explícito (`INV-004`), `Capital neto aportado`, `Valoración` con su fecha efectiva (`INV-003`), `Resultado económico` y `Rentabilidad` (`INV-005`), respetando íntegramente las reglas de `No aplicable`, `Sin informar`, `No disponible` y subtotales `Parcial`es definidas en `INV` y `CUE` (`INV-002`, `INV-004`, `INV-005`, `INV-006`, `CUE-010`).
- La evolución histórica calculada en vivo (`INF-003`) y los `Movimiento`s asociados (`INV-001`, `REF-004`).

Desde esta consulta se permite acceder a las operaciones de `INV` para registrar, editar o eliminar valoraciones manuales fechadas (`INV-003`) e informar o actualizar el `Capital neto aportado anterior` por activo (`INV-004`) —incluidos activos existentes cuya `Referencia` esté `Inactiva` (`REF-003`)—, sin duplicar el registro de `Movimiento`s (`MOV`, `INV-001`) ni la gestión del maestro de `Referencia`s (`REF`).

- [x] Revisado y aprobado por el propietario

## INF-009 — Vista transversal de elementos pendientes
El producto ofrece una vista transversal en `INF` que reúne en vivo, sin almacenamiento adicional ni contadores o tablas derivadas persistidas (`INF-003`), consumiendo los cálculos de cada dominio sin duplicarlos (`INF-010`), exclusivamente los cinco bloques siguientes:

1. **Anticipos pendientes de recuperación:** `Transferencia`s en estado `Activo` con `Subtipo = Anticipo` cuyo importe pendiente calculado en vivo por `TRA-ANT` (`TRA-ANT-001`, `TRA-ANT-003`) sea positivo (`> 0`).
2. **Gastos compartidos pendientes de cobro o reembolso:** `Gasto`s en estado `Activo` con `Subtipo = Compartido` que presenten en vivo al menos un participante con importe pendiente de recuperar positivo (`GAS-CMP-002`) o con exceso pendiente de reembolsar positivo (`GAS-CMP-006`, `GAS-CMP-007`).
3. **Gastos pendientes de reposición:** `Gasto`s en estado `Activo` con `Subtipo = A reponer` cuyo `pendiente de reponer` calculado en vivo por `GAS` (`GAS-004`, `INF-006`) sea positivo (`> 0`).
4. **Transferencias pendientes de ejecución:** `Transferencia`s (ordinarias o `Anticipo`s) en estado `Pendiente` generadas al confirmar la planificación de un ciclo (`MOV-013`, `PLA-009`) o mediante registro coordinado de gasto y financiación aún no ejecutada (`GAS-005`).
5. **Movimientos pendientes de revisión:** `Movimiento`s (`Pendiente` o `Activo`, excluyendo `Anulado`s) que tengan activa la marca opcional `Pendiente de revisar` (`MOV-015`), sin alterar su efecto financiero.

Esta vista no incorpora bloques de conciliación bancaria, saldos declarados ni capitales pendientes de deuda (`DEU-007`), ni anticipa planificaciones en `Borrador` (`PLA-008`). La misma regla de pertenencia aplica a los cinco bloques calculados: todo elemento candidato cuyo importe pendiente o condición de pertenencia no pueda calcularse por falta de dato base necesario en la fuente (por ejemplo, ausencia del dato base necesario conforme a `CUE-010` o `TRA-ANT-003`) **sí pertenece y aparece** en su bloque mostrando el importe afectado como `No disponible` (`CUE-010`), sin rellenarse con cero, sin omitirse en silencio y sin bloquear la consulta del resto de elementos o bloques con datos completos. Un bloque se muestra vacío (cero elementos reales, sin considerarse `No disponible`) únicamente cuando no contiene ningún elemento que cumpla la condición de pendiente ni ningún elemento con dato base ausente. El diseño visual concreto queda diferido.

- [x] Revisado y aprobado por el propietario

## INF-010 — Principio transversal de organización de informes y reutilización de cálculos
`INF` es el dominio central para los informes, resúmenes, indicadores y seguimiento financiero del producto. Cada dominio (`CIC`, `CUE`, `MOV`, `GAS`, `GAS-CMP`, `ING`, `TRA`, `TRA-ANT`, `INV`, `CLA`, `REF`, `PLA`, `DEU`, `NOM`) conserva sus propias reglas de negocio, definiciones y cálculos de dominio, sin trasladarlos ni duplicarlos en `INF`. `INF` y `PLA` reutilizan las mismas capacidades de cálculo financiero sobre los hechos en estado `Activo` (`INF-003`, `MOV-013`), sin duplicar reglas ni introducir dependencias innecesarias entre dominios. La organización técnica de estas capacidades se decide en Arquitectura.

- [x] Revisado y aprobado por el propietario

## INF-011 — Meses de cobertura del colchón financiero
El seguimiento financiero calcula en vivo el indicador `Meses de cobertura` como:

`Meses de cobertura = Liquidez / Importe esencial mensual`

- **Fuente de `Liquidez`:** suma en vivo de la posición vigente de todas las `Cuenta`s ordinarias con `Liquidez = Sí` (`CUE-004`) que estén en estado `Activa` en la situación actual (`CUE-006`, `CUE-008`), admitiendo valores positivos, cero y negativos reales (`CUE-007`).
- **Fuente de `Importe esencial mensual`:** valor definido en la planificación (`PLA-006`) del ciclo en curso (el ciclo abierto según `CIC-006`, `CIC-020`), esté dicha planificación en estado `Borrador` o `Confirmada` (`PLA-008`), sin tomarlo nunca del borrador anticipado (`PLA-013`) ni de la planificación de otro ciclo.
- **Alcance limitado a la situación actual:** este indicador refleja únicamente la situación actual (liquidez vigente y planificación del ciclo en curso); las consultas históricas a fechas de corte pasadas no forman parte de este indicador sin una decisión expresa del propietario.
- **Casos y ausencia de información (`CUE-010`):**
  - **Datos faltantes:** si no existe ninguna `Cuenta` elegible computable con `Liquidez = Sí`, si la posición de cualquier `Cuenta` elegible con `Liquidez = Sí` no está disponible —por ejemplo, porque falta la valoración de algún activo en una `Cartera de inversión` incluida en `Liquidez` (`CUE-006`, `INV-006`) o por cualquier otro estado que impida calcularla (`CUE-010`)—, la `Liquidez` y `Meses de cobertura` se muestran como `No disponible` sin calcular un resultado parcial; del mismo modo, si no existe ciclo en curso o planificación aplicable, o si el `Importe esencial mensual` está sin informar, `Meses de cobertura` se muestra como `No disponible`.
  - **Disponibilidad parcial:** si `Liquidez` incluye una `Cartera de inversión` cuya valoración global es `No disponible` aunque muestre un subtotal `Parcial` (`CUE-006`, `INV-006`), `Meses de cobertura` permanece como `No disponible` y nunca se calcula a partir de un subtotal parcial.
  - **Denominador cero:** si el `Importe esencial mensual` es cero (`0,00 EUR`), `Meses de cobertura` se muestra como `No disponible` (sin división por cero).
  - **Liquidez cero con importe esencial positivo:** cuando exista al menos una `Cuenta` elegible computable con `Liquidez = Sí`, su suma completa sea `0,00 EUR` y el `Importe esencial mensual` sea estrictamente positivo (`> 0`), `Meses de cobertura` es `0` (cero real acreditado, nunca `No disponible`).
  - **Liquidez negativa con importe esencial positivo:** cuando exista al menos una `Cuenta` elegible computable con `Liquidez = Sí`, su suma completa sea negativa (`< 0`) y el `Importe esencial mensual` sea estrictamente positivo (`> 0`), `Meses de cobertura` conserva el signo negativo del cociente sin suelo en cero (`CUE-007`).
- **Sin objetivo configurable:** no existe ningún parámetro ni umbral configurable de objetivo de meses de cobertura.

- [x] Revisado y aprobado por el propietario

## INF-012 — Flujo de caja
El `flujo de caja` mide en vivo la variación neta de efectivo a partir exclusivamente de los `Movimiento`s en estado `Activo` (`MOV-013`, excluyendo `Pendiente` y `Anulado`) en su fecha civil real (`CIC-017`) dentro del periodo consultado (`INF-001`), determinado por el origen y destino efectivos de cada movimiento entre las `Cuenta`s ordinarias de naturaleza `Efectivo` (`CUE-003`, con independencia de su `Finalidad`, `Pocket` o `Liquidez`) y `Exterior` (`CUE-002`):
- **`Exterior` → `Efectivo`:** entrada de efectivo (`+`).
- **`Efectivo` → `Exterior`:** salida de efectivo (`−`).
- **`Efectivo` → `Efectivo`:** efecto global neutro (`0`), con efecto individual en cada `Cuenta` implicada (salida `−` en la `Cuenta Origen` y entrada `+` en la `Cuenta Destino`).

Distingue dos perímetros:
- **Perímetro global (conjunto de `Cuenta`s `Efectivo` frente a `Exterior`):** `Flujo de caja global = Entradas (Exterior → Efectivo) − Salidas (Efectivo → Exterior)`. Excluye las `Cartera de inversión` (cuya incidencia en el flujo de caja se recoge únicamente mediante las operaciones `Inversión` y `Recuperación de inversión` sobre `Efectivo`, `INV-001`); las transferencias internas entre `Cuenta`s `Efectivo` (`TRA-001`, `TRA-ANT-001`, `TRA-ANT-002`, `GAS-004`) tienen efecto global neutro (`0`).
- **Perímetro por `Cuenta` (`Efectivo`):** mide la variación neta de tesorería de una `Cuenta` de `Efectivo` concreta en el periodo (`Entradas a la Cuenta − Salidas de la Cuenta`), incluyendo tanto los flujos con `Exterior` como las transferencias internas en las que dicha `Cuenta` actúe como `Cuenta Origen` (`−`) o `Cuenta Destino` (`+`). En ambos perímetros, una `Cuenta` desactivada (`Inactiva`) conserva en los informes históricos los movimientos registrados en ella (`CUE-008`).

**Diferencia entre `GRE` neto, resultado económico y `flujo de caja` (`INF-002`, `INF-004`, `GAS-002`):**
- **`GRE` neto:** gasto real neto por clasificación (`Subcategoría` y `Categoría`), calculado conforme a `GAS-002` (incluidas las amortizaciones extraordinarias de deuda como subtipo de `Gasto`, `DEU-006`), sin incluir `Ingreso`s, `Inversión`, `Recuperación de inversión` ni transferencias internas.
- **Resultado económico:** diferencia entre los ingresos económicos (`ING-001`) y el gasto económico neto (`GRE` neto, `GAS-002`) del periodo, excluyendo `Inversión`, `Recuperación de inversión` y transferencias internas.
- **`Flujo de caja`:** variación neta de efectivo en sus dos perímetros (`global` y por `Cuenta`) según el origen y destino efectivos de los movimientos en estado `Activo`, que además de las operaciones económicas computa en el perímetro global `Inversión` y `Recuperación de inversión` (`INV-001`) como salidas o entradas reales de efectivo y, en el perímetro por `Cuenta`, refleja también las transferencias internas entre `Cuenta`s de `Efectivo`.

- [x] Revisado y aprobado por el propietario

## INF-013 — Resumen de posiciones financieras
El seguimiento financiero ofrece una consulta en vivo del resumen de posiciones financieras actuales sobre las `Cuenta`s ordinarias en estado `Activa` (`CUE-001`, `CUE-008`, excluyendo `Exterior`, `CUE-002`), reutilizando íntegramente las posiciones calculadas por `CUE` (`CUE-006`) y las valoraciones de `Cartera de inversión` calculadas por `INV` (`INV-003`, `INV-006`) junto con sus reglas de completitud, disponibilidad parcial y ausencia de información (`CUE-010`, `INV-006`), sin duplicar cálculos ni persistir instantáneas (`INF-003`, `INF-010`).

Permite consultar y agrupar las posiciones actuales por:
- **`Cuenta`** (`CUE-001`).
- **`Entidad`** (`CUE-004`, mostrando el total por entidad diferenciando `Efectivo` e inversiones —`Cartera de inversión`— e identificando explícitamente las `Cuenta`s sin `Entidad` asignada sin agruparlas como una entidad ficticia).
- **`Naturaleza`** (`Efectivo` y `Cartera de inversión`, `CUE-003`).
- **`Pocket`** (`CUE-004`).
- **`Finalidad`** (`CUE-004`, aplicable únicamente a las `Cuenta`s de naturaleza `Efectivo`; declarada expresamente `No aplicable` para `Cartera de inversión`).
- **`Liquidez`** (`CUE-004`).

Los `Pockets` y todas las demás agrupaciones son perspectivas distintas de las mismas posiciones financieras y nunca representan importes adicionales que se sumen al patrimonio total.

- [x] Revisado y aprobado por el propietario

## INF-014 — Consultas dinámicas de informes
Además de los informes y vistas predefinidos del producto, `INF` permite realizar consultas dinámicas en vivo (`INF-003`) combinando filtros, periodos y agrupaciones compatibles sobre los hechos en estado `Activo` (`MOV-013`) y las dimensiones vigentes de los dominios (`CIC`, `CUE`, `CLA`, `REF`, `PLA`, `GAS`, `ING`, `INV`, `DEU`, `NOM`), reutilizando las capacidades de cálculo de cada dominio sin duplicar reglas (`INF-010`).

Toda consulta dinámica respeta estrictamente la compatibilidad semántica y temporal definida en el catálogo: no mezcla ejes ni suma magnitudes financieras incompatibles (`INF-002`), no suma saldos ni posiciones entre ciclos (`INF-004`), respeta la cobertura temporal y el criterio de año financiado frente a las excepciones de año natural (`INF-001`, `INF-005`) y mantiene la distinción explícita entre ausencia de datos, cobertura `Parcial`, `No disponible`, `No aplicable` y cero real (`CUE-010`, `INF-001`).

Quedan fuera del catálogo vigente como mejoras futuras el cubo multidimensional, el constructor avanzado de informes y las capacidades de inteligencia de negocio (BI).

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `INF-001` | Inicio configurable del seguimiento de flujo | Decisión del propietario (`2026-12-10`): se elimina el parámetro independiente; el inicio del seguimiento financiero se deriva automáticamente de la `Fecha de inicio` del primer ciclo (`CIC-013`, `CIC-017`), preservando independientes el histórico previo de Nómina (`NOM-006`) y las fechas particulares de apertura de `Cuenta`s (`CUE-005`) y Deudas (`DEU-003`). | `CIC-013`, `CIC-017`, `INF-001` |
| `INF-004` | Inicio distingue GRE y flujo | Integrado en la definición de magnitudes y ejes de agregación en informes durante la consolidación normativa (#38). | `INF-002` |
| `INF-006` | Consulta viva de periodos sin instantáneas agregadas ni validación propia | Integrado en el cálculo en vivo de informes de ciclo y de periodo durante la consolidación normativa (#38). | `INF-003` |
| `INF-008` | No aditividad de saldos ni posiciones entre ciclos en periodos | Integrado en la regla conjunta de aditividad de flujos y no aditividad de saldos y posiciones en periodos durante la consolidación normativa (#38). | `INF-004` |
