# PF-017 — Importación inicial asistida

## Objetivo

Incorporar progresivamente la información financiera seleccionada de Excel en MyFinanzas Next, conservando fechas, ciclos y relaciones, con progreso observable, incidencias revisables, reanudación sin duplicados y conciliación final.

La importación de datos financieros es distinta de las migraciones de esquema nativas de Rails. Este proceso no automatiza clics ni implementa el asistente visual completo.

## Dominios y capacidades participantes

- **CIC:** `Cycles.ImportHistoricalCycle`, `Cycles.ResolveCycle` (`CIC-006`, `CIC-013`..`CIC-015`, `CIC-017`..`CIC-020`).
- **PLA:** `Planning.ResolveAdvanceDraft` para resolver el borrador anticipado respecto al ciclo abierto final cuando existe (`PLA-013`).
- **CUE:** `Accounts.Create`, `Accounts.GetPosition` (`CUE-005`, `CUE-006`).
- **MOV:** `Movements.Register` para movimientos reales dentro del seguimiento (`MOV-001`..`MOV-014`, `ING-001`, `TRA-001` y demás variantes aplicables).
- **DEU:** `Debts.PositionsAtDate` para consultar la situación económica derivada en el corte temporal simulado y `Debts.RegisterInternalRepayment` para registrar reposiciones reales mediante el movimiento canónico (`DEU-002`, `DEU-003`, `DEU-004`, `DEU-009`, `DEU-011`).
- **GAS:** `Expenses.ManageHistoricalExpense` para gastos acreditados anteriores al seguimiento (`GAS-005`).
- **INV:** `Investments.SetPriorCapital` para capital anterior (`INV-004`).
- **NOM:** `Payroll.RegisterPayslip` para histórico salarial (`NOM-006`).
- **INF:** `Reports.CycleAndPeriodSummary` y cálculos propietarios para la conciliación (`INF-001`, `INF-002`).

Las capacidades canónicas conservan la propiedad de las validaciones. El proceso aporta una referencia de reloj aislada únicamente para esta ejecución (`CIC-020`, puerto `D3`); no sustituye la fecha civil real del hecho ni cambia el reloj de las operaciones ordinarias.

## Límites de datos

- Se incorpora primero la secuencia completa de ciclos disponible en el origen mediante `Cycles.ImportHistoricalCycle`, como una unidad atómica de la migración inicial (`CIC-006`, `CIC-013`). Se preservan las fechas reales de inicio y el `Mes financiado`; los ciclos anteriores al último quedan `Cerrado` / `Sin validar` y sus fines se derivan de la fecha de inicio del ciclo siguiente. El último queda `Abierto` / `Sin validar` y sin fecha de fin (`CIC-014`). No se usa `Cycles.CreateCycle`, `Cycles.CloseAndOpen` ni `Cycles.ValidateCycle` para reproducir la historia; no se fabrican validaciones ni hechos para completar periodos. Si existe un borrador anticipado, antes de escribir se solicita la decisión explícita de usarlo o empezar de cero. Al incorporar el ciclo abierto final, `Planning.ResolveAdvanceDraft` aplica esa decisión en la misma transacción: vincula el contenido al ciclo abierto o elimina el borrador e inicia la planificación vacía. Una cancelación, conflicto o fallo revierte la secuencia completa y conserva intacto el borrador. Si no existe borrador, esta resolución no añade una operación. Si el conjunto de ciclos no puede validarse íntegramente, no se incorporan ciclos ni correspondencias parciales. La correspondencia de origen permanece en el registro técnico de importación, sin atributos ni procedencia añadidos a `CICLO`.
- Después de incorporar el maestro completo, se reproducen cronológicamente los `Movimiento`s del Excel que pertenecen al seguimiento, conservando su fecha real, ciclo resuelto por `CIC-017` y relaciones de origen.
- Las obligaciones internas no se importan como estados o saldos independientes: se reproducen únicamente sus movimientos financieros reales dentro del seguimiento mediante capacidades canónicas. No se importan obligaciones liquidadas o anuladas como datos de obligación ni se crean mecanismos especiales para esos casos. Un ciclo `Cerrado / Sin validar` conserva el hecho de su cierre operativo sin crear una validación. Ese estado precargado no se aplica por adelantado a la elegibilidad de préstamos. Para cada movimiento, el reloj aislado se fija en su fecha real y `Cycles.ResolveCycle` y `Debts.PositionsAtDate` evalúan el corte temporal correspondiente. En este corte, el cierre histórico efectivo del ciclo asociado se considera alcanzado solo desde la fecha de inicio del ciclo siguiente, que delimita el evento de cierre de `CIC-014`; antes de esa fecha, las obligaciones se evalúan como existentes antes del cierre aunque el maestro final ya esté precargado. Así una reposición anterior al cierre se valida antes de la caducidad; después, solo se admite si la situación derivada y las reglas vigentes de `DEU` lo permiten. Esta proyección temporal solo se usa en la consulta `PositionsAtDate` con el reloj de importación; no cambia el ciclo persistido, la regla financiera ni el reloj ordinario, y no invoca cierres ni fabrica validaciones (`CIC-014`, `CIC-020`). Si un registro del origen no supera una validación canónica, se presenta como incidencia para revisión y no se fuerza ni se omite silenciosamente.
- Los gastos acreditados anteriores al inicio se incorporan selectivamente como `GASTO_HISTORICO` (`GAS-005`), fuera de `MOVIMIENTO`, cuenta y ciclo.
- Los saldos de apertura, capital anterior de inversiones e histórico salarial usan sus capacidades y reglas vigentes (`CUE-005`, `INV-004`, `NOM-006`). No se reconstruyen ingresos ni transferencias anteriores al inicio y no se crea un histórico financiero general.
- La cobertura de cada ámbito y periodo se declara `Completa`, `Parcial` o `No disponible`; los intervalos sin información no representan cero.

