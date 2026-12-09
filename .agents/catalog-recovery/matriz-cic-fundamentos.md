# Matriz temporal de criterios — Ola 3 (`CIC`, fundamentos)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC03` (`24 AC`), `SPEC07` (`29 AC`), `SPEC38 §4.1` (`6 AC`, incluidos `AC-35`, `AC-36` y `AC-40` diferidos desde `matriz-inf-f1.md`) y los criterios no sustituidos de `SPEC27` (`13 AC`) tras la aprobación con modificaciones del propietario en la ola 3 (`2026-12-09`) sobre [`requirements/ciclos.md`](../../requirements/ciclos.md).

## Leyenda de clasificación

- **`CUBIERTO`**: recogido en un requisito del catálogo (`CIC-001`..`CIC-019`, `CIC-021`..`CIC-023` en `requirements/ciclos.md`, o `INF-0xx` cuando corresponde a Informes).
- **`SUSTITUIDO`**: retirado por el registro formal aprobado de `#547` (`SPEC38 §8`) o por una especificación posterior aprobada.
- **`NO VIGENTE`**: criterio o regla descartada por decisión expresa del propietario (eliminación del saldo inicial de Comida al abrir ciclo; eliminación de motivo obligatorio en modificaciones; eliminación de fotografías de cierre, huellas y comparaciones detalladas; y decisiones de la ola 3 de `2026-12-09`: mes financiado sugerido y editable, prohibición de ciclos intermedios y de reasignación masiva al mover inicios, retirada de la vista previa de impacto `CIC-020` y referencia temporal en la fecha del sistema).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo pendiente de recuperación (se indica el área destino: `MOV`, `COM`, `INV`, `ANT`, `PLA`, `TRA`, `ADM`).
- **`FUERA DE CIC`**: detalle técnico, infraestructura, persistencia SQLite/DDL, idempotencia HTTP, concurrencia, seguridad/MFA/CSRF, logs o diseño de pantalla/UI.
- **`PENDIENTE DE DECISIÓN`**: cuestión abierta detectada en la consolidación `MOV` 6a pendiente de decisión expresa del propietario.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ola).

---

