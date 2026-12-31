# Inventario de User Flows

Recorridos de usuario a **alto nivel**. El detalle de interacción —pasos, navegación, entradas, feedback y alternativas— vive en la SPEC de cada funcionalidad, que referencia los procesos y requisitos sin volver a documentarlos.

## Recorridos (24)

| Funcionalidad | Actor | Objetivo | Procesos | Requisitos | SPEC |
| --- | --- | --- | --- | --- | --- |
| Gestión de ciclos | Propietario | Crear el primer ciclo, cerrar y abrir ciclos, y consultar su línea temporal | `PF-001` | `CIC-001..007`, `CIC-013..022`, `CUE-004..006`, `MOV-013`, `MOV-016`, `MOV-017`, `INV-003`, `DEU-002`, `DEU-003`, `DEU-009`, `PLA-008`, `PLA-009`, `PLA-013` | Pendiente |
| Gestión de cuentas | Propietario | Crear, editar, activar o desactivar cuentas y entidades financieras, y consultar posiciones | — | `CUE-001..010` | Pendiente |
| Gestión de clasificación | Propietario | Crear, renombrar, reorganizar y activar o desactivar categorías, subcategorías y detalles condicionados | — | `CLA-001..007` | Pendiente |
| Gestión de partidas presupuestarias | Propietario | Crear, editar y activar o desactivar partidas presupuestarias | — | `PLA-001..003` | Pendiente |
| Gestión de gastos históricos | Propietario | Consultar, dar de alta, corregir y eliminar gastos acreditados anteriores al seguimiento, y declarar o retirar cobertura completa por intervalo | `PF-018` | `GAS-005`, `INF-001`, `CIC-013`, `CLA-001`, `CLA-007`, `PLA-001` | Pendiente |
| Registro de gasto | Propietario | Registrar un gasto (individual, Split o compra de tercero) con su clasificación, agrupador opcional y ciclo | `PF-002` | `GAS-001`, `GAS-CMP-001`, `MOV-001..007`, `MOV-010`, `MOV-011`, `MOV-013`, `MOV-017`, `MOV-018`, `CLA-001`, `CLA-007`, `CIC-017`, `CIC-022` | Pendiente |
| Registro de ingreso | Propietario | Registrar una entrada de dinero | `PF-002` | `ING-001`, `MOV-006`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `CIC-017`, `CIC-022` | Pendiente |
| Transferencia interna | Propietario | Mover dinero entre cuentas propias | `PF-002` | `TRA-001`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `CIC-017`, `CIC-022` | Pendiente |
| Gasto financiado | Propietario | Registrar gasto y financiación en una operación atómica | `PF-005` | `GAS-001`, `GAS-004`, `TRA-001`, `DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`, `MOV-010`, `MOV-013`, `MOV-014` | Pendiente |
| Corrección y anulación | Propietario | Corregir o anular un hecho y resolver derivados | `PF-003`, `PF-004` | `MOV-008..010`, `CIC-008..012`, `CIC-022` | Pendiente |
| Pendientes | Propietario | Confirmar o anular pendientes | `PF-006` | `MOV-008`, `MOV-013`, `PLA-009`, `GAS-004`, `DEU-003`, `DEU-008`, `DEU-011`, `CIC-022` | Pendiente |
| Préstamos internos y devolución de préstamo | Propietario | Gestionar préstamos internos (`A reponer` y `Anticipo`) y registrar devoluciones de préstamo | `PF-007` | `DEU-001..004`, `DEU-007..009`, `DEU-011`, `TRA-001`, `GAS-001`, `GAS-003`, `GAS-004`, `PLA-009`, `PLA-010`, `PLA-012` | Pendiente |
| Agrupadores normales y compartidos | Propietario | Administrar agrupadores normales y compartidos, maestro auxiliar de participantes, acuerdo de reparto y cierre o reapertura | `PF-008` | `MOV-017`, `MOV-018`, `GAS-CMP-001`..`GAS-CMP-004`, `GAS-002`, `DEU-003`, `DEU-004`, `DEU-007..010`, `DEU-012`, `CLA-001`, `CLA-007` | Pendiente |
| Liquidación de obligaciones compartidas | Propietario | Registrar, corregir o anular aportaciones a gasto y reembolsos a participantes en obligaciones compartidas | `PF-016` | `DEU-001`, `DEU-004`, `DEU-007..009`, `DEU-012`, `GAS-CMP-002`, `GAS-002`, `MOV-008..010`, `MOV-013`, `MOV-014`, `MOV-017`, `CIC-022` | Pendiente |
| Devolución de gasto | Propietario | Registrar, corregir o anular devoluciones comerciales vinculadas a gastos elegibles | `PF-009` | `GAS-002`, `GAS-003`, `GAS-CMP-002`, `GAS-CMP-003`, `DEU-007..009`, `MOV-008..010`, `MOV-013`, `MOV-014`, `CIC-022` | Pendiente |
| Planificación del ciclo | Propietario | Definir previsiones y destinos en la planificación del ciclo abierto, consultar estimaciones opcionales de gasto y generar pendientes | `PF-010` | `PLA-004..011`, `PLA-014`, `GAS-002`, `GAS-005` | Pendiente |
| Borrador anticipado | Propietario | Preparar cambios presupuestarios sin esperar al ciclo siguiente | `PF-015` | `PLA-006`, `PLA-011`, `PLA-013`, `CIC-020` | Pendiente |
| Inversiones | Propietario | Registrar operaciones de inversión, gestionar activos, valoraciones y capital anterior, y consultar indicadores | `PF-011` | `INV-001..007`, `INF-007` | Pendiente |
| Deuda externa | Propietario | Gestionar deuda externa, vínculos con partidas, cuotas ordinarias y amortizaciones extraordinarias | `PF-012` | `DEU-001..009`, `GAS-001`, `GAS-002`, `PLA-001`, `PLA-002`, `PLA-004`, `CLA-001`, `CIC-022` | Pendiente |
| Nómina | Propietario | Registrar pagas y asociar ingresos | `PF-013` | `NOM-001..009`, `ING-001` | Pendiente |
| Validación de ciclos | Propietario | Revisar y validar ciclos cerrados migrados o revalidar ciclos cerrados | `PF-014` | `CIC-001..012`, `CIC-021`, `CUE-004`, `CUE-006`, `PLA-008`, `MOV-017` | Pendiente |
| Revisión y pendientes | Propietario | Consultar la vista transversal y marcar o desmarcar movimientos como «Pendiente de revisar» | — | `MOV-015`, `INF-008` | Pendiente |
| Informes | Propietario | Consultar GRE, flujo de caja, resumen de posiciones, Comida, cobertura e informes dinámicos | — | `INF-001..013` | Pendiente |
| Importación inicial asistida | Propietario | Incorporar progresivamente datos históricos de Excel, reanudar sin duplicados y conciliar resultados | `PF-017` | `CIC-006`, `CIC-013`, `CIC-014`, `CIC-015`, `CIC-017`, `CIC-020`, `CUE-005`, `CUE-006`, `DEU-002`, `DEU-003`, `DEU-004`, `DEU-009`, `DEU-011`, `GAS-005`, `INF-001`, `INF-002`, `INV-004`, `NOM-006`, `PLA-006`, `PLA-007`, `PLA-013` | Pendiente |

