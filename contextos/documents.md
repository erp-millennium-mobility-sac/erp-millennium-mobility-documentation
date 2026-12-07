# Contexto `documents` — ERP Millennium Mobility

**Fuente:** diccionario de datos (§2.7, D-106, D-125 y D-189), las [convenciones de la API](../convenciones-de-la-api-millennium-mobility.md) (§8), el [mapa de contextos](../mapa-de-contextos-millennium-mobility.md) y el código. Si este documento y el diccionario no coinciden, manda el diccionario.

**Cómo leerlo.** `documents` es un módulo de la plataforma (D-125): genera los archivos que salen del sistema y guarda los que los contextos conservan. Las columnas de `generated_documents` y `kept_files` están en el diccionario (§2.7); el contrato de la exportación —el `303`, las rutas, el recurso del documento y sus errores—, en las convenciones (§8).

---

## 1. Qué es y qué no es

**Qué es.** Dos almacenes de archivos:

- **Los documentos generados**: el Excel de una lista, el exportable de stock o el PDF del borrador de una orden de compra. Un documento se genera para un pedido, se reutiliza mientras un pedido igual lo pida y sus datos no cambien, y después vence (D-106, D-125).
- **Los archivos estables**: el logo y la firma de una plantilla, el PDF de una orden enviada, el comprobante y el XML de una factura, el archivo de una nota de crédito o de un documento de una unidad, el comprobante de un pago, y el archivo y el informe de una carga. Se guardan bajo una llave y no vencen (D-189).

**Las tablas que posee**

| Tabla | Qué guarda | Diccionario |
|---|---|---|
| `generated_documents` | Cada documento generado: su huella, la de su alcance, su clase, su formato, su estado, dónde vive su archivo y hasta cuándo se reutiliza | §2.7 |
| `kept_files` | Cada archivo estable: su llave, su tipo, su empresa y dónde vive | §2.7 |

**Lo que parece suyo y no lo es:**

- **Qué dice el archivo** lo escribe el contexto que exporta, con los criterios de su lista; `documents` no conoce ninguna lista.
- **Quién puede exportar** lo decide la ruta de la lista, con su permiso; la ruta del documento solo pide sesión (DOC-R04).
- **El alcance de cada clase de documento y la versión de sus datos** los declara el contexto dueño de la clase; `documents` los usa para la huella (DOC-R01, DOC-R03).
- **Qué registro nombra un archivo estable** lo guarda el contexto dueño del registro, con la llave del archivo.

## 2. Ciclo de vida de cada agregado

### Documento generado

| Momento | Qué pasa |
|---|---|
| Alta | Un pedido reclama su huella y lo inserta `generando`, bajo una reserva (DOC-R02, DOC-R07) |
| Generación | Se escribe con la sesión y el alcance de quien pide (DOC-R05), con un cupo de la instancia (DOC-R06), y queda `listo`, o `fallido` con el código de su error |
| Reutilización | Un pedido igual lo responde mientras está vigente (DOC-R01) |
| Vencimiento | Pasada su vigencia queda `vencido` y su contenido se vacía (DOC-R08) |
| Nunca | Se borra la fila |

### Archivo estable

Se guarda o se reemplaza por su llave y no vence. Lo abre quien alcanza su empresa (DOC-R11). Un archivo que escribió una transacción revertida se descarta.

## 3. Flujos funcionales

### F1 · Exportar una lista

- **Quién:** quien lee la lista, con el permiso de su ruta. Desde el botón de exportar de cada lista, o «Exportar stock» en Herramientas › Reportes.
- **Pasos:** el frontend pide la ruta de la lista con el `Accept` de Excel y sus criterios. El backend arma la huella (DOC-R01) y responde `303 See Other` hacia `/api/v1/documents/{id}`; el navegador sigue la redirección y lee el documento como JSON: su estado, el nombre de su archivo (DOC-R10) y, ya listo, su dirección de descarga y hasta cuándo se reutiliza. Mientras está en generación, el frontend lo vuelve a leer cada segundo, por dos minutos como máximo; listo, lo descarga de `/api/v1/documents/{id}/file` (DOC-R09).
- **Si falla:** el error de la lista, como JSON, si rechaza a quien pide (DOC-R05); `503 DOCUMENTS_BUSY` sin cupo (DOC-R06); `404 DOCUMENT_NOT_FOUND` para un documento de otro alcance (DOC-R03); `410 DOCUMENT_EXPIRED` para uno vencido, que el frontend pide de nuevo una vez (DOC-R08).

