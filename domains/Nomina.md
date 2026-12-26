# Dominio: Nómina

**Estado:** Fase 2, alineado con el catálogo normativo vigente (`requirements/`).
**Requisitos cubiertos:** `NOM-001`..`NOM-009` (`9` requisitos vigentes).

## Propósito

Gestionar la estructura salarial y fiscal de las pagas (incluyendo guardias en pagas ordinarias y multiplicidad de pagas en el mismo mes y tipo), mantener la independencia entre mes salarial y ciclo bancario, gobernar la asociación bancaria 1:1 con `Ingreso`, resolver el neto de cada paga (histórico o desde ingreso activo), calcular sus derivados salariales y fiscales sin sobrescribir datos originales y consolidar el seguimiento fiscal anual.

## Entidades y conceptos del dominio

- **Paga:** registro salarial y fiscal con identidad estable, mes salarial, tipo (`Ordinaria` o `Bonus`) y atributos salariales/fiscales (`NOM-001`, `NOM-002`, `NOM-004`).
- **Asociación salarial 1:1:** vínculo único entre una paga y un `Ingreso` bancario compatible (`NOM-005`, `NOM-007`).
- **Neto resuelto:** importe neto según régimen histórico o desde `Ingreso` `Activo` asociado (`NOM-006`, `NOM-007`).
- **Derivados salariales y fiscales:** `Retención IRPF total`, `Deducciones no IRPF` y `Neto estructural` (`NOM-008`).
- **Seguimiento fiscal anual:** consolidación en vivo por año natural de magnitudes salariales y fiscales reales (`NOM-009`).

## Capacidades

> Resumen de capacidades del dominio seguido de su ficha homogénea. No duplica reglas, fórmulas ni excepciones normativas de `requirements/nomina.md`.

| ID | Capacidad | Intención | Requisitos |
| --- | --- | --- | --- |
| `Payroll.RegisterPayslip` | Registrar y mantener paga | Alta y mantenimiento de datos salariales y fiscales de una paga, conservando independencia temporal, guardias integradas y régimen histórico frente a nuevas pagas | `NOM-001`..`NOM-004`, `NOM-006`, `NOM-007` |
| `Payroll.LinkIncome` | Asociar paga con ingreso | Gestión del vínculo bancario 1:1 entre paga e `Ingreso` `Activo` con `Subtipo` compatible | `NOM-003`, `NOM-005`..`NOM-007` |
| `Payroll.NetAndDerived` | Resolver neto y derivados | Resolución del neto de cada paga y cálculo en vivo de derivados salariales y fiscales preservando ausencias | `NOM-001`, `NOM-004`, `NOM-006`..`NOM-008` |
| `Payroll.AnnualTaxSummary` | Consultar seguimiento fiscal anual | Agregación en vivo por año natural de magnitudes fiscales reales con calificación de cobertura | `NOM-001`, `NOM-002`, `NOM-006`..`NOM-009` |

### `Payroll.RegisterPayslip`

- **ID semántico estable y propósito:** `Payroll.RegisterPayslip` — Dar de alta y mantener una paga con su estructura salarial y fiscal según su régimen histórico o nuevo (`NOM-001`..`NOM-004`, `NOM-006`, `NOM-007`).
- **Entradas y resultado:** Recibe los datos salariales y fiscales de la paga (y el neto histórico cuando proceda); devuelve la paga con identidad estable o rechazo íntegro (`NOM-001`, `NOM-002`, `NOM-004`, `NOM-006`, `NOM-007`).
- **Validaciones locales:** Estructura salarial y fiscal (`NOM-001`), multiplicidad por mes y tipo (`NOM-002`), separación del mes salarial (`NOM-003`), indicador de guardia (`NOM-004`) y reglas de régimen histórico frente a paga nueva (`NOM-006`, `NOM-007`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `CIC-017`, `Cycles.ResolveCycle`) para distinguir régimen histórico frente a pagas nuevas (`NOM-003`, `NOM-006`, `NOM-007`).
- **Requisitos asociados:** `NOM-001`..`NOM-004`, `NOM-006`, `NOM-007`.

### `Payroll.LinkIncome`

- **ID semántico estable y propósito:** `Payroll.LinkIncome` — Establecer o verificar la asociación bancaria estrictamente 1:1 entre una paga y su `Ingreso` `Activo` compatible (`NOM-003`, `NOM-005`..`NOM-007`).
- **Entradas y resultado:** Recibe el identificador de la paga y el identificador del `Ingreso` candidato (o solicitud de consulta/desvinculación); devuelve la asociación validada o rechazo íntegro (`NOM-005`, `NOM-007`).
- **Validaciones locales:** Cardinalidad 1:1 —incluida la ausencia de asociación previa con otra paga (`NOM-005`)—, correspondencia entre tipo de paga y `Subtipo` requerido (`NOM-005`), alcance por régimen (`NOM-006`) e independencia del mes salarial (`NOM-003`).
- **Dependencias de otros dominios:** **Ingresos** (`ING`, `ING-001`) y **Movimientos** (`MOV`, `MOV-006`, `MOV-013`) para comprobar existencia, estado `Activo` y `Subtipo` elegible del `Ingreso` (`NOM-005`, `NOM-007`); **Ciclos** (`CIC`, `CIC-013`, `CIC-017`, `Cycles.ResolveCycle`) para frontera inicial y ciclo bancario del abono (`NOM-003`, `NOM-006`).
- **Requisitos asociados:** `NOM-003`, `NOM-005`..`NOM-007`.

