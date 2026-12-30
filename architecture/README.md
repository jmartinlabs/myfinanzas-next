# Architecture Foundations

MyFinanzas Next adopta **DDD pragmático, monolito modular y arquitectura
hexagonal selectiva**. El lenguaje del dominio guía los límites y la propiedad
de las reglas. Un solo aplicativo reúne los módulos, y los puertos aíslan las
fronteras técnicas que lo requieren.

El [catálogo de requisitos](../requirements/README.md) define las reglas
financieras. El [mapa de dominios](../domains/README.md) identifica sus
propietarios y capacidades. El [mapa de procesos](../process-flows/README.md)
documenta cómo se combinan. Estos fundamentos fijan restricciones técnicas
para los bloques siguientes de la [metodología](../METHODOLOGY.md). El bloque
de persistencia se concreta en [Database Foundations](database-foundations.md),
que consolida el modelo conceptual, el modelo lógico y el diseño físico SQLite
aprobados con referencias a `requirements/`, `domains/` y `process-flows/`. El
backend y la API se concretan en [Backend Foundations](backend-foundations.md),
incluida la decisión Rails aprobada y sus convenciones de integración.

## D1. Propiedad y dependencias

- Cada dominio conserva la implementación canónica de sus reglas y cálculos.
  Los consumidores invocan la capacidad propietaria mediante un contrato
  explícito, sin leer directamente su persistencia ni replicar su lógica.
- El grafo dirigido de dependencias entre componentes y capacidades es acíclico.
  Se distinguen consultas, cálculos y operaciones de escritura cuando sus
  dependencias difieren. Cada módulo adopta la estructura que necesita.
- Un caso de uso coordina las capacidades necesarias para el proceso. Las
  capacidades llamadas no vuelven a depender del caso de uso que las coordina.
  Una fachada única que arrastre todas las dependencias del dominio puede
  reintroducir ciclos y queda fuera de este diseño.

| Relación | Cómo mantener la dirección de la dependencia |
| --- | --- |
| `MOV` y `DEU` | Las escrituras de movimiento y la liquidación se componen con capacidades acotadas. Una consulta como `Movements.Query` o `Debts.GetObligation` no arrastra la coordinación de escritura de su módulo (`PF-002`, `PF-016`). |
| `CIC` con `PLA`, `MOV`, `INV` y `DEU` | `Cycles.CloseAndOpen` usa las consultas y operaciones que exige `PF-001`. Los módulos que necesitan resolver un ciclo usan `Cycles.ResolveCycle` sin depender del cierre. |
| `CUE` con `INV`, `MOV`, `DEU` y `PLA` | `Accounts.GetAccount` expone datos de cuenta sin importar el cálculo de posición ni las comprobaciones de cambios de cuenta, que pueden necesitar consultas de otros dominios. |
| `GAS` y `GAS-CMP` con `DEU` | Se distinguen el cálculo de reparto en `SharedExpenses.AllocateShares` y la coordinación de liquidación en `Debts.RegisterSharedSettlement`. Las consultas que requiere cada caso de uso se mantienen independientes de esa coordinación (`PF-008`, `PF-016`). |

`INF` consume capacidades de consulta y cálculo de sus propietarios. Ningún
otro componente de dominio depende de `INF`.

## D2. Granularidad modular

- `GAS-CMP` se implementa dentro de `GAS` como submódulo con responsabilidades
  diferenciadas.
- `ING` y `TRA` son módulos ligeros independientes, sin persistencia propia
  ni capas vacías. Participan en los procesos mediante sus capacidades y
  reutilizan la escritura de `MOV` donde corresponda.
- Los catálogos auxiliares viven en sus dominios propietarios.

| Catálogo auxiliar | Propietario |
| --- | --- |
| Entidad financiera | `CUE` |
| Agrupadores y Participantes | `MOV` |
| Activos | `INV` |
| Detalle | `CLA` |

## D3. Puertos selectivos

Un puerto se introduce al cruzar una frontera que necesita aislar efectos
externos, proteger una garantía o permitir una prueba determinista. Las
capacidades internas pueden colaborar directamente con dependencias explícitas.

| Frontera | Qué se aísla |
| --- | --- |
| Persistencia y unidad transaccional | Acceso a datos y participación de las escrituras en la transacción del caso de uso. |
| Reloj y fecha civil | Obtención explícita de la referencia temporal definida en `CIC-020`. |
| Entrega | Entrada de solicitudes y devolución de resultados en el borde de la aplicación mediante adaptadores. |
| Generación de identificadores | Obtención de identidades estables según las necesidades del dominio, incluidas las de `GAS-CMP-001` y `MOV-018`. |

Se evitan las interfaces 1:1 que solo reenvían llamadas. La coordinación es
explícita. Quedan fuera el bus de eventos intraproceso, CQRS y las instantáneas
materializadas (`INF-003`).
Los componentes técnicos compartidos excluyen reglas y cálculos financieros.

## D4. Atomicidad y concurrencia

Se usa un único almacén ACID para los módulos. El caso de uso que coordina la
operación es dueño de la transacción de escritura, incluso cuando participan
varios dominios. Las escrituras participantes completan juntas o se revierten
íntegramente.

1. **Prevalidación en solo lectura.** Se calculan las comprobaciones y
   advertencias aplicables con los datos disponibles. La espera de una
   confirmación humana ocurre sin una transacción abierta. El contraste
   bancario previo se rige por `CIC-005`.
