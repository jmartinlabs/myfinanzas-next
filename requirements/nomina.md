# Nómina (`NOM`)

Requisitos funcionales y reglas salariales vigentes del área de Nómina, sembrados a partir de la decisión aprobada **F2b (asociación 1:1)** y la semántica salarial y fiscal vigente de V1 no sustituida.

---

## NOM-001 — Estructura salarial y fiscal de la paga
Cada paga registra un identificador estable, mes salarial, tipo (`Ordinaria` o `Bonus`), indicador de guardia, devengo, base IRPF, porcentaje de IRPF, importe variable, nota, procedencia y revisión.

- **Procedencia (temporal):** F2b aprobada y SPEC11.

## NOM-002 — Varias pagas del mismo mes y tipo
El sistema permite registrar varias pagas con el mismo mes salarial y el mismo tipo (`Ordinaria` o `Bonus`), sin imponer unicidad por mes ni por tipo.

- **Procedencia (temporal):** F2b aprobada y SPEC11.

## NOM-003 — Separación entre mes salarial y ciclo bancario
El mes salarial al que corresponde una paga es independiente del ciclo financiero en que se cobra; el movimiento bancario asociado se imputa al ciclo que corresponda según su fecha real de abono.

- **Procedencia (temporal):** SPEC11.

## NOM-004 — Abono separado de Ordinaria y Bonus sin parciales ni agrupaciones
La nómina `Ordinaria` y el `Bonus` se abonan y asocian siempre por separado. No se agrupan varias pagas en un único ingreso ni se admiten abonos parciales de una paga.

- **Por qué:** Simplifica la trazabilidad bancaria eliminando repartos mixtos y porciones de abono.
- **Procedencia (temporal):** F2b aprobada.

## NOM-005 — Guardias incluidas en la paga ordinaria
Las guardias están incluidas en la nómina `Ordinaria` y contempladas en su estructura salarial; no generan una paga independiente ni un ingreso adicional separado. Si el indicador de guardia no está informado, se conserva sin informar y no se convierte automáticamente en «No».

- **Procedencia (temporal):** F2b aprobada y SPEC11.

## NOM-006 — Asociación bancaria 1:1 entre paga e ingreso
La asociación entre paga y movimiento bancario de ingreso es estrictamente 1:1: una paga tiene como máximo un ingreso asociado y un ingreso tiene como máximo una paga asociada. Un ingreso bancario sin paga asociada sigue siendo un hecho bancario válido y no genera asociación inventada.

- **Por qué:** Sustituye la relación N:M anterior por un vínculo directo y verificable.
- **Procedencia (temporal):** F2b aprobada.

## NOM-007 — Neto histórico exclusivo de pagas importadas
El neto histórico se conserva como dato almacenado únicamente para las nóminas importadas desde Excel correspondientes al periodo previo a disponer de Movimientos bancarios.

- **Procedencia (temporal):** F2b aprobada.

## NOM-008 — Neto de nuevas pagas desde el ingreso asociado
Las nóminas nuevas no admiten introducción manual de neto; su importe neto se obtiene del movimiento bancario de ingreso asociado.

- **Por qué:** Evita duplicidad entre el importe real cobrado en banco y un neto manual paralelo.
- **Procedencia (temporal):** F2b aprobada.

## NOM-009 — Paga nueva sin ingreso asociado
Una paga nueva que todavía no tiene un movimiento de ingreso asociado carece de neto y no está disponible como referencia para el pronóstico; este estado es válido y no equivale a un neto de cero euros.

- **Procedencia (temporal):** F2b aprobada.

## NOM-010 — Exclusión de neto documentado y conciliación documental
El sistema no incluye un campo de «Neto documentado» ni realiza conciliación documental salarial frente al movimiento bancario.

- **Por qué:** El neto vigente de las nuevas pagas proviene directamente de su asociación 1:1 con el ingreso bancario.
- **Procedencia (temporal):** F2b aprobada.

## NOM-011 — Derivados salariales y fiscales
A partir de los datos de la paga y su neto válido se calculan los derivados salariales y fiscales (retención total de IRPF, deducciones no IRPF y, en pagas ordinarias, el neto estructural descontando el componente variable cuando hay guardia). Estos derivados se calculan sin sobrescribir los datos originales de la paga.

- **Procedencia (temporal):** SPEC11 (semántica salarial y fiscal conservada).

## NOM-012 — Pronóstico salarial calculado al vuelo
El pronóstico salarial se calcula al vuelo a partir de una paga ordinaria elegible de referencia y de las entradas editables del escenario (`Variable prevista` y `Ajuste IRPF` en puntos porcentuales), sin guardar snapshots y sin modificar movimientos bancarios, histórico salarial, presupuesto ni ciclos.

- **Procedencia (temporal):** F2b aprobada y SPEC11.

## NOM-013 — Escenario prudente de pronóstico (+0,27 pp)
Junto al pronóstico base, el sistema calcula un escenario prudente aplicando un incremento fijo de +0,27 puntos porcentuales sobre el IRPF de la referencia (manteniendo la misma `Variable prevista`), como simulación informativa independiente del ajuste manual de IRPF.

- **Procedencia (temporal):** SPEC11 (semántica de pronóstico conservada).

---

## Cuestiones pendientes (no normativas)

Las siguientes cuestiones permanecen abiertas para decisión del propietario y **no constituyen requisitos vigentes**:

1. **Paga importada con ingreso bancario asociado:** Precisar si una paga importada de Excel con neto histórico puede tener además un movimiento de ingreso asociado y, en caso afirmativo, cuál de los dos prevalece como neto de la paga.
2. **Criterio exacto de referencia para el pronóstico:** Confirmar si, cuando existan varias pagas ordinarias elegibles en el mes salarial más reciente, el usuario debe seleccionar explícitamente el ID de referencia (propuesta de SPEC11) o si se aplica otro criterio de desempate.
3. **Ajustes salariales negativos en el pronóstico:** Confirmar si en el futuro se necesitará representar ajustes negativos en las entradas del pronóstico o si basta con `Variable prevista` no negativa y `Ajuste IRPF` con signo dentro de los límites válidos de tasa (0 %–100 %).
