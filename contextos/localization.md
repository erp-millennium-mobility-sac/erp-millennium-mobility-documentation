# Contexto `localization` — ERP Millennium Mobility

**Estado:** vigente · **Fuente:** diccionario de datos (§2, §3, §4.1 a §4.8, §5.6 y las decisiones que cita cada regla), [mapa de contextos](../mapa-de-contextos-millennium-mobility.md), [convenciones de la API](../convenciones-de-la-api-millennium-mobility.md), [procesos y pantallas](../procesos-y-pantallas-millennium-mobility.md) y el código. Si este documento y el diccionario no coinciden, manda el diccionario.

---

## 1. Qué es y qué no es

`localization` guarda los datos que comparten todas las empresas y la localización de cada país: con qué monedas se opera, qué países existen, cómo se divide su territorio, con qué documento se identifican ante su Estado las empresas y las personas, y dónde puede estar una dirección física: no guarda las direcciones, que guarda cada dueño en su fila, pero revisa su división y su código postal y dice cómo se llaman su país y su división (D-44, D-305). Guarda también los tipos de cambio: la tasa de cada día que publica la autoridad de un país, con la que un documento de ese país convierte una moneda en otra (§4.8, D-148). No depende de ningún otro contexto. Se llamaba `location`, palabra que ahora nombra solo las ubicaciones de `organization` (D-306); sus reglas conservan el prefijo `LOC-`.

**Las seis tablas que posee**

| Tabla | Qué guarda | Diccionario |
|---|---|---|
| `currencies` | Las monedas: PEN, USD, COP, MXN | §4.1 |
| `countries` | Los países, con su moneda sugerida, su zona horaria, su impuesto general y el tipo de tasa que proponen sus compras | §4.2 |
| `geo_division_levels` | Los escalones de cada país: Departamento, Provincia, Distrito | §4.4 |
| `geo_divisions` | Las divisiones concretas, con su código oficial (el ubigeo en Perú) | §4.5 |
| `tax_id_types` | Los tipos de documento tributario de cada país: RUC, DNI, NIT, RFC | §4.7 |
| `exchange_rates` | Los tipos de cambio de cada país por día, con su tipo y su fuente: el dólar en soles, de venta, que publica la SBS para Perú | §4.8 |

Cómo se relacionan las tres tablas de geografía está en §4.3.

**Lo que parece suyo y no lo es**

| Parece de `localization` | Es de | Por qué |
|---|---|---|
| La tabla `locations` (patio, sede, dealer) | `organization` (§6.5, D-6) | "Ubicación" ahí es el lugar donde puede haber vehículos, no un punto del mapa (mapa §1) |
| Si un país opera | `organization` | Se deduce de si tiene una empresa activa; no se guarda en el país (D-3) |
| La moneda funcional de una empresa | `organization` | La empresa apunta a una moneda de `localization`, pero elegirla es una decisión de la empresa (§6.2) |
| El número de RUC de una empresa o el DNI de un colaborador | `organization` | `localization` define el tipo de documento; el número lo guarda quien se identifica con él |
| La zona horaria de una sede | `organization` | La zona del país vale para lo que no tiene sede; la de cada sede se elige al registrarla, sin valor por omisión (§4.2, §6.4) |

**Palabras con un significado preciso aquí**

| Palabra | Significa | No confundir con |
|---|---|---|
| Escalón | Cada nivel en que un país divide su territorio: Departamento (1), Provincia (2), Distrito (3). Es la palabra del diccionario y de las pantallas | "Nivel", que es solo el nombre de la columna. En pantalla no se usa |
| División | Un pedazo concreto del territorio: Lima, Chorrillos. Cuelga de una división del escalón inmediato superior | El escalón, que es la categoría |
| Escalón más bajo | El último escalón que declaró el país: el distrito en Perú, el municipio en Colombia. Una dirección apunta a una división de ese escalón | — |
| Corregir una dirección | Se escribió mal: el mismo lugar, mejor escrito (D-8). El dueño la reescribe y la bitácora lo dice (D-305) | Mudarla: el dueño se fue a otro lugar; también la reescribe, y la bitácora guarda la anterior con el motivo `mudanza` |
| Tipo de documento tributario | El documento con que una empresa o una persona se identifica ante el Estado: RUC, DNI, NIT, RFC | "Documento de identidad", que es el dato del colaborador |
| Moneda sugerida | La que el país propone al registrar algo en él. Es solo una sugerencia | Moneda funcional, la de los libros de una empresa |
| Tasa | Cuántas unidades de la moneda de destino vale una de la de origen, un día, en un país: 3.752 soles por dólar. Lleva su tipo y la autoridad que la publicó (§4.8) | Un monto: la tasa no lleva moneda propia, la nombra su par |
| Serie | Las tasas de un mismo país, par de monedas y tipo: el dólar en soles de venta de Perú. La tasa anterior de una tasa es la más reciente de su serie de un día anterior al suyo | La llave de una tasa, que suma el día |

---

## 2. Ciclo de vida de cada agregado

Ninguna fila de `localization` se borra (LOC-R07). Lo que deja de usarse se desactiva, salvo los países, los escalones y las tasas de cambio, que no tienen estado. Las tablas registran cuándo se creó y cuándo cambió cada fila, sin autor, porque son catálogos generales; las tasas guardan además quién las registró y quién las corrigió por última vez (LOC-R40).

### Moneda

| Momento | Qué pasa |
|---|---|
| Alta | Quien tiene `catalogos.crear_monedas` —con la semilla, el superadministrador— la crea en Catálogos › Monedas (D-43). Llegan sembradas PEN, USD, COP y MXN |
| Qué cambia | El nombre, el símbolo y, mientras ningún monto use la moneda, los decimales (LOC-R04, LOC-R05) |
| Qué queda fijo | El código ISO, desde el alta (LOC-R03). Los decimales, desde el primer monto que use la moneda (LOC-R05) |
| Retiro | Se desactiva: no se elige en operaciones nuevas, y el país o la empresa que ya la tenía la conserva (LOC-R06). No se desactiva mientras sea la funcional de una empresa activa (LOC-R56), y una empresa inactiva que la tiene no se reactiva hasta reactivarla (D-376) |
| Nunca | Se borra |

### País y su estructura territorial

El país incluye sus escalones: se guardan y se validan con él (D-45).

