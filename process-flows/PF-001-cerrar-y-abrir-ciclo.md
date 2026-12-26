# PF-001 — Cerrar y abrir ciclo

> **Estado:** renumerado desde el antiguo PF-002; pendiente de actualización completa de contenido tras validar el piloto PF-002.

**Dominios implicados:** Ciclos (propietario); Cuentas (`CUE-004`, `CUE-006`); Planificación (`PLA-008`, `PLA-013`).
**Capacidades empleadas:** `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Accounts.GetPosition`, `Planning.ResolveAdvanceDraft`.
**Requisitos aplicables:** `CIC-001`..`CIC-007`, `CIC-013`..`CIC-015`, `CIC-017`..`CIC-022`, `CUE-004`, `CUE-006`, `PLA-008`, `PLA-013`.

## Objetivo

Cerrar y validar el ciclo actual, abrir el siguiente, mostrar el resultado antes de confirmar y resolver el borrador anticipado de planificación en una operación indivisible (`CIC-014`, `PLA-013`). No existe rama de rectificación de inicio (`CIC-018`).

## Entradas

- **Solicitud de cierre:** ciclo abierto actual y referencia temporal del sistema (`CIC-001`, `CIC-014`, `CIC-020`).
- **Comprobación bancaria (opcional):** importes bancarios reales de las cuentas configuradas para comprobación (`CIC-005`, `CUE-004`, `CUE-006`).
- **Fecha de inicio del siguiente ciclo:** propuesta por defecto con la fecha del sistema o fecha anterior con intervalo limpio (`CIC-014`, `CIC-017`, `CIC-020`).
- **Resolución del borrador anticipado (si existe):** usar o descartar conforme a `PLA-013`.
- **Confirmación definitiva:** aceptación expresa tras revisar el resultado (`CIC-014`).

## Límites de atomicidad

- **Indivisibilidad total:** cierre del ciclo actual con derivación de su fin, registro de su validación definitiva sobre el periodo realmente cerrado, apertura del siguiente ciclo y resolución del borrador anticipado (si existe) en una única operación atómica (`CIC-001`, `CIC-007`, `CIC-014`, `CIC-019`, `PLA-013`).
- **Cancelación o fallo:** ante bloqueo, rechazo, cancelación o fallo no se persisten cambios en el ciclo actual, no se crea el siguiente y el borrador anticipado permanece intacto (`CIC-006`, `CIC-014`, `CIC-019`, `PLA-013`).
- **Comprobación bancaria:** sin persistencia de importes ni efectos sobre cuentas (`CIC-005`).
- **Validación sobre el periodo resultante:** la validación que se registra corresponde al periodo realmente cerrado —desde el inicio del ciclo hasta el día anterior al nuevo inicio— (`CIC-003`, `CIC-014`). Si la fecha de inicio elegida produce un fin derivado distinto del corte ya comprobado, se revisan antes de confirmar las comprobaciones bancarias afectadas sobre el nuevo corte; con la fecha por defecto no cambia el corte y no hay re-chequeo (`CIC-005`, `CIC-014`).

## Flujo del proceso

