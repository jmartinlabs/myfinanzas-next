# Matriz temporal de criterios — Ola 2a (`INF` + traslado a `CIC`, decisión F1)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC38` (57 AC) y los criterios sustituidos de `SPEC26`, `SPEC27`, `SPEC28` y `SPEC29` conforme al registro formal de `#547` (`#issuecomment-7037207679` y `#issuecomment-7037286690`), tras las decisiones del propietario de los bloques 1, 2, 3 y 4 (`INF-005`..`INF-009` y `CIC-001`..`CIC-011`).

## Leyenda de clasificación
- **`CUBIERTO`**: recogido en un requisito del catálogo (`INF-0xx` en `requirements/informes.md` o `CIC-0xx` en `requirements/ciclos.md`).
- **`SUSTITUIDO`**: retirado por el registro formal aprobado de `#547` (`2026-11-20`, `#issuecomment-7037207679`).
- **`NO VIGENTE`**: criterio o regla descartada por decisión expresa del propietario («decisión del propietario, bloque 2/3/4, 2026-12-08»).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo pendiente de recuperación (se indica el área destino para el ledger).
- **`FUERA DE INF`**: detalle técnico, de infraestructura, rendimiento, concurrencia, control operativo (p. ej. respaldos) o diseño de pantalla diferido.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ronda).

---