### F2 · El PDF de una orden de compra

- **Quién:** quien lee las órdenes (`compras.ver`), desde el formulario de una orden (`GET /purchase-orders/{id}/pdf`).
- **Pasos:** el PDF de un borrador es un documento generado, como una lista (F1); el de una orden enviada es un archivo estable, y la ruta lo responde tal cual.

### F3 · Guardar y abrir un archivo estable

- **Quién:** el servicio de un contexto, por `KeptFileStore`, dentro de su transacción: `fleet` (los documentos de una unidad), `procurement` (las plantillas, las órdenes enviadas, las facturas, las notas y los pagos) e `imports` (las cargas).
- **Pasos:** guarda el archivo bajo su llave, con la empresa de su registro; si su transacción se revierte y la llave la escribió primero, registra su descarte (DOC-R11). Lo abre por su llave, solo si alcanza su empresa.

## 4. Reglas de negocio

Las pruebas son de `src/test/java/.../documents`. Los tiempos y los topes son los valores por omisión de `application.yaml`, que cada entorno puede cambiar.

| Id | Regla | Fuente | Capa | Prueba | Estado |
|---|---|---|---|---|---|
| DOC-R01 | Un pedido igual reutiliza su documento: la huella del pedido junta la clase, el formato, los criterios, el alcance efectivo de quien pide (DOC-R03), el idioma, la zona de sus momentos y la versión de los datos que lee la clase, así que un dato que cambia da otro documento. Un documento listo se reutiliza mientras está vigente, diez minutos (`documents.reuse-for`) | §2.7, D-106, D-125 | Servicio | `DocumentPlatformIntegrationTests`, `DocumentKeysTests`, `GeneratedDocumentTests` | ✅ |
| DOC-R02 | Hay a lo sumo un documento `generando` o `listo` por huella, y la base lo exige: dos pedidos iguales a la vez lo generan una vez. El que no lo reclama lo espera leyendo la tabla hasta diez segundos (`documents.wait-for`), y si sigue en generación lo responde así; a lo sumo veinte pedidos por instancia esperan a la vez (`documents.max-waiting`), y el siguiente responde enseguida | §2.7, D-125 | Base, Servicio | `DocumentPlatformIntegrationTests`, `DocumentsMaxWaitingIntegrationTests` | ✅ |
| DOC-R03 | El alcance efectivo de cada clase se escribe siempre igual y nunca nombra la cuenta: las asignaciones de los permisos con que se lee la clase, con su empresa, su sede, su marca y su área, sus banderas de visibilidad, el permiso de un catálogo general o `SYSTEM`. Dos personas que ven lo mismo comparten documentos, y dos que ven distinto nunca. Cada lectura de un documento y de su archivo recalcula el alcance de quien pide: uno generado para otro alcance responde `404`, como el registro de una empresa fuera de alcance | §2.7, D-125 | Servicio | `DocumentScopesTests`, `DocumentScopesCharacterizationTests`, `DocumentPlatformIntegrationTests` | ✅ |
| DOC-R04 | Las rutas de los documentos solo piden sesión, ni rol ni permiso: el permiso ya lo exigió la lista que respondió el `303` | D-125 | Servicio | `DocumentPlatformIntegrationTests` | ✅ |
| DOC-R05 | Un documento se genera en su propio hilo con la sesión, el alcance y la Row Level Security de quien pide, en una transacción de solo lectura. Si la lista rechaza a quien pide, su error es la respuesta y el documento queda `fallido` | D-125 | Servicio | `DocumentPlatformIntegrationTests` | ✅ |
| DOC-R06 | Una instancia genera a lo sumo dos documentos a la vez (`documents.max-concurrent-generations`), en orden de llegada; un pedido espera un cupo hasta treinta segundos (`documents.permit-wait`), y sin cupo su documento falla y responde `503 DOCUMENTS_BUSY`. El tope es por instancia | D-125 | Servicio | `DocumentsBusyIntegrationTests` | ✅ |
| DOC-R07 | El pedido que genera un documento lo reserva por dos minutos (`documents.lease-for`) y renueva la reserva al empezar a escribirlo. Si su instancia ya no está y la reserva vence, otro pedido igual lo retoma y lo genera; desde entonces ninguna escritura del primero cambia el documento, ni lo marca fallido | D-125 | Servicio | `DocumentPlatformIntegrationTests`, `GeneratedDocumentTests` | ✅ |
| DOC-R08 | Un documento listo cuya vigencia terminó queda `vencido` y su contenido se vacía: lo vence el siguiente pedido igual, que genera otro, o un proceso programado que corre cada quince minutos (`documents.expire-check-interval`) en una sola instancia a la vez. Las filas nunca se borran. Leer uno vencido, o uno cuyo archivo ya no está, responde `410 DOCUMENT_EXPIRED` | §2.7, D-125 | Servicio | `GeneratedDocumentExpiryTaskTests`, `DocumentPlatformIntegrationTests` | ✅ |
| DOC-R09 | El archivo se escribe primero en un archivo temporal y se guarda en DigitalOcean Spaces si hay un bucket (`DOCUMENTS_SPACES_BUCKET`), o en la base si no. Desde la base, `/file` responde el archivo como adjunto, con el tipo de su formato —`xlsx` o `pdf`—; desde Spaces, un `302` a una dirección firmada por cinco minutos que lo guarda con el mismo nombre | §2.7, D-125 | Servicio | `SpacesDocumentStorageTests`, `DocumentPlatformIntegrationTests` | ✅ |
| DOC-R10 | El archivo se llama `<nombre de la lista>-<hoy en Lima>.<extensión>`, como `monedas-2026-10-20.xlsx`: el nombre de la lista en el idioma del pedido, sin tildes y de hasta 100 caracteres, cortado sin terminar en guion | D-106 | Servicio | `GeneratedDocumentTests`, `MessageSourceDocumentFileBaseNamesTests` | ✅ |
| DOC-R11 | Un archivo estable se guarda o se reemplaza por su llave, con la empresa de su registro, y la Row Level Security lo muestra solo a quien alcanza esa empresa. Vive en Spaces si hay un bucket, y si no en la base; con el bucket se siguen abriendo los que guardó la base. Guardar dice si escribió la llave por primera vez, y solo entonces quien llama registra su descarte para un rollback: una llave que ya existía puede ser la de un registro confirmado | §2.7, D-189 | Base, Servicio | `KeptFileStoreUpsertTests`, `KeptFileStoreChoiceTests`, `KeptFilesBeforeTheBucketTests`, `SpacesKeptFileStoreTests` | ✅ |

