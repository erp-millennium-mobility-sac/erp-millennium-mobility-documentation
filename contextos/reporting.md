# Contexto `reporting` — ERP Millennium Mobility

**Fuente:** diccionario de datos, D-232 a D-237, con D-239, D-248, D-280, D-288, D-320 y D-321; §10.5 y §11.9 del diccionario, P11 de [procesos y pantallas](../procesos-y-pantallas-millennium-mobility.md), la guía funcional y la plantilla del cliente `STOCK_MILLENNIUM_2026_EXPORTABLE FINAL.xlsx`. Si este documento y el diccionario no coinciden, manda el diccionario.

La capa de lectura: los reportes que cruzan contextos. Lee por SQL y nunca escribe.

## 1. Qué es y qué no es

| Qué | Dónde | Permiso |
|---|---|---|
| Indicadores de la flota | Herramientas › Reportes, pestaña Indicadores | `reportes.ver` |
| Brecha de días por unidad | Pestaña Brecha de días | `reportes.ver` |
| Diferencia por inicial por unidad | Pestaña Diferencia por inicial | `reportes.ver` y `stock.ver_costos` |
| Exportable de stock, 52 columnas | Botón «Exportar stock» | `reportes.ver`; los montos, con `stock.ver_costos` |

En la semilla tienen `reportes.ver` el superadministrador, el administrador de empresa, Operaciones y Contabilidad (D-232).

**Dónde vive (D-232).** Un módulo `reporting`, capa de lectura: no escribe, no tiene tablas propias ni pantallas de escritura. Lee por SQL las vistas que cada contexto publica para él —nunca sus tablas (D-304)—, bajo la Row Level Security de quien consulta, y pide a sus dueños, por sus fachadas, las reglas que tienen dueño, porque escribirlas de nuevo en SQL daría otro número y un reporte nunca debe decir otra cosa que la ficha de la unidad:

| Regla | Dueño | Por dónde llega |
|---|---|---|
| Estado de habilitación con lo que falta, entrega vigente, primera entrega y si la pantalla aplica a la unidad | `fleet` | `FleetForReporting.fetchReportFacts` (D-300, D-351) |
| Estado de pago y fecha base de la unidad, sin montos | `procurement` | `ProcurementContextFacade.fetchUnitPaymentFacts` (D-348) |
| Brecha de días | `reporting` | `DayGapPolicy`, de su dominio, con la primera entrega y la fecha base (D-348) |
| Proveedor, factura, notas, valor del vehículo, valores en moneda funcional, pagos que alcanzan la unidad, la inicial congelada y el área de la factura | `procurement`, que lo calcula | `ProcurementContextFacade.fetchUnitPurchaseCosts` (D-280) |
| Quién lee la compra de una unidad y quién sus montos: `reportes.ver` o `stock.ver_costos` en su empresa, su marca y el área de su factura, en una misma asignación | `procurement`, que lo decide (D-317) | `ProcurementContextFacade.fetchReadablePurchases`, por lote (D-321) |

**Las vistas que lee (D-304).** Cada dueño publica lo que `reporting` lee de él: su lenguaje publicado (*Published Language*). Las 16 primeras nacieron juntas en `V20__publish_the_views_reporting_reads.sql`, en un bloque por dueño; desde entonces, un cambio o una vista nueva van en una migración del dueño, como V25 de `equipment` y V28, V31 y V38 de `fleet`. Un dueño cambia sus tablas mientras su vista siga diciendo lo mismo, y una consulta de `reporting` no se rompe porque otro contexto renombró una columna. Cada vista es `security_invoker`, así la Row Level Security de sus tablas se aplica a quien consulta, y `erp_mm_app` solo la lee.

