# Gastos compartidos (`GAS-CMP`)

Subdominio dependiente de `GAS` (único subdominio vigente del catálogo). Gobierna el caso compartido sobre `Agrupador Compartido` (`MOV-017`), el coste común, el acuerdo de distribución determinista, la presentación de `Importe asignado` y `Resto por asignar`, y el cierre/reapertura en cascada. La identidad y asociaciones de personas residen en `MOV-018`; la generación automática de **una única obligación compartida estable por `(Agrupador, Participante)`** —sin cuota del propietario como deuda, sin creación manual y sin entidades intermedias en `Movimientos`— así como sus cobros, reembolsos y saldos individuales residen en `DEU · Compartida` (`DEU-001`, `DEU-004`, `DEU-009`, `DEU-012`); el gasto neto en `GAS-002`.

---

## GAS-CMP-001 — Caso compartido, coste común, reparto mixto determinista y resto por asignar
El subdominio se articula sobre un **`Agrupador` de naturaleza `Compartido` inmutable desde el alta** (`MOV-017`), sin efecto financiero ni importe propio. Exige `Subcategoría` obligatoria (`CLA-001`), `Detalle` obligatorio si la `Categoría` lo habilita (`CLA-007`) y `Partida` opcional (`PLA-001`, nunca asociada a una `Deuda` `Externa`, `DEU-004`), inmutables una vez exista actividad económica. Existe un único acuerdo económico global por `Agrupador`.

- **Coste común (en vivo):** `Σ Gastos propios del Agrupador (Activo) + Σ Compras de terceros con Pagado por (Activo) − Σ Devoluciones de gasto (Activo, propias y de terceros)`. El `Agrupador` nunca se suma como gasto. En consultas históricas a fecha de corte `D`, el cálculo de `Coste común(D)` y `Cuota(D)` se rige por `DEU-007` (aplicando las reglas vigentes del acuerdo sobre el coste incurrido hasta `D`, sin versionado histórico).
- **Participantes informativos y económicos:** asociar un `Participante` (`MOV-018`) puede ser meramente informativo (fuera del reparto). Los participantes económicos incluidos en el acuerdo —**incluido expresamente el propietario**, con `1` parte por defecto editable, aunque **sin generar hijo en `DEU · Compartida` (`DEU-001`)**— reciben **o bien** un **importe fijo** (`>= 0`, EUR exactos al céntimo) **o bien** **partes ponderadas** (`>= 0`, enteros o decimales no negativos, p. ej. `0`, `0,5`, `1`, `1,5`, `2`), pudiendo combinarse ambos en el mismo acuerdo (sin modalidad de porcentaje separada).
- **Descuadre temporal (fijos > coste común):** sea `Remanente = Coste común − Σ Importes fijos`. Si `Remanente < 0`, el acuerdo se declara temporalmente incoherente mostrando la advertencia **«Reparto pendiente de ajustar»**; **no se bloquea** el registro de compras o devoluciones reales, pero **sí se bloquea el cierre operativo (`GAS-CMP-004`)** y no se calculan cuotas negativas ni se confunde con liquidación (`DEU-009`).
- **Algoritmo determinista de redondeo al céntimo (`Remanente >= 0`):**
  1. Cada participante con importe fijo conserva exactamente su importe en céntimos.
  2. Si la suma de todas las partes ponderadas (incluido el propietario) es **`0`** (`P_total = 0`): todo tercero ponderado recibe `0,00 EUR`, cada participante con importe fijo conserva exactamente su importe asignado en céntimos (incluido el propietario si tiene importe fijo) y **el propietario asume adicionalmente a efectos económicos el `Remanente` no asignado** (mostrado como `Resto por asignar`, sumándose a su eventual importe fijo sin sobrescribirlo ni crear obligación en `DEU`).
  3. Si `P_total > 0`: en aritmética decimal/racional exacta (sin error binario), para cada participante ponderado con peso `p_i > 0` (**incluido el propietario**) se calcula su cuota teórica en céntimos `q_i = Remanente_céntimos × (p_i / P_total)`, asignando el suelo entero `c_i = floor(q_i)` y su resto `r_i = q_i − c_i`. Los participantes con `p_i = 0` reciben `0,00 EUR` y no reciben céntimos residuales.
  4. Los `K = Remanente_céntimos − Σ c_i` céntimos residuales se asignan (`+1` céntimo cada uno) mediante mayores restos (método Hamilton): ordenando los participantes con `p_i > 0` por (1.º) mayor resto exacto `r_i` descendente, (2.º) en caso de empate exacto, **el propietario primero**, y (3.º) entre terceros empatados, **ID interno estable ascendente del `Participante`** (`MOV-018`, nunca el nombre editable).
