# Frontend & UI Foundations

## 1. Propósito y límites

Este documento define los fundamentos de experiencia, navegación, sistema visual,
reutilización y accesibilidad del frontend de MyFinanzas Next. Se coordina con
[Backend Foundations](backend-foundations.md), [Database Foundations](database-foundations.md)
y el catálogo vigente de [`requirements/`](../requirements/README.md).

Los requisitos conservan la autoridad sobre el comportamiento y las reglas
financieras. Este documento organiza su acceso y presentación; no añade
funcionalidades, reglas, entidades, capacidades ni contratos de API. Las SPEC
funcionales precisarán progresivamente cada flujo y pantalla cuando corresponda.
No se diseña aquí el inventario exhaustivo de pantallas o componentes.

## 2. Tecnología frontend

La tecnología frontend inicial es **Rails + Hotwire (Turbo y Stimulus)**,
integrada en el monolito Rails definido en [Backend Foundations](backend-foundations.md).
Las vistas HTML de Rails son la interfaz principal. Turbo apoya navegación,
formularios y actualizaciones parciales; Stimulus añade comportamiento local
cuando HTML y CSS no bastan. Se favorecen las convenciones nativas de Rails y se
evitan capas de cliente que no respondan a una necesidad funcional.

React queda reservado para componentes concretos si una necesidad funcional
demostrada justifica su uso. No se incorpora preventivamente ni convierte al
navegador en autoridad de reglas, estados o cálculos financieros. Las reglas y
cálculos siguen en su dominio propietario y el backend devuelve sus resultados
canónicos.

## 3. Arquitectura de información y navegación

La navegación presenta funcionalidades y tareas comprensibles para la persona
usuaria. Los destinos no exponen ni reproducen los límites técnicos de dominios,
módulos o capacidades. El orden y el contexto de la navegación no cambian la
propiedad de reglas y cálculos fijada en Architecture Foundations.

### 3.1 Menú principal

El menú principal contiene estos destinos, en este orden:

| Destino | Alcance de navegación |
| --- | --- |
| **Resumen** | Acceso a las vistas generales aprobadas para entender la situación financiera y el ciclo. |
| **Movimientos** | Registrar y revisar movimientos, pendientes y su resolución, y consultar gastos históricos claramente diferenciados. Los agrupadores pueden desplegarse para recorrer su jerarquía dentro de esta sección. |
| **Ciclos** | Consultar y gestionar los ciclos y sus estados. |
| **Cuentas** | Consultar y gestionar cuentas, posición y liquidez. |
| **Planificación** | Acceder al presupuesto actual, las previsiones futuras y el borrador anticipado. |
| **Inversiones** | Acceder a la actividad, posiciones y valoraciones de inversión. |
| **Deudas** | Consultar y gestionar obligaciones externas, internas y compartidas, preservando la diferenciación financiera de cada naturaleza. |
| **Nómina** | Acceder a las funciones de nómina aprobadas. |
| **Informes** | Acceder a los resúmenes, informes y vistas aprobados. |
| **Configuración** | Punto de acceso único para categorías, subcategorías, detalles, partidas presupuestarias, participantes, entidades financieras y parámetros generales. |

Los **agrupadores** son elementos desplegables de la jerarquía de Movimientos;
no son movimientos financieros adicionales ni requieren un destino separado.
La entrada Configuración agrupa accesos de configuración sin crear una segunda
gestión de recursos ya disponibles en su sección funcional.

### 3.2 Adaptación responsive

- **Ordenador:** menú lateral persistente con los diez destinos principales.
- **Tablet:** navegación lateral adaptativa, compacta o desplegable según el
  espacio disponible, manteniendo reconocibles los destinos y su estado activo.
- **Móvil:** barra inferior con **Resumen, Movimientos, Planificación, Cuentas
  y Más**. Más da acceso a Ciclos, Inversiones, Deudas, Nómina, Informes y
  Configuración.

Los destinos mantienen URLs e historial de navegación coherentes con el
comportamiento normal del navegador. La ubicación actual se comunica de forma
visual y semántica. Las barras adaptativas no deben ocultar el contenido, los
avisos, los resultados o las acciones del flujo en curso. Los detalles de cada
pantalla y sus acciones se definen en la SPEC funcional correspondiente.

