# Contexto `audit` — ERP Millennium Mobility

**Fuente:** diccionario de datos (§13, D-102, D-105, D-129, D-149, D-161, D-193, D-198, D-287, D-288, D-359 y D-363), el [mapa de contextos](../mapa-de-contextos-millennium-mobility.md) (§5.1, §5.3 y §6.5) y el código. Si este documento y el diccionario no coinciden, manda el diccionario.

**Cómo leerlo.** `audit` es la bitácora de cambios, un módulo de la plataforma. Las columnas de `change_logs` están en el diccionario (§13.1), la ruta y sus errores en las convenciones (§2.2 y §7.2), y la pantalla Herramientas › Bitácora de cambios en procesos y pantallas.

---

## 1. Qué es y qué no es

**Qué es.** El registro de **qué hizo alguien con un registro**: quién cambió qué campo, de qué valor a cuál, cuándo y, si el cambio es delicado, por qué. Por ejemplo, la corrección de una placa mal digitada o de una tasa de cambio, el cierre de una cesión o la anulación de una factura (§13).

**Tabla que posee:** `change_logs` (§13.1).

**Lo que parece suyo y no lo es:**

- **Lo que pasó con una unidad, una cesión, un equipo o una cuenta** lo responden sus propias historias —los estados, las cesiones, las instalaciones, las asignaciones y los bloqueos—, de sus contextos. La bitácora responde otra pregunta y no reemplaza a ninguna (§13.2).
- **Qué cambio es delicado y qué campo es confidencial** lo decide el contexto que hace el cambio, dueño de esa regla, no la bitácora (AUD-R05).
- **El nombre de una cuenta, la empresa y el área de una fila** son de `iam` y de `organization`: la bitácora los pide por sus puertos, sin leer sus tablas (AUD-R11). Lo mismo el nombre legible del registro de una fila, que es de su contexto dueño (AUD-R17).
- **Las altas y las bajas** no dejan filas: una fila nueva ya registra quién la creó, y nada se borra en este sistema (§13.1).

## 2. Ciclo de vida del agregado

**`ChangeLogEntry`** es una fila por campo cambiado. Nace en la misma transacción que el cambio que registra, por `ChangeLogCommandService`, y desde entonces no cambia ni se borra (AUD-R01): un registro equivocado se corrige con un cambio nuevo, que deja su propia fila. No tiene estados.

## 3. Flujos funcionales

### F1 · Registrar un cambio

- **Quién:** el servicio de un contexto que modifica un registro cuyo cambio la bitácora guarda:
  - `localization`: la corrección de una tasa de cambio (`exchange_rates`).
  - `organization`: la corrección o la mudanza de la dirección de una empresa, una sede o una ubicación (`companies`, `branches`, `locations`; D-305).
  - `fleet`: de la unidad (`vehicles`), la corrección de la placa o del VIN, su primera placa, los hitos de la habilitación —el ingreso, el inicio de la inmatriculación, el título y su fecha y la recepción de las placas— y el traspaso; el serial de una instalación (`vehicle_equipments`), y el costo y la moneda que tuvo hasta D-339, que la bitácora conserva; los datos de una llave (`vehicle_keys`); y la anulación de una lectura de kilometraje (`vehicle_mileage_readings`).
  - `funds`: el cierre de una cesión (`vehicle_fund_assignments`), a mano o por la carga de la garantía.
  - `procurement`: si un proveedor es dealer y la corrección o la mudanza de su domicilio (`suppliers`); los cambios de una plantilla (`purchase_order_templates`); el área de una orden, una factura, una nota o un pago (`purchase_orders`, `purchase_invoices`, `credit_notes`, `supplier_payments`); el archivo de una factura, de una nota o de un pago, con su nombre; la orden de una factura (`purchase_order_id`); la anulación de una factura, una nota o un pago; y la aplicación de un pago que pasa de una orden a su factura (`payment_applications`).
- **Pasos:** el contexto pide `recordChange` o `recordChanges` por `audit::acl`, con la tabla, el identificador interno y el público del registro, su empresa y su marca y, en compras, su área (D-288), el campo, los dos valores, si el cambio es delicado y el motivo. Los demás contextos no dan área.
- **Qué revisa el sistema:** que la entidad, de hasta 50 caracteres, y el campo, de hasta 60, no vayan vacíos, y que la marca y el área vayan con su empresa (AUD-R03, AUD-R07, AUD-R14); que un cambio delicado traiga su motivo (AUD-R04). Un lote se guarda entero o no se guarda.
- **Si falla:** la anotación vuelve como error de validación y el contexto descarta sus escrituras: el cambio y su fila se guardan juntos o no se guarda ninguno. Por eso la bitácora escribe solo dentro de la transacción de quien hace el cambio (AUD-R15).

