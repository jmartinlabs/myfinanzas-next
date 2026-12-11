# PF-002 — Gestionar ciclos

**Dominios implicados:** Ciclos (propietario); Planificación (resolución del borrador anticipado, `PLA-011`); Validación (consumidor de efectos, ola 5).
**Capacidades empleadas:** `Cycles.CreateCycle`, `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Cycles.CycleTimeline`, `Planning.ResolveAdvanceDraft`.
**Requisitos aplicables:** `CIC-012`..`CIC-019`, `CIC-021`, `CIC-023`, `PLA-011`.

## Objetivo

Crear ciclos o rectificar la fecha de inicio del ciclo abierto en el maestro único, conservando la integridad temporal, la asignación de movimientos y la visibilidad de la fecha de corte; si existe un borrador anticipado de planificación, resolverlo en la misma operación.

## Entradas y condiciones

- **Alta de ciclo:** fecha de inicio civil no futura, sin reasignación de movimientos `Activo` o `Pendiente`, y día límite global vigente (`CIC-012`, `CIC-013`, `CIC-014`).
- **Edición de ciclo:** identificador del ciclo abierto y nueva fecha de inicio no futura, sin reasignación (`CIC-013`, `CIC-014`, `CIC-017`).
- **Contexto temporal:** referencia temporal del sistema y duración provisional cuando aplique (`CIC-015`, `CIC-021`).
- **Borrador anticipado:** puede existir uno, sin ciclo asignado (`PLA-011`).

## Límites de atomicidad

- **Alta:** la creación del ciclo, la determinación del mes financiado, la derivación del fin del predecesor y la resolución del borrador anticipado —usarlo o empezar de cero— se ejecutan de forma atómica. Si cualquier validación falla o la apertura se cancela, no se crea el ciclo, no se altera el maestro y el borrador se conserva (`CIC-012`, `CIC-019`, `PLA-011`).
- **Edición:** la rectificación del inicio, la rederivación del fin del predecesor y la propagación de efectos aplicables se ejecutan de forma atómica. Cualquier validación fallida, alteración de movimientos o fecha futura provoca el rechazo íntegro; el mes financiado no cambia (`CIC-017`, `CIC-018`, `CIC-019`).

## Flujo del proceso

```mermaid
flowchart TD
  A([Inicio: Gestionar ciclos]) --> B{¿Tipo de operación?}

  B -- Alta de ciclo --> C1[Proponer fecha de inicio<br/>Cycles.CreateCycle · CIC-012]
  C1 --> C2[Validar fecha no futura, orden, mes automático y no reasignación<br/>Cycles.CreateCycle · CIC-012 · CIC-014 · CIC-018 · CIC-019]
  C2 --> C3{¿Alta válida?}
  C3 -- No --> E1[Rechazar sin efectos parciales<br/>CIC-019]
  E1 --> Z0([Operación rechazada])

  C3 -- Sí --> C4{¿Existe borrador anticipado?}
  C4 -- Sí --> C5[Ofrecer usarlo o empezar de cero<br/>Planning.ResolveAdvanceDraft · PLA-011]
  C4 -- No --> C6[Persistir ciclo, derivar fin y mes<br/>Cycles.CreateCycle · CIC-013 · CIC-014]
  C5 --> C6
  C6 --> V[Propagar efecto en Validación si aplica<br/>CIC-013]
  V --> Z2([Ciclo creado])

  B -- Editar ciclo abierto --> U1[Proponer nueva fecha de inicio<br/>Cycles.UpdateCycle · CIC-013 · CIC-017]
  U1 --> U2[Validar fecha no futura, vecinos y orden<br/>Cycles.UpdateCycle · CIC-017 · CIC-018 · CIC-019]
  U2 --> U3{¿Integridad válida?}
  U3 -- No --> E1
  U3 -- Sí --> U4[Comprobar asignación y ventana<br/>Cycles.UpdateCycle · Cycles.ResolveCycle · Cycles.ValidateModificationWindow · CIC-016 · CIC-017 · CIC-023]
  U4 --> U5{¿Sin alteración de movimientos?}
  U5 -- No --> E1
  U5 -- Sí --> U6[Persistir inicio y rederivar fin; mes inmutable<br/>Cycles.UpdateCycle · CIC-013 · CIC-014 · CIC-018]
  U6 --> V2[Propagar efecto en Validación si aplica<br/>CIC-017]
  V2 --> Z3([Ciclo actualizado])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class C1,C2,C5,C6,V,U1,U2,U4,U6,V2 activity;
  class B,C3,C4,U3,U5 decision;
  class A,Z0,Z2,Z3 terminal;
  class E1 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Proponer fecha de inicio (`C1`) | `Cycles.CreateCycle` | `CIC-012` |
| Validar fecha, orden, mes automático y no reasignación (`C2`) | `Cycles.CreateCycle` | `CIC-012`, `CIC-014`, `CIC-018`, `CIC-019` |
| Resolver borrador anticipado (`C4`, `C5`) | `Planning.ResolveAdvanceDraft` | `PLA-011` |
| Persistir ciclo, derivar fin y mes (`C6`) | `Cycles.CreateCycle` | `CIC-013`, `CIC-014` |
| Proponer nuevo inicio (`U1`) | `Cycles.UpdateCycle` | `CIC-013`, `CIC-017` |
| Validar fecha, vecinos y orden (`U2`) | `Cycles.UpdateCycle` | `CIC-017`, `CIC-018`, `CIC-019` |
| Comprobar asignación y ventana (`U4`) | `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow` | `CIC-016`, `CIC-017`, `CIC-023` |
| Persistir inicio y rederivar fin (`U6`) | `Cycles.UpdateCycle` | `CIC-013`, `CIC-014`, `CIC-018` |
| Propagar efecto en Validación (`V`, `V2`) | — | `CIC-013`, `CIC-017` |
| Rechazar sin efectos parciales (`E1`) | — | `CIC-019`, `PLA-011` |

## Ejemplo

Alta con inicio `2026-12-25` y día límite 10: como el día es posterior al 10, el ciclo financia `2027-01`. El fin del ciclo anterior pasa a `2026-12-24`. Si existe un borrador anticipado, el usuario elige usarlo o empezar de cero; si la operación falla, no se crea el ciclo y el borrador se conserva.

Rectificación del inicio del ciclo abierto de `2026-12-25` a `2026-12-26`: se valida que no sea futura, que no reasigne movimientos y que quede entre sus vecinos; el mes financiado sigue siendo `2027-01`.