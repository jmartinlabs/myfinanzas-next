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

## Estructura por dominios y mapa de prefijos

El catálogo se organiza por **dominios funcionales** y sus **subdominios**, no por áreas heredadas ni por pantallas. Un dominio agrupa las reglas de una responsabilidad funcional; un subdominio especializa una realidad financiera con reglas y comportamientos propios, sin exigir entidad, tabla o pantalla independiente.

Estado vigente: **13 dominios y 2 subdominios**, con **131 requisitos activos**.

| Prefijo | Dominio o subdominio | Documento | Requisitos |
| --- | --- | --- | --- |
| `CIC` | Ciclos | [`ciclos.md`](ciclos.md) | 22 |
| `CUE` | Cuentas | [`cuentas.md`](cuentas.md) | 10 |
| `MOV` | Movimientos (mecánica común del hecho financiero) | [`movimientos.md`](movimientos.md) | 16 |
| `GAS` | Gastos | [`gastos.md`](gastos.md) | 5 |
| `GAS-CMP` | Gastos compartidos (subdominio de `GAS`) | [`gastos-compartidos.md`](gastos-compartidos.md) | 7 |
| `ING` | Ingresos | [`ingresos.md`](ingresos.md) | 1 |
| `TRA` | Transferencias | [`transferencias.md`](transferencias.md) | 1 |
| `TRA-ANT` | Anticipos (subdominio de `TRA`) | [`anticipos.md`](anticipos.md) | 4 |
| `INV` | Inversiones | [`inversiones.md`](inversiones.md) | 6 |
| `DEU` | Deudas | [`deudas.md`](deudas.md) | 10 |
| `CLA` | Clasificación | [`clasificacion.md`](clasificacion.md) | 6 |
| `REF` | Referencias | [`referencias.md`](referencias.md) | 7 |
| `PLA` | Planificación | [`planificacion.md`](planificacion.md) | 13 |
| `NOM` | Nómina | [`nomina.md`](nomina.md) | 9 |
| `INF` | Informes | [`informes.md`](informes.md) | 14 |

Cada requisito tiene un identificador estable con el prefijo de su **dominio o subdominio propietario** y numeración consecutiva dentro de él (`PREFIJO-001`, `PREFIJO-002`, …).

- **Un propietario por regla.** Una regla o cálculo vive en un único requisito; los consumidores lo citan y no reproducen su contenido.
- **Estabilidad de IDs.** Los identificadores de este catálogo son definitivos: no se renumeran por reorganizar secciones ni se reutilizan para otro requisito.
- **Numeración heredada.** La renumeración definitiva asignó códigos nuevos por dominio con independencia de los códigos retirados del catálogo anterior. Por eso un mismo código puede aparecer en la tabla histórica de retirados y como requisito vigente: son dos espacios distintos, y la columna «ID original» de esa tabla y el mapa de la Misión #38 identifican inequívocamente a cuál se refiere cada mención.
- **Cambios de área.** Un requisito que cambia de propietario se traslada al dominio correspondiente con su nuevo identificador; el identificador anterior figura en el mapa de renumeración.

### Notas de procedencia

- **`CUE` sustituye a `SAL`.** El dominio de cuentas pasó a denominarse **Cuentas**; `Saldo` designa exclusivamente la magnitud financiera de una cuenta. Los requisitos de `SAL` se renumeraron a `CUE`.
- **`INV` vuelve a ser dominio.** Estuvo retirado como área el `2026-12-10`; desde la revisión de `2026-12-14` gobierna las operaciones, activos, valoraciones e indicadores de inversión.
- **`TRA` designa Transferencias.** El prefijo `TRA` había identificado «Traspaso y equivalencia Excel», retirado como área; esa acepción es histórica y no se usa.
- **`COM` sigue retirado** como área: el seguimiento de Comida vive en `PLA` y su pantalla en `INF`.
- **`ADM`, `SEG` y `GAR`** siguen fuera del catálogo funcional financiero.

## Formato de requisito

Cada requisito expresa una única regla aprobable y comprobable, redactada en lenguaje claro para el propietario, evitando fórmulas extensas o detalles de implementación:

```markdown
## PREFIJO-001 — Título descriptivo
Descripción clara, aprobable y comprobable de la necesidad o regla financiera.

- **Por qué:** *(opcional; solo en decisiones materiales para explicar su razón de negocio).*
```

Los requisitos activos no llevan marcas individuales de estado. La aprobación se realiza por área o lote, y el catálogo se considera vigente cuando está aprobado en `main`.

## Mecanismo ligero de cambios y aprobación

- Los cambios se tramitan mediante **una PR por área o lote** de requisitos; no se crea una Issue por cada requisito.
- **El merge en `main` no sustituye la aprobación del propietario.** Una PR se fusiona solo tras su aprobación explícita; el merge deja el requisito vigente en `main`. Solo los requisitos activos aprobados presentes en `main` se consideran vigentes; las secciones de pendientes y retirados no son normativas y no otorgan vigencia.
- **Requisitos retirados:** cada área incluye una sección `## Requisitos retirados` en forma de tabla con **ID original**, título, motivo de retirada y requisito sustituto cuando corresponda. Esa sección no es normativa: sus códigos son etiquetas históricas del catálogo anterior y no identifican requisitos vigentes. Desde la aprobación de este catálogo no se asigna a un requisito nuevo un código que ya identifique a un requisito vigente.
- **Requisitos pendientes de definición o aplazados:** cada área puede incluir una sección `## Requisitos pendientes de definición o aplazados`. Cada entrada conserva ID estable, título y descripción, qué queda pendiente de decidir o definir y el motivo del aplazamiento. No son vigentes ni implementables hasta completar su definición y obtener aprobación expresa. No son un backlog.
- **Sin estado por requisito en catálogo:** un requisito pendiente de definición vive en la sección anterior, no entre los vigentes.

### Los tres estados de un requisito

| Estado | Dónde vive | Puede implementarse |
| --- | --- | --- |
| Vigente | Requisito activo aprobado | Sí, con los gates aplicables |
| Pendiente de definición o aplazado | Sección `## Requisitos pendientes de definición o aplazados` | No, hasta completar definición y aprobación |
| Retirado | Sección `## Requisitos retirados` | No; su código queda como etiqueta histórica y no identifica un requisito vigente |

## Regla de datos para repositorio público

Dado que el repositorio es público, la prohibición de publicar datos financieros reales incluye:

- **Prohibido en ficheros, Issues, PR y commits:** publicar datos financieros reales, nombres de terceros, empleadores, entidades bancarias o comerciales, matrículas, cifras reales o fechas reales asociadas a hechos personales.
- **Consultas sobre el Excel de referencia:** cualquier respuesta, ejemplo o verificación basada en el Excel debe expresarse únicamente con valores sintéticos o anonimizados.
