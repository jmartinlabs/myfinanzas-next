# Catálogo de Requisitos de MyFinanzas Next

## Propósito

Este catálogo es la **única fuente de verdad permanente** sobre qué necesita el producto: funcionalidades, reglas financieras, invariantes y comportamientos obligatorios de MyFinanzas Next.

- **No es un backlog** ni un registro de estado de ejecución o entregas.
- **No es una especificación técnica** ni un documento de arquitectura o pruebas.
- **Es independiente** del código, la pila tecnológica, las versiones y las Missions.

## Regla permanente

> Ninguna funcionalidad nueva ni modificación del comportamiento funcional existente, incluidas las reglas financieras, podrá implementarse sin que el requisito correspondiente esté vigente y aprobado en `main` dentro de este catálogo.

- Corregir un defecto que incumple un requisito existente o refactorizar sin alterar el comportamiento no exige crear un requisito nuevo; el cambio debe seguir respetando los requisitos aplicables.
- Si el catálogo calla o resulta ambiguo ante una necesidad de negocio o regla financiera, se decide y registra en el catálogo **antes** de implementar.

## Separación de responsabilidades

| Artefacto | Qué define |
| --- | --- |
| **Catálogo de Requisitos (`requirements/`)** | **Qué necesita el producto**: funcionalidades, reglas financieras e invariantes. |
| **Especificaciones** (cuando hagan falta) | **Cómo se comporta en detalle o se resuelve técnicamente**, referenciando los IDs del catálogo sin duplicar ni redefinir sus reglas. |
| **Arquitectura** | Organización técnica, componentes, persistencia y contratos internos. |
| **Pruebas** | Evidencia verificable de cumplimiento de los requisitos y reglas. |
| **Missions** | Planificación, alcance de entrega y seguimiento operativo. |

## Estructura por áreas y mapa de prefijos

Los requisitos se agrupan por áreas funcionales con **nombres descriptivos** (no se utilizan códigos como `D1`, `D5` o `D8`).

Cada requisito tiene un identificador estable con prefijo de área y numeración secuencial (`PREFIJO-001`, `PREFIJO-002`, etc.). Las transferencias son un tipo de Movimiento y se documentan en `MOV`; no se crea un área separada para ellas.

- **Punto de partida ajustable:** la lista de áreas y el mapa de prefijos son el punto de partida aprobado y pueden ajustarse con aprobación del propietario.
- **Estabilidad de IDs:** si un requisito se mueve de área, **conserva su ID y prefijo original**; no se renumera por reorganizar secciones ni se reutilizan IDs retirados.
- **Creación bajo demanda:** los documentos de área se crean únicamente cuando tienen contenido. Actualmente cuentan con documento [`saldos.md`](saldos.md), [`clasificacion.md`](clasificacion.md), [`movimientos.md`](movimientos.md), [`referencias.md`](referencias.md), [`ciclos.md`](ciclos.md), [`planificacion.md`](planificacion.md), [`nomina.md`](nomina.md), [`anticipos.md`](anticipos.md), [`gastos-compartidos.md`](gastos-compartidos.md), [`deudas.md`](deudas.md) e [`informes.md`](informes.md).

