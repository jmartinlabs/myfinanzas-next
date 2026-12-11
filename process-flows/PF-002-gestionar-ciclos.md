# PF-002 — Gestionar ciclos

**Dominios implicados:** Ciclos (propietario); Planificación (resolución del borrador anticipado, `PLA-011`); Validación (consumidor de efectos, ola 5).
**Capacidades empleadas:** `Cycles.CreateCycle`, `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline`, `Planning.ResolveAdvanceDraft`.
**Requisitos aplicables:** `CIC-012`..`CIC-019`, `CIC-021`, `CIC-023`, `PLA-011`.

## Objetivo

Crear ciclos o rectificar la fecha de inicio del ciclo abierto en el maestro único, mostrar las fechas y el mes resultantes antes de persistir, conservar la integridad temporal y la asignación de movimientos, y resolver el borrador anticipado de planificación si existe.

## Entradas y condiciones

- **Alta de ciclo:** fecha de inicio civil no futura, sin reasignación de movimientos `Activo` o `Pendiente`, día límite global vigente y confirmación del usuario (`CIC-012`, `CIC-013`, `CIC-014`, `CIC-023`).
- **Edición de ciclo:** identificador del ciclo abierto, nueva fecha de inicio no futura, sin reasignación y confirmación del usuario (`CIC-013`, `CIC-014`, `CIC-017`).
- **Contexto temporal:** referencia temporal del sistema y duración provisional cuando aplique (`CIC-015`, `CIC-021`).
- **Borrador anticipado:** puede existir uno, sin ciclo asignado (`PLA-011`).

## Límites de atomicidad

- **Alta:** la presentación de fechas, mes financiado y advertencia de corte precede a la confirmación. La creación del ciclo, la determinación del mes financiado, la derivación del fin del predecesor y la resolución del borrador anticipado —usarlo o empezar de cero— se ejecutan de forma atómica. Si cualquier validación falla o el usuario cancela, no se persiste nada, no se altera el maestro y el borrador se conserva (`CIC-012`, `CIC-013`, `CIC-014`, `CIC-019`, `CIC-023`, `PLA-011`).
- **Edición:** la presentación de las fechas resultantes —con el mes inmutable— precede a la confirmación. La rectificación del inicio, la rederivación del fin del predecesor y la propagación de efectos aplicables se ejecutan de forma atómica. Cualquier validación fallida, alteración de movimientos, fecha futura o cancelación provoca el rechazo íntegro sin persistir; el mes financiado no cambia (`CIC-013`, `CIC-014`, `CIC-017`, `CIC-018`, `CIC-019`).

## Flujo del proceso

