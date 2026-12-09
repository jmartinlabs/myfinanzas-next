# Matriz temporal de criterios — Ola 5 (`CLA`, Clasificación)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC02` (`31 AC`), las reglas de Clasificación de `functional-reference-v5.11.md` (`R1`, `R2`, `P4` y evidencias `E1.2`), los criterios de `SPEC38` y `SPEC27` que afectan a Clasificación, y la evidencia del código V1 (`apps/api/src/clasificacion.ts`, `apps/web/src/Clasificacion.tsx`), tras la aprobación con modificaciones del propietario (`2026-12-09`) sobre [`requirements/clasificacion.md`](../../requirements/clasificacion.md).

## Leyenda de clasificación

- **`CUBIERTO`**: recogido en un requisito vigente de `requirements/clasificacion.md` (`CLA-001`..`CLA-010`, `CLA-013`) o ya cubierto en `CIC`/`INF`.
- **`SUSTITUIDO`**: retirado o reemplazado por un modelo o especificación aprobada posterior (`CLA-006` con modelo **D′**, o `SPEC38`).
- **`NO VIGENTE`**: criterio o regla eliminada por decisión expresa del propietario (sin fotografías de cierre ni huellas; sin motivo obligatorio en modificaciones ni comparaciones de impacto financiero; sin bloqueos rígidos por cierres protegidos; eliminación de `Grupo` y atributos sin sucesor en `Categoría`, `CLA-014` retirado sin sustituto, y estados transitorios de E1.2).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo (`MOV`, `PLA`, `DEU`, `ANT`, `CMP`, `INF`), incluidos los criterios retirados de `CLA` (`CLA-011`, `CLA-012`) cuya funcionalidad se recupera en sus áreas correspondientes.
- **`FUERA DE CLA`**: detalle técnico, infraestructura, migración de esquema SQLite/DDL, idempotencia HTTP, concurrencia optimista, seguridad/MFA/CSRF, copias de seguridad o diseño de pantalla/UI.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ola).

---

