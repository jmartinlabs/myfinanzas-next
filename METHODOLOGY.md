# Metodología de MyFinanzas Next

Cómo se pasa de los requisitos aprobados a un producto diseñado, implementado y
validado. No define el comportamiento del producto —eso corresponde a
`requirements/`— ni la coordinación: roles, delegación, autorizaciones y
verificación se rigen por Watsabi. Documento breve y evolutivo.

## Principios

- **Fuente única por responsabilidad.** `requirements/` gobierna el comportamiento;
  cada artefacto referencia, no copia.
- **Un dueño por regla y cálculo financiero**, con una implementación canónica.
- **Sencillez y proporcionalidad.** Cada artefacto se gana su existencia;
  profundidad progresiva.
- **Sin correspondencias 1:1 obligatorias** entre requisito, capacidad, clase,
  endpoint, pantalla o Mission.
- **Invariantes y consistencia del dominio por delante.** Ninguna capa condiciona
  unilateralmente a las demás.
- **Contexto bajo demanda.** Cada Mission referencia solo lo pertinente.
- **Sin gates adicionales** a los de Watsabi. La metodología se revisa y ajusta
  durante el trabajo real.

## Artefactos

| Artefacto | Unidad | Contiene |
| --- | --- | --- |
| `requirements/` | Área funcional | Reglas, invariantes y comportamientos aprobados. Fuente canónica del comportamiento. |
| `domains/` | Dominio | Domain Map global y un documento por dominio: propósito, entidades, responsabilidades, capacidades, propiedad de cálculos, relaciones e invariantes **por referencia**. No reproduce reglas, fórmulas ni invariantes normativos. |
| `process-flows/` | Proceso | `README.md` con el inventario ligero y un documento por proceso cuando aporte valor, con Mermaid, actividades, decisiones, ramas, errores y límites de atomicidad. Referencia capacidades y requisitos; no copia reglas. |
| `specs/` | Funcionalidad coherente | User Flows detallados, diseño técnico, criterios de aceptación y contratos o su referencia. |
| Código y pruebas | — | Implementación y evidencia. |

Los **contratos formales** tienen una única fuente canónica; SPEC, procesos,
pruebas y código la referencian sin duplicarla.

## Dominios y capacidades

- Los límites de los dominios **se descubren durante el diseño funcional**. No se
  impone un número, una correspondencia con las áreas de requisitos ni una
  estructura técnica.
- **DDD pragmático:** el lenguaje y los límites del dominio guían el diseño; no se
  imponen patrones técnicos ni capas.
- **Capacidad:** comportamiento funcional con significado propio e identificador
  semántico estable, por ejemplo `Cycles.ResolveCycle`. La reutilización es una
  ventaja, no una condición obligatoria. No se crean capacidades para detalles de
  implementación ni una por requisito.
- **Propiedad:** cada regla y cada cálculo financiero tiene un propietario
  funcional y una única implementación canónica; los consumidores usan esa
  implementación.
- **Transversales**, en tres categorías distintas:
  1. capacidades funcionales de un dominio;
  2. capacidades genuinamente comunes, con dueño y uso real;
  3. responsabilidades técnicas, entre otras: seguridad, autenticación, auditoría,
     protección de datos, backup, representación de dinero y fechas,
     transaccionalidad, errores e identificadores.
  `Shared` no se crea anticipadamente y nunca aloja reglas financieras.

## Process Flows

- Inventario de todos los procesos funcionales en `process-flows/README.md`, con
  identificador, nombre, propósito, dominios y capacidades implicados, requisitos
  referenciados y, cuando exista, enlace a su documento individual.
- Documento individual y diagrama Mermaid **cuando aporten valor**, conservando el
  formato visual acordado.
- Cada actividad identifica las capacidades que emplea y los requisitos aplicables;
  las decisiones, alternativas, errores y límites de atomicidad aparecen
  explícitos.
- Dominios y procesos se desarrollan **conjuntamente**, con cobertura funcional y
  profundidad progresiva.
- Los requisitos que no constituyen proceso quedan cubiertos por sus artefactos
  naturales —el dominio o la SPEC—, sin exigir una clasificación manual adicional.

## SPEC

- **Permanentes y evolutivas**, organizadas por funcionalidad coherente, no por
  Mission.
- Incorporan User Flows detallados, diseño técnico, contratos o su referencia y
  criterios de aceptación.