## 1. Criterios de `SPEC03` (`24 AC`, `03-ciclos-financiados-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC03 AC-01` | `Acceptance checks` | `CUBIERTO` | `CIC-012`, `CIC-018` | Maestro único consultable, creación manual sin exigir Nómina, ID estable. |
| `SPEC03 AC-02` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-019` | Rechazo de derivados (fin, estado temporal) como escritura; inicio manual único. Saldo inicial de Comida `NO VIGENTE`. |
| `SPEC03 AC-03` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-014`) | Retirada la regla de mes financiado derivado sin edición; ahora se sugiere automáticamente y puede modificarse (`CIC-014`). |
| `SPEC03 AC-04` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-015` | Fin derivado como día previo al siguiente inicio en calendario civil (incluidos bisiestos), independiente de hechos/referencia. |
| `SPEC03 AC-05` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-018` | Agregar siguiente inicio deriva el fin del ciclo previo sin cambiar su identidad ni declarar cierre financiero. |
| `SPEC03 AC-06` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-015` | Último ciclo sin siguiente permanece `Abierto` y sin fin; duración provisional configurable en abierto (`CIC-015`). |
| `SPEC03 AC-07` | `Acceptance checks` | `CUBIERTO` | `CIC-016`, `CIC-021` | Ciclo actual y corte del ciclo abierto determinados por la fecha del sistema (`CIC-021`); atribución inclusiva de hechos en `CIC-016`. |
| `SPEC03 AC-08` | `Acceptance checks` | `CUBIERTO` | `CIC-021` | Máxima fecha civil entre hechos reales conservada como fecha de última actividad independiente (no sustituye a la fecha del sistema). |
| `SPEC03 AC-09` | `Acceptance checks` | `FUERA DE CIC` | `Estado transitorio E1.3 / Infra` | Identificación de fuentes pendientes en la entrega inicial E1.3 (histórico). |
| `SPEC03 AC-10` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 | La referencia temporal pasa a ser la fecha actual del sistema (`CIC-021`); una fuente caída ya no condiciona la referencia temporal. |
| `SPEC03 AC-11` | `Acceptance checks` | `DIFERIDO` | `COM`, `INV` (`MOV` ya `CUBIERTO` en `CIC-021`, `CIC-022`, `MOV-013`) | Proveedor real de `MOV` cubierto; quedan pendientes de integración Revisión Comida e Inversión como fuentes de hechos y última actividad. |
| `SPEC03 AC-12` | `Acceptance checks` | `CUBIERTO` | `CIC-012`, `CIC-014`, `CIC-015`, `CIC-019` | Rechaza inicio omitido/duplicado, alta no posterior y mes financiado duplicado; admite meses distintos sin distancia mínima ni veto por reloj. |
| `SPEC03 AC-13` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, ledger) | No existe saldo inicial de Comida ni se introduce manualmente al abrir el ciclo. |
| `SPEC03 AC-14` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, ledger) | Precisión de entrada de saldo inicial de Comida al abrir el ciclo; campo eliminado. |
| `SPEC03 AC-15` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Concurrencia e idempotencia` | Concurrencia e idempotencia técnica HTTP en altas simultáneas; la unicidad de mes financiado/inicio queda en `CIC-014`, `CIC-019`. |
| `SPEC03 AC-16` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-019` | Rechazo de fechas civiles inexistentes y manejo correcto de años bisiestos. |
| `SPEC03 AC-17` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Contrato de consulta` | Paginación/filtrado de UI; el cálculo derivado sobre el maestro completo queda en `CIC-013`, `CIC-016`. |
| `SPEC03 AC-18` | `Acceptance checks` | `FUERA DE CIC` | `UI / Diseño de pantallas` | Wireframes 390/1440 px, tabla/tarjetas y accesibilidad de teclado. |
| `SPEC03 AC-19` | `Acceptance checks` | `FUERA DE CIC` | `UI / Estados de interfaz` | Estados visuales de vacío/carga/error/reintento/409/sesión caducada. |
| `SPEC03 AC-20` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Persistencia` | Migración técnica de esquema SQLite y preservación de datos/autenticación. |
| `SPEC03 AC-21` | `Acceptance checks` | `FUERA DE CIC` | `ADM / Infra` | Copias de seguridad y restauración aislada con política MFA. |
| `SPEC03 AC-22` | `Acceptance checks` | `FUERA DE CIC` | `SEG / Seguridad API` | Autenticación MFA, Origin/CSRF y protección contra campos extra o filtración. |
| `SPEC03 AC-23` | `Acceptance checks` | `CUBIERTO` | `CIC-012`, `CIC-014`, `CIC-016` | Lectores de hechos usan las ventanas del maestro único de ciclos; nunca derivan ciclos de Nómina ni de meses naturales. |
| `SPEC03 AC-24` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-001` | Fin temporal no implica cierre financiero ni validación; sin copia ni rectificación automática de saldo de Comida (`NO VIGENTE`). |

---