| Dueño | Vistas |
|---|---|
| `fleet` | `report_units` (las unidades no anuladas), `report_vehicle_statuses`, `report_status_change_reasons` (`id`, `code`, `held_by_authority`), `report_unit_current_status_changes` (la fila vigente del historial de cada unidad no anulada y si su tolerancia está vencida, `is_overdue`), `report_unit_status_stays` (cada estadía de una unidad en un estado, de `entered_at` a `left_at`, sin fin si sigue ahí), `report_unit_open_installations`, `report_unit_stock_facts` |
| `procurement` | `report_unit_purchase_orders`, `report_supplier_payments` |
| `funds` | `report_unit_guarantees` |
| `organization` | `report_companies`, `report_commercial_brands` |
| `localization` | `report_countries`, `report_currencies` |
| `vehiclecatalog` | `report_vehicle_models`, `report_colors` |
| `equipment` | `report_equipment_types` |

La versión de los datos del exportable sigue contando las tablas que hay debajo de esas vistas y de las fachadas que pide: una vista no tiene contador propio.

`reporting` depende solo de `shared`, `documents::acl`, `fleet::acl` y `procurement::acl`. Lo que llega de `fleet` lo traduce su `ExternalFleetService` a `ReportUnitFacts`, y lo que llega de `procurement`, su `ExternalProcurementService` a `ReportUnitPurchase`; ninguna otra clase nombra esos tipos. Cada consulta suya corre contra el esquema de Flyway en una prueba de integración (`ReportsIntegrationTests`).

**Lo que no trae:**
- **Pólizas (columnas 28 a 30 del exportable):** el sistema no registra pólizas; las columnas salen vacías para conservar la plantilla.
- **Excel de la brecha y de la diferencia:** no tienen uno propio; el exportable de stock las trae, columnas 24 y 45.

## 2. Alcance de cada pedido (D-233)

Un reporte es de **una empresa**: `companyId` es obligatorio, porque de ella salen la zona y la moneda funcional, y dos monedas no se suman. `commercialBrandId` es opcional.

- La empresa se lee con `reportes.ver`; sin el permiso, `403 ACCESS_DENIED`, y una empresa que no existe o fuera de ese alcance, `404 COMPANY_NOT_FOUND`.
- Quien tiene `reportes.ver` acotado a marcas lee solo esas marcas. Una marca pedida que no es de la empresa, o que el permiso no lee, no encuentra ninguna unidad.
- Las unidades anuladas no cuentan.
- Los montos siguen a `stock.ver_costos`, por empresa y marca de cada unidad y por el área de su factura, en una misma asignación (D-288). Sin ese permiso las columnas de montos salen vacías.
- **El área de la factura oculta la compra** (D-288). En el exportable, quien no lee con `reportes.ver` la empresa, la marca de la unidad y el área de su factura vigente, en una misma asignación, recibe vacías todas sus columnas de compra, también el número de la orden. Una unidad sin factura vigente no tiene compra que ocultar. Fuera de eso, el reporte no mira el área: las unidades son de todas las áreas.
- **Quién lee la compra y sus montos lo decide `procurement`** (D-317, D-321). `reporting` no repite la regla: le pregunta por lote, con la empresa del reporte, la marca de cada unidad y el área de su factura (`fetchReadablePurchases`), una vez con `reportes.ver` y otra con `stock.ver_costos`. Una unidad sin compra se pregunta sin área. Suyos siguen siendo el alcance del reporte —la empresa y las marcas que lee con `reportes.ver`— y el candado de entrada a la diferencia por inicial, `stock.ver_costos` en la empresa.

## 3. Los reportes

### Indicadores (D-235)

`GET /api/v1/reports/indicators?companyId=&commercialBrandId=`

