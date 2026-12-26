# PF-001 — Cerrar y abrir ciclo

**Dominios implicados:** `CIC` (propietario); `CUE`, `MOV`, `INV`, `DEU`, `PLA`.
**Capacidades empleadas:** `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Cycles.ResolveCycle`, `Cycles.ValidateModificationWindow`, `Accounts.GetAccount`, `Accounts.GetPosition`, `Movements.Query`, `Investments.AssetValuationAtDate`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Planning.GetCyclePlan`, `Planning.ResolveAdvanceDraft`.
**Requisitos aplicables:** `CIC-001`..`007`, `CIC-013`..`015`, `CIC-017`..`022`, `CUE-004`..`006`, `MOV-013`, `MOV-016`, `MOV-017`, `INV-003`, `DEU-002`, `DEU-003`, `DEU-009`, `PLA-008`, `PLA-009`, `PLA-013`.

## Objetivo

Ejecutar el cierre con validación operativa obligatoria del ciclo `Abierto` actual y la apertura conjunta del siguiente ciclo en una única operación indivisible (`CIC-001`, `CIC-013`, `CIC-014`):

- **Validación previa en solo lectura y comprobación bancaria de cuentas configuradas:** revisa la coherencia financiera, las advertencias de planificación (`PLA-008`, `PLA-009`), la determinación independiente de ciclo sin hechos (`CIC-021`) y solicita introducir los importes bancarios reales de las cuentas `Efectivo` configuradas con `Comprobar al validar ciclo = Sí` para contrastarlos con los saldos calculados (`CIC-005`, `CUE-004`, `CUE-006`); las diferencias y las comprobaciones incompletas generan una advertencia no bloqueante que permite cancelar o continuar expresamente (`CIC-002`, `CIC-004`, `CIC-005`).
- **Determinación de fecha limpia y advertencias de transición:** propone la fecha civil de inicio del siguiente ciclo (por defecto la fecha del sistema, `CIC-020`), comprueba en solo lectura la limpieza del intervalo afectado (`MOV`, `INV`, `CUE`, `DEU`, `PLA`), recomprueba saldos bancarios si el fin derivado cambia el corte (`CIC-005`, `CIC-014`), advierte sobre la nueva ventana de modificación (`CIC-022`) y sobre las obligaciones `DEU · Interna` pendientes con caducidad al cierre (`DEU-002`, `DEU-009`).
- **Resolución del borrador anticipado y cierre atómico:** si existe un borrador anticipado de planificación gestionado previamente en `PF-015` (`PLA-013`), recoge la elección de uso o descarte y completa en un único paso indivisible el cierre del periodo resultante, el registro de su validación definitiva con historial inmutable, la apertura del nuevo ciclo, la resolución del borrador anticipado y la transición derivada de caducidades internas al cierre efectivo (`CIC-007`, `CIC-014`, `DEU-009`, `PLA-013`).

No existe rama de rectificación de la fecha de inicio (`CIC-018`). La validación independiente de ciclos cerrados migrados y la revalidación con motivo obligatorio permanecen en `PF-014`; la gestión previa del borrador anticipado sin ciclo permanece en `PF-015`; la planificación ordinaria del nuevo ciclo ya abierto corresponde a `PF-010`.

## Entradas

- **Solicitud de cierre:** identificación del ciclo `Abierto` actual y referencia temporal del sistema (`CIC-001`, `CIC-014`, `CIC-020`).
- **Comprobación bancaria de cuentas configuradas:** importes bancarios reales solicitados al usuario para contrastar las cuentas `Efectivo` con `Comprobar al validar ciclo = Sí` al corte aplicable (`CIC-005`, `CUE-004`, `CUE-006`); dejar una comprobación incompleta o con diferencias genera advertencia no bloqueante (`CIC-002`, `CIC-004`, `CIC-005`).
- **Fecha de inicio del siguiente ciclo:** propuesta por defecto con la fecha civil del sistema o una fecha anterior estrictamente posterior al inicio del ciclo que se cierra, siempre con intervalo limpio (`CIC-014`, `CIC-017`, `CIC-018`, `CIC-020`).
- **Resolución del borrador anticipado (si existe):** elección explícita entre usar el borrador (trasladándolo al nuevo ciclo en `Borrador`) o empezar de cero descartándolo (`PLA-013`).
- **Confirmación definitiva:** aceptación expresa del revisor autorizado tras revisar el resumen final con periodo cerrado, nuevo ciclo y todas las advertencias aplicables (`CIC-001`, `CIC-006`, `CIC-014`).

## Límites de atomicidad

- **Separación estricta entre comprobaciones previas (solo lectura) y ejecución atómica única:**
  - Todas las comprobaciones previas —revisión de validación (`B`), contraste bancario (`C`, `D3`), verificación de intervalo limpio en `MOV`, `INV`, `CUE`, `DEU` y `PLA` (`D`), evaluación de nueva ventana y consulta de `DEU · Interna` pendientes con caducidad al cierre (`F`), y selección de resolución del borrador anticipado (`F2`)— se ejecutan estrictamente en **solo lectura y sin modificar datos**.
  - Los importes bancarios introducidos en la comprobación manual **no se persisten**, no generan ajustes automáticos y nunca alteran los saldos calculados (`CIC-005`).
  - Toda persistencia y efecto derivado se concentra en un **único paso final (`H2`)** ejecutado tras la confirmación definitiva: cerrar el ciclo actual derivando su fin (sin persistir fotografías de cifras ni alterar identidad o `Mes financiado`), registrar su validación definitiva y entrada inmutable en el historial sobre el periodo realmente cerrado, abrir el siguiente ciclo en estado inicial, bloquear definitivamente en solo lectura cualquier planificación que hubiera permanecido en `Borrador` en el ciclo cerrado, resolver el borrador anticipado (si existía) y activar el paso derivado a `Caducado` de las obligaciones `DEU · Interna` configuradas «Al cierre del ciclo asociado» con saldo pendiente positivo (`CIC-001`, `CIC-006`, `CIC-007`, `CIC-013`..`015`, `CIC-018`, `DEU-002`, `DEU-009`, `PLA-008`, `PLA-013`).
- **Rechazo íntegro y cancelación sin efectos parciales:** ante incidencias bloqueantes, fallo en cualquier fuente consultada al declarar ausencia de hechos, fecha propuesta inválida o con intervalo no limpio, cancelación del revisor o fallo en la transacción final, el ciclo actual permanece `Abierto` y `Sin validar`, no se crea el ciclo siguiente, el borrador anticipado se conserva intacto y ningún `DEU · Interna` pasa a `Caducado` (`CIC-006`, `CIC-014`, `CIC-019`, `CIC-021`, `PLA-013`).
- **Comprobación y recomprobación sobre el mismo corte:** la validación definitiva corresponde al periodo realmente cerrado (`[Inicio, Fin derivado]`). Al iniciar la validación se solicita contrastar todas las cuentas `Efectivo` con `Comprobar al validar ciclo = Sí` al corte inicial (`día anterior a la fecha civil del sistema`), y cualquier diferencia o comprobación incompleta se presenta como advertencia no bloqueante que permite cancelar o continuar expresamente (`CIC-002`, `CIC-004`, `CIC-005`). Si la fecha de inicio elegida genera un fin derivado distinto del corte inicialmente comprobado, se solicita recomprobar antes de confirmar las cuentas bancarias afectadas sobre el nuevo corte (con idéntica advertencia no bloqueante ante diferencias o comprobación incompleta); con la fecha propuesta por defecto coincide el corte y no existe recomprobación (`CIC-003`, `CIC-005`, `CIC-014`).
- **Ausencia de efectos ajenos:** la caducidad derivada al cierre efectivo no bloquea el cierre, no extingue el importe pendiente, no crea movimientos compensatorios y no marca ciclos validados (`CIC-003`, `CIC-014`, `DEU-009`). La fecha de última actividad (`MOV-016`) nunca sustituye a la fecha civil del sistema ni completa el fin del ciclo abierto (`CIC-014`, `CIC-020`).

## Flujo del proceso

```mermaid
flowchart TD
  A(["Inicio: Cerrar y abrir ciclo"]) --> B["Ejecutar revisión previa de solo lectura y diagnóstico de validación"]
  B --> B1{"¿Existen incidencias bloqueantes?"}
  B1 -- "Sí" --> E1["Impedir continuación sin cambios"]
  E1 --> Z0(["Operación bloqueada sin cambios"])

  B1 -- "No" --> C["Solicitar comprobación bancaria de cuentas<br/>configuradas al corte inicial"]
  C --> C1{"¿Diferencias o comprobación<br/>incompleta?"}
  C1 -- "Sí" --> C2{"¿Continuar expresamente<br/>con la advertencia?"}
  C2 -- "No" --> Z1(["Cancelado sin cambios"])
  C2 -- "Sí" --> D["Proponer inicio del siguiente ciclo y verificar mes financiado e intervalo limpio"]
  C1 -- "No" --> D

  D --> D1{"¿Fecha, mes financiado e intervalo válidos?"}
  D1 -- "No" --> E2["Rechazar fecha propuesta sin cambios"]
  E2 --> Z0

  D1 -- "Sí" --> D2{"¿Fin derivado distinto del corte ya comprobado?"}
  D2 -- "Sí" --> D3["Solicitar recomprobación bancaria de cuentas<br/>afectadas al nuevo corte"]
  D3 --> D4{"¿Diferencias o recomprobación<br/>incompleta?"}
  D4 -- "Sí" --> D5{"¿Continuar expresamente<br/>con la advertencia?"}
  D5 -- "No" --> Z1
  D5 -- "Sí" --> F["Evaluar nueva ventana y consultar caducidades internas al cierre"]
  D4 -- "No" --> F
  D2 -- "No" --> F

  F --> F1{"¿Existe borrador anticipado?"}
  F1 -- "Sí" --> F2["Seleccionar resolución del borrador anticipado"]
  F2 --> G["Mostrar resumen final de periodo cerrado, nuevo ciclo y advertencias"]
  F1 -- "No" --> G

  G --> H1{"¿Confirmación definitiva del revisor?"}
  H1 -- "No" --> Z1
  H1 -- "Sí" --> H2["Ejecutar cierre, validación definitiva, apertura y resolución del borrador en un paso atómico"]
  H2 -- "Fallo" --> E3["Revertir íntegramente sin efectos parciales"]
  E3 --> Z1
  H2 -- "Éxito" --> Z2(["Ciclo cerrado, validado y siguiente abierto"])

  classDef activity fill:#EAF4D4,stroke:#8DBB2E,color:#2B2B2B;
  classDef decision fill:#DCECB3,stroke:#8DBB2E,color:#2B2B2B;
  classDef terminal fill:#8DBB2E,stroke:#8DBB2E,color:#FFFFFF;
  classDef result fill:#CBEA7B,stroke:#8DBB2E,color:#2B2B2B;
  class B,C,D,D3,F,F2,G,H2 activity;
  class B1,C1,C2,D1,D2,D4,D5,F1,H1 decision;
  class A,Z0,Z1,Z2 terminal;
  class E1,E2,E3 result;
