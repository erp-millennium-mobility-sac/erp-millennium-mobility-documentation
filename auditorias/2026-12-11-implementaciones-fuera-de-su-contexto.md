Escrito para: el responsable técnico y el equipo del ERP Millennium Mobility

# Auditoría de contextos delimitados — ERP Millennium Mobility

Criterio: Evans, *Domain-Driven Design: Tackling Complexity in the Heart of Software* (2004). Cuando un criterio es una heurística derivada y no una regla del libro, se dice.

Abreviaturas de las rutas:

- `BE` = el repositorio `erp-millennium-mobility-backend`
- `J` = `BE/src/main/java/ky/millennium/mobility/erp`
- `M` = `BE/src/main/resources/db/migration`
- `T` = `BE/src/test`
- `FE` = `src/app` del repositorio `erp-millennium-mobility-frontend`
- `DOC` = este repositorio, `erp-millennium-mobility-documentation`
- «Mapa» = `DOC/mapa-de-contextos-millennium-mobility.md`
- «Catálogo» = `BE/.claude/skills/bounded-contexts/SKILL.md`

## 0. Resumen

- **Veredicto general.** La delimitación es sólida donde hay modelo. Nadie escribe ni lee por SQL tablas de otro dueño, el grafo de compilación coincide con lo declarado y las 132 llaves foráneas entre módulos están inventariadas. De unos 250 candidatos, más de la mitad resultaron estar en su contexto.
- **Problema principal.** El dominio central, Comercial, no tiene modelo. Su ciclo completo (firma, entrega, mora, resolución, contrato completado, venta directa, traspaso) vive como estados, caminos, plazos y permisos de la unidad en Flota. Tiene además restos en Compras, en Reportes y en la carga inicial. Es deuda declarada, pero el catálogo nombra dos casos y el código muestra más de quince.
- **Segundo problema.** En la instalación de equipos, la frontera Flota–Monitoreo corta una invariante estricta que se cumple en una sola transacción y que la base ya no respalda desde V19. El mapa le da dos dueños distintos en dos secciones.
- **Conviene corregir primero** (todo de bajo costo):
  - El mapa y el catálogo, que traen cifras desfasadas y dos afirmaciones de ausencia que no se sostienen: «ninguna regla de un dueño aplicada en otro contexto» y «ningún catálogo genérico con políticas». La tercera, «ninguna llamada vuelve al que llamó», se sostiene (§4).
  - Tres reglas de un dueño copiadas en otro contexto: quién ve una unidad, dónde actúa el ingreso de equipos y cuándo una tolerancia está vencida.
  - La premisa «fuera de compras nada pide el área», que el núcleo del acceso afirma y ya es falsa.
- **No recomiendo mover código de frontera hoy.** Ningún traslado paga su costo antes de las respuestas del negocio (§11).

## Implementaciones fuera de su contexto

Esta tabla responde la pregunta. Incluye lo confirmado y lo parcialmente confirmado, ordenado por severidad. La evidencia completa está en §4.

