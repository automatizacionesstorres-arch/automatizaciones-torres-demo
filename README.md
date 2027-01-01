# Automatizaciones Torres

[Portafolio en español](https://automatizacionestorres.com/desarrollos) · [Portfolio in English](https://automatizacionestorres.com/en/developments) · [English guide](#english-guide)

Desarrollamos e implementamos software a medida, integramos sistemas y automatizamos tareas con IA. También puedes contratar [solo la asesoría tecnológica](https://automatizacionestorres.com/desarrollos#consultoria) y llevar el plan de mejoras a tu equipo.

Una familia pagó la mensualidad y el colegio aún la ve pendiente. ¿Cómo identificar el abono sin volver a cobrar? Ese es uno de los trece recorridos de [Automatizaciones Torres](https://github.com/automatizacionesstorres-arch). En cada uno puedes avanzar paso a paso, pausar la animación y ver qué resuelve el software y cuándo interviene una persona.

**Para explorar el portafolio actual**, abre cualquiera de los enlaces de la tabla. **Para ejecutar los ejemplos de este repositorio**, ve a la [edición local](#edición-local). El código disponible aquí corresponde a una edición anterior.

## Trece recorridos

Las escenas recrean el trabajo con datos ficticios. El estado indica hasta dónde llegó el proyecto original. Hay experiencias previas de integrantes del equipo, herramientas propias y desarrollos en curso. Varios recorridos pueden pertenecer a la misma operación.

| Español | English | Qué se decide | Estado del proyecto |
|---|---|---|---|
| [Pagos con Bancolombia](https://demo.automatizacionestorres.com/conciliacion-y-pagos) | [School payments](https://demo.automatizacionestorres.com/en/banking-and-payments) | Si faltan datos para identificar un abono, se vuelve a comparar al día siguiente sin repetir el cobro. | Experiencia previa del equipo, integrada después al producto. |
| [Cierre de facturación](https://demo.automatizacionestorres.com/cierre-de-facturacion) | [Month-end billing](https://demo.automatizacionestorres.com/en/billing-reconciliation) | El equipo compara los cobros con las facturas y revisa cuáles faltan o tienen un valor distinto. | En uso en una operación regional. |
| [Facturas con IA](https://demo.automatizacionestorres.com/facturas-y-revision) | [AI-assisted invoice review](https://demo.automatizacionestorres.com/en/invoice-workflow) | La IA lee la factura del correo. Una persona comprueba los anticipos y el saldo antes de pagar. | Herramienta desarrollada para cuentas por pagar. |
| [Pedidos desde Slack](https://demo.automatizacionestorres.com/pedidos) | [Orders from Slack](https://demo.automatizacionestorres.com/en/order-operations) | Si se repite una solicitud, el equipo comprueba si ya existe el pedido antes de crearlo otra vez. | Implementado en distribución. |
| [Portal mayorista](https://demo.automatizacionestorres.com/portal-de-pedidos) | [Wholesale orders](https://demo.automatizacionestorres.com/en/customer-order-portal) | Bodega espera la confirmación del pago en QuickBooks para preparar el despacho. | Portal publicado. |
| [Seguimiento de envíos](https://demo.automatizacionestorres.com/operacion-multicanal) | [Missing tracking numbers](https://demo.automatizacionestorres.com/en/multichannel-operations) | Si falta la guía de envío, el equipo rastrea en qué punto se detuvo la actualización. | En uso en comercio electrónico. |
| [Reposición de inventario](https://demo.automatizacionestorres.com/compras-e-inventario) | [When to reorder](https://demo.automatizacionestorres.com/en/inventory-planning) | Compras compara cuánto durarán las existencias con la fecha prevista de la siguiente entrega. | Inventario y compras en uso. La parte financiera sigue en desarrollo. |
| [Tienda en línea](https://demo.automatizacionestorres.com/tienda-y-operacion) | [From checkout to delivery](https://demo.automatizacionestorres.com/en/commerce-operations) | El equipo comprueba la transferencia y prepara la versión del producto que eligió el comprador. | Tienda publicada. |
| [Saldo de cada viaje](https://demo.automatizacionestorres.com/transporte-y-liquidacion) | [Trip balances](https://demo.automatizacionestorres.com/en/transport-settlement) | El responsable descuenta los anticipos y revisa qué comprobante falta para autorizar el saldo. | En desarrollo y validación. |
| [Pedidos pendientes](https://demo.automatizacionestorres.com/tableros-operativos) | [Open orders by owner](https://demo.automatizacionestorres.com/en/operational-dashboards) | El tablero muestra quién atiende cada pedido y qué le falta para avanzar. | Herramienta desarrollada por el equipo. |
| [Corrección de informes](https://demo.automatizacionestorres.com/expedientes) | [Report corrections](https://demo.automatizacionestorres.com/en/document-review) | Pidieron abril y llegó mayo. El revisor conserva ambos archivos y solo puede aprobar la corrección vigente. | Demostración funcional. |
| [Agente de IA para tickets internos](https://demo.automatizacionestorres.com/tickets-con-ia) | [AI for internal support tickets](https://demo.automatizacionestorres.com/en/ai-ticket-resolution) | El agente revisa las facturas solicitadas en Slack. Confirma las existentes, emite las que cumplen las reglas y deriva las excepciones con su historial. | Experiencia previa del equipo. |
| [Órbita, asistente de IA](https://demo.automatizacionestorres.com/asistente-de-ia) | [Órbita, our AI assistant](https://demo.automatizacionestorres.com/en/ai-assistant) | Órbita pregunta qué quieres cambiar y prepara un resumen. Tú lo revisas y decides si lo compartes. | Asistente disponible en la web de AT. |

Los ejemplos se pueden recorrer sin hacer pagos, despachar pedidos ni enviar documentos. Si ajustas la calculadora, obtendrás una estimación a partir de tus tiempos y tu volumen de trabajo. El valor equivalente del tiempo no garantiza un ahorro de dinero.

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

The table above links to thirteen illustrated walkthroughs in Spanish and English. Follow a payment, order or report from the first request to the decision that needs a person. The examples use fictional data. The calculator estimates the value of staff time using the inputs you choose. Actual cash savings depend on your operation.

The school payment example draws on the team’s previous work. The billing, distribution, order tracking and inventory examples illustrate systems used in day-to-day operations. The wholesale portal and online store were published. The invoice review and dashboard tools were developed for their respective teams. Financial planning and trip settlement are still in development. The report review is a working demo. Órbita is available on AT’s website, where you can review your brief before sharing it.

This repository preserves an earlier static edition with nine cases and six rule labs. Run the Node.js commands above to preview and test that edition. The local simulations work without an account, external AI or live business systems. Optional analytics stays off locally and requires consent on approved public domains.

## Derechos / Rights

© 2026 Automatizaciones Torres. Todos los derechos reservados. El acceso público permite consultar la demostración. La reutilización, modificación o distribución del código o del diseño requiere autorización. Para otros usos, escribe a automatizaciones.storres@gmail.com. Las fuentes incluidas conservan sus [licencias](dist/assets/fonts).

All rights reserved. Public access permits inspection of the demonstration. Reusing, modifying or distributing its code or design requires permission. Contact automatizaciones.storres@gmail.com to arrange other uses. Bundled fonts retain their own licences.
