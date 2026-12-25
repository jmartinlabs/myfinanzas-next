# Dominio: Movimientos

**Estado:** Fase 2, alineado con `main@723aaef9`.
**Requisitos cubiertos:** `MOV-001`..`MOV-018` (`18` requisitos vigentes).

## Propósito

Definir y operar la mecánica común de los hechos financieros del producto —identidad estable, fecha civil e importe, estructura común, catálogo cerrado de tipos y subtipos, estados, relaciones funcionales de origen y pertenencia, corrección, anulación lógica irreversible, atomicidad, advertencia de posibles duplicados, marca opcional `Pendiente de revisar`, fecha de última actividad, `Agrupador`es (`Normal` y `Compartido`) y maestro auxiliar de `Participante`s—, delegando el significado económico y los cálculos particulares en los dominios propietarios (`GAS`, `GAS-CMP`, `ING`, `TRA`, `INV`, `DEU`).

## Entidades y conceptos del dominio

- **Movimiento:** hecho económico real (o registro diferenciado `Split` padre / compra de tercero) con identidad estable, fecha civil, importe en `EUR`, `Tipo`, `Subtipo` opcional, estado (`Pendiente` / `Activo` / `Anulado`), `Excluido del gasto general`, `Concepto` libre opcional, marca `Pendiente de revisar` y relaciones funcionales de origen y pertenencia (`MOV-001`..`MOV-006`, `MOV-013`..`MOV-015`).
- **Catálogo de `Tipo`s y `Subtipo`s:** taxonomía cerrada definida por el sistema con códigos estables, nombres de presentación, `Permite alta directa`, `Excluido del gasto general` y matriz de vínculos permitidos (`MOV-006`).
- **Relaciones funcionales de origen y pertenencia:** vínculos automáticos e históricos diferenciados (planificación origen, movimiento/obligación origen, pertenencia a `Split` y pertenencia a `Agrupador` / `Participante`) (`MOV-014`).
- **`Agrupador`:** entidad organizativa propia de `MOV` (sin ser `Movimiento` ni `Gasto`), de naturaleza `Normal` o `Compartido` e identidad estable, con `Concepto`, `Subcategoría`, `Detalle` si procede, `Partida` opcional y estado operativo (`Abierto` / `Cerrado` / `Anulado`) (`MOV-017`).
- **`Participante`:** maestro auxiliar propio de `MOV`, sin dominio independiente, con identidad estable, `Nombre` único y estado (`Activo` / `Inactivo`), asociable muchos-a-muchos a `Agrupador`es (`MOV-018`).
- **Fecha de última actividad:** indicador informativo derivado en vivo desde los `Movimiento`s reales en estado `Activo` (`MOV-016`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/movimientos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Movements.Register` | Registrar movimiento | Alta atómica de movimiento individual, `Split` o contextual (`Activo` o `Pendiente`) | `MOV-001`..`MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018` |
| `Movements.Correct` | Corregir movimiento | Edición atómica de un `Movimiento` `Activo` (incluidos cambios permitidos y `Split`) | `MOV-001`..`MOV-007`, `MOV-009`..`MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018` |
| `Movements.Annull` | Anular movimiento | Anulación lógica irreversible individual o completa de `Split` sin borrado físico | `MOV-002`, `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014` |
| `Movements.Confirm` | Confirmar pendiente | Paso atómico de `Pendiente` a `Activo` fijando fecha real de ejecución | `MOV-002`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014` |
| `Movements.DetectPossibleDuplicate` | Detectar posible duplicado | Advertencia no bloqueante por coincidencia frente a movimientos `Activo`s | `MOV-011` |
| `Movements.ToggleReviewFlag` | Alternar marca de revisión | Activación/desactivación no financiera de `Pendiente de revisar` | `MOV-008`, `MOV-010`, `MOV-013`, `MOV-015` |
| `Movements.Query` | Consultar movimientos y catálogo | Consulta de hechos, catálogo cerrado, filtros y metadatos de presentación jerárquica | `MOV-003`..`MOV-006`, `MOV-008`, `MOV-012`..`MOV-015`, `MOV-017`, `MOV-018` |
| `Movements.LastActivity` | Consultar última actividad | Derivación en vivo de la fecha civil más reciente con actividad real | `MOV-013`, `MOV-016` |
| `Movements.ManageGroupers` | Gestionar agrupadores | Alta, edición, cierre, reapertura, anulación, totales derivados y uso de `Agrupador`es | `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017` |
| `Movements.ManageParticipants` | Gestionar participantes | Maestro auxiliar de `Participante`s, asociaciones a `Agrupador`es y consulta de uso | `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018` |

### `Movements.Register`

- **ID semántico estable y propósito:** `Movements.Register` — Dar de alta de forma atómica un `Movimiento` (individual, grupo `Split` de un nivel o alta contextual en estado `Pendiente`), aplicando estructura común, catálogo cerrado, asignación inmutable de `Excluido del gasto general` y relaciones de origen y pertenencia (`MOV-001`..`MOV-006`, `MOV-010`, `MOV-013`, `MOV-014`).
- **Entradas y resultado:** Recibe fecha civil, importe, `Tipo`/`Subtipo`, `Concepto` libre opcional, cuentas y referencias aplicables, hijos cuando sea `Split`, marcas booleanas o contexto de origen y confirmación ante advertencia de duplicado; devuelve el movimiento (o grupo `Split`) creado con identidad estable y estado inicial (`Activo` o `Pendiente`), o rechazo íntegro (`MOV-001`..`MOV-006`, `MOV-010`, `MOV-011`, `MOV-013`).
- **Validaciones locales:** Naturaleza e identidad estable (`MOV-001`), validez civil e importe monetario (`MOV-002`), estructura común e independencia entre `Concepto` libre y `Subtipo` (`MOV-003`..`MOV-005`), elegibilidad y matriz de vínculos del catálogo cerrado (`MOV-006`), derivación de importe y estructura de un nivel en `Split` (`MOV-001`..`MOV-003`, `MOV-006`), pertenencia y elegibilidad local de `Agrupador` y `Participante` cuando procedan (`MOV-014`, `MOV-017`, `MOV-018`), estado inicial (`MOV-013`) y atomicidad con rechazo íntegro (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-017`, `CIC-020`, `CIC-022`): `Cycles.ResolveCycle` para no futuridad y asignación obligatoria de ciclo (`MOV-002`), `Cycles.ValidateModificationWindow` para comprobar la ventana permitida y `Cycles.MarkPending` (`CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`) si el hecho `Activo` afecta a ciclos validados; **Cuentas** (`CUE`, `CUE-002`..`CUE-005`, `CUE-008`): `Accounts.GetAccount` para validar existencia, estado, naturaleza, salida a `Exterior` y fecha de apertura (`MOV-007`); **Clasificación** (`CLA`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`) y **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-006`, `PLA-009`) para vigencia de `Subcategoría`, `Detalle` y `Partida` o contexto de generación; dominios propietarios **Gastos** (`GAS`, `GAS-001`, `GAS-003`, `GAS-005`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`), **Ingresos** (`ING`, `ING-001`), **Transferencias** (`TRA`, `TRA-001`), **Inversiones** (`INV`, `INV-001`, `INV-007`) y **Préstamos y Deudas** (`DEU`, `DEU-003`..`DEU-006`, `DEU-011`, `DEU-012`) para sus reglas económicas y protecciones particulares. *Reutilización interna:* `Movements.DetectPossibleDuplicate` (`MOV-011`). *Invocada por:* `GAS` (`GAS-003`, `GAS-005`), `PLA` (`PLA-009`) y `DEU` (`DEU-011`, `DEU-012`) en altas contextuales.
- **Requisitos asociados:** `MOV-001`..`MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`.

