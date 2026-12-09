# Matriz temporal de criterios — Ola 5 (`CLA`, Clasificación)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC02` (`31 AC`), las reglas de Clasificación de `functional-reference-v5.11.md` (`R1`, `R2`, `P4` y evidencias `E1.2`), los criterios de `SPEC38` y `SPEC27` que afectan a Clasificación, y la evidencia del código V1 (`apps/api/src/clasificacion.ts`, `apps/web/src/Clasificacion.tsx`).

## Leyenda de clasificación

- **`CUBIERTO`**: recogido en un requisito de `requirements/clasificacion.md` (`CLA-001`..`CLA-014`) o ya cubierto en `CIC`/`INF`.
- **`SUSTITUIDO`**: retirado o reemplazado por una especificación posterior aprobada (`SPEC38`).
- **`NO VIGENTE`**: criterio o regla descartada por decisión expresa del propietario (sin fotografías de cierre ni huellas; sin motivo obligatorio en modificaciones ni comparaciones de impacto financiero; sin bloqueos rígidos por cierres protegidos; y estados transitorios propios de la entrega parcial E1.2 en V1).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo (`MOV`, `PLA`, `DEU`, `ANT`, `CMP`, `INF`).
- **`FUERA DE CLA`**: detalle técnico, infraestructura, migración de esquema SQLite/DDL, idempotencia HTTP, concurrencia optimista, seguridad/MFA/CSRF, copias de seguridad o diseño de pantalla/UI.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ola).

---