| Momento | Qué pasa |
|---|---|
| Alta | El superadministrador lo registra en su propia ficha. Llegan sembrados Perú, Colombia y México, con sus escalones. Un país nuevo propone para sus compras la tasa `oficial` (LOC-R53) |
| Qué cambia | El nombre, el código telefónico, la moneda sugerida, la zona horaria, el impuesto y su tasa, y si exige código postal. Los escalones se declaran uno por uno, siempre debajo del último, y se renombran (LOC-R15) |
| Qué queda fijo | Los dos códigos ISO, desde que algo cuelga del país (LOC-R10). El número de cada escalón, desde que se declara. El tipo de tasa de sus compras, que la API no edita (LOC-R53) |
| Retiro | No tiene. Un país deja de operar cuando se desactivan sus empresas (D-3) |
| Nunca | Se borra un país; se borra o se retira un escalón (LOC-R16); se guarda si el país opera |

### División territorial

| Momento | Qué pasa |
|---|---|
| Alta | La lista oficial de Perú llega con la carga inicial, y un distrito que una ley crea entra con su propia migración (F6). Colombia y México no tienen divisiones cargadas. El superadministrador también crea divisiones una por una en la ficha del país: su código solo se limpia y se pasa a mayúsculas (LOC-R18), sin compararlo con la forma del código oficial del país |
| Qué cambia | Solo el nombre |
| Qué queda fijo | El código oficial, el escalón, la división superior y el país, desde el alta (LOC-R18, LOC-R19) |
| Retiro | Se desactiva cuando se fusiona o desaparece; las direcciones ya registradas siguen apuntando a ella (LOC-R23) |
| Nunca | Se borra |

### Tipo de documento tributario

| Momento | Qué pasa |
|---|---|
| Alta | El superadministrador lo crea en la ficha del país. Llegan sembrados RUC, DNI, CE y PAS en Perú; NIT y CC en Colombia; RFC y CURP en México. Llegan marcados como solo dígitos RUC, DNI, NIT y CC |
| Qué cambia | El nombre, a quién aplica (LOC-R33), la longitud (LOC-R34), si tiene dígito de control y si lleva solo dígitos (LOC-R55) |
| Qué queda fijo | La sigla y el país, desde el alta (LOC-R32) |
| Retiro | Se desactiva. Quien ya lo usa sigue siendo válido; un registro nuevo no puede elegirlo (LOC-R36) |
| Nunca | Se borra |

El dígito de control lo calcula `localization` según la sigla del tipo en su país, para el contexto que guarda el número (LOC-R35): solo el del RUC de Perú, con el módulo 11 de SUNAT; el DNI no lo tiene (D-76). El NIT, el RFC y la CURP declaran dígito de control, pero `localization` no tiene su cálculo: la verificación responde «no verificado» y el número se acepta. Nada en el código impide registrar una empresa de Colombia o de México, con los tipos sembrados: el NIT de 9 caracteres y un solo RFC de 12 para empresas y personas.

«Solo dígitos» es un dato del tipo, como la longitud, no un patrón (LOC-R55, D-365): cuando el tipo lo marca, el número normalizado tiene solo los dígitos del 0 al 9. `localization` lo guarda y lo entrega en el resumen del tipo; lo aplica quien guarda el número, `organization` en empresas y colaboradores y `procurement` en proveedores.

### Dirección

La dirección no es de `localization`: es un valor que su dueño guarda en su propia fila (D-305), sin pantalla, menú ni ruta propia, y se escribe con el permiso del dueño (mapa §6.3, convenciones §3.3). La acota la Row Level Security de su dueño (diccionario §2.5). `localization` revisa su lugar antes de que el dueño la escriba y la nombra cuando el dueño la muestra.

| Momento | Qué pasa |
|---|---|
| Alta | La escribe el dueño al registrarse o al poner su primera dirección: empresas, sedes, ubicaciones de terceros y proveedores, después de que `localization` revisó su división y su código postal (LOC-R26, LOC-R27, LOC-R41). Una ubicación propia usa la dirección de su sede (D-79). La plantilla de orden de compra guarda una copia fiel del domicilio fiscal de su empresa para su emisor, sin revisarla otra vez (D-134) |
| Qué cambia | En una corrección o una mudanza, la calle, el número, el interior, la referencia, el código postal y la división, en la fila del dueño; la bitácora del dueño guarda la anterior y el motivo (LOC-R30) |
| Qué queda fijo | El país: es el del dueño, y quien escribe la dirección no lo elige (LOC-R28) |
| Retiro | No tiene: el dueño no la quita una vez que la tiene |
| Nunca | Se comparte entre dos dueños, aunque el texto coincida (LOC-R29) |

### Tasa de cambio

Una tasa es de un país, el de la autoridad que la publica, y la usan todas sus empresas (LOC-R50). La identifican su país, su par de monedas, su tipo y su día (LOC-R42).

| Momento | Qué pasa |
|---|---|
| Alta | La registra a mano, cuando un documento la necesita, en Catálogos › Tipos de cambio o desde el formulario del documento (LOC-R45, D-151). No llega ninguna sembrada ni hay carga automática |
| Qué cambia | La tasa y su fuente, en una corrección con motivo que queda en la bitácora (LOC-R47) |
| Qué queda fijo | El país, las dos monedas, el tipo y el día, desde el alta: una tasa del día equivocado es otra tasa. Corregir una tasa no cambia los documentos que ya la copiaron (§4.8) |
| Retiro | No tiene: una tasa no tiene estado (LOC-R49) |
| Nunca | Se borra; se registra para un día posterior a mañana en su país (LOC-R48); lleva la fuente `manual` (LOC-R43) |

---

## 3. Flujos funcionales

Las lecturas piden `catalogos.ver`, que tienen los ocho roles, porque toda pantalla con un selector los necesita; cada escritura, el permiso de su operación, que la semilla da solo al superadministrador (LOC-R38; cuál cubre cada operación, diccionario §5.6). La dirección (F5) sigue el permiso de su dueño. Las pantallas de Catálogos se muestran a quien los escribe: cada una se abre con `catalogos.ver` y alguna escritura de esa pantalla, y un permiso de escritura solo no la abre (D-141); uno retirado, como `catalogos.gestionar_generales`, no abre ni escribe nada.

### F1 · Mantener las monedas

**Rol:** superadministrador. **Pantalla:** Catálogos › Monedas.

1. Busca por código, nombre o símbolo, sin distinguir mayúsculas ni tildes (D-142), y filtra por estado.
2. Crea una moneda con su código, nombre, símbolo y decimales. El sistema revisa el código (LOC-R01, LOC-R02) y los decimales (LOC-R04).
3. Edita el nombre, el símbolo o los decimales; el código no (LOC-R03). Los decimales cambian solo mientras ningún monto use la moneda (LOC-R05).
4. Exporta la lista a Excel con la misma búsqueda (LOC-R39).

**Si algo falla:** el diálogo lo dice y queda abierto con lo escrito (`CURRENCY_CONFLICT`, `CURRENCY_DECIMAL_PLACES_IN_USE`).
**Resultado:** la moneda queda disponible en los selectores de países y empresas.

### F2 · Registrar un país y su estructura

