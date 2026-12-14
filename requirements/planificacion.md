# Planificación (`PLA`)

Requisitos funcionales y reglas vigentes del dominio de Planificación, presupuestos, financiación y del maestro de `Partida`s (modelo **D′**).

---

## PLA-001 — Atributos propios de Partida, independencia y modelo D′
Cada `Partida` dispone de identidad única, estable e inmutable, `Nombre` obligatorio editable y `Estado` (`Activa` o `Inactiva`), sin vínculo jerárquico con `Subcategoría` ni con `Categoría`. La `Partida` es independiente de la clasificación y su imputación en Movimientos es opcional y exclusivamente aplicable en `Gasto` (`GAS-001`). Fija la semántica general del modelo **D′** como maestro único de `Partida`s con tres comportamientos posibles, cuya relación `Padre`–`Hija` se gestiona en `PLA`:
- `Single`: recibe financiación y admite consumo directo.
- `Padre`: recibe financiación y agrega el consumo de sus hijas, sin consumo directo.
- `Hija`: consume los recursos de su `Padre` mediante los gastos imputados, sin financiación directa.

Las reglas de vinculación con Deudas se definen en el dominio de Deudas (`DEU`).

- [x] Revisado y aprobado por el propietario

## PLA-002 — Identidad estable, ciclo de vida y cambio de significado de Partida
Toda `Partida` posee una identidad única, estable e inmutable que nunca se reutiliza; su `Nombre` es editable, obligatorio y no actúa como clave identificativa (`PLA-001`). Las `Partida`s nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`) y reactivación (`Activa`):
- La desactivación se bloquea si existen `Partida`s `Hija` activas o dependencias activas en otros dominios que quedarían inoperables.
- Una `Partida` inactiva permanece consultable en el histórico y en los informes correspondientes al uso existente, pero queda excluida de nuevas selecciones y de nuevas relaciones `Padre`–`Hija`.
- La creación o reactivación bajo un `Padre` inactivo queda bloqueada, y reactivar un `Padre` nunca reactiva automáticamente a sus hijas.
- Cuando cambia el significado económico de una `Partida`, se crea una nueva `Partida` y se desactiva la anterior cuando proceda.

- [x] Revisado y aprobado por el propietario

## PLA-003 — Rechazo íntegro de operaciones inválidas sobre Partidas
Se rechaza de forma íntegra y sin efectos parciales cualquier operación sobre el maestro de `Partida`s con datos estructuralmente inválidos o incompletos, incluyendo nombres vacíos, padres inexistentes o inactivos, o valores ajenos a los dominios vigentes. Los nombres duplicados advierten sin bloquear.

- [x] Revisado y aprobado por el propietario

## PLA-004 — Consumo neto por Partida en ciclo real de ejecución
Planificación (`PLA`) es la única fuente normativa del consumo por `Partida` y desarrolla las reglas operativas de planificación, financiación y consumo sobre el maestro único de `Partida`s (`PLA-001`), sin duplicarlo. El consumo se calcula siempre en vivo a partir de los hechos en estado `Activo` (`MOV-013`), nunca se introduce manualmente y no se contabiliza dos veces.

El consumo de cada `Partida` reutiliza la regla de gasto neto definida en `GAS` (`GAS-002`) —sin duplicar su fórmula—, aplicándola sobre la `Partida` imputada (o agregando sus `Partida`s `Hija` cuando la `Partida` es `Padre`, conforme a `PLA-001`), respetando el perímetro de la `Cuenta` y la fecha civil real de ejecución de cada hecho en su ciclo (`CIC-017`) y admitiendo valores netos negativos:
- Los `Gasto`s en estado `Activo` imputados a la `Partida` (incluidas las amortizaciones extraordinarias de deuda cuando lleven `Partida`, conforme a `GAS-001` y `DEU-006`) computan en su ciclo real.
- Las operaciones derivadas que participan en el gasto neto (`Devolución de gasto`, `Recuperación de gasto compartido` y `Reembolso a participante` en estado `Activo`, `GAS-002`, `GAS-003`, `GAS-CMP-003`, `GAS-CMP-006`) derivan automáticamente la `Partida` del `Gasto` original a través de su relación funcional de origen (`MOV-014`), cuando exista, sin duplicar el dato de `Partida`, sin modificar el `Gasto` original y sin generar financiación nueva.
- Las `Reposición de fondos` (`GAS-004`) y los `Anticipo`s y sus `Recuperación de anticipo` (`TRA-ANT-001`, `TRA-ANT-002`) no afectan al consumo presupuestario de ninguna `Partida`.

- [x] Revisado y aprobado por el propietario

## PLA-005 — Modalidades operativas de ejecución
Toda `Partida` ejecutable responde exclusivamente a una de estas dos modalidades operativas:
- `Gasto real`: presupuesto de consumo directo (o agregado desde sus `Partida`s `Hija` en el modelo D′ de `PLA-001`).
- `Asignación de fondos` (sustituye a la anterior `Aportación a saldo`): provisión planificada hacia una `Cuenta` ordinaria de `Efectivo` (`CUE-003`).

Queda eliminada la modalidad `No aplica` como opción operativa.

- [x] Revisado y aprobado por el propietario

## PLA-006 — Planificación de ciclo e identidad estable
Existe como máximo una única planificación por ciclo (`CIC-013`), dotada de identidad única, estable e inmutable (referenciada funcionalmente como origen de los movimientos generados, `MOV-014`) y estado propio (`PLA-008`). Puede existir además un único borrador anticipado sin ciclo asignado (`PLA-013`). Cada planificación de ciclo define:
- El importe **base mensual** y el importe **esencial mensual** (que dimensiona también el colchón financiero).
- El **importe de ciclo** de las partidas incluidas.
- La posibilidad de inicializar o copiar la planificación a partir de otro ciclo existente, conservando la identidad propia de la nueva planificación.

- [x] Revisado y aprobado por el propietario

## PLA-007 — Gastos previstos, periodos de aplicación, sugerencias P/N y vista anual
Para las `Partida`s `Padre` con previsión agrupada, el modelo único de planificación (`PLA-006`, `PLA-001`) conserva los gastos previstos con un periodo de aplicación definido como rango inclusivo de `Mes financiado` (`CIC-015`) sin solapes para un mismo `Padre`, líneas por `Partida` `Hija` con importe previsto opcional y ajuste manual, sin maestro anual separado ni compromisos de aportación. La planificación anual se obtiene como vista derivada de la planificación por ciclo y muestra las previsiones conocidas de periodos futuros, distinguiendo explícitamente los meses sin ciclo y sin convertir ninguna ausencia en cero (`CUE-010`, `INF-001`). Las líneas carecen de estados propios: muestran en vivo **planificado** (previsto), **ejecutado** (hechos reales `Activo`s), **diferencia** (`ejecutado − planificado`; positivo indica excedido y negativo indica margen disponible) y **porcentaje** (`ejecutado / planificado`, o `No disponible` según `CUE-010` si el importe planificado es cero o no está informado), sin almacenar estados ni importes derivados.

Los periodos de aplicación determinan los ciclos cubiertos (enlazados por su `Mes financiado`, sin crear fechas ni ciclos ficticios y sin arrastre automático fuera del rango), la ventana de ejecución del gasto acumulado y el número de periodos restantes `N` (etiquetas de `Mes financiado` restantes del rango incluyendo el ciclo consultado, `N >= 1`).

La sugerencia automática `P/N` aplica exclusivamente a `Partida`s raíz con modalidad `Asignación de fondos` (en `Gasto real` figura `No aplicable` y se mantiene el importe manual de ciclo):
- **Entradas:** `T` es la suma de los importes informados de las líneas incluidas (si alguna línea carece de importe y no ha sido excluida manualmente de forma explícita y trazable, se muestra el subtotal `Parcial` y `T`, `P` y `P/N` quedan `No disponible`); `G` es el gasto neto acumulado elegible (`PLA-004`) dentro de la ventana de ejecución del rango hasta el corte común de apertura (víspera de la `Fecha de inicio` del ciclo consultado); y `S` es el saldo real firmado (`CUE-006`) de la `Cuenta` exclusiva asignada (`PLA-010`) al mismo corte común, sin truncar saldos negativos a cero. Si faltan cobertura, exclusividad o datos verificables en `G` o `S`, la sugerencia es `No disponible` (`CUE-010`), nunca cero.
- **Cálculo y límites:** `P = max(0, T − G − S)` y `Sugerencia = P / N`, redondeada al céntimo más próximo (mitad hacia arriba; para `N = 1`, `P` exacto). La sugerencia es una propuesta editable para el importe del ciclo (`PLA-006`), admite ajuste manual sin sobrescritura automática, no modifica las previsiones por desviaciones reales y nunca genera un `Movimiento` por sí sola.

No existe cálculo provisional de sugerencias `P/N` para un ciclo que aún no haya comenzado. El borrador anticipado no calcula sugerencias `P/N` futuras ni forma parte de la vista anual hasta que su contenido se incorpore a la planificación de un ciclo (`PLA-013`).

- [x] Revisado y aprobado por el propietario

## PLA-008 — Ciclo de vida de la planificación, editabilidad y separación de CIC
Toda planificación tiene dos estados: `Borrador` y `Confirmada`.
- **Editabilidad:** solo se puede editar la planificación del **ciclo abierto** (mientras permanezca en `Borrador`) y el **borrador anticipado** (`PLA-013`). El bloqueo definitivo de la planificación de un ciclo depende de su **cierre efectivo** (`CIC-001`, `CIC-006`), no de una fecha prevista: una vez cerrado el ciclo, su planificación queda bloqueada definitivamente en modo solo lectura.
- **Confirmación (`Borrador -> Confirmada`):** solo se permite mientras la planificación corresponda al **ciclo abierto**; queda prohibida en ciclos cerrados. Cierra la planificación, bloquea la edición de toda la planificación (partidas, importes y destinos) y genera en una única operación los movimientos `Pendiente`s de `Asignación de fondos` (`PLA-009`). Un ciclo puede cerrarse con su planificación en `Borrador` mediante advertencia explícita (`CIC-003`, `CIC-004`); en ese caso, dicha planificación se conserva en `Borrador` bloqueada definitivamente en solo lectura, nunca puede confirmarse ni generar `Pendiente`s de forma retroactiva, sin añadir estados nuevos ni reaperturas.
- **Retorno a `Borrador` (`Confirmada -> Borrador`):** solo se permite **mientras el ciclo permanezca abierto** y siempre que **ninguno** de los movimientos generados por esa planificación haya sido confirmado (`Activo`) en ningún momento. Al volver a `Borrador`, se anulan automáticamente (`Pendiente -> Anulado`) todos los movimientos `Pendiente`s generados por ella, conservando su relación funcional de origen e historial (`MOV-013`, `MOV-014`). Confirmar después un movimiento `Anulado` es imposible (`MOV-008`, `MOV-013`).
- **Irreversibilidad:** en cuanto se confirma el primer movimiento generado (`Pendiente -> Activo`), o en cuanto se completa el cierre efectivo del ciclo, el cierre de la planificación pasa a ser irreversible, incluso si dicho movimiento es anulado posteriormente.
- **Separación de validación y ventana de Movimientos:** la confirmación de la planificación es independiente de la validación y cierre del ciclo (`CIC-001`, `CIC-003`) y sus reglas de editabilidad son independientes de la ventana de modificación de Movimientos (`CIC-022`: los `Movimiento`s del ciclo inmediatamente anterior siguen siendo corregibles conforme a `CIC-022`).

- [x] Revisado y aprobado por el propietario

## PLA-009 — Generación asistida de pendientes y control de duplicados
Al confirmar la planificación del ciclo abierto (`PLA-008`), se genera automáticamente una `Transferencia` ordinaria (`TRA-001`, `Subtipo` vacío) en estado `Pendiente` (`MOV-013`) por el **importe planificado íntegro del ciclo** —sin descontar automáticamente transferencias previas ya registradas hacia ese destino— por cada `Partida` raíz (`Single` o `Padre`) de modalidad `Asignación de fondos` con importe planificado positivo y su `Cuenta` destino exclusiva en el ciclo (`PLA-010`), sin crear maestro de reparto, borradores de reparto ni entidad independiente de transferencias pendientes:
- Cada movimiento generado nace con los datos conocidos prerrellenados: `Tipo = Transferencia` ordinaria, `Cuenta Destino` vinculada a la planificación, `Importe` planificado íntegro, relación funcional de origen con la planificación (`MOV-014`) y `Fecha` inicial prevista igual a la `Fecha de inicio` del ciclo abierto (`CIC-014`, nunca futura conforme a `MOV-002`); su confirmación como `Activo` exige que la `Fecha` bancaria real pertenezca a ese mismo ciclo (`MOV-013`, `CIC-022`).
- Si antes de confirmar la planificación existen `Transferencia`s ordinarias en estado `Activo` hacia la `Cuenta` destino de alguna `Partida` de `Asignación de fondos` dentro del ciclo abierto, se muestra una **advertencia no bloqueante** previa a la confirmación, sin impedirla ni reducir automáticamente el importe generado.
- Los `Anticipo`s y sus `Recuperación de anticipo` (`TRA-ANT-001`, `TRA-ANT-002`) tienen su propia operativa, son independientes de la financiación presupuestada y ni descuentan importes generados ni computan como ejecución presupuestaria. La ejecución presupuestaria de cada `Partida` de `Asignación de fondos` se calcula en vivo exclusivamente a partir de las `Transferencia`s ordinarias en estado `Activo` (`TRA-001`, `Subtipo` vacío) hacia su `Cuenta` destino en el ciclo (`PLA-010`).
- No puede existir más de un movimiento `Pendiente` activo por combinación de ciclo, `Partida` raíz de `Asignación de fondos` y `Cuenta` destino. Al volver a `Borrador` y reconfirmar el plan corregido mientras el ciclo permanezca abierto, se generan los `Pendiente`s del plan vigente sin duplicar ni reactivar los `Anulado`s previos.

- [x] Revisado y aprobado por el propietario

## PLA-010 — Exclusividad de destino y atribución automática
Dentro de un mismo ciclo, cada `Partida` raíz de `Asignación de fondos` tiene una `Cuenta` destino (`Efectivo`, `Activa` al seleccionarse) exclusiva. Se rechaza de forma íntegra y bloqueante cualquier planificación con destinos duplicados entre partidas de `Asignación de fondos` en el mismo ciclo o con destinos no elegibles. La ejecución real se atribuye automáticamente a esa `Partida` mediante las `Transferencia`s ordinarias en estado `Activo` cuya `Cuenta Destino` coincida con dicho destino en el ciclo (`CIC-017`), sin atribución manual de `Partida` a transferencias (`MOV-003`, `TRA-001`).

- [x] Revisado y aprobado por el propietario

## PLA-011 — Indicadores de márgenes de planificación
Los indicadores de márgenes de planificación se calculan en vivo exclusivamente con hechos reales acreditados (`Movimiento`s en estado `Activo` conforme a `MOV-013` y magnitudes salariales válidas consumidas desde `NOM`, `NOM-006`, `NOM-007`), sin anticipar financiación ni previsiones y sin duplicar las reglas de `NOM`:
- **Margen base:** media mensual de las nóminas ordinarias válidas registradas en `NOM` (`Tipo = Ordinaria`, `NOM-001`, `NOM-002`) dentro de los últimos 12 meses respecto al mes consultado —con independencia del inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-013`) o de que existan ciclos, incluyendo el mes consultado si dispone de nómina válida y excluyendo `Bonus`, previsiones y pagas nuevas sin ingreso activo asociado (`NOM-007`)—, menos el presupuesto base mensual (`PLA-006`). Cada paga válida aporta el neto resuelto por `NOM` (su neto histórico propio cuando sea anterior al inicio del seguimiento financiero o cuando no exista ningún ciclo en el maestro, `NOM-006`, o el importe de su `Ingreso` `Activo` asociado con `Subtipo = Nómina`, `NOM-005`, `NOM-007`, `ING-001`, cuando sea posterior). Si faltan meses en la ventana de 12 meses, se calcula la media sobre los meses disponibles indicando explícitamente cobertura `Parcial` (`INF-001`); si no existe información salarial válida disponible, no se calcula (`No disponible`, `CUE-010`).
- **Margen de ciclo:** nómina ordinaria real (`Ingreso` `Activo` con `Subtipo = Nómina`, `ING-001`) del ciclo menos el presupuesto del ciclo (`PLA-006`), excluyendo `Bonus`, ingresos extraordinarios y previsiones. Si no existe nómina ordinaria real (`Activo`) registrada en el ciclo, no se calcula (`No disponible`, `CUE-010`), sin tratar la ausencia de nómina como cero.

