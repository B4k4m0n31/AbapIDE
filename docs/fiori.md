# Fiori

[← Índice](../README.md)

![Mapa de páginas de una aplicación y edición de las secciones de la página de objeto](img/modelador-objeto.png)

La vista Fiori tiene dos partes: tus **proyectos locales** y las aplicaciones que ya están **en SAP** (ejecutar, ver, descargar para editar, desplegar). Lo segundo necesita el servicio `/UI5/ABAP_REPOSITORY_SRV` activo.

Reproduce, con código propio, lo principal de las ocho herramientas del paquete «SAP Fiori Tools»:

| Herramienta de SAP | Aquí |
|---|---|
| Application Wizard | «Crear aplicación…»: lista con página de objeto, lista de trabajo, lista analítica (Analytical List Page) o página de resumen (Overview Page), en Fiori elements V2 y V4; SAPUI5 con lista y detalle, o SAPUI5 vacía |
| Service Catalog | «Catálogo de servicios»: busca y filtra los OData V2 y V4 del sistema, los prueba, muestra su modelo y crea una aplicación con ellos |
| Application Modeler | «Páginas»: mapa de páginas y edición de columnas, filtros, gráficos, indicadores KPI, filtros visuales, cabecera, secciones y ajustes; añadir y quitar páginas, y tarjetas en las páginas de resumen |
| Service Modeler | «Modelo y anotaciones»: entidades, propiedades y anotaciones; anular en local las del servidor. «Orígenes de datos»: añadir, sincronizar y quitar servicios, y ordenar ficheros de anotaciones |
| XML Annotation Language Server | Completado, avisos, ayuda y salto a la definición en los ficheros de anotaciones, contra los metadatos del servicio |
| UI5 Language Assistant | Lo mismo en vistas y fragmentos XML (controles, propiedades, valores, eventos, enlaces, textos i18n) y en `manifest.json` |
| XML Toolkit | Errores de sintaxis, formato, cierre automático, cambio de etiquetas emparejadas, plegado y esquema |
| Guided Answers | «SAP Guided Answers»: buscar guías, seguirlas paso a paso y marcarlas. Lo que buscas se envía a `ga.support.sap.com` |

La lista analítica y las tarjetas de gráfico necesitan una entidad con dimensiones y medidas: `sap:aggregation-role` en V2 o `ApplySupported` en V4, que en CDS salen de `@Aggregation.default` o `@DefaultAggregation`. El asistente solo ofrece las que valen. En la página de resumen se editan tarjetas de tabla, lista y gráfico; las de otros tipos (enlaces, propias) se conservan y se pueden ordenar, pero su contenido se edita en `manifest.json`.

Cada tarjeta puede llevar a otro sitio con el botón «Destino»: una aplicación del launchpad (objeto semántico y acción, con parámetros fijos opcionales) o una dirección web. Se navega al pulsar el título, una barra del gráfico o una fila, y SAPUI5 envía los filtros de la página y los valores pulsados. La aplicación de destino tiene que existir en el launchpad y tu usuario necesita acceso a ella; el IDE no lo comprueba. En la vista previa se abre en su lugar una pantalla que enseña los parámetros recibidos: se guarda en `test/destino` y se registra en `test/flpSandbox.html`.

En la lista analítica, «Indicadores KPI» y «Filtros visuales» se crean desde el modelador:

![Página de lista analítica con su gráfico y dos indicadores KPI](img/modelador-kpi.png)

- **Indicadores**: medida, color según dos límites, filtro propio y gráfico al pulsarlos. En V4 solo valen las medidas que el servidor agrega por sí mismo (`CustomAggregate`) y no siguen los filtros de la página; en V2 se puede elegir que los sigan. Tendencias, objetivos y navegación se anotan a mano y se conservan al editar.
- **Filtros visuales**: un gráfico por dimensión. V2 admite barras, líneas y anillo; V4 solo barras, y líneas con campos de fecha, y necesita que el servicio enumere sus dimensiones (`GroupableProperties`).

La vista previa ejecuta el proyecto con los datos reales del sistema elegido y se recarga al guardar. No abre ningún puerto. Los proyectos usan la estructura habitual (`webapp/manifest.json`), así que también se pueden abrir los creados con las herramientas de SAP.