## 4. Sistema visual Graphite Lime

**Graphite Lime** es el tema visual inicial único. Su identidad se recupera de
MyFinanzas V1 como referencia; esta decisión no requiere portar su código.
Fuentes consultadas en `jmartinlabs/myfinanzas-app@bbdbe2efdec65b83d3a91404b0938081e2c12b7e`:

- [Tokens semánticos originales — `apps/web/public/themes.css`](https://github.com/jmartinlabs/myfinanzas-app/blob/bbdbe2efdec65b83d3a91404b0938081e2c12b7e/apps/web/public/themes.css), bloque `data-theme="graphite-lime"`.
- [Tratamiento visual específico — `apps/web/src/graphite.css`](https://github.com/jmartinlabs/myfinanzas-app/blob/bbdbe2efdec65b83d3a91404b0938081e2c12b7e/apps/web/src/graphite.css).

Los componentes consumen tokens semánticos reutilizables, no valores de color
dispersos ni selectores dependientes del HTML de V1. La referencia incluye
papeles para fondo y superficies, texto, navegación, controles, acción y foco,
estados de interfaz, tablas y visualizaciones. El tratamiento de grafito y lima
se conserva con jerarquía visual clara y adornos de fondo moderados.

Los tokens de estado positivo, negativo, advertencia y error mantienen sus
significados diferenciados. No se usa un color de gráfico como sustituto de un
estado semántico. El contraste de texto, controles, navegación activa y foco se
verifica antes de adoptar los valores en componentes; se ajustan tokens cuando
sea necesario para accesibilidad, conservando la identidad Graphite Lime. El
color no es el único medio para comunicar estados o acciones.

## 5. Componentes y accesibilidad

Se reutilizan patrones cuando hay una necesidad repetida; no se crea una
biblioteca general de componentes antes de que su uso la justifique. La
semántica y las etiquetas de una tarea deben permanecer claras en escritorio,
tablet y móvil.

Los criterios de accesibilidad aplicables se revisan de acuerdo con
[WCAG 2.2](https://www.w3.org/TR/WCAG22/), incluyendo contraste, uso no exclusivo
del color, foco visible, teclado, reflow y tamaño/espaciado de objetivos. Los
controles e iconos tienen nombre accesible y una jerarquía semántica adecuada.
Los errores, advertencias, confirmaciones, estados de espera y resultados se
comunican de forma perceptible y compatible con tecnologías de asistencia.

## 6. Coordinación con backend

Los formularios y las consultas consumen capacidades y resultados canónicos del
backend; el frontend no replica reglas ni cálculos financieros. La interfaz
representa de forma diferenciada éxito, rechazo íntegro, error técnico,
conflicto, advertencia y confirmación de usuario según el contrato aplicable.

Una confirmación se vincula a la operación concreta y a las advertencias
presentadas. La UI presenta una nueva solicitud de confirmación cuando la
revalidación D4 comunica que cambió el conjunto confirmado; nunca presupone que
la confirmación anterior sigue vigente. La coordinación mantiene las
convenciones de [Backend Foundations](backend-foundations.md), incluidas
atomicidad, reintentos técnicos e idempotencia.

## 7. Alcance y exclusiones

Este fundamento no define pantallas completas, flujos funcionales detallados,
contratos/endpoints concretos, componentes exhaustivos ni interacciones de
gráficos particulares. Esos detalles se acuerdan progresivamente en las SPEC
funcionales, con frontend y backend coordinados.

Quedan fuera la implementación de vistas o componentes, la modificación de
requisitos, capacidades, Process Flows, modelo de datos o fundamentos aprobados,
y el diseño de aplicaciones nativas independientes.

## 8. Referencias

- [Architecture Foundations](README.md)
- [Backend & API Foundations](backend-foundations.md)
- [Database Foundations](database-foundations.md)
- [Catálogo de requisitos](../requirements/README.md)
- [Mapa de dominios y capacidades](../domains/README.md)
- [Mapa de procesos](../process-flows/README.md)
- [Issue #57 — Frontend & UI Foundations](https://github.com/jmartinlabs/myfinanzas-next/issues/57)
