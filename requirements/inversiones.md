# Inversiones (`INV`)

Requisitos funcionales y reglas financieras vigentes del área de Inversiones. `INV` es la única fuente normativa de las operaciones de inversión y recuperación, la identificación y existencia de activos (`Cartera` + `Referencia`), las valoraciones manuales fechadas, el capital neto aportado anterior, el resultado económico, la rentabilidad, la agregación y la completitud; `CUE` e `INF` consumen estos cálculos sin duplicarlos.

---

## INV-001 — Operaciones de inversión y recuperación
Las `Cuenta`s de naturaleza `Cartera de inversión` (`CUE-003`) se vinculan a las operaciones de inversión mediante la combinación `Cartera` + `Referencia`, sin maestro de instrumentos, unidades, participaciones ni precios de adquisición (`INV-002`). En `Inversión` y `Recuperación de inversión`, tanto la `Cartera de inversión` asociada como la `Referencia` (`REF-005`) son obligatorias y seleccionadas por el usuario; la `Cartera de inversión` identifica dónde está invertido el dinero y nunca actúa como `Cuenta Origen` ni `Cuenta Destino` del Movimiento, y ni las aportaciones ni las recuperaciones modifican automáticamente las valoraciones manuales de los activos (`INV-003`):
- **`Inversión`:** salida real de dinero desde cualquier `Cuenta ordinaria` activa de naturaleza `Efectivo` con `Permite salida a Exterior = Sí`, con independencia de su `Finalidad` (`CUE-004`), hacia `Exterior` (`CUE-002`), con `Cartera de inversión` activa y `Referencia` activa obligatorias (`REF-006`).
- **`Recuperación de inversión`:** entrada real de dinero desde `Exterior` (`CUE-002`) hacia una `Cuenta ordinaria` receptora activa de naturaleza `Efectivo` (`CUE-003`), con `Cartera de inversión` activa y `Referencia` obligatorias. Puede registrarse como primer hecho conocido de un activo preexistente sin movimientos ni valoraciones previas, siempre con `Referencia` `Activa`, identificando al activo desde su fecha sin crear valoración ni acreditar coste histórico (`INV-002`, `INV-004`); únicamente se permite seleccionar una `Referencia` `Inactiva` cuando corresponda a un activo ya existente en esa `Cartera` (`REF-003`, `REF-006`).

Ninguno de estos dos tipos admite `Subcategoría` (`CLA-001`), `Partida` (`PLA-001`), `Subtipo` (`MOV-006`) ni creación automática desde otro movimiento (la `Referencia` se selecciona, no se hereda), y ninguno computa como ingreso ni gasto económico ordinario.

- [x] Revisado y aprobado por el propietario

## INV-002 — Identificación y existencia de activos de inversión
En cada `Cuenta` de naturaleza `Cartera de inversión` (`CUE-003`), sus activos se derivan sin maestro independiente de instrumentos a partir de las combinaciones `Cartera` + `Referencia` que cuenten con al menos una `Inversión` o `Recuperación de inversión` en estado `Activo` (`INV-001`, `MOV-013`), una valoración manual registrada (`INV-003`) o un `Capital neto aportado anterior` informado (`INV-004`).

