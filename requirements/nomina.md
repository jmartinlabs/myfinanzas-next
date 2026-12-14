# Nómina (`NOM`)

Requisitos funcionales y reglas salariales vigentes del dominio de Nómina. `NOM` es la fuente normativa de las magnitudes salariales y fiscales; Planificación (`PLA`) e Informes (`INF`) las consumen sin duplicarlas.

---

## NOM-001 — Estructura salarial y fiscal de la paga
Cada paga registra un identificador estable, mes salarial, tipo (`Ordinaria` o `Bonus`), indicador de guardia, devengo, base IRPF, porcentaje de IRPF, importe variable, nota, procedencia y revisión.

- [x] Revisado y aprobado por el propietario

## NOM-002 — Varias pagas del mismo mes y tipo
El sistema permite registrar varias pagas con el mismo mes salarial y el mismo tipo (`Ordinaria` o `Bonus`) siempre que exista evidencia que las identifique como pagas distintas y no como un duplicado, sin imponer unicidad por mes ni por tipo.

- [x] Revisado y aprobado por el propietario

## NOM-003 — Separación entre mes salarial y ciclo bancario
El mes salarial al que corresponde una paga es independiente del ciclo financiero en que se cobra; el movimiento bancario asociado se imputa al ciclo que corresponda según su fecha real de abono (`CIC-017`).

- [x] Revisado y aprobado por el propietario

## NOM-004 — Guardias incluidas en la paga ordinaria
Las guardias están incluidas en la nómina `Ordinaria` y contempladas en su estructura salarial; no generan una paga independiente ni un ingreso adicional separado. Si el indicador de guardia no está informado, se conserva sin informar y no se convierte automáticamente en «No».

- [x] Revisado y aprobado por el propietario

## NOM-005 — Asociación bancaria 1:1 entre paga e ingreso
La nómina `Ordinaria` y el `Bonus` se abonan y asocian siempre por separado: no se agrupan varias pagas en un único ingreso ni se admiten abonos parciales de una paga. La asociación entre paga y movimiento bancario de ingreso es estrictamente 1:1: una paga tiene como máximo un ingreso asociado y un ingreso tiene como máximo una paga asociada. Un ingreso bancario sin paga asociada sigue siendo un hecho bancario válido y no genera asociación inventada.

La asociación exige compatibilidad estricta con el `Subtipo` del `Ingreso` (`MOV-006`, `ING-001`):
- `Subtipo = Nómina` solo puede asociarse con una paga `Ordinaria`.
- `Subtipo = Bonus` solo puede asociarse con una paga `Bonus`.
- `Subtipo = Intereses`, `Subtipo = Promoción` y la ausencia de subtipo (`Subtipo` vacío) no admiten asociación salarial.

- **Por qué:** Garantiza un vínculo directo, único y verificable entre cada paga y su ingreso bancario sin depender de clasificación económica ni de texto libre.

- [x] Revisado y aprobado por el propietario

## NOM-006 — Neto histórico de nóminas anteriores al inicio del seguimiento
Las nóminas históricas anteriores al inicio del seguimiento financiero (`Fecha de inicio` del primer ciclo, `CIC-013`) —tanto pagas `Ordinaria`s como `Bonus` con neto histórico acreditado— conservan su neto histórico almacenado como dato propio, sin inferir ni estimar importes históricos cuando no estén informados. No se crean ni se exigen asociaciones retroactivas con Movimientos, y no se reconstruyen hechos anteriores. Si no existe ningún ciclo en el maestro, todas las pagas registradas válidas (`Ordinaria` y `Bonus`) se consideran anteriores al seguimiento financiero y conservan su neto histórico acreditado propio sin inventar fecha de inicio ni estimar netos no informados (la exclusión de `Bonus` del margen base corresponde a `PLA-011`, no al histórico salarial ni al seguimiento fiscal anual `NOM-009`).

- [x] Revisado y aprobado por el propietario

## NOM-007 — Neto de nuevas pagas desde el ingreso asociado
Las nóminas nuevas no admiten introducción manual de neto; su importe neto se obtiene del movimiento bancario de ingreso en estado `Activo` asociado (`MOV-013`, `NOM-005`). Una paga nueva que todavía no tiene un movimiento de ingreso en estado `Activo` asociado carece de neto —su importe neto figura como `No disponible` (`CUE-010`)— y no está disponible como referencia salarial basada en neto; este estado es válido y nunca equivale a un neto de cero euros. El sistema no incluye un campo de «Neto documentado» ni realiza conciliación documental salarial frente al movimiento bancario.

