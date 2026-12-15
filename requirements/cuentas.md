# Cuentas (`CUE`)

Requisitos funcionales y reglas financieras vigentes del área de Cuentas.

---

## CUE-001 — Naturaleza de la Cuenta e identidad estable
Una `Cuenta` representa una cuenta financiera, un depósito de efectivo, una posición agregada de inversión o una contraparte exterior dentro del producto; las deudas no son `Cuenta`s. Toda `Cuenta` posee una identidad única, estable e inmutable. En las `Cuenta`s ordinarias (excluyendo el registro `Exterior`), el nombre es editable, no vacío y no actúa como clave; los nombres duplicados se advierten sin bloquear.

## CUE-002 — Contraparte exterior al perímetro financiero
Existe una contraparte exterior (`Exterior`) propia del sistema, fuera del perímetro financiero, que representa el origen o destino externo de los flujos. No constituye una cuenta patrimonial disponible, no participa en el patrimonio ni presenta saldo calculable, no es gestionable por el usuario (no puede crearse, modificarse ni desactivarse) y no le aplican los atributos financieros de las `Cuenta`s ordinarias.

## CUE-003 — Clasificación simplificada por naturaleza
Cada `Cuenta` responde a una naturaleza diferenciada según cómo se controla su posición financiera (`CUE-006`):
- `Efectivo`: su posición se controla mediante Movimientos (`MOV`).
- `Cartera de inversión`: su posición se obtiene de la valoración agregada proporcionada por Inversiones (`INV-003`, `INV-006`).
- `Exterior`: contraparte externa sin saldo calculable (`CUE-002`).

## CUE-004 — Atributos de control, clasificación independiente y catálogo auxiliar de Entidad financiera
Cada `Cuenta` ordinaria (excluyendo el registro `Exterior`) dispone de `Estado` (`Activa` o `Inactiva`), atributos booleanos independientes (`Liquidez`, `Pockets` con valor Sí/No, `Permite salida a Exterior` y, únicamente en `Efectivo`, `Comprobar al validar ciclo` con valor por defecto `No`), `Finalidad` opcional según su naturaleza y relación opcional con una `Entidad financiera`:
- **`Finalidad`:** las `Cuenta`s de naturaleza `Efectivo` admiten `Ahorro`, `Gastos planificados` o `Inversión` (o vacío), mientras que `Cartera de inversión` y `Exterior` no admiten `Finalidad`. La `Finalidad` es puramente informativa y de agrupación, y no condiciona operaciones financieras.
- **`Comprobar al validar ciclo`:** aplicable exclusivamente a `Cuenta`s de naturaleza `Efectivo` (por defecto `No`; no aplicable a `Cartera de inversión` ni a `Exterior`). Determina qué `Cuenta`s participan en la comprobación manual de saldos bancarios durante la validación o revalidación de ciclos (`CIC-005`).
- **Catálogo auxiliar de `Entidad financiera`:** catálogo auxiliar propio de `CUE`, sin dominio, subdominio ni maestro independiente. Cada entidad financiera posee una identidad única, estable e inmutable y un nombre único editable (no vacío). El nombre es único **ignorando diferencias de mayúsculas y espacios exteriores**: dos entidades cuyos nombres solo difieran en eso se rechazan como duplicado, mientras que nombres que difieran en otras palabras (por ejemplo, «Banco Norte» y «Norte») se consideran entidades distintas. La relación con una `Entidad financiera` es opcional en las `Cuenta`s ordinarias (no aplicable a `Exterior`), es puramente informativa y de agrupación y no condiciona operaciones financieras.

Ningún atributo se infiere o recalcula automáticamente a partir de otro: únicamente las `Cuenta`s con `Liquidez = Sí` integran el colchón de liquidez, `Pockets = Sí` determina qué `Cuenta`s aparecen en el apartado de `Pockets` del Resumen, cualquier salida directa de dinero hacia el exterior depende exclusivamente de `Permite salida a Exterior = Sí`, y la comprobación bancaria al validar ciclos depende exclusivamente de `Comprobar al validar ciclo = Sí`.