**Rol:** superadministrador. **Pantalla:** Catálogos › Países y la ficha del país (`/localization/countries/new` y `/localization/countries/{id}`).

1. **Alta** (`POST /countries`). Escribe los dos códigos ISO, el nombre, el código telefónico, la moneda sugerida, la zona horaria, el impuesto y su tasa, y si exige código postal. El sistema revisa los códigos (LOC-R08, LOC-R09), el código telefónico (LOC-R11), la zona horaria (LOC-R12), la tasa del impuesto (LOC-R13) y que la moneda esté activa (LOC-R06).
2. **Escalones.** Declara el primero por su nombre, después el siguiente, hasta cuatro; el número lo pone el sistema (LOC-R14, LOC-R15). Un escalón solo se renombra (LOC-R16).
3. **Divisiones.** Elige el escalón, busca la división superior entre las del escalón de arriba y escribe el código oficial y el nombre. El sistema revisa el escalón (LOC-R17), el código (LOC-R18) y la división superior (LOC-R20, LOC-R21, LOC-R22). El código se guarda limpio y en mayúsculas, sin compararlo con la forma del código oficial del país, y después queda fijo (LOC-R19).
4. **Documentos tributarios.** Crea cada tipo con su sigla, nombre, a quién aplica, longitud, dígito de control y si lleva solo dígitos (LOC-R55). El sistema revisa la sigla (LOC-R31) y la longitud (LOC-R34).

**Si algo falla:** el diálogo dice qué regla no se cumplió y nada se guarda.
**Resultado:** el país queda listo para registrar empresas en él. Para que una dirección pueda elegir distrito, además hacen falta sus divisiones (F6).

### F3 · Corregir los códigos ISO de un país

**Rol:** superadministrador. **Pantalla:** ficha del país (`PUT /countries/{id}`).

1. Mientras nada cuelga del país, corrige los códigos; el sistema revisa otra vez LOC-R08 y LOC-R09.
2. Con un escalón, una dirección, un tipo de documento o una tasa de cambio, los códigos quedan fijos (LOC-R10), y la ficha los muestra bloqueados. Una tasa cuenta porque su exportación nombra el país por su código: corregirlo cambiaría de qué país dice ser una tasa que ya movió montos.

**Si algo falla:** `COUNTRY_ISO_CODES_LOCKED`; como la ficha ya bloquea los campos, solo se ve en una carrera.
**Resultado:** los códigos corregidos. Dentro del sistema nada se rompe, porque las demás tablas apuntan al país por su número interno (§4.2).

### F4 · Retirar una moneda, una división o un tipo de documento

**Rol:** superadministrador. **Pantallas:** Monedas, y la ficha del país para divisiones y documentos.

1. Desactiva el registro; el sistema pregunta antes. Sigue en la lista, inactivo, y se puede volver a activar. Una moneda que es la funcional de una empresa activa no se desactiva: la API responde `CURRENCY_FUNCTIONAL_IN_USE` y la pantalla nombra esas empresas (LOC-R56).
2. Lo que ya lo usaba sigue válido: una dirección conserva su división, un país o una empresa su moneda y una empresa su tipo de documento (LOC-R06, LOC-R23, LOC-R36).

**Resultado:** el registro deja de ofrecerse en los formularios nuevos, y la API rechaza elegirlo como nuevo; para la moneda, con `CURRENCY_INACTIVE` (LOC-R06).

### F5 · Capturar una dirección desde su dueño

**Rol:** el que escribe al dueño. **Pantalla:** el diálogo del dueño —empresa, sede y ubicación en `organization`, proveedor en `procurement`—, con el campo de dirección que presta `localization`.

1. El país de la dirección es el del dueño; la persona no lo elige (LOC-R28).
2. La división es obligatoria cuando el país tiene sus divisiones cargadas, como Perú, y opcional en uno sin ellas, como Colombia y México (LOC-R41): basta una división del país, activa o no, para que toda dirección de ese país exija la suya. Se elige de arriba hacia abajo, entre las activas que cuelgan de lo elegido arriba, hasta el último escalón (LOC-R26). Si el formulario no pudo leer las reglas del país, deja guardar los demás datos del dueño mientras la dirección no cambie. Una dirección vacía del todo sigue permitida si el dueño no la exige.
3. La calle es obligatoria en cuanto se escribe algo (LOC-R24); el código postal, solo en los países que lo exigen, como México (LOC-R27).
4. Al cambiar la dirección de un dueño ya guardado, el diálogo pregunta si es una corrección o una mudanza (LOC-R30) y la guarda por el subrecurso de dirección del dueño, aparte de sus demás datos (convenciones §3.3). La primera dirección se registra sin preguntar. Quitar la dirección no se permite: solo corregirla o mudarla.
5. Al editar un dueño, el formulario reconstruye la cadena de su división (LIMA › LIMA › CHORRILLOS). La división que ya tenía la dirección se acepta aunque se haya desactivado después; una que se elige ahora tiene que estar activa (LOC-R26).

**Si algo falla:** nada se guarda, y el formulario dice qué falta o, desde el backend, el código `ADDRESS_*` de la regla rota (convenciones §3.3).
**Resultado:** el dueño guarda su dirección. Al registrar el dueño, la dirección va en su misma transacción: si algo falla después, tampoco se guarda. Al editarlo, la dirección se guarda por su subrecurso antes que los demás datos, en otra petición; si después falla la edición del dueño, la dirección ya quedó guardada.

### F6 · Cargar el ubigeo

La lista oficial de Perú (ubigeo del INEI, edición 2022: 25 departamentos, 196 provincias y 1 891 distritos, todos activos) llega completa con la carga inicial del esquema (§4.5, D-2; procesos, P1 paso 1). La genera `scripts/ubigeo` del backend desde el archivo tal como lo publica el INEI, que se conserva ahí para compararlo con una edición nueva. Los nombres quedan como los publica el INEI —en mayúsculas, sin tildes y con la Ñ— y así se muestran (`LIMA › LIMA › CHORRILLOS`).

Una edición nueva no reemplaza esa carga. Un distrito que una ley crea entra activo con su propia migración en cuanto el INEI o SUNAT publican su código; el distrito del que se separó sigue activo, y los que se fusionan se desactivan (D-77). La lista oficial se carga solo por migración: la aplicación nunca la vuelve a cargar (D-77).

### F7 · Registrar y corregir un tipo de cambio

**Rol:** registra quien tiene `catalogos.registrar_tipo_cambio` y corrige quien tiene `catalogos.corregir_tipo_cambio`: con la semilla, solo el superadministrador; otra persona, como la de Contabilidad que carga las tasas, los recibe por un rol propio de alcance sistema (D-149, D-150; LOC-R38). **Pantalla:** Catálogos › Tipos de cambio.

