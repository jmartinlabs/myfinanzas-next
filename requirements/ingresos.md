# Ingresos (`ING`)

Requisitos funcionales y reglas económicas vigentes del área de Ingresos. La mecánica común de registro, estados, corrección, anulación y atomicidad reside en `MOV`; el catálogo de subtipos en `MOV-006`; y la asociación bancaria salarial 1:1 en `NOM-005`.

---

## ING-001 — Ingreso: estructura, reconocimiento y efecto económico
Un `Ingreso` representa una entrada real de dinero con carácter de ingreso económico desde `Exterior` (`CUE-002`) hacia una `Cuenta` ordinaria receptora activa de naturaleza `Efectivo` (`CUE-003`, `CUE-004`). Carece de clasificación económica (no admite `Subcategoría` ni `Categoría`, `CLA-001`), no admite `Partida` (`PLA-001`), admite `Referencia` opcional (`REF-005`), computa como ingreso económico y suma su importe al saldo de la `Cuenta Destino` (`CUE-006`).

Su identificación funcional se realiza mediante el `Subtipo` opcional definido en el catálogo (`MOV-006`): `Nómina`, `Bonus`, `Intereses` o `Promoción` (o ausencia de subtipo para ingreso ordinario). `Promoción` representa un ingreso económico promocional efectivamente recibido, distinto de una devolución del precio de una compra (`GAS-003`).

Únicamente los subtipos `Nómina` y `Bonus` admiten asociación bancaria 1:1 con Nómina conforme a `NOM-005`, validando compatibilidad estricta (`Nómina` solo con paga `Ordinaria`; `Bonus` solo con paga `Bonus`); `Intereses`, `Promoción` y el `Subtipo` vacío no admiten asociación salarial. Al corregir un `Ingreso` en estado `Activo` asociado a una paga (`MOV-009`), cualquier cambio de `Subtipo` debe mantener la compatibilidad estricta con el tipo de paga (`NOM-005`).

Se distingue el ingreso económico de una mera entrada bancaria: quedan excluidas de `Ingreso` las entradas desde `Exterior` correspondientes a `Recuperación de inversión` (`INV-001`), `Recuperación de gasto compartido` (`GAS-CMP-003`) y `Devolución de gasto` (`GAS-003`), así como las transferencias internas entre cuentas propias (`TRA-001`, `TRA-ANT-001`, `TRA-ANT-002`, `GAS-004`).