## Secuencia de proceso

1. Identificar la fuente y registrar una huella estable del archivo y los ámbitos temporales/de datos declarados.
2. Leer y clasificar filas sin escribir todavía; detectar estructura no reconocida, relaciones ausentes o cobertura insuficiente y mostrarlas como incidencias.
3. Si existe borrador anticipado, obtener fuera de la transacción la decisión explícita prevista en `PLA-013`. Validar e incorporar como unidad atómica la secuencia de ciclos mediante `Cycles.ImportHistoricalCycle`; al abrir el ciclo final, revalidar el borrador y resolverlo con `Planning.ResolveAdvanceDraft` en la misma transacción. Si se cancela, hay un conflicto o falla cualquier paso, rechazar la unidad completa, conservar el borrador y no iniciar la reproducción de movimientos.
4. Reproducir cronológicamente los demás hechos mediante sus capacidades canónicas. Cada operación y su correspondencia técnica de origen/destino se confirman atómicamente.
5. Mostrar avance y resultados a partir de las correspondencias confirmadas. Al reanudar, omitir las filas cuya correspondencia figure `Presente` y cuyo destino exista, y omitir sin recrear las filas cuya disposición sea `Eliminado manualmente`. Si una correspondencia `Presente` ya no tiene destino, marcar la importación para revisión en vez de volver a crear el gasto silenciosamente.
6. Si la huella del archivo cambia durante o entre sesiones, detener la importación antes de aplicar nuevas filas y solicitar revisión de las diferencias. No continuar automáticamente con el archivo modificado.
7. Conciliar saldos y resultados finales con los totales aportados por Excel en los mismos ámbitos temporales, diferenciando faltantes y exclusiones; cerrar la importación solo tras resolver las incidencias que impidan conciliación.

## Garantías

- La escritura de cada resultado canónico y de su correspondencia técnica de origen es atómica. Un reintento técnico o una reanudación no duplica efectos financieros. La secuencia de ciclos, sus correspondencias y la resolución del borrador anticipado (si existe) se confirman como unidad de inicialización, sin exponer maestro o planificación parcial.
- Al eliminar manualmente un `GASTO_HISTORICO` importado, la misma transacción elimina el destino y cambia la disposición de su correspondencia a `Eliminado manualmente`; la correspondencia estable se conserva como supresión intencional para impedir que una reanudación vuelva a importar el registro. Esta disposición no conserva el gasto ni añade historial financiero.
- Una fila no se considera procesada por haber sido leída o validada: su correspondencia se registra junto con el destino confirmado.
- La huella y clave de fila de origen se usan para la idempotencia técnica. Coincidencias de fecha e importe no se usan como identidad, porque dos hechos legítimos pueden coincidir.
- Un error, cambio de archivo o falta de conciliación no modifica registros ya confirmados en otras operaciones ni permite continuar silenciosamente.
- La experiencia visual, mapeos detallados de columnas y reglas de conciliación por cada dominio se definen en SPEC posteriores; no cambian los requisitos ni capacidades de este proceso.
