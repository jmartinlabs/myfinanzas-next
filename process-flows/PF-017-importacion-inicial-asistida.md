# PF-017 — Importación inicial asistida

## Objetivo

Incorporar progresivamente la información financiera seleccionada de Excel en MyFinanzas Next, conservando fechas, ciclos y relaciones, con progreso observable, incidencias revisables, reanudación sin duplicados y conciliación final.

La importación de datos financieros es distinta de las migraciones de esquema nativas de Rails. Este proceso no automatiza clics ni implementa el asistente visual completo.

## Dominios y capacidades participantes

- **CIC:** `Cycles.ImportHistoricalCycle`, `Cycles.CreateCycle`, `Cycles.ResolveCycle` (`CIC-006`, `CIC-013`, `CIC-017`, `CIC-020`).
- **CUE:** `Accounts.Create`, `Accounts.GetPosition` (`CUE-005`, `CUE-006`).
- **MOV:** `Movements.Register` para movimientos reales dentro del seguimiento (`MOV-001`..`MOV-014`, `ING-001`, `TRA-001` y demás variantes aplicables).
- **GAS:** `Expenses.ManageHistoricalExpense` para gastos acreditados anteriores al seguimiento (`GAS-005`).
- **INV:** `Investments.SetPriorCapital` para capital anterior (`INV-004`).
- **NOM:** `Payroll.RegisterPayslip` para histórico salarial (`NOM-006`).
- **INF:** `Reports.CycleAndPeriodSummary` y cálculos propietarios para la conciliación (`INF-001`, `INF-002`).

Las capacidades canónicas conservan la propiedad de las validaciones. El proceso aporta una referencia de reloj aislada únicamente para esta ejecución (`CIC-020`, puerto `D3`); no sustituye la fecha civil real del hecho ni cambia el reloj de las operaciones ordinarias.

## Límites de datos

- Se incorporan los `Movimiento`s del Excel que pertenecen al seguimiento, manteniendo su fecha real, ciclo resuelto por `CIC-017` y relaciones de origen. Los ciclos históricos se incorporan con fechas y `Mes financiado` reales conforme a `CIC-006` y `Cycles.ImportHistoricalCycle`; no se fabrican validaciones ni hechos para completar periodos. La correspondencia de origen permanece en el registro técnico de importación, sin atributos ni procedencia añadidos a `CICLO`.
- Los gastos acreditados anteriores al inicio se incorporan selectivamente como `GASTO_HISTORICO` (`GAS-005`), fuera de `MOVIMIENTO`, cuenta y ciclo.
- Los saldos de apertura, capital anterior de inversiones e histórico salarial usan sus capacidades y reglas vigentes (`CUE-005`, `INV-004`, `NOM-006`). No se reconstruyen ingresos ni transferencias anteriores al inicio y no se crea un histórico financiero general.
- La cobertura de cada ámbito y periodo se declara `Completa`, `Parcial` o `No disponible`; los intervalos sin información no representan cero.

## Secuencia de proceso

1. Identificar la fuente y registrar una huella estable del archivo y los ámbitos temporales/de datos declarados.
2. Leer y clasificar filas sin escribir todavía; detectar estructura no reconocida, relaciones ausentes o cobertura insuficiente y mostrarlas como incidencias.
3. Reproducir los hechos por fecha mediante las capacidades canónicas. Cada operación financiera y su correspondencia técnica de origen/destino se confirman atómicamente.
4. Mostrar avance y resultados a partir de las correspondencias confirmadas. Al reanudar, omitir solo las filas ya asociadas a destinos confirmados de la misma fuente sin cambios.
5. Si la huella del archivo cambia durante o entre sesiones, detener la importación antes de aplicar nuevas filas y solicitar revisión de las diferencias. No continuar automáticamente con el archivo modificado.
6. Conciliar saldos y resultados finales con los totales aportados por Excel en los mismos ámbitos temporales, diferenciando faltantes y exclusiones; cerrar la importación solo tras resolver las incidencias que impidan conciliación.

## Garantías

- La escritura de cada resultado canónico y de su correspondencia técnica de origen es atómica. Un reintento técnico o una reanudación no duplica efectos financieros.
- Una fila no se considera procesada por haber sido leída o validada: su correspondencia se registra junto con el destino confirmado.
- La huella y clave de fila de origen se usan para la idempotencia técnica. Coincidencias de fecha e importe no se usan como identidad, porque dos hechos legítimos pueden coincidir.
- Un error, cambio de archivo o falta de conciliación no modifica registros ya confirmados en otras operaciones ni permite continuar silenciosamente.
- La experiencia visual, mapeos detallados de columnas y reglas de conciliación por cada dominio se definen en SPEC posteriores; no cambian los requisitos ni capacidades de este proceso.
