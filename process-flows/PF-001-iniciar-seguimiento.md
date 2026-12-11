# PF-001 — Iniciar el seguimiento

**Dominios implicados:** Saldos, Ciclos, Planificación.
**Capacidades empleadas:** `Balances.Create`, `Cycles.CreateCycle`, `Cycles.ResolveCycle`, `Planning.DefinePartida`.
**Requisitos aplicables:** `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-013`, `CIC-012`..`CIC-014`, `CIC-016`, `CIC-018`, `CIC-019`, `CIC-023`, `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002`.

> **Alcance en unidad 1.5:** cubre la apertura de saldos iniciales, la creación del primer ciclo (frontera de inicio del seguimiento financiero) y la definición de las partidas iniciales del maestro D′. La presupuestación del ciclo y el borrador anticipado (`PLA-005`..`PLA-011`) quedan fuera de alcance en esta unidad (ola 4).

## Objetivo

Establecer la base operativa inicial del producto mediante la creación de los saldos ordinarios iniciales con su apertura, el alta confirmada del primer ciclo que fija la frontera del seguimiento financiero y la definición inicial de las partidas del maestro D′.

## Entradas y condiciones

- **Saldos iniciales:** nombre obligatorio, naturaleza (`Efectivo` o `Cartera de inversión`), estado inicial, indicadores booleanos independientes, `Finalidad` opcional (solo en `Efectivo`) y datos de apertura (`Saldo apertura` y `Fecha apertura` obligatoria si se informa saldo), excluyendo `Exterior` (`SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-013`).
- **Primer ciclo:** fecha de inicio civil manual no futura, día límite global vigente y confirmación explícita del usuario tras revisar las fechas y el mes financiado resultantes (`CIC-012`..`CIC-014`, `CIC-023`).
- **Partidas iniciales:** nombre obligatorio, comportamiento D′ (`Single`, `Padre` o `Hija`) y `Padre` activo cuando corresponda (`CLA-006`, `PLA-001`, `PLA-002`).

## Límites de atomicidad

- Cada operación de alta (`Balances.Create`, `Cycles.CreateCycle`, `Planning.DefinePartida`) es atómica en su propio dominio: ante datos inválidos, incompletos o fecha futura se rechaza esa operación íntegramente sin efectos parciales (`SAL-010`, `CIC-019`, `PLA-002`).
- Las tres etapas del arranque no forman una transacción única entre dominios: cancelar la confirmación del primer ciclo o pausar antes de definir partidas no deshace los saldos ya creados; el primer ciclo confirmado fija la frontera temporal del seguimiento financiero para la asignación de fechas (`Cycles.ResolveCycle`, `CIC-016`).

## Flujo del proceso

```mermaid
flowchart TD
  A([Inicio: Iniciar el seguimiento]) --> B1[Crear saldo inicial ordinario<br/>Balances.Create · SAL-001..004 · SAL-006]
  B1 --> B2{¿Datos y apertura válidos?}
  B2 -- No --> E1[Rechazar operación sin efectos parciales<br/>SAL-010 · SAL-013 · CIC-019 · PLA-002]
  E1 --> Z0([Operación rechazada])

  B2 -- Sí --> B3{¿Añadir otro saldo inicial?}
  B3 -- Sí --> B1
  B3 -- No --> C1[Proponer fecha de inicio del primer ciclo<br/>Cycles.CreateCycle · CIC-012]

  C1 --> C2[Validar fecha no futura y determinar mes financiado<br/>Cycles.CreateCycle · CIC-012 · CIC-014 · CIC-018 · CIC-019]
  C2 --> C3{¿Primer ciclo válido?}
  C3 -- No --> E1
  C3 -- Sí --> C4[Mostrar fecha de inicio, estado Abierto y mes financiado<br/>Cycles.CreateCycle · CIC-013 · CIC-014 · CIC-023]
  C4 --> C5{¿Confirmar primer ciclo?}
  C5 -- No --> Z1([Arranque pausado sin primer ciclo])
  C5 -- Sí --> C6[Persistir primer ciclo y fijar frontera de seguimiento<br/>Cycles.CreateCycle · Cycles.ResolveCycle · CIC-013 · CIC-016]

  C6 --> P1{¿Definir partidas iniciales ahora?}
  P1 -- No --> Z2([Seguimiento iniciado])
  P1 -- Sí --> P2[Definir partida inicial en modelo D′<br/>Planning.DefinePartida · CLA-006 · CLA-007 · PLA-001]
  P2 --> P3{¿Partida válida?}
  P3 -- No --> E1
  P3 -- Sí --> P4{¿Añadir otra partida?}
  P4 -- Sí --> P2
  P4 -- No --> Z2

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B1,C1,C2,C4,C6,P2 activity;
  class B2,B3,C3,C5,P1,P3,P4 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Crear saldo inicial ordinario (`B1`) | `Balances.Create` | `SAL-001`..`SAL-004`, `SAL-006`, `SAL-010`, `SAL-013` |
| Validar datos y apertura del saldo (`B2`) | `Balances.Create` | `SAL-006`, `SAL-010`, `SAL-013` |
| Decidir si se añaden más saldos (`B3`) | — | — |
| Proponer fecha de inicio del primer ciclo (`C1`) | `Cycles.CreateCycle` | `CIC-012` |
| Validar fecha no futura y determinar mes (`C2`) | `Cycles.CreateCycle` | `CIC-012`, `CIC-014`, `CIC-018`, `CIC-019` |
| Mostrar fecha de inicio, estado y mes (`C4`) | `Cycles.CreateCycle` | `CIC-013`, `CIC-014`, `CIC-023` |
| Confirmar o pausar el primer ciclo (`C5`) | — | `CIC-013`, `CIC-023` |
| Persistir primer ciclo y fijar frontera (`C6`) | `Cycles.CreateCycle`, `Cycles.ResolveCycle` | `CIC-013`, `CIC-016` |
| Decidir si se definen partidas iniciales (`P1`) | — | `CLA-006` |
| Definir partida inicial en modelo D′ (`P2`) | `Planning.DefinePartida` | `CLA-006`, `CLA-007`, `PLA-001`, `PLA-002` |
| Validar datos y comportamiento D′ (`P3`) | `Planning.DefinePartida` | `CLA-006`, `PLA-001`, `PLA-002` |
| Rechazar operación sin efectos parciales (`E1`) | — | `SAL-010`, `SAL-013`, `CIC-019`, `PLA-002` |

## Ejemplo

El usuario da de alta una cuenta corriente (`Efectivo`, `Liquidez = Sí`, saldo de apertura `1.200,00` EUR a fecha `2026-12-01`), crea y confirma el primer ciclo con inicio `2026-12-01` (mes financiado `2026-12`, estado `Abierto`, frontera inicial para `Cycles.ResolveCycle`) y registra dos partidas iniciales: una `Single` (*Alquiler*) y un par `Padre`/`Hija` (*Hogar* → *Suministros*).
