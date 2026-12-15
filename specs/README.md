# Inventario de User Flows

Recorridos de usuario a **alto nivel**. El detalle de interacción —pasos, navegación, entradas, feedback y alternativas— vive en la SPEC de cada funcionalidad, que referencia los procesos y requisitos sin volver a documentarlos.

## Recorridos (22)

| Funcionalidad | Actor | Objetivo | Procesos | Requisitos | SPEC |
| --- | --- | --- | --- | --- | --- |
| Gestión de ciclos | Propietario | Crear el primer ciclo, cerrar y abrir ciclos, y consultar su línea temporal | `PF-002` | `CIC-001..007`, `CIC-013..022`, `CUE-004`, `CUE-006`, `PLA-008`, `PLA-013` | Pendiente |
| Gestión de cuentas | Propietario | Crear, editar, activar o desactivar cuentas y entidades financieras, y consultar posiciones | — | `CUE-001..010` | Pendiente |
| Gestión de clasificación | Propietario | Crear, renombrar, reorganizar y activar o desactivar categorías y subcategorías | — | `CLA-001..006` | Pendiente |
| Gestión de referencias | Propietario | Crear, cambiar el código, consultar uso y activar o desactivar referencias | — | `REF-001..007` | Pendiente |
| Gestión de partidas presupuestarias | Propietario | Crear, editar y activar o desactivar partidas presupuestarias | — | `PLA-001..003` | Pendiente |
| Registro de gasto | Propietario | Registrar un gasto con su clasificación y ciclo | `PF-003` | `GAS-001`, `MOV-001..007`, `MOV-010`, `MOV-011`, `MOV-013`, `CLA-001`, `REF-005`, `REF-007`, `CIC-017`, `CIC-022` | Pendiente |
| Registro de ingreso | Propietario | Registrar una entrada de dinero | `PF-003` | `ING-001`, `MOV-006`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `CIC-017`, `CIC-022` | Pendiente |
| Transferencia interna | Propietario | Mover dinero entre cuentas propias | `PF-003` | `TRA-001`, `MOV-007`, `MOV-010`, `MOV-011`, `MOV-013`, `CIC-017`, `CIC-022` | Pendiente |
| Gasto financiado | Propietario | Registrar gasto y financiación en una operación atómica | `PF-006` | `GAS-001`, `GAS-005`, `TRA-001`, `TRA-ANT-001`, `MOV-010`, `MOV-013`, `MOV-014` | Pendiente |
| Corrección y anulación | Propietario | Corregir o anular un hecho y resolver derivados | `PF-004`, `PF-005` | `MOV-008..010`, `CIC-008..012`, `CIC-022` | Pendiente |
| Pendientes | Propietario | Confirmar o anular pendientes | `PF-007` | `MOV-008`, `MOV-013`, `PLA-009`, `GAS-005`, `CIC-022` | Pendiente |
| Anticipos | Propietario | Prestar dinero entre cuentas propias y recuperarlo | `PF-008` | `TRA-ANT-001..004` | Pendiente |
| Gastos compartidos | Propietario | Repartir un gasto, recuperar, ajustar y reembolsar | `PF-009` | `GAS-CMP-001..007`, `GAS-002` | Pendiente |
| Devoluciones y reposiciones | Propietario | Devolver un gasto o reponer fondos | `PF-010` | `GAS-002..004` | Pendiente |
| Planificación del ciclo | Propietario | Definir partidas presupuestarias, previsiones y destinos, y generar pendientes | `PF-011` | `PLA-004..012` | Pendiente |
| Borrador anticipado | Propietario | Preparar cambios presupuestarios sin esperar al ciclo siguiente | `PF-017` | `PLA-013` | Pendiente |
| Inversiones | Propietario | Registrar operaciones de inversión, gestionar valoraciones y capital anterior, y consultar indicadores | `PF-012` | `INV-001..006`, `INF-008` | Pendiente |
| Deudas | Propietario | Gestionar deuda, cuotas y amortizaciones extraordinarias | `PF-013` | `DEU-001..010`, `GAS-001` | Pendiente |
| Nómina | Propietario | Registrar pagas y asociar ingresos | `PF-014` | `NOM-001..009`, `ING-001` | Pendiente |
| Validación de ciclos | Propietario | Revisar y validar ciclos cerrados migrados o revalidar ciclos cerrados | `PF-015` | `CIC-001..012`, `CIC-021`, `CUE-004`, `CUE-006` | Pendiente |
| Revisión y pendientes | Propietario | Consultar la vista transversal y marcar o desmarcar movimientos como «Pendiente de revisar» | — | `MOV-015`, `INF-009` | Pendiente |
| Informes | Propietario | Consultar GRE, flujo de caja, resumen de posiciones, Comida, cobertura e informes dinámicos | — | `INF-001..014` | Pendiente |

## Notas

- La gestión de cuentas, clasificación, referencias y partidas presupuestarias no tiene Process Flow; se cubre con las capacidades de cada dominio.
- Los recorridos de consulta se cubren con las capacidades de Informes y las vistas correspondientes; una consulta compleja puede apoyarse en un proceso si aporta decisiones o composición relevante.
- Varias funcionalidades pueden reutilizar el mismo proceso; un proceso puede servir a varios recorridos.
- El inventario no fija pantallas ni navegación: eso pertenece a la SPEC y al bloque de Frontend & UI. En particular, Inversiones (`INF-008`) se mantiene como recorrido funcional sin prescribir una pantalla dedicada.