1. **La lista.** Empieza en Perú, con sus tasas del día más reciente al más antiguo, y se filtra por país, moneda de origen, tipo y período. Cada tasa muestra su última corrección: cuándo y por quién (LOC-R47). Se exporta a Excel sin quien corrigió (LOC-R52).
2. **Registrar** (`POST /exchange-rates`) el país, las dos monedas, la fecha, el tipo, la tasa y la fuente. El sistema revisa, en este orden, la forma de cada campo (LOC-R43, LOC-R44), que el país y las monedas existan, que las monedas sean distintas y estén activas (LOC-R43, LOC-R06), la fecha (LOC-R48) y, con la serie de la tasa bloqueada (LOC-R51), que esa tasa no exista ya (LOC-R42) y cuánto se aparta de la anterior (LOC-R46).
3. **Un salto grande.** Si la tasa se aparta de la anterior de su serie más que el umbral, el backend responde `EXCHANGERATE_LARGE_CHANGE_UNCONFIRMED` con la anterior y la pantalla pregunta si es correcta: revisarla vuelve al diálogo con lo escrito, sin guardar nada; confirmarla manda el mismo pedido otra vez, confirmado (LOC-R46).
4. **Corregir** (`PUT /exchange-rates/{id}`) la tasa, la fuente o las dos, con un motivo; una tasa del día equivocado es otra tasa, que se registra aparte (LOC-R47). Si otra corrección guardó la tasa después de abrirla, nada se guarda y la lista se vuelve a leer. Un salto grande pregunta igual que en el alta.
5. **La bitácora.** Cada campo corregido queda en Herramientas › Bitácora de cambios como un cambio delicado y sin empresa (§13.1, LOC-R47, LOC-R50).

**Si algo falla:** el diálogo lo dice y queda abierto con lo escrito (`EXCHANGERATE_CONFLICT`, `EXCHANGERATE_SAME_CURRENCIES`, `CURRENCY_INACTIVE`, `EXCHANGERATE_DATE_TOO_LATE`, `EXCHANGERATE_OUTDATED`, o `403` sin el permiso).
**Resultado:** la tasa queda en la lista de su país, para los documentos de su día (sección 5).

---

## 4. Reglas de negocio

Capas y marcas según el [README de esta carpeta](README.md).