### `Movements.Correct`

- **ID semántico estable y propósito:** `Movements.Correct` — Modificar de forma atómica los atributos permitidos de un `Movimiento` en estado `Activo`, incluidos cambios admitidos de `Tipo`/`Subtipo`, vinculación o desvinculación de `Gasto` independiente con `Agrupador` `Abierto` y edición estructural de un `Split` (`MOV-009`, `MOV-010`).
- **Entradas y resultado:** Recibe el identificador del movimiento (o padre `Split`), los cambios propuestos y la confirmación ante advertencias aplicables; devuelve el movimiento o `Split` actualizado preservando identidad y estado, o rechazo íntegro (`MOV-009`..`MOV-011`).
- **Validaciones locales:** Elegibilidad de estado `Activo` (`MOV-009`, `MOV-013`), validez civil e importe (`MOV-002`), preservación de atributos inmutables y relaciones funcionales (`MOV-003`..`MOV-005`, `MOV-009`, `MOV-014`), cambios permitidos y prohibidos de `Tipo`/`Subtipo` (`MOV-006`, `MOV-009`), integridad estructural y propagación atómica en `Split` (`MOV-001`..`MOV-003`, `MOV-009`), reglas locales de pertenencia a `Agrupador` y conservación de `Participante` existente (`MOV-017`, `MOV-018`) y atomicidad con rechazo íntegro (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-008`..`CIC-012`, `CIC-017`, `CIC-020`, `CIC-022`): `Cycles.ResolveCycle` para no futuridad, asignación y rango de origen, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` para advertencia y marcado informativo de ciclos validados; **Cuentas** (`CUE`, `CUE-002`..`CUE-005`, `CUE-008`): `Accounts.GetAccount` para coherencia con fecha de apertura (`MOV-007`), naturaleza y elegibilidad; **Clasificación** (`CLA`, `CLA-001`, `CLA-005`, `CLA-007`), **Planificación** (`PLA`, `PLA-001`, `PLA-002`, `PLA-009`), **Ingresos** (`ING`, `ING-001`), **Nómina** (`NOM`, `NOM-005`), **Gastos** (`GAS`, `GAS-003`, `GAS-005`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`, `GAS-CMP-007`), **Transferencias** (`TRA`, `TRA-001`), **Inversiones** (`INV`, `INV-001`, `INV-007`) y **Préstamos y Deudas** (`DEU`, `DEU-003`..`DEU-009`, `DEU-011`, `DEU-012`) para sus protecciones específicas y reglas del destino. *Reutilización interna:* `Movements.DetectPossibleDuplicate` (`MOV-011`).
- **Requisitos asociados:** `MOV-001`..`MOV-007`, `MOV-009`..`MOV-011`, `MOV-013`, `MOV-014`, `MOV-017`, `MOV-018`.

### `Movements.Annull`

- **ID semántico estable y propósito:** `Movements.Annull` — Ejecutar la anulación lógica irreversible de un `Movimiento` `Pendiente` o `Activo` (o la anulación atómica completa de un `Split`) sin borrado físico ni compensaciones ficticias (`MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`).
- **Entradas y resultado:** Recibe el identificador del movimiento (o padre `Split`), el alcance (individual o `Split` completo) y las confirmaciones explícitas aplicables; devuelve el movimiento o grupo en estado `Anulado` conservando información y relaciones, o rechazo íntegro (`MOV-008`, `MOV-010`, `MOV-014`).
- **Validaciones locales:** Elegibilidad de estado distinto de `Anulado` (`MOV-008`, `MOV-013`), preservación de datos y relaciones (`MOV-014`), reglas de último hijo restante y anulación atómica completa de `Split` (`MOV-002`, `MOV-008`, `MOV-010`), ausencia de efecto financiero y de restricción temporal en `Pendiente` (`MOV-008`, `MOV-013`) y atomicidad con rechazo íntegro (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-008`..`CIC-012`, `CIC-022`): `Cycles.ValidateModificationWindow` (solo para `Activo` y cascadas económicas aplicables) y `Cycles.MarkPending` para advertencia y marcado de ciclos validados afectados; **Gastos** (`GAS`, `GAS-003`, `GAS-005`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-004`, `GAS-CMP-005`), **Préstamos y Deudas** (`DEU`, `DEU-008`, `DEU-011`, `DEU-012`) y **Nómina** (`NOM`, `NOM-005`) para protecciones de anulación y cascadas confirmadas. *Invocada por:* `PLA` (`PLA-008`, `PLA-009`) y `GAS` (`GAS-005`) en anulaciones conjuntas de pendientes.
- **Requisitos asociados:** `MOV-002`, `MOV-008`, `MOV-010`, `MOV-013`, `MOV-014`.

### `Movements.Confirm`

- **ID semántico estable y propósito:** `Movements.Confirm` — Confirmar un `Movimiento` en estado `Pendiente` (`Pendiente -> Activo`) asignándole su fecha civil real y conservando su origen y `Cuenta Destino` derivada no editable (`MOV-002`, `MOV-007`, `MOV-010`, `MOV-013`, `MOV-014`).
- **Entradas y resultado:** Recibe el identificador del movimiento `Pendiente`, la fecha civil real de ejecución y la confirmación ante advertencia de duplicado si procede; devuelve el movimiento en estado `Activo` con ciclo asignado, o rechazo íntegro (`MOV-002`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`).
- **Validaciones locales:** Elegibilidad de estado `Pendiente` (`MOV-013`), validez civil e importe (`MOV-002`), preservación de relaciones de origen (`MOV-014`) y atomicidad con rechazo íntegro (`MOV-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-008`..`CIC-012`, `CIC-017`, `CIC-020`, `CIC-022`): `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending` (si la confirmación afecta a ciclos validados); **Cuentas** (`CUE`, `CUE-002`..`CUE-005`, `CUE-008`): `Accounts.GetAccount` para coherencia con fecha de apertura (`MOV-007`), estado y naturaleza; **Transferencias** (`TRA`, `TRA-001`), **Planificación** (`PLA`, `PLA-009`), **Gastos** (`GAS`, `GAS-005`) y **Préstamos y Deudas** (`DEU`, `DEU-003`, `DEU-008`, `DEU-011`) para las restricciones específicas de confirmación. *Reutilización interna:* `Movements.DetectPossibleDuplicate` (`MOV-011`).
- **Requisitos asociados:** `MOV-002`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-014`.

### `Movements.DetectPossibleDuplicate`

- **ID semántico estable y propósito:** `Movements.DetectPossibleDuplicate` — Detectar coincidencias no bloqueantes entre un movimiento o cargo `Split` propuesto y los `Movimiento`s `Activo`s existentes para advertir antes de confirmar el registro (`MOV-011`).
- **Entradas y resultado:** Recibe los datos candidatos del movimiento (o del padre `Split` con su importe total derivado) y, si procede, el identificador excluido en corrección; devuelve el aviso revisable y los movimientos coincidentes (`MOV-011`).
- **Validaciones locales:** Criterios de coincidencia propios de movimientos ordinarios/derivados y de cargos bancarios `Split` sobre movimientos `Activo`s, garantizando carácter estrictamente no bloqueante (`MOV-011`).
- **Dependencias de otros dominios:** Ninguna. *Invocada internamente por:* `Movements.Register`, `Movements.Correct` y `Movements.Confirm`.
- **Requisitos asociados:** `MOV-011`.

### `Movements.ToggleReviewFlag`

- **ID semántico estable y propósito:** `Movements.ToggleReviewFlag` — Activar o desactivar explícitamente la marca opcional y no financiera `Pendiente de revisar` en un `Movimiento` `Pendiente` o `Activo`, con independencia de `CIC-011`, `CIC-022` y entre padre e hijos de un `Split` (`MOV-015`).
- **Entradas y resultado:** Recibe el identificador del movimiento y el valor destino de la marca; devuelve el movimiento actualizado sin alterar estado ni efecto económico, o rechazo íntegro (`MOV-010`, `MOV-013`, `MOV-015`).
- **Validaciones locales:** Elegibilidad de estado (`Pendiente` o `Activo`; rechazo en `Anulado`, `MOV-008`, `MOV-013`, `MOV-015`), independencia individual en `Split` (`MOV-015`) y rechazo íntegro (`MOV-010`).
- **Dependencias de otros dominios:** Ninguna (no posee efecto financiero ni invoca `Cycles.ValidateModificationWindow` ni `Cycles.MarkPending`).
- **Requisitos asociados:** `MOV-008`, `MOV-010`, `MOV-013`, `MOV-015`.

### `Movements.Query`

- **ID semántico estable y propósito:** `Movements.Query` — Exponer la consulta de movimientos y del catálogo cerrado de `Tipo`s/`Subtipo`s, con filtros independientes de estado y `Pendiente de revisar` y metadatos de presentación jerárquica no aditiva (`MOV-003`..`MOV-006`, `MOV-012`..`MOV-015`).
- **Entradas y resultado:** Recibe criterios de filtro (identidad, fechas/ciclo, cuentas, estado incluyendo «Incluir anulados», marca `Pendiente de revisar`, `Tipo`/`Subtipo`, `Agrupador`, `Participante`, `Subcategoría`/`Detalle` o `Partida`) o solicitud del catálogo; devuelve movimientos con sus relaciones y metadatos de presentación sin doble cómputo, o las entradas del catálogo (`MOV-006`, `MOV-012`..`MOV-015`).
- **Validaciones locales:** Exclusión por defecto de `Anulado`s salvo inclusión explícita (`MOV-008`, `MOV-013`), independencia del filtro `Pendiente de revisar` (`MOV-015`), derivación de denominaciones de presentación de `Subtipo`/`Tipo`, jerarquías desplegables `Split`/`Agrupador`, agrupaciones visuales directas no aditivas y referencias a `Agrupador` y `Participante` (`MOV-003`..`MOV-006`, `MOV-012`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Dependencias de otros dominios:** Ninguna (no consume cálculos externos; los consumidores resuelven denominaciones ajenas a `MOV` en sus respectivos propietarios). *Invocada por:* **Ciclos** (`CIC`, `CIC-014`, `CIC-021`), **Cuentas** (`CUE`, `CUE-005`, `CUE-006`, `CUE-008`, `CUE-009`), **Clasificación** (`CLA`, `CLA-004`, `CLA-007`), **Gastos** (`GAS`, `GAS-002`, `GAS-003`), **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-005`), **Inversiones** (`INV`, `INV-002`, `INV-006`), **Préstamos y Deudas** (`DEU`, `DEU-007`..`DEU-010`), **Planificación** (`PLA`, `PLA-004`, `PLA-009`, `PLA-010`, `PLA-012`), **Nómina** (`NOM`, `NOM-005`, `NOM-007`) e **Informes** (`INF`, `INF-003`, `INF-009`, `INF-012`, `INF-014`).
- **Requisitos asociados:** `MOV-003`..`MOV-006`, `MOV-008`, `MOV-012`..`MOV-015`, `MOV-017`, `MOV-018`.