```mermaid
flowchart TD
  A([Inicio: Gestionar ciclos]) --> B{¿Tipo de operación?}

  B -- Alta de ciclo --> C1[Proponer fecha de inicio<br/>Cycles.CreateCycle · CIC-012]
  C1 --> C2[Validar fecha no futura, orden, mes automático y no reasignación<br/>Cycles.CreateCycle · CIC-012 · CIC-014 · CIC-018 · CIC-019]
  C2 --> C3{¿Alta válida?}
  C3 -- No --> E1[Rechazar sin efectos parciales<br/>CIC-019]
  E1 --> Z0([Operación rechazada])

  C3 -- Sí --> C4[Mostrar fechas resultantes, mes financiado y advertencia de corte<br/>CIC-013 · CIC-014 · CIC-023]
  C4 --> C5{¿Confirmar alta?}
  C5 -- No --> Z1([Cancelado sin cambios; borrador conservado])
  C5 -- Sí --> C6{¿Existe borrador anticipado?}
  C6 -- Sí --> C7[Ofrecer usarlo o empezar de cero<br/>Planning.ResolveAdvanceDraft · PLA-011]
  C6 -- No --> C8[Persistir ciclo, derivar fin y mes<br/>Cycles.CreateCycle · CIC-013 · CIC-014]
  C7 --> C8
  C8 --> V[Propagar efecto en Validación si aplica<br/>CIC-013]
  V --> Z2([Ciclo creado])

  B -- Editar ciclo abierto --> U1[Proponer nueva fecha de inicio<br/>Cycles.UpdateCycle · CIC-013 · CIC-017]
  U1 --> U2[Validar fecha no futura, vecinos y orden<br/>Cycles.UpdateCycle · CIC-017 · CIC-018 · CIC-019]
  U2 --> U3{¿Integridad válida?}
  U3 -- No --> E1
  U3 -- Sí --> U4[Comprobar asignación y ventana<br/>Cycles.UpdateCycle · Cycles.ResolveCycle · Cycles.ValidateModificationWindow · CIC-016 · CIC-017 · CIC-023]
  U4 --> U5{¿Sin alteración de movimientos?}
  U5 -- No --> E1
  U5 -- Sí --> U6[Mostrar fechas resultantes; mes inmutable<br/>CIC-013 · CIC-014]
  U6 --> U7{¿Confirmar edición?}
  U7 -- No --> Z4([Cancelado sin cambios])
  U7 -- Sí --> U8[Persistir inicio y rederivar fin; mes inmutable<br/>Cycles.UpdateCycle · CIC-013 · CIC-014 · CIC-018]
  U8 --> V2[Propagar efecto en Validación si aplica<br/>CIC-017]
  V2 --> Z3([Ciclo actualizado])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class C1,C2,C4,C7,C8,V,U1,U2,U4,U6,U8,V2 activity;
  class B,C3,C5,C6,U3,U5,U7 decision;
  class A,Z0,Z1,Z2,Z3,Z4 terminal;
  class E1 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Proponer fecha de inicio (`C1`) | `Cycles.CreateCycle` | `CIC-012` |
| Validar fecha, orden, mes automático y no reasignación (`C2`) | `Cycles.CreateCycle` | `CIC-012`, `CIC-014`, `CIC-018`, `CIC-019` |
| Mostrar fechas, mes y advertencia de corte (`C4`) | `Cycles.CreateCycle` | `CIC-013`, `CIC-014`, `CIC-023` |
| Confirmar o cancelar el alta (`C5`) | — | `CIC-013`, `CIC-023` |
| ¿Existe borrador anticipado? (`C6`) | — | `PLA-011` |
| Resolver borrador anticipado (`C7`) | `Planning.ResolveAdvanceDraft` | `PLA-011` |
| Persistir ciclo, derivar fin y mes (`C8`) | `Cycles.CreateCycle` | `CIC-013`, `CIC-014` |
| Proponer nuevo inicio (`U1`) | `Cycles.UpdateCycle` | `CIC-013`, `CIC-017` |
| Validar fecha, vecinos y orden (`U2`) | `Cycles.UpdateCycle` | `CIC-017`, `CIC-018`, `CIC-019` |
| Comprobar asignación y ventana (`U4`) | `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `CIC-016`, `CIC-017`, `CIC-023` |
| Mostrar fechas resultantes; mes inmutable (`U6`) | `Cycles.UpdateCycle` | `CIC-013`, `CIC-014` |
| Confirmar o cancelar la edición (`U7`) | — | `CIC-013` |
| Persistir inicio y rederivar fin (`U8`) | `Cycles.UpdateCycle` | `CIC-013`, `CIC-014`, `CIC-018` |
| Propagar efecto en Validación (`V`, `V2`) | — | `CIC-013`, `CIC-017` |
| Rechazar sin efectos parciales (`E1`) | — | `CIC-019`, `PLA-011` |

## Ejemplo

Alta con inicio `2026-12-25` y día límite 10: se muestran el fin del ciclo anterior (`2026-12-24`), el mes financiado (`2027-01`) y la advertencia de corte; el usuario confirma o cancela. Si confirma y existe un borrador anticipado, elige usarlo o empezar de cero, y todo se persiste de forma atómica. Si cancela o falla, no se crea el ciclo y el borrador se conserva.

Rectificación del inicio del ciclo abierto de `2026-12-25` a `2026-12-26`: se muestran las fechas resultantes, se confirma la operación y se valida que no sea futura, que no reasigne movimientos y que quede entre sus vecinos; el mes financiado sigue siendo `2027-01`.