| Id | Regla | Fuente | Capa | Prueba | Estado |
|---|---|---|---|---|---|
| LOC-R01 | El código de una moneda son tres letras de una moneda real de ISO 4217 | §4.1, §2.4 | Base (solo la forma), Dominio, Servicio, Frontend | `IsoCurrencyCodeTests`, `CurrencyTest`, `CurrenciesControllerTests` | ✅ |
| LOC-R02 | Dos monedas no tienen el mismo código | §4.1 | Base, Servicio | `CurrencyCommandServiceImplTest`, `CurrenciesControllerTests`, `LocalizationRacedDuplicatesTests` | ✅ |
| LOC-R03 | El código de una moneda no se edita nunca | §2.4, D-48 | Dominio, Frontend | `CurrencyTest` | ✅ |
| LOC-R04 | Una moneda tiene de 0 a 2 decimales, la escala con que se guardan todos los montos: así ningún monto en una moneda se redondea en silencio al guardarse | §4.1, D-146 | Base, Dominio, Servicio, Frontend | `CurrencyTest`, `CurrenciesControllerTests`, `CurrencyDecimalPlacesMigrationTests`, `currency-form-dialog.spec.ts` | ✅ |
| LOC-R05 | Los decimales quedan fijos desde el primer monto que usa la moneda; antes se corrigen. Cuenta cualquier orden de compra, factura o pago a proveedor en esa moneda, de cualquier empresa y en cualquier estado, también anulado, y el costo de un equipo de una unidad; los fondos no tienen moneda. El nombre y el símbolo se corrigen siempre | §4.1, D-138 | Dominio, Servicio, Frontend | `CurrencyTest`, `CurrencyCommandServiceImplTest`, `CurrencyDecimalPlacesIntegrationTests`, `CurrencyDecimalPlacesLockTests` (`procurement`), `CurrencyUsageWiringTests`, `currencies.store.spec.ts`, `e2e/currencies.spec.ts` | ✅ |
| LOC-R06 | Una moneda inactiva no se usa en operaciones nuevas; el país que ya la tenía la conserva. Una empresa inactiva no retiene la moneda: la moneda se puede desactivar. Esa empresa no se reactiva mientras su moneda siga inactiva (`422 COMPANY_FUNCTIONAL_CURRENCY_INACTIVE`, D-376). Una empresa activa que la recibió antes de D-370 la conserva (LOC-R56) | §4.1, D-370, D-376 | Dominio, Servicio, Frontend | `CountryCommandServiceImplTest`, `CountriesControllerTests`, `FunctionalCurrencyTests`, `CompanyCommandServiceImplTests`, `CompaniesControllerTests`, `PurchaseOrdersIntegrationTests`, `ExchangeRateTests`, `ExchangeRatesIntegrationTests`, `ExchangeRateLockTests`, `register-exchange-rate-dialog.spec.ts`, `e2e/country-profile.spec.ts` | ✅ |
| LOC-R07 | Una moneda, un país, una división, un tipo de documento o una tasa de cambio no se borran (LOC-R49) | §4.1, §4.5, §4.7, §4.8 | Base, Servicio | `CurrencyAuditTests`, `GeoDivisionCommandServiceImplTests`, `TaxIdTypeAuditTests`, `LocalizationRowsAreNeverDeletedTests` | ✅ |
| LOC-R08 | Los dos códigos ISO de un país nombran un mismo país de ISO 3166 | §4.2, D-47 | Base (solo la forma), Dominio, Servicio, Frontend | `IsoCountryCodesTests`, `CountryTest`, `CountryCommandServiceImplTest`, `CountriesControllerTests` | ✅ |
| LOC-R09 | Dos países no comparten código ISO de dos ni de tres letras | §4.2 | Base, Servicio | `CountryCommandServiceImplTest`, `CountriesControllerTests`, `LocalizationRacedDuplicatesTests` | ✅ |
| LOC-R10 | Los códigos ISO se corrigen solo mientras el país no tenga escalones, direcciones, tipos de documento ni tasas de cambio (D-155). Las direcciones las cuenta cada dueño, por el puerto `CountryAddressUsage` (D-305) | §4.2, §4.8, D-47, D-155 | Dominio, Servicio, Frontend | `CountryIsoCodesPolicyTests`, `CountryCommandServiceImplTest`, `CountryAddressUsageWiringTests`, `CountryAddressUsageIsolationIntegrationTests`, `CountryIsoCodesAcrossCompaniesTests`, `CountriesControllerTests`, `ExchangeRatesIntegrationTests`, `e2e/country-profile.spec.ts` | ✅ |
| LOC-R11 | El código telefónico es `+` seguido de 1 a 5 dígitos | §4.2 | Base, Dominio, Servicio, Frontend | `CountryTest` | ✅ |
| LOC-R12 | La zona horaria del país es el nombre IANA de una región, de la forma Área/Lugar: no un desfase fijo (`Etc/GMT+5`, `UTC`) ni un alias sin continente (`US/Eastern`) | §4.2, §2.6, D-40 | Dominio, Servicio, Frontend | `RegionTimezoneTests`, `CountryTest`, `CountriesControllerTests` | ✅ |
| LOC-R13 | La tasa del impuesto va de 0 a 1, con hasta cuatro decimales | §4.2 | Base, Dominio, Servicio, Frontend | `CountryTest`, `CountriesControllerTests` | ✅ |
| LOC-R14 | Un país declara de 1 a 4 escalones | §4.4 | Base, Dominio, Servicio | `CountryTest`, `GeoDivisionLevelAuditTests`, `GeoDivisionLevelsControllerTests` | ✅ |
| LOC-R15 | Los escalones se declaran en orden, sin saltos: el siguiente es siempre el que sigue al último | §4.4, D-45 | Dominio, Servicio | `CountryTest`, `GeoDivisionLevelsControllerTests`, `CountryLockTests` | ✅ |
| LOC-R16 | Un escalón no se borra ni se retira; solo se renombra | §4.4, D-45 | Dominio, Servicio, Frontend | `GeoDivisionLevelsControllerTests` | ✅ |
| LOC-R17 | Una división va en un escalón que su país declaró | §4.5 | Base, Servicio | `GeoDivisionCommandServiceImplTests`, `GeoDivisionsControllerTests` | ✅ |
| LOC-R18 | El código oficial de una división no se repite en el país; se guarda en mayúsculas y sin guiones, espacios ni puntos, así `t-2`, `T 2` y `T2` son el mismo código | §4.5, §2.2 | Base, Dominio, Servicio, Frontend | `GeoDivisionCodeTests`, `TextIdentifierTest`, `TextIdentifiersMigrationTests`, `GeoDivisionCommandServiceImplTests`, `GeoDivisionsControllerTests`, `LocalizationRacedDuplicatesTests` | ✅ |
| LOC-R19 | El código, el escalón, la división superior y el país de una división no cambian | §2.4, §4.5 | Dominio, Servicio | No hace falta: la API no recibe esos campos al editar | ✅ |
| LOC-R20 | Solo las divisiones del escalón 1 no tienen división superior | §4.5 | Base, Dominio, Servicio | `GeoDivisionTests`, `GeoDivisionCommandServiceImplTests` | ✅ |
| LOC-R21 | La división superior es del mismo país | §4.5 | Base, Servicio | `GeoDivisionCommandServiceImplTests`, `SameCountryReferencesMigrationTests` | ✅ |
| LOC-R22 | La división superior es del escalón inmediato superior: un distrito no cuelga directo del departamento | §4.5, D-54 | Base, Servicio, Frontend | `GeoDivisionParentLevelMigrationTests`, `GeoDivisionCommandServiceImplTests`, `GeoDivisionsControllerTests`, `HierarchyTierTests` | ✅ |
| LOC-R23 | Una división retirada se desactiva y sigue existiendo | §4.5 | Dominio | `GeoDivisionCommandServiceImplTests`, `GeoDivisionsControllerTests` | ✅ |
| LOC-R24 | Toda dirección tiene calle | §4.6 | Base, Dominio, Frontend | `AddressTests`, `address-fields.spec.ts` | ✅ |
| LOC-R25 | La división de una dirección es del mismo país que la dirección | §4.6 | Base, Dominio, Servicio | `AddressDivisionPolicyTests`, `SameCountryReferencesMigrationTests` | ✅ |
| LOC-R26 | La división de una dirección es del escalón más bajo del país, y está activa si se elige ahora; la que la dirección ya tenía se conserva aunque se haya desactivado | §4.6 | Dominio, Servicio, Frontend | `AddressDivisionPolicyTests`, `AddressPlaceQueryServiceImplTests`, `address-fields.spec.ts`, `address-options.store.spec.ts`, `e2e/companies.spec.ts` | ✅ |
| LOC-R27 | El código postal es obligatorio en los países que lo exigen | §4.2, §4.6 | Servicio, Frontend | `AddressPlaceQueryServiceImplTests`, `address-fields.spec.ts` | ✅ |
| LOC-R28 | La dirección está en el país de su dueño; quien la escribe no elige el país | §4.6 | Base (la división, del país de la fila), Servicio | `LocalizationContextFacadeImplTest`, `ExternalLocalizationServiceTests`, `BranchesIntegrationTests`, `SameCountryReferencesMigrationTests`, `CompanyFiscalAddressConstraintTests`, `ProcurementAddressColumnsMigrationTests`, `LocationCommandServiceImplTests` | ✅ |
| LOC-R29 | Una dirección no se comparte: cada dueño la guarda en su propia fila, como un valor | §4.6, D-305 | Base (las columnas del dueño), Dominio | `OwnerAddressWritesIntegrationTests`, `AddressTests` (de `organization` y de `procurement`), `BranchConstraintTests`, `CompanyFiscalAddressConstraintTests`, `ProcurementAddressColumnsMigrationTests` | ✅ |
| LOC-R30 | Corregir y mudarse reescriben la dirección en la fila de su dueño, y su bitácora guarda la anterior, la nueva y el motivo `correccion` o `mudanza`; pedir la que ya tiene no cambia nada | §4.6, §13.1, D-8, D-79, D-305 | Servicio, Frontend | `OwnerAddressWritesIntegrationTests`, `BranchesIntegrationTests`, `CompaniesControllerTests`, `LocationsIntegrationTests`, `SuppliersIntegrationTests`, `BranchCommandServiceImplTests`, `location-form-dialog.spec.ts`, `e2e/locations.spec.ts` | ✅ |
| LOC-R31 | La sigla de un tipo de documento no se repite en el país | §4.7 | Base, Servicio | `TaxIdTypeCommandServiceImplTests`, `TaxIdTypesControllerTests` | ✅ |
| LOC-R32 | La sigla y el país de un tipo de documento no se editan | §4.7 | Dominio, Frontend | `TaxIdTypeTests`, `TaxIdTypesControllerTests` | ✅ |
| LOC-R33 | Un tipo aplica a empresa, persona o ambos, y solo se usa para lo que aplica: una empresa no se registra con un DNI | §4.7 | Base, Dominio; el uso, Servicio de `organization` | `TaxIdApplicabilityTests`, `TaxIdTypeRulesTests` | ✅ |
| LOC-R34 | Cuando el tipo declara una longitud, va de 1 a 20 —lo que caben las columnas que guardan los números— y el número, ya normalizado, tiene exactamente esa longitud | §4.7, D-78 | Base, Dominio, Servicio, Frontend | `TaxIdTypeTests`, `TaxIdTypeLengthMigrationTests`, `TaxIdTypesControllerTests`, `TaxIdTypeRulesTests` | ✅ |
| LOC-R35 | Cuando el tipo tiene dígito de control, el número lo cumple. Se verifica al crear el registro y cuando cambian el número o el tipo; un número ya guardado sigue siendo válido, salvo en la edición de un colaborador, que lo revisa siempre (D-373) | §4.7, D-75, D-373 | Dominio; el uso, Servicio de `organization`; Frontend | `TaxIdCheckDigitPolicyTests`, `LocalizationContextFacadeImplTest`, `PeruTaxIdTypesMigrationTests`, `TaxIdTypeRulesTests`, `CompanyCommandServiceImplTests`, `EmployeeCommandServiceImplTests`, `tax-id-check-digit.spec.ts` | ✅ |
| LOC-R36 | Un tipo de documento inactivo no se elige en registros nuevos; quien ya lo usa sigue válido | §4.7 | Dominio; el uso, Servicio de `organization`; Frontend | `TaxIdTypeRulesTests`, `TaxIdTypesControllerTests`, `EmployeeCommandServiceImplTests`, `employee-form-dialog.spec.ts` | ✅ |
| LOC-R37 | Quien usa un tipo de documento es de su mismo país | §4.7 | Base (empresas), Servicio de `organization` | `TaxIdTypeRulesTests`, `SameCountryReferencesMigrationTests` | ✅ |
| LOC-R38 | Los catálogos los lee quien tiene `catalogos.ver` por un rol vigente, y los crea, corrige o desactiva quien tiene el permiso de esa operación (D-130); la semilla da la lectura a los ocho roles del sistema y las escrituras solo al superadministrador (D-43). Las tasas de cambio se registran con `catalogos.registrar_tipo_cambio` y se corrigen con `catalogos.corregir_tipo_cambio` (D-149); como toda escritura de un catálogo general, esos permisos solo se marcan en roles de alcance sistema (D-150; [iam.md](iam.md), IAM-R80). Un rol propio sin el permiso recibe `403`, también con sesión y rol, y un permiso desmarcado del rol deja de valer en la petición siguiente. Las pantallas también piden la lectura: se abren solo con `catalogos.ver`, y el alta de un país además con `catalogos.crear_paises` | §5.6, D-43, D-95, D-130, D-141, D-149, D-150 | Servicio, Frontend | `LocalizationReadAccessTests`, `LocalizationPermissionIntegrationTests`, los `*ControllerTests`, `ExchangeRatesIntegrationTests`, `ExchangeRateCorrectionsIntegrationTests`, `localization.routes.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R39 | Un archivo exportado lleva códigos y nombres, nunca el número interno ni el `public_id` | §2.4, D-51 | Servicio | `CurrenciesControllerTests`, `CountriesControllerTests`, `GeoDivisionsControllerTests`, `TaxIdTypesControllerTests`, `ExchangeRatesIntegrationTests`, `e2e/exports.spec.ts` | ✅ |
| LOC-R40 | Las cinco tablas de catálogos —`currencies`, `countries`, `geo_division_levels`, `geo_divisions` y `tax_id_types`— registran cuándo se creó y cambió cada fila, sin autor. `exchange_rates` registra además quién registró cada tasa y quién la corrigió por última vez, que su pantalla muestra (§4.8, D-149) | D-42, §4.8 | Base, Servicio | Los cinco `*AuditTests`, `ExchangeRateAuditTests`, `ExchangeRatesIntegrationTests` | ✅ |
| LOC-R41 | Una dirección tiene su división cuando su país tiene divisiones cargadas; solo puede faltar en un país sin ellas | §4.6, D-53 | Servicio, Frontend | `AddressPlaceQueryServiceImplTests`, `CompaniesControllerTests`, `address-fields.spec.ts`, `address-options.store.spec.ts`, `e2e/companies.spec.ts`, `e2e/locations.spec.ts` | ✅ |
| LOC-R42 | El país, las dos monedas, el tipo y el día de una tasa no se repiten: una tasa de compra y una de venta del mismo día son dos tasas | §4.8, D-148 | Base, Dominio, Servicio, Frontend | `ExchangeRateTests`, `ExchangeRatesIntegrationTests`, `ExchangeRateRacedDuplicateTests`, `register-exchange-rate-dialog.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R43 | Una tasa convierte una moneda en otra distinta, es mayor que cero, y su tipo y su fuente son de listas cerradas: `compra`, `venta` u `oficial`; `SBS`, `BCRP`, `BANREP` o `BANXICO`. No hay fuente `manual`: quién registró la tasa lo dice su autor (LOC-R40) | §4.8, D-148 | Base, Dominio, Servicio, Frontend | `ExchangeRateTests`, `ExchangeRatesIntegrationTests`, `ExchangeRateCorrectionsIntegrationTests`, `register-exchange-rate-dialog.spec.ts` | ✅ |
| LOC-R44 | Una tasa tiene a lo sumo seis decimales y es menor que 1 000 000, lo que guarda su columna, la misma precisión que la tasa de facturas, notas y pagos. No es un monto: no lleva moneda propia, y `3.750000` y `3.75` son la misma tasa | §4.8, D-146 | Base, Dominio, Servicio, Frontend | `ExchangeRateTests`, `ExchangeRatesIntegrationTests`, `register-exchange-rate-dialog.spec.ts`, `exchange-rates-view.spec.ts`, `change-logs-view.spec.ts` | ✅ |
| LOC-R45 | Una tasa la registra a mano, cuando un documento la necesita, quien tiene `catalogos.registrar_tipo_cambio`; no hay que cargar una cada día. Su autor es la cuenta de la sesión | §4.8, D-42, D-148, D-149 | Servicio, Frontend | `ExchangeRatesIntegrationTests`, `PermissionsMigrationTests`, `exchange-rates-view.spec.ts`, `register-exchange-rate-dialog.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R46 | Una tasa que se aparta de la anterior de su serie —el mismo país, par y tipo— más que el umbral pide confirmación antes de guardarse, al registrarla y al corregirla. La anterior es la más reciente de un día anterior al suyo, así que una tasa nunca se compara consigo misma, y sin anterior no hay nada que confirmar. El umbral es configuración, 3 % por omisión, y un cambio de exactamente el umbral no pregunta | §4.8, D-148 | Dominio, Servicio, Frontend | `ExchangeRateTests`, `ExchangeRatesIntegrationTests`, `ExchangeRateCorrectionsIntegrationTests`, `large-rate-change-question.spec.ts`, `exchange-rates.store.spec.ts`, `register-exchange-rate-dialog.spec.ts`, `correct-exchange-rate-dialog.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R47 | Corregir una tasa es un cambio delicado: lo hace quien tiene `catalogos.corregir_tipo_cambio`, con un motivo de 1 a 500 caracteres, y cambia solo la tasa y su fuente, nunca el país, el par, el tipo ni el día. Cada campo que cambia deja su fila en la bitácora, con el valor anterior, el nuevo y el motivo, en la misma transacción; sin sus filas la corrección no se guarda. Una corrección sobre un guardado posterior al que se abrió se rechaza, y una que no cambia nada no escribe nada. La lista muestra la última corrección de cada tasa: cuándo y por quién | §4.8, §13.1, D-149 | Dominio, Servicio, Frontend | `ExchangeRateTests`, `ExchangeRateCorrectionsIntegrationTests`, `ExchangeRateAuditTests`, `ExchangeRateLockTests`, `ExchangeRateQueryServiceImplTests`, `correct-exchange-rate-dialog.spec.ts`, `exchange-rates.store.spec.ts`, `change-logs-view.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R48 | La fecha de una tasa no pasa de mañana en la zona horaria de su país: la tasa de un día se conoce desde la tarde anterior, y un año mal escrito, como 2062, no queda registrado. La corrección no cambia la fecha | §4.8, D-156 | Dominio, Servicio, Frontend | `ExchangeRateTests`, `ExchangeRatesIntegrationTests`, `register-exchange-rate-dialog.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R49 | Una tasa no se borra ni se desactiva: no tiene estado, y lo que se escribió mal se corrige en su fila, con su motivo (LOC-R47) | §4.8, D-149 | Base, Servicio, Frontend | `LocalizationRowsAreNeverDeletedTests`, `NoDeleteEndpointsTests` | ✅ |
| LOC-R50 | Las tasas son un catálogo general: no llevan empresa ni Row Level Security, cada tasa sirve a todas las empresas de su país, y la lee cualquiera con `catalogos.ver`, con cualquier alcance. Sus filas de la bitácora no llevan empresa, así que solo las ve quien tiene `bitacora.ver` sobre todas las empresas | §2.5, §4.8, §13.1, D-148, D-149 | Base, Servicio, Frontend | `ExchangeRatesIntegrationTests`, `ExchangeRateCorrectionsIntegrationTests` | ✅ |
| LOC-R51 | Las escrituras de una misma serie van de a una: un registro de un día y la corrección del día anterior, o dos registros de días seguidos, no se cruzan, así que ninguno se salta la confirmación comparando con una tasa que otro está cambiando. Un registro lee sus dos monedas en modo compartido, así que una moneda que se desactiva a la vez espera o se ve | §4.8, D-148 | Servicio | `ExchangeRateLockTests` | ✅ |
| LOC-R52 | La exportación de las tasas lleva el país, las dos monedas, la fecha, el tipo, la tasa y la fuente, con sus códigos y nunca el número interno ni el `public_id`, y nunca quién corrigió una tasa: el archivo lo comparten todos los que tienen `catalogos.ver`, y el nombre de quien corrigió se resuelve entre los colaboradores que ve cada uno | §2.4, §4.8, D-51, D-106 | Servicio, Frontend | `ExchangeRatesIntegrationTests`, `ExchangeRateQueryServiceImplTests`, `exchange-rates-api-endpoint.spec.ts`, `exchange-rates-view.spec.ts`, `e2e/exchange-rates.spec.ts` | ✅ |
| LOC-R53 | Cada país dice qué tipo de tasa propone para sus compras: Perú, `venta`; los demás, también uno nuevo, `oficial`. La API no lo edita | D-152, D-181 | Base, Dominio, Servicio | `CountriesControllerTests` | ✅ |
| LOC-R54 | La fachada da la tasa vigente de un día: la más reciente de ese día o anterior | D-151 | Servicio | `LocalizationContextFacadeImplTest` | ✅ |
| LOC-R55 | Un tipo de documento dice si sus números llevan solo dígitos, del 0 al 9. Cuando lo marca, el número normalizado no tiene otro carácter; se verifica al crear el registro y cuando cambian el número o el tipo, y un número ya guardado sigue siendo válido, salvo en la edición de un colaborador, que lo revisa siempre (D-373) | §4.7, D-365, D-373 | Base, Dominio; el uso, Servicio de `organization` y de `procurement`; Frontend | `TaxIdTypeTests`, `TaxIdTypeDigitsOnlyMigrationTests`, `TaxIdTypeRulesTests`, `EmployeeCommandServiceImplTests`, `CompanyCommandServiceImplTests`, `tax-id-digits.spec.ts`, `employee-data-form.spec.ts` | ✅ |
| LOC-R56 | Una moneda no se desactiva mientras sea la funcional de una empresa activa: `422 CURRENCY_FUNCTIONAL_IN_USE`, con los nombres de esas empresas en `context.companies`, sin guardar. Lo sabe por el puerto `FunctionalCurrencyHolders` (sección 5), con la moneda bloqueada y el alcance `SYSTEM`; una empresa inactiva no cuenta | §4.1, D-370 | Servicio, Frontend | `CurrencyCommandServiceImplTest`, `FunctionalCurrencyHoldersWiringTests`, `CurrenciesControllerTests`, `currencies.store.spec.ts`, `currencies-view.spec.ts` | ✅ |

