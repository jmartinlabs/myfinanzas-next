# Transferencias (`TRA`)

Requisitos funcionales y reglas económicas vigentes del área de Transferencias ordinarias. La mecánica común reside en `MOV`; el catálogo de subtipos en `MOV-006`; y las modalidades especializadas del tipo `Transferencia` residen en sus dominios propietarios (`GAS`, `DEU`, `MOV-017`).

---

## TRA-001 — Transferencia ordinaria: estructura, registro y efecto financiero
Una `Transferencia` ordinaria (`Tipo = Transferencia` con `Subtipo` vacío, `MOV-006`) representa un traslado real de dinero entre dos `Cuenta`s ordinarias distintas y activas de naturaleza `Efectivo` (`CUE-003`, `CUE-004`), sin participación de `Exterior` (`CUE-002`). No admite `Subcategoría` ni `Categoría` (`CLA-001`), no admite `Partida` (`PLA-001`) y **prohíbe expresamente `Agrupador` (`MOV-017`)**. Resta su importe de la `Cuenta Origen`, lo suma a la `Cuenta Destino` (`CUE-006`) y no computa como ingreso (`ING-001`) ni gasto económico (`GAS-001`, `GAS-002`).

Un pago bancario realizado a un tercero es únicamente un medio de pago y su clasificación depende de su finalidad económica (`GAS-001`, `INV-001`, `DEU-012`), sin constituir una `Transferencia` ordinaria.

Una `Transferencia` ordinaria puede generarse en estado `Pendiente` al confirmar una planificación (`PLA-009`, `PLA-010`, `MOV-013`, sin casilla `Anticipo` ni vínculo a `DEU · Interna`), o como financiación asociada a un gasto (`GAS-005`), y fuera de `PLA-009` (y de los subtipos contextuales) dispone de la casilla booleana **`Anticipo`** (sin añadir subtipo propio) para **marcar** (crear `DEU · Interna`), **desmarcar** (`Vigente → Anulado`, solo sin liquidaciones activas) o **volver a marcar** (`Anulado → Vigente`, conservando identidad y caducidad previa y revalidando elegibilidad completa) **exclusivamente en el ciclo actual** (`DEU-003`, `DEU-004`, `DEU-008`, `DEU-009`, `CIC-022`). Si se desmarca `Anticipo` (`Anulado`), la `Transferencia` `Activo` computa automáticamente como transferencia ordinaria a efectos presupuestarios (`PLA-009`, `PLA-010`, `PLA-012`); al volver a marcarla en el ciclo actual, se restaura su tratamiento especial.

Las cuatro modalidades especializadas contextuales de `Transferencia` (`MOV-006`) se rigen por sus propietarios: `Devolución de préstamo` (`DEU-011`), `Devolución de gasto` (`GAS-003`), `Aportación a gasto` (`DEU-012`; variante voluntaria en `Agrupador` `Normal` en `GAS-002`/`MOV-017`) y `Reembolso a participante` (`DEU-012`).
