# Dominio: Ciclos

**Estado:** Ola 1 · unidad 1.1.
**Requisitos cubiertos:** `CIC-012`..`CIC-019`, `CIC-021`, `CIC-023`.
**Fuera de alcance:** `CIC-001`..`CIC-011`, `CIC-022` (Validación, ola 5); `CIC-020` (retirado).

## Propósito

Delimitar los periodos financieros, proveer la referencia temporal del sistema, resolver la pertenencia de los hechos y evaluar la ventana de modificación.

## Entidades y conceptos del dominio

- **Ciclo:** identidad, fecha de inicio, fecha de fin derivada, estado temporal del último ciclo y mes financiado (`CIC-012`..`CIC-014`, `CIC-018`).
- **Duración provisional:** parámetro del ciclo abierto (`CIC-015`).
- **Referencia temporal del sistema** (`CIC-021`).
- **Día límite global:** parámetro del mes financiado (`CIC-014`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Cycles.CreateCycle` | Crear ciclo | Alta manual en el maestro | `CIC-012`..`CIC-014`, `CIC-018`, `CIC-019`, `CIC-023` |
| `Cycles.UpdateCycle` | Ajustar ciclo | Rectificación del inicio | `CIC-013`, `CIC-014`, `CIC-017`..`CIC-019`, `CIC-023` |
| `Cycles.ResolveCycle` | Resolver ciclo | Por fecha y ciclo actual | `CIC-016`, `CIC-021` |
| `Cycles.ValidateModificationWindow` | Validar ventana | Operaciones sobre movimientos | `CIC-021`, `CIC-023` |
| `Cycles.CycleTimeline` | Línea temporal | Duración, corte y aviso | `CIC-015`, `CIC-021` |

## Propiedad de cálculos

- Fecha de fin derivada (`CIC-013`).
- Mes financiado en la creación (`CIC-014`).
- Duración, proyección y días (`CIC-015`).
- Asignación de ciclo por fecha (`CIC-016`).
- Ciclo actual, corte y días transcurridos (`CIC-021`).
- Ventana de modificación y fecha de corte (`CIC-023`).
- Última actividad: `Movements.LastActivity` (`CIC-021`).

## Relaciones con otros dominios

- **Movimientos:** consume `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow`; asume `Movements.LastActivity` (ver Cálculos).
- **Validación:** efectos sobre ciclos validados (`CIC-010`).
- **Planificación:** ventana y línea temporal; resuelve el borrador anticipado al crear (`PLA-011`).
- **Saldos:** frontera inicial del seguimiento (`CIC-016`).
- **Deudas, Nómina, Inversiones y Análisis financiero:** consumen delimitación, ciclo actual y corte (`CIC-015`, `CIC-021`).

## Invariantes (por referencia)

- Maestro y fechas: `CIC-012`..`CIC-014`, `CIC-018`.
- Rechazo: `CIC-019`.
- Rectificación: `CIC-017`.
- Tiempo y asignación: `CIC-015`, `CIC-016`, `CIC-021`.
- Ventana: `CIC-023`.