| Id | Sev. | Pieza | Dónde está | Dónde corresponde | Principio de Evans | Estado declarado | Decisión |
|---|---|---|---|---|---|---|---|
| H-01 | Alta | El ciclo del contrato con el cliente: caminos `FIRMA_CONTRATO`, `ENTREGA_CLIENTE`, `MOROSIDAD`, `CLIENTE_REGULARIZA`, `RESOLUCION_CONTRATO`, `CONTRATO_COMPLETADO`, `VENTA_DIRECTA`; el plazo de 48 h con regreso automático; el estado `CONTRATO_FIRMADO` | `M/V1__baseline.sql:9741-9790`; `J/fleet/domain/services/AutomaticReturnGate.java:5-9,27` | Comercial (sin módulo). En Flota queda la cara física: reservada, entregada, retenida, en trámite | Core Domain, cap. 15; conceptos implícitos, cap. 9 | Deuda declarada, subdeclarada en alcance | Crear cuando haya requisitos; hoy, congelar y completar la lista |
| H-02 | Media | «Tuvo contrato» deducido del historial de estados y publicado como `CONTRACTS` y `VEHICLE_HAS_CONTRACTS`; el puerto `UnitContracts` sin implementador | `J/fleet/domain/services/DeliveryCountPolicy.java:71-75`; `J/fleet/application/internal/outboundservices/purchases/UnitDeliveryFacts.java:52-59`; `J/fleet/interfaces/acl/UnitContracts.java:13-21` | El hecho, Comercial; la guarda de anulación, Flota (está bien) | Conceptos implícitos, cap. 9; lenguaje ubicuo, cap. 2 | Deuda declarada | Mantener; no fijar más la palabra «contrato» en la API |
| H-03 | Media | Vocabulario comercial que la deuda declarada no nombra: permisos `stock.vender` y `stock.entregar`; motivos `DEVOLUCION_VOLUNTARIA`, `OTROS_INCUMPLIMIENTOS`, `AUTORROBO`, `FRAUDE`; `is_visible_to_customer`, `generates_revenue`, `commercialName`; tenedor de llave «cliente» | `M/V1__baseline.sql:9275-9276, 9774-9781, 9902`; `FE/fleet/domain/model/vehicle-document-type.entity.ts:26-27`; `FE/fleet/domain/model/vehicle-key.entity.ts:9-11` | Comercial, por confirmar caso a caso | Core Domain, cap. 15; cap. 9 | No declarado | Posponer; declararlo en el catálogo |
| H-04 | Media | La carga inicial decide un hecho de Comercial: un propietario distinto de la empresa es un contrato completado. La regla `INITIALMIGRATION_OWNER_WITHOUT_DELIVERY` está escrita dos veces | `J/procurement/application/internal/initialmigration/StockRowMapper.java:29-30,176-177`; `J/fleet/application/internal/commandservices/MigratedUnitRegistrations.java:504` | El hecho, Comercial; la regla, una sola vez, en Flota | Responsabilidad del contexto, cap. 14 | Deuda declarada (pregunta 15); la copia, no declarada | Posponer; quitar la copia de Compras si la carga se repite |
| H-05 | Media | La instalación de equipos: registro y reglas en `fleet`; estado Instalado, actor, permiso y vocabulario de Monitoreo; una invariante entre los dos | `J/fleet/application/internal/commandservices/InstallationDevices.java:74,146,171-180`; `J/equipment/application/internal/commandservices/DeviceInstallations.java:40-41`; `M/V19__keep_where_a_device_is_installed_only_in_its_installation.sql:15-18` | Indeterminado: es un solo modelo en ese punto | Agregados, cap. 6; Bounded Context, cap. 14 | Contradice lo declarado (el mapa da dos dueños); D-335 decidido pero discutible | Redefinir el mapa ahora; posponer mover el registro |
| H-06 | Media | Compras copia la regla de Flota de quién ve una unidad | `J/procurement/application/internal/queryservices/PurchaseInvoiceVinChecks.java:115-118`, igual a `J/fleet/application/internal/policies/VehicleAccessPolicy.java:62-63` | Flota, que ya publica `fetchSeenUnit` | Integridad del modelo, cap. 14 | Contradice lo declarado (mapa §5.1) | Redefinir |
| H-07 | Media | Compras reescribe en dos sitios dónde actúa `monitoreo.ingresar_equipos` | `J/procurement/application/internal/queryservices/PendingArrivalInvoiceQueryServiceImpl.java:107`; `PurchaseInvoiceAllowedActions.java:149`; el dueño, `J/equipment/application/internal/queryservices/EquipmentAllowedActions.java:76` | Monitoreo | Integridad del modelo, cap. 14 | Decidido pero discutible (contrario al criterio de D-321) | Redefinir |
| H-08 | Media | Reportes repite reglas del historial de Flota: «vencida», la estadía con otro orden, y el código `CUSTODIA` | `J/reporting/infrastructure/persistence/jdbc/JdbcReportsReadRepository.java:104,127-129`; `J/reporting/domain/services/FleetIndicatorsPolicy.java:26` | Flota, publicado en sus vistas | Published Language, cap. 14 | Contradice lo declarado («ninguno hoy»); `CUSTODIA` es deuda declarada | Redefinir |
| H-09 | Media | Reportes define conceptos del Core: «próximas a resolución» de contrato, brecha de días entre pago y entrega, diferencia por inicial | `J/reporting/domain/services/FleetIndicatorsPolicy.java:20-26`; `DayGapPolicy.java:37-42` | Comercial, cuando exista | Core Domain, cap. 15 | Decidido pero discutible (D-320, D-348) | Posponer; declararlo provisional |
| H-10 | Media | «Inicial del cliente» en la imputación de un pago a proveedor | `M/V1__baseline.sql:2039-2041`; `J/procurement/domain/model/entities/PaymentAllocation.java:11-18` | Como compensación de cuentas por pagar, donde está; la inicial pactada, Comercial | Falsos cognados, cap. 14 | Decidido pero discutible (pregunta 3) | Posponer |
| H-11 | Media | Política de compras en el catálogo de países: `purchase_exchange_rate_type` | `J/localization/domain/model/aggregates/Country.java:69-73` | Compras, o Localización con otro nombre | Generic Subdomains, cap. 15 | Decidido pero discutible; el catálogo dice «ninguno hoy» | Posponer (pregunta 9); corregir el catálogo ya |
| H-12 | Media | El núcleo del acceso afirma «fuera de compras nada pide el área», y `audit` y `organization` ya la piden | `J/shared/application/security/PermissionGrant.java:18-20`; desmentido en `J/audit/application/internal/policies/ChangeLogAccessPolicy.java:60-62` y `J/organization/application/internal/commandservices/AreaCommandServiceImpl.java:172-173` | Identidad y acceso, sin supuestos sobre sus consumidores | Autonomía del modelo compartido, cap. 14 | Contradice lo declarado | Redefinir |
| H-13 | Media | El vínculo colaborador–cuenta: la columna en `organization`, la escribe `iam` en su transacción; llaves foráneas en los dos sentidos; separación de funciones escrita dos veces | `J/organization/application/acl/OrganizationContextFacadeImpl.java:250-265`; `T/resources/architecture/cross-module-foreign-keys.txt:115` | Sin dueño único: es una costura dentro de un modelo | Agregados, cap. 6; cap. 14 | Decidido pero discutible (D-92, D-333) | Mantener el código; redefinir el mapa |
| H-14 | Media | Reglas del costo de Compras reescritas en las carpetas `fleet` y `equipment` del frontend | `FE/fleet/presentation/components/vehicle-purchase-cost-breakdown/vehicle-purchase-cost-breakdown.ts:61,91`; `FE/equipment/presentation/components/equipment-purchase-cost/equipment-purchase-cost.ts:128,133` | Compras | Integridad del modelo, cap. 14 | Contradice lo declarado | Redefinir |
| H-15 | Media | Quién ve los datos personales de un colaborador: `procurement` reaplica el permiso de `organization` | `J/organization/application/acl/OrganizationContextFacadeImpl.java:137-152` (hecho verificado); cuatro usos en `procurement` (hecho reportado) | Organización | Integridad del modelo, cap. 14 | No declarado | Redefinir |
| H-16 | Media | `PermissionCodes` enumera los permisos de todos los contextos; el frontend de `iam` guarda una segunda copia del menú | `J/shared/application/security/PermissionCodes.java` (12 grupos, 128 constantes); `FE/iam/presentation/components/permission-matrix/permission-matrix-groups.ts` | Donde está, declarado como núcleo compartido | Shared Kernel, cap. 14; cap. 15 | Decidido pero discutible (D-307) | Mantener; redefinir el mapa |
| H-17 | Baja | La carga inicial del libro de stock traduce en Compras 19 columnas de Flota | `J/procurement/application/internal/initialmigration/StockRowMapper.java:139-189` | La lectura de esas columnas, Flota | Anticorruption Layer, cap. 14 | Decidido pero discutible (D-201, D-202) | Mantener (pregunta 15) |
| H-18 | Baja | Los puertos de la bitácora sirven de directorio de identidad para Compras, Localización e Imports | `J/audit/interfaces/acl/AuditActorLookupPort.java:56-57`; `AuditCompanyLookupPort.java:36` | Identidad y acceso, y Organización | Generic Subdomains, cap. 15 | Decidido pero discutible (mapa §4, línea 208) | Mantener; mover cuando se toque |
| H-19 | Baja | Plantillas y textos de los correos de `iam` en `notifications` | `BE/src/main/resources/templates/email/` | Identidad y acceso | Generic Subdomains, cap. 15 | Deuda declarada (D-143) | Redefinir antes del segundo consumidor |
| H-20 | Baja | Frontend: la plataforma conoce especialidades. `imports` enumera las tres cargas; `shared` hospeda IMEI, VIN y códigos de rechazo; `change-log` nombra tablas ajenas | `FE/imports/domain/model/import-type.ts:5`; `FE/shared/domain/model/imei.ts`, `vin.ts`; `FE/change-log/presentation/views/change-logs-view/change-logs-view.ts:531-536` | Cada dueño | Generic Subdomains, cap. 15 | Contradice lo declarado (D-311, mapa §8) | Redefinir, sin urgencia |
| H-21 | Baja | El proveedor de un equipo comprado, copiado en el inventario con una llave contra el sentido de la dependencia | `T/resources/architecture/cross-module-foreign-keys.txt:38-39` | Para un equipo de factura, Compras | Un hecho, un dueño, cap. 14 | Decidido pero discutible (D-322) | Mantener |
| H-22 | Baja | Fondos: la historia de cesiones se lee con `stock.ver` y el filtro por fondo exige `fondos.ver`; el inventario de Flota filtra por fondo | `J/funds/interfaces/rest/VehicleFundAssignmentsController.java:41-48` | La regla de lectura, Fondos | Integridad del modelo, cap. 14 | Decidido pero discutible (D-349) | Posponer (pregunta 14) |
| H-23 | Baja | `DocumentScopes` serializa la forma de una asignación de acceso | `J/documents/interfaces/acl/DocumentScopes.java:66-74` | Núcleo del acceso | Generic Subdomains, cap. 15 | Contradice el criterio del mapa §6.5 | Redefinir cuando cambie `PermissionGrant` |
| H-24 | Baja | Copias menores: el año 2017 literal en Compras; códigos `EQUIPMENT_*` emitidos por `fleet`; la tabla `fleet_equipments`; textos i18n prestados; el tono de las familias en Reportes | `J/procurement/domain/model/entities/PurchaseOrderItem.java:29`; `J/fleet/application/internal/errors/VehicleEquipmentErrors.java:124-131` | Su dueño respectivo | Lenguaje ubicuo, cap. 2 | No declarado | Mantener (higiene) |

### Candidatos refutados

Los hechos de cada uno son ciertos, pero la pieza no está en un contexto que no le corresponde. Quedan listados para que nadie los vuelva a levantar.

**Rutas, permisos y menú**

- **Rutas bajo el recurso de otro módulo** (`/vehicles/{id}/purchase-cost`, `/payment-status`, `/fund-assignments`, `/equipments/{id}/purchase-cost`, `/employees/{id}/account-actions`). El dueño del dato sirve su ruta; la URL es presentación (D-280, D-347, D-349).
- **Grupos de permisos y de menú que no coinciden con los módulos** («monitoreo», «pagos», «catálogos», Finanzas). Un grupo nombra a un actor, no un modelo.
- **`DocumentsController` con solo `isAuthenticated()`.** El Javadoc lo explica: el permiso lo exigió la lista, y cada lectura recalcula el alcance (`J/documents/interfaces/rest/DocumentsController.java:39-46`).
- **`PermissionCatalogRules` en `iam`.** El estado «retirado» es de la fila del catálogo, que es de `iam`.