---

## 5. Relación con otros contextos

**Lo que publica para `reporting`** (D-304): las vistas `report_countries` (la zona horaria de cada país) y `report_currencies` (el código ISO de cada moneda). Una vista no se cambia ni se quita sin cambiar con ella la consulta de `reporting`; una columna de sus tablas, sí, mientras la vista siga diciendo lo mismo. `ReportViewsMigrationTests` y `ReportsIntegrationTests` la prueban.

`localization` no depende de ningún contexto de negocio: sus cinco exportaciones —monedas, países, divisiones, tipos de documento y tasas— las pide al módulo `documents` (D-125), la corrección de una tasa la anota en la bitácora del módulo `audit` (D-262), y la versión de sus datos sale de los contadores de `data_versions` (D-128). Los demás lo usan por su fachada, nunca por sus tablas (§3).

**La fachada `LocalizationContextFacade`** (detalle en mapa §5.1). La usan `organization`, `procurement` y `fleet`.

| Miembro | Para qué | Quién lo usa |
|---|---|---|
| `fetchCurrencySummaryByIsoCode` | Una moneda por su código ISO (D-13), con si está activa | `organization` (la moneda funcional), `procurement` (filtros y la moneda de una nota de crédito) |
| `fetchCurrencySummaryByIsoCodeForShare` | La moneda de un registro que escribe un monto en ella, leída en modo compartido hasta el fin de la transacción de quien llama: su estado y sus decimales no cambian entre la revisión y la escritura (LOC-R05, LOC-R06) | `procurement` (órdenes, facturas, pagos, carga inicial), `fleet` (el costo de un equipo), `organization` (una cuenta bancaria, y la moneda funcional en el alta, la edición y la reactivación de una empresa) |
| `fetchCurrencySummariesByIds` | Monedas en lote, con código, símbolo, decimales y estado | `organization`, `procurement`, `fleet` |
| `fetchEffectiveRate` | La tasa vigente de un país, un par y un tipo en un día, con su día (LOC-R54) | `procurement`: facturas y pagos |
| `fetchCountrySummaryByPublicId`, `fetchCountrySummaryByIsoAlpha2` | Un país por su identificador público o por su código de dos letras (D-13) | `organization` (el alta y el filtro de empresas), `fleet` (el país de un tipo de documento del vehículo) |
| `fetchCountrySummariesByIds` | Países en lote, con su zona horaria, la tasa de su impuesto y el tipo de tasa de sus compras (LOC-R53) | `organization` (también el «hoy» de un colaborador sin sede y la zona de cada empresa en `/me`), `procurement`, `fleet` |
| `fetchTaxIdTypeSummaryByPublicId`, `fetchTaxIdTypeSummariesByIds` | El tipo de documento de un registro, con sus reglas (LOC-R33 a LOC-R37), y los de una lista | `organization` (empresas, colaboradores), `procurement` (proveedores, plantillas) |
| `verifyTaxIdCheckDigit` | El dígito de control de un número: válido, inválido, no aplica o no verificado (LOC-R35) | `organization`, `procurement` |
| `placeAddress` | Revisar el lugar de una dirección antes de que su dueño la escriba: la división, del país y del escalón más bajo, activa si se elige ahora, y el código postal donde el país lo exige; devuelve el país y la división aceptados, sin guardar nada (LOC-R26 a LOC-R28, LOC-R41; D-305) | `organization` (empresas, sedes, ubicaciones), `procurement` (proveedores) |
| `fetchAddressPlaces` | El nombre del país y de la división de las direcciones de una lista, en dos lecturas, aunque la división se haya desactivado (D-305) | `organization`, `procurement` (también la bitácora de cada cambio y el PDF de la orden) |
| `fetchDataVersion` | La versión de los datos de `localization` que muestra una exportación de quien llama (D-128) | `organization`, `procurement`, `fleet` |

