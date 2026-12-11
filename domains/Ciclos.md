# Dominio: Ciclos

**Estado:** Profundización ola 1 (bloque 2), revisada tras el catálogo de 144 requisitos.
**Requisitos cubiertos:** `CIC-012`..`CIC-019`, `CIC-021`, `CIC-023`.
**Fuera de alcance:** `CIC-001`..`CIC-011`, `CIC-022` (dominio **Validación**, ola 5); `CIC-020` (retirado).

## Propósito

Delimitar los periodos financieros del producto en un maestro cronológico único, proveer la referencia temporal del sistema y determinar la pertenencia de los hechos económicos y las ventanas de modificación permitidas.

## Entidades y conceptos del dominio

- **Ciclo:** identificador estable e inmutable, fecha de inicio civil, fecha de fin derivada (o estado temporal `Abierto` cuando es el último) y mes financiado determinado al crearlo e inmutable.
- **Duración provisional:** parámetro configurable para la proyección temporal del ciclo `Abierto`.
- **Referencia temporal del sistema:** fecha civil vigente en la zona horaria configurada del producto.
- **Día límite global:** parámetro configurable, por defecto el día 10 del mes, que determina el mes financiado al crear un ciclo.

## Responsabilidades

- Mantener el maestro único y cronológico de ciclos mediante altas manuales y rectificaciones controladas, sin borrado, fusión ni renumeración.
- Aceptar altas con fecha de inicio no futura; las fechas pasadas solo si no alteran la asignación de movimientos `Activo` o `Pendiente` ni devuelven editabilidad a movimientos bloqueados.
- Derivar automáticamente la fecha de fin, determinar el mes financiado según el día límite y calcular la duración real o provisional.
- Garantizar la integridad temporal y el rechazo íntegro de operaciones inválidas.
- Resolver la pertenencia de cualquier fecha civil a su ciclo correspondiente.
- Proveer la referencia temporal del sistema, el ciclo actual, los días transcurridos, la fecha de corte y el aviso de superación de la duración provisional.
- Evaluar la ventana permitida para operaciones sobre Movimientos y confirmación de planificación, y determinar la fecha de corte al crear un ciclo.
- Permitir solo la rectificación del inicio del ciclo abierto, sin fechas futuras, sin alterar asignaciones y sin cambiar el mes financiado.

## Capacidades

| ID | Capacidad | Descripción breve | Requisitos |
| --- | --- | --- | --- |
| `Cycles.CreateCycle` | Crear ciclo | Alta manual con fecha no futura y sin reasignación; determina el mes financiado por el día límite, deriva el fin del predecesor y calcula el corte. | `CIC-012`, `CIC-013`, `CIC-014`, `CIC-018`, `CIC-019`, `CIC-023` |
| `Cycles.UpdateCycle` | Editar ciclo abierto | Rectificación de la fecha de inicio del ciclo abierto, sin fechas futuras ni alteración de asignaciones; el mes financiado no cambia. | `CIC-013`, `CIC-014`, `CIC-017`, `CIC-018`, `CIC-019`, `CIC-023` |
| `Cycles.ResolveCycle` | Resolver ciclo por fecha | Asignación automática del ciclo correspondiente a una fecha civil y determinación del ciclo actual. | `CIC-016`, `CIC-021` |
| `Cycles.ValidateModificationWindow` | Validar ventana de modificación | Evaluación de la ventana permitida para operaciones sobre Movimientos y confirmación de planificación. | `CIC-021`, `CIC-023` |
| `Cycles.CycleTimeline` | Línea temporal del ciclo | Referencia temporal del sistema, duración real o provisional, corte del ciclo abierto, días transcurridos y datos del aviso. | `CIC-015`, `CIC-021` |

## Propiedad de cálculos

Ciclos es el único propietario funcional de:

- Derivación de la fecha de fin a partir del ciclo cronológicamente siguiente (`CIC-013`).
- Determinación automática del mes financiado en el momento de creación (`CIC-014`).
- Duración real, proyección del fin provisional y días restantes del ciclo abierto (`CIC-015`).
- Asignación de ciclo por fecha civil (`CIC-016`).
- Ciclo actual, corte del ciclo abierto y días transcurridos hasta la fecha del sistema (`CIC-021`).
- Ventana permitida de modificación y fecha de corte informada al crear un ciclo (`CIC-023`).

La **fecha de última actividad** no pertenece a este dominio: se calcula en Movimientos como `Movements.LastActivity` a partir de `CIC-021`.

## Relaciones con otros dominios

- **Movimientos:** consume `Cycles.ResolveCycle` y `Cycles.ValidateModificationWindow`; provee los hechos activos y asume `Movements.LastActivity` (`CIC-021`).
- **Validación** *(ola 5)*: recibe la notificación de efectos potenciales sobre ciclos validados tras cambios en el maestro o en movimientos dentro de ventana.
- **Planificación:** consume `Cycles.ValidateModificationWindow` y `Cycles.CycleTimeline`; al crear un ciclo resuelve el borrador anticipado mediante `Planning.ResolveAdvanceDraft` (`PLA-011`), cuya propiedad es de Planificación, no de Ciclos.
- **Saldos:** frontera inicial para hechos anteriores al primer inicio del maestro (`CIC-016`).
- **Deudas, Nómina, Inversiones y Análisis financiero:** consumen la delimitación de ciclos, ciclo actual, duración, días transcurridos y corte.

## Decisiones de diseño

- El mes financiado se determina **solo al crear** el ciclo y es inmutable; no se recalcula al rectificar el inicio ni por cambios de configuración.
- El día límite es global (por defecto 10); hasta ese día inclusive el ciclo financia su propio mes, después el siguiente.
- Solo se rectifica el inicio del **ciclo abierto**; los cerrados no admiten cambios.
- Una fecha de inicio pasada solo se admite si no reasigna movimientos ni reactiva editabilidad.
- Superar la duración provisional genera un aviso no bloqueante; nunca cierra ni abre ciclos.
- La última actividad se traslada a Movimientos; el borrador anticipado se resuelve desde Planificación.

## Invariantes (por referencia)

- Creación manual, sin fechas futuras y sin reasignación: `CIC-012`.
- Inicio manual, fin derivado y fechas resultantes mostradas: `CIC-013`.
- Mes financiado automático, inmutable, único y con día límite global: `CIC-014`.
- Duración real y aviso de superación de la provisional: `CIC-015`.
- Asignación automática, única e inclusiva por fecha civil: `CIC-016`.
- Rectificación del inicio solo en el ciclo abierto, sin fechas futuras ni reasignación, con mes inmutable: `CIC-017`.
- Identidad estable, contigüidad y no reordenación: `CIC-018`.
- Rechazo íntegro de operaciones inválidas: `CIC-019`.
- Referencia temporal del sistema; última actividad en Movimientos: `CIC-021`.
- Ventana permitida y corte efectivo al completar la creación: `CIC-023`.