| Indicador | Cómo sale |
|---|---|
| **% de activación** | Activos / (Activos + Paralizadas) × 100, con un decimal. Activos: familia `productivo`. Paralizadas: familia `recuperacion` —los valores los publica Flota en `fleet::acl`, `UnitStatusCategory`, y Reportes no los escribe a mano (D-344)—, es decir Mecánica, Siniestro, Custodia y Puesta a punto. Sin unidades en ninguna de las dos, no hay porcentaje |
| **Unidades por estado** | Cuenta por estado actual: cada estado activo, y uno inactivo que todavía tiene unidades |
| **Días promedio por estado** | Promedio de las estadías en el estado, con un decimal. Cada estadía la publica Flota (`report_unit_status_stays`): va del cambio que entró en el estado al cambio siguiente de la unidad, en el orden de su historial, o hasta ahora si sigue ahí |
| **Tolerancia vencida** | Unidades cuya tolerancia vigente, la de su fila actual del historial, está vencida, como lo dice Flota (`is_overdue` de `report_unit_current_status_changes`) |
| **Próximas a tolerancia vencida** | Unidades cuya tolerancia vigente todavía no está vencida y vence dentro de las 72 horas siguientes |
| **Próximas a resolución** | Unidades en Custodia con tolerancia vencida o por vencer dentro de 72 horas. Custodia es el único estado que lleva a «Resolución de contrato» |
| **En riesgo de pérdida** | Unidades cuyo motivo actual, el de su fila actual del historial, lleva la marca «en manos de una autoridad» de Flota, sea cual sea su estado: una autoridad las tiene y Millennium no decide cuándo vuelven (D-320) |

**Qué es de Flota y qué es del reporte** (D-320, RPT-R15). Son de Flota, y `reporting` los lee sin escribirlos de nuevo:
- la marca «en manos de una autoridad», de `report_status_change_reasons`, sin ningún motivo escrito en su código;
- si la tolerancia vigente de una unidad está vencida, de `report_unit_current_status_changes.is_overdue`, con la regla del filtro de vencidas del Inventario;
- dónde empieza y dónde acaba cada estadía, de `report_unit_status_stays`, en el orden del historial de la unidad;
- el código de Custodia, de `fleet::acl` (`UnitStatusCode`), que `UnitStatusCodeTests` exige en el catálogo de Flota.

Son definiciones del reporte, de `reporting`, la ventana de 72 horas (`FleetIndicatorsPolicy.WINDOW`) y que Custodia cuente en «Próximas a resolución».

**Qué cuenta como paralizada.** Solo la familia `recuperacion`. Robado, Pérdida total, En traspaso e Inactivo no son paralizadas: son de familia `terminal`, no entran en el porcentaje y no bajan la activación (D-219, D-220, D-235, D-239). Sí se cuentan en Unidades por estado.

### Brecha de días

`GET /api/v1/reports/day-gaps?companyId=&commercialBrandId=&q=&delivered=&page=&size=&sort=`

Unidades con línea vigente. La brecha es la de D-199, que calcula `reporting` con `DayGapPolicy` (D-348): de la fecha base, que publica `procurement` —el primer pago que cubre parte de la unidad o, si ninguno la cubre, la fecha de la factura— a la primera entrega o, sin entrega, a hoy en la zona de la empresa. Ordena por `dayGap`, `baseDate` o `plate`, y después por VIN; sin orden, o con otro campo, la mayor brecha primero. `q` busca en placa y VIN, sin distinguir mayúsculas. `delivered` deja las entregadas alguna vez (`true`) o las que nunca se entregaron (`false`). La página se corta en memoria, porque lo que la ordena sale de reglas que no se escriben dos veces (D-236).

### Diferencia por inicial (D-236, D-248)

`GET /api/v1/reports/initial-differences?companyId=&commercialBrandId=&q=&page=&size=`
`GET /api/v1/reports/initial-differences/totals?companyId=&commercialBrandId=&q=`

Las unidades saldadas del canal de dealers (D-197), con su inicial del cliente mayor que cero, de mayor a menor y después por VIN. La inicial es la congelada al saldar, en la imputación que salda (`payment_allocations.customer_initial`), y una nota posterior no la achica: lo que la nota baja pasa a saldo a favor del proveedor (D-248). Así, un auto de 50 000,00 saldado con 42 000,00 de Millennium y 8 000,00 de inicial sigue con 8 000,00 de inicial aunque después llegue una nota de 10 000,00, que pasa entera a saldo.