```

## Actividades, decisiones y errores

| Elemento | Capacidades | Requisitos |
| --- | --- | --- |
| Solicitar cierre del ciclo `Abierto` actual (`A`) | `Cycles.CloseAndOpen`, `Cycles.ResolveCycle` | `CIC-001`, `CIC-006`, `CIC-014`, `CIC-020` |
| Ejecutar revisión previa de solo lectura: coherencia financiera, determinación independiente de ciclo sin hechos (incluidas compras de terceros y fallo de fuentes), ausencias no esenciales y advertencia por planificación ausente o en `Borrador` (`B`) | `Cycles.ValidateCycle`, `Movements.Query`, `Planning.GetCyclePlan` | `CIC-002`..`004`, `CIC-006`, `CIC-021`, `MOV-013`, `MOV-017`, `PLA-008`, `PLA-009` |
| Evaluar incidencias bloqueantes o error de determinación de estado e impedir continuación (`B1`, `E1`) | `Cycles.ValidateCycle` | `CIC-003`, `CIC-006`, `CIC-019`, `CIC-021` |
| Solicitar la comprobación bancaria manual al corte inicial sobre las cuentas `Efectivo` con `Comprobar al validar ciclo = Sí`, contrastando importes reales con saldos calculados sin persistir importes ni alterar saldos (`C`) | `Cycles.ValidateCycle`, `Accounts.GetAccount`, `Accounts.GetPosition` | `CIC-002`, `CIC-004`, `CIC-005`, `CIC-020`, `CUE-004`, `CUE-006` |
| Presentar advertencia no bloqueante ante diferencias detectadas o comprobación incompleta, permitiendo cancelar o continuar expresamente (`C1`, `C2`) | `Cycles.ValidateCycle` | `CIC-002`, `CIC-004`, `CIC-005` |
| Proponer inicio del siguiente ciclo (por defecto fecha civil del sistema), comprobar unicidad/orden de `Mes financiado`, inmutabilidad de inicio y limpieza del intervalo en solo lectura en `MOV` (hechos `Activo`, compras de terceros y `Pendiente`, sin usar última actividad), `INV` (valoraciones fechadas), `CUE` (aperturas), `DEU` (fechas de inicio/apertura de obligaciones) y `PLA` (hechos y planificación vinculados al ciclo que se cierra) (`D`) | `Cycles.CloseAndOpen`, `Cycles.ResolveCycle`, `Movements.Query`, `Investments.AssetValuationAtDate`, `Accounts.GetAccount`, `Debts.GetObligation`, `Debts.PositionsAtDate`, `Planning.GetCyclePlan` | `CIC-013`..`015`, `CIC-017`..`020`, `CUE-005`, `CUE-006`, `MOV-013`, `MOV-016`, `MOV-017`, `INV-003`, `DEU-003`, `PLA-008`, `PLA-009` |
| Validar fecha, `Mes financiado` e intervalo limpio; rechazar íntegramente si incumple (`D1`, `E2`, `Z0`) | `Cycles.CloseAndOpen`, `Cycles.ResolveCycle` | `CIC-014`, `CIC-015`, `CIC-018`, `CIC-019` |
| Solicitar recomprobación en solo lectura de los saldos bancarios afectados únicamente si el fin derivado difiere del corte ya comprobado (`D2`, `D3`) | `Cycles.ValidateCycle`, `Accounts.GetAccount`, `Accounts.GetPosition` | `CIC-005`, `CIC-014`, `CUE-004`, `CUE-006` |
| Presentar advertencia no bloqueante ante diferencias o recomprobación incompleta en el nuevo corte, permitiendo cancelar o continuar expresamente (`D4`, `D5`) | `Cycles.ValidateCycle` | `CIC-002`, `CIC-004`, `CIC-005`, `CIC-014` |
| Evaluar advertencia de nueva ventana de modificación y consultar en solo lectura obligaciones `DEU · Interna` pendientes con caducidad al cierre del ciclo asociado (`F`) | `Cycles.ValidateModificationWindow`, `Debts.GetObligation`, `Debts.PositionsAtDate` | `CIC-014`, `CIC-022`, `DEU-002`, `DEU-009` |
| Detectar existencia de borrador anticipado y seleccionar su resolución (usar o descartar) sin mutar todavía (`F1`, `F2`) | `Planning.ResolveAdvanceDraft` *(solo selección previa, sin mutar)* | `CIC-014`, `PLA-013` |
| Mostrar resumen final antes de confirmar: periodo realmente cerrado, fin derivado, fecha de inicio y `Mes financiado` del nuevo ciclo y advertencias no bloqueantes (`G`) | `Cycles.CloseAndOpen` | `CIC-003`..`005`, `CIC-014`, `CIC-015`, `CIC-022`, `DEU-002`, `DEU-009`, `PLA-008`, `PLA-013` |
| Confirmar o cancelar (`H1`) | — | `CIC-001`, `CIC-006`, `CIC-014` |
| Ejecutar operación atómica única: cerrar ciclo derivando fin, registrar validación definitiva (`Cerrado`/`Validado`) e historial inmutable, bloquear en solo lectura planificación `Borrador` del ciclo cerrado, abrir nuevo ciclo (`Abierto`/`Sin validar`), resolver borrador anticipado y activar caducidad derivada de `DEU · Interna` elegibles (`H2`, `Z2`) | `Cycles.CloseAndOpen`, `Cycles.ValidateCycle`, `Planning.ResolveAdvanceDraft` | `CIC-001`, `CIC-003`, `CIC-006`, `CIC-007`, `CIC-013`..`015`, `CIC-018`, `DEU-002`, `DEU-009`, `PLA-008`, `PLA-013` |
| Revertir sin efectos parciales ante fallo o cancelación (`E3`, `Z1`) | — | `CIC-014`, `CIC-019`, `PLA-013` |

## Ejemplo

1. **Cierre con fecha propuesta por defecto y planificación en `Borrador`:** el usuario solicita cerrar el ciclo `Abierto` iniciado el `2026-03-01` el día `2026-04-01`. En `B`, la revisión previa confirma ausencia de incidencias bloqueantes, pero advierte de forma no bloqueante que la planificación sigue en `Borrador` (`PLA-008`) —quedará bloqueada definitivamente en solo lectura al cerrar—. En `C`, el sistema solicita contrastar las cuentas `Efectivo` con `Comprobar al validar ciclo = Sí` al corte inicial `2026-03-31` (`1.250,00 EUR` calculados); al coincidir sin omisiones (`C1` → `D`), no emite advertencia bancaria. En `D`, mantiene la fecha propuesta por defecto (`2026-04-01`, `Mes financiado` `2026-04`), por lo que el fin derivado (`2026-03-31`) coincide con el corte comprobado y no se requiere recomprobación (`D2` → `F`). En `F`, se advierte la nueva fecha de corte de ventana (`CIC-022`) y se informa de un `DEU · Interna` de `40,00 EUR` configurado «Al cierre del ciclo asociado». Tras elegir descartar el borrador anticipado existente (`F2`) y confirmar en `H1`, `H2` ejecuta atómicamente el cierre y validación definitiva (`2026-03-01`..`2026-03-31`), la apertura del nuevo ciclo (`2026-04-01`), la eliminación del borrador anticipado y la transición derivada del préstamo interno a `Caducado` (manteniendo sus `40,00 EUR` pendientes sin movimientos compensatorios).
2. **Fecha de inicio anterior rechazada por intervalo no limpio vs recomprobación bancaria:** el día `2026-04-04`, el usuario intenta iniciar el nuevo ciclo el `2026-04-01`. En `D`, la consulta en solo lectura detecta una valoración manual fechada el `2026-04-02` (`INV-003`) dentro del intervalo `[2026-04-01, 2026-04-04]`, por lo que `D1` → `E2` rechaza la propuesta sin efectos parciales (`Z0`). Si en su lugar propone `2026-04-03` y el intervalo `[2026-04-03, 2026-04-04]` está limpio en `MOV`, `INV`, `CUE`, `DEU` y `PLA`, como el fin derivado (`2026-04-02`) difiere del corte inicialmente comprobado (`2026-04-03`), `D2` → `D3` solicita recomprobar las cuentas bancarias afectadas al nuevo corte `2026-04-02`; si deja alguna cuenta sin comprobar o existe una diferencia, `D4` → `D5` presenta la advertencia no bloqueante permitiendo cancelar (`Z1`) o continuar expresamente hacia `F` y el resumen final `G`.
3. **Cancelación ante advertencia bancaria o antes de confirmar:** si en `C2`/`D5` el revisor cancela ante una comprobación bancaria incompleta o con diferencias no bloqueantes —o si cancela en `H1` tras revisar el resumen final y las advertencias—, se alcanza `Z1`: el ciclo actual continúa `Abierto` / `Sin validar`, el nuevo ciclo no se crea, los importes bancarios contrastados no se guardan, el borrador anticipado permanece intacto y ningún `DEU · Interna` cambia a `Caducado`.