## 1. Criterios de `SPEC02` (`31 AC`, `02-clasificacion-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC02 AC-01` | `Acceptance checks` | `CUBIERTO` | `CLA-001`, `CLA-002`, `CLA-003` | Alta en los tres niveles (`Categoría`, `Subcategoría`, `Partida`) con ID estable y cadena única por ID. |
| `SPEC02 AC-02 (unicidad y no reutilización)` | `Acceptance checks` | `CUBIERTO` | `CLA-002` | Identificadores únicos y nunca reutilizables. |
| `SPEC02 AC-02 (concurrencia y formato >999)` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Diseño` | Generación atómica concurrente y extensión numérica de prefijos. |
| `SPEC02 AC-03` | `Acceptance checks` | `CUBIERTO` | `CLA-002`, `CLA-008` | Renombrar conserva ID y refleja nombre vigente en consultas vivas. |
| `SPEC02 AC-04` | `Acceptance checks` | `CUBIERTO` | `CLA-013` | Rechazo íntegro sin escritura parcial ante padre inexistente. |
| `SPEC02 AC-05` | `Acceptance checks` | `CUBIERTO` | `CLA-003`, `CLA-006` | `Categoría` derivada desde `Subcategoría` en `Partida`, sin copias independientes editables. |
| `SPEC02 AC-06` | `Acceptance checks` | `CUBIERTO` | `CLA-004`, `CLA-005`, `CLA-006`, `CLA-007` | Cada nivel contiene solo sus atributos propios; `Base`, `Esencial` y `Del mes` no pertenecen a Clasificación. |
| `SPEC02 AC-07` | `Acceptance checks` | `CUBIERTO` | `CLA-004` | `Grupo` opcional como texto libre descriptivo sin maestro adicional ni efecto económico. |
| `SPEC02 AC-08` | `Acceptance checks` | `CUBIERTO` | `CLA-004`, `CLA-011` | Independencia entre `Cálculo anual` y `Cálculo mensual`; `No aplica` es valor explícito sin importe calculado. |
| `SPEC02 AC-09` | `Acceptance checks` | `CUBIERTO` | `CLA-013` | Rechazo íntegro de valores ajenos a los dominios de cálculo sin conversión implícita a `No aplica`. |
| `SPEC02 AC-10` | `Acceptance checks` | `CUBIERTO` | `CLA-005` | Unicidad global de nombre en `Subcategoría` sin distinguir mayúsculas, preservando tildes, espacios y `*`/`?` literales; integridad derivada no persistida. |
| `SPEC02 AC-11` | `Acceptance checks` | `CUBIERTO` | `CLA-010` | Bloqueo de desactivación con descendientes activos identificados; sin desactivación en cascada. |
| `SPEC02 AC-12` | `Acceptance checks` | `CUBIERTO` | `CLA-010` | Desactivación de abajo arriba, consulta histórica de inactivos y reactivación de padre sin reactivar hijos. |
| `SPEC02 AC-13` | `Acceptance checks` | `CUBIERTO` | `CLA-010` | Bloqueo de creación o reactivación bajo padre inactivo; exclusión de inactivos en nuevas selecciones. |
| `SPEC02 AC-14` | `Acceptance checks` | `CUBIERTO` | `CLA-002`, `CLA-010` | Prohibición de borrado físico, fusión o cambio de ID; conservación histórica y relacional. |
| `SPEC02 AC-15 (distinción futuro/histórico y advertencia)` | `Acceptance checks` | `CUBIERTO` | `CLA-008`, `CLA-009`, `CIC-007`, `CIC-008`, `CIC-010` | Separar nueva `Partida` futura de corrección retroactiva; modificación ordinaria con advertencia simple y marcado de ciclos afectados. |
| `SPEC02 AC-15 (motivo obligatorio y vista comparativa)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-008`, `CIC-009`) | Eliminados el motivo obligatorio en modificaciones y la comparación de impacto financiero. |
| `SPEC02 AC-16 (efecto indirecto en agregados)` | `Acceptance checks` | `CUBIERTO` | `CLA-008`, `CLA-011`, `CIC-010` | Cambiar relación o criterio de un padre reclasifica y recalcula historia en vivo sin editar filas de Movimientos. |
| `SPEC02 AC-16 (impacto no comprobado en E1.2)` | `Acceptance checks` | `NO VIGENTE` | Estado transitorio E1.2 | Limitación propia de la entrega parcial V1 antes de integrar consumidores. |
| `SPEC02 AC-17` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Concurrencia` | Control de concurrencia optimista (`IMPACT_CHANGED` / revisión) entre vista previa y confirmación. |
| `SPEC02 AC-18` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Pruebas` | Fallo cerrado ante error de lectura del catálogo y protocolo técnico de guard con dobles en E1.2. |
| `SPEC02 AC-19 (recálculo vivo y marcado de ciclos)` | `Acceptance checks` | `CUBIERTO` | `CLA-011`, `CIC-010`, `INF-005` | Efecto inmediato en agregados e informes vivos y marcado de ciclos validados afectados. |
| `SPEC02 AC-19 (fotos intactas y cierres bloqueados)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`INF-005`, `CIC-007`) | Sin fotografías de cierre persistidas ni bloqueo rígido por cierres protegidos. |
| `SPEC02 AC-20` | `Acceptance checks` | `NO VIGENTE` | Estado transitorio E1.2 | Declaración de cobertura parcial sin consumidores instalados en V1; en Next los informes se calculan en vivo (`INF-005`). |
| `SPEC02 AC-21` | `Acceptance checks` | `CUBIERTO` | `CLA-006` | `Partida` válida sin vínculos obligatorios a `Presupuesto` ni `Deuda`. |
| `SPEC02 AC-22` | `Acceptance checks` | `CUBIERTO` | `CLA-004`, `CLA-013` | Alta de `Categoría` exige elección explícita `Sí`/`No` en `Referencia obligatoria`, sin valor predeterminado `No`. |
| `SPEC02 AC-23` | `Acceptance checks` | `CUBIERTO` | `CLA-014` | Preservación de ausencia histórica (`Sin informar`) al editar otros atributos, sin convertirla en `No` ni `No aplica`. |
| `SPEC02 AC-24 (herencia de exigencia)` | `Acceptance checks` | `CUBIERTO` | `CLA-012` | Herencia de `Referencia obligatoria` desde `Categoría` vía `Partida` para gastos y amortizaciones de deuda. |
| `SPEC02 AC-24 (validación y matriz de tipos)` | `Acceptance checks` | `DIFERIDO` | `MOV` | Validación operativa del movimiento y correspondencia de tipos de Referencia. |
| `SPEC02 AC-25` | `Acceptance checks` | `DIFERIDO` | `ANT`, `CMP` | Reglas específicas de operaciones de Anticipo y Gasto compartido. |
| `SPEC02 AC-26 (regla de agregación por método)` | `Acceptance checks` | `CUBIERTO` | `CLA-011` | Semántica de los métodos `Cálculo anual` y `Cálculo mensual` en los agregados e informes. |
| `SPEC02 AC-26 (cálculo de cada informe)` | `Acceptance checks` | `DIFERIDO` | `INF`, `CMP`, `PLA` | Ejecución concreta de informes anuales, mensuales y neto compartido. |
| `SPEC02 AC-27` | `Acceptance checks` | `FUERA DE CLA` | `UI / Diseño de pantallas` | Listados, filtros, fichas y formularios en escritorio y móvil. |
| `SPEC02 AC-28` | `Acceptance checks` | `FUERA DE CLA` | `UI / SEG` | Estados de carga, vacío, error, conflicto y sesión caducada. |
| `SPEC02 AC-29` | `Acceptance checks` | `FUERA DE CLA` | `UI / Accesibilidad` | Navegación por teclado, contraste, tema claro y capturas 390/1440. |
| `SPEC02 AC-30` | `Acceptance checks` | `FUERA DE CLA` | `SEG / Seguridad API` | Protección de sesión MFA y CSRF/Origin. |
| `SPEC02 AC-31` | `Acceptance checks` | `FUERA DE CLA` | `Infra / Migración V1` | Actualización transaccional de esquema SQLite v1→v2 y copia/restauración. |

---

## 2. Reglas de `functional-reference-v5.11.md` (`R1`, `R2`, `P4` y evidencias `E1.2`)