Las amortizaciones extraordinarias de deuda (`DEU-006`) no alteran estas fórmulas de margen. El borrador anticipado no calcula márgenes ni indicadores con sus importes propuestos; solo puede mostrar los del ciclo actual como referencia (`PLA-013`).

- [x] Revisado y aprobado por el propietario

## PLA-012 — Seguimiento presupuestario de Comida
`PLA` gobierna los indicadores presupuestarios del seguimiento de Comida sobre una `Cuenta` ordinaria de `Efectivo` (`CUE-001`, `CUE-003`), sin maestro independiente de Comida, calculados en vivo exclusivamente con hechos en estado `Activo` (`MOV-013`), sin anticipar financiación, previsiones ni reposiciones no ejecutadas. Mantiene claramente diferenciados los **recursos presupuestarios del ciclo** y el **saldo bancario real** (`CUE-006`), excluyendo el dinero prestado de los recursos presupuestarios:
- `Recursos del ciclo = (Saldo de apertura al inicio del ciclo (CUE-006) − Anticipos pendientes de recuperar al inicio del ciclo que financiaron esa Cuenta (TRA-ANT-003)) + Financiación ordinaria neta recibida (F) + Reposiciones de fondos cobradas en la Cuenta durante el ciclo (R_caja) − Gasto neto de los gastos con Subtipo = A reponer pagados desde la Cuenta en el ciclo (C_n)`, exclusivamente con hechos en estado `Activo` (`MOV-013`).
- `F` recoge únicamente financiación ordinaria neta (`TRA-001`); los `Anticipo`s (`TRA-ANT-001`) nunca cuentan como financiación presupuestaria ni suman a `Recursos del ciclo` (ni los recibidos en ciclos anteriores y pendientes al inicio, ni los recibidos durante el propio ciclo), aunque sí incrementen el saldo bancario real (`CUE-006`) mientras estén pendientes.
- Las `Recuperación de anticipo` (`TRA-ANT-002`) pagadas en el ciclo **no** reducen `Recursos del ciclo` (el dinero prestado ya quedó excluido al inicio o nunca sumó a recursos), pero **sí** reducen el saldo bancario real (`CUE-006`). El pendiente de anticipos (al inicio del ciclo y en vivo) se obtiene directamente de `TRA-ANT` (`TRA-ANT-003`), sin datos nuevos persistidos ni duplicidades.
- Las magnitudes de consumo propio de Comida (`J_n`) y de gasto neto de gastos `A reponer` pagados desde la `Cuenta` (`C_n`) se definen como cortes sobre la fórmula única de gasto neto de `GAS` (`GAS-002`) respetando el perímetro de la `Cuenta` y el ciclo real (`CIC-017`), sin definir una segunda regla de neteo: las `Devolución de gasto` (`GAS-003`) vinculadas a compras propias de Comida ya reducen `J_n` conforme a `GAS-002` y **no** se suman a `Recursos del ciclo` (sin duplicar devoluciones), y `J_n` consume `Recursos del ciclo` sin restarse de su fórmula.
- Los gastos con `Subtipo = A reponer` y las `Reposición de fondos` (`GAS-004`, `INF-006`) no alteran el gasto propio de Comida (`J_n`) ni se duplican con devoluciones; su efecto sobre `Recursos del ciclo` es su neto de caja (`R_caja − C_n`), distinguiendo explícitamente las `Reposición de fondos` cobradas en la `Cuenta` durante el ciclo (`R_caja`) de las vinculadas a gastos `A reponer` originados en ese ciclo (`GAS-004`, `INF-006`).
- A partir del gasto neto acumulado de Comida (`J_n`), calcula el ritmo real semanal de gasto (`(J_n / días reales transcurridos) × 7`, `CIC-020`) y la previsión lineal de cierre (`Gasto proyectado de cierre = (J_n / días reales transcurridos) × duración del ciclo` y `Margen proyectado de cierre = Recursos del ciclo − Gasto proyectado de cierre`) basada en la duración del ciclo (`CIC-016`: duración real en ciclos cerrados o provisional configurable en el ciclo abierto). Si los días transcurridos son cero, tanto el ritmo semanal como la previsión de cierre quedan en `No disponible` (`CUE-010`), sin división por cero ni valores ficticios, manteniendo disponibles el gasto real acumulado, los recursos presupuestarios del ciclo, el saldo bancario real (`CUE-006`) y los importes `A reponer` (`GAS-004`, `INF-006`); si el ciclo abierto supera su duración provisional sin fecha de fin conocida, la previsión de cierre queda en `No disponible` (`CUE-010`), manteniendo disponibles el ritmo semanal, el gasto real acumulado, los recursos del ciclo y el saldo real.

