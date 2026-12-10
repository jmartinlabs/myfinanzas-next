# Planificación (`PLA`)

Requisitos funcionales y reglas vigentes del área de Planificación, presupuestos, financiación y del maestro de `Partida`s (modelo **D′**).

---

## CLA-006 — Atributos propios de Partida, independencia y modelo D′
*(Requisito trasladado desde Clasificación conservando su identificador original.)*

Cada `Partida` dispone de identidad única, estable e inmutable, `Nombre` obligatorio editable y `Estado` (`Activa` o `Inactiva`), sin vínculo jerárquico con `Subcategoría` ni con `Categoría`. La `Partida` es independiente de la clasificación y su imputación en Movimientos es opcional y exclusivamente aplicable en `Gasto` (`MOV-008`). Fija la semántica general del modelo **D′** como maestro único de `Partida`s con tres comportamientos posibles, cuya relación `Padre`–`Hija` se gestiona en `PLA`:
- `Single`: recibe financiación y admite consumo directo.
- `Padre`: recibe financiación y agrega el consumo de sus hijas, sin consumo directo.
- `Hija`: consume los recursos de su `Padre` mediante los gastos imputados, sin financiación directa.

Las reglas de vinculación con Deudas se definen en el área de Deudas (`DEU`).

- [x] Revisado y aprobado por el propietario

## CLA-007 — Separación de planificación y cálculo del consumo
*(Requisito trasladado desde Clasificación conservando su identificador original.)*

Planificación (`PLA`) desarrolla las reglas operativas y atributos de financiación, consumo y planificación de las `Partida`s, sin duplicar el maestro de `Partida`s. El consumo es siempre calculado a partir de los hechos imputados, nunca introducido manualmente, y no se contabiliza dos veces.

- [x] Revisado y aprobado por el propietario

## PLA-001 — Identidad estable, ciclo de vida y cambio de significado de Partida
*(Reglas vigentes trasladadas desde `CLA-002`, `CLA-009` y `CLA-010` al independizarse `Partida` de Clasificación.)*

