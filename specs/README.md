# Inventario de User Flows

Recorridos de usuario a **alto nivel**. El detalle de interacción —pasos, navegación, entradas, feedback y alternativas— vive en la SPEC de cada funcionalidad, que referencia los procesos y requisitos sin volver a documentarlos.

## Recorridos (22)

| Funcionalidad | Actor | Objetivo | Procesos | Requisitos | SPEC |
| --- | --- | --- | --- | --- | --- |
| Gestión de ciclos | Propietario | Crear, ajustar y consultar ciclos | `PF-002` | `CIC-012..019`, `CIC-021` | Pendiente |
| Gestión de saldos | Propietario | Crear, editar, activar o desactivar saldos | — | `SAL-001..004`, `SAL-006`, `SAL-009..013` | Pendiente |
| Gestión de clasificación | Propietario | Crear, renombrar, reorganizar y activar o desactivar | — | `CLA-001..005`, `CLA-008..010`, `CLA-013` | Pendiente |
| Gestión de referencias | Propietario | Crear, renombrar y activar o desactivar | — | `REF-001`, `REF-003..006`, `REF-009..015` | Pendiente |
| Gestión de partidas presupuestarias | Propietario | Crear, editar y activar o desactivar | — | `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` | Pendiente |
| Registro de gasto | Propietario | Registrar un gasto con su clasificación y ciclo | `PF-003` | `MOV-008`, `MOV-012`, `MOV-015`, `MOV-016`, `CLA-001`, `CIC-016` | Pendiente |
| Registro de ingreso | Propietario | Registrar una entrada de dinero | `PF-003` | `MOV-007`, `MOV-012`, `MOV-021` | Pendiente |
| Transferencia interna | Propietario | Mover dinero entre saldos propios | `PF-003` | `MOV-009`, `MOV-012`, `MOV-021` | Pendiente |
| Gasto financiado | Propietario | Registrar gasto y financiación en una operación | `PF-006` | `MOV-024`, `MOV-008`, `MOV-009` | Pendiente |
| Corrección y anulación | Propietario | Corregir o anular un hecho y resolver derivados | `PF-004`, `PF-005` | `MOV-013`, `MOV-014`, `CIC-023` | Pendiente |
| Pendientes | Propietario | Confirmar o anular pendientes | `PF-007` | `MOV-021`, `PLA-008`, `MOV-024` | Pendiente |
| Anticipos | Propietario | Prestar dinero entre saldos y recuperarlo | `PF-008` | `ANT-001..005` | Pendiente |
| Gastos compartidos | Propietario | Repartir un gasto, recuperar y reembolsar | `PF-009` | `CMP-001..009` | Pendiente |
| Devoluciones y reposiciones | Propietario | Devolver un gasto o reponer fondos | `PF-010` | `MOV-017`, `MOV-019`, `MOV-020` | Pendiente |
| Planificación del ciclo | Propietario | Definir partidas presupuestarias y generar pendientes | `PF-011` | `PLA-005..009` | Pendiente |
| Borrador anticipado | Propietario | Preparar cambios presupuestarios sin esperar al ciclo siguiente | `PF-017` | `PLA-011` | Pendiente |
| Inversiones | Propietario | Registrar flujos y valorar la cartera | `PF-012` | `MOV-011`, `SAL-014` | Pendiente |
| Deudas | Propietario | Gestionar deuda, cuotas y amortizaciones | `PF-013` | `DEU-001..010` | Pendiente |
| Nómina | Propietario | Registrar pagas y asociar ingresos | `PF-014` | `NOM-001..011`, `NOM-014` | Pendiente |
| Validación de ciclos | Propietario | Revisar y validar un ciclo | `PF-015` | `CIC-001..011`, `CIC-022` | Pendiente |
| Revisión y pendientes | Propietario | Consultar la vista y marcar o desmarcar movimientos como «Pendiente de revisar» | — | `MOV-023`, `INF-014` | Pendiente |
| Informes | Propietario | Consultar GRE, flujo, patrimonio y cobertura | — | `INF-002..017` | Pendiente |

## Notas

- La gestión de saldos, clasificación, referencias y partidas presupuestarias no tiene Process Flow; se cubre con las capacidades de cada dominio.
- Los recorridos de consulta se cubren con las capacidades de Análisis y las vistas correspondientes; una consulta compleja puede apoyarse en un proceso si aporta decisiones o composición relevante.
- Varias funcionalidades pueden reutilizar el mismo proceso; un proceso puede servir a varios recorridos.
- El inventario no fija pantallas ni navegación: eso pertenece a la SPEC y al bloque de Frontend & UI.