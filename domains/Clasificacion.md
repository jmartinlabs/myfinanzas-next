# Dominio: Clasificación

**Estado:** Profundización ola 1 (bloque 2), unidad 1.3.
**Requisitos cubiertos:** `CLA-001`..`CLA-005`, `CLA-008`..`CLA-010`, `CLA-013`.
**Fuera de alcance:** `CLA-006`, `CLA-007` (`Partida`, dominio **Planificación**, unidad 1.5); `CLA-011`, `CLA-012`, `CLA-014` (retirados).

## Propósito

Estructurar en qué se gasta el dinero mediante una jerarquía única de dos niveles (`Categoría` → `Subcategoría`), con identidad estable e inmutable, ciclo de vida sin borrado físico y coherencia histórica en vivo ante renombrados y reorganizaciones.

## Entidades y conceptos del dominio

- **Categoría:** entidad organizativa de primer nivel con identidad única, estable e inmutable, `Nombre` obligatorio editable (no actúa como clave) y `Estado` (`Activa` o `Inactiva`). No determina tratamiento económico ni obligatoriedad de referencias.
- **Subcategoría:** unidad de imputación clasificatoria del gasto, con identidad única, estable e inmutable, `Nombre` obligatorio editable, referencia única a su `Categoría` padre y `Estado` (`Activa` o `Inactiva`).
- **Jerarquía de dos niveles:** relación única `Categoría` → `Subcategoría` donde cada `Subcategoría` pertenece a una sola `Categoría` padre, derivada automáticamente sin duplicación ni edición independiente.

## Responsabilidades

- Mantener el catálogo único de `Categoría` y `Subcategoría` con identidad estable e inmutable, excluyendo la creación de catálogos paralelos o clasificación automática desde texto libre.
- Garantizar la jerarquía única de dos niveles y la derivación automática de la `Categoría` desde la `Subcategoría` imputada en el `Gasto`.
- Advertir sin bloquear ante nombres duplicados de `Subcategoría` en el catálogo y rechazar de forma íntegra cualquier operación con datos estructuralmente inválidos o incompletos.
- Conservar el histórico sin versionado general ni fotografías de nombres: reflejar renombrados y reorganizaciones en vivo sin alterar los hechos registrados.
- Distinguir la reorganización jerárquica de una `Subcategoría` (misma identidad) frente a un cambio de significado económico (nueva `Subcategoría` y desactivación de la anterior).
- Gestionar el ciclo de vida mediante desactivación (`Inactiva`) y reactivación (`Activa`) sin borrado físico ni fusión, respetando jerarquía y dependencias activas en otros dominios; reactivar un padre no reactiva a sus descendientes y editar el nombre no exige sustituir un padre inactivo.
- Notificar a Validación cuando un cambio estructural sobre elementos ya utilizados tenga impacto financiero en ciclos validados.

## Capacidades

| ID | Capacidad | Descripción breve | Requisitos |
| --- | --- | --- | --- |
| `Classification.Create` | Crear elemento del catálogo | Alta de `Categoría` o `Subcategoría` con nombre obligatorio, padre y estado inicial; rechazo íntegro de datos inválidos o incompletos. | `CLA-001`..`CLA-005`, `CLA-013` |
| `Classification.Rename` | Renombrar elemento | Cambio de nombre conservando identidad y reflejándolo en vivo sin reescribir hechos; advertencia no bloqueante por duplicados. | `CLA-002`, `CLA-005`, `CLA-008`, `CLA-013` |
| `Classification.ChangeParent` | Reorganizar Subcategoría | Cambio de `Categoría` padre conservando identidad y reclasificando el histórico en vivo; aviso a Validación si hay impacto financiero y rechazo íntegro. | `CLA-003`, `CLA-008`, `CLA-009`, `CLA-013` |
| `Classification.SetStatus` | Gestionar estado del catálogo | Transición entre `Activa` e `Inactiva` sin eliminación física ni fusión: bloqueo por descendientes o dependencias activas al desactivar, bloqueo por padre inactivo al reactivar y ausencia de cascadas automáticas —reactivar un padre no reactiva a sus descendientes—. | `CLA-010`, `CLA-013` |
| `Classification.GetHierarchy` | Consultar jerarquía | Provisión de la jerarquía y el estado vigentes para imputación, navegación y consultas históricas. | `CLA-001`, `CLA-003`, `CLA-004`, `CLA-005`, `CLA-008`, `CLA-010` |

## Propiedad de cálculos

