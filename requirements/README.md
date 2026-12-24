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

Estado vigente: **12 dominios y 1 subdominio (`GAS-CMP`)**, con **121 requisitos activos**.

| Prefijo | Dominio o subdominio | Documento | Requisitos |
| --- | --- | --- | --- |
| `CIC` | Ciclos | [`ciclos.md`](ciclos.md) | 22 |
| `CUE` | Cuentas | [`cuentas.md`](cuentas.md) | 10 |
| `MOV` | Movimientos (mecánica común, `Agrupador`es y maestro auxiliar de `Participantes`) | [`movimientos.md`](movimientos.md) | 18 |
| `GAS` | Gastos | [`gastos.md`](gastos.md) | 4 |
| `GAS-CMP` | Gastos compartidos (único subdominio vigente, dependiente de `GAS`; coste común y reparto, con liquidación delegada en `DEU · Compartida`) | [`gastos-compartidos.md`](gastos-compartidos.md) | 4 |
| `ING` | Ingresos | [`ingresos.md`](ingresos.md) | 1 |
| `TRA` | Transferencias | [`transferencias.md`](transferencias.md) | 1 |
| `INV` | Inversiones (incluye catálogo auxiliar mínimo de `Activos`) | [`inversiones.md`](inversiones.md) | 7 |
| `DEU` | Préstamos y Deudas (naturalezas `Externa`, `Interna` y `Compartida`) | [`deudas.md`](deudas.md) | 12 |
| `CLA` | Clasificación (incluye `Detalle` condicionado por `Categoría`) | [`clasificacion.md`](clasificacion.md) | 7 |
| `PLA` | Planificación | [`planificacion.md`](planificacion.md) | 13 |
| `NOM` | Nómina | [`nomina.md`](nomina.md) | 9 |
| `INF` | Informes | [`informes.md`](informes.md) | 13 |

Cada requisito tiene un identificador estable con el prefijo de su **dominio o subdominio propietario** y numeración secuencial de asignación dentro de él (`PREFIJO-001`, `PREFIJO-002`, …; los requisitos retirados posteriormente dejan huecos que nunca se renumeran ni reutilizan).

- **Un propietario por regla.** Una regla o cálculo vive en un único requisito; los consumidores lo citan y no reproducen su contenido.
- **Estabilidad de IDs.** Los identificadores de este catálogo son definitivos: no se renumeran por reorganizar secciones ni se reutilizan para otro requisito.
- **Numeración heredada.** La renumeración definitiva asignó códigos nuevos por dominio con independencia de los códigos retirados del catálogo anterior. Por eso un mismo código puede aparecer en la tabla histórica de retirados y como requisito vigente: son dos espacios distintos, y la columna «ID original» de esa tabla y el mapa de la Misión #38 identifican inequívocamente a cuál se refiere cada mención.
- **Cambios de área.** Un requisito que cambia de propietario se traslada al dominio correspondiente con su nuevo identificador; el identificador anterior figura en el mapa de renumeración.

### Notas de procedencia

- **`CUE` sustituye a `SAL`.** El dominio de cuentas pasó a denominarse **Cuentas**; `Saldo` designa exclusivamente la magnitud financiera de una cuenta. Los requisitos de `SAL` se renumeraron a `CUE`.
- **`INV` vuelve a ser dominio.** Estuvo retirado como área el `2026-12-10`; desde la revisión de `2026-12-14` gobierna las operaciones, activos, valoraciones e indicadores de inversión. En `#46` (`2026-12-23`) incorpora el catálogo auxiliar mínimo de `Activo`s (`INV-007`).
- **`TRA` designa Transferencias.** El prefijo `TRA` había identificado «Traspaso y equivalencia Excel», retirado como área; esa acepción es histórica y no se usa.
- **`COM` sigue retirado** como área: el seguimiento de Comida vive en `PLA` y su pantalla en `INF`.
- **`REF` retirado como dominio (`2026-12-23`, `#46`).** Sus capacidades vigentes se trasladaron a `MOV` (`Agrupador`es `MOV-017` y maestro auxiliar de `Participantes` `MOV-018`), `INV` (catálogo auxiliar mínimo de `Activos` `INV-007`) y `CLA` (`Detalle` condicionado por `Categoría` `CLA-007`). El prefijo `REF` no se reutiliza y su archivo histórico permanece en Git.
- **`TRA-ANT` retirado como subdominio (`2026-12-23`, `#46`).** Sus reglas de anticipos, recuperaciones, cálculo en vivo por fecha y protección de dependencias se trasladaron al dominio `DEU` bajo la naturaleza `Interna` (`DEU-001`..`DEU-011`), `TRA-001` y `PLA-012`. La retirada corresponde exclusivamente al **subdominio `TRA-ANT`**, distinto de la casilla booleana vigente **`Anticipo`** disponible en `Transferencia`s ordinarias elegibles (`TRA-001`, `MOV-006`, `DEU-004`). El prefijo `TRA-ANT` no se reutiliza y su archivo histórico permanece en Git.
- **`DEU` pasa a denominarse «Préstamos y Deudas» (`2026-12-23`, `#46`).** Agrupa las naturalezas `Externa`, `Interna` y `Compartida`. `GAS-CMP` es el único subdominio vigente (coste común y reparto; liquidación delegada en `DEU · Compartida`).
- **Homonimia histórica `CLA-007` (`2026-12-23`, `#46`).** El código `CLA-007` figura como etiqueta histórica pre-`#38` retirada en [`planificacion.md`](planificacion.md) (sustituida por `PLA-004`). Conforme a la separación entre el espacio histórico y el espacio definitivo, `CLA-007` no identificaba ningún requisito vigente en `main@8ff6260` y ahora designa de forma vigente «`Detalle` condicionado por `Categoría`».
- **`INF-006` retirado del catálogo vigente (`2026-12-23`, `#46`).** Su fila se añade en la tabla `## Requisitos retirados` de [`informes.md`](informes.md) preservando intacta la fila histórica pre-`#38` del mismo código.
- **`ADM`, `SEG` y `GAR`** siguen fuera del catálogo funcional financiero.