### F2 · Leer la bitácora

- **Quién:** quien tiene `bitacora.ver`, en Herramientas › Bitácora de cambios (`GET /api/v1/change-logs`). La ficha de una unidad y una cesión cerrada abren la pantalla en la historia de su registro. La pantalla toma de `GET /api/v1/change-logs/fields` qué entidades y campos ofrece y cómo muestra cada valor (AUD-R16).
- **Qué revisa el sistema:** las filas que alcanza con el permiso, por empresa, por marca y por área, en una misma asignación (AUD-R06, AUD-R14); los valores que puede ver de un campo confidencial (AUD-R08); los filtros —empresa, entidad, registro, campo, área— y el período (AUD-R09).
- **Resultado:** cada fila nombra a quien hizo el cambio por su colaborador (AUD-R11), su área, si la tiene, y su registro por su nombre legible (`recordLabel`, AUD-R17). La pantalla lo muestra en la columna «Registro» y, desde el detalle, abre la ficha del registro cuando tiene una y la sesión la lee. Una fila fuera de su alcance no responde `403`: no está en la lista.

## 4. Reglas de negocio

Las pruebas son de `src/test/java/.../audit`, salvo las que nombran otro contexto: `VehicleChangeLogIntegrationTests` y `VehicleEquipmentIntegrationTests` (`fleet`), `PurchaseOrderTemplatesIntegrationTests`, `ProcurementConfidentialChangeLogFieldsAdapterTests`, `SupplierPaymentAuditTests` y `ProcurementAreasMigrationTests` (`procurement`), y `HandOverDatabaseScriptTests` (`shared`). Las pruebas de AUD-R17 por contexto son `<Contexto>ChangeLogRecordLabelsAdapterTests`, en `infrastructure/audit` de `fleet`, `funds`, `localization`, `organization` y `procurement`, y `ChangeLogRecordLabelsWiringTests`, en `audit/interfaces/acl`, nombra sus cinco adaptadores.