Exige `stock.ver_costos` en la empresa: si no, `403 ACCESS_DENIED`. Ese candado de entrada es del reporte. De qué unidades lee los montos lo decide `procurement`, con la marca de cada una y el área de su factura (D-288, D-321): las de una marca que ese permiso no lee no aparecen, ni las de una factura de un área que no lee en la misma asignación que la marca. Los totales van por moneda, con cuántas unidades y cuánto suma cada una, y leen la misma búsqueda que la lista. Como la brecha, corta su página en memoria (D-236).

### Exportable de stock (D-234)

`GET /api/v1/reports/stock?companyId=&commercialBrandId=` con `Accept` de Excel: un documento generado (D-106), en `303` hacia `/api/v1/documents/{id}`, reutilizado si es idéntico; con demasiados documentos en curso, `503 DOCUMENTS_BUSY` ([documents.md](documents.md)). Una fila por unidad no anulada de la empresa, con los encabezados y el orden exactos de la plantilla, hoja `STOCK`, en cualquier idioma; solo el estado de la habilitación sigue el idioma del pedido. El día de la empresa entra en el pedido, porque la brecha cambia de un día a otro sin que nada más cambie, y el alcance del documento junta las asignaciones de `reportes.ver` y de `stock.ver_costos`, con su empresa, su sede, su marca y su área: quien no ve montos nunca recibe el archivo de quien sí, ni quien lee un área el de quien lee otra.

| # | Columna | Sale de |
|---|---|---|
| 1 | N° | `legacy_number`; vacío en una unidad que no vino del Excel |
| 2 | LLAVE | El grupo de la llave duplicada; `NO TIENE` sin duplicado o sin grupo |
| 3, 4, 6 | PLACA, VIN, MOTOR | La unidad |
| 5 | ESTADO DE HABILITACIÓN | §11.9, con lo que falta entre paréntesis: «Sin equipo (GPS)» |
| 7 a 10 | MARCA, MODELO, COLOR, AÑO | El catálogo y la unidad |
| 11, 35, 36 | PROVEEDOR, FACTURA, FECHA DE FACTURA | La línea vigente |
| 12 | DUPLICADO DE LLAVES | Su serial; `SI` sin serial; `NO` sin duplicado |
| 13 | EN PLANTA | `SI` con fecha de ingreso |
| 14, 15 | INMATRICULACIÓN / TÍTULO, FECHA DE TÍTULO | La unidad |
| 16, 17 | TIVE, PLACAS | `SI` con documento vigente y con placas físicas |
| 18, 19 | GPS, FECHA DE INSTALACIÓN DE GPS | Instalación abierta |
| 20, 21 | PANTALLA, FECHA DE INSTALACIÓN DE PANTALLA | `NO CORRESPONDE` si la pantalla no aplica a la unidad, como lo dice `fleet` con la regla de la habilitación: su tipo de equipamiento activo y los requisitos de equipos lo aplican al tipo de vehículo del modelo (FLT-R163, D-300); `SI` y `DE FÁBRICA` si el modelo la trae; si no, su instalación abierta. Lo deciden esos datos, nunca un nombre |
| 22 | ENTREGADO | `SI` mientras la entrega sigue vigente: no volvió a Puesta a punto (D-216) |
| 23 | FECHA DE PRIMERA ENTREGA | La primera, también en una unidad recolocada |
| 24 | BRECHA DE DÍAS DE HABILITACIÓN | D-199 |
| 25 a 27 | SOAT, FECHA INICIO SOAT, FECHA FIN SOAT | Documento vigente |
| 28 a 30 | PÓLIZA, FECHA INICIO DE PÓLIZA, FECHA FIN DE PÓLIZA | Siempre vacías |
| 31, 32 | SAT, FECHA DECLARACIÓN SAT | El estado y la fecha de la última declaración cargada |
| 33 | GARANTÍA MOBILIARIA | `SI` con cesión abierta, leída de las cesiones de `funds` como modelo de lectura |
| 34 | ORDEN DE COMPRA | La orden de la factura de la línea vigente |
| 37 | PRECIO DE FACTURA | Monto |
| 38 a 40 | NC / ND, FECHA NC / ND, VALOR NC / ND | Notas vigentes: números unidos por `/`, la primera fecha, el total (monto) |
| 41 | VALOR DEL VEHÍCULO | §9.6 (monto) |
| 42, 43 | OPERACIÓN DE PAGO, FECHA DE PAGO | Pagos vigentes que alcanzan la unidad: sus operaciones unidas por `/`, y la fecha del primero (guía) |
| 44 | MONTO DE PAGO | Suma de esos pagos completos, una vez cada uno, repetida en las filas del bloque (guía); si están en dos monedas, cada una por separado (monto) |
| 45 | DIFERENCIA POR INICIAL | La inicial del cliente congelada al saldar, que una nota posterior no achica (D-248); vacía si la unidad no está saldada con inicial (monto) |
| 46, 47 | MONEDA, TC | La factura |
| 48, 49 | PRECIO DE COMPRA PEN, VALOR CONTABLE PEN | En la moneda funcional de la empresa (D-159): el valor del vehículo y su costo sin impuesto (monto) |
| 50 | PROPIETARIO | A quién se traspasó (D-223); sin traspaso registrado, la razón social de la empresa, que es quien figura en el registro. Una unidad En traspaso dice la empresa hasta que se registra su traspaso (D-239) |
| 51 | DECLARACIÓN DE STOCK | Última entrada a Disponible, así una unidad recolocada dice cuándo volvió a estar lista |
| 52 | TIPO DE VEHÍCULO | El catálogo |