## 2. Criterios de `SPEC07` (`29 AC`, `07-ciclos-operacion-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC07 AC-01` | `Acceptance checks` | `CUBIERTO` | `CIC-012`, `CIC-013` | Alta posterior antes del cobro deriva el fin del ciclo anterior sin crear ingreso, Nómina ni cierre; saldo Comida `NO VIGENTE`. |
| `SPEC07 AC-02` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-012`, `CIC-017`) | Eliminada la vía excepcional de registrar ciclos omitidos antes del primero o entre inicios existentes. |
| `SPEC07 AC-03` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, bloque 2 (`CIC-009`) | Eliminado el motivo humano obligatorio durante modificaciones/rectificaciones (solo obligatorio al revalidar en `CIC-009`). |
| `SPEC07 AC-04` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-014`, `CIC-019` | Rechazo de inicio/mes financiado duplicado o fecha civil inválida sin correcciones automáticas. |
| `SPEC07 AC-05` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-017`, `CIC-018`) | Retirada la rectificación de inicio cuando altera la asignación de movimientos; la coherencia entre vecinos sin mover movimientos queda en `CIC-017`, `CIC-018`. |
| `SPEC07 AC-06` | `Acceptance checks` | `CUBIERTO` | `CIC-014`, `CIC-018`, `CIC-019` | Rechazo íntegro al intentar rectificar un inicio saltando a un vecino o duplicando un mes financiado. |
| `SPEC07 AC-07` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-020` retirado) | Eliminada la vista previa de impacto estructural con hechos reasignados; basta con mostrar las fechas resultantes al crear o editar (`CIC-013`). |
| `SPEC07 AC-08` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Contrato de consulta` | Detalle paginado sin reducir el conjunto completo usado para derivar ventanas (`CIC-013`, `CIC-016`). |
| `SPEC07 AC-09` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-017`) | Retirada la reasignación automática de hechos al modificar inicios (`CIC-017`). |
| `SPEC07 AC-10` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, ledger) | Saldo inicial de Comida eliminado como entrada manual al abrir o rectificar un ciclo. |
| `SPEC07 AC-11` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, ledger) | Modificación de apertura de saldo de Comida eliminada junto con el campo. |
| `SPEC07 AC-12` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, `CIC-004`) | Conciliación automática de saldo inicial de Comida al abrir el ciclo descartada. |
| `SPEC07 AC-13` | `Acceptance checks` | `CUBIERTO` | `CIC-021` | Ciclo actual y corte del ciclo abierto determinados por la fecha del sistema, con fecha de última actividad como indicador independiente. |
| `SPEC07 AC-14` | `Acceptance checks` | `CUBIERTO` | `CIC-015`, `CIC-016` | Ventanas inclusivas en `Inicio-1`, `Inicio`, `Fin` y siguiente `Inicio` sobre fechas civiles reales. |
| `SPEC07 AC-15` | `Acceptance checks` | `CUBIERTO` | `CIC-013`, `CIC-001` | Fin temporal derivado distinto de validación/cierre; sin fotografías (`INF-005`). |
| `SPEC07 AC-16` | `Acceptance checks` | `CUBIERTO` | `CIC-017`, `CIC-021` | Cambiar inicio (sin alterar movimientos) no modifica hechos ni última actividad; ciclo actual y corte siguen la fecha del sistema (`CIC-021`). |
| `SPEC07 AC-17` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-020` retirado) | Eliminada la vista previa de impacto estructural (`CIC-020` retirado); el rechazo íntegro sin efectos parciales queda en `CIC-019`. |
| `SPEC07 AC-18` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Concurrencia` | Competencia técnica entre dos procesos concurrentes; la unicidad del maestro queda en `CIC-014`, `CIC-019`. |
| `SPEC07 AC-19` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Idempotencia` | Idempotencia técnica de reintentos HTTP. |
| `SPEC07 AC-20` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Transaccionalidad` | Rollback atómico en base de datos ante fallo técnico inducido (`CIC-019` cubre el rechazo íntegro sin efectos parciales). |
| `SPEC07 AC-21` | `Acceptance checks` | `CUBIERTO` | `CIC-018`, `CIC-019`, `CIC-006` | Rechazo de manipulación de ID/derivados/borrado; la auditoría de rectificaciones de cierre fue sustituida por historial de validaciones en `CIC-006`. |
| `SPEC07 AC-22` | `Acceptance checks` | `FUERA DE CIC` | `SEG / Seguridad API` | MFA, Origin/CSRF y errores genéricos sin filtrar datos en logs. |
| `SPEC07 AC-23` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Persistencia` | Upgrade de esquema SQLite y preservación de datos/MFA. |
| `SPEC07 AC-24` | `Acceptance checks` | `FUERA DE CIC` | `ADM / Infra` | Copias de seguridad y restauración aislada. |
| `SPEC07 AC-25` | `Acceptance checks` | `FUERA DE CIC` | `UI / Diseño de pantallas` | Wireframes, tabla/tarjetas 390/1440 px y accesibilidad. |
| `SPEC07 AC-26` | `Acceptance checks` | `FUERA DE CIC` | `UI / Estados de interfaz` | Estados visuales de vacío/carga/error/401/404/409/422 y preservación de borrador. |
| `SPEC07 AC-27` | `Acceptance checks` | `DIFERIDO` | `COM` (Comida) | Eventual integración de Comida cuando exista su área; sin apertura manual ni autorrelleno (`CIC-003`, `CIC-004`). |
| `SPEC07 AC-28` | `Acceptance checks` | `DIFERIDO` | `COM`, `INV` | Integración de Comida e Inversión como fuentes reales de hechos (`CIC-021`, `CIC-022`). |
| `SPEC07 AC-29` | `Acceptance checks` | `SUSTITUIDO` | `SPEC38` (`CIC-001`..`CIC-011`) | Sustituido el modelo de cierre bloqueante/fotos E4 por validación operativa independiente y modificación ordinaria (`CIC-007`, `CIC-010`). |

---

## 3. Criterios de `SPEC38 §4.1` (`6 AC`, `38-e49b-cierre-validacion-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 AC-35` | `§9` (`§4.1`) | `CUBIERTO` | `CIC-013`, `CIC-014` | Recuperado desde `matriz-inf-f1.md`: crear siguiente inicio deriva el fin del ciclo previo sin alterar su mes financiado. |
| `SPEC38 AC-36` | `§9` (`§4.1`) | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-017`, `CIC-020` retirado) | Retiradas la vista previa de impacto estructural (`CIC-020`) y la reasignación de movimientos al mover inicios (`CIC-017`). |
| `SPEC38 AC-37` | `§9` (`§4.1`, `§3.4`) | `CUBIERTO` | `CIC-007`, `CIC-008`, `CIC-019` | Modificación ordinaria respetando integridad, advertencia simple (`CIC-008`) y rechazo íntegro si es inválida (`CIC-019`). |
| `SPEC38 AC-38` | `§9` (`§4.1`) | `CUBIERTO` | `CIC-014`, `CIC-018`, `CIC-019`, `CIC-007` | Rechazo por inicio duplicado, fuera de vecinos, mes financiado ocupado o ID distinto; no se cruza el sucesor. |
| `SPEC38 AC-39` | `§9` (`§4.1`) | `NO VIGENTE` | Decisión del propietario (`CIC-003`, `CIC-007`, `CIC-010`) | La parte de `S0` (saldo inicial Comida) es `NO VIGENTE` por decisión del propietario; el principio de modificación ordinaria con advertencia simple y marcado de ciclos afectados ya está en `CIC-007`, `CIC-008`, `CIC-010`. |
| `SPEC38 AC-40` | `§9` (`§4.1`) | `NO VIGENTE` | Decisión del propietario, ola 3, 2026-12-09 (`CIC-017`) | Retirada la reasignación masiva de hechos al desplazar inicios (`CIC-017`). |

