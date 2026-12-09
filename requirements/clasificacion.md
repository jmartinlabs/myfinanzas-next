# Clasificación (`CLA`)

Requisitos funcionales y reglas financieras vigentes del área de Clasificación.

---

## CLA-001 — Propósito y alcance de la clasificación
La clasificación estructura los hechos económicos que se imputan por concepto de gasto o amortización mediante una jerarquía única de tres niveles (`Categoría`, `Subcategoría` y `Partida`). La clasificación se resuelve exclusivamente mediante la asignación de una `Partida` al hecho; el texto libre de `Concepto` o `Nota` y los nombres de las entidades nunca clasifican automáticamente, no crean un catálogo de conceptos ni modifican el tipo económico del hecho.

- [ ] Revisado y aprobado por el propietario

## CLA-002 — Identidad estable, inmutable y nombres editables
Toda `Categoría`, `Subcategoría` y `Partida` posee una identidad única, estable e inmutable que nunca se reutiliza. Los nombres son editables, obligatorios y no actúan como clave identificativa; cambiar un nombre sin alterar su significado económico conserva intacta la identidad y todas sus relaciones.

- [ ] Revisado y aprobado por el propietario

## CLA-003 — Jerarquía única de tres niveles
Cada `Subcategoría` pertenece exactamente a una `Categoría` y cada `Partida` pertenece exactamente a una `Subcategoría`. La pertenencia se establece por referencia única al padre inmediato; la `Categoría` de una `Partida` y sus atributos superiores se derivan automáticamente de esa cadena sin duplicarse ni admitir edición independiente.

- [ ] Revisado y aprobado por el propietario

## CLA-004 — Atributos propios de Categoría
Cada `Categoría` dispone de:
- `Nombre` obligatorio.
- `Grupo` opcional como texto descriptivo sin catálogo cerrado propio ni efecto económico o de agregación.
- `Cálculo anual`: `Ingreso`, `Gasto` o `No aplica`.
- `Cálculo mensual`: `Ingreso`, `Gasto`, `Gasto compartido neto` o `No aplica`.
- `Referencia obligatoria`: elección explícita `Sí` o `No` en nuevas altas, sin valor predeterminado implícito.
- `Estado`: `Activa` o `Inactiva`.

`Cálculo anual` y `Cálculo mensual` son independientes entre sí y `No aplica` representa una exclusión explícita de cálculo, nunca ausencia de dato ni importe cero.

- [ ] Revisado y aprobado por el propietario

## CLA-005 — Atributos propios y unicidad global de Subcategoría
Cada `Subcategoría` dispone de `Nombre` obligatorio, referencia única a su `Categoría` padre y `Estado` (`Activa` o `Inactiva`). El nombre de cada `Subcategoría` debe ser único en todo el catálogo, comparándose globalmente entre todas las `Categoría`s (incluidas las inactivas) sin distinguir mayúsculas, pero conservando tildes, espacios y cualquier carácter literal. La integridad de la `Subcategoría` se evalúa de forma derivada y no se persiste como dato maestro propio.

- [ ] Revisado y aprobado por el propietario

## CLA-006 — Atributos propios de Partida y vínculos opcionales
Cada `Partida` dispone de `Nombre` obligatorio, referencia única a su `Subcategoría` padre, `Estado` (`Activa` o `Inactiva`), un vínculo opcional (0..1) a un `Presupuesto` y un vínculo opcional (0..1) a una `Deuda`. Una `Partida` es válida sin vínculo a `Presupuesto` ni a `Deuda`.

- [ ] Revisado y aprobado por el propietario

## CLA-007 — Separación de atributos de planificación
Los importes y marcas de planificación (`Base`, `Esencial`, `Del mes`) no pertenecen al catálogo de Clasificación y nunca se trasladan a `Categoría`, `Subcategoría` ni `Partida`.

- [ ] Revisado y aprobado por el propietario

