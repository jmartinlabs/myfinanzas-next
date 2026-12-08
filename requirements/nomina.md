# Nómina (`NOM`)

Requisitos funcionales y reglas salariales vigentes del área de Nómina.

---

## NOM-001 — Estructura salarial y fiscal de la paga
Cada paga registra un identificador estable, mes salarial, tipo (`Ordinaria` o `Bonus`), indicador de guardia, devengo, base IRPF, porcentaje de IRPF, importe variable, nota, procedencia y revisión.

- [ ] Revisado y aprobado por el propietario

## NOM-002 — Varias pagas del mismo mes y tipo
El sistema permite registrar varias pagas con el mismo mes salarial y el mismo tipo (`Ordinaria` o `Bonus`) siempre que exista evidencia que las identifique como pagas distintas y no como un duplicado, sin imponer unicidad por mes ni por tipo.

- [x] Revisado y aprobado por el propietario

## NOM-003 — Separación entre mes salarial y ciclo bancario
El mes salarial al que corresponde una paga es independiente del ciclo financiero en que se cobra; el movimiento bancario asociado se imputa al ciclo que corresponda según su fecha real de abono.

- [ ] Revisado y aprobado por el propietario

## NOM-004 — Abono separado de Ordinaria y Bonus sin parciales ni agrupaciones
La nómina `Ordinaria` y el `Bonus` se abonan y asocian siempre por separado. No se agrupan varias pagas en un único ingreso ni se admiten abonos parciales de una paga.

- **Por qué:** Simplifica la trazabilidad bancaria garantizando una correspondencia directa entre cada paga y su ingreso.

- [ ] Revisado y aprobado por el propietario

## NOM-005 — Guardias incluidas en la paga ordinaria
Las guardias están incluidas en la nómina `Ordinaria` y contempladas en su estructura salarial; no generan una paga independiente ni un ingreso adicional separado. Si el indicador de guardia no está informado, se conserva sin informar y no se convierte automáticamente en «No».

- [ ] Revisado y aprobado por el propietario

## NOM-006 — Asociación bancaria 1:1 entre paga e ingreso
La asociación entre paga y movimiento bancario de ingreso es estrictamente 1:1: una paga tiene como máximo un ingreso asociado y un ingreso tiene como máximo una paga asociada. Un ingreso bancario sin paga asociada sigue siendo un hecho bancario válido y no genera asociación inventada.

- **Por qué:** Garantiza un vínculo directo, único y verificable entre cada paga y su ingreso bancario.

- [ ] Revisado y aprobado por el propietario

## NOM-007 — Neto histórico de nóminas anteriores al inicio del seguimiento
Las nóminas históricas anteriores al inicio del seguimiento conservan su neto histórico almacenado, sin necesidad de reconstruir Movimientos ni asociarlos retroactivamente.

- [x] Revisado y aprobado por el propietario

## NOM-008 — Neto de nuevas pagas desde el ingreso asociado
Las nóminas nuevas no admiten introducción manual de neto; su importe neto se obtiene del movimiento bancario de ingreso asociado.

- **Por qué:** Evita duplicidad entre el importe real cobrado en banco y un neto manual paralelo.

- [ ] Revisado y aprobado por el propietario

## NOM-009 — Paga nueva sin ingreso asociado
Una paga nueva que todavía no tiene un movimiento de ingreso asociado carece de neto y no está disponible como referencia para el pronóstico; este estado es válido y no equivale a un neto de cero euros.

- [ ] Revisado y aprobado por el propietario

## NOM-010 — Exclusión de neto documentado y conciliación documental
El sistema no incluye un campo de «Neto documentado» ni realiza conciliación documental salarial frente al movimiento bancario.

- **Por qué:** El neto vigente de las nuevas pagas proviene directamente de su asociación 1:1 con el ingreso bancario.

- [ ] Revisado y aprobado por el propietario

## NOM-011 — Derivados salariales y fiscales
A partir de los datos de la paga y su neto válido se calculan los derivados salariales y fiscales, sin sobrescribir los datos originales. El `tipo IRPF` se expresa como tasa decimal (`15 % = 0,15`):

- **Retención IRPF total:** `Base IRPF × tipo IRPF`.
- **Deducciones no IRPF:** `Devengo − Retención IRPF total − Neto`.
- **Neto estructural:**
  - `Bonus`: vacío.
  - `Ordinaria` con `Guardia` distinto de `Sí`: `Neto`.
  - `Ordinaria` con `Guardia = Sí`: `(Devengo − Variable) − (Base IRPF − Variable) × tipo IRPF − (Devengo − Retención IRPF total − Neto)`.

- [ ] Revisado y aprobado por el propietario

## NOM-012 — Pronóstico salarial
El pronóstico salarial parte de las condiciones salariales de la última paga ordinaria válida, incorpora todas las ordinarias y bonus acumulados del ejercicio, las retenciones practicadas y las retribuciones previstas hasta final de año. Permite simular escenarios y estimar futuras retenciones y cobros netos al vuelo, sin guardar snapshots y sin modificar movimientos bancarios, histórico salarial, presupuesto ni ciclos. Las fórmulas exactas quedan pendientes de definición y validación.

- [ ] Revisado y aprobado por el propietario

## NOM-014 — Seguimiento fiscal anual
El sistema mantiene un seguimiento fiscal anual con devengo, base IRPF, retenciones practicadas, tipo efectivo de retención, deducciones no IRPF y neto acumulado de todas las ordinarias y bonus del ejercicio. Distingue los datos reales de las previsiones y sirve como fuente para el pronóstico (`NOM-012`), sin duplicar cálculos.

- [x] Revisado y aprobado por el propietario

---

## Requisitos retirados

- **NOM-013 — Escenario prudente fijo +0,27 pp:** Eliminado por decisión del propietario; la simulación de escenarios se integra en `NOM-012`. Sustituto: `NOM-012`.

## Cuestiones pendientes (no normativas)

Las siguientes cuestiones permanecen abiertas para decisión del propietario y **no constituyen requisitos vigentes**:

1. **Paga importada con ingreso bancario asociado:** Precisar si una paga importada con neto histórico puede tener además un movimiento de ingreso asociado y, en caso afirmativo, cuál de los dos prevalece como neto de la paga.
2. **Fórmulas del pronóstico salarial (`NOM-012`):** Definir y validar las fórmulas exactas del pronóstico salarial a partir de la última ordinaria válida, el acumulado del ejercicio y las retribuciones previstas hasta final de año.
3. **Ajustes salariales negativos en el pronóstico:** Confirmar si en el futuro se necesitará representar ajustes negativos en los escenarios del pronóstico (`NOM-012`).
4. **Precisiones de seguimiento fiscal anual (`NOM-014`):** Confirmar cualquier precisión operativa pendiente sobre la distinción entre datos reales y previsiones en el acumulado del ejercicio.

## Procedencia de la semilla (temporal)

Esta semilla se apoya en las decisiones del propietario sobre el área de Nómina y en la semántica salarial y fiscal vigente no sustituida. Las referencias detalladas viven en la PR #6 y en `jmartinlabs/myfinanzas-app#627`; no forman parte permanente de los requisitos. Al concluir la transición, esta sección se archiva.
