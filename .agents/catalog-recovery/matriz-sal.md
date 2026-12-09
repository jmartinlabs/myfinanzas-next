# Matriz temporal de criterios — Ola 4 (`SAL`, Saldos)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC01` (`43 AC`), las reglas de Saldos de `functional-reference-v5.11.md` (`R2`, `F1`–`F3`) y los criterios de `SPEC38` y `SPEC27` que afectan a Saldos, aplicando las decisiones vigentes de Next.

## Leyenda de clasificación

- **`CUBIERTO`**: recogido en un requisito de `requirements/saldos.md` (`SAL-001`..`SAL-013`) o ya cubierto en `CIC`/`INF`.
- **`SUSTITUIDO`**: retirado o reemplazado por una especificación posterior aprobada (`SPEC38`).
- **`NO VIGENTE`**: criterio o regla descartada por decisión expresa del propietario (sin fotografías de cierre ni huellas; sin saldo inicial manual de Comida; sin motivo obligatorio en modificaciones ni comparaciones de impacto financiero).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo (`MOV`, `INV`, `COM`, `DEU`, `TRA`, `CIC`).
- **`FUERA DE SAL`**: detalle técnico, infraestructura, persistencia SQLite/DDL, idempotencia HTTP, concurrencia optimista, seguridad/MFA/CSRF, copias de seguridad o diseño de pantalla/UI.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ola).

---

