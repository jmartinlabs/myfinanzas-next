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
Existe como máximo una única planificación por ciclo (`CIC-012`), dotada de identidad única, estable e inmutable (`parentPlanningId` en origen, `MOV-022`) y estado propio (`PLA-007`). Puede existir además un único borrador anticipado sin ciclo asignado (`PLA-011`). Cada planificación de ciclo define:
- El importe **base mensual** y el importe **esencial mensual** (que dimensiona también el colchón financiero).
- El **importe de ciclo** de las partidas incluidas.
- La posibilidad de inicializar o copiar la planificación a partir de otro ciclo existente, conservando la identidad propia de la nueva planificación.

- [x] Revisado y aprobado por el propietario

## PLA-006 — Gastos previstos, periodos de aplicación, sugerencias P/N y vista anual
Para las `Partida`s `Padre` con previsión agrupada, el modelo único de planificación (`PLA-005`, `CLA-006`) conserva los gastos previstos con un periodo de aplicación definido como rango inclusivo de `Mes financiado` (`CIC-014`) sin solapes para un mismo `Padre`, líneas por `Partida` `Hija` con importe previsto opcional y ajuste manual, sin maestro anual separado ni compromisos de aportación. La planificación anual se obtiene como vista derivada de la planificación por ciclo, y las líneas carecen de estados propios: muestran en vivo **planificado** (previsto), **ejecutado** (hechos reales `Activo`s), **diferencia** (`ejecutado − planificado`; positivo indica excedido y negativo indica margen disponible) y **porcentaje** (`ejecutado / planificado`, o `No disponible` según `SAL-013` si el importe planificado es cero o no está informado), sin almacenar estados ni importes derivados.

Los periodos de aplicación determinan los ciclos cubiertos (enlazados por su `Mes financiado`, sin crear fechas ni ciclos ficticios y sin arrastre automático fuera del rango), la ventana de ejecución del gasto acumulado y el número de periodos restantes `N` (etiquetas de `Mes financiado` restantes del rango incluyendo el ciclo consultado, `N >= 1`).

La sugerencia automática `P/N` aplica exclusivamente a `Partida`s raíz con modalidad `Asignación de fondos` (en `Gasto real` figura `No aplicable` y se mantiene el importe manual de ciclo):
- **Entradas:** `T` es la suma de los importes informados de las líneas incluidas (si alguna línea carece de importe y no ha sido excluida manualmente de forma explícita y trazable, se muestra el subtotal `Parcial` y `T`, `P` y `P/N` quedan `No disponible`); `G` es el gasto neto acumulado elegible (`PLA-003`) dentro de la ventana de ejecución del rango hasta el corte común de apertura (víspera del `Inicio` del ciclo abierto, o fecha del sistema `CIC-021` como corte provisional mientras el ciclo aún no haya comenzado); y `S` es el saldo real firmado (`SAL-008`) del `Saldo` exclusivo asignado (`PLA-009`) al mismo corte común, sin truncar saldos negativos a cero. Si faltan cobertura, exclusividad o datos verificables en `G` o `S`, la sugerencia es `No disponible` (`SAL-013`), nunca cero.
- **Cálculo y límites:** `P = max(0, T − G − S)` y `Sugerencia = P / N`, redondeada al céntimo más próximo (mitad hacia arriba; para `N = 1`, `P` exacto). La sugerencia es una propuesta editable para el importe del ciclo (`PLA-005`), admite ajuste manual sin sobrescritura automática, no modifica las previsiones por desviaciones reales y nunca genera un `Movimiento` por sí sola.

El borrador anticipado no calcula sugerencias `P/N` para el ciclo futuro ni forma parte de la vista anual hasta que su contenido se traslade a la planificación de un ciclo (`PLA-011`).

- [x] Revisado y aprobado por el propietario

