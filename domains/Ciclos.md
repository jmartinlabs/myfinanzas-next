# Dominio: Ciclos

**Estado:** Alineado con el catálogo consolidado (#38) · cubre maestro, tiempo financiero y validación.
**Requisitos cubiertos:** `CIC-001`..`CIC-022`.

## Propósito

Delimitar los periodos financieros, proveer la referencia temporal del sistema, gobernar el cierre y apertura conjunta de ciclos, resolver la pertenencia de los hechos, evaluar la ventana de modificación y ejecutar la validación, revalidación y control de revisión de los ciclos.

## Entidades y conceptos del dominio

- **Ciclo:** identidad estable, fecha de inicio inmutable, fecha de fin derivada, estado temporal (`Abierto` / `Cerrado`), estado de validación (`Sin validar` / `Validado` / `Pendiente de revisión`) y mes financiado (`CIC-006`, `CIC-013`..`CIC-015`, `CIC-018`).
- **Historial de validaciones:** registro inmutable de los actos de validación y revalidación, con motivo obligatorio únicamente al revalidar (`CIC-007`, `CIC-010`).
- **Duración provisional:** parámetro del ciclo abierto (`CIC-016`).
- **Referencia temporal del sistema:** fecha civil y zona horaria del producto (`CIC-020`).
- **Día límite global:** parámetro de determinación del mes financiado (`CIC-015`).

## Capacidades

> Las responsabilidades funcionales del dominio se expresan mediante sus capacidades.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Cycles.CreateCycle` | Crear primer ciclo | Alta manual del primer ciclo en el maestro vacío | `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020` |
| `Cycles.CloseAndOpen` | Cerrar y abrir ciclo | Cierre del ciclo abierto con validación obligatoria y apertura atómica del siguiente | `CIC-001`..`CIC-007`, `CIC-013`..`CIC-015`, `CIC-018`..`CIC-020`, `CIC-022` |
| `Cycles.ResolveCycle` | Resolver ciclo | Asignación por fecha y determinación del ciclo actual | `CIC-017`, `CIC-020` |
| `Cycles.ValidateModificationWindow` | Validar ventana | Ventana permitida para operaciones económicas directas sobre Movimientos | `CIC-017`, `CIC-020`, `CIC-022` |
| `Cycles.CycleTimeline` | Línea temporal | Duración real y provisional, corte, aviso de superación y ciclo sin hechos | `CIC-016`, `CIC-020`, `CIC-021` |
| `Cycles.ValidateCycle` | Validar o revalidar ciclo | Revisión previa de solo lectura, comprobación bancaria, validación de cerrados migrados, revalidación e historial | `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021` |
| `Cycles.MarkPending` | Marcar pendiente de revisión | Advertencia y marcado informativo de ciclos validados afectados por modificaciones financieras | `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012` |

## Propiedad de cálculos

- Fecha de fin derivada (`CIC-014`).
- Mes financiado en la creación (`CIC-015`).
- Duración real, proyección provisional y días (`CIC-016`).
- Asignación de ciclo por fecha (`CIC-017`).
- Ciclo actual, corte y días transcurridos (`CIC-020`).
- Ventana de modificación y fecha de corte (`CIC-022`).
- Estado de validación y declaración de ciclo sin hechos registrados (`CIC-006`, `CIC-011`, `CIC-012`, `CIC-021`).
- No calcula la fecha de última actividad: `Movements.LastActivity` (`MOV-016`, `CIC-020`).
- No calcula saldos bancarios ni posiciones: `Accounts.GetPosition` (`CUE-006`, `CIC-005`).

## Relaciones con otros dominios

- **Movimientos:** consume `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` y `Cycles.MarkPending`; provee `Movements.LastActivity` (`CIC-011`, `CIC-017`, `CIC-020`, `CIC-022`, `MOV-016`).
- **Cuentas:** frontera inicial del seguimiento (`CIC-013`, `CIC-017`, `CUE-005`), cuentas `Efectivo` sujetas a comprobación bancaria en validación (`CIC-005`, `CUE-004`, `CUE-006`) y marcado de ciclos ante modificaciones financieras (`CUE-009`).
- **Planificación:** ventana, línea temporal, separación de editabilidad frente a validación, advertencia por planificación en `Borrador` y resolución atómica del borrador anticipado al crear o abrir ciclo (`CIC-003`, `CIC-008`, `CIC-014`, `CIC-022`, `PLA-008`, `PLA-013`).
- **Gastos, Inversiones, Deudas, Nómina e Informes:** consumen delimitación de ciclos, ciclo actual, mes financiado y corte (`CIC-015`, `CIC-016`, `CIC-020`, `INF-001`, `INF-005`), y notifican modificaciones financieras que afecten a ciclos validados (`CIC-009`, `CIC-011`).
- **Clasificación y Referencias:** los cambios organizativos en sus maestros no alteran el estado de validación de los ciclos (`CLA-004`, `REF-003`, `CIC-011`).

## Invariantes (por referencia)

- Validación, comprobación bancaria, estados e historial: `CIC-001`..`CIC-007`, `CIC-010`, `CIC-021`.
- Modificaciones en ciclos validados y marcado pendiente: `CIC-008`, `CIC-009`, `CIC-011`, `CIC-012`.
- Maestro, vías de creación, cierre y apertura conjunta, inmutabilidad y fechas: `CIC-013`..`CIC-015`, `CIC-018`.
- Rechazo íntegro: `CIC-019`.
- Tiempo, duración y asignación: `CIC-016`, `CIC-017`, `CIC-020`.
- Ventana de modificación: `CIC-022`.
