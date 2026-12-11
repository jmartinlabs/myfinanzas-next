# Saldos (`SAL`)

Requisitos funcionales y reglas financieras vigentes del área de Saldos.

---

## SAL-001 — Naturaleza del Saldo e identidad estable
Un Saldo representa una cuenta, un depósito de efectivo, una posición agregada de inversión o una contraparte exterior dentro del producto; las deudas no son Saldos. Todo Saldo posee una identidad única, estable e inmutable. En los saldos ordinarios (excluyendo el registro `Exterior`), el nombre es editable, no vacío y no actúa como clave; los nombres duplicados se advierten sin bloquear.

- [x] Revisado y aprobado por el propietario

## SAL-002 — Contraparte exterior al perímetro financiero
Existe una contraparte exterior propia del sistema, fuera del perímetro financiero, que representa el origen o destino externo de los flujos. No constituye una cuenta patrimonial disponible, no participa en el patrimonio ni presenta saldo calculable, no es gestionable por el usuario (no puede crearse, modificarse ni desactivarse) y no le aplican los atributos financieros de los saldos ordinarios.

- [x] Revisado y aprobado por el propietario

## SAL-003 — Clasificación simplificada por naturaleza
Cada Saldo responde a una naturaleza diferenciada según cómo se controla su posición:
- `Efectivo`: se controla mediante Movimientos.
- `Cartera de inversión`: se controla mediante valoraciones manuales fechadas por combinación de `Cartera` y `Referencia`, sin maestro de instrumentos ni valoración global manual paralela.
- `Exterior`: contraparte externa sin saldo calculable.

- [x] Revisado y aprobado por el propietario

## SAL-004 — Atributos de control y clasificación independientes
Cada Saldo ordinario (excluyendo el registro `Exterior`) dispone de `Estado` (`Activa` o `Inactiva`), tres atributos booleanos independientes (`Liquidez`, `Bolsa` con valor Sí/No y `Permite salida a Exterior`) y `Finalidad` opcional según su naturaleza: los Saldos de naturaleza `Efectivo` admiten `Ahorro`, `Gastos planificados` o `Inversión` (o vacío), mientras que `Cartera de inversión` y `Exterior` no admiten `Finalidad`. La `Finalidad` es puramente informativa y de agrupación, y no condiciona operaciones financieras. Ningún atributo se infiere o recalcula automáticamente a partir de otro: únicamente los Saldos con `Liquidez = Sí` integran el colchón de liquidez, `Bolsa = Sí` determina qué saldos aparecen en el apartado de bolsas del Resumen, y cualquier salida directa de dinero hacia el exterior depende exclusivamente de `Permite salida a Exterior = Sí`.

- [x] Revisado y aprobado por el propietario

## SAL-006 — Saldo de apertura y fecha de apertura como posición inicial
El `Saldo apertura` representa la posición del Saldo inmediatamente antes del comienzo de la `Fecha apertura`: refleja los hechos anteriores a esa fecha y nunca genera un Movimiento ficticio. Si se informa `Saldo apertura`, la `Fecha apertura` es obligatoria. Cuando alguno de estos datos o atributos opcionales no está informado, su ausencia se conserva sin rellenarse automáticamente con cero ni con la fecha actual; en ausencia de `Saldo apertura`, se utiliza cero únicamente como elemento neutro en el cálculo del saldo actual, manteniendo la distinción entre ausencia y cero real.

- [x] Revisado y aprobado por el propietario

## SAL-007 — Cálculo del saldo actual según la naturaleza
El saldo actual es un resultado derivado en vivo, nunca editable directamente ni persistido como verdad autónoma, y se determina según la naturaleza del Saldo:
- `Efectivo`: `Saldo apertura` (o cero neutro si está ausente) más entradas menos salidas de los movimientos en estado `Activo` (`MOV-021`, excluyendo `Pendiente` y `Anulado`) con fecha igual o posterior a la `Fecha apertura` (incluidos los del propio día de apertura); si no hay `Fecha apertura` informada, se acumulan todos los movimientos en estado `Activo` registrados desde cero.
- `Cartera de inversión`: suma calculada en vivo de la última valoración manual conocida (en o antes de la fecha actual) de cada activo (`Cartera` + `Referencia`) perteneciente a la cartera (`SAL-014`). Si la cartera carece de activos, muestra `No aplicable`; si ningún activo tiene valoración, muestra `No disponible`; si algún activo presente carece de valoración, la valoración global completa de la cartera es `No disponible`, pudiendo mostrarse el subtotal de los activos valorados identificado explícitamente como `Parcial`, sin asumir cero (`SAL-013`).
- `Exterior`: no aplicable.