**El puerto `CurrencyUsage`** (LOC-R05). `localization` pregunta a cada contexto que guarda montos si alguno de sus registros usa una moneda, en cualquier empresa, y lo recibe sin depender de él: la dependencia va de quien implementa hacia `localization` (mapa §6.6). Lo implementan `procurement`, con sus órdenes, sus facturas y sus pagos, de cualquier estado, también anulados. La nota de crédito no lo necesita: descuenta solo facturas de su moneda (`CREDITNOTE_INVOICE_MISMATCH`), que ya la fijan. Un contexto que guarde montos lo implementa; la instalación de un equipo de `fleet` no guarda costo (D-339).

**El puerto `CountryAddressUsage`** (LOC-R10, D-305). Antes de corregir los códigos ISO de un país, `localization` pregunta a cada contexto que guarda direcciones si alguna está en ese país, en cualquier empresa, con el alcance `SYSTEM`, y recibe solo los países que tienen alguna. Lo implementan `organization`, con el domicilio fiscal de las empresas y la dirección de las sedes y las ubicaciones, y `procurement`, con el domicilio de los proveedores y la copia del emisor de las plantillas. Un adaptador que faltara dejaría corregibles los códigos de un país con direcciones sin que nada fallara, así que `CountryAddressUsageWiringTests` nombra a los dos.

