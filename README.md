# Automatizaciones Torres

[Portafolio en español](https://automatizacionestorres.com/desarrollos) · [Portfolio in English](https://automatizacionestorres.com/en/developments) · [English guide](#english-guide)

Desarrollamos e implementamos software a medida, integramos sistemas y automatizamos tareas con IA. También puedes contratar [solo la asesoría tecnológica](https://automatizacionestorres.com/desarrollos#consultoria) y llevar el plan de mejoras a tu equipo.

Un sistema que compara los abonos de Bancolombia con las cuentas por cobrar permitió revisar 100 pagos en unos 10 minutos. Antes, el equipo tardaba cerca de 5 horas. Esta experiencia previa forma parte de los trece recorridos de [Automatizaciones Torres](https://github.com/automatizacionesstorres-arch). En cada uno puedes avanzar paso a paso, pausar la animación y ver qué resuelve el software y cuándo interviene una persona.

**Para explorar el portafolio actual**, abre cualquiera de los enlaces de la tabla. **Para ejecutar los ejemplos de este repositorio**, ve a la [edición local](#edición-local). El código disponible aquí corresponde a una edición anterior.

## Trece recorridos

Las escenas recrean el trabajo con datos ficticios. El estado indica hasta dónde llegó el proyecto original. Hay experiencias previas de integrantes del equipo, herramientas propias y desarrollos en curso. Varios recorridos pueden pertenecer a la misma operación.

| Español | English | Qué resolvió cada herramienta | Estado del proyecto |
|---|---|---|---|
| [Conciliación automática de pagos con Bancolombia](https://demo.automatizacionestorres.com/conciliacion-y-pagos) | [Automated payment matching with Bancolombia](https://demo.automatizacionestorres.com/en/banking-and-payments) | El sistema actualiza el saldo del cliente identificado y vuelve a revisar a diario los pagos sin referencia. | Experiencia previa del equipo en conciliación bancaria. |
| [Detección de errores en la facturación](https://demo.automatizacionestorres.com/cierre-de-facturacion) | [Month-end invoice checks](https://demo.automatizacionestorres.com/en/billing-reconciliation) | El equipo compara los cobros con las facturas y revisa cuáles faltan o tienen un valor distinto. | En uso en una operación regional. |
| [Lectura de facturas con IA y control de anticipos](https://demo.automatizacionestorres.com/facturas-y-revision) | [AI invoice reading and advance checks](https://demo.automatizacionestorres.com/en/invoice-workflow) | La IA lee la factura del correo. Una persona comprueba los anticipos y el saldo antes de pagar. | Herramienta desarrollada para cuentas por pagar. |
| [Pedidos en Slack con control de duplicados](https://demo.automatizacionestorres.com/pedidos) | [Slack order entry with duplicate checks](https://demo.automatizacionestorres.com/en/order-operations) | Si se repite una solicitud, el equipo comprueba si ya existe el pedido antes de crearlo otra vez. | Implementado en distribución. |
| [Portal mayorista conectado a QuickBooks](https://demo.automatizacionestorres.com/portal-de-pedidos) | [Wholesale portal with QuickBooks](https://demo.automatizacionestorres.com/en/customer-order-portal) | Bodega espera la confirmación del pago en QuickBooks para preparar el despacho. | Portal publicado. |
| [Creación y cancelación de pedidos de TikTok Shop y Shopify](https://demo.automatizacionestorres.com/operacion-multicanal) | [Automated order creation and cancellation for TikTok Shop and Shopify](https://demo.automatizacionestorres.com/en/multichannel-operations) | El sistema crea las órdenes de despacho que faltan para ventas activas, cancela las que aún se pueden detener y avisa al equipo cuando hace falta revisar un caso. | Experiencia previa del equipo en comercio electrónico. |
| [Planificador de compras e inventario](https://demo.automatizacionestorres.com/compras-e-inventario) | [Inventory and purchasing planner](https://demo.automatizacionestorres.com/en/inventory-planning) | Compras compara cuánto durarán las existencias con la fecha prevista de la siguiente entrega. | Inventario y compras en uso. La parte financiera sigue en desarrollo. |
| [Tienda con control de pagos y despachos](https://demo.automatizacionestorres.com/tienda-y-operacion) | [Online store with payment and shipping controls](https://demo.automatizacionestorres.com/en/commerce-operations) | El equipo comprueba la transferencia y prepara la versión del producto que eligió el comprador. | Tienda publicada. |
| [Control de anticipos y saldos por viaje](https://demo.automatizacionestorres.com/transporte-y-liquidacion) | [Advance and balance tracking by trip](https://demo.automatizacionestorres.com/en/transport-settlement) | El responsable descuenta los anticipos y revisa qué comprobante falta para autorizar el saldo. | En desarrollo y validación. |
| [Tablero de pedidos pendientes por responsable](https://demo.automatizacionestorres.com/tableros-operativos) | [Open-order dashboard by owner](https://demo.automatizacionestorres.com/en/operational-dashboards) | El tablero muestra quién atiende cada pedido y qué le falta para avanzar. | Herramienta desarrollada por el equipo. |
| [Control de versiones para aprobar informes](https://demo.automatizacionestorres.com/expedientes) | [Version control for report approvals](https://demo.automatizacionestorres.com/en/document-review) | Pidieron abril y llegó mayo. El revisor conserva ambos archivos y solo puede aprobar la corrección vigente. | Demostración funcional. |
| [Agente de IA para solicitudes en Slack](https://demo.automatizacionestorres.com/tickets-con-ia) | [AI agent for Slack requests](https://demo.automatizacionestorres.com/en/ai-ticket-resolution) | El agente revisa las facturas solicitadas en Slack. Confirma las existentes, emite las que cumplen las reglas y deriva las excepciones con su historial. | Experiencia previa del equipo. |
| [Órbita, asistente de IA para preparar consultas](https://demo.automatizacionestorres.com/asistente-de-ia) | [Órbita, AI for project briefs](https://demo.automatizacionestorres.com/en/ai-assistant) | Órbita pregunta qué quieres cambiar y prepara un resumen. Tú lo revisas y decides si lo compartes. | Asistente disponible en la web de AT. |

Los ejemplos se pueden recorrer sin hacer pagos, despachar pedidos ni enviar documentos. Cuando hay cifras, la ficha indica qué se midió y qué se estimó. El valor del tiempo recuperado no equivale a un ahorro de dinero comprobado.

## Edición local

La carpeta `dist` conserva **nueve casos y seis laboratorios** de una edición anterior. Incluye siete casos con funciones desarrolladas, un prototipo y una propuesta de producto con un plan de validación. Los laboratorios permiten cambiar datos de ejemplo para comprobar cómo se manejan los documentos corregidos, los cambios de pedido, las reservas de inventario, los equipos recibidos, los abonos y el seguimiento comercial.

Desde la raíz del repositorio, con una versión reciente de Node.js, inicia la vista previa. No necesitas instalar paquetes ni conectar servicios externos.

~~~sh
node scripts/preview-v38.mjs 4199
~~~

Abre [la vista previa](http://127.0.0.1:4199/), [los laboratorios](http://127.0.0.1:4199/laboratorio) o [los laboratorios en inglés](http://127.0.0.1:4199/en/lab). Al editar una ficha debes volver a generarla. Copiarla o descargarla solo guarda una copia para ti.

### Comprobación local

~~~sh
node --test tests/*.test.mjs
node scripts/validate-v38.mjs
~~~

Las pruebas cubren reglas de negocio, permisos, excepciones y operaciones repetidas. El validador comprueba las 34 rutas de esta edición, sus archivos y las reglas de seguridad del aviso de consentimiento. Si modificas el catálogo local o sus rutas, regenera las páginas con `node scripts/prepare-routes.mjs` y repite las pruebas. Comprueba también la navegación en escritorio y móvil.

- [Guía de los nueve casos y sus rutas](docs/V38_DEVELOPMENTS.md)
- [Reglas y límites de los seis laboratorios](docs/DEMONSTRATION.md)
- [Inventario de archivos de la edición local](docs/PUBLIC_SOURCE_INVENTORY.json)
- [Dossier histórico en español](portfolio-v36/dossier/Automatizaciones_Torres_Portafolio_ES.pdf) · [Previous English portfolio](portfolio-v36/dossier/Automatizaciones_Torres_Portafolio_EN.pdf)

### Privacidad

Los ejemplos locales usan datos ficticios y funcionan sin acceder a sistemas de clientes. La fotografía de portada de esa edición es ilustrativa. La analítica está desactivada en la vista local. En los dominios públicos admitidos requiere consentimiento y excluye el texto de formularios, datos de contacto, documentos y valores introducidos en las simulaciones. Un clic en un canal de contacto solo indica que se intentó abrirlo.

## English guide

We build custom software, integrate systems and automate tasks with AI, from design to rollout. If you only need guidance, you can [hire us for consulting alone](https://automatizacionestorres.com/en/developments#consultoria). Your team can implement the resulting plan in-house.

The table above links to thirteen illustrated walkthroughs in Spanish and English. Follow a payment, order or report from the first request to the decision that needs a person. The examples use fictional data. When figures are available, each story distinguishes reported results from estimates. The value of time saved is not a measure of actual cash savings.

The payment matching and order automation examples draw on the team’s previous work. The first matches bank transfers to outstanding balances and checks unidentified payments daily. The second creates missing orders for active sales, cancels eligible orders before shipment and alerts the team to exceptions. The billing, distribution and inventory examples illustrate systems used in day-to-day operations. The wholesale portal and online store were published. The invoice review and dashboard tools were developed for their respective teams. Financial planning and trip settlement are still in development. The report review is a working demo. Órbita is available on AT’s website, where you can review your brief before sharing it.

This repository preserves an earlier static edition with nine cases and six rule labs. Run the Node.js commands above to preview and test that edition. The local simulations work without an account, external AI or live business systems. Optional analytics stays off locally and requires consent on approved public domains.

## Derechos / Rights

© 2026 Automatizaciones Torres. Todos los derechos reservados. El acceso público permite consultar la demostración. La reutilización, modificación o distribución del código o del diseño requiere autorización. Para otros usos, escribe a automatizaciones.storres@gmail.com. Las fuentes incluidas conservan sus [licencias](dist/assets/fonts).

All rights reserved. Public access permits inspection of the demonstration. Reusing, modifying or distributing its code or design requires permission. Contact automatizaciones.storres@gmail.com to arrange other uses. Bundled fonts retain their own licences.