---

## 4. Criterios no sustituidos de `SPEC27` (`13 AC`, `27-e49-cierre-financiero-specification.md`)

> Nota: `SPEC27 AC-01, AC-03, AC-04, AC-08, AC-09, AC-13 y AC-14` fueron formalmente sustituidos en `#547` y figuran en [`matriz-inf-f1.md`](matriz-inf-f1.md). Aquí se clasifican los 13 criterios restantes de `SPEC27`.

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC27 AC-02` | `Acceptance checks` | `CUBIERTO` | `CIC-003`, `CIC-013` | Sin siguiente inicio no existe fin derivado y el ciclo `Abierto` no puede validarse. |
| `SPEC27 AC-05` | `Acceptance checks` | `CUBIERTO` | `CIC-007`, `CIC-010`, `INF-005` | Reclasificar hecho modifica vistas vivas y marca ciclos afectados; sin foto inmutable (`NO VIGENTE`). |
| `SPEC27 AC-06` | `Acceptance checks` | `CUBIERTO` | `CIC-010`, `INF-005` | Cambios sin efecto financiero (renombrar) permitidos sin marcar `Pendiente de revisión`. |
| `SPEC27 AC-07` | `Acceptance checks` | `DIFERIDO` | `INV` (Inversiones) | Posiciones de inversión anteriores a fin y valoración/patrimonio en informes. |
| `SPEC27 AC-10` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Idempotencia` | Idempotencia técnica de claves de intento. |
| `SPEC27 AC-11` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Concurrencia` | Control técnico de concurrencia entre vista previa y confirmación de validación/cierre (no de rectificación de inicios); detalle técnico de concurrencia fuera del catálogo funcional. |
| `SPEC27 AC-12` | `Acceptance checks` | `FUERA DE CIC` | `Infra / Transaccionalidad` | Rollback atómico en base de datos ante fallo en transacción. |
| `SPEC27 AC-15` | `Acceptance checks` | `DIFERIDO` | `ANT` (Anticipos) | Contrato de proveedor real de Anticipos en cobertura de informes. |
| `SPEC27 AC-16` | `Acceptance checks` | `DIFERIDO` | `INV` (Inversiones) | Corte de operaciones de inversión anteriores/posteriores a Fin. |
| `SPEC27 AC-17` | `Acceptance checks` | `CUBIERTO` | `CIC-003` | Validar con `SinPlan` está permitido cuando la planificación es consistente o no existe. |
| `SPEC27 AC-18` | `Acceptance checks` | `CUBIERTO` | `CIC-003` | Planificación inconsistente (`PlanNoVerificable`) impide validar el ciclo. |
| `SPEC27 AC-20` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-001`) | «Cierre fuera de orden» e incoherencia entre fotos eliminados; cada ciclo se valida de forma independiente. |
| `SPEC27 AC-21` | `Acceptance checks` | `CUBIERTO` | `CIC-022` | Un ciclo solo se declara sin hechos registrados tras consultar correctamente todas las fuentes aplicables y no hallar hechos asociados, sin certificaciones manuales. |