`INF` consume y presenta estos indicadores sin duplicar sus fórmulas (`INF-007`).

### Ejemplo ilustrativo del modelo (440,00 EUR de recursos del ciclo)

*Ejemplo ilustrativo del modelo (valores sintéticos):*
1. Saldo de apertura al inicio del ciclo (`CUE-006`): `100,00 EUR`.
2. Financiación ordinaria (`F`, `Transferencia` ordinaria `Activo` recibida): `400,00 EUR`.
3. `Gasto` `A reponer` pagado desde la `Cuenta` (`100,00 EUR`) con `Devolución de gasto` vinculada en la misma `Cuenta` (`20,00 EUR`): `C_n = 80,00 EUR`.
4. `Reposición de fondos` `Activo` cobrada en la `Cuenta` (`R_caja`): `20,00 EUR`.
5. **Recursos presupuestarios del ciclo:** `100 + 400 + 20 − 80 = 440,00 EUR` (efecto neto de `A reponer` y reposiciones: `20 − 80 = −60,00 EUR`). Si además se recibiera durante ese mismo ciclo un `Anticipo` pendiente de recuperar, no altera estos `440,00 EUR` de recursos presupuestarios aunque afecte al saldo bancario real (`CUE-006`).
6. **Consumo propio de Comida (`J_n`):** compra `230,00 EUR` menos devolución de Comida `10,00 EUR` = `220,00 EUR` (la devolución reduce `J_n` y no se suma a `Recursos`).
7. **Proyección (día 15 de 30):** ritmo semanal `(220 / 15) × 7 = 102,67 EUR/sem`; gasto proyectado de cierre `(220 / 15) × 30 = 440,00 EUR`; margen proyectado `440,00 − 440,00 = 0,00 EUR`. Saldo bancario real al corte (`CUE-006`): `100 + 400 − 100 + 20 + 20 − 230 + 10 = 220,00 EUR`.

