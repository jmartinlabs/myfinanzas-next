# Matriz temporal de criterios — Ola 4 (`SAL`, Saldos)

> **Instrumento temporal de recuperación:** Este documento **NO forma parte del Catálogo de Requisitos** (`requirements/`) y se retirará al cerrar `jmartinlabs/myfinanzas-next#4`. Sirve únicamente para verificar exhaustivamente la cobertura de los criterios de aceptación de `SPEC01` (`43 AC`), las reglas de Saldos de `functional-reference-v5.11.md` (`R2`, `F1`–`F3`) y los criterios de `SPEC38` y `SPEC27` que afectan a Saldos, tras la aprobación con modificaciones del propietario (`2026-12-09`) sobre [`requirements/saldos.md`](../../requirements/saldos.md).

## Leyenda de clasificación

- **`CUBIERTO`**: recogido en un requisito de `requirements/saldos.md` (`SAL-001`..`SAL-004`, `SAL-006`..`SAL-013`) o ya cubierto en `CIC`/`INF`.
- **`SUSTITUIDO`**: retirado o reemplazado por una especificación posterior aprobada (`SPEC38`).
- **`NO VIGENTE`**: criterio o regla descartada por decisión expresa del propietario (sin fotografías de cierre ni huellas; sin saldo inicial manual de Comida; sin motivo obligatorio en modificaciones ni comparaciones de impacto financiero; y decisión del propietario, revisión de Saldos, 2026-12-09: eliminación de `Terminal`, `No controlado`, obligación de identificador `S000`/`Sxxx`, y retirada de `SAL-005` pasando los valores predeterminados al diseño).
- **`DIFERIDO`**: regla funcional o de negocio perteneciente a otra área del catálogo (`MOV`, `INV`, `COM`, `DEU`, `TRA`, `CIC`).
- **`FUERA DE SAL`**: detalle técnico, infraestructura, persistencia SQLite/DDL, idempotencia HTTP, concurrencia optimista, seguridad/MFA/CSRF, copias de seguridad, valores predeterminados de campos o diseño de pantalla/UI.
- **`HUECO`**: sin destino cubierto (debe ser `0` al finalizar la ola).

---

