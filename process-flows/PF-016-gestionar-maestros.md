# PF-016 — Gestionar maestros

**Dominios implicados:** Saldos, Clasificación, Referencias, Planificación; Validación (notificación de impacto en ola 5 cuando aplique).
**Capacidades empleadas:** `Balances.Create`, `Balances.Update`, `Balances.SetStatus`, `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus`, `References.Create`, `References.Rename`, `References.SetStatus`, `Planning.DefinePartida`, `Planning.SetPartidaStatus`.
**Requisitos aplicables:** `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`..`SAL-013`, `CLA-001`..`CLA-010`, `CLA-013`, `REF-001`, `REF-003`..`REF-006`, `REF-010`, `REF-013`..`REF-015`, `PLA-001`, `PLA-002`.

## Objetivo

Crear, editar o renombrar, reorganizar jerárquicamente y gestionar el estado (`Activa` / `Inactiva`) de los maestros de **Saldos** (ordinarios), **Clasificación** (`Categoría` y `Subcategoría`), **Referencias** y **Planificación** (`Partida`), conservando la identidad estable, resolviendo dependencias activas antes de desactivar y sin borrado físico ni fusión.

## Entidades y condiciones

- **Saldos:** saldos ordinarios (`Efectivo` y `Cartera de inversión`), excluyendo `Exterior` de toda gestión por el usuario (`SAL-002`).
- **Clasificación:** `Categoría` y `Subcategoría` en jerarquía única de dos niveles (`CLA-001`, `CLA-003`).
- **Referencias:** maestro transversal genérico sin `Tipo` ni ficha específica (`REF-001`, `REF-004`), accesible también desde el alta integrada en movimientos seleccionables (`REF-014`).
- **Planificación:** maestro único de `Partida`s en modelo **D′** (`Single`, `Padre`, `Hija`), independiente de la clasificación (`CLA-006`, `CLA-007`).
- **Ciclo de vida común:** sin eliminación física ni fusión; los cambios de nombre y estructura conservan la identidad estable e inmutable (`SAL-001`, `SAL-011`, `CLA-002`, `CLA-010`, `REF-003`, `REF-005`, `PLA-001`).

## Límites de atomicidad

- Cada operación sobre un maestro (alta, edición/renombrado, cambio de padre o transición de estado) se ejecuta de forma atómica dentro del dominio propietario: cualquier dato inválido o incompleto, padre inexistente o inactivo, o regla estructural incumplida provoca el rechazo íntegro sin efectos parciales (`SAL-010`, `CLA-013`, `REF-013`, `PLA-002`).
- Las advertencias por nombre duplicado no bloquean la operación (`SAL-001`, `CLA-005`, `REF-015`, `PLA-002`).
- La desactivación exige ausencia o resolución previa de descendientes y dependencias activas; la reactivación no produce cascadas automáticas sobre descendientes (`SAL-011`, `CLA-010`, `REF-005`, `REF-006`, `PLA-001`).

## Flujo del proceso

