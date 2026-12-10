# Ledger de cobertura e inventario de fuentes (Ola 1 — `myfinanzas-next#4`)

> **Alcance y método:** Inventario de solo lectura sobre `jmartinlabs/myfinanzas-app` en la revisión `bbdbe2ef` (`bbdbe2efdec65b83d3a91404b0938081e2c12b7e`), los 92 issues del repositorio (incluidos los 30 comentarios de `#627`) y el catálogo destino en [`requirements/README.md`](../../requirements/README.md).
> **Qué se leyó y qué no:** Se inspeccionaron únicamente la estructura de directorios, títulos, cabeceras y líneas de estado de los 261 ficheros markdown de `specs/`, los 2 ficheros de `docs/`, los listados de `apps/` y `tests/`, los 92 issues y [`requirements/README.md`](../../requirements/README.md), [`requirements/nomina.md`](../../requirements/nomina.md) e [`requirements/informes.md`](../../requirements/informes.md). **No** se leyeron las ~80 000 líneas completas de especificaciones ni el Excel de referencia.
> **Privacidad:** Repositorio público. Este ledger no reproduce datos personales, identificadores privados ni cifras financieras reales.
> **Naturaleza y vigencia:** Instrumento temporal de recuperación de `#4`, **no normativo**. La única fuente de verdad de requisitos vigentes es [`requirements/`](../../requirements/README.md). Se retira al cerrar `#4`, una vez que cada regla diferida tenga requisito de destino vigente en `main`.

## Reglas de recuperación aprobadas

Decisión del propietario registrada en `myfinanzas-next#4#issuecomment-7531402670`:

- **Precedencia:** 1) decisiones aprobadas para Next; 2) últimas decisiones y enmiendas funcionales aprobadas de V1; 3) SPECs funcionales aprobadas de V1; 4) código y pruebas como evidencia del comportamiento implementado. La autoridad depende de aprobación y vigencia, no del soporte (`SPEC` o `Issue`). Ante contradicción material o duda financiera, se consulta al propietario.
- **Excel:** no es necesario en esta fase y su ausencia **no bloquea `#4`**; el traspaso de datos y la validación de equivalencia se abordan cuando corresponda; cualquier fórmula o contradicción que requiera contraste se consulta.
- **Áreas y destino:** se recuperan todas las épicas `01–39`, incluidas pendientes y experimentales; el destino (`conservar`, `modificar`, `retirar`, `aplazar`) se decide área por área durante su ola de recuperación; no se presupone que lo implementado en V1 se traslade a Next.

## 1. Inventario por área de catálogo

> Los recuentos de fuentes V1 (`Specs / Docs / Inv`, `Issues / Decisiones`, `Código`, `Pruebas`) corresponden al inventario inicial de Ola 1 (`bbdbe2ef`); la columna `Estado en catálogo` refleja el estado vigente en [`requirements/README.md`](../../requirements/README.md) (`main`, `3cf7f29`).

| Prefijo | Área funcional | Documento destino | Specs / Docs / Inv | Issues / Decisiones | Código (grupos) | Pruebas (grupos) | Estado en catálogo (`main`, `3cf7f29`) |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| `SAL` | Saldos | `saldos.md` | 4 | 0 | 1 | 1 | Vigente (`SAL-001..004`, `SAL-006..013`) |
| `CLA` | Clasificación | `clasificacion.md` | 4 | 0 | 1 | 1 | Vigente (`CLA-001..005`, `CLA-008..010`, `CLA-013`; jerarquía de 2 niveles para gastos, sin `Partida`) |
| `MOV` | Movimientos | `movimientos.md` | 20 | 25 | 1 | 1 | Vigente (`MOV-001..009`, `MOV-011..020`; 6 tipos base y subtipos cerrados) |
| `REF` | Referencias | `referencias.md` | — | — | — | — | Vigente (`REF-001`, `REF-003..006`, `REF-009..015`; fuentes V1 inventariadas en `MOV`/`N/A`) |
| `CIC` | Ciclos | `ciclos.md` | 8 | 0 | 1 | 1 | Vigente (`CIC-001..019`, `CIC-021..023`) |
| `PLA` | Planificación | `planificacion.md` | 20 | 24 | 1 | 1 | Vigente para `Partida`, modelo D′ y no retroactividad por devoluciones (`CLA-006`, `CLA-007` trasladados, `PLA-001..003`); reglas de financiación y efecto en consumo frente a presupuesto pendientes |
| `NOM` | Nómina | `nomina.md` | 4 | 1 | 1 | 1 | Vigente (`NOM-001..011`, `NOM-014`; `NOM-012` pendiente de definición; `NOM-013` retirado) |
| `ANT` | Anticipos | `anticipos.md` | 18 | 6 | 1 | 1 | Vigente; sin maestro independiente (`ANT-001..005`, referencia subtipos de `MOV`) |
| `CMP` | Gastos compartidos | `gastos-compartidos.md` | 15 | 21 | 1 | 1 | Vigente; sin maestro independiente (`CMP-001..009`, referencia subtipos de `MOV`) |
| `COM` | Comida | *(Retirada como área independiente)* | 7 | 19 | 1 | 1 | Retirada como área independiente (sin `comida.md`); cubierta por capacidades generales (`SAL`, `MOV`, `CIC`, `PLA`, `REF`) e `INF-011`, `INF-012` |
| `DEU` | Deudas | `deudas.md` | 13 | 0 | 1 | 1 | Vigente (`DEU-001..010`; traspaso histórico `R5` diferido a `TRA` y conciliación pendiente en `specs/21`) |
| `INV` | Inversiones | `inversiones.md` | 15 | 0 | 1 | 1 | Pendiente de contenido |
| `INF` | Informes | `informes.md` | 75 | 10 | 1 | 1 | Vigente (`INF-001..012`; reglas avanzadas pendientes de su ola) |
| `ADM` | Administración | `administracion.md` | 2 | 0 | 1 | 1 | Pendiente de contenido |
| `TRA` | Traspaso y equivalencia Excel | `traspaso.md` | 19 | 2 | 0 | 0 | Pendiente de contenido |
| `GAR` | Garantías | `garantias.md` | 0 | 0 | 0 | 0 | Pendiente de contenido (sin fuentes en V1) |
| `VIA` | Viajes | `viajes.md` | 4 | 0 | 0 | 0 | Pendiente de contenido |
| `EVE` | Eventos | `eventos.md` | 4 | 0 | 0 | 0 | Pendiente de contenido |
| `VEH` | Vehículos | `vehiculos.md` | 8 | 0 | 1 | 1 | Pendiente de contenido |
| `SEG` | Seguridad | `seguridad.md` | 3 | 0 | 1 | 1 | Pendiente de contenido |
| `N/A` | Transversal / Infraestructura / UI / Metodología | — | 86 | 57 | 1 | 1 | Fuera de áreas funcionales |

## 2. Mapa de las épicas de V1 (01–39) al catálogo

> Nota: En `specs/` existen **38 épicas** numeradas (`01`–`17` y `19`–`39`); **la épica `18` no existe** en el repositorio V1.