**Flota y Monitoreo**

- **Piezas entre `fleet` y `vehiclecatalog`** (pantalla de fábrica, código `AUTO`, `VehicleModelUsage`). Son dos módulos de un mismo contexto.
- **El impuesto vehicular en `fleet`.** Guarda el estado de inscripción y su fecha, sin montos.
- **Los requisitos de equipos por tipo de vehículo en `fleet`.** Son política de la habilitación (D-260). Solo el permiso prestado es discutible.
- **`installsOnlyFromInventory`, `SIM_REQUIRED` y el destino de un equipo retirado en `equipment`.** Son reglas del agregado del equipo.
- **`PurchaseRoots` y la cadena de reemplazos.** Es un dato de `equipment`.
- **`hasCurrentInvoice`, `returnedToSupplier` y `UnitHold`.** Son respuestas de un puerto, sin guardar.
- **Tenedor de llave y origen de kilometraje como hechos físicos.** Refutados como regla ajena. Su vocabulario sí entra en H-03.

**Compras, Organización y Localización**

- **`tax_rate`, `exchange_rates` y el tope de dos decimales en Localización.** Un consumidor único no es dueño; son datos de referencia.
- **Tipos de documento de identidad de personas en `tax_id_types`.** El modelo lo contempla (`TaxIdApplicability`).
- **Desactivar empresa, sede, marca o ubicación sin consultar a nadie.** Es la regla declarada (ORG-R45, ORG-R76).
- **«Una empresa por país».** Es regla de negocio (D-5), no de frontera.
- **Cuenta bancaria, moneda funcional y ubicación en `organization`.** No pertenecen a Compras ni a Flota. Solo su vocabulario es impreciso.
- **`HtmlPdf` y el lector de Excel en Compras.** Son mecanismos con un solo usuario.
- **La línea de factura copia modelo, año y marca.** Es lo que dice el comprobante.

**Identidad y plataforma**

- **`AccountHolderSnapshot`, `AccountReach`, `RoleScope` e `IamAreaAccessAssignmentsAdapter`.** Son traducción correcta en la frontera.
- **`UploadedFileType`, `TextIdentifier`, `RegionTimezone` y `HtmlTemplates` en `shared`.** Son mecanismos técnicos.
- **La migración V23 «lee la bitácora».** Es la corrección que sacó dos hechos de `change_logs` (`M/V23:3-7`).
- **`ChangeLogFieldsPort` y `ChangeLogValueKind`.** Es el diseño correcto: el genérico no enumera, cada dueño declara.
- **Tipos de carga en el backend de `imports`.** D-311 está cumplida (el frontend no: H-20).
- **`kept_files` sin columna de contexto; llaves foráneas a `users` y `companies`.** Almacén genérico y columnas de registro, declaradas.
- **`funds` sin fachada; `equipment` sin bitácora.** Nadie llama a `funds`; lo segundo es una decisión de auditoría funcional.
- **La función `access_scope_reaches_country`.** Ya no existe: `M/V21__keep_each_address_in_the_row_of_its_owner.sql:185` la borra.
- **«Reentrada» A → B → A.** No hay ninguna (§4, H-25). `ChangeLogFieldCatalog` devuelve una lista estática en memoria.

## 1. Método, cobertura y uso de los modelos

**Quién hizo qué**

- **Fable 5.2, el juez.** Escribió los encargos, verificó en persona cada candidato y redactó este informe.
- **Ocho lectores Opus 5.5**, uno por alcance, sin juzgar:
  - `fleet` + `vehiclecatalog`
  - `procurement`
  - `equipment` + `funds`
  - `organization` + `localization`
  - `iam` + `shared`
  - `audit`, `documents`, `notifications`, `imports` y `reporting`
  - grafo de dependencias y persistencia
  - frontend Angular
- **La sesión principal (Opus 5.5).** Escribió el guion de orquestación y no juzgó. Al revisar el informe volvió a leer en el código H-01, H-05, H-06, H-07, H-08 y H-12, y los confirmó. Corrigió dos afirmaciones del juez: el resumen contaba tres afirmaciones de ausencia desmentidas, y son dos (§4); y §12 decía que el diccionario de datos no estaba en la documentación, y está en `diccionario-de-dtos-millennium-mobility.md`.

**Lo que hice en esta pasada final**

- Leí completos los criterios, la plantilla y el catálogo. Del mapa leí §1 a §3, la tabla de relaciones de §4, §6.4, §6.8, §6.9 y §9.
- Volví a abrir en persona la evidencia del único hallazgo que mantengo en severidad alta (H-01): la semilla de caminos, permisos y estados de V1, `AutomaticReturnGate`, `DeliveryCountPolicy`, `UnitDeliveryFacts`, `VehicleAnnulments`, `UnitPurchaseFacts` y `UnitContracts`.
- Reabrí también la evidencia de H-05 a H-08, H-11 a H-14 y H-20.
- Recontar: 9 métodos `MANDATORY` de 20 en `FleetContextFacadeImpl`; 26 clases y 18 puertos; 132 llaves foráneas, 33 contra el sentido; 12 grupos y 128 constantes en `PermissionCodes`.

**Contradicciones entre verificaciones, resueltas leyendo el código**

| Punto | Versiones | Resolución |
|---|---|---|
| Severidad y decisión de la instalación | Alta y redefinir (alcance equipment); media y posponer (fleet, frontend); media y mantener (grafo) | Media. Redefinir el mapa ahora y posponer mover el registro. La invariante es real y sin respaldo en la base, pero corre en una sola transacción, tiene una guarda defensiva (`InstallationDevices.java:171-180`) y una prueba de seis caminos. No hay fallo observado ni prueba de que el registro pertenezca a otro lado |
| El vínculo colaborador–cuenta | Posponer (alcance organization); mantener (iam, grafo) | Mantener el código y redefinir la declaración. Mover solo la columna cambia tres escrituras por un tercer puerto y no reduce el acoplamiento |
| Los puertos de `audit` usados por otros módulos | «No declarado» (grafo); «declarado» (plataforma) | Declarado: el mapa, línea 208, lo dice. Baja severidad |
| `access_scope_reaches_country` | «Posiblemente huérfana» (iam); «borrada» (lectores) | Borrada en `V21:185`. Refutado |
| El fallo abierto de `valueIsZero` (`allMatch` sobre una lista de beans) | Señalado por el alcance grafo | Cierto en el código (`UnitPurchaseFacts.java:64-66`). Lo mitiga `T/java/.../procurement/infrastructure/fleet/UnitPurchasesWiringTests.java:26`, que exige un solo bean. Es una prueba, no un fallo de arranque |
| Líneas del SQL de Reportes | 194 y 217-219 (juez de plataforma); 104 y 126-136 (lector) | Las correctas son 104 y 127-129 |
| Línea de `FIRMA_CONTRATO` en la semilla | 9760 (grafo); 9761 (fleet) | 9761 |
| Destino de la traducción de la carga inicial | Compras (fleet); Flota (procurement); un módulo de migración (grafo) | Sin resolver: depende de la pregunta 15. Los tres coinciden en mantener hoy |

**Errores de los lectores que la verificación corrigió**