## Dominios y subdominios retirados

*Esta sección no es normativa. Para los dominios y subdominios completamente retirados no se conservan ficheros `.md` sin normativa vigente dentro de `requirements/`; su historial íntegro permanece en Git.*

| Prefijo | Documento histórico | Fecha / origen | Motivo de retirada | Requisitos retirados y sustitutos |
| --- | --- | --- | --- | --- |
| `REF` | `requirements/referencias.md` | `2026-12-23`, `#46` | Retirada del maestro genérico `REF` en favor de entidades especializadas por dominio propietario sin pérdida de capacidades vigentes no retiradas. | `REF-001` → `MOV-017`, `CLA-007`, `INV-007`, `DEU-011`; `REF-002` → `MOV-017`, `MOV-018`, `CLA-007`, `INV-007`; `REF-003` → `MOV-009`, `MOV-017`, `MOV-018`, `CLA-007`, `GAS-CMP-004`, `INV-001`, `INV-003`, `INV-004`, `INV-007`; `REF-004` → `MOV-003`, `MOV-006`, `MOV-014`, `MOV-017`, `MOV-018`, `CLA-007`, `INV-001`, `INV-007`; `REF-005` → `MOV-006`, `CLA-007`, `INV-001`, `INV-007`; `REF-006` → `MOV-009`, `MOV-010`, `MOV-017`, `MOV-018`, `CLA-006`, `CLA-007`, `INV-001`, `INV-007`; `REF-007` → prohibida desde gasto (`MOV-017`, `CLA-007`), preservada en `MOV-018` e `INV-007`. *(Conserva en Git sus 8 filas históricas pre-`#38`: `REF-002`, `REF-004`, `REF-006`, `REF-007`, `REF-008`, `REF-010`, `REF-013`, `REF-015`.)* |
| `TRA-ANT` | `requirements/anticipos.md` | `2026-12-23`, `#46` | Retirada del **subdominio `TRA-ANT`** (distinto de la casilla booleana vigente **`Anticipo`**); el seguimiento de préstamos entre cuentas propias se unifica en `DEU · Interna`. | `TRA-ANT-001` → `TRA-001`, `DEU-001`..`DEU-004`, `DEU-008`, `GAS-005`, `PLA-009`, `PLA-012`; `TRA-ANT-002` → `DEU-011`, `DEU-008`, `MOV-006`; `TRA-ANT-003` → `DEU-003`, `DEU-007`, `DEU-010`; `TRA-ANT-004` → `DEU-009` (`CUE-008`). *(Conserva en Git su fila histórica pre-`#38`: `ANT-005` → `TRA-ANT-003`.)* |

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
- **Requisitos retirados:** cada área incluye una sección `## Requisitos retirados` en forma de tabla con **ID original**, título, motivo de retirada y requisito sustituto cuando corresponda. Esa sección no es normativa: sus códigos son etiquetas históricas del catálogo anterior y no identifican requisitos vigentes. Cuando se retira un requisito del catálogo vigente cuyo código coincide con una etiqueta histórica ya presente en la misma tabla, se añade una fila nueva indicando expresamente su procedencia (`catálogo vigente, #46`) sin borrar ni sobrescribir las filas previas. Desde la aprobación de este catálogo no se asigna a un requisito nuevo un código que ya identifique a un requisito vigente.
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