Clasificación **no posee cálculos financieros propios**. Su responsabilidad se limita a proveer la estructura jerárquica vigente y el estado de sus entidades para que otros dominios computen resultados en vivo (`CLA-001`, `CLA-004`, `CLA-008`).

No pertenecen a este dominio:

- El reconocimiento del gasto, el gasto neto por clasificación (`Expenses.NetByClassification`), la capacidad devuelta y el pendiente de reponer, que pertenecen a **Gastos**.
- La agregación e informes financieros por clasificación, que pertenecen a **Análisis financiero**.
- La gestión y el consumo de `Partida` (`CLA-006`, `CLA-007`), que pertenecen a **Planificación** (unidad 1.5).
- La advertencia y el marcado de ciclos validados afectados por modificaciones con impacto financiero (`CIC-007`..`CIC-010`), que pertenecen a **Validación** (ola 5).

## Relaciones con otros dominios y procesos

- **Movimientos:** referencia únicamente la `Subcategoría` en el `Gasto` (permitiendo navegar por ambos niveles), deriva la `Categoría` por relación y excluye ingresos, transferencias restantes, inversiones y amortizaciones extraordinarias (`CLA-001`, `CLA-003`). Aporta dependencias activas que impiden desactivar (`CLA-010`).
- **Gastos:** consume la jerarquía vigente de Clasificación en `Expenses.NetByClassification`, refleja en vivo los renombrados y reorganizaciones (`CLA-001`, `CLA-008`, `CLA-009`) y hereda la clasificación del gasto original en `Devolución de gasto` sin duplicarla (`CLA-001`).
- **Gastos compartidos:** las operaciones derivadas de un `Gasto` (`Recuperación de gasto compartido` y `Reembolso a participante`) heredan la clasificación por relación con el gasto original sin duplicarla (`CLA-001`).
- **Análisis financiero:** consume categorías, subcategorías y su estado para consultas e informes históricos en vivo (`CLA-001`, `CLA-008`, `CLA-010`).
- **Validación** *(ola 5)*: recibe notificación cuando un cambio estructural sobre una entidad utilizada impacta financieramente en ciclos validados (`CLA-008`, `CIC-007`..`CIC-010`).
- **Planificación** *(unidad 1.5)*: mantiene `Partida` como concepto independiente fuera de este dominio (`CLA-001`, `CLA-006`, `CLA-007`) y aporta posibles dependencias activas frente a la desactivación (`CLA-010`).
- **Procesos relacionados** *(unidad 1.5, sin documento de proceso en esta unidad)*: `PF-003` (*Registrar un movimiento*) y `PF-016` (*Gestionar maestros*).

## Decisiones de diseño

- Separar `Classification.Create`, `Classification.Rename`, `Classification.ChangeParent`, `Classification.SetStatus` y `Classification.GetHierarchy`: cada una expresa una intención funcional clara; `ChangeParent` se aísla por su impacto histórico y `GetHierarchy` es consulta.
- Evitar `Manage` como cajón genérico: las operaciones se nombran por su intención y se reutilizan sin imponer la misma estructura a otros dominios.
- Agrupar desactivación y reactivación bajo `Classification.SetStatus` como transiciones del ciclo de vida sin borrado físico ni fusión.
- Mantener la `Categoría` como nivel puramente organizativo, sin reglas económicas ni exigencia de referencias (`CLA-004`; `CLA-011` y `CLA-012` retirados).
- Mantener `Partida` (`CLA-006`, `CLA-007`) explícitamente fuera de Clasificación e independiente de la jerarquía económica.

## Invariantes (por referencia)

- Alcance exclusivo sobre gasto y operaciones derivadas, jerarquía de dos niveles e independencia de `Partida`: `CLA-001`.
- Identidad única, estable e inmutable; nombres obligatorios editables no clave: `CLA-002`.
- Pertenencia única de cada `Subcategoría` a una `Categoría` sin duplicación: `CLA-003`.
- Atributos propios y carácter puramente organizativo de `Categoría`: `CLA-004`.
- Atributos propios de `Subcategoría` y advertencia no bloqueante en duplicados: `CLA-005`.
- Conservación histórica sin versionado, reflejo en vivo y enlace con ciclos validados: `CLA-008`.
- Reorganización con identidad preservada frente a nueva entidad por cambio de significado económico: `CLA-009`.
- Ciclo de vida sin borrado ni fusión, restricciones de desactivación/reactivación y consulta histórica: `CLA-010`.
- Rechazo íntegro y sin efectos parciales de operaciones inválidas o incompletas: `CLA-013`.
