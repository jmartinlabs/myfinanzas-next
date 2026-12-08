# Catálogo de Requisitos de MyFinanzas Next

## Propósito

Este catálogo es la **única fuente de verdad permanente** sobre qué necesita el producto: funcionalidades, reglas financieras, invariantes y comportamientos obligatorios de MyFinanzas Next.

- **No es un backlog** ni un registro de estado de ejecución o entregas.
- **No es una especificación técnica** ni un documento de arquitectura o pruebas.
- **Es independiente** del código, la pila tecnológica, las versiones y las Missions.

## Regla permanente propuesta

> Ninguna funcionalidad nueva ni modificación del comportamiento funcional existente, incluidas las reglas financieras, podrá implementarse sin que el requisito correspondiente esté vigente y aprobado en `main` dentro de este catálogo.

- Corregir un defecto que incumple un requisito existente o refactorizar sin alterar el comportamiento no exige crear un requisito nuevo; el cambio debe seguir respetando los requisitos aplicables.
- Si el catálogo calla o resulta ambiguo ante una necesidad de negocio o regla financiera, se decide y registra en el catálogo **antes** de implementar.

*(Propuesta de regla permanente para su incorporación en las instrucciones del proyecto una vez aprobada por el propietario.)*

## Separación de responsabilidades

| Artefacto | Qué define |
| --- | --- |
| **Catálogo de Requisitos (`requirements/`)** | **Qué necesita el producto**: funcionalidades, reglas financieras e invariantes. |
| **Especificaciones** (cuando hagan falta) | **Cómo se comporta en detalle o se resuelve técnicamente**, referenciando los IDs del catálogo sin duplicar ni redefinir sus reglas. |
| **Arquitectura** | Organización técnica, componentes, persistencia y contratos internos. |
| **Pruebas** | Evidencia verificable de cumplimiento de los requisitos y reglas. |
| **Missions** | Planificación, alcance de entrega y seguimiento operativo. |

## Estructura por áreas y mapa de prefijos (propuesta)

Los requisitos se agrupan por áreas funcionales con **nombres descriptivos** (no se utilizan códigos como `D1`, `D5` o `D8`).

Cada requisito tiene un identificador estable con prefijo de área y numeración secuencial (`PREFIJO-001`, `PREFIJO-002`, etc.). Las transferencias son un tipo de Movimiento y se documentan en `MOV`; no se crea un área separada para ellas.

- **Propuesta a revisar:** tanto la lista de áreas como el mapa de prefijos están sujetos a revisión del propietario.
- **Estabilidad de IDs:** si un requisito se mueve de área, **conserva su ID y prefijo original**; no se renumera por reorganizar secciones ni se reutilizan IDs retirados.
- **Creación bajo demanda:** los documentos de área se crean únicamente cuando tienen contenido. En esta semilla inicial existen [`nomina.md`](nomina.md) e [`informes.md`](informes.md).

| Prefijo | Área funcional | Documento | Estado inicial |
| --- | --- | --- | --- |
| `SAL` | Saldos | `saldos.md` | Pendiente de contenido |
| `CLA` | Clasificación | `clasificacion.md` | Pendiente de contenido |
| `MOV` | Movimientos | `movimientos.md` | Pendiente de contenido |
| `CIC` | Ciclos | `ciclos.md` | Pendiente de contenido |
| `PLA` | Planificación | `planificacion.md` | Pendiente de contenido |
| `NOM` | Nómina | [`nomina.md`](nomina.md) | Sembrado (F2b) |
| `ANT` | Anticipos | `anticipos.md` | Pendiente de contenido |
| `CMP` | Gastos compartidos | `gastos-compartidos.md` | Pendiente de contenido |
| `COM` | Comida | `comida.md` | Pendiente de contenido |
| `DEU` | Deudas | `deudas.md` | Pendiente de contenido |
| `INV` | Inversiones | `inversiones.md` | Pendiente de contenido |
| `INF` | Informes | [`informes.md`](informes.md) | Sembrado (F4.1, F4.2.1, F4.2.2) |
| `ADM` | Administración | `administracion.md` | Pendiente de contenido |
| `TRA` | Traspaso y equivalencia Excel | `traspaso.md` | Pendiente de contenido |
| `GAR` | Garantías | `garantias.md` | Pendiente de contenido |
| `VIA` | Viajes | `viajes.md` | Pendiente de contenido |
| `EVE` | Eventos | `eventos.md` | Pendiente de contenido |
| `VEH` | Vehículos | `vehiculos.md` | Pendiente de contenido |
| `SEG` | Seguridad | `seguridad.md` | Pendiente de contenido |

## Formato de requisito

Cada requisito expresa una única regla aprobable y comprobable, redactada en lenguaje claro para el propietario, evitando fórmulas extensas o detalles de implementación:

```markdown
## PREFIJO-001 — Título descriptivo
Descripción clara, aprobable y comprobable de la necesidad o regla financiera.

- **Por qué:** *(opcional; solo en decisiones materiales para explicar su razón de negocio).*
```

La procedencia de la semilla se registra temporalmente en la PR o en una sección final del área, no dentro de cada requisito.

## Mecanismo ligero de cambios y aprobación

- Los cambios se tramitan mediante **una PR por área o lote** de requisitos; no se crea una Issue por cada requisito.
- **El merge en `main` no sustituye la aprobación del propietario.** Una PR se fusiona solo tras su aprobación explícita; el merge deja el requisito vigente en `main`. Todo requisito presente en `main` se considera vigente.
- **No se mantiene un campo de estado por requisito** dentro del catálogo. Si un requisito se retira, se elimina de los requisitos vigentes (sin reutilizar su ID); si queda aplazado o abierto a decisión, se mantiene fuera de los requisitos vigentes (por ejemplo, en la sección no normativa de cuestiones pendientes o en la Issue correspondiente).

## Regla de datos para repositorio público (propuesta)

Dado que el repositorio es público, se propone ampliar la prohibición actual de publicar datos financieros reales en los siguientes términos para aprobación del propietario:

- **Prohibido en ficheros, Issues, PR y commits:** publicar datos financieros reales, nombres de terceros, empleadores, entidades bancarias o comerciales, matrículas, cifras reales o fechas reales asociadas a hechos personales.
- **Consultas sobre el Excel de referencia:** cualquier respuesta, ejemplo o verificación basada en el Excel debe expresarse únicamente con valores sintéticos o anonimizados.