- 8 métodos `MANDATORY` en la fachada de `fleet`: son 9. Y 7 aserciones en la prueba de transacción: son 8.
- «La única prueba no cubre `InstalledGpsInventoryLinkingTask` ni los casos `ALREADY_INSTALLED`»: existen pruebas con esos nombres.
- Números de línea inexistentes en `EquipmentBrand.java`, V32, V17 y cuatro archivos del frontend. El contenido citado sí existe.
- Los permisos de monitoreo «122 a 126»: el 125 es de kilometraje.
- «La migración V23 usa la bitácora como fuente de verdad»: es lo contrario.
- «Nadie explica el `@PreAuthorize` de documentos»: lo explica su Javadoc.
- «No hay duplicado de "vencida" en fleet»: lo hay (H-08). Y los órdenes del historial son tres, no dos.
- «`HtmlPdf` es el único archivo con un renderizador»: son dos, ambos en Compras.
- «Reentrada organization ↔ iam»: son dos transacciones distintas, sin vuelta.
- Atribuciones de dueño por consumidor único: `tax_rate`, `exchange_rates`, cuenta bancaria, `has_factory_screen`.
- «Procurement decide la retención de la unidad devuelta»: la calcula el backend de Flota.
- «`fleet` no usa `PermissionCodes.Monitoring`» presentado como fuga: lee `allowedActions`, que es lo correcto.
- La búsqueda de «cliente» en el frontend fue estrecha: también está en `vehicle-document-type.entity.ts:26-27` y en `reporting`.
- «America/Lima fija en cinco lugares»: cuatro son valores por omisión. Solo `GeneratedDocument.FILE_NAME_ZONE` es fija.
- «7 vistas de 5 dueños» en Reportes: lista 8.
- Tres usos de `checksPeruvianNumbers`: son cuatro.

**Solo lectura.** Usé lectura de archivos y búsquedas. `git status --porcelain` da cero cambios en los tres repositorios al terminar. No ejecuté Maven, npm ni pruebas.

## 2. El dominio

**Hechos documentados**

- Millennium coloca unidades (autos y motos) con clientes bajo un contrato de arrendamiento con financiamiento. El mapa llama Core Domain a «el producto financiero, el contrato con el cliente y su cobranza» (mapa §1, D-329).
- El ciclo comercial se lleva hoy en Excel y «entrará entero al ERP» (mapa §1, D-315, D-329).
- Opera en Perú, Colombia y México, con una empresa por país (D-5; `M/V1__baseline.sql:10740`, hecho reportado).

**Cadena de procesos**

1. Compra de la unidad: orden, factura, nota de crédito, pago (Compras).
2. Alta e ingreso; habilitación con documentos, placas y equipos (Flota). Monitoreo instala los equipos.
3. Cesión de la unidad a un fondo como garantía (Fondos).
4. Firma, entrega, cobranza, mora, resolución o contrato completado, y traspaso (Comercial, sin modelo).
5. Lectura cruzada (Reportes).

**Actores**

- Operaciones, Taller, Monitoreo, Contabilidad, Asesor de ventas, Administrador de empresa, Administrador de accesos y Superadministrador (`M/V1__baseline.sql:9715-9722`; `M/V32`, hecho reportado).
- El asesor de ventas firma el contrato con `stock.vender`, descrito como «El camino Disponible → Contrato firmado» (`M/V1__baseline.sql:9275`, hecho verificado).

**Lo que no existe pero se anuncia**

- Comercial: clientes, contratos (Vigente, Completado, Resuelto), cuotas y cobranza.
- Un «módulo de monitoreo» con la asignación del GPS y su historial (correo del 16/11, hecho reportado).
- La póliza de la unidad: tres columnas vacías del exportable y ningún modelo (hecho reportado).
- Siete servicios propios fuera del ERP, sin modelo documentado (mapa §4).

**Subdominios (inferencia, a validar con el negocio)**

- Core Domain: Comercial.
- Genéricos: Organización, Identidad y acceso, Localización. Organización no es un genérico puro: define «ubicación» por los vehículos y «cuenta bancaria» por los pagos a proveedores.
- Ni Core ni genéricos: Flota, Monitoreo, Compras y Fondos. Evans no tiene una tercera categoría; «subdominio de soporte» es de Vernon (2013).

## 3. Diagnóstico por contexto

### Flota (`fleet` + `vehiclecatalog`) — mantener

- **Qué modela.** La unidad física, su estado, su habilitación y el catálogo de lo que puede ser.
- **Por qué es uno.** `EnablementPolicy` necesita a la vez documentos, modelo y equipos. Ninguna palabra cambia de significado entre los dos módulos. El único puerto entre ellos existe para evitar un ciclo, señal de frontera técnica.
- **Tensiones.**
  - Está sobrecargada por préstamo: guarda el ciclo del contrato (H-01 a H-03).
  - «Entrega» tiene dos reglas dentro del contexto. `EnablementPolicy.java:21-22` dice que Puesta a punto termina la entrega; `DeliveryCountPolicy.java:85-94` dice que volver desde la recuperación continúa la misma entrega (hecho verificado). Hoy no divergen, porque la semilla no tiene camino de Puesta a punto a Activo.
  - La guarda de anulación reúne hechos de cuatro dueños en una transacción (H-25).
- **Veredicto.** No se divide. Se descarga cuando exista Comercial.

### Monitoreo (`equipment`) — mantener, con la frontera redefinida en la instalación

- **Qué modela.** El equipo físico en su ciclo y su catálogo, con capa anticorrupción hacia el fabricante.
- **Por qué es uno.** Tiene estados propios, área y rol propios. Frente a Compras, «equipo» cambia de significado.
- **Tensiones.**
  - En la instalación comparte con Flota una invariante «si y solo si» (H-05).
  - Su fachada tiene cuatro métodos para un solo cliente.
  - Lee su propia historia por un puerto (`EquipmentUnits`).
  - Dos roles escriben su inventario: MONITOREO y OPERACIONES (hecho reportado).
- **Veredicto.** La frontera se sostiene en el inventario y es artificial en la instalación. No se fusiona ni se mueve nada hasta la respuesta 2 de §11.

### Compras y cuentas por pagar (`procurement`) — mantener

- **Qué modela.** Lo que se compra y lo que se debe y se paga, por unidad.
- **Por qué es uno.** «Lo que se debe» y el saldo a favor necesitan factura, nota y pago en una transacción (D-316).
- **Tensiones.**
  - Dos reglas de autorización copiadas de otros dueños (H-06, H-07).
  - La carga inicial (H-04, H-17).
  - El nombre «inicial del cliente» (H-10).
  - Relación mutua en ejecución con Flota y con Monitoreo (H-25).
- **Veredicto.** Bien delimitado. Faltan los módulos internos ya declarados.

### Fondos (`funds`) — mantener

- **Qué modela.** Fondos y cesiones de unidades por período.
- **Por qué es uno.** Tiene lenguaje y actor propios. Sus dos reglas se cierran en su agregado y en la base (hecho reportado).
- **Tensiones.**
  - H-22.
  - Tres nombres para la cesión: assignment, pledge, guarantee.
  - No mira el estado de la unidad: se puede ceder una unidad en traspaso (incertidumbre: nadie ha dicho que la regla exista).
- **Veredicto.** Mantener. Depende de las preguntas 4, 14 y 16 del mapa.

### Organización (`organization`) — mantener; redefinir su borde con Identidad y acceso

- **Qué modela.** La estructura de la empresa y sus colaboradores.
- **Tensiones.**
  - El submodelo de colaboradores comparte ocho invariantes transaccionales con `iam` (mapa §6.2, hecho reportado). Publica 13 operaciones solo para `iam` y repite su política de separación de funciones (H-13).
  - Una sola interfaz con 39 operaciones, 25 de un solo cliente. No cumple la regla que el mapa aplica a `fleet` y `equipment` (D-351, hecho reportado).
- **Veredicto.** La estructura está bien delimitada. El borde de colaboradores es una costura dentro de un modelo.

### Identidad y acceso (`iam` + núcleo del acceso de `shared`) — mantener

- **Qué modela.** Quién entra y qué puede hacer dónde.
- **Por qué es uno.** El código de `iam` no contiene vocabulario, reglas ni tablas de otros contextos (hecho reportado).
- **Tensiones.** H-12, H-13 y H-16. Varias reglas dependen del prefijo del código del permiso (`seguridad.`, `catalogos.`) en vez de un atributo explícito.
- **Veredicto.** Mantener. Lo único que pide cambio de código es H-12.