```mermaid
flowchart TD
  A([Inicio: Cerrar y abrir ciclo]) --> B[Revisión previa de solo lectura y validación<br/>Cycles.ValidateCycle · CIC-002..004 · CIC-021 · PLA-008]
  B --> B1{¿Incidencias bloqueantes?}
  B1 -- Sí --> E1[Impedir continuación<br/>CIC-003 · CIC-019]
  E1 --> Z0([Operación bloqueada sin cambios])

  B1 -- No --> C1[Comprobación bancaria opcional<br/>Cycles.ValidateCycle · Accounts.GetPosition · CIC-005 · CUE-004 · CUE-006]
  C1 --> D1[Proponer y validar inicio del siguiente ciclo<br/>Cycles.CloseAndOpen · Cycles.ResolveCycle · CIC-014 · CIC-015 · CIC-017..020]
  D1 --> D2{¿Fecha válida e intervalo limpio?}
  D2 -- No --> E2[Rechazar fecha propuesta<br/>CIC-014 · CIC-015 · CIC-019]
  E2 --> Z0

  D2 -- Sí --> D3{¿Fin derivado distinto del corte ya comprobado?}
  D3 -- Sí --> D4[Revisar comprobaciones bancarias afectadas sobre el nuevo corte<br/>Cycles.ValidateCycle · Accounts.GetPosition · CIC-005 · CIC-014 · CUE-006]
  D4 --> F1[Advertir nueva ventana de modificación<br/>Cycles.ValidateModificationWindow · CIC-014 · CIC-022]
  D3 -- No --> F1
  F1 --> F2{¿Existe borrador anticipado?}
  F2 -- Sí --> F3[Seleccionar resolución del borrador<br/>Planning.ResolveAdvanceDraft · PLA-013]
  F2 -- No --> G1[Mostrar resultado antes de confirmar<br/>periodo cerrado (inicio..fin derivado), nueva fecha y advertencias<br/>Cycles.CloseAndOpen · CIC-003 · CIC-004 · CIC-005 · CIC-014 · CIC-015 · CIC-022]
  F3 --> G1

  G1 --> H1{¿Confirmación definitiva?}
  H1 -- No --> Z1([Cancelado sin cambios])
  H1 -- Sí --> H2[Cerrar periodo, registrar su validación definitiva, abrir siguiente y resolver borrador<br/>Cycles.CloseAndOpen · Cycles.ValidateCycle · Planning.ResolveAdvanceDraft · CIC-001 · CIC-003 · CIC-006 · CIC-007 · CIC-013 · CIC-014 · PLA-013]
  H2 -- Fallo --> E3[Revertir sin efectos parciales<br/>CIC-014 · CIC-019 · PLA-013]
  E3 --> Z1
  H2 --> Z2([Ciclo cerrado, validado y siguiente abierto])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C1,D1,D4,F1,F3,G1,H2 activity;
  class B1,D2,D3,F2,H1 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2,E3 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar cierre del ciclo actual (`A`) | `Cycles.CloseAndOpen` | `CIC-001`, `CIC-014`, `CIC-020` |
| Revisión previa de solo lectura y comprobaciones de validación (`B`) | `Cycles.ValidateCycle` | `CIC-002`..`CIC-004`, `CIC-021`, `PLA-008` |
| Evaluar incidencias bloqueantes (`B1`, `E1`) | `Cycles.ValidateCycle` | `CIC-003`, `CIC-019` |
| Comprobación bancaria opcional de cuentas configuradas (`C1`) | `Cycles.ValidateCycle`, `Accounts.GetPosition` | `CIC-005`, `CUE-004`, `CUE-006` |
| Proponer y validar fecha de inicio del siguiente ciclo (`D1`) | `Cycles.CloseAndOpen`, `Cycles.ResolveCycle` | `CIC-014`, `CIC-015`, `CIC-017`..`CIC-020` |
| Validar fecha e intervalo limpio (`D2`, `E2`) | `Cycles.CloseAndOpen`, `Cycles.ResolveCycle` | `CIC-014`, `CIC-015`, `CIC-019` |
| Revisar comprobaciones bancarias afectadas si el fin derivado difiere del corte ya comprobado (`D3`, `D4`) | `Cycles.ValidateCycle`, `Accounts.GetPosition` | `CIC-005`, `CIC-014`, `CUE-006` |
| Advertir nueva ventana de modificación (`F1`) | `Cycles.ValidateModificationWindow` | `CIC-014`, `CIC-022` |
| Seleccionar resolución del borrador anticipado (`F2`, `F3`) | `Planning.ResolveAdvanceDraft` | `PLA-013` |
| Mostrar resultado antes de confirmar (`G1`) | `Cycles.CloseAndOpen` | `CIC-004`, `CIC-005`, `CIC-014`, `CIC-015`, `CIC-022` |
| Confirmar o cancelar (`H1`) | — | `CIC-014` |
| Ejecutar cierre, registro de validación, apertura y resolución del borrador (`H2`) | `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Planning.ResolveAdvanceDraft` | `CIC-001`, `CIC-006`, `CIC-007`, `CIC-013`, `CIC-014`, `PLA-013` |
| Revertir sin efectos parciales ante fallo (`E3`) | — | `CIC-014`, `CIC-019`, `PLA-013` |

## Ejemplo

El usuario solicita cerrar el ciclo actual, supera la revisión previa y realiza de forma opcional la comprobación bancaria de las cuentas configuradas. Acepta la fecha propuesta (hoy o una anterior con intervalo limpio), revisa la advertencia de la nueva ventana de modificación, elige cómo resolver el borrador anticipado si existe y comprueba el resultado final (fechas, periodo cerrado y advertencias). Al confirmar definitivamente se ejecutan conjuntamente el cierre, el registro de validación, la apertura del nuevo ciclo y la resolución del borrador; ante cancelación o fallo no se persiste ningún cambio.
