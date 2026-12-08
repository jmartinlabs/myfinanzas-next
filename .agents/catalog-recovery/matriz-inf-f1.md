# Matriz temporal de criterios — Ola 2a (`INF` + traslado a `CIC`, decisión F1)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC38` (57 AC) y los criterios sustituidos de `SPEC26`, `SPEC27`, `SPEC28` y `SPEC29` conforme al registro formal de `#547` (`#issuecomment-7037207679` y `#issuecomment-7037286690`), tras las decisiones del bloque 1 del propietario (`INF-005`..`INF-020` y `CIC-001`..`CIC-005`).

## Leyenda de clasificación
- **`CUBIERTO`**: recogido en un requisito del catálogo (`INF-0xx` en `requirements/informes.md` o `CIC-0xx` en `requirements/ciclos.md`).
- **`SUSTITUIDO`**: retirado por el registro formal aprobado de `#547` (`2026-11-20`, `#issuecomment-7037207679`).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo pendiente de recuperación (se indica el área destino para el ledger).
- **`FUERA DE INF`**: detalle técnico, de infraestructura, rendimiento, concurrencia, control operativo (p. ej. respaldos) o diseño de pantalla diferido.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ronda).

---

## 1. Criterios de `SPEC38` (`57 AC`, secciones `§1`–`§9`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 AC-01` | `§9` (`§1 G1/G2/G3`, `§3.4`) | `CUBIERTO` | `INF-008`, `INF-009`, `INF-010`, `INF-012` | Rectificación ordinaria sin reapertura, advertencia cancelable, motivo y marca `Pendiente` por impacto real. |
| `SPEC38 AC-02` | `§9` (`§2.3`, `§3.2`) | `CUBIERTO` | `INF-006`, `INF-007`, `INF-008` | Auditoría inmutable de rectificaciones sin persistir cifras ni previsualizaciones. |
| `SPEC38 AC-03` | `§9` (`§3.3`) | `CUBIERTO` | `INF-012` | Propagación a ciclos candidatos comparando estado anterior y posterior; marca solo los que cambian. |
| `SPEC38 AC-04` | `§9` (`§1 G2`, `§2.2`, `§2.4`) | `CUBIERTO` | `INF-013`, `INF-014`, `INF-005` | `Pendiente` no bloquea operaciones; revisión humana limpia solo ese ciclo e informes vivos se mantienen iguales. |
| `SPEC38 AC-05` | `§9` (`§1 G1/G10/G11`, `§6.1`, `§6.2`) | `CUBIERTO` | `INF-005`, `INF-016`, `INF-017`, `INF-018`, `INF-019`, `INF-020` | Informes vivos de ciclo, trimestre y dos ámbitos anuales con aditividad en ámbito y sin suma de saldos. |
| `SPEC38 AC-06` | `§9` (`§2.4`) | `CUBIERTO` | `INF-006`, `INF-014` | Revalidación voluntaria de ciclo `Validada` registra nueva referencia e incrementa revisión sin borrar eventos previos. |
| `SPEC38 AC-07` | `§9` (`§2.2`, `§3.2`) | `CUBIERTO` | `CIC-005`, `INF-012`, `INF-014` | Cambio de conjunto deja referencia no comparable (`Pendiente`); la operación mide impacto con reglas vigentes. |
| `SPEC38 AC-08` | `§9` (`§7.5`) | `CUBIERTO` | `CIC-005` | Transición fuera de banda deja ciclo `Pendiente de revisión` conservando referencia histórica; la mecánica de restore es `FUERA DE INF` (`ADM`). |
| `SPEC38 AC-09` | `§9` (`§2.3 G3`, `§5`) | `CUBIERTO` | `CIC-004`, `INF-007`, `INF-011` | Cobertura parcial visible y prohibición de cifras en auditoría (validación SQL/DTO es técnica; motivo en revisión parcial pendiente de bloque 2 en `INF-011`). |
| `SPEC38 AC-10` | `§9` (`§2.4`, `§3.4`) | `FUERA DE INF` | `Infra / Contrato API` | Idempotencia técnica de claves de intento HTTP y tombstones. |
| `SPEC38 AC-11` | `§9` (`§3.2`) | `CUBIERTO` | `INF-006`, `INF-012` | Edición sin efecto material en ciclo `Pendiente` conserva marca sin reiterarla; cambio real audita y actualiza. |
| `SPEC38 AC-12` | `§9` (`§3.1`) | `CUBIERTO` | `INF-012` | Errata de texto sin alterar clasificación ni flujo no marca ni reitera `Pendiente`. |
| `SPEC38 AC-13` | `§9` (`§3.1`) | `CUBIERTO` | `INF-009`, `INF-012` | Cambio de atribución/clasificación con efecto medido advierte y marca `Pendiente`. |
| `SPEC38 AC-14` | `§9` (`§3.1`) | `CUBIERTO` | `INF-012`, `INF-005` | Renombres con identidad estable y notas sin efecto material no marcan; informes vivos reflejan nombre vigente. |
| `SPEC38 AC-15` | `§9` (`§3.3`, `§6.3`) | `CUBIERTO` | `INF-012` | Propagación de devolución tardía al ciclo de compra; la regla económica de neteo pertenece a `MOV`/`PLA` (`#538`). |
| `SPEC38 AC-16` | `§9` (`§3.1`) | `CUBIERTO` | `INF-012` | Traspaso entre cuentas propias con mismo total/atribución/posiciones no marca `Pendiente`. |
| `SPEC38 AC-17` | `§9` (`§3.1`, `§3.2`) | `CUBIERTO` | `INF-012`, `INF-013` | Cambio solo de cobertura no marca `Pendiente`; si el impacto necesario no es medible, falla explícitamente. |
| `SPEC38 AC-18` | `§9` (`§3.1`, `§3.3`) | `CUBIERTO` | `INF-009`, `INF-012` | Cambio de saldo a fin que alcanza varios ciclos advierte y marca exactamente los afectados. |
| `SPEC38 AC-19` | `§9` (`§3.2`) | `CUBIERTO` | `INF-012` | Escritura sin efecto material en ciclos limpios o pendientes no marca ni reitera marcas. |
| `SPEC38 AC-20` | `§9` (`§3.2`) | `CUBIERTO` | `INF-012`, `INF-014` | Operación material sobre `Validada` marca `Pendiente` sin alterar la referencia humana previa hasta revisión. |
| `SPEC38 AC-21` | `§9` (`§2.2`, `§3.2`) | `CUBIERTO` | `INF-012`, `INF-014` | Cambio material y reversión exacta permanecen en `Pendiente` (sin divergencia actual) hasta confirmación humana. |
| `SPEC38 AC-22` | `§9` (`§2.2`, `§2.4`) | `CUBIERTO` | `CIC-005`, `INF-006`, `INF-011`, `INF-014` | Confirmar revisión pendiente es la única limpieza humana; registra nueva referencia y auditoría. |
| `SPEC38 AC-23` | `§9` (`§2.4`) | `CUBIERTO` | `INF-014` | Revisar un ciclo pendiente no altera el estado ni las marcas de otros ciclos pendientes. |
| `SPEC38 AC-24` | `§9` (`§3.2`) | `CUBIERTO` | `INF-006`, `INF-012` | Segundo cambio material en ciclo `Pendiente` actualiza auditoría y mantiene marca por impacto real. |
| `SPEC38 AC-25` | `§9` (`§2.4`) | `CUBIERTO` | `INF-006` | Inmutabilidad de auditoría (sin modificación ni borrado); la mecánica SQL de triggers de revisión es técnica. |
| `SPEC38 AC-26` | `§9` (`§5`) | `CUBIERTO` | `CIC-003`, `CIC-004`, `INF-011` | Condiciones de ciclo finalizado/ventana/coherencia/plan en `CIC-003`; ausencia no esencial advertida en `CIC-004` (respaldos descartados como control operativo). |
| `SPEC38 AC-27` | `§9` (`§5`) | `CUBIERTO` | `CIC-002`, `CIC-004` | Revisión previa de solo lectura en `CIC-002` y advertencia de ausencia no esencial en `CIC-004`. |
| `SPEC38 AC-28` | `§9` (`§6.2`, `G11`) | `CUBIERTO` | `INF-017`, `INF-018`, `INF-019` | Cobertura parcial visible en periodos, nunca completa ni suma de saldos. |
| `SPEC38 AC-29` | `§9` (`§6.2`, `G11`) | `CUBIERTO` | `INF-017` | Distinción explícita entre ausencia de ciclos, falta de datos verificados y cero real acreditado. |
| `SPEC38 AC-30` | `§9` (`§6.1`, `§6.2`) | `CUBIERTO` | `INF-018`, `INF-019`, `INF-020` | Consistencia en ámbito financiado: flujos reconcilian y saldos no son aditivos (corte explícito). |
| `SPEC38 AC-31` | `§9` (`§6.1`, `§6.3`) | `CUBIERTO` | `INF-020` | Distinción entre año natural económico y año financiado por ciclos íntegros, sin igualdad cruzada ni tercer informe. |
| `SPEC38 AC-32` | `§9` (`§6.2`) | `CUBIERTO` | `INF-018`, `INF-020` | Suma de trimestres reconcilia con el anual dentro del mismo ámbito; no se comparan ámbitos distintos como iguales. |
| `SPEC38 AC-33` | `§9` (`§6.2`) | `CUBIERTO` | `INF-017` | Periodo financiado sin ciclos se declara vacío explícito, nunca cero inventado. |
| `SPEC38 AC-34` | `§9` (`§6.3`) | `CUBIERTO` | `INF-012`, `INF-020` | Consistencia de ambos ámbitos anuales y propagación por cambios reales en fixture con devolución tardía. |
| `SPEC38 AC-35` | `§9` (`§4.1`) | `DIFERIDO` | `CIC` (Ciclos) | Regla de creación de siguiente inicio sin alterar `mes_financiado` de ciclos previos. |
| `SPEC38 AC-36` | `§9` (`§4.1`) | `DIFERIDO` | `CIC` (Ciclos) | Regla de corrección de inicio de ciclo entre vecinos y reasignación derivada. |
| `SPEC38 AC-37` | `§9` (`§3.4`, `§4.1`) | `CUBIERTO` | `INF-008`, `INF-009`, `INF-010` | Motivo obligatorio y revalidación de contexto al confirmar corrección estructural (`Inicio`). |
| `SPEC38 AC-38` | `§9` (`§4.1`) | `CUBIERTO` | `INF-008` | Rechazo de operaciones que vulneren la integridad del maestro de ciclos; la definición del maestro pertenece a `CIC`. |
| `SPEC38 AC-39` | `§9` (`§4.1`) | `CUBIERTO` | `INF-009`, `INF-010`, `INF-012` | Corrección estructural con advertencia, motivo obligatorio y propagación real. |
| `SPEC38 AC-40` | `§9` (`§4.1`) | `DIFERIDO` | `CIC` (Ciclos) | Inmutabilidad de IDs/fechas/importes de hechos al reasignar pertenencia derivada por cambio de `Inicio`. |
| `SPEC38 AC-41` | `§9` (`§4.2`, `§8`) | `CUBIERTO` | `INF-015` | Preservación del neto de apertura de Anticipos y su evidencia como dato propio del dominio. |
| `SPEC38 AC-42` | `§9` (`§4.2`, `§4.3`) | `DIFERIDO` | `ANT` (Anticipos) | Reanclaje automático Clase A y autorizaciones transaccionales de Anticipos. |
| `SPEC38 AC-43` | `§9` (`§4.2`, `§4.3`) | `DIFERIDO` | `ANT` (Anticipos) | Reacreditación Clase B de Anticipos con evidencia al cambiar `Inicio`. |
| `SPEC38 AC-44` | `§9` (`§4.2`, `§4.3`) | `DIFERIDO` | `ANT` (Anticipos) | Coherencia de corte y guardas de consumidores de Anticipos tras reanclaje/reacreditación. |
| `SPEC38 AC-45` | `§9` (`§7.2`) | `CUBIERTO` | `CIC-005` | Principio de que ciclos heredados quedan `Pendiente de revisión` sin validación inventada; la migración única es `DIFERIDO` (`TRA`). |
| `SPEC38 AC-46` | `§9` (`§7.2`) | `DIFERIDO` | `TRA` (Traspaso / migración V1) | Tratamiento transitorio de fotos legibles/ilegibles/ausentes durante la migración V1→V2. |
| `SPEC38 AC-47` | `§9` (`§7.3`) | `DIFERIDO` | `TRA` (Traspaso / migración V1) | Preservación de metadatos de `reapertura_activa` y `cierre_vinculos` en migración V1→V2. |
| `SPEC38 AC-48` | `§9` (`§7.3`) | `DIFERIDO` | `TRA` (Traspaso / migración V1) | Migración de metadatos de periodos históricos sin crear estado validado de periodo (`INF-016`). |
| `SPEC38 AC-49` | `§9` (`§7.4`) | `FUERA DE INF` | `ADM / Infra` | Matriz de compatibilidad código↔esquema (`R32`/`C31`) y arranque seguro. |
| `SPEC38 AC-50` | `§9` (`§7.5`) | `FUERA DE INF` | `ADM / Infra` | Ensayo técnico round-trip de export/restore de tablas de validación. |
| `SPEC38 AC-51` | `§9` (`§7.5`) | `FUERA DE INF` | `ADM / Infra` | Restauración de backup pre-v32 con reconciliación de export posterior. |
| `SPEC38 AC-52` | `§9` (`§7.6`, `G4`) | `CUBIERTO` | `CIC-005` | Fallo ante error sin asumir estado validado (`CIC-005`); códigos HTTP `410`/`503` y UI son `FUERA DE INF` (técnico/UI). |
| `SPEC38 AC-53` | `§9` (`§6.4`) | `FUERA DE INF` | `Infra / Rendimiento` | Medición p50/p95 con histórico sintético y política técnica de caché. |
| `SPEC38 AC-54` | `§9` (`§3.4`) | `CUBIERTO` | `INF-007`, `INF-009` | Advertencia previa con cancelación sin persistir previsualización ni efectos si se cancela. |
| `SPEC38 AC-55` | `§9` (`§3.4`) | `CUBIERTO` | `INF-009` | Rechazo sin efectos y repetición de advertencia si contexto o impacto cambian entre advertencia y confirmación. |
| `SPEC38 AC-56` | `§9` (`§3.4`) | `FUERA DE INF` | `Infra / Concurrencia` | Competencia técnica entre claves distintas e idempotencia HTTP; la revalidación funcional está en `INF-009`. |
| `SPEC38 AC-57` | `§9` (`§1 G9`, `§3.4`) | `FUERA DE INF` | `Infra / Transaccionalidad` | Rollback atómico en base de datos ante fallo inducido. |