| Prefijo | Área funcional | Documento | Estado |
| --- | --- | --- | --- |
| `SAL` | Saldos | [`saldos.md`](saldos.md) | Vigente |
| `CLA` | Clasificación | [`clasificacion.md`](clasificacion.md) | Vigente; jerarquía de 2 niveles (`Categoría` → `Subcategoría`) exclusiva para gastos, sin `Partida` |
| `MOV` | Movimientos | [`movimientos.md`](movimientos.md) | Vigente; 6 tipos base y subtipos cerrados definidos por el sistema |
| `REF` | Referencias | [`referencias.md`](referencias.md) | Vigente; `Referencia` genérica sin `Tipo` ni fichas |
| `CIC` | Ciclos | [`ciclos.md`](ciclos.md) | Vigente |
| `PLA` | Planificación | [`planificacion.md`](planificacion.md) | Vigente (`CLA-006`, `CLA-007`, `PLA-001..010`; modelo D′, presupuestos y financiación) |
| `NOM` | Nómina | [`nomina.md`](nomina.md) | Vigente (`NOM-012` aplazado como mejora futura, no bloqueante) |
| `ANT` | Anticipos | [`anticipos.md`](anticipos.md) | Vigente; sin maestro independiente (referencia subtipos de `MOV`) |
| `CMP` | Gastos compartidos | [`gastos-compartidos.md`](gastos-compartidos.md) | Vigente; sin maestro independiente (referencia subtipos de `MOV`) |
| `COM` | Comida | *(Retirada como área independiente)* | Cubierta por capacidades generales (`SAL`, `MOV`, `CIC`, `PLA`) y la vista específica `INF-012` en [`informes.md`](informes.md); sin documento `comida.md` |
| `DEU` | Deudas | [`deudas.md`](deudas.md) | Vigente |
| `INV` | Inversiones | *(Retirada como área independiente)* | Cubierta por capacidades generales (`SAL`, `MOV`, `REF`) y la pantalla específica `INF-013` en [`informes.md`](informes.md); sin documento `inversiones.md` |
| `INF` | Informes | [`informes.md`](informes.md) | Vigente |
| `ADM` | Administración | *(Retirada del catálogo funcional)* | Sin documento propio; sus responsabilidades pasan a Arquitectura y Operaciones como requisitos no funcionales (autenticación, control de acceso, protección de datos, copias de seguridad y recuperación), sin condicionar el stack tecnológico |
| `TRA` | Traspaso y equivalencia Excel | *(Retirada del catálogo funcional)* | Sin documento `traspaso.md`; el traspaso desde Excel es una operación puntual externa sobre entidades y capacidades vigentes, y la equivalencia F4.3 queda fuera del catálogo como control de QA y *gate* de corte |
| `GAR` | Garantías | *(Retirada como área independiente)* | Sin documento propio; su operativa financiera queda cubierta por capacidades generales (`REF`, `MOV`, `CLA`, `CMP`, `INF`) |
| `VIA` | Viajes | *(Retirada como área independiente)* | Sin documento propio; su operativa financiera queda cubierta por capacidades generales (`REF`, `MOV`, `CLA`, `CMP`, `INF`) |
| `EVE` | Eventos | *(Retirada como área independiente)* | Sin documento propio; su operativa financiera queda cubierta por capacidades generales (`REF`, `MOV`, `CLA`, `CMP`, `INF`) |
| `VEH` | Vehículos | *(Retirada como área independiente)* | Sin documento propio; seguimiento económico mediante `REF` y `CLA`; matrículas, ITV y recordatorios de mantenimiento quedan fuera de alcance |
| `SEG` | Seguridad | *(Retirada del catálogo funcional)* | Sin documento propio; sus responsabilidades pasan a Arquitectura y Operaciones como requisitos no funcionales (autenticación, control de acceso, protección de datos, copias de seguridad y recuperación), sin condicionar el stack tecnológico |

> `COM` deja de existir como área funcional independiente (`2026-12-10`): no requiere maestro ni documento propio (`comida.md`), y su operativa y pantalla de seguimiento se cubren mediante `Saldo` ordinario de `Efectivo` (`SAL`), `Gasto` `Reponible` / `Reposición de fondos` (`MOV`), reglas generales de ciclos (`CIC`), planificación (`PLA`) y el requisito de pantalla `INF-012` en [`informes.md`](informes.md).

> `INV` deja de existir como área funcional independiente (`2026-12-10`): no requiere maestro de instrumentos ni documento propio (`inversiones.md`), y su operativa y pantalla de seguimiento se cubren mediante `Saldo` de naturaleza `Cartera de inversión` (`SAL`), `Inversión` y `Recuperación de inversión` con `Referencia` obligatoria (`MOV`, `REF`) y el requisito de pantalla `INF-013` en [`informes.md`](informes.md). El efectivo en bróker puede representarse como un `Saldo` ordinario de naturaleza `Efectivo` (`SAL-003`, `SAL-004`).

> `TRA` deja de existir en el catálogo funcional (`2026-12-10`): no requiere documento propio (`traspaso.md`). La migración inicial desde Excel se ejecuta como una operación puntual externa utilizando las entidades y capacidades vigentes (`SAL`, `DEU`, `NOM`, `CIC`, `MOV`, `REF`, `CLA`, `PLA`), y la equivalencia Excel (`F4.3`) se mantiene fuera del catálogo como control de QA y *gate* de corte, documentando las diferencias derivadas de cambios de reglas aprobados expresamente en Next.