2. **Ejecución en una transacción atómica.** Al ejecutar la operación, con la
   confirmación cuando proceda, se leen los datos necesarios y se vuelven a
   comprobar los invariantes y el conjunto completo de advertencias ligadas a
   la confirmación antes de escribir. Si ese conjunto difiere en cualquier
   aspecto de lo confirmado —por aparición, desaparición o cambio de una
   advertencia— se cierra la transacción sin escribir y se solicita una nueva
   confirmación fuera de ella.

Las comprobaciones de la segunda fase se protegen frente a cambios entre
validación y escritura (TOCTOU). La garantía cubre tanto filas leídas como
consultas de ausencia. Una inserción concurrente que cumpla el predicado
de una consulta (*phantom read*) también puede invalidar la operación aunque
ninguna fila leída haya cambiado. Los mecanismos se concretan en los bloques 4
y 5 con las garantías de `CIC-014` y `MOV-010`. Los límites de las operaciones
se trazan a los procesos, entre ellos `PF-001`, `PF-002`, `PF-005` y `PF-010`.

## D5. Responsabilidades técnicas transversales

Estas convenciones corresponden a la categoría 3 de la metodología.

- **Acceso.** La frontera de entrada exige autenticación y deniega por defecto.
  El acceso a la aplicación es privado y monousuario. El caso de uso recibe
  explícitamente la identidad autenticada del actor cuando la requiere,
  incluido el historial funcional de `CIC-007`.
- **Registros técnicos.** Son estructurados y excluyen datos financieros
  sensibles, datos personales y secretos. El historial funcional inmutable de
  `CIC-007` y `CIC-010` pertenece al dominio. Se difiere una bitácora técnica
  persistente adicional.
- **Copias de seguridad.** Son transaccionalmente consistentes y se cifran.
  Se verifica la capacidad de recuperación con una prueba de restauración y
  comprobaciones de integridad.
- **Dinero.** Se representa `EUR` con exactitud al céntimo, sin coma flotante
  monetaria ni redondeo silencioso (`CUE-007`, `MOV-002`). El redondeo
  financiero, cuando esté definido, se aplica en su dominio propietario
  (`PLA-007`).
- **Tiempo.** `CivilDate` e `Instant` UTC son conceptos distintos. La fecha
  civil del sistema se obtiene con una zona configurable (`CIC-020`).
- **Resultados.** Los contratos conservan la ausencia explícita como estado
  distinto del cero (`CUE-010`, `INF-001`). Se usa una taxonomía uniforme
  para resultados y errores, con las causas de rechazo y las advertencias
  distinguibles en el contrato.

## D6. Controles y pruebas progresivos

| Control | Evidencia al incorporar implementación |
| --- | --- |
| Dependencias | Comprobación automática de imports y del grafo de componentes y capacidades, incluidos los caminos de vuelta a un orquestador. |
| Pureza financiera | Comprobación de que el núcleo carece de E/S y reloj global, y de que la lógica financiera permanece en el dominio propietario, fuera de `Shared`. |
| Representación monetaria | Comprobación del uso de tipos y operaciones exactos, sin coma flotante en rutas monetarias. |
| Trazabilidad | Validación de IDs en las referencias a requisitos, capacidades y procesos, y a los requisitos que cubre cada prueba. |
| Seguridad y restauración | Escaneo de secretos y verificación de una restauración con datos sintéticos cuando exista persistencia. |
| Transacciones | Pruebas que induzcan fallos después de una escritura y comprueben que todos los cambios se revierten. Pruebas concurrentes que invaliden una comprobación previa, incluidas consultas de ausencia. |
| Equivalencia financiera | Pruebas con datos sintéticos que contrasten los cálculos con Excel desde las primeras funcionalidades pertinentes. |

El cálculo en vivo sigue `INF-003`, sin optimizaciones especulativas.
`NOM-012` permanece aplazado y excluido del diseño.

## Alcance de los bloques

| Bloque | Diseño |
| --- | --- |
| 4 · Database Foundations | Consolidado en [Database Foundations](database-foundations.md): modelo conceptual, lógico y diseño físico SQLite. |
| 5 · Backend & API Foundations | Consolidado en [Backend Foundations](backend-foundations.md): convenciones de casos de uso, resultados, idempotencia, coordinación transaccional, protección concurrente e integración con Rails y SQLite. |
| 6 · Frontend & UI Foundations | Candidato documental en [Frontend Foundations](frontend-foundations.md): tecnología Rails + Hotwire, navegación responsive, Graphite Lime, reutilización, accesibilidad y coordinación con el backend. |

Los bloques se concretan de forma coordinada. La implementación de código de
aplicación queda fuera de Architecture Foundations.

## Decisiones aprobadas

Decisiones de la [Issue #51](https://github.com/jmartinlabs/myfinanzas-next/issues/51),
que consolida la [Issue #39](https://github.com/jmartinlabs/myfinanzas-next/issues/39).

| ID | Decisión |
| --- | --- |
| D1 | Dominios propietarios y dependencias acíclicas por componente y capacidad. |
| D2 | Submódulo para gastos compartidos, módulos ligeros para ingresos y transferencias y catálogos en sus dominios. |
| D3 | Puertos selectivos en las fronteras técnicas justificadas. |
| D4 | Almacén único ACID, prevalidación sin escritura y transacción del caso de uso con revalidación protegida frente a concurrencia. |
| D5 | Acceso privado monousuario, registros técnicos, copias verificables y convenciones técnicas neutras. |
| D6 | Controles incrementales, pruebas financieras sintéticas y diseño limitado al alcance vigente. |