- **Presentación viva del reparto (`Coste común`, `Importe asignado` y `Resto por asignar`):** la vista del caso compartido presenta en vivo, sin almacenamiento editable ni redondeos silenciosos:
  - **`Coste común`:** total neto de compras propias y de terceros menos devoluciones comerciales (`GAS-CMP-005`).
  - **`Importe asignado`:** suma de las cuotas asignadas según el acuerdo vigente:
    - cuando `P_total > 0` y `Remanente >= 0`: suma de todas las cuotas fijas y ponderadas de los participantes económicos —**incluidas expresamente tanto la cuota fija como la cuota ponderada del propietario**, junto con todas las cuotas fijas y ponderadas de los terceros participantes— (igualando exactamente al `Coste común`);
    - cuando `P_total = 0` y `Remanente >= 0`: `Σ Importes fijos` (cuotas fijas asignadas expresamente a terceros y, si existiera, al propietario).
  - **`Resto por asignar` (informativo):** `max(0, Coste común − Importe asignado)` cuando `Remanente >= 0`:
    - con `P_total > 0`, todo el `Remanente` queda distribuido automáticamente por el algoritmo y `Resto por asignar = 0,00 EUR`;
    - con `P_total = 0` (solo importes fijos, sin partes ponderadas positivas), `Resto por asignar` coincide con el `Remanente` pendiente de distribuir manualmente y **asumido adicionalmente por el propietario a efectos económicos, sin sobrescribir su eventual cuota fija**;
    - con `Remanente < 0` («Reparto pendiente de ajustar»), consta como `No disponible` (`CUE-010`, nunca cero ni negativo).
  El `Resto por asignar` es **puramente informativo**: nunca constituye una obligación adicional, una deuda ni un hijo en `DEU · Compartida` (`DEU-001`).
- **Propiedades garantizadas:** reconciliación exacta con el `Coste común` (con `Remanente >= 0`: `Importe asignado + Resto por asignar = Coste común`, igualando la suma de cuotas asignadas al `Coste común` cuando `P_total > 0` y sumando las cuotas fijas asignadas más el `Resto por asignar` asumido por el propietario cuando `P_total = 0`), cero cuotas negativas, cero pérdida/invención de céntimos y determinismo total independiente del orden de edición o renombrados.

## GAS-CMP-004 — Cierre en cascada y reapertura del caso compartido
El cierre operativo del caso se ejecuta desde el `Agrupador` `Compartido` (`MOV-017`) en cascada sobre su padre `DEU · Compartida` y sus obligaciones hijas automáticas únicas por `(Agrupador, Participante)` (`DEU-001`, `DEU-004`, `DEU-009`, sin cuota del propietario como deuda, sin creación manual y sin entidades intermedias en `Movimientos`).
- Se **bloquea** el cierre si el acuerdo de reparto es incoherente («Reparto pendiente de ajustar», `GAS-CMP-001`, `GAS-CMP-005`).
- Con reparto coherente, se **permite cerrar** aunque existan hijos con importes pendientes de cobro o de reembolso: el cierre **no liquida ni extingue** las obligaciones (`DEU-009`).
- **Estando cerrado:** se bloquean nuevas compras (propias o de terceros) y ajustes manuales del acuerdo de reparto; **se permiten** sin reabrir el `Agrupador` las `Aportación a gasto`, los `Reembolso a participante` (`DEU-012`) y las `Devolución de gasto` comerciales vinculadas (`GAS-003`, `GAS-CMP-005`).
- **Reapertura permitida:** tanto los `Agrupador`es `Normal`es como los `Compartido`s admiten reapertura explícita para volver a registrar compras o ajustar manualmente el acuerdo (por ejemplo, cuando una devolución comercial posterior deje el reparto incoherente).