**Qué sale vacío.** Las columnas 28 a 30, siempre. Las de compra (11 y 34 a 49), en una unidad sin línea vigente y en una cuya factura es de un área que quien exporta no lee con `reportes.ver` en la marca de la unidad (D-288). Los montos (37, 40, 41, 44, 45, 48 y 49), para quien no tiene `stock.ver_costos` en la empresa, la marca de la unidad y el área de su factura, en una misma asignación. Las filas van por N°, las que no lo tienen al final, y después por VIN.

**Versión del documento (D-237).** La versión de sus datos junta las de `data_versions` de cada tabla bajo las vistas que lee, que `reporting` encuentra en el catálogo de la base sin nombrarlas, con la versión de lo que le responden `fleet` y `procurement` por sus fachadas —las unidades y su historial de estados, sus documentos, equipos, llaves, declaraciones y cesiones, el catálogo, las empresas y sus marcas, y las compras, las notas, los pagos, los proveedores, las monedas y los tipos de cambio—: un cambio confirmado en cualquiera de ellas cambia la versión (regla 6.4). Suma además el día de hoy en la zona de cada empresa, porque la brecha de días crece sola. El diseño de las columnas tiene además su propia versión (`stock-columns=3`): cambiar cómo se lee una columna la sube, para que no se sirva un archivo generado con la regla anterior.

### Pantalla

Ruta `/reports`, carpeta `reporting`, opción Herramientas › Reportes. Permiso `reportes.ver` en la ruta y en el menú. Arriba, el filtro de empresa (`mm-company-filter`, que ofrece solo las empresas donde la sesión tiene `reportes.ver`), el de marca comercial y «Exportar stock» a la derecha. Tres pestañas: Indicadores, Brecha de días y Diferencia por inicial, que se ofrece solo a quien tiene `stock.ver_costos` en la empresa elegida.

