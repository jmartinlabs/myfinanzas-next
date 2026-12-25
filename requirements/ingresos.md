# Ingresos (`ING`)

Requisitos funcionales y reglas económicas vigentes del área de Ingresos. La mecánica común de registro, estados, corrección, anulación y atomicidad reside en `MOV`; el catálogo de subtipos en `MOV-006`; y la asociación bancaria salarial 1:1 en `NOM-005`.

---

## ING-001 — Ingreso: estructura, reconocimiento y efecto económico
Un `Ingreso` representa una entrada real de dinero con carácter de ingreso económico desde `Exterior` (`CUE-002`) hacia una `Cuenta` ordinaria receptora `Activa` de naturaleza `Efectivo` (`CUE-003`, `CUE-004`). No admite `Subcategoría` ni `Categoría` (`CLA-001`), no admite `Partida` (`PLA-001`) y **prohíbe expresamente `Agrupador` (`MOV-017`)**. Computa como ingreso económico y suma su importe al saldo de la `Cuenta Destino` (`CUE-006`).

Su identificación funcional utiliza el `Subtipo` opcional del catálogo (`MOV-006`): `Nómina`, `Bonus`, `Intereses` o `Promoción` (o ausencia de subtipo para ingreso ordinario). `Promoción` representa un ingreso promocional efectivamente recibido, distinto de una devolución del precio de una compra (`GAS-003`).

Únicamente `Nómina` y `Bonus` admiten asociación bancaria 1:1 con Nómina conforme a `NOM-005` (`Nómina` con paga `Ordinaria`; `Bonus` con paga `Bonus`); `Intereses`, `Promoción` y `Subtipo` vacío no admiten asociación salarial. Al corregir un `Ingreso` `Activo` asociado a una paga (`MOV-009`), el `Subtipo` debe mantener compatibilidad estricta con el tipo de paga (`NOM-005`).

Quedan excluidas de `Ingreso` las entradas correspondientes a `Recuperación de inversión` (`INV-001`), `Aportación a gasto` (`DEU-012`, `GAS-002`), `Devolución de gasto` (`GAS-003`) y `Devolución de préstamo` desde `Exterior` (`DEU-011`), así como las transferencias entre cuentas propias (`TRA-001`, `DEU-011`).
