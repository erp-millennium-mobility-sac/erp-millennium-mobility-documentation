# Contexto `imports` — ERP Millennium Mobility

**Fuente:** diccionario de datos (§11.8, D-125, D-189, D-200, D-201 y D-262), el [mapa de contextos](../mapa-de-contextos-millennium-mobility.md) (§5.1, §5.3 y §6.5) y el código. Si este documento y el diccionario no coinciden, manda el diccionario.

**Cómo leerlo.** `imports` es el registro de las cargas de archivos, un módulo de la plataforma (D-262). Sus reglas son las **SHR-R01 a SHR-R13 del diccionario, §11.8**: este documento las cita y no las copia. Las columnas de `import_batches` están en el diccionario (§11.8), la ruta y sus errores en las convenciones (§2.2 y §7.2), y la pantalla Herramientas › Cargas de archivos en procesos y pantallas.

---

## 1. Qué es y qué no es

**Qué es.** El registro de cada carga masiva de un archivo —la declaración del impuesto vehicular, la lista de la garantía mobiliaria de un fondo y la migración inicial desde el libro de stock—, con su archivo, su informe de fallos y sus conteos (SHR-R01, SHR-R02). Y el mecanismo que comparten las cargas para leer sus libros, escribir su informe y correr una a la vez: un *Cohesive Mechanism* que viaja con su registro (SHR-R06 a SHR-R10).

**Tabla que posee:** `import_batches` (§11.8).

**Lo que parece suyo y no lo es:**

- **Lo que cada carga actualiza** es del contexto dueño: el impuesto vehicular, de `fleet`; la garantía mobiliaria, de `financing` (D-279); la carga inicial la orquesta `procurement`, porque las unidades nacen con su factura (D-200). `imports` no escribe ninguna de esas tablas ni conoce sus reglas: solo registra el lote.
- **Los archivos** se guardan en `kept_files`, del módulo `documents`, por `KeptFileStore` (D-189).
- **El nombre de quien cargó y la empresa** son de `iam` y de `organization`, que `imports` pide por los puertos de `audit::acl` (SHR-R11).

## 2. Ciclo de vida del agregado

**`ImportBatch`** es una fila por carga terminada. Se escribe una sola vez, al final de la carga, en su misma transacción, y no cambia ni se borra (SHR-R01). Una carga que falló en todas sus filas también deja su fila, con su informe. No tiene estados. Una carga no se deshace; las cesiones que abre la lista de la garantía y las declaraciones del impuesto vehicular nombran la carga de la que salieron.

## 3. Flujos funcionales

### F1 · Una carga registra su lote

- **Quién:** la carga de un contexto —`fleet` (`/tax-declaration-imports`), `financing` (`/fund-assignment-imports`) o `procurement` (`/initial-migration-imports`)—, con el permiso de su carga y `habilitacion.ver_cargas` en la empresa (SHR-R05).
- **Pasos:** lee el libro con `ImportWorkbookReader` (SHR-R06 a SHR-R08); toma el candado de su tipo y su empresa (`ImportLocks`, SHR-R10), el de la transacción en el impuesto vehicular y la garantía, y uno de sesión en la carga inicial, que corre en varias transacciones; aplica sus filas con sus propias reglas; escribe el informe con `ImportReportWriter` (SHR-R09); y registra el lote con `ImportBatchCommandService`, que exige la transacción de la carga, revisa que los conteos cuadren y que haya informe si fallaron filas (SHR-R02), firma con la cuenta de la sesión y guarda el archivo y el informe en `kept_files`, bajo una llave de su contenido (SHR-R03).
- **Si falla:** una carga del mismo tipo que ya corre en la empresa responde `409 IMPORTBATCH_CONFLICT` (`ImportRefusals.conflict()`); un archivo que no es un libro válido, `422` antes de leer filas (`IMPORTBATCH_FILE_TYPE`, `IMPORTBATCH_FILE_UNREADABLE`, `IMPORTBATCH_HEADERS_MISMATCH`, `IMPORTBATCH_EMPTY` o `IMPORTBATCH_TOO_MANY_ROWS`).

### F2 · Leer las cargas

- **Quién:** quien tiene `habilitacion.ver_cargas` donde actúa (SHR-R04), en Herramientas › Cargas de archivos (`GET /api/v1/imports`, `/{id}`, `/{id}/error-report` y `/{id}/file`).
- **Resultado:** las cargas de la empresa elegida —una que no alcanza responde una lista vacía—, filtradas por tipo, por un período `[desde, hasta)` del momento de la carga y por el nombre del archivo, y ordenadas por el momento, el tipo o el nombre del archivo; cada una con quién cargó por el nombre de su colaborador (SHR-R11), sus conteos, el informe de fallos y el archivo cargado, con su nombre original. El informe se descarga como `errores-<tipo>-<día de la carga>.xlsx`, con el día en la zona de la empresa.
- **Si falla:** `404` con `IMPORTBATCH_NOT_FOUND` para una carga que no existe o es de una empresa que no lee, `IMPORTBATCH_REPORT_NOT_FOUND` para una carga sin informe o `IMPORTBATCH_FILE_NOT_FOUND` si el archivo ya no está en el almacén.

## 4. Reglas de negocio

Son las del diccionario, §11.8, con su número: **SHR-R01 a SHR-R13**. Las pruebas que las cubren son las de este módulo —`FileLoadsMigrationTests`, `ImportBatchQueryServiceImplTests`, `ImportCellTests`, `ImportReportWriterTests`, `ImportWorkbookReaderTests` y `PostgresImportLocksReleaseFailureTests`— y las de cada carga en su contexto: `FleetImportsIntegrationTests` (`fleet`), `FundAssignmentImportsIntegrationTests` (`financing`) e `InitialMigrationIntegrationTests` (`procurement`). Las reglas propias de cada carga están en [fleet.md](fleet.md), [financing.md](financing.md) y [procurement.md](procurement.md).

## 5. Relación con otros contextos

**`imports::acl`** es una puerta repartida (mapa de contextos §5.1): cada tipo lleva `@NamedInterface("acl")` sin dejar su capa, y los de sus firmas entran con él (`propagate`); `ModularityTests` la verifica.

| Miembro | Para qué | Quién lo usa |
|---|---|---|
| `ImportBatchCommandService` | Registrar el lote de una carga | `fleet`, `financing` y `procurement` |
| `ImportBatchQueryService` | Leer una carga y nombrar las cargas de una lista | `fleet` (la respuesta de su carga y la carga de una declaración), `financing` (la respuesta de su carga y la carga que abrió una cesión) y `procurement` (la respuesta de la carga inicial) |
| `ImportOutcome`, `ImportResultResource` y su ensamblador | La respuesta de una carga | `FleetImportsController`, `FundAssignmentImportsController` e `InitialMigrationImportsController` |
| `ImportLocks` | Una carga de un tipo a la vez por empresa | `fleet`, `financing` y `procurement` |
| `application/spreadsheets` | Leer el libro y escribir el informe | `fleet`, `financing` y `procurement` |
| `ImportReading`, `ImportRefusals` (`interfaces/acl`) | Quién lee las cargas de una empresa y la negativa de una carga que ya corre | `fleet`, `financing` y `procurement` |

**Lo que usa:** de `audit::acl`, `AuditActorLookupPort` y `AuditCompanyLookupPort`, para el nombre de quien cargó, la empresa de cada carga y su zona; de `documents::acl`, `KeptFileStore`, sobre el que implementa su propio puerto `ImportBatchFileStore` (`ImportBatchFileStoreAdapter`). Declara `allowedDependencies = {"audit::acl", "documents::acl"}`.
