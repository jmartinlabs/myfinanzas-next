# Backend & API Foundations

## 1. Propósito y límites

Este documento fija las convenciones generales del backend de MyFinanzas Next
y su integración tecnológica. `requirements/` sigue siendo la única fuente
permanente de reglas y cálculos financieros. Los contratos concretos, errores,
endpoints y coordinación detallada con frontend se especifican progresivamente
en las misiones funcionales; este documento no repite los Process Flows ni
describe las 83 capacidades una por una.

Se mantienen D1–D6 y el [modelo canónico de Database Foundations](database-foundations.md).
No se amplían requisitos, capacidades, entidades ni atributos. No se inicia
implementación en esta fase.

## 2. Decisión tecnológica

Se adopta **Ruby + Ruby on Rails + Active Record selectivo + la gema oficial
`sqlite3` + SQLite**, para la aplicación privada monousuario alojada en un
único servidor con almacenamiento persistente local. La versión SQLite
efectiva debe respetar la política de Database Foundations §4.2, incluida la
corrección del WAL-reset bug.

Rails se usa como monolito modular, aprovechando convenciones de carga,
configuración, rutas, controladores, tareas y pruebas. Los namespaces reflejan
los módulos aprobados. Los casos de uso coordinan operaciones interdominio y
son dueños de sus transacciones conforme a D4. No se introducen Engines,
Packwerk, CQRS, bus de eventos intraproceso, servicios de fondo ni capas de
repositorio por tabla sin una necesidad demostrada.

### 2.1 Active Record selectivo

Active Record sirve para mapear las entidades persistidas, asociaciones
explícitas, consultas sencillas, persistencia habitual y transacciones. Los
nombres de tablas singulares `snake_case`, las PK textuales y las claves de
asociación se declaran de acuerdo con el modelo lógico; no se agregan `id`,
timestamps ni otras columnas por convención.

Las reglas y cálculos permanecen en el dominio propietario. Los modelos no
ocultan operaciones financieras mediante callbacks ni se usan validaciones del
ORM como sustituto de restricciones, índices únicos, claves foráneas o
triggers de SQLite. SQL directo se limita a los objetos y operaciones que el
DSL de Rails no representa fielmente: tablas `STRICT`, triggers, índices de
expresión o parciales y comprobaciones específicas de SQLite.

El importe monetario se maneja en céntimos enteros y se valida contra el rango
de `INTEGER` aprobado. Los cuatro atributos lógicos `Decimal` aprobados se
persisten como texto decimal canónico y se convierten exactamente con
`BigDecimal` o aritmética racional. No se usa `Float`, `REAL`, el tipo Rails
`:decimal`/NUMERIC para esos atributos ni agregados SQLite para magnitudes
monetarias derivadas. La forma exacta, el desbordamiento y el redondeo siguen
Database Foundations y los requisitos propietarios.

## 3. Convenciones de operación

- **Entradas:** distinguir comandos mutantes y consultas. Validar estructura y
  representación en el borde, conservando las diferencias entre ausencia,
  cero y valor. Los contratos concretos indican los campos necesarios y sus
  requisitos fuente.
- **Resultados y fallos:** distinguir operación completada, rechazo sin
  efectos parciales, advertencia que requiere confirmación, conflicto de
  estado/concurrencia y error técnico. Referenciar las reglas que originan
  advertencias o rechazos sin copiarlas.
- **Confirmaciones:** una confirmación corresponde a la operación concreta y
  al conjunto concreto de advertencias presentado. Es efímera y no crea
  persistencia. No se espera a la persona dentro de una transacción.
- **Transacciones:** el caso de uso coordinador es dueño de la unidad atómica.
  Los efectos que participan en un proceso se confirman juntos o se revierten
  juntos.
- **Idempotencia:** reenviar una misma solicitud mutante tras perder la
  respuesta no duplica efectos financieros. El reintento técnico se distingue
  de la detección de duplicados de negocio. Cada contrato define la identidad
  del intento y el resultado que se reproduce. No se añade una entidad genérica
  de idempotencia: si el modelo aprobado no permite probar la garantía para un
  caso, se detiene ese diseño y se solicita la decisión necesaria antes de
  implementar.
- **Consultas:** las respuestas que reúnen dominios representan una lectura
  coherente. Cada dominio aporta su consulta o cálculo canónico; quien coordina
  compone los resultados, sin duplicar fórmulas ni persistir magnitudes
  derivadas (`INF-003`).

### 3.1 Revalidación D4

La prevalidación y cualquier confirmación humana ocurren fuera de una
transacción. La fase final abre una transacción SQLite breve de escritura,
vuelve a leer y revalida filas, invariantes, consultas de ausencia y
advertencias confirmadas antes de escribir. Rails 8.1.3 configura el adaptador
SQLite con modo de transacción `IMMEDIATE` por defecto; se conserva ese
comportamiento en la línea Rails adoptada. No se asume bloqueo de filas.

Si una advertencia nueva requiere confirmación, se revierte sin escrituras,
se solicita confirmación fuera de la transacción y se repite la fase final con
lecturas frescas. Los errores y conflictos revierten todos los efectos
participantes. El límite de espera por contención es acotado y el reintento
técnico repite la operación desde lecturas nuevas.

## 4. SQLite, conexiones y migraciones