### `Payroll.NetAndDerived`

- **ID semántico estable y propósito:** `Payroll.NetAndDerived` — Resolver el neto de una paga y calcular en vivo sus derivados salariales y fiscales sin sobrescribir datos originales (`NOM-001`, `NOM-004`, `NOM-006`..`NOM-008`).
- **Entradas y resultado:** Recibe el identificador de la paga (o conjunto de pagas); devuelve el neto resuelto y los derivados con calificación explícita ante ausencia (`NOM-006`..`NOM-008`, `CUE-010`).
- **Validaciones locales:** Aplicación del régimen de neto (`NOM-006`, `NOM-007`), preservación de datos originales (`NOM-001`, `NOM-004`, `NOM-008`) y tratamiento de ausencias (`NOM-008`, `CUE-010`).
- **Dependencias de otros dominios:** **Ciclos** (`CIC`, `CIC-013`, `Cycles.ResolveCycle`) para distinguir régimen histórico frente a paga nueva (`NOM-006`, `NOM-007`); **Ingresos** (`ING`, `ING-001`) y **Movimientos** (`MOV`, `MOV-013`) para el importe del `Ingreso` `Activo` asociado (`NOM-005`, `NOM-007`). *Invocada por:* **Planificación** (`PLA`, `PLA-011`) e **Informes** (`INF`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `NOM-001`, `NOM-004`, `NOM-006`..`NOM-008`.

### `Payroll.AnnualTaxSummary`

- **ID semántico estable y propósito:** `Payroll.AnnualTaxSummary` — Consolidar en vivo el seguimiento fiscal anual por año natural con magnitudes salariales y fiscales reales (`NOM-001`, `NOM-002`, `NOM-006`..`NOM-009`).
- **Entradas y resultado:** Recibe el año natural consultado; devuelve los acumulados reales del ejercicio junto con la calificación de cobertura aplicable (`NOM-009`, `CUE-010`, `INF-001`).
- **Validaciones locales:** Agrupación por año natural (`INF-005`), elegibilidad de pagas reales (`NOM-002`, `NOM-009`) y calificación de cobertura (`NOM-009`, `CUE-010`, `INF-001`).
- **Dependencias de otros dominios:** Ninguna directa. *Reutilización interna:* `Payroll.NetAndDerived` (`NOM-006`..`NOM-008`). *Invocada por:* **Informes** (`INF`, `INF-001`, `INF-005`, `INF-009`, `INF-013`).
- **Requisitos asociados:** `NOM-001`, `NOM-002`, `NOM-006`..`NOM-009`.

## Propiedad de cálculos

- **Neto resuelto de paga:** `Payroll.NetAndDerived` (`NOM-006`, `NOM-007`).
- **Retención IRPF total, deducciones no IRPF y neto estructural:** `Payroll.NetAndDerived` (`NOM-008`).
- **Seguimiento fiscal anual por año natural y su calificación `Parcial`:** `Payroll.AnnualTaxSummary` (`NOM-009`, `INF-005`).
- No calcula márgenes presupuestarios de planificación: **Planificación** (`PLA`, `PLA-011`).
- No gestiona el catálogo de subtipos ni el estado bancario de ingresos: **Movimientos** (`MOV`, `MOV-006`, `MOV-013`) e **Ingresos** (`ING`, `ING-001`).

## Relaciones con otros dominios

- **Ciclos (`CIC`):** frontera inicial del seguimiento financiero para distinguir régimen histórico frente a pagas nuevas (`CIC-013`, `NOM-006`, `NOM-007`) y asignación independiente del ciclo bancario del abono (`CIC-017`, `Cycles.ResolveCycle`, `NOM-003`).
- **Movimientos (`MOV`) e Ingresos (`ING`):** estado `Activo`, `Subtipo` compatible (`Nómina`/`Bonus`), importe bancario y validación de correcciones compatibles sobre ingresos asociados 1:1 (`MOV-006`, `MOV-009`, `MOV-013`, `ING-001`, `NOM-005`, `NOM-007`).
- **Planificación (`PLA`):** consume el neto resuelto de pagas ordinarias elegibles para el cálculo del margen base (`PLA-011`, `NOM-006`, `NOM-007`).
- **Informes (`INF`):** consume magnitudes salariales y el seguimiento fiscal anual como excepción explícita de año natural (`INF-001`, `INF-005`, `INF-009`, `INF-013`, `NOM-008`, `NOM-009`).

## Invariantes (por referencia)

- Estructura salarial y fiscal, multiplicidad en mes/tipo y guardias integradas: `NOM-001`, `NOM-002`, `NOM-004`.
- Separación entre mes salarial y ciclo bancario: `NOM-003`, `CIC-017`.
- Asociación bancaria 1:1 y compatibilidad con `Subtipo` de `Ingreso`: `NOM-005`, `MOV-006`, `ING-001`.
- Neto histórico frente a neto desde `Ingreso` `Activo` sin campo ni conciliación documental: `NOM-006`, `NOM-007`, `CIC-013`, `MOV-013`.
- Derivados salariales y fiscales, seguimiento fiscal anual y declaración explícita de ausencias: `NOM-008`, `NOM-009`, `CUE-010`, `INF-001`, `INF-005`.