## CUE-005 — Saldo de apertura y fecha de apertura como posición inicial
El `Saldo apertura` representa la posición de la `Cuenta` inmediatamente antes del comienzo de la `Fecha apertura`: refleja los hechos anteriores a esa fecha y nunca genera un Movimiento ficticio. Si se informa `Saldo apertura`, la `Fecha apertura` es obligatoria. No se permite modificar la `Fecha apertura` de una `Cuenta` si ello dejara movimientos en estado `Activo` o `Pendiente` (`MOV-013`) vinculados a ella con fecha anterior a la nueva apertura (en coherencia con `MOV-007`). Cuando alguno de estos datos o atributos opcionales no está informado, su ausencia se conserva sin rellenarse automáticamente con cero ni con la fecha actual; en ausencia de `Saldo apertura`, se utiliza cero únicamente como elemento neutro en el cálculo de la posición financiera (`CUE-006`), manteniendo la distinción entre ausencia y cero real (`CUE-010`).

## CUE-006 — Posición financiera única a cualquier fecha
La posición financiera de una `Cuenta` en una fecha consultada `D` es un resultado derivado en vivo, nunca editable directamente ni persistido como verdad autónoma. El saldo actual es el caso particular de esta consulta única para la fecha civil del sistema (`CIC-020`), sin cálculo independiente ni fotografías patrimoniales paralelas. La posición se determina según la naturaleza de la `Cuenta` (`CUE-003`):
- **`Efectivo`:** `Saldo apertura` (o cero neutro si está ausente, `CUE-005`) más las entradas menos las salidas de los movimientos en estado `Activo` (`MOV-013`, excluyendo `Pendiente` y `Anulado` —un movimiento `Pendiente` nunca mueve saldos—, sin doble cómputo) con fecha comprendida entre la `Fecha apertura` y la fecha `D`, ambos inclusive, excluyendo los posteriores. Cuando exista `Fecha apertura`, no se presentan posiciones anteriores a dicha fecha, sin borrar ni recortar los movimientos registrados anteriormente (`CUE-010`). Si no hay `Fecha apertura` informada, se acumulan todos los movimientos en estado `Activo` con fecha igual o anterior a `D` partiendo de cero neutro.
- **`Cartera de inversión`:** consume directamente la valoración agregada a la fecha `D`, junto con su disponibilidad, completitud y subtotales parciales, proporcionada por Inversiones (`INV-002`, `INV-003`, `INV-006`), sin duplicar sus cálculos ni asumir cero ante ausencias (`CUE-010`). Las consultas anteriores al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-013`) o cuando no existan ciclos en el maestro constan como `No aplicable`, conforme a `INV-002`.
- **`Exterior`:** `No aplicable` (`CUE-002`).

Además de la determinación por naturaleza, aplican las siguientes reglas transversales de corte y agregación:
- **Corte de inicio de un ciclo:** cuando la posición se consulta en el **corte de inicio de un ciclo**, el corte corresponde a la posición **inmediatamente anterior a su primer día** (cierre del día anterior), para que los hechos del primer día no computen dos veces (una en la apertura y otra en los flujos del ciclo). En las `Cuenta`s de naturaleza `Efectivo`, si la `Fecha apertura` coincide con el primer día del ciclo, la posición en ese corte es su **`Saldo apertura` declarado** (`CUE-005`, o cero neutro si está ausente), que ya representa la posición inmediatamente anterior —satisfaciendo así la regla de no mostrar posiciones anteriores a la `Fecha apertura`—; si la `Fecha apertura` es posterior al primer día del ciclo, la `Cuenta` no existe en ese corte y no se le asigna posición, sin inventar posiciones históricas (`CUE-010`). En `Cartera de inversión`, la posición en ese corte sigue siendo la valoración proporcionada por `INV` (`INV-002`, `INV-003`, `INV-006`). En `Exterior`, sigue siendo `No aplicable` (`CUE-002`).
- **`Liquidez` (magnitud derivada de la posición):** suma en vivo de la posición vigente de todas las `Cuenta`s ordinarias en estado `Activa` (`CUE-008`) con `Liquidez = Sí` (`CUE-004`), incluidas las `Cartera de inversión` que la integren (`INV-006`), admitiendo valores positivos, cero y negativos reales (`CUE-007`). Si no existe ninguna `Cuenta` elegible computable con `Liquidez = Sí`, o si falta la posición de alguna `Cuenta` elegible —incluida cualquier `Cartera de inversión` cuya valoración global sea `No disponible` aunque muestre un subtotal `Parcial` (`INV-006`)—, la `Liquidez` queda como `No disponible` y nunca se calcula a partir de subtotales parciales (`CUE-010`).

La ausencia de información histórica nunca equivale a cero (`CUE-010`). Los informes pueden utilizar esta consulta única por fecha para obtener posiciones a fecha de corte del ciclo (`INF-004`). No se exigen valoraciones históricas para todas las naturalezas de `Cuenta` ni fotografías patrimoniales al validar ciclos (`CIC-001`).

- **Por qué:** Mantiene el cálculo en vivo y la coherencia con la delimitación de ciclos por fecha y la no aditividad de saldos entre ciclos.

## CUE-007 — Signos admitidos, precisión monetaria y rechazo de datos inválidos
Los importes monetarios de `Cuenta`s admiten valores positivos, cero y negativos cuando representen posiciones reales, con exactitud al céntimo y sin redondeo silencioso. Se rechaza de forma íntegra cualquier dato estructuralmente inválido, como importes mal formados, exceso de precisión decimal o fechas civiles inexistentes.

## CUE-008 — Ciclo de vida sin borrado físico
Una `Cuenta` nunca se elimina físicamente. Se permite desactivar (`Inactiva`) una `Cuenta` aunque tenga dinero, sin exigir saldo cero ni generar movimientos ficticios; si su último valor conocido es distinto de cero, se muestra una advertencia cancelable con el importe e indicando que dejará de computar en la posición financiera actual. La desactivación excluye la `Cuenta` de nuevas selecciones operativas conservando intactos su identidad, su historial, sus relaciones y su último saldo conocido; deja de computar en la posición financiera actual, en la liquidez y en los `Pockets`, pero conserva íntegramente los hechos y resultados financieros históricos ya registrados. No se mantiene un historial de cambios de estado operativo para reconstruir posiciones históricas. Exige resolver antes cualquier dependencia activa que quedase inoperable (cualquier operación o relación vigente que necesite seleccionar esa `Cuenta` y no tuviera sustituto válido, incluyendo su uso como `Cuenta` destino exclusiva de una planificación en `PLA-010` o la existencia de movimientos `Pendiente` vinculados a ella). La reactivación devuelve la `Cuenta` a `Activa` conservando su identidad, su apertura y sus relaciones, sin crear hechos nuevos ni reabrir ciclos.

## CUE-009 — Modificación ordinaria e inmutabilidad de naturaleza con uso
Se permite modificar el nombre y los atributos de una `Cuenta` conservando su identidad y su historial, reflejándose el nombre vigente en los informes vivos; las modificaciones nunca reescriben la validez de los hechos históricos. No se permite cambiar la naturaleza de una `Cuenta` que ya tenga operaciones registradas (cualquier Movimiento u operación de inversión vinculado a la `Cuenta`); para representar otra realidad financiera debe desactivarse y crearse una nueva. Toda modificación con efecto financiero se rige por las reglas de advertencia simple y marcado de ciclos afectados definidas en el área de Ciclos (`CIC-008`..`CIC-011`), sin duplicarlas.

## CUE-010 — Declaración explícita ante ausencia de información
El sistema mantiene la distinción explícita entre `No aplicable`, `Sin informar`, `No disponible` y cero real. Ninguna ausencia de información o falta de valoración disponible se rellena automáticamente ni se presenta como cero.

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes. Esta sección no es normativa y esos IDs no se reutilizan.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `SAL-005` | Valores iniciales en alta ordinaria y preservación en edición | Decisión del propietario, revisión de Saldos, 2026-12-09: los valores predeterminados de los campos pasan al diseño; la regla financiera de no rellenar ausencias con cero ni con la fecha actual se conserva en `CUE-005` y `CUE-010`. | `CUE-005`, `CUE-010`. |
| `SAL-007` | Cálculo del saldo actual según la naturaleza | Decisión del propietario, Misión #38 (2026-12-13): el cálculo del saldo actual se unifica como caso particular de la consulta única de posición financiera a cualquier fecha en `CUE-006`, delegando la valoración y completitud de carteras en Inversiones (`INV-003`, `INV-006`). | `CUE-006` (`INV-003`, `INV-006` para valoraciones de inversión). |
| `SAL-009` | Comprobación histórica frente al saldo actual | Decisión del propietario, Misión #38 (2026-12-13): las fronteras temporales anteriores a la fecha de apertura y el tratamiento de ausencia histórica se integran en la consulta única de posición financiera (`CUE-006`). | `CUE-006`. |