## PLA-007 — Ciclo de vida de la planificación, editabilidad y separación de CIC
Toda planificación tiene dos estados: `Borrador` y `Confirmada`.
- **Editabilidad:** solo se puede editar la planificación del **ciclo actual** (mientras permanezca en `Borrador`) y el **borrador anticipado** (`PLA-011`). La planificación de cualquier ciclo **finalizado** (cuya fecha de fin haya transcurrido) queda bloqueada definitivamente en modo solo lectura.
- **Confirmación (`Borrador -> Confirmada`):** solo se permite cuando la planificación corresponde al **ciclo actual** (`CIC-021`, una vez que su fecha de inicio ha comenzado realmente); queda prohibida en ciclos futuros y en ciclos finalizados. Cierra la planificación, bloquea la edición de toda la planificación (partidas, importes y destinos) y genera en una única operación los movimientos `Pendiente`s de `Asignación de fondos` (`PLA-008`). Si un ciclo finaliza con su planificación en `Borrador`, dicha planificación se conserva en `Borrador` bloqueada definitivamente en solo lectura, nunca puede confirmarse ni generar `Pendiente`s de forma retroactiva y no impide validar el ciclo con advertencia explícita (`CIC-003`, `CIC-004`), sin añadir estados nuevos ni reaperturas.
- **Retorno a `Borrador` (`Confirmada -> Borrador`):** solo se permite **durante el ciclo actual** y siempre que **ninguno** de los movimientos generados por esa planificación haya sido confirmado (`Activo`) en ningún momento. Al volver a `Borrador`, se anulan automáticamente (`Pendiente -> Anulado`) todos los movimientos `Pendiente`s generados por ella, conservando su `parentPlanningId` e historial (`MOV-021`, `MOV-022`). Confirmar después un movimiento `Anulado` es imposible (`MOV-013`).
- **Irreversibilidad:** en cuanto se confirma el primer movimiento generado (`Pendiente -> Activo`), o en cuanto finaliza el ciclo, el cierre de la planificación pasa a ser irreversible, incluso si dicho movimiento es anulado posteriormente.
- **Separación de validación y ventana de Movimientos:** la confirmación de la planificación es independiente de la validación del ciclo (`CIC-001`, `CIC-003`) y sus reglas de editabilidad son independientes de `CIC-023` (los `Movimiento`s del ciclo inmediatamente anterior siguen siendo corregibles conforme a `CIC-023`).

- [x] Revisado y aprobado por el propietario

## PLA-008 — Generación asistida de pendientes y control de duplicados
Al confirmar la planificación del ciclo actual (`PLA-007`), se genera automáticamente una `Transferencia` ordinaria (`MOV-009`, `Subtipo` vacío) en estado `Pendiente` (`MOV-021`) por el **importe planificado íntegro del ciclo** —sin descontar automáticamente transferencias previas ya registradas hacia ese destino— por cada `Partida` raíz (`Single` o `Padre`) de modalidad `Asignación de fondos` con importe planificado positivo y su `Saldo` destino exclusivo en el ciclo (`PLA-009`), sin crear maestro de reparto, borradores de reparto ni entidad independiente de transferencias pendientes:
- Cada movimiento generado nace con los datos conocidos prerrellenados: `Tipo = Transferencia` ordinaria, `Saldo Destino` vinculado a la planificación, `Importe` planificado íntegro, `parentPlanningId` de la planificación origen (`MOV-022`) y `Fecha` inicial prevista igual a la `Fecha de inicio` del ciclo actual (`CIC-013`, nunca futura conforme a `MOV-002`); su confirmación como `Activo` exige que la `Fecha` bancaria real pertenezca a ese mismo ciclo (`MOV-021`, `CIC-023`).
- Si antes de confirmar la planificación existen `Transferencia`s ordinarias en estado `Activo` hacia el `Saldo` destino de alguna `Partida` de `Asignación de fondos` dentro del ciclo actual, se muestra una **advertencia no bloqueante** previa a la confirmación, sin impedirla ni reducir automáticamente el importe generado.
- Los `Anticipo`s y sus `Recuperación de anticipo` (`ANT`, `MOV-009`) tienen su propia operativa, son independientes de la financiación presupuestada y ni descuentan importes generados ni computan como ejecución presupuestaria. La ejecución presupuestaria de cada `Partida` de `Asignación de fondos` se calcula en vivo exclusivamente a partir de las `Transferencia`s ordinarias en estado `Activo` (`MOV-009`, `Subtipo` vacío) hacia su `Saldo` destino en el ciclo (`PLA-009`).
- No puede existir más de un movimiento `Pendiente` activo por combinación de ciclo, `Partida` raíz de `Asignación de fondos` y `Saldo` destino. Al volver a `Borrador` y reconfirmar el plan corregido durante el ciclo actual, se generan los `Pendiente`s del plan vigente sin duplicar ni reactivar los `Anulado`s previos.