## CLA-008 — Conservación histórica ante renombrados y cambios de criterio
El catálogo no mantiene versionado general ni fotografías históricas de nombres. Al renombrar una entidad de clasificación sin cambiar su significado económico, los informes y consultas en vivo reflejan el nombre vigente sin alterar el estado de validación de los ciclos. Cuando se modifica la jerarquía, los métodos de cálculo o la exigencia de referencia de un elemento ya utilizado, la nueva definición reclasifica y recalcula en vivo los resultados históricos sin modificar los hechos registrados, rigiéndose por las reglas de modificación de ciclos validados (`CIC-007`..`CIC-010`) sin exigir motivo durante la modificación ni comparaciones de impacto financiero.

- [ ] Revisado y aprobado por el propietario

## CLA-009 — Cambio futuro frente a rectificación y protección del vínculo de Deuda
Para introducir una clasificación nueva válida solo a partir de un momento dado sin reclasificar el pasado, se crea una nueva `Partida` (y los padres necesarios) y se desactiva la anterior cuando proceda. No se permite cambiar el vínculo `Deuda` de una `Partida` que ya tenga movimientos registrados; en ese caso debe crearse una nueva `Partida` para uso futuro.

- [ ] Revisado y aprobado por el propietario

## CLA-010 — Ciclo de vida sin eliminación ni fusión
Las `Categoría`s, `Subcategoría`s y `Partida`s nunca se eliminan físicamente ni se fusionan entre sí; su ciclo de vida se gestiona mediante desactivación (`Inactiva`) y reactivación (`Activa`):
- La desactivación se bloquea si existen descendientes activos (debe desactivarse de abajo arriba, sin cascadas ocultas) o dependencias activas en otros dominios que quedarían inoperables.
- Un elemento inactivo permanece consultable en el histórico y en los informes correspondientes al uso existente, pero queda excluido de nuevas selecciones y de nuevas relaciones padre-hijo.
- La creación o reactivación bajo un padre inactivo queda bloqueada, y reactivar un padre nunca reactiva automáticamente a sus descendientes.
- Editar el nombre de un elemento cuyo padre esté inactivo no obliga a sustituir dicho padre.

- [ ] Revisado y aprobado por el propietario

## CLA-011 — Efecto de la clasificación en agregados e informes
Los agregados e informes en vivo utilizan la cadena `Partida → Subcategoría → Categoría` y los métodos de cálculo configurados en `Categoría`:
- En `Cálculo anual`, `Ingreso` y `Gasto` agregan los movimientos del tipo correspondiente en el ejercicio, mientras que `No aplica` excluye la categoría de dicho cálculo.
- En `Cálculo mensual`, `Ingreso` y `Gasto` agregan su tipo dentro del ciclo, `Gasto compartido neto` consume el neto de gastos compartidos (con mínimo cero), y `No aplica` excluye la categoría del seguimiento mensual ejecutado.

Cualquier cambio en estos criterios o en la jerarquía surte efecto inmediato en los cálculos vivos (`INF-005`).

- [ ] Revisado y aprobado por el propietario

## CLA-012 — Herencia de exigencia de Referencia
La configuración `Referencia obligatoria` de cada `Categoría` se hereda a través de `Subcategoría` y `Partida` para los gastos y amortizaciones de deuda asociados. Cuando su valor es `Sí`, la operación requiere una `Referencia` existente del tipo esperado; cuando es `No` o está ausente históricamente, no activa dicha obligación.

- [ ] Revisado y aprobado por el propietario

## CLA-013 — Rechazo íntegro de clasificaciones inválidas o incompletas
Se rechaza de forma íntegra y sin efectos parciales cualquier operación sobre el catálogo de clasificación con datos estructuralmente inválidos o incompletos, incluyendo nombres vacíos, padres inexistentes, nombres de `Subcategoría` duplicados, valores ajenos a los dominios de `Cálculo anual` o `Cálculo mensual` o la omisión de `Referencia obligatoria` en una nueva `Categoría`. Nunca se rellenan ausencias con valores implícitos como `No` o `No aplica`.

- [ ] Revisado y aprobado por el propietario

## CLA-014 — Preservación de ausencias históricas
Cuando un registro histórico carece de `Referencia obligatoria` o de algún método de cálculo informado, esa ausencia se conserva y se presenta explícitamente como `Sin informar` al editar otros atributos, sin convertirla silenciosamente en `No` ni en `No aplica`.

- [ ] Revisado y aprobado por el propietario
