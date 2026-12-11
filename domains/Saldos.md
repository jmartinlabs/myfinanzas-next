# Dominio: Saldos

**Estado:** Profundización ola 1 (bloque 2), unidad 1.2 (gestión, naturaleza, apertura y ciclo de vida).
**Requisitos cubiertos:** `SAL-001`..`SAL-004`, `SAL-006`, `SAL-009`..`SAL-013`.
**Fuera de alcance:** `SAL-007`, `SAL-008` (cálculos de posición actual y a fecha, planificados para la unidad 2.4); `SAL-014` (valoraciones por activo de inversión y capital anterior, dominio **Inversiones**, unidad 5.5); `SAL-005` (retirado).

## Propósito

Modelar y gestionar las cuentas, depósitos, carteras de inversión y la contraparte exterior del producto con identidad estable, naturaleza diferenciada, posición de apertura y ciclo de vida sin borrado, asegurando la distinción explícita entre ausencia de información, no disponibilidad, no aplicabilidad y cero real.

## Entidades y conceptos del dominio

- **Saldo:** entidad con identidad única, estable e inmutable. En saldos ordinarios incluye nombre editable no vacío (no actúa como clave), naturaleza, estado y atributos de control. Las deudas no son Saldos.
- **Naturaleza del Saldo:** clasificación diferenciada según el control de su posición:
  - `Efectivo`: posición controlada mediante Movimientos.
  - `Cartera de inversión`: posición agregada controlada mediante valoraciones manuales fechadas por combinación `Cartera` + `Referencia` (en **Inversiones**, unidad 5.5).
  - `Exterior`: contraparte propia del sistema fuera del perímetro financiero, sin saldo calculable ni gestión por el usuario.
- **Atributos de control y clasificación (saldos ordinarios):** `Estado` (`Activa` o `Inactiva`), tres indicadores booleanos independientes (`Liquidez`, `Bolsa` y `Permite salida a Exterior`) y `Finalidad` opcional (`Ahorro`, `Gastos planificados` o `Inversión`, admitida solo en `Efectivo`).
- **Apertura:** `Saldo apertura` y `Fecha apertura`; la fecha es obligatoria cuando se informa saldo de apertura. Representan la posición inicial inmediatamente anterior al inicio de dicha fecha, sin generar movimientos ficticios y preservando la ausencia sin rellenos automáticos.

## Responsabilidades

- Mantener el catálogo de saldos ordinarios con identidad estable e inmutable, admitiendo altas y modificaciones ordinarias sin usar el nombre como clave.
- Preservar la existencia exclusiva de la contraparte `Exterior` fuera del perímetro financiero y de la gestión del usuario.
- Garantizar la independencia de los atributos de control y la aplicabilidad de `Finalidad` según la naturaleza del Saldo.
- Gestionar los datos de apertura conservando la distinción explícita entre `Sin informar`, `No aplicable`, `No disponible` y cero real, así como la exactitud monetaria al céntimo y el rechazo íntegro de datos inválidos.
- Proteger la inmutabilidad de la naturaleza una vez el Saldo registra operaciones vinculadas y conservar la validez histórica de los hechos ante modificaciones ordinarias.
- Preservar los movimientos registrados con fecha anterior a `Fecha apertura` sin recortarlos ni presentar posiciones previas a dicha fecha.
- Gestionar el ciclo de vida sin borrado físico mediante desactivación (`Inactiva`) y reactivación (`Activa`), resolviendo dependencias activas previas y notificando efectos sobre ciclos validados.

## Capacidades

| ID | Capacidad | Descripción breve | Requisitos |
| --- | --- | --- | --- |
| `Balances.Manage` | Gestionar saldos ordinarios | Alta y modificación de nombre, naturaleza inicial, atributos de control y datos de apertura; exclusión de `Exterior`; inmutabilidad de naturaleza con uso; exactitud monetaria, rechazo íntegro de datos inválidos y preservación de ausencia frente a cero. | `SAL-001`, `SAL-002`, `SAL-003`, `SAL-004`, `SAL-006`, `SAL-010`, `SAL-012`, `SAL-013` |
| `Balances.SetStatus` | Gestionar estado del saldo | Paso a `Inactiva` sin borrado físico tras resolver dependencias activas y emitir aviso cancelable si procede, y retorno a `Activa` conservando identidad, apertura, historial y relaciones. | `SAL-011` |
| `Balances.CurrentPosition` *(planificada, unidad 2.4)* | Posición actual del saldo | Posición actual de saldos `Efectivo`; para `Cartera de inversión` consume `Investments.PortfolioPositionAtDate` sin volver a sumar valoraciones. Prevista para la unidad 2.4 (`SAL-007` fuera de alcance en esta unidad). | `SAL-006`, `SAL-013` *(+ `SAL-007` en 2.4)* |
| `Balances.PositionAtDate` *(planificada, unidad 2.4)* | Posición a fecha de corte | Posición a fecha de saldos `Efectivo`, respetando la frontera de `Fecha apertura` y la ausencia histórica; para `Cartera de inversión` consume `Investments.PortfolioPositionAtDate`. Prevista para la unidad 2.4 (`SAL-008` fuera de alcance en esta unidad). | `SAL-009`, `SAL-013` *(+ `SAL-008` en 2.4)* |

## Propiedad de cálculos

Saldos es el propietario funcional de la posición de los saldos de naturaleza `Efectivo`:

- **Posición actual de `Efectivo`** (`Balances.CurrentPosition`, unidad 2.4; `SAL-007` fuera de alcance en esta unidad).
- **Posición a fecha de corte de `Efectivo`** (`Balances.PositionAtDate`, unidad 2.4; `SAL-008` fuera de alcance en esta unidad, sujeta a la frontera histórica de `SAL-009`).

La posición de una `Cartera de inversión` —suma de valoraciones, presencia de activos y completitud `Parcial`/`No disponible`— pertenece a **Inversiones** (`Investments.PortfolioPositionAtDate`, `SAL-007`/`SAL-008` en su parte de cartera y `SAL-014`, unidad 5.5). Saldos la consume para mostrar la posición del saldo y **no vuelve a sumar valoraciones ni duplica la regla de completitud**.

No pertenecen a este dominio:

- Las valoraciones manuales por activo (`Cartera` + `Referencia`), el capital neto aportado anterior, la presencia de activos de inversión y la posición agregada de cartera, que pertenecen a **Inversiones** (`SAL-007`/`SAL-008` en su parte de cartera, `SAL-014`, `Investments.PortfolioPositionAtDate`, unidad 5.5).
- La asignación de ciclos por fecha civil y la frontera de seguimiento financiero, que pertenecen a **Ciclos** (`Cycles.ResolveCycle`, `CIC-012`, `CIC-016`).
- La advertencia y el marcado de ciclos validados afectados por modificaciones con efecto financiero, que pertenecen a **Validación** (`CIC-007`..`CIC-010`, ola 5).

## Relaciones con otros dominios y procesos

- **Ciclos:** provee la frontera de inicio del seguimiento financiero (`CIC-012`) y la referencia temporal para las consultas de posición.
- **Validación** *(ola 5)*: recibe la notificación cuando una modificación con efecto financiero sobre un Saldo afecta a ciclos validados (`SAL-012`, `CIC-007`..`CIC-010`).
- **Movimientos:** aporta las operaciones que fijan la naturaleza del Saldo (`SAL-012`), los movimientos `Pendiente` que bloquean la desactivación (`SAL-011`), los flujos asociados a `Exterior` (`SAL-002`) y los movimientos `Activo` para el futuro cálculo en `Efectivo` (unidad 2.4).
- **Planificación:** verifica el uso exclusivo de un Saldo como destino de partida antes de permitir su desactivación (`SAL-011`, `PLA-009`).
- **Inversiones** *(unidad 5.5)*: aporta las operaciones de inversión que fijan la naturaleza (`SAL-012`) y la posición agregada de `Cartera de inversión` (`Investments.PortfolioPositionAtDate`, `SAL-007`/`SAL-008` en su parte de cartera y `SAL-014`); Saldos la consume y no re-suma valoraciones.
- **Análisis financiero:** consume la posición de los saldos, la pertenencia a `Liquidez` y `Bolsa`, y respeta la exclusión de `Exterior` (`SAL-002`, `SAL-004`, `SAL-013`).
- **Procesos relacionados** *(unidad 1.5, sin documento de proceso en esta unidad)*: `PF-001` (*Iniciar el seguimiento*) y `PF-016` (*Gestionar maestros*).

## Decisiones de diseño

- La contraparte `Exterior` se modela como registro propio del sistema fuera del perímetro patrimonial y excluido de `Balances.Manage` y `Balances.SetStatus`.
- La desactivación y la reactivación se unifican bajo `Balances.SetStatus` como transiciones de estado del ciclo de vida sin borrado físico.
- La posición agregada de una `Cartera de inversión` pertenece a Inversiones; Saldos la consume y no re-suma valoraciones ni duplica la completitud.
- Los cálculos de posición (`Balances.CurrentPosition`, `Balances.PositionAtDate`) se dejan declarados como capacidades planificadas para la unidad 2.4, sin adelantar reglas ni fórmulas de `SAL-007` ni `SAL-008`.
- Las valoraciones de activos de `Cartera de inversión` (`SAL-014`) se mantienen fuera de Saldos, en el dominio **Inversiones** (unidad 5.5).

## Invariantes (por referencia)

- Identidad única, estable e inmutable; nombre editable no clave con aviso en duplicados; exclusión de deudas: `SAL-001`.
- Contraparte `Exterior` del sistema, fuera del perímetro financiero y no gestionable: `SAL-002`.
- Clasificación por naturaleza (`Efectivo`, `Cartera de inversión`, `Exterior`): `SAL-003`.
- Independencia de atributos de control (`Estado`, `Liquidez`, `Bolsa`, `Permite salida a Exterior`) y `Finalidad` solo en `Efectivo`: `SAL-004`.
- Posición de apertura anterior a `Fecha apertura` sin movimiento ficticio y obligatoriedad de fecha si hay saldo de apertura: `SAL-006`.
- Sin presentación de posiciones anteriores a `Fecha apertura` y conservación de movimientos previos: `SAL-009`.
- Signos admitidos, exactitud al céntimo sin redondeo silencioso y rechazo íntegro de datos inválidos: `SAL-010`.
- Ciclo de vida sin borrado físico, resolución de dependencias activas antes de desactivar y reactivación limpia: `SAL-011`.
- Modificación ordinaria sin reescritura histórica, inmutabilidad de naturaleza con operaciones y enlace con reglas de ciclos validados: `SAL-012`.
- Distinción explícita entre `No aplicable`, `Sin informar`, `No disponible` y cero real: `SAL-013`.