Toda `Partida` posee una identidad única, estable e inmutable que nunca se reutiliza; su `Nombre` es editable, obligatorio y no actúa como clave identificativa. Las `Partida`s nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`) y reactivación (`Activa`):
- La desactivación se bloquea si existen `Partida`s `Hija` activas o dependencias activas en otros dominios que quedarían inoperables.
- Una `Partida` inactiva permanece consultable en el histórico y en los informes correspondientes al uso existente, pero queda excluida de nuevas selecciones y de nuevas relaciones `Padre`–`Hija`.
- La creación o reactivación bajo un `Padre` inactivo queda bloqueada, y reactivar un `Padre` nunca reactiva automáticamente a sus hijas.
- Cuando cambia el significado económico de una `Partida`, se crea una nueva `Partida` y se desactiva la anterior cuando proceda.

- [x] Revisado y aprobado por el propietario

## PLA-002 — Rechazo íntegro de operaciones inválidas sobre Partidas
*(Regla vigente trasladada desde `CLA-013` al independizarse `Partida` de Clasificación.)*

Se rechaza de forma íntegra y sin efectos parciales cualquier operación sobre el maestro de `Partida`s con datos estructuralmente inválidos o incompletos, incluyendo nombres vacíos, padres inexistentes o inactivos, o valores ajenos a los dominios vigentes. Los nombres duplicados advierten sin bloquear.

- [x] Revisado y aprobado por el propietario

## PLA-003 — Consumo neto en ciclo real de ejecución
El consumo de una `Partida` se calcula en vivo en el ciclo correspondiente a la fecha civil real de ejecución de cada hecho `Activo` (`CIC-016`), sin duplicar el dato de `Partida` en los movimientos derivados y admitiendo valores netos negativos:
- Los `Gasto`s `Activo`s imputados a la `Partida` (o a sus hijas, cuando la `Partida` es `Padre` conforme a `CLA-006`) suman al consumo en su ciclo real.
- Las `Devolución de gasto` y `Recuperación de gasto compartido` en estado `Activo` derivan automáticamente la `Partida` del `Gasto` original a través de `parentMovementId` (`MOV-022`), cuando exista, y reducen el consumo de dicha `Partida` en el ciclo real de cobro (`INF-010`), sin modificar el `Gasto` original ni generar financiación nueva.
- Los `Reembolso a participante` en estado `Activo` derivan la `Partida` del `Gasto` original vía `parentMovementId` (`MOV-022`), cuando exista, y aumentan el consumo de dicha `Partida` en su ciclo real de ejecución.
- Las `Reposición de fondos` (`MOV-009`, `INF-011`) no afectan al consumo presupuestario de ninguna `Partida`.

- [x] Revisado y aprobado por el propietario

## PLA-004 — Modalidades operativas de ejecución
Toda `Partida` ejecutable responde exclusivamente a una de estas dos modalidades operativas:
- `Gasto real`: presupuesto de consumo directo (o agregado desde sus `Partida`s `Hija` en el modelo D′ de `CLA-006`).
- `Asignación de fondos` (sustituye a la anterior `Aportación a saldo`): provisión planificada hacia un `Saldo` ordinario de `Efectivo` (`SAL-003`).

Queda eliminada la modalidad `No aplica` como opción operativa.

- [x] Revisado y aprobado por el propietario

## PLA-005 — Planificación de ciclo e identidad estable
Existe como máximo una única planificación por ciclo (`CIC-012`), dotada de identidad única, estable e inmutable (`parentPlanningId` en origen, `MOV-022`) y estado propio (`PLA-007`). Puede prepararse en estado `Borrador` la planificación del ciclo siguiente mientras transcurre el ciclo actual, sin poder confirmarla hasta que dicho ciclo comience realmente y pase a ser el ciclo actual (`PLA-007`). Cada planificación de ciclo define:
- El importe **base mensual** y el importe **esencial mensual** (que dimensiona también el colchón financiero).
- El **importe de ciclo** de las partidas incluidas.
- La posibilidad de inicializar o copiar la planificación a partir de otro ciclo existente, conservando la identidad propia de la nueva planificación.

- [x] Revisado y aprobado por el propietario

## PLA-006 — Gastos previstos, periodos de aplicación, sugerencias P/N y vista anual
Para las `Partida`s `Padre` con previsión agrupada, el modelo único de planificación (`PLA-005`, `CLA-006`) conserva los gastos previstos con un periodo de aplicación definido como rango inclusivo de `Mes financiado` (`CIC-014`) sin solapes para un mismo `Padre`, líneas por `Partida` `Hija` con importe previsto opcional y ajuste manual, sin maestro anual separado ni compromisos de aportación. La planificación anual se obtiene como vista derivada de la planificación por ciclo, y todo pendiente de aportación o ejecución se calcula en vivo comparando el plan con los hechos reales `Activo`s.

Los periodos de aplicación determinan los ciclos cubiertos (enlazados por su `Mes financiado`, sin crear fechas ni ciclos ficticios y sin arrastre automático fuera del rango), la ventana de ejecución del gasto acumulado y el número de periodos restantes `N` (etiquetas de `Mes financiado` restantes del rango incluyendo el ciclo consultado, `N >= 1`).

La sugerencia automática `P/N` aplica exclusivamente a `Partida`s raíz con modalidad `Asignación de fondos` (en `Gasto real` figura `No aplicable` y se mantiene el importe manual de ciclo):
- **Entradas:** `T` es la suma de los importes informados de las líneas incluidas (si alguna línea carece de importe y no ha sido excluida manualmente de forma explícita y trazable, se muestra el subtotal `Parcial` y `T`, `P` y `P/N` quedan `No disponible`); `G` es el gasto neto acumulado elegible (`PLA-003`) dentro de la ventana de ejecución del rango hasta el corte común de apertura (víspera del `Inicio` del ciclo abierto, o fecha del sistema `CIC-021` como corte provisional mientras el ciclo aún no haya comenzado); y `S` es el saldo real firmado (`SAL-008`) del `Saldo` exclusivo asignado (`PLA-009`) al mismo corte común, sin truncar saldos negativos a cero. Si faltan cobertura, exclusividad o datos verificables en `G` o `S`, la sugerencia es `No disponible` (`SAL-013`), nunca cero.
- **Cálculo y límites:** `P = max(0, T − G − S)` y `Sugerencia = P / N`, redondeada al céntimo más próximo (mitad hacia arriba; para `N = 1`, `P` exacto). La sugerencia es una propuesta editable para el importe del ciclo (`PLA-005`), admite ajuste manual sin sobrescritura automática, no modifica las previsiones por desviaciones reales y nunca genera un `Movimiento` por sí sola.

- [x] Revisado y aprobado por el propietario

## PLA-007 — Ciclo de vida de la planificación, editabilidad y separación de CIC
Toda planificación tiene dos estados: `Borrador` y `Confirmada`.
- **Editabilidad:** solo se puede editar la planificación del **ciclo actual** (mientras permanezca en `Borrador`) y preparar en `Borrador` la del **ciclo siguiente** (`PLA-005`). La planificación de cualquier ciclo **finalizado** (cuya fecha de fin haya transcurrido) queda bloqueada definitivamente en modo solo lectura.
- **Confirmación (`Borrador -> Confirmada`):** solo se permite cuando la planificación corresponde al **ciclo actual** (`CIC-021`, una vez que su fecha de inicio ha comenzado realmente); queda prohibida en ciclos futuros y en ciclos finalizados. Cierra la planificación, bloquea la edición de toda la planificación (partidas, importes y destinos) y genera en una única operación los movimientos `Pendiente`s de `Asignación de fondos` (`PLA-008`).
- **Retorno a `Borrador` (`Confirmada -> Borrador`):** solo se permite **durante el ciclo actual** y siempre que **ninguno** de los movimientos generados por esa planificación haya sido confirmado (`Activo`) en ningún momento. Al volver a `Borrador`, se anulan automáticamente (`Pendiente -> Anulado`) todos los movimientos `Pendiente`s generados por ella, conservando su `parentPlanningId` e historial (`MOV-021`, `MOV-022`). Confirmar después un movimiento `Anulado` es imposible (`MOV-013`).
- **Irreversibilidad:** en cuanto se confirma el primer movimiento generado (`Pendiente -> Activo`), o en cuanto finaliza el ciclo, el cierre de la planificación pasa a ser irreversible, incluso si dicho movimiento es anulado posteriormente.
- **Separación de validación y ventana de Movimientos:** la confirmación de la planificación es independiente de la validación del ciclo (`CIC-001`, `CIC-003`) y sus reglas de editabilidad son independientes de `CIC-023` (los `Movimiento`s del ciclo inmediatamente anterior siguen siendo corregibles conforme a `CIC-023`).

- [x] Revisado y aprobado por el propietario

## PLA-008 — Generación asistida de pendientes y control de duplicados
Al confirmar la planificación del ciclo actual (`PLA-007`), se genera automáticamente una `Transferencia` ordinaria (`MOV-009`, `Subtipo` vacío) en estado `Pendiente` (`MOV-021`) por cada `Partida` raíz (`Single` o `Padre`) de modalidad `Asignación de fondos` con importe planificado positivo y su `Saldo` destino exclusivo en el ciclo (`PLA-009`), sin crear maestro de reparto, borradores de reparto ni entidad independiente de transferencias pendientes:
- Cada movimiento generado nace con los datos conocidos prerrellenados: `Tipo = Transferencia` ordinaria, `Saldo Destino` vinculado a la planificación, `Importe` planificado, `parentPlanningId` de la planificación origen (`MOV-022`) y `Fecha` inicial prevista igual a la `Fecha de inicio` del ciclo actual (`CIC-013`, nunca futura conforme a `MOV-002`); su confirmación como `Activo` exige que la `Fecha` bancaria real pertenezca a ese mismo ciclo (`MOV-021`, `CIC-023`).
- No puede existir más de un movimiento `Pendiente` activo por combinación de ciclo, `Partida` raíz de `Asignación de fondos` y `Saldo` destino. Al volver a `Borrador` y reconfirmar el plan corregido durante el ciclo actual, se generan los `Pendiente`s del plan vigente sin duplicar ni reactivar los `Anulado`s previos.

- [x] Revisado y aprobado por el propietario

## PLA-009 — Exclusividad de destino y atribución automática
Dentro de un mismo ciclo, cada `Partida` raíz de `Asignación de fondos` tiene un `Saldo` destino (`Efectivo`, `Activa` al seleccionarse) exclusivo. Se rechaza de forma íntegra y bloqueante cualquier planificación con destinos duplicados entre partidas de `Asignación de fondos` en el mismo ciclo o con destinos no elegibles. La ejecución real se atribuye automáticamente a esa `Partida` mediante las `Transferencia`s ordinarias en estado `Activo` cuyo `Saldo Destino` coincida con dicho destino en el ciclo (`CIC-016`), sin atribución manual de `Partida` a transferencias (`MOV-003`, `MOV-009`).

- [x] Revisado y aprobado por el propietario

## PLA-010 — Indicadores de planificación y seguimiento
Los indicadores de planificación y seguimiento se calculan en vivo exclusivamente con hechos en estado `Activo` (`MOV-021`), sin anticipar financiación ni reposiciones no ejecutadas:
- **Margen base:** media de nóminas ordinarias (`Ingreso` `Activo` con `Subtipo = Nómina`, `MOV-007`) de los últimos 12 meses respecto al mes consultado —con independencia de la fecha de inicio del seguimiento (`INF-001`), incluyendo la nómina del mes consultado si está disponible y excluyendo `Bonus` y previsiones—, menos el presupuesto base mensual (`PLA-005`). Si faltan meses en la ventana de 12 meses, se calcula la media sobre los meses disponibles indicando explícitamente cobertura `Parcial` (`INF-002`); si no existe información salarial disponible, no se calcula (`No disponible`, `SAL-013`).
- **Margen de ciclo:** nómina ordinaria real (`Ingreso` `Activo` con `Subtipo = Nómina`, `MOV-007`) del ciclo menos el presupuesto del ciclo (`PLA-005`), excluyendo `Bonus`, ingresos extraordinarios y previsiones. Si no existe nómina ordinaria real (`Activo`) registrada en el ciclo, no se calcula (`No disponible`, `SAL-013`), sin tratar la ausencia de nómina como cero.
- **Seguimiento de Comida (`INF-012`):** mantiene los recursos del ciclo (`Saldo` de apertura al inicio del ciclo más entradas reales `Activo`s recibidas en el `Saldo` durante el ciclo) y el saldo disponible (`SAL-008`) derivados exclusivamente de hechos reales `Activo`s; calcula el ritmo real semanal de gasto (`(Gasto neto acumulado / días reales transcurridos) × 7`, `CIC-021`) y añade una previsión lineal de cierre (`Gasto proyectado de cierre = (Gasto neto acumulado / días reales transcurridos) × duración del ciclo` y `Margen proyectado de cierre = Recursos del ciclo − Gasto proyectado de cierre`) basada en la duración del ciclo (`CIC-015`: duración real en ciclos con fin o provisional configurable en el ciclo abierto). Si los días transcurridos son cero, tanto el ritmo semanal como la previsión de cierre se muestran como `No disponible` (`SAL-013`), sin división por cero ni valores ficticios, manteniendo visibles el gasto real acumulado, los recursos del ciclo y el saldo disponible; si el ciclo abierto supera su duración provisional sin fecha de fin conocida, la previsión de cierre es `No disponible` (`SAL-013`), manteniendo visibles el ritmo semanal, el gasto real acumulado, los recursos del ciclo y el saldo disponible. Ofrece una barra de progreso como indicador rápido de consumo frente a los recursos del ciclo y un gráfico de evolución diaria con gasto real acumulado, proyección de gasto acumulado (visualmente diferenciada de la realidad) y límite de recursos del ciclo, sin anticipar movimientos `Pendiente`s ni reposiciones no ejecutadas.

- [x] Revisado y aprobado por el propietario