- [x] Revisado y aprobado por el propietario

## PLA-009 — Exclusividad de destino y atribución automática
Dentro de un mismo ciclo, cada `Partida` raíz de `Asignación de fondos` tiene un `Saldo` destino (`Efectivo`, `Activa` al seleccionarse) exclusivo. Se rechaza de forma íntegra y bloqueante cualquier planificación con destinos duplicados entre partidas de `Asignación de fondos` en el mismo ciclo o con destinos no elegibles. La ejecución real se atribuye automáticamente a esa `Partida` mediante las `Transferencia`s ordinarias en estado `Activo` cuyo `Saldo Destino` coincida con dicho destino en el ciclo (`CIC-016`), sin atribución manual de `Partida` a transferencias (`MOV-003`, `MOV-009`).

- [x] Revisado y aprobado por el propietario

## PLA-010 — Indicadores de planificación y seguimiento
Los indicadores de planificación y seguimiento se calculan en vivo exclusivamente con hechos reales acreditados (`Movimiento`s en estado `Activo` conforme a `MOV-021` e histórico salarial válido de `NOM-007`), sin anticipar financiación, previsiones ni reposiciones no ejecutadas:
- **Margen base:** media mensual de las nóminas ordinarias válidas registradas en `NOM` (`Tipo = Ordinaria`, `NOM-001`, `NOM-002`) dentro de los últimos 12 meses respecto al mes consultado —con independencia del inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-012`) o de que existan ciclos, incluyendo el mes consultado si dispone de nómina válida y excluyendo `Bonus`, previsiones y pagas nuevas sin ingreso asociado (`NOM-009`)—, menos el presupuesto base mensual (`PLA-005`). Cada paga válida aporta su neto histórico propio cuando sea anterior al inicio del seguimiento financiero —o cuando no exista ningún ciclo en el maestro, caso en el que todas las nóminas ordinarias válidas se consideran anteriores al seguimiento y aportan su neto histórico propio sin inventar fecha— sin exigir `Movimiento` asociado (`NOM-007`), o el importe de su `Ingreso` `Activo` asociado (`Subtipo = Nómina`, `MOV-007`, `NOM-008`) cuando sea posterior. Si faltan meses en la ventana de 12 meses, se calcula la media sobre los meses disponibles indicando explícitamente cobertura `Parcial` (`INF-002`); si no existe información salarial válida disponible, no se calcula (`No disponible`, `SAL-013`).
- **Margen de ciclo:** nómina ordinaria real (`Ingreso` `Activo` con `Subtipo = Nómina`, `MOV-007`) del ciclo menos el presupuesto del ciclo (`PLA-005`), excluyendo `Bonus`, ingresos extraordinarios y previsiones. Si no existe nómina ordinaria real (`Activo`) registrada en el ciclo, no se calcula (`No disponible`, `SAL-013`), sin tratar la ausencia de nómina como cero.
- **Seguimiento de Comida (`INF-012`):** mantiene claramente diferenciados los **recursos presupuestarios del ciclo** y el **saldo bancario real** (`SAL-008`), excluyendo el dinero prestado de los recursos presupuestarios:
  - `Recursos del ciclo = (Saldo de apertura al inicio del ciclo (SAL-008) − Anticipos pendientes de recuperar al inicio del ciclo que financiaron ese Saldo) + Financiación ordinaria neta recibida (F) + Reposiciones de fondos cobradas en el Saldo (R_caja) − Gasto neto Reponible del ciclo pagado desde el Saldo (C_n)`, exclusivamente con hechos en estado `Activo` (`MOV-021`).
  - `F` recoge únicamente financiación ordinaria neta; los `Anticipo`s nunca cuentan como financiación presupuestaria ni suman a `Recursos del ciclo` (ni los recibidos en ciclos anteriores y pendientes al inicio, ni los recibidos durante el propio ciclo), aunque sí incrementen el saldo bancario real (`SAL-008`) mientras estén pendientes.
  - Las `Recuperación de anticipo` pagadas en el ciclo **no** reducen `Recursos del ciclo` (el dinero prestado ya quedó excluido al inicio o nunca sumó a recursos), pero **sí** reducen el saldo bancario real (`SAL-008`). El pendiente de anticipos (al inicio del ciclo y en vivo) se obtiene directamente de `ANT` (`ANT-003`, `ANT-005`, `MOV-009`), sin datos nuevos persistidos ni duplicidades.
  - Las `Devolución de gasto` vinculadas a compras propias de Comida reducen el `Gasto neto acumulado` de Comida (`INF-010`) y **no** se suman a `Recursos del ciclo` (sin duplicar devoluciones). El gasto propio de Comida (`J_n`) consume `Recursos del ciclo` y nunca se resta de `Recursos del ciclo`.
  - Los gastos con `Subtipo = Reponible` y las `Reposición de fondos` (`MOV-009`, `INF-011`) no alteran el gasto propio de Comida ni se duplican con devoluciones; su efecto sobre `Recursos del ciclo` es su neto (`R_caja − C_n`).
  - A partir del `Gasto neto acumulado` de Comida (`J_n`), calcula el ritmo real semanal de gasto (`(Gasto neto acumulado / días reales transcurridos) × 7`, `CIC-021`) y la previsión lineal de cierre (`Gasto proyectado de cierre = (Gasto neto acumulado / días reales transcurridos) × duración del ciclo` y `Margen proyectado de cierre = Recursos del ciclo − Gasto proyectado de cierre`) basada en la duración del ciclo (`CIC-015`: duración real en ciclos con fin o provisional configurable en el ciclo abierto). Si los días transcurridos son cero, tanto el ritmo semanal como la previsión de cierre quedan en `No disponible` (`SAL-013`), sin división por cero ni valores ficticios, manteniendo disponibles el gasto real acumulado, los recursos presupuestarios del ciclo, el saldo bancario real (`SAL-008`) y los importes reponibles (`INF-011`); si el ciclo abierto supera su duración provisional sin fecha de fin conocida, la previsión de cierre queda en `No disponible` (`SAL-013`), manteniendo disponibles el ritmo semanal, el gasto real acumulado, los recursos del ciclo y el saldo real. La presentación en pantalla de estos indicadores (barra de progreso, gráfico de evolución diaria y desglose operativo) se define en `INF-012`.

El borrador anticipado no calcula márgenes ni indicadores con sus importes propuestos; solo puede mostrar los del ciclo actual como referencia (`PLA-011`).

### Ejemplo ilustrativo del modelo (440,00 EUR de recursos del ciclo)

*Ejemplo ilustrativo del modelo (no procedente de V1):*
1. `Saldo` de apertura al inicio del ciclo (`SAL-008`): `100,00 EUR`.
2. Financiación ordinaria (`F`, `Transferencia` ordinaria `Activo` recibida): `400,00 EUR`.
3. `Gasto` `Reponible` pagado desde el `Saldo` (`100,00 EUR`) con `Devolución de gasto` vinculada en el mismo `Saldo` (`20,00 EUR`): `C_n = 80,00 EUR`.
4. `Reposición de fondos` `Activo` cobrada en el `Saldo` (`R_caja`): `20,00 EUR`.
5. **Recursos presupuestarios del ciclo:** `100 + 400 + 20 − 80 = 440,00 EUR` (efecto neto de reponibles y reposiciones: `20 − 80 = −60,00 EUR`). Si además se recibiera durante ese mismo ciclo un `Anticipo` pendiente de recuperar, no altera estos `440,00 EUR` de recursos presupuestarios aunque afecte al saldo bancario real (`SAL-008`).
6. **Consumo propio de Comida (`J_n`):** compra `230,00 EUR` menos devolución de Comida `10,00 EUR` = `220,00 EUR` (la devolución reduce `J_n` y no se suma a `Recursos`).
7. **Proyección (día 15 de 30):** ritmo semanal `(220 / 15) × 7 = 102,67 EUR/sem`; gasto proyectado de cierre `(220 / 15) × 30 = 440,00 EUR`; margen proyectado `440,00 − 440,00 = 0,00 EUR`. Saldo bancario real al corte (`SAL-008`): `100 + 400 − 100 + 20 + 20 − 230 + 10 = 220,00 EUR`.

### Ejemplo ilustrativo con anticipo entre ciclos (`400,00 EUR` de recursos frente a saldo bancario real)

*Ejemplo ilustrativo del modelo (no procedente de V1):*
1. En el ciclo anterior, el `Saldo` de Comida recibió un `Anticipo` de `100,00 EUR` que llega pendiente al inicio del ciclo nuevo.
2. Al inicio del ciclo nuevo: `Saldo` de apertura `100,00 EUR` (procedente del anticipo), anticipo pendiente al inicio `100,00 EUR` (`ANT-005`), financiación ordinaria `F = 400,00 EUR` y `Recuperación de anticipo` pagada en el ciclo de `100,00 EUR` (sin gastos ni reposiciones reponibles).
3. **Recursos presupuestarios del ciclo:** `(100,00 − 100,00) + 400,00 = 400,00 EUR` (el anticipo de `100,00 EUR` se excluye al inicio y su recuperación posterior no reduce los recursos).
4. **Saldo bancario real (`SAL-008`):** `100,00 EUR` al inicio del ciclo, `500,00 EUR` tras recibir los `400,00 EUR` de financiación ordinaria, y `400,00 EUR` tras pagar la `Recuperación de anticipo` de `100,00 EUR`.

- [x] Revisado y aprobado por el propietario

## PLA-011 — Borrador anticipado de planificación
Existe como máximo un borrador anticipado de planificación, sin ciclo asignado, cuya finalidad es preparar cambios presupuestarios en cuanto se conocen —nuevas suscripciones, cambios de cuotas, ajustes de importes— sin esperar a la apertura del ciclo siguiente. Contiene la misma información de contenido que una planificación de ciclo (`PLA-005`), incluidas partidas, importes, periodos y destinos propuestos, y puede inicializarse copiando la planificación del ciclo actual cuando exista. Puede editarse y descartarse manualmente; no puede confirmarse ni generar movimientos `Pendiente`. Usa el ciclo actual como referencia informativa, cuando exista, y puede reutilizar sus indicadores y datos salariales disponibles, pero no simula ciclos futuros, nóminas, saldos de apertura ni sugerencias `P/N` futuras; tampoco recalcula márgenes ni indicadores con sus importes propuestos. Al crear un ciclo, si existe un borrador anticipado, se ofrecen dos opciones: utilizarlo, trasladando su contenido a la planificación en `Borrador` del nuevo ciclo y eliminando el borrador anticipado, o empezar de cero, eliminando el borrador anticipado e iniciando una planificación vacía. Al trasladarlo, se aplican los cálculos ordinarios de planificación del nuevo ciclo (`PLA-005`..`PLA-009`) sin sobrescribir los importes introducidos manualmente. La creación del ciclo y la resolución del borrador son atómicas: si la apertura se cancela o falla, no se crea el ciclo y el borrador se conserva. No se mantiene histórico de borradores anticipados ni un sistema de plantillas.

- [x] Revisado y aprobado por el propietario