| Id | Regla | Fuente | Capa | Prueba | Estado |
|---|---|---|---|---|---|
| AUD-R01 | La bitácora no se edita ni se borra, ni siquiera con el alcance `SYSTEM`: un error se corrige con un cambio nuevo | §13.1 | Base | `ChangeLogRowLevelSecurityTests`, `HandOverDatabaseScriptTests` | ✅ |
| AUD-R02 | Un cambio deja una fila por campo, con su valor anterior y el nuevo; registra modificaciones, no altas, bajas ni consultas | §13.1 | Servicio | `ChangeLogCommandServiceTests`, `VehicleChangeLogIntegrationTests` | ✅ |
| AUD-R03 | Cada fila nombra la entidad, en minúsculas, el campo y el identificador público de su registro, por el que la API la filtra | §13.1 | Base, Dominio | `ChangeLogEntryTests`, `ChangeLogRowLevelSecurityTests` | ✅ |
| AUD-R04 | Un cambio marcado como delicado exige motivo; sin él no se registra nada | §13.1, D-149, D-161, D-193, D-198 | Dominio, Servicio | `ChangeLogEntryTests`, `ChangeLogCommandServiceTests` | ✅ |
| AUD-R05 | Qué cambio es delicado y qué campo es confidencial lo dice el contexto que escribe: la bitácora solo exige el motivo de un cambio marcado y lee las marcas por `ConfidentialChangeLogFieldsPort` | §13.1, D-105 | Servicio | `ChangeLogEntryTests`, `ChangeLogAccessPolicyTests` | ✅ |
| AUD-R06 | Se lee con `bitacora.ver` donde actúa: cada empresa ve sus filas; una fila sin empresa, solo quien lo tiene en todas; una asignación acotada a una marca ve esa marca y lo que no es de ninguna, y una acotada a un área, esa área y lo general (AUD-R14). Cada asignación alcanza con su empresa, su marca y su área, y una fila se lee cuando una misma asignación la alcanza: dos asignaciones no se suman | §13.1, D-99, D-102, D-288 | Base, Servicio | `ChangeLogAccessPolicyTests`, `ChangeLogsControllerTenantTests`, `ChangeLogRowLevelSecurityTests`, `ChangeLogsAreaReachTests` | ✅ |
| AUD-R07 | La marca de una fila es de la empresa de la fila, y una marca sin empresa no se admite | §13.1, D-102 | Base, Dominio | `ChangeLogEntryTests`, `ChangeLogRowLevelSecurityTests` | ✅ |
| AUD-R08 | De un campo confidencial, quien no tiene una asignación de su permiso que actúe en la empresa de la fila y lea, en esa misma asignación, su marca cuando el campo va por marca (`byBrand`) y su área cuando va por área (`byArea`), ve que cambió, sin sus valores (`valuesWithheld`); una fila sin marca o sin área la lee cualquier asignación de su empresa, y una sin empresa, solo quien tiene el permiso en todas. La marca de confidencialidad se lee al consultar, así que cubre las filas ya escritas, y compara la entidad y el campo como los guarda la fila, sin mayúsculas: una marca escrita de otra forma igual oculta los valores. Los campos confidenciales son el teléfono de Atención de una plantilla, con `configuracion.ver_datos_personales_colaboradores`; el costo y la moneda de una instalación, con `stock.ver_costos` en la marca de la unidad; y el monto de una aplicación de pago, con `pagos.ver` en la empresa y el área del pago (DP-48) | §13.1, D-105, D-187, D-288 | Servicio | `ChangeLogAccessPolicyTests`, `PurchaseOrderTemplatesIntegrationTests`, `VehicleEquipmentIntegrationTests`, `ProcurementConfidentialChangeLogFieldsAdapterTests`, `SupplierPaymentAuditTests`, `ChangeLogViewFactoryTests` | ✅ |
| AUD-R09 | Se filtra por empresa, por entidad y registro, por campo —sin distinguir mayúsculas—, por un área (`areaId`) y por un período `[desde, hasta)`, con el fin excluido; un período invertido se rechaza. La empresa y el área las resuelve `organization` (`AuditCompanyLookupPort`): el área, para quien lee la estructura de su empresa, y una empresa o un área que no existe o no se lee así no encuentra ninguna fila. Ordena por el momento, la entidad o el campo; sin orden, o con otro campo, va lo más reciente primero, y todo orden desempata por `id` | §13.1, §2.6, D-288 | Servicio | `ChangeLogsSearchFilteringTests`, `ChangeLogsAreaReachTests` | ✅ |
| AUD-R10 | La ruta solo lee: la bitácora no tiene `POST`, `PUT`, `PATCH` ni `DELETE` | §13.1 | Servicio | `ChangeLogsPolicyTests` | ✅ |
| AUD-R11 | Quién hizo cada cambio sale por su identificador público y el nombre de su colaborador, que resuelve `iam` en lote por `AuditActorLookupPort`; `SYSTEM` para lo automático. La empresa la traduce `organization` por `AuditCompanyLookupPort`. La bitácora no lee sus tablas | D-129 | Servicio | `VehicleChangeLogIntegrationTests` | ✅ |
| AUD-R12 | La bitácora es historia para quien la consulta: ningún módulo lee de ella un dato que una regla necesita, y `audit::acl` no ofrece leer la historia de las filas propias. La orden de la que pasó una aplicación de pago y el voucher con que se registró un pago los guarda `procurement` en sus filas | D-129, D-312 | Base, Servicio | `PaymentOriginsMigrationTests`, `SupplierPaymentsIntegrationTests` | ✅ |
| AUD-R13 | No guarda contraseñas: `iam`, que las maneja, no escribe en la bitácora | §13.1 | Servicio | `IamWritesNoChangeLogTests` | ✅ |
| AUD-R14 | **El área de una fila** (D-288) es la de su registro cuando se hizo el cambio, opcional: vacía para lo general y para todo lo que no es de compras. Es de la empresa de la fila, y un área sin empresa no se admite, en el dominio y en la base. Una fila escrita mientras su registro no tenía área queda general, aunque el registro la reciba después: la bitácora no se edita (AUD-R01). Cada fila responde su área por su identificador público y su nombre, que `organization` resuelve en lote. La visibilidad de los valores pregunta el área de la fila solo a un campo que va por área (AUD-R08) | §13.1, D-287, D-288 | Base, Dominio, Servicio | `ChangeLogEntryTests`, `ProcurementAreasMigrationTests`, `ChangeLogsAreaReachTests` | ✅ |
| AUD-R15 | La bitácora escribe solo dentro de la transacción de quien hace el cambio: `ChangeLogCommandService` la exige, así una fila nunca se guarda sin su cambio ni un cambio sin su fila; llamado fuera de una transacción falla y no guarda nada | §13.1 | Servicio | `ChangeLogCommandServiceTransactionTests` | ✅ |
| AUD-R16 | Qué campos escribe cada contexto y cómo se lee cada valor lo declara el contexto por `ChangeLogFieldsPort`; la bitácora los sirve en `GET /api/v1/change-logs/fields`, por entidad, y no acepta una fila de un campo que su contexto no declara que escribe, ni de uno que ya no escribe: es un defecto de quien la escribe, que lanza una excepción. Un campo declarado dos veces también lo es | §13.1, D-359 | Servicio | `ChangeLogCommandServiceTests`, `ChangeLogFieldsTests` | ✅ |
| AUD-R17 | **El nombre legible del registro** (D-363): cada fila responde `recordLabel`, que la bitácora no guarda. Lo resuelve al consultar el contexto dueño del registro, en lote, por `ChangeLogRecordLabelsPort`: la placa o el VIN de la unidad, también para sus llaves, instalaciones y lecturas; el número del documento, y el de operación del pago para el pago y sus aplicaciones; el nombre del proveedor, la plantilla, la empresa, la sede o la ubicación; el par de monedas y el día de la tasa; la unidad y el fondo de la cesión. Es el nombre de hoy, también en las filas viejas, y viaja aunque los valores se oculten (AUD-R08). Se lee con el alcance de quien consulta, sin elevarlo: un registro que no alcanza, o que no tiene nombre, responde `null`. Una entidad que nombran dos contextos es un defecto, que lanza una excepción. Los cinco contextos que escriben en la bitácora implementan el puerto, y entre ellos nombran cada entidad que declaran por `ChangeLogFieldsPort` (AUD-R16): uno que faltara dejaría sin nombre las filas de sus registros sin que nada fallara, así que `ChangeLogRecordLabelsWiringTests` los nombra uno a uno. No amplía lo que se registra (AUD-R02, AUD-R13) | §13.1, D-129, D-363 | Servicio | `ChangeLogViewFactoryTests`, `FleetChangeLogRecordLabelsAdapterTests`, `FundsChangeLogRecordLabelsAdapterTests`, `LocalizationChangeLogRecordLabelsAdapterTests`, `OrganizationChangeLogRecordLabelsAdapterTests`, `ProcurementChangeLogRecordLabelsAdapterTests`, `ChangeLogRecordLabelsWiringTests`, `ChangeLogsControllerTenantTests` | ✅ |

