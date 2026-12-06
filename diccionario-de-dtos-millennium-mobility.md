# Diccionario de datos — ERP Millennium Mobility

**Versión:** 1.109 · **Actualizado:** 02/12/2026

Diccionario de datos del ERP Millennium Mobility: la estructura de datos vigente, tabla por tabla, con sus reglas, y las decisiones que la rigen (§14).

> **Cómo leer los cuadros.** En cada tabla, las columnas *Descripción* y *Por qué importa* están escritas para que las entienda cualquier persona, sin conocimientos técnicos: sirven para que quien conoce el negocio pueda revisar si el dato es el correcto. Las columnas *Tipo* y *Nulo*, las restricciones y el código SQL son para el equipo de desarrollo.

---

## 1. Propósito y alcance

Este documento describe la estructura de datos del ERP: cada tabla con su propósito, sus campos, el porqué de cada campo y las reglas que la gobiernan.

No documenta pantallas ni procesos. Cuando una regla de negocio determina una restricción de base de datos, se indica; cuando la regla vive solo en la aplicación, también se dice, para que nadie asuma que la base la protege.

**Lo que este documento no hace:** copiar las 52 columnas del exportable de Excel con que el negocio lleva su flota. El objetivo del proyecto es sistematizar el proceso, no trasladar la hoja de cálculo a una pantalla web. Varias reglas del exportable son reglas de celda —montos repetidos en cada fila, códigos concatenados con `/`— que no pueden ser reglas de almacenamiento.

---

## 2. Convenciones

### 2.1 Nombres

| Regla | Ejemplo correcto | Incorrecto |
|---|---|---|
| `snake_case`; dígito solo si es parte del nombre del estándar | `iso_alpha_2` | `iso2`, `isoCode2` |
| Llaves foráneas terminan en `_id` | `default_currency_id` | `currency` |
| Marcas de tiempo (`TIMESTAMPTZ`) terminan en `_at`, y solo ellas | `created_at` | `creation_date`, `hired_at` para una fecha sin hora |
| Fechas sin hora (`DATE`) terminan en `_date` | `invoice_date`, `hire_date` | `invoice`, `hired_at` |
| Un mes se guarda como `DATE` con día 1 y termina en `_month` | `campaign_month` | `campaign_period` |
| Un período se guarda como rango en una columna `period` | `period` | `valid_from` + `valid_to` |
| Quien hizo algo se nombra con el participio y `_by`, y apunta a `users` | `created_by`, `granted_by` | `created_by_id`, `creator` |
| Booleanos de estado o atributo empiezan con `is_` o `has_` | `is_system`, `has_factory_screen` | `system`, `factory_screen` |
| Booleanos que activan una regla empiezan con el verbo de la regla | `requires_serial`, `blocks_availability`, `must_change_password` | `serial_required` |
| Tabla en plural, columna en singular | `countries.name` | `country.names` |
| Sin prefijo de tabla en la columna | `countries.name` | `countries.country_name` |

### 2.2 Estructura

| Regla | Fundamento |
|---|---|
| Llave primaria subrogada `BIGINT` con `GENERATED ALWAYS AS IDENTITY`; toda llave foránea que la referencia también es `BIGINT` | `SERIAL` no es estándar SQL y permite insertar valores que desincronizan la secuencia. `BIGINT` corresponde al `Long` con que el código maneja los identificadores |
| Llaves naturales (ISO, TIN, VIN, placa) protegidas con `UNIQUE`, nunca como PK | Una PK no debe depender de un organismo externo |
| Cada tabla lleva su `id` interno y, si tiene identidad propia, su `public_id`. No se repiten en los cuadros | El `id` es el número con que el sistema la reconoce; el `public_id` es el que sale al exterior (§2.4). No llevan `public_id` las que unen otras dos —`role_permissions`, `permission_incompatibilities` y `vehicle_equipment_requirement_vehicle_types`, que tampoco lleva `id`—, las filas de control que se purgan —`sign_in_throttles`, `password_reset_tokens` y `account_activation_codes`— ni `notification_attempts` |
| Las columnas de registro —`created_at`, `updated_at`, `created_by`, `updated_by`— van donde el cuadro de cada tabla las pide, y las llena el sistema, nunca la pantalla | Las fechas se ponen al guardar y el autor sale de la sesión. Un proceso sin sesión, como el registro público o el arranque, registra a `SYSTEM` de forma explícita (D-42) |
| **Cada tabla con identidad propia lleva `public_id UUID DEFAULT uuidv7()`** | Es el identificador que sale al exterior. El `id` interno nunca aparece en una URL, una respuesta de API ni un archivo exportado |
| El `code` de un catálogo queda fijo desde que algo lo usa (§2.4) | El nombre visible se corrige cuando haga falta; el código no, porque hay mensajes, archivos y sistemas externos que ya lo usan |
| Es tabla lo que administra el usuario; es lista cerrada lo que interpreta el programa | La prueba: ¿puede el cliente agregar un valor un martes y que funcione solo? Un color, sí; un nivel de alcance, no, porque habría que programar cómo filtra |
| Los derivados no se persisten: se calculan al leer | Un derivado almacenado se desincroniza. Hay tres excepciones con nombre: el estado actual de la unidad (`vehicles.current_status_id`), que se guarda además de su historial (§8.4); `geo_divisions.parent_level`, una columna generada `STORED` porque entra en una llave foránea (D-54); y `purchase_orders.order_number`, el número de la orden, una columna generada `STORED` que se indexa para buscarla (§9.2). Las dos generadas las calcula la base, así que no se desincronizan |
| **Todo monto viaja con su moneda** | O la fila tiene `currency_id NOT NULL` junto al monto, o la hereda del encabezado por llave foránea. Un monto sin moneda no se guarda |
| **Toda conversión viaja con su tipo de cambio, y la fecha de ese tipo de cambio es la del documento** | El tipo de cambio de una factura es el de su fecha de emisión; el de un pago, el de su fecha de pago. No hace falta una columna aparte, pero la regla debe estar escrita o alguien usará el tipo de cambio del día en que registra |
| Montos: `NUMERIC`, `NOT NULL DEFAULT 0` | Un `NULL` en un monto se propaga por toda la aritmética y llega a pantalla como celda vacía |
| Vigencias: un rango en la columna `period`, con el inicio incluido y el fin excluido; fin vacío = vigente (§2.6) | Una vigencia se cierra, nunca se borra |
| Intervalos sin solapamiento: un rango `daterange` o `tstzrange` y una exclusión `EXCLUDE USING gist`, que necesita la extensión `btree_gist`. Cuando hay filas que no deben contar —un bloqueo cancelado— o la regla compara un dato que se deduce de otro —la línea de tiempo de un bloqueo—, la exclusión lleva su condición (D-67) | Impide dos períodos cruzados incluso en el pasado. Así se protegen los bloqueos de una cuenta (`user_access_suspensions`), los equipos instalados en una unidad (`vehicle_equipments`) y las cesiones de una unidad a un fondo (`vehicle_fund_assignments`) |
| Los identificadores que fija una norma externa —documentos tributarios y de identidad, placas, códigos de ubigeo— se normalizan al guardar: `TRIM` + `UPPER`, sin guiones, espacios ni puntos. Los códigos propios, como el de una sede o el de una ubicación, solo `TRIM` + `UPPER`, y conservan sus guiones (D-86). Los correos electrónicos, `TRIM` + `LOWER` | `UNIQUE` no distingue `ABC-123` de `ABC123`, ni `Tere@…` de `tere@…`. Un identificador externo se escribe de varias formas según el papel de donde se copia; un código propio lo elige la empresa, y su guion es parte de él: `LIM-CENTRAL` |
| Centinelas (`-`, `NO TIENE`, `NO CORRESPONDE`) no se almacenan | Se generan al exportar. Guardados, obligan a parsear texto en cada cálculo |

La regla de moneda no es teórica. La guía funcional enuncia como norma que una nota de crédito debe estar en la misma moneda que su factura (decisión A-06); aquí la base lo hace imposible de violar: una nota de crédito solo descuenta facturas de su proveedor y de su moneda.

**Tablas técnicas.** Las que administran las librerías no siguen estas convenciones, y las propias de la plataforma no pertenecen a ninguna empresa, salvo `kept_files`, que nombra la empresa de cada archivo: las dos clases están en §2.7.

### 2.3 Criterio de admisión de campos

> Un campo entra si existe **alguien que lo consume** o **una regla de negocio que lo necesita**.
> "Puede servir después" y "por consistencia" no son razones.

Agregar después una columna que admite nulos es un `ALTER TABLE` que no toca los datos; quitar una que ya tiene datos, no.

### 2.4 Los tres identificadores

| Identificador | Ejemplo | Para qué sirve | Quién lo ve |
|---|---|---|---|
| `id` interno | `312` | Unir tablas entre sí | Nadie fuera de la base |
| `public_id` | `019352e1-…-7f3a` | Direcciones web e integraciones por API | Los sistemas externos |
| Código de negocio | VIN, placa, RUC | Identificar la cosa real | Las personas |

**Reglas**

- Toda tabla con identidad propia lleva `public_id`, generado como UUID versión 7. No lo llevan las tablas que solo unen otras dos.
- El `id` interno no aparece nunca en una dirección web, una respuesta de API ni un archivo exportado. Tampoco en las llaves foráneas que se devuelven: un vehículo devuelve el `public_id` de su empresa, no su número interno.
- La llave primaria sigue siendo el entero. El UUID es una columna aparte con valor único.
- Las direcciones web usan siempre el UUID. Dentro de los mensajes, los catálogos que siguen un estándar externo viajan por su código —`"moneda": "PEN"`— y las entidades del negocio por UUID.
- Los archivos y documentos que salen del sistema llevan códigos de negocio y nombres —VIN, placa, RUC—, nunca el `id` interno ni el `public_id`. Excepción: un archivo diseñado para editarse y volver a subirse con el fin de actualizar registros existentes lleva además la columna `public_id` como llave estable, porque un código o un nombre pueden corregirse entre la descarga y la subida. El criterio es el uso de ida y vuelta, no quién recibe el archivo (D-51).
- El `code` de un catálogo propio se puede corregir mientras nada dependa de él; una vez que hay registros que lo usan, o una regla del programa que lo lee, queda fijo; un código que lee el programa queda fijo desde la semilla que lo crea (D-74). Los códigos de normas externas no se editan nunca. La única excepción son los dos códigos ISO del país (D-47): se validan contra la lista de ISO 3166 y se corrigen mientras el país no tenga nada colgado. Extender esa excepción a otro código externo —moneda, sigla, ubigeo— requiere una decisión nueva (D-48).

### 2.5 Separación de datos por empresa

**Qué alcanza cada asignación**

| Alcance | Qué datos alcanza |
|---|---|
| Todo el sistema | Todas las empresas, incluidas las que se creen después |
| Una empresa | Todos los datos de esa empresa |
| Una empresa y una marca | Solo lo de esa marca dentro de esa empresa |
| Una empresa y un área | En compras y donde se muestran sus datos —el costo de compra de las unidades y de los equipos, el reporte de stock y la bitácora—, lo de esa área y lo general, que no tiene área y que lee sin escribirlo (D-288). En lo demás, lo mismo que la empresa (D-287) |
| Una sede | Lee lo de su empresa y actúa solo en esa sede (D-99) |

**Reglas**

- Toda tabla que se consulte por sí sola o que acumule volumen lleva su `company_id`, aunque se pudiera deducir siguiendo la cadena de relaciones. Las filas que solo se leen a través de su padre se apoyan en él.
- Los catálogos generales —monedas, tipos de cambio, países, divisiones territoriales, tipos de documento tributario, permisos— no se filtran: son iguales para todos.
- Los usuarios no pertenecen a una empresa. Quien tiene `seguridad.ver_cuentas` por una asignación de empresa —el administrador de esa empresa— ve las cuentas vinculadas a colaboradores de esa empresa —también las de quienes ya salieron, para comprobar que la salida les quitó el acceso—, con los roles vigentes que tienen en ella y los de alcance sistema; con alcance sistema, las ve todas (D-122). Verlas no es modificarlas: dar acceso, otorgar y retirar roles, bloquear cuentas y restablecer contraseñas exigen sus permisos con alcance sistema, así que ningún rol de una empresa los hace; en la semilla son del administrador de accesos y del superadministrador (D-57, D-122).
- Los permisos de los colaboradores actúan donde su asignación dice (D-122, D-130): `seguridad.registrar_colaboradores`, `seguridad.modificar_colaboradores` y `seguridad.registrar_salidas_y_regresos` por un rol de empresa, en toda la empresa; por uno de sede, en esa sede. Un colaborador sin sede es de toda la empresa, y moverlo de sede exige actuar en la de origen y en la de destino.
- Los recursos compartidos —el stock, los catálogos, los proveedores— son visibles para toda la empresa. La sede limita dónde se puede actuar, no qué se ve (D-14).
- Un rol de sede actúa sobre las unidades que están en la ubicación propia de su sede; las que están en una ubicación de terceros, o todavía sin ubicación, las tocan los roles de empresa (D-101). La marca de una asignación acota lo que se ve y lo que se toca de los datos que pertenecen a una marca, desde los vehículos (D-102).
- Lo que es de todas las marcas de una empresa —un proveedor, un fondo, una plantilla general— lo escriben solo las asignaciones de toda la empresa y sin marca. Una de sede o de marca lo lee, pero no lo escribe: un comprador limitado a una marca no desactiva el proveedor que usan las otras (D-134). Ceder una unidad a un fondo y cerrar la cesión son actos financieros de la empresa: los hace una asignación de toda la empresa o de la marca de la unidad, nunca la de la sede donde está la unidad. Es una excepción a D-101 (§12.2, D-134).
- **El área de una asignación** (D-287) es otra dimensión, como la marca: una asignación puede limitarse a un área de su empresa y, sin área, alcanza todas, también las que se creen después (§5.7). La miran compras y los lugares que muestran sus datos —el costo de compra de las unidades y de los equipos, el reporte de stock y la bitácora— (D-288); en lo demás, una asignación limitada a un área vale lo mismo que el mismo rol sin área, nunca más. Lo que es de todas las áreas —las áreas mismas y, en compras, lo general— lo escribe solo una asignación con acceso a todas (§6.2.2). La frontera entre áreas la defiende el código, no la base (nota técnica).
- **Compras se separa por área** (D-288). Cada plantilla, orden, factura, nota de crédito y pago tiene un área de su empresa o ninguna; sin área es **general**: lo leen todas las áreas y lo escribe solo una asignación con acceso a todas. Lo de un área lo leen y lo escriben las asignaciones de esa área y las que tienen todas; para las demás no existe, y su lectura responde lo mismo que la de un registro de otra empresa. La marca y el área se preguntan en una misma asignación (§5.8 regla 6). Lo que compras comparte entre las áreas —los proveedores y sus contactos— lo lee todo comprador; un proveedor puede decir qué áreas atiende, y eso solo decide en qué órdenes se ofrece (§9.1.2): crear un proveedor y agregarle un contacto lo hace también una asignación limitada a un área, y corregir o desactivar un proveedor o un contacto pide una de toda la empresa, sin marca y con acceso a todas las áreas. El saldo a favor de un proveedor y lo que se le debe en total suman todas sus áreas: los ve, y paga con el saldo, solo una asignación con acceso a todas (§10.4). El inventario de vehículos y el de equipos siguen compartidos; el área de una factura oculta, en cambio, sus datos en el costo de compra de la unidad y del equipo, en el reporte de stock y en la bitácora (§9.6, §13.1).
- Hay campos que no ve cualquiera aunque vea la fila. Cuando falta el permiso, el campo no sale de la base: ocultarlo en la pantalla no alcanza.
- El acceso total es una excepción explícita evaluada con las mismas reglas, no una cuenta que se saltea el control.
- **La frontera entre empresas la defiende también la base de datos** (D-66). La aplicación filtra cada consulta por las empresas que alcanza quien la hace. Además, en cada tabla que lleva `company_id` —y en `companies`, por su propio `id`—, la base deja ver y escribir solo las filas de esas empresas. Si algún día una consulta olvida su filtro, devuelve menos filas, nunca las de otra empresa. Un rol de alcance sistema ve todas; una operación sin alcance no ve ninguna.
- **La tabla de direcciones se acota por el país de la dirección** (D-80, D-134). Como guarda también las direcciones de los proveedores, una dirección se ve y se escribe donde se alcanza una empresa de su país, o con alcance `SYSTEM`. No lleva `company_id`: su dueño —una empresa, una sede, una ubicación, un proveedor o el emisor de una plantilla— es de una empresa, y la dirección está en el país de esa empresa (§4.6). Con una empresa por país (D-5) y solo proveedores locales (D-133), el país nombra a la empresa del dueño, así que equivale a acotar por empresa. Es la excepción a la regla de que la frontera va sobre `company_id`. La rama `SYSTEM` hace falta porque el alta de una empresa crea su domicilio antes de que la empresa exista. Las lecturas que necesitan todas las empresas —si un país tiene direcciones (D-47)— se hacen con una elevación a `SYSTEM` que solo devuelve el dato.

**Nota técnica.** Es Row Level Security de PostgreSQL, habilitada y forzada (`ENABLE` y `FORCE ROW LEVEL SECURITY`) para que tampoco el dueño de las tablas la saltee. Cubre 47 tablas: `companies`, por su propio `id`; las 42 que llevan `company_id` —las de empresa de `organization` (`commercial_brands`, `areas`, `branches`, `locations`, `company_bank_accounts`, `employees` y `employee_tenure_periods`), `roles`, `user_roles` y `employee_account_link_events` de `iam`, las de empresa de `fleet`, `equipment`, `procurement` y `financing`, `change_logs`, `import_batches` y `kept_files`—; `role_permissions`, que sigue a su rol; `addresses`, que se acota por su país (`access_scope_reaches_country`); y `notifications` y `notification_attempts`, sin `company_id`, cuyas políticas dejan pasar solo una transacción con alcance `SYSTEM` (NTF-R10, §2.7). Toda tabla con `company_id` la lleva. Cada tabla tiene una política por operación que la aplicación hace —leer, insertar y, si la actualiza, actualizar, donde alcanza la transacción— y ninguna para borrar, que la cuenta de la aplicación no puede hacer. `roles` muestra los roles generales a toda transacción con alcance, y los de una empresa donde se alcanza esa empresa o a la cuenta que los tiene asignados; crear o cambiar un rol general pide alcance `SYSTEM`. `role_permissions` se lee como su rol, y se escribe solo donde se puede cambiar su rol. `change_logs` deja ver y escribir una fila sin empresa a toda transacción con alcance; quién la lee lo acota el código (§13.1). Ninguna política mira la marca ni el área de una asignación: esas fronteras las defiende el código (D-102, D-287). Hay dos cuentas de base de datos: la dueña, que solo aplica las migraciones, y la de la aplicación, que no es dueña de nada, no puede saltear la regla y no tiene permiso de borrar, salvo en las tablas de control que se purgan y no guardan datos del negocio: las sesiones (`spring_session` y `spring_session_attributes`, §5.12), los contadores del freno del inicio de sesión (`sign_in_throttles`, §5.4, D-144), los enlaces para restablecer la contraseña (`password_reset_tokens`, §5.4, D-243) y los códigos para activar una cuenta (`account_activation_codes`, §5.4, D-255). Fuera de desarrollo, la aplicación no arranca si su cuenta es la de las migraciones, un superusuario o una con `BYPASSRLS`, que se saltan la regla aunque esté forzada: lo pregunta a PostgreSQL antes de atender el primer pedido. Al comenzar cada transacción —nunca al abrir la conexión—, la aplicación fija desde un solo lugar, con `set_config(…, true)`, quién actúa y qué alcanza: `app.access_scope` (`SYSTEM` o `SCOPED`), `app.company_ids` y `app.user_id`. Un valor que falta no ve nada. El arranque y los procesos automáticos actúan con alcance `SYSTEM` de forma explícita, igual que firman como `SYSTEM` (D-42). `user_roles` le muestra además a cada cuenta sus propias asignaciones y las de alcance sistema, para que pueda calcularse su alcance. `employee_account_link_events` lee más estrecho: sus filas las ven solo una cuenta con `SUPERADMIN` vigente y los procesos con alcance `SYSTEM` sin cuenta, no el administrador de accesos ni los roles de una empresa, porque guardan datos de personas de otras empresas (§5.4). Las pocas comprobaciones que necesitan ver más allá de las empresas de quien opera —si la cuenta tiene un colaborador activo en otra empresa, o cuántos superadministradores quedan (§5.9)— se hacen con una elevación a `SYSTEM` acotada a esa comprobación, que solo devuelve el dato.

### 2.6 Fechas y horas

Decisiones D-40 y D-49. Las reglas valen para la base, la API, los archivos exportados y la bitácora de cambios.

| Regla | Fundamento |
|---|---|
| Un momento exacto —cuándo se registró, se aprobó o se bloqueó algo— es `TIMESTAMPTZ` y termina en `_at` | PostgreSQL lo guarda en UTC y lo convierte a cualquier zona al leerlo. Dos registros hechos en Lima y en Bogotá se ordenan bien sin cálculos, y la zona del servidor no importa. Nunca `TIMESTAMP` sin zona: guardaría la hora sin saber de qué país es |
| Una fecha de calendario —la emisión de una factura, el ingreso de un colaborador— es `DATE` y termina en `_date` | No tiene hora ni zona: el 15 de marzo es el 15 de marzo en cualquier país. Guardada con hora, cambiaría de día al convertirla de zona |
| Un período es un rango (`daterange` o `tstzrange`) en la columna `period`, con el inicio incluido y el fin excluido: `[inicio, fin)`. Fin vacío = sigue vigente | Un período termina exactamente donde empieza el siguiente, sin huecos ni cruces, y la exclusión de §2.2 lo valida. El GPS que se cambia el 04/07/2026 cierra el anterior en esa fecha y abre el nuevo en la misma |
| Un mes es un `DATE` con día 1 y termina en `_month` | Septiembre de 2026 se guarda como `2026-09-01`, y así se compara y se ordena como cualquier fecha |
| **Todo intercambio usa ISO 8601** —la API, los archivos para otros sistemas y los valores de fecha de la bitácora—: fechas `AAAA-MM-DD`, momentos `AAAA-MM-DDThh:mm:ssZ` en UTC | Es el único formato que no se presta a confusión: `01/03/2025` es 1 de marzo en Perú y 3 de enero en Estados Unidos. Además se ordena bien como texto |
| **En una hoja de cálculo exportada**, la fecha es una celda de fecha con formato `AAAA-MM-DD` y el momento una celda de fecha y hora con formato `AAAA-MM-DD hh:mm:ss`, en una sola zona por archivo, nombrada en el encabezado de la columna: `Último acceso (America/Lima)`. La zona sale de la regla de "hoy" aplicada al alcance de la exportación: la de la sede si el listado es de una sede; si no, la del país de la empresa si es de una empresa; si no, `America/Lima` (D-49) | Una celda de hoja de cálculo guarda el valor sin zona: en UTC no coincidiría con la hora que la persona ve en pantalla, y con zonas mezcladas en una columna dejaría de ordenarse por el momento real. Las celdas son de fecha y no texto, para que la hoja sume, filtre y ordene; quien prefiera otra máscara la cambia en la hoja sin alterar el valor |
| En la API, un período viaja como dos campos, desde y hasta; hasta vacío = abierto | Cualquier cliente lo entiende sin conocer la notación de rangos de PostgreSQL |
| Las zonas horarias se guardan con el nombre IANA de una región, de la forma Área/Lugar: `America/Lima`, `America/Bogota`. No se aceptan los desfases fijos (`Etc/GMT+5`, `UTC`) ni los alias sin continente (`US/Eastern`) | Un nombre de región, a diferencia de un desfase fijo como `-05:00` o `Etc/GMT+5`, sigue los cambios de horario que decida cada país. Los alias sin continente son nombres antiguos que IANA conserva solo por compatibilidad |
| "Hoy" y las fechas de operación se calculan en la zona de la sede donde ocurre el hecho. Sin sede, en la del país de la empresa del registro; si el registro no pertenece a ninguna empresa —una cuenta, un bloqueo—, en `America/Lima` | Una factura registrada a las 11 de la noche en Lima es de ese día en Lima, aunque en UTC ya sea el siguiente. De esto dependen la antigüedad de 20 días de una factura, los vencimientos y los cortes del día |
| Una hora local futura o que se repite —un corte diario a las 18:00, un horario de atención— no es un momento: se guarda como hora local junto con la zona de la sede, y se convierte a UTC recién al usarla. Ninguna tabla lo necesita | Si un país cambia su horario, una hora futura guardada en UTC quedaría corrida. Lo que ya ocurrió sí se guarda en UTC, porque ese momento no cambia |
| El formato de pantalla es `dd/mm/aaaa` y `dd/mm/aaaa hh:mm`, solo al mostrar | Nunca se guarda ni se transmite así. Los ejemplos de este documento usan el formato de pantalla para que se lean fácil |

### 2.7 Tablas técnicas

Sostienen la plataforma y no guardan un dato del negocio, así que no figuran en ningún bloque. Son de dos clases.

**Las que administran las librerías** —el historial de migraciones (`flyway_schema_history`), el registro de eventos entre contextos (`event_publications`) y las sesiones (`spring_session` y `spring_session_attributes`, §5.12)— conservan la estructura que exige su librería y no siguen estas convenciones: no llevan `public_id` ni forman parte del modelo del negocio.

**Las propias de la plataforma** son de un módulo de la plataforma, porque las usan todos los contextos y no son de ninguno. Salvo `kept_files`, cuyos archivos son de la empresa de su plantilla, de su orden, de su factura, de su nota de crédito, de su pago, de la unidad de su documento de habilitación o de su carga (D-189), no pertenecen a una empresa. Son cinco. `generated_documents` y `kept_files`, del módulo `documents` (D-125), siguen las convenciones de §2.2 —`id`, `public_id`, y en la primera las columnas de registro—. `data_versions`, de `shared` (D-128), no las sigue: sus filas no son registros que alguien consulte o edite, sino contadores que sube un disparador, así que no llevan `id`, `public_id` ni columnas de registro. `notifications` y `notification_attempts`, del módulo `notifications` (D-143), son la bandeja de salida de los avisos (D-242). Tienen Row Level Security sin `company_id`, solo para el alcance `SYSTEM` (§2.5). Van aquí y no en un bloque porque son de un módulo de la plataforma, como las de `documents`: las usan todos los contextos y no son de ninguno.

#### `generated_documents` — Documentos generados

Cada documento que el sistema genera para que alguien lo descargue —una lista exportada a una hoja de cálculo, o el PDF del borrador de una orden de compra— con su estado y dónde quedó el archivo (D-106). Existe para que un mismo pedido no genere dos veces el mismo archivo: si dos personas con el mismo alcance exportan la misma lista con los mismos criterios, la segunda recibe el archivo de la primera, o espera a que termine.

Es del módulo `documents` (D-125), que genera cada documento, lo guarda, lo vence y lo entrega en `/documents/{id}`. Ningún contexto lee ni escribe esta tabla: los que exportan piden su documento por el contrato del módulo (`documents::acl`), y nunca tocan el agregado.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `document_key` | CHAR(64) | No | La huella del pedido: el SHA-256 de su tipo, su formato, sus criterios ya normalizados, su alcance, el idioma, la zona de los momentos y la versión de los datos que lee | Dos pedidos iguales dan la misma huella, y por ella el segundo encuentra el documento del primero. La página y el tamaño de página no entran: un documento lleva siempre todas las filas |
| `scope_key` | CHAR(64) | No | La huella del alcance efectivo de quien lo pidió: las empresas en que actúa —o `SYSTEM`—, sus restricciones de sede y de marca, y las banderas de visibilidad propias del documento, como si lleva los datos personales de los colaboradores. Nunca la cuenta | Es la guarda de la tabla: cada lectura la vuelve a calcular para quien pregunta, y un documento de otro alcance no existe para él. Que no lleve la cuenta es lo que deja reutilizar el documento entre dos personas con el mismo alcance |
| `kind` | VARCHAR(60) | No | Qué documento es: `currencies`, `vehicle-colors` | Cada tipo declara cómo se genera, su alcance y la versión de sus datos |
| `format` | VARCHAR(10) | No | `xlsx` o `pdf` | De él sale el tipo del archivo que recibe el navegador, que no se guarda aparte (§2.2) |
| `status` | VARCHAR(12) | No | `generando`, `listo`, `fallido` o `vencido` | Uno `generando` hace esperar al pedido igual; uno `listo` y vigente se reutiliza; uno `vencido` ya no se entrega |
| `file_base_name` | VARCHAR(100) | No | El nombre del archivo, sin fecha ni extensión y sin tildes: `monedas` | La fecha se agrega al descargar, la de hoy en Lima, para que todos los navegadores lo guarden igual |
| `storage` | VARCHAR(10) | No | Dónde quedó el archivo: `base`, en la columna `content`, o `spaces`, en DigitalOcean Spaces | Nunca en la memoria ni en el disco del proceso: en App Platform el disco se pierde al reiniciar, y en un despliegue conviven la instancia vieja y la nueva, así que el pedido siguiente puede llegar a la otra (D-106) |
| `storage_key` | VARCHAR(255) | Sí | La llave del objeto en Spaces. Vacía cuando el archivo está en la base | — |
| `content` | BYTEA | Sí | El archivo, cuando se guarda en la base. Se vacía al vencer | — |
| `size_bytes` | BIGINT | Sí | Cuánto pesa el archivo. Vacío mientras se genera | — |
| `generated_at` | TIMESTAMPTZ | Sí | Cuándo quedó listo | — |
| `valid_until` | TIMESTAMPTZ | Sí | Hasta cuándo se reutiliza | Pasado ese momento, un pedido igual genera uno nuevo, aunque los datos no hayan cambiado |
| `lease_until` | TIMESTAMPTZ | Sí | Hasta cuándo la generación en curso se da por viva | Si la instancia que generaba se apagó en un despliegue, otra toma la generación cuando vence, en vez de esperar para siempre |
| `failure_code` | VARCHAR(60) | Sí | El código de error de una generación que falló | — |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Cuándo se pidió y quién lo pidió primero | Quien lo reutiliza después no queda registrado: el documento es del alcance, no de la persona |
| `updated_at` | TIMESTAMPTZ | No | Último cambio de estado. Sin `updated_by`: el estado lo cambia el sistema —la generación, el vencimiento—, no una persona | — |

**Relaciones.** Apunta a `users`, por sus columnas de registro. No le apunta nadie.

**Reglas de negocio**

- **Un documento se genera una sola vez por huella.** A lo sumo hay un documento `generando` o `listo` por `document_key` (`generated_documents_active_key_uq`, un índice único parcial). Cuando dos pedidos iguales llegan a la vez, la base deja reclamar la huella a uno solo; el otro espera a que termine.
- **La versión de los datos va en la huella.** Cada tipo de documento la lee de los contadores de las tablas que muestra, en `data_versions` (D-128): la versión de una tabla es la suma de sus 64 casillas, y lo que el tipo resuelve de otro contexto llega con la versión que da su fachada. Cada contexto nombra sus propias tablas en su capa de infraestructura, nunca en la de aplicación. La versión es la misma para todos los alcances: un cambio en una empresa cambia la que leen todas, así que el documento se reutiliza un poco menos, nunca de más. Como en este sistema nada se borra, cualquier alta, cambio o desactivación cambia la versión, y el pedido siguiente genera un documento nuevo. Leerla de las propias tablas —cuántas filas ve quien pregunta, su `xmin` y su último `updated_at`— costaría lo que crecen ellas; leer los contadores cuesta lo mismo con cualquier volumen.
- **No lleva `company_id` ni Row Level Security**, a diferencia de toda tabla que se consulta por sí sola (§2.5). Un documento no es de una empresa: el de un rol de alcance sistema abarca todas, y el de un catálogo general, ninguna. Su guarda es `scope_key`, que la aplicación comprueba en cada lectura: quien pregunta por un documento de otro alcance recibe la misma respuesta que si no existiera. Es una excepción a esa regla de §2.5, por ser una tabla técnica.
- **Las filas no se borran.** La cuenta de la aplicación lee, inserta y actualiza, y no tiene permiso de borrar, como en el resto del sistema (§2.5). Al vencer, la fila pasa a `vencido` y su `content` se vacía: el archivo deja de ocupar espacio, y la fila queda como constancia de qué se generó, para qué alcance y cuándo. Un proceso programado lo hace cada 15 minutos por omisión (`documents.expire-check-interval`), en una sola instancia a la vez; ningún pedido lo espera, porque el que encuentra un documento listo y vencido lo vence él mismo. Los archivos de Spaces los borra la regla de ciclo de vida del bucket, no la aplicación.
- Un documento no se edita: un pedido con otros criterios, otro alcance u otros datos es otro documento.

#### `kept_files` — Archivos que no vencen

El almacén de bytes que se conservan: el logo y la firma de una plantilla de orden de compra, el PDF de una orden ya enviada (D-125, §9.2), el comprobante y el XML de una factura de compra, el archivo de una nota de crédito (D-189, §9.5), el archivo de un documento de la habilitación de una unidad (D-189, §11.3), el voucher de un pago (D-215, §10.1) y el archivo y el informe de una carga de archivos (§11.8). No es `generated_documents`: ese vence y se reutiliza por la huella del pedido; este no vence y se sigue abriendo después. Un archivo de la plantilla se guarda bajo una llave de su contenido, y reemplazarlo escribe una llave nueva (D-134).

Es del módulo `documents`. Ningún contexto lee la tabla. Quien guarda o abre un archivo —`procurement`, `fleet` e `imports`— lo hace por `KeptFileStore`, del contrato `documents::acl`. La fila de negocio —`purchase_order_template_documents.file_path`, `purchase_orders.pdf_path`, `purchase_invoices.file_path` y `xml_path`, `credit_notes.file_path`, `supplier_payments.file_path`, `vehicle_documents.file_path`, `import_batches.file_path` y `error_report_path`— guarda el texto de `storage_key` y no una clave foránea.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa de la plantilla, de la orden, de la factura, de la nota de crédito o del pago a la que pertenece el archivo, la de la unidad de un documento de la habilitación o la de una carga de archivos | La base deja leer y escribir el archivo solo donde la transacción alcanza esa empresa (§2.5). Quien lo guarda la nombra (`KeptFileStore.put`) |
| `storage_key` | TEXT | No | La llave del archivo. Uno de la plantilla, por su contenido: `purchase-order-templates/{publicId}/{tipo}/{sha256}`, con el tipo en minúsculas (`logo`, `signature`). El PDF de una orden enviada, fija: `purchase-orders/{publicId}/sent.pdf`. El comprobante y el XML de una factura, por su contenido: `purchase-invoices/{publicId}/document/{sha256}` y `purchase-invoices/{publicId}/xml/{sha256}`. El de una nota de crédito, por su contenido: `credit-notes/{publicId}/document/{sha256}`. El voucher de un pago, por su contenido: `supplier-payments/{publicId}/voucher/{sha256}`. El de un documento de la habilitación, por su contenido: `vehicle-documents/{publicId de la unidad}/{código del tipo, en minúsculas}/{sha256}`. El archivo de una carga y su informe, por su contenido: `import-batches/{publicId de la empresa}/source/{sha256}` y `import-batches/{publicId de la empresa}/report/{sha256}` | Reemplazar un archivo de la plantilla escribe una llave nueva y la fila del documento pasa a apuntarla; la llave anterior y sus bytes se quedan. Un reintento deja, a lo sumo, un objeto sin referencia, nunca bytes nuevos bajo una fila confirmada. Un archivo de una factura, de una nota de crédito o de un documento de la habilitación no queda así cuando la transacción se revierte: quien lo guardó lo descarta (`KeptFileStore.discardRolledBack`), pero solo si su transacción escribió la llave primero, lo que dice `KeptFileStore.put`. La llave lleva el contenido, así que los mismos bytes —un `PUT` que vuelve a subir el mismo archivo, o uno anterior— dan una llave que un registro confirmado puede estar apuntando |
| `media_type` | VARCHAR(100) | No | El tipo que recibe el navegador | — |
| `storage` | VARCHAR(10) | No | `base`, con los bytes en `content`, o `spaces`, con el objeto en DigitalOcean Spaces | El disco del proceso no guarda archivos |
| `content` | BYTEA | Sí | Los bytes, cuando `storage` es `base`. Vacío cuando están en Spaces | — |
| `size_bytes` | BIGINT | Sí | Cuánto pesa. Llega con cada escritura | — |
| `checksum_sha256` | VARCHAR(64) | Sí | SHA-256 en hexadecimal, en minúsculas. Llega con cada escritura | Distingue un reemplazo de los mismos bytes |
| `created_at` | TIMESTAMPTZ | No | Cuándo se guardó por primera vez esa llave. Sin `created_by`: el autor está en la fila de negocio | — |

**Relaciones.** Apunta a `companies`. Nadie le apunta. La aplicación lee, inserta y actualiza, y no borra.

**Reglas de negocio**

- **Una llave, una fila.** `storage_key` es único. Un archivo de la plantilla nunca se reescribe: los mismos bytes dan la misma llave, y otros bytes, otra. Solo el PDF enviado tiene llave fija, y lo escribe una sola vez el envío que tiene el candado de la orden: es la excepción a la llave por contenido (D-134).
- **Se escribe antes de confirmar y se apunta al confirmar.** El objeto nuevo se guarda dentro de la operación que cambia la plantilla, y la fila del documento lo apunta en la misma transacción. Si la operación se revierte, el objeto queda sin referencia y nadie lo abre. Quien guarda un archivo de una factura, de una nota de crédito o de un documento de una unidad (D-189) registra su descarte, pero solo para una llave que su transacción escribió primero: `KeptFileStore.put` dice si insertó la fila de `kept_files`. Si la transacción se revierte, `KeptFileStore.discardRolledBack` borra el objeto de Spaces; en la base no hace nada, porque la reversión ya quitó la fila. Una llave que una transacción confirmada ya apunta nunca se descarta: la llave lleva el contenido, así que un `PUT` que vuelve a subir los mismos bytes, o un archivo anterior, da una llave que ya existe. Queda un caso: los mismos bytes subidos a la vez para el mismo registro, cuando uno se revierte y el otro confirma; el descarte del que se revirtió corre después de soltar el candado y puede borrar de Spaces el objeto que el otro acaba de volver a escribir. En la base no pasa, porque la reversión ya quitó su fila. Un archivo de la plantilla puede quedar sin referencia.
- **Quitar el archivo de la plantilla no borra esta fila.** La fila de `purchase_order_template_documents` vacía `file_path`; los bytes siguen aquí.
- **Lleva su `company_id` y Row Level Security**, como toda tabla de empresa (§2.5). Quien lee pasa antes por la plantilla, la orden, la factura, la nota de crédito, el pago, la unidad o la carga, que están acotadas a su empresa, y además la base no le entrega el archivo de otra empresa aunque tenga su llave: para él, la llave no existe.
- **No tiene columnas de autor.** El autor del logo, del PDF enviado o del comprobante queda en la fila de compras, y el de un documento de la habilitación en `vehicle_documents.uploaded_by`.

#### `data_versions` — Versiones de los datos

Un contador por cada tabla que muestra un documento generado, para saber si sus datos cambiaron desde el último documento igual sin leer la tabla entera (D-128). Es de `shared`, porque lo escriben las tablas de todos los contextos. Cada tabla versionada tiene 64 filas, sus casillas, y su versión es la suma de todas: dos personas que escriben a la vez la misma tabla suben, casi siempre, casillas distintas, y no se esperan una a otra.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `table_name` | VARCHAR(63) | No | La tabla que cuenta, como la nombra el esquema: `vehicles` | Una tabla del esquema, nunca un texto que llegó en un pedido |
| `slot` | SMALLINT | No | La casilla, de 0 a 63 | Repartir la cuenta en 64 casillas reparte la espera entre quienes escriben la misma tabla a la vez, como las lecturas de kilometraje |
| `version` | BIGINT | No | Cuántas veces subió esta casilla. Empieza en 0 | Solo se compara: si la suma de una tabla no cambió, sus datos tampoco |

**Restricciones.** Llave primaria (`table_name`, `slot`), `data_versions_pk`; `data_versions_slot_ck`, la casilla entre 0 y 63. Sin `company_id` ni Row Level Security: es una tabla técnica, y la versión es de la tabla entera.

**`bump_data_version()`** es la función que la escribe. Cada tabla versionada tiene dos disparadores que la llaman una vez por sentencia, uno después de insertar y otro después de actualizar (`<tabla>_data_version_insert_tg` y `<tabla>_data_version_update_tg`, `REFERENCING NEW TABLE AS changed FOR EACH STATEMENT`), porque una tabla de transición no admite dos eventos en un mismo disparador. La función:

- no hace nada si la sentencia no cambió ninguna fila: lo lee de su tabla de transición, que no filtra Row Level Security;
- sortea la casilla una sola vez por transacción y por tabla, y la guarda en el ajuste de la transacción `mm_dv.<tabla>`, que reutilizan las sentencias siguientes: una transacción sube y bloquea a lo sumo una casilla de cada tabla, así que dos que escriben la misma tabla no se interbloquean en los contadores;
- suma uno a esa casilla en la misma transacción del cambio: una transacción que confirma tarde cambia la versión cuando confirma, sea cual sea el orden de sus identificadores;
- corre con los derechos de su dueño, la cuenta de Flyway (`SECURITY DEFINER`, con el `search_path` fijo), y falla con un mensaje que lo dice si la tabla no tiene sus casillas.

**Reglas de negocio**

- **La aplicación solo lee esta tabla.** La cuenta de la aplicación tiene `SELECT` y nada más; la escribe solo la función. `hand-over-database.sql` le quita `INSERT` y `UPDATE` al entregar una base.
- **Las filas no se borran**, como en el resto del sistema. Las casillas se siembran al versionar la tabla y solo suben.
- **Una tabla nueva que muestra un documento se versiona en su migración:** siembra sus 64 casillas (`generate_series(0, 63)`) y crea sus dos disparadores. Sin ellas, su primera escritura y su versión fallan diciéndolo.
- **Las tablas versionadas** son las 53 que leen los documentos: `vehicles`, `vehicle_statuses`, `vehicle_status_history` y `vehicle_mileage_readings` (`fleet`); `funds` (`financing`, D-279); `users`, `user_roles`, `roles` y `user_access_suspensions` (`iam`); `currencies`, `countries`, `geo_division_levels`, `geo_divisions`, `tax_id_types` y `addresses` (`location`); `companies`, `branches`, `commercial_brands`, `locations` y `employees` (`organization`); `suppliers`, `supplier_contacts`, `purchase_order_templates`, `purchase_order_template_document_types`, `purchase_order_template_documents`, `purchase_order_template_support_contacts`, `purchase_orders` y `purchase_order_items` (`procurement`); y `vehicle_types`, `vehicle_brands`, `vehicle_models` y `colors` (`vehiclecatalog`); `equipment_types` (`equipment`, D-278), y `equipment_brands` y `equipment_models`, que muestran la plantilla de las líneas de una factura de equipos (D-298) y el PDF del borrador de una orden de equipos, cuya versión suma la de los tres catálogos de equipamiento; `exchange_rates` (`location`); `purchase_invoices`, `purchase_invoice_items`, `credit_notes`, `credit_note_items`, `supplier_payments` y `payment_applications` (`procurement`); `vehicle_document_types`, `vehicle_documents`, `vehicle_equipments`, `vehicle_keys` y `vehicle_tax_declarations` (`fleet`, D-237); `vehicle_fund_assignments` (`financing`, D-237, D-279); `company_bank_accounts` y `employee_tenure_periods` (`organization`, D-241); `areas` (`organization`, D-287), que también nombra la exportación de los colaboradores; y `vehicle_equipment_requirements` y `vehicle_equipment_requirement_vehicle_types` (`fleet`, D-260), porque la exportación de la habilitación y la columna de la habilitación del informe de stock muestran lo que se exige, y la columna de la pantalla del informe de stock, si aplica al tipo de vehículo de la unidad. `payment_allocations`, `status_change_reasons`, `import_batches`, `sign_in_throttles`, `password_reset_tokens`, `account_activation_codes`, `notifications`, `notification_attempts`, `supplier_balance_uses`, `fleet_equipments`, `equipment_status_history`, `equipment_completion_requests` y `equipment_completion_attempts` no se versionan: ningún documento las muestra.
- **Un riesgo que queda, acotado.** Dos transacciones que escriben las mismas dos tablas en orden opuesto se interbloquean en los contadores cuando cada una sorteó la casilla que tiene la otra en la otra tabla: alrededor de una vez en 4 096. PostgreSQL aborta a una de las dos (`40P01`), y la aplicación la reintenta una sola vez (D-128).

#### `notifications` — La bandeja de salida

Cada aviso que el sistema tiene que enviarle a una persona, con su estado (D-242). Es del módulo `notifications` (D-143). Un contexto lo pide por `notifications::acl` y le pasa el destino que ya resolvió (NTF-R02); ninguno llama a un proveedor. **Ningún correo se envía dentro de la transacción del hecho:** la fila se escribe en ella, y un proceso programado la despacha después, con reintentos. Si el hecho se revierte, la fila no existe; si el proveedor está caído, el hecho no se revierte ni el aviso se pierde. Lleva dos avisos: el enlace para restablecer la contraseña (§5.4, D-243) y el código para activar la cuenta que se crea al dar acceso (§5.4, D-255).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `channel` | VARCHAR(10) | No | Por dónde sale: `correo`, el único canal | Cada canal tiene su puerto, y cada proveedor es un adaptador de ese puerto (NTF-R06) |
| `kind` | VARCHAR(60) | No | Qué aviso es, en minúsculas con puntos y guiones: `iam.password-reset`, el enlace para restablecer la contraseña, y `iam.account-activation`, el código para activar una cuenta | Distingue los avisos sin leer su contenido |
| `recipient` | VARCHAR(255) | No | El destino que resolvió quien la pidió: una dirección de correo, sin espacios y en minúsculas | `notifications` no consulta a ningún contexto para saberlo (NTF-R02) |
| `template` | VARCHAR(60) | No | La plantilla con que se arma el mensaje: un nombre, nunca una ruta. `password-reset` y `account-activation` | Las plantillas están en el código (`templates/email`) y sus textos en los bundles (NTF-R09) |
| `parameters` | JSONB | No | Los valores que la plantilla pone en el mensaje, como un objeto. Por omisión, vacío | — |
| `sensitive_parameters` | TEXT[] | No | Cuáles de esos valores son sensibles, como el enlace para restablecer la contraseña o el código para activar una cuenta. Por omisión, ninguno | Son los que se vacían al enviar, al fallar o al vencer (NTF-R11) |
| `status` | VARCHAR(10) | No | `pendiente`, `enviada`, `fallida` o `vencida`. Nace `pendiente` | Una pendiente espera su turno; una fallida agotó sus reintentos o el proveedor la rechazó, y queda visible; una vencida ya no se envía |
| `attempts` | SMALLINT | No | Cuántos intentos lleva. Empieza en 0, y sube cuando el despachador reserva el intento, antes de llamar al proveedor | Con el tope de reintentos, dice cuándo queda fallida (NTF-R05) |
| `next_attempt_at` | TIMESTAMPTZ | Sí | Cuándo toca el próximo intento. Lleno mientras está pendiente y vacío en cualquier otro estado. Al reservar un intento pasa a dos minutos después: si la instancia se detiene mientras envía, otra la toma cuando vence ese plazo | El proceso despacha las pendientes cuyo momento llegó; la espera crece con cada intento fallido (NTF-R04, NTF-R05) |
| `expires_at` | TIMESTAMPTZ | No | Hasta cuándo sirve enviarla. Posterior a `created_at`. El enlace para restablecer la contraseña vence cuando vence el enlace, y el código para activar una cuenta, cuando vence el código | Un enlace que ya venció no se envía: la notificación pasa a `vencida` |
| `sent_at` | TIMESTAMPTZ | Sí | Cuándo la aceptó el proveedor. Lleno solo en una `enviada` | — |
| `provider_message_id` | VARCHAR(255) | Sí | El identificador que le dio el proveedor | Con él se busca el mensaje en el proveedor |
| `created_at` | TIMESTAMPTZ | No | Cuándo se pidió: el momento del hecho que la origina | Sin autor: la pide un contexto en nombre de su hecho, que ya tiene el suyo |

**Relaciones.** No apunta a ninguna tabla: el destino es un texto que resolvió quien pidió. Le apunta `notification_attempts`.

**Restricciones.** `public_id` único (§2.2). `notifications_channel_ck`: solo `correo`. `notifications_kind_ck` y `notifications_template_ck`: minúsculas, números y guiones, y puntos en el tipo. `notifications_recipient_ck`: sin espacios, en minúsculas y con algo antes de la arroba. `notifications_parameters_ck`: `parameters` es un objeto. `notifications_status_ck`: los cuatro estados. `notifications_attempts_ck`: no negativo. `notifications_next_attempt_ck`: `next_attempt_at` lleno si y solo si está `pendiente`. `notifications_sent_at_ck`: `sent_at` lleno si y solo si está `enviada`. `notifications_sensitive_parameters_ck`: fuera de `pendiente`, `parameters` no conserva ninguna de las claves de `sensitive_parameters` (NTF-R11). `notifications_expires_at_ck`: `expires_at` posterior a `created_at`. Dos índices parciales sobre las pendientes, por `next_attempt_at` y por `expires_at`, para el despachador.

**Reglas de negocio**

- **Sin `company_id`; la ve, la inserta y la actualiza solo el alcance `SYSTEM`** (NTF-R10). Row Level Security habilitada y forzada, con una política por operación que pide `app.access_scope = 'SYSTEM'`. El módulo escribe la fila con ese alcance dentro de la transacción de quien la pide, y el despachador corre con él. Los avisos son de una cuenta, que no pertenece a una empresa (§2.5).
- **No se borra, y se actualiza solo en lo que cambia al enviarla.** La cuenta de la aplicación tiene `SELECT` e `INSERT`, y `UPDATE` solo de `status`, `attempts`, `next_attempt_at`, `sent_at`, `provider_message_id` y `parameters`; no tiene `DELETE`, como en el resto del sistema (§2.5). `hand-over-database.sql` deja los mismos permisos en una base que se entrega.
- **Los parámetros sensibles se vacían al enviar, al fallar o al vencer** (NTF-R11), y la base lo exige (`notifications_sensitive_parameters_ck`). El enlace para restablecer la contraseña no queda guardado después de servir. La fila queda como constancia de qué se envió, a quién y cuándo. El cuerpo del mensaje no se guarda: se arma con la plantilla en cada intento.
- **Se despacha después, con reintentos** (NTF-R03, NTF-R05). Un proceso programado, en una sola instancia a la vez, corre cada 15 segundos por omisión (`NOTIFICATIONS_DISPATCH_INTERVAL`). Primero vence las pendientes cuyo `expires_at` pasó. Después, en una transacción corta, reserva hasta 20 pendientes cuyo `next_attempt_at` llegó (`FOR UPDATE SKIP LOCKED`): cuenta el intento y corre `next_attempt_at` dos minutos. Fuera de toda transacción llama al proveedor, y en otra transacción corta deja el intento en `notification_attempts` y el resultado en la notificación. Un `2xx` la envía. Un `408`, un `429`, un `5xx` o la falta de respuesta programan el siguiente intento, con una espera de 1 minuto que se duplica con cada intento hasta 1 hora; agotados los 10 intentos (`NOTIFICATIONS_DISPATCH_MAX_ATTEMPTS`, 10 por omisión, unas 4 horas de reintentos, D-258), queda `fallida`. Otro `4xx`, o una plantilla que no se puede armar, la dejan `fallida` en el acto, porque otro intento no lo cambia.
- **Cada notificación sale al menos una vez** (NTF-R04). Dos corridas nunca toman la misma pendiente, porque el intento se reserva antes de llamar al proveedor. Si la instancia se detiene después de que el proveedor aceptó y antes de anotarlo, el plazo de dos minutos vence y otra corrida la envía de nuevo: el correo puede llegar dos veces, y ninguno se pierde. No hay `idempotency_key` ni número de intento en la tabla.
- **Tres proveedores para el correo** (D-257). `capturing`, en desarrollo y en pruebas, guarda en memoria los últimos 100 mensajes y los escribe en el registro del servidor, sin llamar a nadie (NTF-R08); los valores sensibles, como el enlace, solo se ven en `dev`, nunca bajo el perfil `prod`. `sendgrid` usa la API v3 de SendGrid por HTTP (`RestClient`), sin su SDK, con la llave en `SENDGRID_API_KEY`, el seguimiento de clics y de aperturas apagado, para que el enlace llegue tal cual, y el `public_id` de la notificación en `custom_args.notification_id`. El cuerpo de `/v3/mail/send` lo arma `SendGridMailBuilder` con registros tipados cuyas llaves son las que documenta SendGrid: una `personalization` por destinatario, el texto antes del HTML y, solo si hay imágenes, `attachments` (D-256). Todo correo lleva el logo de la marca dentro del mensaje, como imagen en línea (`EmailInlineImage`, `cid:millennium-logo`, `templates/email/assets/millennium-logo.png`): ningún correo carga una imagen de la red, y ninguno avisa cuándo se lee. `NOTIFICATIONS_EMAIL_FROM_NAME` es el nombre del remitente (`Millennium Mobility` por omisión). `NOTIFICATIONS_EMAIL_REPLY_TO` es opcional: vacía, el correo no lleva `reply_to` y las respuestas van al remitente; un valor sin arroba no deja arrancar la aplicación (`EmailProviderCheck`). `smtp` envía por un relay SMTP, como el de Google Workspace, el mismo mensaje que SendGrid —el texto y el HTML, el logo en línea con su `Content-ID`, la dirección de respuesta opcional como `Reply-To` y el `public_id` de la notificación en la cabecera `X-MM-Notification-Id`, sin seguimiento—, con un `JavaMailSenderImpl` propio y nunca la configuración automática de correo de Spring (`spring.mail.*`). La conexión siempre va cifrada —`SMTP_SECURITY`: `starttls`, obligatorio, en el puerto 587, o `ssl`, en el 465; nunca texto plano— y el certificado del servidor tiene que nombrar su host; `SMTP_HOST`, `SMTP_PORT` (587 por omisión), `SMTP_USERNAME` y `SMTP_PASSWORD`, que van juntas. Fuera de `dev` la aplicación no arranca sin `NOTIFICATIONS_EMAIL_PROVIDER` (`capturing`, `sendgrid` o `smtp`) ni sin `NOTIFICATIONS_EMAIL_FROM`, y con `sendgrid`, sin `SENDGRID_API_KEY`; con `smtp`, sin `SMTP_HOST`, con un puerto o un cifrado que no toma, o con solo una de la cuenta y su contraseña. Se revisan solo las variables del proveedor elegido: SendGrid y SMTP pueden quedar configurados a la vez, y pasar de uno a otro es solo `NOTIFICATIONS_EMAIL_PROVIDER`. Mientras un entorno desplegado use `capturing`, ningún correo llega a nadie, y lo que solo funciona por correo —dar acceso a una cuenta nueva, reenviar el código o corregir el correo de una cuenta que espera su activación, y el enlace que envía un administrador para restablecer una contraseña— responde `503 EMAIL_DELIVERY_UNAVAILABLE` sin cambiar nada (§5.4, D-258).
- **Si un correo puede llegar, y el aviso cuando fallan** (D-258). `NotificationService.deliversEmail()` dice si un correo de este entorno llega a la persona: sí con `sendgrid` y `smtp`; con `capturing`, solo fuera del perfil `prod`, donde el registro del servidor muestra los códigos y los enlaces. Lo que solo funciona por correo lo pregunta antes de escribir nada y responde `503 EMAIL_DELIVERY_UNAVAILABLE` sin cambiar nada (§5.4). Cada intento de envío suma en el contador de Micrometer `notifications.delivery.attempts`, con las etiquetas `channel`, `provider`, `outcome` y `error_code` (`none` en uno aceptado), nunca una dirección ni un valor. Un proceso programado (`notifications.failure-watch`, en una sola instancia, cada `NOTIFICATIONS_ALERT_CHECK_INTERVAL`, 15 minutos por omisión) cuenta los intentos fallidos de la última hora y, desde `NOTIFICATIONS_ALERT_FAILURES_PER_HOUR` (3), escribe una sola línea `ERROR` en el registro, con los conteos por código de error y el más reciente, nunca una dirección ni un valor. No toca `/actuator/health` a propósito: App Platform reinicia la aplicación cuando ese chequeo falla, y un proveedor caído no debe sacarla de servicio.

#### `notification_attempts` — Los intentos de envío

Cada intento de entregar una notificación al proveedor, con lo que respondió (D-242). Explica por qué una notificación quedó fallida.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `notification_id` | BIGINT FK → `notifications` | No | La notificación que se intentó enviar | — |
| `attempted_at` | TIMESTAMPTZ | No | Cuándo se intentó | — |
| `outcome` | VARCHAR(10) | No | El resultado: `aceptado` si el proveedor la recibió, `fallido` si no | — |
| `error_code` | VARCHAR(60) | Sí | El código del error. Lleno si y solo si falló | Si otro intento puede pasar se decide al anotarlo, no se guarda |
| `provider_response` | VARCHAR(500) | Sí | La respuesta del proveedor, resumida | Explica un fallo sin guardar el mensaje ni sus parámetros sensibles |

**Relaciones.** Apunta a `notifications`. No le apunta nadie.

**Restricciones.** `notification_attempts_outcome_ck`: `aceptado` o `fallido`. `notification_attempts_error_code_ck`: un intento aceptado no tiene `error_code`, y uno fallido lo tiene. Índice por `notification_id`. Sin `public_id` ni número de intento: la API no la expone, y el orden lo da `attempted_at`.

**Reglas de negocio**

- **Solo se inserta.** La cuenta de la aplicación tiene `SELECT` e `INSERT`, y no modifica ni borra: cada intento es un hecho, también el que falla. Tampoco hay política de `UPDATE`.
- **Sin `company_id`, como su notificación;** la ve y la inserta solo el alcance `SYSTEM`, con Row Level Security habilitada y forzada (NTF-R10).
- **Ninguna de las dos se versiona** en `data_versions`: ningún documento las muestra.

---

## 3. Bloques, tablas y contextos

Cada bloque reúne las tablas de un tema y pertenece a un contexto delimitado, que es la unidad de código. Los contextos dueños de bloques son `location`, `iam`, `organization`, `vehiclecatalog`, `equipment`, `fleet`, `financing` y `procurement`, más los módulos de la plataforma `audit`, dueño de la bitácora (bloque 11, D-262), e `imports`, dueño del registro de las cargas de archivos (bloque 9, D-262). `equipment` tiene parte del bloque 4 y parte del 9 (D-278), y `financing`, el bloque 10 (D-279). Además hay módulos que no son dueños de ningún bloque: `shared`, el núcleo común, con su tabla técnica `data_versions` (§2.7, D-128); `documents`, con los documentos que genera el sistema y sus tablas técnicas, `generated_documents` y `kept_files` (§2.7, D-125); `notifications`, con los avisos que envía el sistema y sus tablas técnicas, `notifications` y `notification_attempts` (§2.7, D-143, D-242); y `reporting`, la capa de lectura de los reportes, que lee por SQL, nunca escribe y no tiene tablas (D-232). El [mapa de contextos](mapa-de-contextos-millennium-mobility.md) desarrolla quién puede llamar a quién y la estructura de paquetes. La regla que lo gobierna es una sola: un contexto usa a otro únicamente a través de su fachada, y nunca consulta ni escribe sus tablas; la única excepción son los modelos de lectura declarados como tales, que solo leen.

| Bloque | Tablas | Contexto | Depende de |
|---|---|---|---|
| 1 · Geografía y localización | `currencies`, `countries`, `geo_division_levels`, `geo_divisions`, `addresses`, `tax_id_types`, `exchange_rates` | `location` | — |
| 2 · Seguridad | `users`, `user_access_suspensions`, `sign_in_throttles`, `password_reset_tokens`, `account_activation_codes`, `roles`, `permissions`, `role_permissions`, `permission_incompatibilities` | `iam` | 3, por `roles.company_id` |
| 3 · Empresas | `companies`, `company_bank_accounts`, `commercial_brands`, `areas`, `branches`, `locations` | `organization` | 1 |
| 3b · Colaboradores y accesos | `employees`, `employee_tenure_periods`, `user_roles`, `employee_account_link_events` | `organization`, dueño de `employees` y `employee_tenure_periods`, e `iam`, dueño de `user_roles` y `employee_account_link_events` (D-92, D-82). La salida y el regreso los registra `organization`, y lo que le hacen a la cuenta lo aplica `iam` en la misma transacción (D-281) | 1, 2, 3 |
| 4 · Catálogos de flota | `vehicle_types`, `vehicle_brands`, `vehicle_models`, `colors`; `equipment_types`, `equipment_brands`, `equipment_models` | `vehiclecatalog`; los tipos, las marcas y los modelos de equipamiento, `equipment` (D-278) | — |
| 6 · Vehículo y estados | `vehicles`, `vehicle_statuses`, `status_change_reasons`, `vehicle_status_history`, `vehicle_mileage_readings` | `fleet` | 1, 2, 3, 4 |
| 7 · Compras, con los terceros del bloque 5 | `suppliers`, `supplier_contacts`, `supplier_areas`, `purchase_order_templates`, `purchase_order_template_document_types`, `purchase_order_template_documents`, `purchase_order_template_support_contacts`, `purchase_orders`, `purchase_order_items`, `purchase_invoices`, `purchase_invoice_items`, `credit_notes`, `credit_note_items` | `procurement` | 1, 3, 3b, 4, 6 y el inventario de equipamiento del 9 (`fleet_equipments`), al que apunta la línea de una factura de equipos |
| 8 · Pagos y saldo con proveedores | `supplier_payments`, `payment_applications`, `payment_allocations`, `supplier_balance_uses` | `procurement` | 1, 3, 6, 7 |
| 9 · Habilitación | `vehicle_document_types`, `vehicle_documents`, `vehicle_equipments`, `vehicle_equipment_requirements`, `vehicle_equipment_requirement_vehicle_types`, `vehicle_keys`, `vehicle_tax_declarations`; `fleet_equipments`, `equipment_status_history`, `equipment_completion_requests`, `equipment_completion_attempts`; `import_batches` | `fleet`; el inventario de equipamiento, `equipment` (D-278); las cargas de archivos, `imports` (D-262) | 1, 3, 3b, 4, 6, 7 |
| 10 · Fondos y garantía mobiliaria | `funds`, `vehicle_fund_assignments` | `financing`, con la carga de la garantía mobiliaria (D-279) | 3, 6, 9 |
| 11 · Bitácora general de cambios | `change_logs` | `audit` (D-262) | 3 |

La columna *Depende de* nombra los bloques a cuyas tablas apuntan las llaves foráneas del bloque. No cuenta las columnas de registro (`created_by`, `updated_by` y semejantes), que desde casi todos los bloques apuntan a `users`, del bloque 2. El bloque 5, los terceros (`suppliers`), se documenta con las compras (§9.1); por eso el cuadro salta del 4 al 6.

Los contextos `fleet` y `procurement` comparten el vehículo y hablan de él distinto: para el primero es una unidad física que se mueve y se habilita; para el segundo, una línea de comprobante con un VIN y un monto. Ninguno consulta las tablas del otro.

`employees` se documenta en §5.3 junto con las cuentas, pero depende de `companies`. Vive en `organization` (D-92).

**No hay dependencia circular entre `users` y `companies`:** el usuario no pertenece a una empresa. Lo que depende de ambas es `user_roles`. Lo mismo pasa con `roles.company_id`: los roles del sistema y los generales lo tienen vacío, y solo un rol propio de una empresa lo lleva (D-81). El único caso de arranque —el primer usuario, que nadie creó— se resuelve con la semilla de §5.9.

---

## 4. Bloque 1 · Geografía y localización

El bloque reúne los datos maestros que comparten todas las empresas y la localización de cada país: cómo se divide su territorio y con qué documentos se identifican ante su Estado las empresas y las personas (D-44).

### 4.1 `currencies` — Monedas
Las monedas con las que la empresa compra, factura o cobra.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `iso_code` | CHAR(3) UNIQUE | No | Las tres letras con que se conoce la moneda en todo el mundo: `PEN` soles, `USD` dólares, `COP` pesos colombianos | Si no hay un código único, la misma moneda termina escrita de cinco formas —`S/`, `SOLES`, `Soles`— y los reportes dejan de cuadrar |
| `name` | VARCHAR(50) | No | El nombre completo de la moneda: Sol peruano | Es lo que la persona lee cuando elige la moneda en pantalla |
| `symbol` | VARCHAR(5) | No | El signo con que se escribe el monto: `S/`, `$` | Aparece impreso en las órdenes de compra que se envían al proveedor y en los reportes |
| `decimal_places` | SMALLINT | No | Cuántos decimales usa esa moneda: de 0 a 2 (D-146). Normalmente dos | El peso colombiano no usa céntimos. Si el sistema le pone dos decimales a todo, las compras en Colombia salen descuadradas por centavos y encontrar de dónde viene la diferencia cuesta horas |
| `is_active` | BOOLEAN | No | Indica si la moneda se puede seguir usando en operaciones nuevas | Permite dejar de usar una moneda sin borrar las facturas antiguas emitidas en ella |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | Las monedas no llevan autor: son un catálogo general, igual que las marcas o las sedes (D-42) |

**Relaciones.** No apunta a ninguna tabla. Le apuntan `countries` (moneda sugerida del país), `companies` (moneda de sus libros), `company_bank_accounts` (moneda de cada cuenta), `exchange_rates` y cada registro con montos —órdenes, facturas, notas de crédito, pagos y el costo de los equipos instalados (`vehicle_equipments`)—, porque ningún monto se guarda sin su moneda.

**Ejemplo**

| id | iso_code | name | symbol | decimal_places | is_active |
|---|---|---|---|---|---|
| 1 | PEN | Sol peruano | S/ | 2 | Sí |
| 2 | USD | Dólar estadounidense | $ | 2 | Sí |
| 3 | COP | Peso colombiano | $ | 0 | Sí |
| 4 | MXN | Peso mexicano | $ | 2 | Sí |

El peso colombiano con cero decimales es el caso que obliga a tener esa columna.

**Reglas de negocio**

- El código de tres letras es el que manda: ningún monto se guarda con la moneda escrita a mano.
- Una moneda no se borra nunca. Si deja de usarse se desactiva, para no romper las facturas antiguas emitidas en ella.
- La cantidad de decimales la fija la moneda, no el sistema: todos los cálculos y reportes la respetan.
- Una moneda tiene de 0 a 2 decimales (D-146), la escala con que se guardan todos los montos, `NUMERIC(14,2)`: con más, un monto en esa moneda se redondearía en silencio al guardarse. La base lo exige (`currencies_decimal_places_range_ck`).
- El código son tres letras mayúsculas (`currencies_iso_code_format_ck`) de una moneda real de ISO 4217, lo que revisa la aplicación, y no se edita.
- Los decimales se pueden corregir mientras ningún monto use la moneda. Desde el primer documento que la usa quedan fijos: cambiarlos redondearía de otra forma los montos ya registrados. Cuenta todo documento con montos en esa moneda, de cualquier estado y de cualquier empresa: las órdenes de compra, las facturas de compra, los pagos a proveedores y el costo de los equipos instalados; una nota de crédito va en la moneda de su factura (D-138).

### 4.2 `countries` — Países
Los países donde la empresa opera o puede operar. Casi toda la información del sistema se separa por país.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `iso_alpha_2` | CHAR(2) UNIQUE | No | Las dos letras con que se identifica al país en el mundo: `PE`, `CO`, `MX` | Es el código que piden los bancos, las pasarelas de pago y cualquier sistema externo. Si no se guarda, cada integración inventa el suyo y hay que traducir a mano |
| `iso_alpha_3` | CHAR(3) UNIQUE | No | Las tres letras del mismo país: `PER`, `COL`, `MEX` | Es el formato que exigen aduanas y bancos en los papeles de importación, que es justo por donde entran los vehículos |
| `name` | VARCHAR(100) | No | El nombre del país como lo lee una persona: Perú | Va separado del código para que nadie busque por el texto escrito, que cambia según quién lo escriba |
| `calling_code` | VARCHAR(6) | No | El código telefónico del país: `+51` para Perú | Sirve para completar los teléfonos que alguien escribe sin el código. No sirve para lo contrario —adivinar el país por el número—, porque el `+1` lo comparten más de veinte países |
| `default_currency_id` | BIGINT FK → `currencies` | No | La moneda que el sistema propone cuando se registra algo en ese país | Ahorra elegirla en cada registro. Es solo una sugerencia: en Perú también se compra en dólares con normalidad |
| `default_timezone` | VARCHAR(50) | No | La zona horaria del país, con el nombre IANA de una región (`America/Lima`, §2.6). Es la zona de sus empresas y la de lo que no tiene sede: las fechas de un colaborador sin sede y el último día que admite una tasa de cambio (§4.8) | La hora de cada sede se guarda en la sede, que la elige sin valor por omisión, porque hay países con varias: México tiene cuatro. Si se usara una sola por país, los vencimientos y los cortes del día saldrían corridos varias horas |
| `tax_name` | VARCHAR(20) | Sí | Cómo se llama el impuesto general en ese país: IGV, IVA | Se imprime en comprobantes y reportes. En Colombia nadie entiende "IGV" |
| `tax_rate` | NUMERIC(5,4) | Sí | Tasa vigente del impuesto general | Es solo el valor que se propone al registrar una factura. La tasa que manda es la que queda guardada en cada comprobante |
| `requires_postal_code` | BOOLEAN | No | Indica si en ese país el código postal es obligatorio en una dirección | En México es un dato clave del domicilio fiscal; en Perú casi nadie lo usa. El formulario tiene que pedirlo o no según el país |
| `purchase_exchange_rate_type` | VARCHAR(10) | No | Qué tipo de tasa propone el país para sus compras: `compra`, `venta` u `oficial`. Por omisión `oficial`; en Perú, `venta` (D-152, D-181) | La factura y el pago proponen la tasa de ese tipo (§4.8). En Perú es la de venta que SUNAT muestra para la fecha del comprobante |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | Los países no llevan autor: son un catálogo general (D-42) |

**Relaciones.** Apunta a `currencies`. Le apuntan `geo_division_levels` (cómo se divide), `geo_divisions` (sus divisiones), `addresses`, `tax_id_types` (qué documentos emite), `exchange_rates` (las tasas que publica su autoridad), `companies` (qué empresa está constituida ahí) y, con el país de su empresa, `branches` y `vehicles`; también `vehicle_document_types`, los documentos del vehículo de cada país.

**Ejemplo**

| id | iso_alpha_2 | iso_alpha_3 | name | calling_code | default_currency_id | default_timezone | requires_postal_code |
|---|---|---|---|---|---|---|---|
| 1 | PE | PER | Perú | +51 | 1 · PEN | America/Lima | No |
| 2 | CO | COL | Colombia | +57 | 3 · COP | America/Bogota | No |
| 3 | MX | MEX | México | +52 | 4 · MXN | America/Mexico_City | Sí |

**Reglas de negocio**

**No hay un campo que diga si el país está operativo.** Se responde preguntando si tiene alguna empresa activa. Guardarlo además como casilla crearía dos lugares para apagar lo mismo, con la posibilidad de que se contradigan: la casilla en "no operativo" y tres empresas facturando. Dejar de operar en un país se hace desactivando sus empresas.

**Los dos códigos ISO nombran un mismo país de la norma ISO 3166** (D-47). `PE` va con `PER`, nunca con `PRI`, que es Puerto Rico; un código que no nombra ningún país, como `PU`, se rechaza al escribirlo. Es el error que más cuesta: el código llega a los archivos del banco y a los papeles de aduana, donde nadie lo corrige a mano. La base exige solo la forma —dos y tres letras mayúsculas, sin repetirse— y el código telefónico, `+` y de 1 a 5 dígitos; que los dos códigos nombren el mismo país lo revisa la aplicación.

**Los códigos ISO se corrigen mientras nada cuelga del país** (D-47). Un error de tipeo que se nota después de registrar el país se corrige mientras el país no tenga escalones, direcciones, tipos de documento tributario ni tasas de cambio (D-155). Tampoco puede tener divisiones ni empresas: una división cuelga de un escalón y una empresa necesita un tipo de documento de su país. Desde entonces los códigos pueden haber salido en un archivo o una integración, y quedan fijos. Es el mismo criterio que los decimales de una moneda (§4.1). Dentro del sistema nada se rompe al corregirlos: las demás tablas apuntan al país por su `id`, no por su código.

### 4.3 Cómo se relacionan las tres tablas de geografía

`countries` dice qué países existen, `geo_division_levels` cómo se divide cada uno, y `geo_divisions` guarda las divisiones concretas.

**Paso 1 — Perú declara sus escalones**

| País | Escalón | Se llama |
|---|---|---|
| PE | 1 | Departamento |
| PE | 2 | Provincia |
| PE | 3 | Distrito |

**Paso 2 — Se cargan las divisiones**

| id | País | Pertenece a | Escalón | Código oficial | Nombre |
|---|---|---|---|---|---|
| 15 | PE | *(nada)* | 1 | 15 | LIMA |
| 153 | PE | 15 | 2 | 1501 | LIMA |
| 1522 | PE | 153 | 3 | 150108 | CHORRILLOS |

Los nombres van como los publica el INEI: en mayúsculas, sin tildes y con la Ñ.

**Paso 3 — La dirección guarda solo el escalón más bajo**

Una dirección en Chorrillos guarda la división 1522. El departamento y la provincia se obtienen subiendo por la cadena: 1522 → 153 → 15.

Colombia declara solo dos escalones —Departamento y Municipio— y México tres con otros nombres. Con columnas fijas, en Colombia la tercera quedaría vacía y en México las tres tendrían el nombre equivocado.

### 4.4 `geo_division_levels` — Cómo se divide cada país
Cada país divide su territorio de forma distinta y con nombres distintos. Perú usa Departamento → Provincia → Distrito; Colombia, Departamento → Municipio; México, Estado → Municipio → Colonia. Esta tabla guarda esa estructura.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | El país al que corresponde esta forma de dividirse | — |
| `level` | SMALLINT | No | El escalón de la división: 1 es el más grande, 2 el que sigue, y así hasta 4 | Permite que cada país tenga la cantidad de escalones que realmente usa, en vez de obligar a todos a tener tres |
| `name` | VARCHAR(50) | No | Cómo se llama ese escalón en ese país: Departamento, Provincia, Distrito | Un usuario en Colombia debe leer "Municipio" donde uno en Perú lee "Provincia". Con nombres fijos, el formulario pediría datos que allá no existen |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | Los escalones no llevan autor: son un catálogo general (D-42) |

**Relaciones.** Apunta a `countries`. Le apunta `geo_divisions`, que no puede registrar un escalón que el país no haya declarado aquí.

**Ejemplo**

| país | escalón | se llama |
|---|---|---|
| PE | 1 | Departamento |
| PE | 2 | Provincia |
| PE | 3 | Distrito |
| CO | 1 | Departamento |
| CO | 2 | Municipio |
| MX | 1 | Estado |
| MX | 2 | Municipio |
| MX | 3 | Colonia |

Son los escalones que trae la carga inicial.

**Reglas de negocio**

- La combinación de país y número de escalón identifica cada fila: un país no puede declarar dos veces el mismo escalón.
- Se admiten hasta cuatro escalones (`geo_division_levels_level_check`). Perú y México usan tres y Colombia dos.
- Cada país declara sus escalones antes de cargar sus divisiones. Sin esta tabla, la siguiente no se puede llenar.
- **Los escalones se declaran en orden, sin saltos** (D-45). El siguiente escalón es siempre el que sigue al último declarado. Un escalón 3 sin escalón 2 no podría tener divisiones, porque cada división cuelga de una del escalón inmediato superior.
- **Un escalón declarado no se borra ni se retira** (D-45). Se corrige su nombre. Las divisiones y las direcciones dependen de él, y retirarlo dejaría divisiones colgando de un escalón que ya no existe.
- Los escalones forman parte del país: se guardan y se validan junto con él (D-45).
- Que los escalones vayan en orden lo protege solo la aplicación: la base impide declarar dos veces el mismo escalón (`UNIQUE` de país y escalón), pero no un salto.

### 4.5 `geo_divisions` — Departamentos, provincias y distritos
Cada división concreta del territorio. Se carga desde la lista oficial de su país. La de Perú es el ubigeo del INEI, edición 2022, que trae la carga inicial tal como lo publica el INEI: 25 departamentos, 196 provincias y 1 891 distritos, todos activos (D-77). Un distrito que una ley crea entra con su propia migración en cuanto el INEI o SUNAT publican su código. Colombia y México no tienen divisiones cargadas.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | El país al que pertenece | Impide, por ejemplo, que un distrito peruano quede colgando de un departamento colombiano |
| `parent_id` | BIGINT FK → `geo_divisions` | Sí | A qué división mayor pertenece: el distrito apunta a su provincia, la provincia a su departamento | Al guardar solo el escalón inmediato superior, el sistema puede agrupar por departamento, por provincia o por distrito sin repetir el dato tres veces |
| `level` | SMALLINT | No | En qué escalón está: departamento, provincia o distrito | Impide registrar un cuarto escalón en un país que solo tiene tres |
| `code` | VARCHAR(20) | No | El código oficial que el Estado le asigna a cada división. En Perú se llama UBIGEO: Chorrillos es `150108`. Se guarda en mayúsculas y sin guiones, espacios ni puntos (§2.2) | Un distrito escrito a mano aparece de varias formas; con el código oficial es uno solo |
| `name` | VARCHAR(120) | No | El nombre de la división | — |
| `parent_level` | SMALLINT, generada | Sí | El escalón de la división superior, que la base calcula como `level - 1`; vacío en el escalón 1 | Es parte de la llave hacia la división superior: así la base exige que sea del escalón inmediato (D-54) |
| `is_active` | BOOLEAN | No | Indica si la división sigue vigente | En Perú se crean y se fusionan distritos. Permite retirar uno sin dañar las direcciones ya registradas que lo mencionan |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | Muestra cuándo se cargó o se desactivó una división. No lleva autor: es un catálogo general (D-42) |

**Relaciones.** Apunta a `countries` y a sí misma (`parent_id`, la división del escalón superior). Le apunta `addresses`. El ejemplo de carga está en §4.3.

**Reglas de negocio**

- El código oficial no se repite dentro del mismo país.
- Una división no puede pertenecer a otra de un país distinto: un distrito peruano nunca cuelga de un departamento colombiano.
- No se puede registrar un escalón que el país no haya declarado en la tabla anterior.
- Solo las divisiones del primer escalón no pertenecen a ninguna otra.
- Una división que se fusiona o desaparece se desactiva, nunca se borra: las direcciones ya registradas siguen apuntando a ella.
- Un distrito que crea una ley entra activo, con su código oficial, y el distrito del que se separó sigue activo (D-77). La lista oficial se carga solo por migración: la aplicación no la vuelve a cargar.
- El código, el escalón, la división superior y el país no cambian: se corrige solo el nombre.

**Qué protege la base y qué la aplicación.** La base impide que una división cuelgue de otra de un país distinto: la llave hacia la división superior incluye el país. También impide usar un escalón que el país no declaró, y que la división superior sea de otro escalón que el inmediato: la llave hacia la superior incluye su escalón, que la base calcula como el de la división menos uno en la columna generada `parent_level` (D-54). Un distrito no puede colgar directo del departamento, ni desde la aplicación ni desde una carga en SQL de una lista oficial. La base impide además que una división del primer escalón tenga superior y que una de otro escalón no lo tenga (`geo_divisions_root_parent_ck`).

### 4.6 `addresses` — Direcciones
Una dirección física, separada en sus partes. La usan empresas, sedes, ubicaciones de terceros, proveedores y el emisor de las plantillas de orden de compra.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | El país de la dirección | Es el único dato geográfico que siempre se conoce. El distrito puede faltar en la dirección de un país cuyas divisiones no están cargadas |
| `geo_division_id` | BIGINT FK → `geo_divisions` | Sí | El distrito, municipio o colonia donde está la dirección. Obligatorio cuando el país de la dirección tiene sus divisiones cargadas (D-53) | Guardando solo el más específico, el sistema deduce solo la provincia y el departamento, sin que nadie tenga que escribirlos |
| `street_name` | VARCHAR(180) | No | La calle o avenida escrita completa: Av. Defensores del Morro. No puede quedar en blanco (`addresses_street_name_check`) | Se guarda junto con el "Av." o "Jr." porque separarlos genera tres formas de escribir lo mismo —Av., Avenida, AV— sin ninguna utilidad |
| `street_number` | VARCHAR(20) | Sí | El número de la puerta | Se guarda como texto y no como número porque existen casos reales como "S/N" o "Km 12.5". Si fuera numérico, habría que inventar un valor para poder grabar |
| `unit` | VARCHAR(50) | Sí | Interior, departamento, piso, oficina, manzana o lote | En Lima buena parte de las direcciones tiene interior. Sin un campo propio termina pegado al número de puerta y ya no se puede separar |
| `reference` | TEXT | Sí | Cómo llegar: frente a qué queda, de qué color es el portón | Sin referencia, quien va a entregar un vehículo o a cobrar no encuentra el lugar. En la práctica es tan necesario como la calle |
| `postal_code` | VARCHAR(12) | Sí | El código postal, obligatorio solo en los países que lo exigen | En México forma parte del domicilio fiscal |
| `created_at` | TIMESTAMPTZ | No | Cuándo se registró la dirección | — |
| `updated_at` | TIMESTAMPTZ | No | Cuándo se modificó por última vez | — |

**Relaciones.** Apunta a `countries` y a `geo_divisions`. Le apuntan `companies` (domicilio fiscal), `branches`, `locations`, `suppliers` y `purchase_order_templates` (el domicilio que imprime cada plantilla).

**Ejemplo**

| id | country_id | geo_division_id | street_name | street_number | unit | reference |
|---|---|---|---|---|---|---|
| 1 | 1 · PE | 1522 · CHORRILLOS | Av. Defensores del Morro | 1234 | Of. 302 | Frente al grifo, portón azul |
| 2 | 1 · PE | 1517 · ATE | Av. Nicolás Ayllón | Km 12.5 | — | Al costado del almacén de repuestos |

La segunda fila muestra por qué el número de puerta se guarda como texto.

**Reglas de negocio**

**Las direcciones no se comparten entre entidades.** Cada empresa, sede, ubicación o proveedor tiene su propia fila aunque el texto sea idéntico, y el emisor de una plantilla recibe una copia del domicilio fiscal de su empresa en una fila propia (D-134). Si dos compartieran la misma y una se mudara, al corregir la dirección se estaría mudando también a la otra sin que nadie se entere. La base lo impide en empresas, sedes y ubicaciones, porque cada una tiene su dirección como única.

**Una mudanza crea una fila nueva; una corrección modifica la existente (D-8).** La diferencia importa porque lo que apunta a una dirección apunta a un lugar concreto:

| Situación | Qué se hace | Efecto en la fila anterior |
|---|---|---|
| Se escribió mal el número de puerta | Se corrige la fila | No hay fila anterior: siempre fue el mismo lugar |
| La sede se mudó | Se crea una fila nueva y la sede pasa a apuntar a ella | La dirección anterior se conserva tal como estaba, con el lugar de entonces |

Es la opción de menor costo: no agrega campos ni tablas, solo exige que la pantalla distinga una corrección de una mudanza. Vale para todo dueño con dirección propia: empresas, sedes, ubicaciones de terceros y proveedores. Al cambiar la dirección de uno ya guardado, la pantalla pregunta cuál de las dos es (D-79).

**La división de una dirección es del mismo país y del escalón más bajo que ese país declaró.** Es lo que permite deducir la provincia y el departamento subiendo por la cadena (§4.3). Una dirección de Perú no puede apuntar a un municipio colombiano ni quedarse en la provincia cuando el país declara distritos. Para una dirección nueva, la división debe estar activa. Que la división sea del mismo país lo impide la base, porque la llave hacia la división incluye el país; que sea del escalón más bajo y que esté activa lo valida la aplicación.

**La división es obligatoria donde el país tiene sus divisiones cargadas (D-53).** Una dirección en Perú no se guarda sin su distrito: sin él, el sistema no puede deducir la provincia ni el departamento. Solo puede faltar en la dirección de un país sin ninguna división cargada, como Colombia y México. Lo valida la aplicación, porque depende de qué países tienen su lista cargada: basta una división del país, activa o no, para que toda dirección de ese país exija la suya. Otra cosa es si el dueño exige tener dirección. Una ubicación de terceros siempre la tiene, y una propia usa la de su sede. Una empresa o una sede puede registrarse sin dirección mientras se completa su registro, pero una vez que la tiene no la quita: solo la corrige o se muda.

**La dirección está en el país de su dueño.** Quien la escribe no elige el país: lo fija el dueño, que es una empresa, una sede, una ubicación, un proveedor o el emisor de una plantilla, y es siempre el de su empresa. Una empresa peruana no puede tener su domicilio fiscal en Colombia. La base lo exige en empresas y sedes, porque la llave hacia `addresses` incluye el país; en las demás, lo valida la aplicación. La Row Level Security de la tabla se apoya en esta regla (§2.5): una dirección en otro país que el de la empresa de su dueño quedaría oculta para la empresa que la usa (D-134).

### 4.7 `tax_id_types` — Tipos de documento tributario
Con qué documento se identifica una empresa o una persona ante el Estado, en cada país. Es localización del país, igual que sus escalones territoriales, y por eso pertenece a este bloque (D-44).

**Por qué es una tabla y no un dato fijo:** no existe un documento tributario universal. El nombre neutro que se usa internacionalmente es **TIN** (*Tax Identification Number*, el término de la OCDE); "RUT" es simplemente como se le dice en Chile y Colombia, igual que RUC en Perú y Ecuador, NIT en Colombia, RFC en México, CUIT en Argentina o CNPJ en Brasil. La forma correcta de identificar a una empresa en un sistema que opera en varios países es la combinación **país + tipo de documento + número**.

El único identificador realmente mundial de empresas es el **LEI** (una clave de 20 caracteres que emite un organismo internacional). No todas lo tienen: se paga y se renueva cada año. El sistema no lo guarda.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | El país que emite ese documento | Un mismo nombre puede existir en dos países con reglas distintas |
| `code` | VARCHAR(20) | No | La sigla con que se conoce: RUC en Perú, NIT en Colombia, RFC en México | Es lo que se imprime en las facturas y lo que la persona reconoce en pantalla |
| `name` | VARCHAR(100) | No | El nombre completo: Registro Único de Contribuyentes | Aparece en formularios y documentos legales |
| `applies_to` | VARCHAR(10) | No | Si ese documento lo tienen empresas, personas o ambos: `empresa`, `persona`, `ambos` | En Perú el RUC lo tienen ambos, el DNI solo las personas. Una empresa no se registra con un DNI |
| `length` | SMALLINT | Sí | Cuántos caracteres debe tener el número: de 1 a 20, lo que caben las columnas que guardan los números (D-78) | Permite avisar en el momento si alguien escribe un RUC de 10 dígitos en lugar de 11 |
| `has_check_digit` | BOOLEAN | No | Indica si el número trae un dígito de control que permite verificar que esté bien escrito. El cálculo depende de la sigla y lo hace `location` (D-75) | Un RUC mal escrito que llega a una factura se convierte en un problema tributario. Con el dígito de control se detecta al momento de registrarlo |
| `is_active` | BOOLEAN | No | Si el documento se puede elegir en registros nuevos | Permite retirar un documento sin tocar las empresas, proveedores y colaboradores que ya lo usan |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general, como el resto del bloque (D-42) |

**Relaciones.** Apunta a `countries`. Le apuntan `companies`, `suppliers`, `employees` y el emisor de `purchase_order_templates`, que se identifican con la pareja tipo de documento más número.

**Ejemplo**

Son los tipos que trae la carga inicial.

| País | Sigla | Nombre | Aplica a | Longitud | Dígito de control |
|---|---|---|---|---|---|
| PE | RUC | Registro Único de Contribuyentes | ambos | 11 | Sí |
| PE | DNI | Documento Nacional de Identidad | persona | 8 | No |
| PE | CE | Carné de Extranjería | persona | — | No |
| PE | PAS | Pasaporte | persona | — | No |
| CO | NIT | Número de Identificación Tributaria | ambos | 9 | Sí |
| CO | CC | Cédula de Ciudadanía | persona | 10 | No |
| MX | RFC | Registro Federal de Contribuyentes | ambos | 12 | Sí |
| MX | CURP | Clave Única de Registro de Población | persona | 18 | Sí |

**Reglas de negocio**

- La sigla no se repite dentro del mismo país y no se edita: se corrige el nombre, el alcance, la longitud y el dígito de control.
- Un tipo de documento no se borra: se desactiva. Los registros que ya lo usan siguen siendo válidos.
- Quien registra una empresa, un proveedor o un colaborador elige un tipo activo, de su mismo país y que aplique a lo que registra. Cuando el tipo declara una longitud, el número la respeta.
- **La longitud se mide cuando cambian el número o el tipo, como el dígito de control (D-91).** Al editar un registro sin cambiar su número ni su tipo, el número no se vuelve a medir, aunque la longitud del tipo se haya corregido después de guardarlo: sigue siendo válido, igual que con un tipo desactivado.
- **Cuando el tipo tiene dígito de control, el número lo cumple (D-75).** El cálculo lo hace `location` según la sigla del tipo dentro de su país. Existe uno solo: el del RUC de Perú, con el módulo 11 de SUNAT, que pondera los diez primeros dígitos con 5, 4, 3, 2, 7, 6, 5, 4, 3 y 2. Un tipo con dígito de control sin cálculo —el NIT, el RFC y la CURP— acepta sus números sin verificar. Se verifica al crear el registro y cada vez que cambian el número o el tipo; los números ya guardados siguen siendo válidos, igual que con un tipo desactivado.
- **El DNI no tiene dígito de control (D-76).** Sus 8 dígitos no traen uno dentro. El carácter de verificación que va impreso en el documento, después del número, es aparte y no se guarda.

**Nota técnica:** aquí se guardan la longitud y la existencia de dígito de control en vez de un patrón de validación, como tampoco lo lleva el código postal. Estos dos son datos estables —la longitud del RUC no cambia por decreto— y el cálculo del dígito de control vive en el programa, no en la base. Lo hace `location` según la sigla y lo ofrece por su fachada. `organization` lo aplica en empresas y colaboradores, y `procurement` en proveedores y en el emisor de las plantillas (D-75).

### 4.8 `exchange_rates` — Tipos de cambio

Cada documento que convierte montos guarda el tipo de cambio que usó (§2.2). Esta tabla guarda la tasa de cada día para proponerla según la fecha del documento, como hacen los ERP que operan en varios países, y así nadie la escribe a mano en cada factura. Cada tasa es de un país: la publica la autoridad de ese país, y la usan todas sus empresas (D-148).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | El país cuya autoridad publica la tasa: Perú, para la SBS | Una factura usa la tasa del país de su empresa (D-148). Sin el país, el mismo par de monedas tendría una sola tasa por día, y dos países pueden necesitarlo de dos autoridades distintas: una empresa que lleva su contabilidad en una moneda que no es la de su país (§6.2), o dos países con la misma moneda |
| `from_currency_id` | BIGINT FK → `currencies` | No | La moneda que se convierte: USD | — |
| `to_currency_id` | BIGINT FK → `currencies` | No | La moneda a la que se convierte: PEN | — |
| `rate_date` | DATE | No | El día cuyos documentos usan la tasa: la que corresponde a una factura emitida ese día, no el día en que cerró el mercado | Una tasa vale por un día de calendario, no por un momento (§2.6). Qué tasa corresponde a un día lo sabe quien la registra: en Perú, la que SUNAT muestra para esa fecha (D-152); el sistema no interpreta las reglas de publicación de cada fuente (D-148) |
| `rate_type` | VARCHAR(10) | No | `compra`, `venta` u `oficial` | La SBS de Perú publica compra y venta; la TRM de Colombia y el FIX de México publican una sola tasa oficial |
| `rate` | NUMERIC(12,6) | No | Cuántas unidades de la moneda de destino vale una de la de origen | La misma precisión que el `exchange_rate` de facturas, notas y pagos |
| `source` | VARCHAR(20) | No | La autoridad que publicó la tasa: `SBS`, `BCRP`, `BANREP` o `BANXICO`. No admite `manual`: quién la registró lo dice `created_by` (D-148) | Es lo primero que pregunta un auditor sobre una tasa. Una tasa escrita a mano sigue siendo la de su autoridad |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la registró y cuándo | La cuenta de la sesión que la cargó (D-148) |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la corrigió por última vez | La pantalla de tasas lo muestra junto a cada tasa; el historial, con el valor anterior y el motivo, está en la bitácora (§13.1, D-149) |

**Relaciones.** Apunta a `countries`, dos veces a `currencies` y a `users` (quién la registró y quién la corrigió). Ninguna tabla le apunta: cada documento copia la tasa en su propia columna.

**Reglas de negocio**

- El país, las dos monedas, la fecha y el tipo no se repiten (D-148; `exchange_rates_country_pair_type_date_uq`). Las dos monedas son distintas y la tasa es mayor que cero, y el tipo y la fuente son de sus listas cerradas: la base lo exige con sus `CHECK`. La fecha no pasa de mañana en la zona horaria del país (D-156), lo que revisa la aplicación.
- No se borra ni se desactiva: no tiene estado. Lo que se escribió mal se corrige en su fila. Es un catálogo general, sin empresa ni Row Level Security: cada tasa sirve a todas las empresas de su país.
- **La tasa se registra a mano, cuando hace falta** (D-148): no hay que cargar una cada día, sino la que pide un documento. La registra quien tiene `catalogos.registrar_tipo_cambio`, y una tasa que se aparta de la anterior del mismo país, par y tipo —la de un día anterior— más que el umbral pide confirmación antes de guardarse, porque un dígito equivocado queda copiado en los documentos que la usan. El umbral es 3 % por omisión y se configura (`LOCATION_EXCHANGE_RATE_CONFIRMATION_THRESHOLD`).
- **Corregirla es un cambio delicado** (D-149): exige `catalogos.corregir_tipo_cambio` y un motivo, y queda en la bitácora (§13.1), porque una tasa que ya se usó movió montos. Si la corrección cambia el valor de la tasa, pide la misma confirmación de un salto grande que el registro.
- **Quién la carga** (D-149, D-150): la semilla da los dos permisos solo al superadministrador. La persona de Contabilidad que carga las tasas los recibe por un rol propio general, de alcance sistema, que crea el superadministrador. Un rol que no es de alcance sistema no puede llevarlos: la tabla no tiene empresa, y una tasa sirve a todas las empresas de su país (D-103).
- No hay carga automática: toda tasa la registra una persona.
- El documento propone la tasa del país de su empresa más reciente de su fecha o anterior, porque las fuentes no publican los fines de semana ni los feriados, y dice de qué día es; la copia en su propia columna. Corregir una tasa después no cambia los documentos que ya la copiaron. Si en un día hábil, de lunes a viernes, la tasa más reciente es anterior a la fecha del documento, el formulario lo avisa y ofrece registrarla ahí mismo, con el permiso y las reglas de este apartado; el aviso no impide seguir con la anterior, porque un feriado tampoco tiene tasa y el sistema no guarda un calendario de feriados (D-151). La nota de crédito no la propone: copia la de la factura que descuenta (D-152). La orden de compra no usa tasa: no convierte montos.
- Qué tipo de tasa propone cada país para sus compras lo dice `countries.purchase_exchange_rate_type`; en los países distintos de Perú y en los que se creen después es `oficial` por omisión, la tasa única que publican la TRM y el FIX (D-181). En Perú es la de venta: la que SUNAT muestra para la fecha de emisión del comprobante, que sale de la SBS, y el documento no la cambia a mano (D-152).

---

## 5. Bloque 2 · Seguridad: usuarios, roles y permisos

### 5.1 Cinco conceptos que conviene no mezclar

| Concepto | Qué es | Tabla |
|---|---|---|
| **Colaborador** | La persona que trabaja para la empresa, use o no el sistema | `employees` |
| **Usuario** | La cuenta con que un colaborador inicia sesión | `users` |
| **Rol** | Un conjunto de permisos que se asigna a una cuenta: *Administrador de empresa*, *Asesor de ventas*, *Contabilidad* | `roles` |
| **Permiso** | Una acción concreta que se puede autorizar: registrar una factura, anular una unidad | `permissions` |
| **Asignación** | Qué rol tiene un usuario **y sobre qué alcance**: empresa, sede o todo el sistema | `user_roles` |

**Sobre la palabra "perfil"** (D-4): se refiere a los **datos personales** de la persona —nombre, documento, teléfono, foto, puesto, fecha de ingreso—, no al rol. Esos datos van en `employees` (§5.3), no en `users`: la cuenta guarda solo lo necesario para entrar (D-10).

**Vocabulario** (D-39). **Rol** es el conjunto de permisos que se asigna a una cuenta, con su alcance; en la base y en el código se llama igual, `role`. **Puesto** es el trabajo del colaborador —asesor de ventas, mecánico, contador—: es informativo y no da permisos. **Perfil** son los datos personales del colaborador (D-4). Este documento no usa la palabra "cargo", porque se confunde con los dos primeros.

**Un usuario no pertenece a una empresa.** Es una identidad global y su acceso se expresa como asignaciones de rol. Al revés —`users.company_id`— el primer usuario sería imposible, porque tendría que pertenecer a una empresa que todavía no existe, y habría que duplicar la cuenta de quien trabaje para dos empresas del grupo.

### 5.2 La secuencia real de arranque

| Paso | Qué ocurre | Quién lo hace |
|---|---|---|
| 1 | Se cargan los catálogos: monedas, países, divisiones geográficas | Migración inicial |
| 2 | Se crean los permisos y los roles del sistema | Migración inicial |
| 3 | Se crea el usuario `SYSTEM` y el primer superadministrador, con una contraseña provisional | Migración inicial (`SYSTEM`) y la aplicación al arrancar (superadministrador) |
| 4 | El superadministrador crea las empresas, una por país | Usuario |
| 5 | Crea las sedes de cada empresa | Usuario |
| 6 | Se registra como colaborador de la empresa para la que trabaja y vincula su cuenta a ese perfil | Usuario |
| 7 | Registra como colaboradores al administrador de cada empresa y al administrador de accesos, que son personas distintas, y les da acceso. Cuando cada uno activó su cuenta con el código que le llega al correo y eligió su contraseña (§5.4, D-255), le asigna su rol: `ADMIN_EMPRESA` sobre su empresa o `ADMIN_ACCESOS`, que alcanza todo el sistema | Usuario |
| 8 | El administrador de cada empresa registra a sus colaboradores, con su puesto y su sede | Usuario |
| 9 | El administrador de accesos da acceso a quienes usan el sistema y les asigna los roles que corresponden a su puesto y su sede | Usuario |

Los pasos 1 a 3 no los puede ejecutar nadie desde la aplicación —no hay con qué iniciar sesión todavía—. Esto no es un rodeo: es la única forma de resolver que el primer usuario no tiene creador.

**Los pasos 8 y 9 los hacen personas distintas, a propósito** (D-57). Quien registra a los colaboradores no les da acceso, y quien da acceso no registra colaboradores: así nadie puede inventar un colaborador y darle acceso. Por eso una misma cuenta nunca junta los permisos de las dos funciones, y en particular nunca tiene a la vez `ADMIN_EMPRESA` y `ADMIN_ACCESOS` (D-119). El superadministrador puede hacer ambas cosas. Es el único que otorga los roles reservados —entre ellos `SUPERADMIN`, `ADMIN_ACCESOS` y `ADMIN_EMPRESA`—, y el único que actúa sobre las cuentas que tienen alguno (§5.5, D-121).

Los catálogos, los roles y `SYSTEM` van en la migración. El primer superadministrador, en cambio, lo crea la aplicación al arrancar (D-34), y solo mientras no exista ningún superadministrador activo. Toma el correo y la contraseña provisional de las variables de entorno `IAM_BOOTSTRAP_ADMIN_EMAIL` e `IAM_BOOTSTRAP_ADMIN_PASSWORD`, así esa contraseña no queda escrita en el repositorio. La cuenta figura creada por `SYSTEM` y debe cambiar la contraseña en su primer ingreso.

**Es la única persona que nace sin perfil de colaborador**, porque todavía no existe ninguna empresa donde registrarla. Mientras no se vincule a su perfil (paso 6) puede configurar el sistema —empresas, sedes y catálogos— y registrar y modificar colaboradores, porque tiene que crear el suyo, pero no puede dar acceso a nadie, otorgar roles ni registrar salidas o regresos (D-89). Así, desde el primer acceso que se otorga, cada acción queda atribuida a una persona con nombre, documento y puesto. Vincularse a sí mismo es solo de ese paso: lo hace quien tiene `seguridad.dar_acceso` con alcance sistema mientras no tiene un colaborador activo, que en la práctica es solo el primer superadministrador, porque todo rol de alcance sistema exige un colaborador activo. Después ninguna cuenta se vincula a sí misma, tampoco a un colaborador de otra empresa, porque sería darse acceso a sí misma (D-70; `403 OWN_ACCOUNT_FORBIDDEN`).

**Casos del arranque.** Si falta alguna de las dos variables, la aplicación arranca igual, sin superadministrador, y lo advierte en su registro de eventos; en el perfil `dev` tienen valores por omisión, así que ahí siempre se crea. Si la contraseña provisional no tiene de 8 caracteres a 72 bytes en UTF-8 (§5.4), o si el correo indicado ya pertenece a otra cuenta, la aplicación no arranca hasta que se corrija. El rol de ese primer superadministrador figura otorgado por `SYSTEM`.

**Registro público, apagado por defecto** (D-32). Además del acceso que da un administrador, una persona puede registrarse desde la pantalla de inicio de sesión. Se enciende o se apaga con la variable de entorno `IAM_PUBLIC_SIGN_UP_ENABLED`, y viene apagado. Lo que hace:

- **Pide solo el correo y la contraseña.** `POST /api/v1/authentication/sign-up`, sin sesión, con `{email, password}`: el correo se guarda sin espacios y en minúsculas, y la contraseña sigue las reglas de §5.4. El formulario pide además la confirmación de la contraseña.
- **Crea solo la cuenta**, sin colaborador: no pide empresa, sede ni documento. Es una excepción a que toda cuenta pertenezca a un colaborador (D-38, §5.3).
- **Nace activa y sin roles.** `activated_at` en ese momento y `must_change_password` apagado, porque la persona eligió su contraseña. Registrarse no da acceso a nada: los roles se los asigna después el administrador de accesos o un superadministrador, con las reglas de §5.5 y §5.7, y un rol de empresa o de sede exige además un colaborador activo.
- **Figura creada por `SYSTEM`**, igual que cualquier otro proceso automático, para que `created_by` siga respondiendo quién la originó.
- **Responde `201`** con la cuenta. Un correo que ya tiene cuenta responde `409 USER_CONFLICT`, y con el registro apagado responde `403 ACCESS_DENIED`; un cuerpo inválido responde `400` antes de mirar si está encendido. No pasa por el freno del inicio de sesión.
- **La pantalla de inicio de sesión sabe si el registro está encendido** por `GET /api/v1/authentication/sign-up/status`, pública, que responde solo `{enabled}`: muestra el enlace «Crear cuenta», hacia `/iam/sign-up`, solo si lo está, y esa ruta no se abre si no lo está.

La consecuencia que hay que respetar al programar: con el registro encendido, cualquiera puede tener una sesión iniciada, y también puede haber sesiones sin ningún rol por otras razones, como la de alguien a quien se le retiraron todos. Por eso ninguna operación de negocio puede conformarse con que el usuario haya iniciado sesión: tiene que exigir un rol o un permiso.

### 5.3 `employees` — Colaboradores

Las personas que trabajan para la empresa, usen o no el sistema. Un mecánico del taller es colaborador y puede no tener cuenta; una asesora es colaboradora y sí la tiene.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa para la que trabaja | — |
| `branch_id` | BIGINT FK → `branches` | Sí | Sede donde trabaja | Vacío para quien no está asignado a una sede fija |
| `area_id` | BIGINT FK → `areas` | Sí | Área de su empresa que el colaborador dice que es la suya: Monitoreo, Habilitación (D-287) | Informativa: no da permisos —los da la asignación (§5.7)— ni decide dónde actúa uno ni la zona de sus fechas. La llave va al par `(id, company_id)` de `areas`, así que es siempre de la empresa del colaborador. Vacía para quien no tiene una |
| `first_name` | VARCHAR(100) | No | Nombres | — |
| `last_name_paternal` | VARCHAR(80) | No | Apellido paterno | Se guarda separado porque los documentos formales lo exigen así |
| `last_name_maternal` | VARCHAR(80) | Sí | Apellido materno | Opcional: un colaborador extranjero puede no tenerlo |
| `document_type_id` | BIGINT FK → `tax_id_types` | No | Tipo de documento de identidad | Usa el mismo catálogo de documentos, filtrado a los que aplican a personas |
| `document_number_ciphertext` | BYTEA | No | Número del documento, de hasta 20 caracteres, en mayúsculas y sin guiones, espacios ni puntos (D-86), guardado cifrado (D-261) | Es como se identifica a la persona en actas y contratos. Es un dato personal (D-93): la base guarda solo sus bytes cifrados, y la aplicación los descifra para quien puede verlo (D-105) |
| `document_number_digest` | BYTEA | No | Huella del número: un HMAC-SHA256 de 32 bytes de su forma normalizada (D-261) | Es lo que compara la base en lugar del número: no se repite en la empresa para el mismo tipo de documento, y la búsqueda encuentra el documento por su número completo |
| `position` | VARCHAR(80) | Sí | Puesto: asesor de ventas, mecánico, contador | Es informativo y distinto del rol que da permisos: dos personas con el mismo puesto pueden tener accesos distintos |
| `phone_ciphertext` | BYTEA | Sí | Teléfono, de hasta 30 caracteres, guardado cifrado (D-261) | Es un dato personal (D-93): la base guarda solo sus bytes cifrados |
| `photo_path` | TEXT | Sí | Foto del colaborador, opcional. Su ubicación tiene a lo sumo 500 caracteres, y la base rechaza una más larga | El archivo se guarda fuera de la base, igual que los documentos del vehículo; aquí queda su ubicación. Sirve para mostrarla junto a sus registros |
| `user_id` | BIGINT FK → `users` | Sí | La cuenta con que esta persona entra al sistema | Vacío para quien no usa el sistema, como un mecánico. **La referencia va en este sentido a propósito**: quien trabaja para dos empresas del grupo tiene dos filas de colaborador y una sola cuenta, y ambas pueden apuntar a ella |
| `hire_date` | DATE | No | Fecha de ingreso. No puede ser posterior a hoy (D-88) | — |
| `termination_date` | DATE | Sí | Fecha de salida. Vacío = sigue trabajando | Un colaborador que se va no se borra: sus ventas y sus registros siguen siendo suyos |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y modificación | — |
| `created_by` | BIGINT FK → `users` | No | Quién registró al colaborador | Primera pregunta de una revisión: quién dio de alta a esta persona |

La tabla conserva además `document_number` (VARCHAR(20)) y `phone` (VARCHAR(30)), que la base obliga a dejar vacías (`employees_personal_data_in_clear_text_empty_ck`): el número y el teléfono solo se guardan cifrados.

**Relaciones.** Apunta a `companies`, `branches`, `areas` (D-287), `tax_id_types` y `users` (dos veces: su cuenta y quién lo registró). Le apuntan las instalaciones de equipamiento (`vehicle_equipments`, dos veces: quién instaló y quién retiró), la persona de atención de una plantilla de orden de compra (`purchase_order_templates.attention_employee_id`), los vínculos que decide el superadministrador (`employee_account_link_events`, §5.4) y sus períodos anteriores (`employee_tenure_periods`, más abajo).

**Restricciones y acceso.** `public_id` único. `employees_company_document_digest_uq`: el documento no se repite en la empresa para el mismo tipo. `employees_company_user_uq`: una cuenta, a lo sumo un colaborador por empresa. `employees_id_company_uq`, la llave compuesta a la que apuntan sus períodos y los vínculos. `employees_branch_same_company_fk` y `employees_area_same_company_fk`: la sede y el área son de su empresa. `CHECK` de nombres y apellido paterno no vacíos, huella de 32 bytes, ubicación de la foto de hasta 500 caracteres y salida no anterior al ingreso (`employees_termination_not_before_hire_ck`). Índice por `user_id`. Row Level Security forzada por `company_id` para leer, insertar y modificar (§2.5); la cuenta de la aplicación tiene `SELECT`, `INSERT` y `UPDATE`, sin `DELETE`. Se versiona en `data_versions` (§2.7).

**Ejemplo**

| id | company_id | nombres | apellidos | puesto | ingreso | salida |
|---|---|---|---|---|---|---|
| 1 | 1 | Tere | Ramírez Quispe | Contabilidad | 02/01/2024 | — |
| 2 | 1 | Alejandro | Vargas Ríos | Operaciones | 15/03/2025 | — |
| 3 | 1 | Luis | Chávez | Mecánico | 01/06/2025 | — |

El tercero no tiene cuenta en el sistema y existe igual.

**Reglas de negocio**

- El documento de identidad no se repite dentro de la misma empresa para el mismo tipo (`409 EMPLOYEE_DOCUMENT_NUMBER_CONFLICT`). Se normaliza antes de guardarlo y compararlo: sin espacios, guiones, puntos ni otros separadores, y en mayúsculas; un número hecho solo de separadores responde `400`. Un tipo que no aplica a personas responde `422 BUSINESS_RULE_VIOLATION`, y un dígito verificador equivocado, `422 EMPLOYEE_DOCUMENT_NUMBER_CHECK_DIGIT_INVALID`. Normalizado, el número tiene solo letras y dígitos, porque la persona lo escribe al activar su cuenta; otro carácter responde `422 EMPLOYEE_DOCUMENT_NUMBER_CHARACTERS_INVALID`, y un documento guardado que no cambia no se vuelve a revisar (DP-63).
- **El documento y el teléfono se guardan cifrados** (D-261), con AES-256-GCM, y del número también su huella, un HMAC-SHA256, que es lo que compara la base; las dos claves se derivan de `ORGANIZATION_PERSONAL_DATA_KEY`, que la base nunca ve. Sin esa variable la aplicación no arranca, salvo en `dev`. Perderla o cambiarla deja ilegible todo lo cifrado con ella: se guarda donde pueda restaurarse, y no se rota reemplazándola. La búsqueda de Colaboradores encuentra el documento solo por su número completo, con o sin separadores, también para quien no ve los datos personales, aunque la respuesta no se lo muestre (D-105, D-271), y la lista no se ordena por documento.
- Un colaborador no se borra: se registra su fecha de salida. Sus ventas, sus registros y los roles que otorgó siguen siendo explicables.
- El puesto es un texto informativo y **no da permisos**. Los permisos vienen del rol asignado en §5.7.
- **El área también es informativa** (D-287): dice a qué área de su empresa pertenece la persona, y nada más; los permisos, y el área que los limita, vienen de sus asignaciones (§5.7). Es de la empresa del colaborador —la base lo exige con `employees_area_same_company_fk`, y el servicio responde `422 AREA_OTHER_COMPANY`—; un área nueva para el colaborador tiene que estar activa (`422 AREA_INACTIVE`), y la que ya tiene se conserva aunque se haya desactivado (D-84). No decide dónde actúa un permiso ni la zona de sus fechas, y el regreso no la mira, aunque sí mira la sede: es una excepción a D-84 y D-94, porque el área es informativa. No es un dato personal: viaja con la fila mínima, y la exportación la nombra por su código y su nombre, porque dos áreas pueden llamarse igual. Corregir al colaborador vuelve a mandar su área, como su sede: sin ella, queda sin área.
- La misma persona trabajando para dos empresas del grupo son dos colaboradores, uno por empresa, con una sola cuenta de acceso.
- Una cuenta se vincula a lo sumo a un colaborador por empresa.
- **Toda cuenta pertenece a un colaborador** (D-38). Las cuentas no se crean solas: quien tiene `seguridad.dar_acceso` con alcance sistema —el administrador de accesos o un superadministrador (D-122)— **da acceso** a un colaborador ya registrado (`POST /api/v1/access-grants`), y la cuenta queda vinculada a él en la misma operación. Si la persona ya tiene cuenta porque trabaja para otra empresa del grupo, dar acceso vincula el nuevo colaborador a esa misma cuenta en vez de crear otra. Un colaborador puede existir sin cuenta y recibir acceso cuando lo necesite. Las únicas cuentas sin colaborador son `SYSTEM`, que no es una persona, el primer superadministrador hasta que se vincula (§5.2), la que quedó sin ninguno al desvincularla, hasta que un superadministrador la vincula de nuevo (más abajo), y las del registro público, que no crea colaborador (§5.2).
- **Dar acceso crea la cuenta o la vincula, y nada más** (D-58, D-255). Una cuenta nueva nace pendiente de activación, con una contraseña que nadie conoce, y la persona la activa con un código de seis dígitos que le llega al correo y el número de su documento de identidad, eligiendo ahí su contraseña: nadie más la conoce, tampoco quien dio el acceso (§5.4, D-258). Vincular una cuenta que ya existía nunca cambia sus roles ni su contraseña: la persona sigue entrando con la suya y conserva los roles que tiene en otras empresas; los de esta empresa se asignan después (§5.7). El administrador de accesos vincula cuentas de cualquier empresa del grupo, salvo una protegida, la que tiene un rol reservado vigente: esa solo la vincula un superadministrador (§5.5, D-121). `SYSTEM` no se vincula a nadie. La única cuenta que se vincula a sí misma es la del primer superadministrador, y solo mientras no tiene un colaborador activo (§5.2, paso 6; D-70). Si los correos del entorno no llegan a nadie (§5.4), dar acceso con un correo sin cuenta responde `503 EMAIL_DELIVERY_UNAVAILABLE` y no crea nada. Si la cuenta estaba cerrada por una salida o por una desvinculación, vincularla cierra el bloqueo `baja`, porque vuelve a tener un colaborador activo (§5.4).
- **Vincular una cuenta que ya existe exige que sea la misma persona** (D-82). Dar acceso vincula el colaborador a una cuenta existente cuando esa cuenta ya pertenece a un colaborador de otra empresa del grupo con la misma sigla de documento y el mismo número. Se compara la sigla del tipo, no el tipo: los tipos de documento son de cada país y cada empresa es de un país (D-5), así que el colaborador de la otra empresa tiene siempre un tipo de otro país. Un pasaporte con la sigla `PAS` en las dos empresas y el mismo número es el mismo documento, aunque cada país tenga su propio tipo. Si no coinciden, solo un superadministrador vincula la cuenta, con `seguridad.confirmar_vinculo`, que tiene solo él (D-117): antes ve el nombre, el documento y la empresa del colaborador que ya la tiene, y confirma que es la misma persona. Lo mismo vale para una cuenta que existe y no pertenece a ningún colaborador, como la que dejó un vínculo equivocado al desvincularse: la vincula solo un superadministrador, que ve que no tiene titulares y confirma. La confirmación vale para los titulares que vio: si cambiaron antes de confirmar —alguno cambió sus datos, apareció o se fue—, la cuenta no se vincula, y la pantalla muestra los de ahora y pide confirmar de nuevo. La confirmación queda registrada en `employee_account_link_events` (§5.4): quién la dio, cuándo y los titulares que confirmó, ninguno si la cuenta no tenía. A cualquier otro se le rechaza. Así un correo mal escrito que resulta ser el de otra persona no le da a esa persona acceso en esta empresa, ni los roles que se otorguen al colaborador, ni le reabre una cuenta cerrada por su salida. La única excepción es la del primer superadministrador, que se vincula a sí mismo: su cuenta no tiene todavía un colaborador con el cual comparar, así que no hay nada que confirmar (§5.2, paso 6). Un vínculo equivocado lo corrige solo un superadministrador, desvinculando la cuenta: la desvinculación funciona como una salida (más abajo).
- **Para tener un rol en una empresa o una sede**, la cuenta debe estar vinculada a un colaborador activo —sin fecha de salida— de esa empresa. Un rol de alcance sistema exige un colaborador activo en alguna empresa.
- **Cuando un colaborador sale**, se registra su fecha de salida, que no puede ser posterior a hoy (D-60). La salida se registra cuando ocurre, no por adelantado, porque retirar los roles antes de tiempo dejaría sin acceso a alguien que todavía trabaja. Hoy se calcula como fija §2.6: en la zona de la sede del colaborador; sin sede, en la del país de su empresa, y en la de Lima si el país no tiene una. En la misma operación se retiran los roles de su cuenta en esa empresa, con motivo `baja_colaborador` (§5.7). Quien trabaja para dos empresas y deja una conserva su cuenta y sus roles en la otra.
- **Si a la cuenta no le queda ningún colaborador activo, la salida la cierra** desde el momento en que se registra, aunque la fecha de salida sea anterior, porque un bloqueo no se registra en el pasado (§5.4). La cuenta se bloquea con motivo `baja`, salvo que ya tenga una `baja` en curso. Se retiran sus demás roles con motivo `baja_cuenta` (§5.9) y se cierran sus sesiones. Si la persona estaba de vacaciones o de licencia, ese bloqueo termina en ese momento, y los bloqueos programados de la línea laboral se cancelan. Un bloqueo por `seguridad`, en curso o programado, no se toca: corre en su propia línea de tiempo (§5.4).
- **La salida siempre quita el acceso** (D-60), también el de una cuenta protegida (§5.5): quien se fue no conserva el acceso mientras alguien con más permisos se entera. Una salida equivocada se corrige con un regreso. El único freno es la protección del último superadministrador (§5.9).
- **Desvincular una cuenta funciona como una salida** (D-82). Lo hace solo un superadministrador, con `seguridad.desvincular_cuentas` (D-117, D-122), para corregir un vínculo equivocado, y la operación queda registrada en `employee_account_link_events` (§5.4). Como en las demás operaciones sobre una cuenta, quien desvincula tiene que estar vinculado a un colaborador activo (`403 ACTOR_EMPLOYEE_REQUIRED`) y no desvincula su propia cuenta (`403 OWN_ACCOUNT_FORBIDDEN`). El colaborador sigue registrado, ahora sin cuenta, y la cuenta pierde sus roles en esa empresa, retirados con motivo `retiro`: el colaborador no salió, alguien corrigió un error. Si el colaborador desvinculado estaba activo y a la cuenta no le queda ningún otro, se cierra como en una salida (reglas anteriores): `baja`, `baja_cuenta` para sus demás roles y sesiones cerradas, con el mismo freno de la protección del último superadministrador (`422 LAST_ACTIVE_SUPERADMIN`).
- **Registran colaboradores** quienes tienen `seguridad.registrar_colaboradores` y **los modifican** quienes tienen `seguridad.modificar_colaboradores`; registran sus salidas y regresos quienes tienen `seguridad.registrar_salidas_y_regresos`, cada uno donde su asignación actúa (D-117, D-122, D-130): un rol de empresa, en toda la empresa; uno de sede, en su sede. Un colaborador sin sede exige actuar en toda la empresa, y cambiarlo de sede, en la de origen y en la de destino. Modificarlo exige además `configuracion.ver_datos_personales_colaboradores` en la empresa, porque `PUT /api/v1/employees/{id}` reemplaza también el documento, el teléfono y la foto (`403 ACCESS_DENIED` sin él). La semilla da esos permisos al superadministrador y al administrador de la empresa (D-57, D-130). El administrador de accesos no los tiene: quien da acceso no puede también crear al colaborador que lo recibe, y los pares de D-119 impiden que una cuenta junte las dos funciones. Nadie registra su propia salida ni su propio regreso (D-70; `403 OWN_ACCOUNT_FORBIDDEN`). Registrar y modificar colaboradores no exige que quien lo hace esté vinculado a uno, así el superadministrador sin vincular crea el suyo; las salidas y los regresos sí lo exigen (D-89, D-122; `403 ACTOR_EMPLOYEE_REQUIRED`).
- **Leen los colaboradores de una empresa** quienes tienen el permiso (D-93, D-105): la fila sin sus datos personales —nombre, tipo de documento, puesto, sede, área, fechas de ingreso y salida, si está activo y si tiene cuenta, con las acciones que se le ofrecen (`allowedActions`)— cualquier rol con `configuracion.ver_colaboradores`, para elegir quién instaló un equipo o nombrar a quien registró algo; el número del documento, el teléfono, la foto y la exportación, solo con `configuracion.ver_datos_personales_colaboradores`, que la matriz da al superadministrador, al administrador de accesos y al administrador de la empresa. Un rol de empresa o de sede que no la administra no ve esos datos personales: quien atiende un local no necesita la planilla de toda la empresa. El campo que no se puede ver no viaja (§2.5).
- **La fecha de ingreso no puede ser posterior a hoy** (D-88), al registrar al colaborador y al modificarlo, como la salida y el regreso. Hoy se calcula como fija §2.6: en la zona de la sede que tendrá el colaborador; sin sede, en la del país de su empresa, y en la de Lima si el país no tiene una. En un colaborador que ya salió, el ingreso tampoco puede quedar después de su salida (`422 EMPLOYEE_TERMINATION_BEFORE_HIRE`). Un colaborador con ingreso futuro podría recibir acceso y roles antes de empezar a trabajar, y no se le podría registrar la salida hasta corregir su ingreso.
- **Un colaborador se registra en una empresa activa y, si tiene sede, en una sede activa** (D-84). El que ya está registrado sigue siendo válido y se sigue modificando aunque su empresa o su sede se hayan desactivado, mientras no cambie de sede; si cambia, la nueva tiene que estar activa.
- **Cuando un colaborador regresa**, se registra su nueva fecha de ingreso, que no puede ser anterior a la de salida ni posterior a hoy, calculado igual que para la salida. El período que termina —su ingreso y su salida de antes— queda en `employee_tenure_periods`, en la misma operación (más abajo, D-241). Si su cuenta estaba cerrada por la salida, en la misma operación se cierra el bloqueo `baja`, y la persona vuelve a entrar con la misma cuenta y su historial completo. Un bloqueo por `seguridad` en curso sigue hasta que alguien lo levante. Los roles no vuelven solos: se asignan de nuevo (§5.9). Regresar es volver a colgarse de la empresa (D-94): un colaborador regresa solo a una empresa activa y, si tiene sede, a una sede activa, porque el regreso le devuelve la cuenta a la persona.
- **Los períodos no se cruzan** (D-241). Al corregir al colaborador (`PUT /api/v1/employees/{id}`), su fecha de ingreso no puede quedar antes de la salida del último período que cerró: se rechaza con `422 EMPLOYEE_HIRE_DATE_BEFORE_PREVIOUS_TERMINATION`, en el campo `hireDate`. El mismo día se acepta, como en el regreso. La regla la impone el servicio (`EmployeeAffiliationPolicy.validateHireDateCorrection`), con el colaborador bloqueado, el mismo candado que toma el regreso antes de guardar su período.

#### `employee_tenure_periods` — Los períodos anteriores de un colaborador

Cada vez que un colaborador regresa a la misma empresa, el período que cerró con su última salida queda aquí (D-241). El período vigente sigue en `employees` —`hire_date` y `termination_date`—, y el regreso reemplaza esas fechas: sin esta tabla, cada regreso borraría el período anterior. Por eso guarda el período en las mismas dos fechas que `employees`, y no en un rango `period` como pide §2.1: es la copia de esas columnas, y un período guardado está siempre cerrado. Es de `organization`, como el colaborador.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `employee_id` | BIGINT FK → `employees` | No | El colaborador que regresó | — |
| `company_id` | BIGINT FK → `companies` | No | La empresa del colaborador. Junto con `employee_id` forma la llave hacia `employees (id, company_id)` | La fila no puede nombrar a un colaborador de otra empresa, y la base la separa por empresa (§2.5) |
| `hire_date` | DATE | No | El ingreso del período que cerró | — |
| `termination_date` | DATE | No | La salida que lo cerró. No es anterior al ingreso | Un período de esta tabla siempre terminó: el abierto está en `employees` |
| `created_at` | TIMESTAMPTZ | No | Cuándo se registró el regreso que guardó el período | — |
| `created_by` | BIGINT FK → `users` | No | Quién registró ese regreso | — |

**Relaciones.** Apunta a `employees` y a `companies`, por la llave compuesta, y a `users`. No le apunta nadie.

**Restricciones.** `public_id` único (§2.2). `employee_tenure_periods_employee_company_fk`, hacia `employees (id, company_id)`. `employee_tenure_periods_termination_not_before_hire_ck`, la misma regla que `employees`. Índices por (`employee_id`, `hire_date` descendente), para leer los períodos de un colaborador del más nuevo al más viejo, y por `company_id`.

**Ejemplo**

| colaborador | ingreso | salida | registrado |
|---|---|---|---|
| María Torres | 01/02/2025 | 31/12/2025 | 15/03/2026 |

María salió el 31/12/2025 y regresó el 15/03/2026. Su período anterior queda aquí, y `employees` dice el vigente: ingreso 15/03/2026, sin salida.

**Reglas de negocio**

- **Se escribe en el regreso, en la misma transacción.** Al registrar el regreso (§5.3), antes de reemplazar las fechas del colaborador, se inserta el período que se cierra. Si el regreso no se guarda, el período tampoco.
- **La salida no es anterior al ingreso.** Lo impide un `CHECK`, como en `employees`.
- **Solo se inserta.** Row Level Security forzada por `company_id`, con políticas para leer e insertar (§2.5). La cuenta de la aplicación no tiene `UPDATE` ni `DELETE`: un período cerrado no se corrige ni se borra.
- **Se versiona en `data_versions`** (§2.7), con sus 64 casillas y sus dos disparadores.
- **Se lee con el colaborador.** `GET /api/v1/employees/{id}/tenure-periods`, con el permiso y el alcance con que se lee su fecha de ingreso: `configuracion.ver_colaboradores`, donde quien pregunta lo lee (D-105). Las fechas de ingreso y de salida están en la fila mínima del colaborador, la que se lee sin sus datos personales. Responde una lista plana de períodos, cada uno con `hireDate` y `terminationDate`: primero el de `employees`, con `terminationDate` vacío si sigue vigente, y después los de esta tabla, del ingreso más nuevo al más viejo. Un colaborador fuera del alcance responde `404 EMPLOYEE_NOT_FOUND`. En la pantalla es el panel «Historial de ingresos» de la ficha del colaborador, de solo lectura.
- **Los períodos no se cruzan.** Corregir el ingreso del colaborador no lo deja antes de la salida del último período de esta tabla (§5.3).
- **El motivo de la salida no se guarda**, ni aquí ni en `employees`.

### 5.4 `users` — Cuentas de acceso

Solo lo necesario para entrar. Quién es la persona vive en `employees`: toda cuenta pertenece a un colaborador, salvo `SYSTEM`, el primer superadministrador hasta que se vincula, la que quedó sin ninguno al desvincularla y las del registro público (§5.2, §5.3).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `email` | VARCHAR(255) UNIQUE | No | El correo con que entra. No se repite. Se guarda sin espacios y en minúsculas | Una cuenta por persona, no por empresa: quien trabaja para dos empresas del grupo entra una sola vez y su historial queda completo en un solo lugar |
| `password_hash` | VARCHAR(255) | No | La contraseña guardada de forma cifrada e ilegible | Nunca se guarda tal como se escribió. Ni siquiera quien administra el sistema puede verla |
| `must_change_password` | BOOLEAN | No | Obliga a cambiar la contraseña la próxima vez que entra | El primer superadministrador nace con una clave provisional (D-34): sin esta marca, esa clave se queda para siempre. La cuenta que se crea al dar acceso nace con la marca encendida y una contraseña que nadie conoce, y la apaga al activarse (`activated_at`, D-255). Restablecer la contraseña no entrega una provisional, envía un enlace (D-243): cuando lo envía un administrador, la marca queda encendida hasta que la persona elige su contraseña con el enlace |
| `password_updated_at` | TIMESTAMPTZ | Sí | Cuándo cambió la contraseña por última vez: al cambiarla, al usar un enlace, al activar la cuenta, y también cuando un administrador envía el enlace y la contraseña anterior deja de valer | Permite detectar claves antiguas. Ninguna regla exige cambiarla cada cierto tiempo |
| `password_reset_issued_at` | TIMESTAMPTZ | Sí | Cuándo recibió la cuenta su último enlace para restablecer la contraseña, lo haya pedido la persona o enviado un administrador. Vacío = nunca recibió uno. La agrega `V2__record_the_last_password_reset_link_of_an_account.sql` | La espera de 5 minutos entre enlaces pedidos se cuenta desde aquí: usar el enlace borra su fila, pero no este momento |
| `last_login_at` | TIMESTAMPTZ | Sí | Última vez que entró | Con esto se detectan cuentas abandonadas, que son la puerta de entrada más común a un sistema |
| `activated_at` | TIMESTAMPTZ | Sí | Desde cuándo la cuenta está activa: la persona eligió su contraseña con el código que le llegó al correo y el número de su documento de identidad (D-255, D-258); un enlace para restablecer la contraseña no activa una cuenta. Vacío = pendiente de activación. No es anterior a `created_at` (`users_activated_at_ck`) | Dice qué cuentas creadas al dar acceso todavía no usó nadie, y que la persona probó tener el buzón. El primer superadministrador y el registro público nacen activos. `GET /api/v1/users` lo devuelve en `activatedAt`, y Usuarios muestra «Pendiente de activar» |
| `created_at` | TIMESTAMPTZ | No | Cuándo se creó la cuenta | — |
| `created_by` | BIGINT FK → `users` | Sí | Quién la creó: quien dio el acceso, o `SYSTEM` para el primer superadministrador y el registro público. Vacío solo en `SYSTEM` | Primera pregunta de toda revisión de seguridad: quién le dio acceso a quién |
| `updated_at` | TIMESTAMPTZ | No | Última modificación | — |

**Relaciones.** Apunta a sí misma (`created_by`). Le apuntan `employees`, `user_roles`, `role_permissions`, `user_access_suspensions`, `employee_account_link_events`, `password_reset_tokens`, `account_activation_codes`, y prácticamente todas las tablas a través de `created_by`, `updated_by` y campos equivalentes.

**Restricciones y acceso.** `public_id` y `email` únicos. `users_email_normalized`: el correo se guarda sin espacios en los extremos y en minúsculas. `users_activated_at_ck`. Sin `company_id` ni Row Level Security: una cuenta no es de una empresa. La cuenta de la aplicación tiene `SELECT`, `INSERT` y `UPDATE`, sin `DELETE`. Se versiona en `data_versions` (§2.7).

**Ejemplo**

| id | email | must_change_password |
|---|---|---|
| 1 | system@millennium.ky | No |
| 2 | tere@millennium.ky | No |
| 3 | alejandro@millennium.ky | Sí |

La primera no corresponde a ninguna persona: existe para figurar como autor de los procesos automáticos (§5.9). Luis, el mecánico, no aparece aquí porque no usa el sistema.

**Quién es la persona detrás de una cuenta** se responde desde `employees`, que es quien guarda la referencia. Así alguien empleado por dos empresas del grupo tiene dos filas de colaborador —una por empresa, como exige la regla— y ambas apuntan a la misma cuenta. En las cuentas sin colaborador, la pantalla muestra el correo.

**Reglas de negocio**

El usuario **nunca se borra**: su nombre está en las facturas, habilitaciones y cambios de estado que registró. Borrarlo dejaría todo ese historial sin autor.

**Contraseñas.** Tienen de 8 caracteres a 72 bytes en UTF-8, sin reglas de composición (D-145). 72 bytes es el máximo que procesa el cifrado que se usa (BCrypt), que cuenta bytes y no caracteres: una letra con tilde o la ñ ocupa dos. La pantalla lo dice en caracteres: «De 8 a 72 caracteres; las letras con tilde y la ñ cuentan doble.». La nueva tiene que ser distinta de la actual. Al iniciar sesión, un correo que no existe y una contraseña equivocada reciben la misma respuesta, para no revelar qué cuentas existen. Una cuenta bloqueada se entera de que lo está solo después de que su contraseña coincidió, así la respuesta no le revela nada a quien no la conoce. Los intentos fallidos del inicio de sesión y del cambio de contraseña los frena `sign_in_throttles` (más abajo, D-144).

**Mientras la contraseña es provisional**, la cuenta solo puede consultar quién es y cambiar su contraseña. Sus roles no valen hasta que la cambie. Tampoco recibe un rol reservado —uno que incluye un permiso privilegiado, como `SUPERADMIN`, `ADMIN_ACCESOS` o `ADMIN_EMPRESA`— hasta que la cambie (§5.7, D-72, D-121): quien le entregó la clave provisional la conoce, y no debe poder terminar con una cuenta privilegiada en sus manos. Una cuenta que espera su activación cuenta igual —tiene `must_change_password` encendido—, aunque no puede entrar: nadie conoce su contraseña, y todo intento es una contraseña equivocada.

**Restablecer la contraseña con un enlace** (D-63, D-243). Nadie conoce la contraseña de otra persona: el sistema le envía a su correo un enlace de un solo uso (`password_reset_tokens`, más abajo) y ella elige la nueva. El correo lo envía `notifications` (§2.7, D-242): `iam` escribe el pedido en la misma transacción, y un proceso lo despacha después. Hay dos caminos para pedir el enlace:

- **La persona lo pide** desde la pantalla de inicio de sesión, con «¿Olvidó su contraseña?», que abre `/iam/forgot-password`, y `POST /api/v1/authentication/password-reset-requests` con su correo. Responde siempre `202`, exista o no la cuenta, para no revelar cuáles existen; solo un correo mal escrito responde `400`. Cada pedido corre los mismos pasos, sea cual sea el correo: se cuenta en el freno, se generan un token y un código de activación y se lee la cuenta bajo su candado. Pasa por el freno del navegador, con sus propios contadores (`sign_in_throttles`, `kind` `recuperacion`, más abajo), y por una espera de 5 minutos por cuenta, desde el último enlace que recibió (`users.password_reset_issued_at`), que no se pierde al usarlo. Un pedido frenado también responde `202`. Solo emite a una cuenta sin bloqueo vigente que no sea `SYSTEM`. El enlace vence a los 30 minutos. Una cuenta que espera su activación nunca recibe un enlace (D-258): recibe en su lugar un código nuevo para activarla, con el correo de la activación, que vence a los 30 minutos y respeta la espera entre códigos, la haya enviado quien la haya enviado; la respuesta y el trabajo son los mismos, y el pedido cuenta en los contadores de `recuperacion`, no en los de `activacion`.
- **Un administrador lo envía**: quien tiene `seguridad.restablecer_contrasenas` con alcance sistema —un superadministrador o el administrador de accesos (D-122)—, con `POST /api/v1/users/{id}/password-reset`. No muestra una contraseña provisional: la contraseña anterior deja de valer —la reemplaza el BCrypt de un secreto al azar de 256 bits que nadie conserva—, se cierran todas las sesiones de esa cuenta (§5.12) y se envía el enlace, que vence a las 24 horas. `must_change_password` queda encendido hasta que la persona use el enlace: mientras tanto la cuenta no tiene una contraseña propia, y un rol reservado no llega a ella (D-121). Responde `202` con el correo enmascarado —`{"sentTo": "j***@millennium.ky"}`, su primera letra, tres asteriscos y su dominio—, para que quien lo envió sepa adónde llegó. Las guardas son las de siempre, en este orden: la de `SYSTEM` no se restablece, porque esa cuenta no inicia sesión (`422 BUSINESS_RULE_VIOLATION`); el permiso solo cuenta con alcance sistema, así que ningún rol de una empresa restablece contraseñas (D-57, D-122; `403 ACCESS_DENIED`); nadie lo hace con su propia cuenta, para eso está el cambio de contraseña (`403 OWN_ACCOUNT_FORBIDDEN`); quien lo hace está vinculado a un colaborador activo (`403 ACTOR_EMPLOYEE_REQUIRED`), y quien no es superadministrador no lo hace con una cuenta protegida (§5.5, D-121; `403 ACCOUNT_MANAGED_BY_SUPERADMIN`). Los bloqueos de la cuenta no se miran: a una cuenta bloqueada también se le quita la contraseña y se le envía el enlace, que no sirve mientras el bloqueo siga vigente. Una cuenta que espera su activación no tiene contraseña que restablecer (D-258): responde `422 USER_PENDING_ACTIVATION` sin cambiar nada, y lo que corresponde es reenviarle el código; y si los correos del entorno no llegan a nadie responde `503 EMAIL_DELIVERY_UNAVAILABLE`, y la contraseña sigue valiendo.

**Usar el enlace.** El enlace es `<URL pública>/iam/reset-password#<token>`, con la URL pública en `APP_PUBLIC_URL`: el token va en el fragmento, que el navegador no envía al servidor ni en el `Referer`. Las pantallas de acceso viven bajo `/iam`. La pantalla `/iam/reset-password` se abre con sesión o sin ella, lee el token, lo quita de la dirección (`history.replaceState`) y lo envía con `POST /api/v1/authentication/password-resets`, con `token` y `newPassword`; además, Cloudflare la sirve con `Referrer-Policy: no-referrer`. La contraseña nueva sigue las reglas de longitud (D-145), o responde `400 VALIDATION_ERROR` en `newPassword`, y es distinta de la actual, o responde `422 BUSINESS_RULE_VIOLATION`. Se usa en dos transacciones cortas, como el cambio de contraseña, para no tener un candado mientras corre BCrypt: la primera lee el enlace y su cuenta; fuera de toda transacción se compara y se cifra la contraseña nueva, con el tope de comparaciones a la vez (`503 SIGN_IN_BUSY`); la segunda vuelve a leer el enlace y la cuenta bajo su candado, fija la contraseña, borra todos los enlaces de la cuenta y cierra sus sesiones. Un enlace que no existe, venció, se usó o fue reemplazado, o cuya cuenta quedó bloqueada o cambió su contraseña entre los dos pasos, responde siempre `422 PASSWORD_RESET_LINK_INVALID`, sin decir cuál. Un enlace nunca toca una cuenta que espera su activación: responde `422 PASSWORD_RESET_LINK_INVALID`, y fijar una contraseña no activa ninguna cuenta (D-258). Solo la activan su código y el documento de identidad de la persona, porque el enlace prueba el buzón y no a la persona. Usar el enlace no toca el contador del inicio de sesión de la cuenta (`sign_in_throttles`): si estaba en espera, la persona espera a que termine para entrar con su contraseña nueva.

**Activar la cuenta con un código** (D-58, D-255, D-258). Nadie conoce la contraseña de la persona, tampoco quien le dio acceso. Funciona solo donde el entorno envía correos de verdad (§2.7): con SendGrid o un relay SMTP los correos llegan; con el proveedor `capturing` (`NOTIFICATIONS_EMAIL_PROVIDER`) bajo el perfil `prod` no llegan a nadie, y las operaciones que dependen de un correo —dar acceso con un correo nuevo, corregir el correo de una cuenta pendiente, reenviarle el código y el enlace que envía un administrador— responden `503 EMAIL_DELIVERY_UNAVAILABLE` sin cambiar nada:

- **Dar acceso a un correo sin cuenta** (`POST /api/v1/access-grants`, §5.3) crea la cuenta pendiente de activación —`activated_at` vacío, `must_change_password` encendido y, como contraseña, el BCrypt de un secreto al azar que nadie conserva—, la vincula al colaborador y, en la misma transacción, emite su código (`account_activation_codes`, más abajo, con quien dio el acceso en `requested_by`) y le pide el correo a `notifications` (§2.7): tipo `iam.account-activation`, plantilla `account-activation`, el código como parámetro sensible y un enlace a `<URL pública>/iam/activate-account#<correo>`, que solo llena el correo en la pantalla: el código nunca viaja en un enlace. Responde `201` con `activationSentTo`, la dirección completa (`alejandro@millennium.ky`), para que quien la escribió vea un error de tipeo (D-258). El código vence a las 24 horas (`IAM_ACCOUNT_ACTIVATION_ADMINISTRATOR_VALIDITY`), y su correo, con él. Vincular una cuenta que ya existe no envía nada, y `activationSentTo` es nulo. La respuesta dice también, en `mustChangePassword`, si la cuenta todavía no eligió su propia contraseña —una pendiente de activación, también la que ya existía, o una con contraseña provisional—, para que la pantalla no le ofrezca un rol reservado que el servidor rechazaría (§5.5). Si los correos del entorno no llegan a nadie (§2.7), dar acceso con un correo nuevo responde `503 EMAIL_DELIVERY_UNAVAILABLE` y no crea nada: una cuenta que nadie puede activar no nace.
- **Activarla.** La persona abre «Activar cuenta» (`/iam/activate-account`) desde el botón del correo —que la abre con el correo en el fragmento, y la pantalla lo quita de la dirección en cuanto lo lee— o desde «Activar mi cuenta», en Inicio de sesión; Cloudflare la sirve con `Referrer-Policy: no-referrer`. Escribe su correo, el código, el número de su documento de identidad y su contraseña, con su confirmación, y la pantalla envía `POST /api/v1/authentication/account-activations` con `{email, code, documentNumber, newPassword}`. El documento se compara, solo con el código correcto, con el de los colaboradores vinculados a la cuenta, los dos lados normalizados como los guarda `organization` (`TextIdentifier`: sin espacios, guiones ni puntos y en mayúsculas), leídos por su fachada con el alcance `SYSTEM`, porque la activación no tiene sesión: un correo mal escrito que llega a un extraño no alcanza para tomar la cuenta. Un documento vacío, hecho solo de separadores o de más de 20 caracteres una vez normalizado responde `400 VALIDATION_ERROR` en `documentNumber`. Primero se revisa la contraseña, que sigue las reglas de longitud (D-145) o responde `400 VALIDATION_ERROR` en `newPassword`; un código que no son seis dígitos se rechaza sin buscar nada; después el intento cuenta en el freno (`sign_in_throttles`, `kind` `activacion`, más abajo), que en espera responde `429 SIGN_IN_THROTTLED`. Se activa en dos transacciones cortas, como el uso de un enlace: la primera bloquea la cuenta y su código y compara el código con su HMAC en tiempo constante —y el documento—, y un código o un documento equivocado suma un fallo en el código, que esa transacción confirma; fuera de toda transacción se cifra la contraseña, con el tope de comparaciones a la vez (`503 SIGN_IN_BUSY`); la segunda vuelve a bloquear la cuenta y su código, revisa que el código siga sirviendo y sea el mismo y que la cuenta siga esperando, la activa con esa contraseña —`activated_at` y `password_updated_at` en ese momento, `must_change_password` apagado—, borra su código y cierra sus sesiones (§5.12). Responde `204` y **no inicia sesión**: la pantalla abre Inicio de sesión, que dice «Su cuenta está activa. Inicie sesión con su contraseña nueva.».
- **Un solo rechazo para el código.** Un código equivocado, vencido, agotado o reemplazado, el código correcto con otro documento, un correo sin cuenta, una cuenta ya activa, la cuenta `SYSTEM` o una cuenta con un bloqueo vigente responden igual, `422 ACCOUNT_ACTIVATION_CODE_INVALID` —«El código no activa la cuenta: revíselo o pida uno nuevo»—, sin decir cuál.
- **Pedir otro código.** «Reenviar código», en la misma pantalla, envía `POST /api/v1/authentication/account-activation-requests` con `{email}`, que responde siempre `202`, exista o no la cuenta y la frene o no el freno, y hace los mismos pasos en todos los casos, como el pedido de un enlace: cuenta el pedido, genera un código y lee la cuenta bajo su candado. Solo emite a una cuenta que existe, no es `SYSTEM`, espera su activación y no tiene un bloqueo vigente, y no si recibió otro código hace menos de 5 minutos (`IAM_ACCOUNT_ACTIVATION_REQUEST_WAIT`). El código nuevo borra el anterior. Vence a los 30 minutos (`IAM_ACCOUNT_ACTIVATION_SELF_SERVICE_VALIDITY`), como el enlace que pide la persona, y la persona lo recibe también si pide un enlace para restablecer la contraseña mientras su cuenta espera su activación (más arriba).
- **Corregir el correo** (D-258). Quien tiene `seguridad.dar_acceso` con alcance sistema corrige, con `PUT /api/v1/users/{id}/email` y `{email}`, el correo de una cuenta que espera su activación, como cuando se escribió mal al dar acceso: la cuenta toma la dirección nueva, normalizada y validada como al dar acceso, su código anterior deja de servir y llega uno nuevo a la dirección nueva, de 24 horas y a nombre del administrador. Responde `200 {"sentTo": "<correo nuevo completo>"}`. Una cuenta activa conserva su correo (`422 USER_EMAIL_LOCKED`): quien entra con él probó ese buzón; la dirección de otra cuenta responde `409 USER_EMAIL_CONFLICT`, y la que ya tiene solo envía un código nuevo. El correo que ya salió hacia la dirección equivocada no se cancela, pero su código ya no sirve. `iam` no lleva bitácora de cambios de cuentas, así que la corrección queda solo en el registro de la aplicación, con los identificadores públicos.
- **Reenviar el código** (D-258). Con el mismo permiso, `POST /api/v1/users/{id}/account-activation-codes`, sin cuerpo: un código nuevo, de 24 horas y a nombre del administrador, reemplaza al anterior, sin la espera entre pedidos de la persona; responde `202 {"sentTo": "<correo completo>"}`. Una cuenta activa no tiene nada que activar (`422 USER_ALREADY_ACTIVATED`): se le envía el enlace para restablecer la contraseña. Las dos operaciones revisan en este orden: el candado de la separación de funciones, quien opera, la cuenta bajo su candado (`404 USER_NOT_FOUND`), la cuenta `SYSTEM` (`422 BUSINESS_RULE_VIOLATION`), las guardas del manejo de cuentas —los cuatro `403`: `ACCESS_DENIED`, `OWN_ACCOUNT_FORBIDDEN`, `ACTOR_EMPLOYEE_REQUIRED` y `ACCOUNT_MANAGED_BY_SUPERADMIN`—, el estado de la cuenta, el conflicto del correo, solo al corregir, y si los correos llegan (`503 EMAIL_DELIVERY_UNAVAILABLE`), antes de escribir nada. Usuarios ofrece «Reenviar código de activación» y «Corregir correo» a una cuenta pendiente, y no le ofrece restablecer la contraseña. Administración › Colaboradores hace lo mismo en la ficha de un colaborador cuya cuenta espera su activación, en `allowedActions` (`resendActivationCode` y `correctAccountEmail` en lugar de `resetPassword`), con el mismo permiso y las mismas condiciones que las demás acciones sobre una cuenta; las decide `iam`, por el puerto `EmployeeAccountActions` que declara `organization` (D-301).
- **Una cuenta pendiente no entra.** Nadie conoce su contraseña: todo inicio de sesión es una contraseña equivocada (`401`), con el freno de siempre. Tampoco recibe un rol reservado, porque `must_change_password` sigue encendido (D-72, D-121).
- **Un enlace nunca la activa** (D-258): un enlace público usado en una cuenta pendiente se saltaría el documento. Pedir un enlace para una cuenta pendiente le envía un código de activación; usar un enlace en ella responde `422 PASSWORD_RESET_LINK_INVALID`; el envío del administrador responde `422 USER_PENDING_ACTIVATION`. Por una persona cuyo código venció o se perdió, el administrador le reenvía el código o corrige su correo (más arriba).

#### Suspender, dar de baja y volver a activar

Una sola fecha de baja no alcanza. Pasan tres cosas distintas y las tres tienen que poder deshacerse:

- Alguien sale de **vacaciones o licencia** y se le bloquea la cuenta mientras no está.
- Alguien **se va de la empresa** y se le retira el acceso.
- Alguien que se había ido **vuelve**, o su cuenta se bloqueó por un incidente y se aclara.

Con un único campo de baja, reactivar significa borrarlo, y con eso desaparece el rastro de que estuvo bloqueado. Eso choca con la regla que ya seguimos en los accesos: el permiso se retira, no se borra, porque hay que poder explicar quién podía entrar al sistema el día que ocurrió una operación.

Por eso los bloqueos se guardan como **períodos** en una tabla aparte, `user_access_suspensions`, igual que los equipos instalados en un vehículo:

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `user_id` | BIGINT FK → `users` | No | La persona a la que se le bloqueó el acceso | — |
| `period` | TSTZRANGE | No | Desde cuándo hasta cuándo estuvo bloqueada, con fecha y hora. Abierto = sigue bloqueada | Permite responder quién tenía acceso en un momento pasado. Se guarda con hora, no solo fecha, porque un bloqueo y una reactivación pueden ocurrir el mismo día y hay que saber si la persona tenía acceso cuando se registró una operación a media tarde |
| `reason` | VARCHAR(20) | No | `vacaciones`, `licencia`, `baja`, `seguridad`. Los tres primeros forman la línea laboral; `seguridad` tiene una línea propia | Distingue una ausencia temporal de una salida de la empresa y de un incidente. Sin esto, en un reporte de personal las vacaciones se cuentan como bajas |
| `notes` | TEXT | Sí | Detalle cuando haga falta | — |
| `created_by` | BIGINT FK → `users` | No | Quién ordenó el bloqueo | Misma exigencia que en los cambios de estado: fecha, usuario y motivo |
| `created_at` | TIMESTAMPTZ | No | Cuándo se registró el bloqueo | — |
| `closed_by` | BIGINT FK → `users` | Sí | Quién levantó el bloqueo, o quién lo canceló antes de que empezara. Vacío mientras nadie lo cierre | Sin este dato se sabría quién quitó el acceso pero no quién lo devolvió, que es la mitad de la pregunta en una revisión de seguridad |
| `closed_at` | TIMESTAMPTZ | Sí | Cuándo se levantó o se canceló. Es siempre el momento en que alguien lo cerró, nunca una fecha elegida | Un bloqueo levantado termina en ese momento. Uno cancelado antes de empezar conserva el período que tenía programado, para que se sepa qué se había planeado, y deja de bloquear |

Cómo queda cada caso:

| Situación | Qué se hace | Al volver |
|---|---|---|
| Vacaciones o licencia | Se crea un período con motivo `vacaciones` o `licencia`, con su fin si ya se conoce | Termina solo al llegar su fin. Si la persona vuelve antes, o el período quedó abierto, se levanta en el momento en que regresa |
| Salida de la empresa | Se crea un período abierto con motivo `baja`. Lo crea solo el sistema, al registrar la salida del último colaborador activo de la cuenta o al desvincular la cuenta de él (§5.3); nadie lo abre a mano | Si la persona regresa, o se le da acceso desde otra empresa del grupo, se cierra ese período y vuelve a entrar con la misma cuenta y su historial completo. Nadie lo cierra a mano |
| Bloqueo por seguridad | Período abierto con motivo `seguridad`, en su propia línea de tiempo | Se cierra cuando se aclara. La salida y el regreso no lo tocan |
| Un bloqueo programado que ya no hace falta | Se cancela antes de que empiece | — |

Un usuario está activo si **no tiene ningún bloqueo en curso**: ninguno que ya haya empezado, no haya terminado y no se haya cancelado. Basta uno, de cualquier línea, para que no pueda entrar. No hay un campo que lo diga, para que no pueda contradecir a la tabla.

**Dos líneas de tiempo** (D-62). Los bloqueos de una persona corren en dos líneas: la **laboral**, con `vacaciones`, `licencia` y `baja`, y la de **seguridad**. Dentro de una misma línea, el sistema impide que dos bloqueos se crucen en el tiempo, incluso en el pasado; los cancelados no cuentan. Entre líneas sí pueden cruzarse: un bloqueo por seguridad puede caer sobre unas vacaciones, una licencia o una baja. Tienen que ser independientes porque responden a hechos distintos. Si alguien investigado por un incidente sale de la empresa, la baja no puede borrar el bloqueo de seguridad. Y si después regresa, cerrar la baja no puede devolverle el acceso mientras el incidente no se aclare. La línea se deduce del motivo; no se guarda.

**Quién bloquea y levanta** (D-57, D-122). Quien tiene `seguridad.bloquear_cuentas` con alcance sistema —el superadministrador y el administrador de accesos—, por vacaciones, licencia o seguridad. Nadie bloquea su propia cuenta ni levanta sus propios bloqueos (D-70; `403 OWN_ACCOUNT_FORBIDDEN`), quien lo hace está vinculado a un colaborador activo (`403 ACTOR_EMPLOYEE_REQUIRED`), `SYSTEM` no se bloquea (`422 BUSINESS_RULE_VIOLATION`), y quien no es superadministrador no bloquea ni levanta los bloqueos de una cuenta protegida (§5.5, D-121; `403 ACCOUNT_MANAGED_BY_SUPERADMIN`). Bloquear a un superadministrador, ahora o con un bloqueo programado, exige que quede otro de forma duradera (§5.9; `422 LAST_ACTIVE_SUPERADMIN`). Un bloqueo programado sobre una cuenta que después pasó a ser protegida se conserva: se ve en su historia y lo cancela un superadministrador. La `baja` no la abre ni la cierra nadie a mano (D-69): la abre el sistema con la salida del último colaborador activo de la cuenta, o al desvincular la cuenta de él (§5.3), y la cierran el regreso o un nuevo acceso. El administrador de una empresa no bloquea cuentas: registra la salida, y la `baja` es su consecuencia.

#### Qué queda registrado, exactamente

Cada bloqueo deja una fila que no se borra ni se reutiliza; levantarlo o cancelarlo la completa con quién y cuándo, sin borrar nada. Un ejemplo de la historia de una persona:

| # | Período | Motivo | Ordenado por | Reactivado por |
|---|---|---|---|---|
| 1 | 10 feb 2026 → 24 feb 2026 | vacaciones | Tere | Tere |
| 2 | 03 may 2026 09:15 → 03 may 2026 16:40 | seguridad | Tere | Janover |
| 3 | 01 jul 2026 → *(abierto)* | baja | Tere | — |

Con eso se responden las preguntas que hace una auditoría:

- *¿Tenía acceso el 15 de febrero?* No: la fila 1 cubre esa fecha.
- *¿Y el 3 de mayo a las 11 de la mañana, cuando se registró esa factura?* No: la fila 2 cubre ese momento. Por eso el período lleva hora.
- *¿Quién le devolvió el acceso ese día?* Janover, a las 16:40.
- *¿Está activo hoy?* No: la fila 3 sigue abierta.

Con dos líneas, un bloqueo por seguridad puede quedar debajo de uno de la línea laboral. Otra persona, investigada por un incidente, sale de la empresa mientras tanto:

| # | Período | Motivo | Línea | Ordenado por | Reactivado por |
|---|---|---|---|---|---|
| 1 | 03/08/2026 10:00 → *(abierto)* | seguridad | seguridad | Janover | — |
| 2 | 14/08/2026 18:20 → 01/09/2026 09:00 | baja | laboral | Tere | Tere |

La salida del 14/08/2026 abrió la fila 2 y no tocó la 1. El regreso del 01/09/2026 cerró la 2, y la persona sigue sin entrar: la fila 1 sigue abierta hasta que se aclare el incidente.

Una fila no se corrige: no hay operación que cambie el motivo ni las fechas de un bloqueo, solo abrirlo y cerrarlo, y `iam` no escribe en la bitácora de cambios.

**Relaciones.** Apunta a `users` tres veces: la persona bloqueada, quien ordenó el bloqueo y quien lo cerró. No le apunta nadie.

**Restricciones y acceso.** `public_id` único. `user_access_suspensions_period_ck`: el período no está vacío, tiene inicio y lo incluye, y excluye su fin. `user_access_suspensions_reason_ck`: uno de los cuatro motivos. `user_access_suspensions_closure_ck`: `closed_at` y `closed_by` van juntos, y el cierre es a lo sumo el inicio (una cancelación) o el fin del período (un levantamiento). `user_access_suspensions_no_overlap_excl`: dos bloqueos de la misma cuenta y la misma línea no se cruzan, sin contar los cancelados. Sin `company_id` ni Row Level Security, como `users`. La cuenta de la aplicación tiene `SELECT`, `INSERT` y `UPDATE`, sin `DELETE`. Se versiona en `data_versions` (§2.7).

**Rutas.** Las tres exigen `seguridad.bloquear_cuentas` con alcance sistema. `GET /api/v1/users/{userId}/suspensions` lee la historia de una cuenta, del inicio más reciente al más antiguo; leer no mira si la cuenta es la propia o una protegida. `POST /api/v1/users/{userId}/suspensions`, con `{startsAt?, endsAt?, reason, notes?}`, abre un bloqueo y responde `201`: el motivo `baja` responde `400 VALIDATION_ERROR`, un inicio en el pasado `422 ACCESS_SUSPENSION_START_IN_PAST`, un fin que no es posterior al inicio `422 BUSINESS_RULE_VIOLATION` y un cruce con otro de la misma línea `409 ACCESS_SUSPENSION_CONFLICT`. `POST /api/v1/suspensions/{suspensionId}/closure`, sin cuerpo, lo levanta o lo cancela y responde `200`; una `baja` responde `422 ACCESS_SUSPENSION_BAJA_RESERVED`, y uno ya cerrado o terminado, `422 ACCESS_SUSPENSION_CLOSED`. Cada bloqueo viaja con su estado: `SCHEDULED`, `IN_FORCE`, `ENDED` o `CANCELLED`. En la pantalla es «Bloqueos», en Usuarios, y la misma acción en la ficha de un colaborador con cuenta, en Administración › Colaboradores.


**Se pueden programar por adelantado, nunca hacia atrás** (D-61). Nada impide crear un bloqueo con fecha de inicio futura para unas vacaciones ya aprobadas: la persona conserva el acceso hasta que llegue esa fecha y lo pierde sola. No hace falta que nadie se acuerde el día que empieza. Lo que no se puede es crearlo con inicio en el pasado: esta tabla dice quién podía entrar en cada momento, y un bloqueo que no ocurrió no se registra. Sin fecha de inicio, empieza en el momento en que se registra.

**Levantar y cancelar ocurren siempre ahora.** Cerrar un bloqueo en curso lo termina en ese momento. Cerrar uno programado, antes de que empiece, lo cancela: conserva el período que tenía programado, registra quién lo canceló y cuándo, y deja de contar. Nadie elige la fecha de cierre, porque una fecha elegida podría falsear quién tenía acceso. Un bloqueo que ya terminó, o que ya se levantó o se canceló, no se vuelve a cerrar.

**Una ventaja concreta de bloquear la cuenta en vez de retirarle los roles.** Cuando alguien sale de vacaciones se podrían quitar sus roles y devolvérselos al volver. En la práctica alguien olvida devolver alguno, o devuelve uno de más. Bloqueando la cuenta, los roles quedan intactos: la persona vuelve y encuentra exactamente los mismos accesos que tenía.

**Un bloqueo que empieza al registrarlo cierra también las sesiones abiertas de la cuenta**, o la persona seguiría dentro hasta que vencieran. Como las sesiones viven en el servidor (§5.12), cerrarlas es borrarlas y el efecto es inmediato. Un bloqueo programado surte efecto al llegar su inicio: desde ese momento cada sesión de la cuenta deja de servir en su siguiente petición, sin que nadie tenga que hacer nada.

#### `employee_account_link_events` — Vínculos que decide el superadministrador

Las dos decisiones sobre el vínculo de un colaborador con una cuenta que solo toma un superadministrador —con `seguridad.confirmar_vinculo` y `seguridad.desvincular_cuentas`, que tiene solo él (D-117)— dejan una fila aquí (D-82): vincular la cuenta cuyos titulares tienen otro documento, o que no tiene titulares, después de verlo y confirmar, y desvincular una cuenta para corregir un vínculo equivocado. Es de `iam`, como los bloqueos, y apunta a `employees` y a `companies`.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `kind` | VARCHAR(20) | No | Qué se decidió: `vinculo_confirmado` (se vinculó una cuenta cuyos titulares tienen otro documento, o que no tiene titulares, confirmándolo tras verlo) o `desvinculo` (se deshizo un vínculo) | Las dos decisiones juntan o separan a una persona de una cuenta, y responden a la misma pregunta de una auditoría |
| `company_id` | BIGINT FK → `companies` | No | La empresa del colaborador | Solo se inserta una fila de las empresas que alcanza quien opera, como en toda tabla con empresa (D-66). Junto con `employee_id` forma la llave hacia el colaborador, así que la fila no puede nombrar a un colaborador de otra empresa |
| `employee_id` | BIGINT FK → `employees` | No | El colaborador vinculado o desvinculado | — |
| `user_id` | BIGINT FK → `users` | No | La cuenta vinculada, o la que tenía el colaborador al desvincularlo | Después de desvincular, el colaborador ya no apunta a la cuenta: solo aquí queda cuál era |
| `holders` | JSONB | Sí | Los titulares que confirmó el superadministrador: la lista de los colaboradores que tenían la cuenta cuando confirmó, cada uno con su identificador público, su nombre, la sigla y el número de su documento, su empresa con su nombre y si estaba activo. Es una lista vacía si la cuenta no tenía ninguno. Solo la tiene un vínculo confirmado; un desvínculo, nunca | Es una foto de ese momento: guarda sobre qué se decidió aunque esos colaboradores cambien después. Son los mismos que vio, porque la confirmación no vale si cambiaron antes de confirmar (§5.3) |
| `created_by` | BIGINT FK → `users` | No | Quién decidió: el superadministrador que confirmó o desvinculó. Lo pone el sistema con la cuenta de la sesión (D-42) | Es la columna de registro de una fila que se escribe una vez, igual que quién ordenó un bloqueo |
| `created_at` | TIMESTAMPTZ | No | Cuándo se decidió: el momento de la operación que hizo el cambio | — |

**Relaciones.** Apunta a `companies`, a `employees` y a `users` (dos veces: la cuenta vinculada o desvinculada y quién decidió). No le apunta nadie.

**Reglas de negocio**

- **Se escribe una vez y nunca se edita ni se borra.** La cuenta de base de datos de la aplicación solo lee e inserta en esta tabla (`SELECT` e `INSERT`), y la base no tiene política que permita modificar ni borrar una fila. `public_id` único; índices por `employee_id`, `user_id` y `company_id`; `employee_account_link_events_employee_company_fk`, hacia `employees (id, company_id)`. Sin `data_versions`.
- **La fila se escribe en la misma operación que el vínculo o el desvínculo.** Si el cambio no llega a guardarse, la fila tampoco: existe exactamente cuando el cambio ocurrió.
- **Un vínculo confirmado lleva sus titulares, y un desvínculo no los lleva.** Lo impide la base: cuando `kind` es `vinculo_confirmado`, `holders` tiene valor y es una lista, vacía si la cuenta no tenía titulares; cuando es `desvinculo`, `holders` no tiene valor.
- **Los titulares guardados son los que se confirmaron.** Si cambiaron entre que el superadministrador los vio y confirmó, no se vincula ni se escribe la fila: la pantalla muestra los de ahora y pide confirmar de nuevo (§5.3).
- Un vínculo que no necesitó confirmación, porque la sigla y el número del documento coinciden, no deja fila aquí: no hubo una decisión que registrar.
- **Se inserta acotada por empresa** como toda tabla con `company_id` (D-66): solo en las empresas que alcanza quien opera.
- **La leen solo el superadministrador y los procesos automáticos.** La base muestra las filas a una cuenta con `SUPERADMIN` vigente y a un proceso con alcance `SYSTEM` sin cuenta. No las ve el administrador de accesos, aunque también tiene alcance sistema, ni ningún rol de una empresa: `holders` guarda nombres y documentos de personas de otras empresas, y estos vínculos los decide solo el superadministrador.
- **No hay ruta ni pantalla que la lea.** Las filas se escriben y se conservan.

#### Los datos personales van en `employees`, no aquí

Guardar el nombre, el documento o el teléfono dentro de la cuenta parece lo más simple, pero no encaja con cómo trabaja la empresa (D-10):

- Hay personas con datos y sin cuenta: el mecánico del taller es colaborador y no entra al sistema.
- Hay cuentas sin persona: `SYSTEM` firma los procesos automáticos.
- Quien trabaja para dos empresas del grupo tiene una sola cuenta y dos registros de colaborador, uno por empresa, cada uno con su puesto y su fecha de ingreso.

Por eso los datos personales viven en `employees` (§5.3) y `users` guarda solo lo necesario para entrar.

#### `sign_in_throttles` — El freno del inicio de sesión

Los contadores de los intentos fallidos al iniciar sesión y al cambiar la contraseña, y los navegadores de confianza de cada cuenta (D-144); también los de los pedidos de un enlace para restablecer la contraseña (D-243) y los de los pedidos de un código para activar una cuenta y los intentos de activarla con él (D-255). Frena a quien prueba contraseñas sin que nadie pueda cerrar una cuenta ajena: los intentos desde un navegador sin historia comparten un contador por cuenta, vengan de la IP que vengan, y el navegador desde donde la persona ya entró tiene el suyo. Ninguna IP decide nada. Es una tabla de control de `iam`, no un dato del negocio, y por eso sus filas se purgan (más abajo).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `throttle_key` | CHAR(64) UNIQUE | No | La llave del contador: el HMAC-SHA256, en hexadecimal, del correo normalizado, para el contador de la cuenta, o del correo con el identificador del dispositivo, para el de un dispositivo. Lo calcula la aplicación con la clave `IAM_SIGN_IN_KEY` | La tabla nunca guarda el correo ni el identificador de la cookie. Un SHA-256 sin clave de un correo de un dominio conocido se revierte probando correos; con la clave, quien lea la tabla no sabe de quién es cada fila (Ley 29733) |
| `kind` | VARCHAR(12) | No | `cuenta`, `dispositivo`, `recuperacion` o `activacion` | El de la cuenta lo comparten todos los intentos que llegan sin un dispositivo de confianza, también los de un correo que no existe; el de un dispositivo, solo los de ese navegador para esa cuenta. Los de `recuperacion` cuentan los pedidos de un enlace para restablecer la contraseña (D-243), aparte de los del inicio de sesión. Los de `activacion` cuentan juntos los pedidos de un código para activar una cuenta y los intentos de activarla con él (D-255), aparte de todos los demás |
| `email_key` | CHAR(64) | No | El HMAC del correo normalizado, el mismo en el contador de la cuenta y en los de sus dispositivos | Junta los fallos de una cuenta en todos sus contadores, para el aviso de más de 100 en 24 horas |
| `consecutive_failures` | SMALLINT | No | Cuántos fallos seguidos lleva el contador. Empieza en 0 | Los cinco primeros no tienen espera; desde el quinto, cada fallo pone el contador en espera |
| `last_failure_at` | TIMESTAMPTZ | Sí | Cuándo fue el último fallo. Vacío si el contador no tiene ninguno | Un fallo de hace más de 24 horas deja de contar: el contador se enfría solo, sin que nadie lo levante |
| `blocked_until` | TIMESTAMPTZ | Sí | Hasta cuándo el contador está en espera. Vacío = no lo está | Mientras dura, el intento responde `429 SIGN_IN_THROTTLED` sin revisar la contraseña, con los segundos que faltan. Nunca pasa de 15 minutos |
| `trusted_until` | TIMESTAMPTZ | Sí | Hasta cuándo el dispositivo es de confianza para esa cuenta: 180 días desde su último acierto. Vacío en el contador de la cuenta | Sin esta fecha en el futuro, una cookie `MM_DEVICE` no da un contador propio. La fila nace con un acierto, así que la cookie sola no delata ni abre nada |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Cuándo nació el contador y su último cambio | Sin autor: lo escribe el sistema en cada intento, no una persona |

**Relaciones.** No apunta a ninguna tabla ni le apunta nadie. La cuenta se reconoce por la llave y no por una llave foránea a `users`: un correo que no existe tiene su contador igual que uno que existe, y así la respuesta no delata cuál es cuál.

**Ejemplo**

| kind | consecutive_failures | blocked_until | trusted_until |
|---|---|---|---|
| cuenta | 9 | 31/10/2026 10:24 | — |
| dispositivo | 0 | — | 29/04/2027 08:10 |

Las dos filas son de la misma cuenta. Alguien prueba claves contra ella desde navegadores sin historia, y el contador de la cuenta está en espera; su dueña entra igual desde su equipo, que tiene su propio contador. Su acierto no vuelve a cero el de la cuenta.

**Reglas de negocio**

- **Cinco fallos libres; después, una espera que se duplica.** Los cinco primeros fallos seguidos de un contador no tienen espera. El quinto lo pone en espera 1 minuto, y cada fallo siguiente la duplica, hasta 15 minutos. Un fallo de hace más de 24 horas deja de contar. Nunca hay bloqueo definitivo: nadie cierra una cuenta ajena probando claves, tampoco la del único superadministrador, a quien nadie más puede restablecerle la contraseña (D-70). Quien llega desde un navegador nuevo justo durante un ataque a su cuenta espera, o entra desde su equipo habitual: es el costo aceptado.
- **El intento se cuenta antes de comparar la contraseña.** Con la fila del contador bloqueada, el intento se reserva como fallo y se confirma; después se compara la contraseña, fuera de toda transacción, y un acierto vuelve el contador a cero. Así varios pedidos simultáneos sobre el mismo contador no pasan juntos el freno, y un fallo cuenta aunque el resto de la operación no llegue a guardarse.
- **Un acierto vuelve a cero solo el contador que se usó.** Si se entró desde un dispositivo de confianza, el contador de la cuenta no cambia y se enfría solo: si volviera a cero, cada entrada de su dueño desde su equipo le regalaría cinco intentos a quien prueba claves contra esa cuenta. Una cuenta bloqueada (más arriba) cuya contraseña coincidió también vuelve su contador a cero y recibe o renueva la confianza de ese navegador, y la respuesta dice que está bloqueada, como siempre.
- **El dispositivo y su cookie.** Un acierto emite o renueva la cookie `MM_DEVICE` —un identificador al azar de 128 bits y su firma HMAC con `IAM_SIGN_IN_KEY`, nunca el correo— y deja la fila `dispositivo` de esa cuenta con `trusted_until` a 180 días. La cookie es `HttpOnly` y `SameSite=Strict`, `Secure` fuera de desarrollo, viaja solo hacia `/api/v1/authentication` y dura 180 días. Una cookie con la firma equivocada se trata como si no existiera. No es una credencial: sin la contraseña no sirve, y robada solo da el contador de ese dispositivo, que también se frena.
- **El cambio de contraseña pasa por el mismo freno** antes de comparar la contraseña actual.
- **Los pedidos de un enlace para restablecer la contraseña tienen sus propios contadores** (`recuperacion`, D-243), con la misma regla: cinco libres y después una espera de 1 a 15 minutos. Uno es del correo y lo comparten los pedidos que llegan sin un navegador de confianza para esa cuenta; el otro, del correo con ese navegador, cuando su cookie `MM_DEVICE` es de confianza para la cuenta. Cada pedido cuenta, y ninguno vuelve a cero un contador ni hace de confianza un navegador. Sus llaves son el HMAC con `IAM_SIGN_IN_KEY` de un texto propio, distinto del de los contadores del inicio de sesión, y su `email_key` es su misma llave: quien no logra entrar recibe igual su enlace, pedir enlaces no hace esperar a nadie para entrar, y los pedidos no suman al aviso de los fallos de la cuenta. Un pedido frenado responde `202`, como cualquier otro (§5.4).
- **Los pedidos de un código para activar una cuenta y los intentos de activarla tienen sus propios contadores** (`activacion`, D-255), que comparten: cada pedido de «Reenviar código» y cada intento cuentan —el código que llega por «¿Olvidó su contraseña?» cuenta en `recuperacion`—, con la misma regla —cinco libres y después una espera de 1 a 15 minutos—, así nadie prueba el millón de códigos. Uno es del correo y lo comparten los que llegan sin un navegador de confianza para esa cuenta; el otro, del correo con ese navegador, cuando su cookie `MM_DEVICE` es de confianza para la cuenta: una cuenta que espera su activación nunca entró, así que en la práctica usa el del correo. Activar la cuenta no vuelve a cero el contador: la cuenta deja de usarlo. Sus llaves son el HMAC con `IAM_SIGN_IN_KEY` de un texto propio, distinto del de los demás contadores, y su `email_key` es su misma llave, así no suman al aviso de los fallos de la cuenta. Un intento en espera responde `429 SIGN_IN_THROTTLED`; un pedido en espera, `202`, como cualquier otro (§5.4).
- **Ni pedir ni usar un enlace vuelve a cero ningún contador.** Quien restablece su contraseña porque la olvidó puede encontrar el contador del inicio de sesión de su cuenta en espera, de 1 a 15 minutos, y espera a que termine.
- **A lo sumo dos comparaciones a la vez por instancia.** Sin lugar en 3 segundos, el intento responde `503 SIGN_IN_BUSY`: en una instancia de un solo procesador, más de dos comparaciones a la vez solo se reparten la CPU y vuelven lentas las demás pantallas. El tope es configurable.
- **El aviso.** Una cuenta que suma más de 100 fallos en 24 horas, entre todos sus contadores, deja un aviso en el registro del servidor. Hace visible un ataque repartido entre muchas IP, que el contador de la cuenta deja en unos 100 intentos por día.
- **Se purga, con `DELETE`.** Un proceso programado (`iam.sign-in-throttle-purge`), en una sola instancia a la vez y cada hora por omisión (`IAM_SIGN_IN_THROTTLE_PURGE_INTERVAL`), borra los contadores sin actividad en 24 horas y los dispositivos de confianza sin uso en 180 días. Es la excepción con nombre a la regla de no borrar, que es de los datos del negocio: un contador vencido no explica nada, y conservarlo guardaría para siempre a qué cuentas se intentó entrar. Con las dos tablas de las sesiones (§5.12), los enlaces para restablecer la contraseña (`password_reset_tokens`, más abajo, D-243) y los códigos para activar una cuenta (`account_activation_codes`, más abajo, D-255), es una de las cinco tablas en que la cuenta de la aplicación puede borrar: `V1__baseline.sql` le da `DELETE` sobre ellas.
- **Rotar la clave pone todo en cero.** Cambiar `IAM_SIGN_IN_KEY` vuelve todos los navegadores a «sin historia», porque sus cookies dejan de validar, y deja sin uso los contadores anteriores hasta que la purga los borra. También invalida los códigos para activar una cuenta que esperan (D-255): sus personas piden uno nuevo.

**Restricciones.** `throttle_key` es único. `kind` admite solo `cuenta`, `dispositivo`, `recuperacion` o `activacion` (`sign_in_throttles_kind_ck`), en minúsculas como las demás listas cerradas. `consecutive_failures` empieza en 0. Sin `public_id`: la API nunca direcciona una fila suya. Sin `company_id` ni Row Level Security, como `users`: un contador no es de una empresa, y el de un correo que no existe no tendría cuál. Sin columnas de autor ni `data_versions`: lo escribe el sistema y ningún documento lo lee.

#### `password_reset_tokens` — Los enlaces para restablecer la contraseña

Los enlaces de un solo uso con que una persona elige una contraseña nueva (D-243, D-63). Cada enlace lleva un token al azar de 256 bits, y la base guarda solo su SHA-256: quien lea la tabla no puede armar un enlace. Es una tabla de control de `iam`, como `sign_in_throttles`, no un dato del negocio, y por eso sus filas se borran.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `user_id` | BIGINT FK → `users` | No | La cuenta cuya contraseña se restablece | — |
| `token_hash` | CHAR(64) | No | El SHA-256 del token, en hexadecimal | El token viaja solo en el enlace. Sin él, la fila no sirve para entrar |
| `created_at` | TIMESTAMPTZ | No | Cuándo se emitió el enlace | — |
| `expires_at` | TIMESTAMPTZ | No | Hasta cuándo vale: 30 minutos si lo pidió la persona, 24 horas si lo envió un administrador | Un enlace que se lee tarde, o que alguien encuentra después en el correo, no sirve para siempre |
| `requested_by` | BIGINT FK → `users` | Sí | El administrador que lo envió. Vacío cuando lo pidió la propia persona | Responde quién pidió restablecer la contraseña de otra cuenta |

**Relaciones.** Apunta a `users` dos veces: la cuenta y quien envió el enlace. No le apunta nadie.

**Reglas de negocio**

- **Un solo uso.** Usar el enlace fija la contraseña, borra todos los enlaces de la cuenta y cierra sus sesiones, en la misma transacción (§5.12). Un enlace nuevo reemplaza al anterior: emitirlo borra los de la cuenta, en la transacción que pide su correo. Un enlace que no existe, venció, se usó o fue reemplazado, o cuya cuenta quedó bloqueada o cambió su contraseña, responde siempre `422 PASSWORD_RESET_LINK_INVALID`.
- **El token va en el fragmento.** El enlace es `<URL pública>/iam/reset-password#<token>`: el fragmento no llega al servidor ni sale en el `Referer`, así que no queda en ningún registro de acceso. Llega solo en el cuerpo de `POST /api/v1/authentication/password-resets`. El token son 32 bytes al azar en Base64 para URL, 43 caracteres; nunca se guarda ni se escribe en el registro del servidor. La aplicación no arranca sin `APP_PUBLIC_URL`, salvo en `dev`.
- **Se borra, con `DELETE`.** Es la excepción con nombre a la regla de no borrar, como `sign_in_throttles` (§2.5): usar un enlace borra los de su cuenta, emitir uno borra el anterior y un proceso programado, en una sola instancia a la vez (`iam.password-reset-token-purge`), borra los vencidos cada hora por omisión (`IAM_PASSWORD_RESET_PURGE_INTERVAL`). `V1__baseline.sql` le da `DELETE` sobre esta tabla a la cuenta de la aplicación. Un enlace usado, reemplazado o vencido no explica nada, y a quién se envió y cuándo queda en `notifications` (§2.7).
- **Los plazos se configuran.** 30 minutos el enlace que pide la persona (`IAM_PASSWORD_RESET_SELF_SERVICE_VALIDITY`), 24 horas el que envía un administrador (`IAM_PASSWORD_RESET_ADMINISTRATOR_VALIDITY`) y 5 minutos entre dos enlaces de una cuenta (`IAM_PASSWORD_RESET_REQUEST_WAIT`).

**Restricciones.** `password_reset_tokens_token_hash_uq`: el SHA-256 no se repite. `password_reset_tokens_token_hash_ck`: 64 caracteres hexadecimales en minúsculas. `password_reset_tokens_expires_at_ck`: `expires_at` posterior a `created_at`. Índices por `user_id` y por `expires_at`, para borrar los de una cuenta y purgar los vencidos. Sin `public_id`: la API nunca direcciona una fila suya; el enlace la encuentra por su token. Sin `company_id` ni Row Level Security, como `users`: una cuenta no es de una empresa. Sin `data_versions`: ningún documento la lee.

#### `account_activation_codes` — Los códigos para activar una cuenta

Los códigos de un solo uso con que la persona a quien se le dio acceso activa su cuenta y elige su contraseña (D-255, D-58). Cada código son seis dígitos al azar, y la base guarda solo su HMAC-SHA256 con `IAM_SIGN_IN_KEY`, ligado a su cuenta: un SHA-256 sin clave de seis dígitos se revierte probando el millón, y con la clave quien lea la tabla no sabe ningún código. Es una tabla de control de `iam`, como `password_reset_tokens`, no un dato del negocio, y por eso sus filas se borran.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `user_id` | BIGINT FK → `users` UNIQUE | No | La cuenta que espera su activación | Una cuenta tiene a lo sumo un código vivo: emitir uno nuevo borra el anterior |
| `code_hash` | CHAR(64) | No | El HMAC-SHA256 con `IAM_SIGN_IN_KEY`, en hexadecimal, de un texto propio, el identificador interno de la cuenta y el código | El código viaja solo en el correo. Un código de una cuenta no vale en otra, y sin la clave la fila no revela ninguno |
| `failed_attempts` | SMALLINT | No | Cuántos códigos equivocados —también códigos correctos con otro documento (D-258)— se escribieron. Empieza en 0 | Con 5 (`IAM_ACCOUNT_ACTIVATION_MAX_ATTEMPTS`) el código deja de servir, también el correcto |
| `created_at` | TIMESTAMPTZ | No | Cuándo se emitió | La espera de 5 minutos entre dos códigos de una cuenta se cuenta desde aquí |
| `expires_at` | TIMESTAMPTZ | No | Hasta cuándo vale: 24 horas si lo envía un administrador (`IAM_ACCOUNT_ACTIVATION_ADMINISTRATOR_VALIDITY`) y 30 minutos si lo pide la persona (`IAM_ACCOUNT_ACTIVATION_SELF_SERVICE_VALIDITY`) | La persona puede no estar en su correo; un código que alguien encuentra después no sirve para siempre |
| `requested_by` | BIGINT FK → `users` | Sí | El administrador que dio el acceso, corrigió el correo o reenvió el código (D-258). Vacío cuando la persona pidió un código nuevo | Responde quién originó el código de otra cuenta |

**Relaciones.** Apunta a `users` dos veces: la cuenta y el administrador que originó el código. No le apunta nadie.

**Reglas de negocio**

- **Un solo uso, y un solo rechazo.** Activar la cuenta borra su código y cierra sus sesiones, en la misma transacción que fija la contraseña (§5.4, §5.12). Un código equivocado, vencido, agotado o reemplazado, el correcto con otro documento, como un correo sin cuenta, una cuenta ya activa, `SYSTEM` o una cuenta bloqueada, responde siempre `422 ACCOUNT_ACTIVATION_CODE_INVALID`.
- **Cada fallo se confirma.** El código se compara, en tiempo constante, bajo el candado de la cuenta y del código, en una transacción corta que confirma el fallo aunque el intento no siga: el contador no se pierde con un error posterior. Además, el intento ya contó en el freno antes de buscar la cuenta (`sign_in_throttles`, `activacion`).
- **El código va en el correo, nunca en un enlace.** Son seis dígitos de `SecureRandom`, con sus ceros a la izquierda; nunca se guarda ni se escribe en el registro del servidor, y `notifications` lo lleva como parámetro sensible, que olvida al enviar, fallar o vencer (§2.7). El enlace del correo, `<URL pública>/iam/activate-account#<correo>`, lleva solo el correo, para llenarlo en la pantalla.
- **Se borra, con `DELETE`.** Es la excepción con nombre a la regla de no borrar, como `password_reset_tokens` (§2.5): activar la cuenta borra su código, emitir uno borra el anterior y un proceso programado, en una sola instancia a la vez (`iam.account-activation-code-purge`), borra los vencidos cada hora por omisión (`IAM_ACCOUNT_ACTIVATION_PURGE_INTERVAL`). `V1__baseline.sql` le da `DELETE` sobre esta tabla a la cuenta de la aplicación. A quién se envió cada código y cuándo queda en `notifications` (§2.7).
- **Rotar `IAM_SIGN_IN_KEY` invalida los códigos que esperan**, porque su HMAC deja de coincidir: sus personas piden uno nuevo.
- **Los plazos se configuran** (D-258). 24 horas el código que envía un administrador —al dar acceso, al corregir el correo o al reenviarlo— (`IAM_ACCOUNT_ACTIVATION_ADMINISTRATOR_VALIDITY`) y 30 minutos el que pide la persona (`IAM_ACCOUNT_ACTIVATION_SELF_SERVICE_VALIDITY`); 5 minutos entre dos códigos que pide la persona (`IAM_ACCOUNT_ACTIVATION_REQUEST_WAIT`), cuente quien haya enviado el anterior; y 5 códigos o documentos equivocados como máximo (`IAM_ACCOUNT_ACTIVATION_MAX_ATTEMPTS`).

**Restricciones.** `account_activation_codes_user_id_uq`: un código por cuenta. `account_activation_codes_code_hash_ck`: 64 caracteres hexadecimales en minúsculas. `account_activation_codes_failed_attempts_ck`: no negativo. `account_activation_codes_expires_at_ck`: `expires_at` posterior a `created_at`. Índice por `expires_at`, para la purga; el código de una cuenta se encuentra por el índice único de `user_id`. Sin `public_id`: nada de ella sale del backend. Sin `company_id` ni Row Level Security, como `users`: una cuenta no es de una empresa. Sin `data_versions`: ningún documento la lee.

### 5.5 `roles` — Roles
Un rol con su nivel de acceso. Define qué puede hacer alguien, no sobre qué empresa.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | Sí | La empresa que creó el rol. **Vacío = disponible para todas** | Los roles que trae el sistema y los que crea el superadministrador sirven en cualquier país. Uno creado por el administrador de Perú no debe aparecerle a Colombia |
| `code` | VARCHAR(40) | No | Nombre corto e invariable del rol: `ADMIN_EMPRESA`. La aplicación lo acepta de 2 a 40 mayúsculas, dígitos o guiones bajos | El sistema lo usa internamente, así que se puede cambiar cómo se llama el rol en pantalla sin que nada deje de funcionar |
| `name` | VARCHAR(80) | No | El nombre del rol como se lee: Administrador de empresa | Es lo que ve quien asigna un acceso |
| `description` | TEXT | Sí | Explicación de qué hace este rol | Evita que dentro de un año nadie sepa en qué se diferencian dos roles parecidos |
| `scope_level` | VARCHAR(10) | No | Hasta dónde llega el rol: `SYSTEM` (todo el sistema), `COMPANY` (una empresa) o `BRANCH` (una sede) | Es lo que impide darle a un asesor de una tienda el mismo alcance que al administrador general |
| `is_system` | BOOLEAN | No | Marca los siete roles que trae el sistema: no se renombran ni se desactivan, y sus permisos los cambia solo un superadministrador. Un rol del sistema es general y activo (`roles_system_general_active_ck`) | Protege al administrador general: nadie puede desactivarlo ni dejarlo sin nombre |
| `is_active` | BOOLEAN | No | Si el rol se sigue ofreciendo al otorgar accesos. Un rol propio que ya no se usa se desactiva; los del sistema siempre están activos | Un rol que ya no corresponde no debe seguir ofreciéndose en la pantalla de accesos, y como nada se borra, se desactiva: lo que ya tenía asignado sigue vigente (D-97). Otorgar un rol inactivo responde `422 ROLE_INACTIVE` |

**Relaciones.** Apunta a `companies` cuando el rol pertenece a una empresa concreta. Le apuntan `role_permissions` (qué permisos incluye) y `user_roles` (a quién se le asignó, por la llave `(id, scope_level)`).

**Restricciones y acceso.** `public_id` único. El código no se repite dentro de una empresa ni entre los generales (`roles_company_code_uq`, sobre `company_id` y `code`, con los vacíos como iguales). Un rol de una empresa no es de alcance `SYSTEM` (`roles_company_scope_ck`). `UNIQUE (id, scope_level)` (`roles_id_scope_level_uq`) es la llave a la que apunta `user_roles`, y hay un índice por `company_id`. Row Level Security forzada: se leen los roles generales con cualquier alcance de la sesión, los de una empresa con un alcance que la alcanza, y los que la propia cuenta tiene asignados; se crean y modifican los generales solo con el alcance `SYSTEM`, y los de una empresa con un alcance que la alcanza. La cuenta de la aplicación tiene `SELECT`, `INSERT` y `UPDATE`, sin `DELETE`. Se versiona en `data_versions` (§2.7).

**Ejemplo**

| code | name | empresa | alcance | del sistema |
|---|---|---|---|---|
| `SUPERADMIN` | Superadministrador | *(todas)* | Todo el sistema | Sí |
| `ADMIN_ACCESOS` | Administrador de accesos | *(todas)* | Todo el sistema | Sí |
| `ADMIN_EMPRESA` | Administrador de empresa | *(todas)* | Una empresa | Sí |
| `ASESOR_VENTAS` | Asesor de ventas | *(todas)* | Una sede | Sí |
| `JEFE_PATIO` | Jefe de patio | Millennium Perú | Una sede | No |

El último lo creó el superadministrador para Millennium Perú (D-98): no le aparece a Colombia.

#### Crear roles nuevos

Los siete roles que trae el sistema (cuadro al final de esta sección) son el punto de partida, no la lista definitiva: los puestos cambian y hay que poder agregar roles sin tocar el programa. Crear uno es insertar una fila en `roles` y marcar sus permisos, todo desde la pantalla de administración.

| Quién lo crea | Dónde queda disponible |
|---|---|
| Quien tiene `seguridad.crear_roles` con alcance sistema; en la semilla, solo el superadministrador (D-122, D-130) | En todas las empresas (`company_id` vacío), o solo en una empresa concreta (`company_id` lleno), eligiéndola al crearlo (D-98) |

Un rol propio nace activo, vacío o como copia de otro (D-124, más abajo). Las rutas son `POST /api/v1/roles` (crear o copiar, con `seguridad.crear_roles`), `PUT /api/v1/roles/{roleId}` (renombrar y cambiar la descripción, con `seguridad.editar_roles`), `PATCH /api/v1/roles/{roleId}/status` (activar o desactivar, con `seguridad.desactivar_roles`) y `PUT /api/v1/roles/{roleId}/permissions` (marcar los permisos, con `seguridad.marcar_permisos_de_roles`); cada una exige su permiso por una asignación de alcance sistema. Leen los roles quienes tienen `seguridad.ver_roles` (D-122), con `GET /api/v1/roles`, `GET /api/v1/roles/{roleId}`, `GET /api/v1/permissions` y `GET /api/v1/permission-matrix`: con alcance sistema, todos; con una empresa, los del sistema, los generales y los de esa empresa. La semilla se lo da a los tres administradores: el administrador de accesos los lee todos, porque es quien los otorga y necesita saber qué incluye cada uno, y el de una empresa, los de la suya (D-98). Ninguno de los dos crea roles: `seguridad.crear_roles`, `editar_roles`, `desactivar_roles` y `marcar_permisos_de_roles` solo cuentan con alcance sistema, y la semilla se los da solo al superadministrador (D-130).

**Los roles propios de una empresa** (D-81, D-98): `roles.company_id` apunta a la empresa, o queda vacío en los roles generales y en los del sistema; el código es único dentro de cada empresa y entre los generales (`409`), y un rol propio nunca usa el código de un rol del sistema (`422 ROLE_CODE_RESERVED`). Un rol de una empresa se crea solo en una empresa activa (`422 COMPANY_INACTIVE`), no puede ser de alcance sistema (`422 ROLE_SCOPE_INVALID`) y solo se asigna dentro de esa empresa (`422 ROLE_ASSIGNMENT_COMPANY_MISMATCH`).

Cinco reglas que gobiernan esto:

**1. No se puede dar lo que no se tiene.** Al crear o editar un rol, solo se pueden marcar permisos que quien lo está haciendo ya posee. Sin esta regla, el administrador de una empresa podría crear un rol con acceso total y asignárselo: quedaría convertido en superadministrador sin que nadie lo autorizara. Lo que posee quien edita se cuenta según el rol (D-122): para un rol general, solo lo que tiene por asignaciones de alcance sistema; para un rol de la empresa C, lo que actúa en toda C, sin sede, sin marca y sin área: lo que se tiene limitado a un área no cuenta (D-287). Marcar uno que no se tiene responde `422 ROLE_PERMISSIONS_NOT_HELD`, con los que faltan. Y nadie cambia los permisos de un rol que tiene vigente (D-70, D-122; `403 ACCESS_DENIED`): no se agranda a sí mismo por la puerta del rol.

**2. La misma regla vale al asignar.** Restringir solo la creación no sirve de nada: si el administrador no puede crear un rol con acceso total pero sí puede asignarse uno existente que ya lo tiene, el resultado es idéntico. Nadie puede otorgar un rol cuyos permisos excedan los suyos, contados como en la regla 1. La regla se aplica a los roles no reservados: los reservados los otorga solo el superadministrador, que otorga cualquier rol (D-121). La única excepción es el administrador de accesos, con su permiso propio y los límites que se explican más abajo (D-56, D-120).

**3. Los permisos no tienen niveles, son conjuntos.** No existe "un permiso por encima de otro": la comparación es de contenido. El rol nuevo es válido si todos sus permisos están dentro de los de quien lo crea.

**4. El alcance se fija al crear y no cambia.** Si un rol nace para asignarse a nivel de sede, no puede convertirse después en rol de empresa: las asignaciones que ya existen quedarían con datos incoherentes. Para cambiarlo se crea un rol nuevo.

**5. Lo que alguien autorizó sobrevive a su salida.** Si a un administrador se le retiran permisos o deja la empresa, los roles que creó y los accesos que otorgó **siguen siendo válidos**. La autorización fue legítima cuando se dio, igual que un contrato firmado por un gerente que después renunció. Lo que sí deja de poder hacer es seguir editándolos: de ahí en adelante se le aplica la regla 1 con los permisos que tenga en ese momento, o ninguno si ya salió.

Esto es también la razón de fondo por la que un usuario nunca se borra: si desapareciera, los roles y accesos que autorizó quedarían sin responsable y no habría forma de explicar quién los aprobó.

Como los accesos otorgados no caducan solos —salvo los que se otorgan con caducidad (§5.7, §5.8)—, el control que los mantiene sanos es revisarlos cada cierto tiempo. El modelo lo permite sin campos adicionales: cada asignación guarda quién la otorgó y cuándo, así que se puede listar todo lo vigente y depurar lo que ya no corresponde.

Los roles del sistema no se renombran ni se desactivan (`422 ROLE_SYSTEM_IMMUTABLE`). Sus permisos los cambia solo el superadministrador, salvo el rol que él mismo tiene vigente (D-70, D-131): por eso los de `SUPERADMIN` no los cambia nadie desde la aplicación. Cualquier otra persona los ve en solo lectura. Un rol propio sigue siendo la otra forma de variar lo que hace un rol del sistema (D-97, D-124).

**Roles reservados por lo que incluyen** (D-121). Un rol es reservado si incluye un permiso privilegiado: un `seguridad.*` de una categoría que no es `ver` (§5.6, D-118). Los del sistema que lo son —`SUPERADMIN`, `ADMIN_ACCESOS` y `ADMIN_EMPRESA`— lo son por su matriz, y un rol propio que incluya un permiso privilegiado también lo es. Un rol reservado lo otorga y lo retira solo un superadministrador, no se limita a una marca (D-59) ni a un área (D-287) y va solo a una cuenta que ya eligió su contraseña: sin una provisional ni una activación pendiente (D-72, §5.4); una cuenta que tiene uno vigente es **protegida**, y solo la maneja un superadministrador. Por eso:

- Agregar o quitar un permiso privilegiado en un rol que tiene titulares vigentes es solo del superadministrador (`403 ACCESS_DENIED`).
- Volver reservado un rol se rechaza (`ROLE_RESERVED_HOLDERS_INVALID`) mientras alguno de sus titulares tenga una asignación acotada a una marca o a un área, una contraseña provisional o una asignación que no otorgó un superadministrador: esos titulares no cumplirían lo que un rol reservado exige.

**Dónde se marcan los permisos de accesos y roles, y los que escriben los catálogos generales** (D-122, D-130, D-150). Los once que solo cuentan con alcance sistema —`dar_acceso`, `asignar_roles`, `asignar_roles_sin_tenerlos`, `bloquear_cuentas`, `restablecer_contrasenas`, `confirmar_vinculo`, `desvincular_cuentas`, `crear_roles`, `editar_roles`, `desactivar_roles` y `marcar_permisos_de_roles`— solo se marcan en roles de alcance `SYSTEM`, que por eso son generales: marcarlos o copiarlos en otro rol se rechaza (`ROLE_PERMISSION_REQUIRES_SYSTEM_SCOPE`). `confirmar_vinculo`, `desvincular_cuentas` y `asignar_roles_sin_tenerlos` no se marcan en ningún rol propio (D-117): al marcar permisos nadie los cuenta como suyos, así que pedirlos responde `ROLE_PERMISSIONS_NOT_HELD`. Un rol del sistema que ya los tiene, como `ADMIN_ACCESOS`, los conserva cuando un superadministrador guarda sus permisos; agregárselos a uno que no los tiene se rechaza igual. Lo mismo vale para los permisos del módulo `catalogos` que no son de la categoría `ver` (D-150): crear, editar y desactivar monedas, países, tipos de vehículo, marcas y modelos, colores, equipamiento y estados, los tipos de documento del vehículo, y registrar y corregir el tipo de cambio. Un catálogo general sirve a todas las empresas, y un rol de una empresa o de una sede que lo escribiera lo cambiaría para todas.

**Copiar un rol** (D-124). Un rol propio se crea también como copia de los permisos vigentes de otro, del sistema o propio, que quien la hace lee con `seguridad.ver_roles`: "Crear rol propio a partir de este", con `copyPermissionsFromRoleId` en `POST /api/v1/roles`. La copia no lleva los códigos retirados (§5.6) y no se recorta de ningún otro modo: si quien la hace no posee alguno de los permisos, se rechaza nombrando los que faltan (regla 1); si junta un par, se rechaza (D-119); y si el rol nuevo no es de alcance sistema y la copia trae alguno de los once de arriba o un permiso que escribe un catálogo general (D-150), también. Copiar `SUPERADMIN` o `ADMIN_ACCESOS` se rechaza siempre: el primero junta pares, y el segundo trae `asignar_roles_sin_tenerlos`, que nadie más posee. La pantalla lo dice antes de intentarlo.

**Una excepción a la regla 2, con nombre propio** (D-56, D-120). El administrador de accesos asigna roles cuyos permisos no tiene: es el permiso `seguridad.asignar_roles_sin_tenerlos`, que tiene solo él y no se marca en un rol propio. Su trabajo es dar acceso, no registrar facturas ni dar de alta unidades, y no tendría sentido darle todos los permisos del sistema solo para que pueda asignarlos. La excepción tiene tres límites, que son los que la hacen segura (D-55):

- **Nunca actúa sobre sí mismo.** No se asigna roles ni actúa sobre su propia cuenta, como nadie (D-70).
- **Nunca otorga ni retira un rol reservado** (D-121), entre ellos `SUPERADMIN`, `ADMIN_ACCESOS` y `ADMIN_EMPRESA`. Los reservados los otorga y los retira solo un superadministrador.
- **Nunca actúa sobre una cuenta protegida**, la que tiene un rol reservado vigente: no la vincula a un colaborador, no le asigna ni le retira roles, no la bloquea ni le levanta bloqueos y no le restablece la contraseña. Esas cuentas las administra solo un superadministrador.

Con esos límites, la excepción no abre el camino que la regla 2 cierra: el administrador de accesos no puede convertirse en superadministrador ni convertir a otro, ni quitarle el acceso a quien lo controla. Tampoco puede tomar la cuenta de un administrador de empresa —restablecerle la contraseña y entrar como él— para inventar un colaborador y darle acceso. Todo lo que otorga queda con su nombre en `granted_by`. Es la única excepción a la regla 2.

**Límite de lo que la base puede garantizar.** La consistencia entre la empresa del rol y la empresa de la asignación no se puede exigir con una llave foránea, porque el campo admite vacío para los roles generales. Se resuelve con una validación programada que rechaza asignar un rol de una empresa dentro de otra. Las reglas 1 a 3, la excepción del administrador de accesos y sus límites, los roles reservados y los pares incompatibles en las cuentas también viven en la aplicación: la base no sabe qué permisos ni qué roles tiene quien está ejecutando la operación.

**Reglas de negocio**

Roles que trae el sistema:

| code | name | Alcance |
|---|---|---|
| `SUPERADMIN` | Superadministrador | Todo el sistema |
| `ADMIN_ACCESOS` | Administrador de accesos | Todo el sistema |
| `ADMIN_EMPRESA` | Administrador de empresa | Una empresa |
| `OPERACIONES` | Operaciones | Una empresa |
| `CONTABILIDAD` | Contabilidad | Una empresa |
| `ASESOR_VENTAS` | Asesor de ventas | Una sede |
| `TALLER` | Taller | Una sede |

El administrador de accesos da acceso a los colaboradores, asigna y retira roles, bloquea cuentas y restablece contraseñas, en todas las empresas del grupo (D-55). Es un rol para todo el grupo, no uno por empresa, y por eso su alcance es todo el sistema: ve todas las empresas. Pueden tenerlo varias personas, para que los accesos no se detengan cuando una falta. No registra colaboradores ni sus salidas o regresos (D-57), y sus tres límites están en la excepción a la regla 2. Lo que hace se lo dan sus siete permisos de seguridad (§5.6, D-117). Una misma cuenta no tiene a la vez este rol y el de administrador de empresa, porque juntaría pares incompatibles (D-119).

### 5.6 `permissions`, `role_permissions` y `permission_incompatibilities` — Permisos
Cada acción concreta que se puede autorizar por separado. Un rol es un conjunto de permisos.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `code` | VARCHAR(60) UNIQUE | No | Nombre corto de la acción, con el módulo adelante: `compras.registrar_factura`. Solo minúsculas y guiones bajos, con un punto entre el módulo y la acción (`permissions_code_ck`) | Es lo que pide cada ruta y lo que la sesión convierte en la autoridad `PERM_<código>` |
| `module` | VARCHAR(30) | No | A qué parte del sistema pertenece: stock, compras, seguridad. Es siempre lo que va antes del punto en `code` (`permissions_module_ck`) | Ordena la pantalla donde se asignan. Con cien permisos sueltos, nadie encuentra el que busca |
| `description` | VARCHAR(150) | No | Qué habilita este permiso | Es lo que devuelven el catálogo y la matriz. Sin explicación se otorgan permisos por el nombre y se termina dando de más |
| `category` | VARCHAR(20) | No | Qué clase de acción es: `ver`, `crear`, `editar`, `gestionar`, `desactivar_anular` o `acciones_especiales` (D-118; `permissions_category_ck`) | Ordena la matriz dentro de cada módulo: quien asigna encuentra juntos los permisos que solo leen y aparte las excepciones controladas. No hay "eliminar", porque nada se borra |

**Relaciones.** `permissions` no apunta a nadie: es un catálogo fijo que carga `V1__baseline.sql`. Le apuntan `role_permissions`, `permission_incompatibilities`, dos veces (D-119, más abajo), y `status_change_reasons.requires_permission_id`, el permiso que exige un camino de estado. `role_permissions` es la tabla intermedia que une roles con permisos, con su historia (D-96):

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `role_id` | BIGINT FK → `roles` | No | El rol | |
| `permission_id` | BIGINT FK → `permissions` | No | El permiso que incluye | |
| `granted_at` | TIMESTAMPTZ | No | Desde cuándo lo incluye | |
| `granted_by` | BIGINT FK → `users` | No | Quién lo marcó; `SYSTEM` en la semilla | Lo autorizado tiene responsable, como una asignación (§5.7) |
| `revoked_at` | TIMESTAMPTZ | Sí | Desde cuándo dejó de incluirlo. Vacío = vigente | Desmarcar un permiso no borra la fila: nada se borra, y se puede saber qué permitía un rol en una fecha pasada |
| `revoked_by` | BIGINT FK → `users` | Sí | Quién lo desmarcó | |

Un rol incluye un permiso a lo sumo una vez mientras está vigente (`role_permissions_active_uq`, sobre `role_id` y `permission_id` de las filas sin `revoked_at`). `revoked_at` y `revoked_by` van juntos (`role_permissions_revocation_ck`).

**Restricciones y acceso.** `permissions` tiene `public_id` único, sin `company_id` ni Row Level Security, y la cuenta de la aplicación solo la lee (`SELECT`). `role_permissions` no tiene `public_id`; tiene Row Level Security forzada: se leen los permisos de un rol que quien pregunta ve (§5.5), y se insertan y modifican solo los de un rol que puede editar —uno general, con el alcance `SYSTEM`; uno de una empresa, con un alcance que la alcanza—, las mismas condiciones de `roles_update` (`V3__mark_a_role_only_where_it_may_be_edited.sql`). La cuenta de la aplicación tiene `SELECT`, `INSERT` y `UPDATE`, sin `DELETE`.

**El catálogo** (D-95, D-117, D-130, D-139, D-149, D-287, D-288). Ciento treinta permisos, uno por fila de la tabla siguiente, los que carga `V1__baseline.sql`; la descripción es la que guarda la base. Once son códigos retirados —los ocho `gestionar_*` de `catalogos`, `configuracion` y `seguridad`, partidos en ver, crear, editar y desactivar, y `compras.gestionar_proveedores`, `compras.gestionar_plantillas` y `compras.gestionar_ordenes`— (`PermissionCodes.Security.RETIRED`): ninguna ruta los pide, el catálogo y la matriz de la API no los devuelven, una copia de un rol no los lleva y ningún rol los tiene vigentes; la semilla los guarda desmarcados en `SUPERADMIN`, `ADMIN_EMPRESA` y `OPERACIONES`, con su `revoked_at` (D-130). Cada uno lleva su categoría (D-118): "ver" es una lectura; "crear", "editar" y "desactivar_anular" hacen solo eso; "gestionar" junta varias operaciones de una pantalla; "acciones_especiales" son las excepciones controladas y los hechos con nombre propio, que se dan por separado.

| code | module | category | description |
|---|---|---|---|
| `catalogos.ver` | catalogos | ver | Leer monedas, tipos de cambio, países, divisiones, documentos tributarios, catálogos de flota, estados y motivos, documentos del vehículo |
| `catalogos.gestionar_generales` | catalogos | gestionar | Monedas, países y sus escalones, divisiones, tipos de documento tributario |
| `catalogos.crear_monedas` | catalogos | crear | Crear monedas |
| `catalogos.editar_monedas` | catalogos | editar | Corregir una moneda. El código ISO no cambia |
| `catalogos.desactivar_monedas` | catalogos | desactivar_anular | Activar o desactivar una moneda |
| `catalogos.crear_paises` | catalogos | crear | Crear un país |
| `catalogos.editar_paises` | catalogos | editar | Corregir un país, sus escalones, divisiones y documentos tributarios |
| `catalogos.desactivar_paises` | catalogos | desactivar_anular | Activar o desactivar un país, una división o un documento tributario |
| `catalogos.gestionar_flota` | catalogos | gestionar | Tipos de vehículo, marcas y modelos, colores, equipamiento |
| `catalogos.crear_tipos_vehiculo` | catalogos | crear | Crear tipos de vehículo |
| `catalogos.editar_tipos_vehiculo` | catalogos | editar | Corregir un tipo de vehículo. El código queda fijo desde el alta |
| `catalogos.desactivar_tipos_vehiculo` | catalogos | desactivar_anular | Activar o desactivar un tipo de vehículo |
| `catalogos.crear_marcas_y_modelos` | catalogos | crear | Crear marcas de vehículo y modelos |
| `catalogos.editar_marcas_y_modelos` | catalogos | editar | Corregir una marca o un modelo. El tipo queda fijo si ya tiene unidades |
| `catalogos.desactivar_marcas_y_modelos` | catalogos | desactivar_anular | Activar o desactivar una marca o un modelo |
| `catalogos.crear_colores` | catalogos | crear | Crear colores |
| `catalogos.editar_colores` | catalogos | editar | Corregir un color |
| `catalogos.desactivar_colores` | catalogos | desactivar_anular | Activar o desactivar un color |
| `catalogos.crear_equipamiento` | catalogos | crear | Crear tipos de equipamiento |
| `catalogos.editar_equipamiento` | catalogos | editar | Corregir un tipo de equipamiento |
| `catalogos.desactivar_equipamiento` | catalogos | desactivar_anular | Activar o desactivar un tipo de equipamiento |
| `catalogos.gestionar_estados` | catalogos | gestionar | Estados del vehículo, motivos y caminos con el permiso que exige cada uno, tipos de documento del vehículo |
| `catalogos.crear_estados` | catalogos | crear | Crear estados del vehículo y motivos de cambio |
| `catalogos.editar_estados` | catalogos | editar | Corregir un estado o un motivo, su tolerancia y el permiso del camino |
| `catalogos.desactivar_estados` | catalogos | desactivar_anular | Activar o desactivar un estado o un motivo |
| `catalogos.crear_tipos_documento` | catalogos | crear | Registrar tipos de documento del vehículo |
| `catalogos.editar_tipos_documento` | catalogos | editar | Corregir tipos de documento del vehículo; el código TIVE no se corrige. Configura también los requisitos de equipamiento: a qué tipos de vehículo aplica cada equipo y qué exige (§11.4) |
| `catalogos.desactivar_tipos_documento` | catalogos | desactivar_anular | Activar y desactivar tipos de documento del vehículo |
| `catalogos.registrar_tipo_cambio` | catalogos | crear | Registrar la tasa de un día que todavía no la tiene |
| `catalogos.corregir_tipo_cambio` | catalogos | acciones_especiales | Corregir una tasa ya registrada, con motivo |
| `configuracion.ver_estructura` | configuracion | ver | Empresas, sedes, marcas comerciales y ubicaciones del alcance |
| `configuracion.gestionar_empresas` | configuracion | gestionar | Crear y editar empresas, corregir su documento, activarlas y desactivarlas |
| `configuracion.crear_empresas` | configuracion | crear | Crear empresas |
| `configuracion.editar_empresas` | configuracion | editar | Corregir una empresa, su documento y su dirección fiscal |
| `configuracion.desactivar_empresas` | configuracion | desactivar_anular | Activar o desactivar una empresa |
| `configuracion.gestionar_sedes_y_marcas` | configuracion | gestionar | Sedes y marcas comerciales, con sus direcciones y su estado |
| `configuracion.crear_sedes` | configuracion | crear | Crear sedes |
| `configuracion.editar_sedes` | configuracion | editar | Corregir una sede y su dirección |
| `configuracion.desactivar_sedes` | configuracion | desactivar_anular | Activar o desactivar una sede |
| `configuracion.crear_cuentas_bancarias` | configuracion | crear | Registrar las cuentas bancarias de la empresa |
| `configuracion.editar_cuentas_bancarias` | configuracion | editar | Corregir las cuentas bancarias de la empresa |
| `configuracion.desactivar_cuentas_bancarias` | configuracion | desactivar_anular | Activar y desactivar las cuentas bancarias de la empresa |
| `configuracion.crear_areas` | configuracion | crear | Registrar las áreas de la empresa |
| `configuracion.editar_areas` | configuracion | editar | Corregir el código y el nombre de las áreas de la empresa |
| `configuracion.desactivar_areas` | configuracion | desactivar_anular | Activar y desactivar las áreas de la empresa |
| `configuracion.crear_marcas_comerciales` | configuracion | crear | Crear marcas comerciales |
| `configuracion.editar_marcas_comerciales` | configuracion | editar | Corregir una marca comercial |
| `configuracion.desactivar_marcas_comerciales` | configuracion | desactivar_anular | Activar o desactivar una marca comercial |
| `configuracion.gestionar_ubicaciones` | configuracion | gestionar | Ubicaciones, con sus direcciones y su estado |
| `configuracion.crear_ubicaciones` | configuracion | crear | Crear ubicaciones |
| `configuracion.editar_ubicaciones` | configuracion | editar | Corregir una ubicación y su dirección |
| `configuracion.desactivar_ubicaciones` | configuracion | desactivar_anular | Activar o desactivar una ubicación |
| `configuracion.ver_colaboradores` | configuracion | ver | La fila mínima de cada colaborador: nombre, puesto, sede y si está activo |
| `configuracion.ver_datos_personales_colaboradores` | configuracion | ver | Documento, teléfono y foto, y la exportación de colaboradores |
| `stock.ver` | stock | ver | Inventario y ficha de la unidad: datos, historial, lecturas, documentos, equipos, llaves y cesiones; vencidas; habilitación. Sin costos |
| `stock.ver_costos` | stock | ver | El costo visto desde la unidad: valor de factura, notas de crédito y valor del vehículo, la columna de costo del exportable y sus indicadores |
| `stock.crear_vehiculo` | stock | crear | Dar de alta una unidad |
| `stock.editar_vehiculo` | stock | editar | Color, motor, año, marca comercial, ubicación actual |
| `stock.cambiar_estado` | stock | acciones_especiales | Recorrer un camino que no exige un permiso propio |
| `stock.habilitar` | stock | acciones_especiales | El camino En habilitación → Disponible |
| `stock.vender` | stock | acciones_especiales | El camino Disponible → Contrato firmado |
| `stock.entregar` | stock | acciones_especiales | El camino Contrato firmado → Activo |
| `stock.atender_en_taller` | stock | acciones_especiales | Los caminos de taller: Mecánica, Siniestro y Puesta a punto |
| `stock.recuperar` | stock | acciones_especiales | Los caminos de recuperación y de salida de la flota: Custodia, Robado, Pérdida total, En traspaso e Inactivo; y el traspaso de la unidad que salió |
| `stock.registrar_kilometraje` | stock | crear | Lecturas de taller, entrega, devolución y manuales |
| `stock.registrar_sustitucion_odometro` | stock | acciones_especiales | El cambio de tablero, el hecho distinto que admite que la siguiente lectura sea menor |
| `stock.anular_lectura_kilometraje` | stock | desactivar_anular | Anular una lectura de kilometraje escrita de más, con su motivo |
| `stock.corregir_placa` | stock | acciones_especiales | Corregir una placa ya registrada, con motivo |
| `stock.corregir_vin` | stock | acciones_especiales | Corregir un VIN ya registrado, con motivo |
| `stock.anular_vehiculo` | stock | desactivar_anular | Anular una unidad que no debió existir: con valor cero, sin contratos y sin una cesión abierta |
| `stock.cargar_migracion_inicial` | stock | acciones_especiales | La carga del Excel que da de alta unidades |
| `stock.crear_equipamiento` | stock | crear | Registrar equipamiento en almacén |
| `stock.editar_equipamiento` | stock | editar | Corregir datos técnicos, SIM, firmware, sede o proveedor de un equipamiento |
| `stock.cambiar_estado_equipamiento` | stock | acciones_especiales | Enviar equipamiento a mantenimiento, reactivarlo o darlo de baja |
| `stock.ingresar_equipamiento` | stock | editar | Registrar el ingreso de un equipo comprado: su ubicación y sus identificadores |
| `compras.ver` | compras | ver | Proveedores, órdenes, facturas y notas de crédito, con sus importes |
| `compras.gestionar_proveedores` | compras | gestionar | Crear y editar proveedores, con su dirección y su estado |
| `compras.crear_proveedores` | compras | crear | Registrar proveedores |
| `compras.editar_proveedores` | compras | editar | Corregir un proveedor y su domicilio |
| `compras.desactivar_proveedores` | compras | desactivar_anular | Activar o desactivar un proveedor |
| `compras.gestionar_plantillas` | compras | gestionar | Plantillas de orden de compra |
| `compras.gestionar_ordenes` | compras | gestionar | Crear, editar el borrador, enviar, cerrar a mano y anular órdenes |
| `compras.crear_plantillas` | compras | crear | Registrar plantillas de orden de compra, con su logo y su firma |
| `compras.editar_plantillas` | compras | editar | Corregir una plantilla, su atención y sus archivos |
| `compras.desactivar_plantillas` | compras | desactivar_anular | Activar o desactivar una plantilla |
| `compras.crear_ordenes` | compras | crear | Crear una orden de compra en borrador, que recibe su número |
| `compras.editar_ordenes` | compras | editar | Corregir el borrador de una orden: proveedor, contacto, moneda, condiciones, líneas y descuento |
| `compras.enviar_ordenes` | compras | acciones_especiales | Enviar la orden al proveedor; su PDF queda fijo como documento de la orden |
| `compras.cumplir_ordenes` | compras | acciones_especiales | Dar por cumplida a mano una orden enviada |
| `compras.anular_ordenes` | compras | desactivar_anular | Anular una orden en borrador o enviada |
| `compras.registrar_factura` | compras | crear | Registrar una factura de compra con sus líneas |
| `compras.registrar_factura_antigua` | compras | acciones_especiales | Una factura de más de veinte días |
| `compras.anular_factura` | compras | desactivar_anular | Anular un comprobante completo |
| `compras.registrar_nota_credito` | compras | crear | Registrar y anular una nota de crédito y su reparto; la línea que queda en cero se anula y, con «anulación de unidad», también la unidad |
| `compras.asignar_area` | compras | editar | Dar su área a las órdenes y las facturas de compra generales, y cambiarla a otra área o a general, con sus facturas, notas y pagos |
| `pagos.ver` | pagos | ver | Pagos, aplicaciones, imputaciones y el saldo con cada proveedor, con sus importes |
| `pagos.registrar_pago` | pagos | crear | Registrar, aplicar e imputar un pago |
| `pagos.anular_pago` | pagos | desactivar_anular | Anular un pago mal registrado |
| `habilitacion.registrar_hitos` | habilitacion | editar | Ingreso físico, inmatriculación y el primer registro de la placa |
| `habilitacion.gestionar_documentos` | habilitacion | gestionar | Cargar los documentos del vehículo |
| `habilitacion.gestionar_equipos` | habilitacion | gestionar | Instalar y retirar equipamiento |
| `habilitacion.gestionar_llaves` | habilitacion | gestionar | Registrar las llaves y dónde están |
| `habilitacion.cargar_archivo_sat` | habilitacion | acciones_especiales | La declaración del impuesto vehicular |
| `habilitacion.ver_cargas` | habilitacion | ver | Las cargas de archivos y sus errores |
| `fondos.ver` | fondos | ver | Ver fondos y las cesiones |
| `fondos.crear_fondos` | fondos | crear | Crear fondos |
| `fondos.editar_fondos` | fondos | editar | Corregir el nombre, el tipo y, mientras ninguna cesión lo use, el código de un fondo |
| `fondos.desactivar_fondos` | fondos | desactivar_anular | Activar o desactivar un fondo |
| `fondos.registrar_cesion` | fondos | acciones_especiales | Ceder una unidad a un fondo o cerrar la cesión |
| `fondos.cargar_archivo_garantia` | fondos | acciones_especiales | El archivo de garantía mobiliaria |
| `bitacora.ver` | bitacora | ver | La bitácora de cambios de la empresa |
| `reportes.ver` | reportes | ver | Exportable de stock, indicadores, brecha de días y diferencia por inicial |
| `seguridad.ver_cuentas` | seguridad | ver | Leer y exportar las cuentas: todas con alcance sistema; con una empresa, las de sus colaboradores |
| `seguridad.ver_roles` | seguridad | ver | Leer los roles, el catálogo de permisos y la matriz: los del sistema, los generales y los de una empresa donde actúa |
| `seguridad.dar_acceso` | seguridad | crear | Crear la cuenta de un colaborador, que activa con un código enviado a su correo, o vincularlo a la que ya tiene; solo con alcance sistema |
| `seguridad.gestionar_colaboradores` | seguridad | gestionar | Registrar y modificar colaboradores, en la empresa o la sede de la asignación |
| `seguridad.registrar_colaboradores` | seguridad | crear | Registrar colaboradores, en la empresa o la sede de la asignación |
| `seguridad.modificar_colaboradores` | seguridad | editar | Modificar colaboradores, en la empresa o la sede de la asignación |
| `seguridad.gestionar_roles` | seguridad | gestionar | Crear, copiar, editar, activar y desactivar roles propios y marcar sus permisos; solo con alcance sistema |
| `seguridad.crear_roles` | seguridad | crear | Crear y copiar roles propios; solo con alcance sistema |
| `seguridad.editar_roles` | seguridad | editar | Renombrar un rol propio y su descripción; solo con alcance sistema |
| `seguridad.desactivar_roles` | seguridad | desactivar_anular | Activar o desactivar un rol propio; solo con alcance sistema |
| `seguridad.marcar_permisos_de_roles` | seguridad | acciones_especiales | Marcar los permisos de un rol propio; solo con alcance sistema |
| `seguridad.bloquear_cuentas` | seguridad | desactivar_anular | Bloquear cuentas, levantar o cancelar sus bloqueos y leerlos; solo con alcance sistema |
| `seguridad.registrar_salidas_y_regresos` | seguridad | acciones_especiales | Registrar la salida y el regreso de un colaborador, en la empresa o la sede de la asignación |
| `seguridad.asignar_roles` | seguridad | acciones_especiales | Otorgar y retirar roles y leer las asignaciones de una cuenta; solo con alcance sistema |
| `seguridad.restablecer_contrasenas` | seguridad | acciones_especiales | Enviar a otra cuenta el enlace para restablecer su contraseña; solo con alcance sistema |
| `seguridad.confirmar_vinculo` | seguridad | acciones_especiales | Vincular la cuenta de otra persona, o una sin colaborador, después de ver a sus titulares; solo del superadministrador |
| `seguridad.desvincular_cuentas` | seguridad | acciones_especiales | Deshacer el vínculo equivocado de un colaborador con su cuenta; solo del superadministrador |
| `seguridad.asignar_roles_sin_tenerlos` | seguridad | acciones_especiales | Otorgar roles no reservados cuyos permisos no se tienen; solo del administrador de accesos |

En total, ciento treinta: catorce de ver, veintiocho de crear, veinticinco de editar, catorce de gestionar, veinticuatro de desactivar o anular y veinticinco de acciones especiales. De gestionar quedan los once retirados y los tres de la habilitación (`habilitacion.gestionar_documentos`, `habilitacion.gestionar_equipos` y `habilitacion.gestionar_llaves`).

**Quién pide cada permiso.** Cada ruta pide su permiso con `@PermissionRequired`, que exige la autoridad `PERM_<código>` que `iam` da por cada permiso de los roles vigentes de la cuenta, o la de su `or` cuando la ruta sirve a dos escrituras; dónde actúa lo decide después el servicio con la asignación que lo trae (§5.8). Las constantes están en `PermissionCodes` (`shared`), salvo las de los cuatro permisos que solo nombra un camino de estado —`stock.habilitar`, `stock.vender`, `stock.entregar` y `stock.atender_en_taller`—, que el camino lee del catálogo como dato. Seis no los pide una anotación sino el servicio, con la asignación: `stock.cambiar_estado` (el permiso de un camino que no nombra otro), `stock.registrar_kilometraje`, `stock.registrar_sustitucion_odometro`, `compras.registrar_factura_antigua`, `seguridad.confirmar_vinculo` y `seguridad.asignar_roles_sin_tenerlos`.

Las cuentas, los accesos, los colaboradores y los roles tienen sus permisos en el catálogo, como todo lo demás (D-117): ninguna operación pide un rol.

**La matriz** (D-95). Lo que incluye cada rol del sistema. SA = `SUPERADMIN` · AA = `ADMIN_ACCESOS` · AE = `ADMIN_EMPRESA` · OP = `OPERACIONES` · CO = `CONTABILIDAD` · AV = `ASESOR_VENTAS` · TA = `TALLER`.

| Permiso | SA | AA | AE | OP | CO | AV | TA |
|---|---|---|---|---|---|---|---|
| `catalogos.ver` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| `catalogos.gestionar_generales` | | | | | | | |
| `catalogos.crear_monedas` | ✔ | | | | | | |
| `catalogos.editar_monedas` | ✔ | | | | | | |
| `catalogos.desactivar_monedas` | ✔ | | | | | | |
| `catalogos.crear_paises` | ✔ | | | | | | |
| `catalogos.editar_paises` | ✔ | | | | | | |
| `catalogos.desactivar_paises` | ✔ | | | | | | |
| `catalogos.gestionar_flota` | | | | | | | |
| `catalogos.crear_tipos_vehiculo` | ✔ | | | | | | |
| `catalogos.editar_tipos_vehiculo` | ✔ | | | | | | |
| `catalogos.desactivar_tipos_vehiculo` | ✔ | | | | | | |
| `catalogos.crear_marcas_y_modelos` | ✔ | | | | | | |
| `catalogos.editar_marcas_y_modelos` | ✔ | | | | | | |
| `catalogos.desactivar_marcas_y_modelos` | ✔ | | | | | | |
| `catalogos.crear_colores` | ✔ | | | | | | |
| `catalogos.editar_colores` | ✔ | | | | | | |
| `catalogos.desactivar_colores` | ✔ | | | | | | |
| `catalogos.crear_equipamiento` | ✔ | | | | | | |
| `catalogos.editar_equipamiento` | ✔ | | | | | | |
| `catalogos.desactivar_equipamiento` | ✔ | | | | | | |
| `catalogos.gestionar_estados` | | | | | | | |
| `catalogos.crear_estados` | ✔ | | | | | | |
| `catalogos.editar_estados` | ✔ | | | | | | |
| `catalogos.desactivar_estados` | ✔ | | | | | | |
| `catalogos.crear_tipos_documento` | ✔ | | | | | | |
| `catalogos.editar_tipos_documento` | ✔ | | | | | | |
| `catalogos.desactivar_tipos_documento` | ✔ | | | | | | |
| `catalogos.registrar_tipo_cambio` | ✔ | | | | | | |
| `catalogos.corregir_tipo_cambio` | ✔ | | | | | | |
| `configuracion.ver_estructura` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| `configuracion.gestionar_empresas` | | | | | | | |
| `configuracion.crear_empresas` | ✔ | | | | | | |
| `configuracion.editar_empresas` | ✔ | | | | | | |
| `configuracion.desactivar_empresas` | ✔ | | | | | | |
| `configuracion.gestionar_sedes_y_marcas` | | | | | | | |
| `configuracion.crear_sedes` | ✔ | | | | | | |
| `configuracion.editar_sedes` | ✔ | | | | | | |
| `configuracion.desactivar_sedes` | ✔ | | | | | | |
| `configuracion.crear_cuentas_bancarias` | ✔ | | ✔ | | | | |
| `configuracion.editar_cuentas_bancarias` | ✔ | | ✔ | | | | |
| `configuracion.desactivar_cuentas_bancarias` | ✔ | | ✔ | | | | |
| `configuracion.crear_areas` | ✔ | | ✔ | | | | |
| `configuracion.editar_areas` | ✔ | | ✔ | | | | |
| `configuracion.desactivar_areas` | ✔ | | ✔ | | | | |
| `configuracion.crear_marcas_comerciales` | ✔ | | | | | | |
| `configuracion.editar_marcas_comerciales` | ✔ | | | | | | |
| `configuracion.desactivar_marcas_comerciales` | ✔ | | | | | | |
| `configuracion.gestionar_ubicaciones` | | | | | | | |
| `configuracion.crear_ubicaciones` | ✔ | | | | | | |
| `configuracion.editar_ubicaciones` | ✔ | | | | | | |
| `configuracion.desactivar_ubicaciones` | ✔ | | | | | | |
| `configuracion.ver_colaboradores` | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ | ✔ |
| `configuracion.ver_datos_personales_colaboradores` | ✔ | ✔ | ✔ | | | | |
| `stock.ver` | ✔ | | ✔ | ✔ | ✔ | ✔ | ✔ |
| `stock.ver_costos` | ✔ | | ✔ | | ✔ | | |
| `stock.crear_vehiculo` | ✔ | | ✔ | ✔ | | | |
| `stock.editar_vehiculo` | ✔ | | ✔ | ✔ | | | |
| `stock.cambiar_estado` | ✔ | | ✔ | ✔ | | | |
| `stock.habilitar` | ✔ | | ✔ | ✔ | | | |
| `stock.vender` | ✔ | | ✔ | | | ✔ | |
| `stock.entregar` | ✔ | | ✔ | | | ✔ | |
| `stock.atender_en_taller` | ✔ | | ✔ | ✔ | | | ✔ |
| `stock.recuperar` | ✔ | | ✔ | | | | |
| `stock.registrar_kilometraje` | ✔ | | ✔ | ✔ | | ✔ | ✔ |
| `stock.registrar_sustitucion_odometro` | ✔ | | ✔ | | | | ✔ |
| `stock.anular_lectura_kilometraje` | ✔ | | ✔ | | | | |
| `stock.corregir_placa` | ✔ | | ✔ | | | | |
| `stock.corregir_vin` | ✔ | | ✔ | | | | |
| `stock.anular_vehiculo` | ✔ | | ✔ | | | | |
| `stock.cargar_migracion_inicial` | ✔ | | ✔ | | | | |
| `stock.crear_equipamiento` | ✔ | | ✔ | ✔ | | | |
| `stock.editar_equipamiento` | ✔ | | ✔ | ✔ | | | |
| `stock.cambiar_estado_equipamiento` | ✔ | | ✔ | ✔ | | | |
| `stock.ingresar_equipamiento` | ✔ | | ✔ | ✔ | | | |
| `compras.ver` | ✔ | | ✔ | ✔ | ✔ | | |
| `compras.gestionar_proveedores` | | | | | | | |
| `compras.crear_proveedores` | ✔ | | ✔ | ✔ | | | |
| `compras.editar_proveedores` | ✔ | | ✔ | ✔ | | | |
| `compras.desactivar_proveedores` | ✔ | | ✔ | ✔ | | | |
| `compras.gestionar_plantillas` | | | | | | | |
| `compras.gestionar_ordenes` | | | | | | | |
| `compras.crear_plantillas` | ✔ | | ✔ | | | | |
| `compras.editar_plantillas` | ✔ | | ✔ | | | | |
| `compras.desactivar_plantillas` | ✔ | | ✔ | | | | |
| `compras.crear_ordenes` | ✔ | | ✔ | ✔ | | | |
| `compras.editar_ordenes` | ✔ | | ✔ | ✔ | | | |
| `compras.enviar_ordenes` | ✔ | | ✔ | ✔ | | | |
| `compras.cumplir_ordenes` | ✔ | | ✔ | ✔ | | | |
| `compras.anular_ordenes` | ✔ | | ✔ | ✔ | | | |
| `compras.registrar_factura` | ✔ | | ✔ | ✔ | ✔ | | |
| `compras.registrar_factura_antigua` | ✔ | | ✔ | | ✔ | | |
| `compras.anular_factura` | ✔ | | ✔ | | ✔ | | |
| `compras.registrar_nota_credito` | ✔ | | ✔ | | ✔ | | |
| `compras.asignar_area` | ✔ | | | | | | |
| `pagos.ver` | ✔ | | ✔ | | ✔ | | |
| `pagos.registrar_pago` | ✔ | | ✔ | | ✔ | | |
| `pagos.anular_pago` | ✔ | | ✔ | | ✔ | | |
| `habilitacion.registrar_hitos` | ✔ | | ✔ | ✔ | | | |
| `habilitacion.gestionar_documentos` | ✔ | | ✔ | ✔ | | | |
| `habilitacion.gestionar_equipos` | ✔ | | ✔ | ✔ | | | ✔ |
| `habilitacion.gestionar_llaves` | ✔ | | ✔ | ✔ | | | ✔ |
| `habilitacion.cargar_archivo_sat` | ✔ | | ✔ | | | | |
| `habilitacion.ver_cargas` | ✔ | | ✔ | ✔ | ✔ | | |
| `fondos.ver` | ✔ | | ✔ | | ✔ | | |
| `fondos.crear_fondos` | ✔ | | ✔ | | | | |
| `fondos.editar_fondos` | ✔ | | ✔ | | | | |
| `fondos.desactivar_fondos` | ✔ | | ✔ | | | | |
| `fondos.registrar_cesion` | ✔ | | ✔ | | ✔ | | |
| `fondos.cargar_archivo_garantia` | ✔ | | ✔ | | ✔ | | |
| `bitacora.ver` | ✔ | | ✔ | | | | |
| `reportes.ver` | ✔ | | ✔ | ✔ | ✔ | | |
| `seguridad.ver_cuentas` | ✔ | ✔ | ✔ | | | | |
| `seguridad.ver_roles` | ✔ | ✔ | ✔ | | | | |
| `seguridad.dar_acceso` | ✔ | ✔ | | | | | |
| `seguridad.gestionar_colaboradores` | | | | | | | |
| `seguridad.registrar_colaboradores` | ✔ | | ✔ | | | | |
| `seguridad.modificar_colaboradores` | ✔ | | ✔ | | | | |
| `seguridad.gestionar_roles` | | | | | | | |
| `seguridad.crear_roles` | ✔ | | | | | | |
| `seguridad.editar_roles` | ✔ | | | | | | |
| `seguridad.desactivar_roles` | ✔ | | | | | | |
| `seguridad.marcar_permisos_de_roles` | ✔ | | | | | | |
| `seguridad.bloquear_cuentas` | ✔ | ✔ | | | | | |
| `seguridad.registrar_salidas_y_regresos` | ✔ | | ✔ | | | | |
| `seguridad.asignar_roles` | ✔ | ✔ | | | | | |
| `seguridad.restablecer_contrasenas` | ✔ | ✔ | | | | | |
| `seguridad.confirmar_vinculo` | ✔ | | | | | | |
| `seguridad.desvincular_cuentas` | ✔ | | | | | | |
| `seguridad.asignar_roles_sin_tenerlos` | | ✔ | | | | | |

La carga `V1__baseline.sql`, firmada por `SYSTEM` (D-95, D-96): doscientas sesenta y dos marcas vigentes. Los once códigos retirados no tienen ninguna vigente (D-130).

Los tres de las áreas (D-287) están marcados en el superadministrador y el administrador de empresa. Leer las áreas es `configuracion.ver_estructura`, como las sedes, las marcas y las cuentas bancarias, y no suman pares incompatibles. En la matriz de Seguridad › Roles y permisos tienen su propia pantalla, «Áreas», en el grupo Administración, después de Cuentas bancarias, como la pestaña de la ficha de la empresa. Escriben las áreas solo por una asignación de toda la empresa y sin área (§6.2.2).

`compras.asignar_area` (D-288) está marcado solo en el superadministrador y no suma pares incompatibles. No basta el permiso: «Asignar área» y «Cambiar área» exigen además que una misma asignación de él actúe en toda la empresa, en todas las marcas y con acceso a todas las áreas. En la matriz va en el grupo Compras, fuera de sus pantallas, porque actúa a la vez sobre órdenes y facturas.

Cómo se lee cada rol: el superadministrador tiene todos los permisos vigentes salvo `seguridad.asignar_roles_sin_tenerlos`, porque "el acceso total es una excepción explícita evaluada con las mismas reglas" (§2.5) y porque es lo que le permite crear cualquier rol bajo la regla 1 de §5.5; otorga cualquier rol, también uno que incluya el permiso que no tiene, porque los reservados los otorga solo él y la regla 2 se aplica a los demás (D-121). El administrador de accesos lee la estructura de las empresas, sus colaboradores y los catálogos, porque lo necesita para dar acceso y fijar el alcance de un rol, y nada del negocio: "su trabajo es dar acceso, no registrar facturas" (D-56); de seguridad tiene siete permisos de las cuentas, los accesos y los roles, entre ellos la excepción a la regla 2 (D-120). El administrador de empresa hace todo lo operativo de su empresa, incluidas las excepciones controladas, y no escribe empresas, sedes, marcas, ubicaciones ni catálogos, que son del superadministrador (§5.2, D-43, §7), y sí escribe las cuentas bancarias y las áreas de su empresa (D-214, D-287); de seguridad, lee las cuentas y los roles y registra y modifica a sus colaboradores, y registra sus salidas y sus regresos. Operaciones compra y recibe unidades y las habilita; ve los importes de los documentos que registra, pero no el costo por unidad, y no registra facturas atrasadas. Contabilidad lleva el dinero: facturas, también las atrasadas, notas de crédito, pagos, fondos y los costos; no da de alta unidades a mano ni las mueve, aunque las que nacen con las facturas que registra quedan dadas de alta (D-153, D-163). El asesor de ventas ve el stock de toda la empresa (D-14) y, en su sede, firma contratos, entrega la unidad al cliente y registra las lecturas de entrega y devolución. El taller, en su sede, mueve unidades a taller y de vuelta, registra lecturas y sustituciones de odómetro y gestiona equipos y llaves. La entrega al cliente (`stock.entregar`) la registran el asesor de ventas, sobre las unidades de su sede (D-101), y el administrador de la empresa (D-238).

Contabilidad puede registrar facturas atrasadas y Operaciones no: es la excepción que pide la guía funcional, resuelta con un permiso en vez de con una condición escrita en el programa. La separación crear proveedor / pagar, o registrar unidad / anular, se cumple en esta matriz, pero es una propiedad de la semilla y no una regla: el diccionario separa funciones solo con los pares de seguridad de D-119 (abajo).

**Escribir exige leer** (D-134). Las pantallas de compras y sus lecturas —proveedores, plantillas y órdenes, con el PDF y la exportación— exigen `compras.ver` donde actúa quien pregunta: un permiso de escritura no las abre. Escribir sobre un registro que quien llama no lee con `compras.ver` responde como si no existiera, también uno de un área que su asignación no alcanza (D-288), y emitir una orden exige leer su plantilla y su proveedor. La respuesta de una escritura es lo que el comando guardó, sin volver a filtrar. Los fondos siguen la misma regla con `fondos.ver`. Las pantallas de los catálogos piden además una escritura: se abren con `catalogos.ver` y alguna escritura de esa pantalla, porque Catálogos se muestra a quien lo escribe, y un permiso de escritura solo no las abre (D-141). No es una regla de la matriz: los permisos de una cuenta son la suma de sus roles y asignaciones, así que un rol que marca una escritura sin `ver` se guarda igual, y quien solo tiene la escritura recibe la negativa de lo que no lee.

**Los pares incompatibles** (D-119). `permission_incompatibilities` guarda los pares de permisos que ningún rol propio incluye juntos y que ninguna cuenta junta entre sus roles vigentes, en ninguna empresa. Quien registra a los colaboradores no es quien les da acceso: así nadie inventa un colaborador y le da acceso (D-57).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `permission_a_id` | BIGINT FK → `permissions` | No | Uno de los dos permisos del par | — |
| `permission_b_id` | BIGINT FK → `permissions` | No | El otro. Siempre el de identificador mayor (`CHECK (permission_a_id < permission_b_id)`) | Un par se guarda una sola vez, en un solo orden, y el `UNIQUE` lo detecta repetido |

Tiene además un identificador interno (`id`), que esta tabla no lista, como no lo listan las demás; el `UNIQUE` es `permission_incompatibilities_pair_uq` y el `CHECK`, `permission_incompatibilities_order_ck`, con un índice por `permission_b_id`.

Es un catálogo del sistema, como `permissions`: lo carga `V1__baseline.sql` y la cuenta de la aplicación solo lo lee (`SELECT`); no lleva `public_id`, columnas de registro ni Row Level Security. Los veintiocho pares (D-119 y D-130), ✕ = no se juntan. Los siete de `gestionar_colaboradores` están en la tabla, pero como un código retirado no autoriza nada (D-130), la aplicación no los cuenta al revisar los pares, y la matriz de la API no los devuelve:

| Permiso | `seguridad.gestionar_colaboradores` | `seguridad.registrar_salidas_y_regresos` | `seguridad.registrar_colaboradores` | `seguridad.modificar_colaboradores` |
|---|---|---|---|---|
| `seguridad.dar_acceso` | ✕ | ✕ | ✕ | ✕ |
| `seguridad.asignar_roles` | ✕ | ✕ | ✕ | ✕ |
| `seguridad.bloquear_cuentas` | ✕ | ✕ | ✕ | ✕ |
| `seguridad.restablecer_contrasenas` | ✕ | ✕ | ✕ | ✕ |
| `seguridad.confirmar_vinculo` | ✕ | ✕ | ✕ | ✕ |
| `seguridad.desvincular_cuentas` | ✕ | ✕ | ✕ | ✕ |
| `seguridad.asignar_roles_sin_tenerlos` | ✕ | ✕ | ✕ | ✕ |

- **En un rol propio**, guardar o copiar uno que junta un par se rechaza (`ROLE_PERMISSIONS_INCOMPATIBLE`).
- **En una cuenta**, se suman los permisos de todos sus roles vigentes, en todas sus empresas, salvo los de sus asignaciones de `SUPERADMIN`: el superadministrador hace las dos cosas (D-57), y su matriz es la única de un rol vigente que junta pares. Otorgar un rol que dejaría a la cuenta con un par se rechaza (`ROLE_ASSIGNMENT_DUTIES_INCOMPATIBLE`), y también editar un rol de modo que alguno de sus titulares quede con uno (`ROLE_HOLDERS_DUTIES_INCOMPATIBLE`). Así `ADMIN_ACCESOS` y `ADMIN_EMPRESA` no se juntan, ni dos roles propios que los imiten.
- **Lo que lo sostiene en una carrera.** La base no ve dos asignaciones ni dos roles a la vez, así que lo revisa la aplicación, y para que dos operaciones simultáneas no lo burlen, marcar los permisos de un rol, crearlo como copia de otro, otorgar un rol, dar acceso, enviar el enlace para restablecer una contraseña y corregir el correo de una cuenta pendiente o reenviarle su código toman un mismo candado de transacción; marcar los permisos de un rol bloquea además cada cuenta titular, en orden de identificador.

**Reglas de negocio**

`role_permissions` dice qué permisos incluye cada rol, y conserva los que dejó de incluir (D-96).

**Por qué los permisos van uno por uno y no se resuelven con el rol.** La guía funcional exige que una factura con más de veinte días de antigüedad solo pueda registrarla un administrador. Si eso se programa como "solo si el rol es administrador", el día que contabilidad necesite hacerlo hay que modificar el programa y volver a instalarlo. Como permiso separado, es marcar una casilla. Lo mismo aplica a corregir una placa ya registrada, anular una unidad o cargar el archivo del SAT: son excepciones controladas y cada una debe poder darse por separado.

### 5.7 `user_roles` — Quién tiene qué rol y sobre qué
Aquí se responde la pregunta real: *esta persona, con este rol, sobre qué empresa o sede*.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `user_id` | BIGINT FK → `users` | No | A qué persona se le da el rol | — |
| `role_id` | BIGINT FK → `roles` | No | Qué rol se le da | Una persona puede tener varias filas aquí: uno o muchos roles a la vez |
| `scope_level` | VARCHAR(10) | No | Copia del alcance del rol: `SYSTEM`, `COMPANY` o `BRANCH` | Guardarlo aquí permite que el sistema verifique solo que los datos sean coherentes, sin depender de que el programa lo recuerde |
| `company_id` | BIGINT FK → `companies` | Sí | Sobre qué empresa aplica. Vacío si el rol alcanza todo el sistema | Es lo que hace que "Administrador" signifique administrador de una empresa y no de todas |
| `branch_id` | BIGINT FK → `branches` | Sí | Sobre qué sede aplica. Vacío salvo que el rol sea de sede | Permite que un asesor vea solo el local donde trabaja |
| `commercial_brand_id` | BIGINT FK → `commercial_brands` | Sí | Sobre qué marca aplica. **Vacío significa todas las marcas de esa empresa** | Permite que un asesor vea solo Lima Bikes y no Lizzo. Para darle dos marcas de tres, se crean dos filas |
| `area_id` | BIGINT FK → `areas` | Sí | Sobre qué área de la empresa aplica (D-287). **Vacío significa todas las áreas de esa empresa**, también las que se creen después | Permite que una compradora de Monitoreo trabaje solo lo de Monitoreo, porque compras separa por área (D-288). Para darle dos áreas de tres, se crean dos filas |
| `granted_at` | TIMESTAMPTZ | No | Cuándo se le dio el acceso | — |
| `granted_by` | BIGINT FK → `users` | Sí | Quién se lo dio | Primera pregunta de toda revisión de accesos: quién autorizó esto |
| `expires_at` | TIMESTAMPTZ | Sí | Momento en que caduca. Vacío significa que no caduca. Cuando la pantalla elige un día, caduca al empezar el día siguiente (D-87) | Para accesos temporales, como el de un auditor externo que necesita entrar un mes. Sin esto, el acceso queda vivo hasta que alguien se acuerde de retirarlo |
| `revoked_at` | TIMESTAMPTZ | Sí | Cuándo se le quitó. Vacío significa que lo tiene todavía | El acceso se retira, no se borra: hay que poder explicar qué permisos tenía una persona el día que hizo una operación |
| `revoked_by` | BIGINT FK → `users` | Sí | Quién se lo quitó: quien lo retiró, quien registró la salida que lo hizo caer, o `SYSTEM` cuando venció. Vacío mientras lo tenga. Obligatorio al retirar | Sin este dato se sabe quién dio el acceso pero no quién lo quitó, que es la mitad de la pregunta en una revisión de accesos, como en los bloqueos (§5.4). Con el administrador de accesos retirando roles en todas las empresas, la pregunta va a aparecer |
| `revocation_reason` | VARCHAR(20) | Sí | Por qué se retiró: `retiro` (alguien lo quitó), `caducidad` (venció), `baja_colaborador` (la persona salió de esa empresa) o `baja_cuenta` (la cuenta se bloqueó con motivo `baja`). Obligatorio al retirar | Distingue un acceso que alguien decidió quitar de uno que venció solo o que cayó por una salida. Sin él, los cuatro casos se ven iguales al revisar |

**Relaciones.** Es la tabla que une casi todo el bloque: apunta a `users` (tres veces: quién recibe el acceso, quién lo otorgó y quién lo retiró), a `roles`, a `companies`, a `branches`, a `commercial_brands` y a `areas`. No le apunta nadie.

**Restricciones y acceso.** `public_id` único. `user_roles_role_scope_fk`, hacia `roles (id, scope_level)`; `user_roles_branch_same_company_fk`, `user_roles_commercial_brand_same_company_fk` y `user_roles_area_same_company_fk`, cada una hacia la tabla de la sede, la marca o el área con `company_id`. `user_roles_scope_coherence_ck` (el alcance con su empresa y su sede), `user_roles_area_requires_company_ck`, y tres sobre el retiro: `revoked_at`, `revoked_by` y `revocation_reason` van juntos, y el motivo es uno de los cuatro. `user_roles_active_scope_uq`, único sobre `user_id`, `role_id`, `company_id`, `branch_id`, `commercial_brand_id` y `area_id` de las filas sin `revoked_at`, con los vacíos como iguales; índice por `company_id`. Row Level Security forzada: se leen las asignaciones de las empresas que alcanza la sesión, las de la propia cuenta y, con cualquier alcance, las de alcance sistema; se insertan y modifican las de las empresas que alcanza. La cuenta de la aplicación tiene `SELECT`, `INSERT` y `UPDATE`, sin `DELETE`. Se versiona en `data_versions` (§2.7).

**Rutas.** `GET /api/v1/users/{userId}/role-assignments` lista las asignaciones de una cuenta, vigentes y pasadas, de la última otorgada a la primera; `POST /api/v1/users/{userId}/role-assignments` otorga un rol y responde `201`, con la asignación o, si el cuerpo trae `areaIds`, con una por área; `POST /api/v1/role-assignments/{assignmentId}/revocation` la retira con motivo `retiro`. Las tres exigen `seguridad.asignar_roles` (más abajo).

#### Un usuario con acceso a dos empresas

El rol define **qué puede hacer** una persona; la asignación define **sobre qué**. Por eso el acceso a dos empresas no se configura en el rol: se otorga con dos filas en esta tabla.

| Persona | Rol | Sobre |
|---|---|---|
| Tere | Contabilidad | Millennium Perú |
| Tere | Contabilidad | Millennium Colombia |

Tere hace lo mismo en ambas, pero es un acceso por empresa. Si mañana deja de llevar la contabilidad de una, se retira esa fila y la otra queda intacta.

Nada obliga a que el rol sea el mismo en las dos:

| Persona | Rol | Sobre |
|---|---|---|
| Alejandro | Operaciones | Millennium Colombia |
| Alejandro | Asesor de ventas | Millennium Perú — sede San Isidro |

Hay entonces tres formas de dar acceso, y conviene no confundirlas:

| Se necesita | Cómo se hace | Qué pasa si mañana se crea una empresa nueva |
|---|---|---|
| Una empresa | Una fila | No la ve |
| Algunas empresas | Una fila por cada una | No la ve hasta que se le agregue una fila |
| Todas las empresas | Un rol de alcance global, una sola fila | La ve automáticamente |

Esa última columna es la diferencia real entre "todas las empresas de hoy" y "alcance global": el alcance global incluye las empresas que todavía no existen. Para un superadministrador eso es lo correcto; para un contador externo, casi nunca.

#### Limitar el acceso a una marca

Lizzo y Lima Bikes son marcas de la misma empresa, no empresas distintas (§6.3). Aun así, el acceso se puede limitar a una de ellas: la asignación lleva una marca opcional.

| Persona | Rol | Empresa | Marca |
|---|---|---|---|
| Asesor de motos | Asesor de ventas | Millennium Perú | Lima Bikes |
| Jefe comercial | Operaciones | Millennium Perú | *(vacío = todas)* |
| Coordinadora | Operaciones | Millennium Perú | Lizzo |
| Coordinadora | Operaciones | Millennium Perú | Lima Bikes |

Dejar la marca vacía significa **todas las marcas**, incluidas las que se creen después. Para dar dos marcas de tres, se crean dos filas, igual que con las empresas. Y vale la misma advertencia: dos filas explícitas no incluyen automáticamente una marca nueva; el campo vacío sí.

La marca es una dimensión aparte del alcance, no un escalón más. Por eso se puede combinar: un asesor puede estar limitado a la vez a una sede y a una marca.

#### Limitar el acceso a un área

Cada empresa tiene sus áreas, como Monitoreo o Habilitación (§6.2.2), y el acceso se puede limitar a una de ellas como a una marca: la asignación lleva un área opcional (D-287).

| Persona | Rol | Empresa | Área |
|---|---|---|---|
| Compradora de GPS | Operaciones | Millennium Perú | Monitoreo |
| Jefe de compras | Operaciones | Millennium Perú | *(vacío = todas)* |
| Coordinador | Operaciones | Millennium Perú | Monitoreo |
| Coordinador | Operaciones | Millennium Perú | Habilitación |

Dejar el área vacía significa **todas las áreas**, incluidas las que se creen después. Una persona con varias áreas tiene una fila por área, y otorgar el rol acepta varias a la vez: se crean todas en la misma operación, o ninguna si una falla. Vale la misma advertencia que con la marca: una fila por cada área de hoy no incluye un área nueva; el campo vacío sí.

El área es otra dimensión aparte, como la marca: se combina con la sede y con la marca, así que una asignación puede limitarse a la vez a una marca y a un área.

**Qué limita.** Solo compras separa por área (D-288): lo de un área lo leen y lo escriben las asignaciones de esa área y las que tienen todas; lo general, sin área, lo leen todas y lo escribe solo quien tiene todas (§2.5). Fuera de compras ninguna regla la mira: una asignación limitada a un área vale lo mismo que el mismo rol sin área, nunca más. Por eso la sesión cuenta las asignaciones con área en lo que actúa en toda la empresa y en cada marca —una persona limitada a Monitoreo sigue registrando un equipo del inventario— y dice además cada asignación con su sede, su marca y su área, para que una pantalla pregunte por una sola asignación lo que el backend pregunta por una (§5.8 regla 6; convenciones de la API, §9.1). El diálogo de otorgar ofrece una o varias áreas.

**Reglas de negocio**

Lo que el sistema impide por sí solo, sin depender del programa:

| Regla | Qué evita |
|---|---|
| El alcance guardado debe coincidir con el del rol | Que alguien invente un alcance distinto al que el rol permite |
| Rol de todo el sistema: sin empresa ni sede. De empresa: con empresa y sin sede. De sede: con ambas | Un superadministrador limitado a una tienda, o un asesor sin tienda asignada |
| La sede debe pertenecer a la empresa asignada | Dar acceso a la sede de otra empresa |
| La marca debe pertenecer a la empresa asignada | Dar acceso a una marca que no es de esa empresa |
| El área debe pertenecer a la empresa asignada | Dar acceso a un área de otra empresa |
| Un rol de alcance global no puede limitarse a una marca | Un superadministrador que en realidad solo ve una parte del sistema |
| Un área exige una empresa: un rol de alcance global no puede limitarse a un área | Lo mismo que con la marca: una llave compuesta se salta cuando la empresa está vacía, así que un `CHECK` propio lo impide (`user_roles_area_requires_company_ck`) |
| El mismo rol no se puede dar dos veces sobre lo mismo —la misma empresa, sede, marca y área—, mientras siga vigente. Sobre dos empresas distintas, o dos áreas distintas, sí | Asignaciones duplicadas que después nadie sabe cuál retirar, sin impedir que Tere tenga Contabilidad en dos empresas |

Lo que valida la aplicación, porque la base no puede verlo en una sola fila: para otorgar un rol de alcance empresa o sede, la cuenta debe estar vinculada a un colaborador activo de esa empresa; para uno de alcance sistema, a un colaborador activo de alguna empresa (§5.3; `422 ROLE_ASSIGNMENT_EMPLOYEE_REQUIRED`). La única excepción es el rol del primer superadministrador, que se otorga al arrancar (§5.2). Que la empresa, la sede, la marca y el área encajen con el nivel del rol lo revisa también antes de llegar a la base (`422 ROLE_ASSIGNMENT_SCOPE_MISMATCH`); una sede, una marca o un área de otra empresa responde `404`, y el mismo rol ya vigente sobre lo mismo, `409 ROLE_ASSIGNMENT_CONFLICT`.

También valida que la empresa, la sede, la marca y el área de una asignación nueva estén activas (D-84; `422 COMPANY_INACTIVE`, `BRANCH_INACTIVE`, `COMMERCIALBRAND_INACTIVE` o `AREA_INACTIVE`): un acceso nuevo no se otorga sobre un local cerrado, una marca retirada ni un área desactivada. Desactivar un área deja vigentes las asignaciones limitadas a ella, con su límite. Las asignaciones que ya existían sobre lo que se desactivó siguen vigentes y explicables.

También valida que un rol reservado nunca se limite a una marca (D-59, D-121; `422 ROLE_ASSIGNMENT_BRAND_NOT_ALLOWED`) ni a un área (D-287; `422 ROLE_ASSIGNMENT_AREA_NOT_ALLOWED`), y `ADMIN_EMPRESA` es uno de ellos. Administrar una empresa —registrar sus colaboradores, sus salidas y sus regresos— alcanza a la empresa entera, y un colaborador no pertenece a una marca. La base no puede verlo, porque lo que incluye el rol no está en la fila de la asignación. Los demás roles de empresa y de sede sí pueden limitarse a una marca, como el asesor de Lima Bikes; la API dice de cada rol si admite marca (`limitableToBrand`) y área (`limitableToArea`).

**La caducidad es un momento** (D-87). `expires_at` guarda el instante exacto en que el acceso deja de valer. Cuando la pantalla deja elegir un día, el acceso vale ese día completo y caduca al empezar el siguiente en la zona de la empresa, la de su país (§2.6), o en la de Lima para un rol de alcance sistema, igual que el fin excluido de un período `[inicio, fin)` (D-40): "vence el 31/12/2026" en una empresa de Perú se guarda como `2027-01-01T05:00:00Z`. Como es un momento, cambiar después la zona de una sede no mueve una caducidad ya guardada.

#### Quién otorga y retira roles

Otorgar y retirar roles exige `seguridad.asignar_roles` por una asignación de alcance sistema (D-117, D-122); la semilla lo da a dos roles del sistema (D-55, D-57):

| Quién | Qué roles otorga y retira | Sobre qué cuentas |
|---|---|---|
| Superadministrador | Cualquiera, también los reservados, sobre cualquier empresa, sede, marca o área (D-121, D-287) | Cualquiera, salvo `SYSTEM` y la suya |
| Administrador de accesos | Cualquiera que no sea reservado, aunque no tenga sus permisos (`seguridad.asignar_roles_sin_tenerlos`, D-120), sobre cualquier empresa, sede, marca o área | Cualquiera, salvo `SYSTEM`, la suya y las protegidas (§5.5) |
| Un rol propio general de alcance sistema con `seguridad.asignar_roles` | Los no reservados cuyos permisos tiene por asignaciones de alcance sistema (§5.5 reglas 1 y 2, D-122) | Cualquiera, salvo `SYSTEM`, la suya y las protegidas |
| Cualquier otro rol, también el administrador de empresa | Ninguno: no tiene el permiso, o lo tiene por un rol de empresa, donde no cuenta | — |

- Quien no puede otorgar el rol recibe `403 ACCESS_DENIED`. Retirar una asignación exige poder otorgarla: el administrador de accesos no retira un rol reservado. Retirar una ya retirada o caducada responde `422 ROLE_ASSIGNMENT_INACTIVE`.
- Nadie se otorga ni se retira roles a sí mismo, tampoco un superadministrador (D-70; `403 OWN_ACCOUNT_FORBIDDEN`), y `SYSTEM` no recibe roles (`422 BUSINESS_RULE_VIOLATION`).
- Quien otorga o retira tiene que estar vinculado a un colaborador activo (§5.2; `403 ACTOR_EMPLOYEE_REQUIRED`), y solo un superadministrador actúa sobre una cuenta protegida (`403 ACCOUNT_MANAGED_BY_SUPERADMIN`).
- El administrador de empresa no otorga roles, ni siquiera en su empresa: registra a las personas, y el acceso lo da otro (§5.3).
- **Separación de funciones** (D-119). Otorgar un rol que dejaría a la cuenta con las dos partes de un par incompatible, entre todos sus roles vigentes y en cualquier empresa, se rechaza (`422 ROLE_ASSIGNMENT_DUTIES_INCOMPATIBLE`), y el rechazo nombra los pares. Las asignaciones de `SUPERADMIN` no cuentan en esa suma. Así una cuenta no tiene a la vez `ADMIN_ACCESOS` y `ADMIN_EMPRESA`: si una persona pasa de un puesto al otro, primero se le retira el que tenía.
- **Un rol reservado exige contraseña propia** (D-72, D-121). Un rol reservado se otorga solo a una cuenta que ya eligió su contraseña: que cambió su provisional o se activó con su código (§5.4, D-255; si no, `422 ROLE_ASSIGNMENT_TEMPORARY_PASSWORD`). Mientras espera su activación tiene `must_change_password` encendido, como una provisional. El primer superadministrador no se otorga así: lo crea el arranque (§5.2).
- El mismo rol puede tenerse sobre dos empresas a la vez, como Tere; retirar uno no toca el otro.
- La segunda empresa de una persona la vincula el administrador de accesos: al dar acceso a su colaborador en la otra empresa con el mismo correo, el perfil se vincula a la cuenta que ya tiene, sin crear otra, siempre que la sigla y el número del documento sean los mismos (§5.3, D-82). Un superadministrador solo hace falta si la cuenta es protegida, si el documento no coincide o si la cuenta no tiene colaborador.

Estas dos reglas las valida la aplicación: la base no ve dos asignaciones a la vez ni la contraseña de la cuenta al guardar una asignación.

### 5.8 Cómo se resuelven los permisos

1. **Los permisos se suman.** Con varios roles, la persona puede hacer todo lo que permite cualquiera de ellos. No existen reglas que quiten permisos. Un sistema con permitir y quitar obliga a definir cuál manda, y a partir de ahí nadie puede saber qué puede hacer alguien sin revisar el programa.
2. **El alcance baja, nunca sube.** Un rol sobre una empresa alcanza todas sus sedes. Uno sobre todo el sistema alcanza todas las empresas. Nunca al revés.
3. **Consecuencia práctica:** como los permisos se suman, dar un rol amplio "por un rato" no se compensa dando además uno restringido. Los roles deben ser estrechos y combinables.
4. **Los accesos retirados dejan de valer**, pero se conservan para poder reconstruir quién podía hacer qué en una fecha pasada.
5. **Un acceso que caduca se cierra como si lo hubieran retirado** (D-64): un proceso automático, que corre cada 5 minutos por omisión (`IAM_ROLE_EXPIRY_CHECK_INTERVAL`), le pone como fecha de retiro la de su caducidad —no la del momento en que pasa el proceso—, con motivo `caducidad` y firmado por `SYSTEM`. Tiene que ser así y no quedar abierto con la fecha vencida, porque de lo contrario esa persona no podría recibir de nuevo el mismo acceso —el sistema lo vería como duplicado del que sigue abierto— y el auditor externo que vuelve el año siguiente quedaría fuera. El acceso deja de valer exactamente al caducar, sin esperar al proceso: lo vigente es lo que no está retirado y cuya caducidad no llegó. Si se otorga de nuevo el mismo rol sobre lo mismo antes de que pase el proceso, en ese momento se cierra la asignación vencida con esa misma llave, y solo esa.
6. **El permiso dice qué; la asignación dice dónde, también al leer** (D-99). Un permiso otorgado por un rol de sede actúa solo en esa sede —y lee toda la empresa, D-14—; por uno de empresa, en toda la empresa; por uno de alcance sistema, en todas. Las lecturas de recursos de empresa se filtran por el permiso y el alcance de la asignación que lo trae, no por la suma de las empresas que la cuenta alcanza con cualquier rol: un permiso que se tiene en Perú no abre lo mismo en Colombia. La frontera entre empresas (D-66) queda como piso. La marca y el área de la asignación acotan además lo que pertenece a una marca o a un área (D-102, D-287), y se preguntan junto con la empresa y la sede **en una misma asignación**: dos asignaciones no se suman, así que una de la marca X con todas las áreas y otra de todas las marcas limitada al área P no escriben un registro de la marca Y en el área Q. Fuera de compras ninguna regla mira el área; compras sí, en cada lectura y cada escritura de sus documentos (D-288).
7. **Las cuentas, los accesos, los colaboradores y los roles también van por permiso, con su alcance** (D-117, D-122). Los habilitan los dieciséis permisos `seguridad.*` no retirados de §5.6 (D-130). Los once de accesos y roles solo cuentan desde asignaciones de alcance sistema y solo se marcan en roles de alcance sistema; los tres de los colaboradores actúan en la empresa o la sede de su asignación, como cualquier permiso (regla 6); `ver_cuentas` y `ver_roles` leen según la suya. Lo que la separación de funciones separa no lo puede juntar un rol propio ni una cuenta, por los pares incompatibles (D-119), y lo que solo hace el superadministrador lo cuidan los roles reservados (D-121). Los límites sobre el destino —la propia cuenta, una cuenta protegida, `SYSTEM`, el último superadministrador— quedan fijos en el código, con sus políticas y sus códigos de error.

### 5.9 Semilla inicial y protección del acceso

El usuario `SYSTEM` (`system@millennium.ky`) es la única cuenta que carga `V1__baseline.sql`. No puede iniciar sesión —su `password_hash` es `!`, que ninguna contraseña produce— y figura como autor de lo que hacen los procesos automáticos, que no tienen sesión: el cierre de las asignaciones caducadas, el regreso automático de una unidad cuyo camino venció, el equipo que completa el fabricante; también de las marcas de la semilla, del primer superadministrador y su rol (§5.2) y de las cuentas del registro público. Sin él, esos registros quedarían sin autor. Lo que se carga con un archivo lo firma quien lo carga. Tampoco se vincula a un colaborador, no recibe roles, no se bloquea y no se le restablece la contraseña: no es una persona y nadie lo administra.

**Qué pasa automáticamente al registrar una baja.** El bloqueo con motivo `baja` lo crea solo el sistema, cuando se registra la salida del último colaborador activo de la cuenta o se desvincula la cuenta de él (§5.3, D-69); nadie lo abre ni lo cierra a mano. En la misma operación, el sistema revoca todas las asignaciones activas de esa persona, con motivo `baja_cuenta`, termina o cancela sus bloqueos de la línea laboral y cierra sus sesiones (§5.4). Son dos acciones distintas y las dos hacen falta: bloquear la cuenta corta el acceso en el momento, y retirar los roles evita que, si esa cuenta se reactiva algún día, la persona recupere de golpe todo lo que tenía. Automatizarlo es lo que impide que el segundo paso dependa de que alguien lo recuerde.

Nada se pierde al revocar: las asignaciones quedan con su fecha de retiro y se puede seguir explicando qué accesos tenía esa persona en cualquier fecha pasada.

Las vacaciones y las licencias funcionan al revés a propósito: ahí los roles **no** se tocan. Si se retiraran, al volver habría que devolvérselos y alguien olvidaría uno o daría uno de más. La persona regresa con exactamente los mismos accesos que tenía.

**Protección necesaria:** el sistema impide retirar el último superadministrador activo, ya sea quitándole el rol, bloqueando su cuenta, registrando la salida que la cierra o desvinculándola de su último colaborador activo. Sin ninguno, no hay forma de volver a entrar sin tocar la base a mano.

No basta con que quede otro hoy (D-65). Una operación que le quita, o le quitará, el rol a un superadministrador solo procede si queda otra cuenta que lo sea **de forma duradera**: con el rol `SUPERADMIN` vigente y sin caducidad, y sin ningún bloqueo en curso ni programado. Esas operaciones son retirarle el rol, bloquearlo ahora o con un bloqueo programado, registrar la salida que cierra su cuenta y desvincular la cuenta de su último colaborador activo. Un superadministrador cuyo rol caduca en un mes, o que tiene unas vacaciones programadas, no cuenta como respaldo: al llegar esa fecha el sistema podría quedarse sin ninguno sin que nadie haya hecho nada. Además, esas operaciones se hacen de a una: si dos personas intentan al mismo tiempo retirar a dos superadministradores distintos, la segunda espera a la primera y ve su resultado, en vez de pasar las dos.

**Es el único freno de una salida** (D-60). La salida de un colaborador siempre retira sus roles en esa empresa y, si era el último colaborador activo de la cuenta, la cierra, también si es la de un administrador de accesos o de empresa: quitarle el acceso a quien se fue no espera a nadie. Solo se detiene si dejaría al sistema sin un superadministrador activo.

**El primer superadministrador no puede dar acceso a nadie, otorgar roles ni registrar salidas o regresos** hasta vincularse a su perfil de colaborador (§5.2, D-89). Lo mismo vale para el administrador de accesos y el de empresa: actúan solo mientras su cuenta está vinculada a un colaborador activo (D-57). Vincularse a sí mismo es solo de ese momento: una cuenta que ya tiene un colaborador activo no se vincula a sí misma a otro (D-70).

**No hace falta proteger al último administrador de accesos.** El superadministrador puede hacer todo lo que él hace, así que el sistema nunca se queda sin quien administre los accesos (D-55).

### 5.12 Sesiones

Cómo se mantiene iniciada la sesión de alguien (D-33). No es un dato del negocio, pero de esto depende que un bloqueo o un cambio de contraseña surtan efecto en el momento.

**La sesión vive en el servidor, en PostgreSQL.** El navegador solo recibe un identificador opaco dentro de una cookie que el código de la página no puede leer. No hay ninguna credencial guardada en el navegador: un script malicioso inyectado en la página no puede llevarse la sesión, y cerrarla es borrar su fila, sin copias que sigan sirviendo en otro lado.

| Regla | Valor | Por qué importa |
|---|---|---|
| Cierre por inactividad | 2 horas (D-127) | Una sesión olvidada en una computadora compartida no queda abierta indefinidamente, y una pausa larga en el patio o el taller no hace perder el trabajo |
| Duración máxima | 8 horas, aunque se esté usando | Obliga a volver a entrar en cada jornada |
| Cambio de contraseña | Se cierran las demás sesiones de la persona; sigue abierta la que hizo el cambio | Quien conocía la contraseña anterior pierde el acceso en ese momento |
| Restablecimiento de la contraseña | Se cierran todas las sesiones de la persona cuando un administrador le envía el enlace y cuando se usa cualquier enlace (D-243). Después del envío de un administrador, la cuenta sigue obligada a elegir su contraseña hasta usar el enlace (§5.4) | Nadie sigue dentro con la contraseña anterior (§5.4) |
| Activación de la cuenta | Activar la cuenta con su código cierra todas sus sesiones (D-255). Una cuenta que espera su activación no tiene ninguna: nadie conoce su contraseña. Activarla no abre sesión: la persona entra después | Ninguna sesión sobrevive a la activación, aunque nadie debiera tener una (§5.4) |
| Bloqueo de la cuenta | Un bloqueo que empieza al registrarlo borra en ese momento todas sus sesiones. Uno programado no borra nada al llegar su inicio: desde ese momento cada sesión de la cuenta se invalida en su siguiente petición | Ver §5.4 |
| Cerrar sesión | Se borra la sesión en el servidor, no solo en la pantalla | La cookie que quedara en el navegador ya no sirve para nada |
| Roles, bloqueos y contraseña provisional | Se leen de la base en cada operación, no se guardan en la sesión | Un rol otorgado o retirado vale desde la operación siguiente, y un bloqueo programado corta la sesión apenas empieza, sin esperar a que la persona vuelva a entrar |

**Protección de la cookie.** Viaja marcada como inaccesible para el código de la página (`HttpOnly`), solo hacia el mismo sitio (`SameSite=Strict`) y, fuera de desarrollo, solo por HTTPS (`Secure`). Como el navegador la envía por sí solo, toda operación que modifica datos exige además un token contra solicitudes falsificadas (CSRF) que únicamente la propia aplicación puede leer.

**Detalles de la implementación.** La cookie se llama `MM_SESSION`. Al iniciar sesión se descarta la sesión anterior y se crea una nueva, para que un identificador obtenido antes no sirva después; con ella empieza de nuevo la cuenta de las 8 horas. Cerrar sesión es `POST /api/v1/authentication/sign-out`, que responde `204`. Las 8 horas se cuentan desde que se creó la sesión. Los dos plazos están fijos en la configuración (`server.servlet.session.timeout` e `iam.session.max-duration`), sin variable de entorno. El token CSRF llega en la cookie `XSRF-TOKEN` y vuelve en el encabezado `X-XSRF-TOKEN`, también en las operaciones sin sesión: iniciar sesión, registrarse, pedir y usar un enlace para restablecer la contraseña, y pedir un código y activar la cuenta. La cookie del dispositivo, `MM_DEVICE`, no es una sesión: solo elige el contador del freno del inicio de sesión (§5.4, D-144).

**Requisito de despliegue.** La aplicación web y la API se sirven desde el mismo origen —mismo dominio y puerto—, detrás de un proxy inverso. En desarrollo lo resuelve el proxy del servidor de Angular. En producción, ese proxy es una función de Cloudflare, que envía un secreto de origen en el encabezado `X-MM-Origin` (D-147). `OriginCheckFilter` responde `404` a toda petición que llega sin ese secreto, salvo `/actuator/health`; nace apagado y se enciende en el entorno, con `IAM_ORIGIN_CHECK_ENABLED` y el secreto en `ORIGIN_SECRET`. Encendido, al backend solo se llega por la función.

**Tablas técnicas.** `spring_session` y `spring_session_attributes` las administra la librería de sesiones (§2.2); no tienen `public_id`, `company_id` ni Row Level Security, y la cuenta de la aplicación las lee, escribe y borra. `spring_session.principal_name` guarda el correo de la persona —es lo que permite cerrar todas sus sesiones— y por eso admite 255 caracteres, igual que `users.email`. Las sesiones vencidas las borra la librería cada minuto, su valor por omisión.

---

## 6. Bloque 3 · Empresas

### 6.1 `tax_id_types`

Sin efecto: los tipos de documento tributario son localización del país y se documentan en el bloque 1, §4.7 (D-44).

### 6.2 `companies` — Empresas
La razón social constituida en un país. Es quien compra, factura, tributa y figura como propietaria de los vehículos.

**Decisión cerrada (D-5):** hay **una sola empresa por país**. Lizzo y Lima Bikes no son empresas: son marcas comerciales de esa empresa, y pueden aparecer más con el tiempo (§6.3). Por eso el exportable de stock dice `PROPIETARIO = MILLENNIUM`: el dueño legal es la empresa, la marca es solo cómo se comercializa la unidad.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | País donde está constituida | Una empresa pertenece a un solo país. Expandirse a Colombia crea una empresa nueva, no una sede de la peruana |
| `tax_id_type_id` | BIGINT FK → `tax_id_types` | No | Con qué documento se identifica: RUC, NIT, RFC | El tipo varía por país, así que no se puede asumir "RUC" en el modelo |
| `tax_id` | VARCHAR(20) | No | El número de ese documento, en mayúsculas y sin guiones, espacios ni puntos | Es el identificador de la empresa ante el Estado. Se guarda normalizado para que `10429...` y `10-429...` no se registren como dos empresas |
| `legal_name` | VARCHAR(255) | No | La razón social exacta, como figura en registros públicos | Es la que debe aparecer impresa en comprobantes y contratos. No se puede "arreglar" para que se vea mejor |
| `trade_name` | VARCHAR(150) | No | El nombre con que se la conoce a diario | Es el que se muestra en pantalla, más corto que la razón social |
| `fiscal_address_id` | BIGINT FK → `addresses` | Sí | Domicilio fiscal declarado. Es solo suyo y está en el país de la empresa: la base lo exige con `companies_fiscal_address_id_uq` y con la llave hacia `addresses`, que incluye el país | Va en facturas y en trámites. Puede faltar mientras la empresa se está registrando |
| `phone` | VARCHAR(30) | Sí | Teléfono principal de la empresa | Es el que se copia como teléfono del emisor al crear una plantilla de orden de compra (§9.2, D-134) |
| `functional_currency_id` | BIGINT FK → `currencies` | No | La moneda en que lleva su contabilidad | Normalmente la del país, pero puede diferir. Determina a qué moneda se convierten las compras en dólares |
| `is_active` | BOOLEAN | No | Si la empresa sigue operando. Por defecto `TRUE` | Permite cerrar una operación sin borrar su historial de compras y contratos |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Cuándo y quién la registró | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Cuándo y quién la modificó por última vez | — |

**Relaciones.** Apunta a `countries`, a `tax_id_types`, a `addresses` (domicilio fiscal) y a `currencies` (moneda de sus libros). Le apuntan `commercial_brands`, `branches`, `locations`, `roles` (los roles propios de esa empresa), `user_roles` (los accesos otorgados sobre ella), `purchase_order_templates` (sus plantillas de orden de compra), `company_bank_accounts`, `areas`, `employees` y toda tabla de empresa por su `company_id`: vehículos, compras, pagos, fondos.

**Ejemplo**

| id | country_id | tax_id_type_id | tax_id | legal_name | trade_name | functional_currency_id |
|---|---|---|---|---|---|---|
| 1 | 1 · PE | 1 · RUC | 20512345671 | Millennium Mobility S.A.C. | Millennium | 1 · PEN |
| 2 | 2 · CO | 5 · NIT | 901234567 | Millennium Mobility Colombia S.A.S. | Millennium | 3 · COP |

Una empresa por país, cada una con su propia razón social y su propio documento tributario.

**Reglas de negocio**

- Hay una sola empresa por país (`companies_country_id_uq`), y cada empresa pertenece a un único país: expandirse crea una empresa nueva, no una sede de la existente.
- Una plantilla de orden de compra imprime el emisor que copió de su empresa al crearse, y no se edita (§9.2, D-134): la orden no inventa otra razón social.
- El número de documento tributario no se repite dentro del mismo país (`companies_country_tax_id_uq`).
- El número se guarda normalizado, sin guiones, espacios ni puntos, para que la misma empresa no se registre dos veces escrita de formas distintas.
- El tipo de documento es del país de la empresa, está activo y aplica a empresas (§4.7). Si el tipo declara una longitud, el número la respeta, y si tiene dígito de control, el número lo cumple (D-75). Las dos cosas se verifican al registrar la empresa y cuando cambian el número o el tipo (D-91). Que sea del mismo país lo impide la base, porque la llave hacia el tipo incluye el país; lo demás lo valida la aplicación.
- **El país de una empresa no cambia; el tipo y el número de su documento los corrige quien tiene `configuracion.editar_empresas` en toda la empresa —con la semilla, solo el superadministrador—** (D-85). Una empresa registrada con el documento equivocado se corrige en la misma fila, y la corrección se verifica de nuevo como al registrarla: un tipo del país de la empresa que aplique a empresas, la longitud, el dígito de control y que el número no se repita en el país. El país no se corrige: una empresa constituida en otro país es otra empresa, con sus sedes, su moneda y sus documentos (D-5).
- La razón social es la del registro público y no se ajusta para que se vea mejor: es la que se imprime en comprobantes y contratos.
- Una empresa que deja de operar se desactiva, nunca se borra: su historial de compras y contratos debe seguir siendo consultable.
- **A una empresa, una sede, una marca o un área inactiva no se le cuelga nada nuevo** (D-84). Bajo una empresa inactiva no se registran sedes, marcas, áreas, ubicaciones ni colaboradores, ni se otorgan roles; en una sede inactiva no se registran colaboradores ni ubicaciones propias, ni se otorgan roles; sobre una marca inactiva no se otorgan roles; y a un área inactiva no se le otorgan roles ni se le asignan colaboradores nuevos (D-287). Lo que ya apuntaba a ella sigue siendo válido y se sigue modificando mientras ese vínculo no cambie: un colaborador de una sede que cerró se corrige sin cambiarle la sede. Es el mismo criterio que una moneda o un tipo de documento desactivados (§4.1, §4.7). Reactivar algo es volver a colgarlo (D-94): bajo una empresa inactiva no se reactivan sedes, marcas, áreas ni ubicaciones, ni regresa un colaborador; primero se reactiva la empresa. Desactivar no espera a nada.
- El país de la empresa se propaga a sus sedes y vehículos sin que puedan contradecirlo: las dos tablas apuntan a la empresa con su país (`companies_id_country_uq`).
- La tabla es de empresa: Row Level Security la acota por su `id` (§2.5), y la cuenta de la aplicación no tiene `DELETE` sobre ella.

### 6.2.1 `company_bank_accounts` — Cuentas bancarias

Las cuentas desde las que la empresa paga a sus proveedores. No son siempre la misma, y sin saber de cuál salió un pago no se puede conciliar con el extracto de esa cuenta (D-214). No es tesorería: no guarda saldos ni movimientos.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Dueña de la cuenta | No cambia de empresa: lo impide un disparador (`keep_company_bank_account_company`) |
| `name` | VARCHAR(60) | No | Nombre corto con que se reconoce: BBVA Dólares | Es lo que se elige al registrar un pago. Único en la empresa sin distinguir mayúsculas: BBVA Soles y bbva soles son el mismo nombre (`company_bank_accounts_company_name_uq`, índice sobre `lower(name)`) |
| `bank_name` | VARCHAR(100) | No | El banco | Dice a qué extracto mirar |
| `currency_id` | BIGINT FK → `currencies` | No | Moneda de la cuenta | Fija la moneda de cada pago que sale de ella |
| `account_number` | VARCHAR(34) | No | Número de la cuenta, como se escribió: letras, dígitos, espacios y guiones, con al menos una letra o un dígito (`company_bank_accounts_number_ck`) | Único en la empresa sin espacios, guiones ni mayúsculas: 0011-7788 y 00117788 son el mismo número (`company_bank_accounts_company_number_uq`, índice sobre esa expresión); reescribirlo así no cuenta como cambiarlo, también en una cuenta con pagos. Solo quien gestiona las cuentas lee el número completo y busca u ordena por él; los demás, y el registro de un pago, ven sus últimos dígitos (D-214) |
| `is_active` | BOOLEAN | No | Si sigue en uso | Desactivarla no borra la fila ni toca los pagos que salieron de ella |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la registró y cuándo | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Último cambio | Corregirla exige el `updated_at` que se leyó: uno anterior se rechaza sin guardar (D-137) |

**Relaciones.** Apunta a `companies` y `currencies`. Le apuntan los pagos que salieron de ella (§10.1), por el par `(id, company_id)` (`company_bank_accounts_id_company_uq`): un pago sale siempre de una cuenta de su empresa.

**Ejemplo**

| name | bank_name | moneda | account_number | is_active |
|---|---|---|---|---|
| BBVA Dólares | BBVA | USD | 0011-0000-0000007788 | sí |
| BCP Soles | BCP | PEN | 191-0000000-0-45 | sí |
| Interbank Soles | Interbank | PEN | 200-0000000000 | no |

**Reglas de negocio**

- Varias por empresa, y por moneda.
- No se borran: la que ya no se usa queda inactiva, y deja de ofrecerse al registrar un pago.
- Con pagos registrados, su número y su moneda ya no cambian: la cuenta equivocada se desactiva y se registra otra. El nombre y el banco se pueden corregir.
- Las gestionan quienes tienen `configuracion.crear_cuentas_bancarias`, `configuracion.editar_cuentas_bancarias` y `configuracion.desactivar_cuentas_bancarias` en toda la empresa —con la semilla, el superadministrador y el administrador de empresa—, en una pestaña de la ficha de la empresa. Verlas pide `configuracion.ver_estructura`, y el número completo solo llega a quien las gestiona.
- Se registra y se reactiva solo bajo una empresa activa (D-84, D-94).
- La tabla es de empresa: Row Level Security la acota por `company_id` (§2.5), y la cuenta de la aplicación no tiene `DELETE` sobre ella.

### 6.2.2 `areas` — Áreas

Las partes de una empresa a las que se puede limitar el acceso a sus datos, como Monitoreo, Habilitación o Compras (D-287). Cada empresa tiene las suyas. No son sedes —no tienen local ni se les asignan comprobantes— ni marcas: un área dice quién trabaja un dato, no bajo qué nombre se vende. Llevan área las asignaciones de rol, los colaboradores, los documentos de compras y las filas de la bitácora (D-288).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa dueña del área | No cambia de empresa: lo impide un disparador (`keep_area_company`) |
| `code` | VARCHAR(20) | No | Código corto: `MONITOREO`, `HABILITACION`. De 2 a 20 letras mayúsculas y dígitos, sin espacios ni símbolos | No se repite en la empresa. A diferencia del de la marca (§6.3), se corrige: renombrar un área es corregir su código y su nombre |
| `name` | VARCHAR(100) | No | El nombre como se muestra, de 2 a 100 caracteres | Puede repetirse en la empresa: el código las distingue, también en las exportaciones |
| `is_active` | BOOLEAN | No | Si se le cuelgan cosas nuevas. Por defecto `TRUE` | Desactivarla no toca las asignaciones ni los colaboradores que ya la tienen (D-84) |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | — |

**Relaciones.** Apunta a `companies`. Le apuntan `user_roles`, cuando una asignación se limita a un área (§5.7); `employees`, por el área que el colaborador dice que es la suya (§5.3); `supplier_areas`, por las áreas que atiende un proveedor (§9.1.2); los documentos de compras —`purchase_order_templates`, `purchase_orders`, `purchase_invoices`, `credit_notes` y `supplier_payments`— (D-288); y `change_logs`, la bitácora (§13.1). Todas apuntan por el par `(id, company_id)`, que es único (`areas_id_company_uq`): así el área es siempre de la empresa de quien la nombra.

**Ejemplo**

| id | company_id | code | name | is_active |
|---|---|---|---|---|
| 1 | 1 · Millennium Perú | `MONITOREO` | Monitoreo | Sí |
| 2 | 1 · Millennium Perú | `HABILITACION` | Habilitación | Sí |
| 3 | 1 · Millennium Perú | `COMPRAS` | Compras | No |

La tercera se desactivó: no recibe asignaciones ni colaboradores nuevos, y quien ya la tenía la conserva.

**Reglas de negocio**

- Cada empresa tiene las suyas y las administra: se agregan, se corrigen —el código y el nombre— y se desactivan; nunca se borran ni cambian de empresa. La cuenta de la aplicación no tiene `DELETE` sobre la tabla.
- El código no se repite en la empresa (`areas_company_code_uq`; `409 AREA_CONFLICT`, también en una carrera), y el código y el nombre no son vacíos (`CHECK`). El formato del código —mayúsculas y dígitos, de 2 a 20— lo cuida el dominio, como el de la marca, y se guarda recortado y en mayúsculas.
- Se registra bajo una empresa activa, y una inactiva se reactiva solo con su empresa activa (`422 COMPANY_INACTIVE`; D-84, D-94). Desactivar no espera a nada.
- **Quién las escribe**: `configuracion.crear_areas`, `editar_areas` y `desactivar_areas` (§5.6), cada uno por una asignación de toda la empresa —sin sede— y con acceso a todas las áreas —sin área—. Una asignación de sede las lee y no las escribe, como el resto de la estructura (D-99), y una limitada a un área tampoco: las áreas son lo que la limita. Con la semilla, el superadministrador y el administrador de empresa. Las lee quien tiene `configuracion.ver_estructura` donde actúa, también un rol de sede, en una pestaña de la ficha de la empresa, y la lista se exporta (`company-areas`) con su código, su nombre y su estado.
- A un área inactiva no se le cuelga nada nuevo —ni una asignación ni un colaborador—, y lo que ya la tenía la conserva (D-84): desactivarla deja vigentes las asignaciones limitadas a ella, con su límite.
- La tabla es de empresa: Row Level Security la acota por `company_id` (§2.5). La frontera entre áreas la defiende el código, como la de las marcas (D-102): ninguna política de la base mira el área.
- Se exporta, así que `data_versions` la versiona (D-128); la exportación de los colaboradores también la lee.

### 6.3 `commercial_brands` — Marcas comerciales
El nombre bajo el cual la empresa coloca sus unidades en el mercado: Lizzo para autos, Lima Bikes para motos y trimotos. Una empresa puede tener varias.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa dueña de la marca | Una marca no existe por sí sola: pertenece a la razón social que factura |
| `code` | VARCHAR(20) | No | Código corto e invariable: `LIZZO`, `LIMABIKES`. De 2 a 20 letras mayúsculas y dígitos, guardado recortado y en mayúsculas | Es lo que usan los reportes y las integraciones. El nombre visible puede cambiar; este no. No se repite en la empresa (`commercial_brands_company_code_uq`) |
| `name` | VARCHAR(100) | No | El nombre como se muestra, de 2 a 100 caracteres | Puede repetirse en la empresa |
| `is_active` | BOOLEAN | No | Si se siguen colocando unidades bajo esta marca | Permite retirar una marca sin tocar los vehículos ya vendidos con ella |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | — |

**Relaciones.** Apunta a `companies`. Le apuntan `user_roles`, cuando un acceso se limita a una marca, y `purchase_order_templates`, cuando una plantilla es de una marca comercial. Le apuntan también los vehículos, por la marca bajo la que se coloca cada unidad, las líneas de factura de compra y las filas de la bitácora (`change_logs`). Todas, por el par `(id, company_id)` (`commercial_brands_id_company_uq`): la marca es siempre de la empresa de quien la nombra.

**Ejemplo**

| id | company_id | code | name | is_active |
|---|---|---|---|---|
| 1 | 1 · Millennium Perú | `LIZZO` | Lizzo | Sí |
| 2 | 1 · Millennium Perú | `LIMABIKES` | Lima Bikes | Sí |

Las dos cuelgan de la misma empresa: son marcas, no razones sociales. Agregar una tercera es insertar una fila.

**Reglas de negocio**

**Cuidado con la palabra "marca", que significa dos cosas en este proyecto:**

| Concepto | Ejemplos | Tabla |
|---|---|---|
| Marca comercial de la empresa | Lizzo, Lima Bikes | `commercial_brands` |
| Marca del vehículo | Chevrolet, TVS, Bajaj | `vehicle_brands` (bloque 4) |

Son tablas distintas y nunca deben mezclarse. La primera dice bajo qué nombre vendemos; la segunda, quién fabricó la unidad.

En la práctica cada marca se asocia a ciertos tipos de vehículo —Lizzo a autos, Lima Bikes a motos y trimotos—, pero esa relación no se guarda: ninguna regla la necesita.

Una marca que se retira se desactiva: no recibe asignaciones de rol nuevas, y las que ya la tienen siguen vigentes y explicables (D-84, §6.2). Se reactiva solo bajo una empresa activa (D-94).

### 6.4 `branches` — Sedes
Los locales de la empresa donde trabaja personal: oficinas, el patio propio, el taller. Es la unidad a la que se pueden asignar roles.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa a la que pertenece | — |
| `country_id` | BIGINT | No | País, heredado de la empresa | No puede contradecir al de la empresa: el sistema lo impide con una llave compuesta |
| `code` | VARCHAR(20) | No | Código corto de la sede: `LIM-CENTRAL`. De 2 a 20 letras mayúsculas, dígitos y guiones, guardado recortado y en mayúsculas: `LIM-1` y `LIM1` son dos códigos (D-86) | Se usa en reportes y en la asignación de accesos |
| `name` | VARCHAR(100) | No | Nombre de la sede, de 2 a 100 caracteres | Puede repetirse en la empresa |
| `address_id` | BIGINT FK → `addresses` | Sí | Dónde queda. Es solo suya y está en el país de la sede: la base lo exige con `uq_branches_address_id` y con la llave hacia `addresses`, que incluye el país | La dirección registrada aquí debe coincidir con la declarada ante la autoridad tributaria, porque es la que se imprime en los comprobantes |
| `tax_establishment_code` | VARCHAR(10) | Sí | Código con que la autoridad tributaria identifica este local. En Perú es el código de establecimiento anexo de SUNAT: `0000` es el domicilio fiscal y `0001` en adelante los anexos | Va impreso en cada comprobante que emite la sede. Sin él no se puede facturar desde ese local. Se deja opcional porque no todos los países usan este concepto |
| `timezone` | VARCHAR(50) | No | La zona horaria de esta sede, con el nombre IANA de una región (`America/Lima`, §2.6). Se elige al registrar la sede, sin valor por omisión | Aquí ocurren los hechos que se fechan: ingreso del vehículo, instalación de GPS, entrega. En países con varias zonas horarias, tomar la del país haría que los cortes del día salgan corridos |
| `is_active` | BOOLEAN | No | Si la sede sigue funcionando | — |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | — |

**Relaciones.** Apunta a `companies` y a `addresses`. Le apuntan `user_roles` (los accesos limitados a una sede), `employees` (la sede fija de un colaborador) y `locations` (cuando la ubicación es un local propio), por el par `(id, company_id)` (`branches_id_company_uq`): la sede es siempre de la empresa de quien la nombra.

**Ejemplo**

| id | company_id | code | name | tax_establishment_code | timezone | is_active |
|---|---|---|---|---|---|---|
| 1 | 1 · Millennium Perú | `LIM-CENTRAL` | Sede central Lima | 0000 | America/Lima | Sí |
| 2 | 1 · Millennium Perú | `LIM-TALLER` | Taller Ate | 0001 | America/Lima | Sí |

**Reglas de negocio**

- El código de la sede no se repite dentro de la misma empresa (`uq_branches_company_code`) y no cambia.
- El código de establecimiento tributario tampoco se repite (`uq_branches_company_tax_establishment_code`): es el que identifica al local ante la autoridad y va impreso en cada comprobante que emite.
- Una sede pertenece siempre al país de su empresa; el sistema impide que apunte a otro.
- Una sede que deja de funcionar se desactiva: los vehículos y accesos que la mencionan siguen siendo explicables. No recibe colaboradores, ubicaciones propias ni asignaciones de rol nuevas, y lo que ya la tenía se sigue modificando sin cambiarla (D-84). Se reactiva solo bajo una empresa activa (D-94).
- La sede no lleva tipo (D-50). Ninguna regla ni ningún reporte depende de la función del local, y la clase de lugar ya la dice `locations.location_type`.
- La tabla es de empresa: Row Level Security la acota por `company_id` (§2.5), y la cuenta de la aplicación no tiene `DELETE` sobre ella.

### 6.5 `locations` — Ubicaciones de vehículos
**Decisión cerrada (D-6):** los patios arrendados y las tiendas de los dealers donde se entregan las trimotos **no son sedes de la empresa**: son lugares donde puede haber vehículos. Por eso van en una tabla aparte.

La diferencia importa por una razón concreta: a una sede se le asignan roles y personas, y aparece en la pantalla de accesos. Si cada cochera alquilada se registrara como sede, esa pantalla se llenaría de lugares a los que nadie va a asignar a nadie, y la tienda de un tercero figuraría como local propio.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa que usa esta ubicación | — |
| `code` | VARCHAR(20) | No | Código corto: `PATIO-ATE`, `DEALER-SJL`. De 2 a 20 letras mayúsculas, dígitos y guiones, guardado recortado y en mayúsculas (D-86). No se repite en la empresa (`uq_locations_company_code`) y no cambia | Se usa en los reportes de stock por ubicación |
| `name` | VARCHAR(100) | No | Nombre del lugar | — |
| `location_type` | VARCHAR(20) | No | Qué clase de lugar es: `sede_propia`, `patio_arrendado`, `tienda_dealer`, `taller_tercero`, `otro` (`chk_locations_type`) | Permite separar en los reportes lo que está en casa de lo que está en manos de terceros, que es una diferencia de riesgo |
| `branch_id` | BIGINT FK → `branches` | Sí | La sede, cuando la ubicación es un local propio. Es de la misma empresa: la llave hacia `branches` incluye la empresa | El patio principal es a la vez sede y ubicación. Este campo los enlaza en vez de duplicar el lugar |
| `address_id` | BIGINT FK → `addresses` | Sí | Dónde queda. Es solo suya (`locations_address_uq`) | Necesario para los lugares de terceros, que no tienen sede asociada |
| `is_active` | BOOLEAN | No | Si se siguen dejando vehículos ahí | Al terminar el alquiler de un patio se desactiva, y el historial de qué unidades estuvieron ahí se conserva |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | — |

**Relaciones.** Apunta a `companies`, a `addresses` y a `branches` (solo cuando el lugar es una sede propia). Le apuntan los vehículos, para decir dónde está físicamente cada unidad, y los equipos del inventario de equipamiento (`fleet_equipments`, §11.4).

**Ejemplo**

| id | company_id | code | name | location_type | branch_id |
|---|---|---|---|---|---|
| 1 | 1 | `PATIO-CENTRAL` | Patio sede central | sede_propia | 1 · Sede central Lima |
| 2 | 1 | `PATIO-ATE` | Patio alquilado Ate | patio_arrendado | — |
| 3 | 1 | `DEALER-SJL` | Tienda dealer San Juan | tienda_dealer | — |

La primera fila es la sede propia vista como lugar donde hay vehículos; las otras dos son de terceros y por eso no tienen sede asociada.

**Reglas de negocio**

**El vehículo apunta siempre a una ubicación, nunca a una sede.** Aunque esté en el patio principal, se registra en la ubicación correspondiente a esa sede. Así la pregunta "¿dónde está esta unidad?" se responde siempre igual, sin casos especiales según de quién sea el lugar.

**Una `sede_propia` apunta a una sede y no tiene dirección; las demás tienen dirección y no apuntan a una sede.** La base lo exige (`chk_locations_branch_or_address`). La dirección de una ubicación de terceros está en el país de su empresa, lo que revisa la aplicación.

**Una sede tiene a lo sumo una ubicación propia, activa o inactiva (D-90).** La base lo exige con un índice único parcial sobre la sede de las `sede_propia` (`uq_locations_owned_branch`). La ubicación `sede_propia` es la sede vista como lugar donde hay vehículos, y es una sola: si una sede tuviera dos, su stock se repartiría entre ellas y "¿dónde está?" dejaría de tener una sola respuesta. Una inactiva también cuenta: si la ubicación propia de una sede se desactivó, se reactiva en vez de crear otra, y conserva el historial de qué unidades estuvieron en ella. Una ubicación propia nueva se enlaza a una sede activa (D-84), y una inactiva no se reactiva mientras su sede siga inactiva: primero se reactiva la sede y después su ubicación.

**La dirección de una ubicación sigue D-8, como la de una empresa o una sede (D-79).** Una ubicación de terceros siempre tiene su dirección; una propia usa la de su sede. La dirección cambia solo por su propia operación, aparte de la que modifica los datos de la ubicación, igual que en una sede. Al cambiarla, la pantalla pregunta si es una corrección o una mudanza. Corregir modifica la misma fila. Mudarse crea una nueva y conserva la anterior, como un patio alquilado que se traslada a otro terreno.

**Una ubicación no pasa de propia a terceros ni de terceros a propia (D-79).** Es otro lugar: la anterior se desactiva y se crea una nueva, salvo que la nueva sea la ubicación propia de una sede que ya tenía una desactivada, que se reactiva (D-90). Así el historial de qué unidades estuvieron en cada una sigue diciendo de quién era el lugar.

La tabla es de empresa: Row Level Security la acota por `company_id` (§2.5), y la cuenta de la aplicación no tiene `DELETE` sobre ella.

---

## 7. Bloque 4 · Catálogos de flota

Todo lo que describe un vehículo se parametriza antes de poder registrar una unidad: si se compra un modelo nuevo, se crea en el catálogo **antes** del primer registro. El objetivo es que el mismo modelo no termine escrito de cinco formas distintas.

**Estos catálogos son del sistema, no de cada empresa.** Un Chevrolet Sail es el mismo en Perú y en Colombia, y mantener una copia por país garantiza que se escriban distinto y que ningún reporte consolidado cuadre. A cambio, un administrador de una empresa no los crea: los crea quien tiene el permiso de crear de su familia, que la semilla da solo al superadministrador.

### 7.1 `vehicle_types` — Tipos de vehículo

Clasifica la unidad y activa las reglas que dependen del tipo.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `code` | VARCHAR(20) UNIQUE | No | Código corto e invariable, recortado y en mayúsculas: `AUTO`, `MOTO`, `TRIMOTO` | Es el que usan las reglas del sistema, como la carga del impuesto vehicular, que solo toca las unidades `AUTO`. No cambia aunque cambie el nombre comercial |
| `name` | VARCHAR(50) | No | Cómo se llama el tipo: Automóvil, Motocicleta, Trimoto | — |
| `commercial_name` | VARCHAR(50) | No | El nombre con que la operación lo conoce: Leasing Car, Leasing Bike, Leasing Tuk Tuk | Lo muestran la lista y la exportación de los tipos. Va aparte porque puede cambiar sin que cambie el tipo de vehículo |
| `is_active` | BOOLEAN | No | Si se siguen registrando unidades de este tipo. Por defecto `TRUE` | — |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general, como los del bloque 1 (D-42, D-73) |

**Relaciones.** Le apuntan `vehicle_models` y `vehicle_equipment_requirement_vehicle_types`, que dice a qué tipos de vehículo aplica cada tipo de equipamiento (§11.4).

**Ejemplo.** Son las tres filas que trae la semilla.

| id | code | name | commercial_name |
|---|---|---|---|
| 1 | `AUTO` | Automóvil | Leasing Car |
| 2 | `MOTO` | Motocicleta | Leasing Bike |
| 3 | `TRIMOTO` | Trimoto | Leasing Tuk Tuk |

**Reglas de negocio**

- El tipo de una unidad no se escribe a mano: sale del modelo, y el modelo lo trae del catálogo. La unidad no tiene columna de tipo.
- Se guardan los dos nombres a propósito. Coinciden uno a uno, pero son conceptos distintos: si algún día se financia un auto bajo un producto que no sea leasing, el nombre comercial deja de servir como tipo y separarlo entonces obligaría a revisar todas las unidades.
- Cuidado con el nombre: en el documento de Registro de Clientes, "tipo de vehículo" significa `NUEVO / SEMIPREMIUM`, que es otra cosa y se deduce de si la unidad ya tuvo contratos.
- Un tipo inactivo no se elige para un modelo nuevo ni para cambiar el de un modelo existente, no reactiva un modelo suyo (DP-56) y no se registra una unidad de un modelo de ese tipo. El modelo que ya lo tenía lo conserva al editarse, y sus unidades lo siguen referenciando (D-108).

### 7.2 `vehicle_brands` — Marcas de vehículo

La marca del vehículo: Chevrolet, TVS, Bajaj, Hyundai. Es la columna `MARCA` del libro de stock.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `name` | VARCHAR(80) UNIQUE | No | Nombre oficial de la marca, recortado y en mayúsculas | Sin catálogo, la misma marca aparece como `TVS`, `Tvs` y `T.V.S.`, y contar unidades por marca deja de ser posible |
| `is_active` | BOOLEAN | No | Si se siguen comprando unidades de esta marca. Por defecto `TRUE` | Permite retirarla sin tocar las unidades ya registradas |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general (D-42, D-73) |

**Relaciones.** Le apunta `vehicle_models`.

**Ejemplo**

| id | name | is_active |
|---|---|---|
| 1 | CHEVROLET | Sí |
| 2 | TVS | Sí |
| 3 | BAJAJ | Sí |
| 4 | HYUNDAI | Sí |

**Reglas de negocio**

- No confundir con las marcas comerciales de §6.3: aquí está la marca del vehículo; allá, bajo qué nombre lo coloca Millennium. Una moto **TVS King** vendida bajo la marca **Lima Bikes** usa las dos tablas.
- Una marca nueva se crea antes de poder registrar un modelo suyo.
- Una marca inactiva no recibe modelos nuevos ni reactiva uno suyo (DP-56), y no se registra una unidad de un modelo suyo. Los modelos y las unidades que ya tiene la siguen referenciando y se siguen editando (D-108).

### 7.3 `vehicle_models` — Modelos

La combinación de marca y modelo determina el tipo de vehículo y las reglas especiales.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `vehicle_brand_id` | BIGINT FK → `vehicle_brands` | No | De qué marca es. No cambia | El nombre del modelo solo identifica junto a la marca: hay modelos con nombres parecidos de marcas distintas |
| `vehicle_type_id` | BIGINT FK → `vehicle_types` | No | Si es auto, moto o trimoto. Se corrige mientras el modelo no tenga unidades; desde la primera queda fijo (D-282) | De aquí sale el tipo de cada unidad, sin que nadie lo elija a mano |
| `name` | VARCHAR(120) | No | Denominación oficial del modelo, recortada y en mayúsculas: `SAIL SEDAN 1.5L LT MT`. Única en su marca (`vehicle_models_brand_name_uq`) | Se escribe una vez y todas las unidades la reutilizan |
| `engine_cc` | INTEGER | Sí | Cilindraje en cc, entero. Vacío si no se conoce o no corresponde | Es un dato del modelo, no de la unidad: escribirlo una vez evita que la misma moto figure con cilindrajes distintos |
| `fuel_type` | VARCHAR(20) | Sí | Combustible, uno de `gasolina`, `gnv`, `glp`, `diesel`, `electrico` o `hibrido`, en minúsculas y sin tildes (`vehicle_models_fuel_type_ck`). Vacío cuando no se conoce: un modelo nuevo no propone ninguno (D-109) | Determina si la unidad necesita certificado de gas: un modelo es a gas si su combustible es `gnv` o `glp`. Sin este dato, esa exigencia habría que recordarla a mano modelo por modelo |
| `has_factory_screen` | BOOLEAN | No | Si el modelo ya viene con pantalla instalada de fábrica. Por defecto `FALSE` | Es la regla de la pantalla convertida en dato: agregar un modelo que no trae pantalla es cargar una fila, sin tocar el programa |
| `is_active` | BOOLEAN | No | Si se siguen comprando unidades de este modelo. Por defecto `TRUE` | — |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general (D-42, D-73) |

**Relaciones.** Apunta a `vehicle_brands` y a `vehicle_types`. Le apuntan los vehículos.

**Ejemplo**

| id | vehicle_brand_id | vehicle_type_id | name | engine_cc | fuel_type | has_factory_screen |
|---|---|---|---|---|---|---|
| 1 | 1 · CHEVROLET | 1 · AUTO | SAIL SEDAN 1.5L LT MT | 1500 | `gasolina` | No |
| 2 | 4 · HYUNDAI | 1 · AUTO | GRAND I10 | 1200 | `gasolina` | Sí |
| 3 | 2 · TVS | 3 · TRIMOTO | KING LS+ DP IT | 200 | `glp` | No |
| 4 | 3 · BAJAJ | 2 · MOTO | DISCOVER 125-ST | 125 | `gasolina` | No |

La primera fila es un modelo de auto que requiere instalar pantalla; la segunda, uno que ya la trae. En la moto y la trimoto la pregunta no corresponde: la pantalla no aplica a su tipo (§11.4).

**Reglas de negocio**

- La misma marca no puede tener dos modelos con el mismo nombre.
- Un modelo se crea antes de poder registrar una unidad suya. No se crea al vuelo durante una carga.
- El tipo de vehículo de una unidad sale de su modelo y no se puede contradecir desde la unidad.
- **El tipo de vehículo de un modelo se corrige mientras el modelo no tenga unidades** (D-282). Desde la primera queda fijo, el mismo principio que el código de un catálogo (D-48, D-74): corregirlo después cambiaría el tipo de unidades ya registradas, y con él las reglas que dependen del tipo. Cuenta toda unidad, de cualquier empresa y también anulada, y lo pregunta `vehiclecatalog` a `fleet`, con el modelo bloqueado antes de preguntar. La API rechaza la corrección (`VEHICLEMODEL_TYPE_LOCKED`) y responde si el tipo todavía se puede corregir (`vehicleTypeLocked`), para que la pantalla bloquee el campo.
- Un modelo nuevo es de una marca activa y de un tipo activo; al editarlo, un tipo nuevo tiene que estar activo, y el inactivo que el modelo ya tenía se conserva (D-108, como D-84). Un modelo inactivo se reactiva solo mientras su marca y su tipo están activos (DP-56). El alta, la reactivación y el tipo nuevo de una corrección leen la marca y el tipo en modo compartido, así una desactivación simultánea los espera o ya se ve.
- La exigencia de pantalla sale de este catálogo, no de comparar textos. Agregar un modelo sin pantalla de fábrica es cargar una fila.
- Un modelo que deja de comprarse se desactiva: las unidades ya registradas lo siguen referenciando. No se registra una unidad nueva con un modelo inactivo, ni con uno cuya marca o tipo estén inactivos (D-108, §8.1).
- El combustible de un modelo nuevo no se propone: nace vacío y se elige. Proponer uno haría que un modelo de GLP quedara registrado como de gasolina si nadie cambia el valor, y con él la exigencia del certificado de gas (D-109).
- El cilindraje, cuando se registra, es un número entero de centímetros cúbicos mayor que cero (`vehicle_models_engine_cc_positive_ck`). Se escribe la cifra comercial del modelo, como en los ejemplos —125, 200, 1500—, no la técnica de la ficha (199,26). Un valor con parte decimal (1500,7) se rechaza: no se redondea ni se corta en silencio; 1500,0 es el mismo entero y se acepta. Queda vacío cuando no se conoce o no corresponde, y nunca se escribe 0 para decir «no tiene» (§2.2). No tiene un máximo: nada usa su magnitud (§2.3).
- Un modelo eléctrico no lleva cilindraje: con `fuel_type` `electrico`, `engine_cc` queda vacío (`vehicle_models_electric_engine_cc_ck`).

### 7.4 `colors` — Colores

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `name` | VARCHAR(50) UNIQUE | No | Nombre del color, recortado y en mayúsculas | Un color escrito libre termina con `Blanco`, `BLANCO` y `blanco perlado` como tres colores distintos, y en un inventario agrupar por color deja de funcionar |
| `is_active` | BOOLEAN | No | Si se sigue usando. Por defecto `TRUE` | Una unidad nueva no elige un color inactivo; la que ya lo tiene lo conserva |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general (D-42, D-73) |

**Relaciones.** Le apuntan los vehículos.

**Ejemplo**

| id | name |
|---|---|
| 1 | BLANCO |
| 2 | NEGRO |
| 3 | GRIS |
| 4 | ROJO |

**Reglas de negocio**

- Es lista cerrada: la unidad elige de aquí, no escribe el color.
- Un color nuevo se crea antes de poder usarlo, igual que un modelo.

### 7.5 `equipment_types` — Tipos de equipamiento

Lo que se instala en la unidad: GPS, pantalla multimedia y lo que venga. Es del contexto `equipment`, con sus marcas, sus modelos y el inventario de §11.4 (D-278); el resto del bloque 4 es de `vehiclecatalog`.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `code` | VARCHAR(20) UNIQUE | No | Código corto, recortado y en mayúsculas: `GPS`, `PANTALLA` | La pantalla de fábrica, la telemetría del GPS, la carga inicial y los reportes reconocen el GPS y la pantalla por su código; por eso esos dos no se corrigen. A qué tipos de vehículo aplica cada equipo y cuál exige la habilitación no lo dice el código: lo dice la configuración de `fleet` (§11.4, D-260). El de otro equipo se corrige mientras ninguna instalación lo use, cerrada también, y `equipment` se lo pregunta a `fleet` con el tipo bloqueado antes de preguntar (D-48, D-74, D-282) |
| `name` | VARCHAR(60) | No | Nombre del equipo | — |
| `requires_serial` | BOOLEAN | No | Si su equipo lleva número de serie. Por defecto `FALSE` | El GPS tiene un identificador que después hace falta para ubicar la unidad. Sin este dato, quedaría al criterio de quien carga. La instalación de un equipo de ese tipo pide su serial, salvo la de la carga inicial, que lo completa después (D-206); el inventario lo pide al registrar el equipo, al ingresarlo y para que esté Disponible (§11.4) |
| `requires_telematics` | BOOLEAN | No | Si el equipo lleva IMEI y tarjeta SIM. Por defecto `FALSE`; la semilla lo marca en el GPS, y un tipo con código `GPS` siempre lo lleva (D-254) | Un equipo de un tipo telemático registrado a mano no entra al inventario sin su serial, un IMEI de 15 dígitos y un ICCID de 19 o 20; uno comprado nace con su IMEI en su factura e ingresa con su serial y ese IMEI, y con el ICCID solo si la SIM viene; todo IMEI nuevo o cambiado pasa su dígito verificador (§11.4, D-283, D-285). Escrito como bandera, un rastreador nuevo no pide cambiar el programa. Editar un tipo sin mandarlo conserva el guardado, y la pantalla nunca lo manda |
| `is_active` | BOOLEAN | No | Si se sigue instalando. Por defecto `TRUE` | — |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general (D-42, D-73) |

**Relaciones.** Le apuntan las instalaciones de cada unidad (§11.4), sus modelos (`equipment_models`, más abajo) y los equipos del inventario (`fleet_equipments`, §11.4) (D-254), y su requisito de equipamiento (`vehicle_equipment_requirements`, §11.4, D-260), que dice a qué tipos de vehículo aplica y qué exige en cada uno.

**Ejemplo.** Son las dos filas que trae la semilla.

| id | code | name | requires_serial | requires_telematics |
|---|---|---|---|---|
| 1 | `GPS` | Dispositivo GPS | Sí | Sí |
| 2 | `PANTALLA` | Pantalla multimedia | No | No |

**Reglas de negocio**

- A qué tipos de vehículo aplica cada equipo, si se exige para pasar a Disponible y si es de seguridad no lo dice este catálogo: lo dice la configuración de `fleet`, por tipo de vehículo (§11.4, D-260). Un tipo nuevo no aplica a ningún tipo de vehículo hasta que `fleet` lo configura; la semilla trae el GPS en los tres tipos de vehículo y la pantalla en los autos.
- Sin GPS instalado, la unidad no pasa a disponible. Es una de las tres condiciones que el cliente enumeró. Lo dice la configuración de `fleet`, que la semilla carga así (§11.4, D-260).
- La pantalla solo bloquea en los modelos que no la traen de fábrica. En motos y trimotos no corresponde: no aplica a su tipo de vehículo.
- Un tipo desactivado (`is_active`) deja de instalarse y deja de aplicar a toda unidad, aunque su configuración en `fleet` se conserve. Así su retiro se dice en un solo lugar.

**La pantalla usa tres datos que responden preguntas distintas y conviene no confundir.** La configuración de `fleet` dice si el equipo *tiene sentido* en ese tipo de vehículo y si *se exige* en él (§11.4, D-260); `has_factory_screen` dice si ese modelo *ya la trae puesta* (§7.3); y el código `PANTALLA` dice cuál de los equipos es la pantalla. Una moto no es un auto sin pantalla: es un vehículo donde la pregunta no corresponde. `fleet` los cruza en un solo lugar. La regla, escrita una sola vez:

> Una unidad requiere instalación de pantalla si la pantalla aplica a su tipo de vehículo, la configuración la exige en él **y** su modelo no la trae de fábrica. En cualquier otro caso, no corresponde.

Si esa regla se implementa en dos lugares —uno mirando el tipo y otro mirando el modelo— tarde o temprano dirán cosas distintas. Lo que el modelo trae de fábrica tampoco se pide como equipo de seguridad: ya está en la unidad (§11.9).

#### `equipment_brands` — Marcas de equipamiento

Quien fabrica un equipo: TELTONIKA, QUECLINK. Agrupa los modelos de equipamiento, como `vehicle_brands` los de vehículo (§7.2). Es un catálogo general: sin `company_id`, sin Row Level Security y sin autor (D-15, D-42).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `name` | VARCHAR(80) UNIQUE | No | Nombre de la marca, recortado y en mayúsculas | `Teltonika` y `TELTONIKA` son la misma marca; no queda vacío |
| `is_active` | BOOLEAN | No | Si se sigue eligiendo. Por defecto `TRUE` | Una marca inactiva no recibe modelos nuevos ni reactiva uno, y un equipo nuevo del inventario no elige un modelo suyo (`EQUIPMENTBRAND_INACTIVE`); lo que ya la tiene la conserva |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | — |

Se lee con `catalogos.ver` y se escribe con los tres permisos de equipamiento de catálogos (D-130), desde «Gestionar marcas» de Catálogos › Tipos de equipamiento. No se borra (§2.5): se desactiva y se reactiva, y la aplicación lee, inserta y actualiza. Se versiona con los modelos y los tipos de equipamiento, porque la plantilla de las líneas de una factura de equipos y el PDF de una orden nombran la marca de cada modelo (§2.7). La semilla trae la marca «SIN MARCA REGISTRADA», inactiva, la del modelo de los GPS instalados antes del inventario: no se renombra ni se activa (`EQUIPMENTBRAND_RESERVED`).

#### `equipment_models` — Modelos de equipamiento (D-254)

El modelo comercial de cada tipo de equipamiento, de una marca: «Fleet 790» o «FMB920» del GPS. Es un catálogo general: sin `company_id`, sin Row Level Security y sin autor (D-15, D-42).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `equipment_type_id` | BIGINT FK → `equipment_types` | No | El tipo al que pertenece | Un equipo del inventario lleva un modelo de su mismo tipo (`EQUIPMENT_MODEL_TYPE_MISMATCH`) |
| `equipment_brand_id` | BIGINT FK → `equipment_brands` | No | La marca a la que pertenece | Se elige entre las activas al registrar el modelo y no cambia: la edición recibe solo el nombre y el código del fabricante |
| `name` | VARCHAR(60) | No | Nombre comercial, recortado y en mayúsculas | Único en su tipo y su marca, sin distinguir mayúsculas ni los espacios de los bordes (`uq_equipment_models_type_brand_name_lower`) |
| `manufacturer_model_code` | VARCHAR(60) | Sí | Cómo nombra el fabricante el modelo, como `FMC130`: recortado y en mayúsculas; vacío si no se conoce | El completado de un GPS lo compara con el modelo que informa su fabricante: uno distinto deja el equipo en Revisar por `MODEL_MISMATCH`, y un modelo sin código nunca lo deja (§11.4). Nunca en blanco (`equipment_models_manufacturer_model_code_ck`). Se escribe al registrar el modelo y al editarlo, con los mismos permisos; en la edición, ausente o `null` conserva el que tiene, y vacío lo borra |
| `is_active` | BOOLEAN | No | Si se sigue eligiendo. Por defecto `TRUE` | Un modelo inactivo no se elige para un equipo nuevo ni en una línea nueva de una orden o una factura de compra (`EQUIPMENT_MODEL_INACTIVE`); los equipos y las líneas que ya lo tienen lo conservan. Se reactiva solo con su tipo y su marca activos |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | — |

Se lee con `catalogos.ver` y se escribe con los tres permisos de equipamiento de catálogos: `catalogos.crear_equipamiento`, `catalogos.editar_equipamiento` y `catalogos.desactivar_equipamiento` (D-130). No se borra (§2.5): se desactiva y se reactiva. Se mantiene desde Catálogos › Tipos de equipamiento, bajo un tipo y una marca activos. La semilla trae «SIN MODELO REGISTRADO», el modelo del GPS de la marca «SIN MARCA REGISTRADA», inactivo, que lleva un GPS ya instalado que el inventario no tenía: no se edita (`EQUIPMENTMODEL_RESERVED`) ni se elige para otro equipo (D-286).

**En las compras** (D-283). Una línea de equipo de una orden de compra pide un modelo de equipamiento, la cantidad y el precio (`purchase_order_items.equipment_model_id`, §9.2), y una línea de una factura de equipos nombra el modelo que dice el comprobante (`purchase_invoice_items.equipment_model_id`, §9.4). Una línea nueva toma solo un modelo activo de una marca y un tipo activos (`EQUIPMENT_MODEL_INACTIVE`, `EQUIPMENTBRAND_INACTIVE`, `EQUIPMENT_TYPE_INACTIVE`, nombrando las líneas en la factura), y una línea del borrador de la orden que ya lo tiene lo conserva aunque se haya retirado después (D-108). `procurement` lee los modelos, con su marca y su tipo, por la fachada de `equipment`, en una lectura por lote.

### 7.6 La placa no tiene tabla propia

En Perú la placa de un auto y la de una moto no tienen la misma estructura. No hay una tabla de formatos por país y tipo de vehículo: la validación estricta que permitiría es indeseable —una placa legítima bloqueada obliga al operador a inventar una que pase el filtro— y sin ella la tabla no tendría qué contener.

La placa es una columna del vehículo (`vehicles.plate`, VARCHAR(10), §8.1), con estas reglas:

- Se guarda normalizada: mayúsculas, sin espacios, guiones ni puntos. Es lo único que previene duplicados, porque la restricción de unicidad no distingue `ABC-123` de `ABC123`.
- No se repite dentro de un mismo país (`vehicles_country_plate_uq`).
- Solo se controla que tenga de 3 a 10 letras o dígitos (`vehicles_plate_ck`).

Corregir una placa registrada es un cambio delicado: pide `stock.corregir_placa` y un motivo, y deja su fila en la bitácora de cambios con quién lo hizo, porque los cruces con el SAT y con la garantía mobiliaria dependen de ella.

---

## 8. Bloque 6 · El vehículo y sus estados

Es el centro del modelo: la empresa financia vehículos, y todo lo demás —compras, documentos, equipamiento— cuelga de aquí.

**Lo que esta tabla no guarda.** El proveedor no es un atributo de la unidad sino de la compra: en el Excel aparece en cada fila porque una hoja de cálculo es plana, pero en el modelo sale de la factura. Los costos son del bloque 7, y los datos de habilitación, del bloque 9 (§11.1).

### 8.1 `vehicles` — Vehículos

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa propietaria | Es quien compró la unidad y figura como dueña mientras no se traspase |
| `country_id` | BIGINT FK → `countries` | No | País de la empresa: la llave `(company_id, country_id)` → `companies (id, country_id)` no deja que sea otro | Permite exigir que la placa no se repita dentro del país sin recorrer relaciones en cada consulta |
| `commercial_brand_id` | BIGINT FK → `commercial_brands` | No | La marca comercial bajo la que se coloca, de la misma empresa: llave `(commercial_brand_id, company_id)` → `commercial_brands (id, company_id)` | Lizzo o Lima Bikes. No es la marca del vehículo |
| `model_id` | BIGINT FK → `vehicle_models` | No | El modelo, que trae consigo la marca y el tipo de vehículo. No cambia por ninguna vía | De aquí sale si es auto, moto o trimoto, sin que nadie lo elija a mano |
| `color_id` | BIGINT FK → `colors` | No | Color de la unidad | Sirve para identificarla físicamente en el patio y en una recuperación |
| `vin` | VARCHAR(17) UNIQUE | No | Número de chasis: 17 letras mayúsculas y dígitos, sin I, O ni Q (`vehicles_vin_ck`) | Es el identificador que no cambia nunca. La placa aparece después y puede corregirse; el VIN acompaña a la unidad toda su vida |
| `engine_number` | VARCHAR(50) | Sí | Número de motor, sin espacios alrededor y en mayúsculas | Es el segundo identificador físico. Va opcional porque en las facturas de lote de motos no siempre viene, y exigirlo en el alta obligaría al operador a inventarlo |
| `plate` | VARCHAR(10) | Sí | Placa: de 3 a 10 letras mayúsculas y dígitos, sin guiones, puntos ni espacios (`vehicles_plate_ck`) | Vacía hasta la inmatriculación. Es la llave con que se cruzan los archivos del SAT y de garantía mobiliaria |
| `model_year` | SMALLINT | No | Año del modelo | La base exige 2017 o después (`vehicles_model_year_ck`); al registrar o editar la unidad, además, no pasa del año siguiente al actual en la zona de la empresa |
| `current_location_id` | BIGINT FK → `locations` | Sí | Dónde está físicamente la unidad: una ubicación de su empresa, por la llave `(current_location_id, company_id)` → `locations (id, company_id)` | Vacío mientras no ha ingresado; con el ingreso registrado no queda vacío (`vehicles_arrived_location_ck`). Apunta siempre a una ubicación, aunque sea la sede propia, para que "¿dónde está?" se responda igual en todos los casos |
| `current_status_id` | BIGINT FK → `vehicle_statuses` | No | En qué estado del ciclo de vida está | Ver §8.2 |
| `legacy_number` | INTEGER | Sí | El número correlativo que la unidad tenía en el Excel | Solo lo lleva una unidad de la carga inicial, como referencia a reportes antiguos. No se repite dentro de la empresa y la marca comercial: lo revisa el servicio, también al cambiar de marca una unidad migrada (`409 VEHICLE_LEGACY_NUMBER_CONFLICT`). No se generan números nuevos: ver abajo |
| `transfer_date` | DATE | Sí | Fecha en que dejó de ser de la empresa | Es cuando el activo sale de los libros. Vacío significa que sigue siendo de la empresa |
| `transfer_reason` | VARCHAR(30) | Sí | Por qué se traspasó: `fin_contrato`, `venta_directa` u `otro` (`vehicles_transfer_reason_ck`) | Un traspaso por fin de contrato y una venta directa tienen tratamientos contables distintos |
| `transfer_owner_name` | VARCHAR(150) | Sí | A quién se traspasó, como lo dice el traspaso, sin espacios alrededor | El exportable muestra el propietario vigente (guía, columna 50), y el sistema no tiene clientes a los que apuntar. Las tres columnas van juntas: las tres llenas o las tres vacías (`vehicles_transfer_whole_ck`, D-223) |
| `annulled_at` | TIMESTAMPTZ | Sí | Cuándo se anuló la unidad | Se marca cuando la compra se deshizo: con «Anular unidad» o con una nota de crédito por «anulación de unidad» que deja su valor en cero (§9.6). La fila no se borra porque su historial debe seguir siendo explicable |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Cuándo y quién registró la unidad | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Última modificación | — |

**Relaciones.** Apunta a `companies`, `countries`, `commercial_brands`, `vehicle_models`, `colors`, `locations`, `vehicle_statuses` y `users`. Le apuntan el historial de estados, las lecturas de kilometraje, las instalaciones de equipos y los equipos del inventario instalados en ella, los documentos —también los seguros—, las llaves, las declaraciones del impuesto vehicular, las cesiones a fondos, las líneas de factura y las imputaciones de los pagos.

**Restricciones.** `vehicles_vin_uq`, el VIN único; `vehicles_country_plate_uq`, único parcial sobre `(country_id, plate)` cuando hay placa; y `vehicles_id_company_uq UNIQUE (id, company_id)`, el destino de las llaves compuestas de las tablas que la nombran, que así no apuntan a una unidad de otra empresa. Los `CHECK` de las columnas están en la tabla y en §11.1. Row Level Security por `company_id`, con políticas para leer, insertar y actualizar; la cuenta de la aplicación no borra.

**Ejemplo**

| id | company_id | commercial_brand_id | model_id | vin | plate | model_year | current_location_id | current_status_id |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 · Millennium Perú | 1 · Lizzo | 1 · CHEVROLET SAIL SEDAN | 9BGKS69X0LG123456 | ABC123 | 2025 | 1 · Patio central | 2 · Disponible |
| 2 | 1 · Millennium Perú | 2 · Lima Bikes | 4 · BAJAJ DISCOVER 125-ST | MD2A11CY6LWA12345 | *(vacía)* | 2026 | 1 · Patio central | 1 · En habilitación |

La segunda unidad todavía no tiene placa: llega con la inmatriculación.

**Reglas de negocio**

- El VIN no se repite en todo el sistema y tiene 17 caracteres, sin las letras I, O ni Q.
- La placa no se repite dentro de un mismo país, y se guarda normalizada —mayúsculas, sin guiones, puntos ni espacios— porque la restricción de unicidad no distingue `ABC-123` de `ABC123`.
- Corregir un VIN o una placa ya registrados es un cambio delicado: los cruces con el SAT y con garantía mobiliaria dependen de la placa. Se corrigen con su propio permiso, `stock.corregir_vin` (`PUT /vehicles/{id}/vin`) o `stock.corregir_placa` (`PUT /vehicles/{id}/plate`), con su motivo, y cada corrección deja su fila en la bitácora (§13.1). La primera placa no es una corrección: es un hito de la habilitación (§11.1).
- El tipo de vehículo sale del modelo y no se puede contradecir desde la unidad.
- El modelo de una unidad no cambia. Una unidad con una línea vigente de una factura de compra tampoco cambia de año (`422 VEHICLE_MODEL_YEAR_LOCKED`): lo que dice el comprobante y lo que dice la unidad no pueden separarse (D-160).
- Una unidad nueva no se registra con un modelo inactivo, ni con uno cuya marca o tipo de vehículo estén inactivos; la que ya lo tiene lo conserva y se sigue editando (D-108, como D-84). Desde su primera unidad, el tipo del modelo queda fijo: `vehiclecatalog` se lo pregunta a `fleet`, y `fleet` no le avisa nada (§7.3, D-282).
- La unidad no se borra nunca. Si una nota de crédito anula la compra, o alguien la anula con `stock.anular_vehiculo` (`POST /vehicles/{id}/annulment`), se marca como anulada; si se traspasa, se registra la fecha. Una unidad anulada no admite ninguna escritura (`422 VEHICLE_ANNULLED`).
- **El propietario vigente se deduce**: si no hay fecha de traspaso, es la empresa; si la hay, es `transfer_owner_name`. No hay un campo que diga si sigue siendo de la empresa, para que no pueda contradecir a la fecha.
- **Solo se traspasa una unidad en En traspaso o en Inactivo** (D-223, D-239): una unidad que sigue en la flota no puede ser de otro. El camino a En traspaso dice que el contrato terminó o que la unidad se vendió directo; el traspaso, el día en que el notario lo firmó, que puede ser después y no es futuro (`422 VEHICLE_TRANSFER_DATE_IN_FUTURE`). La unidad pasa a Inactivo por «Traspaso inscrito» solo con el traspaso registrado (§8.3). Una que llegó a Inactivo por otro camino lo registra ahí. Se registra con `stock.recuperar` (`PUT /vehicles/{id}/transfer`); lo registrado se corrige con justificación, y cada campo que cambia deja su fila en la bitácora (§13.1). Registrarlo en otro estado responde `422 VEHICLE_TRANSFER_NOT_ALLOWED`, que la pantalla dice «Solo se traspasa una unidad que salió de la flota: En traspaso o Inactivo». La ficha ofrece «Registrar traspaso» donde `stock.recuperar` actúa sobre la unidad y el estado lo admite.

**No se generan correlativos nuevos.** El `N°` del Excel se conserva solo en las unidades migradas, como referencia. El orden de registro lo da la fecha de alta y la identificación, el VIN y la placa.

### 8.2 `vehicle_statuses` — Estados del vehículo

La semilla trae doce estados: los nueve del flujograma, Robado y Pérdida total (D-219, D-220), y En traspaso (D-239). El catálogo admite estados nuevos.

**Millennium coloca sus unidades en leasing.** Firmar un contrato no vende la unidad: sigue siendo de la empresa hasta su traspaso (D-20), puede volver por incumplimiento y entregarse a otra persona. Por eso el estado se llama «Contrato firmado» y su código es `CONTRATO_FIRMADO`, y el de su camino, `FIRMA_CONTRATO` (D-218, D-251). La venta real es «Venta directa» (`VENTA_DIRECTA`), que lleva a En traspaso (D-239). Un estado existe si la unidad tiene salidas distintas o se cuenta distinto; si solo cambia el porqué, es un motivo (§8.3).

**Por qué es una tabla y no una lista fija.** Porque la lista puede crecer. Si estuviera escrita dentro del programa, agregar un estado obligaría a modificar el sistema y volver a instalarlo; siendo una tabla, es cargar una fila.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `code` | VARCHAR(30) UNIQUE | No | Código corto, de letras mayúsculas, dígitos y guiones bajos (`vehicle_statuses_code_ck`): `DISPONIBLE`, `ACTIVO`, `CUSTODIA`. No cambia: la edición no lo toca | Es el que usan las reglas del sistema |
| `name` | VARCHAR(60) | No | Nombre visible | — |
| `category` | VARCHAR(20) | No | Familia a la que pertenece: `comercial`, `productivo`, `recuperacion` o `terminal` (`vehicle_statuses_category_ck`) | El flujograma agrupa los estados por familia, y los indicadores se calculan por familia sin enumerar estados: el porcentaje de activación cuenta las unidades de `productivo` sobre las de `productivo` y `recuperacion`, las paralizadas (§10.5) |
| `generates_revenue` | BOOLEAN | No | Si la unidad genera ingresos estando en este estado | La semilla lo marca solo en Activo. Se guarda y se edita en el catálogo; ningún cálculo lo lee |
| `is_initial` | BOOLEAN | No | Si una unidad recién registrada nace en este estado. Por defecto `FALSE` | Hoy es "En habilitación". Hay uno solo (`vehicle_statuses_initial_uq`, `409 VEHICLESTATUS_INITIAL_CONFLICT`), y no se desactiva. Marcarlo evita que el estado inicial quede escrito en el programa |
| `requires_enablement` | BOOLEAN | No | Si entrar a mano a este estado exige la habilitación completa. Por defecto `FALSE` | La semilla lo marca en Disponible, que el flujograma define como «unidades listas para entrega a cliente». Escrito como dato, la puerta no depende del camino por el que se llega (D-164). En Disponible queda fijo: no se desmarca (`vehicle_statuses_enablement_gate_ck`, `422 VEHICLESTATUS_ENABLEMENT_LOCKED`, D-170). La semilla también lo marca en Contrato firmado, donde se puede desmarcar (D-184) |
| `requires_security_equipment` | BOOLEAN | No | Si entrar a mano a este estado exige instalados los equipos de seguridad de la unidad. Por defecto `FALSE` | La semilla lo marca en Contrato firmado y en Activo: una unidad con un cliente no se queda sin el GPS, que permite vigilarla, cortarle el motor y recuperarla (D-260). Se marca al editar el estado, como `requires_enablement` |
| `blocks_equipment_changes` | BOOLEAN | No | Si en este estado se congela el equipamiento de la unidad. Por defecto `FALSE` | La semilla lo marca en Robado: nadie de la empresa tiene la unidad, así que no se instala, reemplaza ni retira ningún equipo (D-260). La fija el sistema: el catálogo no la cambia (`422 VEHICLESTATUS_EQUIPMENT_FREEZE_LOCKED`, D-293), y un estado nuevo nace sin ella |
| `is_active` | BOOLEAN | No | Si se sigue usando | Permite retirar un estado sin tocar el historial de las unidades que pasaron por él |

**Relaciones.** Le apuntan `vehicles` (estado actual), `status_change_reasons` como origen, destino y estado del regreso automático, y `vehicle_status_history`.

**La semilla**

| id | code | name | category | genera ingresos | exige la habilitación | exige los equipos de seguridad | congela el equipamiento |
|---|---|---|---|---|---|---|---|
| 1 | `HABILITACION` | En habilitación *(inicial)* | `comercial` | No | No | No | No |
| 2 | `DISPONIBLE` | Disponible | `comercial` | No | Sí | No | No |
| 3 | `CONTRATO_FIRMADO` | Contrato firmado | `comercial` | No | Sí | Sí | No |
| 4 | `ACTIVO` | Activo | `productivo` | Sí | No | Sí | No |
| 5 | `MECANICA` | Mecánica | `recuperacion` | No | No | No | No |
| 6 | `SINIESTRO` | Siniestro | `recuperacion` | No | No | No | No |
| 7 | `CUSTODIA` | Custodia | `recuperacion` | No | No | No | No |
| 8 | `PAP` | Puesta a punto | `recuperacion` | No | No | No | No |
| 9 | `INACTIVO` | Inactivo | `terminal` | No | No | No | No |
| 10 | `ROBADO` | Robado | `terminal` | No | No | No | Sí |
| 11 | `PERDIDA_TOTAL` | Pérdida total | `terminal` | No | No | No | No |
| 12 | `EN_TRASPASO` | En traspaso | `terminal` | No | No | No | No |

Los doce están activos.

**El catálogo de estados.** Se mantiene en Catálogos › Estados y motivos (`/api/v1/vehicle-statuses`): se lee con `catalogos.ver`, y se crea, se corrige y se activa o desactiva con `catalogos.crear_estados`, `catalogos.editar_estados` y `catalogos.desactivar_estados`, que la semilla da solo al superadministrador. Un estado nuevo nace activo y sin ninguna de las tres marcas. El código no se repite (`409 VEHICLESTATUS_CODE_CONFLICT`). No se desactivan el estado inicial (`422 VEHICLESTATUS_INITIAL_RETIREMENT_NOT_ALLOWED`), un estado al que un camino abierto mueve solas las unidades (`422 VEHICLESTATUS_AUTO_TARGET_RETIREMENT_NOT_ALLOWED`), En habilitación mientras «Pierde un requisito» llegue a él (abajo) ni En traspaso e Inactivo (abajo).

**La puerta de Disponible** (D-164). Un cambio de estado a mano hacia un estado con `requires_enablement` —por «Habilitación completa» o por «Reacondicionada»— exige que el estado de habilitación sea *Listo para entrega* (§11.9); si no lo es, se rechaza nombrando lo que falta (`422 VEHICLE_ENABLEMENT_INCOMPLETE`). El regreso automático de Contrato firmado a las 48 h no la aplica mientras ese estado la exige: deshace una entrega que no ocurrió, y la unidad no pudo perder un requisito. Si se desmarca (D-184), el regreso deja en Contrato firmado la unidad a la que le falta algo. Salir de Puesta a punto hacia un estado marcado exige además la revisión física de la unidad (D-217). Ningún otro camino mueve sola una unidad a un estado marcado (`422 STATUSCHANGEREASON_AUTO_TARGET_GATED`; y, al marcar un estado al que caminos abiertos la moverían sola, `422 VEHICLESTATUS_ENABLEMENT_AUTO_TARGET`, que los nombra), y el estado inicial no se marca (`422 VEHICLESTATUS_ENABLEMENT_INITIAL`): así la puerta no se apaga desde el catálogo (D-170). Pasa la puerta la unidad a la que no le falta nada —sin ninguna de las filas 1 a 4 de §11.9—, esté *Listo para entrega* o *Entregado*, así que una unidad reacondicionada vuelve a Disponible (D-183). **La puerta se sostiene fuera de Disponible** (D-184): en un estado marcado que no es Disponible —Contrato firmado en la semilla— no se retira un requisito sin reemplazo —el GPS, la pantalla que corresponde, las placas físicas o el ingreso— (`422 VEHICLE_ENABLEMENT_HELD_BY_STATUS`): un equipo se reemplaza, y si no hay repuesto, la unidad espera el regreso automático y lo pierde ya en Disponible. La unidad está comprometida con un cliente, y el regreso no lee la puerta. **En Disponible, perder un requisito se registra siempre** (D-260): retirar sin reemplazo un equipo que la unidad exige, vaciar las placas físicas o vaciar el ingreso se guarda, y en la misma operación la unidad pasa a En habilitación por el camino «Pierde un requisito» (`PIERDE_REQUISITO`, §8.3), con una fila del historial firmada por quien escribió que nombra el requisito perdido (§8.4). Lo autoriza el permiso de la escritura —`habilitacion.gestionar_equipos` o `habilitacion.registrar_hitos`—, no el del camino, y el paso entra a En habilitación por la misma puerta que un cambio a mano. En habilitación no se marca con la puerta ni con los equipos de seguridad (`422 VEHICLESTATUS_ENABLEMENT_REQUIREMENT_LOSS_TARGET`, `VEHICLESTATUS_SECURITY_REQUIREMENT_LOSS_TARGET`), así que esa entrada no se detiene. Si el camino no está abierto o En habilitación está desactivado, no se guarda nada (`422 VEHICLE_REQUIREMENT_LOSS_PATH_MISSING`). La unidad no vuelve sola: la devuelve una persona por «Habilitación completa», a través de la puerta. Así se registra como retirado un GPS que falló o que se robaron, en vez de seguir figurando como instalado.

**Los equipos de seguridad** (D-260). A un estado con `requires_security_equipment` se entra solo a mano, y entrar a mano exige instalados los equipos de seguridad que aplican a la unidad —los que la configuración de `fleet` marca con `secures_unit` en el tipo de vehículo de la unidad, salvo el que su modelo trae de fábrica (§11.9)—: si falta uno, se rechaza nombrándolo (`422 VEHICLE_SECURITY_EQUIPMENT_MISSING`), después de la puerta de la habilitación, y la ficha muestra retenido el camino hacia ese estado mientras falte. Lo piden, entre otros, «Firma de contrato» y «Entrega al cliente», y «Mantenimiento finalizado», «Reparación finalizada» y «Cliente regulariza», que devuelven la unidad a Activo. El alta, la carga inicial y el regreso automático no son una entrada a mano y no lo revisan, así que el catálogo no deja que una unidad llegue a un estado marcado de otro modo: el estado inicial no se marca, ni un estado marcado pasa a ser el inicial (`422 VEHICLESTATUS_SECURITY_INITIAL`); un estado no se marca mientras un camino abierto mueve solas las unidades a él (`422 VEHICLESTATUS_SECURITY_AUTO_TARGET`, que nombra esos caminos); y un camino abierto que mueve solas las unidades no lleva a un estado marcado (§8.3). A diferencia de la puerta, el regreso desde Contrato firmado no es una excepción: mientras «Firma de contrato» devuelva sola la unidad a Disponible, Disponible no se marca. **Mientras la unidad está en un estado marcado**, un equipo de seguridad que le aplica se reemplaza en el mismo acto, y retirarlo sin reemplazo se rechaza (`422 VEHICLE_SECURITY_EQUIPMENT_HELD_BY_STATUS`); en Contrato firmado responde antes la puerta que se sostiene. Para retirarlo sin repuesto, la unidad sale antes de Activo —a Mecánica por «Falla» o «Alerta de sistema», a Siniestro o a Custodia— y ahí se registra; así se registra también un GPS robado o desconectado en la calle. En En habilitación, Mecánica, Siniestro, Custodia y Puesta a punto el retiro sin reemplazo se permite: la vuelta la cuidan esta regla, la puerta y la revisión física (D-217).

**El equipamiento congelado** (D-260). En un estado con `blocks_equipment_changes` —Robado, el único, porque la marca la fija el sistema y el catálogo no la cambia (D-293)— no se instala, reemplaza ni retira ningún equipo (`422 VEHICLE_EQUIPMENT_CHANGES_BLOCKED_BY_STATUS`), porque nadie de la empresa tiene la unidad; corregir el costo o completar el serial no son actos físicos y se permiten. Al recuperarla, la revisión física registra cómo llegó (D-217). Custodia no lleva la marca, aunque la unidad esté incautada o en un depósito: el sistema no registra cuándo la libera la autoridad, y la marca le impediría recibir su GPS antes de volver a Activo. La baja definitiva de una unidad Robada, a Inactivo, no espera a que alguien retire sus equipos del inventario: los retira ella misma, por robo (§8.3, D-289).

**En traspaso** (D-239). Es el tiempo en que la notaría inscribe el traspaso de una unidad cuyo contrato terminó o que se vendió directo. Es de familia `terminal` y sin ingresos: no cuenta en el porcentaje de activación ni como paralizada (§10.5). Su código, como el de `INACTIVO`, lo leen las reglas del traspaso. Ni En traspaso ni Inactivo se desactivan: por ellos una unidad sale de la flota y se traspasa, y desactivarlos responde `422 VEHICLESTATUS_TRANSFER_RETIREMENT_NOT_ALLOWED` (`VehicleStatus.changeStatus`). Se entra desde Activo, por «Contrato completado» o «Venta directa», y desde Disponible, por «Venta directa»; se sale solo a Inactivo, por «Traspaso inscrito», con el traspaso ya registrado (§8.1, §8.3). Su tolerancia es lo que tarda la notaría: sus caminos de entrada tienen 720 horas con «avisar» (D-240). En la semilla está activo, no es el inicial y no lleva ninguna marca.

### 8.3 `status_change_reasons` — Caminos permitidos, motivos y tolerancias

Una sola tabla en lugar de dos. Como **todo cambio de estado exige motivo**, el motivo puede llevar consigo de dónde a dónde va: los caminos permitidos son los pares distintos que aparecen aquí. Separarlos en dos tablas agregaba un salto más a la cadena sin permitir expresar nada nuevo — un camino sin ningún motivo cargado sería inusable.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `from_status_id` | BIGINT FK → `vehicle_statuses` | Sí | Estado de origen. Vacío significa el alta de la unidad | — |
| `to_status_id` | BIGINT FK → `vehicle_statuses` | No | Estado de destino, distinto del origen (`status_change_reasons_moves_ck`) | Solo existen los cambios que figuran aquí. De Inactivo no se vuelve: no hay fila con ese origen, y no se puede declarar (abajo) |
| `code` | VARCHAR(30) | No | Código del motivo, de letras mayúsculas, dígitos y guiones bajos: `MANT_PREVENTIVO`, `CHOQUE`, `MOROSIDAD`. No se repite en su camino: `status_change_reasons_path_code_uq UNIQUE NULLS NOT DISTINCT (from_status_id, to_status_id, code)` | — |
| `name` | VARCHAR(80) | No | Nombre visible | Es lo que elige el usuario al mover la unidad |
| `sla_hours` | INTEGER | Sí | Cuántas horas se tolera la unidad en ese estado por ese motivo; mayor que cero | Es lo que dispara la alerta. Vacío significa que ese caso no se mide |
| `on_breach` | VARCHAR(20) | Sí | Qué hacer al vencerse: `avisar` o `mover_sola`. Solo con tolerancia (`status_change_reasons_breach_needs_sla_ck`) | El flujograma pide que una unidad con contrato firmado y sin entregar vuelva a Disponible a las 48 horas. Escrito así, ese automatismo se configura en vez de programarse |
| `auto_transition_to_status_id` | BIGINT FK → `vehicle_statuses` | Sí | A qué estado mover la unidad si el automatismo aplica. Lleno si y solo si `on_breach` es `mover_sola` (`status_change_reasons_auto_transition_ck`), y distinto del destino | — |
| `requires_permission_id` | BIGINT FK → `permissions` | Sí | El permiso que exige recorrer el camino, siempre uno del módulo `stock`. Vacío = `stock.cambiar_estado` (D-100) | Quién recorre cada camino es un dato, como los caminos: habilitar, firmar contratos, entregar, atender en taller y recuperar se dan por separado (§5.6) |
| `is_active` | BOOLEAN | No | Si el motivo sigue disponible. Por defecto `TRUE` | Desactivar todos los motivos de un par cierra ese camino sin borrar el historial de quienes ya lo recorrieron |
| `is_automatic` | BOOLEAN | No | Si es el motivo automático reservado de un regreso automático: lo crea el sistema, no se ofrece a las personas y no se edita ni se cierra por la API. Por defecto `FALSE`. Uno automático tiene origen, código `REGRESO_AUTOMATICO` y ni tolerancia ni permiso (`status_change_reasons_automatic_ck`) | Es el motivo con que el regreso automático escribe su fila del historial. Sin él, esa fila tendría que nombrar el motivo de otro camino —el de la firma de contrato que venció— y el historial diría que la unidad volvió a Disponible por una firma de contrato (D-110) |

**Relaciones.** Apunta dos veces a `vehicle_statuses`, como origen y como destino, y una tercera cuando hay automatismo, y a `permissions`. Le apunta `vehicle_status_history`.

**Restricciones.** Además de las de la tabla: `status_change_reasons_registration_uq`, único parcial sobre `to_status_id` de los caminos de alta abiertos, salvo los de `MIGRACION_INICIAL`; y el índice `status_change_reasons_path_idx (from_status_id, to_status_id)`. La cuenta de la aplicación lee, inserta y actualiza, y nunca borra.

**La semilla**

Son los caminos abiertos con que nace toda base, con su tolerancia y su permiso. «—» en el permiso es un camino sin permiso propio: los de alta, que recorre el registro de la unidad, y el motivo automático.

| desde | hacia | motivo | tolerancia | al vencerse | permiso |
|---|---|---|---|---|---|
| *(alta)* | En habilitación | Registro de compra (`REGISTRO_COMPRA`) | — | — | — |
| *(alta)* | En habilitación, Disponible o Activo | Migración inicial (`MIGRACION_INICIAL`, D-202) | — | — | — |
| En habilitación | Disponible | Habilitación completa (`HAB_COMPLETA`) | 720 h | Avisar | `stock.habilitar` |
| Disponible | En habilitación | Pierde un requisito (`PIERDE_REQUISITO`, D-184, D-260) | 72 h | Avisar | `stock.habilitar` |
| Disponible | Contrato firmado | Firma de contrato (`FIRMA_CONTRATO`) | 48 h | Volver a Disponible | `stock.vender` |
| Disponible | En traspaso | Venta directa (`VENTA_DIRECTA`, D-239) | 720 h | Avisar | `stock.recuperar` |
| Contrato firmado | Disponible | Regreso automático por vencimiento (`REGRESO_AUTOMATICO`) *(automático)* | — | — | — |
| Contrato firmado | Activo | Entrega al cliente (`ENTREGA_CLIENTE`) | — | — | `stock.entregar` |
| Activo | Mecánica | Mantenimiento preventivo (`MANT_PREVENTIVO`) | 72 h | Avisar | `stock.atender_en_taller` |
| Activo | Mecánica | Falla (`FALLA`) | 120 h | Avisar | `stock.atender_en_taller` |
| Activo | Mecánica | Alerta de sistema (`ALERTA_SISTEMA`) · Kilometraje (`KILOMETRAJE`) · Tiempo (`TIEMPO`) | 72 h | Avisar | `stock.atender_en_taller` |
| Activo | Siniestro | Choque (`CHOQUE`) | 480 h | Avisar | `stock.atender_en_taller` |
| Activo | Siniestro | Accidente (`ACCIDENTE`) · Robo frustrado (`ROBO_FRUSTRADO`) · Daños a terceros (`DANOS_TERCEROS`) | 480 h | Avisar | `stock.atender_en_taller` |
| Activo | Custodia | Morosidad (`MOROSIDAD`) | 720 h | Avisar | `stock.recuperar` |
| Activo | Custodia | Incautación (`INCAUTACION`) · Depósito (`DEPOSITO`) · Otros incumplimientos (`OTROS_INCUMPLIMIENTOS`) | 720 h | Avisar | `stock.recuperar` |
| Activo | Custodia | Comisaría (`COMISARIA`) · Devolución voluntaria (`DEVOLUCION_VOLUNTARIA`) | 168 h | Avisar | `stock.recuperar` |
| Activo | Robado | Robo (`ROBO`) · Autorrobo (`AUTORROBO`) · Fraude (`FRAUDE`) | 720 h | Avisar | `stock.recuperar` |
| Activo | En traspaso | Contrato completado (`CONTRATO_COMPLETADO`) · Venta directa (`VENTA_DIRECTA`, D-239) | 720 h | Avisar | `stock.recuperar` |
| En traspaso | Inactivo | Traspaso inscrito (`TRASPASO_INSCRITO`, D-239) | — | — | `stock.recuperar` |
| Mecánica | Activo | Mantenimiento finalizado (`MANT_FINALIZADO`) | — | — | `stock.atender_en_taller` |
| Mecánica | Puesta a punto | No asumida (`NO_ASUMIDA`) | 168 h | Avisar | `stock.atender_en_taller` |
| Siniestro | Activo | Reparación finalizada (`REPARACION_FINALIZADA`) | — | — | `stock.atender_en_taller` |
| Siniestro | Puesta a punto | No asumida (`NO_ASUMIDA`) | 168 h | Avisar | `stock.atender_en_taller` |
| Siniestro | Pérdida total | Pérdida total (`PERDIDA_TOTAL`) | 720 h | Avisar | `stock.recuperar` |
| Custodia | Activo | Cliente regulariza (`CLIENTE_REGULARIZA`) | — | — | `stock.recuperar` |
| Custodia | Puesta a punto | Resolución de contrato (`RESOLUCION_CONTRATO`) | 168 h | Avisar | `stock.recuperar` |
| Custodia | Robado | Robo (`ROBO`) · Autorrobo (`AUTORROBO`) · Fraude (`FRAUDE`) | 720 h | Avisar | `stock.recuperar` |
| Robado | Puesta a punto | Recuperado (`RECUPERADO`) | 168 h | Avisar | `stock.recuperar` |
| Robado | Inactivo | Baja definitiva (`BAJA_DEFINITIVA`) | — | — | `stock.recuperar` |
| Pérdida total | Puesta a punto | Recupera valor (`RECUPERA_VALOR`) | 168 h | Avisar | `stock.recuperar` |
| Pérdida total | Inactivo | Baja definitiva (`BAJA_DEFINITIVA`) | — | — | `stock.recuperar` |
| Puesta a punto | Disponible | Reacondicionada (`REACONDICIONADA`) | 720 h | Avisar | `stock.atender_en_taller` |
| Puesta a punto | Inactivo | Devolución al proveedor (`DEVOLUCION_PROVEEDOR`, D-265): solo la unidad «Devuelta al proveedor» | — | — | `stock.recuperar` |

La semilla trae además cuatro motivos cerrados: Choque de Activo a Mecánica (480 h, «avisar»), y Venta directa de Disponible a Inactivo, y Contrato completado y Venta directa de Activo a Inactivo, sin tolerancia. El historial que los nombra sigue explicado.

Las filas de Mecánica muestran para qué sirve la tabla: mismo camino, distinta expectativa según por qué entró la unidad. La fila de Contrato firmado a Disponible es el motivo automático del regreso de la firma: nadie la elige. Activo y Disponible no van directo a Inactivo por «Contrato completado» ni por «Venta directa»: pasan por En traspaso (D-239). Sin tolerancia quedan los caminos de alta, los que llegan a Activo y a Inactivo y el motivo automático; todos los demás avisan, salvo «Firma de contrato», que mueve sola la unidad.

**Reglas de negocio**

- Un cambio de estado que no figure aquí se rechaza (`422 STATUS_TRANSITION_NOT_ALLOWED`, o `STATUSCHANGEREASON_TARGET_MISMATCH` si el motivo es de otro destino). No es una advertencia: la unidad no se mueve.
- Todo cambio registra fecha, hora, usuario y motivo (`POST /vehicles/{id}/status-changes`). Es la exigencia del flujograma y no admite excepción.
- El tiempo límite se cuenta desde el momento del cambio (`due_at`, §8.4), y al pasarse la unidad aparece entre las vencidas: el inventario las filtra (`GET /vehicles?overdue=true`).
- La única transición que ocurre sola es la que tiene configurado un estado de destino al vencerse. Todas las demás las hace una persona. La hace un proceso programado de `fleet`, en una sola instancia, con el alcance `SYSTEM` y firmado por la cuenta `SYSTEM`, que corre de nuevo `FLEET_STATUS_TOLERANCE_CHECK_INTERVAL` después de terminar la vez anterior (5 minutos por omisión).
- **Quién mantiene los caminos.** Se leen con `catalogos.ver` y se crean, se corrigen y se abren o cierran con `catalogos.crear_estados`, `catalogos.editar_estados` y `catalogos.desactivar_estados` (`/api/v1/status-change-reasons`), en Catálogos › Estados y motivos. El origen, el destino y el código no cambian, porque son el camino; se corrigen el nombre, la tolerancia, el regreso automático y el permiso, que es siempre uno de `stock` (`422 STATUSCHANGEREASON_PERMISSION_OUTSIDE_MODULE`). El código no se repite en su camino (`409 STATUSCHANGEREASON_CODE_CONFLICT`). No se declara ni se reabre un camino que salga de Inactivo (`422 STATUSCHANGEREASON_ORIGIN_OUT_OF_FLEET`).
- **Los caminos de alta** no tienen origen ni permiso propio (`422 STATUSCHANGEREASON_REGISTRATION_PERMISSION_NOT_ALLOWED`): los recorre el registro de la unidad, con `stock.crear_vehiculo`. Llevan al estado inicial (`422 STATUSCHANGEREASON_REGISTRATION_TARGET_NOT_INITIAL`), y hay uno solo abierto hacia cada estado (`409 STATUSCHANGEREASON_REGISTRATION_CONFLICT`). Los tres de «Migración inicial» quedan fuera de esas dos reglas: por ellos entra cada unidad de la carga inicial (§11.8), y su código no se declara en ningún camino (`422 STATUSCHANGEREASON_CODE_RESERVED`).
- **Un camino que mueve sola la unidad** no lleva a un estado desactivado (`422 STATUSCHANGEREASON_AUTO_TARGET_INACTIVE`) ni a Inactivo (`422 STATUSCHANGEREASON_AUTO_TARGET_OUT_OF_FLEET`), ni a uno con `requires_enablement`, salvo que la unidad espere en Contrato firmado (`422 STATUSCHANGEREASON_AUTO_TARGET_GATED`, §8.2). Se revisa al guardarlo abierto y al reabrirlo.
- **Ningún camino que mueve sola la unidad lleva a un estado con `requires_security_equipment`** (D-260): a ese estado se entra solo a mano, que revisa los equipos de seguridad (§8.2). Un camino así no se guarda, no se edita abierto ni se reabre (`422 STATUSCHANGEREASON_AUTO_TARGET_SECURED`, que nombra el estado), espere donde espere la unidad: la excepción que la puerta hace con el regreso desde Contrato firmado no vale aquí. Hoy el único camino que mueve solo, «Firma de contrato», devuelve la unidad a Disponible, que no lleva la marca.
- **«Pierde un requisito» es también un camino del sistema** (D-260). Por él pasa a En habilitación, en la misma operación, la unidad de Disponible a la que una escritura le quita un requisito (§8.2), y una persona lo sigue recorriendo a mano, con `stock.habilitar`. Por eso su código, `PIERDE_REQUISITO`, queda fijo en ese camino: declararlo en otro camino, también en uno de alta, responde `422 STATUSCHANGEREASON_CODE_RESERVED`, como `MIGRACION_INICIAL`, con un mensaje que nombra el código; en su propio camino es el duplicado de siempre (`409 STATUSCHANGEREASON_CODE_CONFLICT`). El camino no se cierra (`422 STATUSCHANGEREASON_REQUIREMENT_LOSS_LOCKED`), y En habilitación no se desactiva mientras el camino llegue a él (`422 VEHICLESTATUS_REQUIREMENT_LOSS_RETIREMENT_NOT_ALLOWED`), aunque ya no sea el estado inicial. Su nombre, su tolerancia y su permiso se siguen editando. La semilla lo trae abierto, con 72 horas y «avisar».
- **El regreso automático tiene su propio motivo** (D-110). Al guardar abierto un camino de A a B que, al vencerse, mueve sola la unidad a C, el sistema asegura en la misma operación un motivo automático del camino de B a C: código `REGRESO_AUTOMATICO`, nombre «Regreso automático por vencimiento», abierto, sin permiso propio, sin tolerancia y con `is_automatic` verdadero. Si ese camino ya tiene uno, lo reutiliza: hay uno solo por camino. Con la semilla, la Firma de contrato, de Disponible a Contrato firmado, tiene el motivo automático de Contrato firmado a Disponible.
- Un motivo automático no se ofrece a las personas: no figura entre los caminos que se pueden recorrer al mover una unidad, y elegirlo se rechaza (`422 STATUSCHANGEREASON_AUTOMATIC_NOT_SELECTABLE`). Tampoco se edita ni se cierra por la API (`422 STATUSCHANGEREASON_AUTOMATIC_LOCKED`): lo mantiene el sistema.
- Un motivo no se borra: se desactiva, para que el historial siga siendo explicable.
- **Salir de Puesta a punto hacia un estado con `requires_enablement` pide la revisión física** (D-217): quien mueve la unidad confirma que revisó el GPS, la pantalla si corresponde, las placas y el documento vehicular, porque lo que la puerta lee se registró antes de que la unidad saliera. Sin esa confirmación el cambio se rechaza (`422 VEHICLE_PHYSICAL_CHECK_REQUIRED`), y la regla la decide el sistema por el estado de origen, no un motivo del catálogo: no se puede apagar. La ficha lista esos caminos (`allowedActions.physicalCheckReasonIds`).
- **Salir de la flota pasa por En traspaso** (D-239). Activo y Disponible no van a Inactivo por «Contrato completado» ni por «Venta directa»: van a En traspaso —Activo por los dos motivos, Disponible por «Venta directa»—, y de En traspaso se sale a Inactivo por «Traspaso inscrito» (`TRASPASO_INSCRITO`), todos con `stock.recuperar`. Los caminos hacia En traspaso tienen 720 horas con «avisar» (D-240). El último camino exige el traspaso registrado (§8.1): sin él responde `422 VEHICLE_TRANSFER_REQUIRED`. La regla es del sistema, como la revisión física: la deciden el estado de origen y el de destino (`TransferExitPolicy`), no un motivo del catálogo, así que no se apaga. Un cambio de estado se revisa en este orden: el camino, el permiso, la unidad anulada, la revisión física, la devolución al proveedor (D-265), los equipos del inventario instalados, al ir a Inactivo (D-264) —desde Robado, la revisión de su retiro (D-289)—, el traspaso, la puerta de la habilitación y los equipos de seguridad; los tres últimos los revisa la propia unidad al moverse (`Vehicle.transitionTo`). La ficha muestra deshabilitado, mientras falta el traspaso, el camino que lo exige (`allowedActions.transferHeldReasonIds`).
- **Una unidad que tuvo contrato y que una nota devolvió al proveedor sale de la flota por «Devolución al proveedor»** (D-265), un camino de Puesta a punto a Inactivo (`DEVOLUCION_PROVEEDOR`), y conserva su historial: no se anula, porque tuvo un contrato (D-250). Lo recorre quien tiene `stock.recuperar`, como todo camino de salida de la flota (D-221), y no tiene tolerancia, porque llega a Inactivo. **Solo lo recorre una unidad «Devuelta al proveedor»**, la que una nota de crédito vigente devolvió (§9.6): a otra no se le ofrece, ni deshabilitado, porque nada en su ficha lo destrabaría, y el cambio responde `422 VEHICLE_SUPPLIER_RETURN_REQUIRED` sin escribir nada. El dato lo responde compras por `UnitPurchases`, leído después del candado de la unidad, que también toman el registro y la anulación de la nota. La regla es de la unidad y lee el código del camino, así que el código no se declara en otro camino (`STATUSCHANGEREASON_CODE_RESERVED`); el camino se edita y se cierra como cualquiera.
- **Ninguna unidad llega a Inactivo con equipos del inventario instalados** (D-264). Por cualquier camino que no sale de Robado —«Traspaso inscrito», «Baja definitiva» desde Pérdida total, «Devolución al proveedor»— el cambio responde `422 VEHICLE_DEVICES_INSTALLED`, que nombra cada equipo, y no escribe nada: cada uno se retira antes en la habilitación de la unidad, con el destino de su motivo, «Sin falla» si está sano (§11.4). Así, al traspasar la unidad al cliente, el GPS se retira antes de cerrar el traspaso y vuelve al inventario. Se revisa después de la devolución al proveedor y antes del traspaso, y la ficha muestra esos caminos deshabilitados mientras haya equipos instalados (`allowedActions.devicesHeldReasonIds`). Lo de fábrica y un GPS que todavía no tiene su equipo no retienen. Desde Robado los equipos no retienen el cambio: «Baja definitiva» los retira ella misma (abajo).
- **La baja definitiva de una unidad Robada retira sola sus equipos del inventario** (D-289). En Robado el equipamiento está congelado (§8.2), así que nadie retira antes el GPS: el paso de Robado a Inactivo —hoy, «Baja definitiva»— retira en la misma operación cada equipo del inventario instalado. Su instalación se cierra con el motivo `robo` en el día del cambio —el momento que guarda su fila del historial—, en la zona de la empresa de la unidad, y el equipo pasa a Baja en la ubicación de la unidad, con su fila en la historia: «Retirado de la unidad {VIN} por robo, en la baja definitiva de la unidad» (§11.4). La regla es del sistema, como la del traspaso: la deciden el estado de origen y el de destino (`StolenUnitExitPolicy`), no el motivo, así que no se apaga desde el catálogo. Después del candado de la unidad se bloquean sus instalaciones abiertas con equipo, en una sentencia, y después sus equipos, por identificador ascendente; todo se revisa antes de escribir, y los retiros se escriben cuando la unidad ya aceptó el cambio, antes de su estado y de su fila del historial. Un equipo instalado el mismo día no se retira ese día: el cambio responde `422 VEHICLEEQUIPMENT_END_NOT_AFTER_START`, con la instalación, sin escribir nada, y la unidad sale al día siguiente. Lo de fábrica y un GPS que todavía no tiene su equipo quedan con su instalación abierta, y la anulación de la unidad Robada sigue retenida por sus equipos (D-264). Pérdida total no congela el equipamiento, así que su GPS se retira antes a mano, y su «Baja definitiva» espera ese retiro. La ficha lo dice antes del cambio: el camino viaja en `allowedActions.devicesRetiredReasonIds`, nunca en `devicesHeldReasonIds`, y el diálogo «Cambiar estado», al elegirlo, avisa «Los equipos del inventario instalados se retiran con el motivo «Robo» y pasan a Baja.», sin impedir el cambio.
- **Las tolerancias son datos** (D-240): toda base nace con las de la semilla, y las ajusta el superadministrador en Catálogos › Estados y motivos. Un cambio vale para los movimientos siguientes: el vencimiento se calcula al registrar cada movimiento (`due_at`, §8.4), y el historial solo se inserta.

### 8.4 `vehicle_status_history` — Historial de estados

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa de la unidad, copiada de ella al escribir la fila; la llave `(vehicle_id, company_id)` → `vehicles (id, company_id)` no deja que sea otra | El historial se consulta por sí solo y crece con cada cambio: con su propia empresa, la base lo separa por empresa sin pasar por la unidad (§2.5, D-111). La empresa de una unidad no cambia, así que nunca discrepa con la de la unidad |
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad | — |
| `from_status_id` | BIGINT FK → `vehicle_statuses` | Sí | Estado anterior. Vacío en el alta | — |
| `to_status_id` | BIGINT FK → `vehicle_statuses` | No | Estado nuevo | — |
| `reason_id` | BIGINT FK → `status_change_reasons` | No | Qué camino y por qué motivo se movió | Sin el motivo, dentro de seis meses nadie puede explicar por qué esa unidad estuvo un mes parada |
| `changed_by` | BIGINT FK → `users` | No | Quién lo hizo. El usuario del sistema cuando fue automático | — |
| `changed_at` | TIMESTAMPTZ | No | Cuándo | — |
| `due_at` | TIMESTAMPTZ | Sí | Cuándo vence la tolerancia de este motivo: `changed_at` más `sla_hours` | Se calcula al registrar el cambio. Se guarda para poder listar las unidades vencidas sin recalcular el plazo de todo el historial en cada consulta (índice parcial `vehicle_status_history_due_at_idx`) |
| `notes` | TEXT | Sí | Detalle libre | — |
| `physically_verified` | BOOLEAN | No | Si quien movió la unidad confirmó que la revisó físicamente. Por defecto `FALSE` | Solo lo pide salir de Puesta a punto hacia un estado con `requires_enablement` (D-217). Quién y cuándo ya están en la fila |

**Relaciones.** Apunta a `companies`, a `vehicles`, a `vehicle_statuses` como origen y destino, a `status_change_reasons` y a `users`.

**Ejemplo** — la vida de una unidad en cuatro movimientos:

| desde | hacia | motivo | cuándo | vence |
|---|---|---|---|---|
| *(alta)* | En habilitación | Registro de compra | 03/02/2026 | — |
| En habilitación | Disponible | Habilitación completa | 18/02/2026 | 20/03/2026 |
| Disponible | Contrato firmado | Firma de contrato | 02/03/2026 09:10 | 04/03/2026 09:10 |
| Contrato firmado | Activo | Entrega al cliente | 03/03/2026 16:20 | — |

La cuarta fila es la fecha de entrega: no hay un campo aparte para ella.

**Reglas de negocio**

- El historial no se edita ni se borra: la cuenta de la aplicación solo lee e inserta, y Row Level Security tiene políticas para leer e insertar. Un error se corrige con un cambio nuevo, no reescribiendo el anterior. Se lee con `GET /vehicles/{id}/status-changes`.
- La fila de un regreso automático nombra el motivo automático de su camino (§8.3), la firma el usuario del sistema y no lleva vencimiento, porque ese motivo no tiene tolerancia (D-110).
- **La fila de una unidad de Disponible que pierde un requisito** (D-260) nombra el camino «Pierde un requisito», de Disponible a En habilitación (§8.3). La firma quien retiró el equipo o vació el hito, no el usuario del sistema, porque es consecuencia de su escritura y se escribe en la misma operación (§8.2). Su `notes` dice qué requisito se perdió, como lo nombra el rechazo de un requisito retenido: el código del tipo de equipo, `platesReceivedDate` o `arrivalDate`. Vence según la tolerancia del camino, como cualquier otra fila: con la semilla, a las 72 horas. No lleva la revisión física (`physically_verified` en falso).
- La empresa de cada fila es la de su unidad, y la base separa el historial por esa columna (D-111).
- De aquí sale la fecha de la última entrada de la unidad a Disponible, que el exportable del stock muestra, en vez del campo manual del Excel, que se desincroniza.
- También sale de aquí cuánto tiempo pasó la unidad en cada estado, que alimenta el promedio de días de cada estado en los indicadores de la flota (§10.5).

**El estado actual se guarda además en la unidad**, aunque se podría deducir de la última fila del historial. Es una excepción deliberada a la regla de no persistir derivados: cada pantalla de stock lista cientos de unidades con su estado, y deducirlo exigiría recorrer el historial de cada una. La condición es que ambos se escriban en la misma operación, de modo que no puedan discrepar.

### 8.5 `vehicle_mileage_readings` — Lecturas de kilometraje

El kilometraje no es un dato que se corrige: es una serie de lecturas. Guardar solo el valor actual serviría para mostrarlo en pantalla y para nada más: no diría cuánto marcaba la unidad al entregarla y cuánto marca ahora.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa de la unidad, copiada de ella al registrar la lectura; la llave `(vehicle_id, company_id)` → `vehicles (id, company_id)` no deja que sea otra | Las lecturas se consultan por sí solas y crecen con cada registro: con su propia empresa, la base las separa por empresa sin pasar por la unidad (§2.5, D-111) |
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad | — |
| `mileage` | INTEGER | No | Kilómetros que marcaba el odómetro; cero o más | — |
| `read_at` | TIMESTAMPTZ | No | Cuándo se tomó la lectura | Es la fecha de la lectura, no la del registro: una lectura de taller puede cargarse dos días después |
| `source` | VARCHAR(20) | No | De dónde salió: `gps`, `taller`, `entrega`, `devolucion` o `manual` (`vehicle_mileage_readings_source_ck`) | Una lectura del dispositivo y una que alguien escribió mirando el tablero no merecen la misma confianza. Una persona registra las de taller, entrega, devolución y manuales; ninguna vía escribe una de `gps`, y pedirla responde `422 MILEAGE_SOURCE_NOT_ALLOWED` |
| `recorded_by` | BIGINT FK → `users` | Sí | Quién la registró: la cuenta de la sesión | — |
| `notes` | TEXT | Sí | Detalle | Para explicar una lectura que rompe la secuencia |
| `is_odometer_substitution` | BOOLEAN | No | Si la lectura es la primera de un tablero nuevo: la sustitución de odómetro. Por defecto, falso | La sustitución es una lectura marcada, no una tabla ni una ruta aparte: la registra quien tiene `stock.registrar_sustitucion_odometro` |
| `annulled_at` | TIMESTAMPTZ | Sí | Cuándo se anuló la lectura. Vacío mientras está en vigor | Una lectura escrita de más se anula, no se corrige ni se borra (D-267): la anulada sale de la serie y del kilometraje de la unidad |
| `annulled_by` | BIGINT FK → `users` | Sí | Quién la anuló | Lo exige una corrección delicada (§13.1) |
| `annulment_reason` | TEXT | Sí | Por qué se anuló | Los tres datos de la anulación están todos o ninguno, y el motivo no queda en blanco (`vehicle_mileage_readings_annulment_ck`) |

**Relaciones.** Apunta a `companies`, a `vehicles` y a `users`, por quien registró la lectura y por quien la anuló.

**Ejemplo**

| unidad | kilometraje | cuándo | origen |
|---|---|---|---|
| ABC123 | 12 | 03/03/2026 | Entrega |
| ABC123 | 4 180 | 01/04/2026 | Manual |
| ABC123 | 8 350 | 01/05/2026 | Manual |
| ABC123 | 8 410 | 12/05/2026 | Taller |

La primera es la lectura de entrega: contra ella se mide todo lo que el cliente recorra.

**Reglas de negocio**

- Una persona registra una lectura con `stock.registrar_kilometraje` (`POST /vehicles/{id}/mileage-readings`), y la serie se lee con `GET /vehicles/{id}/mileage-readings`.
- **Una lectura no puede ser menor que la anterior** (`422 MILEAGE_BELOW_PREVIOUS`). Un odómetro no retrocede: si pasa, o es un error de digitación o le cambiaron el tablero. El sistema lo rechaza y exige registrarlo como sustitución de odómetro, que es un hecho distinto: una lectura marcada con `is_odometer_substitution`, con su propio permiso. Aceptarlo en silencio corrompería la serie sin que nadie lo note.
- **Una lectura cargada tarde encaja entre las de alrededor de su momento:** tampoco puede ser mayor que la siguiente, ni siquiera como sustitución (`422 MILEAGE_ABOVE_NEXT`), y una sustitución posterior no acota lo leído en el tablero anterior. La última lectura del tablero viejo no se guarda aparte.
- Tampoco puede ser una lectura futura (`422 MILEAGE_READ_AT_IN_FUTURE`).
- Las lecturas no se editan ni se borran: la cuenta de la aplicación solo actualiza las tres columnas de la anulación. **Una lectura escrita de más se anula** (D-267): con un motivo obligatorio, su propio permiso, `stock.anular_lectura_kilometraje` —del superadministrador y del administrador de empresa— (`POST /mileage-readings/{id}/annulment`), y su fila en la bitácora. La anulada sigue en la lista y sale de la serie y del kilometraje de la unidad, así que la lectura correcta entra como cualquier otra. Se anula una vez (`422 MILEAGE_ALREADY_ANNULLED`), y no cuando, sin ella, la lectura siguiente quedaría por debajo de la anterior (`422 MILEAGE_ANNULMENT_BREAKS_SERIES`): solo una sustitución entre dos tableros puede estar ahí, y se corrige registrando primero la sustitución correcta y anulando después la equivocada.
- El kilometraje de la unidad es el de su última lectura en vigor: se deduce de la serie y no se guarda en la unidad, así que no puede discrepar. Anular la última lectura lo devuelve al de la anterior en vigor (D-267).

---

## 9. Bloque 7 · Compras

Una factura puede cubrir ochenta motos y recibir notas de crédito durante meses, así que la factura no es un dato de la fila del vehículo: es un documento propio, con sus líneas.

Tres reglas del negocio que el modelo expresa:

- En autos, una factura es un vehículo. En motos, una factura puede traer ochenta, y una nota de crédito puede anular dos de ellas.
- Un vehículo puede recibir **más de una** nota de crédito: una por la campaña del mes y otra por una campaña adicional.
- Una nota de crédito emitida hoy puede corresponder a una compra de hace dos meses, porque el bono depende de cuándo se entregó la unidad y no de cuándo se compró.

**El proveedor entra aquí.** No es un atributo del vehículo, pero una factura sin proveedor no existe.

### 9.1 `suppliers` — Proveedores

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa que le compra | El proveedor se registra con el documento tributario del país donde opera. La misma empresa vendiendo en Colombia es otro proveedor, con otro número |
| `tax_id_type_id` | BIGINT FK → `tax_id_types` | No | Con qué documento se identifica | Un tipo del país de la empresa que aplica a empresas, con su largo y su dígito verificador (`SUPPLIER_TAX_ID_CHECK_DIGIT_INVALID`). No cambia |
| `tax_id` | VARCHAR(20) | No | Número del documento, normalizado como todo identificador externo (§2.2): sin guiones, espacios ni puntos, tampoco los separadores Unicode, y en mayúsculas | Va en la factura y es lo que revisa el auditor. Normalizado, el mismo proveedor escrito de dos formas no se registra dos veces (D-134). No cambia |
| `legal_name` | VARCHAR(255) | No | Razón social | Es la que debe figurar en la orden de compra que se le envía |
| `trade_name` | VARCHAR(150) | Sí | Nombre comercial | El nombre corto con que lo conoce la operación |
| `address_id` | BIGINT FK → `addresses` | Sí | Domicilio | Se imprime en la orden de compra. Es una fila propia: dos proveedores no apuntan a la misma (`suppliers_address_id_uq`; §4.6) |
| `is_active` | BOOLEAN | No | Si se le sigue comprando. Por defecto `TRUE` | Permite retirarlo sin tocar las facturas antiguas |
| `is_dealer` | BOOLEAN | No | Si es del canal de dealers, donde el cliente paga su inicial al concesionario. Por defecto `FALSE` | Los pagos a sus facturas de vehículos detallan unidades, y lo que falta de una unidad saldada es la inicial del cliente (§10.3, §10.5, D-197). No se marca mientras alguna de sus órdenes tenga pagos vigentes aplicados (`SUPPLIER_DEALER_ORDER_PAYMENTS`), porque la orden de un dealer no recibe pagos (D-211). El cambio de canal queda en la bitácora |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y modificación | Corregir el proveedor exige el `updated_at` que se leyó: uno anterior se rechaza sin guardar (`SUPPLIER_OUTDATED`) |

**Relaciones.** Apunta a `companies`, `tax_id_types` y `addresses`. Le apuntan `supplier_contacts`, `supplier_areas`, las órdenes de compra, las facturas, las notas de crédito y los pagos.

**Ejemplo**

| id | company_id | tax_id | legal_name | trade_name |
|---|---|---|---|---|
| 1 | 1 · Millennium Perú | 20100128056 | Crosland Automotriz S.A.C. | Crossland |
| 2 | 1 · Millennium Perú | 20605412344 | Derco Perú S.A. | Derco |

**Reglas de negocio**

- El documento tributario no se repite dentro de la misma empresa (`suppliers_company_tax_id_uq`, sobre la empresa y el número).
- Un proveedor nuevo se crea antes de poder registrarle una compra. No se crea al vuelo durante una carga.
- No confundir con la marca del vehículo: Crossland vende motos Bajaj. El proveedor es a quién se le compra; la marca, qué se compró.
- El domicilio puede faltar al registrarlo y se agrega después. Si ya está, se corrige en su fila o se muda a una fila nueva; la anterior se conserva. El documento tributario y su tipo no se corrigen.
- Los proveedores son locales: su domicilio está en el país de la empresa que le compra, como el de la empresa y sus sedes, y su documento tributario es un tipo de ese país (§4.6, §4.7, D-133).
- Un proveedor es de todas las marcas de su empresa (§2.5, D-134): crearlo exige `compras.crear_proveedores`; corregirlo, `compras.editar_proveedores`; activarlo o desactivarlo, `compras.desactivar_proveedores`, siempre en una asignación de toda la empresa y todas las marcas. Una de sede o de marca lo lee con `compras.ver` y lo elige al emitir.
- Un proveedor es también de todas las áreas (D-288): no tiene área. Lo crea una asignación de toda la empresa y todas las marcas, con área o sin ella; corregirlo y activarlo o desactivarlo piden además acceso a todas las áreas, para que una compradora de Monitoreo no cambie el proveedor que usan las demás.
- Puede decir qué áreas de su empresa atiende, en el alta o al corregirlo (§9.1.2). Es opcional y solo filtra a quién se le ofrece en una orden: no limita quién lo lee, le compra ni le paga.
- Reactivarlo exige su empresa activa.
- La lista de proveedores se exporta a una hoja de cálculo con el alcance de su lectura, `compras.ver`, sin los contactos (D-116, D-134).

### 9.1.1 `supplier_contacts` — Contactos del proveedor

La persona a la que la empresa llama o escribe. Un proveedor tiene varias, o ninguna. No son los textos de atención y soporte de la plantilla de orden de compra: esos son de la empresa que compra, y hay uno de cada uno por plantilla.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `supplier_id` | BIGINT FK → `suppliers` | No | A qué proveedor pertenece | No cambia de proveedor |
| `company_id` | BIGINT FK → `companies` | No | La empresa del proveedor, copiada | Junto con `supplier_id` apunta a `suppliers (id, company_id)`, para que no pueda decir otra empresa |
| `name` | VARCHAR(150) | No | La persona | Sin esto no hay a quién llamar |
| `position` | VARCHAR(80) | Sí | El puesto | Puede faltar |
| `phone` | VARCHAR(30) | Sí | Teléfono | Hace falta este o el correo |
| `email` | VARCHAR(255) | Sí | Correo, en minúsculas y sin espacios | Hace falta este o el teléfono |
| `is_active` | BOOLEAN | No | Si sigue siendo contacto. Por defecto `TRUE` | Retirarlo no borra la fila |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y modificación | Corregir un contacto exige el `updated_at` que se leyó: uno anterior se rechaza sin guardar (`SUPPLIER_CONTACT_OUTDATED`, D-137) |

**Relaciones.** Apunta a `suppliers` por la pareja `(supplier_id, company_id)`. Le apunta `purchase_orders` por el trío `(id, supplier_id, company_id)`.

**Ejemplo**

| supplier | name | position | phone | email | is_active |
|---|---|---|---|---|---|
| Crosland | Ana Ruiz | Ventas | 999111222 | — | sí |
| Crosland | Mesa de facturación | Facturación | — | facturas@crosland.example | sí |
| Crosland | Pedro Solís | — | 999000111 | — | no |

**Reglas de negocio**

- Varios por proveedor, incluidos cero.
- Hace falta teléfono o correo (`supplier_contacts_phone_or_email_ck`).
- No se borran: quien ya no es contacto queda inactivo.
- No son los textos de atención y soporte de la plantilla (§9.2).
- Se mantienen uno por uno en la ficha del proveedor, por su propia ruta, con `compras.editar_proveedores` en toda la empresa y todas las marcas: agregarlos, corregirlos, desactivarlos y reactivarlos no reescribe al proveedor ni a sus otros contactos. El alta del proveedor no los lleva (D-137).
- Agregar un contacto lo hace también una asignación limitada a un área, como crear el proveedor; corregirlo, desactivarlo y reactivarlo piden acceso a todas las áreas (D-288).
- A un proveedor inactivo no se le agrega un contacto ni se le reactiva uno retirado (`SUPPLIER_INACTIVE`, D-108); los que tiene se siguen corrigiendo y desactivando (D-94).
- La lista de contactos de un proveedor no se exporta.

### 9.1.2 `supplier_areas` — Áreas que atiende el proveedor

Las áreas de su empresa a las que vende un proveedor, como uno de equipos GPS que atiende Monitoreo y no Movilidad (D-288). Solo deciden a quién se le ofrece en una orden: una orden de un área ofrece los proveedores que la atienden y los que no nombran ninguna; una orden general, todos.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `supplier_id` | BIGINT FK → `suppliers` | No | El proveedor | No cambia de proveedor |
| `company_id` | BIGINT FK → `companies` | No | La empresa del proveedor, copiada | Junto con `supplier_id` apunta a `suppliers (id, company_id)`, y junto con `area_id` a `areas (id, company_id)`: el área es siempre de la empresa del proveedor |
| `area_id` | BIGINT FK → `areas` | No | El área que atiende | Una por fila, y una vez por proveedor (`supplier_areas_supplier_area_uq`) |
| `is_active` | BOOLEAN | No | Si la sigue atendiendo. Por defecto `TRUE` | Quitarle un área desactiva su fila; volver a dársela la activa. Las filas no se borran |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y modificación | — |

**Relaciones.** Apunta a `suppliers` por la pareja `(supplier_id, company_id)` y a `areas` por `(area_id, company_id)`.

**Ejemplo**

| supplier | area | is_active |
|---|---|---|
| GPS Andino | Monitoreo | sí |
| GPS Andino | Movilidad | no |

**Reglas de negocio**

- Un proveedor sin filas activas atiende todas las áreas de su empresa, también las que se creen después: es lo que tiene un proveedor registrado sin elegir áreas.
- Las áreas se eligen en la ficha del proveedor, con su alta (`compras.crear_proveedores`) o al corregirlo (`compras.editar_proveedores`), con el alcance de esas escrituras (§9.1). La ficha envía todas las que atiende y reemplazan a las anteriores.
- Un área que se agrega tiene que estar activa (`AREA_INACTIVE`) y ser de la empresa del proveedor (`AREA_NOT_FOUND`); una que ya atendía sigue aunque se haya desactivado, hasta que se le quite (D-84).
- Solo filtran el selector de proveedor de una orden: el proveedor ya elegido se sigue ofreciendo si el área de la orden cambia, y las facturas, las notas y los pagos no miran las áreas del proveedor.

### 9.2 `purchase_orders` — Órdenes de compra

Lo que se le pide al proveedor. No bloquea nada: una unidad puede registrarse sin que exista una orden.

Cada orden se emite con una **plantilla**, que decide lo que se imprime —quién emite, a quién va dirigida, a quién consultar, qué instrucciones y qué firma lleva— y la serie con que se numera. Las plantillas se describen al final de esta sección.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa que compra | Es la empresa dueña de la plantilla con que se emite |
| `supplier_id` | BIGINT FK → `suppliers` | No | A quién se le pide | Un proveedor de la misma empresa (llave compuesta sobre `suppliers (id, company_id)`) |
| `supplier_contact_id` | BIGINT FK → `supplier_contacts` | Sí | Persona del recuadro Proveedor | Opcional. Tiene que ser un contacto de ese proveedor (llave compuesta sobre `supplier_contacts (id, supplier_id, company_id)`); uno nuevo tiene que estar activo (D-132, D-84) |
| `purchase_order_template_id` | BIGINT FK → `purchase_order_templates` | No | Con qué plantilla se emite | De ella salen los datos que se imprimen y la serie de numeración. Es de la misma empresa (llave compuesta sobre `purchase_order_templates (id, company_id)`) |
| `has_discount_column` | BOOLEAN | No | Si esta orden incluye la columna de porcentaje de descuento. Por defecto `FALSE` | Se decide al crear o editar el borrador; no vive en la plantilla (D-132) |
| `kind` | VARCHAR(10) | No | Qué compra: `VEHICULOS` o `EQUIPOS`. Por defecto `VEHICULOS` (D-283) | Una orden es de un solo tipo: se elige al crearla y no cambia, y sus líneas y sus facturas son de ese tipo |
| `area_id` | BIGINT FK → `areas` | Sí | Área de quien la emite: Monitoreo, Habilitación (D-288). **Vacía = orden general** | La lee y la escribe quien alcanza su área; una general la leen todas las áreas y la escribe solo quien tiene acceso a todas. Con una plantilla de un área, es la de la plantilla; con una general, la de quien la emite. Es de la misma empresa (llave compuesta sobre `areas (id, company_id)`) y, escrita, no cambia: solo pasa una vez de vacía a un área, con «Asignar área», o se mueve con su cadena con «Cambiar área» (D-295). Lo exige `enforce_purchase_order_area()` |
| `series` | VARCHAR(20) | No | Serie de la plantilla al crear la orden: `OC-LBT` | Se copia y no se vuelve a leer de la plantilla: si la serie se corrigiera, las órdenes ya numeradas no cambiarían de número |
| `sequence_year` | SMALLINT | No | Año del número: el de la fecha de creación, en la hora local del país de la empresa | Se fija al asignar el número y no se recalcula. Un borrador creado el 30 de diciembre y enviado en enero conserva el número del año en que se creó |
| `sequence_number` | INTEGER | No | Correlativo dentro de la serie y el año: 1, 2, 3… Mayor que cero | Vuelve a 1 cada año en cada serie |
| `order_number` | TEXT, columna generada | No | Número completo: serie, año y correlativo con cuatro dígitos como mínimo y todos los que tenga. `OC-LBT-2026-0001`, `OC-LBT-2026-12345` | Es el que aparece en el PDF que se envía al proveedor y con el que él responde. Se calcula de las tres columnas anteriores, no se escribe; el correlativo se rellena a `GREATEST(4, length(...))`, así que uno de cinco dígitos no se corta, igual que lo escribe la aplicación, siempre en cifras latinas |
| `issue_date` | DATE | No | Fecha de emisión | — |
| `currency_id` | BIGINT FK → `currencies` | No | Moneda del pedido | En la API viaja por su código ISO (`PEN`), como la moneda de la empresa (D-13, D-138) |
| `payment_terms` | VARCHAR(50) | Sí | Condición de pago acordada: contado, crédito 30 | Se imprime en la orden, bajo la fecha y el número, y es lo que después se reclama |
| `purpose` | VARCHAR(150) | Sí | Concepto del pedido: requerimiento de stock | — |
| `status` | VARCHAR(20) | No | En qué va: `BORRADOR`, `ENVIADA`, `CUMPLIDA`, `ANULADA` | Códigos guardados; la pantalla los traduce (D-132) |
| `fulfilment_reason` | VARCHAR(200) | Sí | Por qué se cumplió a mano mientras le faltaban unidades o equipos (D-284) | Solo en una orden cumplida y nunca en blanco (`purchase_orders_fulfilment_reason_ck`). Se guarda solo el motivo: el faltante se calcula, y crece si después se anula una factura |
| `sent_at` | TIMESTAMPTZ | Sí | Cuándo se envió al proveedor | Distingue una orden preparada de una ya comprometida |
| `pdf_path` | TEXT | Sí | Llave en `kept_files` del PDF que se envió | Es el documento que se le envía; se conserva el que efectivamente se mandó y no se vuelve a generar |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la emitió y cuándo | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Cuándo cambió la orden por última vez y quién: una corrección del borrador, el envío, el cumplimiento o la anulación | Guardar el borrador exige el `updated_at` con que se abrió: si alguien lo cambió después, se rechaza sin pisar sus cambios (`PURCHASEORDER_OUTDATED`, D-138) |

#### `purchase_order_items` — Líneas de la orden

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `purchase_order_id` | BIGINT FK → `purchase_orders` | No | A qué orden pertenece | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa de la orden, copiada | La línea acumula volumen y la frontera entre empresas la lee directo, igual que D-111 (D-132). Junto con la orden apunta a `purchase_orders (id, company_id)` |
| `model_id` | BIGINT FK → `vehicle_models` | Sí | Qué modelo se pide, cuando la línea es de vehículos | Al ordenar todavía no se sabe qué VIN van a llegar: se pide por modelo y cantidad. Vacío en las líneas que no son vehículos |
| `model_year` | SMALLINT | Sí | Año del modelo que se pide, cuando la línea es de vehículos | Se elige con la marca y el modelo y se imprime con ellos. La aplicación lo exige en cada línea de vehículo que escribe, entre 2017 y el año siguiente al actual en el país de la empresa, como el de la unidad (§11.1); la base lo admite solo junto a un modelo de vehículo y desde 2017 (`purchase_order_items_model_year_vehicle_ck`, `purchase_order_items_model_year_ck`). Una línea de concepto o de equipo no lo tiene (D-135, D-283) |
| `equipment_model_id` | BIGINT FK → `equipment_models` | Sí | Qué modelo de equipamiento se pide, cuando la línea es de equipos (D-283) | Un GPS se pide por modelo y cantidad, como un vehículo, y sin año: sus identificadores se toman al ingresar (§11.4) |
| `concept` | VARCHAR(150) | Sí | Qué se pide, cuando la línea no es un vehículo ni un equipo: un mantenimiento, repuestos, un servicio | Las órdenes de taller no compran modelos. Es la misma solución que las líneas de factura (D-22) |
| `quantity` | INTEGER | No | Cuántas unidades, mayor que cero | Es contra esto que se calcula lo pendiente de llegar |
| `unit_price` | NUMERIC(14,2) | No | Precio acordado por unidad: mayor que cero en cada línea que se registra o se corrige, y en cada línea activa al enviar la orden (`PURCHASEORDER_PRICE_REQUIRED`), con a lo sumo los decimales de la moneda de la orden (`PURCHASEORDER_PRICE_SCALE`). La base admite cero, que solo tiene una línea guardada antes de esta regla | Es el precio comprometido, que puede diferir del que después facture el proveedor. Una bonificación se registra con su precio y un descuento del 100 %, así su total es cero sin perder lo que vale |
| `discount_rate` | NUMERIC(5,4) | Sí | Porcentaje de descuento de la línea, de 0 a 1 | Obligatoria en una línea activa si la orden incluye la columna; nula si no la incluye (D-132). La base lo exige al escribir la línea (`enforce_purchase_order_item_discount()`) y al encender o apagar la columna (`enforce_purchase_order_discount_column()`, al confirmar) |
| `is_active` | BOOLEAN | No | Si la línea sigue en la orden. Por defecto `TRUE` | Una línea retirada del borrador queda inactiva y no entra al PDF ni a los totales; no se borra (D-132) |

Cada línea lleva exactamente uno de un modelo de vehículo, un modelo de equipamiento o un concepto (`purchase_order_items_what_ck`). **El tipo de la línea no se guarda** (D-283): lo dice lo que nombra —de vehículo, de equipo o concepto—, como en la factura (regla 4.1). Una línea de vehículo va solo en una orden `VEHICULOS` y una de equipo solo en una `EQUIPOS`; un concepto, en las dos (`enforce_purchase_order_item_kind()`, al insertar una línea o cambiar lo que nombra). El total de la línea se calcula, no se escribe: cantidad × precio × (1 − tasa), con tasa 0 si la columna de descuento está apagada, redondeado a los decimales de la moneda de la orden, mitad hacia arriba; el subtotal es la suma de las líneas así redondeadas, y la pantalla, la API y el PDF muestran los mismos montos (D-135). En el PDF, una línea de vehículo imprime la marca, el nombre del modelo y su año, sin otra palabra delante —«JETOUR DASHING 1.5T 6DCT CONFORT ACP, AÑO 2026»—; una de equipo, «Equipo:» con la marca y el nombre del modelo —«Equipo: TELTONIKA FMB920»—; una de concepto imprime `concept`. La API devuelve ese mismo texto en cada línea.

**Relaciones.** Apunta a `companies`, `suppliers`, `supplier_contacts`, `currencies`, `purchase_order_templates`, `areas` y `users`; sus líneas apuntan a `vehicle_models` cuando son de vehículos y a `equipment_models` cuando son de equipos (§7.5). Le apuntan opcionalmente las facturas, y las aplicaciones de los pagos que se le hacen antes de la factura (§10.2).

**Ejemplo**

| orden | plantilla | proveedor | fecha | estado | línea | cantidad | precio unitario |
|---|---|---|---|---|---|---|---|
| OC-LBV-2026-0014 | Lima Bikes · Vehículos | Crossland | 03/02/2026 | Enviada | BAJAJ DISCOVER 125-ST | 80 | S/ 5 900 |
| OC-LZV-2026-0003 | Lizzo · Vehículos | Derco | 10/02/2026 | Borrador | CHEVROLET SAIL SEDAN | 12 | S/ 48 500 |
| OC-LBT-2026-0001 | Lima Bikes · Taller | Mecánica Andina | 12/02/2026 | Enviada | Mantenimiento preventivo de 10 000 km | 10 | S/ 120 |

Cada serie lleva su propio correlativo: la orden de taller es la primera de su serie en el año, aunque ya existan órdenes de vehículos.

**Reglas de negocio**

- La orden **no bloquea el registro de stock**. Si llega una unidad sin orden previa, se registra igual.
- Las líneas de vehículos se piden por cantidad y modelo, no por unidad: al pedirlas todavía no se sabe qué VIN van a llegar.
- Una orden tiene al menos una línea activa (`PURCHASEORDER_EMPTY`). Una orden de vehículos tiene hasta 100 líneas activas y una de equipos hasta 500, como la factura; más responde `400 VALIDATION_ERROR` sobre `items` (DP-46).
- Una orden enviada no se edita (`PURCHASEORDER_NOT_EDITABLE`): se anula y se emite otra. El proveedor ya tiene el documento anterior en la mano.
- **El pendiente se calcula, no se escribe**: es lo pedido menos lo que ya llegó facturado. Ver la regla siguiente.
- El vínculo de la factura con la orden es **opcional**. Con él, el pendiente se calcula solo; sin él, la orden se cierra a mano.
- Toda orden se emite con una plantilla de su misma empresa; la llave compuesta impide usar la plantilla de otra. Lo que se imprime sale de la plantilla al generar el PDF: mientras la orden es borrador, refleja los cambios que se le hagan a la plantilla.
- **Una vez enviada, su PDF es el documento de la orden.** Se conserva en `pdf_path`, y editar la plantilla después no altera las órdenes ya enviadas. Es una sola copia fiel, con el teléfono de Atención, para todo el que lee la orden: es la que recibió el proveedor, sea quien sea quien pulsó «Enviar». El borrador lleva ese teléfono solo para quien ve los datos personales de los colaboradores (D-105, D-134). Un logo o una firma guardados que no se pueden dibujar rechazan el envío (`PURCHASEORDERTEMPLATE_DOCUMENT_UNREADABLE`) en vez de quedar fuera del documento.
- **El PDF tiene el formato con que la empresa emite sus órdenes**: el logo y el título, el emisor con la fecha, el número y la condición de pago, los recuadros PROVEEDOR y ATENCION, la tabla de líneas con sus filas vacías y la columna TOTAL sombreada, los totales, los comentarios junto a la firma y a quién consultar. De una orden a otra solo cambian los datos y la columna de descuento. Se imprimen todas las líneas, en las páginas A4 que hagan falta: la cabecera de la tabla se repite en cada una y el pie de cada página nombra la orden y la página (D-135).
- Una orden se emite solo con una plantilla activa cuya empresa, marca —si la tiene— y área —si la tiene— están activas (D-84).
- Un borrador conserva el proveedor, el contacto, la moneda y el modelo de cada línea que ya tenía aunque se hayan desactivado después; uno nuevo debe estar activo (D-84, D-108).
- Emitir una orden exige leer su plantilla y su proveedor con `compras.ver` (§5.6). La lista de órdenes y la de plantillas no se exportan (D-116, D-134).
- La columna de descuento se decide en cada orden (`has_discount_column`), no en la plantilla. Si está apagada, ninguna línea activa lleva tasa (`PURCHASEORDER_DISCOUNT_FORBIDDEN`); si está encendida, cada línea activa exige `discount_rate` (`PURCHASEORDER_DISCOUNT_REQUIRED`, D-132).
- El contacto del recuadro Proveedor es opcional y de ese proveedor. Cero contactos es válido (D-132).
- Una línea que se quita del borrador queda inactiva y no entra al PDF ni a los totales; no se borra (D-132).
- Dos ediciones del mismo borrador no se pisan: el guardado lleva el `updated_at` con que se abrió la orden, y uno que ya no es el de la orden se rechaza sin guardar nada (D-138).
- El estado guardado es `BORRADOR`, `ENVIADA`, `CUMPLIDA` o `ANULADA`. Enviar solo sale de borrador; cumplir solo sale de enviada; anular sale de borrador o de enviada, nunca de cumplida (`PURCHASEORDER_STATUS`, D-132).
- Una orden con facturas vigentes no se anula (`PURCHASEORDER_HAS_CURRENT_INVOICES`), y cumplirla es manual aunque tenga facturas vinculadas: la orden muestra si ya está todo facturado (D-162).
- **Una orden es de vehículos o de equipos** (`kind`, D-283): se elige al crearla —sin decirlo, de vehículos— y no cambia. Una línea del otro tipo se rechaza (`PURCHASEORDER_KIND_MISMATCH`); un concepto va en las dos. Lo pendiente de una orden de equipos se cuenta por modelo de equipamiento y sin año, contra las líneas vigentes de equipo de sus facturas vigentes (D-162).
- **Cumplir una orden con faltante pide su motivo** (D-284). Lo que le falta se cuenta bajo el candado de la orden, la suma de lo pendiente de sus líneas; si le falta algo, el motivo es obligatorio (`PURCHASEORDER_SHORTFALL_REASON_REQUIRED`) y se guarda en `fulfilment_reason`. Una orden solo de conceptos no se cuenta, y el motivo le es opcional. La orden dice lo que le falta (`shortfall`), calculado en cada lectura, y su motivo. Vale para toda orden, de vehículos o de equipos.
- Una orden enviada con pagos vigentes aplicados no se anula ni se cumple (`PURCHASEORDER_HAS_PAYMENTS`): sus pagos se anulan o pasan a las facturas que se vinculan a ella (D-198, D-211).
- **La orden es del área de quien la emite** (D-288). Con una plantilla de un área, la orden es de esa área, y pedir otra responde `PURCHASEORDER_AREA_MISMATCH`. Con una plantilla general, el área la elige quien emite entre las que escribe con su permiso de crear órdenes y la marca de la plantilla: limitado a una sola, esa, aunque no la nombre; limitado a varias, tiene que nombrar una (`PURCHASEORDER_AREA_REQUIRED`); con acceso a todas, cualquier área de la empresa o ninguna, «General»; y un área que no escribe responde `PURCHASEORDER_AREA_MISMATCH`. El área se lee con candado compartido al final de la cadena empresa → marca → área y tiene que estar activa, también la que viene de la plantilla, porque la orden es nueva (`AREA_INACTIVE`, D-84). Corregir, enviar, cumplir y anular la orden exigen una asignación que escriba su área y la marca de su plantilla a la vez; una orden de un área que no se lee no se encuentra.
- **Una orden general recibe su área una sola vez con «Asignar área»**, junto con sus facturas, sus notas y sus pagos, también los anulados. La da quien tiene `compras.asignar_area` en toda la empresa, en todas las marcas y con acceso a todas sus áreas, a la vez sobre 1 a 500 órdenes y facturas sin orden de una misma empresa; si una nota o un pago abarca un documento que no entra o que ya tiene área, no se asigna nada y la respuesta los nombra. Cada documento que la toma deja su fila en la bitácora con el área nueva (§13.1). Las plantillas no entran: su área se cambia al corregirlas. **Un área mal dada se corrige con «Cambiar área»** (D-295), con el mismo permiso: mueve la cadena completa —la orden con sus facturas, notas y pagos, o la factura sin orden con sus notas y pagos, también los anulados— a otra área o de vuelta a General, con las reglas de «Asignar área»; rechaza lo que ya está en el destino, y cada documento deja una fila en la bitácora, campo `area`, con el área vieja y la nueva. En la base, mover un área ya escrita solo se admite dentro de esa operación (`app.purchase_area_change`), y cuatro disparadores de restricción (`enforce_purchase_order_area_chain()`, `enforce_purchase_invoice_area_chain()`, `enforce_credit_note_area_chain()` y `enforce_supplier_payment_area_chain()`) revisan que cada cadena quede en una sola área, también con «Asignar área».

#### Cómo se numera una orden

- Cada plantilla tiene su serie, y cada serie su correlativo, que vuelve a 1 cada año: `OC-LBT-2026-0001`, `OC-LBT-2026-0002`… y en enero, `OC-LBT-2027-0001`. El año en el número dice de un vistazo de cuándo es la orden y lo mantiene corto.
- El número se asigna al crear la orden, aunque sea un borrador, y **no se reutiliza nunca**. Como nada se borra —un borrador que no sigue se anula—, cada número corresponde a una orden que se puede consultar, vigente o anulada: no quedan huecos sin explicación.
- El año es el de la fecha de creación **en la hora local del país de la empresa** (`countries.default_timezone`), no en la hora universal. Una orden creada en Lima el 31 de diciembre a las 20:00 es del año que termina.
- El número siguiente es el mayor de esa serie en ese año más uno. Se calcula dentro de la operación que crea la orden, con la plantilla bloqueada, para que dos órdenes simultáneas no tomen el mismo número. No se guarda un contador: sería un derivado que puede desincronizarse.
- La combinación de empresa, serie, año y correlativo no se repite (`purchase_orders_number_uq`): es la garantía final de que no haya dos órdenes con el mismo número.
- La orden de compra no es un comprobante de pago: su serie y su correlativo no los regula la autoridad tributaria, así que siguen la forma que ya usa la operación.
- **La forma no es la de la muestra de la empresa** (`2026-03-0001`): la serie distingue la marca y la línea de negocio, que la muestra no dice; el mes no agrega nada que la fecha impresa no diga; y una forma propia evita que un número coincida con uno emitido en el sistema anterior (D-140).

#### `purchase_order_templates` — Plantillas de orden de compra

El formato con que se emite una orden. Los campos son siempre los mismos; lo que cambia de una plantilla a otra son sus valores (D-35). Se reconoce por su nombre y su serie.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa dueña de la plantilla | Es la que compra con las órdenes emitidas con ella, y de la que se copian los datos del emisor al crearla |
| `commercial_brand_id` | BIGINT FK → `commercial_brands` | Sí | Marca comercial: Lizzo, Lima Bikes. **Vacío = plantilla general** | Cada línea puede llevar su propio formato. Tiene que ser una marca de la misma empresa (llave compuesta sobre `commercial_brands (id, company_id)`). Con órdenes emitidas no cambia (`PURCHASEORDERTEMPLATE_BRAND_IN_USE`) |
| `area_id` | BIGINT FK → `areas` | Sí | Qué área la usa (D-288). **Vacío = la usan todas las áreas** | Una plantilla que usan todas sirve de formato común: la orden toma el área de quien la emite. Cambia cuando se quiera, también con órdenes, porque cada orden guarda la suya y el cambio vale para las que vengan. Tiene que ser un área de la misma empresa (llave compuesta sobre `areas (id, company_id)`) |
| `name` | VARCHAR(100) | No | Nombre con que se elige al emitir: Lima Bikes · Taller | Puede repetirse: al emitir, la plantilla se muestra con su nombre y su serie («Lima Bikes · Taller — OC-LBT») |
| `series` | VARCHAR(20) | No | Prefijo de numeración: `OC-LBT`. En mayúsculas y sin espacios | Separa la numeración de cada plantilla: cada serie lleva su propio correlativo. No se repite en la empresa, así que con el nombre distingue la plantilla |
| `issuer_legal_name` | VARCHAR(255) | No | Razón social que se imprime como emisora | Se copia la de la empresa al crear la plantilla y no se edita (D-134) |
| `issuer_tax_id_type_id` | BIGINT FK → `tax_id_types` | No | Tipo de documento del emisor: RUC | Se copia el de la empresa al crear la plantilla |
| `issuer_tax_id` | VARCHAR(20) | No | Número de documento del emisor, sin guiones, espacios ni puntos | Se copia el de la empresa al crear la plantilla. Ya se verificó al registrar la empresa, así que la plantilla no lo vuelve a verificar |
| `issuer_phone` | VARCHAR(30) | Sí | Teléfono del emisor | Se copia el de la empresa (`companies.phone`) al crear la plantilla |
| `issuer_address_id` | BIGINT FK → `addresses` | Sí | Dirección que se imprime; el distrito o ciudad sale de su división territorial | Fila propia, copia fiel del domicilio fiscal de la empresa al crear la plantilla: la misma división, aunque ya esté inactiva, porque es el mismo lugar y no una mudanza. Las direcciones no se comparten entre entidades (`purchase_order_templates_issuer_address_uq`; §4.6) |
| `attention_name` | VARCHAR(262) | Sí | Sección "Atención": quién recibe la orden dentro de la empresa | Se copia del colaborador elegido (`attention_employee_id`), su nombre completo entero: hasta 100 de los nombres, 80 de cada apellido y los dos espacios (DP-47). No se escribe a mano |
| `attention_employee_id` | BIGINT FK → `employees` | Sí | Colaborador de la misma empresa que figura en Atención | Tiene que trabajar en la empresa de la plantilla (llave compuesta sobre `employees (id, company_id)`; `PURCHASEORDERTEMPLATE_ATTENTION_COMPANY`). Uno nuevo tiene que estar activo (`PURCHASEORDERTEMPLATE_ATTENTION_INACTIVE`) |
| `attention_position` | VARCHAR(80) | Sí | Puesto de quien recibe | Se copia del colaborador elegido |
| `attention_email` | VARCHAR(255) | Sí | Correo de quien recibe | Queda vacío: la Atención se copia del colaborador, que no tiene correo, y el alta y la edición ignoran un correo que llegue en el pedido (D-134) |
| `attention_phone` | VARCHAR(30) | Sí | Teléfono de quien recibe | Se copia del colaborador elegido. Es un dato personal: la ficha y el borrador lo muestran solo a quien ve los datos personales de los colaboradores; el PDF de una orden enviada lo lleva para todos (D-105, D-134) |
| `observation` | TEXT | Sí | Texto de «Obs:» al pie de la tabla | Cada plantilla lleva la suya. Vacío no imprime la línea. No es `special_instructions` (D-132) |
| `special_instructions` | TEXT | Sí | Comentarios o instrucciones que van al pie de cada orden: a dónde enviar las facturas | Es lo que el proveedor necesita para facturar bien. Sin un campo propio, se escribe a mano en cada orden |
| `is_active` | BOOLEAN | No | Si se siguen emitiendo órdenes con ella. Por defecto `TRUE` | Permite retirarla sin tocar las órdenes ya emitidas |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la creó y cuándo | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Última modificación | Corregirla y activarla o desactivarla exigen el `updated_at` que se leyó (`PURCHASEORDERTEMPLATE_OUTDATED`) |

**Relaciones.** Apunta a `companies`, `commercial_brands`, `areas`, `tax_id_types`, `addresses`, `employees` y `users`. Le apuntan `purchase_orders`, `purchase_order_template_documents` y `purchase_order_template_support_contacts`. El logo y la firma no son columnas: son filas de `purchase_order_template_documents`, una por tipo. Los contactos de consulta tampoco: son filas de `purchase_order_template_support_contacts`, una por lugar en la hoja.

**Ejemplo**

| nombre | línea | serie | emisor | atención | contactos de consulta |
|---|---|---|---|---|---|
| Lima Bikes · Vehículos | Lima Bikes | `OC-LBV` | Millennium Mobility S.A.C. · RUC 20512345671 | Henry Saldaña, Gerente | Alejandro Suarez |
| Lima Bikes · Taller | Lima Bikes | `OC-LBT` | Millennium Mobility S.A.C. · RUC 20512345671 | Jefe de taller | Alejandro Suarez |
| Lizzo · Vehículos | Lizzo | `OC-LZV` | Millennium Mobility S.A.C. · RUC 20512345671 | Henry Saldaña, Gerente | Alejandro Suarez |

Las tres copiaron el emisor de la misma empresa al crearse y difieren en lo demás. El emisor no se edita en la plantilla: corregir la empresa después no cambia las plantillas ya guardadas.

**Reglas de negocio**

- Los campos son los mismos en todas las plantillas; lo que cambia son sus valores. Una marca comercial nueva o un formato distinto no requieren tocar el programa: se crea otra plantilla.
- Al crear una plantilla, los datos del emisor y su domicilio se copian de la empresa en el servidor, y la hoja los muestra sin editarlos. El alta y la edición ignoran un emisor que llegue en el pedido; la respuesta devuelve la copia, que es la que imprime el PDF. Editar la empresa después no cambia las plantillas ya guardadas (D-134).
- El proveedor y su contacto se eligen al emitir la orden, no en la plantilla. La columna Atención sigue siendo el colaborador de la empresa.
- La serie no se repite dentro de la empresa (`purchase_order_templates_company_series_uq`). Se guarda normalizada —mayúsculas, sin espacios— y se puede corregir mientras la plantilla no tenga órdenes; después queda fija (`PURCHASEORDERTEMPLATE_SERIES_IN_USE`), como el código de un catálogo (§2.4). Con órdenes tampoco cambia su marca (`PURCHASEORDERTEMPLATE_BRAND_IN_USE`); su área sí.
- La marca comercial, si se indica, tiene que ser una marca de la misma empresa: la llave compuesta lo impide, igual que en las asignaciones de rol (§5.7).
- Puede haber más de una plantilla activa para la misma línea, aun con el mismo nombre —dos talleres con contactos distintos, por ejemplo—: cada una tiene su serie, y quien emite la orden la elige por su nombre y su serie.
- Los correos se guardan sin espacios y en minúsculas, y el documento del emisor sin guiones, espacios ni puntos (§2.2).
- Una plantilla no se borra: se desactiva. Las órdenes emitidas con ella la siguen referenciando.
- Reactivar una plantilla exige su empresa y, si los tiene, su marca y su área activas (D-94, D-288).
- **El área de la plantilla dice quién la usa** (D-288). Leerla, y usarla para emitir, exige `compras.ver` que alcance su empresa, su marca y su área en una misma asignación: una general la leen todas las áreas. Escribirla exige una asignación de toda la empresa que escriba su marca —todas para una general— y su área, y una plantilla para todas las áreas la crea y la corrige solo quien tiene acceso a todas. Un área nueva se lee con candado compartido y tiene que estar activa (`AREA_INACTIVE`). Cambiar el área exige escribir en la vieja y en la nueva, se puede también con órdenes —no hay un «área en uso»—, y su fila de la bitácora queda marcada con el área nueva (§13.1).
- Cada cambio queda en la bitácora (§13), con el valor anterior y el nuevo. El documento de cada orden enviada ya lo conserva su PDF; la bitácora explica qué tenía la plantilla en una fecha pasada.
- Crear plantillas exige `compras.crear_plantillas`; corregirlas, y cargar o quitar uno de sus archivos, `compras.editar_plantillas`; activarlas o desactivarlas, `compras.desactivar_plantillas`. Crear una orden, corregir su borrador, enviarla, darla por cumplida y anularla exigen `compras.crear_ordenes`, `compras.editar_ordenes`, `compras.enviar_ordenes`, `compras.cumplir_ordenes` y `compras.anular_ordenes`. Enviar y cumplir son acciones especiales: comprometen a la empresa ante un tercero y fijan el documento (D-130). Leerlos exige `compras.ver` (§5.6). Una plantilla general, sin marca, es de todas las marcas: la escriben solo las asignaciones de toda la empresa y todas las marcas (§2.5).
- La observación es de la plantilla: cada una lleva la suya. No se vuelve a escribir al emitir (D-132).
- El logo, la firma y cualquier archivo de otro tipo son filas de `purchase_order_template_documents`, no columnas. Un tipo nuevo es una fila de `purchase_order_template_document_types`. Los bytes quedan en `kept_files`; la fila guarda la llave. Quitar el archivo vacía la llave y conserva la fila. Hay como máximo uno de cada tipo por plantilla (`purchase_order_template_documents_template_type_uq`). Cada archivo es PNG, JPEG, WebP o PDF, reconocido por su contenido, de a lo sumo 5 MB (`PURCHASEORDERTEMPLATE_DOCUMENT_TYPE`, `PURCHASEORDERTEMPLATE_DOCUMENT_SIZE`); una imagen, de a lo sumo 4096 píxeles por lado y 16 megapíxeles, que se leen de su encabezado antes de decodificarla (`PURCHASEORDERTEMPLATE_DOCUMENT_DIMENSIONS`, D-134). `LOGO` y `SIGNATURE` se dibujan en la orden cuando son imagen; un PDF se guarda y se muestra en la ficha, y la orden impresa lo omite. Un archivo de un tipo que el generador del PDF no conoce se guarda y se devuelve, y la orden impresa no lo dibuja.

#### `purchase_order_template_support_contacts` — Contactos de consulta de la plantilla

A quién preguntar por una orden. La hoja los imprime al pie, bajo «Si usted tiene alguna pregunta sobre esta orden de compra, por favor, póngase en contacto con», uno por línea y en el orden de la plantilla: `[Alejandro Suarez, 994 071 101, alejandro.suarez@millennium.ky]`, sin los datos que faltan. Una plantilla tiene de ninguno a cinco. Cada fila une la plantilla con un lugar de la hoja, así que no lleva `id` ni `public_id`, ni fechas ni autor propios: cada cambio lo registra la fila de la plantilla.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `purchase_order_template_id` | BIGINT FK → `purchase_order_templates` | No | La plantilla. Parte de la llave | No cambia |
| `position` | SMALLINT | No | El lugar del contacto en la hoja, desde 1. Parte de la llave | La hoja los imprime en ese orden |
| `company_id` | BIGINT FK → `companies` | No | La empresa de la plantilla, copiada | Junto con `purchase_order_template_id` apunta a `purchase_order_templates (id, company_id)`: el contacto es siempre de la empresa de su plantilla, y Row Level Security decide por ella quién lee y escribe la fila |
| `name` | VARCHAR(150) | Sí | Nombre del contacto | La ficha lo puede proponer desde un colaborador de la empresa, con su teléfono, y la persona lo puede escribir |
| `phone` | VARCHAR(30) | Sí | Teléfono del contacto | — |
| `email` | VARCHAR(255) | Sí | Correo del contacto, sin espacios y en minúsculas | — |
| `is_active` | BOOLEAN | No | Si la hoja imprime el contacto de ese lugar. Por defecto `TRUE` | Cuando la plantilla tiene menos contactos que antes, la fila del lugar que sobra se desactiva en vez de borrarse, porque nada se borra (§2.5); volver a tener un contacto en ese lugar la reactiva con los datos nuevos |

**Restricciones y acceso.** La llave primaria `purchase_order_template_support_contacts_pk`, `(purchase_order_template_id, position)`; `purchase_order_template_support_contacts_position_ck`, el lugar mayor que cero; `purchase_order_template_support_contacts_value_ck`, al menos uno de los tres datos; `purchase_order_template_support_contacts_email_lowercase_ck`; y la llave foránea compuesta `purchase_order_template_support_contacts_template_company_fk`. Row Level Security por `company_id`, como su plantilla. Se versiona en `data_versions` (§2.7), con sus 64 casillas y sus dos disparadores: el PDF de cada orden de la plantilla los imprime.

**Ejemplo**

| plantilla | position | name | phone | email | is_active |
|---|---|---|---|---|---|
| Lima Bikes · Vehículos | 1 | Alejandro Suarez | 994 071 101 | alejandro.suarez@millennium.ky | sí |
| Lima Bikes · Vehículos | 2 | Compras | — | compras@millennium.ky | sí |
| Lima Bikes · Vehículos | 3 | Mesa de ayuda | 014000001 | — | no |

La hoja de sus órdenes imprime las dos primeras; la tercera quedó de cuando la plantilla tenía tres.

**Reglas de negocio**

- La ficha de la plantilla envía todos sus contactos, en orden (`supportContacts`), y reemplazan a los anteriores: el primero ocupa el lugar 1, el segundo el 2, y así. Quitar uno sube a los que siguen. Una fila de la ficha sin ningún dato no se envía.
- A lo sumo cinco contactos, cada uno con al menos un dato y sus textos con los largos de la tabla; si no, `400 VALIDATION_ERROR` sobre `supportContacts` o sobre el dato, `supportContacts[0].name`.
- Cambiar solo los contactos es un cambio de la plantilla: mueve su `updated_at`, que la edición siguiente lleva de vuelta (`PURCHASEORDERTEMPLATE_OUTDATED`), y queda en la bitácora (§13) como un solo campo, `supportContacts`, con los contactos de antes y los de ahora como los imprime la hoja.
- Sin contactos, la hoja no imprime el bloque.
- No son los contactos del proveedor (§9.1.1): esos se eligen al emitir la orden.

#### `purchase_order_template_document_types` — Tipos de archivo de la plantilla

Catálogo global. No es el de los documentos del vehículo. Sus tipos los carga la migración: `LOGO` (Logo) y `SIGNATURE` (Firma). Un tipo nuevo cambia cómo se arma el PDF de la orden, así que no tiene ruta de alta ni pantalla (D-274).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `code` | VARCHAR(30) | No | `LOGO`, `SIGNATURE`: mayúsculas, cifras y guion bajo (`purchase_order_template_document_types_code_ck`), único | No tiene ruta para cambiarlo. Lo lee el PDF |
| `name` | VARCHAR(80) | No | Nombre visible | — |
| `is_active` | BOOLEAN | No | Si se sigue ofreciendo. Por defecto `TRUE` | Un archivo de un tipo inactivo no se carga; sí se quita |

**Relaciones.** Le apunta `purchase_order_template_documents`. No tiene empresa: los códigos son del sistema.

#### `purchase_order_template_documents` — Archivos de la plantilla

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa de la plantilla | La frontera entre empresas se lee directo. Junto con la plantilla apunta a `purchase_order_templates (id, company_id)` |
| `purchase_order_template_id` | BIGINT FK → `purchase_order_templates` | No | La plantilla | Junto con el tipo no se repite |
| `document_type_id` | BIGINT FK → `purchase_order_template_document_types` | No | Logo, firma u otro | — |
| `file_path` | TEXT | Sí | Llave en `kept_files`. Vacío = el archivo se quitó | No es clave foránea. La fila de `kept_files` no se borra |
| `file_name` | VARCHAR(255) | No | Nombre original | El que ve quien descarga |
| `mime_type` | VARCHAR(100) | No | PNG, JPEG, WebP o PDF | A lo sumo 5 MB; una imagen, a lo sumo 4096 píxeles por lado y 16 megapíxeles |
| `file_size` | BIGINT | Sí | Peso en bytes, cero o más | Copia para la lista, sin abrir el archivo |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién lo cargó | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Último reemplazo | — |

**Relaciones.** Apunta a `companies`, `purchase_order_templates`, `purchase_order_template_document_types` y `users`. La llave apunta por texto a `kept_files.storage_key`.

### 9.3 `purchase_invoices` — Facturas de compra

El comprobante del proveedor. Es el encabezado: quién emitió, cuándo, en qué moneda y por cuánto.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa que compra | — |
| `supplier_id` | BIGINT FK → `suppliers` | No | Quién emitió el comprobante | Un proveedor de la misma empresa (llave compuesta sobre `suppliers (id, company_id)`) |
| `purchase_order_id` | BIGINT FK → `purchase_orders` | Sí | A qué orden corresponde | Opcional. Si está, permite calcular lo pendiente de la orden. Es una orden del mismo proveedor y la misma empresa (llave compuesta sobre `purchase_orders (id, supplier_id, company_id)`) |
| `document_type` | VARCHAR(20) | No | Tipo de comprobante: `factura`, `boleta`, `otro` | Se prellena como factura porque es el caso prácticamente universal, y se puede cambiar |
| `document_number` | VARCHAR(30) | No | Serie y correlativo del comprobante, normalizados: en mayúsculas, sin espacios, cualquier guion leído como guion y sin los ceros a la izquierda del correlativo: `F001-123` | Es lo que se le muestra al auditor. Normalizado, `F001-00000123` y `F001-123` son el mismo comprobante y la regla de unicidad lo detecta (D-160) |
| `invoice_date` | DATE | No | Fecha del comprobante | Es el límite inferior de varias fechas posteriores y determina el tipo de cambio aplicable |
| `currency_id` | BIGINT FK → `currencies` | No | Moneda del comprobante | — |
| `exchange_rate_date` | DATE | No | Día de la tasa copiada, no posterior a la fecha del comprobante (`purchase_invoices_exchange_rate_date_ck`) | Un sábado copia la del viernes: sin este dato no se sabría de qué publicación salió la tasa (D-151, D-160) |
| `exchange_rate` | NUMERIC(12,6) | No | Tipo de cambio aplicado, mayor que cero | Se guarda el que se usó, no el de hoy: un comprobante de 2024 no puede recalcularse solo cuando cambie el dólar. En Perú es la de venta de la fecha del comprobante, propuesta y nunca cambiada a mano en la factura (D-151, D-152) |
| `tax_rate` | NUMERIC(5,4) | No | Tasa de impuesto aplicada a esta factura, de 0 a menos de 1 | Ver la nota sobre el valor contable |
| `gross_total` | NUMERIC(14,2) | No | Total del comprobante, impuestos incluidos, mayor que cero | Debe coincidir con la suma de sus líneas |
| `has_isc_column` | BOOLEAN | No | Si sus líneas llevan el ISC. Por defecto `FALSE` | Se marca cuando el comprobante muestra el ISC, como la columna de descuento de la orden (D-132, D-158). Una factura de equipos no la lleva: el ISC grava vehículos |
| `kind` | VARCHAR(10) | No | Qué compra: `VEHICULOS` o `EQUIPOS`. Por defecto `VEHICULOS` (D-283) | Una factura es de vehículos o de equipos, nunca de los dos, y con orden, del tipo de su orden. Es uno de sus datos fiscales: no cambia (`keep_purchase_invoice_fiscal_data`) |
| `area_id` | BIGINT FK → `areas` | Sí | Área de la factura (D-288): la de su orden o, sin orden, la de quien la registra. **Vacía = factura general** | Con orden es siempre la de la orden, también si la orden se vincula después (`enforce_purchase_invoice_area()`); desvincularla la conserva. Es uno de sus datos fiscales: no cambia, salvo el paso único de vacía a un área con «Asignar área», que se admite también en una anulada (`keep_purchase_invoice_fiscal_data`), y «Cambiar área», que la mueve con su cadena (D-295) |
| `file_path` | TEXT | Sí | Llave en `kept_files` del archivo del comprobante: PDF, PNG, JPEG o WebP, de a lo sumo 5 MB, verificado por su contenido (D-174) | Se envía a los auditores |
| `file_name` | VARCHAR(255) | Sí | Nombre con el que se subió ese archivo, sin ruta. Nunca sin archivo, y cambia solo con él (`purchase_invoices_file_name_ck`, `keep_purchase_invoice_fiscal_data`). Vacío también cuando el envío no trajo nombre y en los archivos subidos sin guardar su nombre (DP-62) | Lo nombra la bitácora cuando el archivo se reemplaza |
| `xml_path` | TEXT | Sí | Llave en `kept_files` del archivo electrónico del comprobante, si se adjunta: XML bien formado, de a lo sumo 2 MB | Se guarda para los auditores y no se lee: la factura se registra a mano (D-157) |
| `xml_name` | VARCHAR(255) | Sí | Nombre con el que se subió ese XML, sin ruta. Nunca sin XML, y cambia solo con él (`purchase_invoices_xml_name_ck`). Vacío también cuando el envío no trajo nombre y en los XML subidos sin guardar su nombre (DP-62) | Lo nombra la bitácora cuando el XML se reemplaza |
| `annulled_at` / `annulled_by` | TIMESTAMPTZ / FK `users` | Sí | Cuándo y quién anuló el comprobante completo | — |
| `annulment_reason` | VARCHAR(30) | Sí | Por qué: error de registro (`ERROR_REGISTRO`) o anulada por el emisor (`ANULADA_POR_EMISOR`). Los tres datos de la anulación van juntos o no va ninguno (`purchase_invoices_annulment_ck`) | Una factura mal digitada y una que el proveedor dio de baja se explican distinto ante el auditor (D-161) |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la registró y cuándo | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Último cambio: del archivo, del XML, de la orden o la anulación | Cada cambio lleva el `updated_at` que se leyó, y uno viejo se rechaza sin guardar, como el borrador de la orden (D-138, D-178) |

**Relaciones.** Apunta a `companies`, `suppliers`, `purchase_orders` (opcional), `currencies`, `areas` (opcional) y `users`. Le apuntan sus líneas y las aplicaciones de los pagos; las notas de crédito, a través de sus líneas.

**Ejemplo**

| comprobante | proveedor | fecha | moneda | TC | tasa | total |
|---|---|---|---|---|---|---|
| F001-123 | Crossland | 15/03/2026 | PEN | 1,000000 | 0,1800 | 472 000,00 |
| F002-981 | Derco | 22/03/2026 | USD | 3,742000 | 0,1800 | 13 100,00 |

La primera cubre ochenta motos; la segunda, un auto. El tipo de cambio es el de la fecha del comprobante, no el de hoy.

**Reglas de negocio**

- El número de comprobante no se repite dentro de la misma empresa, proveedor y tipo entre las facturas no anuladas (`purchase_invoices_number_uq`): anular una libera su número para registrarla bien. En Perú la serie tiene cuatro caracteres y el correlativo hasta ocho dígitos; en otro país se acepta sin verificar el formato (D-160).
- La fecha no es futura en la zona horaria de la empresa (§2.6). Una factura de vehículos tiene hasta 100 líneas (D-160); una de equipos, hasta 500, una por equipo físico (D-283).
- **Una factura es de vehículos o de equipos** (`kind`, D-283): sus líneas son de su tipo, y con orden, la orden es de su tipo (`PURCHASEINVOICE_KIND_MISMATCH`; en la base, `enforce_purchase_invoice_item_kind()` y `enforce_purchase_invoice_order_kind()`). Cada línea de una factura de equipos crea su equipo «Por ingresar», del modelo de la línea y del proveedor de la factura, sin ubicación ni identificadores (§9.4, §11.4).
- La suma de las líneas debe coincidir con el total del comprobante. Es la validación que detecta una línea olvidada al cargar ochenta motos.
- Una factura con más de veinte días de antigüedad solo la registra quien tenga `compras.registrar_factura_antigua`, una acción especial. No es un bloqueo absoluto: es un permiso que se puede otorgar.
- La factura no se borra. Si se anula por completo, se marca con quién, cuándo y por qué. Anular exige `compras.anular_factura` y procede solo si ninguna de sus líneas tiene notas de crédito vigentes ni la factura tiene pagos vigentes aplicados, también uno que pasó desde su orden (`PURCHASEINVOICE_HAS_DEPENDENTS`); sus unidades no se anulan con ella (D-161). **Una factura de equipos anula con ella los equipos que siguen por ingresar** (D-283), con su fila en la historia de cada uno («Anulación de la factura» y su número, §11.4); los que ya llegaron quedan como están, sin línea vigente.
- **Lo fiscal no se edita** (D-161): el proveedor, el tipo de comprobante, el tipo de lo que compra, el número, la fecha, la moneda, la tasa, los montos y las líneas. La base lo exige (`keep_purchase_invoice_fiscal_data`, `keep_purchase_invoice_item_fiscal_data`), y una factura anulada ya no cambia, salvo su área. Un error se corrige anulando y registrando otra, que la pantalla precarga con «Anular y copiar». Sí cambian el archivo, el XML y la orden vinculada. **En una factura de equipos, la copia vuelve a usar los equipos que llegaron** (D-211, D-283): cada línea puede nombrar el equipo que toma otra vez, que tiene que ser de la empresa y el proveedor de la factura, no estar anulado, no tener otra línea vigente, ser el primero de su cadena de reemplazos —un reemplazo no tiene línea propia: su cadena la conserva en su primer equipo (D-285)— y aparecer una sola vez (`PURCHASEINVOICE_EQUIPMENT_NOT_RELINKABLE`, nombrando las líneas); su modelo puede ser otro del mismo tipo, que el equipo toma, y otro tipo responde `PURCHASEINVOICE_EQUIPMENT_MODEL_TYPE_MISMATCH` (D-296); los que no llegaron, que la anulación anuló, nacen otra vez. Ningún equipo se duplica.
- **Una factura de equipos no tiene marca:** registrarla, cambiarla y anularla exige el permiso en toda la empresa y en todas las marcas (D-283).
- **Las facturas con equipos por ingresar** las lee quien registra el ingreso de los equipos, con `stock.ingresar_equipamiento` y sin `compras.ver`: las vigentes de equipos de las empresas donde actúa en toda la empresa y en todas las marcas, como lo pide el ingreso, de la más antigua a la más nueva, cada una solo con su comprobante, su proveedor, cuántos equipos siguen por ingresar y, por modelo en el orden de sus líneas, cuáles (D-283; convenciones §2.2).
- **Se registra a mano** desde el comprobante (D-157).
- Una factura en la moneda funcional de su empresa lleva tasa 1 y, como día de la tasa, su propia fecha: no consulta el catálogo (D-169).
- Cambiar el archivo, el XML o la orden de una factura vigente exige `compras.registrar_factura`. Solo se vincula a una orden enviada del mismo proveedor; desvincularla se puede siempre, y una orden ya cumplida sigue cumplida. Una factura anulada ya no cambia (D-172). Cambiar el archivo, el XML o la orden, y anular, exigen el mismo alcance que registrar: la empresa y la marca comercial de cada línea (D-178), con el área de la factura (D-288).
- **El área de la factura** (D-288). Con orden, la de su orden, que se lee sin candado antes de sus líneas porque ya no cambia; nombrar otra responde `PURCHASEINVOICE_AREA_MISMATCH`. Sin orden, la de quien la registra, con la regla de la orden de una plantilla general (§9.2): su única área, una que nombra entre las que escribe —si escribe en varias, `PURCHASEINVOICE_AREA_REQUIRED`—, o con acceso a todas, cualquiera o ninguna; esa área se lee con candado compartido y tiene que estar activa (`AREA_INACTIVE`). Registrar, cambiar y anular preguntan la marca de cada línea y el área en una misma asignación, para que «la marca X en todas las áreas» y «todas las marcas en el área P» no escriban una línea de la marca Y en el área Q; una de equipos, todas las marcas y su área. Una factura se lee por su empresa y su área con `compras.ver`, sin marca. Vincular una orden exige una de la misma área: una de un área que no se lee no se encuentra, y una legible de otra área responde `PURCHASEINVOICE_AREA_MISMATCH`.
- Anular una factura deja su fila en la bitácora con el motivo (§13.1), e Inventario muestra y filtra las unidades que quedaron sin factura vigente, para que una anulada sin reemplazo no se pierda (D-175).

**Sobre el impuesto.** La tasa se guarda en cada factura, no como constante: cambia por ley y difiere entre países. La pantalla propone la de `countries` al registrar y el valor es editable, porque la tasa que manda es la del comprobante. El ISC va incluido en el precio y no se recupera, así que forma parte del costo; se guarda aparte solo como información, en las facturas que lo muestran (D-158). **El costo sin IGV se calcula** (D-159): en una factura, el valor del vehículo ÷ (1 + `tax_rate`), como el valor contable de la guía funcional, que divide entre 1,18; en una boleta u otro comprobante, que no dan crédito fiscal, el valor completo. La exportación de facturas muestra la base y el IGV calculados así —en una boleta, la base igual al total y el IGV en cero—, rotulados «calculado» porque pueden diferir en céntimos del comprobante (D-180).

### 9.4 `purchase_invoice_items` — Líneas de factura

**Es la tabla que hace posible todo lo demás.** Sin ella, una factura de ochenta motos es un solo monto y no hay forma de anular dos unidades, ni de saber cuánto costó cada una.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `purchase_invoice_id` | BIGINT FK → `purchase_invoices` | No | A qué comprobante pertenece | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada de la factura | Para su política de RLS (§2.5, D-160). Junto con la factura apunta a `purchase_invoices (id, company_id)` |
| `vehicle_id` | BIGINT FK → `vehicles` | Sí | Qué unidad se está comprando | Vacío cuando la línea no es un vehículo: un equipo, o un flete, un accesorio, un trámite. Es una unidad de la misma empresa (llave compuesta sobre `vehicles (id, company_id)`). La base admite el concepto, pero el registro de una factura de vehículos solo recibe líneas de vehículo, como hace el negocio (D-22, D-173) |
| `equipment_id` | BIGINT | Sí | Qué equipo físico se está comprando, en una factura de equipos (D-283) | La línea crea su equipo «Por ingresar» al registrar la factura (§11.4). Es un equipo de la misma empresa: la llave foránea es `(equipment_id, company_id)` → `fleet_equipments (id, company_id)` (`purchase_invoice_items_equipment_company_fk`). Vacío en las demás líneas |
| `equipment_model_id` | BIGINT FK → `equipment_models` | Sí | El modelo de equipamiento que dice el comprobante, en una línea de equipo (D-283) | Lo pendiente de una orden de equipos se cuenta por modelo, sin año (D-162). Lo conserva la línea aunque el equipo se reemplace (D-285) |
| `concept` | VARCHAR(150) | Sí | Descripción de la línea cuando no es un vehículo ni un equipo | — |
| `model_id` / `model_year` | BIGINT FK → `vehicle_models` / SMALLINT | Sí | Modelo y año de la unidad, copiados del comprobante; el año, desde 2017 | Lo pendiente de la orden se cuenta por modelo y año sin consultar a `fleet`. Vacíos en una línea de concepto o de equipo (D-160, D-162) |
| `commercial_brand_id` | BIGINT FK → `commercial_brands` | Sí | Marca comercial de la unidad, de la misma empresa | Registrar exige actuar sobre ella (D-163). Vacía en una línea de concepto o de equipo |
| `invoiced_amount` | NUMERIC(14,2) | No | **Valor de factura**: lo que el comprobante dice que costó la unidad o el equipo, con impuestos. Mayor que cero (D-179) | No se modifica nunca. Es lo que se reporta al fondo y lo que ve el auditor (D-159) |
| `isc_amount` | NUMERIC(14,2) | Sí | Impuesto selectivo incluido en el precio | Obligatorio, de cero hasta el monto de la línea, en una línea de vehículo cuando la factura tiene `has_isc_column`; vacío si no, y nunca en una línea de equipo ni de concepto (`enforce_purchase_invoice_item_isc()`). Informativo: ya está dentro del valor de factura (D-158) |
| `status` | VARCHAR(20) | No | `VIGENTE` o `ANULADA`. Por defecto `VIGENTE` | Una nota de crédito puede anular esta línea sin tocar el resto del comprobante |
| `annulled_at` | TIMESTAMPTZ | Sí | Cuándo se anuló | Está si y solo si la línea está anulada (`purchase_invoice_items_annulment_ck`) |

**Relaciones.** Apunta a `purchase_invoices`, `companies` y, según su tipo, a `vehicles`, `vehicle_models` y `commercial_brands`, o a `fleet_equipments` y `equipment_models`. Le apuntan las líneas de nota de crédito.

**El tipo de la línea no se guarda** (D-283; regla 4.1): una línea de vehículo nombra su unidad, una de equipo su equipo y un concepto ninguno de los dos. La base exige exactamente una de las tres formas (`purchase_invoice_items_what_ck`): la de vehículo con su modelo, su año y su marca; la de equipo con su modelo de equipamiento, sin modelo de vehículo, año, marca, concepto ni ISC; el concepto sin unidad ni equipo. Todo lo que dice la línea, salvo su estado, no cambia (`keep_purchase_invoice_item_fiscal_data`): una línea anulada vuelve a vigente solo si su factura está vigente y sus notas le dejan algún valor, y de otro modo una línea anulada no cambia. Toda regla de las unidades pregunta por una línea de vehículo, nunca por «lo que no es concepto», porque una línea de equipo tampoco tiene unidad; solo la nota que anula la factura entera cuenta toda línea que no es concepto (§9.5).

**Ejemplo** — una factura de motos con ochenta líneas, de las que se muestran tres:

| comprobante | VIN | monto facturado | ISC | estado |
|---|---|---|---|---|
| F001-123 | MD2A11CY6LWA12345 | 5 900,00 | 420,00 | Vigente |
| F001-123 | MD2A11CY6LWA12346 | 5 900,00 | 420,00 | Vigente |
| F001-123 | MD2A11CY6LWA12347 | 5 900,00 | 420,00 | Anulada |

**Reglas de negocio**

- Una misma unidad no puede aparecer dos veces en el mismo comprobante (`purchase_invoice_items_invoice_vehicle_uq`).
- **La unidad nace con la factura** (D-153). Si el VIN de una línea no existe, el registro de la factura le pide a `fleet` darla de alta, con el motivo "Registro de compra" (§8.3); si ya está en Inventario, la vincula y no la duplica. La factura no pide ubicación: la unidad nace sin ella, Fuera de tienda, y la recibe al registrar su ingreso físico (§11.1, D-160).
- **Una unidad está en una sola línea vigente** (D-160; `purchase_invoice_items_vehicle_current_uq`). Si su VIN ya existe, se vincula solo si es de la misma empresa, no está anulada y no tiene otra línea vigente; su modelo, su año y su marca comercial mandan, y una línea que diga otros se rechaza. Su color y su motor tampoco se toman de la línea: el formulario los muestra fijos y avisa, sin impedir guardar, si lo escrito difiere o si la unidad no tiene motor, para que se corrija en Inventario (D-179). Un VIN mal escrito se corrige en la unidad con `stock.corregir_vin`, sin tocar la factura (D-161).
- El valor de factura **no se modifica nunca**. Los descuentos posteriores no lo tocan: se registran como notas de crédito y el valor del vehículo se calcula.
- Anular una línea no altera las demás. Es exactamente el caso del proveedor que anula dos motos de una factura de ochenta.
- **El equipo nace con la factura** (D-283). Cada línea de una factura de equipos es un equipo físico: el registro le pide a `equipment` que cree uno «Por ingresar» por línea, del modelo de la línea y del proveedor de la factura, sin ubicación ni identificadores, con la apertura de su historia firmada por quien registra (§11.4). Los equipos, su historia y las líneas se insertan con una sola sentencia cada uno, sea cual sea su número, en la transacción de la factura. Una línea que nombra un equipo existente lo vuelve a usar, como hace «Anular y copiar» (§9.3). **La copia cambia el modelo de una línea cuyos equipos ya llegaron** (D-296): un modelo del tipo del equipo, activo y de una marca y un tipo activos (D-108); otro tipo responde `422 PURCHASEINVOICE_EQUIPMENT_MODEL_TYPE_MISMATCH`, con las líneas. Registrada la factura, `equipment` pasa al modelo nuevo, en la misma transacción, esos equipos y los que los reemplazaron por su cadena, solo los que conservan el modelo de la línea anulada —uno corregido a propósito queda con el suyo—, también uno de Baja y nunca uno anulado. Son las mismas unidades físicas: conservan su serie, su estado, su ubicación, su historia y su costo, y el cambio queda en `updated_by` y `updated_at`, sin fila en la historia. La factura anulada conserva el modelo de su comprobante.
- **Un equipo está en una sola línea vigente**, como una unidad (D-160): `purchase_invoice_items_current_equipment_uq`, único parcial sobre `equipment_id` en las líneas vigentes. Un equipo tampoco se repite en el mismo comprobante. El reemplazo de un fallado no mueve la línea: el equipo nuevo apunta al que reemplaza (D-285, §11.4).

### 9.5 `credit_notes` — Notas de crédito

Solo de crédito: el proveedor no emite notas de débito.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa que la recibe | — |
| `supplier_id` | BIGINT FK → `suppliers` | No | Quién la emitió | Una nota de crédito solo puede descontar compras del mismo proveedor |
| `document_number` | VARCHAR(30) | No | Serie y número del documento, normalizados como el de la factura | No se repite dentro de la empresa y el proveedor entre las notas no anuladas (`credit_notes_number_uq`) |
| `issue_date` | DATE | No | Fecha de emisión | No puede ser anterior a la factura que descuenta |
| `currency_id` | BIGINT FK → `currencies` | No | Moneda | Debe ser la misma de la factura que descuenta |
| `total_amount` | NUMERIC(14,2) | No | Monto total del documento, mayor que cero | Debe coincidir con la suma de lo que reparte entre unidades |
| `area_id` | BIGINT FK → `areas` | Sí | Área de la nota: la de sus facturas (D-288). **Vacía = nota general** | Una nota descuenta facturas de una sola área, y lo general cuenta como un área propia: la base lo exige en cada línea (`enforce_credit_note_item_invoice`). No cambia, salvo el paso único de vacía a un área con «Asignar área», también en una anulada (`keep_credit_note_data`), y «Cambiar área», que la mueve con su cadena (D-295) |
| `reason` | VARCHAR(30) | No | Por qué se emitió: descuento de campaña (`DESCUENTO_CAMPANA`), anulación de unidad (`ANULACION_UNIDAD`), anulación de la factura (`ANULACION_FACTURA`), ajuste de precio (`AJUSTE_PRECIO`) o anulación de equipo (`ANULACION_EQUIPO`, D-283) | Un descuento y una anulación tienen efectos distintos sobre la unidad. Solo «anulación de unidad» anula la unidad; «anulación de la factura», que el proveedor emite para re-emitirla, la deja sin factura vigente (D-191). «Anulación de equipo» hace con el equipo de una factura de equipos lo que «anulación de unidad» con la unidad |
| `campaign_month` | DATE | Sí | Mes de la campaña que la origina, guardado con día 1, solo en un descuento de campaña (`credit_notes_campaign_month_ck`) | Es lo que permite responder qué notas corresponden a las entregas de septiembre, que es como el proveedor las liquida |
| `file_path` | TEXT | Sí | Llave en `kept_files` del archivo del documento: PDF o imagen, de a lo sumo 5 MB, como la factura (D-174) | — |
| `file_name` | VARCHAR(255) | Sí | Nombre con el que se subió ese archivo, sin ruta. Nunca sin archivo, y cambia solo con él (`credit_notes_file_name_ck`, `keep_credit_note_data`). Vacío también cuando el envío no trajo nombre y en los archivos subidos sin guardar su nombre (DP-62) | Lo nombra la bitácora cuando el archivo se reemplaza |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la registró y cuándo | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Último cambio: el archivo o la anulación | El cambio lleva el `updated_at` que se leyó (D-178, D-193) |
| `annulled_at` / `annulled_by` | TIMESTAMPTZ / FK `users` | Sí | Cuándo y quién la anuló | — |
| `annulment_reason` | VARCHAR(30) | Sí | Error de registro (`ERROR_REGISTRO`) o anulada por el emisor (`ANULADA_POR_EMISOR`) | Obligatorio si se anuló: los tres datos de la anulación van juntos o no va ninguno (`credit_notes_annulment_ck`, D-193) |

Sus datos no se editan: solo cambian el archivo y la anulación, y una nota anulada ya no cambia, salvo su área (`keep_credit_note_data`).

#### `credit_note_items` — Reparto de la nota entre unidades

Es donde la nota se vuelve concreta: qué unidad recibe cuánto.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `credit_note_id` | BIGINT FK → `credit_notes` | No | La nota que se está repartiendo | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada de la nota | Para su política de RLS (§2.5). Junto con la nota y con la línea de factura forma las llaves compuestas |
| `exchange_rate` | NUMERIC(12,6) | No | Tasa copiada de la factura que descuenta esta línea; 1 en la moneda funcional | Una nota de varias facturas vale en soles lo que redujo cada una (D-152, D-169, D-192). La base exige que sea la de la factura |
| `purchase_invoice_item_id` | BIGINT FK → `purchase_invoice_items` | No | A qué unidad de qué factura afecta | Apunta a la línea de factura y no a "la compra actual": por eso una nota de hoy puede descontar una compra de hace dos meses. Una nota nombra cada línea una sola vez (`credit_note_items_note_line_uq`) |
| `amount` | NUMERIC(14,2) | No | Cuánto le corresponde a esa unidad, mayor que cero | La suma de las líneas debe coincidir con el total del documento |

**Relaciones.** Apunta a `companies`, `suppliers`, `currencies`, `areas` y `users`; sus líneas apuntan a `purchase_invoice_items`. Le apunta `supplier_balance_uses` (§10.4).

**Ejemplo** — una nota de 10 000 repartida entre cuatro de las diez unidades de una factura:

| nota | fecha | motivo | unidad afectada | monto |
|---|---|---|---|---|
| NC01-45 | 15/09/2026 | Descuento de campaña | MD2A11CY6LWA12345 | 2 500,00 |
| NC01-45 | 15/09/2026 | Descuento de campaña | MD2A11CY6LWA12346 | 2 500,00 |
| NC01-45 | 15/09/2026 | Descuento de campaña | MD2A11CY6LWA12347 | 2 500,00 |
| NC01-45 | 15/09/2026 | Descuento de campaña | MD2A11CY6LWA12348 | 2 500,00 |

**Reglas de negocio**

- **Una nota de crédito nunca reemplaza a otra.** Un vehículo puede recibir varias —la campaña del mes y una adicional— y todas se conservan.
- **Debe detallar a qué unidades afecta.** El sistema no reparte por su cuenta entre todas las unidades del comprobante. Si el documento menciona una unidad que no está en esa factura, se rechaza.
- **Puede descontar una compra anterior.** El bono de campaña se emite cuando la unidad se entrega, no cuando se compró, así que una nota de hoy puede corresponder a una factura de hace dos meses. Por eso apunta a la línea de factura y no a "la compra actual".
- La base revisa cada línea al insertarla (`enforce_credit_note_item_invoice`): descuenta solo una línea vigente de una factura vigente, de su proveedor, su moneda y su área, con la tasa de esa factura y sin estar fechada antes que ella. Al confirmar, lo que las notas vigentes descuentan de una línea no supera su valor de factura (`enforce_credited_line_value`).
- **El tipo de cambio es el de la factura que descuenta** (D-152), no el de su fecha: la nota reduce el impuesto que esa factura registró, y con otra tasa la reducción no coincidiría. Cada línea copia el de su factura (D-192).
- Todas las facturas de una nota son del mismo proveedor, la misma empresa y la misma moneda. Una nota emitida desde el día que fija la configuración (`PROCUREMENT_CREDIT_NOTES_SINGLE_INVOICE_FROM`, por defecto el 01/01/2027), por su fecha de emisión, descuenta una sola factura (D-192).
- **Una nota es de una sola área** (D-288): todas sus facturas son de la misma área, o todas generales, y la nota toma esa área; si no, `CREDITNOTE_AREAS_MIXED` nombra las líneas de otra área. Registrarla, cambiar su archivo y anularla piden la marca de cada línea y el área en una misma asignación, y una factura de un área que no se lee no se encuentra.
- **Reduce lo que se debe de su factura** (D-190, D-248), por vehículo: lo que la nota baja del valor de un vehículo que todavía debe, baja lo que se debe; lo que baja de un vehículo ya cubierto pasa a saldo a favor del proveedor, aunque la factura todavía deba por otros vehículos (§10.4). En qué pagos se usó ese saldo lo guarda `supplier_balance_uses` (D-249).
- Con «anulación de unidad», la unidad de una línea que la nota deja en cero se anula, salvo la que tiene un contrato, una cesión abierta o equipos del inventario instalados: esa no se anula ni cambia, y la lista y la ficha de unidades la muestran «Devuelta al proveedor» (D-191, D-250, D-264). La respuesta de la nota no nombra las unidades retenidas.
- Se registra a mano y se anula como la factura (D-193), las dos cosas con `compras.registrar_nota_credito`: número normalizado y único por proveedor entre las no anuladas, fecha no futura, reparto que puede hacerse en partes iguales entre las unidades elegidas, y anulación con motivo que no deja negativo el saldo del proveedor. La anulación tampoco deja sin respaldo un uso de su saldo (D-249): una nota cuyo saldo pagó otra factura no se anula hasta anular ese pago (`CREDITNOTE_BALANCE_USED`, §10.4).
- La suma de lo repartido debe coincidir con el total del documento.
- **Sobre una factura de equipos** (D-283):
  - el motivo corresponde al tipo de sus facturas: «anulación de unidad» solo sobre vehículos y «anulación de equipo» solo sobre equipos (`CREDITNOTE_REASON_KIND_MISMATCH`); el descuento, el ajuste de precio y la anulación de la factura valen en las dos;
  - «anulación de equipo» deja en cero cada línea que descuenta, como «anulación de unidad» (`CREDITNOTE_UNIT_RETURN_PARTIAL`), y anula sus equipos, con su fila en la historia de cada uno: todos o ninguno. Si alguno no se puede anular —instalado en una unidad, que se retira antes; de baja; o ya anulado—, la nota entera se rechaza antes de guardarse, nombrando cada equipo con su línea y su estado (`CREDITNOTE_EQUIPMENT_NOT_ANNULLABLE`). Se anula un equipo por ingresar, disponible, en mantenimiento o devuelto al proveedor. De un equipo reemplazado anula el extremo vivo de la cadena, el reemplazo, no el que quedó en el proveedor (D-285, §11.4);
  - «anulación de la factura» anula los equipos que siguen por ingresar, como la anulación de la factura (§9.3);
  - una nota sobre líneas de equipo tiene hasta 500 líneas, una por equipo; sobre cualquier otra línea, hasta 100;
  - escribirla —registrarla, cambiar su archivo y anularla— exige el permiso en toda la empresa y en todas las marcas;
  - anular una nota que devolvería a vigente una línea cuyo equipo está anulado se rechaza (`CREDITNOTE_EQUIPMENT_ANNULLED`), como con la unidad (D-193): de un equipo reemplazado, se revisa el extremo vivo de su cadena, el que anula una «anulación de equipo» (D-285); y una cuyo equipo ya tiene otra línea vigente, `CREDITNOTE_LINE_RELINKED`. La ficha no ofrece anular una nota así, y una nota con líneas de equipo se escribe solo con una asignación de todas las marcas.
- **Una línea solo se inserta** (D-259): nunca se edita, y ninguna cuenta llega a intentarlo. La cuenta de la aplicación no tiene `UPDATE` sobre `credit_note_items`; la dueña de las tablas está sujeta a su Row Level Security forzada, que no tiene política para actualizar una línea; y quien se salta Row Level Security llega al disparador `keep_credit_note_items`, que rechaza la edición.

### 9.6 Valor de factura y valor del vehículo

Son dos datos distintos y ambos hacen falta.

| Concepto | Dónde vive | Cambia | Para qué se usa |
|---|---|---|---|
| **Valor de factura** | `purchase_invoice_items.invoiced_amount` | Nunca | Reportes externos y auditoría |
| **Notas de crédito de la unidad** | `credit_note_items`, una fila por nota | Se agregan filas | Historia de los descuentos |
| **Valor del vehículo** | No se guarda: se calcula | Con cada nota nueva | Contabilidad, inventario y análisis interno |
| **Costo sin IGV** | No se guarda: se calcula | Con cada nota nueva | Valor contable: el valor del vehículo ÷ (1 + tasa) en una factura, el valor completo en una boleta (D-159) |

**Ejemplo** — una moto comprada en marzo que recibe dos descuentos:

| Momento | Documento | Monto | Valor de factura | Valor del vehículo |
|---|---|---|---|---|
| Marzo | Factura F001-123 | 5 900,00 | 5 900,00 | 5 900,00 |
| Agosto | Nota de crédito NC01-45 | −310,00 | 5 900,00 | 5 590,00 |
| Octubre | Nota de crédito NC01-61 | −150,00 | 5 900,00 | 5 440,00 |

El valor de factura sigue siendo 5 900 en las tres filas: es lo que dice el comprobante y lo que ve el auditor. El valor del vehículo baja con cada nota y es el que usa contabilidad, porque la unidad vale menos.

**Reglas de negocio**

- El valor del vehículo **no es un campo**: es el valor de factura menos las notas vigentes. Guardarlo lo desactualizaría en cuanto llegue una nota nueva.
- Una unidad puede recibir varias notas y todas se conservan. La segunda no reemplaza a la primera.
- Cuando las notas de crédito dejan en cero el valor de una línea, la línea se anula. Solo con el motivo «anulación de unidad», que la devuelve al proveedor, la unidad también queda anulada (D-104), salvo que tenga contratos, una cesión abierta o equipos del inventario instalados (D-264), en cuyo caso no se anula y se muestra «Devuelta al proveedor»; con otro motivo, queda sin factura vigente (D-191). Anular su factura no la anula: la unidad queda sin factura vigente, se vincula por su VIN a la factura que la reemplaza y, si la compra no existió, se anula por la vía explícita (D-161).
- **El valor de un equipo** se calcula igual (D-283): el monto de su línea menos sus notas vigentes. Es su costo de compra, queda en el equipo y nunca se suma a una unidad: la instalación conserva solo su costo de mano de obra (§11.4, D-187). Cuando una nota «anulación de equipo» deja su línea en cero, la línea se anula y el equipo también (§9.5); con otro motivo, queda sin línea vigente. El costo de un equipo de reemplazo es el de su línea, que sigue en el equipo original (D-285). **Lo sirve `procurement` en `GET /api/v1/equipments/{id}/purchase-cost`**, con `stock.ver_costos` en la empresa del equipo, como el de la unidad en `GET /api/v1/vehicles/{id}/purchase-cost` (D-280): su factura vigente, sus notas vigentes por fecha de emisión, el valor del equipo y su costo sin IGV, los dos también en la moneda de la empresa con la tasa de la factura, y el estado de pago de la factura entera, que se paga como un todo (§10.3). Un reemplazo responde la línea del primer equipo de su cadena, y lo dice. Un equipo sin línea vigente, como uno anulado, no tiene compra. Nada de esto se guarda.
- **El área de la factura oculta su costo** (D-288). El costo de compra de una unidad exige `stock.ver_costos` en su empresa, en su marca y en el área de su factura vigente, en una misma asignación; el de un equipo, en su empresa y en el área de su factura. Si no, `403`, nunca un costo vacío, que se leería como «sin factura». Dónde se usó una nota de la unidad se dice solo en las facturas cuya área se lee con `pagos.ver`. El reporte de stock vacía, en cambio, las columnas de compra de una unidad cuya factura es de un área que no se lee, también el número de su orden (§10.5).
- **La unidad solo se puede anular si su valor llegó a cero y no tiene ningún contrato.** Tampoco con una cesión abierta a un fondo, que se cierra antes (D-182), ni con equipos del inventario instalados, que se retiran antes (D-264). Es el candado para que una nota de crédito no borre información de un cliente. El contrato se lee del historial de la unidad (D-250): lo tiene la que espera en Contrato firmado o la que entró alguna vez a Activo, aunque haya vuelto; una firma que deshizo el regreso automático no cuenta.

### 9.7 Los dos efectos de una nota de crédito

Una nota de crédito tiene dos efectos independientes, y cada uno vive en su bloque:

| Efecto | Dónde vive |
|---|---|
| Reduce el valor de una unidad concreta | Este bloque (§9.6) |
| Genera un saldo a favor con el proveedor, que sirve para pagar otras facturas | Bloque 8 (§10.4) |

El valor de las unidades no cambia porque una compra se haya cubierto con saldo: siguen costando lo que costaron, pero no salió efectivo. Son dos reportes distintos.

El segundo efecto se mide por vehículo (D-248, D-249). Una nota sobre un vehículo que todavía debe solo baja lo que se debe. Sobre uno ya cubierto, lo que baja de su valor pasa a saldo, aunque su factura todavía deba por otros vehículos; en un vehículo saldado del canal de dealers pasa entero, y la inicial del cliente no cambia. Lo que pasó a saldo de cada nota, y en qué pagos se usó, queda registrado (§10.4). El primer efecto es independiente: el valor del vehículo es lo facturado menos sus notas, con el número, la fecha y el motivo de cada una (§9.6).


---

## 10. Bloque 8 · Pagos a proveedores

Todo este bloque es dinero que **sale** hacia el proveedor. Lo que un cliente paga por su unidad es un cobro y pertenece al bloque de ventas: mezclarlos es lo que hace que el flujo de caja no cuadre.

Tres cosas que el modelo expresa:

- Un pago cubre **varias facturas a la vez**: se paga por bloques, no factura por factura.
- Se paga **antes de que exista la factura**, contra la orden de compra. No hay restricción de fechas.
- Se paga **con saldo de notas de crédito** en vez de con dinero.

### 10.1 `supplier_payments` — Pagos

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa que paga | — |
| `supplier_id` | BIGINT FK → `suppliers` | No | A quién se le paga | Un pago no puede repartirse entre proveedores distintos. Es un proveedor de la misma empresa (llave compuesta sobre `suppliers (id, company_id)`) |
| `payment_date` | DATE | No | Fecha del pago | Puede ser anterior a la factura. No se valida contra ella, pero no es futura en la zona de la empresa (D-212) |
| `exchange_rate_date` | DATE | No | Día de la tasa del pago, no posterior a su fecha (`supplier_payments_exchange_rate_date_ck`) | Como la factura (D-160); en la moneda funcional, la fecha del pago (D-169, D-210) |
| `currency_id` | BIGINT FK → `currencies` | No | Moneda | — |
| `exchange_rate` | NUMERIC(12,6) | No | Tipo de cambio aplicado, mayor que cero | El del día del pago, que puede diferir del de la factura. Si la tasa que mostró la pantalla ya no es la vigente, el registro se rechaza |
| `amount` | NUMERIC(14,2) | No | Monto total del pago, mayor que cero | — |
| `method` | VARCHAR(30) | No | Cómo se pagó: `transferencia`, `cheque`, `efectivo` o `saldo_a_favor` | Un pago con saldo a favor no mueve dinero, y esa diferencia es la que separa el flujo de caja del valor del inventario |
| `operation_number` | VARCHAR(100) | Sí | Número de operación del voucher, normalizado: sin espacios, guiones ni puntos y en mayúsculas (`supplier_payments_operation_number_ck`) | Es lo que se concilia con el banco. Normalizado, `OP-99213` y `op 99213` son el mismo número |
| `area_id` | BIGINT FK → `areas` | Sí | Área del pago: la de sus facturas y órdenes (D-288). **Vacía = pago general** | Un pago se aplica a documentos de una sola área, y lo general cuenta como un área propia: la base lo exige en cada aplicación, también en la que pasa de una orden a su factura (`enforce_payment_application_supplier`). No cambia, salvo el paso único de vacía a un área con «Asignar área», también en uno anulado (`keep_supplier_payment_data`), y «Cambiar área», que lo mueve con su cadena (D-295) |
| `bank_account_id` | BIGINT FK → `company_bank_accounts` | Sí | Cuenta de la que salió el dinero (D-214) | Dice contra qué extracto se concilia el pago. Solo en transferencia y cheque (`supplier_payments_bank_account_by_method_ck`). Vacía en efectivo, con saldo a favor y en los pagos migrados |
| `file_path` | TEXT | Sí | Llave en `kept_files` del voucher: PDF o imagen, de a lo sumo 5 MB, como la factura (D-174, D-215) | Es el respaldo del pago ante el auditor. Nunca con saldo a favor (`supplier_payments_file_by_method_ck`). Se reemplaza, nunca se quita (`keep_supplier_payment_data`). Puede faltar en efectivo y en los pagos migrados |
| `file_name` | VARCHAR(255) | Sí | Nombre con el que se subió ese voucher, sin ruta. Nunca sin voucher, y cambia solo con él (`supplier_payments_file_name_ck`, `keep_supplier_payment_data`). Vacío también cuando el envío no trajo nombre y en los vouchers subidos sin guardar su nombre (DP-62) | Lo nombra la bitácora cuando el voucher se reemplaza |
| `request_id` | UUID | No | Identificador que manda la pantalla con cada envío, único (`supplier_payments_request_uq`) | Un pago enviado dos veces se guarda una sola (D-198) |
| `annulment_reason` / `annulled_by` | VARCHAR(30) / FK `users` | Sí | Por qué —error de registro (`ERROR_REGISTRO`) o devuelto (`DEVUELTO`)— y quién lo anuló | Obligatorios si se anuló: los tres datos de la anulación van juntos o no va ninguno (`supplier_payments_annulment_ck`, D-198) |
| `annulled_at` | TIMESTAMPTZ | Sí | Cuándo se anuló el pago | Un pago mal registrado no se borra: se anula y se vuelve a registrar. Las aplicaciones de un pago anulado dejan de contar |
| `notes` | TEXT | Sí | Detalle, de hasta 1 000 caracteres | — |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién lo registró y cuándo | — |
| `updated_at` / `updated_by` | TIMESTAMPTZ / FK `users` | No / Sí | Último cambio: la anulación o el voucher | La anulación y el cambio del voucher llevan el `updated_at` que se leyó (D-198, D-210, D-215) |

**Relaciones.** Apunta a `companies`, `suppliers`, `currencies`, `areas` y `users`, y a `company_bank_accounts` por la pareja `(bank_account_id, company_id)`, para que no pueda salir de la cuenta de otra empresa. Le apuntan sus aplicaciones y, si es un pago con saldo, sus usos. Un pago con saldo no apunta a una nota en su fila: consume el saldo del proveedor (D-195), y sus usos —de qué notas salió el saldo y cuánto de cada una— se guardan aparte, en `supplier_balance_uses` (§10.4, D-249).

**Ejemplo**

| operación | fecha | monto | método | nota consumida |
|---|---|---|---|---|
| OP99213 | 12/03/2026 | 300 000,00 | Transferencia | — |
| — | 04/07/2026 | 306 000,00 | Saldo a favor | NC01-45 y otras |

El segundo no movió dinero: se cubrió con notas de crédito acumuladas. Las unidades siguen valiendo lo mismo. La «nota consumida» la dicen los usos que el pago guarda al registrarse (§10.4, D-249), que la ficha del pago muestra como «De dónde salió el saldo».

**Reglas de negocio**

- El número de operación no se repite dentro de la misma empresa y el mismo proveedor entre los pagos no anulados (`supplier_payments_operation_uq`): un mismo voucher no puede registrarse dos veces (D-198). Es obligatorio en transferencia y cheque, opcional en efectivo, y no lleva con saldo a favor (`supplier_payments_operation_by_method_ck`, D-212).
- Un pago tiene de 1 a 100 aplicaciones y se aplica completo: la suma de los equivalentes de sus aplicaciones es igual a su monto, porque lo sin aplicar no sería deuda ni saldo y desaparecería de toda cuenta (D-210).
- El equivalente de una aplicación es su monto a su tasa, redondeado a los decimales de la moneda del pago. Si los redondeos dejan la suma a unos céntimos del monto, las aplicaciones en otra moneda, de la última a la primera, toman la diferencia mientras su monto siga siendo el redondeo de su equivalente convertido de vuelta; se guarda ese equivalente. Así un pago en soles de una factura en dólares cuadra con el voucher: a 3,76, USD 2 659,57 se aplica con S/ 10 000,00, que de otro modo no se alcanzaba. Si la diferencia no cabe, el pago no se registra (D-210).
- Un pago con método *saldo a favor* consume el saldo del proveedor en su moneda, calculado con el proveedor bloqueado, y no lo supera; no apunta a una nota (D-195). Guarda, con el proveedor bloqueado, qué notas consumió y cuánto de cada una: primero el saldo que no explica ninguna nota y después las notas en el orden en que se registraron (§10.4, D-249).
- Transferencia y cheque llevan cuenta de origen y voucher, porque el dinero sale de una cuenta y el número de operación ya sale del voucher. Efectivo no lleva cuenta, y su voucher es opcional. Con saldo a favor no se lleva ninguno de los dos, porque no sale dinero (D-214, D-215).
- La moneda de un pago con cuenta es la de su cuenta, y la cuenta tiene que estar activa y ser de la empresa del pago (D-214).
- Lo que se registró no se edita, y la cuenta tampoco: una equivocada se corrige anulando y copiando el pago. La base lo exige (`keep_supplier_payment_data`), y un pago anulado ya no cambia, salvo su área. El voucher sí se cambia sin anular un pago vigente, con `pagos.registrar_pago` y el alcance del pago, y el cambio queda en la bitácora (D-215).
- Los pagos migrados no tienen cuenta. A esos se les puede adjuntar el voucher después (D-215).
- El `request_id` impide guardar dos veces el mismo envío: el mismo contenido responde el pago que ya existe, y otro contenido se rechaza (D-198).
- El pago no se borra. Si se registró mal, se anula con `pagos.anular_pago` y su motivo, y se vuelve a registrar. No se anula si, sin él, el saldo del proveedor quedaría negativo, ni si su anulación deja sin respaldo un uso de saldo ya registrado (D-249) (`SUPPLIERPAYMENT_BALANCE_USED`): primero se anula el pago con saldo que lo usó. La anulación deja su fila en la bitácora (D-198).
- **Un pago es de una sola área** (D-288): la de su primer documento, que todos los demás comparten, y mezclar áreas —lo general cuenta como una— se rechaza (`SUPPLIERPAYMENT_AREAS_MIXED`). Registrarlo y anularlo, y cambiar su constancia, piden la marca de cada línea que paga y su área en una misma asignación; con saldo a favor, una de todas las marcas y todas las áreas. Un pago se lee por su empresa y su área con `pagos.ver`, y un envío repetido devuelve el pago solo a quien lo lee.

### 10.2 `payment_applications` — A qué se aplica cada pago

Un pago se reparte entre facturas, órdenes de compra, o ambas.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `payment_id` | BIGINT FK → `supplier_payments` | No | Qué pago se está aplicando | — |
| `purchase_invoice_id` | BIGINT FK → `purchase_invoices` | Sí | A qué factura | — |
| `purchase_order_id` | BIGINT FK → `purchase_orders` | Sí | A qué orden, cuando todavía no hay factura | Es el caso normal: el pago suele ir antes que el comprobante |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada del pago | Para su política de RLS (§2.5, D-198). Junto con el pago, la factura o la orden forma las llaves compuestas, para que no crucen empresas |
| `amount` | NUMERIC(14,2) | No | Cuánto de ese pago se aplica aquí, en la moneda de la factura o la orden, mayor que cero | Permite que un pago cubra tres facturas con montos distintos |
| `exchange_rate` / `exchange_rate_date` | NUMERIC(12,6) / DATE | No | Tasa y día con que se convierte esta aplicación: la de venta del día del pago entre las dos monedas, o 1 si son iguales | Un pago en soles tiene tasa 1 y no sirve para convertir una factura en dólares; guardada, la diferencia de cambio se puede reproducir (D-210) |
| `payment_amount` | NUMERIC(14,2) | No | El mismo monto en la moneda del pago, convertido con la tasa de la aplicación, mayor que cero | Una factura en dólares se paga en soles; el costo de la unidad no cambia (D-194) |
| `withheld_amount` | NUMERIC(14,2) | No | Retención del IGV practicada, en la moneda de la aplicación, cero o más. Por defecto 0 | Se suma a `amount`, que es dinero o saldo y cuadra con el voucher: lo cubierto es `amount` más lo retenido. Cuenta como cubierto, no como dinero entregado al proveedor (D-196, D-210) |
| `withholding_certificate` | VARCHAR(30) | Sí | Número del comprobante de retención; obligatorio si hay retención (`payment_applications_certificate_ck`) | Una retención sin su comprobante no se registra (D-210) |
| `spread` | BOOLEAN | No | Si sus imputaciones son el reparto que hizo el sistema al registrar, porque el pago no eligió vehículos. Por defecto `FALSE` | «Todos los vehículos pendientes», «Otro monto», el anticipo que pasa de una orden a su factura y el bloque migrado de un proveedor normal guardan cuánto le tocó a cada vehículo, y una nota posterior afecta solo a su vehículo. La ficha del pago lo dice «Repartido entre los vehículos» (D-248) |

**Relaciones.** Apunta a `supplier_payments`, `companies` y a `purchase_invoices` u `purchase_orders`. Le apuntan sus imputaciones (§10.3).

**Ejemplo** — un pago de 300 000 repartido entre dos facturas y una orden aún sin facturar:

| pago | fecha | aplicado a | monto |
|---|---|---|---|
| OP99213 | 12/03/2026 | Factura F001-123 | 177 000 |
| OP99213 | 12/03/2026 | Factura F001-124 | 88 500 |
| OP99213 | 12/03/2026 | Orden OC-LZV-2026-0003 | 34 500 |

**Reglas de negocio**

- Cada aplicación apunta a una factura **o** a una orden, nunca a las dos (`payment_applications_target_ck`), y siempre de su proveedor y de su área (`enforce_payment_application_supplier`).
- La suma de los equivalentes de las aplicaciones, en la moneda del pago, es exactamente su monto: un pago se aplica completo (D-210). Una de las dos monedas, la del pago o la de la factura, es la funcional de la empresa, o las dos son iguales (D-194).
- Lo aplicado a una factura no supera lo que se debe de ella al aplicarlo: su total, menos sus notas vigentes, menos lo ya aplicado (D-190).
- Cuando una factura se vincula a una orden con pagos aplicados, la aplicación pasa sola de la orden a la factura, de la más antigua a la más nueva, hasta lo que se debe de ella; lo que sobra queda en la orden. El pago no se toca. Solo pasa en la misma moneda, y desvincular la factura no devuelve nada a la orden. Solo una orden enviada recibe pagos, y nunca la de un proveedor del canal de dealers. Una orden con pagos aplicados no se anula ni se cumple (D-198, D-211). La parte que pasa a la factura se guarda repartida entre sus vehículos (`spread`), como un pago que no eligió vehículos (D-248).
- Una aplicación a una factura no cambia nunca; una aplicación a una orden solo cede todo o parte de sí a la factura vinculada, y conserva su pago, su tasa y su certificado (`keep_payment_application_data`).

### 10.3 `payment_allocations` — Qué unidades cubre un pago

Detalla lo que una aplicación a una factura de vehículos da a cada unidad: lo que el pago eligió, cuando un pago parcial libera unidades concretas, o el reparto que hizo el sistema al registrar, cuando no eligió vehículos (`payment_applications.spread`, §10.2, D-248).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `payment_application_id` | BIGINT FK → `payment_applications` | No | Qué aplicación se está detallando | Una aplicación a una factura, nunca a una orden (`enforce_payment_allocation_unit`) |
| `vehicle_id` | BIGINT FK → `vehicles` | No | Qué unidad queda cubierta | Una unidad de una línea vigente de esa factura (`enforce_payment_allocation_unit`), una sola vez por aplicación (`payment_allocations_application_vehicle_uq`) |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada de la aplicación | Para su política de RLS (§2.5, D-198). Junto con la aplicación y la unidad forma las llaves compuestas |
| `amount` | NUMERIC(14,2) | No | Cuánto le corresponde, mayor que cero | — |
| `settles_unit` | BOOLEAN | No | Si deja saldada la unidad. Por defecto `FALSE` | En el canal de dealers, lo que le falta a una unidad saldada es la inicial del cliente, y desde entonces no recibe más pagos (D-197) |
| `customer_initial` | NUMERIC(14,2) | Sí | La inicial del cliente, congelada al saldar: lo que le faltaba a la unidad después de esta imputación. Solo en la imputación que salda, y mayor o igual que cero; vacía en las demás (`payment_allocations_customer_initial_ck`) | Una nota posterior no la achica, y lo que la nota baja pasa a saldo (D-248). La imputación que salda la lleva, y ninguna otra |

**Reglas de negocio**

- **Si no se detalla, lo aplicado se reparte** entre las unidades no saldadas de la factura en proporción a lo que le falta a cada una, que sin detalle es su valor (D-211). Es el comportamiento por defecto y cubre el caso normal. El reparto se hace al registrar, con la misma proporción y los mismos céntimos, y se guarda como imputaciones de una aplicación repartida (`spread`), que no cuentan para los límites de 100 por aplicación y 500 por pago (D-248). Una aplicación a una factura de vehículos sin imputaciones es un fondo: su parte se reparte al leer, con la misma regla, solo entre las unidades vigentes no saldadas.
- **En compras al canal de dealers el detalle es obligatorio**, porque la diferencia entre el valor y lo pagado corresponde a la inicial de un cliente concreto. Repartirla entre todas las unidades atribuiría iniciales a clientes que no las pagaron.
- **Una factura de equipos se paga como un todo** (D-283): no tiene unidades, así que no recibe imputaciones ni reparto, tampoco en el canal de dealers, que la paga sin detalle. Lo que queda aplicado por encima de lo que se debe, cuando una nota llega después del pago, pasa a saldo por factura, como en cualquier factura (§10.4). No tiene marca: registrar o anular un pago que la incluye, y cambiar su constancia, exige el permiso en toda la empresa y en todas las marcas, como un pago con saldo.
- Si se detalla, esas unidades quedan pagadas y el resto no. Es el caso de pagar media factura para llevarse 25 de las 50 motos: se llevan motos enteras, no media moto cada una.
- Una unidad está pagada cuando lo aplicado a ella cubre su valor de vehículo. Sin detalle, lo aplicado a su factura se reparte en proporción a lo que le falta a cada unidad (D-199, D-211).
- Los céntimos que el redondeo deja de más o de menos se mueven de a uno desde la primera unidad, sin dejar ninguna bajo cero ni por encima de lo que le falta, para que la suma coincida con lo aplicado; una unidad cuya parte queda en cero no recibe imputación (D-211).
- Lo imputado a una unidad no supera lo que le falta para su valor, y una unidad saldada no recibe más imputaciones (D-197, D-211), salvo una sin saldar por lo que le falte además de su inicial congelada, que ocurre cuando se anula una nota registrada antes de saldarla; si no le falta nada, se rechaza (D-248).
- La imputación que salda guarda la inicial del cliente (`customer_initial`): lo que le faltaba a la unidad después de ella. Una nota posterior no la cambia (D-248).
- Una imputación no cambia nunca: para reasignarla se anula el pago y se registra otro (D-211). La base solo la inserta: la cuenta de la aplicación solo tiene `SELECT` e `INSERT` sobre la tabla, y el disparador `keep_payment_allocations` rechaza toda edición.

### 10.4 El saldo a favor con el proveedor

Una nota de crédito tiene dos efectos y este es el segundo: además de bajar el valor de una unidad, deja un saldo disponible con ese proveedor.

| Concepto | Cómo se obtiene |
|---|---|
| Lo que se debe de una factura | Su total, menos sus notas vigentes, menos lo que cubren los pagos vigentes —monto más retención—, más lo que sus vehículos pasaron a saldo (abajo, D-248) |
| Saldo del proveedor, por moneda | Lo que pasó a saldo en sus facturas vigentes de esa moneda (`toBalance`, abajo), menos lo consumido en sus pagos vigentes con saldo (D-190, D-195, D-248) |

**No se guarda como campo**: se calcula. Un saldo almacenado se desincroniza al primer pago que nadie registre bien.

**El saldo se mide por vehículo** (D-248). Medido sobre la factura entera, una nota sobre un vehículo ya pagado, en una factura que todavía debe por otro, bajaría lo que se debe de la factura, el exceso de ese vehículo no sería de nadie y el otro seguiría debiendo todo; la factura podría quedar pagada con un vehículo en pago parcial. Por eso se mide cada línea de vehículo de la factura, vigente o anulada porque una nota la dejó en cero:

| Concepto | Cómo se obtiene |
|---|---|
| Valor | Lo facturado menos sus notas vigentes (§9.6) |
| Cubierto | Sus imputaciones de pagos vigentes, elegidas o repartidas (§10.3), y su parte del fondo de una aplicación sin imputaciones (§10.3) |
| Inicial | La congelada al saldar (`customer_initial`, §10.3), si está saldado; si no, cero |
| Pendiente | Valor − cubierto − inicial, nunca menos de cero |
| Pasó a saldo | Cubierto + inicial − valor, nunca menos de cero |

Toda pantalla muestra la identidad **valor − cubierto − inicial + pasó a saldo = pendiente**. La «diferencia» de la API es pendiente + inicial, nunca negativa (§10.5).

Por factura, con E la suma de lo que pasó a saldo de sus vehículos:

| Concepto | Cómo se obtiene |
|---|---|
| Lo que se debe (`owed`) | Total − notas − aplicado + E, con su signo |
| Lo que pasa a saldo (`toBalance`) | El mayor entre E y aplicado + notas − total, nunca menos de cero |
| Lo que se puede pagar (`payable`) | Lo que se debe menos las iniciales de sus vehículos saldados (§10.5) |
| Saldo del proveedor, por moneda | La suma de `toBalance` de sus facturas vigentes de esa moneda, menos lo consumido en pagos vigentes con saldo |

**Ejemplos:**

| Caso | Por pagar | Pasa a saldo |
|---|---|---|
| V1 y V2 de 10 000,00 cada uno. V1 pagado con una imputación de 10 000,00. Nota de 1 000,00 sobre V1 | 10 000,00, todo de V2 | 1 000,00 |
| Lo mismo, pero pagado con «Otro monto» de 10 000,00, que guarda 5 000,00 en cada uno. Nota de 1 000,00 sobre V1 | 9 000,00: 4 000,00 de V1 y 5 000,00 de V2 | 0,00 |
| Concesionario, 50 000,00: Millennium 42 000,00 + inicial 8 000,00, saldado. Nota de 10 000,00 | Los 8 000,00 de la inicial, que Millennium no paga: lo que se puede pagar es 0,00 y la factura sigue saldada | 10 000,00 |
| Concesionario: nota de 10 000,00 antes de saldar (Millennium 32 000,00 + inicial 8 000,00). Después se anula la nota | 10 000,00, que se pueden pagar al vehículo saldado | 0,00 |

En el tercero, el vehículo vale 40 000,00, está cubierto por 42 000,00 y su inicial sigue en 8 000,00: 40 000,00 − 42 000,00 − 8 000,00 + 10 000,00 = 0,00. Si la nota achicara la inicial, de los 10 000,00 pasarían 2 000,00 a saldo y 8 000,00 se perderían. En el cuarto, al anular la nota el vehículo vuelve a valer 50 000,00: 50 000,00 − 32 000,00 − 8 000,00 + 0,00 = 10 000,00 pendientes. La inicial sigue en 8 000,00, y un pago sin saldar puede cubrir esos 10 000,00 (§10.3).

**Lo que se sostiene:**
- un pago de dinero nunca crea saldo: lo topan lo que se debe de la factura y lo que le falta a cada vehículo;
- una nota nueva nunca baja el saldo, ni lo que aportaron las notas anteriores, porque el aporte se cuenta en el orden de registro (D-249);
- el filtro previo de Por pagar en la base —facturas vigentes cuyo total supera lo que cubren sus pagos vigentes— no deja fuera ninguna factura que deba, porque E nunca supera las notas;
- las anulaciones de un pago y de una nota bloquean al proveedor.

**Una aplicación sin imputaciones** conserva su fondo: su parte sin imputar se reparte al leer, y para ella una nota posterior se reparte igual (§10.3). Lo que el fondo tiene por encima de lo que les falta a las unidades no es de ninguna: es lo aplicado de más.

**Reglas de negocio**

- El saldo solo sirve para pagar facturas **del mismo proveedor** y de la misma moneda.
- **El saldo es del proveedor, no de un área** (D-288). Suma lo que pasó a saldo en todas sus áreas, igual que lo que se le debe en total, así que solo los ve una asignación de `pagos.ver` con acceso a todas las áreas, y solo paga con él una de `pagos.registrar_pago` con todas las marcas y todas las áreas; a las demás el saldo les llega por moneda, sin montos ni fuentes. Los cálculos del proveedor siguen sumando todo; el área solo filtra lo que se devuelve. Por eso, el rastro de un saldo nombra el documento de otra área solo a quien lo lee: un uso de una nota en un pago que no se lee dice solo el monto, y una nota que no se lee, en la ficha de un pago con saldo, también.
- **Se mide por vehículo** (D-248): una nota sobre un vehículo que todavía debe no genera saldo, porque reduce lo que se debe; sobre un vehículo ya cubierto, lo que baja de su valor pasa a saldo, aunque la factura todavía deba por otros vehículos. Contarla también como saldo la descontaría dos veces (D-190).
- Un pago con saldo a favor **no mueve dinero**, pero cancela la factura igual. Las unidades siguen valiendo lo que valen: el saldo no baja el inventario, baja la caja que iba a salir.
- La nota que genera el saldo puede haber descontado una compra anterior. Son dos relaciones distintas: a qué unidad le bajó el valor, y qué factura pagó. Las dos quedan guardadas (D-249): la primera en `credit_note_items` (§9.5), la segunda en `supplier_balance_uses` (abajo).

#### `supplier_balance_uses` — De qué notas salió el saldo de cada pago

Un pago con saldo a favor consume el saldo del proveedor, que no es de una nota (D-195). Esta tabla guarda, al registrar el pago, de qué notas salió ese saldo y cuánto de cada una: en qué se usó la nota de un vehículo (D-249).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `id` | BIGINT | No | Llave interna | — |
| `public_id` | UUID | No | Identificador que viaja por la API | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, la del pago | Para su política de RLS (§2.5) y para que sus llaves no crucen empresas |
| `supplier_payment_id` | BIGINT FK → `supplier_payments` | No | El pago con saldo que lo consumió | — |
| `credit_note_id` | BIGINT FK → `credit_notes` | Sí | La nota de la que salió esta parte. Vacía es «sin nota»: el saldo que no explica ninguna nota | Dice en qué se usó cada nota, que muestran la ficha de la nota, la del pago y la del vehículo |
| `amount` | NUMERIC(14,2) | No | Cuánto salió de esa nota, mayor que cero | Lo disponible de una nota es lo que aportó al saldo menos sus usos en pagos vigentes |

**Relaciones.** Apunta a `supplier_payments` y a `credit_notes` por la pareja con `company_id`, como sus vecinas.

**Ejemplo** — el primero de arriba: la nota NC01-45 de 1 000,00 sobre V1, ya pagado, pasa 1 000,00 a saldo, y un pago con saldo de 1 000,00 salda parte de otra factura del mismo proveedor:

| pago | nota | monto |
|---|---|---|
| Saldo a favor, 1 000,00 | NC01-45 | 1 000,00 |

La ficha de la nota dice que pasaron 1 000,00 a saldo, que se usaron en ese pago y que no queda nada disponible; la del pago, de qué nota salió; y la de V1, bajo esa nota, en qué factura se usó.

**Reglas de negocio**

- **Se escribe una vez y no cambia nunca.** Al registrar el pago con saldo, con el proveedor bloqueado, se guardan sus usos: primero «sin nota» y después las notas en el orden en que se registraron, hasta cubrir lo que el pago consume. La cuenta de la aplicación solo tiene `SELECT` e `INSERT` sobre la tabla: es inmutable por sus permisos, sin función propia. Tiene Row Level Security por empresa, como sus vecinas.
- **Lo que aporta una nota** se cuenta por factura: cada línea de la nota, en el orden de registro de la nota y de la línea, aporta lo que sube lo que su factura pasa a saldo (`toBalance`). Lo que no explica ninguna nota es «sin nota». Una nota registrada después nunca cambia lo que aportaron las anteriores.
- **Lo disponible de una nota** es su aporte menos sus usos en pagos vigentes. Anular el pago con saldo libera sus usos.
- **Ningún uso queda sin respaldo.** Una nota cuyo saldo se usó no se anula hasta anular ese pago, tampoco cuando anularla cambia el aporte de otra nota ya usada (`CREDITNOTE_BALANCE_USED`, que nombra los pagos). Un pago no se anula si su anulación deja sin respaldo un uso, como el que pagó el vehículo cuyo exceso ya se usó (`SUPPLIERPAYMENT_BALANCE_USED`).
- Un pago nombra cada fuente una vez, también «sin nota» (`supplier_balance_uses_payment_note_uq`, única con `NULLS NOT DISTINCT`). Lo que ninguna fuente puede dar se guarda como «sin nota».
- No se versiona en `data_versions`: ningún documento la muestra (§2.7, D-128).

### 10.5 Indicadores que se calculan

| Indicador | Cómo sale |
|---|---|
| Diferencia | Lo pendiente más la inicial congelada, nunca menos de cero (D-248): en el canal normal, lo pendiente de pago; en una unidad saldada del canal de dealers, la inicial del cliente (D-197, D-199). Lo que el vehículo cubre por encima de su valor es lo que pasó a saldo (§10.4) |
| Dinero entregado | Lo cubierto menos la retención y menos lo pagado con saldo: es el dato de caja (D-199) |
| Por pagar | Lo que se debe de una factura vigente menos, en el canal de dealers, las iniciales de sus unidades saldadas: lo que la empresa todavía puede pagar (D-190, D-197, D-224). Se ordena por antigüedad, los días desde la fecha de la factura hasta hoy en la zona de la empresa, porque las facturas no tienen vencimiento, y se filtra por tramos: hasta 30 días, de 31 a 60, de 61 a 90 y más de 90 |
| Brecha de días | Días entre la fecha base y la entrega, su primer paso a Activo; si no se entregó, hasta hoy, ambas en la zona de la empresa. Es negativa si la unidad se entregó antes de su primer pago. La fecha base es la del primer pago vigente que cubre parte de la unidad —por su imputación, o por su parte del fondo de su factura— y, si ninguno la cubre, la de la factura (guía, columnas 24 y 43; D-199). Así, de una factura de 50 motos pagada en dos bloques de 25, cada bloque cuenta desde su propio pago |

**Qué es la diferencia por inicial.** Mide lo que Millennium no desembolsó porque el cliente pagó su inicial directamente al concesionario: la factura dice 50 000, el concesionario cobra 42 000 y la diferencia son los 8 000 que puso el cliente. Ocurre en el canal de dealers y sirve para validar contra ellos las iniciales cobradas. La inicial se congela al saldar (§10.3, D-248): una nota posterior no la achica, y el reporte la lee de la imputación que salda.

Por eso **en ese canal la diferencia debe imputarse a las unidades concretas y no repartirse**. Si un bloque de pago cubre diez autos y solo tres clientes pagaron inicial, el prorrateo le atribuye a las otras siete una inicial que nadie pagó y la validación con el concesionario deja de cuadrar. La imputación por unidad, que en el caso general es opcional, aquí es obligatoria.

Ninguno de los indicadores se guarda. La brecha **se recalcula siempre con la mejor información disponible**: si el pago se registra dos meses después, la brecha de esa unidad cambia. No es un error sino un dato que faltaba, y congelarla significaría fijar para siempre un número calculado sobre información incompleta. Si hace falta que un reporte mensual sea reproducible, lo que se conserva es el reporte, no el campo.

**Por área** (D-288). La diferencia por inicial de una unidad sale solo para quien lee el área de su factura con `stock.ver_costos`, en la marca de la unidad y en una misma asignación; si no, la unidad no aparece. La brecha de días no mira el área: dice la fecha base sin montos ni números de compra, como la ficha de la unidad. Por pagar lee sus facturas por su área y filtra por un área o por lo general.

**Los indicadores de la flota** (D-235) se calculan al leerlos, por empresa, y no se guardan.

| Indicador | Cómo sale |
|---|---|
| % de activación | Activos / (Activos + Paralizadas), en porcentaje con un decimal; vacío si no hay ninguna de las dos. Activos es la familia `productivo`; Paralizadas, la familia `recuperacion`: Mecánica, Siniestro, Custodia y Puesta a punto. Las familias `comercial` (En habilitación, Disponible, Contrato firmado) y `terminal` (Robado, Pérdida total, En traspaso —D-239— e Inactivo) no entran |
| Unidades por estado | Las unidades no anuladas en cada estado |
| Días promedio por estado | El promedio de cada estadía, y hasta ahora en las que siguen en curso |
| Tolerancia vencida y por vencer | Por el `due_at` de la fila actual de cada unidad, con una ventana de 72 horas |
| Próximas a resolución | Unidades en Custodia con tolerancia vencida o por vencer en esa ventana |
| En riesgo de pérdida | Unidades en Custodia por Incautación, Comisaría o Depósito |

**El costo por día paralizada no se calcula:** el sistema no guarda ningún costo diario de una unidad detenida.

---

## 11. Bloque 9 · Habilitación

Lo que hay que completar para que una unidad pueda entregarse: que llegue físicamente, se inmatricule, obtenga sus documentos, se le instale el equipamiento y se le asignen las llaves.

### 11.1 Campos que se agregan a `vehicles`

Son atributos de la unidad, con un solo valor cada uno, así que van en la misma tabla del bloque 6 y no en una tabla aparte.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `arrival_date` | DATE | Sí | Cuándo ingresó físicamente a la empresa. Con él, la unidad tiene ubicación (`vehicles_arrived_location_ck`) | Es el "en planta" del Excel. Se conserva como hito aunque la unidad salga después: sin ingreso no se puede instalar el GPS |
| `registration_start_date` | DATE | Sí | Cuándo empezó la inmatriculación | — |
| `title_number` | VARCHAR(50) | Sí | Número de título que entrega el concesionario, sin espacios alrededor y nunca en blanco (`vehicles_title_number_ck`) | Sirve para seguir el trámite. No es único: puede repetirse entre unidades. La placa lo exige (`vehicles_plate_title_ck`) |
| `title_date` | DATE | Sí | Fecha del título | Solo existe si hay título (`vehicles_title_date_ck`). Es la fecha de primera inscripción que se reporta |
| `plates_received_date` | DATE | Sí | Cuándo llegaron las placas físicas | Distinto de tener el número de placa asignado. Solo existe con la placa (`vehicles_plates_received_ck`) |

**Reglas de negocio**

- El ingreso se registra con `habilitacion.registrar_hitos`, en lote —de 1 a 100 unidades de una misma empresa, como las de una factura (`POST /vehicle-arrivals`)— o se corrige una por una (`PUT /vehicles/{id}/arrival`); los demás hitos, con `PUT /vehicles/{id}/milestones`. Cada cambio deja su fila en la bitácora (§13.1), y la corrección pide el `updatedAt` que leyó la persona (`422 VEHICLE_OUTDATED`).
- La placa solo se puede registrar si la unidad tiene el título y el documento de identificación vehicular cargado y vigente (`POST /vehicles/{id}/plate`; `422 VEHICLE_PLATE_TITLE_MISSING`, `VEHICLE_PLATE_IDENTIFICATION_DOCUMENT_MISSING`). En un país sin el tipo `TIVE` no se registra ninguna placa (D-188). Se registra una vez (`422 VEHICLE_PLATE_ALREADY_REGISTERED`), no la tiene otra unidad del país (`409 VEHICLE_PLATE_CONFLICT`), y después solo se corrige (§8.1).
- La fecha del título no puede existir sin título (`422 VEHICLE_TITLE_DATE_WITHOUT_TITLE`), y el título no se vacía mientras la unidad tiene placa (`422 VEHICLE_TITLE_REQUIRED_BY_PLATE`).
- Las placas físicas (`plates_received_date`) solo se registran si la unidad ya tiene su placa (guía funcional, columna 17; D-165; `422 VEHICLE_PLATES_RECEIVED_WITHOUT_PLATE`).
- Registrar el ingreso físico fija la ubicación de la unidad: una de su empresa y activa (D-165). Una unidad que ingresó no queda sin ubicación, ni al editarla en Inventario (`422 VEHICLE_ARRIVED_WITHOUT_LOCATION`, D-188).
- Ninguna fecha de la habilitación es futura en la zona de la empresa: el ingreso, los hitos, la emisión de un documento ni una instalación (D-186; `422 VEHICLE_MILESTONE_IN_FUTURE` en los hitos).
- El kilometraje actual no es una columna: es la última lectura (§8.5, D-165).
- El ingreso físico se conserva como hito histórico: volver a marcarlo como no ingresado solo sirve para corregir un error. No se borra el de una unidad con equipos instalados (`422 VEHICLE_ARRIVAL_HAS_INSTALLATIONS`), ni se corrige a un día posterior a su primera instalación (`422 VEHICLE_ARRIVAL_AFTER_INSTALLATION`).
- En Disponible, vaciar las placas físicas o el ingreso lleva la unidad a En habilitación, y en un estado que exige la habilitación y no es Disponible se rechaza (§8.2).

### 11.2 `vehicle_document_types` — Tipos de documento del vehículo

Qué documentos se piden a cada unidad, con sus reglas: cuál vence, cuál impide pasarla a Disponible, cuál es visible para el cliente y cuál se pide solo a las unidades a gas. Es por país, como los documentos tributarios (§4.7), porque cada país tiene los suyos. Se llama `vehicle_document_types` para no confundirla con `tax_id_types` ni con `purchase_order_template_document_types` (D-139).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `country_id` | BIGINT FK → `countries` | No | País cuyo documento es. No cambia: un tipo de otro país es otro tipo | `TIVE`, `SOAT` y `REV_TECNICA` son documentos de Perú; Colombia y México tienen los suyos. La unidad usa los del país de su empresa (D-139) |
| `code` | VARCHAR(30) | No | Código corto, de 1 a 30 letras mayúsculas, dígitos o guiones bajos (`vehicle_document_types_code_ck`): `TIVE`, `SOAT`, `CERT_GAS`, `REV_TECNICA`. Único dentro de su país (`vehicle_document_types_country_code_uq`) | `TIVE` queda fijo desde la semilla: lo leen las reglas de la placa, del impuesto vehicular y de la habilitación (D-74, D-139). El de otro tipo queda fijo desde su primer documento |
| `name` | VARCHAR(80) | No | Nombre del documento | — |
| `has_expiry` | BOOLEAN | No | Si vence | Decide si sus documentos llevan fecha de vencimiento —la exige si vence y la rechaza si no—, y con ella entran en la lista de vencimientos (§11.3) |
| `blocks_availability` | BOOLEAN | No | Si sin él la unidad no puede pasar a Disponible | Hoy solo el documento de identificación vehicular bloquea. Los demás no detienen la entrega: el cliente fue explícito en que pueden demorarse |
| `is_visible_to_customer` | BOOLEAN | No | Si es un documento que el cliente puede ver | El cliente pidió ver los documentos de su unidad, y no todos corresponde mostrarlos. Se guarda y se edita en el catálogo; ninguna pantalla del cliente lo lee |
| `requires_gas_conversion` | BOOLEAN | No | Si solo se exige a las unidades a gas. Por defecto `FALSE` | El certificado de gas aplica a GNV y a GLP y a ninguna otra unidad. Un booleano cubre ambos casos sin agregar una tabla. Una unidad es a gas si su modelo usa GNV o GLP (`fuel_type`, §7): ninguna fuente del cliente habla de conversiones después de la compra (D-166) |
| `is_active` | BOOLEAN | No | Si se sigue pidiendo | — |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | No lleva autor: es un catálogo general, como el resto (D-42, D-73, D-139) |

**Relaciones.** Apunta a `countries`. Le apunta `vehicle_documents`.

**Reglas de negocio**

- Un tipo de documento no se borra: se desactiva. Los documentos ya cargados lo siguen referenciando, y uno desactivado ya no se carga (`422 VEHICLEDOCUMENTTYPE_INACTIVE`).
- Solo los marcados como bloqueantes impiden que la unidad pase a Disponible. Hoy únicamente el documento de identificación vehicular.
- El código no se repite dentro de su país (`409 VEHICLEDOCUMENTTYPE_CONFLICT`); `TIVE` no se corrige (D-74), y el código de otro tipo no se corrige desde que un documento lo usa (`422 VEHICLEDOCUMENTTYPE_CODE_LOCKED`).
- Una unidad usa los tipos activos del país de su empresa: el de otro país (`422 VEHICLEDOCUMENT_TYPE_OTHER_COUNTRY`) y el del gas en una unidad que no es a gas (`422 VEHICLEDOCUMENT_TYPE_NOT_APPLICABLE`) se rechazan.
- Se leen con `catalogos.ver` (`/api/v1/vehicle-document-types`, que también se exporta), y los crean, corrigen y desactivan quienes tienen `catalogos.crear_tipos_documento`, `catalogos.editar_tipos_documento` y `catalogos.desactivar_tipos_documento` (§5.6, D-139); con la semilla, solo el superadministrador.

**La semilla** — los de Perú

| code | name | vence | bloquea | visible al cliente | solo a gas |
|---|---|---|---|---|---|
| `TIVE` | Tarjeta de identificación vehicular | No | Sí | Sí | No |
| `SOAT` | Seguro obligatorio | Sí | No | Sí | No |
| `CERT_GAS` | Certificado de conversión a gas | Sí | No | Sí | Sí |
| `REV_TECNICA` | Revisión técnica | Sí | No | Sí | No |

La factura de compra no es un documento del vehículo: la unidad llega a la suya por su línea de factura (§9.4), y el archivo lo guarda `purchase_invoices` (§9.3). Guardarla también aquí repetiría el mismo archivo en dos lugares, lo que §11.6 evita (D-139). Un auto nuevo no tiene revisión técnica y por eso ese documento no bloquea nada.

### 11.3 `vehicle_documents` — Documentos cargados

Cada archivo que se sube para una unidad.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada del vehículo: la llave `(vehicle_id, company_id)` → `vehicles (id, company_id)` no deja que sea otra | Para su política de RLS (§2.5, D-165) |
| `document_type_id` | BIGINT FK → `vehicle_document_types` | No | Qué documento es | Un tipo del país de la empresa de la unidad (D-139) |
| `file_path` | TEXT | Sí | Dónde está guardado el archivo: en `kept_files`, con la empresa de su unidad, bajo `vehicle-documents/{public_id de la unidad}/{código del tipo en minúsculas}/{sha256}` (D-189). Vacío solo en un documento de la carga inicial | El archivo no se guarda dentro de la base: se guarda aparte y aquí queda su ubicación. Meter archivos en la base la hace lenta de copiar y de restaurar |
| `file_name` | VARCHAR(255) | Sí | Nombre original del archivo, sin espacios alrededor y recortado. Si llega sin nombre, el código del tipo en minúsculas con la extensión de su contenido: `tive.pdf` | Es el que ve el usuario al descargarlo |
| `mime_type` | VARCHAR(100) | Sí | Tipo de archivo: PDF, PNG, JPEG o WebP, verificado por su contenido (`422 VEHICLEDOCUMENT_FILE_TYPE`, D-174) | Determina si se puede mostrar en pantalla o solo descargar |
| `file_size` | BIGINT | Sí | Tamaño en bytes: más de cero y a lo sumo 5 MB (`vehicle_documents_file_size_ck`; `422 VEHICLEDOCUMENT_FILE_SIZE`) | — |
| `issue_date` | DATE | Sí | Fecha de emisión del documento; no es futura (`422 VEHICLEDOCUMENT_ISSUE_DATE_IN_FUTURE`) | — |
| `expiry_date` | DATE | Sí | Fecha de vencimiento, posterior a la emisión (`vehicle_documents_expiry_ck`; `422 VEHICLEDOCUMENT_EXPIRY_NOT_AFTER_ISSUE`) | Obligatoria si el tipo vence, y no admitida si no vence. Es lo que lee la lista de vencimientos (abajo) |
| `is_current` | BOOLEAN | No | Si es la versión vigente. Por defecto `TRUE` | Un SOAT renovado no borra al anterior: el nuevo queda vigente y el viejo se conserva |
| `uploaded_by` | BIGINT FK → `users` | No | Quién lo cargó | — |
| `uploaded_at` | TIMESTAMPTZ | No | Cuándo | — |

**Relaciones.** Apunta a `vehicles`, `companies`, `vehicle_document_types` y `users`.

**Restricciones.** `vehicle_documents_file_all_or_none_ck`: el archivo, su nombre y su tipo están los tres o ninguno, y el nombre no queda en blanco. `vehicle_documents_current_uq`, único parcial sobre `(vehicle_id, document_type_id)` de los vigentes. Índices por unidad y fecha de carga, por empresa, por tipo (`vehicle_documents_document_type_idx`, que sirve a la pregunta de si un tipo ya tiene documentos) y por vencimiento de los vigentes. Row Level Security por `company_id`, con políticas para leer, insertar y actualizar; la cuenta de la aplicación inserta y solo actualiza `is_current`.

**Ejemplo** — una unidad cuyo SOAT se renovó:

| documento | archivo | emitido | vence | vigente |
|---|---|---|---|---|
| SOAT | soat_abc123_2025.pdf | 01/03/2025 | 28/02/2026 | No |
| SOAT | soat_abc123_2026.pdf | 01/03/2026 | 28/02/2027 | Sí |
| Tarjeta de identificación | tive_abc123.pdf | 20/02/2025 | — | Sí |

El SOAT anterior se conserva: permite explicar con qué documento circulaba la unidad el año pasado.

**Reglas de negocio**

- Se carga con `habilitacion.gestionar_documentos` (`POST /vehicles/{id}/documents`, en `multipart/form-data`), y se leen con `stock.ver`: los de una unidad, uno y su archivo (`GET /vehicle-documents/{id}/file`).
- **La lista de vencimientos** (`GET /vehicle-documents`, con `stock.ver`) es el aviso de renovación: los documentos vigentes con vencimiento de las unidades no anuladas de una empresa (`companyId` obligatorio), los ya vencidos (`expired=true`) o los que vencen desde hoy hasta dentro de 1 a 366 días (`expiresWithinDays`), en la zona de la empresa, con filtros por tipo y por VIN o placa. El sistema no envía avisos por correo.
- Solo la carga inicial guarda un documento sin archivo —la TIVE o el SOAT que el Excel marca sin adjuntarlo—, rotulado «Migrado, sin archivo»; el archivo se sube después como reemplazo (D-28, D-206).
- Solo puede haber **un documento vigente de cada tipo por unidad**. Al cargar uno nuevo, el anterior deja de ser vigente y se conserva.
- Un documento no se borra: se reemplaza. El historial permite explicar con qué documento se entregó la unidad.
- Si el tipo vence, la fecha de vencimiento es obligatoria (`422 VEHICLEDOCUMENT_EXPIRY_REQUIRED`); si no vence, no se admite (`422 VEHICLEDOCUMENT_EXPIRY_NOT_ALLOWED`).
- Los documentos no impiden pasar a Disponible, salvo los de los tipos que bloquean. Un auto nuevo sin revisión técnica se entrega igual.

### 11.4 `vehicle_equipments` — Equipamiento instalado

Cada instalación, con su período. Es el patrón de intervalos: varias filas en el tiempo, una sola vigente por tipo.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada del vehículo: la llave `(vehicle_id, company_id)` → `vehicles (id, company_id)` no deja que sea otra | Para su política de RLS (§2.5, D-165) |
| `equipment_type_id` | BIGINT FK → `equipment_types` | No | Qué equipo | — |
| `serial` | VARCHAR(100) | Sí | Identificador del equipo, sin espacios alrededor y nunca en blanco (`vehicle_equipments_serial_ck`) | Obligatorio para los tipos que lo exigen, como el GPS (`422 VEHICLEEQUIPMENT_SERIAL_REQUIRED`). Con un equipo del inventario, es el suyo (D-263) |
| `equipment_id` | BIGINT | Sí | El equipo del inventario que la instalación puso en la unidad (D-263) | Llave `(equipment_id, company_id, equipment_type_id)` → `fleet_equipments (id, company_id, equipment_type_id)` (`vehicle_equipments_equipment_fk`): el equipo es de la empresa de la unidad y del tipo de la instalación. Un equipo tiene a lo sumo una instalación abierta (`vehicle_equipments_equipment_open_uq`, único parcial mientras el período sigue abierto), y `vehicle_equipments_equipment_idx` lista las de un equipo. Vacío en lo de fábrica; en un tipo que no es del inventario, como la pantalla, instalado por su serial escrito (abajo); y en un GPS que todavía no tiene su equipo: el que espera su serial, como los de la carga inicial, que se enlaza al completarlo, y el instalado por su serial escrito, que enlaza el proceso del arranque (D-286). La cuenta de la aplicación lo actualiza solo para ese enlace, como completa el serial |
| `period` | DATERANGE | No | Desde cuándo hasta cuándo estuvo instalado. Abierto = sigue puesto. Nunca vacío, con su inicio incluido y su fin excluido (`vehicle_equipments_period_ck`) | Permite responder qué GPS tenía la unidad en una fecha pasada |
| `removal_reason` | VARCHAR(30) | Sí | Por qué se retiró: `falla`, `robo`, `reemplazo` o `sin_falla`, el retiro de un equipo sano (D-263). Lleno si y solo si el período está cerrado (`vehicle_equipments_removal_ck`) | Decide adónde vuelve el equipo del inventario (abajo) |
| `installed_by_employee_id` | BIGINT | Sí | Quién lo instaló: un colaborador activo de la empresa de la unidad. Llave `(installed_by_employee_id, company_id)` → `employees (id, company_id)` (`vehicle_equipments_installer_company_fk`) | — |
| `removed_by_employee_id` | BIGINT | Sí | Quién lo retiró, «Retirado por» (D-291) | Opcional, en el retiro y el reemplazo: un colaborador activo de la empresa de la unidad, como quien lo instaló. Llave `(removed_by_employee_id, company_id)` → `employees (id, company_id)` (`vehicle_equipments_remover_company_fk`), y solo una instalación cerrada lo nombra (`vehicle_equipments_remover_ck`). Vacío cuando el retiro no lo nombró, y en el retiro automático de la baja definitiva de una unidad Robada (D-289). La cuenta de la aplicación lo actualiza al cerrar el período |
| `cost` | NUMERIC(12,2) | No | Costo de la instalación: su mano de obra. Nace en 0 y no es negativo (`vehicle_equipments_cost_ck`); se registra después (DP-61) | Entra en el costo de habilitación de la unidad. El costo de compra del equipo no va aquí: queda en el equipo, el valor de su línea de factura, y nunca se suma a una unidad (§9.6, D-283) |
| `currency_id` | BIGINT FK → `currencies` | No | Moneda del costo | Ningún monto se guarda sin su moneda |
| `created_at` | TIMESTAMPTZ | No | Cuándo se registró | — |

**Relaciones.** Apunta a `vehicles`, `companies`, `equipment_types`, `employees`, `currencies` y `fleet_equipments`.

**Restricciones.** `vehicle_equipments_no_overlap_excl`, una exclusión que no deja dos períodos que se crucen para la misma unidad y el mismo tipo. Índices por unidad, por empresa, por moneda y por tipo. Row Level Security por `company_id`, con políticas para leer, insertar y actualizar. La cuenta de la aplicación inserta, y solo actualiza `serial`, `period`, `removal_reason`, `cost`, `currency_id`, `equipment_id` y `removed_by_employee_id`. Es una tabla versionada (§2.7).

**Ejemplo** — una unidad a la que se le reemplazó el GPS:

| equipo | serial | desde | hasta | motivo del retiro |
|---|---|---|---|---|
| GPS | 8641-AA12 | 15/02/2026 | 04/07/2026 | Falla |
| GPS | 8712-BC55 | 04/07/2026 | — | — |

**Reglas de negocio**

- Se instala, se reemplaza y se retira con `habilitacion.gestionar_equipos`: `POST /vehicles/{id}/equipments`, `POST /vehicle-equipments/{id}/replacement` y `POST /vehicle-equipments/{id}/removal`; el costo se escribe con `PUT /vehicle-equipments/{id}/cost` y el serial se completa con `PUT /vehicle-equipments/{id}/serial`. Se leen con `stock.ver`.
- Solo la carga inicial instala sin serial un equipo cuyo tipo lo exige, como el GPS; el serial se completa una sola vez después (D-206), y completarlo enlaza el GPS a su equipo del inventario (D-286, abajo). Esa vez la defiende solo el servicio (`VEHICLEEQUIPMENT_SERIAL_ALREADY_SET`): la cuenta de la aplicación puede actualizar la columna `serial` (D-229), y la base no mira si estaba vacía.
- Dos equipos del mismo tipo no pueden estar instalados a la vez en la misma unidad, ni siquiera con períodos que se crucen en el pasado.
- Un equipo no se instala de un tipo inactivo (`422 EQUIPMENTTYPE_INACTIVE`), ni en un tipo de vehículo al que no aplica: su requisito no tiene una fila activa para él en `vehicle_equipment_requirement_vehicle_types` (`422 VEHICLEEQUIPMENT_TYPE_NOT_APPLICABLE`).
- No se puede instalar en una unidad que no ha ingresado físicamente (`422 VEHICLEEQUIPMENT_NOT_ARRIVED`), ni con una fecha anterior a su ingreso (`422 VEHICLEEQUIPMENT_BEFORE_ARRIVAL`) o futura (`422 VEHICLEEQUIPMENT_DATE_IN_FUTURE`) (D-186). El retiro y el reemplazo son posteriores al inicio (`422 VEHICLEEQUIPMENT_END_NOT_AFTER_START`).
- **El costo lo escribe quien lo ve** (D-187, DP-61): toda instalación, y la nueva de un reemplazo, nace con costo cero en la moneda funcional de la empresa —instalar y reemplazar no lo piden—, y quien tiene además `stock.ver_costos` en la empresa y la marca de la unidad lo registra o lo corrige después, con una fila por campo que cambia en la bitácora: `cost` y `currency_id`, este con los códigos ISO de las monedas.
- Reemplazar un equipo cierra el período del anterior, con el motivo `reemplazo`, el día en que empieza el nuevo, y abre uno nuevo. No se sobrescribe ni se borra la fecha, como hace el Excel cuando se desmarca la casilla.
- **Lo que retiene el estado de la unidad** (D-184, D-260), leído después de su candado y en este orden: en un estado con `blocks_equipment_changes` —Robado— no se instala, reemplaza ni retira ningún equipo; en un estado con `requires_enablement` que no es Disponible —Contrato firmado— no se retira sin reemplazo un equipo que la unidad exige; y en un estado con `requires_security_equipment` —Contrato firmado y Activo— no se retira sin reemplazo un equipo de seguridad. En Disponible, retirar sin reemplazo un equipo que la unidad exige se registra, y la unidad pasa a En habilitación en la misma operación (§8.2). Reemplazar se permite en todos los estados salvo en el congelado, porque la unidad nunca queda sin el equipo. Corregir el costo y completar el serial no son actos físicos: ningún estado los retiene. En Inactivo no se instala ni se enlaza ningún equipo del inventario (`422 VEHICLEEQUIPMENT_UNIT_OUT_OF_FLEET`). La baja definitiva de una unidad Robada retira sola sus equipos del inventario, por robo (D-289, abajo).
- **La instalación se une al inventario** (D-263). Instalar o reemplazar elige un equipo del inventario (`equipmentId`), que se bloquea después de la unidad —en un reemplazo, en una sola sentencia con el equipo de la instalación que se cierra, por identificador ascendente— y se revisa antes de escribir nada: que la sesión lo vea (`404 EQUIPMENT_NOT_FOUND`), que sea de la empresa de la unidad (`422 VEHICLEEQUIPMENT_DEVICE_OTHER_COMPANY`) y del tipo de la instalación (`VEHICLEEQUIPMENT_DEVICE_TYPE_MISMATCH`), que el serial escrito, si viene, sea el suyo (`400`), que esté Disponible (`EQUIPMENT_NOT_AVAILABLE`) y, si su tipo es telemático, que tenga su ICCID (`EQUIPMENT_SIM_REQUIRED`): la SIM se exige para instalar, no para estar Disponible. La instalación guarda el serial del equipo y lo nombra, y `equipment` lo pasa a Instalado en esa unidad, sin ubicación, en la misma transacción y con su fila en la historia. Un equipo está en una sola unidad, y está Instalado si y solo si tiene una instalación abierta.
- **Un tipo del inventario se instala solo con su equipo** (D-263). Es un tipo telemático que el modelo de la unidad no trae de fábrica —hoy, el GPS—, leído en el tipo como lo admite el modelo, el mismo criterio con que se enlaza un GPS ya instalado (D-286). Instalarlo y reemplazarlo piden el equipo: sin él, `422 VEHICLEEQUIPMENT_DEVICE_REQUIRED`, después de revisar que el tipo esté activo y aplique y antes del serial, también para reemplazar un GPS que se instaló por su serial escrito; y con un serial escrito, `400 VALIDATION_ERROR`, aunque coincida, porque el serial es el del equipo. Lo que el modelo trae de fábrica y los demás tipos se instalan con su serial escrito o con un equipo, y sin equipo no tocan el inventario. Completar el serial queda para lo instalado sin él, como los GPS de la carga inicial, y retirar un GPS instalado por su serial no toca el inventario. La habilitación dice de cada equipo si se instala así (`requiresDevice`).
- **El motivo del retiro decide adónde vuelve el equipo**: «Falla» lo lleva a Mantenimiento; «Robo», a Baja; «Reemplazo» y «Sin falla», a Disponible. «Sin falla» (`sin_falla`) es el cuarto motivo, que una persona elige como «Falla» y «Robo»: el de todo retiro de un equipo sano. Vuelve a la ubicación de la unidad o, si la unidad no tiene, a la que nombra el retiro o el reemplazo (`locationId`, de la empresa de la unidad y activa: `422 VEHICLEEQUIPMENT_LOCATION_REQUIRED`, `404 LOCATION_NOT_FOUND`, `422 LOCATION_OTHER_COMPANY` o `LOCATION_INACTIVE`). Un equipo que volvería a Disponible sin los identificadores que su tipo exige —el serial y el IMEI de un telemático, como un GPS heredado sin IMEI; el serial de uno que lo exige— queda Por completar, y su historia dice por qué: se completa desde su ficha con «Completar datos», o lo completa su fabricante si lo hay y el equipo tiene su IMEI, y queda Disponible. Un reemplazo escribe en este orden: cierra la instalación, libera el equipo que sale, instala el nuevo y abre la instalación nueva.
- **Una unidad con equipos del inventario instalados no se anula ni pasa a Inactivo** (D-264): la anulación, todo camino a Inactivo que no sale de Robado y la nota que la devuelve la retienen, nombrando cada equipo (`422 VEHICLE_DEVICES_INSTALLED`; §8.3, §9.6). Cada uno se retira antes, «Sin falla» si está sano. Lo de fábrica y un GPS que todavía no tiene su equipo no la retienen.
- **La baja definitiva de una unidad Robada retira sola sus equipos del inventario** (D-289; §8.3). El paso de Robado a Inactivo cierra cada instalación abierta con equipo con el motivo `robo`, en el día del cambio, y `equipment` lleva el equipo a Baja en la ubicación de la unidad, como un retiro por robo, con «Retirado de la unidad {VIN} por robo, en la baja definitiva de la unidad» en su historia. Después de la unidad se bloquean sus instalaciones con equipo, en una sentencia, y después sus equipos, por identificador ascendente, el orden del retiro; una instalación que empezó ese día responde `422 VEHICLEEQUIPMENT_END_NOT_AFTER_START` y no se escribe nada. Lo de fábrica y un GPS sin su equipo quedan abiertos. Nadie figura como quien la retiró (D-291).
- **Quién lo retiró** (D-291). El retiro y el reemplazo, para la instalación que cierran, nombran opcionalmente a quien lo retiró (`removed_by_employee_id`), un colaborador activo de la empresa de la unidad, revisado como quien instaló: `404 EMPLOYEE_NOT_FOUND`, `422 VEHICLEEQUIPMENT_REMOVER_OTHER_COMPANY` o `EMPLOYEE_INACTIVE`. El retiro lo revisa después de sus fechas y antes de lo que retiene el estado; el reemplazo, después de las reglas de la instalación nueva.
- **Lo ya instalado se enlaza a su equipo** (D-286). Un proceso de `fleet` corre una vez, un minuto después del arranque (`fleet.installed-gps-linking.initial-delay`, `FLEET_INSTALLED_GPS_LINKING_INITIAL_DELAY`), en segundo plano, en una sola instancia y con el alcance `SYSTEM`: enlaza cada instalación abierta de un tipo telemático que tiene su serial y no tiene equipo, cada una en su propia transacción, y deja en el registro las que no tienen serial y las que no enlaza, con su causa. Es idempotente: un arranque posterior solo encuentra lo que sigue esperando. Completar el serial de un GPS (`PUT /vehicle-equipments/{id}/serial`) enlaza en la misma transacción, o no escribe nada. Los casos, por el equipo que tiene el serial, único en todo el sistema:

  | El serial | Resultado |
  |---|---|
  | No lo tiene ningún equipo | Se registra el equipo Instalado, y la instalación lo nombra, con el modelo «SIN MODELO REGISTRADO» de su tipo, sin ubicación ni proveedor, firmado por la sesión o, en el proceso, por `SYSTEM`, y abre su historia |
  | Lo tiene uno de la misma empresa y tipo, Disponible | Se instala en esa unidad, aunque no tenga ICCID: la SIM se exige solo al instalar desde el inventario |
  | Lo tiene uno de la misma empresa y tipo, Instalado, que ninguna instalación abierta nombra | Se enlaza; nada cambia en el equipo (D-302) |
  | Lo tiene uno de otra empresa, de otro tipo o en otro estado, o uno Instalado que nombra la instalación abierta de otra unidad | No se enlaza: el proceso lo deja en el registro, y completar el serial lo rechaza (`VEHICLEEQUIPMENT_DEVICE_OTHER_COMPANY`, `VEHICLEEQUIPMENT_DEVICE_TYPE_MISMATCH` o `EQUIPMENT_NOT_AVAILABLE`) |
  | No lo tiene ningún equipo, y el tipo no tiene el modelo «SIN MODELO REGISTRADO» —la semilla lo trae solo para el GPS— | No se enlaza (`VEHICLEEQUIPMENT_UNREGISTERED_MODEL_MISSING` al completar el serial): el equipo se registra antes en el inventario |
  | Lo tiene un equipo de una empresa que la transacción no ve | No se enlaza: el serial único rechaza el registro (`409 EQUIPMENT_SERIAL_NUMBER_CONFLICT` al completar el serial) |

  Un equipo de Baja o Anulado responde por el serial solo si ningún equipo vivo lo tiene, y entonces no se enlaza, por su estado. El enlace bloquea los equipos por `lower(btrim(serial_number))`, de Baja y Anulado también, con el índice completo `idx_fleet_equipments_serial_lookup`. El serial de una pantalla, o de otro tipo que no es telemático, se completa sin enlazar.

#### `fleet_equipments` — Inventario de equipamiento (D-254)

Cada equipo físico —un GPS, una pantalla— de una empresa, antes de instalarse, desde que se compró: Monitoreo › Equipos (`/equipment/inventory`), y la API `/api/v1/equipments`. Es del contexto `equipment` (D-278). Es una tabla de empresa, con Row Level Security (§2.5); la aplicación lee, inserta y actualiza, pero no borra.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa dueña: la de su ubicación o, si se compró, la de su factura | Para su política de RLS. `fleet_equipments_id_company_uq UNIQUE (id, company_id)` es el destino de las llaves de las líneas de factura, de la historia, de los pedidos al fabricante y del reemplazo, que así no nombran un equipo de otra empresa; `fleet_equipments_id_company_type_uq UNIQUE (id, company_id, equipment_type_id)`, el de la llave de la instalación (§11.4) |
| `location_id` | BIGINT FK → `locations` | Sí | Dónde está: cualquier ubicación de su empresa, no solo la de una sede | Solo cambia mientras está Disponible. Vacía solo mientras está por ingresar, una vez anulado o mientras está instalado, que está en su unidad (`fleet_equipments_location_ck`): un equipo comprado la recibe al ingresar |
| `supplier_id` | BIGINT | Sí | A quién se compró | Es un proveedor de la misma empresa: la llave foránea es `(supplier_id, company_id)`, como la de un pago, y el servicio responde `EQUIPMENT_SUPPLIER_OTHER_COMPANY`. Opcional en el alta a mano; en un equipo comprado, el de su factura. Enviado otra vez en una edición, el que el equipo ya tiene no cambia nada ni se revisa activo (D-292) |
| `equipment_type_id` | BIGINT FK → `equipment_types` | No | Qué equipo es | Sus banderas deciden qué identificadores exige |
| `equipment_model_id` | BIGINT FK → `equipment_models` | No | Su modelo, del mismo tipo | En un equipo comprado, el de su línea de factura. Un GPS que ya estaba instalado y que el inventario no tenía nace con el modelo «SIN MODELO REGISTRADO» de su tipo, de la marca «SIN MARCA REGISTRADA», los dos inactivos para que ninguna compra ni alta a mano los elija (D-286). Se corrige desde su ficha, dentro de su tipo, por uno activo de una marca activa; el de un equipo que nació en una línea de factura es el de su línea, y se corrige con «Anular y copiar» de su factura, que lo cambia con la línea (D-290, D-296); el de un reemplazo se corrige desde su ficha (D-294) |
| `serial_number` | VARCHAR(100) | Sí | Número de serie, nunca en blanco (`fleet_equipments_serial_ck`) | Obligatorio si el tipo lo requiere (`requires_serial` o `requires_telematics`), desde el alta a mano o desde el ingreso; un equipo por ingresar no lo tiene, ni uno Por completar escaneado con fabricante hasta que el fabricante o una persona lo completan |
| `imei` | VARCHAR(30) | Sí | IMEI del equipo | Quince dígitos (`fleet_equipments_imei_ck`); obligatorio en un tipo telemático. Uno nuevo o cambiado —en el alta y la edición a mano, el ingreso y el reemplazo— pasa su dígito verificador, el último (`ImeiCheckDigit`, D-285); uno guardado antes de la regla se conserva, así esos equipos se siguen editando |
| `iccid` / `imsi` | VARCHAR(30) | Sí | Identificadores de la SIM | El ICCID, de 19 o 20 dígitos, es obligatorio en un tipo telemático registrado a mano; en el ingreso y el reemplazo, solo si la SIM viene, porque la SIM se exige para instalar, no para estar Disponible. La SIM es un dato de su GPS toda su vida, sin registro propio: llega con él, se reemplaza con él y su línea la maneja el proveedor (D-285); por eso sus identificadores se quedan aquí |
| `product_code`, `firmware`, `dtb`, `firmware_ble`, `ble_dtb`, `description` | VARCHAR / TEXT | Sí | Datos técnicos y comentarios | Se corrigen en los estados que admiten la edición —todos menos Por ingresar, Por completar, Baja y Anulado—; el código de producto, tampoco en un equipo instalado (D-292) |
| `status` | VARCHAR(20) | No | `PENDING_ARRIVAL` (por ingresar), `PENDING_COMPLETION` (por completar), `UNDER_REVIEW` (revisar), `AVAILABLE`, `INSTALLED`, `MAINTENANCE`, `RETURNED_TO_SUPPLIER` (devuelto al proveedor), `DISCARDED` o `ANNULLED` (`fleet_equipments_status_ck`). Nace `AVAILABLE` el registrado a mano y el que reemplaza a uno fallado —`PENDING_COMPLETION`, si un fabricante completa su tipo—, y `PENDING_ARRIVAL` el comprado | Baja y Anulado son finales. Por completar y Revisar tienen su ubicación, como Disponible |
| `status_reason` | TEXT | Sí | El motivo de su último cambio de estado: por qué pasó a Mantenimiento, a Baja o al proveedor, o qué lo anuló | El motivo vigente; los de todos sus cambios quedan en `equipment_status_history` (abajo) |
| `review_reason` | VARCHAR(20) | Sí | Por qué está en Revisar: `MODEL_MISMATCH`, el fabricante informa otro modelo que el código del fabricante de su modelo; `UNKNOWN_IMEI`, el fabricante no conoce el IMEI; o `SIM_MISMATCH`, el ICCID que informa difiere del escaneado, no es un ICCID o ya lo tiene otro equipo, de cualquier empresa | Lleno si y solo si está `UNDER_REVIEW` (`fleet_equipments_review_reason_status_ck`): dice qué mirar al resolver la revisión. Salir de Revisar lo vacía |
| `replaced_equipment_id` | BIGINT | Sí | El equipo fallado, devuelto al proveedor, al que este reemplaza (D-285) | La línea de la factura no se mueve: el nuevo apunta al que reemplaza, y por esa cadena se siguen su factura y su costo. Llave `(replaced_equipment_id, company_id)` → `fleet_equipments (id, company_id)`, único —un equipo se reemplaza una sola vez— y distinto de sí mismo |
| `created_by` / `updated_by`, `created_at` / `updated_at` | — | — | Quién y cuándo lo registró y lo cambió | — |

**Reglas de negocio**

- Se registra a mano con `stock.crear_equipamiento` (`POST /equipments`), se corrige con `stock.editar_equipamiento` (`PATCH /equipments/{id}`) y cambia de estado con `stock.cambiar_estado_equipamiento` (`PATCH /equipments/{id}/status`, y `POST /equipments/{id}/return-to-supplier`); su ingreso y el reemplazo de un fallado piden `stock.ingresar_equipamiento` (`POST /equipments/{id}/arrival`, `POST /equipments/{id}/replacement`, que responde `201`) (D-283, D-285); siempre sobre toda la empresa y todas sus marcas (§5.6). Se lee con `stock.ver` (`GET /equipments`, `GET /equipments/{id}`), y solo en las empresas donde la cuenta lo tiene: un equipo de otra empresa no existe para ella (`404 EQUIPMENT_NOT_FOUND`), aunque tenga ahí otro rol (D-99). La lista deja fuera los equipos que otro reemplazó, que ya no vuelven, salvo que se filtre por algún estado (D-285). Qué puede hacer la sesión con cada equipo lo decide el backend por su estado y los permisos en su empresa, y la pantalla lo muestra sin decidirlo.
- El serial, el IMEI y el ICCID son únicos en todo el sistema, sin distinguir mayúsculas ni los espacios de los bordes, mientras el equipo no está de Baja ni Anulado (índices únicos parciales `idx_fleet_equipments_serial_unique`, `idx_fleet_equipments_imei_unique` e `idx_fleet_equipments_iccid_unique`): `409 EQUIPMENT_SERIAL_NUMBER_CONFLICT`, `…_IMEI_CONFLICT` y `…_ICCID_CONFLICT`. El del ICCID excluye solo la Baja. Son únicos en todo el sistema y no por empresa: un identificador que tiene un equipo de otra empresa se rechaza aunque la cuenta no vea ese equipo (D-263). Un devuelto al proveedor conserva los suyos, porque puede volver.
- **Un equipo comprado nace en su factura** (D-283): «Por ingresar», sin ubicación, del modelo de su línea y del proveedor de la factura, sin identificadores salvo el IMEI que traiga su línea (§9.4). **Su ingreso** lo lleva a Disponible en una ubicación de su empresa con los identificadores leídos del equipo: un tipo telemático pide el serial y el IMEI (`EQUIPMENT_ARRIVAL_IDENTIFIERS_REQUIRED`), con su dígito verificador (`EQUIPMENT_IMEI_INVALID`) y, si nació con IMEI, el mismo (`EQUIPMENT_ARRIVAL_IMEI_MISMATCH`), y el ICCID solo si la SIM viene; uno que exige serie, el serial. Ingresa solo un equipo por ingresar (`EQUIPMENT_STATUS_TRANSITION_INVALID`).
- **Los caminos de estado:**
  - a mano, con `stock.cambiar_estado_equipamiento`: Disponible → Mantenimiento o Baja; Mantenimiento → Disponible o Baja; y Devuelto al proveedor → Disponible, el mismo equipo que vuelve reparado, salvo que otro ya lo haya reemplazado (`EQUIPMENT_REPLACED`). Un equipo al que le faltan los identificadores que su tipo exige no vuelve a Disponible: queda Por completar, y si un fabricante completa su tipo y tiene su IMEI, se abre su pedido (abajo);
  - la devolución al proveedor, con el mismo permiso y su motivo obligatorio: desde Disponible o Mantenimiento, y desde Revisar al resolver la revisión, con `stock.editar_equipamiento` (abajo);
  - el ingreso: Por ingresar → Disponible; con un fabricante que completa su tipo, el escaneo: Por ingresar → Por completar (abajo);
  - el completado: Por completar → Disponible, por el fabricante o a mano; Por completar → Revisar, por el fabricante; Revisar → Disponible, a mano o al confirmar la revisión; y Revisar → Por completar, al volver a preguntarle al fabricante un IMEI que no conocía;
  - la anulación de su factura, o la nota «anulación de la factura»: Por ingresar → Anulado; los demás quedan como están (§9.3);
  - la nota «anulación de equipo»: de Por ingresar, Por completar, Revisar, Disponible, Mantenimiento o Devuelto al proveedor a Anulado, y cancela su pedido abierto al fabricante; nunca uno instalado, que se retira antes (§9.5).
  - la instalación de `fleet`: Disponible → Instalado, en una unidad de su empresa, que nombra la instalación abierta y no el equipo (§11.4, D-263, D-302);
  - el retiro o el reemplazo de esa instalación: Instalado → Mantenimiento, Baja o Disponible, según su motivo —Por completar en lugar de Disponible, si le faltan los identificadores que exige su tipo—, en una ubicación de su empresa;
  - el enlace de lo ya instalado: nace Instalado, o pasa de Disponible a Instalado (D-286).

  Un equipo Instalado no cambia de estado a mano (`422 EQUIPMENT_INSTALLED`) y su ficha no ofrece «Cambiar estado»: sale de Instalado solo por su retiro. Su ficha le ofrece «Editar», y se sigue corrigiendo con límites (D-292): su descripción, su firmware, su SIM y su modelo (D-290) se editan; su ubicación, que no tiene mientras está en su unidad, su proveedor y su código de producto, datos de su compra, y su serial y su IMEI, su identidad, no cambian (`422 EQUIPMENT_INSTALLED_FIELD_LOCKED`, que nombra el campo). Un campo enviado como el equipo lo tiene no cuenta como cambio. En todo estado, la edición revisa solo los identificadores que cambia: uno que el equipo ya no tenía, como el IMEI y el ICCID de un GPS enlazado (D-286), no la frena, y dejar vacío uno que su tipo exige se rechaza (D-292).

  Baja y Anulado son finales: no se corrigen (`EQUIPMENT_DISCARDED_IMMUTABLE`, `EQUIPMENT_ANNULLED_IMMUTABLE`). El serial, el IMEI, la ubicación y el proveedor solo cambian mientras está Disponible (`EQUIPMENT_IDENTIFIERS_NOT_MODIFIABLE`). Uno Por ingresar, que recibe sus datos al ingresar, o Por completar, que se completa (abajo), no se edita (`EQUIPMENT_NOT_EDITABLE`); uno en Revisar se edita, sin su serial, su IMEI, su ubicación ni su proveedor.
- **El reemplazo de un fallado** (D-285). El proveedor a veces reemplaza un equipo devuelto por otro, con otro IMEI y sin factura nueva: se registra un equipo nuevo, Disponible en una ubicación de su empresa con los identificadores leídos —el serial y el IMEI con su dígito verificador en un tipo telemático, el ICCID si la SIM viene; con un fabricante que completa su tipo, Por completar con su IMEI (abajo)—, de la empresa, el proveedor, el tipo y el modelo del reemplazado, que apunta a él y abre su historia con «Reemplaza al equipo» y el serial del reemplazado —su IMEI si no tiene serial, o su identificador público si tampoco—. El reemplazado queda devuelto: no vuelve reparado ni se reemplaza otra vez (`EQUIPMENT_REPLACED`), así su línea nunca tiene dos equipos vivos. Solo se reemplaza un devuelto al proveedor.
- **El modelo se corrige desde la ficha** (D-290), con `stock.editar_equipamiento`, en los estados de la edición —todos menos Por ingresar, Por completar, Baja y Anulado, también Instalado—: `PATCH /equipments/{id}` con `equipmentModelId`. Se revisa en este orden: que el modelo exista (`404 EQUIPMENTMODEL_NOT_FOUND`), que sea del tipo del equipo (`422 EQUIPMENT_MODEL_TYPE_MISMATCH`), que esté activo (`EQUIPMENT_MODEL_INACTIVE`, así que nadie elige «SIN MODELO REGISTRADO») y lo esté su marca (`EQUIPMENTBRAND_INACTIVE`), y que el equipo no haya nacido en una línea de factura —su historia se abre en Por ingresar—, cuyo modelo es el de la factura (`422 EQUIPMENT_MODEL_FROM_INVOICE`): ese se corrige con «Anular y copiar» de su factura, que cambia el modelo de la línea y el suyo (D-296, §9.4). El que reemplazó a uno comprado no nació en la línea y lo corrige como cualquiera (D-294). El modelo que el equipo ya tiene no cambia nada, y como la edición revisa solo los identificadores que cambia (D-292), un GPS enlazado sin IMEI ni ICCID toma su modelo, solo o con otros campos. La corrección no cambia el estado ni deja fila en la historia: queda en `updated_by` y `updated_at`. La ficha la ofrece con `correctModel`.
- **El completado de un equipo** (D-285). Un GPS se ingresa escaneando su QR, que trae solo su IMEI. Quién completa lo demás —su serial, su firmware y su SIM— lo dice el proveedor del registro del fabricante, `EQUIPMENT_DEVICE_REGISTRY_PROVIDER`, que se lee con `GET /equipments/arrival-settings` (`stock.ingresar_equipamiento`):
  - **sin fabricante** —`manual`, por omisión— nadie lo consulta: la configuración responde `completesWithManufacturer: false`, y el escaneo (`POST /equipments/{id}/arrival-scan`, `stock.ingresar_equipamiento`) toma también el serial —y el ICCID, si la SIM viene— y deja el equipo Disponible, como el ingreso a mano;
  - **con un fabricante**, el escaneo de un tipo telemático lo deja Por completar en su ubicación, con su IMEI —con su dígito verificador y único— y su ICCID si viene, ignora el serial y abre su pedido al fabricante en la misma transacción (`equipment_completion_requests`, abajo); el reemplazo de un fallado hace lo mismo con el equipo nuevo. Un tipo que no es telemático ingresa como sin fabricante;
  - **el fabricante lo completa** en segundo plano: si lo que informa cuadra, queda Disponible, con su serial y su firmware, y con el ICCID y el IMSI de su SIM si no tenía ICCID; si no, queda en Revisar con su causa (`review_reason`): `MODEL_MISMATCH` si informa otro modelo que el código del fabricante de su modelo (§7.5), `SIM_MISMATCH` si su ICCID difiere del escaneado, no es un ICCID o lo tiene otro equipo, y `UNKNOWN_IMEI` si no conoce el IMEI. Si difieren el modelo y la SIM, la causa es `MODEL_MISMATCH`, y la historia nombra las dos. Una respuesta sin serial, o con uno que ya tiene otro equipo, deja el pedido fallido y el equipo Por completar;
  - **a mano**, con `stock.editar_equipamiento` (`POST /equipments/{id}/completion`): uno Por completar o en Revisar queda Disponible con lo que tiene y lo que se escribe —un campo que no viaja conserva el suyo, y uno vacío lo borra—, con su serial y su IMEI si es telemático (`EQUIPMENT_ARRIVAL_IDENTIFIERS_REQUIRED`) o su serial si su tipo lo exige (`EQUIPMENT_SERIAL_REQUIRED`), revisando solo los identificadores que cambian (D-292). Cancela su pedido abierto, así una respuesta que llega después se descarta. Así se completa también un GPS heredado que volvió de su unidad sin su IMEI;
  - **la revisión** se resuelve con el mismo permiso (`POST /equipments/{id}/review-resolution`): confirmar lo deja Disponible como está —`422 EQUIPMENT_IDENTIFIERS_MISSING` si le falta lo que exige su tipo—, y devolverlo al proveedor pide su motivo (`EQUIPMENT_RETURN_REASON_REQUIRED`). No corrige el modelo: el de un equipo de una factura lo corrige «Anular y copiar» con su línea (D-296), y el de otro, su ficha (D-290, D-294);
  - **reintentar** con el fabricante (`POST /equipments/{id}/completion-retry`, el mismo permiso) abre otro pedido para uno Por completar sin pedido abierto, o para uno en Revisar por `UNKNOWN_IMEI`, que vuelve a Por completar: con un pedido abierto responde `EQUIPMENT_COMPLETION_IN_PROGRESS`, y sin un fabricante que complete su tipo, o sin IMEI, `EQUIPMENT_MANUFACTURER_UNAVAILABLE`.

  Ninguno de los dos estados se elige en «Cambiar estado». Lo que escribe el fabricante lo firma la cuenta `SYSTEM` (D-42), en el equipo y en su historia. La lista filtra por los dos estados.
- **Todo cambio de estado deja su fila en `equipment_status_history`**, en la misma transacción (abajo).
- **El aviso de antigüedad** (D-283). Un equipo por ingresar dice cuántos días de calendario lleva esperando desde que su factura lo creó, contados en la zona del país de su empresa —el equipo no tiene sede; `America/Lima` si no se puede leer—, así uno creado ayer a las 23:30 lleva un día (`daysPendingArrival`, nulo en cualquier otro estado) y si ya pasó del umbral (`pendingArrivalOverdue`): `equipment.pending-arrival-warning-days`, la variable `EQUIPMENT_PENDING_ARRIVAL_WARNING_DAYS`, 30 por omisión. Se calcula en cada lectura y no se guarda; la lista no filtra por él.
- **El dígito verificador del IMEI** (D-285) lo pasa todo IMEI nuevo o cambiado: en el alta y la edición a mano, el ingreso y el reemplazo (`EQUIPMENT_IMEI_INVALID`). Uno guardado antes de la regla se conserva aunque no lo pase, así esos equipos se siguen editando.
- Registrar un equipo no instala nada: no fija el código de su tipo, que se fija con su primera instalación (§7.5, D-282).
- Sus rechazos propios responden 422 (`EQUIPMENT_TELEMATICS_REQUIRED`, `EQUIPMENT_SERIAL_REQUIRED`, `EQUIPMENT_IMEI_INVALID`, `EQUIPMENT_ICCID_INVALID`, …), y no hay `DELETE`: un equipo sale del inventario por Baja o por Anulado.
- **Lo instala solo `fleet`** (D-263): «Instalar equipo» y «Reemplazar» de la habilitación eligen un equipo Disponible de la empresa de la unidad y del tipo —con su ICCID, si es telemático—, que `fleet` bloquea y `equipment` pasa a Instalado por su fachada, en la transacción de la instalación; el retiro lo devuelve al estado de su motivo (§11.4). En qué unidades estuvo lo dice `GET /equipments/{id}/installations` (abajo, D-286).

#### `equipment_status_history` — Historia de estados del equipo (D-283)

Cada cambio de estado de un equipo, con quién lo hizo, cuándo y por qué: un hecho nuevo es una fila nueva, así el motivo de un mantenimiento o de una devolución no se pierde con el cambio siguiente. Es del contexto `equipment`, como `vehicle_status_history` (§8.4): de empresa, con Row Level Security y políticas para leer e insertar; de solo inserción —la cuenta de la aplicación tiene `SELECT` e `INSERT`, nunca `UPDATE`, y `scripts/database/hand-over-database.sql` se lo quita donde se entrega la base—; no se exporta ni se versiona.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa del equipo | Junto con `equipment_id` apunta a `fleet_equipments (id, company_id)`: la fila es de la empresa de su equipo, que no cambia |
| `equipment_id` | BIGINT | No | El equipo | Índice `(equipment_id, changed_at)` |
| `from_status` | VARCHAR(20) | Sí | El estado que deja. Vacío en la fila de apertura | — |
| `to_status` | VARCHAR(20) | No | El estado al que llega | Nunca el mismo que deja (`equipment_status_history_change_ck`) |
| `reason` | TEXT | Sí | Por qué, cuando el camino lo dice | Nunca en blanco. La escribe quien cambia el estado o el camino: el motivo de una devolución, de un mantenimiento o de una baja; «Anulación de la factura» y su número; «Nota de crédito» con su número y su motivo; «Reemplaza al equipo» y su serial; «Instalado en la unidad», «Retirado de la unidad … por …» —«…, en la baja definitiva de la unidad» si la retiró la baja de una unidad Robada (D-289)—, «Enlazado a su instalación en la unidad», con su VIN (D-263, D-286), o «Le faltan los identificadores que su tipo exige para estar Disponible» de uno que vuelve así de su unidad, de Mantenimiento o del proveedor; y, del completado, «Completado con los datos del fabricante», «El fabricante informa el modelo … y el equipo es del modelo …», «El fabricante informa la SIM …» o «El fabricante no conoce el IMEI …» |
| `changed_by` | BIGINT FK → `users` | No | Quién lo hizo | La cuenta de la sesión; la de `SYSTEM` firma lo que escribe un proceso sin sesión, como el enlace de lo ya instalado (D-42, D-286) y el completado del fabricante |
| `changed_at` | TIMESTAMPTZ | No | Cuándo | — |

**La apertura.** La primera fila de un equipo no tiene estado de origen: el alta a mano abre la historia en Disponible, la factura en Por ingresar, el reemplazo de un fallado en Disponible —o en Por completar, con un fabricante que completa su tipo— con su motivo, y el enlace de un GPS ya instalado en Instalado, con «Enlazado a su instalación en la unidad {VIN}».

**Reglas de negocio**

- Todo camino que cambia el estado de un equipo escribe su fila en la misma transacción: el agregado acumula sus cambios y quien lo guarda los inserta. Cuando cambian muchos a la vez —los equipos de una factura de 500 líneas, su anulación o una nota sobre ellos—, los estados y sus filas se escriben con una sola sentencia cada uno, sea cual sea su número.
- `fleet_equipments.status_reason` es el motivo vigente; la historia guarda todos.
- Se lee con `stock.ver` donde está el equipo (`GET /equipments/{id}/status-history`), de la fila más nueva a la más vieja, con el nombre de quien hizo cada cambio, que `equipment` lee de `iam` en una sola lectura; un equipo que la cuenta no ve no tiene historia para ella (`404 EQUIPMENT_NOT_FOUND`).
- **El historial del equipo en sus unidades** (D-286) lo sirve `fleet`, dueño de las instalaciones: `GET /equipments/{id}/installations`, con `stock.ver`, después de que `equipment` dice que la sesión ve el equipo (`404 EQUIPMENT_NOT_FOUND` si no), responde cada instalación con su unidad —VIN y placa—, su tipo, su serial, su inicio, su fin, el motivo del retiro, quién la instaló y quién la retiró, si el retiro o el reemplazo lo nombró (D-291), la abierta primero y después de la más nueva a la más vieja. De una instalación cerrada sin «Retirado por», la cuenta que sacó el equipo de Instalado la dice esta historia. Junto a la historia de estados, es el historial del equipo.

#### `equipment_completion_requests` — Los pedidos al fabricante

Cada pedido al fabricante de completar un equipo por su IMEI (D-285). Es del contexto `equipment`, con el patrón de la bandeja de salida de los correos (`notifications`, §2.7): la escritura que deja el equipo Por completar abre el pedido en su transacción, y un proceso programado le pregunta al fabricante después, fuera de toda transacción y con reintentos. Es una tabla de empresa, con Row Level Security y políticas para leer, insertar y actualizar; no se borra, no se exporta ni se versiona. Con el proveedor `manual` no se abre ninguno.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa del equipo | Junto con `equipment_id` apunta a `fleet_equipments (id, company_id)`; `UNIQUE (id, company_id)` es el destino de la llave de sus intentos |
| `equipment_id` | BIGINT | No | El equipo que se completa | Un solo pedido abierto por equipo (abajo) |
| `imei` | VARCHAR(30) | No | El IMEI por el que se pregunta, de quince dígitos | Es lo único que trae el QR |
| `status` | VARCHAR(20) | No | `PENDING`, espera su momento; `IN_PROGRESS`, una corrida lo reclamó y está preguntando; `COMPLETED`, el fabricante respondió y la respuesta se aplicó; `FAILED`, no respondió después del último intento, rechazó el pedido o respondió algo que el equipo no admite; `CANCELLED`, una persona se adelantó, una nota anuló el equipo o el equipo ya no estaba Por completar cuando llegó la respuesta. Nace `PENDING` | Abiertos son `PENDING` e `IN_PROGRESS`. Uno fallido deja el equipo Por completar, para completarlo a mano o volver a preguntar |
| `attempts` | SMALLINT | No | Cuántas llamadas lleva. Sube cuando una corrida lo reclama, antes de llamar | Con el tope, `EQUIPMENT_DEVICE_COMPLETION_MAX_ATTEMPTS` (8), dice cuándo falla |
| `next_attempt_at` | TIMESTAMPTZ | Sí | Cuándo toca el próximo intento. Lleno si y solo si está abierto. Al reclamarlo pasa a dos minutos después: si la instancia se detiene mientras pregunta, otra lo toma cuando vence ese plazo | Hace de reserva, sin otra columna, como en `notifications` |
| `last_error_code` | VARCHAR(60) | Sí | Por qué falló la última llamada —`HTTP_503`, `TIMEOUT`, `NETWORK_ERROR`, `INVALID_ANSWER`…—, por qué no se pudo aplicar la respuesta —`SERIAL_MISSING`, sin serial, o `SERIAL_TAKEN`, con un serial que ya tiene otro equipo— o `NO_ANSWER_RECORDED`, un pedido reclamado en su último intento cuya respuesta nunca se registró | Un código de una lista corta, nunca un valor de la respuesta |
| `reported_model_code` | VARCHAR(60) | Sí | El código de modelo que informó el fabricante, cuando no es el del modelo del equipo | «Revisar» muestra la diferencia (`MODEL_MISMATCH`) |
| `reported_iccid` | VARCHAR(30) | Sí | El ICCID que informó el fabricante, cuando difiere del escaneado, no es un ICCID o lo tiene otro equipo | «Revisar» muestra la diferencia (`SIM_MISMATCH`) |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Cuándo se abrió y cuándo cambió | Sin autor: lo abre la escritura de una persona, que firma el equipo, y lo cierra el proceso, que firma con la cuenta `SYSTEM`, o una persona |

**Restricciones.** `public_id` único (§2.2). `equipment_completion_requests_imei_ck`: quince dígitos. `…_status_ck`: los cinco estados. `…_attempts_ck`: no negativo. `…_next_attempt_ck`: `next_attempt_at` lleno si y solo si está abierto. Un pedido abierto por equipo (`equipment_completion_requests_open_uq`, índice único parcial sobre `PENDING` e `IN_PROGRESS`); un índice `(status, next_attempt_at)`, para reclamar los debidos, y otro `(equipment_id, id)`, para leer el último de un equipo.

**Reglas de negocio**

- **Lo abren** el escaneo con fabricante, el reemplazo de un fallado escaneado con fabricante, el retiro de una unidad o la vuelta a Disponible a mano que dejan el equipo Por completar con su IMEI, y reintentar con el fabricante; solo si un proveedor completa equipos, para un tipo telemático y con IMEI. **Lo cancelan** completar el equipo a mano, resolver su revisión, la nota «anulación de equipo» que lo anula y el proceso, cuando el equipo ya no está Por completar. El equipo se bloquea antes que su pedido, siempre en ese orden.
- **El proceso** (`equipment.device-completion`, en una sola instancia, cada `EQUIPMENT_DEVICE_COMPLETION_INTERVAL` —30 segundos por omisión— y con el alcance `SYSTEM`): en una transacción corta reclama hasta `EQUIPMENT_DEVICE_COMPLETION_BATCH_SIZE` (20) pedidos debidos con `FOR UPDATE SKIP LOCKED`, cuenta el intento y corre `next_attempt_at`; fuera de toda transacción le pregunta al fabricante por sus IMEI en una sola llamada; y en otra transacción corta por pedido anota el intento y aplica la respuesta al equipo, firmada por la cuenta `SYSTEM` (D-42). Trabaja a lo sumo diez lotes por corrida, y termina antes si un lote viene incompleto o si la llamada falló para todo el lote. Si el equipo ya no está Por completar, o el pedido se canceló, la respuesta se descarta. Si al aplicarla el serial o el ICCID ya los tomó otro equipo, la transacción se descarta y el pedido se reclama otra vez cuando vence su reserva.
- **Los reintentos.** Un tiempo agotado, un error de red, un 408, un 429, un 5xx, un 401 o un 403 —un token que se corrige en el entorno— o un estado que HTTP no tiene esperan 1 minuto, el doble con cada intento hasta 1 hora; agotados los 8 intentos —unas 2 horas— el pedido falla. Otro estado lo rechaza (`REFUSED`) y lo hace fallar enseguida. Un pedido fallido deja el equipo Por completar.
- **El fabricante se consulta por un puerto** (`DeviceRegistry`), que implementa un proveedor por paquete: `manual`, que no llama a nadie, y `teltonika`, que consulta FOTA WEB (`GET {base-url}/devices?imei=…&per_page=100`). Con `teltonika`, la aplicación no arranca sin una dirección `https://` (`EQUIPMENT_DEVICE_REGISTRY_BASE_URL`), el token (`EQUIPMENT_DEVICE_REGISTRY_TOKEN`) y el `User-Agent` (`EQUIPMENT_DEVICE_REGISTRY_USER_AGENT`, por omisión `MillenniumMobility-ERP/1.0 (Millennium Mobility)`); espera 5 segundos para conectar y 10 para leer. Con otro proveedor no arranca.

#### `equipment_completion_attempts` — Las llamadas al fabricante

Cada llamada al fabricante por un pedido, con lo que respondió: explica por qué un pedido falló. Es de empresa, con Row Level Security y políticas para leer e insertar.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | La empresa del pedido | Junto con `request_id` apunta a `equipment_completion_requests (id, company_id)` |
| `request_id` | BIGINT | No | El pedido | Índice por `request_id` |
| `attempted_at` | TIMESTAMPTZ | No | Cuándo se llamó | Índice: el vigilante cuenta los fallos de la última hora |
| `provider` | VARCHAR(30) | No | A quién se llamó: el nombre del proveedor, en minúsculas | — |
| `outcome` | VARCHAR(20) | No | `COMPLETED`, respondió los datos del equipo; `NOT_FOUND`, no conoce el IMEI; `RETRYABLE`, falló de un modo que otro intento puede pasar; `REFUSED`, rechazó la llamada | Los dos últimos son los fallos que cuenta el vigilante |
| `http_status` | SMALLINT | Sí | El estado HTTP que respondió, si hubo uno | — |
| `error_code` | VARCHAR(60) | Sí | El código del fallo; obligatorio en `RETRYABLE` y `REFUSED` | Un código de una lista corta, nunca un valor de la respuesta |
| `duration_ms` | INTEGER | No | Cuánto tardó la llamada | — |

**Restricciones.** `public_id` único. `…_provider_ck`: minúsculas, números y guiones. `…_outcome_ck`: los cuatro resultados. `…_error_code_ck`: un fallo dice por qué. `…_http_status_ck`: entre 100 y 599. `…_duration_ck`: no negativo.

**Reglas de negocio**

- **Solo se inserta.** La cuenta de la aplicación tiene `SELECT` e `INSERT`, nunca `UPDATE` ni `DELETE`, y `scripts/database/hand-over-database.sql` se lo quita también donde se entrega la base.
- **El vigilante y la métrica.** Un proceso (`equipment.device-completion-watch`, en una sola instancia, cada `EQUIPMENT_DEVICE_COMPLETION_ALERT_CHECK_INTERVAL`, 15 minutos por omisión) cuenta las llamadas fallidas de la última hora —una llamada por momento, aunque cubra varios pedidos— y, desde `EQUIPMENT_DEVICE_COMPLETION_ALERT_FAILURES_PER_HOUR` (3), escribe una sola línea `ERROR` con los conteos por código y el más reciente, nunca un IMEI ni un equipo; no toca `/actuator/health`, como el de los correos. Cada respuesta suma en el contador de Micrometer `equipment.device_registry.lookups`, con `provider`, `outcome` y `error_code` (`none` si no falló).
- **Ninguna de las dos se versiona** en `data_versions` ni se exporta: ningún documento las muestra.

#### `vehicle_equipment_requirements` — El requisito de cada tipo de equipo (D-260)

Lo que `fleet` dice de cada tipo de equipo: a qué tipos de vehículo aplica y, en cada uno, si sin él la unidad no pasa a Disponible —la fila 3 de §11.9— y si es un equipo de seguridad, el que una unidad con un cliente no pierde. Es la otra mitad de los requisitos: la primera son los tipos de documento que bloquean (§11.2). Esta tabla guarda el requisito, a lo sumo uno por tipo de equipo; sus tipos de vehículo, con sus marcas, están en `vehicle_equipment_requirement_vehicle_types` (abajo). Se mantiene en Catálogos › Requisitos de equipos (`/api/v1/vehicle-equipment-requirements`). Es un catálogo general, igual que `vehicle_document_types`: sin `company_id`, sin Row Level Security y con fechas sin autor (D-42, D-73); como `equipment_types`, no es por país.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `equipment_type_id` | BIGINT FK → `equipment_types` UNIQUE | No | El tipo de equipo, activo o no | Un requisito por tipo a lo sumo. El tipo de un requisito no cambia: el requisito se corrige |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y última modificación | Todo cambio de sus tipos de vehículo mueve `updated_at`, aunque solo cambie una fila de `vehicle_equipment_requirement_vehicle_types`. Es lo que la configuración siguiente lleva de vuelta: un requisito que cambió desde que se leyó no se pisa (`422 VEHICLEEQUIPMENTREQUIREMENT_OUTDATED`) |

**Restricciones.** `vehicle_equipment_requirements_public_id_uq`; `vehicle_equipment_requirements_equipment_type_uq`, un requisito por tipo; y la llave foránea a `equipment_types`.

#### `vehicle_equipment_requirement_vehicle_types` — A qué tipos de vehículo aplica cada equipo (D-260)

Cada tipo de vehículo al que aplica un tipo de equipo, con sus dos marcas. Una fila activa dice que el equipo aplica a ese tipo de vehículo —se instala en sus unidades— con esas marcas; sin fila, o con la fila inactiva, no aplica. Es parte del mismo catálogo general: sin `company_id`, sin Row Level Security y sin autor; une un requisito con un tipo de vehículo, así que no lleva `id` ni `public_id` (§2.2).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `requirement_id` | BIGINT FK → `vehicle_equipment_requirements` | No | El requisito del tipo de equipo. Parte de la llave | — |
| `vehicle_type_id` | BIGINT FK → `vehicle_types` | No | El tipo de vehículo, activo o no. Parte de la llave | La pantalla solo tiene sentido en autos; en motos y trimotos no corresponde. Como tabla se puede validar y consultar, cosa que una lista escrita dentro de una columna no permite |
| `blocks_availability` | BOOLEAN | No | Si sin este equipo una unidad de ese tipo de vehículo no pasa a Disponible | Se exige a la unidad, salvo que su modelo lo traiga de fábrica (§7.5, §11.9). Escrito así, cambiar la política es marcar una casilla y no modificar el programa |
| `secures_unit` | BOOLEAN | No | Si es un equipo de seguridad en ese tipo de vehículo | Lo que permite vigilar la unidad, cortarle el motor y recuperarla. Entrar a mano a un estado con `requires_security_equipment` lo exige instalado (§8.2) |
| `is_active` | BOOLEAN | No | Si el equipo sigue aplicando a ese tipo de vehículo. Por defecto `TRUE` | Quitar un tipo de vehículo desactiva su fila en vez de borrarla, porque nada se borra (§2.5); volver a ponerlo reactiva la misma, con las marcas que trae |

**Restricciones.** La llave primaria `vehicle_equipment_requirement_vehicle_types_pk`, `(requirement_id, vehicle_type_id)`: un tipo de vehículo una vez por requisito; las llaves foráneas a `vehicle_equipment_requirements` y a `vehicle_types`; y el índice `idx_vehicle_equipment_requirement_vehicle_types_vehicle_type`, por `vehicle_type_id` entre las filas activas, con el que se lee lo que exige un modelo por su tipo de vehículo.

**La semilla.** El requisito de cada tipo de la semilla del catálogo de equipos, con sus tipos de vehículo:

| tipo de equipo | tipos de vehículo | se exige para Disponible | de seguridad |
|---|---|---|---|
| GPS | `AUTO`, `MOTO`, `TRIMOTO` | Sí | Sí |
| Pantalla | `AUTO` | Sí, salvo en el modelo que la trae de fábrica | No |

**Reglas de negocio de las dos tablas**

- **Un tipo de equipo sin requisito, o sin una fila activa para un tipo de vehículo, no aplica a ese tipo de vehículo**: no se instala en sus unidades, no se exige ni es de seguridad. El catálogo de equipos nunca escribe aquí: un tipo nuevo no aplica a ninguno hasta que el superadministrador lo configura. Un tipo de equipo inactivo no aplica a ninguna unidad, aunque conserve sus filas.
- La leen los siete roles, con `catalogos.ver` (`GET /api/v1/vehicle-equipment-requirements`), y la configura quien tiene `catalogos.editar_tipos_documento` —con la semilla, solo el superadministrador—, el mismo permiso que marca los tipos de documento que bloquean (§5.6), con `PUT /api/v1/vehicle-equipment-requirements/{equipmentTypeId}`, que recibe la lista entera de los tipos de vehículo donde aplica, cada uno con sus dos marcas; puede venir vacía, y entonces el equipo no aplica en ninguna parte. Configurar un tipo sin requisito lo crea. Un tipo de equipo que no existe responde `404 EQUIPMENTTYPE_NOT_FOUND`; un tipo de vehículo que no existe, `404 VEHICLETYPE_NOT_FOUND`; uno repetido en la lista, `400 VALIDATION_ERROR`.
- **Un tipo de vehículo inactivo no empieza a recibir un equipo** (`422 VEHICLETYPE_INACTIVE`); el que ya lo recibe lo conserva y se le puede quitar. Un tipo de vehículo que `vehiclecatalog` desactiva sigue en los requisitos que ya lo incluyen: sus unidades ya registradas pueden seguir necesitando el equipo —por ejemplo, un reemplazo de GPS— aunque ya no se registren nuevas (§7.1). Lo valida la aplicación; la base no lo protege.
- La cuenta de la aplicación lee, inserta y actualiza las dos, y nunca borra: un requisito se corrige, y un tipo de vehículo que sale se desactiva.
- Dos configuraciones del mismo tipo no se pisan: el requisito se bloquea por su tipo (`FOR NO KEY UPDATE`) antes de decidir, y cada configuración lleva el `updatedAt` que se leyó, nulo si el tipo no tenía requisito. Dos primeras configuraciones a la vez no tienen fila que bloquear: la unicidad detiene la segunda, que responde lo mismo.
- **Configurar un equipo no mueve las unidades** que ya están en Disponible: la puerta se aplica al entrar.
- Las dos son tablas versionadas (§2.7): la exportación de la habilitación muestra lo que se exige, y el informe de stock, si la pantalla aplica al tipo de vehículo de la unidad.

### 11.5 `vehicle_keys` — Llaves

Se registran todas: la que se entrega con la unidad y el duplicado que queda en la empresa.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada del vehículo: la llave `(vehicle_id, company_id)` → `vehicles (id, company_id)` no deja que sea otra | Repetido a propósito: la etiqueta no se repite dentro de la empresa, y sin esta columna esa regla exigiría recorrer la relación con el vehículo en cada alta |
| `key_type` | VARCHAR(20) | No | `entregada`, `duplicado` u `otra` (`vehicle_keys_key_type_ck`) | — |
| `tag_code` | VARCHAR(30) | No | Etiqueta que asigna la empresa, en mayúsculas y sin espacios alrededor (`vehicle_keys_tag_code_ck`). Única por empresa (`vehicle_keys_company_tag_uq`) | Es la que permite responder "¿cuál es la llave de tal carro?", que es para lo que se pidió |
| `serial` | VARCHAR(50) | Sí | Serial que trae la llave de fábrica, nunca en blanco | Puede repetirse entre vehículos: lo pone el fabricante y no lo controlamos. Sirve para pedir una copia, no para buscar |
| `storage_group` | VARCHAR(10) | Sí | Caja donde se guarda, en mayúsculas: `G01` | Se repite entre unidades a propósito: es una ubicación, no una identidad. Solo la tiene una llave que está en la empresa (`vehicle_keys_storage_holder_ck`) |
| `holder` | VARCHAR(20) | No | Dónde está: `empresa`, `cliente` o `perdida` (`vehicle_keys_holder_ck`) | Sin este dato, la caja quedaría vacía en la mitad de las filas sin explicar por qué |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y modificación | — |

**Relaciones.** Apunta a `vehicles` y `companies`.

**Ejemplo**

| unidad | tipo | etiqueta | caja | dónde está |
|---|---|---|---|---|
| ABC123 | Entregada | LL-0450 | — | Con el cliente |
| ABC123 | Duplicado | LL-0451 | G01 | En la empresa |

**Reglas de negocio**

- Se registran y se corrigen con `habilitacion.gestionar_llaves` (`POST /vehicles/{id}/keys`, `PUT /vehicle-keys/{id}`), y se leen con `stock.ver`. La corrección pide el `updatedAt` que se leyó (`422 VEHICLEKEY_OUTDATED`) y deja una fila por campo que cambia en la bitácora. Una llave no se borra.
- La etiqueta no se repite dentro de la misma empresa (`409 VEHICLEKEY_CONFLICT`). Es lo que hace posible la búsqueda.
- El serial de fábrica sí puede repetirse y no identifica nada.
- Solo las llaves que están en la empresa tienen caja asignada (`422 VEHICLEKEY_STORAGE_GROUP_NOT_ALLOWED`).

### 11.6 Los seguros son documentos, no una tabla aparte

El SOAT es un archivo con fecha de emisión y de vencimiento, que es exactamente lo que `vehicle_documents` guarda. Modelarlo además como póliza duplicaría las mismas fechas y el mismo archivo en dos lugares, con la garantía de que algún día dirán cosas distintas.

No hay una tabla de pólizas: el seguro vehicular no se contrata —ni en motos ni en autos—, y el único seguro que existe ya está cubierto como documento.

Las reglas del SOAT viven entonces en el catálogo de tipos de documento: vence, no bloquea la disponibilidad, y es visible para el cliente. Su renovación se ve en la lista de vencimientos, que sale de la fecha de vencimiento, igual que para el certificado de gas o la revisión técnica (§11.3).

### 11.7 `vehicle_tax_declarations` — Declaración del impuesto vehicular

Se completa desde el archivo que exporta la plataforma estatal (§11.8). El archivo **solo actualiza unidades que ya existen**: nunca crea vehículos.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad | — |
| `company_id` | BIGINT FK → `companies` | No | Empresa, heredada del vehículo: la llave `(vehicle_id, company_id)` → `vehicles (id, company_id)` no deja que sea otra | Para su política de RLS (§2.5, D-165) |
| `status` | VARCHAR(30) | No | Estado que informa el archivo, sin espacios alrededor y en mayúsculas (`vehicle_tax_declarations_status_ck`) | — |
| `declaration_date` | DATE | Sí | Fecha de inscripción de la declaración; no es futura (`VEHICLETAXDECLARATION_DATE_IN_FUTURE`) | — |
| `import_batch_id` | BIGINT FK → `import_batches` | No | De qué carga salió: la llave `(import_batch_id, company_id)` → `import_batches (id, company_id)` no deja que sea la carga de otra empresa | Permite saber con qué archivo llegó cada dato |

**Relaciones.** Apunta a `vehicles`, `companies` e `import_batches`.

**Restricciones.** `vehicle_tax_declarations_vehicle_batch_uq UNIQUE (vehicle_id, import_batch_id)`: una declaración por unidad en cada carga. Índices por unidad —la última declaración primero— y por empresa. Row Level Security por `company_id`, con políticas para leer e insertar; la cuenta de la aplicación solo lee e inserta: una declaración nueva es una fila nueva. Es una tabla versionada (§2.7).

**Ejemplo**

| unidad | estado | declarado | carga |
|---|---|---|---|
| ABC123 | INSCRITO | 12/03/2026 | SAT 2026-03 |
| GHI789 | PENDIENTE | — | SAT 2026-03 |

**Reglas de negocio**

- Solo aplica a autos. En motos y trimotos no corresponde.
- Una unidad sin el documento de identificación vehicular vigente no puede tener declaración: el trámite no existe todavía para ella.
- El cruce se hace por placa. Una fila del archivo que no encuentra unidad falla (`VEHICLE_NOT_FOUND`) y va al informe de la carga: no se descarta en silencio. También fallan la de una unidad anulada (`VEHICLE_ANNULLED`) y todas las filas de una placa que se repite en el archivo. Una fila que repite el estado y la fecha de la última declaración de la unidad no escribe nada y cuenta como sin cambios.

### 11.8 `import_batches` — Cargas de archivos

Toda carga masiva —declaración del impuesto vehicular, garantía mobiliaria, migración inicial— queda registrada: una fila por carga, con su archivo, su informe y sus conteos, que no cambia nunca (D-200). Es del módulo `imports` (D-262), que sirve la pantalla Herramientas › Cargas de archivos; cada carga vive en el contexto dueño de lo que actualiza y registra su lote por `imports::acl` (`ImportBatchCommandService`), dentro de la transacción de la carga: el impuesto y la garantía, antes que las filas que lo nombran; la carga inicial, que corre en varias, en una propia al terminar.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa de la carga | La base separa las cargas por empresa (§2.5) |
| `import_type` | VARCHAR(30) | No | Qué se cargó: `impuesto_vehicular`, `garantia_mobiliaria` o `migracion_inicial` | Una lista cerrada en minúsculas (D-133): un tipo nuevo llega con una migración que amplía la restricción |
| `file_name` | VARCHAR(255) | No | El nombre original del archivo, nunca en blanco (`import_batches_file_name_ck`) | Es el que ve quien busca la carga, y con el que se descarga |
| `file_path` | TEXT | No | La llave del archivo cargado en `kept_files` (§2.7) | Permite rehacer la carga o auditarla sin pedir el archivo de nuevo |
| `rows_total` / `rows_ok` / `rows_failed` | INTEGER | No | Cuántas filas con datos trajo, cuántas escribieron algo y cuántas fallaron. Las que no cambiaron nada se calculan: total − entraron − fallaron | Una fila que ya estaba no se cuenta como entrada ni como fallo: volver a subir un archivo se lee en los conteos |
| `error_report_path` | TEXT | Sí | La llave del informe en `kept_files`. Obligatoria si alguna fila falló | Es el patrón que el cliente ya conoce: se devuelve un archivo con lo que falló para corregirlo y volver a subirlo |
| `imported_by` | BIGINT FK → `users` | No | Quién la ejecutó | Se muestra por el nombre de su colaborador |
| `imported_at` | TIMESTAMPTZ | No | Cuándo se registró: lo pone la base con el momento de la transacción que lo inserta —en el impuesto y la garantía, el de la carga entera; en la carga inicial, el de su transacción final— | — |

**Relaciones.** Apunta a `companies` y `users`. Le apuntan las declaraciones del impuesto vehicular y las cesiones a fondos, por la pareja `(import_batch_id, company_id)`, para que una fila no nombre la carga de otra empresa.

**Restricciones.** `public_id` único (§2.2) y `import_batches_id_company_uq`, el destino de esas llaves compuestas. `import_batches_import_type_ck`: los tres tipos. `import_batches_rows_ck`: hay filas, y entraron más fallaron no pasa del total. `import_batches_report_ck`: con filas fallidas hay informe. `import_batches_file_name_ck`: el nombre no queda en blanco. Índice por empresa y `imported_at` descendente. Row Level Security por `company_id`, con políticas para leer e insertar y ninguna para actualizar ni borrar; la cuenta de la aplicación tiene `SELECT` e `INSERT`. No se versiona en `data_versions`: ningún documento la muestra.

**Ejemplo**

| tipo | archivo | filas | entraron | sin cambios | fallaron |
|---|---|---|---|---|---|
| Declaración del impuesto | sat_2026_03.xlsx | 412 | 408 | 0 | 4 |
| Garantía mobiliaria | gm_2026_03.xlsx | 1 250 | 12 | 1 236 | 2 |

**El archivo** (D-201)

- **Un libro .xlsx de a lo sumo 10 MB**, el límite del servidor por archivo (21 MB por pedido); uno más grande responde `413 CONTENT_TOO_LARGE`. Antes de leer una fila se revisa el contenedor mientras se recorre, con topes: un ZIP con `xl/workbook.xml` cuyo `[Content_Types].xml` declara un libro de Excel sin macros —ni `vbaProject.bin` ni el tipo con macros—, de a lo sumo 200 entradas, 100 MB descomprimidos en total y una relación de compresión de 100 a 1 en una entrada de más de 1 MB (`XlsxContainerCheck`). El XML se lee sin DTD ni entidades externas: un `DOCTYPE` en una parte `.xml` o `.rels` rechaza el archivo. Un archivo que no es un libro de Excel sin macros responde `422 IMPORTBATCH_FILE_TYPE`; uno dañado, sin hojas, que pasa los topes o trae un `DOCTYPE`, `422 IMPORTBATCH_FILE_UNREADABLE`.
- **La hoja** es la primera, en el orden del libro, cuya fila 1 trae los encabezados que pide la carga. Así un informe corregido se vuelve a subir tal cual: la carga encuentra su hoja por los encabezados.
- **Los encabezados son exactos.** Cada celda de la fila 1 se normaliza solo en sus espacios —forma NFC, sin espacios al borde, el espacio duro como espacio y los seguidos como uno—; todo lo demás se compara exacto, también las tildes y el signo de `N°`. La carga inicial exige los 52 encabezados de la plantilla del cliente, en su orden, desde la columna A, y ninguno más con texto. El impuesto vehicular y la garantía son exportaciones de otras plataformas: sus columnas se encuentran por su encabezado exacto, en cualquier orden, y las demás se ignoran; solo falla la que falta —en el impuesto, `PLACA` y `ESTADO`, con `FECHA DE INSCRIPCIÓN` opcional; en la garantía, `PLACA`—. Una columna que falta, sobra o cambia de lugar responde `422 IMPORTBATCH_HEADERS_MISMATCH`, con lo esperado y lo encontrado (`context.expected`, `found`, `missing`, `unexpected` y `sheet`); si ninguna hoja los trae, describe la primera.
- **Las filas**, desde la 2. Una fila sin ningún valor se salta y no cuenta. El número de fila del informe es el que ve Excel. Ninguna fila con datos responde `422 IMPORTBATCH_EMPTY`; más filas que el tope de su tipo, `422 IMPORTBATCH_TOO_MANY_ROWS`, con `context.maxRows` y `context.rows`. Un archivo más grande se parte, porque volver a subirlo no repite nada.
- **Los topes de filas** se configuran por tipo: `imports.max-rows.migracion-inicial`, 400 (`IMPORTS_MAX_ROWS_INITIAL_MIGRATION`, D-231); `imports.max-rows.impuesto-vehicular`, 5 000 (`IMPORTS_MAX_ROWS_VEHICLE_TAX`); e `imports.max-rows.garantia-mobiliaria`, 5 000 (`IMPORTS_MAX_ROWS_GUARANTEE`). La carga inicial se parte sin separar una factura, una nota ni un bloque de pago.

**Las celdas** (`ImportCell`), que guardan además el texto tal como llegó, para el informe:

- **Centinelas:** vacío, `-`, `—`, `NO TIENE` y `NO CORRESPONDE`, en cualquier mayúscula, son «no hay dato», como en todo el sistema (§2.2): no se guardan.
- **Sí o no:** `SI` o `SÍ` es sí, y `NO` es no, en cualquier mayúscula; un centinela es «no hay dato». Otro valor es `IMPORTBATCH_CELL_INVALID`.
- **Fechas:** una celda numérica, leída como fecha con el sistema de 1900 o de 1904 que declare el libro, tenga o no formato de fecha, y sin su hora; o un texto `dd/mm/aaaa`, con dos dígitos en el día y el mes, o `aaaa-mm-dd`. Una fecha nunca se lee como `mm/dd` (§2.6).
- **Números:** una celda numérica, o un texto con un solo separador decimal, punto o coma, y sin separador de miles. El valor se redondea a la escala de la columna solo si la diferencia es menor que 10⁻⁹; si no, el decimal sobra y la fila falla.
- **Texto:** sin espacios al borde y con los seguidos como uno.
- Una celda obligatoria vacía es `IMPORTBATCH_CELL_REQUIRED`; una que no es lo que pide su columna, o excede su largo, `IMPORTBATCH_CELL_INVALID`; una placa, un VIN o un `N°` repetido entre las filas del archivo, `IMPORTBATCH_ROW_REPEATED`. Son códigos de fila: no son respuestas HTTP, van en el informe.

**El informe de la carga** es un .xlsx con tres hojas:

| Hoja | Contenido |
|---|---|
| **Filas** (en la carga inicial, `STOCK`, como la plantilla) | Las filas que fallaron, tal como llegaron —mismo tipo de celda, mismo texto—, bajo los mismos encabezados y en su orden. Corregidas, se vuelven a subir |
| **Errores** | Una línea por fallo, con las columnas `Fila`, la del archivo original como la ve Excel; `Llave`, la placa o, en la carga inicial, «VIN / N°»; `Columna`; `Código`; y `Motivo`, el mensaje en español |
| **Resumen** | Tipo, empresa, archivo, fecha y hora de la carga en la zona de la empresa, y los cuatro conteos. En la garantía, además, el código del fondo (`Fondo`) y la fecha de la lista (`Fecha de la lista`) |

La garantía suma la hoja **Cesiones cerradas** (`Placa`, `VIN`, `Inicio`, `Fin`, `Resultado`) y escribe su informe siempre, porque sus cierres y su fondo son lo que se audita; la carga inicial suma **Traspasos por registrar** (`VIN`, `N°`, `Propietario`) cuando los hay, aunque ninguna fila falle (D-225). En la carga inicial, cuando una factura falla, todas sus filas van a la hoja `STOCK`: la que causó el fallo con su código, y las demás con `INITIALMIGRATION_INVOICE_FAILED`; igual una nota o un bloque de pago que falla, con `INITIALMIGRATION_CREDIT_NOTE_FAILED` o `INITIALMIGRATION_PAYMENT_FAILED` en las demás filas. Se descarga como `errores-<tipo>-<aaaa-mm-dd>.xlsx`, con la fecha de la carga en la zona de la empresa (`America/Lima` si no se puede leer) y el tipo sin tildes: `impuesto-vehicular`, `garantia-mobiliaria`, `migracion-inicial`.

**Una carga de un tipo a la vez por empresa.** Al empezar, la carga toma un candado de PostgreSQL con la llave de su tipo y su empresa (`hashtext('import:' || tipo)` y el `company_id`). Si otra carga del mismo tipo y la misma empresa lo tiene, responde `409 IMPORTBATCH_CONFLICT` sin esperar, porque una espera larga terminaría en el corte de Cloudflare. El impuesto y la garantía lo toman en su transacción (`pg_try_advisory_xact_lock`); la carga inicial, que corre en varias transacciones, lo toma en una conexión propia y lo suelta al terminar (`pg_try_advisory_lock`). Dos cargas de empresas distintas no se esperan.

**El archivo y el informe se guardan en `kept_files`** con la empresa de la carga, bajo una llave de su contenido: `import-batches/{public_id de la empresa}/source/{sha256}` y `import-batches/{public_id de la empresa}/report/{sha256}`. Se escriben dentro de la transacción de la carga; una llave que esa transacción escribió primero se descarta si se revierte (§2.7).

**La API.** `GET /api/v1/imports` lista las cargas de una empresa (`companyId` obligatorio), con los filtros `importType`, `from` (incluido) y `to` (excluido) sobre `importedAt` y `q` sobre el nombre del archivo, sin distinguir mayúsculas ni tildes; un tipo desconocido o una empresa que no se lee responden la lista vacía. Se ordena por `importedAt`, `importType` o `fileName` (`sort`), ascendente si no se pide otro orden, y se pagina si se pide; no se exporta. `GET /imports/{id}` responde el lote, con `rowsUnchanged` calculado y quién cargó por el nombre de su colaborador; `/imports/{id}/error-report`, el informe, y `/imports/{id}/file`, el archivo cargado con su nombre original. Todo con `habilitacion.ver_cargas`. Las cargas entran por el contexto dueño: `POST /tax-declaration-imports`, de `fleet`; `POST /fund-assignment-imports`, de `financing`; y `POST /initial-migration-imports`, de `procurement`, en `multipart/form-data` con el archivo y sus datos; `POST /initial-migration-imports/preview` responde `200` con la lista de precarga, sin escribir nada. Las cargas responden `201` con el lote y sus efectos, también cuando todas las filas fallan: el lote existe y su informe dice por qué. Lo que no forma un lote —un archivo ilegible, la falta de permiso— responde su error y no registra nada. Quien no tiene el permiso de la carga en ninguna asignación recibe `403` antes de todo. Después, cada paso responde su primer fallo, en este orden: la forma del pedido (`400`), la forma del archivo (`422`, sin leer la base), lo que no existe o no se ve (`404`), los permisos (`403`), lo inactivo (`422`) y el candado (`409`). En la garantía, la empresa inactiva va antes del candado, y el fondo inactivo, la fecha de la lista futura y la confirmación de los cierres (`422`), después.

**Los códigos de `IMPORTBATCH`**

| Código | Estado | Mensaje en español |
|---|---|---|
| `IMPORTBATCH_NOT_FOUND` | 404 | Carga no encontrada |
| `IMPORTBATCH_REPORT_NOT_FOUND` | 404 | La carga no tiene archivo de errores |
| `IMPORTBATCH_FILE_NOT_FOUND` | 404 | El archivo de la carga ya no está en el almacén: avise al administrador del sistema |
| `IMPORTBATCH_CONFLICT` | 409 | Ya hay una carga de ese tipo en curso para la empresa. Espere a que termine |
| `IMPORTBATCH_FILE_TYPE` | 422 | El archivo debe ser un libro de Excel (.xlsx) sin macros |
| `IMPORTBATCH_FILE_UNREADABLE` | 422 | No se pudo leer el archivo: está dañado o es demasiado grande por dentro |
| `IMPORTBATCH_HEADERS_MISMATCH` | 422 | Los encabezados no son los esperados |
| `IMPORTBATCH_EMPTY` | 422 | El archivo no trae filas |
| `IMPORTBATCH_TOO_MANY_ROWS` | 422 | El archivo trae más filas de las que se cargan de una vez. Pártalo en varios |
| `IMPORTBATCH_CELL_REQUIRED` | De fila | Falta el valor de la columna |
| `IMPORTBATCH_CELL_INVALID` | De fila | El valor no es una fecha, un número, un sí o no, o excede su largo |
| `IMPORTBATCH_ROW_REPEATED` | De fila | La placa, el VIN o el N° se repite en las filas que nombra |

**Reglas de `imports` sobre las cargas**

| ID | Regla |
|---|---|
| SHR-R01 | Toda carga registra su lote una sola vez, con su empresa, su tipo, su archivo, sus conteos, su informe, quién y cuándo. La fila no se edita ni se borra (D-200) |
| SHR-R02 | Los conteos cuadran: hay filas, entraron más fallaron no pasa del total, y las sin cambios se calculan. Con filas fallidas hay informe |
| SHR-R03 | El archivo y el informe van a `kept_files` con la empresa de la carga, bajo una llave de su contenido; se escriben dentro de la transacción, y una llave nueva se descarta si se revierte (D-134, D-189) |
| SHR-R04 | Las cargas se leen con `habilitacion.ver_cargas` donde actúa en su empresa; la lista se acota a las empresas que alcanza; una carga de otra empresa no existe para quien pregunta; ninguna llave de archivo sale del servidor (D-99) |
| SHR-R05 | Cargar exige el permiso de la carga y además `habilitacion.ver_cargas` en la empresa: escribir exige leer. El impuesto y la garantía actúan sobre toda la empresa y todas sus marcas; la carga inicial, en una misma asignación, sobre toda la empresa, la marca de la carga y todas las áreas (D-101, D-134) |
| SHR-R06 | El archivo es un .xlsx de a lo sumo 10 MB, verificado por su contenido: ZIP, tipo de libro sin macros, límites de entradas y de tamaño descomprimido, XML sin DTD. Si no, `422` antes de leer filas (D-174, D-201) |
| SHR-R07 | Los encabezados se comparan exactos, normalizados solo en sus espacios; la hoja es la primera que los trae; la carga inicial exige los 52 en orden, y las exportaciones ajenas, los que lee. Una fila vacía se salta; pasar el tope responde `422` (D-201) |
| SHR-R08 | Las celdas: fechas de celda (1900 o 1904) o texto `dd/mm/aaaa` y `aaaa-mm-dd`; números sin separador de miles, redondeados solo en su ruido binario; los centinelas son vacío (§2.2, §2.6) |
| SHR-R09 | El informe devuelve las filas fallidas tal como llegaron, bajo los mismos encabezados, y explica cada fallo en español; corregido, se vuelve a subir (D-201) |
| SHR-R10 | Una carga de un tipo a la vez por empresa: la segunda responde `409 IMPORTBATCH_CONFLICT` sin esperar |
| SHR-R11 | Quién cargó se muestra por el nombre de su colaborador, resuelto en lote (D-129) |
| SHR-R12 | Los permisos de las cargas siguen la matriz de §5.6: `habilitacion.ver_cargas`, `habilitacion.cargar_archivo_sat`, `fondos.cargar_archivo_garantia` y `stock.cargar_migracion_inicial` (D-95) |
| SHR-R13 | `import_batches` tiene las políticas de Row Level Security sobre su `company_id` para leer e insertar, y ninguna para actualizar ni borrar (D-66) |

**Reglas de negocio de cada carga**

- Ningún archivo auxiliar crea vehículos: el impuesto vehicular y la garantía solo actualizan los que ya existen.
- Las filas que no encuentran unidad quedan en el informe, no se descartan en silencio.
- La carga inicial tiene sus propias excepciones (D-177): copia la tasa de cada fila del Excel, no aplica los 20 días de la factura antigua, agrupa las notas de crédito por proveedor y número (columna 38) y manda al informe las notas de débito, que el sistema no modela (D-23).
- **Cada carga vive en el contexto dueño de lo que actualiza** (D-200): el impuesto vehicular, en `fleet`; la garantía mobiliaria, en `financing` (D-279), dueño de `vehicle_fund_assignments`; la carga inicial la orquesta `procurement`, porque las unidades nacen con su factura, y da de alta las unidades y su habilitación por la fachada de `fleet`. Todas registran su lote aquí, por `imports::acl`.
- **Entran por fila o por factura** (D-201). El impuesto vehicular y la garantía, fila por fila. La carga inicial, por factura: las filas de una misma factura entran o fallan juntas, y un VIN ya migrado se informa sin repetirse, así que volver a subir el archivo corregido es seguro. Si el lote no se puede registrar al final, responde `422 INITIALMIGRATION_RECORD_FAILED`, y lo que entró se queda.
- **Lo que el Excel no fecha se deduce de su fila** (D-206): el ingreso, si la fila dice que está en planta, de la fecha más temprana entre el GPS, la pantalla, la primera entrega y la declaración de stock, o la de la factura; las placas físicas, si la fila dice que las tiene, de la primera entrega o la declaración de stock, o la del título, o la de la factura; la entrada a Disponible, de la declaración de stock (columna 51), a las 00:00 en la zona de la empresa. La ubicación la elige quien carga. Las llaves entran con una etiqueta provisional: el código de la marca comercial y el `N°`, unidos por un guion.
- **Notas y pagos migrados** (D-207): las notas entran como «descuento de campaña», sin mes, y las que dejarían una línea en cero se registran a mano; los pagos, uno por proveedor y operación de pago (columna 42), por transferencia, con tasa 1 en la moneda funcional o, en otra, la del catálogo o la del Excel; en el canal de dealers, imputados por unidad y saldados.
- **La unidad migrada entra en su estado** (D-202), por el camino «Migración inicial»: a Activo si se entregó, a Disponible si cumple la habilitación y no se entregó, y si no, a En habilitación.
- **Una unidad con otro propietario terminó su contrato** (D-225, D-239): entra en Activo con su fecha de primera entrega y, en la misma carga, pasa a En traspaso por «Contrato completado», con la nota «Propietario en el Excel: … Traspaso por registrar.» en esa fila del historial. Los campos del traspaso quedan vacíos, porque exigen la fecha que el Excel no trae: queda en En traspaso hasta que alguien registra el traspaso (D-223) y la mueve a Inactivo por «Traspaso inscrito» (§8.3). La lista de precarga y el informe la cuentan entre las unidades En traspaso. Sin el camino Activo → En traspaso por «Contrato completado» abierto, la factura que trae una de esas unidades falla con `STATUSCHANGEREASON_INITIAL_MIGRATION_MISSING`, que nombra el estado, y va al informe; las demás facturas entran.
- **La carga inicial se revisa antes de cargar** (D-226): la lista de precarga dice qué dejaría el archivo sin escribir nada. Pide los mismos permisos que la carga y toma el mismo candado, así que también puede responder `409`.

### 11.9 El estado de habilitación se calcula

No es un campo: se evalúa en orden y devuelve el primer estado que aplique.

| Orden | Si… | Estado | Código |
|---|---|---|---|
| 1 | No ha ingresado físicamente | Fuera de tienda | `FUERA_DE_TIENDA` |
| 2 | Le falta un documento vigente de un tipo activo de su país que bloquea la disponibilidad y le aplica; hoy, solo el documento de identificación vehicular | Sin documento vehicular, con el nombre del que falta | `SIN_DOCUMENTO` |
| 3 | Le falta instalado un equipo que la configuración de `fleet` exige para Disponible en su tipo de vehículo (§11.4, D-260); la pantalla, solo si su modelo no la trae de fábrica. Hoy, la pantalla —en los autos— y el GPS | Sin pantalla, Sin GPS: con el nombre de los que faltan | `SIN_EQUIPO` |
| 4 | No tiene sus placas físicas (`plates_received_date`), que exigen la placa registrada | Sin placas | `SIN_PLACAS` |
| 5 | Cumple todo y su entrega no sigue vigente: nunca se entregó, o entró a Puesta a punto después (D-216) | Listo para entrega | `LISTO_PARA_ENTREGA` |
| 6 | Cumple todo y su entrega sigue vigente: su último paso a Activo es posterior a su último paso a Puesta a punto | Entregado | `ENTREGADO` |

El documento vehicular se evalúa antes que las placas porque registrar una placa exige tenerlo, y cada fila devuelve un código con nombre, no una frase.

**Reglas de negocio**

- Se calcula en cada lectura, con los datos de ese momento (`EnablementPolicy`). No se guarda ni se edita a mano. Se lee con `stock.ver`: la lista de la habilitación (`GET /vehicle-enablements`, que también se exporta) y la de una unidad (`GET /vehicles/{id}/enablement`).
- Las condiciones que impiden pasar a Disponible son las que el cliente enumeró: estar en la empresa, tener las placas puestas y tener GPS, más la pantalla en los autos que la requieren y el documento vehicular (guía funcional, §6). Los documentos no bloquean, salvo el vehicular. Marcar otro tipo de documento como bloqueante, o otro tipo de equipo en la configuración de `fleet`, lo suma a la fila 2 o a la 3 sin programar (D-139, D-165, D-260).
- **Lo que se exige sale de la configuración** (D-260). Los requisitos de equipamiento dicen a qué tipos de vehículo aplica cada equipo y, en cada uno, si se exige y si es de seguridad (§11.4); el catálogo de vehículos, el tipo de vehículo del modelo y si trae la pantalla de fábrica (§7.3); y el de equipos, si el tipo de equipo está activo y cuál es la pantalla (§7.5). `fleet` los cruza en un solo lugar, y todo lo que lee lo que se exige le pregunta a él. Un equipo aplica si está activo y su requisito tiene una fila activa para el tipo de vehículo del modelo; se exige si aplica, esa fila tiene `blocks_availability` y el modelo no lo trae de fábrica. Sin esa fila, no aplica ni se exige. El certificado de gas se pide solo si el modelo usa gas.
- **Los equipos de seguridad** son los que aplican y cuya fila del tipo de vehículo de la unidad tiene `secures_unit`; hoy, el GPS. No son una fila de este estado: los pide la entrada a mano a un estado con `requires_security_equipment` (§8.2). **Lo que el modelo trae de fábrica no se exige ni se pide como equipo de seguridad**, porque ya está en la unidad: hoy, la pantalla de un modelo con `has_factory_screen`.
- Un documento vigente de un tipo que bloquea cuenta aunque haya vencido: el vencimiento se ve en la pantalla de Habilitación (D-167, D-188). Hoy no cambia nada, porque la TIVE no vence.
- **Cada estado tiene un código estable** (D-171), con el que se filtra y se exporta; el detalle dice qué falta: el nombre del documento o de los equipos.
- **El estado gobierna la entrada a Disponible** (D-164, D-183): un cambio a mano hacia un estado con `requires_enablement` exige que no falte nada —ninguna de las filas 1 a 4—, esté la unidad *Listo para entrega* o *Entregado*.
- La fecha en que la unidad llegó a Disponible sale del historial de estados, no de un campo que alguien escribe.
- **La fecha de entrega también sale del historial**: es el momento en que la unidad pasó a Activo, que es la transición que el flujograma llama entrega al cliente. La brecha de días mide hasta la primera entrega, también en una unidad recolocada, porque compara el pago de su compra.
- **Puesta a punto cierra la entrega** (D-216): Millennium coloca sus unidades en leasing, y una unidad recuperada puede entregarse a otro cliente. Al entrar a Puesta a punto deja de leerse *Entregado*, y la siguiente entrega abre una nueva. La puerta no cambia: acepta las dos filas. No hay un campo de fecha de entrega: sería un segundo lugar donde el dato puede discrepar.

---

## 12. Bloque 10 · Fondos y garantía mobiliaria

Los vehículos se ceden en garantía a un fondo, y lo que interesa es **a cuál y desde cuándo**. Una cesión dura mientras dura el crédito que respalda: solo se cierra a mano, con la fecha en que termina, o por la lista de garantía de su fondo.

El bloque es del contexto `financing` (D-279), con la carga de la lista de garantía mobiliaria (§11.8); la unidad que se cede es de `fleet`.

### 12.1 `funds` — Fondos

Catálogo administrable de cada empresa.

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `company_id` | BIGINT FK → `companies` | No | Empresa que cede | — |
| `code` | VARCHAR(30) | No | Código corto: `PF_MILLENNIUM`, `BID`. Se guarda sin los espacios de sus extremos y en mayúsculas | Se corrige mientras ninguna cesión lo usa; después queda fijo (§2.4, D-134) |
| `name` | VARCHAR(150) | No | Nombre del fondo, sin los espacios de sus extremos | — |
| `fund_type` | VARCHAR(30) | No | Tipo del fondo, de una lista cerrada en minúsculas: `fideicomiso`, `fondo_propio` o `banco` | Agrupa los fondos y se traduce en pantalla y en la hoja de cálculo. La lista la fija la base (D-133) |
| `is_active` | BOOLEAN | No | Si se siguen cediendo unidades a él. Nace activo | — |
| `created_at` / `updated_at` | TIMESTAMPTZ | No | Fechas de registro y modificación | Responden desde cuándo existe el fondo y cuándo cambió por última vez (D-133) |

**Restricciones.** `public_id` único (§2.2). `funds_company_code_uq`: el código no se repite en la empresa. `funds_id_company_uq`, la pareja `(id, company_id)` que nombran las cesiones. `funds_code_not_empty_ck` y `funds_name_not_empty_ck`: ni el código ni el nombre son solo espacios. `funds_fund_type_ck`: los tres tipos. Índices por `(company_id, is_active)` y por `(company_id, lower(name))`. Row Level Security por `company_id`, para leer, insertar y actualizar, y ninguna política para borrar (§2.5).

**Relaciones.** Apunta a `companies`. Le apunta `vehicle_fund_assignments`.

**Ejemplo**

| code | name | tipo | activo |
|---|---|---|---|
| `PF_MILLENNIUM` | PF Millennium | Fideicomiso | Sí |
| `BID` | Banco Interamericano de Desarrollo | Banco | Sí |

**Reglas de negocio**

- El fondo es una fila, no un valor escrito en el código: un fondo nuevo se registra en Finanzas › Fondos.
- Un fondo no se borra: se desactiva, y se reactiva. Las unidades que estuvieron cedidas siguen siendo explicables. Un fondo inactivo no recibe cesiones.
- El código no se repite dentro de la empresa. Se corrige mientras ninguna cesión lo usa, como el de cualquier catálogo propio (§2.4): un `PF_MILLENIUM` mal escrito se arregla antes de ceder la primera unidad (D-134).
- Un fondo es de todas las marcas de su empresa, como un proveedor: lo crean, lo editan y lo activan o desactivan solo las asignaciones de toda la empresa y sin marca, y quien lo escribe tiene que poder leerlo con `fondos.ver` (§2.5, §5.6, D-134).
- A una empresa inactiva no se le crea un fondo ni se le reactiva uno (D-84, D-94).
- La lista de fondos se exporta a una hoja de cálculo con el alcance de su lectura, `fondos.ver` (D-116, D-134).

### 12.2 `vehicle_fund_assignments` — Cesiones

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `vehicle_id` | BIGINT FK → `vehicles` | No | La unidad cedida | — |
| `company_id` | BIGINT FK → `companies` | No | La empresa de la unidad y del fondo, copiada de la unidad al ceder | Las cesiones se consultan por sí solas —por fondo, para su auditor— y crecen con cada archivo: con su propia empresa, la base las separa por empresa sin pasar por la unidad (§2.5, D-111, D-133) |
| `fund_id` | BIGINT FK → `funds` | No | A qué fondo | — |
| `period` | DATERANGE | No | Desde cuándo hasta cuándo estuvo cedida, `[inicio, fin)`: con inicio, nunca vacío, el inicio incluido y el fin excluido. Abierto = sigue cedida | Responde a qué fondo respaldaba una unidad en una fecha pasada, que es lo que preguntaría ese fondo o su auditor |
| `import_batch_id` | BIGINT FK → `import_batches` | Sí | De qué carga salió | Vacío si se asignó a mano |
| `notes` | TEXT | Sí | Detalle, de hasta 500 caracteres sin los espacios de sus extremos; unas de solo espacios no se guardan | — |
| `created_at` / `created_by` | TIMESTAMPTZ / FK `users` | No / Sí | Quién la registró y cuándo: la cuenta de la sesión, también en la que abre la lista de garantía | — |

**Restricciones.** `public_id` único (§2.2). `vehicle_fund_assignments_period_ck`: el período tiene inicio, no está vacío, incluye su inicio y excluye su fin. `vehicle_fund_assignments_no_overlap_excl`: una unidad no tiene dos cesiones cuyos períodos se cruzan. Llaves compuestas hacia `vehicles (id, company_id)`, `funds (id, company_id)` e `import_batches (id, company_id)`. Índices por unidad, por empresa, por fondo, por fondo y período, y por carga. Row Level Security por `company_id`, para leer, insertar y actualizar, y ninguna política para borrar (§2.5).

**Ejemplo**

| unidad | fondo | desde | hasta |
|---|---|---|---|
| ABC123 | PF Millennium | 01/03/2025 | — |
| DEF456 | PF Millennium | 01/03/2025 | 01/07/2026 |
| DEF456 | BID | 01/07/2026 | — |

**Reglas de negocio**

- Una unidad no puede estar cedida a dos fondos a la vez, ni con períodos que se crucen en el pasado. Una cesión puede empezar el día en que terminó la anterior.
- La unidad y el fondo son de la misma empresa: la base lo exige con llaves compuestas hacia `vehicles (id, company_id)` y `funds (id, company_id)`, así que una cesión a un fondo de otra empresa no se puede guardar (D-133).
- Una cesión registrada a mano tiene `import_batch_id` vacío; una de la carga de garantía mobiliaria nombra su carga, por la pareja `(import_batch_id, company_id)`, así que no puede nombrar la carga de otra empresa (§11.8, D-133).
- **Quién cede una unidad** (D-134, excepción a D-101). Ceder una unidad a un fondo y cerrar la cesión son actos financieros de la empresa: `fondos.registrar_cesion` actúa sobre toda la empresa o sobre la marca de la unidad, nunca sobre la sede donde está la unidad. Un rol de sede ve la unidad y sus cesiones, pero no la cede.
- Las cesiones de una unidad son parte de su ficha: se leen con `stock.ver` donde se ve la unidad, marca incluida (D-102).
- El fin de una cesión es un hecho del negocio —el fin del crédito—, no el momento en que se registra: quien la cierra elige la fecha, que excluye ese día y es posterior al inicio (§2.6). Cerrar es lo único que cambia de una cesión, y deja su fila en la bitácora (§13.1).
- Una cesión no se borra, y una unidad anulada no se cede ni se le cierra una cesión. Una unidad con una cesión abierta no se anula (D-182).
- **El archivo que se carga actualiza la historia, no la reemplaza** (D-30). Que una placa desaparezca del último archivo cierra su cesión con esa fecha; no borra que estuvo cedida, así se conserva desde cuándo estaba cedida cada unidad.
- El archivo solo actualiza unidades existentes: nunca crea vehículos.
- La lista cierra también las cesiones registradas a mano: si una unidad con placa no figura, su cesión se cierra con la fecha de la lista; la de una unidad sin placa no se cierra y se informa, y una placa cedida a otro fondo falla sin tocar nada (D-209).


---

## 13. Bloque 11 · Bitácora de cambios

Las tablas de historial —estados del vehículo, cesiones a fondos, equipamiento, accesos, bloqueos de cuenta— responden **qué pasó**. Ninguna responde **qué hizo alguien con un registro**: si corrigió una placa mal digitada, cerró una cesión o anuló una factura.

Esta tabla cubre eso. Son dos auditorías distintas y ninguna reemplaza a la otra.

### 13.1 `change_logs` — Registro de modificaciones

La tabla se llama `change_logs`, en plural, como la nombra la estrategia de nombres del backend para toda tabla de un agregado (`vehicles`, `permissions`, `role_permissions`).

| Variable | Tipo | Nulo | Descripción | Por qué importa |
|---|---|---|---|---|
| `public_id` | UUID | No | Identificador público de la fila | Es el que sale por la API (regla 5.6); el `id` interno no sale del servidor |
| `entity` | VARCHAR(50) | No | Qué tabla se modificó, en minúsculas | — |
| `entity_id` | BIGINT | No | Qué registro | No es una llave foránea: la tabla apunta a cualquier entidad, y una llave a todas sería imposible de declarar. No sale por la API |
| `entity_public_id` | UUID | No | El identificador público del registro modificado | Es por el que la API filtra la bitácora: la ficha de una unidad abre su historia, que la pantalla pide con `entity=vehicles&entityPublicId=…`. Como `entity_id` es interno y no sale del servidor, sin esta columna la bitácora de un registro no se podría pedir. Todo el que escribe en la bitácora la llena |
| `company_id` | BIGINT FK → `companies` | Sí | A qué empresa pertenece el registro modificado | Permite que cada empresa vea solo su propia bitácora. Vacío para cambios sobre catálogos generales, como una tasa de cambio |
| `commercial_brand_id` | BIGINT FK → `commercial_brands` | Sí | La marca del registro modificado, cuando pertenece a una | D-102: la marca de una asignación acota también la bitácora; vacía para lo que no es de una marca. Es de la misma empresa de la fila (llave compuesta sobre `commercial_brands (id, company_id)`), y una marca sin empresa no se admite (`change_logs_brand_requires_company_ck`) |
| `area_id` | BIGINT FK → `areas` | Sí | El área del registro modificado cuando se hizo el cambio (D-288) | El área de una asignación acota la bitácora como la marca; vacía para lo general y para todo lo que no es de compras, el único contexto con área. Es de la misma empresa de la fila (llave compuesta sobre `areas (id, company_id)`), y un área sin empresa no se admite (`change_logs_area_requires_company_ck`) |
| `field_name` | VARCHAR(60) | No | Qué campo cambió | Un cambio que toca tres campos deja tres filas: así se puede buscar quién tocó una placa sin leer el resto |
| `old_value` | TEXT | Sí | Valor anterior | Vacío cuando el campo estaba sin llenar |
| `new_value` | TEXT | Sí | Valor nuevo | Vacío cuando se borró el contenido |
| `reason` | TEXT | Sí | Por qué se hizo el cambio | Obligatorio en los cambios marcados como delicados: corregir un VIN, una placa, un traspaso o una tasa de cambio, o anular una factura, una nota de crédito, un pago o una lectura de kilometraje (D-149, D-161, D-193, D-198, D-267) |
| `changed_by` | BIGINT FK → `users` | No | Quién lo hizo. La cuenta `SYSTEM` cuando fue automático | — |
| `changed_at` | TIMESTAMPTZ | No | Cuándo | — |

**Restricciones.** `public_id` único (§2.2). `change_logs_entity_not_empty_ck` y `change_logs_field_name_not_empty_ck`: ni la entidad ni el campo son solo espacios. `change_logs_brand_requires_company_ck` y `change_logs_area_requires_company_ck`, y las llaves compuestas de la marca y del área con la empresa de la fila. Índices por `(company_id, changed_at)`, por `(company_id, commercial_brand_id, changed_at)`, por `(company_id, area_id, changed_at)`, por `(entity, entity_public_id, changed_at)` y por `changed_at`, y `change_logs_entity_field_idx`, por `(entity, field_name, entity_id, changed_at, id)`, por el que el dueño de una tabla lee la historia de un campo de sus filas (`V12__index_the_change_log_by_the_field_of_each_entity.sql`). Row Level Security con políticas para leer e insertar —una fila sin empresa, con cualquier alcance fijado—, ninguna para actualizar ni borrar, y la cuenta de la aplicación solo puede leer e insertar.

**Relaciones.** Apunta a `users` y opcionalmente a `companies`, `commercial_brands` y `areas`. No le apunta nadie.

**Ejemplo**

| entidad | registro | campo | valor anterior | valor nuevo | motivo | quién | cuándo |
|---|---|---|---|---|---|---|---|
| `vehicles` | 1 | `plate` | ABC124 | ABC123 | Error de digitación | Alejandro | 14/03/2026 09:12 |
| `vehicle_fund_assignments` | 87 | `period` | `[2025-03-01,)` | `[2025-03-01,2026-07-01)` | — | Tere | 01/07/2026 16:40 |
| `exchange_rates` | 15 | `rate` | 3.752 | 3.725 | Error de digitación | Tere | 02/04/2026 11:05 |

Los valores de fecha se guardan en ISO 8601 (§2.6): un período abierto que empieza el 1 de marzo de 2025 es `[2025-03-01,)`. La columna *cuándo* está en formato de pantalla solo para leer el ejemplo.

La primera fila es el caso que más importa: la placa es la llave con que se cruzan los archivos del impuesto vehicular y de garantía mobiliaria, y corregirla sin dejar rastro haría imposible explicar por qué un cruce dejó de funcionar.

**Reglas de negocio**

- La bitácora **no se edita ni se borra**. Un registro equivocado se corrige con un cambio nuevo, que deja su propia fila.
- La fila se escribe en la misma transacción que el cambio que registra: se guardan juntos o no se guarda ninguno.
- Se registra el cambio de valores, no la consulta.
- Escriben en ella cuatro contextos, cada uno sobre sus propias tablas. `location`: la corrección de una tasa de cambio (`exchange_rates`). `fleet`: de la unidad (`vehicles`), la corrección de la placa o del VIN, su primera placa, los hitos de la habilitación y el traspaso; el costo, la moneda y el serial de una instalación (`vehicle_equipments`); los datos de una llave (`vehicle_keys`); y la anulación de una lectura de kilometraje (`vehicle_mileage_readings`). `financing`: el cierre de una cesión (`vehicle_fund_assignments`), a mano o por la lista de garantía. `procurement`: si un proveedor es dealer (`suppliers`); los cambios de una plantilla (`purchase_order_templates`); el área de una orden, una factura, una nota o un pago (`purchase_orders`, `purchase_invoices`, `credit_notes`, `supplier_payments`); el archivo de una factura, una nota o un pago, con la llave de su contenido y el nombre con que se subió; la anulación de una factura, una nota o un pago; y la aplicación de un pago que pasa de una orden a su factura (`payment_applications`).
- Los cambios marcados como delicados exigen motivo: corregir un VIN o una placa, un traspaso ya registrado o una tasa de cambio (D-149), y anular una factura (D-161), una nota de crédito (D-193), un pago (D-198) o una lectura de kilometraje escrita de más (D-267).
- No guarda contraseñas: `iam`, que las maneja, no escribe en la bitácora.
- Cada empresa ve solo la bitácora de sus propios registros.
- Un campo cuyo valor solo se ve con un permiso —un dato personal, un costo, un pago— lo marca el contexto dueño, no `audit`: declara el campo y el permiso que muestra sus valores por un puerto de la bitácora. Quien lee la bitácora sin una asignación de ese permiso que actúe en la empresa de la fila y que lea, en esa misma asignación, su marca cuando el permiso va por marca y su área cuando va por área, ve que el campo cambió, sin el valor anterior ni el nuevo, y la fila trae `valuesWithheld: true`. La marca se lee al consultar, así que cubre también las filas ya escritas. Las marcas son el teléfono de Atención de una plantilla (`purchase_order_templates.attentionPhone`), con `configuracion.ver_datos_personales_colaboradores` (D-105); el costo y la moneda de una instalación (`vehicle_equipments.cost` y `currency_id`), con `stock.ver_costos` en la marca de la unidad (D-102, D-187); y el monto de una aplicación de pago (`payment_applications.amount`), con `pagos.ver` en la empresa y el área del pago (DP-48).
- Qué cambio es delicado lo dice el contexto que lo hace, que es dueño de esa regla —la flota marca la corrección de una placa, de un VIN o de un traspaso y la anulación de una lectura de kilometraje; compras, la anulación de una factura, de una nota de crédito o de un pago; localización, la corrección de una tasa de cambio—, no la bitácora: la bitácora solo exige el motivo de un cambio marcado.
- Una fila sin empresa, un cambio sobre un catálogo general, la ve solo quien tiene `bitacora.ver` con alcance sobre todas las empresas. Quien lo tiene en algunas empresas ve solo las filas de esas empresas (D-99).
- Quien tiene `bitacora.ver` en una empresa acotado a una marca ve las filas de esa marca y las que no son de ninguna (D-102). La marca es la del registro cuando se hizo el cambio.
- Quien lo tiene acotado a un área ve las filas de esa área y las generales, y la marca y el área se preguntan en una misma asignación (D-287, D-288). El área es la del registro cuando se hizo el cambio: el cambio del área de una plantilla deja su fila con el área nueva. Una fila escrita mientras su registro no tenía área queda general aunque el registro la reciba después, porque la cuenta de la aplicación solo inserta en la bitácora: esa historia la leen todas las áreas. La búsqueda filtra además por un área (`areaId`), y cada fila dice su área.
- La bitácora se filtra por empresa, entidad, registro, campo y área, y por un período `[desde, hasta)`, con el fin excluido, como todo período (§2.6).

**Qué no cubre.** Las altas y las bajas no dejan filas aquí: una fila nueva ya registra quién la creó, y nada se borra en este sistema. La bitácora es para las modificaciones.

### 13.2 Qué se audita en cada lugar

| Pregunta | Dónde se responde |
|---|---|
| ¿Por qué esta unidad estuvo un mes parada? | Historial de estados |
| ¿A qué fondo respaldaba en marzo? | Cesiones a fondos |
| ¿Qué GPS tenía instalado el año pasado? | Equipamiento |
| ¿Qué accesos tenía esta persona cuando registró esa factura? | Asignaciones de rol y bloqueos de cuenta |
| ¿Quién cambió esta placa y por qué? | Bitácora de cambios |


## 14. Decisiones

Las decisiones que rigen hoy la estructura de datos y sus reglas, cada una en su forma vigente. El código y las pruebas las citan por su número, que no se renumera ni se reutiliza: los números que faltan en la tabla son de decisiones que ya no rigen. Una decisión que precisa otra lo dice con su número.

| # | Decisión |
|---|---|
| D-1 | El país se identifica internamente con un número; el código internacional se guarda aparte como valor único |
| D-2 | Las divisiones territoriales de un país se cargan completas, desde su lista oficial, y se mantienen al día con los cambios que hace el país. Perú tiene cargada la edición 2022 del INEI (§4.5, D-77) |
| D-3 | No se guarda si un país está operativo: se deduce de si tiene alguna empresa activa. Apagar la operación se hace en `companies.is_active` |
| D-4 | "Perfil" son los datos personales de la persona; van en `employees`, no en `users` |
| D-5 | Una sola empresa por país (`companies_country_id_uq`). Lizzo y Lima Bikes son marcas, no empresas |
| D-6 | Los patios arrendados y las tiendas de dealers son ubicaciones, no sedes |
| D-7 | Los roles se crean desde la pantalla; `company_id` los acota a una empresa |
| D-8 | Una mudanza crea una dirección nueva; una corrección modifica la existente |
| D-9 | El VIN tiene 17 caracteres exactos, sin I, O ni Q (ISO 3779; D-160) |
| D-10 | Los datos personales van en `employees`, el registro de colaboradores. `users` guarda solo lo necesario para entrar |
| D-12 | Registrar la salida de un colaborador le quita el acceso que le daba su empresa: retira sus roles en ella y, si era el último colaborador activo de la cuenta, la cierra (D-60) |
| D-13 | Las direcciones web usan siempre UUID; los catálogos de estándar externo viajan por código dentro de los mensajes |
| D-14 | El alcance de sede limita dónde se actúa, no qué se ve: el stock es visible para toda la empresa |
| D-15 | Los catálogos de flota son del sistema, no de cada empresa: un modelo se carga una vez y sirve para todos los países |
| D-16 | La placa es una columna del vehículo, sin tabla de formatos: se normaliza, no se repite dentro de un país y se valida solo por longitud y caracteres, de 3 a 10 letras y dígitos |
| D-17 | Los catálogos de flota son tablas administrables aunque tengan pocas filas: un tipo de equipamiento, un tipo de vehículo o un modelo nuevos se agregan sin programar |
| D-18 | No se generan correlativos nuevos: el número del Excel se conserva solo como referencia de las unidades migradas (`vehicles.legacy_number`) |
| D-19 | Los estados, las transiciones permitidas y los motivos con su tolerancia son tablas, no listas fijas en el programa |
| D-20 | Cuando una unidad sale de la flota se registra su traspaso: la fecha, el motivo —fin de contrato, venta directa u otro— y a quién, los tres juntos (`transfer_date`, `transfer_reason` y `transfer_owner_name`); la propietaria en vigor se deduce de ese registro (D-223, D-239) |
| D-21 | La factura puede indicar su orden de compra, de forma opcional: con el vínculo lo pendiente se calcula. Cumplir la orden es manual, también con el vínculo (D-162) |
| D-22 | La línea de factura admite en la base un concepto que no es vehículo ni equipo (`purchase_invoice_items.concept`), pero la aplicación solo registra líneas de vehículo, en una factura de vehículos, y de equipo, en una de equipos (D-173, D-283) |
| D-23 | Solo existen notas de crédito. No se modelan notas de débito |
| D-24 | La tasa de impuesto se guarda en cada factura, no como constante: cambia por ley y difiere entre países |
| D-25 | Colaboradores y cuentas son tablas distintas: hay personal sin acceso al sistema, y el usuario del sistema no es una persona |
| D-27 | La brecha de días (§10.5) no se guarda: se recalcula siempre con la mejor información disponible; congelarla fijaría un número calculado sobre datos incompletos |
| D-28 | Los documentos del vehículo son una tabla con su archivo adjunto. Solo uno vigente por tipo; el anterior se conserva |
| D-29 | Las llaves llevan dos códigos: la etiqueta que asigna la empresa, única, y el serial de fábrica, que puede repetirse. El grupo es la caja donde se guarda |
| D-30 | El archivo de garantía mobiliaria actualiza la historia de cesiones, no la reemplaza: abre y cierra cesiones sin reescribir las anteriores |
| D-31 | La diferencia por inicial mide lo que Millennium no desembolsó porque el cliente pagó su inicial al concesionario. La calcula compras, en las unidades saldadas de un concesionario (D-197, D-236) |
| D-32 | Existe un registro público de cuentas (`POST /api/v1/authentication/sign-up`), habilitable por la variable de entorno `IAM_PUBLIC_SIGN_UP_ENABLED` y apagado por defecto; `GET /api/v1/authentication/sign-up/status` dice si está habilitado. Crea una cuenta activa, sin roles ni colaborador, con su correo y su contraseña, registrada por `SYSTEM` (§5.2). Apagado responde `403 ACCESS_DENIED`, y un correo que ya tiene cuenta responde `409` |
| D-33 | Las sesiones se guardan en el servidor y el navegador solo recibe una cookie `HttpOnly`. Se cierran por 2 horas de inactividad (D-127), a las 8 horas en cualquier caso, al cerrar sesión, al cambiar la contraseña (las demás) y al bloquear la cuenta (§5.12) |
| D-34 | El primer superadministrador lo crea la aplicación al arrancar, desde variables de entorno (`IAM_BOOTSTRAP_ADMIN_EMAIL` e `IAM_BOOTSTRAP_ADMIN_PASSWORD`) y con contraseña provisional; no la migración (§5.2) |
| D-35 | Las órdenes de compra se emiten con plantillas. Todas tienen los mismos campos, y lo que cambia de una a otra son sus valores; cada una se reconoce por su nombre y su serie, que no se repite en la empresa. Los datos del emisor se copian de la empresa al crear la plantilla y no se editan, y la Atención se copia de un colaborador de la empresa (D-134); el contacto de soporte es texto. La observación, el descuento por orden, el contacto del proveedor, las líneas que se retiran y los códigos de estado los fija D-132 (§9.2) |
| D-36 | Cada plantilla tiene su serie y cada serie su correlativo, que se reinicia cada año: `OC-LBT-2026-0001`. El número se asigna al crear la orden, con el año en la hora local del país de la empresa, y no se reutiliza (§9.2) |
| D-37 | Las líneas de una orden de compra admiten conceptos que no son vehículos ni equipos: las órdenes de taller no compran modelos (§9.2) |
| D-38 | La cuenta de una persona nace vinculada a su colaborador: un administrador da acceso a un colaborador ya registrado, creando su cuenta o vinculándolo a la que la persona ya tiene por otra empresa del grupo (D-58, D-82). Para tener un rol en una empresa, la cuenta debe estar vinculada a un colaborador activo de esa empresa (`ROLE_ASSIGNMENT_EMPLOYEE_REQUIRED`); al registrar su salida se retiran esos roles, y si no le queda ningún colaborador activo la cuenta se bloquea (D-60). Quedan sin colaborador `SYSTEM`, que no es una persona; el primer superadministrador, que hasta vincularse a su perfil configura el sistema pero no puede dar acceso; la cuenta del registro público, que nace sin roles (D-32); y la que se desvincula de su único colaborador, hasta que un superadministrador la vincula de nuevo (D-82) (§5.2, §5.3) |
| D-39 | Vocabulario: **rol** es el conjunto de permisos de una cuenta; **puesto**, el trabajo del colaborador, informativo; **perfil**, sus datos personales. El documento no usa "cargo" (§5.1) |
| D-40 | Fechas: los momentos son `TIMESTAMPTZ` en UTC (`_at`), las fechas de calendario `DATE` (`_date`) y los períodos rangos con fin excluido. Todo intercambio usa ISO 8601, con los momentos en UTC; en una hoja de cálculo exportada, los momentos van en una sola zona nombrada en el encabezado (D-49); "hoy" se calcula en la zona de la sede, o del país de la empresa, o `America/Lima`; las zonas son nombres IANA de una región, como `America/Lima`, nunca un desfase fijo ni un alias sin continente; `dd/mm/aaaa` solo en pantalla (§2.6) |
| D-41 | Un rol se retira con uno de cuatro motivos: `retiro`, `caducidad`, `baja_colaborador` o `baja_cuenta` (§5.7) |
| D-42 | Las columnas de registro las llena el sistema: `created_at` y `updated_at` al guardar, y `created_by` y `updated_by` con la cuenta de la sesión. Cuando no hay sesión —el registro público, el arranque— el proceso registra a `SYSTEM` de forma explícita; el sistema nunca lo supone, para que un cambio que perdió su sesión por error no quede a nombre de nadie. Solo las llevan las tablas cuyo cuadro las pide: seis tablas del bloque 1 —`currencies`, `countries`, `geo_division_levels`, `geo_divisions`, `addresses` y `tax_id_types`— registran fechas pero no autor (§2.2) |
| D-43 | Los catálogos generales —monedas, tipos de cambio, países, divisiones territoriales, tipos de documento tributario— se leen con `catalogos.ver`, que la semilla da a los siete roles del sistema, porque toda pantalla con un selector los necesita. Tener sesión sin un permiso no alcanza. Los escriben solo los permisos de escritura de `catalogos`, que se marcan solo en roles de alcance sistema (D-150) (§5.2, §5.6) |
| D-44 | Los tipos de documento tributario son localización del país: pertenecen al bloque 1 y al contexto `location`, junto con los escalones y las divisiones territoriales. Los ERP que operan en varios países los tratan igual. Llevan `is_active` y fechas, sin autor (§4.7) |
| D-45 | Los escalones territoriales forman parte del país: se guardan y se validan con él. Se declaran en orden, sin saltos, y no se borran ni se retiran; solo se corrige su nombre (§4.4) |
| D-46 | Los tipos de cambio se guardan por día y por país, en `exchange_rates` (§4.8), y se cargan a mano (D-148) |
| D-47 | Los dos códigos ISO de un país nombran un mismo país de ISO 3166. Se corrigen mientras el país no tenga escalones, direcciones, tipos de documento tributario ni tasas de cambio, lo que también excluye divisiones y empresas; desde entonces quedan fijos (`COUNTRY_ISO_CODES_LOCKED`). `location` lo decide sin consultar a `organization`: las direcciones del país las cuenta con una elevación a `SYSTEM`. Es la única excepción con nombre a la regla de que los códigos de normas externas no se editan; extenderla requiere una decisión nueva (§2.4, §4.2, §4.8, D-48) |
| D-48 | El `code` de un catálogo queda fijo desde que algo lo usa: uno propio se corrige mientras nada dependa de él, y los de normas externas no se editan nunca. La única excepción son los dos códigos ISO del país (D-47), que se validan contra ISO 3166 y se corrigen mientras el país no tenga nada colgado. Extenderla a otro código externo —moneda, sigla, ubigeo— requiere una decisión nueva: la moneda, por ejemplo, la usa la empresa como moneda funcional aunque sea de otro país, y `location` no puede saberlo sin consultar a otro contexto (§2.2, §2.4) |
| D-49 | En una hoja de cálculo exportada, la fecha es una celda de fecha con formato `AAAA-MM-DD` y el momento una celda de fecha y hora con formato `AAAA-MM-DD hh:mm:ss`, en una sola zona por archivo, nombrada en el encabezado de la columna. La zona sale de la regla de "hoy" aplicada al alcance de la exportación: la sede, si no el país de la empresa, si no `America/Lima`. Los archivos para otros sistemas usan ISO 8601 con los momentos en UTC y `Z` (§2.6) |
| D-50 | La sede no lleva tipo: ninguna regla ni reporte depende de la función del local, y la clase de lugar ya la dice `locations.location_type` (D-6) (§6.4) |
| D-51 | El `public_id` sale por las direcciones web y las integraciones por API. Los archivos que genera el sistema llevan códigos de negocio y nombres, nunca el `id` interno ni el `public_id`. Excepción: un archivo diseñado para editarse y volver a subirse con el fin de actualizar registros existentes lleva además el `public_id` como llave estable. El criterio es el uso de ida y vuelta, no quién recibe el archivo (§2.4) |
| D-53 | La división de una dirección es obligatoria cuando el país de la dirección tiene sus divisiones cargadas (`ADDRESS_DIVISION_REQUIRED`); solo puede faltar en un país que no las tiene (§4.6) |
| D-54 | `geo_divisions.parent_level` es una columna que calcula la base (el escalón menos uno) y no guarda un dato del negocio: existe solo para que la llave hacia la división superior incluya su escalón (§4.5). Es `STORED` y no `VIRTUAL` porque PostgreSQL 18 no admite una columna virtual en una llave foránea; como la calcula la base, no se desincroniza. Es una de las excepciones con nombre a la regla de no guardar lo derivable (§2.2). La aplicación nunca la escribe |
| D-55 | Existe un administrador de accesos para todo el grupo: el rol `ADMIN_ACCESOS`, del sistema y de alcance sistema, que da acceso a los colaboradores, asigna y retira roles, bloquea cuentas y restablece contraseñas en todas las empresas, y por eso las ve todas. Lo hace con sus siete permisos `seguridad.*`, que solo cuentan con alcance sistema (D-117, D-122). Pueden tenerlo varias personas. Tiene tres límites: nunca actúa sobre su propia cuenta (D-70); nunca otorga ni retira un rol reservado —entre ellos `SUPERADMIN`, `ADMIN_ACCESOS` y `ADMIN_EMPRESA`—, que otorga y retira solo un superadministrador; y nunca actúa sobre una cuenta protegida, la que tiene un rol reservado vigente, que solo administra un superadministrador (D-121). No se protege al último administrador de accesos, porque el superadministrador puede hacer todo lo que él hace (§5.5, §5.7, §5.9) |
| D-56 | El administrador de accesos asigna roles cuyos permisos no tiene, dentro de los límites de D-55, por el permiso `seguridad.asignar_roles_sin_tenerlos`, que tiene solo `ADMIN_ACCESOS` y no se marca en un rol propio (D-120). Es la única excepción a la regla 2 de §5.5; extenderla a otro rol requiere una decisión nueva (§5.5) |
| D-57 | Separación de funciones. El administrador de una empresa registra y modifica sus colaboradores y registra sus salidas y regresos; ve las cuentas de su empresa sin modificarlas, y no da acceso, no otorga ni retira roles, no bloquea cuentas ni restablece contraseñas. El administrador de accesos hace eso y no registra colaboradores, salidas ni regresos, para que nadie pueda inventar un colaborador y darle acceso. El superadministrador hace ambas cosas, además de las empresas y los catálogos. Cada función es un permiso `seguridad.*`, que la semilla reparte entre los tres roles como dice esta decisión (D-117), y la separación la sostienen los pares incompatibles, en los roles propios y en las cuentas (D-119). Todos actúan solo mientras su cuenta está vinculada a un colaborador activo —salvo la excepción del superadministrador sin vincular (D-89, D-122)—, y ninguno actúa sobre lo suyo (D-70) (§2.5, §5.2, §5.3, §5.4, §5.7) |
| D-58 | Dar acceso crea la cuenta del colaborador o la vincula a la cuenta que la persona ya tiene por otra empresa del grupo; nunca cambia los roles ni la contraseña de una cuenta existente, y vincularla no envía nada. La cuenta nueva nace pendiente de activación, con una contraseña que nadie conoce: la persona la activa con un código de seis dígitos que le llega al correo y con el número de su documento de identidad, y elige ahí su contraseña (D-255, D-258). Lo hacen el superadministrador y el administrador de accesos, este en cualquier empresa salvo con una cuenta protegida (D-55). La única cuenta que se vincula a sí misma es la del primer superadministrador, mientras no tiene un colaborador activo (D-70). Vincular una cuenta cerrada por una salida cierra su `baja` (§5.3, §5.4) |
| D-59 | Ningún rol reservado se limita a una marca ni a un área (D-121): `ADMIN_EMPRESA`, uno de ellos, alcanza a la empresa entera, porque administrar una empresa es administrarla toda (`ROLE_ASSIGNMENT_BRAND_NOT_ALLOWED`, `ROLE_ASSIGNMENT_AREA_NOT_ALLOWED`). Lo valida la aplicación, porque la base no ve el rol en la fila de la asignación. Los demás roles de empresa y de sede sí pueden limitarse a una marca (§5.7) |
| D-60 | La fecha de salida de un colaborador no puede ser posterior a hoy, calculado en la zona de su sede o, sin sede, en la del país de su empresa (§2.6): la salida se registra cuando ocurre. La salida siempre quita el acceso, también el de una cuenta protegida: retira los roles de esa empresa (`baja_colaborador`) y, si era el último colaborador activo, cierra la cuenta desde ese momento —`baja`, salvo que ya haya una en curso; `baja_cuenta`; sesiones cerradas—, termina las vacaciones o la licencia en curso, cancela los bloqueos programados de la línea laboral y no toca los bloqueos por seguridad. Su único freno es la protección del último superadministrador (§5.9). La fecha del regreso no es anterior a la de salida ni posterior a hoy, calculado igual. El regreso cierra solo la `baja`, y los roles no vuelven solos (§5.3, §5.4, §5.9) |
| D-61 | Un bloqueo de cuenta empieza ahora o en el futuro, nunca en el pasado. Se cierra siempre en el momento en que alguien lo cierra, sin fecha elegida: uno en curso termina ahí; uno programado queda cancelado, conserva su período, registra quién y cuándo, y deja de contar. Uno terminado, levantado o cancelado no se vuelve a cerrar (§5.4) |
| D-62 | Los bloqueos de cuenta corren en dos líneas de tiempo: la laboral —`vacaciones`, `licencia`, `baja`— y la de `seguridad`. Dentro de una línea no se cruzan, incluso en el pasado; entre líneas sí. Basta un bloqueo en curso de cualquier línea para que la cuenta no entre. La salida y el regreso no tocan la línea de seguridad (§5.4) |
| D-63 | Un superadministrador o el administrador de accesos puede restablecer la contraseña de otra cuenta: la contraseña anterior deja de valer, se cierran todas las sesiones de esa cuenta y se envía a su correo un enlace de un solo uso (D-243); la cuenta queda obligada a elegir su contraseña hasta usarlo. Nadie restablece así la suya, la de `SYSTEM` no se restablece, el administrador de accesos no la restablece a una cuenta protegida, y una cuenta que espera su activación no se restablece: se le reenvía el código (D-258) (§5.4, §5.12) |
| D-64 | Un proceso automático cierra las asignaciones vencidas con su caducidad como fecha de retiro y motivo `caducidad`. El acceso deja de valer exactamente al caducar, sin esperar al proceso (§5.8) |
| D-65 | La protección del último superadministrador mira hacia adelante: una operación que le quita o le quitará el rol a una cuenta —retirarlo, bloquearla ahora o con un bloqueo programado, registrar la salida que la cierra o desvincularla de su último colaborador activo (D-82)— procede solo si otra cuenta queda como superadministradora duradera: con el rol vigente y sin caducidad, y sin bloqueos en curso ni programados. Esas operaciones se hacen de a una, para que dos solicitudes simultáneas no dejen al sistema sin ninguno (§5.9) |
| D-66 | La frontera entre empresas la defiende también la base: Row Level Security, habilitada y forzada en toda tabla con `company_id` y en `companies`. La aplicación usa una cuenta de base que no es dueña de nada y fija el alcance al comenzar cada transacción; sin alcance no se ve nada. Los roles de alcance sistema, el arranque y los procesos automáticos actúan con alcance `SYSTEM` explícito (§2.5) |
| D-67 | Los bloqueos de cuenta impiden el cruce con una exclusión `EXCLUDE USING gist` con condición: un bloqueo cancelado no cuenta, y la línea de tiempo que se compara se deduce del motivo y no se guarda (§2.2, §5.4) |
| D-68 | La matriz de permisos (§5.6) acota también lo que lee un rol de alcance sistema: el superadministrador y el administrador de accesos leen los datos de las empresas por los permisos que tienen, como cualquier otro rol (§3) |
| D-69 | La `baja` es de la salida: la abre solo el sistema, al registrar la salida del último colaborador activo de la cuenta o al desvincular la cuenta de él, que funciona como una salida (D-82), y la cierran solo el regreso o un nuevo acceso que vincula la cuenta. Nadie la abre ni la cierra a mano: los bloqueos que se registran a mano son por vacaciones, licencia o seguridad. Así una cuenta nunca queda dada de baja mientras su colaborador sigue activo (§5.4, §5.9) |
| D-70 | Nadie actúa sobre lo suyo. Ninguna cuenta, tampoco la de un superadministrador, se otorga ni se retira roles, se bloquea, levanta sus bloqueos ni se restablece la contraseña por las operaciones de administración: cambiar la propia contraseña tiene su operación. Nadie registra su propia salida ni su propio regreso, ni cambia los permisos de un rol que tiene vigente (D-122). La única cuenta que se vincula a sí misma es la del primer superadministrador, mientras no tiene un colaborador activo (§5.2, §5.3, §5.4, §5.5, §5.7) |
| D-72 | Un rol reservado, el que hace protegida una cuenta (D-121), se otorga solo a una cuenta que ya eligió su propia contraseña —no a una que espera su activación ni a una que debe elegirla después de un restablecimiento—, para que quien la entregó nunca termine con una cuenta privilegiada en sus manos; si no, `422 ROLE_ASSIGNMENT_TEMPORARY_PASSWORD`. El primer superadministrador no se otorga así: lo crea el arranque (§5.2, §5.4, §5.7) |
| D-73 | Los siete catálogos del bloque 4 con identidad propia —`vehicle_types`, `vehicle_brands`, `vehicle_models`, `colors`, `equipment_types`, `equipment_brands` y `equipment_models`— registran fechas pero no autor, como los del bloque 1: son catálogos generales (D-42) (§7) |
| D-74 | Un código que lee una regla del programa cuenta como algo que lo usa (D-48): queda fijo desde la semilla que lo crea. En `equipment_types` son `GPS` y `PANTALLA`, porque los reconocen por su código la pantalla de fábrica, la telemetría del GPS, la carga inicial y los reportes (§7.5); dónde aplica cada equipo y cuál exige la habilitación no lo dice su código, sino la configuración de `fleet` (D-260); en `vehicle_document_types`, `TIVE`, que leen las reglas de la placa, del impuesto vehicular y de la habilitación (D-139; §11.1, §11.7, §11.9). El código de cualquier otro equipo se corrige mientras ninguna instalación lo use, y desde la primera queda fijo (D-282); el de cualquier otro tipo de documento del vehículo, desde su primer documento. La API rechaza la corrección y responde si el código todavía se puede corregir, para que la pantalla bloquee el campo (§2.4) |
| D-75 | El dígito de control lo calcula `location` según la sigla del tipo dentro de su país y lo ofrece por su fachada. Existe un solo cálculo: el del RUC de Perú, con el módulo 11 de SUNAT (pesos 5, 4, 3, 2, 7, 6, 5, 4, 3, 2). Un tipo con dígito de control cuyo cálculo no existe —el NIT, el RFC y la CURP— acepta sus números sin verificar. Lo aplica quien guarda el número: `organization` en empresas y colaboradores, y `procurement` en proveedores. El emisor de una plantilla es una copia del documento de su empresa, ya verificado, y no se verifica de nuevo (D-134). Se verifica al crear el registro y cuando cambian el número o el tipo; los números ya guardados siguen siendo válidos (§4.7, §6.2) |
| D-76 | El DNI de Perú no lleva dígito de control: sus 8 dígitos no traen uno dentro. El carácter de verificación que va impreso en el documento es aparte y no se guarda (§4.7) |
| D-77 | La lista oficial de divisiones de Perú es la edición 2022 del INEI. Un distrito creado por ley después entra activo con su propia migración en cuanto el INEI o SUNAT publican su código, y el distrito del que se separó sigue activo; hasta entonces no se puede elegir. Es el caso de Santa Rosa de Loreto (Ley 32403), que no tiene código publicado. La lista oficial se carga solo por migración: la aplicación nunca la vuelve a cargar (§4.5, D-2) |
| D-78 | La longitud de un tipo de documento tributario, cuando la declara, va de 1 a 20: lo que caben las columnas que guardan los números (`companies.tax_id`, `employees.document_number`, `suppliers.tax_id` y `purchase_order_templates.issuer_tax_id`). Una longitud mayor declararía un tipo que ningún número puede cumplir (§4.7) |
| D-79 | Las ubicaciones siguen D-8 como las empresas y las sedes: corregir modifica la dirección y mudarse crea una nueva. La dirección de una ubicación cambia solo por su propia operación, como la de una sede, y al cambiarla la pantalla pregunta cuál de las dos es. Vale para las ubicaciones de terceros; una propia usa la dirección de su sede. Una ubicación no pasa de propia a terceros ni al revés: es otro lugar, así que la anterior se desactiva y se crea una nueva (§4.6, §6.5) |
| D-80 | La tabla de direcciones guarda también direcciones de terceros de cada empresa, como las de los proveedores, así que la frontera entre empresas la defiende también la base (D-66). Se acota por el país de la dirección, con una rama `SYSTEM` (`access_scope_reaches_country`, D-134): con una empresa por país (D-5) y proveedores locales (D-133) equivale a acotar por empresa, sin columna nueva. Es la excepción anotada a la regla de `company_id` (§2.5) |
| D-81 | `roles.company_id` distingue los roles propios de una empresa; los del sistema y los generales lo tienen vacío. Un rol propio de una empresa existe para marcarle permisos en la matriz (D-68). Quién los crea y la unicidad del código por empresa los fija D-98 (§3, §5.5) |
| D-82 | Dar acceso vincula un colaborador a una cuenta que ya existe cuando esa cuenta pertenece a un colaborador de otra empresa del grupo con la misma sigla de documento y el mismo número. Se compara la sigla del tipo y no el tipo, porque los tipos son de cada país y cada empresa es de un país (D-5). Si no coinciden, solo un superadministrador vincula la cuenta, después de ver el nombre, el documento y la empresa del colaborador que ya la tiene y de confirmar que es la misma persona; la confirmación queda registrada con quién la dio, cuándo y qué colaborador tenía la cuenta. Una cuenta que existe sin ningún colaborador también la vincula solo un superadministrador, que ve que no tiene titulares y confirma. La confirmación vale para los titulares que vio: si cambiaron antes de confirmar, no se vincula y se le muestran los de ahora para que confirme de nuevo. A cualquier otro se le rechaza. La excepción es el primer superadministrador, que se vincula a sí mismo sin colaborador con el cual comparar (D-70). Un vínculo equivocado lo corrige solo un superadministrador con la desvinculación, que funciona como una salida: retira los roles de la cuenta en esa empresa con motivo `retiro` y, si no le queda ningún colaborador activo, la cierra como D-60, con la protección del último superadministrador (D-65); pasa por la misma guardia que las demás operaciones de cuenta. Confirmar el vínculo y desvincular son los permisos `seguridad.confirmar_vinculo` y `seguridad.desvincular_cuentas`, que tiene solo el superadministrador y no se marcan en un rol propio (D-117, D-122). Cada vínculo confirmado y cada desvinculación dejan una fila en `employee_account_link_events`, escrita en la misma operación que el cambio y que nunca se edita ni se borra; un vínculo confirmado guarda además los titulares que confirmó el superadministrador, una lista vacía si la cuenta no tenía. Esas filas las leen solo el superadministrador y los procesos automáticos, porque guardan datos de personas de otras empresas (§2.5, §5.3, §5.4, §5.7, §5.9, D-38, D-58, D-69) |
| D-84 | A una empresa, una sede o una marca inactiva no se le cuelga nada nuevo: ni sedes, marcas, ubicaciones o colaboradores bajo una empresa inactiva, ni colaboradores o ubicaciones propias en una sede inactiva, ni asignaciones de rol sobre una empresa, una sede o una marca inactivas. Lo que ya apuntaba a ella sigue siendo válido y se sigue modificando mientras ese vínculo no cambie, el mismo criterio que con las monedas y los tipos de documento desactivados (§4.1, §4.7, §5.3, §5.7, §6.2 a §6.5) |
| D-85 | El superadministrador corrige el tipo y el número del documento tributario de una empresa, y la corrección se verifica de nuevo: un tipo del país de la empresa que aplique a empresas, la longitud, el dígito de control y que el número no se repita en el país. El país de una empresa no cambia (§6.2) |
| D-86 | La normalización `TRIM` + `UPPER` sin guiones, espacios ni puntos es de los identificadores que fija una norma externa: documentos tributarios y de identidad, placas, códigos de ubigeo. Los códigos propios, como el de una sede o el de una ubicación, se normalizan solo con `TRIM` + `UPPER` y conservan sus guiones (§2.2) |
| D-87 | La caducidad de una asignación de rol es un momento. Cuando la pantalla elige un día, el acceso caduca al empezar el día siguiente en la zona de la empresa, o en `America/Lima` para una asignación de alcance sistema, como el fin excluido de los períodos `[inicio, fin)` de D-40 (§5.7) |
| D-88 | La fecha de ingreso de un colaborador no puede ser posterior a hoy, calculado en la zona de su sede o, sin sede, en la del país de su empresa, igual que la salida y el regreso (D-60). Vale al registrarlo y al modificarlo (§5.3) |
| D-89 | El superadministrador sin colaborador vinculado registra y modifica colaboradores, porque tiene que crear el suyo, pero no registra salidas ni regresos hasta vincularse, como no da acceso ni otorga roles. Así matiza D-57, que pide la cuenta vinculada a un colaborador activo para administrar colaboradores. En los permisos (D-122): registrar colaboradores no exige al actor un colaborador, y quien tiene `seguridad.dar_acceso` con alcance sistema —en la semilla, solo el superadministrador— vincula su propia cuenta mientras no tiene un colaborador activo (§5.2, §5.3, §5.9) |
| D-90 | Una sede tiene a lo sumo una ubicación propia (`sede_propia`), activa o inactiva, para que "¿dónde está?" tenga una sola respuesta para lo que está en ella. Si la de una sede se desactivó, se reactiva en vez de crear otra, y conserva el historial de sus vehículos. No se reactiva mientras su sede siga inactiva: primero se reactiva la sede y después su ubicación, como D-84 (§6.5) |
| D-91 | La longitud de un número de documento, como su dígito de control (D-75), se verifica al crear el registro y cuando cambian el número o el tipo. Un número que no cambia no se vuelve a medir al editar el registro, aunque la longitud del tipo se haya corregido después (§4.7, §6.2) |
| D-92 | El colaborador vive en `organization`. El bloque 3b se reparte así: `employees` y `employee_tenure_periods` son de `organization`; `user_roles` y `employee_account_link_events` son de `iam`, igual que `user_access_suspensions` y el resto del bloque 2 (§3) |
| D-93 | El documento, el teléfono y la foto de un colaborador son datos personales: los leen, con la exportación de los colaboradores, solo las cuentas de alcance global —en la semilla, el superadministrador y el administrador de accesos— y la que administra su empresa. Un rol de empresa o de sede que no la administra lee la fila sin ellos. Cada rol lo lee por los permisos que fija D-105 (§5.3) |
| D-94 | Reactivar es volver a colgar (D-84): una sede, una marca o una ubicación se reactivan solo con su empresa activa, y un colaborador regresa solo a una empresa activa y, si tiene sede, a una sede activa, porque el regreso le devuelve la cuenta. Primero se reactiva la empresa y después lo que cuelga de ella, como D-90 con la sede. Desactivar no espera a nada (§5.3, §6.2 a §6.5) |
| D-95 | La matriz de permisos por rol está en §5.6: los permisos del catálogo, en `<módulo>.<acción>`, y lo que incluye cada uno de los siete roles del sistema. Toda operación de negocio y toda lectura de datos exigen un permiso, también las cuentas, los accesos, los colaboradores y los roles (D-117; §5.8 regla 7). El catálogo de permisos lo escriben solo las migraciones, y ningún contexto distinto de `iam` escribe `permissions` ni `role_permissions` (§5.6, §5.8) |
| D-96 | `role_permissions` conserva la historia: cada permiso que un rol incluye lleva quién lo marcó y cuándo, y quién lo desmarcó y cuándo; nada se borra, y un rol incluye un permiso a lo sumo una vez mientras está vigente (§5.6) |
| D-97 | Los roles del sistema no se renombran ni se desactivan: su nombre y su estado los fijan las migraciones. El superadministrador sí cambia los permisos de uno que él no tiene vigente (D-131), y un rol propio puede nacer como copia exacta de uno del sistema, salvo de `SUPERADMIN` y `ADMIN_ACCESOS` (D-124). `roles.is_active` existe: un rol propio inactivo no se otorga y sus asignaciones vigentes siguen válidas (§5.5) |
| D-98 | Los roles propios de una empresa los crea quien tiene `seguridad.crear_roles` con alcance sistema —en la semilla, solo el superadministrador—, eligiendo la empresa al crearlos, y los lee quien tiene `seguridad.ver_roles` donde actúa: el administrador de empresa y el de accesos los leen (D-122, D-123). El código es único dentro de cada empresa y entre los generales, nunca el de un rol del sistema; un rol de una empresa no se asigna en otra ni es de alcance sistema (§5.5) |
| D-99 | El permiso dice qué y la asignación dice dónde, también al leer: una lectura de recursos de empresa se filtra por el permiso y el alcance de la asignación que lo trae; la frontera entre empresas de D-66 queda como piso. Un rol de sede lee toda su empresa (D-14) y actúa solo en su sede (§5.8 regla 6) |
| D-100 | Cada camino de estado nombra el permiso que exige (`status_change_reasons.requires_permission_id`); un camino sin permiso propio exige `stock.cambiar_estado`. Quién recorre cada camino es un dato, como los caminos (D-19), y lo mantiene solo el superadministrador con `catalogos.crear_estados`, `editar_estados` y `desactivar_estados` (D-130). Con los caminos de ejemplo de §8.3: habilitar, vender, entregar, atender en taller y recuperar (§5.6, §8.3). Los tipos de documento del vehículo tienen sus propios permisos (D-139) |
| D-101 | Un rol de sede actúa sobre las unidades que están en la ubicación propia de su sede; las que están en una ubicación de terceros, o sin ubicación, las tocan los roles de empresa. `locations.branch_id` es solo de las ubicaciones propias (§2.5, §6.5). **Excepción:** ceder una unidad a un fondo y cerrar la cesión no siguen la sede: los hace una asignación de toda la empresa o de la marca de la unidad, porque son actos financieros de la empresa (§12.2, D-134) |
| D-102 | La marca de una asignación acota lo que se ve y lo que se toca de los datos que pertenecen a una marca, aplicada en el código y no en la base; un rol de empresa sin marca ve todas. Los vehículos son el primer dato con marca. El área de una asignación acota igual los documentos de compras y lo que muestra sus datos —el costo de compra de las unidades y de los equipos, el reporte de stock y la bitácora—, preguntada junto con la marca en una misma asignación (D-287, D-288) (§2.5, §5.7) |
| D-103 | El tipo de cambio lo registran y lo corrigen solo roles de alcance sistema: `exchange_rates` no tiene empresa y una tasa sirve a todo el sistema, así que un rol de empresa no podría acotarse. La semilla da `catalogos.registrar_tipo_cambio` y `catalogos.corregir_tipo_cambio` al superadministrador, y la persona de Contabilidad que carga las tasas los recibe por un rol propio general, de alcance sistema (D-149); marcarlos en un rol de empresa se rechaza (D-150) (§4.8) |
| D-104 | Una unidad se anula por dos vías: como consecuencia de una nota de crédito con el motivo «anulación de unidad» que deja su valor en cero, gobernada por `compras.registrar_nota_credito` (D-191), o por acción explícita, que exige `stock.anular_vehiculo` y el candado de §9.6. Ninguna de las dos anula una unidad con una cesión abierta a un fondo (D-182) ni una que se firmó o se entregó a un cliente (D-250). Anular su factura no anula la unidad: la deja sin factura vigente (D-161) (§8.1, §9.6) |
| D-105 | Lo que cada rol ve de los colaboradores (D-93): la fila sin sus datos personales —nombre, puesto, sede, fechas de ingreso y salida, si está activo y si tiene cuenta— la lee cualquier rol con `configuracion.ver_colaboradores`, que la semilla da a los siete, para los selectores y los nombres de autor; el documento, el teléfono, la foto y la exportación, solo con `configuracion.ver_datos_personales_colaboradores`, que tienen los dos roles globales y el administrador de la empresa. El campo que no se puede ver no viaja (§2.5, §5.3). **Excepción:** el PDF de una orden de compra enviada es una sola copia fiel, con el teléfono de Atención, para todo el que lee la orden: el documento ya salió hacia el proveedor con ese dato, así que ocultarlo adentro no protege nada, y lo que recibe el proveedor no depende de quién pulsó «Enviar» (§9.2, D-134). El borrador sigue la regla: lleva el teléfono solo para quien ve los datos personales. La bitácora también: el cambio del teléfono de Atención de una plantilla se registra para todo el que lee la bitácora, y su valor solo viaja a quien ve los datos personales de los colaboradores en la empresa de la plantilla (§13.1) |
| D-106 | Todo documento que sale del sistema —una hoja de cálculo, un PDF u otro formato— lo genera el backend, y el frontend lo descarga. Un pedido igual —el mismo tipo, formato, criterios, alcance efectivo, idioma, zona y versión de los datos— reutiliza el documento ya generado, o espera al que se está generando: nunca se genera dos veces. El estado de cada documento vive en PostgreSQL (`generated_documents`); sus archivos, en la base o en DigitalOcean Spaces, nunca en la memoria ni en el disco del proceso, porque en App Platform el disco es efímero y en cada despliegue conviven la instancia vieja y la nueva (§2.7; convenciones de la API, §8) |
| D-108 | No se crea un modelo de una marca inactiva ni de un tipo de vehículo inactivo, y no se registra una unidad cuyo modelo, marca o tipo estén inactivos. Lo retirado que un registro ya tiene se conserva al editarlo, como D-84 (§7.1 a §7.3, §8.1) |
| D-109 | El combustible de un modelo nuevo no se propone: nace vacío y se elige, y queda vacío cuando no se conoce (§7.3) |
| D-110 | El regreso automático escribe su fila del historial con un motivo del camino que recorre: el motivo automático reservado del camino que va del destino al estado configurado (`status_change_reasons.is_automatic`, código `REGRESO_AUTOMATICO`). Lo crea el sistema, no se ofrece a las personas y no se edita (§8.3, §8.4) |
| D-111 | `vehicle_status_history` y `vehicle_mileage_readings` llevan su `company_id`, obligatorio, aunque se pueda deducir de la unidad: se consultan por sí solas y acumulan volumen (§2.5). Su Row Level Security lo usa directamente, sin pasar por `vehicles`. La empresa de una unidad no cambia, así que la de sus filas nunca discrepa con la suya (§8.4, §8.5) |
| D-113 | `/vehicle-statuses` y `/status-change-reasons` son listas cortas sin página, una excepción a la regla de buscar y paginar en el servidor (convenciones de la API, §6.2). El criterio: un catálogo corto del sistema que se necesita entero para nombrar las referencias. Los caminos se filtran en el servidor con `?fromStatusId={id}` y `?origin=registration` |
| D-114 | Los códigos de error de un agregado llevan un solo prefijo, sin guion bajo interno: `VEHICLESTATUS_*` y `STATUSCHANGEREASON_*`, los que ya produce la fábrica de `*_NOT_FOUND`. Así cada agregado tiene un prefijo y no dos (convenciones de la API, §7.2) |
| D-115 | `allowedActions` de la unidad y `vehicleTypeLocked` del modelo son datos derivados del recurso, que calcula su dueño y nunca se guardan, como `isoCodesLocked` del país y `codeLocked` del tipo de equipamiento (convenciones de la API, §4.2). El kilometraje de la unidad (`currentMileage`) no es uno de ellos: es la última lectura (§2.2, §11.1) |
| D-116 | Las listas principales y los catálogos se exportan a una hoja de cálculo desde su propio endpoint, con el alcance de su permiso de lectura: también los tipos de vehículo, los modelos, los colores, los tipos de equipamiento, el inventario de unidades, los proveedores y los fondos (D-134). Las marcas de vehículo no se exportan por separado: la exportación de los modelos lleva su marca (D-136). El exportable de stock es otro documento (D-106, D-234; convenciones de la API, §8). No se exportan la lista de órdenes de compra, la de plantillas ni el inventario de equipos |
| D-117 | Seguridad se autoriza por permisos, como el resto del sistema: ninguna operación de las cuentas, los accesos, los colaboradores y los roles pide un rol, todas piden un permiso del módulo `seguridad`. Son dieciséis: `ver_cuentas`, `ver_roles`, `dar_acceso`, `registrar_colaboradores`, `modificar_colaboradores`, `registrar_salidas_y_regresos`, `crear_roles`, `editar_roles`, `desactivar_roles`, `marcar_permisos_de_roles`, `bloquear_cuentas`, `asignar_roles`, `restablecer_contrasenas`, `confirmar_vinculo`, `desvincular_cuentas` y `asignar_roles_sin_tenerlos`; `gestionar_colaboradores` y `gestionar_roles` siguen en el catálogo, retirados (D-130). La semilla da al superadministrador todos salvo `asignar_roles_sin_tenerlos`; al administrador de accesos, `ver_cuentas`, `ver_roles`, `dar_acceso`, `bloquear_cuentas`, `asignar_roles`, `restablecer_contrasenas` y `asignar_roles_sin_tenerlos`; y al administrador de empresa, `ver_cuentas`, `ver_roles`, `registrar_colaboradores`, `modificar_colaboradores` y `registrar_salidas_y_regresos`. `confirmar_vinculo` y `desvincular_cuentas` son solo del superadministrador, y `asignar_roles_sin_tenerlos` solo del administrador de accesos: ninguno de los tres se marca en un rol propio. Los límites sobre el destino —la propia cuenta, una cuenta protegida, `SYSTEM`, el último superadministrador— quedan fijos en el código (§5.6, §5.8) |
| D-118 | Cada permiso lleva su categoría (`permissions.category`), que ordena la matriz por lo que hace: `ver`, `crear`, `editar`, `gestionar` —crear, editar y desactivar un recurso en un solo permiso—, `desactivar_anular` o `acciones_especiales`. No hay "eliminar", porque nada se borra. Los `gestionar_*` de las primeras pantallas están retirados y partidos por acción (D-130); los de la habilitación —documentos, equipos y llaves— siguen vigentes como `gestionar`. La categoría es obligatoria y la trae cada permiso en su migración (§5.6) |
| D-119 | La separación de funciones se escribe como pares de permisos incompatibles, en `permission_incompatibilities`. Son veintiocho pares: cada uno de `seguridad.registrar_colaboradores`, `seguridad.modificar_colaboradores`, `seguridad.registrar_salidas_y_regresos` y el retirado `seguridad.gestionar_colaboradores` con cada uno de `dar_acceso`, `asignar_roles`, `bloquear_cuentas`, `restablecer_contrasenas`, `confirmar_vinculo`, `desvincular_cuentas` y `asignar_roles_sin_tenerlos` (D-130), para que quien registra a los colaboradores no sea también quien les da acceso. Un permiso retirado no autoriza nada y no cuenta en un par (D-134). Un rol propio nunca incluye las dos partes de un par. Una cuenta nunca las junta entre sus roles vigentes, en ninguna empresa; las asignaciones de `SUPERADMIN` quedan fuera de esa suma, porque el superadministrador hace las dos cosas (D-57). Se revisa al guardar un rol —también cuando editarlo haría que un titular junte un par, que se rechaza— y al asignarlo. Para que dos operaciones simultáneas no lo burlen, guardar un rol, asignar uno, restablecer una contraseña y otorgar un acceso toman un mismo candado de transacción, y guardar un rol bloquea además cada cuenta titular, en orden de identificador (§5.5 a §5.7) |
| D-120 | La excepción a la regla 2 de §5.5 que D-56 da al administrador de accesos es un permiso propio, `seguridad.asignar_roles_sin_tenerlos`. Lo tiene solo `ADMIN_ACCESOS` y no se marca en un rol propio, así que extenderla a otro rol sigue exigiendo una decisión nueva. Sus límites siguen siendo los de D-55, sobre los roles reservados de D-121 (§5.5, §5.6) |
| D-121 | Un rol es reservado por lo que incluye: lo es si incluye un permiso privilegiado, un `seguridad.*` de una categoría que no es `ver` (D-118); un permiso retirado también cuenta (D-134). Solo un superadministrador lo otorga y lo retira, y una cuenta que tiene uno vigente es protegida: solo la maneja un superadministrador. `SUPERADMIN`, `ADMIN_ACCESOS` y `ADMIN_EMPRESA` son reservados por lo que incluyen, y un rol propio con un permiso privilegiado también lo es. El superadministrador otorga cualquier rol; la regla 2 de §5.5 se aplica a los no reservados. Agregar o quitar un permiso privilegiado en un rol con titulares vigentes es solo del superadministrador. Volver reservado un rol se rechaza (`ROLE_RESERVED_HOLDERS_INVALID`) mientras alguno de sus titulares tenga una asignación acotada a una marca, una contraseña que todavía no eligió o una asignación que no otorgó un superadministrador: un rol reservado no se limita a una marca (D-59), va solo a una cuenta con contraseña propia (D-72) y lo otorga solo él (§5.5, §5.7) |
| D-122 | Dónde actúan los permisos de seguridad. Los once de accesos y roles —`dar_acceso`, `asignar_roles`, `asignar_roles_sin_tenerlos`, `bloquear_cuentas`, `restablecer_contrasenas`, `confirmar_vinculo`, `desvincular_cuentas`, `crear_roles`, `editar_roles`, `desactivar_roles` y `marcar_permisos_de_roles`— solo cuentan desde asignaciones de alcance sistema, y solo se marcan en roles de alcance `SYSTEM`, que por eso son generales; guardarlos o copiarlos en otro rol se rechaza (`ROLE_PERMISSION_REQUIRES_SYSTEM_SCOPE`), como los de escritura de los catálogos generales (D-150). `registrar_colaboradores`, `modificar_colaboradores` y `registrar_salidas_y_regresos` actúan en la empresa o la sede de su asignación: un colaborador sin sede exige actuar en toda la empresa, y un cambio de sede, en la de origen y en la de destino. `ver_cuentas` con alcance sistema lee todas las cuentas, y con una empresa, las de esa empresa, también al exportar. `ver_roles` lee los roles del sistema y los generales con cualquier asignación que lo traiga, y los de una empresa donde actúa. Las reglas 1 y 2 de §5.5 comparan, para un rol general, con lo que quien edita tiene por asignaciones de alcance sistema, y para un rol de la empresa C, con lo que actúa en toda C. Nadie cambia los permisos de un rol que tiene vigente (D-70). Las negativas conservan su código: `ACCESS_DENIED`, `OWN_ACCOUNT_FORBIDDEN`, `ACTOR_EMPLOYEE_REQUIRED` y `ACCOUNT_MANAGED_BY_SUPERADMIN`. La excepción de D-89: quien tiene `dar_acceso` con alcance sistema —en la semilla, solo el superadministrador— vincula su propia cuenta mientras no tiene un colaborador activo, y registrar colaboradores no exige al actor un colaborador. Desvincular pasa por la misma guardia que las demás operaciones de cuenta (D-82) (§5.3, §5.5, §5.8) |
| D-123 | Los roles propios los crean y los copian quien tiene `seguridad.crear_roles` con alcance sistema; los renombran, `editar_roles`; los activan y desactivan, `desactivar_roles`; y les marcan permisos, `marcar_permisos_de_roles`, los cuatro de alcance sistema (D-122, D-130). En la semilla los tiene solo el superadministrador. El código es único dentro de cada empresa y entre los generales, nunca el de un rol del sistema, y un rol de una empresa no se asigna en otra ni es de alcance sistema (D-98) (§5.5) |
| D-124 | Un rol propio se crea también a partir de otro, como copia exacta de sus permisos: "Crear rol propio a partir de este". La copia no se recorta; los permisos retirados no se copian (D-130). Si quien la hace no posee alguno de los permisos, se rechaza nombrando los que faltan (`ROLE_PERMISSIONS_NOT_HELD`); si junta un par, `ROLE_PERMISSIONS_INCOMPATIBLE` (D-119); y si el rol nuevo no es de alcance sistema y la copia trae alguno de los once de D-122 o un permiso que escribe un catálogo general (D-150), `ROLE_PERMISSION_REQUIRES_SYSTEM_SCOPE`. Copiar `SUPERADMIN` o `ADMIN_ACCESOS` siempre se rechaza —el primero junta pares; el segundo trae `asignar_roles_sin_tenerlos`, que nadie más posee—, y la pantalla lo dice antes de intentarlo. Así un rol del sistema se varía sin tocarlo (D-97) (§5.5) |
| D-125 | La plataforma de documentos es un módulo propio, `documents` (`ky.millennium.mobility.erp.documents`), dueño de `generated_documents` y `kept_files` y de lo que los gobierna: la generación única, el almacenamiento en la base o en Spaces, el vencimiento y las rutas `/documents/{id}` y `/documents/{id}/file`. No es parte de `shared`, porque tiene sus tablas, sus reglas y su vocabulario. Su contrato público es un solo paquete, `documents::acl` (`@NamedInterface("acl")`): la fachada `DocumentService`, que devuelve un tipo del contrato y nunca el agregado; `DocumentRequest`, el pedido; `DocumentSeeOther`, la respuesta `303`; `DocumentFormat`, `DocumentKind`, `DocumentScopes` y `DocumentContent`; y `KeptFileStore`, con que `procurement`, `fleet` e `imports` guardan y abren los archivos que no vencen: los de las plantillas, las órdenes enviadas, las facturas, las notas y los pagos, los de la habilitación y los de las cargas (D-189, D-215). No abre su dominio ni su API. No depende de ningún contexto (`allowedDependencies = {}`), y lo declaran los contextos que lo usan. En `shared` quedan los escritores genéricos de hojas de cálculo (`SpreadsheetExporter`, `SpreadsheetColumn`), que no saben de documentos, y las respuestas `410` y `503` del manejo de errores (§2.7, §3; convenciones de la API, §8) |
| D-126 | `GET /api/v1/permission-matrix` es una lista corta sin página: los permisos con su módulo y su categoría, los pares incompatibles y los roles que la sesión lee, cada uno con lo que incluye, para la pestaña Matriz de permisos de Seguridad › Roles y permisos. Es una tabla propia del frontend, fuera de `mm-data-manager`: módulos por roles, con su propio contenedor fijo, como lo registra DESIGN.md en su revisión 24 (convenciones de la API, §6.2; procesos y pantallas, apartado 3.2) |
| D-127 | La sesión se cierra por 2 horas de inactividad, y a las 8 horas desde que se abrió en cualquier caso (D-33). Una jornada con pausas largas en el patio o el taller no pierde el trabajo, y el tope de 8 horas protege la computadora compartida (§5.12) |
| D-128 | La versión de los datos de cada tabla que exporta un documento es la suma de sus 64 contadores en `data_versions`, una tabla técnica de `shared`. Los suben dos disparadores por sentencia en cada tabla versionada, uno después de insertar y otro después de actualizar, con su tabla de transición y solo si la sentencia cambió alguna fila; la casilla se sortea una vez por transacción y por tabla, y las sentencias siguientes de esa transacción la reutilizan. El aumento va en la transacción del cambio, así que una transacción que confirma tarde cambia la versión igual. La versión es global por tabla, no del alcance de quien pregunta: un cambio en una empresa cambia la que leen todas; es más conservadora, el documento se reutiliza un poco menos, y es correcta. Leer la versión cuesta lo mismo con cualquier volumen, mientras que leer las propias tablas bajo Row Level Security cuesta lo que crecen ellas. Queda un riesgo: dos transacciones que escriben dos tablas en orden opuesto se interbloquean en los contadores cuando cada una sorteó la casilla que tiene la otra, alrededor de una vez en 4 096. Lo mitiga `DeadlockRetry`, que reintenta una sola vez, en una transacción nueva, el servicio de comandos o el proceso programado que perdió un interbloqueo (`40P01`); por eso un servicio de comandos debe poder repetirse entero (§2.7; convenciones de la API, §8.3) |
| D-129 | La bitácora de cambios (`change_logs`, §13.1) es el módulo de la plataforma `audit`, que la escribe y la sirve: `GET /api/v1/change-logs`, con `bitacora.ver` y su alcance, y la pantalla Herramientas › Bitácora de cambios (`/change-log`). Los contextos anotan sus cambios por `ChangeLogCommandService`, de `audit::acl`, dentro de la transacción del cambio. `audit` no depende de ningún contexto ni lee sus tablas: resuelve sus referencias por puertos de `audit::acl` que implementa cada dueño. `AuditActorLookupPort`, que implementa `iam`, devuelve de cada cuenta de `changed_by` su identificador público y su nombre —el de su colaborador, que `iam` lee por la fachada de `organization` (`organization::acl`), nunca por SQL sobre `employees`, y `SYSTEM` para la cuenta de los procesos automáticos—; `AuditCompanyLookupPort`, que implementa `organization`, traduce la empresa y el área de cada fila entre su identificador público y el interno; y `ConfidentialChangeLogFieldsPort`, que implementan `fleet` y `procurement`, nombra los campos cuyos valores no ve cualquiera (D-262) (§13.1) |
| D-130 | Los permisos de una pantalla se parten por acción: crear, editar y desactivar (y, en roles, marcar permisos). Los ocho `gestionar_*` de las primeras pantallas —`catalogos.gestionar_generales`, `catalogos.gestionar_flota`, `catalogos.gestionar_estados`, `configuracion.gestionar_empresas`, `configuracion.gestionar_sedes_y_marcas`, `configuracion.gestionar_ubicaciones`, `seguridad.gestionar_colaboradores` y `seguridad.gestionar_roles`— están partidos en treinta y nueve códigos; `compras.gestionar_proveedores`, en tres: `crear_proveedores`, `editar_proveedores` y `desactivar_proveedores`; y `compras.gestionar_plantillas` y `compras.gestionar_ordenes`, en ocho: tres de plantillas (`crear_plantillas`, `editar_plantillas` y `desactivar_plantillas`) y cinco de órdenes (`crear_ordenes`, `editar_ordenes`, `enviar_ordenes`, `cumplir_ordenes` y `anular_ordenes`). Los gruesos siguen en `permissions`, retirados, para no reescribir la historia de `role_permissions`: ninguna ruta los pide, y `GET /permissions` y `GET /permission-matrix` no los ofrecen. Un rol que guarda sus permisos conserva los retirados que ya tenía, porque la matriz no los muestra; la copia de un rol no los lleva. Un retirado no autoriza nada ni cuenta en los pares de D-119, y sí cuenta en la reserva del rol (D-121) y en el alcance sistema de D-122 (D-134). En la semilla ningún rol tiene vigente un permiso retirado; el superadministrador tiene los treinta y nueve, y el administrador de empresa, `registrar_colaboradores` y `modificar_colaboradores`; en compras, el superadministrador y el administrador de empresa tienen los ocho, Operaciones los cinco de órdenes y Contabilidad ninguno. Crear, copiar, renombrar, activar o desactivar y marcar permisos de un rol son cuatro permisos de alcance sistema (`crear_roles`, `editar_roles`, `desactivar_roles` y `marcar_permisos_de_roles`; D-122, D-123). `registrar_colaboradores` y `modificar_colaboradores` entran en los mismos pares que `gestionar_colaboradores` (D-119): veintiocho pares. No hay pares incompatibles en compras. Exportar pide el permiso de lectura. Los escalones de un país no se desactivan (D-45): declararlos y corregirlos es `editar_paises`; activar o desactivar una división o un documento tributario es `desactivar_paises` (§5.6) |
| D-131 | El superadministrador cambia los permisos de un rol del sistema que él no tiene vigente, en la misma matriz y con las mismas reglas que un rol propio: solo marca lo que tiene, no junta un par incompatible y no se agranda por un rol que ya tiene (D-70). El nombre y el estado de ese rol siguen fijos (D-97). Quien no es superadministrador los ve en solo lectura (§5.5, §5.6) |
| D-132 | Plantillas y órdenes de compra: la observación (`observation`) es texto de la plantilla, distinta de `special_instructions`; `has_discount_column` se decide en cada orden al crear o editar el borrador; una línea activa lleva `discount_rate` (0 a 1) solo cuando la columna está encendida y el total de la línea no se guarda; `supplier_contact_id` es opcional y de ese proveedor; una línea retirada del borrador queda `is_active = false` y no se borra; `purchase_order_items.company_id` se copia de la orden (como D-111); en el PDF, un vehículo imprime `{marca} {modelo}, AÑO {año}` (D-135) y un concepto imprime `concept`; Envío y Otro se imprimen en blanco y no se guardan; el estado guardado es `BORRADOR`, `ENVIADA`, `CUMPLIDA` o `ANULADA` (§9.2; D-35) |
| D-133 | Proveedores, plantillas y fondos. El fondo lleva `created_at` y `updated_at` (§12.1). La cesión lleva su `company_id`, copiado de la unidad, con llaves compuestas hacia la unidad y el fondo para que la base no admita un fondo de otra empresa, y su Row Level Security lo usa directo, como D-111 (§12.2); su `import_batch_id` apunta al lote de la carga de garantía mobiliaria (D-209). Solo se registran proveedores locales, con el domicilio en el país de la empresa (§9.1). El proveedor y su contacto no se guardan en la plantilla: se eligen al emitir la orden (§9.2). Los permisos de fondos están partidos como su pantalla (D-130): `fondos.crear_fondos`, `fondos.editar_fondos` y `fondos.desactivar_fondos` para el superadministrador y el administrador de la empresa; no existe un `fondos.gestionar_fondos`. `fund_type` es una lista cerrada en minúsculas, como toda lista cerrada del sistema |
| D-134 | Reglas de proveedores, plantillas, órdenes y fondos que D-133 no recoge. **Emisor:** se copia de la empresa al crear la plantilla, con su domicilio como copia fiel —la misma división, aunque esté inactiva—, y no se edita; el alta y la edición ignoran el emisor que llegue en el pedido y la respuesta devuelve la copia (§9.2; D-35, D-75). **Atención:** se copia del colaborador; `attention_email` queda vacío (D-140). **PDF enviado:** una sola copia fiel con el teléfono de Atención para todo el que lee la orden, excepción a D-105 (§9.2). **Archivos de la plantilla:** se guardan bajo una llave de su contenido (SHA-256), escrita antes de confirmar y apuntada al confirmar; `sent.pdf` es la única llave fija (§2.7). Una imagen admite a lo sumo 4096 píxeles por lado y 16 megapíxeles, leídos de su encabezado antes de decodificarla (§9.2). **Direcciones:** se acotan por el país de la dirección, con rama `SYSTEM`, como excepción a la regla de `company_id`: una dirección de una empresa, una sede, una ubicación, un proveedor o un emisor está en el país de su empresa (§2.5, §4.6; D-80). El domicilio de un proveedor es una fila propia (`suppliers_address_id_uq`). **Quién escribe:** un proveedor, un fondo y una plantilla general los escribe solo una asignación de toda la empresa y sin marca; ceder una unidad y cerrar la cesión, una de toda la empresa o de la marca de la unidad, nunca la de la sede, como excepción a D-101 (§2.5, §12.2). **Escribir exige leer:** las pantallas y lecturas de compras piden `compras.ver`, y las de fondos `fondos.ver`; escribir sobre lo que no se lee responde como si no existiera, y la respuesta de una escritura no vuelve a filtrar (§5.6; D-141). **Permisos retirados:** no cuentan en los pares de D-119; sí en la reserva del rol y en el alcance sistema (§5.6, D-130). **Código del fondo:** se corrige mientras ninguna cesión lo usa (`FUND_CODE_LOCKED`, §12.1). **Documento del proveedor:** se normaliza como todo identificador externo (§9.1). **Exportaciones:** proveedores y fondos se exportan con el alcance de su lectura; la lista de órdenes y la de plantillas no se exportan (D-116). **Errores:** un código `_OUTDATED` responde `422` (convenciones de la API, §7.2). **Permisos de compras:** plantillas y órdenes piden un permiso por acción (D-130) (§5.6, §9.2) |
| D-135 | La orden de compra se imprime con el formato con que la empresa la emite, una plantilla HTML que solo varía en los datos y en la columna de descuento, y en las páginas A4 que hagan falta, sin dejar líneas fuera de la hoja ni de sus totales. Una línea de vehículo guarda el año del modelo (`purchase_order_items.model_year`), entre 2017 y el año siguiente al actual como el de la unidad, y se imprime `{marca} {modelo}, AÑO {año}`, sin la palabra VEHÍCULO delante; la API devuelve ese mismo texto en cada línea, y la pantalla la arma con marca, modelo y año, sin escribirla a mano. La condición de pago se imprime bajo la fecha y el número. El total de cada línea se redondea a los decimales de la moneda, mitad hacia arriba, y el subtotal suma las líneas así redondeadas. Precisa D-132 (§9.2) |
| D-136 | Marcas y modelos es la lista de todos los modelos del catálogo, cada uno con el nombre de su marca, con búsqueda, filtros por marca, tipo de vehículo y estado, y su exportación (`GET /vehicle-models`). Las marcas se registran, se corrigen, se activan y se desactivan en su lugar, en el diálogo «Gestionar marcas», que busca y pagina en el servidor; no tienen ficha propia, y un enlace a la ficha de una marca abre la lista filtrada por esa marca. Un modelo nuevo elige su marca, activa, en su diálogo y se sigue creando bajo ella (`POST /vehicle-brands/{id}/vehicle-models`). Las marcas no se exportan por separado: la exportación de los modelos lleva su marca (D-116) (procesos y pantallas, apartado 3.2; DESIGN.md, revisión 30) |
| D-137 | Los contactos de un proveedor se mantienen en su ficha, uno por uno y por su propia ruta (`/suppliers/{id}/contacts`, `/supplier-contacts/{id}`), en una tabla con búsqueda, filtro de estado y páginas: se agregan, se corrigen, se desactivan y se reactivan con `compras.editar_proveedores`, y no se borran ni se exportan. Corregir uno exige el `updatedAt` que se leyó (`422 SUPPLIER_CONTACT_OUTDATED`). El formulario del proveedor, una página y no un diálogo, no los lleva: ni el alta (`POST /suppliers`) ni la corrección (`PUT /suppliers/{id}`) los leen, y crear un proveedor abre su ficha. `GET /suppliers/{id}` trae los activos, que usa la orden (§9.1.1, §5.6) |
| D-138 | La orden de compra nombra su moneda por su código ISO (`"currency": "PEN"`), como la empresa y el país (D-13). Registra su último cambio (`updated_at`, `updated_by`), y guardar un borrador exige el `updatedAt` que se leyó: uno anterior responde `422 PURCHASEORDER_OUTDATED` sin guardar nada. Los decimales de una moneda quedan fijos desde su primera orden, de cualquier estado y de cualquier empresa (`CURRENCY_DECIMAL_PLACES_IN_USE`): `location` lo pregunta por el puerto `CurrencyUsage`, que implementan los contextos con montos, sin depender de ellos (§4.1, §9.2) |
| D-139 | Los tipos de documento del vehículo (§11.2) están en `vehicle_document_types`, para no confundirlos con los documentos tributarios ni con los tipos de archivo de la plantilla. La tabla es por país, con el código único dentro de él, como los documentos tributarios (D-44), porque `TIVE`, `SOAT`, `CERT_GAS` y `REV_TECNICA` son de Perú. Lleva `created_at` y `updated_at`, como los demás catálogos (D-42, D-73). `TIVE` queda fijo desde la semilla, porque lo leen las reglas de la placa, del impuesto vehicular y de la habilitación (D-74). El estado de habilitación nombra el documento bloqueante que falta, así que marcar otro tipo como bloqueante no exige programar (§11.9). La factura de compra no es un tipo: la unidad llega a la suya por su línea de factura (§9.3, §9.4), y guardarla dos veces es lo que §11.6 evita. Lo mantienen `catalogos.crear_tipos_documento`, `editar_tipos_documento` y `desactivar_tipos_documento`, no los permisos de estados (D-100). Su ruta en la API es `/vehicle-document-types`. El certificado de gas lo fija D-166 |
| D-140 | El número de la orden mantiene su forma, serie, año y correlativo (D-36), y no toma la de la muestra de la empresa (`2026-03-0001`). La Atención no lleva correo: los colaboradores no tienen correo de trabajo, así que `attention_email` queda vacío y no se escribe a mano en la plantilla (§9.2). La hoja de la plantilla toma las bandas de la hoja de la orden (DESIGN.md, revisión 32) |
| D-141 | **Las pantallas de Catálogos se muestran a quien las escribe:** una se abre con `catalogos.ver` y alguna escritura de esa misma pantalla —Monedas, con crear, editar o desactivar monedas; Tipos de cambio, con registrar o corregir una tasa; Requisitos de equipos, con `catalogos.editar_tipos_documento`—, y la ficha de un país nuevo pide además `catalogos.crear_paises`. Siguen «Escribir exige leer» (D-134): un permiso de escritura solo no las abre. Con la matriz sembrada solo el superadministrador escribe catálogos (D-150), así que solo él ve el grupo, también por dirección; los siete roles siguen leyendo los catálogos con `catalogos.ver` en los selectores de las pantallas que los usan (D-43). La opción del menú y su ruta piden lo mismo (§5.6) |
| D-142 | La búsqueda `q` de las listas del servidor no distingue tildes ni mayúsculas: los dos lados de la comparación pasan por `fold_search_text`, una función inmutable de la base que, con `translate()`, quita a las vocales sus acentos (agudo, grave, circunflejo, diéresis, tilde y anillo), a la ñ su tilde y a la ç su cedilla, y pasa a minúsculas. No usa la extensión `unaccent`, que pide permisos sobre la base y cuya función no es inmutable, ni un índice: una búsqueda que contiene un texto no lo aprovecharía. Los filtros exactos, como el puesto de un colaborador o el campo de la bitácora, siguen comparando sin plegar (convenciones de la API, §6.2) |
| D-143 | Avisarle algo a una persona es un módulo de la plataforma, `notifications` (`ky.millennium.mobility.erp.notifications`), como `documents` (D-125): es dueño de la bandeja de salida, los pedidos de notificación con su estado y sus intentos (`notifications` y `notification_attempts`), y de las plantillas de sus correos. El único canal es el correo. Cada proveedor —`capturing`, SendGrid y el relay SMTP— es un adaptador del puerto del canal, no un contexto. Los contextos piden por `notifications::acl` y le pasan el destino que resolvieron, así que `notifications` no depende de ningún módulo (`allowedDependencies = {}`). El pedido se guarda en la misma transacción del hecho que lo origina y lo envía después un proceso con reintentos, al menos una vez: dos corridas nunca toman la misma notificación, pero una instancia que se detiene entre la aceptación del proveedor y su registro deja que el correo salga de nuevo. Sus tablas y su canal de correo los fija D-242; sus casos, el enlace para restablecer la contraseña (D-243) y el código de activación (D-255) (§2.7) |
| D-144 | El inicio de sesión tiene un freno que cuenta los intentos fallidos por cuenta y por dispositivo, nunca por IP, en `sign_in_throttles` (§5.4). Quien entró con éxito desde un navegador recibe la cookie firmada `MM_DEVICE`, y desde entonces sus intentos en ese navegador tienen su propio contador; todo intento sin esa cookie, o con una firma que no coincide, comparte un único contador por cuenta, venga de la IP que venga, también el de un correo que no existe. Cada contador deja cinco fallos sin espera; después, una espera de 1 minuto que se duplica hasta 15, y un fallo de hace más de 24 horas deja de contar. Mientras dura la espera responde `429 SIGN_IN_THROTTLED`, con `Retry-After` y `context.retryAfterSeconds`, sin revisar la contraseña. El intento se cuenta antes de comparar, con la fila del contador bloqueada, y un acierto vuelve a cero solo el contador que se usó, nunca el de la cuenta si se entró desde un dispositivo de confianza. Restablecer la contraseña no vuelve a cero ningún contador. Los pedidos de un enlace para restablecer la contraseña y los intentos de activar una cuenta llevan contadores propios, que el inicio de sesión no ve. Nunca hay bloqueo definitivo: nadie cierra una cuenta ajena, tampoco la del único superadministrador, que no puede restablecer su propia contraseña (D-70). Una cuenta que suma más de 100 fallos en 24 horas deja un aviso en el registro del servidor. Las llaves de la tabla son el HMAC-SHA256 del correo, o del correo con el identificador del dispositivo, con la clave `IAM_SIGN_IN_KEY`, que firma también la cookie; la cookie lleva un identificador al azar y su firma, nunca el correo, y rotar la clave vuelve todos los navegadores a «sin historia». Un proceso purga los contadores sin actividad en 24 horas y los dispositivos de confianza sin uso en 180 días, con `DELETE` solo sobre esa tabla de control: es la excepción con nombre a la regla de no borrar, que es de los datos del negocio, como las sesiones (§2.5, §5.12). La comparación de la contraseña corre fuera de toda transacción, con a lo sumo dos a la vez por instancia; sin lugar en 3 segundos responde `503 SIGN_IN_BUSY`, y el tope es configurable. El cambio de contraseña pasa por el mismo freno antes de comparar la actual (§5.2, §5.4, §5.12; convenciones de la API, §7.2 y §9.1) |
| D-145 | La contraseña tiene de 8 caracteres a 72 bytes en UTF-8, sin reglas de composición. 72 bytes es lo que procesa BCrypt, que corta en bytes y no en caracteres: una letra con tilde o la ñ ocupa dos, y otros signos hasta cuatro. Las pantallas lo dicen en lo que la persona entiende: «De 8 a 72 caracteres; las letras con tilde y la ñ cuentan doble». Una contraseña más larga responde `400 VALIDATION_ERROR` en su campo, sin el texto del cifrado, y la provisional del primer superadministrador (`IAM_BOOTSTRAP_ADMIN_PASSWORD`) cumple la misma regla, o la aplicación no arranca (§5.2, §5.4) |
| D-146 | Una moneda tiene de 0 a 2 decimales (`currencies_decimal_places_range_ck`), la escala con que se guardan los montos —`NUMERIC(14,2)`, y `NUMERIC(12,2)` el costo de un equipo instalado—: así ningún monto en una moneda se redondea en silencio al guardarse. Coincide con las monedas sembradas: PEN, USD y MXN con 2, COP con 0. Los tipos de cambio son otra columna, con seis decimales (§4.1, §4.8) |
| D-147 | Al backend solo se llega por Cloudflare. La función de Cloudflare Pages que sirve la API desde el mismo origen que la aplicación (§5.12) manda un secreto de origen (`ORIGIN_SECRET`, de al menos 32 caracteres) en la cabecera `X-MM-Origin`, y con la comprobación encendida (`IAM_ORIGIN_CHECK_ENABLED`, apagada por omisión) el backend responde `404`, sin cuerpo que explique el motivo, a todo pedido que no lo trae, salvo el chequeo de salud (`/actuator/health`) de App Platform. Acepta dos secretos a la vez, el vigente y el anterior (`ORIGIN_SECRET_PREVIOUS`), para rotarlo sin cortar el servicio, y los compara en tiempo constante. La función borra las cabeceras de origen y de IP que lleguen del navegador antes de poner las suyas, y manda la IP real del cliente, tomada de `CF-Connecting-IP`, que el backend usa solo para su registro, nunca para decidir. La documentación de la API (Swagger y `/v3/api-docs`) se apaga en producción. Hace falta porque App Platform no permite filtrar la entrada por IP, y filtrar las IP de Cloudflare en la aplicación dependería de cabeceras que quien llama directo escribe a su gusto; sin el secreto, las protecciones de Cloudflare se saltan llamando directo a la dirección de DigitalOcean (§5.12; convenciones de la API, §9.1) |
| D-148 | Los tipos de cambio son por país. `exchange_rates` lleva `country_id`, el país cuya autoridad publica la tasa, y su llave única es el país, las dos monedas, el tipo y el día: un documento usa la tasa del país de su empresa, la más reciente de su fecha o anterior, y la copia. `rate_date` es el día cuyos documentos usan la tasa, no el día en que cerró el mercado. `source` nombra la autoridad que la publicó —`SBS`, `BCRP`, `BANREP` o `BANXICO`— y no admite `manual`, porque quién la registró ya lo dice `created_by`. La carga es manual y cuando hace falta, sin obligación diaria, y una tasa que se aparta mucho de la anterior del mismo país, par y tipo pide confirmación (`EXCHANGERATE_LARGE_CHANGE_UNCONFIRMED`). Las tasas se ven y se registran en Catálogos › Tipos de cambio, filtradas por país, y cada una muestra su última corrección (§4.8) |
| D-149 | Registrar y corregir una tasa son dos permisos, como los de D-130: `catalogos.registrar_tipo_cambio`, para la tasa de un día que no la tiene, y `catalogos.corregir_tipo_cambio`, para una ya registrada. Corregir es un cambio delicado: exige motivo y queda en la bitácora, porque una tasa que ya se usó movió montos. La semilla da los dos al superadministrador, y la persona de Contabilidad que carga las tasas los recibe por un rol propio general, de alcance sistema (D-103). Una fila de la bitácora sin empresa la ve solo quien tiene `bitacora.ver` sobre todas las empresas (§13.1); quién corrigió cada tasa por última vez y cuándo lo muestra su pantalla, con `updated_by` y `updated_at` (§4.8) |
| D-150 | Los permisos del módulo `catalogos` que no son de la categoría `ver` —crear, editar y desactivar monedas, países, tipos de vehículo, marcas y modelos, colores, equipamiento, estados y tipos de documento del vehículo, y registrar y corregir el tipo de cambio— solo se marcan en roles de alcance `SYSTEM`, como los once de accesos y roles (D-122): marcarlos o copiarlos en un rol de empresa o de sede se rechaza (`ROLE_PERMISSION_REQUIRES_SYSTEM_SCOPE`). Un catálogo general sirve a todas las empresas, y un rol de una empresa que lo escribiera lo cambiaría para todas (§5.5) |
| D-151 | La factura de compra y el pago proponen su tasa: la del país de su empresa, del tipo que ese país usa para sus compras, la más reciente de su fecha o anterior, y la muestran con el día del que viene; no se elige de una lista, porque la tasa la fija la fecha del documento. La nota de crédito no propone la de su fecha: copia la de la factura que descuenta (D-152). Si en un día hábil la tasa más reciente es anterior a la fecha del documento, el formulario lo avisa y ofrece registrarla ahí mismo, con `catalogos.registrar_tipo_cambio` y las reglas de §4.8, incluida la confirmación de un salto grande; si otra persona la registró a la vez, toma la que ya existe. El aviso no impide seguir con la anterior: un feriado tampoco tiene tasa, y el sistema no guarda un calendario de feriados. Quien no tiene el permiso ve el aviso para pedirla. La orden de compra no usa tasa (§4.8) |
| D-152 | La factura de compra y el pago usan en Perú la tasa de venta: la que SUNAT muestra para la fecha de emisión del comprobante, o para la del pago, que sale de la SBS y se registra con la fuente `SBS`; un fin de semana o un feriado toma la última publicada (D-151). Es la práctica tributaria peruana para las compras y los egresos. El documento no cambia la tasa a mano: si está mal, se corrige en el catálogo con su motivo (D-149), para que haya una sola fuente y quede rastro; para efectos tributarios vale la tasa oficial, no una pactada con el proveedor. La nota de crédito no propone la tasa de su fecha: copia la de la factura que descuenta, porque reduce el impuesto que esa factura registró. `countries.purchase_exchange_rate_type` de Perú es `venta` (D-181) (§4.8, §9.3, §9.5, §10.1) |
| D-153 | La unidad nace al registrar la factura de compra. Cada línea de vehículo trae su VIN: si la unidad no existe, el registro de la factura le pide a `fleet` darla de alta, en En habilitación y por el camino «Registro de compra» (§8.3); si ya está en Inventario, porque llegó antes que la factura, la vincula por su VIN y no la duplica. Así el VIN se escribe una sola vez y sirve llegue la unidad antes o después que la factura; en Perú el comprobante de un bien identificable lleva su número de serie o de motor. La factura no pide ubicación: la unidad nace sin ella y la recibe con su ingreso físico (D-160, §11.1). El permiso de registrar la factura basta para el alta; el alta a mano en Inventario exige `stock.crear_vehiculo` (§5.6). `procurement` lo pide por `FleetContextFacade` y nunca escribe en `vehicles` (§9.4) |
| D-155 | Las tasas de cambio también fijan los códigos ISO de su país: un país con tasas no los corrige (`COUNTRY_ISO_CODES_LOCKED`), como uno con niveles, direcciones o tipos de documento tributario (D-47). Una tasa es de la autoridad de su país (D-148) y su exportación nombra el país por su código, así que corregirlo cambiaría de qué país dice ser una tasa que ya movió montos. `location` lo decide sin salir de su contexto (§4.2, §4.8) |
| D-156 | La fecha de una tasa no pasa de mañana en la zona horaria de su país (`countries.default_timezone`); una posterior responde `422 EXCHANGERATE_DATE_TOO_LATE`. La tasa de un día se conoce desde la tarde anterior, cuando la SBS publica su cierre, y ningún documento lleva fecha futura; así un año mal escrito no queda registrado. La corrección no cambia la fecha (§4.8) |
| D-157 | La factura de compra se registra a mano desde su comprobante. Su XML (UBL 2.1, el formato de SUNAT), si se adjunta, se guarda en `xml_path` y no se lee: dónde pone el VIN cada proveedor varía (§9.3) |
| D-158 | El ISC se decide en cada factura con `has_isc_column`, como la columna de descuento de la orden (D-132): se marca cuando el comprobante lo muestra, porque a veces el proveedor que importa lo detalla y a veces no. Marcada, cada línea de vehículo exige `isc_amount`, de cero hasta el monto de la línea; sin marcar, queda vacío. Aplica a autos y a motos; una factura de equipos no tiene la columna. Es informativo: el ISC ya está dentro del valor de factura y es costo, así que no cambia ningún valor (§9.3, §9.4) |
| D-159 | Cada línea guarda el precio de la unidad con impuestos, como lo dice el comprobante y como lo registra el negocio, y el total es la suma exacta de las líneas. La base y el IGV impresos no se guardan: se deducen de la tasa de impuesto. El costo sin IGV se calcula: en una factura, el valor del vehículo ÷ (1 + `tax_rate`), que es el valor contable de la guía funcional; en una boleta u otro comprobante, que no dan crédito fiscal, el valor completo. El valor del vehículo es el de factura menos sus notas de crédito vigentes (§9.3, §9.6) |
| D-160 | El número de la factura se guarda normalizado, serie y correlativo sin ceros a la izquierda (`F001-123`); en Perú la serie tiene cuatro caracteres y el correlativo hasta ocho dígitos, y en otro país se acepta sin verificar el formato, como un documento tributario sin regla (D-75). No se repite dentro del mismo proveedor y tipo entre las facturas no anuladas. La fecha no es futura en la zona de la empresa (§2.6), y la factura guarda el día de la tasa que copió (`exchange_rate_date`, D-151). Una factura de vehículos tiene hasta 100 líneas, y una de equipos, hasta 500, una por equipo (D-283). Cada línea de vehículo trae VIN, motor si viene, modelo, año, color y marca comercial, y copia el modelo, el año, la marca y la empresa. Una unidad está en una sola línea vigente; si su VIN ya existe, se vincula solo si es de la misma empresa, no está anulada y no tiene otra línea vigente, y su modelo, su año y su marca mandan sobre lo que diga la línea. Mientras la unidad está en una línea vigente, `fleet` no le cambia el año (`VEHICLE_MODEL_YEAR_LOCKED`), y el modelo de una unidad no se cambia. La factura no pide ubicación: la unidad nace sin ella, Fuera de tienda, y la recibe con su ingreso físico (§11.1). El VIN no lleva I, O ni Q (ISO 3779; D-9, D-153) (§8.1, §9.3, §9.4) |
| D-161 | Una factura registrada solo cambia en lo que no es fiscal: su archivo, su XML y su orden de compra (D-172, D-178). Lo fiscal —proveedor, tipo, número, fecha, moneda, tasa, montos y líneas— no se edita: se anula y se registra otra, y la pantalla ofrece «Anular y copiar», que precarga la nueva. Un VIN mal escrito se corrige en la unidad con `stock.corregir_vin` (§8.1), sin tocar la factura. Anular exige `compras.anular_factura` y un motivo —error de registro o anulada por el emisor—, guarda quién y cuándo, es de toda la factura y procede solo si ninguna línea tiene notas de crédito ni pagos aplicados (`PURCHASEINVOICE_HAS_DEPENDENTS`); es un cambio delicado de §13.1 (D-175). Anular la factura no anula sus unidades: quedan sin factura vigente, se vinculan por su VIN a la que la reemplaza y, si la compra no existió, se anulan por la vía explícita de D-104, con `stock.anular_vehiculo`. Así no hacen falta una tercera vía de anulación ni reactivar unidades, que el VIN único de todo el sistema impediría (§9.3, §9.6, §13.1) |
| D-162 | Una factura se vincula a lo sumo a una orden enviada de su misma empresa, su mismo proveedor y su misma área, y el vínculo se puede poner o quitar después (D-172). Lo pendiente se cuenta por modelo y año: lo pedido menos las unidades de las facturas vigentes vinculadas; en una orden de equipos, por modelo de equipamiento y sin año (D-283). Facturar un modelo o un año que la orden no pide, o más de lo pendiente, o llevar lo facturado a la orden en su moneda —el total de sus facturas vigentes con la nueva— por encima del total que imprime, cuyos precios llevan el IGV, da un aviso que se confirma, no un error; una factura en otra moneda no se compara en monto. El precio de cada línea no se compara. La ficha de la orden dice lo pendiente solo enviada o cumplida: en borrador o anulada no hay nada que facturar. Cumplir la orden es manual también con el vínculo, con un indicador de «Todo facturado», porque anular una factura la reabriría; con faltante, pide su motivo (D-284); y una orden con facturas vigentes no se anula (`PURCHASEORDER_HAS_CURRENT_INVOICES`) (§9.2, §9.3) |
| D-163 | Las facturas usan los permisos de compras de §5.6, sin agregar ninguno. Registrar exige actuar sobre la empresa, la marca comercial de cada unidad y el área de la factura, en una misma asignación (D-101, D-102, D-288), sin sede, porque la unidad todavía no tiene ubicación; una factura de equipos, que no tiene marca, se escribe con una asignación de todas las marcas. Una factura se ve con `compras.ver` por empresa y por su área, y un rol de sede ve sus unidades desde que ingresan a su sede. La lista de facturas se exporta a Excel. Contabilidad no da de alta unidades a mano, pero las que nacen con las facturas que registra quedan dadas de alta (D-153) (§5.6, §9.3) |
| D-164 | `vehicle_statuses.requires_enablement` marca los estados a los que solo se entra con la habilitación completa. La semilla lo marca en Disponible, que el flujograma define como «unidades listas para entrega a cliente», y ahí queda fijo (D-170), y en Contrato firmado, que se puede desmarcar (D-184). Un cambio de estado a mano hacia un estado marcado exige que a la unidad no le falte nada —ninguna de las filas 1 a 4 de §11.9—, esté *Listo para entrega* o *Entregado* (D-183), y si no se rechaza nombrando lo que falta (`VEHICLE_ENABLEMENT_INCOMPLETE`); salir de Puesta a punto hacia uno de ellos exige además confirmar la revisión física (D-217). En un estado marcado que no es Disponible no se retira un requisito sin reemplazo (D-184); en Disponible, perderlo lleva la unidad a En habilitación (D-260). El regreso automático de Contrato firmado a las 48 h no aplica la puerta mientras Contrato firmado la exige, porque deshace una entrega que no ocurrió y la unidad no pudo perder un requisito; si se desmarca Contrato firmado, el regreso deja en Contrato firmado la unidad a la que le falta algo. Así una unidad sin GPS no vuelve a Disponible desde Puesta a punto (§8.2, §11.9) |
| D-165 | `vehicle_documents`, `vehicle_equipments` y `vehicle_tax_declarations` llevan `company_id`, para su política de RLS (§2.5). El estado de habilitación lee de los datos qué bloquea —los documentos y los equipos que el tipo de vehículo de la unidad exige con `blocks_availability`, la pantalla solo si su modelo no la trae de fábrica— y nombra lo que falta (D-171). Tener placas son las placas físicas (`plates_received_date`), que exigen la placa registrada. El ingreso físico se registra por unidad o en lote, como las unidades de una factura, y fija la ubicación, que Disponible exige. `current_mileage` no es columna: es la última lectura (§8.5) (§11.1, §11.3, §11.4, §11.7, §11.9) |
| D-166 | El certificado de conversión a gas —un tipo de documento con `requires_gas_conversion`— se carga solo en las unidades cuyo modelo usa GNV o GLP (`vehicle_models.fuel_type`, §7); en otra responde `VEHICLEDOCUMENT_TYPE_NOT_APPLICABLE`. La unidad no lleva un dato propio de conversión: las unidades de gas del catálogo del negocio lo son de fábrica, como el JS4 1.6 MT COMFORT GNV o los RE AUTORIKSHA TORITO 4T LPG (§11.2) |
| D-167 | El sistema no envía avisos de renovación de los documentos del vehículo: sus vencimientos se siguen en la pestaña «Vencimientos» de Flota › Habilitación, que lee `GET /vehicle-documents`, los documentos vigentes con vencimiento de las unidades no anuladas de una empresa que la sesión ve con `stock.ver`, y filtra los que vencen en los próximos 30 días (`expiresWithinDays`, de 1 a 366, en la zona de la empresa) o los vencidos (`expired`) (§11.3) |
| D-168 | La carga inicial del libro de stock trae, con cada unidad, su factura de compra —proveedor, número, fecha, moneda, tasa y precio, agrupando las filas por proveedor y número—, sus notas de crédito y sus pagos, que el libro ya tiene, además de sus datos de habilitación. Sin factura, una unidad migrada valdría cero y quedaría al alcance de la anulación de §9.6; sin sus hitos, quedaría Fuera de tienda y la puerta de D-164 le impediría volver a Disponible. Sus excepciones las fija D-177 (§9.3, §11.8) |
| D-169 | Una factura, una nota de crédito o un pago en la moneda funcional de su empresa lleva tasa 1 y, como día de la tasa, su propia fecha: no consulta el catálogo, que no guarda la tasa de una moneda consigo misma, como manda la guía funcional («si MONEDA=PEN, TC debe ser 1») (§9.3, §9.5, §10.1) |
| D-170 | `requires_enablement` queda fijo en Disponible: la semilla lo marca y desmarcarlo responde `VEHICLESTATUS_ENABLEMENT_LOCKED`, como los códigos fijos de D-74 y D-139. En los demás estados se marca o desmarca con `catalogos.editar_estados`. Es el control que impide dejar Disponible una unidad sin GPS o sin placas, y no puede apagarse desde un catálogo (D-164, §8.2) |
| D-171 | El estado de habilitación tiene un código estable por fila —`FUERA_DE_TIENDA`, `SIN_DOCUMENTO`, `SIN_EQUIPO`, `SIN_PLACAS`, `LISTO_PARA_ENTREGA` y `ENTREGADO`—, con el que se filtra y se exporta, y un detalle con lo que falta: el nombre del documento o de los equipos. La pantalla muestra «Sin pantalla» o «Sin GPS» desde ese detalle (D-165, §11.9) |
| D-172 | Cambiar el archivo o la orden de una factura vigente exige `compras.registrar_factura`. Solo se vincula a una orden enviada del mismo proveedor, la misma empresa y la misma área; desvincularla se puede siempre, y una orden ya cumplida sigue cumplida, porque cumplir es manual (D-162). Una factura anulada no cambia (`PURCHASEINVOICE_ANNULLED`) (D-161, §9.3) |
| D-173 | Una factura de vehículos solo registra líneas de vehículo, como hace el negocio, y una de equipos, solo líneas de equipo, una por equipo físico (D-283). Las líneas de concepto —un flete, un accesorio, un trámite— existen en la estructura (D-22), pero el sistema no las registra (§9.4) |
| D-174 | El archivo de la factura y cada documento del vehículo es PDF, PNG, JPEG o WebP, de a lo sumo 5 MB, y su tipo se verifica por su contenido, no por su nombre, como los archivos de las plantillas (§9.2). El XML de la factura, si se adjunta, es XML bien formado de a lo sumo 2 MB (§9.3, §11.3) |
| D-175 | Anular una factura deja su fila en la bitácora con el motivo, como todo cambio delicado (§13.1), e Inventario muestra y filtra las unidades sin factura vigente, para que una anulada sin reemplazo no se pierda (D-161, §9.3) |
| D-176 | Los permisos de facturas (`compras.registrar_factura`, `registrar_factura_antigua` y `anular_factura`) los tienen el superadministrador, el administrador de empresa y Contabilidad los tres, y Operaciones `registrar_factura` (§5.6) |
| D-177 | La carga inicial tiene sus propias excepciones: copia la tasa de las filas del libro en vez de proponerla del catálogo, no aplica los 20 días de la factura antigua, agrupa las notas de crédito por su proveedor y su número, y manda al informe de errores las notas de débito, que el sistema no modela (D-23), y las facturas con un proveedor o un modelo que el catálogo no tiene (D-168, §11.8) |
| D-178 | `purchase_invoices` lleva `updated_at` y `updated_by` (D-42). Cambiar el archivo, el XML o la orden de una factura vigente, y anularla, lleva el `updated_at` que se leyó, y uno viejo se rechaza sin guardar (`PURCHASEINVOICE_OUTDATED`), como el borrador de la orden (D-138). Esos cambios y la anulación exigen el mismo alcance que registrar: la empresa, la marca comercial de cada línea y el área (D-163), porque deshacer un registro con menos alcance del que hizo falta para crearlo abriría una vía a quien no registra esa marca. El `PUT` cambia el archivo, el XML y la orden, nada fiscal (D-161, D-172, §9.3) |
| D-179 | El valor de factura de una línea es mayor que cero: un valor cero significa que la compra se deshizo (§9.6). Una línea que vincula una unidad existente no toma de ella el color ni el motor: la unidad conserva los suyos, el formulario los muestra fijos y avisa sin impedir guardar si lo escrito difiere o si la unidad no tiene motor, para que se corrija en Inventario (D-160, §9.4) |
| D-180 | La exportación de facturas muestra la base y el IGV calculados con la tasa de impuesto de cada factura —en una boleta u otro comprobante sin crédito fiscal, la base igual al total y el IGV en cero—, rotulados «calculado», porque pueden diferir en céntimos del comprobante impreso (D-159, §9.3) |
| D-181 | `countries.purchase_exchange_rate_type` es `venta` en Perú y `oficial` en los demás países y en los que se crean: la TRM de Colombia y el FIX de México son una tasa única. No se edita por la API del país (D-152, §4.8) |
| D-182 | Una unidad con una cesión abierta a un fondo no se anula (`VEHICLE_FUND_ASSIGNMENT_OPEN`): primero se cierra la cesión. Así ninguna unidad anulada tiene una cesión abierta (§9.6, §12.2) |
| D-183 | La puerta de Disponible exige que a la unidad no le falte nada —ninguna de las filas 1 a 4 de §11.9—, esté *Listo para entrega* o *Entregado*. Así una unidad reacondicionada, que ya se entregó alguna vez, vuelve a Disponible por «Reacondicionada», como dice el flujograma (D-164, §8.2, §11.9) |
| D-184 | La puerta se sostiene: en un estado marcado con `requires_enablement` que no es Disponible —Contrato firmado en la semilla, que se puede desmarcar, porque la guía funcional exige todos los requisitos para entregar— no se retira un requisito sin reemplazo —un equipo que la unidad exige, las placas físicas o el ingreso— (`VEHICLE_ENABLEMENT_HELD_BY_STATUS`). Un equipo se reemplaza: el reemplazo cierra una instalación y abre otra en la misma operación. En Disponible, perder un requisito no se rechaza: se registra y lleva la unidad a En habilitación por el camino «Pierde un requisito», que trae la semilla con `stock.habilitar`, en la misma operación (D-260) (D-164, D-170, §8.2, §8.3) |
| D-186 | Ninguna fecha de la habilitación es futura en la zona de la empresa —el ingreso, los hitos, la emisión de un documento ni una instalación—, como la lectura de kilometraje y la tasa (D-156); una instalación tampoco es anterior al ingreso (`VEHICLEEQUIPMENT_BEFORE_ARRIVAL`). No se adoptan la ventana de ±20 días ni el «no antes de la factura» de la guía funcional: el sistema registra hechos, y `fleet` no lee facturas (§11.1, §11.4) |
| D-187 | Instalar y reemplazar un equipo en una unidad no piden su costo: la instalación nace con costo cero en la moneda funcional de la empresa. Lo registra o lo corrige después, abierta o cerrada, quien tiene `habilitacion.gestionar_equipos` sobre la unidad y `stock.ver_costos` en su empresa y la marca de la unidad, con `PUT /vehicle-equipments/{id}/cost` («Registrar costo»), y cada campo que cambia deja su fila en la bitácora. Así nadie escribe un costo que no puede ver. Ese costo es el de la instalación, su mano de obra: el costo de compra del equipo queda en el equipo y nunca se suma a la unidad (D-283) (§11.4) |
| D-188 | Tres reglas de la habilitación: un documento vigente de un tipo que bloquea cuenta aunque haya vencido, porque el vencimiento se sigue en la pantalla de Habilitación (D-167); una unidad que ingresó no queda sin ubicación, tampoco al editarla en Inventario (`VEHICLE_ARRIVED_WITHOUT_LOCATION`); y la placa se registra solo con el título de la unidad y su documento de identificación vehicular vigente (la TIVE en Perú), así que en un país sin ese tipo de documento no se registra (`VEHICLE_PLATE_IDENTIFICATION_DOCUMENT_MISSING`) (§11.1, §11.9) |
| D-189 | Los archivos de las facturas y de la habilitación se guardan en `kept_files`, con la empresa de su factura o de su unidad, como los de las plantillas y las órdenes: los bytes van a Spaces, y a la base solo donde no hay bucket (§2.7, §9.3, §11.3) |
| D-190 | Una nota de crédito reduce lo que se debe de la factura que descuenta, y el saldo a favor se mide por vehículo (D-248): lo que cubre un vehículo por encima de su valor después de notas pasa a saldo a favor, aunque la factura todavía deba por otros vehículos. Lo que se debe de una factura es lo que les falta a sus vehículos: total − notas vigentes − aplicado de pagos + lo que pasó a saldo, y lo aplicado no supera lo que se debe al aplicarse. Una nota sobre un vehículo que todavía debe baja lo que se debe y no es saldo; así una nota no se descuenta dos veces. El saldo es del proveedor, no de cada nota. Es la regla de cuentas por pagar, y la guía funcional la sigue: compara lo pagado con el valor después de las notas (§9.7, §10.2, §10.4) |
| D-191 | Una nota que deja en cero el valor de una línea la anula. Solo con el motivo «anulación de unidad», cuando la unidad vuelve al proveedor, anula también la unidad, si no tiene contratos, una cesión abierta ni equipos del inventario instalados (D-182, D-250, D-264); si los tiene, la nota se registra igual y la unidad queda «Devuelta al proveedor», para anularla por la vía explícita cuando se resuelve lo que la retiene o, si tuvo un contrato, sacarla por el camino «Devolución al proveedor», de Puesta a punto a Inactivo. Con otro motivo —«anulación de la factura», que el proveedor emite para re-emitirla pasado el plazo de baja, o un ajuste—, la unidad queda sin factura vigente y la factura que la reemplaza la vincula por su VIN: anularla la dejaría trabada, porque su VIN no se puede volver a dar de alta (D-160) (§9.5, §9.6) |
| D-192 | Cada línea de una nota copia la tasa de la factura que descuenta (D-152), y la tasa está en `credit_note_items`, no en `credit_notes`: una nota que descuenta varias facturas vale en soles exactamente lo que redujo cada una. Todas sus facturas son del mismo proveedor, la misma empresa, la misma moneda y la misma área. Desde el día de corte, por la fecha de emisión de la nota, todas sus líneas son de una sola factura (`CREDITNOTE_SINGLE_INVOICE_REQUIRED`), como exige SUNAT (RS 000048-2026/SUNAT); el corte es configurable (`PROCUREMENT_CREDIT_NOTES_SINGLE_INVOICE_FROM`, por omisión el 01/01/2027). En la moneda funcional la tasa es 1 (D-169) (§9.5) |
| D-193 | La nota de crédito se registra a mano, como la factura (D-157): número normalizado y único por proveedor entre las no anuladas (D-160), fecha no futura ni anterior a las facturas que descuenta, archivo como el de la factura (D-174), y su reparto por unidad, con la ayuda de repartir en partes iguales entre las unidades elegidas y los céntimos sobrantes en la primera, como la guía funcional. Una línea no baja de cero ni descuenta una línea o una factura anulada. Registrar y anular exigen `compras.registrar_nota_credito` y el alcance de la empresa y de la marca de cada unidad (D-163, D-178). Anular exige un motivo —error de registro o anulada por el emisor— y el `updated_at` leído, deja su fila en la bitácora, y no procede si, sin ella, el saldo del proveedor quedaría negativo, si su saldo ya se usó en un pago vigente (D-249), si anuló una unidad o si una línea que anuló ya está en otra factura vigente (§9.5) |
| D-194 | Un pago se aplica a facturas u órdenes de su proveedor aunque estén en otra moneda: cada aplicación guarda el monto en la moneda de la factura o la orden y su equivalente en la del pago, con la tasa de la fecha del pago entre las dos monedas (D-152; 1 si son la misma, D-169), y los equivalentes suman exactamente el pago. Una de las dos monedas es la funcional de la empresa, o las dos son iguales. El costo de la unidad no cambia: la diferencia con la tasa de la factura es diferencia de cambio, que se informa aparte y nunca toca el costo (§10.1, §10.2) |
| D-195 | El saldo a favor es del proveedor y por moneda (D-190, D-248). Un pago con saldo lo consume, calculado con el proveedor bloqueado, y solo salda facturas de esa moneda. El pago no apunta a una nota en su fila: al registrarlo se guardan sus usos en `supplier_balance_uses` —qué notas consumió y cuánto de cada una, primero «sin nota» y después las notas en el orden en que se registraron—, que no cambian, y una nota cuyo saldo se usó no se anula hasta anular ese pago (D-249). Así un pago puede usar el saldo de varias notas (§10.1, §10.4) |
| D-196 | Cada aplicación de un pago registra, si el comprobante la trae, la retención del IGV (`withheld_amount`, en la moneda del documento) y el número de su comprobante de retención (`withholding_certificate`), obligatorio cuando hay retención (`SUPPLIERPAYMENT_WITHHOLDING_CERTIFICATE`); un pago con saldo a favor no la lleva (`SUPPLIERPAYMENT_WITHHOLDING_FORBIDDEN`). Lo retenido cuenta como cubierto, porque Millennium lo paga a SUNAT por cuenta del proveedor, pero no como dinero entregado al proveedor. El backend no la calcula: la pantalla propone el 3 % de lo que se paga y se corrige a mano con lo que diga el comprobante. La retención se practica al pagar, no en la factura (§10.2) |
| D-197 | `suppliers.is_dealer` marca al proveedor del canal de dealers (§10.5), donde el cliente paga su inicial al concesionario. Un pago a una factura de ese proveedor detalla sus unidades (`SUPPLIERPAYMENT_ALLOCATION_REQUIRED`, §10.3), y cada imputación puede declarar la unidad saldada (`settles_unit`), solo en ese canal (`SUPPLIERPAYMENT_SETTLES_NOT_DEALER`): lo que le falta para su valor es la inicial del cliente, que se congela en la imputación que salda (`customer_initial`). Una nota posterior no achica la inicial: lo que la nota baja pasa a saldo. Una unidad saldada no se vuelve a saldar y solo recibe otro pago por lo que le falte además de su inicial (`SUPPLIERPAYMENT_UNIT_SETTLED`, D-248). En el canal normal no hay inicial: lo que falta es pendiente de pago (§9.1, §10.3, §10.5) |
| D-198 | Las aplicaciones y sus imputaciones llevan `company_id`. Un pago lleva `request_id`, único, que impide guardarlo dos veces, y su número de operación no se repite en el proveedor entre los no anulados. Lo aplicado a una orden pasa a su factura cuando se vinculan, hasta lo que se debe de ella, y una orden con pagos aplicados no se anula (`PURCHASEORDER_HAS_PAYMENTS`). Anular un pago exige `pagos.anular_pago`, su motivo y el `updatedAt` leído; no procede si, sin él, el saldo del proveedor quedaría negativo (`SUPPLIERPAYMENT_BALANCE_NEGATIVE`), y deja su fila en la bitácora (§10.1 a §10.3) |
| D-199 | Una unidad tiene cinco montos, y solo el primero se guarda: valor de factura (fijo; el que se informa al fondo y al auditor); sus notas de crédito; valor del vehículo (factura menos notas; el costo); cubierto (sus imputaciones de pagos vigentes —dinero, retención y saldo—, elegidas o repartidas al registrar, y, de una aplicación a la factura sin reparto guardado, su parte de un fondo que se prorratea al leer entre las unidades vigentes no saldadas); y lo pendiente, con la identidad valor − cubierto − inicial + pasó a saldo = pendiente (D-248). La diferencia es lo pendiente más la inicial congelada, nunca negativa: pendiente de pago, o la inicial del cliente en una unidad saldada del canal de dealers. Está pagada cuando lo cubierto alcanza su valor. El dinero entregado al proveedor es lo cubierto menos la retención y lo pagado con saldo. La brecha de días cuenta desde el primer pago vigente que cubre parte de la unidad —por su imputación o por el reparto de lo no imputado de su factura— y, si ninguno la cubre, desde la fecha de la factura, hasta su primera entrega o, mientras no se entregó, hasta hoy, en la zona de su empresa (§9.6, §10.5) |
| D-200 | Cada carga de archivos vive en el contexto dueño de lo que actualiza y registra su lote en `import_batches` por `imports::acl`: el impuesto vehicular, en `fleet` (`POST /tax-declaration-imports`); la garantía mobiliaria, en `financing`, dueño de los fondos y las cesiones (`POST /fund-assignment-imports`); y la carga inicial, en `procurement` (`POST /initial-migration-imports`), porque las unidades nacen con su factura (D-153), y da de alta las unidades y su habilitación por la fachada de `fleet`. La pantalla Herramientas › Cargas de archivos la sirve `imports`, dueño de `import_batches` (`/imports`, con `habilitacion.ver_cargas`); la capa de lectura de los reportes es `reporting` (D-232) (§11.8) |
| D-201 | Una carga es un archivo .xlsx con encabezados exactos; la inicial, los 52 de la plantilla de stock del cliente. El impuesto vehicular y la garantía mobiliaria se cargan fila por fila: lo que no encuentra unidad va al archivo de errores. La carga inicial, por factura: las filas de una misma factura entran o fallan juntas, y un VIN ya migrado se informa sin repetirse, así que volver a subir el archivo corregido es seguro (§11.8) |
| D-202 | La carga inicial, con `stock.cargar_migracion_inicial`, da de alta cada unidad por el camino «Migración inicial»: a Activo si se entregó, con la fecha de su primera entrega como el momento de su paso a Activo; a Disponible si no se entregó y cumple la habilitación (D-183), con la declaración de stock como el momento de su entrada; y si no, a En habilitación. Conserva su número del libro (`legacy_number`, D-18). El Excel de stock no trae los demás estados del ciclo, como Mecánica o Custodia: se corrigen después por sus caminos (§8.3, §11.8) |
| D-203 | El costo de la unidad en su ficha lo sirve `procurement`, que lo calcula (`GET /vehicles/{id}/purchase-cost`, D-280), solo con `stock.ver_costos`: el valor de factura, sus notas, el valor del vehículo y el costo sin IGV en su moneda y en la moneda funcional de la empresa —en Perú, soles— con la tasa de la factura (D-169, D-199) |
| D-204 | Reglas de la nota de crédito: <ul><li>«anulación de unidad» y «anulación de equipo» dejan en cero cada línea que descuentan, y «anulación de la factura», todas las líneas vigentes de sus facturas; un monto parcial con esos motivos se rechaza (`CREDITNOTE_UNIT_RETURN_PARTIAL`, `CREDITNOTE_INVOICE_ANNULMENT_PARTIAL`);</li><li>la unidad devuelta que no se pudo anular (D-191) se marca «Devuelta al proveedor» como dato calculado, sin columna, y se resuelve por la vía explícita;</li><li>los motivos se guardan como `DESCUENTO_CAMPANA`, `ANULACION_UNIDAD`, `ANULACION_FACTURA`, `AJUSTE_PRECIO` y `ANULACION_EQUIPO`; «anulación de unidad» va solo sobre facturas de vehículos y «anulación de equipo» solo sobre facturas de equipos (`CREDITNOTE_REASON_KIND_MISMATCH`);</li><li>una nota tiene hasta 100 líneas de vehículo o 500 de equipo, y el mes de campaña solo con «descuento de campaña»;</li><li>el número sigue el formato de Perú (D-160);</li><li>se registra aunque su proveedor o su moneda se hayan desactivado después de sus facturas, pero con la empresa activa (D-84);</li><li>su archivo se cambia después con un `PUT`, con su `updatedAt` y el alcance de registrar, como el de la factura (D-172, D-178);</li><li>no se anula si una unidad o un equipo de sus líneas quedó anulado por cualquier vía (`CREDITNOTE_UNIT_ANNULLED`, `CREDITNOTE_EQUIPMENT_ANNULLED`).</li></ul> (§9.5) |
| D-205 | La regla de los 20 días de la factura antigua (`compras.registrar_factura_antigua`) no se aplica a la nota de crédito: una nota de campaña suele llegar semanas después de la entrega. Quienes registran notas —el superadministrador, el administrador de empresa y Contabilidad— tienen además ese permiso (§9.5) |
| D-206 | En la carga inicial, la TIVE y el SOAT que el Excel marca se guardan sin archivo, rotulados «Migrado, sin archivo», y el GPS sin serial; los archivos se suben después como reemplazo (D-28) y el serial se completa una sola vez con `PUT /vehicle-equipments/{id}/serial`, que en la misma transacción enlaza el GPS a su equipo del inventario o lo registra (D-286). Sin eso ninguna unidad migrada tendría TIVE: no registraría su placa, el impuesto vehicular y la garantía no la encontrarían y no entraría a Disponible. Lo que el Excel no fecha se deduce de la misma fila: el ingreso, de la más temprana entre el GPS, la pantalla, la primera entrega y la declaración de stock, o de la factura; las placas físicas, de la más temprana entre la primera entrega y la declaración de stock, o del título, o de la factura; la entrada a Disponible, de la declaración de stock, a las 00:00 en la zona de la empresa. La ubicación de las unidades que ya llegaron la elige quien carga. Las llaves entran con una etiqueta provisional —el código de la marca comercial y el `N°`—, y una unidad cuyo propietario no es la empresa sigue D-225 (§11.3, §11.4, §11.8) |
| D-207 | Las notas de crédito migradas entran con el motivo «descuento de campaña», sin mes de campaña, que el Excel no trae, y copian la tasa de su factura; las que dejarían una línea en cero no se migran (`INITIALMIGRATION_CREDIT_NOTE_ZEROES_LINE`): se registran a mano con su motivo. Los pagos migrados son uno por proveedor y número de operación del Excel, por transferencia, sin cuenta ni constancia, en la moneda de sus facturas y con ese código como número de operación; su tasa es 1 en la moneda funcional y, en otra, la del tipo de compra del país en el catálogo para el día del pago o, si falta, la del Excel (D-230). Fuera del canal de dealers el pago se reparte entre sus facturas según el valor de sus unidades; en el canal de dealers, cada unidad se imputa por lo que le falta menos la diferencia por inicial que trae el Excel, que queda a cargo del cliente, y queda saldada (D-197) (§10, §11.8) |
| D-208 | La carga inicial registra en una sola carga las facturas, sus notas de crédito y sus pagos, para que los datos entren completos. Es síncrona: un .xlsx de a lo sumo 10 MB, el límite del servidor por archivo, con un tope de filas (D-231); un archivo más grande se parte, porque volver a subirlo no repite nada (D-201) (§11.8) |
| D-209 | La lista de garantía mobiliaria de un fondo cierra también las cesiones registradas a mano: si una unidad con placa cedida al fondo no figura, su cesión se cierra con la fecha de la lista, sin borrar la historia (D-30); la de una unidad sin placa no se cierra y se informa, y una placa cedida a otro fondo falla sin tocar nada (`VEHICLEFUNDASSIGNMENT_OTHER_FUND`). El fondo y la fecha de la lista quedan en el informe de la carga (§12.2) |
| D-210 | El registro del pago: `supplier_payments` lleva `exchange_rate_date`, `updated_at` y `updated_by`; cada aplicación guarda su propia tasa y su día —la del tipo de compra del país para el día del pago entre la moneda del pago y la de la factura o la orden, o 1 si son iguales—, porque un pago en soles tiene tasa 1 y no sirve para convertir una factura en dólares; lo que cubre una aplicación es su monto, que es dinero o saldo y cuadra con la constancia, más su retención; y un pago se aplica completo (`SUPPLIERPAYMENT_APPLIED_MISMATCH`), porque lo sin aplicar no sería deuda ni saldo (§10.1, §10.2) |
| D-211 | Órdenes e imputaciones: un pago se aplica solo a órdenes enviadas (`SUPPLIERPAYMENT_ORDER_NOT_PAYABLE`), nunca a una de un proveedor dealer, que no tiene unidades que imputar (`SUPPLIERPAYMENT_DEALER_ORDER`), y hasta lo que todavía se le puede adelantar: el total que imprime la orden, cuyos precios llevan el IGV, menos lo que le cubren los pagos vigentes que siguen en ella, menos el total de sus facturas vigentes en su misma moneda, de cero en adelante (`OrderAdvancePolicy`; una factura en otra moneda no se compara). Lo que cubre una aplicación a una orden, monto más retención, no pasa de eso (`SUPPLIERPAYMENT_EXCEEDS_OWED`), y una orden sin nada que adelantar no se ofrece; una orden con pagos no se cumple ni se anula (`PURCHASEORDER_HAS_PAYMENTS`), y lo aplicado a ella pasa a su factura al vincularlas solo si están en la misma moneda y la misma área; desvincular no devuelve nada a la orden. Lo imputado a una unidad no pasa de lo que le falta (`SUPPLIERPAYMENT_ALLOCATION_EXCEEDS_UNIT`). Lo no imputado se reparte al registrar, en proporción a lo que le falta a cada unidad y con la regla de céntimos de §10.3, y se guarda como imputaciones de una aplicación repartida (`spread`), que no cuentan para los límites de 100 unidades por documento y 500 por pago; lo que pasa de una orden a su factura también se reparte entre sus unidades (D-248). Reasignar es anular y copiar el pago (§10.2, §10.3) |
| D-212 | El pago no tiene fecha futura (`SUPPLIERPAYMENT_DATE_IN_FUTURE`); su número de operación es obligatorio en transferencia y cheque y no lo lleva un pago con saldo; sus motivos de anulación son `ERROR_REGISTRO` y `DEVUELTO`; un proveedor inactivo sigue recibiendo pagos, porque retirarlo es dejar de comprarle, no dejar de pagarle. Registrar exige `pagos.registrar_pago` en toda la empresa, en la marca comercial de cada línea vigente de las facturas que paga y de la plantilla de cada orden, y en el área del pago, con la marca y el área en una misma asignación; una orden de plantilla general o una factura de equipos pide todas las marcas, y un pago con saldo, todas las marcas y todas las áreas. Anular exige `pagos.anular_pago` con el mismo alcance (D-163, D-178, D-288). Quien ve una factura con `compras.ver` o una unidad con `stock.ver` ve si está pagada, sin montos, para que Operaciones sepa qué unidades retirar; los montos siguen a `pagos.ver` y a `stock.ver_costos` (§10). Los campos de D-248 y D-249 siguen esta regla: <ul><li>con `pagos.ver` en la empresa y el área del documento: `toBalance` de la posición de pago de la factura, de cada vehículo, de la factura, de Por pagar y de cada factura de lo que se le debe al proveedor; `customerInitial`, `pending` y `current` de cada vehículo de la posición; `spread` y `customerInitial` de las aplicaciones y las imputaciones de un pago; el rastro de la nota (`balance` de `GET /credit-notes/{id}`); y el del pago (`balanceSources`);</li><li>con `pagos.ver` en la empresa y acceso a todas las áreas, porque suman todas: el saldo del proveedor y sus notas con saldo (`sources` de su saldo y `balanceSources` de lo que se le debe);</li><li>con `stock.ver_costos`, como el resto de «Compra y costo» del vehículo: su `toBalance`, `customerInitial` y `pending`, y lo que pasó a saldo de cada nota (`passedToBalance`); y además con `pagos.ver`, en qué pagos se usó cada nota (`usedIn`);</li><li>sin montos, con `compras.ver`: el estado de pago de cada línea, con el que el formulario de la nota avisa que lo que acredite a un vehículo ya pagado pasará a saldo.</li></ul> |
| D-213 | La diferencia de cambio se informa por cada aplicación a una factura en moneda extranjera: lo que cubre a la tasa del día, más los céntimos que su equivalente tomó del redondeo para cuadrar con el pago (§10.2), menos lo que cubre a la tasa de la factura, en la moneda funcional, así que refleja lo que de verdad salió; con saldo a favor es cero, porque no se compró moneda, y una aplicación a una orden no la tiene. Nunca toca el costo de la unidad (D-194). Cada aplicación de un pago dice la tasa de su factura y su día (`invoiceExchangeRate`, con seis decimales, e `invoiceExchangeRateDate`), contra la que se mide su diferencia, nulas en una orden y en un documento en la moneda de la empresa; la tasa del día es la de la aplicación o, si el pago está en la moneda de la factura, la del pago. La ficha del pago dice de dónde sale la diferencia: con una factura, «Factura a 3.742 · pago a 3.760» debajo de ella; con varias, «De N facturas · el detalle en Aplicaciones», y cada fila de «Aplicaciones», su línea (DESIGN.md, revisión 78) |
| D-214 | La cuenta de origen: `company_bank_accounts` guarda las cuentas con que cada empresa paga, y `supplier_payments.bank_account_id` dice de cuál salió el dinero, porque los pagos no salen siempre de la misma. Una transferencia o un cheque registrados a mano la llevan (`SUPPLIERPAYMENT_BANK_ACCOUNT_REQUIRED`); efectivo y saldo a favor, no. La cuenta fija la moneda del pago (`SUPPLIERPAYMENT_CURRENCY_NOT_OF_ACCOUNT`). La pantalla la propone cuando es la única cuenta activa de la empresa en la moneda de los documentos del pago, aunque la empresa tenga otras en otra moneda, y nunca propone la última usada: sería un error que solo aparece al conciliar (D-246). No es tesorería: no guarda saldos ni movimientos, y la lista y el Excel de pagos filtran y muestran la cuenta para conciliar. El número de operación es único por proveedor (D-198). Las gestionan el superadministrador y el administrador de empresa (`configuracion.crear_cuentas_bancarias`, `configuracion.editar_cuentas_bancarias` y `configuracion.desactivar_cuentas_bancarias`), y solo quien las gestiona lee su número completo (§5.6, §6.2.1, §10.1) |
| D-215 | La constancia del pago (el voucher): `supplier_payments.file_path` guarda el archivo del pago, PDF, PNG, JPEG o WebP de a lo sumo 5 MB, como el de la factura (D-174), en `kept_files`. Es obligatoria al registrar a mano una transferencia o un cheque (`SUPPLIERPAYMENT_VOUCHER_REQUIRED`), porque su número de operación sale de ella; opcional en efectivo; y no la lleva un pago con saldo a favor (`SUPPLIERPAYMENT_VOUCHER_NOT_ALLOWED`). Se cambia sin anular el pago, y el cambio queda en la bitácora. Un pago registrado sin cuenta ni constancia, como los de la carga inicial, puede recibir la constancia después (§2.7, §10.1) |
| D-216 | La entrega de una unidad sigue vigente hasta que entra a Puesta a punto, y la siguiente la abre de nuevo: *Entregado* pide que su último paso a Activo sea posterior a su último paso a Puesta a punto. El negocio es de leasing y una unidad recuperada por incumplimiento se entrega a otro cliente; leerla *Entregado* para siempre la escondería del filtro *Listo para entrega*. La puerta de Disponible acepta ambos (D-183), y la brecha de días mide hasta la primera entrega (D-199) (§11.9) |
| D-217 | Sacar una unidad de Puesta a punto hacia un estado con `requires_enablement` exige que quien la mueve confirme que la revisó físicamente: el GPS, la pantalla si corresponde, las placas y el documento vehicular. Lo que la puerta lee se registró antes de que la unidad saliera y nada lo borra al recuperarla, así que sin la revisión pasaría una unidad devuelta sin GPS. Sin la confirmación el cambio se rechaza (`422 VEHICLE_PHYSICAL_CHECK_REQUIRED`), y queda en `vehicle_status_history.physically_verified`, con el quién y el cuándo de su fila. La decide el sistema por el estado de origen, sin marca en el catálogo, para que no se pueda apagar, como D-170. La unidad no vuelve a En habilitación: Puesta a punto es su habilitación (§8.2, §8.3, §8.4) |
| D-218 | El estado del contrato firmado es «Contrato firmado» (`CONTRATO_FIRMADO`), su motivo «Firma de contrato» (`FIRMA_CONTRATO`), y el permiso `stock.vender` se lee «Firmar contrato»: en un leasing no se vende nada al firmar, y la venta real es la directa o el traspaso al terminar el contrato (D-20). Activo es la unidad que está en leasing con el cliente. Contrato firmado lleva `requires_enablement`: ninguna unidad se coloca incompleta (D-184) (§8.2) |
| D-219 | Robado es un estado propio, de familia terminal y sin ingresos, al que se llega desde Activo o desde Custodia con los motivos robo, autorrobo y fraude. Un robo puede volver y un contrato terminado no: en Inactivo, «Recuperado» se ofrecería también a una unidad traspasada. Robado sale a Puesta a punto por «Recuperado» o a Inactivo por «Baja definitiva». Inactivo es final: ningún camino abierto sale de él (`STATUSCHANGEREASON_ORIGIN_OUT_OF_FLEET`) (§8.2, §8.3) |
| D-220 | Pérdida total es un estado propio, de familia terminal y sin ingresos: la reparación supera entre el 50 % y el 75 % del valor comercial, o hay partes críticas destruidas. Entra desde Siniestro y sale a Puesta a punto por «Recupera valor» o a Inactivo por «Baja definitiva» (§8.2, §8.3) |
| D-221 | La semilla trae los caminos del flujograma (§8.3), cada uno con su permiso (D-100): los de taller con `stock.atender_en_taller`, los de recuperación y salida con `stock.recuperar`. Choque va a Siniestro, y su camino a Mecánica está cerrado. La venta directa de una unidad de stock sin contrato sale de Disponible a En traspaso por «Venta directa» (D-239). No hay camino de Puesta a punto a Activo: una unidad para otro cliente pasa por Disponible (§8.3) |
| D-222 | Inventario y su Excel filtran por «Motivo», el código del motivo del último cambio (`currentReasonCode`), para que un motivo que llega a un estado desde dos sea uno solo, y por «Pasó por», un estado en que la unidad estuvo alguna vez (`passedThroughStatusId`). Sin ellos, las situaciones que siguen como motivo no se podrían listar, y una unidad robada y recuperada solo se vería en su propio historial (§8.4) |
| D-223 | El traspaso de una unidad se registra en su ficha (`PUT /vehicles/{id}/transfer`), con `stock.recuperar`, el permiso de salir de la flota, en En traspaso o en Inactivo (D-239): el día, sin pasar de hoy en la zona de la empresa; el motivo; y a quién, en `vehicles.transfer_owner_name`, porque Inventario muestra la propietaria vigente. Lo registrado se corrige con justificación, y cada campo deja su fila en la bitácora; no se deshace, igual que Inactivo es final. Inventario y su Excel dicen la propietaria en vigor. Registrar el traspaso no mueve el estado, y el camino de En traspaso a Inactivo exige que esté registrado (D-239) (§8.1) |
| D-224 | Por pagar es una opción propia de Compras, con `pagos.ver`: las facturas vigentes que la empresa todavía puede pagar, de la más antigua a la más nueva, con la antigüedad en días y cuatro tramos: hasta 30, de 31 a 60, de 61 a 90 y más de 90. No muestra un resumen encima de la lista, y la API no tiene uno (DESIGN.md, revisión 68). Se calcula en cada lectura con las mismas reglas de la ficha de la factura y del formulario del pago (D-190, D-197, D-199); las páginas se cortan en el servidor sobre las facturas abiertas, no en la base, porque lo que un dealer todavía puede pagar sale de una regla que no se escribe dos veces. Cada fila abre su factura y, donde `pagos.registrar_pago` actúa sobre su empresa, sus marcas y su área, el pago con esa factura (D-212, D-288). Lee las facturas por su área, y filtra por un área o por lo general. No incluye órdenes ni anticipos: por pagar es lo facturado. El Excel sale por `documents`, con el día en sus criterios, porque la antigüedad cambia aunque nada más cambie (§10.5) |
| D-225 | Una unidad del Excel cuyo `PROPIETARIO` no es la empresa terminó su contrato: entra en Activo por «Migración inicial», con su fecha de primera entrega, y en la misma carga pasa a En traspaso por «Contrato completado», con la nota «Propietario en el Excel: … Traspaso por registrar.», dos filas de historial; queda ahí hasta que se registra su traspaso (D-223) y pasa a Inactivo por «Traspaso inscrito» (D-239). Conserva su entrega y su brecha de días, el filtro por motivo la encuentra (D-222), y no hace falta un camino de alta propio. No se escriben los campos del traspaso: `vehicles_transfer_whole_ck` exige fecha, motivo y propietario juntos, y el Excel no trae la fecha, así que inventarla sería un dato falso. La lista de precarga y el informe la cuentan en En traspaso, en «Traspasos por registrar». Una fila con otro propietario y `ENTREGADO=NO` falla (`INITIALMIGRATION_OWNER_WITHOUT_DELIVERY`), porque no se sabe qué contrato terminó. Es «Contrato completado» por omisión, porque el Excel no distingue una venta directa (§11.8) |
| D-226 | La carga inicial tiene una lista de precarga: `POST /initial-migration-imports/preview`, con `stock.cargar_migracion_inicial`, corre los mismos pasos con cada factura en una transacción que se revierte, sin lote ni archivo guardado. Dice las filas que entrarían, las unidades por estado, cuántas dicen `ENTREGADO=SI`, para contrastarlas con el registro de clientes, las notas de débito, los traspasos por registrar y las filas que fallarían. Revierte en vez de calcular aparte para que la lista no se desvíe de la carga; las notas de crédito y los pagos solo se cuentan, porque necesitan sus facturas confirmadas (§11.8) |
| D-227 | Una unidad recuperada entra en Activo como cualquier entregada, porque el Excel de stock no la distingue, y se corrige por sus caminos: Activo → Custodia → Puesta a punto → Disponible (D-216) (§11.8) |
| D-228 | `PROPIETARIO` es texto libre, así que la empresa se reconoce sin mayúsculas, tildes, espacios ni puntuación, por su nombre comercial o por su razón social, y también por una parte de uno de ellos: «MILLENNIUM» y «Millennium Mobility S.A.C.» son ella. Vacío o «NO» también. Lo demás es otro dueño, y un nombre mal escrito se ve en la lista de precarga antes de cargar (§11.8) |
| D-229 | En la carga inicial: el código reservado `MIGRACION_INICIAL` nombra los tres caminos de alta de la carga —a En habilitación, a Disponible y a Activo—, que no cuentan para el camino de alta único ni para el estado inicial y que el catálogo no deja declarar con ese código (`STATUSCHANGEREASON_CODE_RESERVED`); `PUT /vehicle-equipments/{id}/serial` completa una sola vez el serial de un equipo que entró sin él (D-206); y el `N°` (`legacy_number`) no se repite en una empresa y una marca comercial (`INITIALMIGRATION_LEGACY_NUMBER_TAKEN`) (§8.3, §11.8) |
| D-230 | Reglas de la carga inicial: la tasa de un pago migrado usa el tipo de compra del país, el mismo de los pagos a mano —`venta` en Perú—; la aplicación va con tasa 1, porque el pago está en la moneda de su factura; un modelo o un color inactivo del catálogo se lee como inexistente, porque solo se listan los que una unidad puede tomar, y un proveedor o una moneda inactivos responden `SUPPLIER_INACTIVE` o `CURRENCY_INACTIVE`; y un paso que falla sin que nadie lo esperara cae en el informe (`INITIALMIGRATION_UNEXPECTED`) y la carga sigue, porque lo que ya entró solo lo cuenta su lote (§11.8) |
| D-231 | La carga inicial toma hasta 400 filas por archivo (`imports.max-rows.migracion-inicial`, `IMPORTS_MAX_ROWS_INITIAL_MIGRATION`), para que termine en menos de un minuto, bajo el corte de Cloudflare; un archivo con más responde `422 IMPORTBATCH_TOO_MANY_ROWS`. Un archivo más grande se parte sin separar una factura, una nota ni un bloque de pago (§11.8) |
| D-232 | La capa de lectura es el módulo `reporting`, que lee por SQL las vistas que publican los dueños (D-304), bajo la seguridad a nivel de fila de quien consulta, y nunca escribe ni tiene tablas propias. Las reglas que tienen dueño no se reescriben en SQL, para que un reporte nunca diga otra cosa que la ficha: el estado de habilitación, la entrega vigente, la brecha de días y si la pantalla aplica a una unidad se piden a `fleet::acl` (D-300), y los montos de la compra y del pago de una unidad, a `procurement::acl` (D-280); las cesiones a los fondos las lee de la vista `report_unit_guarantees`, que publica `financing`. `reporting` depende de `documents::acl`, `fleet::acl` y `procurement::acl`. `reportes.ver` lo tienen el superadministrador, el administrador de empresa, Operaciones y Contabilidad |
| D-233 | Un reporte es de una empresa: `companyId` es obligatorio, porque de ella salen la zona y la moneda funcional, y dos monedas no se suman. La marca comercial es opcional, y una asignación acotada a marcas lee solo esas. Las unidades anuladas no cuentan |
| D-234 | El exportable de stock (`GET /reports/stock`) conserva los 52 encabezados y el orden de la plantilla del cliente, en cualquier idioma. ENTREGADO dice si la entrega sigue vigente (D-216) y FECHA DE PRIMERA ENTREGA es la primera; PROPIETARIO es a quién se traspasó (D-223) o la razón social de la empresa, que es quien figura en el registro; DECLARACIÓN DE STOCK es la última entrada a Disponible, para que una unidad recolocada diga cuándo volvió a estar lista; MONTO DE PAGO suma los pagos completos que alcanzan la unidad, y si están en dos monedas los muestra separados. Las columnas de póliza salen vacías (§11.6). La compra de una unidad sale solo si una misma asignación de `reportes.ver` lee la empresa, la marca de la unidad y el área de su factura, y sus montos, si una misma asignación de `stock.ver_costos` lee esas tres; ese permiso entra en el alcance del documento: quien no ve montos nunca recibe el archivo de quien sí. El día de la empresa entra en el pedido, porque la brecha cambia sin que nada más cambie |
| D-235 | Los indicadores del flujograma se calculan como dice §10.5. Robado, Pérdida total y En traspaso no son paralizadas: son de familia terminal y no entran en el porcentaje de activación (D-239). La ventana de «por vencer» es de 72 horas. «Próximas a resolución» son las unidades en Custodia con tolerancia vencida o por vencer, porque Custodia es el único estado que lleva a «Resolución de contrato». «En riesgo de pérdida» son las unidades en Custodia por Incautación, Comisaría o Depósito: una autoridad las tiene. El costo por día paralizada no se calcula, porque no hay ese dato |
| D-236 | La diferencia por inicial (`GET /reports/initial-differences`) lista solo las unidades saldadas de un concesionario cuya diferencia es `INICIAL_DEL_CLIENTE` (D-197), exige `stock.ver_costos` en la empresa y totaliza por moneda (`GET /reports/initial-differences/totals`). Las dos listas de Reportes cortan sus páginas en memoria, como Por pagar (D-224), porque lo que las ordena sale de reglas que no se escriben dos veces |
| D-237 | `vehicle_keys`, `vehicle_tax_declarations` y `vehicle_fund_assignments` cambian la versión de sus datos en `data_versions` al insertar o actualizar filas, porque el exportable de stock las muestra y un cambio en ellas debe cambiar la versión del documento |
| D-238 | `stock.entregar` lo tienen el superadministrador, el administrador de empresa y `ASESOR_VENTAS`, que registra la entrega al cliente en su sede: sobre las unidades que están en la ubicación propia de su sede (D-101) (§5.6) |
| D-239 | Estado `EN_TRASPASO`, «En traspaso»: el tiempo en que la notaría inscribe el traspaso de una unidad cuyo contrato terminó o que se vendió directo. Es de familia `terminal`, sin ingresos: no cuenta en el porcentaje de activación ni como paralizada. Su código es fijo, como el de `INACTIVO`, y ni En traspaso ni Inactivo se desactivan (`422 VEHICLESTATUS_TRANSFER_RETIREMENT_NOT_ALLOWED`). La salida de la flota pasa por él: Activo → En traspaso por «Contrato completado» o «Venta directa», Disponible → En traspaso por «Venta directa» y En traspaso → Inactivo por «Traspaso inscrito» (`TRASPASO_INSCRITO`), todos con `stock.recuperar`; los caminos de Activo y de Disponible a Inactivo por esos motivos están cerrados. El traspaso —`transfer_date`, `transfer_reason` y `transfer_owner_name` (D-223)— se registra en En traspaso o en Inactivo; en otro estado responde `422 VEHICLE_TRANSFER_NOT_ALLOWED`, y el camino de En traspaso a Inactivo exige que esté registrado: sin él, `422 VEHICLE_TRANSFER_REQUIRED`. `stock.recuperar` dice «Los caminos de recuperación y de salida de la flota: Custodia, Robado, Pérdida total, En traspaso e Inactivo; y el traspaso de la unidad que salió». Los caminos a En traspaso tienen 720 horas de tolerancia, lo que tarda la notaría, con «avisar» (D-240). La carga inicial deja En traspaso la unidad con otro propietario (D-225) (§8.1 a §8.3, §10.5, §11.8) |
| D-240 | La tolerancia de cada camino —`sla_hours` y `on_breach`— viene en la semilla, para que toda base nueva nazca con ellas; el superadministrador las ajusta en Catálogos › Estados y motivos, con `catalogos.editar_estados`. Cambiar una tolerancia vale para los movimientos siguientes: el vencimiento se calcula al registrar cada movimiento, y el historial solo se inserta (§8.4). Los caminos de alta, el regreso automático y los que llegan a Activo y a Inactivo no tienen tolerancia; «Firma de contrato» tiene 48 horas con `mover_sola`, que devuelve la unidad a Disponible; los demás tienen «avisar» con sus horas (§8.3) |
| D-241 | La historia de los reingresos: `employee_tenure_periods`, de `organization`, de solo inserción (§5.3). Cada regreso guarda, en la misma transacción, el período que se cierra: el ingreso y la salida, que no es anterior al ingreso, con la empresa en la llave compuesta hacia `employees (id, company_id)`, quién registró el regreso y cuándo. Row Level Security por `company_id`, con políticas para leer e insertar; la cuenta de la aplicación no la modifica ni la borra. Se versiona en `data_versions`. El período vigente sigue en `employees`. Se lee en `GET /api/v1/employees/{id}/tenure-periods`, con el permiso y el alcance con que se lee la fecha de ingreso (`configuracion.ver_colaboradores`, D-105): primero el período de `employees`, vigente o cerrado por la última salida, y después los que cerraron sus regresos, del más reciente al más antiguo. La ficha del colaborador lo muestra en su panel «Historial de ingresos», de solo lectura, sin el motivo de cada salida, que no se guarda. Corregir al colaborador no deja su ingreso antes de la salida del último período que cerró —el mismo día sí—, o responde `422 EMPLOYEE_HIRE_DATE_BEFORE_PREVIOUS_TERMINATION` en `hireDate`, para que los períodos no se crucen (§5.3) |
| D-242 | El módulo `notifications` (D-143) tiene dos tablas (§2.7). `notifications` es la bandeja de salida: canal (`correo`), tipo, destinatario, plantilla, parámetros en `jsonb` con la lista de los sensibles, estado (`pendiente`, `enviada`, `fallida` o `vencida`), intentos, próximo intento, vencimiento, momento del envío e identificador del proveedor. No lleva `company_id`, la lee solo el alcance `SYSTEM` (NTF-R10) y no se borra; sus parámetros sensibles se vacían al enviar, al fallar o al vencer (NTF-R11). `notification_attempts`, de solo inserción, guarda cada intento: su notificación, su momento, su resultado (`aceptado` o `fallido`), su código de error y la respuesta resumida del proveedor. Row Level Security habilitada y forzada en las dos tablas, con políticas solo para el alcance `SYSTEM`; la cuenta de la aplicación tiene `SELECT` e `INSERT`, y `UPDATE` solo de las columnas de `notifications` que cambian al enviarla; los `CHECK` atan `next_attempt_at` a `pendiente` y `sent_at` a `enviada`, y prohíben un parámetro sensible fuera de `pendiente`. El canal es el correo, con tres proveedores que se eligen solo con `NOTIFICATIONS_EMAIL_PROVIDER`: `capturing`, para desarrollo y pruebas, que no envía nada; `sendgrid`, la API v3 por HTTP (D-256); y `smtp`, un relay SMTP como el de Google Workspace (D-257). Ningún correo se envía dentro de la transacción del hecho: la fila se escribe en ella y un proceso programado (`notifications.dispatch`, en una sola instancia) la despacha, al menos una vez. NTF-R04 se cumple reservando el intento con un plazo de dos minutos antes de llamar al proveedor, sin llave de idempotencia; los reintentos empiezan en 1 minuto y se duplican hasta 1 hora, con 10 intentos por omisión (`NOTIFICATIONS_DISPATCH_MAX_ATTEMPTS`), unas 4 horas. `NotificationService.deliversEmail()` dice si un correo llega a la persona, y cada intento cuenta en `notifications.delivery.attempts`, con un vigilante que escribe una línea `ERROR` cuando fallan (D-258). Fuera de `dev`, que toma `capturing` y su propio remitente, la aplicación no arranca sin `NOTIFICATIONS_EMAIL_PROVIDER` ni `NOTIFICATIONS_EMAIL_FROM`, y el arranque revisa solo las variables del proveedor elegido. Con `capturing` en un entorno desplegado ningún correo sale (§2.7) |
| D-243 | Restablecer la contraseña con un enlace. Un token al azar de 256 bits, del que la base guarda solo el SHA-256, en `password_reset_tokens`: una tabla de control de `iam`, como `sign_in_throttles`, sin `company_id` ni Row Level Security, con `DELETE` para purgar; un proceso programado borra los vencidos cada hora. Vence a los 30 minutos si lo pide la persona y a las 24 horas si lo envía un administrador. Es de un solo uso: usarlo fija la contraseña, borra todos los enlaces de la cuenta y cierra sus sesiones, en la misma transacción; un enlace nuevo reemplaza al anterior. Un enlace inválido, vencido, usado o reemplazado, o de una cuenta que se bloqueó, cambió su contraseña entre los dos pasos de su uso o espera su activación, responde siempre `422 PASSWORD_RESET_LINK_INVALID`. La persona lo pide en «¿Olvidó su contraseña?» (`/iam/forgot-password`), con `POST /api/v1/authentication/password-reset-requests`, que responde siempre `202`, exista o no la cuenta. Ese pedido pasa por el freno del navegador —contadores propios en `sign_in_throttles`, de `kind` `recuperacion`, por correo y por correo y navegador de confianza; un pedido frenado también responde `202`—, espera 5 minutos desde el último enlace de la cuenta, pedido o enviado por un administrador (`users.password_reset_issued_at`), y solo emite a una cuenta activa, sin bloqueo vigente, que no sea `SYSTEM`; a una cuenta que espera su activación le envía un código de activación en lugar del enlace (D-258). El administrador lo envía en `POST /api/v1/users/{id}/password-reset`, con `seguridad.restablecer_contrasenas` y las guardas de D-63: la contraseña anterior se reemplaza por el BCrypt de un secreto que nadie conserva, se cierran las sesiones de la cuenta, `must_change_password` queda encendido hasta que la persona usa el enlace y responde `202` con el correo enmascarado; a una cuenta que espera su activación responde `422 USER_PENDING_ACTIVATION`, y si los correos no llegan a nadie, `503 EMAIL_DELIVERY_UNAVAILABLE` sin cambiar nada (D-258). El enlace se usa en `POST /api/v1/authentication/password-resets`, con `token` y `newPassword`, que sigue las reglas de longitud (D-145) y es distinta de la actual. El enlace es `<URL pública>/iam/reset-password#<token>`: el fragmento no viaja al servidor ni en el `Referer`, y la pantalla se sirve con `Referrer-Policy: no-referrer`. Usar el enlace no toca el contador del freno del inicio de sesión. Un enlace nunca activa una cuenta: solo la activación, con el código y el documento (D-255, D-258) (§5.4, §5.12) |
| D-244 | El estado de pago de una factura, derivado y nunca guardado, con el vocabulario del de sus unidades (D-199, D-212). Se calcula con lo que se debe (`owed`, D-248; lo aplicado suma el monto y la retención de cada aplicación de un pago vigente) y, en el canal de dealers, `payable = owed − iniciales de clientes de sus unidades saldadas` (D-197). Una factura anulada no tiene estado. Una vigente está en `ANULADA_POR_NOTAS` si sus notas vigentes cubren todo su total —el texto que ya lee una línea cuyas notas la llevan a cero—; en `SALDADA` si `payable ≤ 0` y hay iniciales saldadas; en `PAGADA` si `payable ≤ 0`, también cuando algo pasó a saldo, que el desglose dice aparte; en `SIN_PAGO` si nada se le aplicó; y en `PARCIAL` en cualquier otro caso. El `owed` de un dealer sigue contando las iniciales de sus unidades saldadas, así que una factura `SALDADA` puede deber más que cero, y lo explica `settledInitials` de su posición. La lista de facturas (`GET /api/v1/purchase-invoices`) y su ficha devuelven `paymentStatus` a quien las lee con `compras.ver`; lo aplicado (`appliedTotal`) y lo que se debe (`owed`) solo a quien tiene `pagos.ver` en la empresa y en el área de la factura (D-288), nulos para cualquier otro y en una factura anulada. La lista se filtra por `paymentStatus`, con los cinco códigos en cualquier mayúscula —uno fuera de ellos responde `400 VALIDATION_ERROR` en `paymentStatus`, y una factura anulada no entra nunca en el filtro—; con ese filtro se busca sin paginar, se calcula el estado y se pagina en memoria, como «Por pagar» y los reportes (D-236), porque lo que se debe no es una columna y el de un dealer depende de la cobertura de sus unidades. La exportación suma la columna «Estado de pago», después de «Estado», vacía en una anulada y sin montos, porque exportar solo pide `compras.ver`; respeta el filtro, y su versión sigue también la de las notas y la de los pagos, que cambian el estado. Las filas de la lista llevan sus `allowedActions`, con la regla de la ficha, para que su menú ofrezca registrar un pago o una nota y descargar el comprobante, y una página lee una sola vez lo que su pago y sus acciones necesitan, con cualquier número de filas. Cada aplicación de la posición de pago de una factura nombra la cuenta de la que salió el pago (`bankAccountName`, D-214), nula sin cuenta. La ficha de la factura dice su pago en un resumen sobre sus datos, «Pagos» queda con la tabla de sus pagos, con la cuenta de cada uno, y la lista suma la columna «Pago» y los filtros Tipo y Pago (DESIGN.md, revisión 63) (§9, §10) |
| D-245 | La experiencia de los pagos a proveedores, sobre las mismas reglas (D-194 a D-198, D-210 a D-215). El monto del pago no se escribe: es la suma de lo que se paga de cada documento, en la moneda del pago, así que el pago se aplica completo por construcción (D-210); el backend recibe `amount` y lo compara. El vocabulario de Compras y de la ficha de la unidad: «Pendiente» para lo que se debe —en el formulario del pago y en la pantalla Por pagar, «Por pagar»—, «Pagado» para lo aplicado más la retención y «Concesionario» por dealer; «Saldo a favor» es el crédito del proveedor. `pagos.registrar_pago` se lee «Registrar pagos y asignarlos a unidades». Un pago puede empezar con varias facturas del mismo proveedor y empresa, desde «Por pagar» (`?facturas=`, hasta 100) o desde la ficha del proveedor («Pagar lo pendiente», con el proveedor y su empresa, sin marcar nada); Por pagar no reemplaza lo elegido cuando se marca una factura de otro proveedor, sino que lo dice y retiene el pago. La pantalla dice todas a la vez las razones que retienen un pago, también el total que pasa el saldo a favor. La lista de pagos se busca también por el número de los documentos que pagó (`q`): la factura por su número como se muestra y como lo guarda su registro (D-160), así que `F002-00007741` encuentra `F002-7741`, y la orden por su número como se muestra, sin mayúsculas ni tildes (D-142). Cada fila trae sus documentos (`documents`: `type` `INVOICE` u `ORDER`, identificador público y número como se muestra), cada uno una sola vez, en el orden de su primera aplicación, también en la ficha. La lista lee seis columnas, con «Pagó» y «Cómo», y la ficha del pago abre con una franja de quién se pagó, cuánto, cómo, cuándo y su estado. «Compra y costo» de la unidad muestra su tasa con seis decimales. La pantalla del registro la fija D-246 (DESIGN.md, revisión 67) |
| D-246 | Registrar pago (`/procurement/supplier-payments/new`) es una página, sobre las reglas de D-194 a D-215 y el contrato de D-245 —`amount`, las aplicaciones con su retención y sus imputaciones, `settlesUnit` y `requestId`; a lo sumo 100 aplicaciones, 100 unidades por documento y 500 por pago—: <ul><li>**En el orden en que la persona lo piensa.** Una fila con «Proveedor», que se busca, y «Factura u orden», una lista de lo que se le debe: sus facturas y sus órdenes enviadas, estas como «Orden … · anticipo». Con más de una empresa, «Empresa» va primero en esa fila. «Factura u orden» espera al proveedor, se abre sola cuando se lee lo que se le debe y elige el único documento cuando hay uno; un documento que el pago no puede pagar —otro par de monedas (D-194) o una orden de un concesionario (D-197)— se ofrece retenido con su razón. Elegir un documento abre su sección, y «Agregar otra factura» suma otro al mismo pago; «Pagar N facturas» de Por pagar y la copia de un pago anulado abren el formulario con todos sus documentos. Los documentos se envían de lo más antiguo a lo más nuevo, sea cual sea el orden en que se eligieron. Un proveedor al que no se le debe nada es un estado vacío, con su saldo a favor, «Elegir otro proveedor» y «Ver el proveedor».</li><li>**Los vehículos de la factura.** Su sección dice arriba sus cifras —total, notas de crédito, ya pagado y por pagar— y debajo, en una tabla, cada vehículo con su estado de pago (Pagada, Pago parcial o Sin pago), lo que tiene por pagar y «Se paga ahora». «¿Qué paga de esta factura?» es una lista de tres: «Todos los vehículos pendientes», la de partida, que paga lo que se debe de la factura sin imputaciones; «Solo algunos vehículos», con un monto en cada vehículo marcado (D-247); y «Otro monto», que se escribe y no envía imputaciones. Las dos sin imputaciones las reparte el backend al registrarlas y guarda el reparto (D-248). Una orden no tiene vehículos: su sección pide el monto del anticipo y dice por qué (D-211).</li><li>**El concesionario** paga vehículo por vehículo (D-197) y no tiene «¿Qué paga de esta factura?»: cada vehículo por pagar es una casilla marcada con todo lo que debe, y uno pagado de menos pregunta «Quedan … por pagar de este vehículo. ¿Los pagó el cliente como inicial?»; con «Sí, la pagó el cliente», que se deshace, la imputación salda la unidad (`settlesUnit`), y la fila lo dice: «La diferencia, …, la pagó el cliente como inicial. Este vehículo queda pagado.»</li><li>**«¿Con qué se paga?»** es una lista: Transferencia, Cheque, Efectivo y «Saldo a favor». «Saldo a favor» se ofrece solo cuando el proveedor tiene saldo en la moneda de los documentos, y se retiene, con su razón, cuando el permiso de quien registra se limita a una marca (D-195, D-212). La pantalla dice de dónde sale el saldo: de las notas que llegaron cuando su vehículo ya estaba cubierto (D-248); una nota de un vehículo que todavía debe baja lo que se debe y no es saldo. Con saldo, el pago usa a lo sumo lo disponible, y si no alcanza, la factura queda con el resto por pagar: «Todos los vehículos pendientes» y «Otro monto» bajan solos hasta el saldo, y en «Solo algunos vehículos» y en el concesionario la pantalla pide bajar lo de los vehículos (D-247). Pasar a «Saldo a favor» quita las órdenes y las facturas de otra moneda y lo dice («Se quitó OC-GEN-2026-0001: el saldo a favor solo paga facturas en PEN.»), y un método que mueve dinero recuerda el saldo disponible.</li><li>**«Cómo se paga»** aparece después de elegir una factura u orden, o con «Saldo a favor», y sigue el orden del documento; su disposición la fija DESIGN.md (revisiones 75 y 77 a 81). La cuenta es una lista, con su nombre, el banco, la moneda y sus últimos dígitos («BCP · USD · ···7788»); se propone cuando todos los documentos son de una moneda y es la única cuenta activa de la empresa en ella, nunca con documentos de dos monedas, en una copia ni la última usada (D-214), y una propuesta sigue a los documentos mientras la persona la conserva. La cuenta fija la moneda del pago; antes de elegirla, una transferencia o un cheque se toman en la moneda de sus documentos cuando la comparten. La conversión se dice en palabras: «Se paga en soles: USD 53,800.00 son PEN 184,211.20 al tipo de cambio 3.424 del 10/11/2026.», con «(no hay del 11/11/2026)» cuando la tasa es de un día hábil anterior; la tasa se muestra solo cuando hay una conversión, y la diferencia de cambio se queda en la ficha del pago (D-213).</li><li>**La constancia** se comporta como el archivo de una factura (`DocumentFile`): una zona para soltarla hasta elegirla y, elegida, la caja compacta de un archivo, con su peso tras el nombre y sus acciones como botones de ícono nombrados; en el teléfono, solo se nombra. La pantalla dice «Constancia» en todas partes: en el formulario, en los rechazos del registro y en la ficha del pago («Cambiar constancia», «Adjuntar constancia», «Descargar constancia»). Cuándo se exige sigue D-215.</li><li>**Los errores y el botón.** Al abrir, el formulario no dice ningún error; un campo dice el suyo una vez que se editó y se dejó. «Registrar pago» está siempre habilitado: si falta algo, el pie dice el primer motivo como lo que hay que hacer y el foco va al primer campo con error, en el orden de la pantalla; un rechazo del backend, a lo que nombra o a la línea de error del pie. El botón se deshabilita solo mientras guarda; `requestId` impide registrar dos veces el mismo pago (D-198).</li><li>**El pie** (`mm-form-foot`, el de Registrar factura) dice «Total a pagar» o «Se paga con saldo a favor», «Paga» y la retención, una línea con lo que falta en el orden de la pantalla —«Falta: proveedor», «Falta: factura u orden», «Falta: constancia y n.º de operación»— y «Guardando los datos…» mientras registra; en el teléfono, la barra fija de la revisión 34.</li><li>**Palabras llanas:** «Por pagar» por lo que se debe; «Cuenta de la que salió el dinero»; «Constancia»; «N.º de operación»; «Retención del IGV», que cuenta como pagado al proveedor (D-196); y «Saldo a favor».</li><li>**La retención** es opcional y se escribe (D-196): «+ Retención del IGV» abre la de un documento y la propone en el 3 % de lo que se paga de él, redondeado mitad hacia arriba, con la ayuda «3 % de PEN 5,900.00. Si el comprobante dice otro monto, escríbalo.»; escrita a mano dice «Monto escrito a mano.», con «Volver al 3 %». No se ofrece con saldo, y el backend no la calcula. Cada aplicación envía lo que se paga menos su retención (D-210).</li></ul> Errores solo después de editar, un resumen de errores, el botón que envía nunca deshabilitado y una sola columna siguen las guías de formularios de NN/g y GOV.UK (DESIGN.md, revisiones 69 a 71 y 85) (§10.1, §10.2) |
| D-247 | Registrar pago: lo que se paga de cada vehículo, sobre la regla del backend de D-211 —una imputación por vehículo, hasta lo que le falta—. <ul><li>**«Solo algunos vehículos»** lleva un monto en cada vehículo marcado: de partida, lo que debe, y se corrige a mano, nunca más de lo que le falta. Lo que se paga de la factura es la suma de esos montos, y el pago envía una imputación por vehículo, sin saldarlo. La pantalla lo explica, «Marque cuáles y cuánto se paga de cada uno», y un monto inválido detiene el registro y recibe el foco.</li><li>**Con saldo a favor,** el monto que se propone al marcar un vehículo no pasa de lo que queda del saldo; si lo escrito lo supera, la pantalla pide bajar lo que se paga de los vehículos, como en el concesionario. «Todos los vehículos pendientes» y «Otro monto» bajan solos hasta el saldo.</li><li>**La copia** de un pago anulado («Anular y copiar») de un proveedor normal con imputaciones elegidas queda en «Solo algunos vehículos» con sus montos, topados en lo que cada vehículo debe hoy y en el saldo. Una aplicación repartida (D-248) se copia como «Todos los vehículos pendientes» o como «Otro monto», según haya cubierto o no todo lo que se debía.</li><li>**«Otro monto»** es el pago que no elige vehículos: el sistema lo reparte al registrarlo y guarda el reparto (D-248). Con el monto vacío, el pie de la tabla dice «Escriba el monto para ver cómo se reparte».</li><li>**La tabla de vehículos:** el dinero a la derecha, el vehículo a la izquierda y el estado al centro, y sus columnas cuentan la del monto también fuera del concesionario.</li></ul> Lo que se envía es el contrato de D-246 (§10.2, §10.3; DESIGN.md, revisión 75) |
| D-248 | El saldo a favor se mide por vehículo, para que la nota de un vehículo ya pagado pueda pagar otra factura del mismo proveedor mientras la factura original sigue debiendo sus otros vehículos, sin cambiar lo facturado, y para que en el concesionario una nota posterior a saldar pase entera a saldo sin achicar la inicial del cliente: <ul><li>**La regla, por vehículo** —cada línea de vehículo de la factura, vigente o anulada porque una nota la dejó en cero—: *valor* es lo facturado menos sus notas vigentes; *cubierto*, sus imputaciones de pagos vigentes, elegidas o repartidas, y su parte del fondo de las aplicaciones sin reparto; *inicial*, la congelada si está saldado, y si no cero; *pendiente*, valor − cubierto − inicial, nunca menos de cero; y *pasó a saldo*, cubierto + inicial − valor, nunca menos de cero. Toda pantalla muestra la identidad **valor − cubierto − inicial + pasó a saldo = pendiente**. La «diferencia» de la API es pendiente + inicial, nunca negativa: `differenceKind` es `PENDIENTE_DE_PAGO` siempre que algo está pendiente, e `INICIAL_DEL_CLIENTE` solo cuando nada lo está y la inicial es mayor que cero.</li><li>**Por factura,** con E la suma de lo que pasó a saldo de sus vehículos: lo que se debe (`owed`) es total − notas − aplicado + E, con su signo; lo que pasa a saldo (`toBalance`), el mayor entre E y aplicado + notas − total; y lo que se puede pagar (`payable`), lo que se debe menos las iniciales. **El saldo** del proveedor, por moneda, es la suma de `toBalance` de sus facturas menos lo consumido (D-195); `overpaid` del saldo del proveedor dice lo que pasó a saldo.</li><li>**El reparto se guarda.** Los pagos sin vehículo —«Todos los vehículos pendientes», «Otro monto», el anticipo que pasa de una orden a su factura y el bloque migrado de un proveedor normal— se reparten al registrarlos, en proporción a lo pendiente de cada vehículo vigente y no saldado y con la regla de céntimos de §10.3, y el reparto se guarda como imputaciones de una aplicación marcada repartida (`payment_applications.spread`), que no cuentan para los límites de 100 por documento y 500 por pago ni para la comparación de un envío repetido. Así, una nota posterior afecta solo a su vehículo. Una aplicación que los vehículos no pueden recibir se guarda como fondo, con `spread` falso: el fondo se reparte al leer, entre los vehículos vigentes no saldados, en proporción a lo que a cada uno le falta, y nunca cubre dos veces un vehículo ya pagado.</li><li>**La inicial se congela al saldar.** La imputación que salda guarda la inicial del cliente (`payment_allocations.customer_initial`), lo que le faltaba al vehículo después de ella; la lleva solo esa imputación, mayor o igual que cero. Una nota posterior no la achica: lo que la nota baja pasa a saldo. Un vehículo saldado sigue `SALDADA` y acepta otro pago, sin saldar, solo por lo que le falte además de su inicial, que dice su `pending` —normalmente nada, y entonces se rechaza con `SUPPLIERPAYMENT_UNIT_SETTLED`—, lo que ocurre cuando se anula una nota registrada antes de saldarlo. `customerInitial` es cero en una unidad no saldada y nulo en una imputación que no salda.</li><li>**Los ejemplos** (§10.4): V1 y V2 de 10 000,00, V1 pagado con una imputación de 10 000,00, y una nota de 1 000,00 sobre V1: se deben 10 000,00, todo de V2, y pasan 1 000,00 a saldo. Lo mismo pagado con «Otro monto» de 10 000,00, que guarda 5 000,00 en cada uno: se deben 9 000,00 —4 000,00 de V1 y 5 000,00 de V2— y nada pasa a saldo. Un concesionario con un vehículo saldado por 50 000,00 —42 000,00 de Millennium y 8 000,00 de inicial— y una nota posterior de 10 000,00: la factura debe los 8 000,00 de la inicial, que Millennium no paga, sigue saldada, y pasan 10 000,00 a saldo. Y si esa nota llegó antes de saldar —Millennium 32 000,00 más 8 000,00 de inicial— y después se anula: al vehículo saldado se le pueden pagar 10 000,00, y nada pasa a saldo.</li><li>**Lo que se sostiene:** un pago de dinero nunca crea saldo, porque lo topan lo que se debe de la factura y lo que le falta a cada vehículo; una nota nueva nunca baja el saldo, ni lo que aportaron las notas anteriores; el filtro previo de Por pagar en la base es seguro, porque E nunca supera las notas; y las anulaciones de un pago y de una nota bloquean al proveedor.</li><li>**Lo que se ve:** la posición de pago de la factura, cada vehículo, la factura, Por pagar y lo que se le debe a un proveedor suman `toBalance`; cada vehículo, además, `customerInitial`, `pending` y `current`; las aplicaciones y las imputaciones de un pago, `spread` y `customerInitial`; y la unidad, en su costo de compra, `toBalance`, `customerInitial` y `pending` (quién ve cada uno, D-212). La ficha de la factura dice «Pasó a saldo a favor», con Total − Notas − Pagado + Pasó a saldo = Pendiente, y su panel de líneas da por vehículo lo cubierto, la inicial, lo que pasó a saldo y lo pendiente; el formulario del pago suma la cifra «Pasó a saldo» de un documento cuando es mayor que cero; el proveedor dice «Pasó a saldo a favor»; y «Compra y costo» del vehículo, valor − cubierto − inicial + pasó a saldo = pendiente. El reporte «Diferencia por inicial» lista los saldados con inicial mayor que cero, y el exportable de stock lee la inicial congelada. Por pagar exporta lo que pasó a saldo en su propia columna, y «Unidades imputadas» de la exportación de los pagos cuenta las imputaciones repartidas.</li></ul> (§9.5, §10.2 a §10.5; DESIGN.md, revisión 76) |
| D-249 | El rastro de cada nota: qué notas usó cada pago con saldo, para que quede registrado en qué se usó la nota de un vehículo ya pagado. <ul><li>**Al registrar un pago con saldo** se guarda qué notas consumió y cuánto de cada una, en `supplier_balance_uses` (§10.4): primero el saldo que no explica ninguna nota, «sin nota», y después las notas en el orden en que se registraron. Se guarda con el proveedor ya bloqueado, en el paso del saldo del registro, y no cambia nunca. Un pago nombra cada fuente una vez, también «sin nota», y lo que ninguna fuente puede dar se guarda como «sin nota».</li><li>**Lo que aporta cada nota** se cuenta por factura: cada línea de una nota, en el orden de registro de su nota y de la línea, aporta lo que sube lo que su factura pasa a saldo (`toBalance`, D-248); lo que no explica ninguna nota es «sin nota». Lo disponible de una nota es su aporte menos sus usos en pagos vigentes. Una nota registrada después nunca cambia lo que aportaron las anteriores.</li><li>**Ninguna anulación deja un uso sin respaldo.** Una nota cuyo saldo se usó no se anula hasta anular ese pago: anular una nota se rechaza si a ella, o a otra cuyo aporte cambia sin ella, le quedaría un uso sin respaldo, con `422 CREDITNOTE_BALANCE_USED`, y si deja negativo el saldo del proveedor en una moneda, con `422 CREDITNOTE_SUPPLIER_BALANCE_NEGATIVE`. Un pago no se anula si deja un uso sin respaldo, con `422 SUPPLIERPAYMENT_BALANCE_USED`, y si deja negativo el saldo del proveedor en una moneda, con `422 SUPPLIERPAYMENT_BALANCE_NEGATIVE`. `…_BALANCE_USED` se revisa antes que `…_BALANCE_NEGATIVE` y nombra en `context.sources` solo las fuentes que la anulación deja cortas, cada una con lo que pasaría, lo usado y los pagos que la usaron. Anular el pago con saldo libera sus usos, porque solo cuentan los de pagos vigentes. Los dos chequeos van bajo el candado del proveedor.</li><li>**Lo que se ve:** la ficha de la nota, con `pagos.ver`, un panel «Saldo a favor» con lo que pasó a saldo, dónde se usó —fecha, facturas y monto, con enlace al pago— y lo disponible (`GET /credit-notes/{id}`, `balance`); la ficha de un pago con saldo, «De dónde salió el saldo», cada nota con su monto y su enlace (`balanceSources`); el formulario del pago, al elegir «Saldo a favor», de qué notas sale, «USD 1,000.00 de NC F001-45»; el proveedor, las notas con saldo disponible (`sources`, por moneda, en su saldo; y `balanceSources`, filtradas por la moneda pedida, en lo que se le debe); y el vehículo, en «Compra y costo», bajo cada nota, lo que pasó a saldo y en qué factura se usó, con el enlace al pago solo para quien lee los pagos (`passedToBalance` y `usedIn`, este por nota, repartido en el orden de los usos y solo en la lectura de una unidad). El formulario de la nota avisa, en cada línea cuyo vehículo ya está pagado, que lo que acredite pasará a saldo a favor del proveedor: lo dice por el estado de pago de la línea, sin montos.</li></ul> `supplier_balance_uses` tiene sus llaves y su Row Level Security por empresa, como sus vecinas, y la cuenta de la aplicación solo `SELECT` e `INSERT`: es inmutable por sus permisos. No se versiona, porque ningún documento la muestra. El pago no apunta a una nota en su fila: sus usos se guardan aparte (D-195) (§10.1, §10.4; DESIGN.md, revisión 76) |
| D-250 | Una unidad que se firmó o se entregó a un cliente no se anula. `fleet` lee el contrato del historial de la unidad: lo tiene la que espera en Contrato firmado y la que entró alguna vez a Activo, aunque haya vuelto a Puesta a punto; no lo tiene la que solo pasó por Contrato firmado y volvió sola a Disponible, porque ese regreso deshace un contrato que no se entregó (D-164). La nota que devuelve una unidad así la deja «Devuelta al proveedor», sin anular, como con una cesión abierta (D-191), y la unidad sale de la flota por el camino «Devolución al proveedor» (D-265). Sin esta regla, una unidad en Activo con su cliente se anularía en cuanto su valor llegara a cero, y una unidad anulada no admite ninguna escritura (D-182) (§9.6; FLT-R48) |
| D-251 | Los códigos del contrato firmado dicen lo que es: el estado es `CONTRATO_FIRMADO` y el motivo de su camino, `FIRMA_CONTRATO`. En el leasing la venta es «Venta directa» (`VENTA_DIRECTA`, D-239), y un código que dijera venta haría que un reporte que lo filtrara para contar ventas contara contratos. El camino pide `stock.vender`, que se lee «Firmar contrato» (§8.2, §8.3) |
| D-252 | «Marca» y «Marca comercial» no se confunden. «Marca», sola, es siempre la de fábrica, la de los catálogos de flota y de equipamiento (Chevrolet, TVS; §7.2), como la columna MARCA de la plantilla de stock del cliente. Lizzo y Lima Bikes son «Marca comercial» (§6.3), también en los avisos y los rechazos que hablan del alcance de un permiso o de un rol limitado a una marca comercial (D-102), y en las opciones «Todas las marcas comerciales» de sus filtros. La plantilla de orden de compra la rotula «Línea de negocio»: en su lista, su formulario, sus avisos y su bitácora. Quedan dos rótulos cortos dentro de pantallas que ya son de la marca comercial: la pestaña «Marcas» de la ficha de la empresa y «Código de marca» en su diálogo |
| D-254 | El inventario de equipamiento, del contexto `equipment` (D-278). `equipment_models` es el modelo comercial de cada tipo de equipamiento, un catálogo general (§7.5); `equipment_types.requires_telematics` dice si el equipo lleva IMEI y SIM, y la semilla lo marca en el GPS; `fleet_equipments` es cada equipo físico de una empresa, con su ubicación, su proveedor, su tipo, su modelo, sus identificadores y su estado (§11.4). `stock.crear_equipamiento`, `stock.editar_equipamiento`, `stock.cambiar_estado_equipamiento` y `stock.ingresar_equipamiento` los tienen el superadministrador, el administrador de empresa y Operaciones; leer es `stock.ver` (§5.6). Un equipo también nace en su factura de compra, «Por ingresar» y sin ubicación (D-283), ingresa con `stock.ingresar_equipamiento`, puede volver al proveedor y quedar anulado, y cada cambio de su estado queda en su historia. Sigue las reglas generales: un equipo no se borra (§2.5); sus rechazos propios responden `422` (regla 3.3); su proveedor es de su misma empresa; se leen los de las empresas donde actúa `stock.ver`, no todo lo que deja pasar Row Level Security (D-99); registrar un equipo no fija el código de su tipo, que lo fija la primera instalación (D-282); y editar un tipo sin `requiresTelematics` lo conserva. Cómo se une con la instalación en una unidad, y que los identificadores sigan únicos en todo el sistema, lo decide D-263 |
| D-255 | Activar la cuenta con un código de un solo uso. Dar acceso (`POST /api/v1/access-grants`) a un correo sin cuenta no le muestra una contraseña al administrador: la cuenta nace pendiente de activación, con el BCrypt de un secreto al azar que nadie conserva y `must_change_password` encendido, y a su correo llega, por `notifications` (D-242), un código de seis dígitos —tipo `iam.account-activation`, plantilla `account-activation`, el código como parámetro sensible—. La respuesta lleva `activationSentTo`, el correo completo (D-258); vincular una cuenta que ya existe no cambia y no envía nada. La persona abre «Activar cuenta» (`/iam/activate-account`, también desde «Activar mi cuenta» de Inicio de sesión; el botón del correo, `APP_PUBLIC_URL/iam/activate-account#<correo>`, solo llena el correo, que la pantalla quita de la dirección, y se sirve con `Referrer-Policy: no-referrer`), escribe su correo, el código, el número de su documento de identidad y su contraseña, y `POST /api/v1/authentication/account-activations` con `{email, code, documentNumber, newPassword}` responde `204` (D-258). Todo rechazo del código es un solo error, `422 ACCOUNT_ACTIVATION_CODE_INVALID`: equivocado, vencido, agotado, con un documento que no es el del colaborador, de un correo sin cuenta, de una cuenta que no espera su activación, de `SYSTEM` o de una cuenta bloqueada; con el freno en espera, `429 SIGN_IN_THROTTLED`; sin lugar para cifrar la contraseña, `503 SIGN_IN_BUSY`; y la contraseña sigue D-145 o responde `400 VALIDATION_ERROR`. La contraseña se revisa antes que el código, y el formato del código antes del freno. No inicia sesión: Inicio de sesión dice que la cuenta está activa, y la persona entra con su contraseña. Un código nuevo se pide en `POST /api/v1/authentication/account-activation-requests` con `{email}`, que responde siempre `202`, con una espera de 5 minutos por cuenta; el administrador lo reenvía y corrige el correo de una cuenta pendiente (D-258). El código: seis dígitos de `SecureRandom`; la base guarda solo su HMAC-SHA256 con `IAM_SIGN_IN_KEY`, ligado a su cuenta, porque un SHA-256 sin clave de seis dígitos se revierte probando el millón; uno vivo por cuenta, que uno nuevo reemplaza; vale 24 horas si lo envía un administrador y 30 minutos si lo pide la persona (D-258); con 5 equivocados deja de servir, y cada fallo se confirma; se compara bajo el candado de la cuenta y de su código, la contraseña se cifra fuera de toda transacción y una segunda transacción vuelve a leerlos bajo su candado antes de activar; activar lo borra y cierra las sesiones de la cuenta; un proceso programado (`iam.account-activation-code-purge`, en una sola instancia) borra los vencidos cada hora; y rotar `IAM_SIGN_IN_KEY` invalida los que esperan. El freno: un `kind` de `sign_in_throttles`, `activacion`, por cuenta y por cuenta y navegador de confianza, que comparten los pedidos y los intentos. `users.activated_at` (`TIMESTAMPTZ`; vacío = pendiente de activación; no anterior a `created_at`) dice desde cuándo la cuenta está activa; el primer superadministrador y el registro público, apagado por omisión, crean la cuenta activa. `GET /users` devuelve `activatedAt`, y Usuarios muestra «Pendiente de activar». Los códigos viven en una tabla de control de `iam`, `account_activation_codes` (§5.4), sin `public_id`, sin `company_id` ni Row Level Security, como `password_reset_tokens`; guarda en `requested_by` al administrador que dio el acceso, vacío cuando la persona pidió el código, y la cuenta de la aplicación tiene `DELETE` sobre ella, con su línea en `scripts/database/hand-over-database.sql`: es una de las excepciones con nombre al `DELETE` (regla 4.2 de la arquitectura). Recuperar la contraseña sigue solo con el enlace (D-243), y el restablecimiento del administrador también: el código y el enlace prueban lo mismo, el acceso al buzón. Un enlace no activa una cuenta (D-258) (§5.2, §5.3, §5.4, §5.12) |
| D-256 | SendGrid se usa por su API HTTP v3 documentada, sin el SDK (D-242). El cuerpo de `/v3/mail/send` lo arma `SendGridMailBuilder` con registros tipados cuyas llaves son las documentadas —una `personalization` por destinatario, el texto antes del HTML, el seguimiento de clics y de aperturas apagado y `custom_args.notification_id`—; los registros no salen del paquete del proveedor, `attachments` se omite cuando no hay imágenes y `reply_to` va sin nombre. Las imágenes en línea pasan por el canal de correo (`EmailInlineImage`), y todo correo lleva el logo de la marca dentro del mensaje (`cid:millennium-logo`, `templates/email/assets/millennium-logo.png`), nunca una imagen de la red. `NOTIFICATIONS_EMAIL_REPLY_TO` es opcional: vacía, el correo no lleva dirección de respuesta; `EmailProviderCheck` no deja arrancar la aplicación con un valor sin arroba. Los proveedores que envían nunca escriben los cuerpos en el registro del servidor; `capturing` escribe el texto sin sus valores sensibles y, de cada imagen, solo su nombre. El SDK (`sendgrid-java`) no se usa: trae Apache HttpClient 4.5, Jackson 2 y BouncyCastle junto a Jackson 3, no distingue las respuestas que se pueden reintentar de las finales y no agrega nada para un solo endpoint transaccional. El correo del enlace para restablecer la contraseña y el del código de activación comparten el diseño (§2.7) |
| D-257 | Un tercer proveedor de correo, `smtp`, hace que pasar entre SendGrid y Google Workspace sea solo `NOTIFICATIONS_EMAIL_PROVIDER`. `SmtpEmailSender` envía por un relay SMTP con un `JavaMailSenderImpl` propio, armado con `SmtpSettings` desde `SMTP_HOST`, `SMTP_PORT` (587 por omisión), `SMTP_USERNAME`, `SMTP_PASSWORD` y `SMTP_SECURITY` (`SmtpSecurity`: `starttls`, obligatorio, o `ssl`; sin texto plano), y nunca con la configuración automática de correo de Spring (`spring.mail.*` queda sin valor), así Spring Boot no crea otro remitente ni un indicador de salud del correo. El certificado del servidor tiene que nombrar su host. Manda el mismo mensaje que SendGrid: el texto y el HTML como alternativas, el logo en línea (`cid:millennium-logo`), la dirección de respuesta opcional como `Reply-To`, la cabecera `X-MM-Notification-Id` con el identificador público de la notificación y nada de seguimiento. Lo que responde el servidor se vuelve un recibo: aceptado, con su `Message-ID`; las credenciales rechazadas (`SMTP_AUTH`) y una respuesta 5xx (`SMTP_<código>`) fallan sin reintento; una respuesta 4xx (`SMTP_<código>`) y un servidor que no se alcanza (`NETWORK_ERROR`), también un certificado que no nombra el host, se reintentan, como otra falla del envío (`SMTP_ERROR`); un mensaje que no se puede armar falla sin reintento (`SMTP_MESSAGE_ERROR`). El arranque revisa solo las variables del proveedor elegido, así SendGrid y SMTP pueden quedar configurados a la vez. Usa `spring-boot-starter-mail` y `angus-mail`, y en las pruebas `greenmail-junit5`. Con Google Workspace, el relay pide autenticación SMTP —no por IP: App Platform no tiene una IP de salida fija— y TLS, y envía solo desde direcciones de sus dominios. Cambiar de proveedor es volver a desplegar con otro valor de la variable: los correos pendientes salen por el proveedor nuevo, y los que ya fallaron no se recuperan, porque sus valores sensibles se borraron; la persona pide otro código o enlace. No hay paso automático de un proveedor a otro, que arriesgaría envíos dobles (§2.7) |
| D-258 | Las mitigaciones de la activación de una cuenta (D-255). **M1:** activar pide además el número del documento de identidad del colaborador vinculado a la cuenta —`{email, code, documentNumber, newPassword}`—, que se compara, solo con el código correcto, con el de los colaboradores vinculados a ella, los dos lados normalizados con `TextIdentifier.normalize`, leídos por la fachada de `organization` con el alcance `SYSTEM`, porque la activación no tiene sesión; un documento equivocado cuenta como un intento fallido y responde el mismo `422 ACCOUNT_ACTIVATION_CODE_INVALID`, y uno vacío o de más de 20 caracteres, `400 VALIDATION_ERROR`: un correo mal escrito que llega a un extraño no alcanza para tomar la cuenta. **M2:** dar acceso responde la dirección completa en `activationSentTo`, para que quien la escribió vea un error de tipeo; el restablecimiento de la contraseña por el administrador responde la dirección enmascarada. **M3:** `PUT /api/v1/users/{id}/email` con `{email}` corrige el correo de una cuenta que espera su activación y responde `200 {sentTo}`: borra el código anterior y envía uno nuevo, de 24 horas, a la dirección corregida; el correo que ya salió hacia la equivocada no se cancela, pero su código no sirve. Una cuenta activa conserva su correo (`422 USER_EMAIL_LOCKED`), y la dirección de otra cuenta responde `409 USER_EMAIL_CONFLICT`. No queda en la bitácora de cambios, porque `iam` no registra los cambios de las cuentas: queda en el registro de la aplicación, con los identificadores públicos. **M6:** `POST /api/v1/users/{id}/account-activation-codes` reenvía el código y responde `202 {sentTo}`; una cuenta activa responde `422 USER_ALREADY_ACTIVATED`. M3 y M6 piden `seguridad.dar_acceso` con alcance sistema y las guardas del manejo de cuentas, y revisan en este orden: el candado de la separación de funciones, quien opera, la cuenta bajo su candado (`404 USER_NOT_FOUND`), `SYSTEM` (`422 BUSINESS_RULE_VIOLATION`), las guardas (los cuatro `403`), el estado, el conflicto del correo (solo M3), si los correos llegan y la escritura. Usuarios y la ficha del colaborador, en Administración › Colaboradores, ofrecen reenviar el código de activación y corregir el correo a una cuenta pendiente y no le ofrecen restablecer la contraseña (D-259). **M4:** `NotificationService.deliversEmail()` dice si un correo llega: sí con `sendgrid` y `smtp`, y con `capturing` solo fuera del perfil `prod`. Dar acceso cuando crea una cuenta, el restablecimiento del administrador, M3 y M6 responden `503 EMAIL_DELIVERY_UNAVAILABLE` y no cambian nada cuando no llega; vincular una cuenta que existe y las rutas públicas, que responden `202`, no lo revisan. **M7:** dos vigencias del código, `IAM_ACCOUNT_ACTIVATION_ADMINISTRATOR_VALIDITY` (24 horas: dar acceso, M3 y M6) e `IAM_ACCOUNT_ACTIVATION_SELF_SERVICE_VALIDITY` (30 minutos: el pedido de la persona y «¿Olvidó su contraseña?»). **M8:** `scripts/database/create-verification-superadmin.sql` deja su cuenta activa. **M9:** `NOTIFICATIONS_DISPATCH_MAX_ATTEMPTS` vale 10 por omisión, unas 4 horas de reintentos. **M10:** el contador de Micrometer `notifications.delivery.attempts` (`channel`, `provider`, `outcome`, `error_code`) y `NotificationFailureWatchTask` (`SingleInstanceRun` `notifications.failure-watch`, cada `NOTIFICATIONS_ALERT_CHECK_INTERVAL`, 15 minutos por omisión), que escribe una línea `ERROR` cuando los intentos fallidos de la última hora llegan a `NOTIFICATIONS_ALERT_FAILURES_PER_HOUR` (3), nunca una dirección ni un valor; a propósito fuera de `/actuator/health`, porque App Platform reinicia la aplicación cuando ese chequeo falla. **Solo la activación activa una cuenta**, con el código y el documento: «¿Olvidó su contraseña?» en una cuenta pendiente le envía un código de activación, de 30 minutos y con la espera entre códigos, y nunca un enlace; un enlace nunca toca una cuenta pendiente (`422 PASSWORD_RESET_LINK_INVALID`); el restablecimiento del administrador en una cuenta pendiente responde `422 USER_PENDING_ACTIVATION`; y cambiar la contraseña no activa. La pantalla de «¿Olvidó su contraseña?» dice «Si el correo tiene una cuenta, le enviamos un enlace para restablecer su contraseña o, si todavía no la activó, un código para activarla.», con un enlace a «Activar mi cuenta», y que el enlace o el código vence en 30 minutos. El frontend lee como activa una cuenta cuya respuesta no trae `activatedAt` —solo `null` es pendiente—, porque el backend y el frontend se despliegan con minutos de diferencia (§2.7, §5.4, §5.12) |
| D-259 | **`users` no guarda un secreto de segundo factor:** un segundo factor pide más que una columna suelta de texto plano —el secreto guardado cifrado, códigos para recuperar la cuenta, su propio paso en el inicio de sesión—, y el sistema no lo tiene (§5.4). **Las líneas de una nota de crédito solo se insertan:** la cuenta de la aplicación no tiene `UPDATE` sobre `credit_note_items`, que `scripts/database/hand-over-database.sql` también le revoca, y la tabla no tiene política para actualizar. Son las tres barreras de toda tabla de solo inserción: la cuenta de la aplicación no tiene el privilegio (`42501`); la dueña de las tablas está sujeta a la Row Level Security forzada de la tabla, sin política para actualizar una línea; y quien se salta Row Level Security llega al disparador `keep_credit_note_items`, que rechaza toda edición. La tabla tiene sus políticas para leer y para insertar y los dos disparadores de las versiones de los datos (§9.5). **Los campos de las respuestas que el frontend no lee se quedan:** la API sigue al diccionario y sirve también a las exportaciones y a otros clientes, así que un campo no sale del contrato porque una pantalla no lo lea. **Administración › Colaboradores ofrece a una cuenta que espera su activación lo mismo que Usuarios:** en `allowedActions` del colaborador, `resetPassword` cede su lugar a `resendActivationCode` y `correctAccountEmail`, con `seguridad.dar_acceso` de alcance sistema y las mismas condiciones sobre la cuenta que las demás acciones de cuenta (D-122, D-258); las acciones sobre la cuenta las decide `iam`, que se las da a `organization` por el puerto `EmployeeAccountActions` (§5.3, §5.4, D-301) |
| D-260 | **Dos reglas distintas sobre lo que la unidad tiene instalado.** *Lo que se ofrece está completo:* una unidad Disponible tiene todo lo que exige la habilitación (§11.9); es la puerta de D-164. *Una unidad con un cliente no se queda sin sus equipos de seguridad:* fuera de la custodia de la empresa, el GPS es lo que permite vigilarla, cortarle el motor y recuperarla si la roban. **Dónde aplica cada equipo y qué se exige lo dice `fleet`, como dato:** un requisito por tipo de equipo (`vehicle_equipment_requirements`), como `vehicle_document_types`, con los tipos de vehículo a los que aplica (`vehicle_equipment_requirement_vehicle_types`) y, en cada uno, dos marcas: `blocks_availability`, si sin él la unidad no pasa a Disponible (la fila 3 de §11.9), y `secures_unit`, si es un equipo de seguridad. Un equipo aplica a una unidad si su tipo está activo y su requisito tiene una fila activa para el tipo de vehículo de su modelo; sin ella no aplica, y un tipo nuevo no aplica a ninguno hasta que se configura. El tipo de vehículo que sale de un requisito se desactiva, no se borra, y se reactiva al volver a ponerlo; uno inactivo no empieza a recibir un equipo, y el que ya lo recibe lo conserva. La semilla pone el GPS en los tres tipos de vehículo con las dos marcas y la pantalla en los autos solo con la primera, y lo cambia quien tiene `catalogos.editar_tipos_documento`, que la semilla da solo al superadministrador. La pantalla de fábrica la dice el catálogo de vehículos, y cuál tipo es la pantalla (`PANTALLA`, D-74), el de equipos: dicen si el modelo ya trae el equipo, no si se exige; lo que el modelo trae de fábrica no se exige ni se pide como equipo de seguridad. Todo se cruza en un solo lugar de `fleet` (`ModelRequirements`), que consultan la puerta, la instalación y el estado de habilitación. Configurar un equipo no mueve las unidades que ya están en Disponible: la puerta se aplica al entrar (FLT-R91). **En Disponible, perder un requisito se registra siempre.** Retirar sin reemplazo un equipo que la unidad exige, vaciar las placas físicas o vaciar el ingreso se guarda y, en la misma operación, la unidad pasa a En habilitación por «Pierde un requisito» (`PIERDE_REQUISITO`), con una fila del historial firmada por quien retira y que nombra el requisito perdido. Es consecuencia del retiro, así que la autoriza el permiso del retiro y no el del camino; el código del motivo es reservado y su camino no se cierra, porque la regla lo usa; si ese camino no está abierto o En habilitación está retirado, la escritura que quitaría el requisito no guarda nada (`422 VEHICLE_REQUIREMENT_LOSS_PATH_MISSING`). La unidad no vuelve sola: la devuelve una persona por «Habilitación completa», a través de la puerta, cuando decide ofrecerla otra vez. **En Contrato firmado la puerta se sostiene** (`422 VEHICLE_ENABLEMENT_HELD_BY_STATUS`): la unidad ya está comprometida con un cliente, y el regreso automático a Disponible no lee la puerta, así que un retiro sin reemplazo devolvería a Disponible una unidad incompleta. Sin repuesto, la unidad espera el regreso automático y, ya en Disponible, el retiro la lleva a En habilitación. **Un estado con `requires_security_equipment`**, una marca de `vehicle_statuses` que la semilla pone en Contrato firmado y en Activo, no deja a la unidad sin un equipo de seguridad que le aplica: se reemplaza en el mismo acto, y retirarlo sin reemplazo se rechaza (`422 VEHICLE_SECURITY_EQUIPMENT_HELD_BY_STATUS`). Para retirarlo sin repuesto, la unidad sale antes de Activo —a Mecánica por «Falla» o «Alerta de sistema», a Siniestro o a Custodia— y ahí se registra; así se registra también un GPS robado o desconectado en la calle. Entrar a mano a un estado marcado exige instalados sus equipos de seguridad, y si falta uno se rechaza nombrándolo (`422 VEHICLE_SECURITY_EQUIPMENT_MISSING`): lo piden, entre otros, «Mantenimiento finalizado», «Reparación finalizada» y «Cliente regulariza», que devuelven la unidad a Activo. Ningún camino lleva sola una unidad a un estado marcado, y Disponible no lleva la marca, porque el regreso automático desde Contrato firmado no es excepción de los equipos de seguridad. En En habilitación, Mecánica, Siniestro, Custodia y Puesta a punto el retiro sin reemplazo se permite: la vuelta la cuidan esta regla, la puerta y la revisión física (D-217). **En un estado con `blocks_equipment_changes`**, otra marca de `vehicle_statuses` que la semilla pone en Robado y que fija el sistema —el catálogo no la cambia (D-293)—, no se instala, reemplaza ni retira ningún equipo (`422 VEHICLE_EQUIPMENT_CHANGES_BLOCKED_BY_STATUS`), porque nadie de la empresa tiene la unidad; corregir el costo o completar el serial no son actos físicos y se permiten, y la baja definitiva de la unidad, de Robado a Inactivo, retira sola sus equipos del inventario, por robo (D-289). Al recuperarla, la revisión física registra cómo llegó (D-217). Custodia no lleva la marca, aunque la unidad esté incautada o en un depósito: el sistema no registra cuándo la libera la autoridad —un camino no vuelve a su mismo estado (`status_change_reasons_moves_ck`)—, y la marca le impediría recibir su GPS antes de volver a Activo. Las escrituras leen el estado después del candado de la unidad (FLT-R84) (§7.5, §8.2, §8.3, §11.4, §11.9; FLT-R148 a FLT-R151, FLT-R163, FLT-R164) |
| D-261 | **El documento y el teléfono de un colaborador se guardan cifrados.** Son datos personales según la Ley 29733 (D-93); las cuentas bancarias de la empresa, que son de una persona jurídica, no entran en esta regla (§6.2.1). La aplicación los cifra con AES-256-GCM antes de escribirlos (`employees.document_number_ciphertext` y `phone_ciphertext`), con una clave que la base nunca ve (`ORGANIZATION_PERSONAL_DATA_KEY`), así que una copia de la base, un respaldo o una cuenta que solo lee las tablas obtiene bytes que no dicen nada; no se usa `pgcrypto`, que llevaría la clave al servidor de la base. El número lleva además un HMAC-SHA256 de su forma normalizada (`document_number_digest`, D-86), con otra clave derivada del mismo secreto: es lo que compara la base para la unicidad por empresa y tipo, y para la búsqueda. Por eso la búsqueda de Colaboradores encuentra el documento solo por su número completo, y la lista no se ordena por documento; la normalización y que el número no esté vacío las cuida el agregado, porque la base no lee el número. Las columnas en claro `document_number` y `phone` siguen en la tabla, siempre vacías (`employees_personal_data_in_clear_text_empty_ck`). Perder o cambiar la clave deja ilegibles esos datos: no se rota reemplazándola, y se guarda donde se pueda restaurar. Quedan en claro las copias del teléfono fuera de `employees` —el de «Atención» de las plantillas de orden de compra (D-134), sus valores en la bitácora (D-105) y el PDF enviado al proveedor, que es una copia fiel— y los documentos de la huella de titulares de `employee_account_link_events` (D-82). La foto no se cifra: el sistema guarda solo su ubicación (§5.3) |
| D-262 | **La bitácora y el registro de las cargas son módulos de la plataforma, no de `shared`:** la bitácora (`change_logs`, §13) es el módulo `audit`, que la escribe y la sirve, y el registro de las cargas (`import_batches`, §11.8), con el lector y el escritor de libros, es el módulo `imports`. Cada uno tiene su tabla, su ruta y su permiso, así que no son núcleo compartido, como no lo son `documents` (D-125) ni `notifications` (D-143). `audit` no depende de nadie y se usa por `audit::acl`, que lleva el servicio con que un contexto anota sus cambios, la lectura de la historia de sus propias filas y los puertos que implementan los dueños de los datos: el nombre de una cuenta (`iam`), la empresa y el área de una fila (`organization`) y los campos confidenciales (`fleet` y `procurement`). `imports` depende de `audit::acl` y de `documents::acl`, e implementa `ImportBatchFileStore` sobre `KeptFileStore`. Las reglas SHR-R01 a SHR-R13 de §11.8 son de `imports` y conservan su prefijo |
| D-263 | **El inventario de equipamiento está unido a la instalación.** *La fuente de verdad es la instalación de `fleet`:* qué equipo está en qué unidad, y desde cuándo, lo dice el período abierto de `vehicle_equipments`, que nombra su equipo en `equipment_id`, con la llave `(equipment_id, company_id, equipment_type_id)` a `fleet_equipments`; queda vacío en lo de fábrica y en un GPS que todavía no tiene su equipo, que se enlaza por su serial (D-286). `fleet_equipments.status = INSTALLED` es el estado actual del equipo, escrito en la misma transacción que la instalación; en qué unidad está lo dice solo la instalación (D-302). *Solo `fleet` instala, reemplaza y retira*, con `habilitacion.gestionar_equipos` sobre la unidad, y en la misma transacción le pide a `equipment`, por su fachada, que bloquee el equipo, lo pase a Instalado o lo libere (`lockDevicesForInstallation`, `installDevice`, `releaseDevice`), con los candados en este orden: la unidad, la instalación y después los equipos. Nadie escribe en las tablas de otro contexto, y las reglas del retiro son de `fleet` (D-260). Un equipo está en una sola unidad, está Instalado si y solo si tiene una instalación abierta, es de la empresa de la unidad y del tipo de la instalación, y el serial de la instalación es el suyo; uno telemático se instala solo con su ICCID. El inventario no saca un equipo de Instalado: el cambio de estado a mano responde `422 EQUIPMENT_INSTALLED` y la ficha no lo ofrece; sus datos técnicos se corrigen con los límites de D-292. *El motivo del retiro decide adónde vuelve el equipo:* «Falla» lo lleva a Mantenimiento, «Robo» a Baja, y «Reemplazo» y «Sin falla» a Disponible, en la ubicación de la unidad o, si no tiene, en la que nombra el retiro; uno que volvería a Disponible sin los identificadores que exige su tipo queda Por completar, con el motivo en su historia. «Sin falla» (`sin_falla`) es el motivo de todo retiro de un equipo sano: el traspaso, la devolución al proveedor, la anulación, el paso a Inactivo o el reuso en otra unidad. *Un tipo del inventario* —telemático y que el modelo de la unidad no trae de fábrica: hoy, el GPS— se instala y se reemplaza solo con su equipo: sin equipo responde `422 VEHICLEEQUIPMENT_DEVICE_REQUIRED`, y un serial escrito junto al equipo, `400 VALIDATION_ERROR`. Lo de fábrica y los demás tipos se instalan con su serial escrito o con un equipo, y la habilitación dice de cada equipo si es del inventario (`requiresDevice`). **El serial, el IMEI y el ICCID son únicos en todo el sistema**: un identificador que tiene un equipo de otra empresa se rechaza con `409`, aunque la cuenta no vea ese equipo (§11.4) |
| D-264 | **Una unidad con equipos del inventario instalados no se anula ni pasa a Inactivo:** se rechaza con `422 VEHICLE_DEVICES_INSTALLED`, que nombra los equipos en `context.devices` —su instalación, su tipo y su serial—, y cada uno se retira antes, con el destino que da su motivo (D-263), «Sin falla» si está sano. Así ningún equipo queda Instalado en una unidad que salió de la flota o que no debió existir; y como lo ya instalado se enlaza a su equipo (D-286), la regla alcanza a todo GPS con su serial. Lo de fábrica nunca la frena: sale con la unidad. La retienen la anulación explícita, que la revisa al final, después de la cesión abierta; todo camino a Inactivo que no sale de Robado, revisado después de la devolución al proveedor y antes del traspaso —también «Devolución al proveedor» (D-265), «Baja definitiva» desde Pérdida total y «Traspaso inscrito»—; y la nota de crédito que devuelve la unidad, que la deja «Devuelta al proveedor», sin anular. La ficha muestra deshabilitados esos caminos mientras haya equipos (`allowedActions.devicesHeldReasonIds`) y no ofrece anularla. **Al traspasar la unidad al cliente, el GPS se retira antes de cerrar el traspaso y vuelve al inventario, disponible para otra unidad;** el cliente pasa por el taller. Desde Robado, donde el GPS no se retira (D-260), la baja definitiva no la retiene: retira sola sus equipos, por robo (D-289); la anulación de una unidad Robada sí la retiene (§8.3, §9.6, §11.4) |
| D-265 | **Una unidad que tuvo contrato y que una nota de crédito devolvió al proveedor sale de la flota por su propio camino, «Devolución al proveedor» (`DEVOLUCION_PROVEEDOR`), de Puesta a punto a Inactivo,** y conserva su historial. No se anula, porque tuvo un contrato (D-250): es la unidad que se entregó a un cliente, volvió a Puesta a punto y el proveedor se llevó con una nota de «anulación de unidad», que la deja «Devuelta al proveedor» (D-191). Lo recorre quien tiene `stock.recuperar`, como todo camino de salida de la flota (D-221). Llega a Inactivo, así que no lleva tolerancia (D-240). **Solo lo recorre una unidad «Devuelta al proveedor»**, la que una nota de crédito vigente devolvió: a otra no se le ofrece, y el cambio responde `422 VEHICLE_SUPPLIER_RETURN_REQUIRED`; la regla lee el código del camino, que el sistema reserva y no se declara en otro (§8.3) |
| D-267 | **Una lectura de kilometraje escrita de más se anula,** con `POST /api/v1/mileage-readings/{id}/annulment`, un motivo obligatorio, su propio permiso y su fila en la bitácora, como las demás correcciones delicadas (§13.1). La lectura anulada no se borra ni se edita: sale de la serie y del kilometraje actual de la unidad, como sale de las cuentas una factura anulada (D-161). Es la forma correcta porque una lectura no se edita, la correcta, al ser menor, solo entraría como una sustitución de odómetro que no ocurrió, y un solo valor equivocado frenaría cada lectura siguiente con `MILEAGE_BELOW_PREVIOUS`. El permiso, `stock.anular_lectura_kilometraje`, es del superadministrador y del administrador de empresa, como las demás correcciones de una unidad, y la anulación se rechaza cuando, sin la lectura, la siguiente quedaría por debajo de la anterior (`422 MILEAGE_ANNULMENT_BREAKS_SERIES`), lo que solo puede pasar con una sustitución (§8.5) |
| D-270 | **El motivo de la salida de un colaborador no se guarda.** La salida, en este sistema, corta el acceso y conserva la historia (D-241), y el motivo no cambia nada de lo que el sistema hace; su registro oficial es el «motivo de baja» del T-Registro de SUNAT, y guardarlo sería tener un dato sensible sin uso |
| D-271 | **Lo que sigue en claro de los datos personales cifrados** (D-261). No se cifran el teléfono de «Atención» de las plantillas de orden de compra ni sus valores en la bitácora, que solo muestra a quien ve los datos personales, ni los documentos de los titulares que guarda `employee_account_link_events` (`holders`). Quien no ve los datos personales (D-105) encuentra igual a un colaborador por su número de documento completo, que se compara por su huella, aunque la respuesta no se lo muestre. La clave (`ORGANIZATION_PERSONAL_DATA_KEY`) no se rota reemplazándola: cambiarla o perderla deja ilegible todo lo cifrado con ella, así que se guarda donde se pueda restaurar (§5.3) |
| D-272 | **Los correos salen de un solo remitente** (D-242): todos los envía la dirección de `NOTIFICATIONS_EMAIL_FROM`, con una sola dirección de respuesta, opcional (`NOTIFICATIONS_EMAIL_REPLY_TO`; sin ella, las respuestas van al remitente), y con el logo de Millennium incrustado (§2.7) |
| D-274 | **Los tipos de archivo de las plantillas de orden de compra los crea solo una migración:** un tipo nuevo cambia cómo se arma el PDF de la orden, así que `purchase_order_template_document_types` no tiene ruta de alta ni pantalla (§9.2) |
| D-278 | **El inventario y el catálogo de equipos, con sus marcas, forman el contexto `equipment`.** `fleet_equipments` (§11.4), `equipment_types`, `equipment_brands` y `equipment_models` (§7.5) son de `equipment`, que los escribe y los sirve, con la historia de estados de cada equipo y los pedidos al fabricante; la instalación en una unidad (`vehicle_equipments`) y dónde aplica cada equipo y lo que exige la habilitación (`vehicle_equipment_requirements` y `vehicle_equipment_requirement_vehicle_types`, D-260) son de `fleet`, porque la puerta de Disponible las lee en la misma transacción que el estado de la unidad. `equipment` depende de `organization` —la empresa y la ubicación de un equipo—, de `documents` y de `iam` —quién cambió el estado de un equipo y la cuenta `SYSTEM`—, y declara sus puertos: `EquipmentSuppliers` y `EquipmentPurchaseAreas`, que implementa `procurement`, y `EquipmentUnits` y `EquipmentTypeUsage` (D-282), que implementa `fleet`, así que no depende de ninguno de los dos. `fleet` lee por la fachada de `equipment` los tipos de equipo, con cuál es la pantalla, la versión de los tipos y los equipos que instala, retira o enlaza (D-263, D-264, D-286), y por la de `vehiclecatalog` el tipo de vehículo, el gas y la pantalla de fábrica de cada modelo; lo que aplica y se exige a un modelo se decide una sola vez, en `fleet`, y `vehiclecatalog` no sabe de equipos. El inventario lee sus tipos, sus marcas y sus modelos por sus propios repositorios. En el navegador, el inventario es `/equipment/inventory`, el ingreso de equipos `/equipment/arrivals` y los tipos `/equipment/types`; `/fleet/equipments` y `/vehicle-catalog/equipment-types` llevan a ellas |
| D-279 | **Los fondos, las cesiones y la carga de la lista de garantía mobiliaria forman el contexto `financing`,** dueño de `funds` y `vehicle_fund_assignments` (§12), que los escribe y los sirve; la carga del impuesto vehicular es de `fleet`, dueño de `vehicle_tax_declarations`, y las dos registran su lote en `imports` (D-262). `financing` es cliente de `fleet` por las unidades: las lee y las bloquea por su fachada, con el candado de toda escritura de la unidad y solo si la sesión las ve (D-102), y normaliza la placa de una lista con la regla de la placa de una unidad. `fleet` pregunta por su puerto `UnitFundAssignments`, que implementa `financing`, si una unidad tiene una cesión abierta, que le impide anularse (D-182), y si la sesión puede cederla ahora, para `allowedActions.registerFundAssignment` de la unidad; así `fleet` no depende de `financing`. `financing` depende además de `organization` —la empresa de un fondo y su zona—, de `iam` —quién registró una cesión—, de `audit`, de `imports` y de `documents`, y no tiene fachada: `reporting` lee la vista `report_unit_guarantees`, que `financing` publica (D-304). En el navegador, Fondos es `/financing/funds`, y `/fleet/funds` lleva a ella con su consulta |
| D-280 | **El costo de compra de una unidad lo sirve y lo publica `procurement`, su dueño.** `GET /vehicles/{id}/purchase-cost` lo sirve `procurement`, con `stock.ver_costos`, y niega en este orden: sin `stock.ver_costos` en ninguna empresa, el `403` de la ruta; la unidad, que `procurement` lee de `fleet::acl` (`fetchSeenUnit`), `404 VEHICLE_NOT_FOUND` si la sesión no la ve con `stock.ver`; `stock.ver_costos` en su empresa y su marca, `403 ACCESS_DENIED`; y, con una línea vigente, `stock.ver_costos` en su empresa, su marca y el área de su factura en una misma asignación, `403 ACCESS_DENIED` (D-288). Quién ve una unidad y quién lee sus costos en su empresa y su marca lo dice `fleet`. `procurement` publica además el costo de las unidades por lote en su fachada, `procurement::acl` (`ProcurementContextFacade.fetchUnitPurchaseCosts`), que `reporting` lee para el stock y la diferencia por inicial (D-232). El puerto `UnitPurchases`, que declara `fleet` e implementa `procurement`, responde solo lo que `fleet` necesita para sus reglas —si la unidad tiene línea vigente, si su valor es cero, si una nota la devolvió y su pago sin montos, para la brecha de días (D-199, D-212)—: `fleet` no nombra costos, notas ni montos de pagos, ni depende de `procurement::acl`, que cerraría un ciclo |
| D-281 | **La salida y el regreso del colaborador los registra `organization`, su dueño, y lo que le hacen a la cuenta lo aplica `iam` por un puerto de `organization`.** `organization` sirve `POST /employees/{id}/termination` y `/reactivation`, con `seguridad.registrar_salidas_y_regresos`, y niega en este orden: el colaborador, bloqueado bajo el alcance de quien opera (`404`); el permiso donde está el colaborador (`403 ACCESS_DENIED`, D-122); nunca el propio (`403 OWN_ACCOUNT_FORBIDDEN`, D-70); quien opera, con un colaborador activo leído bajo su alcance (`403 ACTOR_EMPLOYEE_REQUIRED`, D-89); y, si la salida cierra la cuenta, el último superadministrador antes que las fechas (`422 LAST_ACTIVE_SUPERADMIN`, D-65). Si la cuenta trabaja en otra empresa lo lee `organization` con alcance `SYSTEM`, y solo salen identificadores. Lo que el hecho le hace a la cuenta —bloquearla después del colaborador, la guardia del último superadministrador, retirar sus roles y cerrarla, o cerrar su `baja` al regresar (D-60, D-69)— lo pide `organization`, en la misma transacción, por `EmployeeAccountConsequences`, un puerto que declara y que implementa `iam` con un solo bean, obligatorio: sin él la aplicación no arranca, y ninguna salida se registra sin cerrar el acceso. No hay evento: la negativa del último superadministrador llega como `Result` antes de escribir. Si el cierre choca con un bloqueo simultáneo, `iam` responde `409 ACCESS_SUSPENSION_CONFLICT` y `organization`, dueña de la transacción, la marca para revertir: no queda la salida. La salida y el regreso entran solo por ese servicio de `organization`. Los candados van en este orden —el colaborador, la cuenta, el del último superadministrador y, en el regreso, la empresa y la sede en modo compartido—, y `organization` no depende de `iam` |
| D-282 | **Si un modelo tiene unidades y si un tipo de equipo se instaló, el catálogo se lo pregunta a `fleet` por un puerto que declara él.** El tipo de vehículo de un modelo se corrige mientras el modelo no tenga unidades, y el código de un tipo de equipo mientras ninguna instalación lo use (GPS y PANTALLA, que lee el programa, lo tienen fijo siempre); desde la primera unidad o la primera instalación quedan fijos, el mismo principio que D-48 y D-74. Cuenta toda unidad, de cualquier empresa y también anulada, y toda instalación, también cerrada: `vehicles.model_id` y `vehicle_equipments.equipment_type_id` no cambian y ninguna fila se borra. `vehiclecatalog` declara `VehicleModelUsage` (`modelIdsWithUnits`) y `equipment`, `EquipmentTypeUsage` (`typeIdsWithInstallations`), los dos en su `interfaces/acl` y por lote, porque los lee cada fila de una lista; los implementa `fleet` (`VehicleModelUsageAdapter` y `VehicleEquipmentTypeUsageAdapter`), cada uno con un solo bean, obligatorio: sin él la aplicación no arranca, y nunca se corrige un tipo o un código fijo porque nadie respondió. El catálogo pregunta con el alcance `SYSTEM`, porque `vehicles` y `vehicle_equipments` tienen Row Level Security y la respuesta cuenta todas las empresas, y solo salen identificadores. Preguntan solo las pantallas del catálogo, para `vehicleTypeLocked` y `codeLocked`: sus listas, una vez por página, la lectura de uno y la respuesta de sus comandos. Las fachadas, que otros contextos leen dentro de sus propias transacciones, no preguntan nunca, porque entrar al alcance `SYSTEM` en una transacción ajena escribiría y vaciaría lo que esa transacción leyó: la de `vehiclecatalog` responde el modelo con su marca y su tipo, y la de `equipment`, el tipo, sin preguntar. La corrección del tipo de vehículo de un modelo y la del código de un tipo de equipo toman la fila `FOR UPDATE` antes de preguntar —no `FOR NO KEY UPDATE`, que el alta no espera— y la vuelven a leer después: el alta de una unidad o de una instalación toma esa fila `FOR KEY SHARE` por su llave foránea, así que una confirmada antes es la que el puerto ve, y una que llega durante la corrección la espera. Preguntan solo cuando el tipo o el código cambian. `vehiclecatalog` y `equipment` no dependen de `fleet`, como `location` con `CurrencyUsage`. `vehicle_equipments_equipment_type_idx` indexa `vehicle_equipments` por `equipment_type_id`, para la pregunta por lote. Los rechazos son `422 VEHICLEMODEL_TYPE_LOCKED` y `422 EQUIPMENTTYPE_CODE_LOCKED` (§7.3, §7.5) |
| D-283 | **Un equipo nace en la factura de compra, como la unidad.** Una orden es de vehículos o de equipos (`purchase_orders.kind`), elegido al crearla, y su línea de equipo nombra un modelo del catálogo de equipamiento, la cantidad y el precio (`purchase_order_items.equipment_model_id`); lo pendiente de una orden de equipos se cuenta por modelo, sin año (D-162). Una factura es de vehículos o de equipos (`purchase_invoices.kind`, uno de sus datos fiscales), del tipo de su orden; la de equipos tiene una línea por equipo físico, hasta 500, y cada línea crea su equipo «Por ingresar» (`PENDING_ARRIVAL`), sin ubicación y con el proveedor de la factura. Un equipo de un modelo telemático nace con el IMEI de su línea (D-298); la ubicación y los demás identificadores se toman al ingresar, con `stock.ingresar_equipamiento`. El tipo de una línea no se guarda: lo dice lo que nombra. Los que no llegan siguen por ingresar, y la nota «anulación de equipo» los anula (estado Anulado), todos los de la nota o ninguno: uno instalado, de baja o anulado la detiene, y de uno reemplazado se anula el reemplazo (D-285). Anular la factura, o la nota «anulación de la factura», anula los que siguen por ingresar; «Anular y copiar» vuelve a tomar los equipos que llegaron, que la copia nombra, y los que no llegaron nacen otra vez, sin duplicar ninguno: un equipo tiene a lo sumo una línea vigente. La copia puede cambiar el modelo de una línea cuyo equipo ya llegó, dentro de su tipo, y el equipo pasa a él (D-296). La factura de equipos se paga como un todo, sin imputación por equipo, también en el canal de dealers, y toda escritura sobre ella —registrarla, cambiarla, anularla, una nota sobre sus líneas y un pago que la incluye— pide una asignación de todas las marcas. El costo de compra queda en el equipo —el monto de su línea menos sus notas— y nunca se suma a una unidad; la instalación lleva solo su mano de obra. Un equipo devuelto al proveedor puede volver reparado. Todo cambio de estado de un equipo queda en su historia (`equipment_status_history`, de solo inserción), con quién y por qué. Quien registra el ingreso lee, sin `compras.ver`, las facturas con equipos por ingresar (`GET /purchase-invoices/pending-arrivals`). Un equipo por ingresar dice cuántos días lleva esperando y si pasó del umbral del aviso de antigüedad (`EQUIPMENT_PENDING_ARRIVAL_WARNING_DAYS`, 30 por omisión). El costo de compra de un equipo lo sirve `procurement` en `GET /equipments/{id}/purchase-cost`, con `stock.ver_costos`, y el de un reemplazo es el del primer equipo de su cadena (D-285). Las acciones de cada equipo las decide el backend (`allowedActions`) (§7.5, §9.2 a §9.6, §10.3, §11.4) |
| D-284 | **Cumplir una orden con pendiente pide un motivo**, y la orden muestra «Cumplida con faltante: N». Lo que falta se cuenta bajo el candado de la orden; con faltante, el motivo, de hasta 200 caracteres, es obligatorio (`422 PURCHASEORDER_SHORTFALL_REASON_REQUIRED`) y se guarda en `purchase_orders.fulfilment_reason`. Solo se guarda el motivo: el faltante se calcula (`shortfall` de la orden), y crece si después se anula una factura. Vale para toda orden; en una orden solo de conceptos el pendiente no se calcula y el motivo es opcional. La pantalla lo pide en un diálogo, y la orden muestra su faltante y su motivo (§9.2, D-162) |
| D-285 | **Los equipos se ingresan escaneando su QR, modelo por modelo, y la SIM es un dato de su GPS.** «Ingreso de equipos» (`/equipment/arrivals`) lee, por factura y por modelo, con un lector o con la cámara, lo que pide el tipo de cada modelo: el IMEI —15 dígitos que pasan el dígito verificador—, el serial y el ICCID opcional de un telemático; el serial solo, de uno que lo exige. La lectura de un IMEI ingresa el equipo que la factura registró con ese IMEI, o el primero por ingresar del modelo sin IMEI propio; un IMEI distinto del que el equipo trae de su factura responde `422 EQUIPMENT_ARRIVAL_IMEI_MISMATCH`. Quién completa un GPS escaneado lo fija `EQUIPMENT_DEVICE_REGISTRY_PROVIDER`, y `GET /equipments/arrival-settings` se lo dice a la pantalla: con `manual`, el predeterminado, nadie consulta al fabricante, el escaneo (`POST /equipments/{id}/arrival-scan`) toma también el serial, y el ICCID si la SIM viene, y el equipo queda Disponible; con `teltonika`, el telemático queda «Por completar» con su IMEI y un pedido a FOTA WEB, que completa serial, modelo, firmware y SIM fuera de toda transacción, con reintentos, un vigilante y una métrica, firmado por la cuenta `SYSTEM`, por el puerto `DeviceRegistry`. Lo que no cuadra queda en «Revisar», con su causa (`MODEL_MISMATCH`, `UNKNOWN_IMEI`, `SIM_MISMATCH`). Con `stock.editar_equipamiento`, un equipo se completa a mano (`POST /equipments/{id}/completion`); la revisión se confirma o devuelve el equipo al proveedor (`/review-resolution`), sin corregir el modelo, que el de una factura lo corrige «Anular y copiar» (D-296); y el pedido se reintenta (`/completion-retry`), también desde «Revisar» por un IMEI desconocido. El ingreso a mano y completo es `POST /equipments/{id}/arrival`: la ubicación, el serial, el IMEI y el ICCID si la SIM viene. Todo IMEI nuevo o cambiado pasa el dígito verificador, también en el alta y la edición a mano; uno guardado que no cambia no se vuelve a revisar. El reemplazo de un fallado devuelto al proveedor (`POST /equipments/{id}/replacement`) es un equipo nuevo, con otro IMEI y sin factura nueva, que apunta al que reemplaza (`replaced_equipment_id`): la línea de la factura no se toca, el costo y la factura se siguen por esa cadena hasta el primer equipo, el reemplazado no vuelve reparado ni se reemplaza otra vez (`422 EQUIPMENT_REPLACED`), y la nota «anulación de equipo» anula el reemplazo. Cada modelo de equipamiento lleva su código del fabricante (`manufacturer_model_code`, §7.5). **La SIM es un dato de su GPS toda su vida:** llega con el GPS, incluida en su precio; nunca se cambia sola, sin cambiar su GPS, así que un fallado se reemplaza con su SIM; y su línea la maneja el proveedor, que entrega los GPS con sus SIM, así que el ERP no da de baja nada con un operador. El ERP no lleva una historia de las asignaciones de una SIM a los GPS ni su ciclo de vida: el ICCID y el IMSI están en el equipo (`fleet_equipments`, §11.4), y el número de la línea (MSISDN) y el operador no se guardan. La SIM se exige para instalar el GPS —el GPS tiene su ICCID—, no para que esté Disponible. El retiro de un equipo sin sus identificadores lo deja Por completar (D-263) (§11.4) |
| D-286 | **Cada equipo muestra en qué unidades estuvo, y todo GPS instalado queda enlazado a su equipo.** `fleet` sirve las instalaciones de un equipo en `GET /equipments/{id}/installations`, con `stock.ver`, después de que `equipment` dice que la sesión ve el equipo: cada una con su unidad —VIN y placa—, su tipo, su serial, su inicio, su fin, el motivo del retiro, quién la instaló y quién la retiró (D-291), la abierta primero. Junto a su historia de estados (D-283), que firma también quién lo sacó de Instalado, es el historial del equipo. Un GPS instalado antes del inventario se enlaza por su serial: un proceso corre una vez, un minuto después del arranque (`FLEET_INSTALLED_GPS_LINKING_INITIAL_DELAY`), en una sola instancia y con el alcance `SYSTEM`, y enlaza cada instalación abierta de un tipo telemático con su serial y sin equipo, cada una en su transacción. Si ningún equipo tiene el serial, lo registra Instalado con el modelo «SIN MODELO REGISTRADO» de su tipo, de la marca «SIN MARCA REGISTRADA», los dos inactivos, firmado por `SYSTEM`; si lo tiene uno Disponible de la misma empresa y tipo, lo instala, también sin ICCID; si ya está Instalado y ninguna instalación abierta lo nombra, lo enlaza (D-302); y uno de otra empresa, de otro tipo o en otro estado, uno que nombra la instalación abierta de otra unidad, un tipo sin ese modelo, un serial de un equipo que la transacción no ve o una unidad en Inactivo no se enlazan y quedan en el registro, con su causa. Una instalación sin serial —como las de la carga inicial— se enlaza al completar su serial, en la misma transacción, que rechaza los casos que no enlaza. El modelo de un GPS enlazado se corrige desde su ficha, aunque le falten el IMEI y el ICCID (D-290, D-292) (§8.3, §11.4) |
| D-287 | **Cada empresa tiene sus áreas, y la asignación de un rol puede limitarse a un área.** Las áreas se agregan, se corrigen —el código y el nombre— y se activan o desactivan; nunca se borran ni cambian de empresa. Las escriben `configuracion.crear_areas`, `editar_areas` y `desactivar_areas` por una asignación de toda la empresa con acceso a todas las áreas, y las lee `configuracion.ver_estructura`. Sin área, la asignación tiene acceso a todas las áreas, también a las que se creen después; tener todas las de hoy no es lo mismo. Una persona con varias áreas tiene una asignación por área, y otorgar el rol acepta varias a la vez (`areaIds`), todas o ninguna, que el diálogo de otorgar ofrece. Un rol reservado no se limita a un área (`ROLE_ASSIGNMENT_AREA_NOT_ALLOWED`). Desactivar un área deja vigentes sus asignaciones, con su límite, y un área inactiva no recibe asignaciones nuevas. Lo que se tiene limitado a un área no cuenta para dar lo que no se tiene (§5.5). La frontera la defiende el código, como la marca (D-102): una misma asignación responde por la empresa, la marca y el área a la vez (§5.8 regla 6); la base defiende solo la empresa. El área del colaborador es informativa: el acceso lo da la asignación, y el regreso del colaborador no la mira. Solo los documentos de compras tienen área (D-288): la sesión cuenta las asignaciones con área en sus permisos de la empresa y de cada marca, y dice además cada asignación con su sede, su marca y su área (`assignments`), para que una pantalla pregunte lo mismo que el backend (§2.5, §5.3, §5.6, §5.7, §6.2.2) |
| D-288 | **El área separa todo compras.** Plantillas, órdenes, facturas, notas y pagos tienen área, y Por pagar la de sus facturas; un documento sin área es general: lo leen todas las áreas y solo lo escribe quien tiene acceso a todas. Lo de otra área no existe para quien no la lee, y la marca y el área se preguntan en una misma asignación. El área de una plantilla dice quién la usa; la orden toma el área de su plantilla o, con una plantilla general, la de quien la emite —la suya si está limitado a una, una de las suyas si tiene varias, y un área o «General» si tiene acceso a todas—; la factura, la de su orden o, sin orden, con la misma regla; y la nota y el pago, la de sus documentos. Una nota o un pago es de una sola área (`CREDITNOTE_AREAS_MIXED`, `SUPPLIERPAYMENT_AREAS_MIXED`). Los proveedores no tienen área: cualquier comprador crea proveedores y les agrega contactos, y corregirlos o desactivarlos pide acceso a todas las áreas, como usar y ver el saldo a favor de un proveedor y lo que se le debe en total. Un proveedor puede nombrar las áreas que atiende, opcionales y varias: solo filtran el selector de proveedor de una orden, que en una orden de un área ofrece los que la atienden y los que no nombran ninguna, y en una general, todos (§9.1.2). Las listas de compras filtran por un área o por lo general, y la bitácora por un área. El área también oculta los datos de las facturas de otra área en el costo de compra de la unidad y del equipo, en el reporte de stock y en la bitácora, y las exportaciones de facturas, notas, pagos y Por pagar llevan la columna «Área». Lo general recibe su área con «Asignar área» (`POST /purchase-area-assignments`, con `compras.asignar_area` en toda la empresa y todas las marcas, con acceso a todas las áreas, en una misma asignación): una sola vez, de general a un área, una orden con sus facturas, notas y pagos, o una factura sin orden con sus notas y pagos, también los anulados, de una sola empresa y de a lo sumo 500; cada documento deja su fila en la bitácora con el área nueva, y sus filas anteriores quedan generales. Un área mal dada la corrige «Cambiar área» (D-295) (§2.5, §5.6, §9, §10, §13.1) |
| D-289 | **La baja definitiva de una unidad Robada retira sola sus equipos del inventario, por robo.** En Robado el equipamiento está congelado (D-293) y ninguna unidad llega a Inactivo con equipos del inventario instalados (D-264), así que el paso de Robado a Inactivo («Baja definitiva») retira él mismo, en la misma operación, cada equipo del inventario instalado: su instalación se cierra con el motivo `robo` en el día del cambio, en la zona de la empresa de la unidad, y `equipment` lleva el equipo a Baja (`DISCARDED`) en la ubicación de la unidad —la base guarda en una ubicación todo equipo fuera de una unidad, también uno de baja (`fleet_equipments_location_ck`), y una unidad con una instalación ya ingresó, así que tiene una—, con su fila en la historia: «Retirado de la unidad {VIN} por robo, en la baja definitiva de la unidad». La regla es del sistema: la deciden el estado que la unidad deja y el que alcanza (`StolenUnitExitPolicy`), no el motivo, así que el catálogo no la apaga. Los candados van en este orden: la unidad, sus instalaciones abiertas que nombran un equipo, en una sentencia, y sus equipos, por identificador ascendente, por la fachada de `equipment`; todo se revisa antes de la primera escritura, que llega cuando la unidad ya aceptó el cambio. Un equipo instalado el mismo día no se retira ese día, como en un retiro: el cambio responde `422 VEHICLEEQUIPMENT_END_NOT_AFTER_START`, con la instalación, sin escribir nada, y la unidad sale al día siguiente. Lo de fábrica y un GPS que todavía no tiene su equipo no se tocan: sus instalaciones siguen abiertas. La anulación de una unidad Robada con equipos del inventario queda retenida (D-264). Pérdida total no congela el equipamiento, así que su GPS se retira antes a mano, y su «Baja definitiva» queda retenida mientras lo tenga. `allowedActions` de la unidad trae `devicesRetiredReasonIds`, los caminos cuyo cambio retira solos los equipos —«Baja definitiva» desde Robado, mientras la unidad tiene alguno—, que se recorren, o esperan la puerta, como cualquier otro; `devicesHeldReasonIds` nunca lista un camino que sale de Robado. El diálogo «Cambiar estado», al elegir uno de esos motivos, lo dice antes del cambio: «Los equipos del inventario instalados se retiran con el motivo «Robo» y pasan a Baja.» (§8.2, §8.3, §11.4) |
| D-290 | **El modelo de un equipo se corrige desde su ficha, dentro de su tipo, salvo el de una factura.** `PATCH /equipments/{id}` recibe `equipmentModelId`, el nombre del alta, con la regla de los demás campos de la edición: vacío conserva el modelo, y el que el equipo ya tiene no cambia nada. Se revisa en este orden: que el modelo exista (`404 EQUIPMENTMODEL_NOT_FOUND`); que sea del tipo del equipo (`422 EQUIPMENT_MODEL_TYPE_MISMATCH`), que no cambia; que esté activo (`EQUIPMENT_MODEL_INACTIVE`, que deja fuera «SIN MODELO REGISTRADO») y lo esté su marca (`EQUIPMENTBRAND_INACTIVE`), como en el alta a mano; y que el equipo no haya nacido en una línea de factura de compra —su historia se abre en Por ingresar—, cuyo modelo es el de la factura (`422 EQUIPMENT_MODEL_FROM_INVOICE`: «El modelo de un equipo comprado en una factura es el de su factura: se corrige con «Anular y copiar» de su factura», D-296). Vale en los estados que acepta la edición —Disponible, Mantenimiento, Devuelto al proveedor, Instalado y Revisar—, así que un GPS instalado recibe su modelo; y como la edición revisa solo los identificadores que cambia (D-292), un GPS enlazado sin IMEI ni ICCID (D-286) toma su modelo, solo o con otros campos. La corrección no cambia el estado, así que no deja fila en la historia del equipo: queda en `updated_by` y `updated_at`, como toda edición. `allowedActions` del equipo trae `correctModel`, después de `edit`, cuando se ofrece la edición y el equipo no nació en una línea de factura (D-294). En «Editar equipamiento», con `correctModel`, «Modelo» es un selector con los modelos activos de marcas activas del tipo del equipo, de cualquier marca, que conserva el suyo; la marca sigue al modelo elegido y el tipo queda fijo. Sin `correctModel`, el modelo se muestra deshabilitado (§11.4) |
| D-291 | **La instalación guarda quién la retiró.** El retiro (`POST /vehicle-equipments/{id}/removal`) y el reemplazo (`POST /vehicle-equipments/{id}/replacement`, para la instalación que cierra) reciben `removedByEmployeeId`, opcional: un colaborador activo de la empresa de la unidad, con las reglas de quien instaló —`404 EMPLOYEE_NOT_FOUND`, también uno que la sesión no ve; `422 VEHICLEEQUIPMENT_REMOVER_OTHER_COMPANY` («Quien retiró es colaborador de otra empresa»); y `422 EMPLOYEE_INACTIVE`, con `removedByEmployeeId` en `details`—. El retiro lo revisa después de sus fechas y antes de lo que retiene el estado; el reemplazo, después de las reglas de la instalación nueva. `vehicle_equipments.removed_by_employee_id` lleva la llave `vehicle_equipments_remover_company_fk` (`removed_by_employee_id`, `company_id`) a `employees`, como la de quien instaló, y `vehicle_equipments_remover_ck`: solo una instalación cerrada lo nombra; la cuenta de la aplicación actualiza la columna, también en la base que se entrega (`hand-over-database.sql`). Cuando la instalación no lo nombra, la historia del equipo guarda la cuenta que lo sacó de Instalado; el retiro automático de la baja definitiva de una unidad Robada lo deja vacío (D-289). `GET /equipments/{id}/installations` trae `removedByEmployeeId` y `removedByName`, y «Instalaciones», en la ficha del equipo, dice «Retiró: {nombre}» o «sin indicar»; el retiro y el reemplazo piden «Retirado por», y el reemplazo lo explica: «Quien retiró el equipo que sale.». La instalación de la habilitación lo trae también (`GET /vehicles/{id}/equipments`, `GET /vehicle-equipments/{id}` y cada escritura del equipamiento), con quien instaló y quien retiró leídos en una sola lectura por página, y su tabla de equipamiento dice, debajo de quien instaló una instalación cerrada, «Retiró: {nombre}» o «Retiró: sin indicar» (§11.4) |
| D-292 | **Un equipo instalado se sigue editando, con límites, y la edición revisa solo los identificadores que cambia.** Sobre un equipo Instalado, `PATCH /equipments/{id}` rechaza cualquier `locationId` y otro valor en `supplierId`, `serialNumber`, `productCode` o `imei`, revisados en ese orden y antes que todo lo demás, con `422 EQUIPMENT_INSTALLED_FIELD_LOCKED`, que nombra el campo en `details` y en `context.field`: «Un equipo instalado conserva su serial, su IMEI, su proveedor y su código de producto, y no tiene ubicación: se corrigen cuando sale de la unidad». Se editan su descripción, su firmware (`firmware`, `dtb`, `firmwareBle`, `bleDtb`), su SIM (`iccid` e `imsi`) y su modelo (D-290). Un campo enviado como el equipo lo tiene no cuenta como cambio —un serial con espacios alrededor, el mismo proveedor—, y el proveedor que el equipo ya tiene, enviado otra vez, no se revisa activo, en ningún estado. **La edición revisa solo los identificadores que cambia:** uno que al equipo le falta —el IMEI y el ICCID de un GPS enlazado (D-286), el ICCID de uno que llegó sin su SIM— no frena la edición de los demás campos, y dejar vacío uno que su tipo exige se rechaza (`EQUIPMENT_TELEMATICS_REQUIRED`, `EQUIPMENT_SERIAL_REQUIRED`); un IMEI o un ICCID nuevos o cambiados pasan su formato y el IMEI su dígito verificador. La pantalla muestra deshabilitados los campos que no cambian, con su pista —«Instalado: está en su unidad, sin ubicación.», «Instalado: es dato de su compra, no cambia.», «Instalado: es su identidad, no cambia.»—, y pide solo los identificadores que el equipo ya tiene (§11.4) |
| D-293 | **La marca que congela el equipamiento la fija el sistema.** `vehicle_statuses.blocks_equipment_changes` no se edita en el catálogo de estados: la semilla la pone solo en Robado. `PUT /vehicle-statuses/{id}` recibe `blocksEquipmentChanges`, opcional: ausente o igual al que el estado tiene, no cambia nada; otro valor se rechaza antes que cualquier otra regla y sin escribir nada, con `422 VEHICLESTATUS_EQUIPMENT_FREEZE_LOCKED` (`details: blocksEquipmentChanges`): «La marca que congela el equipamiento la fija el sistema: el catálogo no la cambia». La marca de los equipos de seguridad sí se edita. La pantalla muestra la casilla deshabilitada: «La fija el sistema: en este estado no se instala, reemplaza ni retira equipamiento, como en Robado.». Así ningún otro estado congela el equipamiento ni deja una unidad con un GPS del inventario sin poder salir a Inactivo, y la baja definitiva de Robado retira sola sus equipos (D-289) (§8.2) |
| D-294 | **El equipo que reemplazó a uno comprado corrige su modelo.** Solo el equipo que nació en la línea de la factura conserva el modelo de la factura (D-290): lo que se pregunta es la primera fila de la historia de cada equipo —de ningún estado a Por ingresar—, en una lectura por lote (`PurchaseOrigins`), sin seguir la cadena de reemplazos. El que reemplazó a uno comprado (D-285) recibe `correctModel` y lo corrige desde su ficha con las reglas de D-290, dentro de su tipo. Sigue apuntando al que reemplaza, y su línea, su factura y su costo se siguen por esa cadena (D-285) (§11.4) |
| D-295 | **«Cambiar área» corrige el área de un documento.** `POST /purchase-area-changes`, con `compras.asignar_area` en toda la empresa y todas las marcas, con acceso a todas las áreas, en una misma asignación, recibe `{areaId, purchaseOrderIds, purchaseInvoiceIds}`, con `areaId` en `null` para General y de 1 a 500 documentos de una empresa, y mueve la cadena completa: la orden con sus facturas, las notas de esas facturas y los pagos de esas facturas y de la orden, o la factura sin orden con sus notas y sus pagos, también los anulados; lo general de la cadena se mueve con ella. Sigue las revisiones de «Asignar área», en su orden, y suma tres rechazos propios: `PURCHASEAREACHANGE_SAME_AREA`, un documento que ya está en el destino, que se rechaza y no se ignora; `PURCHASEAREACHANGE_INVOICE_HAS_ORDER`, una factura con orden nombrada sin su orden; y `PURCHASEAREACHANGE_DOCUMENTS_MIXED`, una nota o un pago que abarca un documento fuera de la selección o de otra área. Bloquea órdenes, facturas, notas y pagos, cada grupo por identificador, como la asignación, y cada documento deja una fila en la bitácora, campo `area`, con el área vieja y la nueva por su nombre, marcada con el área nueva o general. La base lo permite solo dentro de esa operación: una marca de la transacción, `app.purchase_area_change`, que solo enciende quien cambia el área, deja que los disparadores que guardan la orden, la factura, la nota y el pago acepten un área que cambia; y cuatro disparadores de restricción diferidos (`*_area_chain_tg`) revisan al confirmar que cada cadena quede entera en una sola área, también con «Asignar área», y la operación los pide de inmediato (`SET CONSTRAINTS … IMMEDIATE`) para fallar dentro de ella. Fuera de esa marca, el área pasa una sola vez de vacía a un área. No pide motivo, y una orden de una plantilla con área también se mueve; la plantilla no se mueve: su área cambia al editarla. `compras.asignar_area` se lee «Asignar y cambiar el área». Las listas de órdenes y de facturas sin orden ofrecen «Cambiar área» cuando alguna fila elegida tiene área, en un diálogo con «Área actual» y «Área nueva», que ofrece General y las áreas activas, salvo la que ya tienen todas (§5.6, §9, §13.1) |
| D-296 | **«Anular y copiar» corrige el modelo de los equipos que ya llegaron.** El registro de una factura de equipos (`POST /purchase-invoices`) acepta una línea que vuelve a tomar su equipo (`equipmentId`) con otro modelo de su mismo tipo, activo y de una marca y un tipo activos (D-108); otro tipo responde `422 PURCHASEINVOICE_EQUIPMENT_MODEL_TYPE_MISMATCH`, con las líneas en `context.lines`, si ninguna se rechazó antes con `PURCHASEINVOICE_EQUIPMENT_NOT_RELINKABLE`. Pasadas todas las reglas de la factura, `procurement` le pide a `equipment`, por su fachada y en lote, que pase esos equipos al modelo de su línea (`correctPurchasedDeviceModels`), en la misma transacción: sigue la cadena de reemplazos hacia abajo, bloquea sus equipos y escribe en una sentencia los que cambian, sea cual sea su número. Pasan solo los que conservan el modelo de la línea anulada —uno de la cadena corregido a propósito, como el reemplazo de otro modelo, conserva el suyo—, también uno de Baja, y nunca uno anulado. Son las mismas unidades físicas: conservan su serie, su estado, su ubicación, su historia y su costo; el cambio queda en `updated_by` y `updated_at`, sin fila en la historia, y la factura anulada conserva el modelo de su comprobante. El equipo de cada línea dice su tipo (`items[].equipment.typeId`), y la pantalla ofrece a una fila que vuelve a tomar su equipo solo los modelos de su tipo y lo dice: «Su equipo de la factura anulada pasa a este modelo y conserva su serie, su estado y su historia.». Es el camino del modelo de un equipo comprado que llegó distinto (D-290) (§9.3, §9.4, §11.4) |
| D-297 | **El IMEI del GPS va en su línea de la factura, como el VIN de la unidad.** Cada equipo nuevo de un modelo de tipo telemático nace «Por ingresar» con su IMEI, escrito o escaneado en su fila (D-298). El registro revisa, todo o nada como el VIN, y nombra las líneas en `context.lines`: que el IMEI venga en un modelo telemático (`422 PURCHASEINVOICE_IMEI_REQUIRED`) y no en otro (`422 PURCHASEINVOICE_IMEI_NOT_TELEMATIC`), los 15 dígitos con su dígito verificador (`422 EQUIPMENT_IMEI_INVALID`), que no se repita en la factura (`422 PURCHASEINVOICE_DUPLICATE_IMEI`) y que ningún otro equipo que no esté de baja ni anulado lo tenga, de cualquier empresa (`409 EQUIPMENT_IMEI_CONFLICT`); una línea que vuelve a tomar un equipo conserva el suyo y no lleva IMEI (`400 VALIDATION_ERROR`). El ingreso fija después la ubicación, como el de la unidad: el equipo conserva el IMEI de su factura cuando `/arrival` no lo envía, y otro IMEI, enviado o escaneado, responde `422 EQUIPMENT_ARRIVAL_IMEI_MISMATCH`. Los equipos por ingresar dicen su IMEI (`pendingDevices` de `GET /purchase-invoices/pending-arrivals`), y cada modelo dice si su tipo es telemático (`requiresTelematics`). El IMEI de un equipo de baja o anulado queda libre: el índice único `idx_fleet_equipments_imei_unique` deja fuera esos estados (§9.4, §11.4) |
| D-298 | **La factura de equipos se ingresa como la de vehículos: una tabla, una fila por equipo, y el IMEI del GPS obligatorio.** Una sola tabla, como «Unidades», con una fila por equipo físico, hasta 500, con su IMEI, su marca, su modelo, el tipo del modelo y su valor con impuestos; cada fila lleva su valor y la suma cuadra con el total del comprobante. El IMEI de un modelo de tipo telemático es obligatorio, como el VIN (`422 PURCHASEINVOICE_IMEI_REQUIRED`, D-297); un modelo sin IMEI va sin identificador. El IMEI se revisa al escribirlo o escanearlo, como el VIN (`GET /purchase-invoice-imei-checks`, de 1 a 100 por pedido): nuevo, se vincula —un equipo de la empresa y del proveedor, no anulado y sin línea vigente, que la fila vuelve a tomar con el `equipmentId` que la revisión da siempre, lo vea o no la sesión— o rechazado con el código que respondería el registro. Las líneas vienen también de Excel, con su plantilla (`GET /purchase-invoices/equipment-line-template` y `POST /purchase-invoices/equipment-line-import`: IMEI, Marca, Modelo y Valor, hasta 500 filas). La ficha muestra una fila por equipo, como la de vehículos, y la nota de crédito elige equipos como elige unidades. «Anular y copiar» trae una fila por equipo: el que llegó vuelve a tomarse, y uno anulado con la factura nace otra vez con el IMEI que tenía. La orden de equipos, sus desviaciones por modelo e «Ingreso de equipos», que escanea cada caja, siguen por modelo: un GPS llega con el IMEI de su factura. En el formulario, las líneas de vehículos y de equipos no van en una tarjeta: un título con su barra, «Importar desde Excel» y «Agregar línea», y debajo la tabla (§9.3, §9.4) |
| D-299 | **El esquema nace de una migración base, `V1__baseline.sql`, y las siguientes se agregan desde `V2`.** La migración base reúne el esquema del ERP —la extensión `btree_gist`, las funciones, las tablas, las llaves, los índices, los disparadores y Row Level Security, activa y forzada, con sus políticas—; los catálogos con que arranca —los países, las monedas, el ubigeo de Perú, los tipos de documento tributario, la cuenta y los roles del sistema, el catálogo de permisos y la matriz de los roles, los estados y los caminos de una unidad, los catálogos de vehículos y de equipos y las casillas de `data_versions`—, y los permisos de la cuenta de la aplicación (el marcador `app_role`, `erp_mm_app`), que concede solo si la cuenta existe, junto con los permisos por omisión que esa cuenta recibe sobre las tablas y las secuencias que cree después la misma cuenta que migra. Corre con el alcance `SYSTEM`, como toda migración. Flyway aplica las migraciones al arrancar, cada una en su transacción, con la cuenta dueña de las tablas (`FLYWAY_USER`); una migración aplicada no se edita, y una referencia a una migración nombra su archivo, no solo su número |
| D-300 | **Si la pantalla aplica a una unidad lo dice `fleet`, con la regla de su habilitación.** Las columnas 20 y 21 del exportable de stock leían por SQL la configuración de los requisitos de equipos y no miraban si el tipo de equipamiento estaba activo: con la pantalla desactivada en el catálogo, la ficha de la unidad ya no la pedía y el reporte seguía diciendo que le correspondía. Era la misma regla escrita dos veces, y se había separado. `fetchReportFacts` responde ahora `screenApplies` con lo que decide `ModelRequirements` (FLT-R163): la pantalla aplica cuando su tipo está activo y su requisito tiene una fila activa para el tipo de vehículo del modelo. `reporting` deja de leer `vehicle_equipment_requirement_vehicle_types`. La versión del exportable sigue contando esas tablas y `equipment_types`, porque la respuesta de `fleet` depende de ellas, y el diseño de sus columnas pasa a la versión 3 (D-237). Modifica D-232 |
| D-301 | **Lo que la sesión puede hacer con la cuenta de un colaborador lo decide `iam`, y `organization` se lo pregunta por un puerto suyo.** `EmployeeAllowedActions`, de `organization`, sabía qué permiso pide cada acción sobre una cuenta, que nadie actúa sobre la propia, que una cuenta protegida solo la gestiona quien actúa sobre lo reservado y que una cuenta pendiente no tiene contraseña que restablecer: reglas de `iam`, escritas otra vez fuera de él, con dos puertos de `shared` (`ProtectedAccounts`, `PendingAccountActivations`) que solo servían a ese par de contextos. Ahora `organization` declara `EmployeeAccountActions` en `organization::acl` y lo pregunta una vez por lista, con las cuentas de sus colaboradores activos y si quien llama trabaja en alguna empresa, que es un hecho suyo; `iam` lo implementa (`IamEmployeeAccountActionsAdapter`, sobre `AccountActionsReader`) con `AccountAdministrationPolicy`, la misma con que rechaza esas operaciones. `organization` decide solo lo suyo: la edición, la salida y el regreso. Los dos puertos salen de `shared`. Los valores de `allowedActions` y su orden no cambian (D-122, D-259) |
| D-302 | **En qué unidad está un equipo lo guarda solo su instalación.** `fleet_equipments.current_vehicle_id` repetía, escrito por `equipment` en la transacción de `fleet`, lo que ya dice el período abierto de `vehicle_equipments` que nombra el equipo: dos copias de un hecho que pueden separarse, y una regla de `fleet` —la unidad de un equipo— dentro del agregado de `equipment`. La migración `V19` quita la columna, con su llave a `vehicles`, su índice y el `CHECK` que la ataba al estado (`fleet_equipments_installed_vehicle_ck`). El inventario sabe solo que el equipo está Instalado; la unidad la dice la instalación abierta que lo nombra, que el índice único `vehicle_equipments_equipment_open_uq` deja en una. `installDevice` y `linkLegacyInstalledDevice` ya no reciben la unidad, y `EquipmentUnits.fetchUnitsOfDevices` responde, por equipo, la unidad de su instalación abierta, que es lo que muestran la ficha y la lista del inventario. En el enlace de lo ya instalado, `equipment` responde `ALREADY_INSTALLED` por todo equipo Instalado de la empresa y el tipo, y `fleet` lo enlaza solo si ninguna instalación abierta lo nombra; si lo nombra la de otra unidad, no lo enlaza (`OTHER_STATUS`). Un GPS Instalado que ninguna instalación nombra no pierde nada: el proceso del arranque lo enlaza por su serial. La API no cambia: `currentVehicleId` y `currentVehiclePlate` siguen en el equipo (D-263, D-286) |
| D-303 | **La migración inicial es una capa anticorrupción de `procurement`, fuera de su dominio.** La fila del libro de stock del cliente (`StockRow`) era un objeto de valor del dominio y su agrupación en facturas (`StockRowGroups`) un servicio del dominio: el modelo de un archivo ajeno, de 52 columnas y con sus centinelas, vivía junto a la factura, la nota y el pago, y cualquier clase del dominio podía depender de él. Ahora la traducción vive en `application/internal/initialmigration`: la fila, su lectura (`StockRowMapper`), los grupos, los catálogos que resuelven lo que la fila escribe con texto (`InitialMigrationCatalogs`, `MigrationScope`), las transacciones de cada documento (`MigrationTransactions`) y los escritores que vuelven cada grupo un agregado de compras con las reglas del registro a mano (`MigratedInvoiceWriter`, `MigratedCreditNoteWriter`, `MigratedPaymentWriter`). El servicio de comandos (`InitialMigrationImportCommandServiceImpl`), que el reintento por interbloqueo reconoce por su paquete, queda en `commandservices` como la entrada, con la cuenta de la carga (`InitialMigrationRun`). Ninguna regla, ningún código de error y ningún contrato cambian (D-168, D-200) |
| D-304 | **Cada dueño publica en vistas lo que `reporting` lee de él, y `reporting` no lee ninguna tabla de otro contexto.** La capa de lectura leía por SQL las tablas de siete contextos: un dueño que renombraba una columna o partía una tabla rompía un reporte que nadie de su contexto miraba, y la regla 1.2 tenía una excepción sin contrato. La migración `V20` crea, en el lenguaje de cada dueño, las vistas que `reporting` lee: de `fleet`, `report_units` (las unidades no anuladas), `report_vehicle_statuses`, `report_status_change_reasons`, `report_unit_status_changes`, `report_unit_open_installations` y `report_unit_stock_facts`; de `procurement`, `report_unit_purchase_orders` y `report_supplier_payments`; de `financing`, `report_unit_guarantees`; de `organization`, `report_companies` y `report_commercial_brands`; de `location`, `report_countries` y `report_currencies`; de `vehiclecatalog`, `report_vehicle_models` y `report_colors`; de `equipment`, `report_equipment_types`. Son su lenguaje publicado (*Published Language*) y `reporting` se conforma a él (*Conformist*): un dueño cambia sus tablas mientras su vista diga lo mismo. Cada vista es `security_invoker`, así la Row Level Security de sus tablas se aplica a quien consulta, como cuando `reporting` las leía, y nombra a su dueño en su comentario. `erp_mm_app` solo las lee: los privilegios por omisión le daban `INSERT` y `UPDATE`, que una vista simple pasaría a su tabla, y la migración y `scripts/database/hand-over-database.sql` se los quitan; el script también le da las vistas a `erp_mm_owner`. La versión de los datos del exportable sigue contando las tablas de debajo, porque una vista no tiene contador propio. Lo que tiene una regla con dueño sigue llegando por las fachadas (D-280, D-300). Los reportes y sus valores no cambian (D-232) |
| — | Los identificadores internos y sus llaves foráneas son `BIGINT`, el `Long` del código (§2.2) |
| — | Las sedes emiten comprobantes: `branches` lleva el código de establecimiento tributario (`tax_establishment_code`) |
| — | No existe la entidad `organizations`: el agrupador de países son las empresas |

### Decisiones de compras, fondos, inventario de equipos y catálogos (DP)

Tratan de proveedores, plantillas y órdenes de compra, fondos y sus cesiones, y también del inventario de equipos, los catálogos, los caminos de estado de la unidad, la bitácora y el alcance de las direcciones. El código las cita por su número. Esta serie y la del acceso y la arquitectura, más abajo, repiten números: el tema de la cita dice de cuál es. Cada fila enuncia la decisión vigente; los números que faltan no tienen una decisión vigente.

| # | Decisión tomada |
|---|---|
| DP-1 | `fund_type` es una lista cerrada en minúsculas —`fideicomiso`, `fondo_propio` y `banco`—, con su `CHECK` en la base, como toda lista cerrada del sistema: con texto libre convivirían «Fideicomiso» y «FIDEICOMISO» y los reportes por tipo se partirían (§12.1, D-133) |
| DP-2 | Los permisos de plantillas y órdenes de compra son por acción: `compras.crear_plantillas`, `editar_plantillas` y `desactivar_plantillas`, y `compras.crear_ordenes`, `editar_ordenes`, `enviar_ordenes`, `cumplir_ordenes` y `anular_ordenes`. El superadministrador y el administrador de empresa tienen los ocho, Operaciones los cinco de órdenes y Contabilidad ninguno: lee con `compras.ver`. Enviar y cumplir son acciones especiales, porque comprometen ante un tercero y congelan el documento (§5.6, D-130) |
| DP-4 | El PDF de una orden enviada es una sola copia fiel, con el teléfono de Atención, para todo el que lee la orden: el documento ya salió hacia el proveedor con ese dato, así que ocultarlo adentro no protege nada, y lo que recibe el proveedor no depende de quién pulsó «Enviar». Es una excepción a D-105; el borrador sigue la regla: imprime el teléfono solo a quien tiene `configuracion.ver_datos_personales_colaboradores` en la empresa de la orden (§9.2, D-134) |
| DP-5 | El emisor de una plantilla se copia de la empresa en el servidor al crearla y no se edita: el alta y la edición ignoran el emisor, su domicilio y su cambio que lleguen en el pedido, y la respuesta devuelve la copia, que es lo que imprime el PDF. El domicilio fiscal se copia tal como está a una fila propia de `addresses`, con su país y su división aunque esté inactiva, sin volver a revisar las reglas de una dirección nueva (§9.2, D-134) |
| DP-6 | La Atención de una plantilla sale solo de un colaborador de su empresa: su nombre, su puesto y su teléfono, copiados de él; una Atención escrita a mano se ignora, y `attention_email` queda vacío, porque los colaboradores no tienen correo de trabajo (§9.2, D-134, D-140) |
| DP-7 | WebP se acepta como logo o firma: se lee con TwelveMonkeys y el tipo de un archivo se detecta por sus bytes, no por su `Content-Type`. Un logo o una firma en PDF se guarda pero no se imprime en la orden, y la ficha de la plantilla lo avisa: «Un PDF no se imprime en la orden» (§9.2) |
| DP-8 | `addresses` se acota por el país de la dirección, con una rama `SYSTEM`: una transacción lee, crea y corrige una dirección cuando alcanza una empresa de su país (`access_scope_reaches_country`), o con el alcance `SYSTEM`, que hace falta porque el alta de una empresa crea su dirección antes de guardarla. Tres políticas, sin `DELETE`, y sin columna `company_id`: con una empresa por país (D-5) y proveedores locales (D6) equivale a acotar por empresa. Es la excepción de la regla 5.1 de la skill del backend (§2.5, D-80, D-134) |
| DP-9 | El filtro de empresa de una lista de otro contexto es `organization/presentation/public/company-filter` (`mm-company-filter`), que publica `organization`: cada instancia tiene su propio estado y lo lee con `OrganizationFacade.loadCompanyOptions()`, sin tocar el store de Empresas (regla 1.2 del frontend) |
| DP-10 | La ficha de una plantilla de orden de compra se lee y se edita sobre su hoja impresa: lo que la persona lee es lo que recibirá el proveedor (DESIGN.md, revisiones 25 y 32; D-140) |
| DP-11 | Ceder una unidad a un fondo y cerrar la cesión los hace una asignación de toda la empresa o de la marca de la unidad, nunca la de la sede donde la unidad está: ceder es un acto financiero de la empresa. Es una excepción a D-101. La unidad ofrece ceder a quien tiene `fondos.registrar_cesion` así, `fondos.ver` en su empresa y ninguna cesión abierta o que termine después de hoy, y la cesión abierta ofrece cerrarla a quien cede la unidad (§12.2, D-134) |
| DP-12 | El código de un fondo se corrige mientras ninguna cesión lo usa, de punta a punta: el fondo dice `codeLocked`, la pantalla bloquea el campo y otro código responde `422 FUND_CODE_LOCKED` (§2.4, §12.1, D-134) |
| DP-14 | Los filtros de empresa de las listas ofrecen también las empresas inactivas, después de las activas, donde la sesión tiene `configuracion.ver_estructura`; en las demás, solo las activas (D-84). Quien no lee la estructura recibe las empresas de su sesión, que traen su estado, su país y su moneda funcional, porque `GET /companies` exige ese permiso |
| DP-15 | La exportación de los proveedores no lleva sus contactos (D-137) |
| DP-16 | Un archivo de una plantilla se guarda bajo una llave de su contenido (SHA-256): el objeto se escribe antes de confirmar la transacción y la fila lo apunta al confirmar. Un rollback descarta el objeto que esa escritura creó, nunca uno que ya existía, y los mismos bytes dan la misma llave, así que un reintento no cambia nada y nunca se reemplazan los bytes de una fila confirmada. El PDF enviado (`sent.pdf`), con llave fija y un solo escritor, es la excepción (§2.7, D-134) |
| DP-18 | Escribir exige leer. Las rutas de lectura de compras piden `compras.ver`, y las de los fondos `fondos.ver`; las pantallas se abren solo con ese permiso, y las de Catálogos, con `catalogos.ver` y alguna escritura de esa pantalla (D-141). Escribir sobre algo que quien llama no lee responde como si no existiera (`404`), y sobre algo que lee pero donde el permiso de la escritura no actúa, `403 ACCESS_DENIED`. La lectura que sigue a una escritura devuelve lo que el comando guardó, sin volver a filtrar. Dos cuentas que leen lo mismo comparten la exportación, escriban lo que escriban. No hay una regla de la matriz que impida marcar una escritura sin su lectura: los permisos efectivos son la unión de roles y asignaciones (§5.6, D-134) |
| DP-19 | Un proveedor es de todas las marcas y todas las áreas de su empresa: lo editan, lo activan o desactivan y le corrigen o desactivan los contactos solo `compras.editar_proveedores` y `compras.desactivar_proveedores` actuando sobre toda su empresa, sin marca y con acceso a todas las áreas; agregarle un contacto, como crearlo, lo hace también una asignación limitada a un área. Un comprador limitado a una marca no lo edita ni lo desactiva (D-134, D-288) |
| DP-20 | La marca de una orden de compra es la de su plantilla, y su área, la suya: `compras.ver` lee las órdenes por su empresa, esa marca y su área en una misma asignación (D-102, D-288) |
| DP-25 | Un permiso retirado no autoriza nada, así que no entra en ningún par incompatible, ni al guardar un rol ni al otorgarlo; sí cuenta para la reserva del rol (D-121) y para el alcance sistema (D-122). Guardar un rol nunca quita un permiso retirado que ya tenía, y la matriz no lo ofrece (D-130, D-134) |
| DP-26 | Un fondo es de todas las marcas de su empresa, como un proveedor: lo crea, lo edita, lo activa o lo desactiva solo una asignación de toda la empresa sin marca. Lo que un fondo ofrece a la sesión (`allowedActions`) es lo que deciden sus comandos (D-134) |
| DP-28 | La matriz de permisos se desplaza en su propio marco, en los dos ejes, con la fila de encabezados y la primera columna fijas (DESIGN.md, D-126) |
| DP-32 | El documento tributario de un proveedor se guarda normalizado como `TextIdentifier`, también con los separadores Unicode (§9.1, D-134) |
| DP-33 | Emitir una orden de compra bloquea primero su plantilla y decide todo sobre la copia que encuentra el candado: quién la lee, quién emite desde ella, si está activa, su zona y la serie que toma la numeración. Un cambio de marca o una desactivación que se confirmó entretanto se ve ahí, nunca una copia leída antes del candado (§9.2) |
| DP-34 | El fin de una cesión a un fondo se muestra como el fin que guarda, el primer día en que la unidad ya no está cedida (fin excluido, §2.6): igual en la pestaña de la unidad, en el diálogo que la cierra y en la bitácora, que nombra el período «desde» su inicio «hasta» ese fin (§12.2) |
| DP-35 | En el teléfono, cada pestaña de la ficha de la unidad muestra su rótulo corto, para que las tres entren sin paginar; el encabezado de la sección abierta y el rótulo del grupo conservan los nombres completos para los lectores de pantalla |
| DP-36 | Las rutas de los fondos (`/api/v1/funds`) piden `fondos.ver`, así que la pantalla de fondos se abre solo con ese permiso; las cesiones de una unidad son parte de su ficha y se leen con `stock.ver`. Una escritura sobre un fondo o una cesión que la sesión no lee responde que no existe antes de escribir nada (DP-18, D-134) |
| DP-45 | Enviar una orden cuya plantilla tiene un logo o una firma guardados que la hoja no puede dibujar —el archivo ya no está, pasa del tamaño que la hoja dibuja, su encabezado no se lee, no se decodifica o sus bytes no son PNG, JPEG ni WebP— responde `422 PURCHASEORDERTEMPLATE_DOCUMENT_UNREADABLE` y la orden queda en borrador: la hoja enviada es la copia fiel que recibe el proveedor y se guarda para siempre (DP-4). El borrador se imprime sin esa imagen. Un PDF guardado como logo o firma nunca se dibuja (DP-7) y no detiene el envío (§9.2) |
| DP-46 | Una orden de compra admite hasta 100 líneas si es de vehículos y 500 si es de equipos, como la factura: más responde `400 VALIDATION_ERROR` sobre `items`, al crearla y al guardar el borrador (§9.2) |
| DP-47 | El nombre de Atención de una plantilla es el nombre completo del colaborador, entero: `purchase_order_templates.attention_name` es `VARCHAR(262)` —100 de los nombres, 80 de cada apellido y los dos espacios—, y nunca se recorta lo copiado (§9.2, DP-6) |
| DP-48 | La bitácora muestra el monto de una aplicación de pago solo a quien tiene `pagos.ver` en la empresa y en el área del pago, en una misma asignación: el campo confidencial va por área (`ConfidentialChangeLogField.byArea`). Lo general lo ve toda asignación de la empresa (§13.1, D-288) |
| DP-49 | «Nuevo contacto» lo ofrece el backend: el proveedor trae `addContact` en sus `allowedActions` cuando `compras.editar_proveedores` actúa en toda su empresa y sin marca, con área o sin ella, también si está inactivo, y la pantalla lo lee en lugar de decidirlo con los permisos de la sesión (§9.1.1, DP-19) |
| DP-50 | Un equipo que vuelve a Disponible a mano —de Mantenimiento, o reparado de su proveedor— sin los identificadores que exige su tipo queda Por completar, con una nota en su historia que dice por qué, y abre su pedido al fabricante si uno completa su tipo y el equipo tiene su IMEI: ningún camino lleva a Disponible sin ellos (§11.4) |
| DP-51 | «Costo de compra» (`viewPurchaseCost`) se ofrece solo donde su ruta lo sirve: `stock.ver_costos` en la empresa del equipo y en el área de la factura de su línea, en una misma asignación; uno sin factura vigente, con el permiso en su empresa. `equipment` le pregunta a `procurement` el área por el puerto `EquipmentPurchaseAreas`, en una lectura por página y solo si el permiso está limitado a algunas áreas (§11.4, D-288) |
| DP-52 | Un 401 o un 403 de FOTA WEB es reintentable: los pedidos al fabricante esperan con su espera creciente y se completan solos cuando el token vuelve a servir, o fallan al agotar sus intentos; el error queda en el registro de la aplicación (§11.4, D-285) |
| DP-53 | Toda escritura sobre un equipo del inventario —editarlo, cambiar su estado, ingresarlo, devolverlo, reemplazarlo, completarlo, resolver su revisión o volver a preguntarle al fabricante— bloquea el equipo y responde `404 EQUIPMENT_NOT_FOUND` a uno que la sesión no ve con `stock.ver` en su empresa, antes del `403` de su permiso: como la lectura, no dice si existe (§11.4, DP-36) |
| DP-54 | Los días que lleva esperando un equipo por ingresar (`daysPendingArrival`) son días de calendario en la zona del país de su empresa, no bloques de 24 horas: uno creado ayer a las 23:30 lleva un día, y el aviso de antigüedad se mide sobre ese número (§11.4, §2.6) |
| DP-55 | Lo que la sesión puede hacer con una marca de equipamiento lo dice el backend, como en un fondo (`allowedActions`): `edit`, con `catalogos.editar_equipamiento`, salvo «SIN MARCA REGISTRADA»; `deactivate`, de una activa, o `activate`, de una inactiva que no sea esa, con `catalogos.desactivar_equipamiento`. La lista, el alta, la edición y el cambio de estado lo traen, y la pantalla lo lee en vez de decidirlo con los permisos de la sesión (§7.5) |
| DP-56 | Un modelo de vehículo inactivo se reactiva solo mientras su marca y su tipo de vehículo están activos, como un modelo de equipamiento: si no, `PATCH /vehicle-models/{id}/status` responde `422 VEHICLEBRAND_INACTIVE` o `422 VEHICLETYPE_INACTIVE` y la pantalla dice qué activar antes. Desactivarlo siempre se puede (§7.3, D-108) |
| DP-57 | Un camino abierto no mueve unidades solas a Inactivo: la unidad sale de la flota solo a mano, con su traspaso registrado y sin equipos del inventario instalados, dos reglas de la unidad que el regreso automático no revisa. Declarar, editar abierto o reabrir un camino que lo haga responde `422 STATUSCHANGEREASON_AUTO_TARGET_OUT_OF_FLEET`, y el regreso automático deja donde está a una unidad que un camino llevaría ahí; la pantalla lo ofrece retenido, como un estado con puerta o con equipos de seguridad (§8.3) |
| DP-58 | Una unidad en Inactivo ya no es de la empresa y no recibe un equipo del inventario: instalarlo o reemplazar con uno, y completar el serial de un GPS, responden `422 VEHICLEEQUIPMENT_UNIT_OUT_OF_FLEET`, y el enlace de los GPS instalados antes del inventario deja el suyo sin enlazar, con `UNIT_OUT_OF_FLEET` en su registro. Retirar está permitido (§11.4, D-263, D-264) |
| DP-59 | Las instalaciones de un equipo (`GET /equipments/{id}/installations`) dejan fuera las de una unidad que la sesión no ve con `stock.ver`, también por su marca, como la unidad misma no se encuentra (D-99, D-102, D-286) |
| DP-60 | Un camino exige un permiso de `stock`, los que ofrece la pantalla: uno de otro módulo responde `422 STATUSCHANGEREASON_PERMISSION_OUTSIDE_MODULE` al declararlo o editarlo (§8.3, D-100) |
| DP-61 | Instalar y reemplazar un equipo en una unidad no piden su costo: la instalación nace siempre con costo cero en la moneda funcional de la empresa, y su mano de obra la registra o la corrige después, con `PUT /vehicle-equipments/{id}/cost` («Registrar costo»), quien tiene `habilitacion.gestionar_equipos` en la unidad y `stock.ver_costos` en su empresa y su marca; cada campo que cambia deja su fila en la bitácora. `POST /vehicles/{id}/equipments` y `POST /vehicle-equipments/{id}/replacement` no leen `cost` (D-187) |
| DP-62 | La bitácora nombra el archivo real de una factura, una nota de crédito y un pago: `purchase_invoices`, `credit_notes` y `supplier_payments` guardan el nombre con el que se subió su archivo (`file_name`), y la factura el de su XML (`xml_name`), sin ruta y de a lo sumo 255 caracteres. Cuando se reemplaza, además de la fila de su llave (`file_path`, `xml_path`), que el registro de un pago lee para reconocer un reintento, deja una fila `file_name` o `xml_name` con el nombre anterior —vacío si la fila no lo guardaba— y el nuevo; con el mismo nombre no la deja |
| DP-63 | El número de documento de una persona tiene solo letras y dígitos, de cualquier alfabeto, una vez normalizado, porque la persona lo escribe al activar su cuenta (D-258). Activar cuenta acepta solo esos caracteres; registrar o corregir un colaborador con otro responde `422 EMPLOYEE_DOCUMENT_NUMBER_CHARACTERS_INVALID`, antes que el largo del tipo, y un documento guardado que no cambia no se vuelve a revisar (§5.3) |

El código cita también estas decisiones de la misma serie, numeradas sin guion, que no se confunden con las `D-n` de la tabla general:

| # | Decisión tomada |
|---|---|
| D1 | La plantilla no guarda proveedor ni contacto del proveedor: se eligen al emitir cada orden, y un `supplierId` o un `supplierContactId` que todavía mande un cliente se ignora (§9.2, D-133, PRC-R01) |
| D3 | El documento tributario de un proveedor sigue la regla del de una empresa (§6.2): un tipo del país de la empresa que compra, activo, que aplique a empresas, con su longitud y su dígito de control. Una regla del tipo que no se cumple responde `422 BUSINESS_RULE_VIOLATION`, como para una empresa, y un dígito de control equivocado, `422 SUPPLIER_TAX_ID_CHECK_DIGIT_INVALID` (§9.1, D-75) |
| D6 | Solo se registran proveedores locales, con el domicilio en el país de la empresa que compra (§9.1, D-133) |
| D7 | Los permisos de plantillas y órdenes de compra se parten por acción, y la ruta de estado de la plantilla pide `compras.desactivar_plantillas` (`PATCH /purchase-order-templates/{id}/status`); los códigos y su reparto son los de DP-2. Los permisos gruesos `compras.gestionar_plantillas` y `compras.gestionar_ordenes` están retirados: ninguna ruta los pide (D-130) |
| D8 | Todo código `*_OUTDATED` responde `422`, como todo código propio por su sufijo (convenciones de la API, §7.2; D-134) |
| D9 | Un archivo de una plantilla se quita en el mismo `PATCH` que la guarda, con `removedDocuments` (`["LOGO"]`), también en la parte `template` del multipart, en una sola transacción y después de comparar su `updatedAt` bajo el candado de la plantilla; no hay `DELETE` de un documento. Un tipo desconocido responde `404 PURCHASEORDERTEMPLATEDOCUMENTTYPE_NOT_FOUND`, y quitar y subir el mismo tipo en un pedido, `400` (convenciones de la API, §3) |

### Decisiones del acceso, la contraseña, las monedas y la arquitectura (DP)

Tratan del freno del inicio de sesión, el largo de la contraseña, los decimales de las monedas, el acceso al backend solo por Cloudflare y reglas de arquitectura de los tres repositorios. El código las cita por su número, junto al inicio de sesión, la contraseña, Cloudflare, la capa de traducción entre contextos o el store del frontend. Repiten números con la serie de compras y fondos: el tema de la cita dice de cuál es. Cada fila enuncia la decisión vigente.

| # | Decisión tomada |
|---|---|
| DP-1 | El freno del inicio de sesión cuenta por cuenta y por dispositivo, nunca por IP: quien entró con éxito desde un navegador recibe la cookie firmada `MM_DEVICE` y desde entonces tiene su propio contador; todo intento sin ella comparte un único contador por cuenta, también para un correo que no existe. Nadie puede bloquear a una persona en su navegador habitual, y no depende de una IP que App Platform no permite filtrar (D-144) |
| DP-2 | Cada contador deja cinco fallos libres; después, una espera de 1 minuto que se duplica hasta 15, sin bloqueo definitivo. Un acierto vuelve a cero solo el contador usado, y un fallo de hace más de 24 horas deja de contar. Mientras dura la espera responde `429 SIGN_IN_THROTTLED`, con `Retry-After` y `context.retryAfterSeconds`, sin revisar la contraseña. Una cuenta que suma más de 100 fallos en 24 horas deja un aviso en el registro (D-144) |
| DP-3 | Las llaves de los contadores son el HMAC-SHA256 con la clave `IAM_SIGN_IN_KEY`, que firma también `MM_DEVICE`; la cookie lleva un identificador al azar y su firma, nunca el correo. Una tarea programada borra los contadores sin actividad en 24 horas y los dispositivos de confianza sin uso en 180 días, con un `DELETE` solo sobre esa tabla de control (D-144) |
| DP-4 | A lo sumo dos comparaciones BCrypt a la vez por instancia, con 3 segundos de espera; después, `503 SIGN_IN_BUSY`. El valor es configurable: en una vCPU, más de dos solo reparten el procesador (D-144) |
| DP-5 | La contraseña tiene de 8 caracteres a 72 bytes en UTF-8, también la provisional del arranque; el diccionario lo dice en bytes y la pantalla en caracteres: «De 8 a 72 caracteres; las letras con tilde y la ñ cuentan doble» (D-145) |
| DP-6 | Una moneda tiene de 0 a 2 decimales, la escala de los montos (D-146) |
| DP-7 | Lo que un contexto lee de la fachada de otro contexto de negocio se nombra solo en su capa de traducción (`application/internal/outboundservices/acl` y `application/acl`): lo que llega a una vista pública o a REST se traduce a un objeto de valor del dominio del que lo consume, y lo que usa solo un servicio, a un record de su `outboundservices/acl`. Quedan fuera los contratos de la plataforma —`documents::acl`, `notifications::acl`, `audit::acl` e `imports::acl`— y un puerto de otro contexto que una clase implementa, como `CurrencyUsage`. Lo vigila `ForeignAclStaysInTranslationLayerTests`, sin deuda conocida |
| DP-8 | La regla del camino de estado de la unidad vive en el dominio: `Vehicle.transitionTo` pregunta a `StatusPathPolicy` y se niega ante un camino no declarado. Las lecturas de kilometraje y los movimientos y las correcciones de identificadores de la unidad son piezas propias del servicio de comandos, y el inicio de sesión tiene su propio servicio (`SignInCommandServiceImpl`), fuera de `UserCommandServiceImpl` |
| DP-9 | El store del frontend no navega: navegan las vistas. La única excepción nombrada es el fin de la sesión (`endLocalSession`), al cerrarla o cuando el interceptor recibe un `401`, sin vista |
| DP-10 | La regla 6.2 de las skills —un archivo no se responde en el mismo pedido— tiene la excepción con nombre de `kept_files`, cuyos bytes se responden en el mismo pedido, como dicen las convenciones de la API |
| DP-11 | `sign_in_throttles` es una tabla de control del bloque 2, de `iam`, su dueño (§5.4). El freno, el largo de la contraseña, los decimales de las monedas y el acceso solo por Cloudflare los fijan D-144 a D-147 |
| DP-13 | Al backend solo se llega por Cloudflare: el secreto de origen, el `404` en producción a todo pedido sin él salvo `/actuator/health`, dos secretos para rotarlo, la IP real solo para el registro y Swagger apagado en producción (D-147) |
