# Dominio: Ciclos

**Estado:** Profundización ola 1 (bloque 2), revisada tras el catálogo de 144 requisitos.
**Requisitos cubiertos:** `CIC-012`..`CIC-019`, `CIC-021`, `CIC-023`.
**Fuera de alcance:** `CIC-001`..`CIC-011`, `CIC-022` (dominio **Validación**, ola 5); `CIC-020` (retirado).

## Propósito

Delimitar los periodos financieros, proveer la referencia temporal del sistema, resolver la pertenencia de los hechos y evaluar la ventana de modificación.

## Entidades y conceptos del dominio

- **Ciclo:** identidad estable, fecha de inicio, fecha de fin derivada, estado temporal del último ciclo y mes financiado (`CIC-012`..`CIC-014`, `CIC-018`).
- **Duración provisional:** parámetro del ciclo abierto (`CIC-015`).
- **Referencia temporal del sistema** (`CIC-021`).
- **Día límite global:** parámetro del mes financiado (`CIC-014`).

## Responsabilidades

- Mantener el maestro cronológico único de ciclos (`CIC-012`, `CIC-018`).
- Derivar la fecha de fin y el mes financiado (`CIC-013`, `CIC-014`).
- Resolver la pertenencia por fecha y el ciclo actual (`CIC-016`, `CIC-021`).
- Evaluar la ventana de modificación y la fecha de corte (`CIC-023`).
- Rectificar el inicio del ciclo abierto (`CIC-017`).
- Proveer duración, corte y aviso informativo (`CIC-015`, `CIC-021`).

## Capacidades

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Cycles.CreateCycle` | Crear ciclo | Alta manual en el maestro | `CIC-012`..`CIC-014`, `CIC-018`, `CIC-019`, `CIC-023` |
| `Cycles.UpdateCycle` | Rectificar inicio | Rectificación del inicio | `CIC-013`, `CIC-014`, `CIC-017`..`CIC-019`, `CIC-023` |
| `Cycles.ResolveCycle` | Resolver ciclo | Por fecha y ciclo actual | `CIC-016`, `CIC-021` |
| `Cycles.ValidateModificationWindow` | Validar ventana | Operaciones sobre movimientos | `CIC-021`, `CIC-023` |
| `Cycles.CycleTimeline` | Línea temporal | Duración, corte, días y aviso | `CIC-015`, `CIC-021` |

## Propiedad de cálculos

- Fecha de fin derivada (`CIC-013`).
- Mes financiado en la creación (`CIC-014`).
- Duración, proyección y días (`CIC-015`).
- Asignación de ciclo por fecha (`CIC-016`).
- Ciclo actual, corte y días transcurridos (`CIC-021`).
- Ventana de modificación y fecha de corte (`CIC-023`).

La **última actividad** se calcula en Movimientos como `Movements.LastActivity` (`CIC-021`).

## Relaciones con otros dominios

- **Movimientos:** consume `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow`; asume `Movements.LastActivity` (`CIC-021`).
- **Validación:** recibe los efectos sobre ciclos validados (`CIC-010`).
- **Planificación:** consume ventana y línea temporal; resuelve el borrador anticipado al crear (`PLA-011`).
- **Saldos:** frontera inicial del seguimiento (`CIC-016`).
- **Deudas, Nómina, Inversiones y Análisis financiero:** consumen delimitación, ciclo actual y corte (`CIC-015`, `CIC-021`).

## Decisiones de diseño

- Propiedad del mes financiado: `CIC-014`.
- Propiedad de la rectificación del inicio: `CIC-017`.
- Aviso de duración: `CIC-015`.
- Última actividad: `Movements.LastActivity` (`CIC-021`).
- Borrador anticipado: Planificación (`PLA-011`).

## Invariantes (por referencia)

- Creación y fechas: `CIC-012`.
- Inicio y fin: `CIC-013`.
- Mes financiado: `CIC-014`.
- Duración: `CIC-015`.
- Asignación: `CIC-016`.
- Rectificación: `CIC-017`.
- Integridad: `CIC-018`.
- Rechazo: `CIC-019`.
- Referencia temporal y última actividad: `CIC-021`.
- Ventana y corte: `CIC-023`.