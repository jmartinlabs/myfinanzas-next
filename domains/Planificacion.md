# Dominio: Planificación

**Estado:** Profundización parcial ola 1 (bloque 2), unidad 1.5 (maestro de `Partida`).
**Requisitos cubiertos en esta unidad:** `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002`.
**Fuera de alcance (diferido a ola 4):** `PLA-003`..`PLA-011` (consumo neto, modalidades operativas, presupuestos y ciclo de vida de la planificación, gastos previstos, sugerencia `P/N`, generación de pendientes, exclusividad de destino, indicadores de seguimiento y borrador anticipado).

## Propósito

Proveer el maestro único de `Partida`s según el modelo **D′** con identidad única, estable e inmutable, independencia absoluta respecto de la clasificación económica, comportamientos diferenciados (`Single`, `Padre`, `Hija`), ciclo de vida sin borrado físico y separación explícita entre el maestro de `Partida`s y la planificación por ciclo (diferida a ola 4).

## Entidades y conceptos del dominio

- **Partida:** entidad del maestro único de planificación con identidad única, estable e inmutable (nunca reutilizada), `Nombre` obligatorio editable (no actúa como clave identificativa), `Estado` (`Activa` o `Inactiva`) y comportamiento dentro del modelo **D′** (`Single`, `Padre` o `Hija`), con relación `Padre`–`Hija` gestionada en Planificación cuando aplica. No tiene vínculo jerárquico con `Categoría` ni `Subcategoría` (`CLA-006`, `PLA-001`).
- **Comportamientos del modelo D′ (`CLA-006`):**
  - `Single`: recibe financiación y admite consumo directo.
  - `Padre`: recibe financiación y agrega el consumo de sus hijas, sin consumo directo.
  - `Hija`: consume los recursos de su `Padre` mediante los gastos imputados, sin financiación directa.

*(Los conceptos de modalidades operativas, planificación de ciclo, gastos previstos, borrador anticipado e indicadores quedan diferidos a la ola 4.)*

## Responsabilidades

- Mantener el maestro único de `Partida`s con identidad estable e inmutable y `Nombre` obligatorio editable, sin duplicar el maestro entre planificación y otras áreas (`CLA-006`, `CLA-007`, `PLA-001`).
- Garantizar la independencia de `Partida` respecto de `Categoría` y `Subcategoría`, manteniendo su imputación en `Gasto` como opcional y exclusiva de ese tipo (`CLA-006`).
- Aplicar la semántica estructural del modelo **D′** (`Single`, `Padre`, `Hija`) y su relación `Padre`–`Hija` (`CLA-006`).
- Gestionar el ciclo de vida sin borrado físico ni fusión mediante desactivación (`Inactiva`) y reactivación (`Activa`), respetando hijas activas, dependencias activas y estado del `Padre` (`PLA-001`).
- Distinguir el cambio de significado económico (alta de nueva `Partida` y desactivación de la anterior) frente al renombrado o ajuste ordinario (`PLA-001`).
- Rechazar de forma íntegra y sin efectos parciales cualquier operación con datos estructuralmente inválidos o incompletos, emitiendo advertencia no bloqueante ante nombres duplicados (`PLA-002`).
- Reservar las reglas operativas de presupuestos, ciclo de vida de planificación, consumo calculado, generación de pendientes, indicadores y borrador anticipado para la ola 4 (`CLA-007`; `PLA-003`..`PLA-011` fuera de alcance en esta unidad).

## Capacidades

| ID | Capacidad | Descripción breve | Requisitos |
| --- | --- | --- | --- |
| `Planning.DefinePartida` | Definir o editar Partida | Alta y edición estructural en el maestro único (nombre obligatorio, comportamiento D′ y relación `Padre`–`Hija` cuando aplique); advertencia no bloqueante por duplicados y rechazo íntegro de datos inválidos o padres inexistentes/inactivos. | `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` |
| `Planning.SetPartidaStatus` | Gestionar estado de Partida | Transición entre `Activa` e `Inactiva` sin borrado físico ni fusión: bloqueo por `Hija`s activas o dependencias activas al desactivar, bloqueo por `Padre` inactivo al reactivar y ausencia de reactivación en cascada. | `PLA-001`, `PLA-002` |
| `Planning.PartidaConsumption` *(planificada, ola 4)* | Calcular consumo de Partida | Diferida a ola 4 (`PLA-003` fuera de alcance en esta unidad). | `PLA-003` *(ola 4)* |
| `Planning.SuggestAmount` *(planificada, ola 4)* | Sugerir importe `P/N` | Diferida a ola 4 (`PLA-006` fuera de alcance en esta unidad). | `PLA-006` *(ola 4)* |
| `Planning.ManageAdvanceDraft` *(planificada, ola 4)* | Gestionar borrador anticipado | Diferida a ola 4 (`PLA-011` fuera de alcance en esta unidad). | `PLA-011` *(ola 4)* |
| `Planning.ResolveAdvanceDraft` *(planificada, ola 4)* | Resolver borrador anticipado | Diferida a ola 4 (`PLA-011` fuera de alcance en esta unidad). | `PLA-011` *(ola 4)* |

