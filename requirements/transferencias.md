# Transferencias (`TRA`)

Requisitos funcionales y reglas económicas vigentes del área de Transferencias ordinarias. La mecánica común reside en `MOV`; el catálogo de subtipos en `MOV-006`; y las modalidades especializadas del tipo `Transferencia` residen en sus dominios propietarios (`TRA-ANT`, `GAS`, `GAS-CMP`).

---

## TRA-001 — Transferencia ordinaria: estructura, registro y efecto financiero
Una `Transferencia` ordinaria (`Tipo = Transferencia` con `Subtipo` vacío, `MOV-006`) representa un traslado real de dinero entre dos `Cuenta`s ordinarias distintas y activas de naturaleza `Efectivo` (`CUE-003`, `CUE-004`), sin participación de `Exterior` (`CUE-002`). No admite `Subcategoría` ni `Categoría` (`CLA-001`), no admite `Partida` (`PLA-001`) y prohíbe `Referencia` (`REF-005`). Resta su importe del saldo de la `Cuenta Origen`, lo suma al saldo de la `Cuenta Destino` (`CUE-006`) y no computa como ingreso económico (`ING-001`) ni como gasto económico (`GAS-001`, `GAS-002`).

Un pago bancario realizado a un tercero es únicamente un medio de pago y su clasificación depende de su finalidad económica (`GAS-001`, `INV-001`, `GAS-CMP-006`), sin constituir una `Transferencia` ordinaria.

Al confirmar una planificación pueden generarse `Transferencia`s ordinarias en estado `Pendiente` (`PLA-009`, `MOV-013`); su ejecución real en estado `Activo` se atribuye automáticamente a la `Partida` de `Asignación de fondos` correspondiente por su `Cuenta Destino` exclusiva en el ciclo (`PLA-010`). Asimismo, puede generarse como financiación asociada a un gasto conforme a `GAS-005`.

Las modalidades especializadas del tipo `Transferencia` (`MOV-006`) se rigen por sus dominios propietarios —`Anticipo` y `Recuperación de anticipo` en `TRA-ANT`, `Devolución de gasto` y `Reposición de fondos` en `GAS`, `Recuperación de gasto compartido` y `Reembolso a participante` en `GAS-CMP`— y pueden implicar `Exterior` o derivar `Subcategoría` únicamente cuando su requisito particular lo establezca.
