# Planificación (`PLA`)

Requisitos funcionales y reglas vigentes del área de Planificación y del maestro de `Partida`s (modelo **D′**). Las reglas detalladas de financiación y presupuestos se completarán en la consolidación específica de `PLA`.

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

## PLA-003 — No retroactividad de financiación por devoluciones de gasto
Una `Devolución de gasto` y un `Reembolso a participante` (`MOV-009`) no admiten imputación a `Partida` (`CLA-006`) ni generan financiación presupuestaria nueva ni modifican retroactivamente la financiación de ninguna `Partida` o ciclo. El efecto de las variaciones netas de `GRE` en el ciclo de cobro o ejecución sobre el consumo calculado frente a `Presupuesto` cuando el `Gasto` original tenga `Partida` imputada se definirá en la consolidación específica de `PLA` (`CLA-007`).

- [x] Revisado y aprobado por el propietario