- [x] Revisado y aprobado por el propietario

## SAL-008 — Posición a fecha de corte y relación con el ciclo
Para `Efectivo`, la posición de un Saldo en una fecha determinada es su `Saldo apertura` (o cero neutro si está ausente) más las entradas menos las salidas de los movimientos en estado `Activo` (`MOV-021`; un movimiento `Pendiente` nunca mueve saldos) con fecha entre la `Fecha apertura` y la fecha consultada, ambos inclusive (o hasta la fecha consultada inclusive si no hay `Fecha apertura` informada), excluyendo los posteriores y sin doble cómputo.

En `Cartera de inversión`, la consulta a fecha `D` no aplica cuando no existen ciclos en el maestro o para fechas `D` anteriores al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-012`). Para una fecha consultada `D` igual o posterior al inicio del seguimiento financiero, cada activo (`Cartera` + `Referencia`) presente en `D` (`SAL-014`) toma su última valoración manual conocida con fecha igual o anterior a `D` (mostrando la fecha de dicha valoración), sin utilizar nunca valoraciones posteriores a `D` como sustituto histórico ni asumir cero cuando falte valoración. Un activo sin `Capital neto aportado anterior` informado, sin `Inversión` ni `Recuperación de inversión` en estado `Activo` con fecha igual o anterior a `D` y sin valoración manual con fecha igual o anterior a `D` no está presente en `D` y no convierte el total de `D` en incompleto. El total de la cartera en `D` se obtiene de las valoraciones individuales de los activos presentes en `D` siguiendo la misma regla de completitud, `Parcial` y `No disponible` (`SAL-007`, `SAL-013`). Los informes pueden utilizar esta consulta por fecha para obtener posiciones a fecha de corte del ciclo. No se exigen valoraciones históricas para todos los tipos de Saldo ni fotografías patrimoniales al validar ciclos.

- **Por qué:** Mantiene el cálculo en vivo y la coherencia con la delimitación de ciclos por fecha y la no aditividad de saldos entre ciclos.

- [x] Revisado y aprobado por el propietario

## SAL-009 — Comprobación histórica frente al saldo actual
No se presentan posiciones anteriores a la `Fecha apertura` de un Saldo, sin borrar ni recortar los movimientos registrados anteriores a esa fecha. La ausencia de información histórica nunca equivale a cero.

- [x] Revisado y aprobado por el propietario

## SAL-010 — Signos admitidos, precisión monetaria y rechazo de datos inválidos
Los importes monetarios de Saldos admiten valores positivos, cero y negativos cuando representen posiciones reales, con exactitud al céntimo y sin redondeo silencioso. Se rechaza de forma íntegra cualquier dato estructuralmente inválido, como importes mal formados, exceso de precisión decimal o fechas civiles inexistentes.

- [x] Revisado y aprobado por el propietario

## SAL-011 — Ciclo de vida sin borrado físico
Un Saldo nunca se elimina físicamente. Se permite desactivar (`Inactiva`) un Saldo aunque tenga dinero, sin exigir saldo cero ni generar movimientos ficticios; si su último valor conocido es distinto de cero, se muestra una advertencia cancelable con el importe e indicando que dejará de computar en la posición financiera actual. La desactivación excluye el Saldo de nuevas selecciones operativas conservando intactos su identidad, su historial, sus relaciones y su último saldo conocido; deja de computar en la posición financiera actual, en la liquidez y en las bolsas, pero conserva íntegramente los hechos y resultados financieros históricos ya registrados. No se mantiene un historial de cambios de estado operativo para reconstruir posiciones históricas. Exige resolver antes cualquier dependencia activa que quedase inoperable (cualquier operación o relación vigente que necesite seleccionar ese Saldo y no tuviera sustituto válido, incluyendo su uso como `Saldo` destino exclusivo de una planificación en `PLA-009` o la existencia de movimientos `Pendiente` vinculados a él). La reactivación devuelve el Saldo a `Activa` conservando su identidad, su apertura y sus relaciones, sin crear hechos nuevos ni reabrir ciclos.

- [x] Revisado y aprobado por el propietario

## SAL-012 — Modificación ordinaria e inmutabilidad de naturaleza con uso
Se permite modificar el nombre y los atributos financieros de un Saldo conservando su identidad y su historial, reflejándose el nombre vigente en los informes vivos; las modificaciones nunca reescriben la validez de los hechos históricos. No se permite cambiar la naturaleza de un Saldo que ya tenga operaciones registradas (cualquier Movimiento u operación de inversión vinculado al Saldo); para representar otra realidad financiera debe desactivarse y crearse uno nuevo. Toda modificación con efecto financiero se rige por las reglas de advertencia simple y marcado de ciclos afectados definidas en el área de Ciclos (`CIC-007`..`CIC-010`), sin duplicarlas.

- [x] Revisado y aprobado por el propietario

## SAL-013 — Declaración explícita ante ausencia de información
El sistema mantiene la distinción explícita entre `No aplicable`, `Sin informar`, `No disponible` y cero real. Ninguna ausencia de información o falta de valoración disponible se rellena automáticamente ni se presenta como cero.

- [x] Revisado y aprobado por el propietario

## SAL-014 — Valoraciones manuales por activo y capital neto aportado anterior
En cada `Cartera de inversión`, sus activos se derivan sin maestro independiente a partir de las combinaciones `Cartera` + `Referencia` que cuenten con al menos una `Inversión` o `Recuperación de inversión` en estado `Activo` (`MOV-011`), una valoración manual registrada o un `Capital neto aportado anterior` informado. Un activo está presente en una fecha consultada `D` si existen ciclos en el maestro, `D` es igual o posterior al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-012`) y se cumple al menos una de estas condiciones: (a) existe al menos una `Inversión` en estado `Activo` en esa `Cartera` y `Referencia` con fecha igual o anterior a `D`, (b) existe al menos una valoración manual en esa `Cartera` y `Referencia` con fecha igual o anterior a `D`, (c) su `Capital neto aportado anterior` está informado —al no tener fecha, el activo se considera existente desde el inicio del seguimiento financiero—, o (d) existe al menos una `Recuperación de inversión` en estado `Activo` en esa `Cartera` y `Referencia` con fecha igual o anterior a `D`. La presencia fechada mediante una `Recuperación de inversión` identifica al activo desde esa fecha sin crear ni inferir valoración (`No disponible` hasta que se registre) ni capital anterior (`Sin informar` hasta que se declare). Si no existen ciclos o antes del inicio del seguimiento financiero la consulta no aplica, y un activo que no cumpla ninguna de esas condiciones en `D` (por ejemplo, primer movimiento y primera valoración en marzo consultados en enero sin capital anterior) no existe en `D` y no convierte el total de `D` en incompleto (`SAL-008`):
- **Valoraciones manuales por activo:** son importes en euros no negativos (`>= 0`), fechados e históricos por combinación `Cartera` + `Referencia`. Un activo puede crearse mediante una valoración manual sin inversiones previas. Las aportaciones (`Inversión`) y recuperaciones (`Recuperación de inversión`) nunca modifican automáticamente las valoraciones. Se admite corregir la fecha o el importe y eliminar valoraciones erróneas; cuando afecten a ciclos validados se aplican la advertencia simple y el marcado `Pendiente de revisión` (`CIC-008`, `CIC-010`), sin estar bloqueadas por `CIC-023`.
- **Capital neto aportado anterior al seguimiento:** dato explícito por activo (`Cartera` + `Referencia`) que distingue los activos adquiridos íntegramente durante el seguimiento de los activos preexistentes con capital anterior desconocido, sin obligar a teclear cero en cada inversión nueva, sin inferir coste histórico cero por la mera existencia de una primera inversión o recuperación registrada y sin deducir preexistencia por el orden de registro. Admite tres estados: `Informado` (importe en euros, admitiendo valores positivos, cero y negativos), `Sin informar` (desconocido) y `No existía antes del seguimiento` (activo adquirido durante el seguimiento; capital anterior conocido igual a cero). Su estado inicial es `Sin informar` con independencia de cómo aparezca por primera vez el activo (primera `Inversión`, primera `Recuperación de inversión` o primera valoración manual); en todos los flujos el usuario puede declarar explícitamente con una sola acción `No existía antes del seguimiento` o informar el importe en euros (`Informado`). Sin esa declaración explícita nunca se asume cero ni se deduce preexistencia, y el activo permanece `Sin informar` (`SAL-013`).

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

### SAL-005 — Valores iniciales en alta ordinaria y preservación en edición
- **Motivo:** Decisión del propietario, revisión de Saldos, 2026-12-09: los valores predeterminados de los campos pasan al diseño; la regla financiera de no rellenar ausencias con cero ni con la fecha actual se conserva en `SAL-006` y `SAL-013`.
- **Sustituto:** `SAL-006`, `SAL-013`.

### Atributo `Objetivo (€)` en Saldos (descartado)
- **Motivo:** Decisión del propietario (`2026-12-11`): `Objetivo (€)` en Saldos queda descartado del catálogo actual; no se añade como atributo de `SAL`.
- **Sustituto:** —