### Localización (`localization`) — mantener

- El contexto más limpio. No depende de ningún contexto de negocio.
- Único rastro ajeno: `purchase_exchange_rate_type` (H-11).

### Reportes (`reporting`) — redefinir piezas

- Es una capa de lectura. Ninguna consulta nombra una tabla (hecho reportado; confirmé `JdbcReportsReadRepository.java:104,127-129`).
- No es cierto que no tenga modelo: tiene `domain/services` con `DayGapPolicy` y `FleetIndicatorsPolicy`.
- Repite tres reglas de Flota (H-08) y aloja tres conceptos del Core (H-09).

### Comercial (falta) — crear cuando haya requisitos

Es el hallazgo de primer orden: H-01 a H-04, H-09 y H-10.

### Plataforma (`audit`, `documents`, `notifications`, `imports`, `shared`) — no son contextos

- La clasificación como mecanismos es correcta (cap. 15).
- `documents` es el mejor logrado: cada dueño declara lo suyo.
- Fugas menores: H-18, H-19, H-20 y H-23.
- `imports` exporta tipos REST (deuda declarada). `documents::acl` devuelve un `ResponseEntity` y el catálogo dice «Nada» pendiente (`J/documents/interfaces/acl/DocumentSeeOther.java:43-50`, hecho reportado).

## 4. Hallazgos por severidad

| Id | Sev. | Hallazgo | Evidencia | Naturaleza |
|---|---|---|---|---|
| H-01 | Alta | El ciclo del contrato vive como estados, caminos, plazos y permisos de la unidad | `M/V1__baseline.sql:9741` (MOROSIDAD), `9743` (ENTREGA_CLIENTE), `9748`, `9761` (FIRMA_CONTRATO, 48 h, `mover_sola`, permiso 17), `9784`, `9788-9790`; `9902-9903`; `J/fleet/domain/services/AutomaticReturnGate.java:5-9` | Hecho verificado |
| H-02 | Media | «Tuvo contrato» se deduce del historial; `UnitContracts` sin implementador; `FleetForCommercial` sin cliente | `DeliveryCountPolicy.java:71-75`; `UnitDeliveryFacts.java:52-59`; `VehicleAnnulments.java:107-109`; búsqueda de `implements .*UnitContracts`: vacía | Hecho verificado |
| H-03 | Media | Vocabulario comercial no declarado como deuda | Ver tabla anterior; `FE/public/i18n/es.json:838` («Firmar contrato») | Hecho verificado; la pertenencia de los motivos es inferencia |
| H-04 | Media | La carga inicial infiere «contrato completado» del propietario; regla duplicada | `StockRowMapper.java:29-30,176-177`; `MigratedUnitRegistrations.java:504` | Hecho verificado |
| H-05 | Media | Instalación: invariante partida y mapa con dos dueños | `M/V19:15-18`; `M/V1__baseline.sql:14272,14278`; `DeviceInstallations.java:40-41,91-99`; `InstallationDevices.java:74,146,171-180`; mapa línea 20 frente a línea 383 | Hecho verificado |
| H-06 | Media | Regla de visibilidad de la unidad copiada en Compras | `PurchaseInvoiceVinChecks.java:115-118`; `VehicleAccessPolicy.java:62-63` | Hecho verificado |
| H-07 | Media | Regla del ingreso de equipos copiada en Compras | `PendingArrivalInvoiceQueryServiceImpl.java:107`; `PurchaseInvoiceAllowedActions.java:149`; `EquipmentAllowedActions.java:76` | Hecho verificado |
| H-08 | Media | Reportes repite «vencida», deduce la estadía con otro orden y escribe `CUSTODIA` | `JdbcReportsReadRepository.java:127` frente a `J/fleet/infrastructure/persistence/jpa/repositories/VehicleStatusHistoryJpaRepository.java:53` y `adapters/VehicleRepositoryImpl.java:376`; `:104` (orden `changed_at, id`) frente a `M/V31:19-20` (`id DESC`); `FleetIndicatorsPolicy.java:26` | Hecho verificado; el impacto del orden es incertidumbre |
| H-09 | Media | Conceptos del Core en la capa de lectura | `FleetIndicatorsPolicy.java:20-26`; `DOC/contextos/reporting.md:72` (hecho reportado) | Inferencia |
| H-10 | Media | «Inicial del cliente» en pagos a proveedores | `M/V1__baseline.sql:2039-2041`; `PaymentAllocation.java:11-18,59-72` (hecho reportado) | Inferencia sobre la pertenencia |
| H-11 | Media | Política de compras en `countries`; regla por país con «PE» literal en Compras | `Country.java:69-73`; la leen solo `localization` y `procurement` (búsqueda propia); `J/procurement/application/internal/outboundservices/acl/InvoiceCountry.java:17-19` (hecho reportado) | Hecho verificado |
| H-12 | Media | Premisa falsa en el núcleo del acceso | `PermissionGrant.java:18-20`; `ChangeLogAccessPolicy.java:60-62`; `AreaCommandServiceImpl.java:172-173` | Hecho verificado; el efecto en pantalla es inferencia |
| H-13 | Media | Vínculo colaborador–cuenta | `OrganizationContextFacadeImpl.java:250-265` (tres `MANDATORY`); `cross-module-foreign-keys.txt:115`; mapa línea 118 («nunca al revés») | Hecho verificado |
| H-14 | Media | Reglas de Compras en `fleet` y `equipment` del frontend | Ver tabla anterior | Hecho verificado |
| H-15 | Media | Permiso de datos personales reaplicado en Compras | Ver tabla anterior | Hecho reportado en la parte de Compras |
| H-16 | Media | Núcleo que enumera permisos de todos | 12 clases, 128 constantes (recuento propio); mapa §5.3 dice diez | Hecho verificado |
| H-17 a H-24 | Baja | Ver tabla anterior | Ver tabla anterior | Hecho verificado o reportado, según la fila |
| H-25 | Media | Escribir o bloquear datos de otro contexto en la propia transacción es la norma, y el catálogo no lo cuenta | 9 métodos `MANDATORY` en `FleetContextFacadeImpl` (recuento propio); `DeviceInstallations.java:41`; `PurchasedDeviceRegistrations.java:45` y `PurchasedDeviceAnnulments.java:29` (hecho reportado) | Hecho verificado |
| H-26 | Baja | La guarda de anulación reúne hechos de cuatro dueños; el valor cero se afirma por parámetro en la vía de la nota | `VehicleAnnulments.java:96-119`; `UnitPurchaseFacts.java:64-66`; `UnitPurchasesWiringTests.java:26` | Hecho verificado |
| H-27 | Baja | Elevar a alcance SYSTEM vacía el contexto de persistencia de la transacción del que llama | `J/shared/infrastructure/persistence/jpa/accessscope/DatabaseAccessScope.java:171-186` (hecho reportado) | Inferencia sobre la consecuencia |
| H-28 | Baja | El mapa y el catálogo no coinciden con el código (lista en §9, fase 0) | Mapa líneas 20, 61, 118, 227, 383; catálogo §6 | Hecho verificado |
| H-29 | Baja | Dos reglas de «entrega» dentro de Flota | `EnablementPolicy.java:21-22`; `DeliveryCountPolicy.java:85-94` | Hecho verificado |
| H-30 | Baja | La fachada de Organización no se parte por cliente (D-351) | `J/organization/interfaces/acl/OrganizationContextFacade.java` | Hecho reportado |

**Afirmaciones de ausencia del catálogo, verificadas**

- «Ninguna llamada vuelve al que llamó»: se sostiene. Cuatro verificaciones independientes siguieron las cadenas y no hallaron ninguna.
- «Ninguna regla de un dueño aplicada en otro contexto»: falsa (H-06, H-07, H-08, H-14).
- «Ningún catálogo genérico con políticas»: no se sostiene mientras la pregunta 9 siga abierta (H-11).