## 1. Criterios de `SPEC01` (`43 AC`, `01-saldos-control-specification.md`)

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC01 AC-01` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-006` | Alta con identidad única estable e inmutable y sin Movimiento de apertura; formato `Sxxx` y valores predeterminados pasan a diseño (`FUERA DE SAL`). |
| `SPEC01 AC-02` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-012` | Renombrar conserva identidad y relaciones; contador de revisión es técnico (`FUERA DE SAL`). |
| `SPEC01 AC-03` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-012` | Identidad única e inmutable; formato `Sxxx` y concurrencia atómica pasan a diseño/infra (`FUERA DE SAL`). |
| `SPEC01 AC-04` | `Acceptance checks` | `CUBIERTO` | `SAL-011` | Desactivar excluye de nuevas selecciones, conserva historia y no reajusta importe; advertencia cancelable si saldo distinto de cero. |
| `SPEC01 AC-05` | `Acceptance checks` | `CUBIERTO` | `SAL-011` | Reactivar conserva identidad/apertura, vuelve a selección y no crea hechos ni abre ciclo. |
| `SPEC01 AC-06 (identificador S000)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Eliminada la obligación del identificador técnico `S000`. |
| `SPEC01 AC-06 (contraparte exterior protegida)` | `Acceptance checks` | `CUBIERTO` | `SAL-002`, `SAL-013` | Contraparte exterior visible sin edición/desactivación ordinaria ni posición cero. |
| `SPEC01 AC-07 (Objetivo €)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 | Campo `Objetivo (€)` eliminado del catálogo. |
| `SPEC01 AC-07 (independencia de atributos)` | `Acceptance checks` | `CUBIERTO` | `SAL-004` | Independencia entre `Liquidez`, `Bolsa`, `Permite salida a Exterior`, `Finalidad` y `Estado`. |
| `SPEC01 AC-08` | `Acceptance checks` | `CUBIERTO` | `SAL-004`, `SAL-012` | Independencia de `Permite salida a Exterior`; no reescribe validez de hechos históricos. |
| `SPEC01 AC-09 (control Terminal)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Eliminado el control `Terminal` del modelo de Saldos. |
| `SPEC01 AC-09 (compras sin duplicar)` | `Acceptance checks` | `CUBIERTO` | `MOV-008` | La regla operativa de no duplicar compras y reconocer el gasto al ocurrir queda en `MOV-008`. |
| `SPEC01 AC-10 (control No controlado)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Eliminado el control `No controlado` del modelo de Saldos. |
| `SPEC01 AC-10 (Exterior sin saldo calculable)` | `Acceptance checks` | `CUBIERTO` | `SAL-002`, `SAL-007`, `SAL-013` | `Exterior` sin saldo calculable ni posición cero ficticia. |
| `SPEC01 AC-11` | `Acceptance checks` | `CUBIERTO` | `SAL-003`, `SAL-007`, `SAL-013` | `Cartera de inversión` con valoración global manual opcional informada o `Sin informar`/`No disponible`, sin inventar cero. |
| `SPEC01 AC-12` | `Acceptance checks` | `CUBIERTO` | `SAL-007`, `SAL-013` | Naturaleza visible y declaración explícita (`No disponible`) cuando falte información o cálculo, sin inventar posición. |
| `SPEC01 AC-13` | `Acceptance checks` | `CUBIERTO` | `SAL-003`, `SAL-010` | Rechazo íntegro de datos inválidos (importes mal formados, fechas civiles inexistentes); validaciones puramente técnicas pasan a diseño (`FUERA DE SAL`). |
| `SPEC01 AC-14 (bloqueo rígido y motivo)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario (`CIC-007`..`CIC-010`) | Descartado el bloqueo rígido y el motivo obligatorio en modificaciones. |
| `SPEC01 AC-14 (inmutabilidad con uso)` | `Acceptance checks` | `CUBIERTO` | `SAL-012`, `CIC-010` | Inmutabilidad de naturaleza con operaciones registradas (`SAL-012`) y marcado de ciclos afectados (`CIC-010`). |
| `SPEC01 AC-15` | `Acceptance checks` | `FUERA DE SAL` | `Infra / Concurrencia` | Control de concurrencia optimista por revisión entre dos clientes. |
| `SPEC01 AC-16` | `Acceptance checks` | `FUERA DE SAL` | `Infra / Transaccionalidad` | Rollback atómico en base de datos y error genérico ante fallo de persistencia/auditoría. |
| `SPEC01 AC-17` | `Acceptance checks` | `CUBIERTO` | `SAL-001`, `SAL-011`, `SAL-012` | Referencias preservadas por identidad estable en renombrado y desactivación, sin borrado físico; formato `Sxxx` es `FUERA DE SAL`. |
| `SPEC01 AC-18` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Seguridad API` | Protección de rutas financieras frente a ausencia/caducidad de sesión o MFA parcial. |
| `SPEC01 AC-19` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Autenticación` | Flujo de login, TOTP, límite de intentos y no filtración de secretos. |
| `SPEC01 AC-20` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Seguridad API` | Protección CSRF, origen autorizado, cookies y loopback. |
| `SPEC01 AC-21` | `Acceptance checks` | `FUERA DE SAL` | `SEG / Recuperación` | Uso único de códigos de recuperación y revocación de sesiones previas. |
| `SPEC01 AC-22` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Comportamiento visual responsivo 390/1440 px y accesibilidad de teclado. |
| `SPEC01 AC-23` | `Acceptance checks` | `FUERA DE SAL` | `Infra / Idempotencia` | Clave de idempotencia HTTP en altas. |
| `SPEC01 AC-24` | `Acceptance checks` | `FUERA DE SAL` | `ADM / Infra` | Copias de seguridad coherentes durante escrituras. |
| `SPEC01 AC-25` | `Acceptance checks` | `FUERA DE SAL` | `ADM / Infra` | Restauración aislada de base de datos y verificación de acceso. |
| `SPEC01 AC-26` | `Acceptance checks` | `FUERA DE SAL` | `ADM / Infra` | Errores de copia de seguridad / restauración y preservación de copias válidas. |
| `SPEC01 AC-27 (taxonomías V1, Terminal, No controlado)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Eliminadas las taxonomías `Tipo × Control` de V1, `Terminal` y `No controlado`. |
| `SPEC01 AC-27 (naturalezas vigentes)` | `Acceptance checks` | `CUBIERTO` | `SAL-003` | Modelo simplificado a `Efectivo`, `Cartera de inversión` y `Exterior`. |
| `SPEC01 AC-28 (valores predeterminados)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Retirado `SAL-005`: los valores predeterminados de alta (`Estado Activa`, switches `No`) pasan al diseño. |
| `SPEC01 AC-28 (independencia de atributos)` | `Acceptance checks` | `CUBIERTO` | `SAL-004` | Independencia de `Finalidad` (informativa, condicionada por naturaleza), `Estado` y los tres atributos booleanos. |
| `SPEC01 AC-29 (Objetivo €)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 | Campo `Objetivo (€)` eliminado del catálogo. |
| `SPEC01 AC-29 (ausencia, precisión y signo)` | `Acceptance checks` | `CUBIERTO` | `SAL-006`, `SAL-010`, `SAL-013` | Ausencia preservada sin convertirse en cero, céntimos exactos y signos admitidos sin restricción inventada. |
| `SPEC01 AC-30 (ausencia de filtro por Fecha apertura)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 (`SAL-007`) | Eliminada la regla de no filtrar por `Fecha apertura`; ahora se acumulan movimientos desde la apertura inclusive. |
| `SPEC01 AC-30 (cálculo de saldo actual)` | `Acceptance checks` | `CUBIERTO` | `SAL-007` | El saldo actual de `Efectivo` suma apertura más entradas menos salidas vigentes desde `Fecha apertura` inclusive (o todos desde cero si no hay fecha). |
| `SPEC01 AC-31` | `Acceptance checks` | `CUBIERTO` | `SAL-009` | El histórico no presenta posiciones anteriores a `Fecha apertura` y los movimientos anteriores a esa fecha no se recortan ni se borran. |
| `SPEC01 AC-32 (valores predeterminados M2)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Retirado `SAL-005`: los valores predeterminados de los campos (`M2`) pasan al diseño. |
| `SPEC01 AC-32 (opcionalidad de aperturas M1)` | `Acceptance checks` | `CUBIERTO` | `SAL-006` | La regla vigente de apertura opcional con `Fecha apertura` obligatoria si se informa `Saldo apertura` queda en `SAL-006`. |
| `SPEC01 AC-33` | `Acceptance checks` | `CUBIERTO` | `SAL-006`, `SAL-010` | `Saldo apertura` opcional con `Fecha apertura` obligatoria si se informa apertura; admite cero y negativos; ausencia conservada y cero neutro en saldo actual. |
| `SPEC01 AC-34 (identificador S000 y defaults)` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Eliminada la obligación del identificador `S000` y los defaults de alta. |
| `SPEC01 AC-34 (contraparte exterior sin edición ni saldo)` | `Acceptance checks` | `CUBIERTO` | `SAL-002` | Contraparte exterior sin edición ordinaria ni saldo calculable. |
| `SPEC01 AC-35` | `Acceptance checks` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 (`SAL-005` retirado) | Defaults POST/PATCH de indicadores pasan al diseño; el rechazo de datos inválidos técnicos pasa al diseño. |
| `SPEC01 AC-36` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Trazabilidad de aprobación visual de pantallas E1.1. |
| `SPEC01 AC-37` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Disposición de listado, ficha y edición a 390/1440 px. |
| `SPEC01 AC-38` | `Acceptance checks` | `CUBIERTO` | `CIC-005`, `CIC-013`, `CIC-021`, `CIC-022` | Estado de cabecera de ciclos cubierto en `CIC`; UI es `FUERA DE SAL`. |
| `SPEC01 AC-39` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño de pantallas` | Estructura de formulario E1.1 (las reglas funcionales están en `SAL-003`, `SAL-004`). |
| `SPEC01 AC-40` | `Acceptance checks` | `FUERA DE SAL` | `UI / Verificación visual` | Capturas 390/1440 px y pruebas de accesibilidad visual. |
| `SPEC01 AC-41` | `Acceptance checks` | `CUBIERTO` | `SAL-006`, `SAL-013` | Ausencia distinguible (`Sin informar`), nunca convertida silenciosamente en `No` ni en cero. |
| `SPEC01 AC-42` | `Acceptance checks` | `FUERA DE SAL` | `UI / Accesibilidad` | Operación por teclado, foco, contraste y etiquetas de switches. |
| `SPEC01 AC-43` | `Acceptance checks` | `FUERA DE SAL` | `UI / Diseño visual` | Tema claro sin modo oscuro. |