## Propiedad de cálculos

En esta unidad (1.5), Planificación **no realiza ni define cálculos financieros**. Los presupuestos, el ciclo de vida de la planificación, el consumo calculado, las sugerencias `P/N`, los indicadores de seguimiento y el borrador anticipado quedan explícitamente diferidos a la **ola 4** (`PLA-003`..`PLA-011`).

Quedan fuera de esta unidad, diferidas a la ola 4:

- El cálculo de consumo neto, las modalidades operativas, los presupuestos por ciclo, los gastos previstos, la sugerencia `P/N`, la generación de pendientes, la exclusividad de destino, los indicadores y el borrador anticipado (`PLA-003`..`PLA-011`).

No pertenecen a este dominio:

- La jerarquía `Categoría` → `Subcategoría` y su ciclo de vida, que pertenecen a **Clasificación** (`CLA-001`..`CLA-005`, `CLA-008`..`CLA-010`, `CLA-013`).
- Las reglas específicas de vinculación con deudas, que pertenecen a **Deudas** (`DEU`, ola 5; `CLA-006`).

## Relaciones con otros dominios y procesos

- **Clasificación:** `Partida` es totalmente independiente de `Categoría` y `Subcategoría` (`CLA-006`); ambos maestros coexisten sin jerarquía compartida.
- **Movimientos** *(ola 2)*: admite imputación opcional de `Partida` exclusivamente en `Gasto` (`CLA-006`, `MOV-008`) y aporta dependencias activas frente a la desactivación (`PLA-001`).
- **Ciclos:** provee la frontera temporal del primer ciclo en el arranque (`PF-001`); la planificación por ciclo y el borrador anticipado quedan diferidos a la ola 4.
- **Saldos:** comparte el flujo de arranque (`PF-001`) y el ciclo de vida de maestros (`PF-016`); las reglas de destino exclusivo (`PLA-009`) quedan diferidas a la ola 4.
- **Deudas** *(ola 5)*: define las reglas de vinculación con `Partida` (`CLA-006`, `DEU`).
- **Procesos relacionados:** `PF-001` (*Iniciar el seguimiento*) y `PF-016` (*Gestionar maestros*).

## Decisiones de diseño

- Acotar `Planificacion.md` en la unidad 1.5 al maestro de `Partida`s (`CLA-006`, `CLA-007`, `PLA-001`, `PLA-002`), dejando las capacidades de presupuestos, consumo, indicadores y borrador anticipado declaradas como planificadas para la ola 4 sin adelantar sus reglas.
- Separar `Planning.DefinePartida` y `Planning.SetPartidaStatus` por intención funcional explícita, en coherencia con el Domain Map y sin un genérico `Manage`.
- Mantener `Partida` completamente desacoplada de la jerarquía `Categoría` → `Subcategoría` (`CLA-006`).

## Invariantes (por referencia)

- Atributos propios de `Partida`, independencia de Clasificación, imputación opcional exclusiva en `Gasto` y semántica del modelo D′ (`Single`, `Padre`, `Hija`): `CLA-006`.
- Maestro único sin duplicación y separación entre maestro y reglas operativas de planificación/consumo: `CLA-007`.
- Identidad estable e inmutable, nombre editable no clave, ciclo de vida sin borrado ni fusión, restricciones `Padre`–`Hija` y dependencias activas, y cambio de significado económico: `PLA-001`.
- Rechazo íntegro de operaciones inválidas o incompletas y advertencia no bloqueante ante nombres duplicados: `PLA-002`.