### H-01, el hallazgo de severidad alta

**Principio.** Evans, cap. 15 (Core Domain): el dominio central se hace explícito y recibe el mejor diseño. Cap. 9: los conceptos implícitos se descubren en lo incómodo. La señal es literal: estados de un ciclo de vida que son los de otra cosa, guardados como estados de un bien.

**Lo que confirmé al reabrir la evidencia.**

- De los 51 caminos sembrados, al menos nueve son hechos de la relación con el cliente.
- `FIRMA_CONTRATO` lleva un plazo de 48 horas que mueve sola la unidad a Disponible.
- El Javadoc de la regla de dominio justifica su excepción como deshacer «un contrato que no se entregó» (`AutomaticReturnGate.java:8`). El mapa dice que vence «la reserva, no el contrato». El código y el mapa no dicen lo mismo.
- Tres caminos (`VENTA_DIRECTA` ×2 y `CONTRATO_COMPLETADO` hacia Inactivo) están inactivos y fueron reemplazados por otros hacia En traspaso. El modelo ya se retuerce para absorber el contrato.
- Una regla irreversible (una unidad que tuvo contrato nunca se anula) se decide con una inferencia sobre el historial.

**Riesgo concreto.**

- Cada regla nueva sobre firma, entrega, mora o traspaso se escribirá como camino de estado y encarecerá la extracción.
- Los datos migrados fijarán «contratos completados» que Comercial heredará sin haberlos decidido (H-04).
- La API ya publica la palabra «contrato» para algo que Flota no puede sostener.

**Por qué no propongo mover nada hoy.** El dueño no existe. Crear un modelo sin requisitos sería especular (cap. 17). La regla D-329 (no sumar más) es la correcta. Lo que falta es que la lista de deuda diga su tamaño real.

## 5. Mapa de contextos actual

Como funciona el código. Las líneas punteadas son respuestas por un puerto que declara el otro lado.

```mermaid
flowchart LR
  subgraph FL["Flota<br/>módulos: fleet, vehiclecatalog"]
    flota[Flota]
  end
  subgraph IA["Identidad y acceso<br/>módulos: iam, núcleo del acceso de shared"]
    iam[Identidad y acceso]
  end
  mon[Monitoreo<br/>módulo: equipment]
  com[Compras y cuentas por pagar<br/>módulo: procurement]
  fon[Fondos<br/>módulo: funds]
  org[Organización<br/>módulo: organization]
  loc[Localización<br/>módulo: localization]
  rep[Reportes<br/>módulo: reporting]
  fab[Fabricante del equipo<br/>sistema externo]
  cial[Comercial<br/>sin módulo: su lenguaje vive en Flota, Compras y Reportes]

  flota -->|"ACL en Compras, fachada. ⚠ Compras da de alta, bloquea y anula unidades en su transacción"| com
  com -.->|"puerto UnitPurchases. Conformist"| flota
  mon -->|"ACL en Compras, fachada. ⚠ los equipos nacen y se anulan en la transacción de Compras"| com
  com -.->|"puertos EquipmentSuppliers, PurchaseCostAccess, PurchaseLines"| mon
  mon -->|"fachada. ⚠ invariante compartida en una transacción, sin respaldo en la base"| flota
  flota -.->|"puertos EquipmentUnits, EquipmentTypeUsage"| mon
  flota -->|"ACL en Fondos, fachada. Fondos bloquea la unidad"| fon
  fon -.->|"puerto UnitFundAssignments"| flota
  org -->|"fachada. Cada uno traduce"| flota
  org --> mon
  org --> com
  org --> fon
  org -->|"fachada. ⚠ iam escribe el vínculo en la fila del colaborador"| iam
  iam -.->|"puertos EmployeeAccountConsequences, AreaAccessAssignments. ⚠ iam escribe en la transacción de Organización"| org
  loc -->|"fachada"| org
  loc --> flota
  loc -->|"fachada. ⚠ política de compras en el país"| com
  com -.->|"puertos CurrencyUsage, CountryAddressUsage, BankAccountUsage, FunctionalCurrencyUsage"| loc
  iam -->|"núcleo compartido de hecho: PermissionCodes y AccessScope. ⚠ declarado Conformist"| flota
  iam --> com
  iam --> mon
  iam --> fon
  flota -->|"Published Language: vistas report. ⚠ Reportes repite reglas del historial"| rep
  com -->|"vistas y fachada: dos canales"| rep
  mon -->|"vistas"| rep
  fon -->|"vistas"| rep
  org -->|"vistas"| rep
  loc -->|"vistas"| rep
  fab -->|"ACL en Monitoreo: DeviceRegistry"| mon
  cial -.->|"⚠ contexto que falta"| flota
```

- **Separate Ways:** Localización con Identidad y acceso; Fondos con Compras. Los siete servicios externos de Millennium no se integran.
- **Plataforma, no dibujada:** `audit`, `documents`, `notifications` e `imports`. Por los puertos de `audit`, Compras, Localización e Imports llegan a Identidad y acceso y a Organización sin declararlo en sus dependencias (H-18).

## 6. Mapa de contextos propuesto

No cambia ninguna frontera física. Cambia lo que el mapa declara, y añade Comercial condicionado.

```mermaid
flowchart LR
  subgraph FL["Flota<br/>módulos: fleet, vehiclecatalog"]
    flota[Flota]
  end
  subgraph IA["Identidad y acceso<br/>módulos: iam, núcleo del acceso de shared"]
    iam[Identidad y acceso]
  end
  mon[Monitoreo<br/>módulo: equipment]
  com[Compras y cuentas por pagar<br/>módulo: procurement]
  fon[Fondos<br/>módulo: funds]
  org[Organización<br/>módulo: organization]
  loc[Localización<br/>módulo: localization]
  rep[Reportes<br/>módulo: reporting]
  fab[Fabricante del equipo<br/>sistema externo]
  cial[Comercial<br/>futuro, sujeto a los requisitos del negocio]

  flota <-->|"mutua en ejecución, declarada: fachada y puerto UnitPurchases. Compras pregunta a Flota quién ve una unidad"| com
  mon <-->|"mutua en ejecución, declarada: fachada y tres puertos. Monitoreo decide dónde actúa su permiso"| com
  mon <-->|"un solo modelo en la instalación, declarado. Dueño del registro sujeto a la pregunta 2"| flota
  flota <-->|"mutua declarada: fachada y puerto UnitFundAssignments"| fon
  org <-->|"mutua declarada en colaboradores: fachada y dos puertos"| iam
  org -->|"fachada partida por cliente"| flota
  org --> mon
  org --> com
  org --> fon
  loc -->|"fachada. Sin políticas de un contexto, sujeto a la pregunta 6"| com
  loc --> org
  loc --> flota
  iam -->|"Shared Kernel declarado: núcleo del acceso"| flota
  iam --> com
  iam --> mon
  iam --> fon
  flota -->|"Published Language: vistas con vencida, estadía y marca de próxima a resolución"| rep
  com -->|"un canal"| rep
  mon --> rep
  fon --> rep
  org --> rep
  loc --> rep
  fab -->|"ACL en Monitoreo"| mon
  flota -->|"ACL en Comercial. Protocolo por fijar con sus requisitos"| cial
  cial -.->|"puerto UnitContracts"| flota
  cial -->|"vistas: contratos, inicial pactada, mora"| rep
```

- **Sobre las aristas mutuas.** Evans 2004 no tiene un patrón para dos contextos de un mismo equipo que cooperan en una transacción. «Partnership» es de Vernon (2013) y de la *Reference* de Evans (2015); no lo uso como fundamento. Lo propuesto es declarar el hecho, no nombrarlo con un patrón que no aplica.
- **Sobre «Shared Kernel».** El mapa lo niega porque hay un solo equipo. El núcleo del acceso se cuida, sin embargo, con las tres reglas que Evans da para él (designado, pequeño, cambia con acuerdo) y con `SharedKernelTests`. Llamarlo por su nombre no crea una frontera: describe código compartido.