### Ejemplo ilustrativo con anticipo entre ciclos (`400,00 EUR` de recursos frente a saldo bancario real)

*Ejemplo ilustrativo del modelo (valores sintéticos):*
1. En el ciclo anterior, la `Cuenta` de Comida recibió un `Anticipo` de `100,00 EUR` que llega pendiente al inicio del ciclo nuevo.
2. Al inicio del ciclo nuevo: saldo de apertura `100,00 EUR` (procedente del anticipo), anticipo pendiente al inicio `100,00 EUR` (`TRA-ANT-003`), financiación ordinaria `F = 400,00 EUR` y `Recuperación de anticipo` pagada en el ciclo de `100,00 EUR` (sin gastos `A reponer` ni reposiciones).
3. **Recursos presupuestarios del ciclo:** `(100,00 − 100,00) + 400,00 = 400,00 EUR` (el anticipo de `100,00 EUR` se excluye al inicio y su recuperación posterior no reduce los recursos).
4. **Saldo bancario real (`CUE-006`):** `100,00 EUR` al inicio del ciclo, `500,00 EUR` tras recibir los `400,00 EUR` de financiación ordinaria, y `400,00 EUR` tras pagar la `Recuperación de anticipo` de `100,00 EUR`.

- [x] Revisado y aprobado por el propietario