- **Por qué:** Evita duplicidad entre el importe real cobrado en banco y un neto manual o documental paralelo, manteniendo la asociación 1:1 con el ingreso activo como única fuente del neto de nuevas pagas.

- [x] Revisado y aprobado por el propietario

## NOM-008 — Derivados salariales y fiscales
A partir de los datos de la paga y su neto válido (`NOM-006`, `NOM-007`) se calculan los derivados salariales y fiscales, sin sobrescribir los datos originales. `NOM` es la fuente normativa de estas magnitudes salariales y fiscales; `PLA` e `INF` las consumen sin duplicar cálculos. El `tipo IRPF` se expresa como tasa decimal (`15 % = 0,15`):

- **Retención IRPF total:** `Base IRPF × tipo IRPF`.
- **Deducciones no IRPF:** `Devengo − Retención IRPF total − Neto`.
- **Neto estructural:**
  - `Bonus`: vacío.
  - `Ordinaria` con `Guardia` distinto de `Sí`: `Neto`.
  - `Ordinaria` con `Guardia = Sí`: `(Devengo − Variable) − (Base IRPF − Variable) × tipo IRPF − (Devengo − Retención IRPF total − Neto)`.

- [x] Revisado y aprobado por el propietario

## NOM-009 — Seguimiento fiscal anual
El sistema mantiene un seguimiento fiscal anual (por año natural, `INF-005`) con devengo, base IRPF, retenciones practicadas, tipo efectivo de retención, deducciones no IRPF y neto acumulado de todas las ordinarias y bonus reales del ejercicio, sin incluir previsiones ni simulaciones. `NOM` es la fuente normativa de estas magnitudes fiscales anuales; `INF` las consume sin duplicar cálculos. Si en el futuro se aprobara un pronóstico salarial (`NOM-012`, actualmente aplazado como mejora futura no vigente), podrá apoyarse en este seguimiento como fuente sin duplicar cálculos.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

*Los identificadores de la columna «ID original» corresponden al catálogo anterior a la renumeración integral (#38); la columna «Sustituto» indica los identificadores definitivos vigentes.*

| ID original | Título | Motivo | Sustituto |
| --- | --- | --- | --- |
| `NOM-004` | Abono separado de Ordinaria y Bonus sin parciales ni agrupaciones | Integrado en la asociación bancaria 1:1 entre paga e ingreso durante la consolidación normativa (#38). | `NOM-005` |
| `NOM-009` | Paga nueva sin ingreso asociado | Integrado en el tratamiento del neto de nuevas pagas desde el ingreso asociado durante la consolidación normativa (#38). | `NOM-007` |
| `NOM-010` | Exclusión de neto documentado y conciliación documental | Integrado en el tratamiento del neto de nuevas pagas desde el ingreso asociado durante la consolidación normativa (#38). | `NOM-007` |
| `NOM-013` | Escenario prudente fijo +0,27 pp | Eliminado por decisión del propietario; la simulación de escenarios queda descartada y no se recupera en `NOM-012`. | — |

## Requisitos pendientes de definición o aplazados

### NOM-012 — Pronóstico salarial
Mejora funcional futura para estimar el pronóstico salarial y fiscal anual a partir de las condiciones salariales vigentes y del seguimiento acumulado del ejercicio (`NOM-008`, `NOM-009`), sin modificar movimientos bancarios, histórico salarial, presupuesto ni ciclos. Aplazado como mejora futura y **no bloqueante para el cierre del catálogo funcional**, sin fórmulas provisionales ni simuladores.

- **Qué queda pendiente:** diseño específico del pronóstico salarial y fiscal antes de su eventual aprobación e implementación; hasta entonces permanece aplazado (no vigente y no bloqueante).
- **Motivo:** decisión del propietario (`2026-12-10`): el pronóstico salarial y fiscal requiere un diseño específico propio que aborde la proyección anual, las retenciones acumuladas y su posible regularización, preservando íntegros `NOM-008` y `NOM-009`.
- **Qué cubrirá cuando se diseñe:** la proyección anual salarial y fiscal, las retenciones acumuladas del ejercicio y su posible regularización, apoyándose en `NOM-008` y `NOM-009` sin duplicar cálculos.
