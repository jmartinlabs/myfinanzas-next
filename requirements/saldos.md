# Saldos (`SAL`)

Requisitos funcionales y reglas financieras vigentes del área de Saldos.

---

## SAL-001 — Naturaleza del Saldo e identidad estable
Un Saldo representa una cuenta, un depósito de efectivo, una posición agregada de inversión o una contraparte técnica dentro del producto, nunca una deuda. Cada Saldo posee un identificador estable, único e inmutable (`Sxxx`, extensible más allá de tres dígitos sin reutilizar códigos) y un nombre editable no vacío que no actúa como clave; los nombres duplicados se advierten sin bloquear.

- [ ] Revisado y aprobado por el propietario

## SAL-002 — Contraparte técnica protegida
Existe un único registro técnico de sistema (`S000`, `Exterior / Exterior`) que representa la contraparte exterior de los flujos y no constituye una cuenta patrimonial disponible. Permanece visible como registro técnico protegido, no admite alta, edición ni desactivación ordinaria, no presenta saldo calculado y no recibe valores por defecto propios del alta ordinaria.

- [ ] Revisado y aprobado por el propietario

## SAL-003 — Clasificación independiente por Tipo y Control
Cada Saldo se clasifica mediante dos atributos independientes: `Tipo` (`Exterior`, `Efectivo`, `Inversión`) y `Control` (`Exterior`, `Movimientos`, `Terminal`, `No controlado`, `Inversiones`, `Manual`). Las combinaciones utilizadas conocidas son `Exterior / Exterior`, `Efectivo / Movimientos`, `Efectivo / Terminal`, `Efectivo / No controlado`, `Efectivo / Inversiones` e `Inversión / Inversiones`; el control `Manual` se conserva como soporte conceptual sin habilitar combinaciones no contrastadas y ningún par se declara inválido solo por no figurar en la muestra inicial.

- [ ] Revisado y aprobado por el propietario

## SAL-004 — Atributos de control y clasificación independientes
Cada Saldo dispone de `Finalidad` opcional (`Vacío`, `Gastos planificados`, `Ahorro`, `Inversión`), `Objetivo (€)` opcional, `Estado` (`Activa` o `Inactiva`) y tres indicadores booleanos independientes (`Liquidez`, `Mostrar como bolsa` y `Permite salida a Exterior`). Ningún atributo se infiere o recalcula automáticamente a partir de otro ni de `Tipo`, `Control` o `Finalidad`: únicamente los Saldos con `Liquidez = Sí` integran el colchón de liquidez, y la salida directa de gasto hacia el exterior depende exclusivamente de `Permite salida a Exterior = Sí`.

- [ ] Revisado y aprobado por el propietario

## SAL-005 — Valores iniciales en alta ordinaria y preservación en edición
En el alta ordinaria de un Saldo, `Estado` nace como `Activa`, los tres indicadores booleanos nacen como `No` cuando se omiten y `Finalidad`, `Objetivo (€)`, `Fecha apertura` y `Saldo apertura` son opcionales sin rellenarse automáticamente con cero ni con la fecha actual. En la edición ordinaria se conserva el valor existente de cualquier atributo omitido, sin aplicar valores por defecto de alta ni convertir en `No` una ausencia histórica legítima.

- [ ] Revisado y aprobado por el propietario

## SAL-006 — Saldo de apertura y fecha de apertura como posición inicial
El `Saldo apertura` representa la posición inicial del Saldo y nunca genera un Movimiento de apertura; `Fecha apertura` es una fecha civil real independiente. Ambos campos son opcionales de forma independiente en los Saldos ordinarios y no aplicables en `S000`. Cuando `Saldo apertura` no está informado, su ausencia se conserva sin rellenarse y equivale a cero únicamente como elemento neutro en el cálculo del saldo actual.

- [ ] Revisado y aprobado por el propietario