## PLA-013 — Borrador anticipado de planificación
Existe como máximo un borrador anticipado de planificación, sin ciclo asignado, cuya finalidad es preparar cambios presupuestarios en cuanto se conocen —nuevas suscripciones, cambios de cuotas, ajustes de importes— sin esperar a la apertura del ciclo siguiente. Contiene la misma información de contenido que una planificación de ciclo (`PLA-006`), incluidas partidas, importes, periodos y destinos propuestos, y puede inicializarse copiando la planificación del ciclo actual cuando exista. Puede editarse y descartarse manualmente; no puede confirmarse ni generar movimientos `Pendiente`. Usa el ciclo actual como referencia informativa, cuando exista, y puede reutilizar sus indicadores y datos salariales disponibles, pero no simula ciclos futuros, nóminas, saldos de apertura ni sugerencias `P/N` futuras; tampoco recalcula márgenes ni indicadores con sus importes propuestos y queda excluido de la vista anual hasta que su contenido se incorpore a la planificación de un ciclo (`PLA-007`).

Al abrir un ciclo —ya sea al crear el primer ciclo o dentro de la operación atómica de cierre y apertura de `CIC` (`CIC-001`, `CIC-013`, `CIC-014`)—, si existe un borrador anticipado, se ofrecen dos opciones: utilizarlo, trasladando su contenido a la planificación en `Borrador` del nuevo ciclo y eliminando el borrador anticipado, o empezar de cero, eliminando el borrador anticipado e iniciando una planificación vacía. Al trasladarlo, se aplican los cálculos ordinarios de planificación del nuevo ciclo (`PLA-006`..`PLA-010`) sin sobrescribir los importes introducidos manualmente. La operación de cierre y apertura (o creación del primer ciclo) y la resolución del borrador son atómicas: si la operación se cancela o falla, no se crea el ciclo y el borrador anticipado se conserva intacto. No se mantiene histórico de borradores anticipados ni un sistema de plantillas.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `CLA-007` | Separación de planificación y cálculo del consumo | Absorbido por la fuente única del consumo por `Partida` durante la consolidación normativa (#38). | `PLA-004` |
