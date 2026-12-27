# MyFinanzas Next

Proyecto de finanzas personales en fase de inicialización. Los fundamentos de arquitectura están definidos en [Architecture Foundations](architecture/README.md). Todavía no hay stack ni código de aplicación definidos y no deben asumirse.

## Punto de entrada

La coordinación se rige por Watsabi 2.0 desde la instalación global, con `watsabi-lets-cook` como punto de entrada. Este archivo no reproduce sus reglas, roles, delegación, autorizaciones ni verificación; solo recoge lo específico de MyFinanzas Next y las decisiones aprobadas que afectan al repositorio.

## Metodología

`METHODOLOGY.md` define cómo se recorre el producto desde los requisitos hasta la implementación y la validación: artefactos, dominios, procesos, SPEC y trazabilidad. No sustituye a Watsabi ni al catálogo de requisitos.

## Arquitectura

Consulta [Architecture Foundations](architecture/README.md) para aplicar los fundamentos aprobados.

## Datos

- Prohibido publicar datos financieros reales.
- Las pruebas usan datos sintéticos.

## Catálogo de Requisitos

`requirements/` es la única fuente permanente de requisitos y reglas financieras del producto.

- Ninguna funcionalidad nueva ni modificación del comportamiento funcional existente, incluidas las reglas financieras, se implementa sin un requisito vigente y aprobado en `requirements/` (`main`).
- Corregir un defecto que incumple un requisito existente o refactorizar sin cambiar comportamiento no exige un requisito nuevo, pero debe respetar los requisitos aplicables.
- Las especificaciones técnicas referencian los IDs del catálogo; no duplican ni redefinen sus reglas.
- Los requisitos pendientes de definición o retirados no son vigentes y no pueden implementarse.

## Git y GitHub

- Repositorio público.
- `main` es la única rama permanente; el trabajo se realiza en ramas temporales.
- Los tags identifican versiones y despliegues: `vX.Y.Z` para versiones, `test-vX.Y.Z` para despliegue en TEST y `prod-vX.Y.Z` para despliegue en PROD.
- Los despliegues son independientes de las ramas y requieren autorización explícita del usuario.