## 7. Recomendaciones por contexto

| Contexto | Decisión | Justificación |
|---|---|---|
| Comercial | Crear, cuando haya requisitos | Es el Core Domain y no tiene modelo (H-01). Hoy: congelar y completar la lista de deuda |
| Flota | Mantener | Cohesión real alrededor de la habilitación. Se descarga al crear Comercial |
| Monitoreo | Mantener; redefinir en el mapa la relación con Flota en la instalación | Frontera real en el inventario, artificial en la instalación (H-05) |
| Compras y cuentas por pagar | Mantener; redefinir tres piezas | H-06, H-07 y la copia de H-04 |
| Fondos | Mantener | Sin piezas ajenas. Cuatro preguntas al negocio |
| Organización | Mantener; redefinir su borde de colaboradores en el mapa | H-13, H-15, H-30 |
| Identidad y acceso | Mantener; redefinir H-12 y la declaración del núcleo | H-12, H-16 |
| Localización | Mantener; posponer H-11 | Depende de Contabilidad |
| Reportes | Redefinir piezas | Flota publica sus tres reglas (H-08). Declarar provisional lo de H-09 |
| Plataforma | Mantener | Correcciones menores (H-18 a H-20, H-23) |

**Alternativas evaluadas y descartadas**

- **Fusionar Monitoreo en Flota.** Eliminaría la ficción de traducción en la instalación. Perdería una frontera que el negocio reconoce (área, rol, fabricante) y metería la capa hacia el fabricante en Flota. Sin la respuesta 2, no.
- **Mover `vehicle_equipments` a `equipment`.** Las instalaciones sin equipo del inventario (lo de fábrica, los GPS heredados) quedarían huérfanas, y la habilitación preguntaría a Monitoreo en cada lectura.
- **Mover `employees.user_id` a `iam`.** Cambia tres escrituras por un tercer puerto. La dependencia sigue siendo mutua.
- **Fusionar Organización e Identidad y acceso.** Mezclaría el modelo de seguridad con el de personal. Hay dos actores con separación de funciones exigida.
- **Repartir `PermissionCodes` por contexto.** `iam` y `reporting` necesitan permisos ajenos; habría más piezas para el mismo acoplamiento.
- **Sacar la carga inicial a un módulo de migración.** Unas 2.400 líneas de un proceso que quizá corre una vez.
- **Dividir Compras en compras y por pagar.** Rompería una invariante transaccional. Bastan los módulos internos.
- **Retirar `FleetForCommercial`.** Es barato, pero pierde trabajo probado. Basta no tratarla como contrato estable.
- **Renombrar `fleet_equipments`, los códigos `seguridad.*` o `stock.*`.** Tocan llaves, roles asignados y contratos de API por un beneficio nominal.

## 8. Trade-offs

**Comercial: esperar o crear ya**

- Se gana esperando: un modelo hecho con requisitos reales.
- Se pierde: cada regla nueva consolida la inferencia, y la carga inicial fija datos que Comercial heredará.
- Cambiaría la decisión: que el negocio entregue los requisitos, o que una función nueva necesite el contrato.

**Instalación: mantener el registro en `fleet`**

- Se gana: cero costo de código; la habilitación lee lo suyo sin preguntar.
- Se pierde: una invariante vigilada solo por una prueba, y cada cambio de Monitoreo toca `fleet`.
- Sobre D-335: su argumento («moverlo obligaría a Flota a leer de `equipment` en su transacción») no discrimina, porque `fleet` ya bloquea y escribe el equipo en su transacción (`InstallationDevices.java:74,146`). El argumento que sí vale es otro: hay instalaciones sin equipo del inventario, y la puerta de Disponible las lee.
- Cambiaría la decisión: que la asignación tenga ciclo propio (agenda, técnico, orden de trabajo).

**Vínculo colaborador–cuenta: mantener**

- Se gana: la lectura barata de la ficha y la unicidad por empresa en una tabla.
- Se pierde: toda operación del vínculo cruza la frontera en una transacción.
- Sobre D-333: la frontera se justifica por reemplazabilidad. Un proveedor externo reemplazaría la autenticación. No reemplazaría la autorización por empresa, sede, marca y área, que está tejida con la estructura.
- Cambiaría la decisión: un plan real de inicio de sesión externo.

**Transacciones conjuntas entre contextos: mantener**

- Se gana: consistencia inmediata en reglas que la piden (la salida corta el acceso; la factura crea la unidad).
- Se pierde: autonomía. Compras no registra una factura si Flota falla.
- La alternativa, eventos, el proyecto la excluye (mapa §5.2) y no es un patrón de Evans 2004.

**`purchase_exchange_rate_type`: esperar a Contabilidad**

- Se gana: no mover una columna dos veces.
- Se pierde: un genérico con una decisión que Comercial puede contradecir (el tipo de una venta no es el de una compra).

**Costo de Compras en el frontend: que las vistas traigan lo decidido**

- Se gana: un cambio fiscal toca una sola carpeta.
- Se pierde: dos fachadas y dos componentes que tocar. Tolerable mientras solo exista una regla fiscal.

## 9. Plan incremental

**Fase 0: decidir y documentar, sin código**

1. Corregir el mapa:
   - el dueño de la instalación, en una sola frase (línea 20 frente a línea 383);
   - 26 clases y 18 puertos (línea 61 dice 21 y 17);
   - doce grupos de permisos (§5.3 dice diez);
   - «tuvo contrato», sin «y cuántos» (línea 227);
   - quitar «nunca al revés» de la relación entre `iam` y `organization` (línea 118);
   - el sentido de las dependencias del frontend, que se invierte en cuatro pares (§8).
2. Corregir el catálogo §6:
   - las dos afirmaciones «ninguno hoy» que no se sostienen (§4);
   - la lista completa de semántica de Comercial (H-01 a H-04, H-09);
   - las operaciones con transacción obligatoria entre contextos (H-25);
   - `DocumentSeeOther` junto a la deuda de `imports`.
3. Declarar la relación Flota–Monitoreo en la instalación como un solo modelo en ese punto, y el núcleo del acceso como compartido.
4. Corregir `DOC/contextos/localization.md:214,278`, que aún dice que Flota guarda montos (hecho reportado).
5. Llevar al negocio las preguntas de §11.

**Fase 1: integridad, bajo riesgo**

1. H-06: Compras pregunta a Flota las unidades vistas, por lote.
2. H-07: `fetchPendingArrivalDevices` aplica la regla en `equipment`.
3. H-08: Flota publica en sus vistas «vencida», la estadía y una marca del estado en lugar del código `CUSTODIA`.
4. H-12: reescribir los Javadoc del núcleo y revisar `wholeCompanyPermissions` de la sesión.
5. H-26: fallar al arrancar si no hay exactamente un `UnitPurchases`, en vez de confiar solo en la prueba.
6. Añadir `registerMigratedUnits` a `FleetContextFacadeTransactionTests` (hecho reportado: es el único `MANDATORY` sin aserción).

**Fase 2: orden interno, sin mover fronteras**

1. Partir `OrganizationContextFacade` por cliente (D-351).
2. Módulos internos en Compras y en Organización (ya declarados pendientes).
3. H-14: las vistas del puerto traen ya decidido el crédito fiscal y el divisor; los textos pasan a un espacio de Compras.
4. H-15: Organización responde quién ve los datos personales.
5. Unificar «entrega» dentro de Flota (H-29), con la respuesta 5.
6. Higiene: H-20, H-23, H-24.

**Fase 3: depende del negocio**

1. Comercial: modelo, carga inicial de contratos, migración de caminos, permisos y traspaso.
2. Instalación: mover o no el registro, según la respuesta 2.
3. `purchase_exchange_rate_type`, según la respuesta 6.
4. Fondos: lectura de cesiones, filtro por fondo, regla de estado, lenguaje.
5. Plantillas de correo declaradas por quien pide, antes de los avisos de cobranza.