## 5. Relación con otros contextos

**`audit::acl`** (`audit/interfaces/acl`) es su puerta, y `audit` no depende de nadie (`allowedDependencies = {}`; mapa de contextos §4). Ningún otro contexto nombra `change_logs`: lo que necesitan de ella lo piden por esta puerta.

| Miembro | Para qué | Quién lo usa o lo implementa |
|---|---|---|
| `ChangeLogCommandService` con `RecordChangeLogCommand` | Anotar un cambio en la transacción del contexto (F1); el área la da solo `procurement` | `localization`, `organization`, `fleet`, `funds` y `procurement` |
| `AuditActorLookupPort` con `AuditActor` | El nombre de una cuenta | Lo implementa `iam`; lo leen también `imports`, `localization` y `procurement` |
| `AuditCompanyLookupPort` con `AuditArea` | La empresa de una fila y su zona; la empresa y el área de un filtro (`resolveCompanyId`, `resolveAreaId`) y el nombre de las áreas de las filas (`resolveAreas`) | Lo implementa `organization`; lo lee también `imports` |
| `ConfidentialChangeLogFieldsPort` con `ConfidentialChangeLogField` | Los campos confidenciales: la entidad, el campo, el permiso que muestra sus valores y si ese permiso va además por la marca de la fila (`byBrand`) o por su área (`byArea`), en una misma asignación | Lo implementan `fleet` y `procurement` |
| `ChangeLogFieldsPort` con `ChangeLogField` y `ChangeLogValueKind` | Los campos que el contexto escribe, o escribió, en la bitácora: la entidad, el campo, cómo se lee su valor y si todavía lo escribe (AUD-R16) | Lo implementan `fleet`, `funds`, `localization`, `organization` y `procurement` |
| `ChangeLogRecordLabelsPort` con `ChangeLogRecord` | El nombre legible de los registros de una página: las entidades que el contexto nombra y, en lote, el nombre de cada registro (AUD-R17) | Lo implementan `fleet`, `funds`, `localization`, `organization` y `procurement` |
