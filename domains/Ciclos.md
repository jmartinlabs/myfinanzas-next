# Dominio: Ciclos

**Estado:** Fase 1 (piloto detallado para validación de formato y granularidad), alineado con `main@723aaef9`.
**Requisitos cubiertos:** `CIC-001`..`CIC-022` (`22` requisitos vigentes).

## Propósito

Delimitar los periodos financieros del producto mediante un maestro único, proveer la referencia temporal del sistema y sus parámetros globales, gobernar el cierre y apertura conjunta de ciclos, resolver la pertenencia de hechos por fecha, evaluar la ventana de modificación y ejecutar la validación, revalidación y marcado informativo de revisión.

## Entidades y conceptos del dominio

- **Ciclo:** identidad estable, fecha de inicio inmutable, fecha de fin derivada, estado temporal (`Abierto` / `Cerrado`), estado de validación (`Sin validar` / `Validado` / `Pendiente de revisión`) y mes financiado (`CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`).
- **Historial de validaciones:** registro inmutable de actos de validación y revalidación (`CIC-007`, `CIC-010`).
- **Referencia temporal del sistema:** fecha civil y zona horaria del producto (`CIC-020`).
- **Parámetros globales de ciclo:** día límite para el mes financiado (`CIC-015`) y duración provisional del ciclo abierto (`CIC-016`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/ciclos.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Cycles.CreateCycle` | Crear primer ciclo | Alta manual del primer ciclo en el maestro vacío | `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020` |
| `Cycles.CloseAndOpen` | Cerrar y abrir ciclo | Cierre del ciclo abierto, validación definitiva y apertura atómica del siguiente | `CIC-001`..`CIC-007`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`, `CIC-022` |
| `Cycles.ValidateCycle` | Validar o revalidar ciclo | Revisión previa de solo lectura, comprobación bancaria, validación de cerrados migrados, revalidación e historial | `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021` |
| `Cycles.MarkPending` | Evaluar y marcar pendiente de revisión | Advertencia previa cancelable y marcado informativo de ciclos validados afectados por cambios financieros | `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012` |
| `Cycles.ResolveCycle` | Resolver ciclo | Asignación automática por fecha civil y determinación del ciclo actual | `CIC-017`, `CIC-020` |
| `Cycles.ValidateModificationWindow` | Validar ventana | Evaluación de la ventana permitida para operaciones económicas directas sobre Movimientos | `CIC-017`, `CIC-020`, `CIC-022` |
| `Cycles.CycleTimeline` | Consultar línea temporal | Duración real y provisional, corte, días transcurridos, aviso de superación y ciclo sin hechos | `CIC-016`, `CIC-020`, `CIC-021` |
| `Cycles.ConfigureParameters` | Configurar parámetros globales | Actualización del día límite del mes financiado y de la duración provisional del ciclo abierto | `CIC-015`, `CIC-016`, `CIC-019` |

### `Cycles.CreateCycle`

- **ID semántico estable y propósito:** `Cycles.CreateCycle` — Dar de alta manualmente el primer ciclo cuando el maestro está vacío, fijando el inicio del seguimiento financiero.
- **Entradas y resultado:** Recibe la fecha civil de inicio y, si procede, la decisión sobre el borrador anticipado; devuelve el primer ciclo creado en estado `Abierto` / `Sin validar` con su mes financiado derivado, o rechazo íntegro sin efectos parciales.
- **Validaciones locales:** Maestro vacío (sin ciclos previos ni altas posteriores por esta vía); fecha civil real y no posterior a la referencia temporal del sistema (`CIC-020`); determinación válida, única y ordenada del mes financiado; rechazo íntegro ante invalidez.
- **Dependencias de otros dominios:** **Planificación** (`PLA`, `PLA-013`) para resolver de forma atómica el borrador anticipado si existe.
- **Requisitos asociados:** `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`.

### `Cycles.CloseAndOpen`

- **ID semántico estable y propósito:** `Cycles.CloseAndOpen` — Ejecutar en una única operación indivisible la validación definitiva y cierre del ciclo abierto junto con la apertura del ciclo siguiente.
- **Entradas y resultado:** Recibe la solicitud de cierre del ciclo abierto, la confirmación de validación (con los importes bancarios de contraste y la decisión sobre advertencias), la fecha de inicio propuesta o elegida para el siguiente ciclo y, si procede, la decisión sobre el borrador anticipado; devuelve el ciclo anterior cerrado y validado (con su fecha de fin derivada e historial registrado) y el nuevo ciclo abierto, o conserva el estado previo intacto ante cancelación o fallo.
- **Validaciones locales:** Existencia de un ciclo `Abierto`; superación de condiciones bloqueantes de validación; validez civil, orden estricto y ausencia de futuro en la fecha de inicio elegida; unicidad y orden cronológico del mes financiado; revisión de comprobación bancaria si el corte derivado varía; rechazo íntegro y atomicidad ante cualquier fallo o cancelación.
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-004`, `CUE-006`) para consultar cuentas sujetas a comprobación bancaria y sus saldos al corte; **Movimientos** (`MOV`, `MOV-016`, `MOV-017`) para verificar que el intervalo previo al inicio elegido esté limpio; **Planificación** (`PLA`, `PLA-008`, `PLA-013`) para advertir sobre planificación no confirmada y resolver atómicamente el borrador anticipado; **Préstamos y Deudas** (`DEU`, `DEU-002`, `DEU-009`) para advertir y activar la situación derivada de caducidad al cierre.
- **Requisitos asociados:** `CIC-001`..`CIC-007`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`, `CIC-022`.

### `Cycles.ValidateCycle`

- **ID semántico estable y propósito:** `Cycles.ValidateCycle` — Preparar la revisión previa de solo lectura y registrar la validación inicial (incluida la de ciclos cerrados migrados) o la revalidación expresa e independiente de un ciclo, manteniendo su historial inmutable.
- **Entradas y resultado:** Recibe el identificador del ciclo, la modalidad (revisión previa, validación o revalidación), los importes bancarios reales de contraste cuando correspondan, la confirmación humana del revisor y el motivo obligatorio en revalidaciones; devuelve el diagnóstico de incidencias y advertencias o el nuevo estado de validación con la entrada añadida al historial inmutable (o error explícito si no puede determinarse de forma íntegra).
- **Validaciones locales:** Compatibilidad con el estado temporal y de validación permitido; ventana temporal cerrada ya transcurrida para validar o revalidar ciclos cerrados; motivo obligatorio únicamente al revalidar; fecha de corte coherente según ciclo abierto o cerrado; no persistencia de importes bancarios de contraste; rechazo ante imposibilidad de determinar el estado de forma íntegra.
- **Dependencias de otros dominios:** **Cuentas** (`CUE`, `CUE-004`, `CUE-006`) para obtener las cuentas `Efectivo` marcadas para comprobación y sus saldos calculados a la misma fecha de corte; **Planificación** (`PLA`, `PLA-008`) para advertir sobre ausencia de planificación o estado `Borrador`; **Movimientos** (`MOV`, `MOV-017`) y demás fuentes aplicables con hechos registrados en el ciclo para comprobar coherencia y declaración de ciclo sin hechos (`CIC-021`).
- **Requisitos asociados:** `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021`.

### `Cycles.MarkPending`

- **ID semántico estable y propósito:** `Cycles.MarkPending` — Emitir la advertencia simple previa a modificar datos de un ciclo validado y aplicar el marcado informativo `Pendiente de revisión` sobre los ciclos validados afectados directa o indirectamente por cambios con efecto financiero propio.
- **Entradas y resultado:** Recibe la naturaleza de la operación (con indicación de si conlleva efecto financiero propio o incertidumbre) y el conjunto de ciclos afectados; devuelve la advertencia previa cancelable o actualiza a `Pendiente de revisión` los ciclos en estado `Validado` afectados, sin reabrir ciclos, sin alterar los ciclos en `Sin validar` y sin registrar evento en el historial de validaciones.
- **Validaciones locales:** Distinción entre operaciones con impacto financiero propio y cambios organizativos o de catálogo excluidos; preservación del estado `Sin validar` en ciclos cerrados migrados; comportamiento conservador ante incertidumbre; carácter informativo no bloqueante del estado `Pendiente de revisión`; ausencia de motivo obligatorio y de comparación completa antes/después.
- **Dependencias de otros dominios:** Invocada por los dominios que ejecutan cambios con efecto financiero propio —**Cuentas** (`CUE-009`), **Movimientos** (`MOV-008`, `MOV-009`), **Gastos** (`GAS-002`, `GAS-003`), **Inversiones** (`INV-003`), **Préstamos y Deudas** (`DEU-007`, `DEU-008`, `DEU-011`, `DEU-012`) y **Planificación** (`PLA-004`, `PLA-009`, `PLA-010`, `PLA-012`)—; no consulta cálculos ajenos para decidir el marcado.
- **Requisitos asociados:** `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`.

### `Cycles.ResolveCycle`

- **ID semántico estable y propósito:** `Cycles.ResolveCycle` — Determinar automáticamente a qué ciclo pertenece una fecha civil real y cuál es el ciclo actual según la referencia temporal del sistema.
- **Entradas y resultado:** Recibe una fecha civil (o solicita la resolución del ciclo actual); devuelve el identificador del ciclo correspondiente o la ausencia de ciclo asignable / ciclo actual cuando la fecha es anterior al primer inicio o el maestro está vacío.
- **Validaciones locales:** Validez civil de la fecha consultada; pertenencia inclusiva en la única ventana cronológica contigua del maestro completo (sin vínculo manual).
- **Dependencias de otros dominios:** Ninguna; se resuelve íntegramente con el maestro de ciclos y la referencia temporal del sistema.
- **Requisitos asociados:** `CIC-017`, `CIC-020`.

### `Cycles.ValidateModificationWindow`

- **ID semántico estable y propósito:** `Cycles.ValidateModificationWindow` — Verificar si la fecha (o el par origen/destino al cambiar fecha) de una operación económica directa sobre Movimientos cae dentro de la ventana temporal permitida respecto al ciclo actual.
- **Entradas y resultado:** Recibe la fecha afectada (o fechas de origen y destino) y el tipo de restricción aplicable (ventana ordinaria o solo ciclo actual); devuelve la autorización o rechazo con el motivo y la fecha de corte vigente.
- **Validaciones locales:** Resolución del ciclo de cada fecha implicada frente al ciclo actual obtenido de la referencia temporal del sistema; comprobación de pertenencia a la ventana admitida (o exclusivamente al ciclo actual cuando aplique), sin excepciones ni reaperturas.
- **Dependencias de otros dominios:** Ninguna para evaluar la regla temporal; las operaciones incluidas o excluidas se rigen en sus dominios propietarios (**Movimientos** `MOV-008`, `MOV-009`, `MOV-013`, `MOV-015`, `MOV-017`, `MOV-018`; **Gastos** `GAS-003`, `GAS-005`; **Gastos compartidos** `GAS-CMP-007`; **Préstamos y Deudas** `DEU-002`, `DEU-008`, `DEU-009`, `DEU-011`, `DEU-012`; **Clasificación** `CLA-007`; **Inversiones** `INV-003`, `INV-007`; **Planificación** `PLA-008`, `PLA-009`).
- **Requisitos asociados:** `CIC-017`, `CIC-020`, `CIC-022`.

### `Cycles.CycleTimeline`

- **ID semántico estable y propósito:** `Cycles.CycleTimeline` — Calcular y exponer la línea temporal de cada ciclo: duración real o proyección provisional, corte aplicable, días transcurridos, aviso informativo de superación y declaración de ciclo sin hechos registrados.
- **Entradas y resultado:** Recibe el identificador del ciclo (o solicitud sobre el ciclo actual); devuelve su ventana, duración real o provisional, días transcurridos y restantes previstos (sin valores negativos), indicador de superación no bloqueante y, cuando se solicite, si el ciclo carece de hechos registrados (o imposibilidad de declararlo ante fallo de alguna fuente).
- **Validaciones locales:** Diferenciación entre ciclo cerrado y ciclo abierto respecto al corte aplicable; aplicación del parámetro global de duración provisional únicamente al ciclo abierto sin cerrarlo automáticamente; rechazo de declaración de ciclo sin hechos cuando alguna fuente aplicable falle o no pueda consultarse.
- **Dependencias de otros dominios:** **Movimientos** (`MOV-016`, `MOV-017`, incluidas compras de terceros activas) y demás fuentes aplicables con hechos asignables al ciclo para determinar si existen hechos registrados (`CIC-021`).
- **Requisitos asociados:** `CIC-016`, `CIC-020`, `CIC-021`.

### `Cycles.ConfigureParameters`

- **ID semántico estable y propósito:** `Cycles.ConfigureParameters` — Consultar y actualizar los parámetros globales de `CIC` (día límite del mes financiado y duración provisional del ciclo abierto) sin alterar ciclos ya creados.
- **Entradas y resultado:** Recibe el nuevo valor del día límite global y/o de la duración provisional del ciclo abierto; devuelve la configuración vigente actualizada o el rechazo íntegro sin efectos parciales.
- **Validaciones locales:** Rango y validez estructural de ambos parámetros; no retroactividad (no recalcula mes financiado de ciclos existentes, incluido el abierto, ni altera estados de validación); rechazo íntegro sin correcciones automáticas ante valores inválidos.
- **Dependencias de otros dominios:** Ninguna.
- **Requisitos asociados:** `CIC-015`, `CIC-016`, `CIC-019`.

## Propiedad de cálculos

- Fecha de fin derivada (`CIC-014`).
- Mes financiado en la creación (`CIC-015`).
- Duración real, proyección provisional, días transcurridos y restantes (`CIC-016`, `CIC-020`).
- Asignación de ciclo por fecha y determinación del ciclo actual (`CIC-017`, `CIC-020`).
- Ventana de modificación y fecha de corte (`CIC-022`).
- Estado de validación y declaración de ciclo sin hechos registrados (`CIC-006`, `CIC-011`, `CIC-012`, `CIC-021`).
- No calcula la fecha de última actividad: `MOV` (`MOV-016`, `CIC-020`).
- No calcula saldos bancarios ni posiciones: `Accounts.GetPosition` (`CUE-006`, `CIC-005`).

## Relaciones con otros dominios

- **Cuentas (`CUE`):** frontera inicial del seguimiento (`CIC-013`, `CIC-017`, `CUE-005`), cuentas `Efectivo` sujetas a comprobación bancaria al validar o revalidar (`CIC-005`, `CUE-004`, `CUE-006`) y marcado ante modificaciones financieras (`CUE-009`).
- **Movimientos (`MOV`):** consume `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; provee `MOV-016` y la verificación de hechos en ciclo cerrado/abierto, incluidas compras de terceros (`CIC-011`, `CIC-014`, `CIC-017`, `CIC-020`..`CIC-022`, `MOV-017`). Los cambios organizativos en `Agrupador`es (`MOV-017`) y `Participantes` (`MOV-018`) no marcan ciclos validados (`CIC-011`).
- **Planificación (`PLA`):** ventana, línea temporal, separación de editabilidad frente a validación, advertencia por planificación ausente o en `Borrador` y resolución atómica del borrador anticipado al crear o abrir ciclo (`CIC-003`, `CIC-008`, `CIC-014`, `CIC-022`, `PLA-008`, `PLA-013`).
- **Gastos (`GAS`) y Gastos compartidos (`GAS-CMP`):** consumen `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow`, y notifican cambios financieros mediante `Cycles.MarkPending` (`GAS-002`, `GAS-003`, `GAS-005`, `CIC-011`, `CIC-022`). Los ajustes del acuerdo de reparto (`GAS-CMP-007`) no marcan ciclos validados (`CIC-011`).
- **Préstamos y Deudas (`DEU`):** ventana para operaciones sobre `DEU · Interna` y derivadas (`CIC-022`, `DEU-008`, `DEU-011`, `DEU-012`), advertencia y paso a situación derivada `Caducado` al cierre efectivo del ciclo (`CIC-014`, `DEU-002`, `DEU-009`) y marcado selectivo según tipo de cambio (`CIC-011`).
- **Inversiones (`INV`):** consumo de inicio del seguimiento (`CIC-013`), valoraciones manuales sujetas a `CIC-009` y `CIC-011` (`INV-003`), y catálogo auxiliar de `Activos` excluido de `CIC-011` y `CIC-022` (`INV-007`).
- **Clasificación (`CLA`):** los cambios organizativos en `Categoría`, `Subcategoría` y `Detalle` no marcan ciclos validados ni entran en `CIC-022` (`CLA-004`, `CLA-007`, `CIC-011`, `CIC-022`).
- **Nómina (`NOM`) e Informes (`INF`):** consumen delimitación temporal, ciclo actual, mes financiado, línea temporal y estados de validación (`CIC-015`, `CIC-016`, `CIC-020`, `NOM-003`, `NOM-006`, `INF-001`, `INF-003`, `INF-005`).

## Invariantes (por referencia)

- Validación, comprobación bancaria, estados e historial: `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021`.
- Modificaciones en ciclos validados y marcado pendiente: `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`.
- Maestro, vías de creación, cierre y apertura conjunta, inmutabilidad y fechas: `CIC-013`..`CIC-015`, `CIC-018`.
- Rechazo íntegro: `CIC-019`.
- Tiempo, duración y asignación: `CIC-016`, `CIC-017`, `CIC-020`.
- Ventana de modificación: `CIC-022`.