---

## 2. Criterios sustituidos de `SPEC26` (`3 AC`, según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC26 AC-08` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); respaldos descartados como requisito de catálogo | Backup sin evidencia pasa a control operativo fuera del catálogo funcional. |
| `SPEC26 AC-14` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-004` | Ausencia de información no esencial se advierte sin bloquear y sin tratamiento especial para Comida. |
| `SPEC26 AC-16` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-001`, `INF-009` | Contraste con fotos posteriores pierde objeto; validación independiente sin «cierre fuera de orden». |

---

## 3. Criterios sustituidos de `SPEC27` (`7 AC`, según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC27 AC-01` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-001`, `INF-005` | Validar no crea ni congela fotografía persistida. |
| `SPEC27 AC-03` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-008`, `INF-009`, `INF-012` | Retirado `HISTORY_LOCKED`; sustituido por rectificación ordinaria con advertencia y `Pendiente`. |
| `SPEC27 AC-04` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-008`, `INF-012` | Retirado bloqueo al mover fechas en ventana validada; mismo criterio que `AC-03`. |
| `SPEC27 AC-08` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-004` | Ausencia de información no esencial permite validar con advertencia visible y sin motivo obligatorio. |
| `SPEC27 AC-09` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); respaldos descartados como requisito de catálogo | Backup sin evidencia pasa a control operativo fuera del catálogo funcional. |
| `SPEC27 AC-13` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-008` | Retirada la reapertura; la rectificación es ordinaria. |
| `SPEC27 AC-14` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-005` | Retirada la consulta de foto inmutable tras T2/T3; la única vista es el cálculo vivo. |

---

## 4. Criterios sustituidos de `SPEC28` (`24 AC`, sustitución íntegra según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC28 E4.10-AC01` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rechazo de reapertura con cierre posterior; mecanismo retirado en bloque. |
| `SPEC28 E4.10-AC02` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Flujo v1 → reapertura → re-cierre v2; sustituido por rectificación ordinaria (`INF-008`). |
| `SPEC28 E4.10-AC03` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Revalidación de dependencias en reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC04` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Restricción de reabrir solo el último cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC05` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rollback en transacción de reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC06` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Estado `Reabierto(vN)` y motivos separados; mecanismo retirado (`CIC-005`, `INF-010`). |
| `SPEC28 E4.10-AC07` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Inmutabilidad de v1 durante reapertura; sustituido por auditoría inmutable (`INF-006`). |
| `SPEC28 E4.10-AC08` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Reclasificación T2 en ventana de reapertura; sustituido por `INF-008`, `INF-010`, `INF-012`. |
| `SPEC28 E4.10-AC09` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Escritura T1 en ventana de reapertura; retirado junto con `HISTORY_LOCKED`. |
| `SPEC28 E4.10-AC10` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Creación de versión `vN+1` al re-cerrar; mecanismo de versiones de foto retirado. |
| `SPEC28 E4.10-AC11` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Idempotencia de reapertura/re-cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC12` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Concurrencia entre reaperturas/re-cierres; mecanismo retirado. |
| `SPEC28 E4.10-AC13` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rollback en transacción de re-cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC14` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Guardas de API de reapertura/re-cierre; rutas retiradas. |
| `SPEC28 E4.10-AC15` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Bloqueo de re-cierre por DT6/E3.5; sustituido por `CIC-004` (respaldos fuera del catálogo). |
| `SPEC28 E4.10-AC16` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Cierre posterior creado durante reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC17` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Dependencia posterior contradictoria en re-cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC18` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Cadena auditoría v1→reapertura→v2; sustituido por `INF-006`. |
| `SPEC28 E4.10-AC19` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Plan y auxiliares al re-cerrar; sustituido por cálculo vivo y `CIC-003`, `CIC-004`. |
| `SPEC28 E4.10-AC20` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Consulta de versiones `vN`/`vN+1` de foto; mecanismo retirado (`INF-005`). |
| `SPEC28 E4.10-AC21` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Cancelación de reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC22` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Prohibición de reabrir ciclo antiguo/backup; mecanismo retirado. |
| `SPEC28 E4.10-AC23` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Reapertura secuencial `v3+`; mecanismo retirado. |
| `SPEC28 E4.10-AC24` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rechazo `SIN_CAMBIOS` al re-cerrar; sustituido por permanencia en `Pendiente` (`INF-014`). |

---

## 5. Criterios sustituidos de `SPEC29` (`5 AC`, según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC29 E4.11-AC01` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-005` | Foto persistida frente a cálculo vivo; sustituido por recálculo vivo único. |
| `SPEC29 E4.11-AC02` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-006` | Metadatos inmutables de foto; inmutabilidad pasa al registro de validación/auditoría. |
| `SPEC29 E4.11-AC03` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Selección explícita de versión `v1`/`v2` de foto; sin versiones de foto. |
| `SPEC29 E4.11-AC04` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-016`..`INF-019` | Agregado persistido por fotos de ciclo; sustituido por consulta viva de periodos. |
| `SPEC29 E4.11-AC05` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-016` | Mezcla de versiones y ciclos reabiertos en periodo; sin versiones ni reapertura ni validación propia. |