| Referencia | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| IDs `CATxxx`/`SUBxxx`/`PARxxx` estables, no reutilizables; nombres editables no claves | `R1` | `CUBIERTO` | `CLA-002` | Identidad estable e inmutable frente a nombres editables. |
| `Partida` determina `Subcategoría`, `Categoría` y opcionalmente `Presupuesto` y `Deuda` (0..1); gasto sin Presupuesto | `R1` | `CUBIERTO` | `CLA-003`, `CLA-006` | Cadena única y vínculos opcionales en `Partida`. |
| `Concepto` y `Nota` son texto libre: no crear catálogo de Conceptos ni clasificar por descripción | `R1`, `R2` | `CUBIERTO` | `CLA-001` | Clasificación exclusivamente por `Partida`; texto libre no clasifica ni altera tipo económico. |
| Fuente de ejecución pertenece al Presupuesto; Referencia tiene tipos específicos | `R1` | `DIFERIDO` | `PLA`, `MOV` | Reglas de ejecución presupuestaria y tipología de Referencias. |
| `P4`: desactivar/reactivar conservando historia; corrección histórica frente a nueva Partida; sin versionado de catálogo | `P4` | `CUBIERTO` | `CLA-008`, `CLA-009`, `CLA-010` | Ciclo de vida sin borrado ni versionado general; distinción futuro vs. retroactivo. |
| Evidencias `E1.2`: `Grupo`, métodos `Anual`/`Mensual`, `Control` derivado, `Referencia obligatoria`, atributos de `PLA` fuera | `Evidencias E1.2` | `CUBIERTO` | `CLA-004`, `CLA-005`, `CLA-007`, `CLA-011`, `CLA-012` | Recogidas todas las reglas contrastadas de los tres niveles. |

---

## 3. Criterios de `SPEC38`, `SPEC27` y evidencia de código V1

| Criterio / Evidencia | Fuente | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 AC-04` (inconsistencias de clasificación en revisión previa) | `SPEC38 §9` | `CUBIERTO` | `CIC-002`, `CIC-003` | La revisión previa al cierre detecta inconsistencias; no se duplica en `CLA`. |
| `SPEC38 AC-06` / `AC-14` (renombrar Partida/entidad con ID estable sin marca pendiente; nombre vigente en vivo) | `SPEC38 §9` | `CUBIERTO` | `CLA-008`, `CIC-010`, `INF-005` | Renombrado refleja nombre vigente en vivo y, al no tener efecto financiero, no marca ciclos. |
| `SPEC38 §3.1/§3.2`, `AC-12`, `AC-13` (`Concepto` no clasifica ni es inerte por nombre si acompaña cambio de Partida) | `SPEC38 §3.1`, `§9` | `CUBIERTO` | `CLA-001`, `CIC-010` | La clasificación se resuelve exclusivamente por `Partida → Subcategoría → Categoría`, nunca por texto libre (`Concepto`/`Nota`). |
| `SPEC38 AC-55` (409 `IMPACT_CHANGED` entre preview y confirmar) | `SPEC38 §9` | `FUERA DE CLA` | `Infra / Concurrencia` | Control técnico de concurrencia optimista. |
| `SPEC27 T2` / `AC-06` (versiones de nombre en fotografía inmutable y motivo obligatorio) | `SPEC27` | `SUSTITUIDO` | `SPEC38`, `INF-005`, `CIC-008`, `CIC-009` | Sustituido por cálculo en vivo sin fotografías ni versiones de nombre ni motivo en modificaciones. |
| `clasificacion.ts`: bloqueo de cambio de vínculo `Deuda` en `Partida` con movimientos | V1 código (`L272-281`) | `CUBIERTO` | `CLA-009` | No se puede cambiar el vínculo `Deuda` de una `Partida` ya utilizada en movimientos; requiere nueva `Partida`. |
| `clasificacion.ts`: bloqueo de desactivación de `Partida` usada en planificación activa (`D'`) | V1 código (`L680-710`) | `DIFERIDO` | `PLA` | La protección específica de líneas de planificación activa pertenece a Planificación (`PLA`); `CLA-010` exige resolver dependencias activas. |
| `clasificacion.ts`: sin fusión de entidades de clasificación | V1 código / `SPEC02` | `CUBIERTO` | `CLA-010` | No se eliminan ni fusionan elementos de clasificación. |

---

## 4. Recuento de cobertura

| Clasificación | Filas |
| --- | ---: |
| `CUBIERTO` | 32 |
| `SUSTITUIDO` | 1 |
| `NO VIGENTE` | 4 |
| `DIFERIDO` | 5 |
| `FUERA DE CLA` | 9 |
| `HUECO` | 0 |
| **Total** | **51** |

- **Criterios diferidos a otras áreas (`5`):** `MOV` (`SPEC02 AC-24` validación operativa y matriz de tipos de Referencia), `ANT`/`CMP` (`SPEC02 AC-25` reglas específicas de Anticipos y Compartidos), `INF`/`CMP`/`PLA` (`SPEC02 AC-26` ejecución de cada informe), `PLA`/`MOV` (`R1` fuente de ejecución presupuestaria y tipología de Referencias) y `PLA` (`clasificacion.ts` protección de `Partida` en planificación activa; además de `SPEC02 AC-06` que confirma `Base`/`Esencial`/`Del mes` en `PLA`).
- **Pendientes de decisión:** `0`.
- **Huecos:** `0`.