## 1. Criterios de `SPEC38` (`57 AC`, secciones `§1`–`§9`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 AC-01` | `§9` (`§1 G1/G2/G3`, `§3.4`) | `CUBIERTO` | `CIC-007`, `CIC-008`, `CIC-010` | Modificación ordinaria sin reapertura, advertencia simple cancelable y marca `Pendiente de revisión` por modificación financiera. |
| `SPEC38 AC-02` | `§9` (`§2.3`, `§3.2`) | `NO VIGENTE` | Decisión del propietario, bloque 2, 2026-12-08 | Eliminada la auditoría específica por cada rectificación y el motivo durante modificaciones (`CIC-006`, `CIC-009`); descartada la prohibición de cifras por redundante. |
| `SPEC38 AC-03` | `§9` (`§3.3`) | `NO VIGENTE` | Decisión del propietario, bloque 3, 2026-12-08 | Descartada la comparación completa de resultados financieros antes y después; el marcado directo/indirecto y ante incertidumbre queda en `CIC-010` y `CIC-011`. |
| `SPEC38 AC-04` | `§9` (`§1 G2`, `§2.2`, `§2.4`) | `CUBIERTO` | `CIC-005`, `CIC-011`, `INF-005` | `Pendiente de revisión` no bloquea operaciones; confirmación expresa del revisor recupera `Validado` e informes vivos se recalculan. |
| `SPEC38 AC-05` | `§9` (`§1 G1/G10/G11`, `§6.1`, `§6.2`) | `CUBIERTO` | `INF-002`, `INF-005`, `INF-006`, `INF-007`, `INF-008`, `INF-009` | Informes vivos de ciclo, trimestre y año financiado con aditividad de flujos en ámbito y valor a fecha de corte en saldos. |
| `SPEC38 AC-06` | `§9` (`§2.4`) | `CUBIERTO` | `CIC-005`, `CIC-006`, `CIC-009` | Revalidación voluntaria de ciclo `Validado` permitida, incrementa revisión, registra motivo en historial y conserva actos previos. |
| `SPEC38 AC-07` | `§9` (`§2.2`, `§3.2`) | `NO VIGENTE` | Decisión del propietario, bloque 3, 2026-12-08 | Eliminadas las comparaciones de referencias históricas y las huellas; el marcado por modificación financiera queda en `CIC-010`. |
| `SPEC38 AC-08` | `§9` (`§7.5`) | `CUBIERTO` | `CIC-005` | Transición fuera de banda deja ciclo `Pendiente de revisión`; la mecánica de restore es `FUERA DE INF` (`ADM`). |
| `SPEC38 AC-09` | `§9` (`§2.3 G3`, `§5`) | `NO VIGENTE` | Decisión del propietario, bloque 2, 2026-12-08 | Descartados el motivo en revisión parcial y la prohibición de cifras en auditoría; la cobertura parcial visible sin motivo queda en `CIC-004`. |
| `SPEC38 AC-10` | `§9` (`§2.4`, `§3.4`) | `FUERA DE INF` | `Infra / Contrato API` | Idempotencia técnica de claves de intento HTTP y tombstones. |
| `SPEC38 AC-11` | `§9` (`§3.2`) | `CUBIERTO` | `CIC-010` | Modificación sin efecto financiero no altera el estado de validación del ciclo. |
| `SPEC38 AC-12` | `§9` (`§3.1`) | `CUBIERTO` | `CIC-010` | Corrección de texto sin efecto financiero no altera el estado de validación del ciclo. |
| `SPEC38 AC-13` | `§9` (`§3.1`) | `CUBIERTO` | `CIC-008`, `CIC-010` | Modificación financiera de atribución/clasificación advierte de forma simple y marca `Pendiente de revisión` los ciclos afectados. |
| `SPEC38 AC-14` | `§9` (`§3.1`) | `CUBIERTO` | `CIC-010`, `INF-005` | Modificaciones sin efecto financiero no alteran el estado; informes vivos reflejan nombres vigentes. |
| `SPEC38 AC-15` | `§9` (`§3.3`, `§6.3`) | `CUBIERTO` | `CIC-010` | Marca `Pendiente de revisión` por efecto indirecto en ciclo afectado; la regla económica de neteo pertenece a `MOV`/`PLA` (`#538`). |
| `SPEC38 AC-16` | `§9` (`§3.1`) | `CUBIERTO` | `CIC-010` | Modificación sin efecto financiero en el universo del ciclo no altera el estado de validación. |
| `SPEC38 AC-17` | `§9` (`§3.1`, `§3.2`) | `NO VIGENTE` | Decisión del propietario, bloque 3, 2026-12-08 | Descartado el fallo bloqueante cuando no puede medirse el impacto; ante incertidumbre se marcan los ciclos potencialmente afectados y se advierte (`CIC-011`). |
| `SPEC38 AC-18` | `§9` (`§3.1`, `§3.3`) | `CUBIERTO` | `CIC-008`, `CIC-010` | Modificación financiera que afecta a varios ciclos advierte de forma simple y marca todos los ciclos afectados. |
| `SPEC38 AC-19` | `§9` (`§3.2`) | `CUBIERTO` | `CIC-010` | Modificaciones sin efecto financiero no alteran el estado de validación. |
| `SPEC38 AC-20` | `§9` (`§3.2`) | `CUBIERTO` | `CIC-005`, `CIC-010` | Modificación financiera sobre ciclo `Validado` lo marca como `Pendiente de revisión`. |
| `SPEC38 AC-21` | `§9` (`§2.2`, `§3.2`) | `CUBIERTO` | `CIC-005` | Deshacer una modificación no elimina automáticamente la marca `Pendiente de revisión` (comparación de referencias históricas `NO VIGENTE`, bloque 3). |
| `SPEC38 AC-22` | `§9` (`§2.2`, `§2.4`) | `CUBIERTO` | `CIC-005`, `CIC-006`, `CIC-009` | Confirmación expresa del revisor recupera `Validado`, registra acto en historial y solicita motivo al revalidar. |
| `SPEC38 AC-23` | `§9` (`§2.4`) | `CUBIERTO` | `CIC-001`, `CIC-005` | Cada ciclo se valida de forma independiente sin alterar el estado de otros ciclos. |
| `SPEC38 AC-24` | `§9` (`§3.2`) | `CUBIERTO` | `CIC-010` | Modificación financiera en ciclo `Pendiente de revisión` mantiene la marca (auditoría por rectificación `NO VIGENTE`, bloque 2). |
| `SPEC38 AC-25` | `§9` (`§2.4`) | `CUBIERTO` | `CIC-006` | Inmutabilidad del historial de validaciones y revalidaciones; la mecánica SQL de triggers es técnica. |
| `SPEC38 AC-26` | `§9` (`§5`) | `CUBIERTO` | `CIC-003`, `CIC-004` | Condiciones de ciclo finalizado/ventana/coherencia/plan en `CIC-003`; ausencia no esencial advertida sin motivo en `CIC-004`. |
| `SPEC38 AC-27` | `§9` (`§5`) | `CUBIERTO` | `CIC-002`, `CIC-004` | Revisión previa de solo lectura en `CIC-002` y advertencia de ausencia no esencial en `CIC-004`. |
| `SPEC38 AC-28` | `§9` (`§6.2`, `G11`) | `CUBIERTO` | `INF-002`, `INF-007`, `INF-008` | Cobertura parcial visible en periodos, nunca completa ni suma de saldos. |
| `SPEC38 AC-29` | `§9` (`§6.2`, `G11`) | `CUBIERTO` | `INF-002` | Distinción explícita entre ausencia de ciclos, falta de datos verificados y cero real acreditado. |
| `SPEC38 AC-30` | `§9` (`§6.1`, `§6.2`) | `CUBIERTO` | `INF-007`, `INF-008`, `INF-009` | Consistencia en ámbito financiado: flujos reconcilian sin doble cómputo y saldos muestran valor en fecha de corte. |
| `SPEC38 AC-31` | `§9` (`§6.1`, `§6.3`) | `NO VIGENTE` | Decisión del propietario, bloque 4, 2026-12-08 | Eliminada la promesa de presentar ambos ámbitos anuales como regla general; seguimiento financiero usa exclusivamente año financiado (`INF-009`). |
| `SPEC38 AC-32` | `§9` (`§6.2`) | `CUBIERTO` | `INF-007`, `INF-009` | Suma de trimestres reconcilia con el anual financiado sin doble cómputo. |
| `SPEC38 AC-33` | `§9` (`§6.2`) | `CUBIERTO` | `INF-002` | Periodo financiado sin ciclos se declara vacío explícito, nunca cero inventado. |
| `SPEC38 AC-34` | `§9` (`§6.3`) | `NO VIGENTE` | Decisión del propietario, bloque 4, 2026-12-08 | Eliminada la comparación obligatoria entre dos ámbitos anuales; el marcado de ciclos afectados por devolución tardía queda en `CIC-010`. |
| `SPEC38 AC-35` | `§9` (`§4.1`) | `CUBIERTO` | `CIC-013`, `CIC-014` | Regla de creación de siguiente inicio sin alterar `mes_financiado` de ciclos previos. |
| `SPEC38 AC-36` | `§9` (`§4.1`) | `NO VIGENTE` | Decisión del propietario, ola 3 (`CIC-017`) | No se permite reasignación automática al mover inicios ni insertar ciclos intermedios (`CIC-017`). |
| `SPEC38 AC-37` | `§9` (`§3.4`, `§4.1`) | `CUBIERTO` | `CIC-007`, `CIC-008` | Modificación ordinaria de inicio de ciclo respetando integridad y advertencia simple (sin motivo en modificaciones: `CIC-009`). |
| `SPEC38 AC-38` | `§9` (`§4.1`) | `CUBIERTO` | `CIC-007` | Rechazo de operaciones que vulneren la integridad del maestro de ciclos; la definición de ventanas/mes financiado pertenece a `CIC`. |
| `SPEC38 AC-39` | `§9` (`§4.1`) | `CUBIERTO` | `CIC-007`, `CIC-008`, `CIC-010` | Modificación estructural ordinaria con advertencia simple y marcado de ciclos afectados (sin motivo en modificaciones: `CIC-009`). |
| `SPEC38 AC-40` | `§9` (`§4.1`) | `CUBIERTO` | `CIC-017`, `CIC-018` | Inmutabilidad de IDs/fechas/importes de hechos y coherencia del maestro de ciclos. |
| `SPEC38 AC-41` (neto histórico de anticipos) | `§9` (`§4.2`, `§8`) | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`ANT-005`) | Sustituida por decisión del propietario (2026-12-09): no existen anticipos anteriores al inicio del seguimiento; el pendiente se calcula en vivo; recuperada en `ANT-005`. |
| `SPEC38 AC-41` (posiciones de inversión) | `§9` (`§4.2`, `§8`) | `DIFERIDO` | `INV` | Preservación de hechos históricos propios (posiciones de inversión en `INV`), decisión del propietario, bloque 4, 2026-12-08. |
| `SPEC38 AC-42` | `§9` (`§4.2`, `§4.3`) | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`ANT-003`, `ANT-005`) | Sustituida por decisión del propietario (2026-12-09): sin anticipos anteriores al inicio ni fotografías por ciclo; el pendiente se calcula en vivo desde los Movimientos vigentes (`ANT-003`, `ANT-005`). |
| `SPEC38 AC-43` | `§9` (`§4.2`, `§4.3`) | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`ANT-003`, `ANT-005`) | Sustituida por decisión del propietario (2026-12-09): sin reacreditación sobre fotografías ni aperturas manuales; pendiente calculado en vivo (`ANT-003`, `ANT-005`). |
| `SPEC38 AC-44` | `§9` (`§4.2`, `§4.3`) | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`ANT-003`, `ANT-005`) | Sustituida por decisión del propietario (2026-12-09): sin reanclaje/reacreditación de fotografías; coherencia garantizada por cálculo en vivo (`ANT-003`, `ANT-005`). |
| `SPEC38 AC-45` | `§9` (`§7.2`) | `CUBIERTO` | `CIC-005` | Principio de que ciclos heredados quedan `Pendiente de revisión` sin validación inventada; la migración única desde V1 queda fuera del catálogo funcional (`TRA` retirada, decisión `2026-12-10`). |
| `SPEC38 AC-46` | `§9` (`§7.2`) | `NO VIGENTE` | `TRA` retirada (migración puntual externa) | Retirada de `TRA` e instantáneas V1 del catálogo funcional (decisión `2026-12-10`); tratamiento transitorio de fotos en migración puntual externa fuera de `requirements/`. |
| `SPEC38 AC-47` | `§9` (`§7.3`) | `NO VIGENTE` | `TRA` retirada (migración puntual externa) | Retirada de `TRA` e instantáneas V1 del catálogo funcional (decisión `2026-12-10`); preservación de metadatos de migración fuera de `requirements/`. |
| `SPEC38 AC-48` | `§9` (`§7.3`) | `NO VIGENTE` | `TRA` retirada (migración puntual externa) | Retirada de `TRA` e instantáneas V1 del catálogo funcional (decisión `2026-12-10`); `INF-006` ya prohíbe instantáneas agregadas persistidas. |
| `SPEC38 AC-49` | `§9` (`§7.4`) | `FUERA DE INF` | `ADM / Infra` | Matriz de compatibilidad código↔esquema (`R32`/`C31`) y arranque seguro. |
| `SPEC38 AC-50` | `§9` (`§7.5`) | `FUERA DE INF` | `ADM / Infra` | Ensayo técnico round-trip de export/restore de tablas de validación. |
| `SPEC38 AC-51` | `§9` (`§7.5`) | `FUERA DE INF` | `ADM / Infra` | Restauración de backup pre-v32 con reconciliación de export posterior. |
| `SPEC38 AC-52` | `§9` (`§7.6`, `G4`) | `CUBIERTO` | `CIC-005` | Fallo ante error sin asumir estado validado (`CIC-005`); códigos HTTP `410`/`503` y UI son `FUERA DE INF` (técnico/UI). |
| `SPEC38 AC-53` | `§9` (`§6.4`) | `FUERA DE INF` | `Infra / Rendimiento` | Medición p50/p95 con histórico sintético y política técnica de caché. |
| `SPEC38 AC-54` | `§9` (`§3.4`) | `NO VIGENTE` | Decisión del propietario, bloque 2, 2026-12-08 | Descartado el cálculo anticipado y la comparación detallada antes/después en la advertencia (`CIC-008`). |
| `SPEC38 AC-55` | `§9` (`§3.4`) | `NO VIGENTE` | Decisión del propietario, bloque 2, 2026-12-08 | Descartada la revalidación contra previsualización detallada de impacto financiero (`CIC-008`). |
| `SPEC38 AC-56` | `§9` (`§3.4`) | `FUERA DE INF` | `Infra / Concurrencia` | Competencia técnica entre claves distintas e idempotencia HTTP. |
| `SPEC38 AC-57` | `§9` (`§1 G9`, `§3.4`) | `FUERA DE INF` | `Infra / Transaccionalidad` | Rollback atómico en base de datos ante fallo inducido. |

