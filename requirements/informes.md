# Informes (`INF`)

Requisitos funcionales y reglas financieras vigentes del área de Informes y Seguimiento. El diseño de pantallas y la presentación de los informes quedan diferidos hasta contar con los dominios que los alimentan.

---

## INF-001 — Inicio configurable del seguimiento de flujo
El sistema conserva el parámetro configurable «Inicio del seguimiento de flujo». Su valor se define en la configuración de cada instalación y no se publica en el repositorio. El parámetro no es exclusivo de Deudas y separa el periodo previo al seguimiento del periodo con Movimientos registrados desde el inicio, incluido el propio día, sin exigir la reconstrucción de la realidad financiera anterior.

- **Por qué:** Permite delimitar desde qué fecha existe seguimiento controlado mediante Movimientos sin obligar a reconstruir toda la historia previa.

## INF-002 — Cobertura por indicador e intervalo
Cada indicador declara el intervalo temporal y las fuentes que necesita para su cálculo. Si el intervalo completo queda dentro del periodo controlado, el indicador se calcula sin requerir histórico previo; si el intervalo cruza el inicio del seguimiento, únicamente el tramo anterior requiere cobertura histórica acreditada. Sin cobertura acreditada para ese tramo, el indicador se informa como `Parcial` o `No disponible` con su subtotal cuando proceda, nunca como cero, y no se exige una cobertura global de toda la historia.

- **Por qué:** Evita exigir una reconstrucción histórica global innecesaria y distingue la ausencia de cobertura de un valor económico real de cero.

## INF-003 — Magnitudes distintas en informes
`GRE registrado`, `histórico conocido`, `Ejecutado` y `flujo bancario` tienen significados financieros distintos y estables, y no se identifican entre sí ni pueden etiquetarse de forma que los confunda. Se pueden sumar magnitudes compatibles cuando la semántica financiera lo permita, sin obligar a mostrar siempre todas las cifras por separado.

## INF-004 — Inicio distingue GRE y flujo
Inicio debe distinguir `GRE registrado` y `flujo bancario` y no tratarlos ni etiquetarlos como el mismo indicador. El protagonismo de cada indicador y su forma de presentación se deciden en el diseño de informes.

---

## Procedencia de la semilla (temporal)

Esta primera semilla se apoya en las decisiones aprobadas **F4.1**, **F4.2.1** y **F4.2.2** en `jmartinlabs/myfinanzas-app#627`, y en la decisión del propietario sobre el inicio del seguimiento, cuyos detalles no se publican. Las referencias detalladas viven en #3 y en `#627`; no forman parte permanente de los requisitos. Al concluir la transición, esta sección se archiva.