**La unidad desde su VIN.** En las listas de la brecha de días y de la diferencia por inicial, el VIN de cada fila abre la ficha de la unidad, que una unidad sin placa también tiene. El enlace aparece solo a quien tiene `stock.ver` en la empresa del reporte; a quien lee los reportes sin leer las unidades, el VIN es texto, porque un enlace que no podría abrir sería un callejón (`DESIGN.md`, revisión 87). Los cuatro roles del sistema con `reportes.ver` tienen `stock.ver`, así que la condición cuenta solo para un rol propio.

## 4. Reglas

Las pruebas del backend son del módulo `reporting`, salvo `ModularityTests`, que es de la raíz, `JdbcDataVersionsTests`, de `shared`, y `PurchaseCostBrandCharacterizationTests` y `ProcurementContextFacadeReadablePurchasesTests`, de `procurement`; las de la pantalla son `reports-view.spec.ts`, `reports.store.spec.ts` y `e2e/reports.spec.ts`.

| Id | Regla | Fuente | Capa | Prueba | Estado |
|---|---|---|---|---|---|
| RPT-R01 | `reporting` no escribe, y depende solo de `shared`, `documents::acl`, `fleet::acl` y `procurement::acl` | D-232, D-280 | Servicio | `ModularityTests` | ✅ |
| RPT-R02 | Las reglas con dueño se piden a su dueño, por la interfaz que cada uno hizo para `reporting` (`FleetForReporting`, D-351): a `fleet::acl`, la habilitación, la entrega vigente, la primera entrega y si la pantalla aplica; a `procurement::acl`, el costo de compra, sus notas y sus pagos, quién los lee, y el estado de pago con la fecha base. La brecha de días es de `reporting`, que no tiene otro consumidor: la cuenta `DayGapPolicy` de la fecha base a la primera entrega o, sin entrega, a hoy en la zona de la empresa | D-232, D-280, D-300, D-321, D-348 | Dominio, Servicio | `DayGapPolicyTests`, `ReportsIntegrationTests` | ✅ |
| RPT-R03 | Un reporte es de una empresa que el llamante lee con `reportes.ver`; si no, `404 COMPANY_NOT_FOUND`. Una asignación acotada a marcas lee solo esas | D-233 | Servicio | `ReportsIntegrationTests` | ✅ |
| RPT-R04 | Las unidades anuladas no cuentan | D-233 | Servicio | `ReportsIntegrationTests` | ✅ |
| RPT-R05 | El exportable conserva los 52 encabezados y el orden de la plantilla, en cualquier idioma | D-234 | Servicio | `ReportsIntegrationTests` | ✅ |
| RPT-R06 | Los montos siguen a `stock.ver_costos` por empresa, marca y área de la factura, en una misma asignación, y ese permiso entra en el alcance del documento. De qué unidades se leen lo decide `procurement` (PRC-R225 de [procurement.md](procurement.md)): `reporting` se lo pregunta por lote (`fetchReadablePurchases` con `stock.ver_costos`) y no repite la regla | D-234, D-288, D-321 | Servicio | `ReportsIntegrationTests`, `StockRowsTests`, `PurchaseCostBrandCharacterizationTests`, `ProcurementContextFacadeReadablePurchasesTests` | ✅ |
| RPT-R07 | Robado, Pérdida total, En traspaso e Inactivo no cuentan como paralizadas: son de familia terminal. Sí se cuentan en Unidades por estado | D-235, D-239 | Dominio, Servicio | `FleetIndicatorsPolicyTests`, `ReportsIntegrationTests` | ✅ |
| RPT-R08 | La diferencia por inicial exige `stock.ver_costos` en la empresa —un candado de entrada del reporte, no la regla de cada compra— y totaliza por moneda | D-236, D-321 | Servicio, Frontend | `ReportsIntegrationTests`, `e2e/reports.spec.ts` | ✅ |
| RPT-R09 | Cada tabla que muestra un documento tiene sus casillas en `data_versions` | D-237 | Base | `ReportsIntegrationTests`, que lee la versión del exportable y falla si una de sus tablas no tiene casillas, y `JdbcDataVersionsTests`, que exige a cada tabla con casillas sus dos disparadores | ✅ |
| RPT-R10 | La diferencia por inicial es la inicial del cliente congelada al saldar, la de la imputación que salda, que una nota posterior no achica: «Diferencia por inicial» lista los saldados con inicial mayor que cero, y la columna 45 del exportable la lee. El diseño del exportable va en su versión 2. La inicial llega de `procurement::acl`, que la responde congelada | D-248, D-236, D-280 | Servicio | `ReportsIntegrationTests` | ✅ |
| RPT-R11 | El área de la factura de una unidad oculta su compra: sin `reportes.ver` en su empresa, su marca y esa área en una misma asignación, el stock deja vacías sus columnas de compra y el número de su orden, y la diferencia por inicial no la muestra sin `stock.ver_costos` con la misma regla. La regla es de `procurement` (PRC-R225 de [procurement.md](procurement.md)): `reporting` le pregunta por lote, con la empresa del reporte, la marca de cada unidad y el área de su factura, que le dio `fetchUnitPurchaseCosts`, una vez con `reportes.ver` y otra con `stock.ver_costos` (`fetchReadablePurchases`); una unidad sin compra se pregunta sin área. Suyo es solo el candado de entrada a la diferencia por inicial (RPT-R08). La brecha de días no mira el área: no muestra montos ni números de compra | D-288, D-317, D-321 | Servicio | `ReportsIntegrationTests`, `StockRowsTests`, `ProcurementContextFacadeReadablePurchasesTests` (`procurement`) | ✅ |
| RPT-R12 | Las columnas 20 y 21 dicen si la pantalla aplica a la unidad como lo dice `fleet::acl` (`screenApplies`), con la regla de la habilitación: su tipo de equipamiento activo y su fila activa para el tipo de vehículo del modelo (FLT-R163). Con la pantalla desactivada en el catálogo, `NO CORRESPONDE`. El diseño del exportable va en su versión 3 | D-300, D-237 | Servicio | `StockRowsTests`, `FleetContextFacadeReportFactsTests` (`fleet`), `ReportsIntegrationTests` | ✅ |
| RPT-R13 | `reporting` lee solo las vistas `report_*` que publican sus dueños, nunca una tabla de otro contexto; cada una la crea una migración con `security_invoker`, nombra a su dueño en su comentario, lee solo las tablas de ese dueño —lo comprueba `ReportViewsMigrationTests` con el dueño de cada tabla, el módulo cuya entidad la mapea (`TableOwners`)—, y `erp_mm_app` solo la lee | D-304 | Base, Servicio | `ReportingReadsOnlyPublishedViewsTests`, `ReportViewsMigrationTests`, `HandOverDatabaseScriptTests`, `ReportsIntegrationTests` | ✅ |
| RPT-R14 | «En riesgo de pérdida» (`lossRiskUnits`) cuenta las unidades cuyo motivo actual lleva la marca «en manos de una autoridad» de Flota (FLT-R167), sea cual sea su estado. El motivo actual es el de la fila vigente de su historial, que publica `fleet` en `report_unit_current_status_changes`: cuál es la fila vigente lo decide `fleet`, y `reporting` no lo repite (D-331). La marca se lee de `report_status_change_reasons.held_by_authority`; `reporting` no escribe ningún código de motivo. Un motivo nuevo con la marca, como «Corralón», cuenta sin cambiar `reporting`. La ventana de 72 horas y Custodia en «Próximas a resolución» siguen siendo del reporte. El tablero dice debajo del número «Su motivo está marcado como «en manos de una autoridad»» | D-235, D-320 | Base, Servicio, Frontend | `HeldByAuthorityMigrationTests` (`fleet`), `ReportsIntegrationTests`, `e2e/reports.spec.ts` | ✅ |
| RPT-R15 | Lo que Flota decide de los estados de una unidad, `reporting` no lo calcula: si su tolerancia vigente está vencida lo lee de `report_unit_current_status_changes.is_overdue`, cada estadía con su fin de `report_unit_status_stays`, y el código de Custodia de `fleet::acl` (`UnitStatusCode`). Suyos son la ventana de 72 horas, que una tolerancia todavía no vencida esté por vencer dentro de ella y qué estado cuenta en «Próximas a resolución» | D-320; H-08 de la [auditoría de implementaciones fuera de su contexto](../auditorias/2026-12-11-implementaciones-fuera-de-su-contexto.md) | Base, Servicio | `ReportViewsMigrationTests`, `UnitStatusCodeTests` (`fleet`), `ReportsIntegrationTests` | ✅ |