| Épica | Título / Alcance en V1 | Ficheros en `specs/` | Prefijo / Área destino | Destino preliminar |
| --- | --- | ---: | --- | --- |
| `01` | E1.1 Saldos y atributos de control | 4 | `SAL` | conservar |
| `02` | E1.2 Clasificación utilizable y conservación histórica | 4 | `CLA` | conservar |
| `03` | E1.3 Ciclos financiados | 4 | `CIC` | conservar |
| `04` | E1.4 Movimientos | 4 | `MOV` | conservar |
| `05` | E1.5 Transferencias y Referencias | 4 | `MOV / ANT / CMP / VIA / EVE / VEH` | modificar |
| `06` | E1.6 Cuota y amortización de Deuda | 4 | `DEU` | conservar |
| `07` | E2.1 Operación de Ciclos y apertura revisable | 4 | `CIC` | conservar |
| `08` | E2.2 Presupuestos (superado/unificable por D′ en #627 F2) | 4 | `PLA` | modificar |
| `09` | E2.3 Plan del ciclo y ejecutado mensual (afectado por #627 F2) | 4 | `PLA` | modificar |
| `10` | E2.4 Plan anual por Partida y ejercicio (afectado por #627 F2) | 4 | `PLA` | modificar |
| `11` | E2.5 Nómina histórica y previsión (N:M sustituida por 1:1 en #627 F2b) | 4 | `NOM` | modificar |
| `12` | E2.6 Flujo mensual base y cobertura explícita | 4 | `INF` | conservar |
| `13` | E3.1 Anticipos y pendiente por caso | 4 | `ANT` | conservar |
| `14` | E3.2 Gasto compartido y reparto verificable (porciones descartadas en #627 F3b) | 6 | `CMP` | modificar |
| `15` | E3.3 Vehículos y control ITV | 4 | `VEH` | conservar |
| `16` | E3.4 Revisión bancaria de Comida | 4 | `COM` | conservar |
| `17` | E4.4 Deuda completa y conciliación desde apertura | 4 | `DEU` | conservar |
| `19` | E4.1 Instrumentos y Compras de inversión | 4 | `INV` | conservar |
| `20` | E4.5 Histórico precontrol y transición de ejercicio | 4 | `INF / TRA` | modificar |
| `21` | E3.6 Pendientes y conciliación transversal | 4 | `INF / ANT / CMP / MOV / DEU` | conservar |
| `22` | E4.2 Ventas, posición y efectivo de bróker | 4 | `INV` | conservar |
| `23` | E4.3 Valoración y resultados de posiciones | 6 | `INV` | conservar |
| `24` | E4.6 Resumen de inicio completo | 4 | `INF` | modificar |
| `25` | E4.7 Resumen anual y flujo completo trazable | 2 | `INF` | modificar |
| `26` | E4.8 Precierre y controles de consistencia | 3 | `INF` | conservar |
| `27` | E4.9 Cierre financiero y primera fotografía (contradicción con #627 F1) | 3 | `INF` | modificar |
| `28` | E4.10 Reabrir el último cierre y volver a cerrar (contradicción con #627 F1) | 3 | `INF` | modificar |
| `29` | E4.11 Fotografías de ciclo/trimestre/año consultables (contradicción con #627 F1) | 2 | `INF` | modificar |
| `30` | E4.12 Ensayo integral de recuperación y equivalencia | 2 | `INF / TRA` | modificar |
| `31` | Inicialización segura de SQLite | 5 | `Sin área (Infra/BD)` | pendiente de decisión |
| `32` | Ejecución segura con Podman rootless | 4 | `Sin área (Infra)` | pendiente de decisión |
| `33` | D′ simplificada (modelo único aprobado en #627 F2) | 5 | `PLA` | conservar |
| `34` | INFRA-TEST-01: entorno TEST reproducible | 2 | `Sin área (Infra/Test)` | pendiente de decisión |
| `35` | DEPLOY-TAGS-01: despliegue mediante tags de GitHub | 1 | `Sin área (Infra/Deploy)` | pendiente de decisión |
| `36` | REPARTO-MENSUAL: reparto mensual asistido (afectado por #627 F2) | 1 | `PLA` | modificar |
| `37` | REGISTRO-COORDINADO: registro coordinado con transferencia o anticipo | 3 | `MOV / ANT` | conservar |
| `38` | E4.9b: cierre de validación operativa con recálculo vivo (alineada con #627 F1) | 3 | `INF` | conservar |
| `39` | Devoluciones de compras (encapsuladas según #627 F3) | 1 | `MOV / COM / PLA / CMP` | modificar |

## 3. Esqueleto del ledger

Total de filas registradas: **397** (261 ficheros `specs/`, 2 ficheros `docs/`, 92 issues, 10 decisiones clave en `#627`, 16 grupos de código en `apps/`, 16 grupos de pruebas en `apps/` y `tests/`).

| Fuente | Área | Tipo | Revisión | Evidencia | Estado | Destino | Notas |
| --- | --- | --- | --- | --- | --- | --- | --- |
| specs/01-saldos-control-brainstorming.md | SAL | brainstorming | `bbdbe2ef` | `specs/01-saldos-control-brainstorming.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/01-saldos-control-progress.md | SAL | progress | `bbdbe2ef` | `specs/01-saldos-control-progress.md:L1` | pendiente | conservar | Estado declarado: no declarado. |
| specs/01-saldos-control-specification.md | SAL | specification | `bbdbe2ef` | `specs/01-saldos-control-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/01-saldos-control-testplan.md | SAL | testplan | `bbdbe2ef` | `specs/01-saldos-control-testplan.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/02-clasificacion-brainstorming.md | CLA | brainstorming | `bbdbe2ef` | `specs/02-clasificacion-brainstorming.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/02-clasificacion-progress.md | CLA | progress | `bbdbe2ef` | `specs/02-clasificacion-progress.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/02-clasificacion-specification.md | CLA | specification | `bbdbe2ef` | `specs/02-clasificacion-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/02-clasificacion-testplan.md | CLA | testplan | `bbdbe2ef` | `specs/02-clasificacion-testplan.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/03-ciclos-financiados-brainstorming.md | CIC | brainstorming | `bbdbe2ef` | `specs/03-ciclos-financiados-brainstorming.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/03-ciclos-financiados-progress.md | CIC | progress | `bbdbe2ef` | `specs/03-ciclos-financiados-progress.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/03-ciclos-financiados-specification.md | CIC | specification | `bbdbe2ef` | `specs/03-ciclos-financiados-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/03-ciclos-financiados-testplan.md | CIC | testplan | `bbdbe2ef` | `specs/03-ciclos-financiados-testplan.md:L2` | pendiente | conservar | Estado declarado: no declarado. |
| specs/04-movimientos-brainstorming.md | MOV | brainstorming | `bbdbe2ef` | `specs/04-movimientos-brainstorming.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/04-movimientos-progress.md | MOV | progress | `bbdbe2ef` | `specs/04-movimientos-progress.md:L5` | pendiente | conservar | Estado declarado: vigente. |
| specs/04-movimientos-specification.md | MOV | specification | `bbdbe2ef` | `specs/04-movimientos-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/04-movimientos-testplan.md | MOV | testplan | `bbdbe2ef` | `specs/04-movimientos-testplan.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/05-transferencias-referencias-brainstorming.md | MOV / ANT / CMP / VIA / EVE / VEH | brainstorming | `bbdbe2ef` | `specs/05-transferencias-referencias-brainstorming.md:L2` | pendiente | modificar | Estado declarado: vigente. |
| specs/05-transferencias-referencias-progress.md | MOV / ANT / CMP / VIA / EVE / VEH | progress | `bbdbe2ef` | `specs/05-transferencias-referencias-progress.md:L2` | pendiente | modificar | Estado declarado: vigente. |
| specs/05-transferencias-referencias-specification.md | MOV / ANT / CMP / VIA / EVE / VEH | specification | `bbdbe2ef` | `specs/05-transferencias-referencias-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/05-transferencias-referencias-testplan.md | MOV / ANT / CMP / VIA / EVE / VEH | testplan | `bbdbe2ef` | `specs/05-transferencias-referencias-testplan.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/06-deuda-brainstorming.md | DEU | brainstorming | `bbdbe2ef` | `specs/06-deuda-brainstorming.md:L2` | cubierta | conservar | Estado declarado: vigente. Cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`. |
| specs/06-deuda-progress.md | DEU | progress | `bbdbe2ef` | `specs/06-deuda-progress.md:L3` | cubierta | conservar | Estado declarado: vigente. Cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`. |
| specs/06-deuda-specification.md | DEU | specification | `bbdbe2ef` | `specs/06-deuda-specification.md:L2` | cubierta | conservar | Estado declarado: vigente. Cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`. |
| specs/06-deuda-testplan.md | DEU | testplan | `bbdbe2ef` | `specs/06-deuda-testplan.md:L3` | cubierta | conservar | Estado declarado: vigente. Cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`. |
| specs/07-ciclos-operacion-brainstorming.md | CIC | brainstorming | `bbdbe2ef` | `specs/07-ciclos-operacion-brainstorming.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/07-ciclos-operacion-progress.md | CIC | progress | `bbdbe2ef` | `specs/07-ciclos-operacion-progress.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/07-ciclos-operacion-specification.md | CIC | specification | `bbdbe2ef` | `specs/07-ciclos-operacion-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/07-ciclos-operacion-testplan.md | CIC | testplan | `bbdbe2ef` | `specs/07-ciclos-operacion-testplan.md:L5` | pendiente | conservar | Estado declarado: no declarado. |
| specs/08-presupuestos-brainstorming.md | PLA | brainstorming | `bbdbe2ef` | `specs/08-presupuestos-brainstorming.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/08-presupuestos-progress.md | PLA | progress | `bbdbe2ef` | `specs/08-presupuestos-progress.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/08-presupuestos-specification.md | PLA | specification | `bbdbe2ef` | `specs/08-presupuestos-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/08-presupuestos-testplan.md | PLA | testplan | `bbdbe2ef` | `specs/08-presupuestos-testplan.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/09-plan-ciclo-brainstorming.md | PLA | brainstorming | `bbdbe2ef` | `specs/09-plan-ciclo-brainstorming.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/09-plan-ciclo-progress.md | PLA | progress | `bbdbe2ef` | `specs/09-plan-ciclo-progress.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/09-plan-ciclo-specification.md | PLA | specification | `bbdbe2ef` | `specs/09-plan-ciclo-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/09-plan-ciclo-testplan.md | PLA | testplan | `bbdbe2ef` | `specs/09-plan-ciclo-testplan.md:L3` | pendiente | modificar | Estado declarado: no declarado. |
| specs/10-plan-anual-brainstorming.md | PLA | brainstorming | `bbdbe2ef` | `specs/10-plan-anual-brainstorming.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/10-plan-anual-progress.md | PLA | progress | `bbdbe2ef` | `specs/10-plan-anual-progress.md:L4` | pendiente | modificar | Estado declarado: no declarado. |
| specs/10-plan-anual-specification.md | PLA | specification | `bbdbe2ef` | `specs/10-plan-anual-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/10-plan-anual-testplan.md | PLA | testplan | `bbdbe2ef` | `specs/10-plan-anual-testplan.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/11-nomina-prevision-brainstorming.md | NOM | brainstorming | `bbdbe2ef` | `specs/11-nomina-prevision-brainstorming.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/11-nomina-prevision-progress.md | NOM | progress | `bbdbe2ef` | `specs/11-nomina-prevision-progress.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/11-nomina-prevision-specification.md | NOM | specification | `bbdbe2ef` | `specs/11-nomina-prevision-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. Recuperado parcialmente en `requirements/nomina.md` (`NOM-001..011`, `NOM-014`, incluido 1:1 en `NOM-006`; `NOM-012` pendiente; `NOM-013` retirado). |
| specs/11-nomina-prevision-testplan.md | NOM | testplan | `bbdbe2ef` | `specs/11-nomina-prevision-testplan.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/12-flujo-mensual-brainstorming.md | INF | brainstorming | `bbdbe2ef` | `specs/12-flujo-mensual-brainstorming.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/12-flujo-mensual-progress.md | INF | progress | `bbdbe2ef` | `specs/12-flujo-mensual-progress.md:L1` | pendiente | conservar | Estado declarado: no declarado. |
| specs/12-flujo-mensual-specification.md | INF | specification | `bbdbe2ef` | `specs/12-flujo-mensual-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/12-flujo-mensual-testplan.md | INF | testplan | `bbdbe2ef` | `specs/12-flujo-mensual-testplan.md:L1` | pendiente | conservar | Estado declarado: no declarado. |
| specs/13-anticipos-brainstorming.md | ANT | brainstorming | `bbdbe2ef` | `specs/13-anticipos-brainstorming.md:L2` | pendiente | conservar | Estado declarado: no declarado. |
| specs/13-anticipos-progress.md | ANT | progress | `bbdbe2ef` | `specs/13-anticipos-progress.md:L13` | pendiente | conservar | Estado declarado: vigente. |
| specs/13-anticipos-specification.md | ANT | specification | `bbdbe2ef` | `specs/13-anticipos-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/13-anticipos-testplan.md | ANT | testplan | `bbdbe2ef` | `specs/13-anticipos-testplan.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/14-compartidos-brainstorming.md | CMP | brainstorming | `bbdbe2ef` | `specs/14-compartidos-brainstorming.md:L2` | pendiente | modificar | Estado declarado: no declarado. |
| specs/14-compartidos-enmienda-01.md | CMP | enmienda | `bbdbe2ef` | `specs/14-compartidos-enmienda-01.md:L3` | pendiente | modificar | Estado declarado: enmendado. |
| specs/14-compartidos-enmienda-02.md | CMP | enmienda | `bbdbe2ef` | `specs/14-compartidos-enmienda-02.md:L3` | pendiente | modificar | Estado declarado: enmendado. |
| specs/14-compartidos-progress.md | CMP | progress | `bbdbe2ef` | `specs/14-compartidos-progress.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/14-compartidos-specification.md | CMP | specification | `bbdbe2ef` | `specs/14-compartidos-specification.md:L12` | pendiente | modificar | Estado declarado: vigente. |
| specs/14-compartidos-testplan.md | CMP | testplan | `bbdbe2ef` | `specs/14-compartidos-testplan.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/15-vehiculos-itv-brainstorming.md | VEH | brainstorming | `bbdbe2ef` | `specs/15-vehiculos-itv-brainstorming.md:L2` | pendiente | conservar | Estado declarado: no declarado. |
| specs/15-vehiculos-itv-progress.md | VEH | progress | `bbdbe2ef` | `specs/15-vehiculos-itv-progress.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/15-vehiculos-itv-specification.md | VEH | specification | `bbdbe2ef` | `specs/15-vehiculos-itv-specification.md:L2` | pendiente | conservar | Estado declarado: vigente. |
| specs/15-vehiculos-itv-testplan.md | VEH | testplan | `bbdbe2ef` | `specs/15-vehiculos-itv-testplan.md:L1` | pendiente | conservar | Estado declarado: no declarado. |
| specs/16-revision-comida-brainstorming.md | COM | brainstorming | `bbdbe2ef` | `specs/16-revision-comida-brainstorming.md:L3` | parcial | conservar | Estado declarado: no declarado. Parcialmente cubierta en `main` (`b6a4f0b`) mediante `MOV-006/008/009/013..015/019/020`, `REF-011/012/014`, `INF-011` e `INF-012` (`COM` retirada como área independiente); pendiente la conciliación de movimientos (`specs/21`) y los indicadores de `PLA` (financiación, presupuestos, margen y previsión). |
| specs/16-revision-comida-progress.md | COM | progress | `bbdbe2ef` | `specs/16-revision-comida-progress.md:L3` | parcial | conservar | Estado declarado: no declarado. Parcialmente cubierta en `main` (`b6a4f0b`) mediante `MOV-006/008/009/013..015/019/020`, `REF-011/012/014`, `INF-011` e `INF-012` (`COM` retirada como área independiente); pendiente la conciliación de movimientos (`specs/21`) y los indicadores de `PLA` (financiación, presupuestos, margen y previsión). |
| specs/16-revision-comida-specification.md | COM | specification | `bbdbe2ef` | `specs/16-revision-comida-specification.md:L3` | parcial | conservar | Estado declarado: no declarado. Parcialmente cubierta en `main` (`b6a4f0b`) mediante `MOV-006/008/009/013..015/019/020`, `REF-011/012/014`, `INF-011` e `INF-012` (`COM` retirada como área independiente); pendiente la conciliación de movimientos (`specs/21`) y los indicadores de `PLA` (financiación, presupuestos, margen y previsión). |
| specs/16-revision-comida-testplan.md | COM | testplan | `bbdbe2ef` | `specs/16-revision-comida-testplan.md:L3` | parcial | conservar | Estado declarado: no declarado. Parcialmente cubierta en `main` (`b6a4f0b`) mediante `MOV-006/008/009/013..015/019/020`, `REF-011/012/014`, `INF-011` e `INF-012` (`COM` retirada como área independiente); pendiente la conciliación de movimientos (`specs/21`) y los indicadores de `PLA` (financiación, presupuestos, margen y previsión). |
| specs/17-e44-deuda-completa-brainstorming.md | DEU | brainstorming | `bbdbe2ef` | `specs/17-e44-deuda-completa-brainstorming.md:L3` | parcial | conservar | Estado declarado: no declarado. Parcialmente cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`; pendientes la conciliación de deuda (`specs/21`) y los campos históricos `R5` diferidos a `TRA`. |
| specs/17-e44-deuda-completa-progress.md | DEU | progress | `bbdbe2ef` | `specs/17-e44-deuda-completa-progress.md:L3` | parcial | conservar | Estado declarado: no declarado. Parcialmente cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`; pendientes la conciliación de deuda (`specs/21`) y los campos históricos `R5` diferidos a `TRA`. |
| specs/17-e44-deuda-completa-specification.md | DEU | specification | `bbdbe2ef` | `specs/17-e44-deuda-completa-specification.md:L3` | parcial | conservar | Estado declarado: vigente. Parcialmente cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`; pendientes la conciliación de deuda (`specs/21`) y los campos históricos `R5` diferidos a `TRA`. |
| specs/17-e44-deuda-completa-testplan.md | DEU | testplan | `bbdbe2ef` | `specs/17-e44-deuda-completa-testplan.md:L3` | parcial | conservar | Estado declarado: vigente. Parcialmente cubierta en `main` (`3cf7f29`) mediante `DEU-001..010` y `MOV-006/008/013..015`; pendientes la conciliación de deuda (`specs/21`) y los campos históricos `R5` diferidos a `TRA`. |
| specs/19-instrumentos-compras-inversion-brainstorming.md | INV | brainstorming | `bbdbe2ef` | `specs/19-instrumentos-compras-inversion-brainstorming.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/19-instrumentos-compras-inversion-progress.md | INV | progress | `bbdbe2ef` | `specs/19-instrumentos-compras-inversion-progress.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/19-instrumentos-compras-inversion-specification.md | INV | specification | `bbdbe2ef` | `specs/19-instrumentos-compras-inversion-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/19-instrumentos-compras-inversion-testplan.md | INV | testplan | `bbdbe2ef` | `specs/19-instrumentos-compras-inversion-testplan.md:L4` | pendiente | conservar | Estado declarado: vigente. |
| specs/20-historico-precontrol-brainstorming.md | INF / TRA | brainstorming | `bbdbe2ef` | `specs/20-historico-precontrol-brainstorming.md:L3` | pendiente | modificar | Estado declarado: no declarado. |
| specs/20-historico-precontrol-progress.md | INF / TRA | progress | `bbdbe2ef` | `specs/20-historico-precontrol-progress.md:L1` | pendiente | modificar | Estado declarado: no declarado. |
| specs/20-historico-precontrol-specification.md | INF / TRA | specification | `bbdbe2ef` | `specs/20-historico-precontrol-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/20-historico-precontrol-testplan.md | INF / TRA | testplan | `bbdbe2ef` | `specs/20-historico-precontrol-testplan.md:L5` | pendiente | modificar | Estado declarado: vigente. |
| specs/21-pendientes-conciliacion-brainstorming.md | INF / ANT / CMP / MOV / DEU | brainstorming | `bbdbe2ef` | `specs/21-pendientes-conciliacion-brainstorming.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/21-pendientes-conciliacion-progress.md | INF / ANT / CMP / MOV / DEU | progress | `bbdbe2ef` | `specs/21-pendientes-conciliacion-progress.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/21-pendientes-conciliacion-specification.md | INF / ANT / CMP / MOV / DEU | specification | `bbdbe2ef` | `specs/21-pendientes-conciliacion-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/21-pendientes-conciliacion-testplan.md | INF / ANT / CMP / MOV / DEU | testplan | `bbdbe2ef` | `specs/21-pendientes-conciliacion-testplan.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/22-ventas-posicion-broker-brainstorming.md | INV | brainstorming | `bbdbe2ef` | `specs/22-ventas-posicion-broker-brainstorming.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/22-ventas-posicion-broker-progress.md | INV | progress | `bbdbe2ef` | `specs/22-ventas-posicion-broker-progress.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/22-ventas-posicion-broker-specification.md | INV | specification | `bbdbe2ef` | `specs/22-ventas-posicion-broker-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/22-ventas-posicion-broker-testplan.md | INV | testplan | `bbdbe2ef` | `specs/22-ventas-posicion-broker-testplan.md:L5` | pendiente | conservar | Estado declarado: vigente. |
| specs/23-e43-known-issues.md | INV | documento raíz | `bbdbe2ef` | `specs/23-e43-known-issues.md:L5` | pendiente | conservar | Estado declarado: no declarado. |
| specs/23-e43-qa-final.md | INV | documento raíz | `bbdbe2ef` | `specs/23-e43-qa-final.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/23-e43-valoracion-resultados-brainstorming.md | INV | brainstorming | `bbdbe2ef` | `specs/23-e43-valoracion-resultados-brainstorming.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/23-e43-valoracion-resultados-progress.md | INV | progress | `bbdbe2ef` | `specs/23-e43-valoracion-resultados-progress.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/23-e43-valoracion-resultados-specification.md | INV | specification | `bbdbe2ef` | `specs/23-e43-valoracion-resultados-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/23-e43-valoracion-resultados-testplan.md | INV | testplan | `bbdbe2ef` | `specs/23-e43-valoracion-resultados-testplan.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/24-e46-consumer-readiness.md | INF | documento raíz | `bbdbe2ef` | `specs/24-e46-consumer-readiness.md:L3` | pendiente | modificar | Estado declarado: no declarado. |
| specs/24-e46-resumen-inicio-brainstorming.md | INF | brainstorming | `bbdbe2ef` | `specs/24-e46-resumen-inicio-brainstorming.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/24-e46-resumen-inicio-specification.md | INF | specification | `bbdbe2ef` | `specs/24-e46-resumen-inicio-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/24-e46-resumen-inicio-testplan.md | INF | testplan | `bbdbe2ef` | `specs/24-e46-resumen-inicio-testplan.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/25-e47-resumen-anual-specification.md | INF | specification | `bbdbe2ef` | `specs/25-e47-resumen-anual-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/25-e47-resumen-anual-testplan.md | INF | testplan | `bbdbe2ef` | `specs/25-e47-resumen-anual-testplan.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/26-e48-precierre-brainstorming.md | INF | brainstorming | `bbdbe2ef` | `specs/26-e48-precierre-brainstorming.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/26-e48-precierre-specification.md | INF | specification | `bbdbe2ef` | `specs/26-e48-precierre-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/26-e48-precierre-testplan.md | INF | testplan | `bbdbe2ef` | `specs/26-e48-precierre-testplan.md:L5` | pendiente | conservar | Estado declarado: vigente. |
| specs/27-e49-cierre-financiero-brainstorming.md | INF | brainstorming | `bbdbe2ef` | `specs/27-e49-cierre-financiero-brainstorming.md:L3` | pendiente | modificar | Estado declarado: no declarado. Se retira fotografía persistida; se recuperan validación, consistencia y controles (#627 F1, #547/#548). |
| specs/27-e49-cierre-financiero-specification.md | INF | specification | `bbdbe2ef` | `specs/27-e49-cierre-financiero-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. Se retira fotografía persistida; se recuperan validación, consistencia y controles (#627 F1, #547/#548). |
| specs/27-e49-cierre-financiero-testplan.md | INF | testplan | `bbdbe2ef` | `specs/27-e49-cierre-financiero-testplan.md:L5` | pendiente | modificar | Estado declarado: vigente. Se retira fotografía persistida; se recuperan pruebas de validación, consistencia y controles (#627 F1, #547/#548). |
| specs/28-e410-reapertura-brainstorming.md | INF | brainstorming | `bbdbe2ef` | `specs/28-e410-reapertura-brainstorming.md:L4` | pendiente | modificar | Estado declarado: vigente. Se retira reapertura y fotografía; se recuperan reglas de rectificación, consistencia y controles (#627 F1, #547/#548). |
| specs/28-e410-reapertura-specification.md | INF | specification | `bbdbe2ef` | `specs/28-e410-reapertura-specification.md:L4` | pendiente | modificar | Estado declarado: vigente. Se retira reapertura y fotografía; se recuperan reglas de rectificación, consistencia y controles (#627 F1, #547/#548). |
| specs/28-e410-reapertura-testplan.md | INF | testplan | `bbdbe2ef` | `specs/28-e410-reapertura-testplan.md:L4` | pendiente | modificar | Estado declarado: vigente. Se retira reapertura y fotografía; se recuperan pruebas de rectificación, consistencia y controles (#627 F1, #547/#548). |
| specs/29-e411-fotografias-specification.md | INF | specification | `bbdbe2ef` | `specs/29-e411-fotografias-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. Se retira fotografía persistida; se recuperan reglas de consulta/validación y consistencia de periodos (#627 F1, #547/#548). |
| specs/29-e411-fotografias-testplan.md | INF | testplan | `bbdbe2ef` | `specs/29-e411-fotografias-testplan.md:L5` | pendiente | modificar | Estado declarado: vigente. Se retira fotografía persistida; se recuperan pruebas de consulta/validación y consistencia de periodos (#627 F1, #547/#548). |
| specs/30-e412-recuperacion-specification.md | INF / TRA | specification | `bbdbe2ef` | `specs/30-e412-recuperacion-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/30-e412-recuperacion-testplan.md | INF / TRA | testplan | `bbdbe2ef` | `specs/30-e412-recuperacion-testplan.md:L5` | pendiente | modificar | Estado declarado: vigente. |
| specs/31-sqlite-produccion-brainstorming.md | Sin área (Infra/BD) | brainstorming | `bbdbe2ef` | `specs/31-sqlite-produccion-brainstorming.md:L2` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/31-sqlite-produccion-enmienda-01.md | Sin área (Infra/BD) | enmienda | `bbdbe2ef` | `specs/31-sqlite-produccion-enmienda-01.md:L3` | pendiente | pendiente de decisión | Estado declarado: enmendado. |
| specs/31-sqlite-produccion-progress.md | Sin área (Infra/BD) | progress | `bbdbe2ef` | `specs/31-sqlite-produccion-progress.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/31-sqlite-produccion-specification.md | Sin área (Infra/BD) | specification | `bbdbe2ef` | `specs/31-sqlite-produccion-specification.md:L2` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/31-sqlite-produccion-testplan.md | Sin área (Infra/BD) | testplan | `bbdbe2ef` | `specs/31-sqlite-produccion-testplan.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/32-ejecucion-rootless-brainstorming.md | Sin área (Infra) | brainstorming | `bbdbe2ef` | `specs/32-ejecucion-rootless-brainstorming.md:L2` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/32-ejecucion-rootless-progress.md | Sin área (Infra) | progress | `bbdbe2ef` | `specs/32-ejecucion-rootless-progress.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/32-ejecucion-rootless-specification.md | Sin área (Infra) | specification | `bbdbe2ef` | `specs/32-ejecucion-rootless-specification.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/32-ejecucion-rootless-testplan.md | Sin área (Infra) | testplan | `bbdbe2ef` | `specs/32-ejecucion-rootless-testplan.md:L19` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/33-dprima-simplificada-brainstorming.md | PLA | brainstorming | `bbdbe2ef` | `specs/33-dprima-simplificada-brainstorming.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/33-dprima-simplificada-enmienda-01.md | PLA | enmienda | `bbdbe2ef` | `specs/33-dprima-simplificada-enmienda-01.md:L3` | pendiente | conservar | Estado declarado: enmendado. |
| specs/33-dprima-simplificada-progress.md | PLA | progress | `bbdbe2ef` | `specs/33-dprima-simplificada-progress.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/33-dprima-simplificada-specification.md | PLA | specification | `bbdbe2ef` | `specs/33-dprima-simplificada-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/33-dprima-simplificada-testplan.md | PLA | testplan | `bbdbe2ef` | `specs/33-dprima-simplificada-testplan.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/34-infra-test-01-specification.md | Sin área (Infra/Test) | specification | `bbdbe2ef` | `specs/34-infra-test-01-specification.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/34-infra-test-01-testplan.md | Sin área (Infra/Test) | testplan | `bbdbe2ef` | `specs/34-infra-test-01-testplan.md:L5` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/35-deploy-tags-01-specification.md | Sin área (Infra/Deploy) | specification | `bbdbe2ef` | `specs/35-deploy-tags-01-specification.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/36-reparto-mensual-asistido-presupuestos-specification.md | PLA | specification | `bbdbe2ef` | `specs/36-reparto-mensual-asistido-presupuestos-specification.md:L3` | pendiente | modificar | Estado declarado: vigente. |
| specs/37-registro-coordinado-gastos-progress.md | MOV / ANT | progress | `bbdbe2ef` | `specs/37-registro-coordinado-gastos-progress.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/37-registro-coordinado-gastos-specification.md | MOV / ANT | specification | `bbdbe2ef` | `specs/37-registro-coordinado-gastos-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/37-registro-coordinado-gastos-testplan.md | MOV / ANT | testplan | `bbdbe2ef` | `specs/37-registro-coordinado-gastos-testplan.md:L6` | pendiente | conservar | Estado declarado: no declarado. |
| specs/38-e49b-cierre-validacion-interfaces.md | INF | specification | `bbdbe2ef` | `specs/38-e49b-cierre-validacion-interfaces.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/38-e49b-cierre-validacion-progress.md | INF | progress | `bbdbe2ef` | `specs/38-e49b-cierre-validacion-progress.md:L3` | pendiente | conservar | Estado declarado: no declarado. |
| specs/38-e49b-cierre-validacion-specification.md | INF | specification | `bbdbe2ef` | `specs/38-e49b-cierre-validacion-specification.md:L3` | pendiente | conservar | Estado declarado: vigente. |
| specs/39-devoluciones-compras-specification.md | MOV / COM / PLA / CMP | specification | `bbdbe2ef` | `specs/39-devoluciones-compras-specification.md:L3` | parcial | modificar | Estado declarado: vigente. Parcialmente cubierta en `main` (`b6a4f0b`) mediante `MOV-003/005/006/007/009/013..015/017..020`, `CMP-001/002/006..009`, `INF-003/007/010..012`, `PLA-003`, `REF-005/011/012/014` y `CLA-001` (`COM` retirada como área independiente); pendiente el efecto sobre consumo frente a `Presupuesto` en `PLA` (`PLA-003`). |
| specs/README.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/README.md:L10` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/automated-checks.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/automated-checks.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/backlog/dt6-t-bkp-encargo.md | ADM / SEG | backlog | `bbdbe2ef` | `specs/backlog/dt6-t-bkp-encargo.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/backlog/master-backlog-2026-11-03.md | Transversal | backlog | `bbdbe2ef` | `specs/backlog/master-backlog-2026-11-03.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/backlog/registro-coordinado-gastos.md | MOV / ANT | backlog | `bbdbe2ef` | `specs/backlog/registro-coordinado-gastos.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/backlog/reparto-mensual-asistido-presupuestos.md | PLA | backlog | `bbdbe2ef` | `specs/backlog/reparto-mensual-asistido-presupuestos.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/bootstrap.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/bootstrap.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/context-files.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/context-files.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/epic-board.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/epic-board.md:L2` | pendiente | pendiente de decisión | Estado declarado: obsoleto. |
| specs/fixtures/e4.1/README.md | INV | fixture | `bbdbe2ef` | `specs/fixtures/e4.1/README.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/functional-reference-v5.11.md | Transversal (18 áreas; sin Garantías) | documento raíz | `bbdbe2ef` | `specs/functional-reference-v5.11.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/guidelines/architecture.md | Transversal (Arquitectura/QA) | guía | `bbdbe2ef` | `specs/guidelines/architecture.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/guidelines/quality.md | Transversal (Arquitectura/QA) | guía | `bbdbe2ef` | `specs/guidelines/quality.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/guidelines/security.md | SEG | guía | `bbdbe2ef` | `specs/guidelines/security.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/guidelines/ui.md | Transversal (UI) | guía | `bbdbe2ef` | `specs/guidelines/ui.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/04-concurrency-diagnostics.md | MOV | investigación | `bbdbe2ef` | `specs/investigations/04-concurrency-diagnostics.md:L2` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/05-r6-diagnostico.md | INF | investigación | `bbdbe2ef` | `specs/investigations/05-r6-diagnostico.md:L2` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/05-r6-instrumentacion.md | INF | investigación | `bbdbe2ef` | `specs/investigations/05-r6-instrumentacion.md:L2` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/32-sqlite-identity-snapshot.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/32-sqlite-identity-snapshot.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ac23-immutable-probe.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/ac23-immutable-probe.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/audit-closure-actas-2026-11-02.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/audit-closure-actas-2026-11-02.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/audit-closure-global-2026-11-02.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/audit-closure-global-2026-11-02.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/audit-spec-resume-2026-11-02.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/audit-spec-resume-2026-11-02.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/aurora-2026-11-16/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/aurora-2026-11-16/README.md:L5` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/aurora-2026-11-16/preview/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/aurora-2026-11-16/preview/README.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/aurora-2026-11-17/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/aurora-2026-11-17/README.md:L6` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/casa-416-identity-audit-2026-11-16.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/casa-416-identity-audit-2026-11-16.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/casa-421-semantica-movimientos-2026-11-16.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/casa-421-semantica-movimientos-2026-11-16.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/decision-planificacion-fuente-e49-2026-11-01.md | INF | investigación | `bbdbe2ef` | `specs/investigations/decision-planificacion-fuente-e49-2026-11-01.md:L4` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/dt5-e48-e49-specification-proposal.md | INF | investigación | `bbdbe2ef` | `specs/investigations/dt5-e48-e49-specification-proposal.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/dt5-write-impact-inventory.md | INF | investigación | `bbdbe2ef` | `specs/investigations/dt5-write-impact-inventory.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/dt6-t-bkp-procedure-2026-10-31.md | ADM / SEG | investigación | `bbdbe2ef` | `specs/investigations/dt6-t-bkp-procedure-2026-10-31.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/dt7-424-analysis-2026-11-16.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-424-analysis-2026-11-16.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/dt7-decision-closure-2026-11-05.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-decision-closure-2026-11-05.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/dt7-decision-sheet-2026-11-10.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-decision-sheet-2026-11-10.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/dt7-evidence-inventory-2026-11-10.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-evidence-inventory-2026-11-10.md:L4` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/dt7-m2-lab-2026-11-10.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-m2-lab-2026-11-10.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/dt7-m5-m8-e45a2-prep-2026-11-10.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-m5-m8-e45a2-prep-2026-11-10.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/dt7-preparation-2026-11-05.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-preparation-2026-11-05.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/dt7-readiness-2026-11-09.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/dt7-readiness-2026-11-09.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e35-fin-neta-adaptation-2026-10-31.md | COM | investigación | `bbdbe2ef` | `specs/investigations/e35-fin-neta-adaptation-2026-10-31.md:L1` | parcial | pendiente de decisión | Estado declarado: no declarado. Parcialmente cubierta en `main` (`b6a4f0b`) para seguimiento y reposiciones de Comida (`MOV-006/008/009/019/020`, `INF-011`, `INF-012`, `SAL-007/008`; `COM` retirada como área independiente); pendiente financiación y presupuestos en `PLA`. |
| specs/investigations/e35-fin-neta-spec-delta-2026-11-01.md | COM | investigación | `bbdbe2ef` | `specs/investigations/e35-fin-neta-spec-delta-2026-11-01.md:L5` | parcial | pendiente de decisión | Estado declarado: no declarado. Parcialmente cubierta en `main` (`b6a4f0b`) para seguimiento y reposiciones de Comida (`MOV-006/008/009/019/020`, `INF-011`, `INF-012`, `SAL-007/008`; `COM` retirada como área independiente); pendiente financiación y presupuestos en `PLA`. |
| specs/investigations/e410-acceptance-2026-11-06.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e410-acceptance-2026-11-06.md:L10` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e410-dev-authorization-package-2026-11-05.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e410-dev-authorization-package-2026-11-05.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e410-dev-package-proposal-2026-11-05.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e410-dev-package-proposal-2026-11-05.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e410-preparation-2026-11-05.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e410-preparation-2026-11-05.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/e410-reapertura-analysis-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e410-reapertura-analysis-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e410-spec28-approval-2026-11-05.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e410-spec28-approval-2026-11-05.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e411-ac09-18-3-b-decision-2026-11-09.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e411-ac09-18-3-b-decision-2026-11-09.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e411-ac09-option-b-dev-2026-11-10.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e411-ac09-option-b-dev-2026-11-10.md:L15` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e411-acceptance-2026-11-07.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e411-acceptance-2026-11-07.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e411-dev-package-2026-11-06.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e411-dev-package-2026-11-06.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e411-fotografias-scope-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e411-fotografias-scope-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e412-d04-d08-prepared-2026-11-10.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e412-d04-d08-prepared-2026-11-10.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e412-f1-approvals-2026-11-10.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e412-f1-approvals-2026-11-10.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e412-f1-decision-dossier-2026-11-09.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e412-f1-decision-dossier-2026-11-09.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e412-f1-package-2026-11-09.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e412-f1-package-2026-11-09.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e412-recovery-requirements-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e412-recovery-requirements-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e45-amendment-c1-c8-2026-11-04.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/e45-amendment-c1-c8-2026-11-04.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e45-contract-proposals-2026-11-09.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/e45-contract-proposals-2026-11-09.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e45-dev-readiness-2026-11-04.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/e45-dev-readiness-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e45-qa-ac48-59-2026-11-04.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/e45-qa-ac48-59-2026-11-04.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e45-readiness-2026-11-04.md | INF / TRA | investigación | `bbdbe2ef` | `specs/investigations/e45-readiness-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e47-annual-inventory-2026-11-03.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e47-annual-inventory-2026-11-03.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e47-dev25-package-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e47-dev25-package-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e49-decision-brief-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e49-decision-brief-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e49-dev-authorization-package-2026-11-03.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e49-dev-authorization-package-2026-11-03.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e49-execution-package-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e49-execution-package-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/e49-t1-amendment-2026-11-04.md | INF | investigación | `bbdbe2ef` | `specs/investigations/e49-t1-amendment-2026-11-04.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-g1-qa-2026-11-10.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/graphite-g1-qa-2026-11-10.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/README.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README-graphite-final.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README-graphite-final.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README-integracion.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README-integracion.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README-movimientos.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README-movimientos.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/README.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/catalogo-temas-tokens.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/catalogo-temas-tokens.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/incremento-1-bloqueo.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/incremento-1-bloqueo.md:L4` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/incremento-1-propuesta.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/incremento-1-propuesta.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/inventario-componentes.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/inventario-componentes.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/plan-integracion-visual.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/plan-integracion-visual.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/qa-graphite-final.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/qa-graphite-final.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/qa-movimientos.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/qa-movimientos.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/qa-report.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/qa-report.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/riesgos-accesibilidad-compatibilidad.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/graphite-lime-design-2026-11-10/phase-c/candidates/riesgos-accesibilidad-compatibilidad.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/infra-test-01-infra-handoff-2026-11-04.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/infra-test-01-infra-handoff-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/infra-test-ft-package-2026-11-07.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/infra-test-ft-package-2026-11-07.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/pendientes-readonly-2026-10-31.md | INF / Transversal | investigación | `bbdbe2ef` | `specs/investigations/pendientes-readonly-2026-10-31.md:L8` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/restore-v19-v20-linux-2026-10-31.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/restore-v19-v20-linux-2026-10-31.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/rootless-schema-upgrade-2026-10-31.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/rootless-schema-upgrade-2026-10-31.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/spec-audit-tracker.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/spec-audit-tracker.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/spec-decision-queue-2026-11-04.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/spec-decision-queue-2026-11-04.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/spec17-m1-m2-proposal-2026-11-02.md | DEU | investigación | `bbdbe2ef` | `specs/investigations/spec17-m1-m2-proposal-2026-11-02.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/spec37-d1-d10-decision-dossier-2026-11-16.md | MOV / ANT | investigación | `bbdbe2ef` | `specs/investigations/spec37-d1-d10-decision-dossier-2026-11-16.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/spec37-dev-increments-2026-11-16.md | MOV / ANT | investigación | `bbdbe2ef` | `specs/investigations/spec37-dev-increments-2026-11-16.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/sqlite-b3-sequence.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/sqlite-b3-sequence.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/sqlite-b3-short-read-2026-11-04.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/sqlite-b3-short-read-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/sqlite-early-timeout.md | Sin área (Infra/Auditoría) | investigación | `bbdbe2ef` | `specs/investigations/sqlite-early-timeout.md:L2` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1a-progress.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1a-progress.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1a-qa.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1a-qa.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1a-testplan.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1a-testplan.md:L5` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1b.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1b.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1c.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1c.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1d.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1d.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1e.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1e.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-1f.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-1f.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-casa-pendientes-semantica.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-casa-pendientes-semantica.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-dev04-package-2026-11-06.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-dev04-package-2026-11-06.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-dev06-package-2026-11-07.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-dev06-package-2026-11-07.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-dev07-package-2026-11-07.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-dev07-package-2026-11-07.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-evolution-2026-11-04.md | Transversal (UI) | investigación | `bbdbe2ef` | `specs/investigations/ui-evolution-2026-11-04.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/investigations/ui-light-hybrid-final-2026-11-09/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/ui-light-hybrid-final-2026-11-09/README.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-light-hybrid-final-2026-11-09/final/README.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/ui-light-hybrid-final-2026-11-09/final/README.md:L3` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-light-hybrid-final-2026-11-09/final/qa-report.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/ui-light-hybrid-final-2026-11-09/final/qa-report.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/investigations/ui-light-hybrid-final-2026-11-09/final/tokens.md | Transversal | investigación | `bbdbe2ef` | `specs/investigations/ui-light-hybrid-final-2026-11-09/final/tokens.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/methodology/approvals.md | Sin área (Metodología/Proyecto) | metodología | `bbdbe2ef` | `specs/methodology/approvals.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/methodology/ci-policy.md | Sin área (Metodología/Proyecto) | metodología | `bbdbe2ef` | `specs/methodology/ci-policy.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/methodology/identifier-convention.md | Sin área (Metodología/Proyecto) | metodología | `bbdbe2ef` | `specs/methodology/identifier-convention.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/methodology/identifier-index.md | Sin área (Metodología/Proyecto) | metodología | `bbdbe2ef` | `specs/methodology/identifier-index.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/methodology/myfinanzas-coordination.md | Sin área (Metodología/Proyecto) | metodología | `bbdbe2ef` | `specs/methodology/myfinanzas-coordination.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/project-rules.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/project-rules.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/project.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/project.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/roadmap.md | Sin área (Metodología/Proyecto) | documento raíz | `bbdbe2ef` | `specs/roadmap.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/setup-progress.md | Sin área (Metodología/Proyecto) | progress | `bbdbe2ef` | `specs/setup-progress.md:L1` | pendiente | pendiente de decisión | Estado declarado: no declarado. |
| specs/sqlite-startup-concurrency.md | Sin área (Infra/BD) | documento raíz | `bbdbe2ef` | `specs/sqlite-startup-concurrency.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| specs/ui-specification.md | Transversal (UI) | specification | `bbdbe2ef` | `specs/ui-specification.md:L3` | pendiente | pendiente de decisión | Estado declarado: vigente. |
| docs/CLAUDE_CODE.md | Sin área (Metodología/Uso) | documentación | `bbdbe2ef` | `docs/CLAUDE_CODE.md:L1` | pendiente | retirar | Guía operativa local de V1; estado declarado: no declarado. |
| docs/USAGE_REPORTS.md | Sin área (Metodología/Uso) | documentación | `bbdbe2ef` | `docs/USAGE_REPORTS.md:L1` | pendiente | retirar | Guía operativa local de V1; estado declarado: no declarado. |
| Issue #267 (https://github.com/jmartinlabs/myfinanzas-app/issues/267) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/267` | pendiente | pendiente de decisión | Issue #267 [CLOSED]. |
| Issue #276 (https://github.com/jmartinlabs/myfinanzas-app/issues/276) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/276` | pendiente | pendiente de decisión | Issue #276 [CLOSED]. |
| Issue #400 (https://github.com/jmartinlabs/myfinanzas-app/issues/400) | Sin área (CI/E2E) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/400` | pendiente | pendiente de decisión | Issue #400 [CLOSED]. |
| Issue #402 (https://github.com/jmartinlabs/myfinanzas-app/issues/402) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/402` | pendiente | pendiente de decisión | Issue #402 [CLOSED]. |
| Issue #405 (https://github.com/jmartinlabs/myfinanzas-app/issues/405) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/405` | pendiente | pendiente de decisión | Issue #405 [CLOSED]. |
| Issue #406 (https://github.com/jmartinlabs/myfinanzas-app/issues/406) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/406` | pendiente | pendiente de decisión | Issue #406 [CLOSED]. |
| Issue #408 (https://github.com/jmartinlabs/myfinanzas-app/issues/408) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/408` | pendiente | pendiente de decisión | Issue #408 [CLOSED]. |
| Issue #409 (https://github.com/jmartinlabs/myfinanzas-app/issues/409) | PLA | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/409` | pendiente | pendiente de decisión | Issue #409 [CLOSED]. |
| Issue #410 (https://github.com/jmartinlabs/myfinanzas-app/issues/410) | PLA | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/410` | pendiente | pendiente de decisión | Issue #410 [CLOSED]. |
| Issue #411 (https://github.com/jmartinlabs/myfinanzas-app/issues/411) | PLA | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/411` | pendiente | pendiente de decisión | Issue #411 [CLOSED]. |
| Issue #412 (https://github.com/jmartinlabs/myfinanzas-app/issues/412) | MOV / ANT | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/412` | pendiente | pendiente de decisión | Issue #412 [CLOSED]. |
| Issue #413 (https://github.com/jmartinlabs/myfinanzas-app/issues/413) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/413` | pendiente | pendiente de decisión | Issue #413 [CLOSED]. |
| Issue #414 (https://github.com/jmartinlabs/myfinanzas-app/issues/414) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/414` | pendiente | pendiente de decisión | Issue #414 [CLOSED]. |
| Issue #415 (https://github.com/jmartinlabs/myfinanzas-app/issues/415) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/415` | pendiente | pendiente de decisión | Issue #415 [CLOSED]. |
| Issue #416 (https://github.com/jmartinlabs/myfinanzas-app/issues/416) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/416` | pendiente | pendiente de decisión | Issue #416 [CLOSED]. |
| Issue #417 (https://github.com/jmartinlabs/myfinanzas-app/issues/417) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/417` | pendiente | pendiente de decisión | Issue #417 [CLOSED]. |
| Issue #418 (https://github.com/jmartinlabs/myfinanzas-app/issues/418) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/418` | pendiente | pendiente de decisión | Issue #418 [CLOSED]. |
| Issue #419 (https://github.com/jmartinlabs/myfinanzas-app/issues/419) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/419` | pendiente | pendiente de decisión | Issue #419 [CLOSED]. |
| Issue #420 (https://github.com/jmartinlabs/myfinanzas-app/issues/420) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/420` | pendiente | pendiente de decisión | Issue #420 [CLOSED]. |
| Issue #421 (https://github.com/jmartinlabs/myfinanzas-app/issues/421) | MOV / ANT | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/421` | pendiente | pendiente de decisión | Issue #421 [CLOSED]. |
| Issue #422 (https://github.com/jmartinlabs/myfinanzas-app/issues/422) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/422` | pendiente | pendiente de decisión | Issue #422 [CLOSED]. |
| Issue #424 (https://github.com/jmartinlabs/myfinanzas-app/issues/424) | INF | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/424` | pendiente | pendiente de decisión | Issue #424 [CLOSED]. |
| Issue #425 (https://github.com/jmartinlabs/myfinanzas-app/issues/425) | INF | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/425` | pendiente | pendiente de decisión | Issue #425 [OPEN]. |
| Issue #426 (https://github.com/jmartinlabs/myfinanzas-app/issues/426) | TRA | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/426` | pendiente | pendiente de decisión | Issue #426 [OPEN]. |
| Issue #427 (https://github.com/jmartinlabs/myfinanzas-app/issues/427) | INF | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/427` | pendiente | pendiente de decisión | Issue #427 [OPEN]. |
| Issue #428 (https://github.com/jmartinlabs/myfinanzas-app/issues/428) | Sin área (CI/E2E) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/428` | pendiente | pendiente de decisión | Issue #428 [OPEN]. |
| Issue #429 (https://github.com/jmartinlabs/myfinanzas-app/issues/429) | Transversal | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/429` | pendiente | pendiente de decisión | Issue #429 [OPEN]. |
| Issue #430 (https://github.com/jmartinlabs/myfinanzas-app/issues/430) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/430` | pendiente | pendiente de decisión | Issue #430 [CLOSED]. |
| Issue #431 (https://github.com/jmartinlabs/myfinanzas-app/issues/431) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/431` | pendiente | pendiente de decisión | Issue #431 [CLOSED]. |
| Issue #447 (https://github.com/jmartinlabs/myfinanzas-app/issues/447) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/447` | pendiente | pendiente de decisión | Issue #447 [CLOSED]. |
| Issue #448 (https://github.com/jmartinlabs/myfinanzas-app/issues/448) | MOV / ANT | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/448` | pendiente | pendiente de decisión | Issue #448 [CLOSED]. |
| Issue #456 (https://github.com/jmartinlabs/myfinanzas-app/issues/456) | Sin área (CI/E2E) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/456` | pendiente | pendiente de decisión | Issue #456 [CLOSED]. |
| Issue #458 (https://github.com/jmartinlabs/myfinanzas-app/issues/458) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/458` | pendiente | pendiente de decisión | Issue #458 [CLOSED]. |
| Issue #462 (https://github.com/jmartinlabs/myfinanzas-app/issues/462) | INF | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/462` | pendiente | pendiente de decisión | Issue #462 [CLOSED]. |
| Issue #463 (https://github.com/jmartinlabs/myfinanzas-app/issues/463) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/463` | pendiente | pendiente de decisión | Issue #463 [CLOSED]. |
| Issue #465 (https://github.com/jmartinlabs/myfinanzas-app/issues/465) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/465` | pendiente | pendiente de decisión | Issue #465 [CLOSED]. |
| Issue #471 (https://github.com/jmartinlabs/myfinanzas-app/issues/471) | Transversal | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/471` | pendiente | pendiente de decisión | Issue #471 [CLOSED]. |
| Issue #473 (https://github.com/jmartinlabs/myfinanzas-app/issues/473) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/473` | pendiente | pendiente de decisión | Issue #473 [CLOSED]. |
| Issue #476 (https://github.com/jmartinlabs/myfinanzas-app/issues/476) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/476` | pendiente | pendiente de decisión | Issue #476 [CLOSED]. |
| Issue #480 (https://github.com/jmartinlabs/myfinanzas-app/issues/480) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/480` | pendiente | pendiente de decisión | Issue #480 [CLOSED]. |
| Issue #484 (https://github.com/jmartinlabs/myfinanzas-app/issues/484) | MOV / ANT | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/484` | pendiente | pendiente de decisión | Issue #484 [CLOSED]. |
| Issue #489 (https://github.com/jmartinlabs/myfinanzas-app/issues/489) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/489` | pendiente | pendiente de decisión | Issue #489 [CLOSED]. |
| Issue #494 (https://github.com/jmartinlabs/myfinanzas-app/issues/494) | Sin área (Infra/BD) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/494` | pendiente | pendiente de decisión | Issue #494 [CLOSED]. |
| Issue #502 (https://github.com/jmartinlabs/myfinanzas-app/issues/502) | Transversal (UI) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/502` | pendiente | pendiente de decisión | Issue #502 [CLOSED]. |
| Issue #503 (https://github.com/jmartinlabs/myfinanzas-app/issues/503) | Transversal | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/503` | pendiente | pendiente de decisión | Issue #503 [CLOSED]. |
| Issue #504 (https://github.com/jmartinlabs/myfinanzas-app/issues/504) | Transversal | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/504` | pendiente | pendiente de decisión | Issue #504 [CLOSED]. |
| Issue #508 (https://github.com/jmartinlabs/myfinanzas-app/issues/508) | Sin área (CI/E2E) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/508` | pendiente | pendiente de decisión | Issue #508 [CLOSED]. |
| Issue #511 (https://github.com/jmartinlabs/myfinanzas-app/issues/511) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/511` | pendiente | pendiente de decisión | Issue #511 [CLOSED]. |
| Issue #514 (https://github.com/jmartinlabs/myfinanzas-app/issues/514) | Sin área (CI/E2E) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/514` | pendiente | pendiente de decisión | Issue #514 [CLOSED]. |
| Issue #515 (https://github.com/jmartinlabs/myfinanzas-app/issues/515) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/515` | pendiente | pendiente de decisión | Issue #515 [CLOSED]. |
| Issue #521 (https://github.com/jmartinlabs/myfinanzas-app/issues/521) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/521` | pendiente | pendiente de decisión | Issue #521 [CLOSED]. |
| Issue #525 (https://github.com/jmartinlabs/myfinanzas-app/issues/525) | Sin área (CI/E2E) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/525` | pendiente | pendiente de decisión | Issue #525 [CLOSED]. |
| Issue #534 (https://github.com/jmartinlabs/myfinanzas-app/issues/534) | MOV / ANT | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/534` | pendiente | pendiente de decisión | Issue #534 [CLOSED]. |
| Issue #536 (https://github.com/jmartinlabs/myfinanzas-app/issues/536) | PLA | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/536` | pendiente | pendiente de decisión | Issue #536 [CLOSED]. |
| Issue #538 (https://github.com/jmartinlabs/myfinanzas-app/issues/538) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/538` | parcial | pendiente de decisión | Issue #538 [OPEN]. Parcialmente cubierta en `main` (`b6a4f0b`) para devoluciones de compras y gastos reponibles (`MOV-006/009/013..015/017..020`, `CMP-006..009`, `INF-010..012`, `PLA-003`; `COM` retirada como área independiente); pendiente el efecto sobre consumo frente a `Presupuesto` en `PLA` (`PLA-003`). |
| Issue #539 (https://github.com/jmartinlabs/myfinanzas-app/issues/539) | MOV / ANT | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/539` | pendiente | pendiente de decisión | Issue #539 [CLOSED]. |
| Issue #545 (https://github.com/jmartinlabs/myfinanzas-app/issues/545) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/545` | pendiente | pendiente de decisión | Issue #545 [OPEN]. |
| Issue #546 (https://github.com/jmartinlabs/myfinanzas-app/issues/546) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/546` | pendiente | pendiente de decisión | Issue #546 [CLOSED]. |
| Issue #547 (https://github.com/jmartinlabs/myfinanzas-app/issues/547) | INF | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/547` | pendiente | pendiente de decisión | Issue #547 [CLOSED]. |
| Issue #548 (https://github.com/jmartinlabs/myfinanzas-app/issues/548) | INF | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/548` | pendiente | pendiente de decisión | Issue #548 [OPEN]. |
| Issue #549 (https://github.com/jmartinlabs/myfinanzas-app/issues/549) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/549` | pendiente | pendiente de decisión | Issue #549 [CLOSED]. |
| Issue #555 (https://github.com/jmartinlabs/myfinanzas-app/issues/555) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/555` | pendiente | pendiente de decisión | Issue #555 [CLOSED]. |
| Issue #558 (https://github.com/jmartinlabs/myfinanzas-app/issues/558) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/558` | pendiente | pendiente de decisión | Issue #558 [OPEN]. |
| Issue #561 (https://github.com/jmartinlabs/myfinanzas-app/issues/561) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/561` | pendiente | pendiente de decisión | Issue #561 [OPEN]. |
| Issue #565 (https://github.com/jmartinlabs/myfinanzas-app/issues/565) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/565` | pendiente | pendiente de decisión | Issue #565 [CLOSED]. |
| Issue #566 (https://github.com/jmartinlabs/myfinanzas-app/issues/566) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/566` | pendiente | pendiente de decisión | Issue #566 [CLOSED]. |
| Issue #571 (https://github.com/jmartinlabs/myfinanzas-app/issues/571) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/571` | pendiente | pendiente de decisión | Issue #571 [CLOSED]. |
| Issue #572 (https://github.com/jmartinlabs/myfinanzas-app/issues/572) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/572` | pendiente | pendiente de decisión | Issue #572 [CLOSED]. |
| Issue #576 (https://github.com/jmartinlabs/myfinanzas-app/issues/576) | CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/576` | pendiente | pendiente de decisión | Issue #576 [OPEN]. |
| Issue #582 (https://github.com/jmartinlabs/myfinanzas-app/issues/582) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/582` | pendiente | pendiente de decisión | Issue #582 [CLOSED]. |
| Issue #583 (https://github.com/jmartinlabs/myfinanzas-app/issues/583) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/583` | pendiente | pendiente de decisión | Issue #583 [CLOSED]. |
| Issue #584 (https://github.com/jmartinlabs/myfinanzas-app/issues/584) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/584` | pendiente | pendiente de decisión | Issue #584 [CLOSED]. |
| Issue #588 (https://github.com/jmartinlabs/myfinanzas-app/issues/588) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/588` | pendiente | pendiente de decisión | Issue #588 [CLOSED]. |
| Issue #591 (https://github.com/jmartinlabs/myfinanzas-app/issues/591) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/591` | pendiente | pendiente de decisión | Issue #591 [CLOSED]. |
| Issue #595 (https://github.com/jmartinlabs/myfinanzas-app/issues/595) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/595` | pendiente | pendiente de decisión | Issue #595 [CLOSED]. |
| Issue #596 (https://github.com/jmartinlabs/myfinanzas-app/issues/596) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/596` | pendiente | pendiente de decisión | Issue #596 [CLOSED]. |
| Issue #597 (https://github.com/jmartinlabs/myfinanzas-app/issues/597) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/597` | pendiente | pendiente de decisión | Issue #597 [OPEN]. |
| Issue #598 (https://github.com/jmartinlabs/myfinanzas-app/issues/598) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/598` | pendiente | pendiente de decisión | Issue #598 [OPEN]. |
| Issue #599 (https://github.com/jmartinlabs/myfinanzas-app/issues/599) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/599` | pendiente | pendiente de decisión | Issue #599 [OPEN]. |
| Issue #600 (https://github.com/jmartinlabs/myfinanzas-app/issues/600) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/600` | pendiente | pendiente de decisión | Issue #600 [OPEN]. |
| Issue #601 (https://github.com/jmartinlabs/myfinanzas-app/issues/601) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/601` | pendiente | pendiente de decisión | Issue #601 [OPEN]. |
| Issue #602 (https://github.com/jmartinlabs/myfinanzas-app/issues/602) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/602` | pendiente | pendiente de decisión | Issue #602 [OPEN]. |
| Issue #603 (https://github.com/jmartinlabs/myfinanzas-app/issues/603) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/603` | pendiente | pendiente de decisión | Issue #603 [OPEN]. |
| Issue #605 (https://github.com/jmartinlabs/myfinanzas-app/issues/605) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/605` | pendiente | pendiente de decisión | Issue #605 [CLOSED]. |
| Issue #610 (https://github.com/jmartinlabs/myfinanzas-app/issues/610) | MOV / COM / PLA / CMP | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/610` | pendiente | pendiente de decisión | Issue #610 [OPEN]. |
| Issue #614 (https://github.com/jmartinlabs/myfinanzas-app/issues/614) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/614` | pendiente | pendiente de decisión | Issue #614 [CLOSED]. |
| Issue #621 (https://github.com/jmartinlabs/myfinanzas-app/issues/621) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/621` | pendiente | pendiente de decisión | Issue #621 [OPEN]. |
| Issue #627 (https://github.com/jmartinlabs/myfinanzas-app/issues/627) | Transversal (Decisiones F1–F4) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627` | pendiente | pendiente de decisión | Issue #627 [OPEN]. Contiene decisiones aprobadas F1–F4 (ver filas de comentarios). |
| Issue #628 (https://github.com/jmartinlabs/myfinanzas-app/issues/628) | Sin área (Metodología/Harness) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/628` | pendiente | pendiente de decisión | Issue #628 [CLOSED]. |
| Issue #630 (https://github.com/jmartinlabs/myfinanzas-app/issues/630) | Transversal (Next) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/630` | pendiente | pendiente de decisión | Issue #630 [CLOSED]. |
| Issue #631 (https://github.com/jmartinlabs/myfinanzas-app/issues/631) | Transversal (Next) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/631` | pendiente | pendiente de decisión | Issue #631 [CLOSED]. |
| Issue #632 (https://github.com/jmartinlabs/myfinanzas-app/issues/632) | Transversal (Next) | issue | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/632` | pendiente | pendiente de decisión | Issue #632 [CLOSED]. |
| #627 C11 — F1 aprobada (cierre validación operativa) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7523113884) | INF | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7523113884` | parcial | conservar | Parcialmente cubierta en `requirements/informes.md` (`INF-005`, `INF-006`: recálculo vivo sin fotografías persistidas), `requirements/ciclos.md` (`CIC-001..011`: validación operativa, registro inmutable `CIC-006` y rectificaciones con marca `Pendiente de revisión` no bloqueante) y `requirements/anticipos.md` (`ANT-005` sustituye el neto histórico de anticipos); **pendiente** la preservación de hechos históricos de inversión, diferida a `INV` (`requirements/informes.md`, `main`, `52037f2`, L69). *(Instantánea previa `@4aec817` solo cubría `INF-001..004`.)* |
| #627 C13 — F2 aprobada (modelo único D′) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7523628331) | PLA | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7523628331` | parcial | conservar | Aprobada en #627; sustituye fragmentación E2.2–E2.4/SPEC36. Parcialmente cubierta en `requirements/planificacion.md` (`CLA-006`, `CLA-007`, `PLA-001..002` en `main`, `52037f2`); reglas detalladas de financiación y presupuestos pendientes en `PLA`. |
| #627 C16 — F2b aprobada (Nómina 1:1) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525194744) | NOM | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525194744` | parcial | conservar | Parcialmente cubierta en `requirements/nomina.md` (`main`, `52037f2`: `NOM-001`..`NOM-011`, `NOM-014`; `NOM-013` retirado); queda pendiente de definición `NOM-012` (fórmulas de pronóstico salarial). |
| #627 C18 — F3 aprobada (Devoluciones encapsuladas) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525582773) | MOV / COM / PLA / CMP | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525582773` | parcial | conservar | Aprobada en #627; parcialmente cubierta en `main` (`b6a4f0b`) mediante `MOV-003/005/006/007/009/013..015/017..020`, `CMP-001/002/006..009`, `INF-003/007/010..012`, `PLA-003`, `REF-005/011/012/014` y `CLA-001` (`COM` retirada como área independiente); pendiente el efecto sobre consumo frente a `Presupuesto` en `PLA` (`PLA-003`). |
| #627 C20 — F3b aprobada (Regularización compartidos 1:1) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525803511) | CMP | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525803511` | cubierta | conservar | Cubierta en `requirements/gastos-compartidos.md` (`CMP-001..005` en `main`, `52037f2`); descarta porciones. |
| #627 C22 — F4.1 aprobada (Semántica informes GRE/flujo) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525992375) | INF | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7525992375` | cubierta | conservar | Cubierta en `requirements/informes.md@4aec817` (`INF-003`, `INF-004` y cabecera de diseño diferido). La equivalencia Excel F4.3 se rastrea en `#627 C23`. |
| #627 C23 — F4.3 completada (Equivalencia Excel 0,00 EUR) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7526053253) | TRA | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7526053253` | pendiente | conservar | Criterio P6/P7 documentado; pendiente de Excel. |
| #627 C26 — Catálogo única fuente permanente (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7527614208) | Transversal | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7527614208` | cubierta | conservar | Regla transversal recogida en `requirements/README.md@4aec817` (`L11-L26`: Regla permanente y Separación de responsabilidades). |
| #627 C27 — F4.2.1 aprobada (Distinción GRE vs flujo) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7527906264) | INF | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7527906264` | cubierta | conservar | Cubierta en `requirements/informes.md@4aec817` (`INF-003`, `INF-004`); el protagonismo visual en Inicio queda diferido al diseño de informes. |
| #627 C30 — F4.2.2 aprobada (Inicio seguimiento y cobertura) (https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7528802415) | INF | issue (decisión) | `GitHub` | `https://github.com/jmartinlabs/myfinanzas-app/issues/627#issuecomment-7528802415` | cubierta | conservar | Cubierta en `requirements/informes.md@4aec817` (`INF-001`, `INF-002`). Nota: `INF-002` simplifica la cobertura de F4.2.2 por decisión posterior del propietario (ver «Procedencia de la semilla» en `requirements/informes.md`), conservando `Parcial`/`No disponible` y la prohibición de mostrar cero. |
| apps/api/src/{saldos.ts,database*.ts} + apps/web/src/{Saldos.tsx,SaldoForm.tsx} | SAL | código | `bbdbe2ef` | `apps/api/src/saldos.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{clasificacion.ts,classification-schema.ts} + apps/web/src/Clasificacion.tsx | CLA | código | `bbdbe2ef` | `apps/api/src/clasificacion.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{movimientos.ts,movement-*.ts,referencias.ts,reference-*.ts,devoluciones*.ts,devolucion-gate.ts,registro-coordinado.ts,transferencias-pendientes.ts} + apps/web/src/{Movimientos.tsx,Referencias.tsx,GastoCoordinado.tsx,TransferenciaPendienteFicha.tsx,devolucion-*.ts*} | MOV | código | `bbdbe2ef` | `apps/api/src/movimientos.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{ciclos.ts,cycle-schema.ts,cycle-operation-schema.ts} + apps/web/src/{Ciclos.tsx,cycle-pagination.ts} | CIC | código | `bbdbe2ef` | `apps/api/src/ciclos.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{presupuestos.ts,budget-schema.ts,planes-ciclo.ts,cycle-plan-schema.ts,plan-anual.ts,annual-plan-schema.ts,dprima.ts,dprima-schema.ts,repartos.ts,reparto-plan-source.ts,spec36-schema.ts} + apps/web/src/{Presupuestos.tsx,PlanesCiclo.tsx,PlanAnual.tsx,Dprima.tsx,RepartoMensual.tsx,PlanImpact.tsx,plan-delta.ts} | PLA | código | `bbdbe2ef` | `apps/api/src/dprima.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{nomina.ts,nomina-mensual.ts,payroll-*.ts} + apps/web/src/Nomina.tsx | NOM | código | `bbdbe2ef` | `apps/api/src/nomina.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{anticipos.ts,anticipo-schema.ts,cierre-anticipo-apertura.ts} + apps/web/src/Anticipos.tsx | ANT | código | `bbdbe2ef` | `apps/api/src/anticipos.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{compartidos.ts,compartido-*.ts,aportaciones.ts} + apps/web/src/Compartidos.tsx | CMP | código | `bbdbe2ef` | `apps/api/src/compartidos.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{comida.ts,comida-schema.ts,revision-comida*.ts,e35.ts} + apps/web/src/{Comida.tsx,RevisionComida.tsx} | COM | código | `bbdbe2ef` | `apps/api/src/comida.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{deudas.ts,deuda-completa.ts,deuda-no-hipotecaria.ts,debt-*.ts} + apps/web/src/Deudas.tsx | DEU | código | `bbdbe2ef` | `apps/api/src/deudas.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{instrumentos.ts,instrumento-schema.ts,compras.ts,ventas.ts,venta-schema.ts,investment-*.ts,e43*.ts} + apps/web/src/{Inversiones.tsx,Ventas.tsx,Valoracion.tsx} | INV | código | `bbdbe2ef` | `apps/api/src/investment-engine.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{flujo-mensual.ts,historico-precontrol.ts,pendientes.ts,conciliaciones.ts,conciliacion-ciclos.ts,resumen-inicio.ts,resumen-anual.ts,precierre.ts,e49*.ts,e410*.ts,e411*.ts,cierre-validacion-*.ts} + apps/web/src/{FlujoMensual.tsx,Pendientes.tsx,Inicio.tsx,ResumenAnual.tsx,Precierre.tsx,Validacion.tsx} | INF | código | `bbdbe2ef` | `apps/api/src/resumen-inicio.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{vehiculos.ts,vehicle-*.ts} + apps/web/src/Vehiculos.tsx | VEH | código | `bbdbe2ef` | `apps/api/src/vehiculos.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{auth.ts,private-state.ts,production-*.ts} + apps/web/src/{AuthScreen.tsx,qr.ts} | SEG | código | `bbdbe2ef` | `apps/api/src/auth.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{backup.ts,backup-cli.ts,demo-mode.ts,setup.ts,app-version.ts,server-config.ts} + apps/web/src/AppVersionFooter.tsx | ADM | código | `bbdbe2ef` | `apps/api/src/backup.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{app.ts,main.ts,problem.ts,schema-catalog*.ts,schema-contract*.ts,consumer-impact.ts} + apps/web/src/{api.ts,main.tsx,navigation.ts,themes.ts,ui.tsx,*.css} | Transversal (Plataforma/UI) | código | `bbdbe2ef` | `apps/api/src/app.ts:L1` | pendiente | pendiente de decisión | Módulo de código V1 agrupado por área. |
| apps/api/src/{saldos,sqlite-*}.test.ts + apps/web/test/saldos-dev05.test.tsx | SAL | prueba | `bbdbe2ef` | `apps/web/test/saldos-dev05.test.tsx:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/clasificacion.test.ts + apps/web/test/catalogos-dev05.test.tsx | CLA | prueba | `bbdbe2ef` | `apps/api/src/clasificacion.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{movimientos,referencias,devolucion*,spec37-*,transferencias-pendientes}.test.ts + tests/e2e/{movimientos*,transferencias,spec37*}.* | MOV | prueba | `bbdbe2ef` | `apps/api/src/movimientos.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{ciclos,cycle-*}.test.ts + apps/web/test/ciclos-dev05.test.tsx | CIC | prueba | `bbdbe2ef` | `apps/api/src/ciclos.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{presupuestos,planes-ciclo,plan-anual,dprima,repartos,reparto-plan-source,spec36-schema}.test.ts + tests/e2e/{presupuestos,planes-ciclo,plan-anual,reparto-mensual}.* | PLA | prueba | `bbdbe2ef` | `apps/api/src/dprima.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{nomina,nomina-mensual}.test.ts + tests/e2e/nomina.spec.ts | NOM | prueba | `bbdbe2ef` | `apps/api/src/nomina.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/anticipos.test.ts + tests/e2e/anticipos*.ts | ANT | prueba | `bbdbe2ef` | `apps/api/src/anticipos.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{compartidos,d5-aportaciones}.test.ts + tests/e2e/{compartidos,d5-aportaciones}.spec.ts | CMP | prueba | `bbdbe2ef` | `apps/api/src/compartidos.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{comida*,revision-comida*,e35-migration}.test.ts + tests/e2e/{comida-dprima,revision-comida}.spec.ts | COM | prueba | `bbdbe2ef` | `apps/api/src/comida.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{deudas*,deuda-completa}.test.ts + tests/e2e/deudas*.ts | DEU | prueba | `bbdbe2ef` | `apps/api/src/deudas.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{instrumentos,compras,ventas,investment-engine,inversiones-*,e43-*}.test.ts + tests/e2e/{inversiones,ventas,valoracion}.spec.ts | INV | prueba | `bbdbe2ef` | `apps/api/src/investment-engine.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{flujo-*,historico-precontrol,pendientes*,conciliacion*,resumen-*,precierre,e49-*,e410-*,e411-*,cierre-validacion-*}.test.ts + tests/e2e/{inicio,flujo-mensual,pendientes,precierre,cierre,fotos,resumen-anual}.spec.ts | INF | prueba | `bbdbe2ef` | `apps/api/src/resumen-inicio.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/vehiculos*.test.ts + tests/e2e/vehiculos*.spec.ts | VEH | prueba | `bbdbe2ef` | `apps/api/src/vehiculos.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/security-review.test.ts + apps/web/test/qr.test.ts + tests/e2e/mfa-qr.spec.ts | SEG | prueba | `bbdbe2ef` | `apps/api/src/security-review.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/api/src/{app,app-version,backup,d5-backup,demo-*,production,restore-v19-v20,schema-*,server-config,test-seed-ft1}.test.ts + apps/api/test-support/* (71 ficheros) | ADM / Transversal | prueba | `bbdbe2ef` | `apps/api/src/app.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |
| apps/web/test/{aurora,graphite,themes,ui*,navigation*,format,motivo*}.test.* + tests/e2e/{theme*,graphite-*,light-hybrid-*,ui-*,nav-*,navigation,version-footer}.spec.ts | Transversal (UI/Temas) | prueba | `bbdbe2ef` | `apps/web/test/themes.test.ts:L1` | pendiente | pendiente de decisión | Suite de pruebas V1 agrupada por área. |

## 4. Huecos y contradicciones detectadas a nivel de inventario

### 4.1 Áreas sin fuentes o con cobertura mínima en V1
- **`GAR` (Garantías):** 0 fuentes en `specs/`, `docs/`, `issues`, `apps/` y `tests/`. Área nueva sin respaldo en V1.
- **`VIA` (Viajes) y `EVE` (Eventos):** No tienen épica, ficha 1:1 ni módulo propio; aparecen únicamente como tipos de `Referencia` en `specs/functional-reference-v5.11.md:L39-L40` y la épica `05`.
- **Épica `18` ausente:** La numeración en `specs/` salta de `17` a `19`.

### 4.2 Fuentes sin área funcional en el catálogo
- **Infraestructura y despliegue:** Épicas `31` (SQLite), `32` (Podman rootless), `34` (entorno TEST), `35` (despliegue por tags), `specs/sqlite-startup-concurrency.md` e issues de CI/BD (`#400`, `#428`, `#494`, `#508`, `#514`, `#525`).
- **Metodología y harness:** `specs/methodology/*` (5 ficheros), `specs/README.md`, `specs/automated-checks.md`, `specs/bootstrap.md`, `specs/context-files.md`, `specs/epic-board.md`, `specs/project*.md`, `specs/roadmap.md`, `specs/setup-progress.md`, `docs/*` e issues de harness/coordinación (`#405`, `#406`, `#408`, `#430`, `#431`, `#458`, `#471`, `#473`, `#476`, `#480`, `#511`, `#515`, `#521`, `#545`, `#546`, `#558`, `#582`, `#588`, `#591`, `#605`, `#614`, `#621`, `#628`).
- **UI/Temas transversales:** `specs/ui-specification.md`, `specs/guidelines/ui.md`, paquetes `aurora-*`, `graphite-*`, `ui-light-hybrid-*`, `ui-casa-*`, `ui-dev*` e issues de temas/shell.

### 4.3 Contradicciones visibles entre SPEC de V1 y decisiones aprobadas en `#627`
1. **Cierre y fotografías (`INF`):** `27-e49-cierre-financiero-*`, `28-e410-reapertura-*` y `29-e411-fotografias-*` definen cierre con fotografías persistidas, mientras que `#627` F1 (`#issuecomment-7523113884`) aprueba cierre como validación operativa con recálculo vivo sin guardar cifras (alineado con épica `38` `E4.9b`).
2. **Planificación (`PLA`):** Épicas `08` (Presupuestos), `09` (Plan ciclo), `10` (Plan anual) y `36` (Reparto mensual) coexisten con la épica `33` (`D′`), cuando `#627` F2 (`#issuecomment-7523628331`) adopta `D′` como modelo único de planificación.
3. **Nómina (`NOM`):** `11-nomina-prevision-specification.md` contempla relación técnica N:M, pero `#627` F2b (`#issuecomment-7525194744`) y `NOM-006` fijan asociación bancaria 1:1, `NOM-013` se retira y `NOM-012` queda pendiente de fórmulas.
4. **Regularización de gastos compartidos (`CMP`):** `14-compartidos-enmienda-01.md`, `14-compartidos-enmienda-02.md` y `#561`/`#576`/`#600` tratan regularización por porciones, mientras que `#627` F3b (`#issuecomment-7525803511`) aprueba regularización 1:1.
5. **Devoluciones de compras (`MOV` / `COM` / `PLA` / `CMP`):** `39-devoluciones-compras-specification.md` figura aprobada con 45 AC `UNRUN` y desarrollo parcial en `#538`; `#627` F3 (`#issuecomment-7525582773`) ordena contemplarlas desde el diseño inicial encapsuladas.
6. **Cobertura e indicadores de informes (`INF`):** `20-historico-precontrol-*`, `24-e46-resumen-inicio-*`, `25-e47-resumen-anual-*` y `#610` deben contrastarse contra las reglas ya aprobadas en `INF-001`..`INF-004` (`#627` F4.1, F4.2.1, F4.2.2).
7. **Cruce de áreas en épicas `05` y `21`:** `05-transferencias-referencias-*` mezcla Transferencias (`MOV`) con Referencias (`ANT`, `CMP`, `VIA`, `EVE`, `VEH`); `21-pendientes-conciliacion-*` cruza `INF` con `ANT`, `CMP`, `MOV` y `DEU`.

## 5. Sección «Informes primero» (`INF`)

Relación preparada para iniciar la ola de recuperación de `INF` sin trabajo previo adicional (nota: las épicas `22` y `23` caen en el rango numérico `20–30`, pero corresponden funcionalmente a `INV` — Inversiones, aunque aporten resultados a `INF`):

- **Épicas principales `INF`:**
  - `12` (`12-flujo-mensual-*`): Flujo mensual base y cobertura explícita (4 ficheros).
  - `20` (`20-historico-precontrol-*`): Histórico precontrol y transición de ejercicio (4 ficheros; cruce con `TRA`).
  - `21` (`21-pendientes-conciliacion-*`): Pendientes y conciliación transversal (4 ficheros).
  - `24` (`24-e46-*`): Resumen de inicio completo (4 ficheros).
  - `25` (`25-e47-*`): Resumen anual y flujo completo trazable (2 ficheros).
  - `26` (`26-e48-*`): Precierre y controles de consistencia (3 ficheros).
  - `27` (`27-e49-*`): Cierre financiero y primera fotografía (3 ficheros — **afectada por `#627` F1 y `#547`/`#548`**; se retira la fotografía persistida y se recuperan validación, consistencia y controles).
  - `28` (`28-e410-*`): Reapertura del último cierre (3 ficheros — **afectada por `#627` F1 y `#547`/`#548`**; se retiran reapertura y fotografía y se recuperan reglas de rectificación, consistencia y controles).
  - `29` (`29-e411-*`): Fotografías consultables (2 ficheros — **afectada por `#627` F1 y `#547`/`#548`**; se retira la fotografía persistida y se recuperan reglas de consulta/validación y consistencia de periodos).
  - `30` (`30-e412-*`): Ensayo integral de recuperación y equivalencia (2 ficheros; cruce con `TRA`).
  - `38` (`38-e49b-*`): Cierre de validación operativa con recálculo vivo (3 ficheros — **alineada con `#627` F1**).
- **Otras fuentes `INF`:**
  - `specs/functional-reference-v5.11.md:L134-L147` (R6 — Informes, cierre y puesta en marcha) y `L483-L496` (E2.6).
  - Investigaciones en `specs/investigations/`: `05-r6-*`, `dt5-e48-e49-*`, `e45-*`, `e46-*`, `e47-*`, `e48-*`, `e49-*`, `e410-*`, `e411-*`, `e412-*`, `pendientes-readonly-*`.
  - Issues: `#424`, `#425`, `#427`, `#462`, `#547`, `#548`, `#549`, `#555`, `#610`, y `#627` (comentarios F1, F4.1, F4.2, F4.2.1, F4.2.2).
  - Ya vigente en Next (`main`, `b6a4f0b`): `INF-001`..`INF-012` en [`requirements/informes.md`](../../requirements/informes.md).

## 6. Entradas pendientes

> Nota: El destino de las fuentes (`pendiente de decisión` en el ledger) se resuelve área por área durante cada ola de recuperación conforme a `myfinanzas-next#4#issuecomment-7531402670`.

1. **Excel de referencia y protocolo A/B (`TRA`, F4.3 — dependencia diferida, no bloquea `#4`):** Su ausencia no bloquea la recuperación del catálogo; queda diferido al traspaso de datos y a la validación de equivalencia (`TRA`, P6/P7), donde se decidirá copia privada o saneada y la referencia vigente (`myfinanzas-next#4`, `jmartinlabs/myfinanzas-app#426`).
2. **Conservación de matriz de equivalencia y plantilla de caso dorado (F4.3):** Pendiente conservar de forma duradera la matriz y la plantilla definidas en F4.3 (`myfinanzas-next#4`, `jmartinlabs/myfinanzas-app#627#issuecomment-7526053253`).
3. **Márgenes DT8 (`D8-M`, `INF`):** Decidir si `margenMedio` y `margenRealPuntual` se mantienen sin fórmula o si se define una (`myfinanzas-next#4`, `jmartinlabs/myfinanzas-app#425`, `#627#issuecomment-7526119966`).
4. **Propiedad del GRE anual (`INF` / `PLA`):** Decidir si corresponde a Planificación/Plan anual o a Informes, con una única fuente de cálculo (`myfinanzas-next#4`, `jmartinlabs/myfinanzas-app#610`, `#627#issuecomment-7526119966`).
5. **Confirmación de `N-A`/`Z-A` (`INF`):** Confirmar `No aplica` frente a `No disponible` y el tratamiento `coste esencial = 0 → mesesCubiertos = No disponible` (`myfinanzas-next#4`, `#627#issuecomment-7526119966`).
6. **Presentación de informes y protagonismo visual en Inicio (`INF`):** Diferidos al diseño de informes; no son requisitos actuales (`myfinanzas-next#4`, `#627#issuecomment-7525992375` y `#627#issuecomment-7527906264`).
7. **Fórmulas de pronóstico salarial (`NOM-012`):** Pendientes de definición y aprobación en [`requirements/nomina.md`](../../requirements/nomina.md#L92-L96).
8. **Otras decisiones abiertas heredadas de V1:** `#427` (E4.12 fases pendientes); la regularización de gastos compartidos (`#561`/`#576`) quedó resuelta en `CMP-001..005` (`main`, `52037f2`), y las devoluciones de compras (`#538`) junto con el bloque de Comida y gastos reponibles tienen cobertura parcial en `main` (`b6a4f0b`; `COM` retirada como área independiente), quedando pendientes la conciliación de movimientos (`specs/21`) y, en `PLA`, financiación, presupuestos, margen, previsión y el efecto en consumo frente a `Presupuesto` (`PLA-003`).

> **Condición de retirada:** este ledger y las matrices de recuperación no se retiran al cerrar `#4` hasta que cada regla diferida de las secciones 7, 8 y 9 tenga un requisito de destino vigente en `main`. Una fila diferida sin destino es un hueco, no una cobertura.
> **Trazabilidad (secciones 7–9):** las secciones 7, 8 y 9 son trazabilidad de decisiones y reglas diferidas durante `#4`; no constituyen reglas ni requisitos vigentes por sí mismas (la fuente normativa es `requirements/` en `main`).

## 7. Reglas funcionales diferidas a otras áreas (desde la matriz INF-F1)

| Área destino | Criterio de origen | Regla | Estado |
| --- | --- | --- | --- |
| `CIC` | `SPEC38 AC-35` | Crear el inicio del ciclo siguiente mantiene inalterado el mes financiado de los ciclos previos y puede actualizar el fin derivado y la cobertura de los afectados. | recuperada en `CIC-013` y `CIC-014` |
| `CIC` | `SPEC38 AC-36` | Corregir el inicio de un ciclo solo es válido entre sus vecinos, sin cruzar el sucesor, y reasigna la pertenencia derivada de los hechos en el tramo desplazado. | superada por decisión del propietario (ola 3, 2026-12-09): no se permite reasignación automática al mover inicios ni insertar ciclos intermedios; ver `CIC-017` |
| `CIC` | `SPEC38 AC-40` | Al reasignar hechos por un desplazamiento válido del inicio, los identificadores, fechas reales e importes de los hechos permanecen inmutables. | superada por `CIC-017` (`main`): no se permite reasignar hechos al mover el inicio de un ciclo; la inmutabilidad de identidad en correcciones individuales figura en `MOV-014` (vigente en `main` (`1a6fcfa`)) |
| `CIC` | Decisión del propietario (ola 3, 2026-12-09) | Ciclo sin hechos: solo se declara cuando todas las fuentes aplicables se han consultado correctamente y no contienen hechos del ciclo. | recuperada en `CIC-022` |
| `ANT` | `SPEC38 AC-42` | Al mover el inicio sin cambios en hechos ni discrepancias (Clase A), la declaración de neto de apertura se reancla al nuevo corte con autorización transaccional no reutilizable. | superada por `ANT-005` (vigente en `main` (`52037f2`)): no hay neto de apertura manual ni reanclaje; el pendiente al inicio de cada ciclo se calcula en vivo (y `CIC-017` impide mover inicios alterando movimientos) |
| `ANT` | `SPEC38 AC-43` | Al mover el inicio con entrada o salida de hechos o discrepancia (Clase B), la reacreditación exige importe, evidencia y motivo por referencia. | superada por `ANT-005` (vigente en `main` (`52037f2`)): no hay neto de apertura manual ni reacreditación; el pendiente se calcula en vivo |
| `ANT` | `SPEC38 AC-44` | Tras reanclar o reacreditar el corte, los consumidores y guardas de Anticipos aplican el nuevo corte coincidente con el inicio del ciclo. | superada por `ANT-005` (vigente en `main` (`52037f2`)): el pendiente al inicio de cada ciclo se calcula en vivo sin corte manual |
| `TRA` | `SPEC38 AC-46` | En la migración desde V1, las fotografías legibles, ilegibles, incompletas o ausentes quedan en Pendiente con su causa, sin inventar cifras ni validaciones limpias. | pendiente de recuperación en su área |
| `TRA` | `SPEC38 AC-47` | En la migración, se preservan identidades y relaciones de reaperturas activas y vínculos de cierre en eventos legados antes de retirar las tablas antiguas. | pendiente de recuperación en su área |
| `TRA` | `SPEC38 AC-48` | En la migración, los metadatos de periodos históricos conservan identidad, componentes y procedencia sin crear estado validado de periodo ni asumir paridad foto/vivo. | pendiente de recuperación en su área |
| `ANT` | Decisión del propietario (bloques 1 y 4) | El neto de anticipos al inicio del ciclo es un hecho histórico con significado propio y se conserva aunque no existan fotografías de cierre; su reanclaje o reacreditación al mover el inicio se define en el área Anticipos (2026-12-08, bloque 4). | sustituida por decisión del propietario (2026-12-09): no existen anticipos anteriores al inicio del seguimiento; el pendiente se calcula en vivo. Recuperada en `ANT-005` (vigente en `main` (`52037f2`)) |
| `INV` | Decisión del propietario (bloques 1 y 4) | Las posiciones de inversión se conservan como hecho histórico del dominio, no como fotografía de cierre (2026-12-08, bloque 4). | pendiente de recuperación en su área |
| `COM` | Decisión del propietario (bloques 1 y 4) | El saldo inicial de Comida no se introduce manualmente al abrir el ciclo; se controla mediante Movimientos (2026-12-08, bloque 1). | recuperada en `INF-012`, `SAL-008`, `MOV-006`, `MOV-008`, `MOV-009` y `MOV-019` (vigente en `main` (`b6a4f0b`); `COM` retirada como área independiente) |

> Procedencia: esta sección procede de la matriz de `INF-F1` (commit `315c1f5`) y se retira cuando esas áreas se recuperen.


## 8. Decisiones transversales pendientes (revisión de Saldos, 2026-12-09)

### Movimientos

- Eliminar el modelo de doble movimiento de los terminales — estado: `recuperada en MOV-008 (vigente en main (1a6fcfa); ver también SAL-004 en main)`.
- Las transferencias entre cuentas propias son movimientos reales de dinero — estado: `recuperada en MOV-009 (vigente en main (1a6fcfa))`.
- Los gastos se reconocen cuando ocurren realmente, no al financiar una cuenta — estado: `recuperada en MOV-008 y MOV-009 (vigente en main (1a6fcfa))`.
- Nuevos tipos de movimiento: Inversión y Recuperación de inversión — estado: `recuperada en MOV-006 y MOV-011 (vigente en main (1a6fcfa))`.
- No se permite registrar ni modificar un Movimiento cuya fecha sea anterior a la fecha de apertura de cualquiera de sus Saldos de origen o destino, cuando esa fecha exista. El sistema rechaza la operación indicando el motivo — estado: `recuperada en MOV-012 (vigente en main (1a6fcfa))`.
- No se permite modificar la fecha de apertura de un Saldo si ello dejara movimientos existentes con fecha anterior a la nueva apertura. Debe rechazarse o resolverse antes de confirmar, para mantener la coherencia con la prohibición de movimientos anteriores a la apertura — estado: `recuperada en MOV-012 (vigente en main (1a6fcfa))`.
- El tipo base Amortización de deuda existe en el modelo, pero sus reglas específicas se definen en el área de Deudas — estado: `recuperada en DEU-006..010 y MOV-006/013..015 (vigente en main (3cf7f29))`.
- No se admite ningún Movimiento sin ciclo asignable; los hechos anteriores al inicio del seguimiento se representan con saldos de apertura — estado: `recuperada en MOV-002 (vigente en main (1a6fcfa)) y CIC-016 (main)`.
- Bloqueo histórico: altas, modificaciones y anulaciones de Movimientos solo en el ciclo actual y el anterior — estado: `recuperada en CIC-023 (vigente en main (1a6fcfa))`.

### Comida

- Su saldo se controla mediante Movimientos reales, como cualquier cuenta de efectivo — estado: `recuperada en SAL-001, SAL-003, SAL-007, SAL-008, MOV-008, MOV-009 e INF-012 (vigente en main (b6a4f0b); COM retirada como área independiente)`.
- Sin saldo inicial manual al abrir cada ciclo y sin duplicar los gastos registrados en Movimientos — estado: `recuperada en INF-012, SAL-008, MOV-008, MOV-009 e INF-011 (vigente en main (b6a4f0b); COM retirada como área independiente)`.
- La eliminación de Terminal afecta también a otras cuentas que usaban ese modelo, como Ocio y Niños — estado: `recuperada en SAL-003, SAL-004, MOV-008, MOV-009, MOV-019 y MOV-020 (vigente en main (b6a4f0b)): capacidades generales para cualquier Saldo de Efectivo, sin modelo de Terminal; las reglas de financiación de cuentas, bolsillos y partidas quedan en PLA`.

### Inversiones

- Módulo simplificado: no se gestionan carteras — estado: `superada parcialmente por SAL-003, SAL-007 (main) y MOV-011 (vigente en main (1a6fcfa)): no hay maestro adicional, pero la Cartera de inversión existe como naturaleza de Saldo con valoración manual opcional; el resto del área INV sigue pendiente de recuperación`.
- Inversión = salida de dinero de una cuenta de efectivo hacia Exterior; Recuperación de inversión = entrada desde Exterior hacia una cuenta de efectivo — estado: `recuperada en MOV-011 (vigente en main (1a6fcfa))`.
- Ninguna de las dos computa como ingreso o gasto ordinario — estado: `recuperada en MOV-011 (vigente en main (1a6fcfa))`.
- Total invertido = suma de aportaciones; total recuperado = suma de recuperaciones; capital neto aportado = total invertido − total recuperado — estado: `pendiente de recuperación en su área`.
- Identificación opcional del activo asociado y valoración global manual opcional por bróker o cartera — estado: `parcialmente recuperada en SAL-003, SAL-007 (main) y MOV-011 (vigente en main (1a6fcfa)) para la valoración global manual opcional por Cartera de inversión; identificación opcional del activo pendiente en INV`.
- El capital neto aportado no representa el valor actual de la cartera ni su rentabilidad — estado: `pendiente de recuperación en su área`.
- No se gestionan participaciones, cantidades, precios unitarios, cotizaciones, divisas de cotización ni rentabilidades individuales — estado: `pendiente de recuperación en su área`.
- La Cartera de inversión es relación adicional obligatoria en Inversión y Recuperación, nunca origen ni destino — estado: `recuperada en MOV-011 (vigente en main (1a6fcfa)); valoración global manual opcional en SAL-003 y SAL-007 (main); reglas de cálculo y consulta de INV pendientes en su área`.
- El gasto compartido neto y el mínimo cero quedan sustituidos: la recuperación reduce el gasto neto de su clasificación en el ciclo de recuperación, admitiendo negativos — estado: `recuperada en CMP-003, CMP-004, INF-003 e INF-007 (vigente en main (52037f2))`.

### Informes y patrimonio

- Mantener separadas la validación de ciclos y la valoración patrimonial — estado: `pendiente de recuperación en su área`.
- No exigir actualizar inversiones ni fotografías patrimoniales para validar un ciclo — estado: `pendiente de recuperación en su área`.
- La utilidad y el mecanismo de conservación de valoraciones patrimoniales históricas se revisarán en Informes; no hay decisión aprobada sobre fotografías patrimoniales — estado: `pendiente de recuperación en su área`.
- Coherencia entre el inicio del seguimiento de flujo (`INF-001`) y el inicio del primer ciclo (`CIC-012`/`CIC-016`): revisar que no generen dos fronteras temporales contradictorias. El propietario confirma mantener `INF-001` por ahora; la revisión queda pendiente — estado: `pendiente de revisión (decisión del propietario, 2026-12-09)`.

### Planificación

- Las particularidades de financiación de cuentas, bolsillos y partidas se definen en Planificación; no son reglas de Movimientos — estado: `pendiente de recuperación en su área (decisión del propietario, 2026-12-09)`.


## 9. Decisiones transversales pendientes (revisión de Clasificación, 2026-12-09)

### Movimientos

- El tratamiento económico del hecho lo determina su Tipo de Movimiento y las reglas financieras aplicables, no la categoría de clasificación — estado: `recuperada en MOV-005 (vigente en main (1a6fcfa))`.
- La obligatoriedad de referencia se decide por la operación y el caso funcional, no por la categoría — estado: `recuperada en REF-011 (vigente en main (52037f2))`.

### Informes

- Las particularidades del cálculo mensual y anual se definen aquí, no como atributo configurable de la categoría — estado: `recuperada parcialmente en INF-003, INF-007 e INF-009 (vigente en main (52037f2)) y CLA-004 (sin atributos de cálculo en Categoría); métricas avanzadas de INF pendientes en su área`.
- El tratamiento del gasto compartido neto, incluido el mínimo cero, queda pendiente de revisión en su área — estado: `sustituido y recuperado en CMP-003, CMP-004, INF-003 e INF-007 (vigente en main (52037f2)): admite resultados negativos sin suelo en cero y su reflejo en informes está cubierto por INF-003 e INF-007`.

### Planificación

- Modelo D′ de Partidas: maestro único de Partidas y Presupuestos con tres comportamientos — Single (financiación y consumo directo), Padre (financiación y agregación del consumo de hijas, sin consumo directo) e Hija (consume del padre, sin financiación directa) — estado: `recuperada parcialmente en CLA-006 en PLA (vigente en main (52037f2)): cubre el maestro único de Partidas y los tres comportamientos D′; lo relativo a Presupuestos y las reglas detalladas de financiación quedan pendientes en PLA`.
- La relación Padre–Hija es independiente de la jerarquía Categoría → Subcategoría → Partida — estado: `recuperada y superada en CLA-003 y CLA-006 en PLA (vigente en main (52037f2)): Partida es independiente de Categoría → Subcategoría (sin jerarquía Categoría → Subcategoría → Partida) y la relación Padre–Hija se gestiona en PLA`.
- Financiación, consumo y planificación de Partidas se definen en esta área, sin duplicar el maestro; el consumo es calculado y no se contabiliza dos veces — estado: `recuperada parcialmente en CLA-007 (vigente en main (52037f2): maestro único y consumo calculado sin doble contabilización) y PLA-003 (vigente en main (4bbd7bb): no retroactividad de financiación por devoluciones); reglas detalladas de financiación, presupuestos y efecto sobre consumo frente a Presupuesto pendientes en PLA`.

### Deudas

- La vinculación entre Partidas y Deudas se define en el área de Deudas — estado: `recuperada en DEU-004, DEU-005 y DEU-007..010 (vigente en main (3cf7f29))`.

### Modelo simplificado (2026-12-09)

- Clasificación de dos niveles (`Categoría → Subcategoría`) — estado: `recuperada en CLA-003 (vigente en main (52037f2))`.
- `Partida` en `PLA` (modelo `D′`, separada de la clasificación) — estado: `recuperada en CLA-006, CLA-007, PLA-001 y PLA-002 (vigente en main (52037f2))`.
- `REF` genérica (`Referencia` transversal reutilizable) — estado: `recuperada en REF-001, REF-003..006 y REF-009..013 (vigente en main (52037f2))`.
- Subtipos con identidad (`Tipo` y `Subtipo` con código estable e inmutable) — estado: `recuperada en MOV-003, MOV-004, MOV-005 y MOV-006 (vigente en main (52037f2))`.
- Anticipo como transferencia (sin maestro independiente y con cálculo vivo de recuperaciones) — estado: `recuperada en MOV-006, MOV-009 y ANT-001..005 (vigente en main (52037f2))`.
- Amortización extraordinaria fuera del gasto (sin cómputo como gasto, sin `Partida` ni `Subcategoría`) — estado: `recuperada en MOV-006, MOV-008, DEU-006 y DEU-010 (vigente en main (3cf7f29))`.