## GAS-CMP-005 — Devoluciones comerciales en gastos compartidos
Toda `Devolución de gasto` en estado `Activo` (`GAS-003`, siempre limitada al pagador original) vinculada a una compra de un `Agrupador` `Compartido` reduce el **coste común** (`GAS-CMP-001`) y, si la compra fue pagada por un tercero (`Pagado por`), reduce además su **cobertura neta** (`DEU-007`). No se aplica reparto proporcional sobre compras individuales ni se restan compras o devoluciones de la cuota pactada.
- Los **importes fijos** acordados se conservan intactos y las **cuotas ponderadas** se recalculan en vivo (`GAS-CMP-001`).
- Si la devolución deja `Σ Importes fijos > Coste común`, se registra igualmente el hecho real, se muestra **«Reparto pendiente de ajustar»**, se bloquea el cierre (`GAS-CMP-004`) y, si el `Agrupador` estaba cerrado, requiere reapertura para ajustar manualmente el acuerdo.
- Incluso con el `Agrupador` cerrado, una devolución comercial posterior puede reactivar en vivo importes pendientes de cobro o reembolso en `DEU · Compartida` (`DEU-009`), sin modificar liquidaciones previas ni generar compensaciones automáticas.
- Las devoluciones de compras de terceros no alteran cuentas propias (`CUE-006`) ni gasto neto propio (`GAS-002`).

## GAS-CMP-007 — Ajuste del acuerdo de reparto y recálculo automático en vivo
Mientras el `Agrupador` `Compartido` permanezca **abierto** (o tras su reapertura, `GAS-CMP-004`), se permite añadir participantes económicos, editar sus pesos o importes fijos y retirar asociaciones sin actividad económica histórica (`MOV-018`). Con actividad histórica (`Activo` o `Anulado`), no se elimina el hijo ni su asociación (`DEU-008`); únicamente puede fijarse su cuota a cero (`0` partes o `0,00 EUR` fijo), conservando movimientos, cobertura y excesos.
- **Recálculo automático en vivo (sin acción manual de refresco):** cualquier alta, corrección o anulación de compra o devolución comercial, o modificación del acuerdo, recalcula automáticamente coste común, `Importe asignado`, `Resto por asignar`, cuotas (`GAS-CMP-001`), coberturas, pendientes/excesos (`DEU-007`) y situaciones derivadas (`DEU-009`), sin recrear la agrupación ni modificar movimientos reales anteriores.
- Una `Aportación a gasto` o `Reembolso a participante` altera únicamente la liquidación en `DEU`, no el coste común ni las cuotas.
- Si el ajuste reduce la cuota de un tercero por debajo de su cobertura neta vigente, su mismo hijo muestra el importe a reembolsar (`DEU-009`), sin crear préstamo inverso ni bloquear correcciones válidas (`DEU-008`).
- Modificar el acuerdo no constituye una excepción a `CIC-022` ni marca por sí mismo ciclos validados como `Pendiente de revisión` (`CIC-011`).

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38) o a requisitos retirados en `#46` (marcados expresamente); la columna «Sustituto» indica los identificadores definitivos vigentes. Esta sección no es normativa y esos IDs no se reutilizan.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `CMP-004` | Reconocimiento íntegro del gasto y neteo por clasificación en el ciclo de cobro | Decisión del propietario en la revisión funcional de GAS y GAS-CMP (`2026-12-13`, Misión #38): retirado como requisito independiente para consolidar en `GAS-002` la fuente normativa única del gasto neto y de su reconocimiento por clasificación en el ciclo real. | `GAS-002`. |
| `CMP-007` | Acumulación de devoluciones parciales y propiedades del reparto al céntimo | Decisión del propietario en la revisión funcional de GAS y GAS-CMP (`2026-12-13`, Misión #38): retirado como requisito independiente e integrado en el requisito de reparto proporcional de devoluciones de gasto (`GAS-CMP-005`). | `GAS-CMP-005`. |
| `GAS-CMP-002` *(catálogo vigente, #46)* | Identidad del participante por relación y cálculo en vivo del pendiente | Consolidación normativa de `#46` (`2026-12-23`): identidad de personas en `MOV-018`; vínculos y cálculo de liquidación trasladados a `DEU · Compartida`. | `MOV-018`, `DEU-001`, `DEU-004`, `DEU-007`, `DEU-009`. |
| `GAS-CMP-003` *(catálogo vigente, #46)* | Recuperaciones de gasto compartido: registro, corrección y anulación | Consolidación normativa de `#46` (`2026-12-23`): subtipo renombrado a `Aportación a gasto` y liquidación trasladada a `DEU · Compartida` (con variante voluntaria en `Agrupador` `Normal`). | `DEU-012`, `DEU-008`, `GAS-002`, `MOV-006`, `MOV-017`. |
| `GAS-CMP-006` *(catálogo vigente, #46)* | Exceso pendiente de reembolsar y Reembolso a participante | Consolidación normativa de `#46` (`2026-12-23`): exceso y reembolso trasladados a `DEU · Compartida` con soporte de compras directas de terceros. | `DEU-007`, `DEU-008`, `DEU-009`, `DEU-012`, `GAS-002`. |