## 5. Relación con otros contextos

- **`fleet::acl`:** `FleetForReporting.fetchReportFacts(companyId)`, los hechos de cada unidad de la empresa (sección 1), y los valores de Flota que el tablero nombra sin escribirlos a mano: las familias de los estados (`UnitStatusCategory`, D-344) y el código de Custodia (`UnitStatusCode`).
- **`procurement::acl`:** `ProcurementContextFacade.fetchUnitPurchaseCosts(vehicleIds)`, la compra de cada unidad con línea vigente, con el área de su factura, por su `ExternalProcurementService` (D-280). `ReportsIntegrationTests` fija las columnas de compra y de pago del stock, la diferencia por inicial y la brecha, celda por celda, con `stock.ver_costos` en todas las marcas y en una. Y `ProcurementContextFacade.fetchReadablePurchases(permiso, compras)`: de qué unidades lee la sesión la compra, con `reportes.ver`, y sus montos, con `stock.ver_costos`, que decide `procurement` con la empresa, la marca de cada unidad y el área de la factura que le dio `fetchUnitPurchaseCosts`, en una llamada por permiso (D-288, D-321). `reporting` no decide quién lee una compra. Y `ProcurementContextFacade.fetchUnitPaymentFacts(vehicleIds)`, el estado de pago y la fecha base de cada unidad con línea vigente, sin montos, con su versión (`fetchUnitPaymentFactsDataVersion`), para la brecha de días (D-348).
- **Las vistas de los dueños** (D-304): lee `report_*` de `fleet`, `procurement`, `funds`, `organization`, `localization`, `vehiclecatalog` y `equipment`, su lenguaje publicado, y se conforma a él (*Conformist*).
- **Las cesiones de `funds`:** la columna 33 lee la vista `report_unit_guarantees`, que publica `funds`, porque no tiene fachada. `ReportsIntegrationTests` la prueba: `SI` con una cesión abierta, `NO` sin cesión o con la cesión cerrada.
- **Dónde aplica la pantalla:** las columnas 20 y 21 no leen la configuración de los requisitos de equipos: preguntan a `fleet::acl` si la pantalla aplica a la unidad (`screenApplies` de `fetchReportFacts`), que lo responde con la misma regla que la habilitación, la del tipo activo y su fila activa para el tipo de vehículo del modelo (FLT-R163, D-300). La versión del exportable sigue contando esas tablas y `equipment_types`, porque la respuesta de `fleet` depende de ellas (RPT-R09).
- **`documents::acl`:** el exportable de stock es un documento generado (D-106), con su tipo `stock` en `ReportingDocumentKinds` y la versión de sus datos por `ReportingDataVersions`.
- **Los montos de los pagos:** la columna 44 lee el monto y la moneda de cada pago que alcanza la unidad de la vista `report_supplier_payments`, que publica `procurement`; qué pagos la alcanzan lo dice `procurement::acl`.
- **`shared`:** el alcance de quien llama (`CurrentAccessScope`) y los permisos de `PermissionCodes`.
- **Frontend:** la pantalla usa `mm-company-filter` de `organization`, las marcas de la empresa por `OrganizationFacade` y los permisos de la sesión por `IamFacade` (`hasPermissionIn`).

Ningún contexto depende de `reporting`.
