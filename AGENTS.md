# MyFinanzas Next

Proyecto de finanzas personales en fase de inicialización. Todavía no hay stack, arquitectura ni código de aplicación definidos y no deben asumirse.

## Punto de entrada

La coordinación se rige por Watsabi 1.0 desde la instalación global, con `watsabi-lets-orchestrate` como punto de entrada. Este archivo no reproduce sus reglas, roles, delegación, autorizaciones ni verificación; solo recoge lo específico de MyFinanzas Next y las decisiones aprobadas que afectan al repositorio.

## Datos

- Prohibido publicar datos financieros reales.
- Las pruebas usan datos sintéticos.

## Git y GitHub

- Repositorio público.
- `main` es la única rama permanente; el trabajo se realiza en ramas temporales.
- Los tags identifican versiones y despliegues: `vX.Y.Z` para versiones, `test-vX.Y.Z` para despliegue en TEST y `prod-vX.Y.Z` para despliegue en PROD.
- Los despliegues son independientes de las ramas y requieren autorización explícita del usuario.
