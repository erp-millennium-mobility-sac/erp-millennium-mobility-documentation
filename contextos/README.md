# Contextos — ERP Millennium Mobility

**Fuente:** diccionario de datos, [mapa de contextos](../mapa-de-contextos-millennium-mobility.md), [convenciones de la API](../convenciones-de-la-api-millennium-mobility.md), [procesos y pantallas](../procesos-y-pantallas-millennium-mobility.md) y el código. Si un documento de esta carpeta y el diccionario no coinciden, manda el diccionario.

Los demás documentos están ordenados por tema: los datos (diccionario), la API (convenciones), las fronteras (mapa), los procesos de negocio y las pantallas (procesos y pantallas).

**Esta carpeta tiene un documento por módulo, no por contexto.** Cada uno explica un módulo a nivel de negocio. Los contextos delimitados son los del [mapa de contextos](../mapa-de-contextos-millennium-mobility.md), que es su única fuente (§1, D-310), y cada uno agrupa uno o más módulos. Hoy son ocho: Flota (`fleet` y `vehiclecatalog`), Monitoreo (`equipment`), Compras y cuentas por pagar (`procurement`), Financiamiento (`financing`), Organización (`organization`), Identidad y acceso (`iam`), Localización (`localization`) y Reportes (`reporting`). Comercial está confirmado y pendiente de requisitos, y no tiene módulo ni documento (D-315). `notifications`, `audit`, `imports` y `documents` son mecanismos de la plataforma, no contextos. Estos documentos, como el diccionario, llaman contexto a cada módulo.

Cada documento dice qué es, cómo vive cada agregado, qué hace cada persona y qué reglas lo gobiernan. Cada hecho vive en un solo lugar:

| Hecho | Dónde vive |
|---|---|
| Los datos y las decisiones | El diccionario |
| El contrato de la API: las rutas, los errores y las exportaciones | Las convenciones: §2.2, §7.2 y §8.1 |
| La pantalla | Procesos y pantallas, y el `DESIGN.md` del frontend |
| Los bloqueos y la escritura, con el orden de los candados | Los [patrones de persistencia](../patrones-de-persistencia-millennium-mobility.md) |
| El comportamiento de un módulo | Su documento, en esta carpeta |
| Qué contexto forma cada módulo y cómo se relacionan los contextos | El [mapa de contextos](../mapa-de-contextos-millennium-mobility.md), §1 y §4 |

| Documento | Módulo |
|---|---|
| [localization.md](localization.md) | `localization`: monedas, países con su estructura territorial, divisiones y ubigeo, direcciones, tipos de documento tributario y tasas de cambio |
| [iam.md](iam.md) | `iam`: cuentas, roles, permisos y sesiones; dar acceso con su código de activación, bloqueos y el enlace para restablecer la contraseña |
| [organization.md](organization.md) | `organization`: empresas, marcas comerciales, sedes, ubicaciones, cuentas bancarias y colaboradores con su historial de ingresos |
| [vehiclecatalog.md](vehiclecatalog.md) | `vehiclecatalog`: tipos de vehículo, marcas y modelos, y colores |
| [equipment.md](equipment.md) | `equipment`: los tipos, las marcas y los modelos de equipamiento, con los tipos de vehículo a los que aplica cada tipo, y el inventario de los equipos físicos de cada empresa |
| [fleet.md](fleet.md) | `fleet`: el vehículo, sus estados, sus caminos y su kilometraje, la habilitación —con la instalación de los equipos y lo que exige de ellos— y la carga del impuesto vehicular |
| [financing.md](financing.md) | `financing`: los fondos de cada empresa, las cesiones de sus unidades a ellos y la carga de la lista de garantía mobiliaria |
| [procurement.md](procurement.md) | `procurement`: proveedores, plantillas y órdenes de compra, facturas de compra, notas de crédito, pagos a proveedores y Por pagar |
| [reporting.md](reporting.md) | `reporting`: la capa de lectura, los reportes de Herramientas y el exportable de stock (D-232) |
| [notifications.md](notifications.md) | `notifications`: los avisos por correo. Módulo de la plataforma: el correo del enlace para restablecer la contraseña y el del código para activar una cuenta (D-242, D-243, D-255) |
| [audit.md](audit.md) | `audit`: la bitácora de cambios, quién cambió qué y cuándo. Módulo de la plataforma (D-129, D-262) |
| [imports.md](imports.md) | `imports`: el registro de las cargas de archivos, con el lector y el escritor de libros. Módulo de la plataforma (D-200, D-262) |
| [documents.md](documents.md) | `documents`: los documentos que genera el sistema —el Excel de una lista, el PDF de un borrador— y los archivos estables que guardan los contextos. Módulo de la plataforma (D-125) |

## Qué lleva cada documento