## 1. Criterios de `SPEC02` (`31 AC`, `02-clasificacion-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC02 AC-01` | `Acceptance checks` | `CUBIERTO` | `CLA-001`, `CLA-002`, `CLA-003`, `CLA-006` | Alta en dos niveles (`Categoría`, `Subcategoría`) en `CLA` para gastos y `Partida` independiente en `PLA` (`CLA-006`). |
| `SPEC02 AC-02 (unicidad y no reutilización)` | `Acceptance checks` | `CUBIERTO` | `CLA-002` | Identificadores únicos y nunca reutilizables, sin imponer formatos técnicos. |
| `SPEC02 AC-02 (concurrencia y formato >999)` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Diseño` | Generación atómica concurrente y formato técnico de identificadores. |
| `SPEC02 AC-03` | `Acceptance checks` | `CUBIERTO` | `CLA-002`, `CLA-008` | Renombrar conserva ID y refleja nombre vigente en consultas vivas. |
| `SPEC02 AC-04` | `Acceptance checks` | `CUBIERTO` | `CLA-013` | Rechazo íntegro sin escritura parcial ante padre inexistente. |
| `SPEC02 AC-05` | `Acceptance checks` | `CUBIERTO` | `CLA-003`, `CLA-006` | `Categoría` derivada desde `Subcategoría` en `CLA-003`; `Partida` independiente en `PLA` (`CLA-006`), sin copias independientes editables. |
| `SPEC02 AC-06` | `Acceptance checks` | `CUBIERTO` | `CLA-004`, `CLA-005`, `CLA-006`, `CLA-007` | Cada nivel contiene solo sus atributos propios vigentes; planificación en `PLA`. |
| `SPEC02 AC-07` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-004`) | Eliminado el atributo `Grupo` de `Categoría` sin sucesor. |
| `SPEC02 AC-08 (métodos configurables por Categoría)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-011` retirado) | Eliminados los métodos de cálculo configurables por `Categoría`. |
| `SPEC02 AC-08 (reglas económicas y de agregación)` | `Acceptance checks` | `CUBIERTO` | `MOV-005`..`MOV-011`, `INF-005`..`INF-009` | Reglas económicas cubiertas en `MOV` y cálculo vivo en `INF`. |
| `SPEC02 AC-09 (métodos configurables por Categoría)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-011` retirado) | Eliminados los métodos de cálculo configurables por `Categoría`. |
| `SPEC02 AC-09 (reglas económicas y de agregación)` | `Acceptance checks` | `CUBIERTO` | `MOV-005`..`MOV-011`, `MOV-015`, `INF-005`..`INF-009` | Reglas económicas, validaciones y agregación cubiertas en `MOV` e `INF`. |
| `SPEC02 AC-10 (advertencia de duplicados)` | `Acceptance checks` | `CUBIERTO` | `CLA-005`, `CLA-013` | Duplicados de nombre de `Subcategoría` advierten en todo el catálogo sin bloquear. |
| `SPEC02 AC-10 (bloqueo y comparador técnico)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-005`) | Eliminados el bloqueo por duplicado y cualquier prescripción de implementación o comparador técnico. |
| `SPEC02 AC-11` | `Acceptance checks` | `CUBIERTO` | `CLA-010` | Bloqueo de desactivación con descendientes activos identificados; sin desactivación en cascada. |
| `SPEC02 AC-12` | `Acceptance checks` | `CUBIERTO` | `CLA-010` | Desactivación de abajo arriba, consulta histórica de inactivos y reactivación de padre sin reactivar hijos. |
| `SPEC02 AC-13` | `Acceptance checks` | `CUBIERTO` | `CLA-010` | Bloqueo de creación o reactivación bajo padre inactivo; exclusión de inactivos en nuevas selecciones. |
| `SPEC02 AC-14` | `Acceptance checks` | `CUBIERTO` | `CLA-002`, `CLA-010` | Prohibición de borrado físico, fusión o cambio de ID; conservación histórica y relacional. |
| `SPEC02 AC-15 (distinción futuro/histórico y advertencia)` | `Acceptance checks` | `CUBIERTO` | `CLA-008`, `CLA-009`, `CIC-007`, `CIC-008`, `CIC-010` | Separar nueva `Partida` futura de reorganización retroactiva; modificación ordinaria con advertencia simple y marcado de ciclos afectados. |
| `SPEC02 AC-15 (motivo obligatorio y vista comparativa)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-008`, `CIC-009`) | Eliminados el motivo obligatorio en modificaciones y la comparación de impacto financiero. |
| `SPEC02 AC-16 (efecto indirecto en agregados)` | `Acceptance checks` | `CUBIERTO` | `CLA-008`, `CIC-010`, `INF-005` | Cambiar relación de un padre reclasifica y recalcula historia en vivo sin editar filas de Movimientos. |
| `SPEC02 AC-16 (impacto no comprobado en E1.2)` | `Acceptance checks` | `NO VIGENTE` | Estado transitorio E1.2 | Limitación propia de la entrega parcial V1 antes de integrar consumidores. |
| `SPEC02 AC-17` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Concurrencia` | Control de concurrencia optimista (`IMPACT_CHANGED` / revisión) entre vista previa y confirmación. |
| `SPEC02 AC-18` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Pruebas` | Fallo cerrado ante error de lectura del catálogo y protocolo técnico de guard con dobles en E1.2. |
| `SPEC02 AC-19 (recálculo vivo y marcado de ciclos)` | `Acceptance checks` | `CUBIERTO` | `CLA-008`, `CIC-010`, `INF-005` | Efecto inmediato en agregados e informes vivos y marcado de ciclos validados afectados. |
| `SPEC02 AC-19 (fotos intactas y cierres bloqueados)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`INF-005`, `CIC-007`) | Sin fotografías de cierre persistidas ni bloqueo rígido por cierres protegidos. |
| `SPEC02 AC-20` | `Acceptance checks` | `NO VIGENTE` | Estado transitorio E1.2 | Declaración de cobertura parcial sin consumidores instalados en V1; en Next los informes se calculan en vivo (`INF-005`). |
| `SPEC02 AC-21 (vínculo Presupuesto)` | `Acceptance checks` | `SUSTITUIDO` | `CLA-006` | Sustituido por el modelo **D′** (maestro único de Partidas y Presupuestos, sin vínculo independiente a Presupuesto). |
| `SPEC02 AC-21 (vínculo Deuda)` | `Acceptance checks` | `DIFERIDO` | `DEU` | Las reglas de vinculación de `Partida` con `Deudas` se definen en `DEU`. |
| `SPEC02 AC-22 (obligatoriedad en Categoría)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-012` retirado) | Eliminada la obligatoriedad de referencias determinada por `Categoría`. |
| `SPEC02 AC-22 (obligatoriedad en operaciones)` | `Acceptance checks` | `CUBIERTO` | `REF-011` | La obligatoriedad de referencias se consolida en `REF-011` por `Tipo` y `Subtipo` de Movimiento. |
| `SPEC02 AC-23` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-014`) | Retirado `CLA-014` sin sustituto al desaparecer los atributos de `Categoría` cuya ausencia regulaba. |
| `SPEC02 AC-24 (herencia desde Categoría)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-012` retirado) | Eliminada la obligatoriedad de referencias determinada por `Categoría`. |
| `SPEC02 AC-24 (validación y matriz en operaciones)` | `Acceptance checks` | `CUBIERTO` | `REF-011`, `REF-012` | Obligatoriedad y validación operativa consolidadas en `REF-011` y `REF-012` (sin `Tipo` ni fichas en `REF`). |
| `SPEC02 AC-25` | `Acceptance checks` | `DIFERIDO` | `ANT`, `CMP` | Reglas específicas de operaciones de Anticipo y Gasto compartido. |
| `SPEC02 AC-26 (métodos configurables por Categoría)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-011` retirado) | Eliminados los métodos de cálculo configurables por `Categoría`. |
| `SPEC02 AC-26 (reglas de agregación e informes)` | `Acceptance checks` | `DIFERIDO` | `INF`, `CMP`, `PLA` | Reglas económicas, de agregación y ejecución de informes trasladadas a sus áreas. |
| `SPEC02 AC-27` | `Acceptance checks` | `FUERA DE CLA` | `UI / Diseño de pantallas` | Listados, filtros, fichas y formularios en escritorio y móvil. |
| `SPEC02 AC-28` | `Acceptance checks` | `FUERA DE CLA` | `UI / SEG` | Estados de carga, vacío, error, conflicto y sesión caducada. |
| `SPEC02 AC-29` | `Acceptance checks` | `FUERA DE CLA` | `UI / Accesibilidad` | Navegación por teclado, contraste, tema claro y capturas 390/1440. |
| `SPEC02 AC-30` | `Acceptance checks` | `FUERA DE CLA` | `SEG / Seguridad API` | Protección de sesión MFA y CSRF/Origin. |
| `SPEC02 AC-31` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Migración V1` | Actualización transaccional de esquema SQLite v1→v2 y copia/restauración. |

---

## 2. Reglas de `functional-reference-v5.11.md` (`R1`, `R2`, `P4` y evidencias `E1.2`)

| Referencia | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| IDs estables, no reutilizables; nombres editables no claves | `R1` | `CUBIERTO` | `CLA-002` | Identidad estable e inmutable frente a nombres editables, sin imponer formatos técnicos. |
| `Partida` determina `Subcategoría` y `Categoría`; imputación única en `Partida` (ingresos, gastos y amortizaciones) | `R1`, `R2` | `CUBIERTO` | `CLA-001`, `CLA-003` | Cadena única y alcance ampliado a ingresos, gastos y amortizaciones. |
| Vínculo opcional `Presupuesto` (0..1) en `Partida` | `R1` | `SUSTITUIDO` | `CLA-006` | Sustituido por maestro único **D′** en `CLA-006`. |
| Vínculo opcional `Deuda` (0..1) en `Partida` | `R1` | `DIFERIDO` | `DEU` | Las reglas de vinculación con Deudas se definen en `DEU`. |
| `Concepto` y `Nota` son texto libre: no crear catálogo de Conceptos ni clasificar por descripción | `R1`, `R2` | `CUBIERTO` | `CLA-001` | Clasificación exclusivamente por `Partida`; texto libre no clasifica. |
| Fuente de ejecución pertenece al Presupuesto; Referencia tiene tipos específicos | `R1` | `DIFERIDO` | `PLA`, `MOV` | Reglas de ejecución presupuestaria (`PLA`) y tipología de Referencias (`MOV`). |
| `P4`: desactivar/reactivar conservando historia; reorganización frente a nueva Partida; sin versionado de catálogo | `P4` | `CUBIERTO` | `CLA-008`, `CLA-009`, `CLA-010` | Ciclo de vida sin borrado ni versionado general; distinción reorganización vs. cambio de significado. |
| Evidencias `E1.2`: `Grupo` en `Categoría` y `Control` derivado persistido/técnico | `Evidencias E1.2` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-004`, `CLA-005`) | Eliminados `Grupo` y prescripciones técnicas de integridad. |
| Evidencias `E1.2`: métodos `Anual`/`Mensual` y `Referencia obligatoria` en `Categoría` | `Evidencias E1.2` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`CLA-011`, `CLA-012` retirados) | Eliminados de `Categoría` (`CLA-004`). |
| Evidencias `E1.2`: reglas de agregación y exigencia de Referencia en operaciones | `Evidencias E1.2` | `DIFERIDO` | `MOV`, `INF`, `PLA` | Funcionalidad trasladada a Movimientos, Informes y áreas funcionales. |
| Evidencias `E1.2`: atributos de planificación (`Base`, `Esencial`, `Del mes`) fuera de maestros de Clasificación | `Evidencias E1.2` | `CUBIERTO` | `CLA-007` | Reglas de financiación, consumo y planificación definidas en `PLA` sin duplicar el maestro de Partidas. |