Un activo está presente en una fecha consultada `D` cuando existen ciclos en el maestro, `D` es igual o posterior al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-013`) y se cumple al menos una de las siguientes condiciones:
- existe al menos una `Inversión` en estado `Activo` en esa `Cartera` y `Referencia` con fecha igual o anterior a `D`;
- existe al menos una valoración manual en esa `Cartera` y `Referencia` con fecha igual o anterior a `D` (`INV-003`);
- su `Capital neto aportado anterior` está en estado `Informado` (`INV-004`), en cuyo caso —al no tener fecha— el activo se considera existente desde el inicio del seguimiento financiero; o
- existe al menos una `Recuperación de inversión` en estado `Activo` en esa `Cartera` y `Referencia` con fecha igual o anterior a `D`.

La presencia fechada mediante una `Recuperación de inversión` identifica al activo desde esa fecha sin crear ni inferir valoración (`No disponible` hasta que se registre, `INV-003`) ni capital anterior (`Sin informar` hasta que se declare, `INV-004`). Si no existen ciclos en el maestro o `D` es anterior al inicio del seguimiento financiero (`CIC-013`), la consulta consta como `No aplicable` (`CUE-010`). Un activo que no cumpla ninguna de estas condiciones en `D` (por ejemplo, primer movimiento y primera valoración en marzo consultados en enero sin capital anterior) no existe en `D` y no convierte la valoración histórica de `D` en incompleta (`INV-006`, `CUE-006`).

- [x] Revisado y aprobado por el propietario

## INV-003 — Valoraciones manuales por fecha
Las valoraciones manuales de activos de inversión son importes monetarios en euros no negativos (`>= 0`, con exactitud al céntimo y sin redondeo silencioso, `CUE-007`), fechados e históricos por combinación `Cartera` + `Referencia` (`INV-002`), sin valoración global manual paralela (`CUE-003`). Un activo puede crearse mediante el registro de una valoración manual sin inversiones previas, y se permite registrar valoraciones manuales sobre activos ya existentes cuya `Referencia` esté `Inactiva` sin exigir su reactivación (`REF-003`). Las aportaciones (`Inversión`) y recuperaciones (`Recuperación de inversión`) nunca modifican automáticamente las valoraciones manuales (`INV-001`).

La valoración de un activo presente en una fecha consultada `D` es su última valoración manual conocida con fecha igual o anterior a `D`, mostrando la fecha efectiva de dicha valoración; nunca se utilizan valoraciones posteriores a `D` como sustituto histórico ni se asume cero cuando falte valoración (`No disponible`, `CUE-010`). Se permite registrar nuevas valoraciones, corregir la fecha o el importe y eliminar valoraciones erróneas; cuando una corrección o eliminación afecte a ciclos validados se aplican la advertencia previa sencilla y cancelable y el marcado `Pendiente de revisión` (`CIC-009`, `CIC-011`), sin quedar bloqueadas por la ventana de modificación de Movimientos (`CIC-022`).

- [x] Revisado y aprobado por el propietario

## INV-004 — Capital neto aportado anterior al seguimiento
El `Capital neto aportado anterior` al seguimiento es un dato explícito por activo (`Cartera` + `Referencia`, `INV-002`) que distingue los activos adquiridos íntegramente durante el seguimiento de los activos preexistentes con capital anterior desconocido, sin obligar a teclear cero en cada inversión nueva, sin inferir coste histórico cero por la mera existencia de una primera inversión o recuperación registrada y sin deducir preexistencia por el orden de registro.

Admite tres estados explícitos:
- **`Informado`:** importe en euros con exactitud al céntimo, admitiendo valores positivos, cero y negativos (`CUE-007`).
- **`Sin informar`:** capital anterior desconocido (`CUE-010`).
- **`No existía antes del seguimiento`:** activo adquirido durante el seguimiento, equivalente a capital anterior conocido igual a cero.

Su estado inicial es `Sin informar` con independencia de cómo aparezca por primera vez el activo (primera `Inversión`, primera `Recuperación de inversión` o primera valoración manual). En todos los flujos el usuario puede declarar explícitamente con una sola acción `No existía antes del seguimiento` o informar y actualizar el importe en euros (`Informado`), incluidos activos ya existentes cuya `Referencia` esté `Inactiva` (`REF-003`). Sin esa declaración explícita nunca se asume cero ni se deduce preexistencia, y el activo permanece en estado `Sin informar` (`CUE-010`).

- [x] Revisado y aprobado por el propietario

## INV-005 — Resultado económico y rentabilidad de inversiones
Para cada activo (`Cartera` + `Referencia`, `INV-002`) y fecha consultada `D`, `INV` calcula en vivo (`INF-003`) las métricas de inversión a partir exclusivamente de movimientos en estado `Activo` (`MOV-013`) y valoraciones manuales (`INV-003`). Si no existen ciclos en el maestro o `D` es anterior al inicio del seguimiento financiero (`CIC-013`), la consulta por fecha de estos indicadores consta como `No aplicable` (`CUE-010`). Para toda fecha `D` igual o posterior al inicio del seguimiento financiero:
- **`Aportado`:** suma de los importes de `Inversión` en estado `Activo` (`INV-001`) con fecha desde el inicio del seguimiento financiero (`CIC-013`) hasta `D`, ambos inclusive.
- **`Recuperado`:** suma de los importes de `Recuperación de inversión` en estado `Activo` (`INV-001`) con fecha desde el inicio del seguimiento financiero (`CIC-013`) hasta `D`, ambos inclusive.
- **`Capital neto aportado`:** cuando el `Capital neto aportado anterior` sea conocido (`Informado` o `No existía antes del seguimiento`, `INV-004`), se calcula como `Capital neto aportado anterior` (o cero si no existía antes) + `Aportado` − `Recuperado`; cuando el `Capital neto aportado anterior` esté `Sin informar`, el `Capital neto aportado` consta como `Sin informar` sin asumir cero (`CUE-010`).
- **`Valoración`:** última valoración manual conocida del activo en `D` o anterior, con indicación de su fecha efectiva (`INV-003`).
- **`Resultado económico`:** `Valoración − Capital neto aportado`, admitiendo resultados positivos, cero y negativos en euros, únicamente cuando exista valoración en `D` y el `Capital neto aportado` sea conocido; si el `Capital neto aportado anterior` está `Sin informar` o falta valoración, el `Resultado económico` consta como `No disponible` (`CUE-010`), manteniendo visibles `Aportado`, `Recuperado` y `Valoración` cuando existan.
- **`Rentabilidad` (rentabilidad simple):** `Resultado económico / Capital neto aportado`, únicamente cuando el `Capital neto aportado` sea conocido y estrictamente positivo (`> 0`) y exista valoración suficiente en `D`. Cuando el `Capital neto aportado anterior` esté `Sin informar`, el `Capital neto aportado` sea cero o negativo (`<= 0`) o falte valoración, la rentabilidad consta como `No disponible` (`CUE-010`), conservando el `Resultado económico` en euros cuando la valoración exista y el `Capital neto aportado` sea conocido. Nunca se calcula ni presenta como `TIR`, `TWR` ni rentabilidad anualizada.

- [x] Revisado y aprobado por el propietario

## INV-006 — Agregación y completitud de valoraciones y métricas
`INV` gobierna exclusivamente las agregaciones por `Cartera de inversión` y por `Referencia`, así como las reglas de completitud de valoraciones y métricas a cualquier fecha consultada `D` (incluida la fecha actual); `CUE` (`CUE-006`) e `INF` (`INF-008`, `INF-011`, `INF-013`) consumen estos resultados sin duplicar el cálculo.

Para una `Cartera de inversión` o una agregación por `Referencia` en una fecha `D` igual o posterior al inicio del seguimiento financiero (`CIC-013`):
- **Sin activos presentes en `D` (`INV-002`):** la valoración agregada consta como `No aplicable` (`CUE-010`). Un activo que todavía no existía en `D` no forma parte del conjunto ni convierte la valoración histórica en incompleta.
- **Sin ninguna valoración en `D`:** cuando ningún activo presente dispone de valoración conocida en o antes de `D`, la valoración agregada consta como `No disponible` (`CUE-010`).
- **Valoraciones incompletas:** cuando falte la valoración de algún activo presente en `D` (`INV-003`), la valoración global completa, el `Resultado económico` agregado y la `Rentabilidad` agregada constan como `No disponible` (`CUE-010`), sin asumir cero por ausencia; puede mostrarse el subtotal de valoración de los activos valorados identificado explícitamente como `Parcial`, y se mantienen consultables los resultados individuales de los activos que sí dispongan de valoración y datos suficientes.
- **Valoraciones completas con capital anterior desconocido:** cuando todos los activos presentes en `D` dispongan de valoración pero alguno tenga `Capital neto aportado anterior` en estado `Sin informar` (`INV-004`), la `Valoración` agregada es completa y computa válidamente en la posición financiera y el patrimonio (`CUE-006`), mientras que el `Resultado económico` agregado y la `Rentabilidad` agregada constan como `No disponible` (`CUE-010`), manteniendo consultables los resultados individuales de los activos con capital conocido.
- **Rentabilidad agregada:** cuando todas las valoraciones y capitales anteriores del conjunto sean conocidos y el `Capital neto aportado` agregado sea estrictamente positivo (`> 0`), la rentabilidad agregada se obtiene a partir de las magnitudes agregadas (`Resultado económico agregado / Capital neto aportado agregado`, conforme a `INV-005`), nunca sumando ni promediando porcentajes individuales; si el `Capital neto aportado` agregado es cero o negativo, la rentabilidad agregada consta como `No disponible`, conservando el `Resultado económico` agregado en euros.

- [x] Revisado y aprobado por el propietario
