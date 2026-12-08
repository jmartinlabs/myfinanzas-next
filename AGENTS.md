# MyFinanzas Next

Proyecto de finanzas personales en fase de inicialización. Todavía no hay stack, arquitectura ni código de aplicación definidos y no deben asumirse.

## Coordinación con Watsabi 1.0

- **The Big Wato** coordina mediante la instalación global de Watsabi; no se copian reglas, roles ni skills en este repositorio.
- Carga `watsabi-lets-orchestrate` antes de coordinar o despachar trabajo.
- Los Watos trabajan únicamente a partir de un `Kitchen Ticket IN`.
- El usuario habla solo con el coordinador y es el único que autoriza decisiones y operaciones protegidas.

## Configuración y despacho

- La configuración de despacho usa únicamente `.agents/harnesses/t3.json` (y `t3.local.json` local si existiera).
- Si un proveedor o modelo configurado no está disponible, el despacho se detiene sin sustitución automática.

## Verificación

- La configuración se valida en local con el validador oficial de Watsabi (`check-the-kitchen`) al crearla o modificarla.
- El despacho no ejecuta el validador como preflight.
- Todavía no hay CI en el repositorio; se propondrá cuando exista stack.

## Git y GitHub

- Repositorio público: prohibido incluir secretos, credenciales o datos privados.
- `main` es la única rama permanente; el trabajo se realiza en ramas temporales.
- Los tags identifican versiones y despliegues: `vX.Y.Z` para versiones, `test-vX.Y.Z` para despliegue en TEST y `prod-vX.Y.Z` para despliegue en PROD.
- Los despliegues son independientes de las ramas y requieren autorización explícita del usuario.
- Las PR incluyen resumen, cambios y verificaciones realizadas.
- El merge requiere aprobación explícita del usuario para esa revisión.
- No se cambia la visibilidad del repositorio sin autorización específica.