---

## 2. Reglas de `functional-reference-v5.11.md` (`R2` Saldos y `F1`–`F3`)

| Referencia | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| Definición de Saldo frente a Deudas (`Deudas no son Saldos`) | `R2` | `CUBIERTO` | `SAL-001` | Un Saldo representa cuenta, efectivo, posición agregada de inversión o contraparte exterior; las deudas no son Saldos (`DEU`). |
| Clasificación `Efectivo`, `Cartera de inversión`, `Exterior` (eliminados `Terminal` y `No controlado`) | `R2`, `F1` | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 (`SAL-003`) | Eliminados `Terminal`, `No controlado` y taxonomías de V1; modelo simplificado en `SAL-003` (renombrada a `Cartera de inversión` en consolidación 6a). |
| Fórmulas de Saldo actual (`Efectivo`, `Cartera de inversión` manual opcional, `Exterior` no aplicable) | `R2`, `F3` | `CUBIERTO` | `SAL-007` | Fórmulas simplificadas en vivo; `Efectivo` acumula desde `Fecha apertura` inclusive (o todos desde cero si no hay fecha). |
| No representar un saldo no calculable como cero | `R2`, `F3` | `CUBIERTO` | `SAL-013` | Distinción explícita entre `No aplicable`, `Sin informar`, `No disponible` y cero real. |
| Independencia de atributos y regla de `Liquidez = Sí`, `Bolsa = Sí` y `Permite salida a Exterior` | `R2`, `F2` | `CUBIERTO` | `SAL-004` | Solo `Liquidez = Sí` integra colchón; `Bolsa = Sí` determina apartado de bolsas del Resumen; `Permite salida a Exterior` habilita salida directa. |
| Reglas operativas de Movimientos (`Ingreso`, `Gasto`, `Transferencia`, compras sin duplicar; `Terminal` eliminado) | `R2` | `CUBIERTO` | `MOV-006`..`MOV-009` | Tipología y reglas operativas cubiertas en `MOV` (`Terminal` es `NO VIGENTE` en `SAL-003`/`MOV-008`). |
| Reglas específicas de `Amortización deuda` | `R2` | `DIFERIDO` | `DEU` | El tipo base está en `MOV-006`; las reglas específicas de principal, intereses y vínculo con deuda corresponden a `DEU`. |
| Reglas de cantidad, precio, valoración y resultado abierto de instrumentos | `R5` | `NO VIGENTE` | Decisión del propietario, 2026-12-09 | Eliminadas las reglas de inversión por instrumento (cantidad, precio, valoración y resultado abierto); `Cartera de inversión` usa valoración global manual opcional en `SAL-003` y `SAL-007`. |
| Saldo inicial de Comida confirmado manualmente al abrir ciclo | `R3`, `R4` | `NO VIGENTE` | Decisión del propietario (`CIC-003`, `CIC-004`) | Eliminado el saldo inicial manual de Comida; su seguimiento pertenece a Movimientos (`SAL-008` sin referencia a Comida). |