- **Cada Mission actualiza la documentación afectada**; no crea copias paralelas.
- Los User Flows se identifican a alto nivel durante el bloque 2 y se detallan en
  la SPEC correspondiente.

## Misiones e Issues

Cada misión se coordina con una Issue padre y dos Issues hijas:

- **SPEC** para diseño, Review y aprobación.
- **DEV** para implementación, Review, QA e integración.

SPEC y DEV se vinculan a su misión mediante la relación nativa **Parent/Sub-issue** de GitHub. La jerarquía debe poder consultarse como relación de Issues en GitHub y en GitHub Projects; las menciones o enlaces en las descripciones sirven como contexto y trazabilidad, pero no sustituyen esa relación nativa.

La Issue padre solo se cierra cuando sus dos Sub-issues están completadas. Cada secuencia aprobada se representa por anticipado con sus Issues y dependencias explícitas para mostrar el progreso global. La existencia de una Issue, incluida una DEV, no autoriza a ejecutar su trabajo.

La secuencia y las dependencias describen el orden de preparación y los bloqueos reales; no implican ejecución serial cuando hay trabajo paralelizable. Las reglas de coordinación, delegación, autorización, Review y verificación siguen siendo las de Watsabi y no se duplican aquí.

## Trazabilidad

Tres niveles distintos, que no se confunden:

- **Documental:** el requisito está referenciado por un dominio, un proceso o una
  SPEC.
- **Implementación:** existe la capacidad o el artefacto que lo realiza.
- **Validación:** una prueba lo comprueba y pasa.

Reglas:

- Referencias explícitas entre artefactos; las pruebas citan los IDs de requisito.
- Controles automáticos de coherencia de referencias, cobertura y dependencias,
  con los mecanismos concretos definidos en los bloques correspondientes.
- Sin matrices manuales ni documentación duplicada; el estado se deriva, no se
  mantiene a mano.
- La equivalencia financiera con Excel se comprueba desde las primeras
  funcionalidades.

## Bloques

1. **Product & Requirements.** Cerrado: catálogo aprobado en `main`.
2. **Process Flows & Domains.** Inventario de User Flows a alto nivel, Process Map,
   dominios y capacidades descubiertos, propiedad de cálculos y transversales
   identificadas. Sin diseño técnico.
3. **Architecture Foundations.** Principios, límites y dependencias entre dominios,
   estrategia transversal —seguridad, acceso, auditoría, datos y backup— y
   restricciones verificables.
4. **Database Foundations.** Visión global y coherente del modelo de datos, con
   profundidad progresiva y no limitada a la funcionalidad en curso; invariantes y
   consistencia del dominio; identidad, integridad, fuentes de verdad, evolución del
   esquema y restauración.
5. **Backend & API Foundations.** Contratos derivados de los procesos y acordados
   con el frontend; errores, transacciones, idempotencia, concurrencia y auditoría;
   una implementación canónica por cálculo.
6. **Frontend & UI Foundations.** Arquitectura de información, navegación, sistema
   visual, componentes reutilizables y accesibilidad; formaliza sus necesidades y
   acuerda los contratos.
7. **Functional Missions.** Entregas acotadas por proceso o capacidad; cada Mission
   declara requisitos, procesos, SPEC afectada, criterios de aceptación y pruebas,
   e incluye implementación y validación. La secuencia vigente figura en la Issue #61: la construcción física del esquema aprobado precede a las capacidades funcionales que lo consumen.

Los bloques 3–6 se trabajan de forma **iterativa y coordinada**; Database antes que
Backend & API como orden preferente; ninguno condiciona unilateralmente a los
demás. Se definen fundamentos comunes, no el diseño exhaustivo de la aplicación.

## Estrategia de desarrollo

- No se impone desarrollo vertical u horizontal como norma.
- Se favorecen capacidades reutilizables y Missions acotadas.
- El frontend identifica sus necesidades; frontend y backend acuerdan los contratos;
  el backend las resuelve mediante las capacidades de los dominios.
- Se permite desarrollo paralelo, integración progresiva y validación funcional
  temprana.
- La equivalencia financiera con Excel se comprueba desde las primeras
  funcionalidades.

## Evolución

- Los cambios se tramitan por PR con aprobación del propietario y justifican qué
  decisión o aprendizaje los motiva.
- Este documento no duplica reglas de Watsabi ni del catálogo. Si cambia una regla
  de producto, cambia en `requirements/`. Si cambia el método, cambia aquí.