## 1. Criterios de `SPEC01` (`43 AC`, `01-saldos-control-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC01 AC-01` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-005`, `SAL-006` | Alta con ID persistente e inmutable, misma ficha y sin Movimiento de apertura. |
| `SPEC01 AC-02` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-012` | Renombrar conserva ID y relaciones; contador de revisión es técnico (`FUERA DE SAL`). |
| `SPEC01 AC-03` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-012` | Rechazo de cambio/duplicación/reutilización de ID; concurrencia atómica es `FUERA DE SAL`. |
| `SPEC01 AC-04` | `Acceptance checks` | `CUBIERTO` | `SAL-011` | Desactivar excluye de nuevas selecciones, conserva historia y no reajusta importe. |
| `SPEC01 AC-05` | `Acceptance checks` | `CUBIERTO` | `SAL-011` | Reactivar conserva ID/apertura, vuelve a selección y no crea hechos ni abre ciclo. |
| `SPEC01 AC-06` | `Acceptance checks` | `CUBIERTO` | `SAL-002`, `SAL-013` | `S000` visible como contraparte técnica protegida, sin edición/desactivación ni posición cero. |
| `SPEC01 AC-07` | `Acceptance checks` | `CUBIERTO` | `SAL-004` | Independencia entre `Liquidez`, `Finalidad`, `Objetivo (€)`, `Estado`, bolsa y permiso exterior. |
| `SPEC01 AC-08` | `Acceptance checks` | `CUBIERTO` | `SAL-004`, `SAL-012` | Independencia de `Permite salida a Exterior`; no reescribe validez de hechos históricos. |
| `SPEC01 AC-09` | `Acceptance checks` | `CUBIERTO` | `SAL-007`, `SAL-013` | Control `Terminal` sin saldo actual convencional ni cero; regla de compras sin duplicar diferida a `MOV`. |
| `SPEC01 AC-10` | `Acceptance checks` | `CUBIERTO` | `SAL-007`, `SAL-013` | `No controlado` y `Exterior` diferenciados y sin posición cero ficticia. |
| `SPEC01 AC-11` | `Acceptance checks` | `CUBIERTO` | `SAL-003`, `SAL-007`, `SAL-013` | `Manual` conceptual devuelve valor directo o ausente, sin fecha efectiva ni pares no contrastados. |
| `SPEC01 AC-12` | `Acceptance checks` | `CUBIERTO` | `SAL-007`, `SAL-013` | `Movimientos` e `Inversiones` muestran configuración o declaran falta de motor sin inventar posición. |
| `SPEC01 AC-13` | `Acceptance checks` | `CUBIERTO` | `SAL-003`, `SAL-010` | Rechazo íntegro de `Tipo`/`Control` desconocidos, fechas irreales, precisión extra u overflow; distinguir pares no contrastados. |
| `SPEC01 AC-14` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-007`..`CIC-010`, `SAL-010`, `SAL-012`) | Descartado el bloqueo rígido/motivo obligatorio en modificaciones; modificación ordinaria con marcado de ciclos y guarda específica de `Terminal` con devoluciones vigentes en `SAL-010`. |
| `SPEC01 AC-15` | `Acceptance checks` | `FUERA DE SAL` | `Infra / Concurrencia` | Control de concurrencia optimista por revisión entre dos clientes. |
| `SPEC01 AC-16` | `Acceptance checks` | `FUERA DE SAL` | `Infra / Transaccionalidad` | Rollback atómico en base de datos y error genérico ante fallo de persistencia/auditoría. |
| `SPEC01 AC-17` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-011`, `SAL-012` | Referencias por `Sxxx` preservadas en renombrado y desactivación, sin borrado en cascada. |
| `SPEC01 AC-18` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Seguridad API` | Protección de rutas financieras frente a ausencia/caducidad de sesión o MFA parcial. |
| `SPEC01 AC-19` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Autenticación` | Flujo de login, TOTP, límite de intentos y no filtración de secretos. |
| `SPEC01 AC-20` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Seguridad API` | Protección CSRF, origen autorizado, cookies y loopback. |
| `SPEC01 AC-21` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Recuperación` | Uso único de códigos de recuperación y revocación de sesiones previas. |
| `SPEC01 AC-22` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Comportamiento visual responsivo 390/1440 px y accesibilidad de teclado. |
| `SPEC01 AC-23` | `Acceptance checks` | `FUERA DE SAL` | `Infra / Idempotencia` | Clave de idempotencia HTTP en altas. |
| `SPEC01 AC-24` | `Acceptance checks` | `FUERA DE SAL` | `ADM / Infra` | Copias de seguridad coherentes durante escrituras. |
| `SPEC01 AC-25` | `Acceptance checks` | `FUERA DE SAL` | `ADM / Infra` | Restauración aislada de base de datos y verificación de acceso. |
| `SPEC01 AC-26` | `Acceptance checks` | `FUERA DE SAL` | `ADM / Infra` | Errores de copia de seguridad / restauración y preservación de copias válidas. |
| `SPEC01 AC-27` | `Acceptance checks` | `CUBIERTO` | `SAL-003` | Catálogo de los seis pares utilizados (`F1`), sin convertir la muestra en matriz exhaustiva. |
| `SPEC01 AC-28` | `Acceptance checks` | `CUBIERTO` | `SAL-004`, `SAL-005` | `Finalidad` opcional, `Estado` inicial `Activa`, tres indicadores independientes con `No` inicial en alta y conservación en edición. |
| `SPEC01 AC-29` | `Acceptance checks` | `CUBIERTO` | `SAL-004`, `SAL-005`, `SAL-010`, `SAL-013` | `Objetivo (€)` opcional en céntimos exactos, ausencia preservada (nunca cero) y sin restricción de signo inventada. |
| `SPEC01 AC-30` | `Acceptance checks` | `CUBIERTO` | `SAL-007` | El saldo actual de `Movimientos` suma apertura + entradas − salidas sin filtrar por `Fecha apertura`. |
| `SPEC01 AC-31` | `Acceptance checks` | `CUBIERTO` | `SAL-009` | El histórico por periodo comprueba `Fecha apertura` para no mostrar posiciones anteriores, sin borrar ni filtrar hechos de saldo actual. |
| `SPEC01 AC-32` | `Acceptance checks` | `CUBIERTO` | `SAL-005`, `SAL-006` | Contrato de aplicación M1/M2 sobre opcionalidad, no aplicabilidad en `S000` y valores iniciales. |
| `SPEC01 AC-33` | `Acceptance checks` | `CUBIERTO` | `SAL-006`, `SAL-010` | `Fecha apertura` y `Saldo apertura` opcionales e independientes; admite cero y negativos; `null` conservado y usado como cero neutro en saldo actual. |
| `SPEC01 AC-34` | `Acceptance checks` | `CUBIERTO` | `SAL-002`, `SAL-006` | `S000` sin aperturas aplicables ni edición ordinaria, conservando datos existentes sin aplicar defaults de alta. |
| `SPEC01 AC-35` | `Acceptance checks` | `CUBIERTO` | `SAL-005`, `SAL-010` | Omisión en alta aplica `No` a indicadores; `null`/inválido se rechaza; omisión en edición conserva valor o ausencia histórica. |
| `SPEC01 AC-36` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Trazabilidad de aprobación visual de pantallas E1.1. |
| `SPEC01 AC-37` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Disposición de listado, ficha y edición a 390/1440 px. |
| `SPEC01 AC-38` | `Acceptance checks` | `DIFERIDO` | `CIC` (`CIC-005`, `CIC-013`, `CIC-021`, `CIC-022`) | Estado de cabecera de ciclos según disponibilidad del maestro único de ciclos; UI es `FUERA DE SAL`. |
| `SPEC01 AC-39` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Estructura de formulario E1.1 (las reglas funcionales están en `SAL-003`..`SAL-005`). |
| `SPEC01 AC-40` | `Acceptance checks` | `FUERA DE SAL` | `UI / Verificación visual` | Capturas 390/1440 px y pruebas de accesibilidad visual. |
| `SPEC01 AC-41` | `Acceptance checks` | `CUBIERTO` | `SAL-005`, `SAL-013` | Ausencia histórica en indicadores booleanos distinguible («Sin informar»/ausente), nunca convertida silenciosamente en `No`. |
| `SPEC01 AC-42` | `Acceptance checks` | `FUERA DE SAL` | `UI / Accesibilidad` | Operación por teclado, foco, contraste y etiquetas de switches. |
| `SPEC01 AC-43` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño visual` | Tema claro sin modo oscuro. |

---

## 2. Reglas de `functional-reference-v5.11.md` (`R2` Saldos y `F1`–`F3`)

| Referencia | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| Definición de Saldo frente a Deudas (`Deudas no son Saldos`) | `R2` | `CUBIERTO` | `SAL-001` | Un Saldo representa cuenta, efectivo, posición agregada de inversión o contraparte técnica; nunca una deuda (`DEU`). |
| Distinción `Tipo` × `Control` y seis pares utilizados | `R2`, `F1` | `CUBIERTO` | `SAL-003` | `Tipo` y `Control` independientes; seis pares utilizados más soporte conceptual `Manual`. |
| Fórmulas de Saldo actual (`Movimientos`, `Inversiones/Efectivo`, `Inversiones/Inversión`, `Manual`, `Terminal`/`No controlado`/`Exterior`) | `R2`, `F3` | `CUBIERTO` | `SAL-007` | Fórmulas y condición de posición por control, sin filtro de `Fecha apertura` en saldo actual. |
| No representar un saldo no calculable como cero | `R2`, `F3` | `CUBIERTO` | `SAL-013` | Declaración explícita ante ausencia de cálculo o motor, nunca cero ficticio. |
| Independencia de atributos y regla de `Liquidez = Sí` y `Permite salida a Exterior` | `R2`, `F2` | `CUBIERTO` | `SAL-004` | Solo `Liquidez = Sí` integra colchón; `Permite salida a Exterior` habilita salida directa de gasto. |
| Reglas operativas de Movimientos y Terminal (`Ingreso`, `Gasto`, `Transferencia`, `Amortización deuda`, compras desde Terminal sin duplicar) | `R2` | `DIFERIDO` | `MOV` (Movimientos) | Tipología y validaciones operativas de movimientos y terminal. |
| Reglas de cantidad, precio, valoración y resultado abierto de instrumentos | `R5` | `DIFERIDO` | `INV` (Inversiones) | Cálculo de posiciones y valoración por instrumento; `SAL-007` consume el agregado. |
| Saldo inicial de Comida confirmado manualmente al abrir ciclo | `R3`, `R4` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, `CIC-004`, `SAL-008`) | Eliminado el saldo inicial manual de Comida; su saldo se controla por Movimientos. |

---

## 3. Criterios de `SPEC38` y `SPEC27` que afectan a Saldos

> Los 57 AC de `SPEC38` y los AC sustituidos de `SPEC27` están clasificados íntegramente en [`matriz-inf-f1.md`](matriz-inf-f1.md) y [`matriz-cic-fundamentos.md`](matriz-cic-fundamentos.md). Aquí se recogen únicamente los aspectos específicos de Saldos derivados de esas especificaciones.

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 §3.1 Stock` (`S000`/Exterior excluido de efectivo total a Fin) | `§3.1` | `CUBIERTO` | `SAL-002`, `SAL-008` | `S000` es contraparte técnica fuera del efectivo patrimonial; corte a Fin del ciclo. |
| `SPEC38 AC-14` (renombrar cuenta con ID estable refleja nombre vigente en informes vivos) | `§9` | `CUBIERTO` | `SAL-012` | Además de `CIC-010`/`INF-005`, el renombrado conserva ID y se refleja en vivo. |
| `SPEC38 AC-16`, `AC-18`, `AC-30` (stock en fecha de corte, no aditividad entre ciclos) | `§9` | `CUBIERTO` | `SAL-008`, `INF-008` | Saldo en fecha de corte del ciclo, no aditivo entre ciclos; traspasos no duplican ni destruyen total. |
| `SPEC38` guardado de motivo/huella/comparación en cambios de Saldo (`apps/api/src/saldos.ts` `RECTIFICATION_REQUIRED`) | `§3.4` | `NO VIGENTE` | Decisión del propietario (`CIC-008`, `CIC-009`, `SAL-012`) | Eliminados el motivo obligatorio en modificaciones y la comparación detallada de impacto financiero. |
| `SPEC27 AC-07`, `AC-16` (efectivo/posiciones a Fin incluyen hechos anteriores hasta Fin y excluyen posteriores) | `§9` | `CUBIERTO` | `SAL-008` | Corte inclusivo a fecha de fin/corte del ciclo sin doble cómputo; las fotografías persistidas son `NO VIGENTE` (`INF-005`). |
| `SPEC39 §6` (evidencia en `apps/api/src/saldos.ts`: bloqueo de cambio a `Terminal` con compras con devolución vigente) | Código V1 | `CUBIERTO` | `SAL-010` | Invariante de consistencia preservado al cambiar `Control` a `Terminal`. |

---

## Resumen de clasificación

| Clasificación | Recuento |
| --- | --- |
| `CUBIERTO` | 34 |
| `NO VIGENTE` | 3 |
| `DIFERIDO` | 3 |
| `FUERA DE SAL` | 17 |
| `SUSTITUIDO` | 0 |
| `HUECO` | 0 |
| **Total de filas evaluadas** | **57** |

- **HUECO:** `0`
- **PENDIENTE DE DECISIÓN sin reportar:** `0`