---

## 3. Criterios de `SPEC38`, `SPEC27` y evidencia de código V1

| Criterio / Evidencia | Fuente | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 AC-04` (inconsistencias de clasificación en revisión previa) | `SPEC38 §9` | `CUBIERTO` | `CIC-002`, `CIC-003` | La revisión previa al cierre detecta inconsistencias; no se duplica en `CLA`. |
| `SPEC38 AC-06` / `AC-14` (renombrar Partida/entidad con ID estable sin marca pendiente; nombre vigente en vivo) | `SPEC38 §9` | `CUBIERTO` | `CLA-008`, `CIC-010`, `INF-005` | Renombrado refleja nombre vigente en vivo y, al no tener efecto financiero, no marca ciclos. |
| `SPEC38 §3.1/§3.2`, `AC-12`, `AC-13` (`Concepto` no clasifica ni es inerte por nombre si acompaña cambio de Partida) | `SPEC38 §3.1`, `§9` | `CUBIERTO` | `CLA-001`, `CIC-010` | La clasificación se resuelve exclusivamente por `Partida → Subcategoría → Categoría`, nunca por texto libre. |
| `SPEC38 AC-55` (409 `IMPACT_CHANGED` entre preview y confirmar) | `SPEC38 §9` | `FUERA DE CLA` | `Infra / Concurrencia` | Control técnico de concurrencia optimista. |
| `SPEC27 T2` / `AC-06` (versiones de nombre en fotografía inmutable y motivo obligatorio) | `SPEC27` | `SUSTITUIDO` | `SPEC38`, `INF-005`, `CIC-008`, `CIC-009` | Sustituido por cálculo en vivo sin fotografías ni versiones de nombre ni motivo en modificaciones. |
| `clasificacion.ts`: bloqueo de cambio de vínculo `Deuda` en `Partida` con movimientos | V1 código (`L272-281`) | `DIFERIDO` | `DEU` | Las reglas de vinculación con Deudas y sus bloqueos se definen en `DEU`. |
| `clasificacion.ts`: bloqueo de desactivación de `Partida` usada en planificación activa (`D'`) | V1 código (`L680-710`) | `DIFERIDO` | `PLA` | La protección específica de líneas de planificación activa pertenece a Planificación (`PLA`); `CLA-010` exige resolver dependencias activas. |
| `clasificacion.ts`: sin fusión de entidades de clasificación | V1 código / `SPEC02` | `CUBIERTO` | `CLA-010` | No se eliminan ni fusionan elementos de clasificación. |

---

## 4. Recuento de cobertura

| Clasificación | Filas |
| --- | ---: |
| `CUBIERTO` | 27 |
| `SUSTITUIDO` | 3 |
| `NO VIGENTE` | 14 |
| `DIFERIDO` | 8 |
| `FUERA DE CLA` | 9 |
| `HUECO` | 0 |
| **Total** | **61** |

- **Criterios diferidos a otras áreas (`8` filas):** `MOV` (`R1` Referencias), `MOV`/`INF`/`PLA` (evidencias `E1.2` agregación y exigencia de Referencia), `INF`/`CMP`/`PLA` (`SPEC02 AC-26`), `DEU` (`SPEC02 AC-21` Deuda, `R1` Deuda, `clasificacion.ts` vínculo Deuda), `ANT`/`CMP` (`SPEC02 AC-25`), `PLA` (`R1` ejecución presupuestaria, `clasificacion.ts` planificación activa `D'`).
- **Pendientes de decisión:** `0`.
- **Huecos:** `0`.