## 5. Relación con otros contextos

**`documents::acl`** (`documents/interfaces/acl`) es su puerta, y `documents` no depende de nadie (`allowedDependencies = {}`).

| Miembro | Para qué | Quién lo usa |
|---|---|---|
| `DocumentService`, con `DocumentRequest`, `DocumentContent` y `DocumentSeeOther` | Pedir el documento de una exportación y responder su `303` (F1) | `localization`, `iam`, `organization`, `vehiclecatalog`, `equipment`, `fleet`, `financing`, `procurement` y `reporting` |
| `DocumentKind` con `DocumentScopes` | Declarar cada clase de documento: su nombre, el de su archivo, su alcance y la versión de sus datos | Los mismos contextos, uno o más beans cada uno |
| `KeptFileStore` | Guardar, abrir y descartar un archivo estable (F3) | `fleet`, `procurement` e `imports` |

**Lo que usa de `shared`:** el alcance de quien pide (`CurrentAccessScope`) y la ejecución de un proceso programado en una sola instancia. La versión de los datos de cada clase la da el contexto que la declara, que la lee de sus tablas en `data_versions`.

**Frontend.** No tiene un contexto propio: `shared/infrastructure/api/document-download.ts` pide la exportación, sigue el `303`, lee el documento hasta que esté listo y descarga su archivo, para todas las listas.