---

## 2. Criterios sustituidos de `SPEC26` (`3 AC`, según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC26 AC-08` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); respaldos descartados como requisito de catálogo | Backup sin evidencia pasa a control operativo fuera del catálogo funcional. |
| `SPEC26 AC-14` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-004` | Ausencia de información no esencial se advierte sin bloquear y sin tratamiento especial para Comida. |
| `SPEC26 AC-16` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-001`, `CIC-008` | Contraste con fotos posteriores pierde objeto; validación independiente sin «cierre fuera de orden». |

---

## 3. Criterios sustituidos de `SPEC27` (`7 AC`, según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC27 AC-01` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-001`, `INF-005` | Validar no crea ni congela fotografía persistida. |
| `SPEC27 AC-03` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-007`, `CIC-008`, `CIC-010` | Retirado `HISTORY_LOCKED`; sustituido por modificación ordinaria con advertencia simple y `Pendiente de revisión`. |
| `SPEC27 AC-04` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-007`, `CIC-010` | Retirado bloqueo al mover fechas en ventana validada; mismo criterio que `AC-03`. |
| `SPEC27 AC-08` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-004` | Ausencia de información no esencial permite validar con advertencia visible y sin motivo obligatorio. |
| `SPEC27 AC-09` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); respaldos descartados como requisito de catálogo | Backup sin evidencia pasa a control operativo fuera del catálogo funcional. |
| `SPEC27 AC-13` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-007` | Retirada la reapertura; la modificación es ordinaria. |
| `SPEC27 AC-14` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-005` | Retirada la consulta de foto inmutable tras T2/T3; la única vista es el cálculo vivo. |

---

## 4. Criterios sustituidos de `SPEC28` (`24 AC`, sustitución íntegra según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC28 E4.10-AC01` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rechazo de reapertura con cierre posterior; mecanismo retirado en bloque. |
| `SPEC28 E4.10-AC02` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Flujo v1 → reapertura → re-cierre v2; sustituido por modificación ordinaria (`CIC-007`). |
| `SPEC28 E4.10-AC03` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Revalidación de dependencias en reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC04` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Restricción de reabrir solo el último cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC05` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rollback en transacción de reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC06` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Estado `Reabierto(vN)` y motivos separados; mecanismo retirado (`CIC-005`, `CIC-009`). |
| `SPEC28 E4.10-AC07` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Inmutabilidad de v1 durante reapertura; sustituido por historial de validaciones (`CIC-006`). |
| `SPEC28 E4.10-AC08` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Reclasificación T2 en ventana de reapertura; sustituido por `CIC-007`, `CIC-010` (sin motivo en modificaciones: `CIC-009`). |
| `SPEC28 E4.10-AC09` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Escritura T1 en ventana de reapertura; retirado junto con `HISTORY_LOCKED`. |
| `SPEC28 E4.10-AC10` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Creación de versión `vN+1` al re-cerrar; mecanismo de versiones de foto retirado. |
| `SPEC28 E4.10-AC11` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Idempotencia de reapertura/re-cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC12` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Concurrencia entre reaperturas/re-cierres; mecanismo retirado. |
| `SPEC28 E4.10-AC13` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rollback en transacción de re-cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC14` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Guardas de API de reapertura/re-cierre; rutas retiradas. |
| `SPEC28 E4.10-AC15` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Bloqueo de re-cierre por DT6/E3.5; sustituido por `CIC-004` (respaldos fuera del catálogo). |
| `SPEC28 E4.10-AC16` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Cierre posterior creado durante reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC17` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Dependencia posterior contradictoria en re-cierre; mecanismo retirado. |
| `SPEC28 E4.10-AC18` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Cadena auditoría v1→reapertura→v2; sustituido por `CIC-006`. |
| `SPEC28 E4.10-AC19` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Plan y auxiliares al re-cerrar; sustituido por cálculo vivo y `CIC-003`, `CIC-004`. |
| `SPEC28 E4.10-AC20` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Consulta de versiones `vN`/`vN+1` de foto; mecanismo retirado (`INF-005`). |
| `SPEC28 E4.10-AC21` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Cancelación de reapertura; mecanismo retirado. |
| `SPEC28 E4.10-AC22` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Prohibición de reabrir ciclo antiguo/backup; mecanismo retirado. |
| `SPEC28 E4.10-AC23` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Reapertura secuencial `v3+`; mecanismo retirado. |
| `SPEC28 E4.10-AC24` | `Acceptance checks` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Rechazo `SIN_CAMBIOS` al re-cerrar; sustituido por permanencia en `Pendiente de revisión` (`CIC-005`). |

---

## 5. Criterios sustituidos de `SPEC29` (`5 AC`, según `#547#issuecomment-7037207679`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC29 E4.11-AC01` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-005` | Foto persistida frente a cálculo vivo; sustituido por recálculo vivo único. |
| `SPEC29 E4.11-AC02` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `CIC-006` | Metadatos inmutables de foto; inmutabilidad pasa al historial de validaciones. |
| `SPEC29 E4.11-AC03` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`) | Selección explícita de versión `v1`/`v2` de foto; sin versiones de foto. |
| `SPEC29 E4.11-AC04` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-006`..`INF-008` | Agregado persistido por fotos de ciclo; sustituido por consulta viva de periodos. |
| `SPEC29 E4.11-AC05` | `Criterios de aceptación` | `SUSTITUIDO` | `#547#issuecomment-7037207679` (`SPEC38 §8`); reemplazo en `INF-006` | Mezcla de versiones y ciclos reabiertos en periodo; sin versiones ni reapertura ni validación propia. |
