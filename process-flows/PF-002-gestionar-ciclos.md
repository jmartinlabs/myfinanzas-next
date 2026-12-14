# PF-002 — Gestionar ciclos

**Dominios implicados:** Ciclos (propietario); Planificación (`PLA-011`); Validación (efectos, ola 5).
**Capacidades empleadas:** `Cycles.CreateCycle`, `Cycles.UpdateCycle`, `Cycles.ResolveCycle`, `Cycles.CycleTimeline`, `Planning.ResolveAdvanceDraft`.
**Requisitos aplicables:** `CIC-008`, `CIC-012`..`CIC-019`, `CIC-021`, `CIC-023`, `PLA-011`.

## Objetivo

Crear un ciclo o rectificar su inicio, mostrar el resultado antes de persistir y resolver el borrador anticipado si existe.

## Entradas

- **Alta:** fecha de inicio y confirmación (`CIC-012`..`CIC-014`).
- **Edición:** ciclo y nueva fecha de inicio (`CIC-017`).
- **Contexto temporal:** referencia del sistema (`CIC-021`).
- **Borrador anticipado:** `PLA-011`.

## Límites de atomicidad

- **Alta:** creación del ciclo y resolución del borrador en una sola operación (`CIC-012`..`CIC-014`, `CIC-019`, `PLA-011`).
- **Edición:** rectificación y rederivación del fin en una sola operación (`CIC-017`..`CIC-019`).

## Flujo del proceso

```mermaid
flowchart TD
  A([Inicio: Gestionar ciclos]) --> B{¿Tipo de operación?}

  B -- Alta --> C1[Proponer inicio<br/>Cycles.CreateCycle · CIC-012]
  C1 --> C2[Validar alta<br/>Cycles.CreateCycle · CIC-012..014 · CIC-018 · CIC-019]
  C2 --> C3{¿Alta válida?}
  C3 -- No --> E1[Rechazar<br/>CIC-019]
  E1 --> Z0([Operación rechazada])

  C3 -- Sí --> C4[Mostrar resultado<br/>CIC-013 · CIC-014 · CIC-023]
  C4 --> C5{¿Confirmar alta?}
  C5 -- No --> Z1([Cancelado sin cambios])
  C5 -- Sí --> C6{¿Borrador anticipado?}
  C6 -- Sí --> C7[Resolver borrador<br/>Planning.ResolveAdvanceDraft · PLA-011]
  C6 -- No --> C8[Persistir ciclo<br/>Cycles.CreateCycle · CIC-013 · CIC-014]
  C7 --> C8
  C7 -- Fallo --> E2[Fallo de resolución<br/>PLA-011]
  E2 --> Z1
  C8 --> V[Propagar efecto a Validación<br/>CIC-013]
  V --> Z2([Ciclo creado])

  B -- Edición --> U1[Proponer inicio<br/>Cycles.UpdateCycle · CIC-017]
  U1 --> U2[Validar edición<br/>Cycles.UpdateCycle · CIC-017..019]
  U2 --> U3{¿Edición válida?}
  U3 -- No --> E1
  U3 -- Sí --> U4[Comprobar condiciones de rectificación<br/>Cycles.UpdateCycle · Cycles.ResolveCycle · CIC-016 · CIC-017]
  U4 --> U5{¿Rectificación permitida?}
  U5 -- No --> E1
  U5 -- Sí --> U6{¿Afecta a ciclo validado?}
  U6 -- No --> U8{¿Confirmar edición?}
  U6 -- Sí --> U7[Advertir<br/>CIC-008]
  U7 --> U8
  U8 -- No --> Z4([Cancelado sin cambios])
  U8 -- Sí --> U9[Persistir cambio<br/>Cycles.UpdateCycle · CIC-013 · CIC-014 · CIC-018]
  U9 --> V2[Propagar efecto a Validación<br/>CIC-017]
  V2 --> Z3([Ciclo actualizado])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class C1,C2,C4,C7,C8,V,U1,U2,U4,U7,U9,V2 activity;
  class B,C3,C5,C6,U3,U5,U6,U8 decision;
  class A,Z0,Z1,Z2,Z3,Z4 terminal;
  class E1,E2 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Proponer inicio de alta (`C1`) | `Cycles.CreateCycle` | `CIC-012` |
| Validar alta (`C2`) | `Cycles.CreateCycle` | `CIC-012`..`CIC-014`, `CIC-018`, `CIC-019` |
| Mostrar resultado del alta (`C4`) | `Cycles.CreateCycle` | `CIC-013`, `CIC-014`, `CIC-023` |
| Confirmar o cancelar el alta (`C5`) | — | `CIC-013` |
| Resolver borrador (`C6`, `C7`) | `Planning.ResolveAdvanceDraft` | `PLA-011` |
| Fallo de resolución del borrador (`E2`) | — | `PLA-011` |
| Persistir ciclo (`C8`) | `Cycles.CreateCycle` | `CIC-013`, `CIC-014` |
| Proponer inicio de edición (`U1`) | `Cycles.UpdateCycle` | `CIC-017` |
| Validar edición (`U2`) | `Cycles.UpdateCycle` | `CIC-017`..`CIC-019` |
| Comprobar condiciones de rectificación (`U4`) | `Cycles.UpdateCycle`, `Cycles.ResolveCycle` | `CIC-016`, `CIC-017` |
| ¿Afecta a ciclo validado? (`U6`) | — | `CIC-008` |
| Advertir (`U7`) | — | `CIC-008` |
| Confirmar o cancelar la edición (`U8`) | — | `CIC-013` |
| Persistir cambio (`U9`) | `Cycles.UpdateCycle` | `CIC-013`, `CIC-014`, `CIC-018` |
| Propagar efecto a Validación (`V`, `V2`) | — | `CIC-013`, `CIC-017` |
| Rechazar (`E1`) | — | `CIC-019`, `PLA-011` |

## Ejemplo

Alta: el usuario propone el inicio, revisa el resultado, confirma y, si existe, resuelve el borrador. Edición: propone un nuevo inicio, revisa el resultado y confirma. Un fallo de resolución o una cancelación no persiste el cambio.