La base sigue el [diseño físico aprobado](database-foundations.md): un archivo
SQLite local, las 29 tablas de dominio `STRICT`, FKs activas con nulabilidad
según el modelo lógico, restricciones e índices justificados y los objetos de
integridad aprobados. `norm()` se ofrece mediante una única extensión SQLite
versionada, con semántica idéntica en cada cliente: Active Record carga esa
extensión en cada conexión y el cliente SQLite usado por Rails para reconstruir
`structure.sql` la carga mediante `structure_load_flags`. No basta con
registrarla en la conexión de Active Record, porque la carga SQL usa otro
proceso y otra conexión. Las conexiones verifican versión SQLite y activación
efectiva de FKs; las comprobaciones y migraciones fallan de forma cerrada si
no pueden satisfacer estos requisitos.

Se usa el migrador nativo de Rails (`bin/rails db:migrate`) y
`schema_migrations` como la única fuente de versiones del esquema. No se usa
`PRAGMA user_version`, un runner propio ni otra tabla propia de versionado.
Las migraciones aplicadas son inmutables y se corrigen mediante nuevas
migraciones hacia delante. No se desactiva la transacción DDL.

Rails conserva `ar_internal_metadata` habilitada como tabla técnica nativa.
Su metadato de entorno no es una fuente de versiones. Se mantienen las
protecciones nativas frente a operaciones destructivas accidentales en
entornos protegidos, incluido `production`; no se deshabilita ni se omite esa
comprobación en tareas de base de datos.

El adaptador SQLite de Rails admite transacciones DDL. En cada migración,
`PRAGMA foreign_key_check` debe ejecutarse dentro de la migración, devolver cero
violaciones y hacerlo antes de que la migración retorne. Rails registra la
versión en `schema_migrations` dentro de la misma transacción; si la migración
o la comprobación falla, se revierte tanto el cambio del esquema como el
registro de versión. Las conexiones usadas para tareas de base de datos
registran y verifican `norm()` antes de cualquier control que dependa de ella.

Se configura `structure.sql` como formato de esquema Rails porque el formato
Ruby no conserva fielmente triggers y otros objetos SQL. Rails incluye en el
dump las versiones registradas en `schema_migrations`. El archivo es una
representación para reconstrucción, no otro marcador de versión. Rails 8.1.3
no propaga el código de salida del proceso SQLite que carga el archivo. Por
eso, la carga se mantiene en el ciclo nativo de `db:schema:load`, con una
integración acotada alrededor del cargador: pasa `-bail` y la carga de la
extensión `norm()` por `structure_load_flags`, y comprueba el estado de salida
antes de retornar. Si el proceso falla, levanta un error antes de que Rails
registre `ar_internal_metadata`. No sustituye el migrador ni introduce un
runner de migraciones.

Toda reconstrucción se dirige primero a un archivo aislado que no está en
servicio. Antes de aceptarlo, la integración compara desde una base limpia las
definiciones de tablas `STRICT`, FKs, restricciones, índices y triggers con el
esquema aprobado; comprueba la disponibilidad y semántica esperada de `norm()`
antes de evaluar índices de expresión; confirma que
`schema_migrations` refleja ese esquema y que `ar_internal_metadata` conserva
el entorno; y exige `PRAGMA integrity_check` y `PRAGMA foreign_key_check`
satisfactorios. La barrera se ejecuta después de que termine la tarea nativa y
antes de incorporar el archivo al servicio. Si la carga o cualquier
comprobación falla, se descarta el archivo aislado —aunque Rails ya haya
escrito metadatos técnicos— y no se atienden escrituras con él. Todas las
rutas de reconstrucción usan esta barrera; ninguna carga directa en el archivo
operativo se considera válida.

Las copias de seguridad permanecen cifradas y consistentes conforme a D5 y a
Database Foundations §4.8. Restaurar datos desde una copia y reconstruir el
esquema desde `structure.sql` son operaciones distintas: ambas requieren
verificar versión de SQLite, `norm()`, integridad referencial y consistencia
antes de reabrir escrituras. La estrategia de copia no convierte el snapshot
de esquema en una fuente paralela de versionado.

## 5. Pruebas y evolución

Se aprovechan las pruebas integradas de Rails y las tareas convencionales de
Bundler. Los controles incrementales de D6 cubren módulos, cálculos exactos,
atomicidad, concurrencia, idempotencia y restauración con datos sintéticos.
La reconstrucción desde `structure.sql` se verifica al cambiar el esquema,
incluyendo una comparación de todos los objetos SQLite aprobados y controles
de `norm()` e integridad.

Este documento no especifica endpoints exhaustivos, autenticación detallada,
paquetes, middleware, infraestructura adicional ni código ejecutable. Esas
decisiones se desarrollan cuando una misión funcional o una necesidad de
operación las justifique, coordinadas con frontend y sin modificar las reglas
financieras fuera de `requirements/`.

## 6. Fuentes técnicas primarias

- [Rails Active Record Migrations](https://guides.rubyonrails.org/active_record_migrations.html)
- [Rails SQLite3Adapter 8.1.3](https://api.rubyonrails.org/v8.1.3/classes/ActiveRecord/ConnectionAdapters/SQLite3Adapter.html)
- [Rails SchemaMigration 8.1.3](https://github.com/rails/rails/blob/v8.1.3/activerecord/lib/active_record/schema_migration.rb)
- [Rails InternalMetadata 8.1.3](https://github.com/rails/rails/blob/v8.1.3/activerecord/lib/active_record/internal_metadata.rb)
- [Rails DatabaseTasks 8.1.3](https://github.com/rails/rails/blob/v8.1.3/activerecord/lib/active_record/tasks/database_tasks.rb)
- [Rails Active Record Basics](https://guides.rubyonrails.org/active_record_basics.html)
- [Rails Active Record Validations](https://guides.rubyonrails.org/active_record_validations.html)