---

## 5. Criterios de interfaz con `MOV` (estado tras consolidación)

Las reglas de Movimientos de interfaz con `SPEC03` y `SPEC07` quedan cubiertas o acotadas así:

1. **Bloqueo de fechas futuras de Movimientos y fecha civil de referencia:** `CUBIERTO` en `MOV-002`, `MOV-015` y `CIC-021` (`Europe/Madrid` en esta instalación).
2. **Rechazo de Movimientos sin ciclo asignable:** `CUBIERTO` en `MOV-002` y `CIC-016` (los hechos anteriores al primer inicio se representan mediante saldos de apertura).
3. **Distinción entre Movimientos vigentes y anulados (`MOV-013`)**; la prohibición de sumar importes heterogéneos en presentación/informes corresponde a `INF` (`DIFERIDO` en su detalle de presentación).
4. **Efectos indirectos sobre ciclos (`CIC-010`, `CIC-023`)** cubiertos en `CIC`; las reglas de neteo/devoluciones, Deudas, Anticipos y Planificación permanecen `DIFERIDO` (`MOV` Ola 6b, `DEU`, `ANT`, `PLA`).

---

## 5b. Decisiones de consolidación `MOV` 6a que afectan a Ciclos (`2026-12-09`)

| Criterio / Cuestión | Origen | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| Ventana permitida para altas, modificaciones y anulaciones directas de Movimientos (ciclo actual y el inmediatamente anterior; advertencia de corte al crear ciclo efectiva al comenzar; sin excepciones ni fotografías) | Consolidación `MOV` 6a (`2026-12-09`) | `CUBIERTO` | `CIC-023` | Incorporado en `CIC-023` sin duplicar `CIC-007`..`CIC-011`. |
| Tratamiento de movimientos sin ciclo asignable (`CIC-016`, `MOV-002`): se rechazan los Movimientos sin ciclo asignable; los hechos previos al inicio se representan mediante saldos de apertura | Consolidación final 6a (`2026-12-09`) | `CUBIERTO` | `CIC-016`, `MOV-002` | `CIC-016` y `MOV-002` alineados; `CIC-023` se mantiene sin excepciones. |
| Efectos indirectos sobre ciclos antiguos: `CIC-023` restringe solo cambios directos de Movimientos; cambios de `SAL`, `CLA` o devoluciones tardías siguen marcando `Pendiente de revisión` (`CIC-010`) | Consolidación final 6a (`2026-12-09`) | `CUBIERTO` | `CIC-023`, `CIC-010` | No constituye excepción al bloqueo directo. |

---

## 6. Recuento de cobertura

| Fuente | Total | `CUBIERTO` | `SUSTITUIDO` | `NO VIGENTE` | `DIFERIDO` | `FUERA DE CIC` | `PENDIENTE DE DECISIÓN` | `HUECO` |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `SPEC03` | 24 | 11 | 0 | 4 | 1 | 8 | 0 | 0 |
| `SPEC07` | 29 | 8 | 1 | 9 | 2 | 9 | 0 | 0 |
| `SPEC38 §4.1` | 6 | 3 | 0 | 3 | 0 | 0 | 0 | 0 |
| `SPEC27` (no sustituidos) | 13 | 6 | 0 | 1 | 3 | 3 | 0 | 0 |
| Consolidación `MOV` 6a | 3 | 3 | 0 | 0 | 0 | 0 | 0 | 0 |
| **Total** | **75** | **31** | **1** | **17** | **6** | **20** | **0** | **0** |

> Sin criterios en `PENDIENTE DE DECISIÓN` (`0`) ni `HUECO` (`0`).
