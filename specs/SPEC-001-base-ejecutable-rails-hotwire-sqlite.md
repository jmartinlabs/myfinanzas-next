# SPEC-001 — Base ejecutable Rails 8.1.3, Hotwire y SQLite

**Status:** approved
**Approved revision:** `cd2c477f7f813a346596f858b08ac661fdf3a1e7`
**Approval:** [`jmartinlabs/myfinanzas-next#65`](https://github.com/jmartinlabs/myfinanzas-next/issues/65)

| Campo | Valor |
| --- | --- |
| **ID** | `SPEC-001` |
| **Estado** | Aprobada |
| **Autorización de implementación** | **No.** La implementación requiere un ticket de desarrollo independiente tras la aprobación de esta SPEC |
| **Issue canónica** | [`jmartinlabs/myfinanzas-next#62`](https://github.com/jmartinlabs/myfinanzas-next/issues/62) |
| **Hoja de ruta** | [`jmartinlabs/myfinanzas-next#61`](https://github.com/jmartinlabs/myfinanzas-next/issues/61) (cerrada · Misión técnica #1) |
| **Base documental** | `origin/main` @ `c3e39dc9219db7dc65438a94dea8d0094cd09a5b` |
| **Tipo** | SPEC técnica transversal de arranque (*bootstrap*); no corresponde a ninguno de los 24 User Flows funcionales de [`specs/README.md`](README.md) |

## 1. Objetivo

Definir el alcance acotado, las dependencias, las garantías verificables y los
criterios de aceptación para construir la base ejecutable mínima de MyFinanzas
Next con **Rails 8.1.3**, **Hotwire (Turbo y Stimulus)** y **SQLite**, de
acuerdo con los fundamentos aprobados en `architecture/`.

Esta SPEC no introduce requisitos de producto, capacidades de dominio, procesos
funcionales ni diseño del modelo de datos financiero. Solo establece el punto de
partida técnico verificable sobre el que se implementarán misiones posteriores.

## 2. Frontera de la misión

### 2.1 En alcance

- Aplicación mínima **Rails 8.1.3** ejecutable en entornos `development` y
  `test`, siguiendo convenciones nativas de Rails como monolito modular
  ([Backend Foundations §2](../architecture/backend-foundations.md)).
- **Hotwire (Turbo y Stimulus)** disponible e integrado mediante convenciones
  nativas de Rails, sin lógica ni pantallas funcionales
  ([Frontend Foundations §2](../architecture/frontend-foundations.md)).
- Verificación técnica mínima de arranque mediante una petición HTTP de salud
  sin datos financieros ni lógica de negocio.
- Integración de **Active Record** + gema oficial **`sqlite3`** + **SQLite**
  local con las garantías de conexión aprobadas:
  - verificación de la política de versión SQLite en cada conexión nueva
    ([Database Foundations §4.2](../architecture/database-foundations.md));
  - conservación del modo de transacción `IMMEDIATE` por defecto de Rails
    8.1.3 en el adaptador SQLite
    ([Backend Foundations §3.1](../architecture/backend-foundations.md),
    [Database Foundations §4.6](../architecture/database-foundations.md));
  - activación y comprobación efectiva de `PRAGMA foreign_keys = 1` en cada
    conexión nueva
    ([Database Foundations §4.4](../architecture/database-foundations.md),
    [Backend Foundations §4](../architecture/backend-foundations.md));
  - registro determinista y versionado de la función Ruby `norm()` mediante
    `sqlite3-ruby` (`SQLite3::Database#create_function`) en cada conexión nueva
    **antes** de preparar o ejecutar SQL dependiente de ella
    ([Database Foundations §4.4](../architecture/database-foundations.md),
    [Backend Foundations §4](../architecture/backend-foundations.md));
  - fallo cerrado (*fail-closed*) ante cualquier incumplimiento de versión,
    FKs o `norm()`.
- Uso exclusivo del migrador nativo de Rails (`bin/rails db:migrate`) con
  transacciones DDL habilitadas y `schema_migrations` como única fuente de
  versionado del esquema
  ([Backend Foundations §4](../architecture/backend-foundations.md),
  [Database Foundations §4.8](../architecture/database-foundations.md)).
- Conservación de `ar_internal_metadata` y de las protecciones nativas de
  entorno de Rails frente a operaciones destructivas accidentales.
- Comprobación en migraciones de `PRAGMA integrity_check` (`ok`) y
  `PRAGMA foreign_key_check` (cero infracciones) dentro de la transacción de
  migración y antes de que Rails registre la versión en `schema_migrations`.
- Reconstrucción de base vacía exclusivamente mediante `bin/rails db:create`
  seguido de `bin/rails db:migrate` sobre un archivo aislado sujeto a barrera
  de verificación antes de aceptarlo para uso o escrituras.
- Conservación de `structure.sql` (volcado SQL generado por Rails) únicamente
  para inspección y comparación de objetos SQLite, nunca como ruta de
  reconstrucción, restauración ni versionado paralelo.
- Pruebas automatizadas con datos exclusivamente sintéticos para arranque,
  conexión, garantías de fallo cerrado, migración sintética reversible,
  reconstrucción aislada y verificación de una restauración sintética.
- Documentación mínima del procedimiento de desarrollo y pruebas necesaria para
  ejecutar las siguientes misiones.

### 2.2 Fuera de alcance y exclusiones explícitas

- **Producto y dominio:** no se crean tablas de producto (ninguna de las 30
  tablas de dominio `STRICT` ni las 3 tablas técnicas de importación/cobertura),
  ni modelos financieros, ni entidades, ni capacidades de [`domains/`](../domains/README.md),
  ni flujos de [`process-flows/`](../process-flows/README.md), ni rutas,
  pantallas, controladores o endpoints de negocio. En particular, no se
  implementan cuentas, ciclos, movimientos, ingresos, gastos, planificación,
  inversiones, deudas, nómina, informes ni `NOM-012` (`D6`).
- **Frontend funcional:** no se construye el cascarón de navegación de los diez
  destinos, el sistema visual Graphite Lime completo ni componentes
  reutilizables de UI (eso pertenece a misiones posteriores conforme a
  [Issue #61](https://github.com/jmartinlabs/myfinanzas-next/issues/61), misión
  #14, y [Frontend Foundations](../architecture/frontend-foundations.md)).
- **Autenticación y seguridad funcional:** no se implementa el flujo de acceso
  ni sesiones de usuario. La petición mínima de arranque no expone datos
  financieros, información personal ni secretos; el control de acceso privado
  monousuario (`D5`) se diseña e implementa al introducir capacidades de
  producto.
- **Tecnología y abstracciones:** no se añade otro ORM distinto de Active
  Record, no se introduce capa de compatibilidad con PostgreSQL, no se crea un
  runner propio de migraciones ni contador de versión alternativo (`PRAGMA
  user_version` u otra tabla), no se compila extensión SQLite aparte para
  `norm()`, y no se añaden Engines, Packwerk, CQRS, bus de eventos, React,
  servicios de fondo ni capas de repositorio por tabla.
- **Operación avanzada y backups:** la estrategia operativa de copias cifradas
  en línea (Online Backup API), almacenamiento externo, gestión de claves y
  restauración periódica (`D5`, Database Foundations §4.8) no forma parte de
  esta misión de arranque. La prueba sintética de restauración descrita en §4.6
  sí queda en alcance por D6. Esta misión nunca migra una base de usuario
  existente: una base vacía aislada no contiene datos que respaldar antes de su
  primera migración. Las migraciones posteriores sobre datos persistidos deben
  cumplir la copia consistente previa de Database Foundations §4.8.
- **Datos:** prohibido incorporar datos financieros reales o credenciales. Todas
  las pruebas y fixtures son sintéticos.
- **Cambios normativos:** la implementación de esta misión no modifica
  `requirements/`, `domains/`, `process-flows/` ni `architecture/`. El baseline
  ya incorpora la decisión aprobada de `norm-v1` y sus aclaraciones de
  protección de bases activas; esta SPEC solo exige implementarlas y
  verificarlas, sin redefinirlas.

## 3. Dependencias

### 3.1 Prerrequisitos aprobados (entradas)

- [Architecture Foundations (`D1`–`D6`)](../architecture/README.md) aprobado
  en `main`.
- [Database Foundations](../architecture/database-foundations.md) aprobado en
  `main` (§4.1–§4.4, §4.6, §4.8 y §4.9).
- [Backend & API Foundations](../architecture/backend-foundations.md) aprobado
  en `main` (§2, §2.1, §3.1, §4 y §5).
- [Frontend & UI Foundations](../architecture/frontend-foundations.md) aprobado
  en `main` (§2 y §7).
- Requisitos de entorno en ejecución (para la futura misión de implementación):
  disponibilidad de Ruby compatible con Rails 8.1.3 y una biblioteca SQLite
  conforme a la política de Database Foundations §4.2 (ver §7).

### 3.2 Qué habilita (salidas hacia el roadmap)

Según la secuencia registrada en [Issue #61](https://github.com/jmartinlabs/myfinanzas-next/issues/61),
una vez completada y validada la implementación de `SPEC-001` quedan habilitadas
para iniciar en paralelo (cada una bajo su propia Issue y SPEC cuando aplique):

- el núcleo técnico común de `Movimientos` (misión #2);
- capacidades independientes de `Cuentas` y `Ciclos` (p. ej., misiones #3–#7,
  #25, #28) y de otros dominios sin dependencias previas;
- el cascarón frontend y navegación (misión #14).

Esta SPEC no adelanta ninguna de esas misiones ni define sus contratos.

## 4. Diseño de frontera y garantías transversales

Este apartado concreta el comportamiento verificable exigido por los
fundamentos aprobados sin prescribir código ejecutable ni estructuras de
dominio.

### 4.1 Arranque Rails 8.1.3 y Hotwire

- La aplicación se genera y configura según las convenciones estándar de Rails
  8.1.3 para un monolito modular en `development` y `test`.
- Turbo y Stimulus quedan registrados y disponibles a través del mecanismo
  estándar de Rails para vistas HTML. No se añaden pantallas de producto ni
  componentes funcionales.
- Existe una única ruta técnica mínima de comprobación de arranque (p. ej., el
  endpoint de salud nativo de Rails `/up` o equivalente mínimo) que responde
  correctamente sin leer tablas de dominio ni exponer datos sensibles.

### 4.2 Garantías de conexión SQLite y fallo cerrado

Cada conexión Active Record nueva abierta por la aplicación, sus pruebas o sus
tareas de base de datos aplica y comprueba de forma ordenada:

1. **Versión de SQLite:** comprueba que la versión efectiva cumple
   [Database Foundations §4.2](../architecture/database-foundations.md):
   mínimo `3.51.3` (o `3.53.0+`, recomendada). `3.52.0` se rechaza
   explícitamente. Un backport anterior solo se acepta si acredita de forma
   verificable la corrección del WAL-reset bug. Si el entorno no cumple la
   política, la conexión falla de forma cerrada y no atiende escrituras ni
   migraciones; nunca se rebaja la comprobación.
2. **Modo de transacción y ubicación:** conserva el modo `IMMEDIATE` por defecto
   de Rails 8.1.3 en el adaptador SQLite y usa un archivo SQLite local por
   entorno (nunca un filesystem de red si se habilita `WAL`).
3. **Claves foráneas:** activa `PRAGMA foreign_keys = ON` y verifica que
   `PRAGMA foreign_keys` devuelve `1`. Si no se confirma `1`, la conexión falla
   de forma cerrada.
4. **Función Ruby `norm()`:** registra una implementación Ruby versionada y
   determinista de `norm()` mediante la API `SQLite3::Database#create_function`
   (con bandera determinista de SQLite) **antes** de preparar o ejecutar SQL que
   dependa de ella o de lanzar `PRAGMA integrity_check`. `norm-v1` acepta texto
   UTF-8 válido y rechaza UTF-8 inválido; devuelve `NULL` para `NULL`, recorta
   únicamente tabulación/LF/VT/FF/CR/espacio ASCII (`U+0009`–`U+000D`, `U+0020`)
   en los extremos, normaliza el resultado a NFD, aplica Unicode Default Full
   Case Folding sin locale, elimina únicamente U+0301 (acento agudo
   combinante) y normaliza el resultado a NFC. Las tildes agudas no distinguen
   nombres; la `ñ`, la diéresis y los demás signos diacríticos se conservan.
   Por ejemplo, U+01F0 se pliega primero a U+006A U+030C y NFC lo recompone
   como U+01F0; `José` y `Jose` producen `jose`; `Málaga` y `Malaga` producen
   `malaga`; `Peña` y `Pena` producen `peña` y `pena`; `Pingüino` y `Pinguino`
   producen `pingüino` y `pinguino`. Las entradas U+03B1 U+0345 U+0301 y
   U+03B1 U+0301 U+0345 producen ambas U+03B1 U+03B9.
   `norm()` solo genera una representación interna para comparar; no sustituye
   el texto original introducido que se almacena y presenta.
   El ID incluye la implementación y la versión fijada de los datos Unicode,
   identificadas en código y pruebas, sin
   persistir otra fuente de versión en SQLite. Cualquier cambio de salida exige
   un ID nuevo y la migración/reconstrucción de índices prevista por Database
   Foundations §4.4. Si `norm()` falta, no está marcada como determinista o
   falla un vector aprobado, la conexión falla de forma cerrada.

### 4.3 Migraciones nativas, metadatos y `structure.sql`

- El versionado del esquema recae únicamente en `schema_migrations` gestionada
  por `bin/rails db:migrate`. No se usa `PRAGMA user_version`, ni runner propio,
  ni tabla adicional de versiones.
- Las transacciones DDL permanecen habilitadas. Toda migración ejecuta
  `PRAGMA integrity_check` (exigiendo exactamente `ok`) y
  `PRAGMA foreign_key_check` (exigiendo cero infracciones) **dentro** de la
  misma transacción DDL y **antes** de que Rails registre su versión en
  `schema_migrations`. Si la migración o cualquiera de esas comprobaciones
  falla, se revierten íntegramente tanto los cambios de esquema como el registro
  de versión.
- `ar_internal_metadata` permanece habilitada con las protecciones nativas de
  Rails frente a operaciones destructivas accidentales en entornos protegidos
  (incluido `production`). No se deshabilita ni se omite dicha comprobación.
- Las tablas técnicas nativas de Rails (`schema_migrations` y
  `ar_internal_metadata`) son las únicas tablas persistidas en el esquema
  aplicado de la aplicación al cierre de esta misión; no se exige `STRICT` sobre
  ellas ([Database Foundations §4.3](../architecture/database-foundations.md)).
- `structure.sql` se genera y conserva como volcado SQL de inspección y
  comparación de objetos. No es fuente de versionado ni ruta de reconstrucción
  o restauración.
- No se exige una copia previa del archivo nuevo vacío para crear el esquema
  inicial. Toda migración sobre una base que ya contenga datos persistidos
  conserva la copia consistente verificada exigida por Database Foundations
  §4.8.

### 4.4 Reconstrucción de base vacía y barrera de aceptación

- La reconstrucción parte de una base vacía en un **archivo aislado** que no
  está en servicio, ejecutando `bin/rails db:create` seguido de
  `bin/rails db:migrate` desde versión cero. No se usan `db:setup`,
  `db:prepare` ni `db:schema:load` para reconstruir.
- Mientras se construye y comprueba, ninguna conexión del servicio ni de una
  petición ordinaria usa el archivo aislado. Las conexiones Active Record
  dedicadas a `db:migrate` y a la verificación pueden usarlo exclusivamente
  como candidato; no comparten la ruta activa ni el pool del servicio. Solo
  tras superar la barrera se incorpora como base activa;
  la implementación puede elegir el mecanismo de activación que mantenga ese
  límite, sin añadir otro versionador ni una capa general de despliegue. Si
  falla cualquier paso, el candidato se descarta y la aplicación permanece sin
  aceptar escrituras con él (si ya había una base activa, esta conserva su
  referencia y contenido).
- Una reconstrucción desde base vacía nunca sustituye ni sobrescribe una base
  activa que contenga datos persistidos, aunque el candidato supere la barrera.
  La barrera solo permite la activación inicial cuando no existe una base activa
  con datos; las migraciones sobre datos persistidos siguen su propia ruta y
  requieren la copia consistente verificada antes de modificarla.
- Antes de aceptar el archivo aislado para uso o escrituras, la barrera de
  verificación comprueba:
  - cumplimiento de la versión SQLite, `PRAGMA foreign_keys = 1` y
    disponibilidad/semántica esperada de `norm()`;
  - estado coherente de `schema_migrations` y conservación del entorno en
    `ar_internal_metadata`;
  - `PRAGMA integrity_check` = `ok` y `PRAGMA foreign_key_check` sin
    infracciones;
  - ausencia de tablas de producto o de dominio inesperadas en esta fase.
- Si cualquier comprobación falla, el archivo aislado se descarta y no se
  acepta para atender la aplicación ni escrituras.
- La evidencia cubre ambos resultados de la barrera: aceptación de una
  reconstrucción válida —incluida la coincidencia entre migraciones aplicadas
  y `schema_migrations`— y rechazo ante un fallo inducido sin activar el
  candidato. El intercambio a la base aceptada ocurre solo después de pasar la
  barrera; la prueba confirma que el servicio no abrió el candidato antes de
  ese punto.
- **Alcance progresivo de la barrera:** la comparación del esquema físico
  contra las 30 tablas de dominio `STRICT`, las 3 tablas técnicas de
  importación/cobertura, sus FKs, restricciones, índices y triggers
  ([Backend Foundations §4](../architecture/backend-foundations.md)) se activa
  de forma incremental cuando las misiones posteriores incorporen dichas
  migraciones.

### 4.5 Procedimiento mínimo de desarrollo y pruebas

La misión de implementación documenta en el repositorio (de forma concisa y sin
duplicar fundamentos) los pasos reproducibles para:

- preparar dependencias en un entorno limpio;
- crear y reconstruir la base local desde cero mediante `db:create` +
  `db:migrate` (advirtiendo explícitamente no usar `db:setup`, `db:prepare` ni
  `db:schema:load` para reconstrucción);
- arrancar la aplicación en `development` y comprobar la respuesta mínima;
- ejecutar la suite automatizada sintética en `test`;
- inspeccionar el volcado `structure.sql` generado.

### 4.6 Restauración sintética

- La prueba de recuperación usa exclusivamente una base aislada y datos
  sintéticos. Crea una copia coherente mediante SQLite Online Backup API,
  restaura a otro archivo aislado y, antes de aceptar conexiones de escritura,
  verifica la versión de SQLite, `norm()`, `PRAGMA integrity_check` y
  `PRAGMA foreign_key_check` conforme a Database Foundations §4.8.
- Esta prueba valida la capacidad técnica de restaurar; no implementa el
  servicio operativo de copias cifradas, almacenamiento externo, gestión de
  claves o restauración periódica. Tampoco justifica respaldar una base vacía
  antes de su primera migración.

## 5. Criterios y escenarios de aceptación

Todos los escenarios son verificables con datos sintéticos y están trazados a
[`Issue #62`](https://github.com/jmartinlabs/myfinanzas-next/issues/62) y a los
fundamentos aprobados.

| ID | Escenario | Precondición | Acción | Resultado esperado | Trazabilidad |
| --- | --- | --- | --- | --- | --- |
| `AC-01` | Arranque mínimo en `development` y `test` | Base de entorno creada y migrada desde cero conforme a `AC-03` | Arrancar la aplicación en `development` y `test` y emitir una petición HTTP al endpoint técnico mínimo de arranque | Ambas ejecuciones arrancan sin errores; la petición responde con estado HTTP de éxito (2xx) sin consultar tablas de producto ni exponer datos financieros o secretos | Issue #62 CA 1; Backend §2 |
| `AC-02` | Hotwire disponible sin pantallas de negocio | Aplicación arrancada según `AC-01` | Verificar la carga/configuración de Turbo y Stimulus en el stack Rails y revisar las rutas definidas | Turbo y Stimulus están disponibles según convenciones Rails; no existen rutas, vistas ni controladores funcionales de producto | Issue #62 Alcance, CA 1, CA 7; Frontend §2 |
| `AC-03` | Reconstrucción desde cero con migrador nativo y `structure.sql` solo inspección | No existe archivo de base de datos previo (o se apunta a un archivo vacío nuevo) | Ejecutar `bin/rails db:create` y `bin/rails db:migrate` desde versión cero y aplicar la barrera de §4.4 | La base se crea en aislamiento y solo se activa tras superar la barrera; `schema_migrations` es la única fuente utilizada para versionar el esquema (el pragma SQLite `user_version` no se usa como contador); no hay runner ni tabla propia de versionado y `structure.sql` se genera solo para inspección, sin cargarlo ni reconstruir desde él | Issue #62 CA 2; Backend §4; DB §4.8 |
| `AC-04` | Validación de versión SQLite y fallo cerrado | Una prueba sintética simula o inyecta una versión SQLite no conforme (`< 3.51.3` sin acreditación de backport WAL-reset, o `3.52.0`) y otra conforme (`3.51.3` o `>= 3.53.0`) | Abrir una conexión nueva / ejecutar la comprobación de arranque y migración | La versión conforme pasa; las no conformes fallan de forma cerrada sin atender escrituras ni ejecutar migraciones | Issue #62 CA 3; DB §4.2; Backend §4 |
| `AC-05` | Activación y verificación de FKs por conexión | Conexión Active Record nueva abierta por la aplicación, prueba o tarea de BD | Consultar `PRAGMA foreign_keys` inmediatamente tras abrir la conexión y simular un fallo de activación/verificación (`!= 1`) en prueba sintética | En conexión normal `PRAGMA foreign_keys` devuelve `1`; cuando la comprobación no devuelve `1`, la conexión falla de forma cerrada sin atender escrituras | Issue #62 CA 3; DB §4.4; Backend §4 |
| `AC-06` | Registro determinista e identidad estable de `norm-v1` | Conexión Active Record nueva sin extensión SQLite compilada externa | Para cada carácter de `U+0009`–`U+000D` y `U+0020`, comprobarlo por separado a ambos extremos (`norm(c + 'A' + c) = 'a'`) y dentro (`norm('A' + c + 'B') = 'a' + c + 'b'`); además `Straße → strasse`, `Σς → σσ`, `NULL → NULL`, `U+01F0 → U+006A U+030C → NFC U+01F0`, `U+0065 U+0301 → U+0065`, las equivalencias `José/Jose → jose` y `Málaga/Malaga → malaga`, la diferencia `Peña → peña` frente a `Pena → pena`, la conservación de diéresis `Pingüino → pingüino` frente a `Pinguino → pinguino`, y equivalencia de `U+03B1 U+0345 U+0301` con `U+03B1 U+0301 U+0345` (ambas producen `U+03B1 U+03B9` tras NFD → full casefold → quitar U+0301 → NFC); comprobar que la entrada no se modifica, el ID y la versión Unicode fijada; simular ausencia o fallo | Entrada UTF-8 válida: se recortan solo los seis caracteres ASCII aprobados en los extremos, se aplica NFD, Unicode Default Full Case Folding sin locale, se elimina únicamente U+0301 y se aplica NFC; las tildes agudas no distinguen nombres, pero se conservan la `ñ`, la diéresis y los demás signos diacríticos, así como los seis caracteres en el interior; la implementación Ruby se registra mediante `sqlite3-ruby` con bandera determinista antes de SQL dependiente y no modifica el texto original que se persiste/presenta. Falta, error, UTF-8 inválido o vector discordante producen fallo cerrado | Issue #62 CA 3; DB §3.1, §4.4; Backend §4 |
| `AC-07` | Verificación transaccional en migración sintética y reversión íntegra | Base de pruebas aislada; migraciones de prueba **sintéticas** no incorporadas al esquema persistido de la aplicación | (a) Ejecutar una migración sintética válida y observar las comprobaciones PRAGMA reales; (b) simular en la prueba el retorno no válido de `integrity_check`; (c) crear una infracción de FK diferida en una prueba aislada para `foreign_key_check`. Confirmar además el modo de transacción `IMMEDIATE` por defecto | En (a) ambas comprobaciones reales corren antes del registro en `schema_migrations` y la versión queda registrada; en (b) y (c) se demuestra que el fallo de comprobación hace revertir los objetos/cambios de esquema y el registro de versión. La simulación es exclusiva del test, sin un hook de producción ni desactivar las FKs de la aplicación. El adaptador mantiene el modo `IMMEDIATE` | Issue #62 CA 4; Backend §3.1, §4; DB §4.6, §4.8 |
| `AC-08` | Protección `ar_internal_metadata` y aceptación/rechazo de reconstrucción aislada | Base vacía en ruta de candidato y entorno de prueba con `ar_internal_metadata` activa; una base activa sintética con datos persistidos | (a) reconstruir una base válida y verificar su aceptación solo después de completar la barrera, con migraciones y `schema_migrations` coherentes; (b) inducir un fallo de comprobación y verificar que el candidato se descarta sin abrirse al servicio ni recibir escrituras; (c) con una base activa que contenga datos sintéticos, verificar que una reconstrucción vacía válida no la sustituye ni sobrescribe; (d) verificar el entorno y las protecciones nativas de `ar_internal_metadata` | La base válida se activa solo en la inicialización sin una base activa con datos; una reconstrucción vacía nunca sustituye ni sobrescribe una base activa con datos persistidos, aunque pase la barrera; el fallo deja el candidato inactivo y conserva la base activa y su contenido; `ar_internal_metadata` mantiene su protección de entorno y nunca se usa para contar versiones | Issue #62 CA 5; Backend §4; DB §4.8 |
| `AC-09` | Datos sintéticos, ausencia de producto y documentación mínima | Repositorio resultante de la misión de implementación | Revisar esquema/migraciones, modelos, rutas, vistas, pruebas, cambios documentales introducidos por la implementación y guía mínima de desarrollo/pruebas | Cero datos financieros reales; cero tablas/modelos de dominio o técnicas de importación/cobertura; cero rutas o pantallas funcionales; la implementación no modifica `requirements/`, `domains/`, `process-flows/` ni `architecture/` respecto del baseline aprobado; procedimiento mínimo de desarrollo y pruebas documentado | Issue #62 Alcance, CA 6, CA 7; `AGENTS.md`; `D6` |
| `AC-10` | Restauración sintética antes de abrir escrituras | Base aislada y datos de prueba sintéticos | Crear copia consistente con SQLite Online Backup API, restaurarla a otro archivo aislado, registrar `norm()` y ejecutar los controles de versión, integridad y FK | La restauración sintética conserva su estado esperado y solo se acepta para escrituras tras pasar todos los controles. No se implementa una operación de backup de usuario ni se usan datos financieros reales | Issue #62 CA 8; D5, D6; Database Foundations §4.8 |

## 6. Evidencia de verificación requerida (para la misión de implementación)

> **Estado actual:** pendiente de implementación. Ninguna de las pruebas de
> esta tabla se ha ejecutado durante la redacción de esta SPEC.

| Criterio | Evidencia mínima exigible al cerrar el ticket de implementación |
| --- | --- |
| `AC-01` | Ejecución de arranque/test automatizado en `test` y comprobación real de arranque + petición HTTP en `development`, con salida registrada de respuesta exitosa. |
| `AC-02` | Comprobación automatizada o inspección verificable de la disponibilidad de Turbo y Stimulus en la app Rails y listado de rutas (`bin/rails routes` o equivalente) sin rutas funcionales. |
| `AC-03` | Ejecución desde una base vacía mediante `bin/rails db:create` + `bin/rails db:migrate`, comprobando tablas existentes (`schema_migrations`, `ar_internal_metadata`), ausencia de runner propio o uso de `PRAGMA user_version` como contador, paso por la barrera con aceptación solo tras controles satisfactorios y generación de `structure.sql`. |
| `AC-04` | Pruebas automatizadas sintéticas cubriendo versión conforme (`3.51.3` / `>= 3.53.0`), versión rechazada (`3.52.0`) y versión anterior sin backport acreditado, demostrando fallo cerrado. |
| `AC-05` | Pruebas automatizadas sobre conexiones nuevas comprobando `PRAGMA foreign_keys = 1` y fallo cerrado cuando la verificación no devuelve `1`. |
| `AC-06` | Pruebas automatizadas verifican registro mediante `sqlite3-ruby`, bandera determinista, ID `norm-v1` y versión Unicode fijada; prueban individualmente cada U+0009–U+000D/U+0020 al inicio, al final y dentro del texto; verifican `Straße → strasse`, `Σς → σσ`, `NULL → NULL`, `U+01F0 → U+006A U+030C → NFC U+01F0`, `U+0065 U+0301 → U+0065`, `José/Jose → jose`, `Málaga/Malaga → malaga`, `Peña → peña` frente a `Pena → pena`, `Pingüino → pingüino` frente a `Pinguino → pinguino`, y equivalencia de `U+03B1 U+0345 U+0301` con `U+03B1 U+0301 U+0345` (ambas → `U+03B1 U+03B9` tras NFD → full casefold → quitar U+0301 → NFC); además, que la entrada original no se modifica, el orden de registro y el fallo cerrado ante ausencia/error/UTF-8 inválido. |
| `AC-07` | Pruebas automatizadas de migración válida con PRAGMA reales, rollback al simular salida no válida de `integrity_check` y rollback por infracción FK diferida; comprobar `schema_migrations`, ausencia de cambios residuales y transacción `IMMEDIATE`. |
| `AC-08` | Prueba de reconstrucción válida aceptada y fallida rechazada; coherencia entre migraciones aplicadas y `schema_migrations`; no apertura del candidato por el servicio antes de aceptar; descarte ante fallo; demostrar que una reconstrucción vacía válida tampoco sustituye ni sobrescribe una base activa sintética con datos; conservación de la base activa previa y su contenido; y protecciones de `ar_internal_metadata`. |
| `AC-09` | Revisión del diff de implementación y del esquema resultante confirmando ausencia de tablas/modelos/rutas/reglas de producto, uso exclusivo de datos sintéticos, ausencia de cambios de implementación en `requirements/`, `domains/`, `process-flows/` y `architecture/` respecto del baseline aprobado, y presencia de la guía mínima de desarrollo y pruebas. |
| `AC-10` | Prueba de copia/restauración con Online Backup API en archivos aislados y datos sintéticos; comparar el estado restaurado esperado y verificar versión, `norm()`, `integrity_check` y `foreign_key_check` antes de abrir escrituras. |

## 7. Decisiones abiertas y supuestos explícitos

- **Ruta mínima de salud:** la ruta concreta (p. ej., el endpoint nativo `/up`
  de Rails 8.1.3) se confirma en la implementación sin añadir endpoints de
  negocio ni exponer información interna o financiera.
- **`norm-v1`:** su semántica queda definida en Database Foundations §3.1 y
  comprobada por AC-06. El runtime y la versión de los datos Unicode quedan
  fijados con el ID; cualquier salida distinta requiere nueva versión y
  reconstrucción de índices afectados.
- **Versión SQLite del entorno de implementación:** si la biblioteca SQLite
  disponible localmente o en CI no satisface
  [Database Foundations §4.2](../architecture/database-foundations.md)
  (`>= 3.51.3`, `3.52.0` rechazada, o backport con corrección WAL-reset
  acreditada), la implementación debe bloquearse y reportarlo en lugar de
  relajar la comprobación.
- **Modo de diario y copias cifradas:** el modo `WAL` frente a rollback y la
  operativa de copias cifradas/restauración periódica se concretarán fuera de
  `SPEC-001` conforme a `D5` y Database Foundations §4.2, §4.6 y §4.8.
- **Autenticación privada monousuario (`D5`):** se incorporará cuando existan
  recursos o flujos de producto; no se anticipa en `SPEC-001`.

## 8. Referencias

- [Metodología](../METHODOLOGY.md)
- [Architecture Foundations (`D1`–`D6`)](../architecture/README.md)
- [Database Foundations](../architecture/database-foundations.md)
- [Backend & API Foundations](../architecture/backend-foundations.md)
- [Frontend & UI Foundations](../architecture/frontend-foundations.md)
- [Inventario de User Flows](README.md)
- [Issue #62 — DEV · Misión 1: base ejecutable Rails, Hotwire y SQLite](https://github.com/jmartinlabs/myfinanzas-next/issues/62)
- [Issue #61 — NEXT · Bloque 7: secuencia incremental de misiones funcionales](https://github.com/jmartinlabs/myfinanzas-next/issues/61)