1. **Qué es y qué no es.** Breve: el propósito, las tablas que posee y lo que parece suyo y no lo es.
2. **Ciclo de vida de cada agregado.** Sus estados y transiciones, qué queda fijo y desde cuándo, y cómo se retira. Cita las reglas por su identificador, sin volver a enunciarlas.
3. **Flujos funcionales**, a nivel de negocio. Quién lo hace (el rol o el permiso), qué pasos da y qué revisa el sistema en cada uno, citando el identificador de la regla. Si algo falla, una línea que lo diga, citando como mucho el código de error. Un flujo puede nombrar la pantalla («Compras › Facturas») y, para ubicar cada paso, el endpoint (método y ruta).
4. **Reglas de negocio.** Una tabla con cada regla, su identificador, su fuente, la capa que la impone, la prueba que la cubre y su estado (abajo).
5. **Relación con otros contextos.** Los miembros de la fachada y los puertos, quién los usa y para qué, en forma breve; y lo que el contexto necesita de otros.

Un mismo hecho no se enuncia en dos secciones del mismo documento. Se enuncia una vez, como regla en la sección 4, y el ciclo de vida y los flujos la citan por su identificador.

## Qué no lleva

- **Las columnas de las tablas.** Están en el diccionario, que es la fuente única. Aquí se cita la sección.
- **La lista de endpoints, el catálogo de errores y las exportaciones.** Están en convenciones §2.2, §7.2 y §8.1. Un flujo nombra el endpoint de un paso solo para ubicarlo, y un error solo por su código.
- **Las columnas de las listas y de las exportaciones.** Están en convenciones §8.1 y en procesos y pantallas.
- **El detalle de pantalla:** los rótulos de los botones, las pestañas, los píxeles, los textos de los mensajes y los cuerpos JSON. Están en procesos y pantallas, en el `DESIGN.md` del frontend y en las convenciones.
- **La estructura de paquetes, las clases y las restricciones.** Los nombres de clases, de restricciones de la base, los grants y las migraciones que imponen una regla los dice el código; la estructura, las skills `backend-module` y `frontend-feature`.
- **Los métodos de prueba.** Una regla nombra la clase o el archivo de prueba que la cubre, nunca la lista de sus métodos.
- **El orden de los candados.** Vive en los patrones de persistencia.
- **La historia.** Cómo se llegó a una regla, cuándo se construyó, en qué rama o commit, qué hallazgo la pidió y qué decía antes: lo guarda git. Un documento dice solo lo que rige hoy.
- **Lo que no está construido.** Lo planificado, lo pendiente y las preguntas abiertas no se documentan aquí: un documento describe lo que hace el código.

Copiar cualquiera de esas fuentes garantiza que este documento y la fuente terminen diciendo cosas distintas.

## Las reglas y sus identificadores

Cada regla lleva un identificador estable con el prefijo de su contexto y un número que no se reutiliza. Los prefijos son `LOC-` en `localization`, `IAM-` en `iam`, `ORG-` en `organization`, `VCT-` en `vehiclecatalog`, `EQP-` y `VCT-` en `equipment`, `FLT-` en `fleet`, `FIN-` y `FLT-` en `financing` —estas, las de la carga de la garantía—, `PRC-` en `procurement`, `RPT-` en `reporting`, `NTF-` en `notifications`, `AUD-` en `audit`, `SHR-` en `imports`, cuyas reglas de las cargas de archivos están en el diccionario, §11.8, y `DOC-` en `documents`. Así una prueba o un commit pueden citarla sin repetirla. Una regla que deja de regir se quita de la tabla, y su número no se reutiliza.

La tabla de reglas tiene las columnas `Id | Regla | Fuente | Capa | Prueba | Estado`:

| Columna | Qué lleva |
|---|---|
| Id | El identificador de la regla |
| Regla | Qué se exige y, en breve, por qué. Sin nombres de clases, restricciones, grants ni migraciones |
| Fuente | La sección del diccionario y la decisión (D-n) de donde sale |
| Capa | La capa que la impone: Base, Dominio, Servicio o Frontend, una o varias, sin nombres de clases |
| Prueba | Solo el nombre de la clase o del archivo de prueba que la cubre (`InvoiceDatePolicyTests`, `purchase-invoices.store.spec.ts`), nunca la lista de sus métodos |
| Estado | Si la regla está probada: ✅ aplicada y probada, ⚠️ aplicada sin prueba o con prueba solo en parte. Una regla que el código no aplica no se documenta |

La **capa** dice qué tan protegida está la regla:

| Capa | Qué significa |
|---|---|
| Base | Una restricción de la base de datos (`CHECK`, `UNIQUE`, llave foránea). La respeta cualquier camino de escritura |
| Dominio | El agregado se niega a quedar en un estado inválido |
| Servicio | El servicio de comandos lo revisa antes de guardar. Otro camino de escritura podría saltársela |
| Frontend | La pantalla no deja hacerlo. Nunca alcanza por sí sola: la API sigue abierta |

## Cuándo se actualiza

Un documento de contexto se actualiza en el mismo cambio que modifica una regla o un flujo de su contexto, y se reescribe a su estado vigente: la regla nueva reemplaza el texto de la anterior en vez de sumarse a él.