**El puerto `FunctionalCurrencyHolders`** (LOC-R56, D-370). Antes de desactivar una moneda activa, `localization` pregunta a cada contexto que guarda empresas qué empresas activas la tienen como funcional, con la moneda bloqueada y el alcance `SYSTEM`, y recibe sus nombres comerciales en orden alfabético. Lo implementa `organization` (`OrganizationFunctionalCurrencyHoldersAdapter`); el alta, la edición y la reactivación de una empresa leen su moneda en modo compartido, así que ninguna se cuela entre la pregunta y la desactivación, y una empresa inactiva no se reactiva con su moneda inactiva (D-376). `FunctionalCurrencyHoldersWiringTests` nombra el adaptador.

**La tasa de un documento** (D-151, D-152). La factura de compra y el pago a proveedor proponen la tasa del país de su empresa, del tipo que ese país usa para sus compras (LOC-R53), la más reciente de la fecha del documento o anterior (LOC-R54), y la copian; la nota de crédito copia la de la factura que descuenta. Si en un día hábil falta la tasa de la fecha del documento, el formulario lo avisa y abre ahí el registro de la tasa, con las reglas de F7.

**La bitácora.** La corrección de una tasa escribe en la bitácora de `audit` (`audit::acl`, D-262), y la lista nombra a quien corrigió por el puerto `AuditActorLookupPort` de `audit`, que implementa `iam`, entre los colaboradores que ve quien lee, sin que `localization` dependa de `iam` ni de `organization`. Declara a la bitácora la tasa y la fuente, los campos que escribe en ella, por `ChangeLogFieldsPort` (`LocalizationChangeLogFieldsAdapter`, D-359). Y le da el nombre legible de cada tasa por `ChangeLogRecordLabelsPort` (`LocalizationChangeLogRecordLabelsAdapter`): su par de monedas, por sus códigos ISO, y su día, como `USD → PEN · 30/11/2026`. Lee con el alcance de quien consulta, sin elevarlo: una tasa cuyas monedas no se leen queda sin nombre (D-363; AUD-R17, en [audit.md](audit.md)).

**Frontend.** `LocalizationFacade` ofrece a los demás contextos opciones mínimas de países, monedas y tipos de documento; la tasa propuesta de un documento; el registro de una tasa que falta, con el diálogo de F7 en modo fijo —el país, el par, el tipo y el día vienen dados, y solo se escriben la tasa y la fuente— (`registerFixedRate`); y el mismo cálculo del dígito de control que el backend, para avisar antes de enviar (LOC-R35). La opción de un tipo de documento lleva `digitsOnly`, y `digitsOnlyHolds` dice si un número cumple con un tipo que lleva solo dígitos (LOC-R55). Presta una sola pieza de pantalla, el campo de dirección (`mm-address-fields`), que produce su valor; guardarla le toca al dueño (empresa, sede, ubicación y proveedor).

**Sin uso.** `vehiclecatalog` no depende de `localization`. Los fondos de `funds` no tienen moneda (§12.1).