> La migración inicial importa del Excel vigente todos los datos compatibles con el modelo aprobado, **incluidos los movimientos históricos**, y no traslada fórmulas, estructuras ni campos obsoletos de V1 (`2026-12-11`). La equivalencia `F4.3` se contrasta contra el Excel vigente mediante una copia privada o saneada y una matriz y plantilla de caso dorado conservadas como artefactos de QA; los datos financieros reales no se publican en el repositorio.

> `ADM` y `SEG` dejan de existir en el catálogo funcional financiero (`2026-12-10`): no requieren documento propio. Sus responsabilidades pasan a Arquitectura y Operaciones como requisitos no funcionales (autenticación, control de acceso, protección de datos, copias de seguridad y recuperación), sin condicionar la pila tecnológica.

## Formato de requisito

Cada requisito expresa una única regla aprobable y comprobable, redactada en lenguaje claro para el propietario, evitando fórmulas extensas o detalles de implementación:

```markdown
## PREFIJO-001 — Título descriptivo
Descripción clara, aprobable y comprobable de la necesidad o regla financiera.

- **Por qué:** *(opcional; solo en decisiones materiales para explicar su razón de negocio).*

- [ ] Revisado y aprobado por el propietario
```

Durante la revisión de un área, cada requisito activo incluye al final la línea temporal `- [ ] Revisado y aprobado por el propietario`. La procedencia de la semilla se registra temporalmente en la PR o en una sección final del área, no dentro de cada requisito.

## Mecanismo ligero de cambios y aprobación

- Los cambios se tramitan mediante **una PR por área o lote** de requisitos; no se crea una Issue por cada requisito.
- **El merge en `main` no sustituye la aprobación del propietario.** Una PR se fusiona solo tras su aprobación explícita; el merge deja el requisito vigente en `main`. Solo los requisitos activos aprobados presentes en `main` se consideran vigentes; las secciones de pendientes y retirados no son normativas y no otorgan vigencia.
- **Checkboxes temporales de revisión:** cada requisito activo en revisión incluye la línea final `- [ ] Revisado y aprobado por el propietario`. Solo se marca (`- [x]`) tras aprobación expresa del propietario; una revisión técnica de un Wato no equivale a su aprobación. Son temporales y se eliminarán cuando se apruebe definitivamente el área.
- **Requisitos retirados:** los requisitos retirados no permanecen tachados entre los vigentes. Cuando exista alguno, el área incluye una sección `## Requisitos retirados` con ID original, título, motivo de retirada y requisito sustituto cuando corresponda. Esta sección no es normativa y los IDs retirados nunca se reutilizan.
- **Requisitos pendientes de definición o aplazados:** cada área puede incluir una sección `## Requisitos pendientes de definición o aplazados`. Cada entrada conserva ID estable, título y descripción, qué queda pendiente de decidir o definir y el motivo del aplazamiento cuando corresponda. No son vigentes ni implementables hasta completar su definición y obtener aprobación expresa del propietario. No son un backlog.
- **Sin estado por requisito en catálogo:** fuera de los checkboxes temporales de revisión, no se mantiene un campo de estado por requisito. Un requisito pendiente de definición vive en la sección anterior, no entre los vigentes.

### Los cuatro estados de un requisito

| Estado | Dónde vive | Puede implementarse |
| --- | --- | --- |
| Pendiente de revisión inicial | Requisito activo con checkbox `- [ ]` | Solo tras aprobación expresa del propietario |
| Vigente | Requisito activo aprobado, o área ya aprobada sin checkboxes | Sí, con los gates aplicables |
| Pendiente de definición o aplazado | Sección `## Requisitos pendientes de definición o aplazados` | No, hasta completar definición y aprobación |
| Retirado | Sección `## Requisitos retirados` | No; su ID no se reutiliza |

## Regla de datos para repositorio público

Dado que el repositorio es público, la prohibición de publicar datos financieros reales incluye:

- **Prohibido en ficheros, Issues, PR y commits:** publicar datos financieros reales, nombres de terceros, empleadores, entidades bancarias o comerciales, matrículas, cifras reales o fechas reales asociadas a hechos personales.
- **Consultas sobre el Excel de referencia:** cualquier respuesta, ejemplo o verificación basada en el Excel debe expresarse únicamente con valores sintéticos o anonimizados.