## 10. Hechos, inferencias e incertidumbres

**Hechos (verificados en persona en esta pasada)**

- La semilla de caminos, permisos y estados de V1 citada en H-01 y H-03.
- `UnitContracts` no tiene implementador y `FleetForCommercial` no tiene cliente.
- V19 quitó la columna y el chequeo que ataban el estado Instalado a la unidad. La base conserva solo «una instalación abierta por equipo».
- `PurchaseInvoiceVinChecks` repite el cuerpo de `VehicleAccessPolicy.sees`.
- Reportes compara `due_at <= now` igual que dos consultas de `fleet`, y ordena la estadía distinto que la vista de la fila vigente.
- 9 de 20 métodos `MANDATORY`; 26 clases y 18 puertos; 132 llaves, 33 contra el sentido; 12 grupos, 128 constantes.
- `access_scope_reaches_country` se borró en V21.
- Los tres repositorios quedaron sin cambios.

**Inferencias**

- Los motivos `DEVOLUCION_VOLUNTARIA`, `OTROS_INCUMPLIMIENTOS`, `AUTORROBO` y `FRAUDE` son de Comercial (por el lenguaje, no por una regla que los lea).
- «Próximas a resolución» y la brecha de días son conceptos del Core.
- La sesión informa como permiso de toda la empresa uno limitado a un área (H-12); no lo reproduje.
- Tras elevar a SYSTEM, las entidades del módulo que llama quedan separadas (H-27).
- Los subdominios de §2.

**Incertidumbres**

- Si `changed_at` del historial puede ser anterior al cambio previo (impacto de H-08).
- Si Spring Modulith 2.1.1 acepta los cinco tipos de `imports` usados sin `@NamedInterface`; no ejecuté `ModularityTests`.
- Si falta una regla que impida ceder una unidad robada o en traspaso.
- Si una sola cuenta del fabricante sirve a todas las empresas.
- Si `PurchaseAccessPolicy` y el predicado de `ChangeLogAccessPolicy` son equivalentes.

## 11. Preguntas para los expertos del dominio

1. **¿Una unidad en Activo es siempre una unidad con contrato vigente?** Si sí, Activo, Custodia y En traspaso son proyecciones del contrato y Comercial las ordenará. Si no (flota propia, préstamo), Flota conserva un ciclo propio.
2. **A Monitoreo: ¿la asignación del GPS tendrá vida propia (agenda, técnico, orden de trabajo, garantía del trabajo)? ¿Operaciones sigue registrando e ingresando equipos?** Si hay ciclo propio, el registro pasa a `equipment` y Flota lee solo qué tipos tiene puestos. Si no, el mapa declara un solo modelo en ese punto. Si Operaciones sigue escribiendo el inventario, pesa más la opción de un solo contexto.
3. **Al vencer las 48 horas de Contrato firmado, ¿se cae el contrato o solo la reserva?** (pregunta 7 del mapa). Si se cae el contrato, la regla es de Comercial y Flota solo recibe la orden de liberar.
4. **¿Quién decide que un conductor incumplió, devolvió voluntariamente o que un contrato se resuelve: la cobranza u Operaciones?** (amplía la pregunta 8). De ello depende qué caminos entran a la lista de «ordenados por otro contexto» y de quién es «próximas a resolución».
5. **¿Qué termina una entrega: entrar a Puesta a punto, resolver el contrato o entregar a otro cliente?** Decide cuál de las dos reglas de Flota se queda.
6. **A Contabilidad: ¿usar el tipo de cambio venta en las compras de Perú es norma tributaria para toda operación, o política de cuentas por pagar? ¿Con qué tipo se convertirán las cuotas?** (amplía la pregunta 9). Si es norma general, se queda en Localización con un nombre sin «compras». Si depende de la operación, sale de `countries`.
7. **Cuando exista el contrato, ¿la inicial que descuenta el pago al concesionario se tomará del contrato o la seguirá declarando el concesionario?** (pregunta 3). Si se toma del contrato, Compras deja de guardarla.
8. **¿La carga del libro de stock se volverá a usar? En el libro, ¿un propietario distinto de la empresa significa siempre contrato completado, o también venta directa?** (pregunta 15). Si se repite, la lectura de las columnas de habilitación pasa a Flota. Si hay ventas directas, el historial migrado afirma contratos que no existieron.
9. **¿Puede existir un contrato sin que la unidad haya pasado por Contrato firmado ni Activo en el sistema?** Si sí, la guarda de hoy deja anular unidades con contrato.
10. **¿Hay un plan con fecha para delegar el inicio de sesión a un proveedor externo? ¿El padrón de colaboradores se usa aunque no tengan cuenta?** Si no hay plan y el padrón existe sobre todo para dar acceso, colaboradores e identidad son un contexto con dos módulos.
11. **A Contabilidad: ¿a qué fondo está cedida cada unidad es información para cualquiera que vea la unidad? ¿Qué pasa con la cesión cuando la unidad se roba o se traspasa?** (con las preguntas 14 y 16 del mapa).
12. **¿Alguien decide algo con la brecha de días o con las 72 horas de «por vencer»?** Si se usan para actuar, son reglas de un contexto y deben salir de Reportes.
13. **¿Quién contrata y controla la póliza de la unidad, y condiciona alguna regla?** Si condiciona la habilitación, es de Flota; si es parte del producto, de Comercial.
14. **¿Quién registra y da de baja a los colaboradores: Administración o el administrador de accesos? ¿Dónde se registran las vacaciones y licencias?** Decide si esos permisos son de seguridad y si el bloqueo debe derivarse de un registro de personal.

## 12. Lo que no se cubrió

**Lo que no se leyó o se leyó en parte**

- El diccionario de datos (`DOC/diccionario-de-dtos-millennium-mobility.md`, la autoridad de las decisiones D-xxx). El juez no lo encontró por el nombre del archivo y no lo leyó: las decisiones se citan como las refieren el mapa, el catálogo y los documentos de `contextos/`.
- Del mapa, en esta pasada no leí §5, §6.1 a §6.3, §6.5 a §6.7, §7, §8 ni §10. Las citas de esas secciones vienen de las verificaciones por alcance.
- La mayor parte de las clases de cada módulo: repositorios, persistencia JPA, recursos REST y fábricas de vistas.
- Casi todas las pruebas, salvo nombres y aserciones puntuales.
- En el frontend: stores, ensambladores, specs y e2e.
- Las migraciones V2 a V18 y V22 a V37, salvo las citadas.
- Las políticas RLS.
- Varios conteos de los lectores, que no se repitieron: anotaciones de permiso, consumidores por método de fachada, cifras de i18n.

**Pruebas no ejecutadas.** Ninguna: ni `ModularityTests`, ni `CrossModuleForeignKeysTests`, ni `depcruise`. Lo que este informe dice de ellas sale de leerlas.

**Fuentes del negocio no disponibles.** No hubo entrevistas. Los correos del 09/11 y del 16/11 se consultaron solo por búsqueda. Los modelos de los siete servicios externos no están documentados.

**Capítulos de Evans citados.** 2 (lenguaje ubicuo), 4 (capas), 5 (módulos), 6 (agregados), 9 (conceptos implícitos), 14 (Bounded Context, Context Map, Shared Kernel, Conformist, Anticorruption Layer, Open Host Service, Published Language, estrategia de contextos), 15 (Core Domain, subdominios genéricos, mecanismos cohesivos) y 17 (minimalismo en el diseño estratégico).

**Conceptos no usados por no ser del libro de 2004.** Subdominio de soporte y Partnership (Vernon, 2013; Evans, *Reference*, 2015), eventos de dominio como patrón, CQRS, Event Storming y Bounded Context Canvas.