```mermaid
flowchart TD
  A([Inicio: Gestionar maestros]) --> B{¿Tipo de operación?}

  B -- Alta --> C1[Completar datos del maestro según dominio<br/>Balances.Create · Classification.Create · References.Create · Planning.DefinePartida]
  C1 --> C2{¿Datos y reglas de dominio válidos?}
  C2 -- No --> E1[Rechazar sin efectos parciales<br/>SAL-010 · CLA-013 · REF-013 · PLA-002]
  E1 --> Z0([Operación rechazada])

  C2 -- Sí --> C3{¿Nombre duplicado?}
  C3 -- Sí --> C4[Emitir advertencia no bloqueante<br/>SAL-001 · CLA-005 · REF-015 · PLA-002]
  C4 --> C5[Persistir maestro con identidad estable<br/>SAL-001 · CLA-002 · REF-003 · PLA-001]
  C3 -- No --> C5
  C5 --> Z1([Maestro creado])

  B -- Editar / Renombrar / Cambiar padre --> U1[Proponer cambio de nombre, atributos o padre<br/>Balances.Update · Classification.Rename · Classification.ChangeParent · References.Rename · Planning.DefinePartida]
  U1 --> U2{¿Cambio permitido e íntegro?}
  U2 -- No --> E1
  U2 -- Sí --> U3{¿Nombre duplicado?}
  U3 -- Sí --> U4[Emitir advertencia no bloqueante<br/>SAL-001 · CLA-005 · REF-015 · PLA-002]
  U4 --> U5[Persistir cambio conservando identidad<br/>SAL-012 · CLA-008 · CLA-009 · REF-010 · PLA-001]
  U3 -- No --> U5
  U5 --> U6{¿Impacto financiero en ciclos validados?}
  U6 -- Sí --> V1[Notificar efecto a Validación<br/>SAL-012 · CLA-008]
  V1 --> Z2([Maestro actualizado])
  U6 -- No --> Z2

  B -- Cambiar estado --> S1{¿Transición solicitada?}
  S1 -- Desactivar --> S2[Comprobar descendientes y dependencias activas<br/>Balances.SetStatus · Classification.SetStatus · References.SetStatus · Planning.SetPartidaStatus]
  S2 --> S3{¿Existen bloqueos o dependencias activas?}
  S3 -- Sí --> S4[Bloquear desactivación hasta resolver dependencias<br/>SAL-011 · CLA-010 · PLA-001]
  S4 --> Z0
  S3 -- No --> S5[Pasar a Inactiva sin borrado ni cascada<br/>SAL-011 · CLA-010 · REF-005 · PLA-001]
  S5 --> Z3([Estado actualizado])

  S1 -- Reactivar --> S6[Comprobar estado del padre si aplica<br/>Classification.SetStatus · Planning.SetPartidaStatus]
  S6 --> S7{¿Sin padre o padre Activa?}
  S7 -- No --> E1
  S7 -- Sí --> S8[Pasar a Activa sin reactivar descendientes<br/>SAL-011 · CLA-010 · REF-006 · PLA-001]
  S8 --> Z3

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class C1,C4,C5,U1,U4,U5,V1,S2,S4,S5,S6,S8 activity;
  class B,C2,C3,U2,U3,U6,S1,S3,S7 decision;
  class A,Z0,Z1,Z2,Z3 terminal;
  class E1 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Completar datos del maestro (`C1`) | `Balances.Create`, `Classification.Create`, `References.Create`, `Planning.DefinePartida` | `SAL-001`..`SAL-004`, `SAL-006`, `CLA-002`..`CLA-006`, `REF-003`, `REF-004`, `REF-014`, `PLA-001` |
| Validar datos y reglas en alta (`C2`) | Mismas capacidades de alta | `SAL-010`, `SAL-013`, `CLA-013`, `REF-013`, `PLA-002` |
| Advertencia por nombre duplicado (`C4`, `U4`) | — | `SAL-001`, `CLA-005`, `REF-015`, `PLA-002` |
| Persistir maestro con identidad estable (`C5`) | Mismas capacidades de alta | `SAL-001`, `CLA-002`, `REF-003`, `PLA-001` |
| Proponer edición, renombrado o cambio de padre (`U1`) | `Balances.Update`, `Classification.Rename`, `Classification.ChangeParent`, `References.Rename`, `Planning.DefinePartida` | `SAL-001`..`SAL-004`, `SAL-006`, `SAL-012`, `CLA-002`, `CLA-003`, `CLA-008`, `CLA-009`, `REF-003`, `REF-010`, `PLA-001` |
| Validar integridad de edición (`U2`) | Mismas capacidades de edición | `SAL-010`, `SAL-012`, `CLA-013`, `REF-013`, `PLA-002` |
| Persistir cambio conservando identidad (`U5`) | Mismas capacidades de edición | `SAL-012`, `CLA-008`, `CLA-009`, `REF-010`, `PLA-001` |
| Notificar efecto a Validación (`V1`) | — | `SAL-012`, `CLA-008` |
| Comprobar descendientes y dependencias activas (`S2`) | `Balances.SetStatus`, `Classification.SetStatus`, `References.SetStatus`, `Planning.SetPartidaStatus` | `SAL-011`, `CLA-010`, `REF-005`, `PLA-001` |
| Bloquear desactivación hasta resolver dependencias (`S4`) | Mismas capacidades de estado | `SAL-011`, `CLA-010`, `PLA-001` |
| Pasar a `Inactiva` sin borrado ni cascada (`S5`) | Mismas capacidades de estado | `SAL-011`, `CLA-010`, `REF-005`, `PLA-001` |
| Comprobar estado del padre al reactivar (`S6`) | `Classification.SetStatus`, `Planning.SetPartidaStatus` | `CLA-010`, `PLA-001` |
| Pasar a `Activa` sin reactivar descendientes (`S8`) | `Balances.SetStatus`, `Classification.SetStatus`, `References.SetStatus`, `Planning.SetPartidaStatus` | `SAL-011`, `CLA-010`, `REF-006`, `PLA-001` |
| Rechazar sin efectos parciales (`E1`) | — | `SAL-010`, `CLA-013`, `REF-013`, `PLA-002` |

## Ejemplo

Al intentar desactivar una `Categoría` con una `Subcategoría` activa (o una `Partida` `Padre` con `Hija`s activas), el sistema bloquea la operación (`S4`) hasta desactivar primero las entidades descendientes; al desactivar posteriormente el padre (`S5`), pasa a `Inactiva` sin borrado físico y conserva su historial consultable. Si más adelante se reactiva el padre (`S8`), pasa a `Activa` sin reactivar automáticamente sus descendientes.