### `Movements.LastActivity`

- **ID semántico estable y propósito:** `Movements.LastActivity` — Derivar en vivo la fecha civil más reciente entre los `Movimiento`s reales en estado `Activo` como indicador estrictamente informativo (`MOV-016`).
- **Entradas y resultado:** Recibe la solicitud de consulta; devuelve la fecha civil de última actividad o la declaración explícita de ausencia de actividad (`MOV-016`).
- **Validaciones locales:** Reglas de inclusión y exclusión sobre movimientos reales `Activo`s (`MOV-013`, `MOV-016`), cálculo en vivo sin persistencia editable, independencia frente a la fecha civil del sistema y tratamiento explícito de ausencia (`MOV-016`).
- **Dependencias de otros dominios:** Ninguna. *Invocada por:* **Ciclos** (`CIC`, `CIC-020`) e **Informes** (`INF`, `INF-001`, `INF-003`).
- **Requisitos asociados:** `MOV-013`, `MOV-016`.

### `Movements.ManageGroupers`

- **ID semántico estable y propósito:** `Movements.ManageGroupers` — Administrar desde el espacio propio de `MOV` el ciclo de vida, atributos heredables, totales derivados y consulta de uso de `Agrupador`es de naturaleza `Normal` y `Compartido` (`MOV-017`).
- **Entradas y resultado:** Recibe la operación (alta, edición, cierre, reapertura, anulación lógica o consulta de uso) y los datos del `Agrupador`; devuelve el `Agrupador` resultante (con aviso no bloqueante ante `Concepto` duplicado si procede), la consulta de uso y totales derivados sin doble cómputo, o rechazo íntegro (`MOV-010`, `MOV-017`).
- **Validaciones locales:** Identidad estable, `Concepto` obligatorio y advertencia de duplicado, `Naturaleza` inmutable, inmutabilidad permanente de `Subcategoría`/`Detalle`/`Partida` con movimientos vinculados (`Activo` o `Anulado`), perímetro permitido, transiciones `Abierto`/`Cerrado`/`Anulado`, bloqueo de anulación con movimientos vinculados, consulta de uso sin sumar tipos distintos ni duplicar `Split` (`MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`).
- **Dependencias de otros dominios:** **Clasificación** (`CLA`, `CLA-001`, `CLA-003`, `CLA-005`, `CLA-007`) para vigencia de `Subcategoría` y obligatoriedad de `Detalle`; **Planificación** (`PLA`, `PLA-001`, `PLA-002`) para elegibilidad de `Partida` y exigencia de reactivación al reabrir si está inactiva; **Préstamos y Deudas** (`DEU`, `DEU-004`, `DEU-008`, `DEU-009`, `DEU-012`) para exclusión de `Partida` ligada a `DEU · Externa`, comprobación de actividad en `DEU · Compartida` al anular y resultados delegados en `Compartido`; **Gastos compartidos** (`GAS-CMP`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`) para cierre/reapertura en cascada y resultados delegados; **Gastos** (`GAS`, `GAS-002`) para totales derivados compatibles. *(Las operaciones de gestión propias del `Agrupador` no marcan ciclos validados según `CIC-011`; el alta de una `Aportación a gasto` voluntaria desde `Normal` se delega en `Movements.Register`, que aplica `Cycles.ValidateModificationWindow` y `Accounts.GetAccount`.)* *Reutilización interna:* `Movements.Query` y `Movements.ManageParticipants`.
- **Requisitos asociados:** `MOV-006`, `MOV-010`, `MOV-014`, `MOV-017`.

### `Movements.ManageParticipants`

- **ID semántico estable y propósito:** `Movements.ManageParticipants` — Administrar el maestro auxiliar de `Participante`s dentro de `MOV` (alta directa o contextual, renombrado, activación/desactivación sin borrado físico), la asociación muchos-a-muchos `Agrupador`–`Participante` y su consulta de uso (`MOV-010`, `MOV-018`).
- **Entradas y resultado:** Recibe la operación solicitada y los datos del `Participante` o del vínculo `(Agrupador, Participante)`; devuelve el `Participante` o asociación resultante, la consulta de uso por identidad estable sin sumar tipos distintos, o rechazo íntegro (`MOV-010`, `MOV-018`).
- **Validaciones locales:** Identidad estable, unicidad estricta de `Nombre` en todo el maestro incluidos `Inactivo`s (`MOV-018`), ciclo de vida sin borrado físico, exigencia de `Participante` `Activo` y `Agrupador` `Abierto` en nuevas asociaciones, ausencia de duplicados `(Agrupador, Participante)`, bloqueo de retirada ante actividad económica vinculada en `MOV` (`MOV-014`, `MOV-018`), alta contextual sin duplicados y consulta de uso sin sumar tipos distintos (`MOV-010`, `MOV-017`, `MOV-018`).
- **Dependencias de otros dominios:** **Préstamos y Deudas** (`DEU`, `DEU-008`, `DEU-012`) para verificar ausencia de actividad económica en el hijo `DEU · Compartida` antes de retirar una asociación `(Agrupador, Participante)` (`MOV-018`). *(No marca ciclos validados según `CIC-011` ni entra en `CIC-022`.)*
- **Requisitos asociados:** `MOV-010`, `MOV-014`, `MOV-017`, `MOV-018`.

## Propiedad de cálculos

- **Estado del `Movimiento` y sus transiciones:** `MOV-013`, `MOV-008`, `MOV-009`.
- **Importe derivado en vivo de un padre `Split`:** suma de hijos `Activo`s (`MOV-002`).
- **Detección de posibles duplicados:** `Movements.DetectPossibleDuplicate` (`MOV-011`).
- **Fecha de última actividad:** `Movements.LastActivity` (`MOV-016`), sin sustituir la fecha civil del sistema (`CIC-020`).
- **Totales compatibles de `Agrupador`:** derivación en vivo sin doble cómputo (`MOV-017`), consumiendo los resultados delegados de `GAS`/`GAS-CMP`/`DEU` cuando proceda.
- **No calcula posiciones bancarias ni `Liquidez`:** `Accounts.GetPosition` y `Accounts.GetLiquidity` (`CUE-006`).
- **No calcula gasto neto, coste común, reparto, obligaciones ni indicadores agregados:** `GAS` (`GAS-002`), `GAS-CMP` (`GAS-CMP-001`), `INV` (`INV-002`..`INV-006`), `DEU` (`DEU-007`), `PLA` (`PLA-004`), `NOM` (`NOM-006`..`NOM-009`), `INF` (`INF-003`, `INF-010`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** consume `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; provee `Movements.LastActivity` y la verificación de hechos en ciclo para `Cycles.CloseAndOpen` y `Cycles.ValidateCycle` (`CIC-003`, `CIC-011`, `CIC-014`, `CIC-017`, `CIC-020`..`CIC-022`, `MOV-002`, `MOV-008`, `MOV-009`, `MOV-016`, `MOV-017`). Los cambios organizativos en `Agrupador`es y `Participante`s no marcan ciclos validados (`CIC-011`).
- **Cuentas (`CUE`):** consume `Accounts.GetAccount` para validar cuentas implicadas y fecha de apertura (`MOV-007`, `CUE-002`..`CUE-005`, `CUE-008`); provee movimientos computables y dependencias activas para `CUE` (`CUE-005`, `CUE-006`, `CUE-008`, `CUE-009`).
- **Clasificación (`CLA`):** `Subcategoría` y `Detalle` en `Gasto`, heredados en `Agrupador` y derivados; provee consulta de uso y verificación de incompatibilidad al reorganizar `Subcategoría`s o cambiar `Requiere Detalle` (`CLA-001`, `CLA-003`..`CLA-007`, `MOV-003`, `MOV-017`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** reconocimiento, gasto neto, devoluciones, financiación coordinada y reparto sobre `Agrupador Compartido` (`GAS-001`..`GAS-003`, `GAS-005`, `GAS-CMP-001`, `GAS-CMP-004`, `GAS-CMP-005`, `GAS-CMP-007`, `MOV-006`, `MOV-017`, `MOV-018`).
- **Ingresos (`ING`) y Transferencias (`TRA`):** reglas económicas y operativas propias sobre la mecánica común (`ING-001`, `TRA-001`, `MOV-006`).
- **Inversiones (`INV`):** operaciones de inversión/recuperación sobre `Cartera de inversión` y `Activo` (`INV-001`, `INV-002`, `INV-006`, `INV-007`, `MOV-003`, `MOV-006`).
- **Préstamos y Deudas (`DEU`):** obligaciones `Externa`, `Interna` y `Compartida`, cuotas, amortizaciones, reposiciones, aportaciones y reembolsos sin introducir nodos `DEU` en `Movimientos` (`DEU-001`, `DEU-003`..`DEU-012`, `MOV-001`, `MOV-006`, `MOV-012`, `MOV-014`, `MOV-017`, `MOV-018`).
- **Planificación (`PLA`):** `Partida` en `Gasto`, generación/anulación de pendientes y exclusividad de destino (`PLA-001`, `PLA-002`, `PLA-004`, `PLA-006`, `PLA-009`, `PLA-010`, `PLA-012`, `MOV-003`, `MOV-013`, `MOV-014`, `MOV-017`).
- **Nómina (`NOM`):** asociación bancaria 1:1 de paga con `Ingreso` (`NOM-005`, `NOM-007`, `MOV-006`, `MOV-009`).
- **Informes (`INF`):** consumo en vivo de movimientos, relaciones, `Agrupador`es, `Participante`s, marca `Pendiente de revisar` y última actividad (`INF-001`, `INF-003`, `INF-009`, `INF-012`, `INF-014`, `MOV-012`, `MOV-015`..`MOV-018`).

## Invariantes (por referencia)

- Naturaleza, identidad estable, fecha civil, importe y estructura común: `MOV-001`..`MOV-005`.
- Catálogo cerrado, exclusión del gasto general y matriz de vínculos: `MOV-006`.
- Coherencia con apertura de cuentas: `MOV-007`.
- Anulación lógica, corrección y atomicidad: `MOV-008`..`MOV-010`.
- Advertencia de posibles duplicados y presentación: `MOV-011`, `MOV-012`.
- Estados, relaciones de origen y pertenencia, marca `Pendiente de revisar` y última actividad: `MOV-013`..`MOV-016`.
- `Agrupador`es (`Normal` y `Compartido`) y maestro auxiliar de `Participante`s: `MOV-017`, `MOV-018`.