## Notas

- La gestión de cuentas, clasificación y partidas presupuestarias no tiene Process Flow; se cubre con las capacidades de cada dominio.
- Los recorridos de consulta se cubren con las capacidades de Informes y las vistas correspondientes; una consulta compleja puede apoyarse en un proceso si aporta decisiones o composición relevante.
- Varias funcionalidades pueden reutilizar el mismo proceso; un proceso puede servir a varios recorridos.
- El inventario no fija pantallas ni navegación: eso pertenece a la SPEC y al bloque de Frontend & UI. En particular, Inversiones (`INF-007`) se mantiene como recorrido funcional sin prescribir una pantalla dedicada.

## SPECs técnicas de base

Especificaciones transversales de arranque e infraestructura que no corresponden a ninguno de los 24 User Flows funcionales anteriores:

| ID | Título | Issue | Estado | Documento |
| --- | --- | --- | --- | --- |
| `SPEC-001` | Base ejecutable Rails 8.1.3, Hotwire y SQLite | [`#62`](https://github.com/jmartinlabs/myfinanzas-next/issues/62) | Borrador (pendiente de revisión y aprobación) | [SPEC-001-base-ejecutable-rails-hotwire-sqlite.md](SPEC-001-base-ejecutable-rails-hotwire-sqlite.md) |