## SAL-007 — Cálculo del saldo actual según el Control
El saldo actual es un resultado derivado en vivo, nunca editable manualmente ni persistido como verdad autónoma, y se determina según el `Control` vigente:
- `Efectivo / Movimientos`: `Saldo apertura` (o cero neutro si está ausente) más entradas menos salidas de Movimientos vigentes, sin filtrar Movimientos por `Fecha apertura`.
- `Efectivo / Inversiones`: `Saldo apertura` (o cero neutro si está ausente) más entradas menos salidas de Movimientos vigentes, menos compras más ventas de inversión vigentes, sin filtrar por `Fecha apertura`.
- `Inversión / Inversiones`: valoración agregada de sus posiciones vigentes de inversión.
- `Manual`: devuelve directamente el `Valor manual` autorizado cuando existe, sin fecha efectiva independiente propia.
- `Terminal`, `No controlado` y `Exterior`: no presentan saldo actual convencional.

- [ ] Revisado y aprobado por el propietario

## SAL-008 — Saldo a fecha de corte y relación con el ciclo
El saldo de una cuenta o posición en un ciclo corresponde siempre a su valor en la fecha de corte aplicable del ciclo, incluyendo los hechos aplicables hasta dicha fecha inclusive y excluyendo los posteriores, sin doble cómputo. No existe saldo inicial manual de Comida al abrir un ciclo; su seguimiento se controla mediante Movimientos.

- **Por qué:** Mantiene el cálculo en vivo y la coherencia con la delimitación de ciclos por fecha y la no aditividad de saldos entre ciclos.

- [ ] Revisado y aprobado por el propietario

## SAL-009 — Comprobación histórica frente al saldo actual
Aunque el saldo actual de `Movimientos` y `Efectivo / Inversiones` no filtra los hechos por `Fecha apertura`, la consulta histórica por periodo sí comprueba `Fecha apertura` para no mostrar posiciones anteriores a la existencia de la cuenta, sin borrar ni recortar los Movimientos registrados.

- [ ] Revisado y aprobado por el propietario

## SAL-010 — Signos admitidos, precisión monetaria e inconsistencias
Los importes monetarios de Saldos (`Saldo apertura`, `Objetivo (€)` y `Valor manual`) admiten valores positivos, cero y negativos cuando representen posiciones reales, con exactitud al céntimo y sin redondeo silencioso. Se rechaza de forma íntegra cualquier dato estructuralmente inválido, incluidas combinaciones de `Tipo` o `Control` desconocidas, fechas civiles inexistentes, exceso de precisión decimal, desbordamiento numérico o valores no booleanos en los indicadores. Asimismo, se rechaza cambiar el `Control` a `Terminal` cuando el Saldo sustente compras con devoluciones vinculadas vigentes.

- [ ] Revisado y aprobado por el propietario

## SAL-011 — Ciclo de vida sin borrado físico
Un Saldo nunca se elimina físicamente. La desactivación (`Inactiva`) únicamente lo excluye de nuevas selecciones operativas, manteniendo intactos su identificador, su historial y sus relaciones previas, sin exigir saldo cero ni reajustar importes; si alguna dependencia activa quedase inoperable, debe advertirse y resolverse antes. La reactivación devuelve el Saldo a `Activa` conservando su identificador, su apertura y sus relaciones, sin crear hechos nuevos ni reabrir ciclos.

- [ ] Revisado y aprobado por el propietario

## SAL-012 — Modificación ordinaria y conservación de identidad
El identificador de un Saldo es inmutable y sus relaciones históricas se conservan al renombrar o modificar atributos; los informes vivos reflejan el nombre vigente. Toda modificación ordinaria sobre un Saldo o sus atributos que altere hechos o métricas financieras se rige por la advertencia simple y el marcado de ciclos afectados, sin exigir motivo obligatorio ni realizar comparaciones de impacto financiero.

- [ ] Revisado y aprobado por el propietario

## SAL-013 — Declaración explícita ante ausencia de información o motor
Cuando un Saldo no tenga posición calculable convencional (`Exterior`, `Terminal`, `No controlado`), cuando un valor opcional (`Saldo apertura`, `Fecha apertura`, `Objetivo (€)`, `Valor manual` o un indicador histórico heredado) no esté informado, o cuando no esté disponible el motor o fuente necesaria para calcular la posición, el sistema declara explícitamente la condición (`No aplicable`, `Sin informar` o `No disponible` / `Pendiente de motor`) y nunca presenta la ausencia como cero ni inventa una posición.

- [ ] Revisado y aprobado por el propietario