---

## 3. Criterios de `SPEC38` y `SPEC27` que afectan a Saldos

> Los 57 AC de `SPEC38` y los AC sustituidos de `SPEC27` están clasificados íntegramente en [`matriz-inf-f1.md`](matriz-inf-f1.md) y [`matriz-cic-fundamentos.md`](matriz-cic-fundamentos.md). Aquí se recogen únicamente los aspectos específicos de Saldos derivados de esas especificaciones.

| Criterio | Sección | Clasificación | Destino | Nota breve |
| --- | --- | --- | --- | --- |
| `SPEC38 §3.1 Stock` (contraparte exterior excluida de efectivo total a Fin) | `§3.1` | `CUBIERTO` | `SAL-002`, `SAL-008` | La contraparte exterior está fuera del perímetro patrimonial; corte a fecha determinada para informes. |
| `SPEC38 AC-14` (renombrar cuenta con identidad estable refleja nombre vigente en informes vivos) | `§9` | `CUBIERTO` | `SAL-012` | Además de `CIC-010`/`INF-005`, el renombrado conserva identidad y se refleja en vivo. |
| `SPEC38 AC-16`, `AC-18`, `AC-30` (stock en fecha de corte, no aditividad entre ciclos) | `§9` | `CUBIERTO` | `SAL-008`, `INF-008` | Consulta de posición a fecha de corte para informes, sin exigir valoraciones históricas para todos los tipos ni fotografías patrimoniales. |
| `SPEC38` guardado de motivo/huella/comparación en cambios de Saldo (`apps/api/src/saldos.ts` `RECTIFICATION_REQUIRED`) | `§3.4` | `NO VIGENTE` | Decisión del propietario (`CIC-008`, `CIC-009`, `SAL-012`) | Eliminados el motivo obligatorio en modificaciones y la comparación detallada de impacto financiero. |
| `SPEC27 AC-07`, `AC-16` (efectivo/posiciones a Fin incluyen hechos anteriores hasta Fin y excluyen posteriores) | `§9` | `CUBIERTO` | `SAL-008` | Consulta de posición a fecha determinada (`Efectivo` entre `Fecha apertura` y fecha de corte inclusive; `Cartera de inversión` con valoración informada o `No disponible`); fotografías persistidas son `NO VIGENTE` (`INF-005`). |
| `SPEC39 §6 (restricción de Terminal)` | Código V1 | `NO VIGENTE` | Decisión del propietario, revisión de Saldos, 2026-12-09 | Eliminado el control `Terminal` y su restricción específica ante devoluciones. |
| `SPEC39 §6 (inmutabilidad de naturaleza)` | Código V1 | `CUBIERTO` | `SAL-012` | La prohibición de cambiar la naturaleza de un Saldo con operaciones registradas queda en `SAL-012`. |

---

## Resumen de clasificación

| Clasificación | Recuento |
| --- | --- |
| `CUBIERTO` | 35 |
| `NO VIGENTE` | 17 |
| `DIFERIDO` | 1 |
| `FUERA DE SAL` | 17 |
| `SUSTITUIDO` | 0 |
| `HUECO` | 0 |
| **Total de filas evaluadas** | **70** |

- **HUECO:** `0`
- **PENDIENTE DE DECISIÓN sin reportar:** `0`
