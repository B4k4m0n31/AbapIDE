# Fiori

[← Índice](../README.md)

![Mapa de páginas de una aplicación y edición de las secciones de la página de objeto](img/modelador-objeto.png)

La vista Fiori tiene dos partes: tus **proyectos locales** y las aplicaciones que ya están **en SAP** (ejecutar, ver, descargar para editar, desplegar). Lo segundo necesita el servicio `/UI5/ABAP_REPOSITORY_SRV` activo.

Al abrir una aplicación de SAP se ve su lista de ficheros, y cada uno se lee al pulsarlo. Si el sistema es antiguo y no los da así, se piden todos de una vez, y con una aplicación grande puede tardar minutos. Eso mismo pasa siempre al desplegar y al descargar para editar.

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

La lista analítica y las tarjetas de gráfico necesitan una entidad con dimensiones y medidas: `sap:aggregation-role` en V2 o `ApplySupported` en V4, que en CDS salen de `@Aggregation.default` o `@DefaultAggregation`. El asistente solo ofrece las que valen. En la página de resumen se editan tarjetas de tabla, lista, gráfico y enlaces; las propias se conservan y se pueden ordenar, pero su contenido se edita en `manifest.json`.

Cada tarjeta puede llevar a otro sitio con el botón «Destino»: una aplicación del launchpad (objeto semántico y acción, con parámetros fijos opcionales) o una dirección web. Se navega al pulsar el título, una barra del gráfico o una fila, y SAPUI5 envía los filtros de la página y los valores pulsados. La aplicación de destino tiene que existir en el launchpad y tu usuario necesita acceso a ella; el IDE no lo comprueba. En la vista previa se abre en su lugar una pantalla que enseña los parámetros recibidos: se guarda en `test/destino` y se registra en `test/flpSandbox.html`.

En la lista analítica, «Indicadores KPI» y «Filtros visuales» se crean desde el modelador:

![Página de lista analítica con su gráfico y dos indicadores KPI](img/modelador-kpi.png)

- **Indicadores**: medida, color según dos límites, filtro propio y gráfico al pulsarlos. En V4 solo valen las medidas que el servidor agrega por sí mismo (`CustomAggregate`) y no siguen los filtros de la página; en V2 se puede elegir que los sigan. Tendencias, objetivos y navegación se anotan a mano y se conservan al editar.
- **Filtros visuales**: un gráfico por dimensión. V2 admite barras, líneas y anillo; V4 solo barras, y líneas con campos de fecha, y necesita que el servicio enumere sus dimensiones (`GroupableProperties`).

## Botones, enlaces y código propio

![Página de lista con un botón, el destino de sus filas y la opción de ampliarla](img/modelador-ampliar.png)

En una página de Fiori elements, desde el modelador:

- **Botones**: en la tabla o en la cabecera. Llaman a una acción del servicio o abren otra aplicación del launchpad con los datos de la fila.
- **Enlaces**: una columna que abre una dirección, siempre la misma o sacada de un campo.
- **Al pulsar una fila**: su página de detalle u otra aplicación.
- **Código propio** («Ampliar la página…»): columnas, secciones, botones y código en los sucesos de la página. Crea el fragmento o el controlador, lo registra en `manifest.json` y lo abre. Al quitar una ampliación sus ficheros se conservan.

En OData V2 las columnas propias de una lista van todas en el mismo fragmento, y cada sección propia necesita ir detrás de una que ya exista.

En una página de resumen, cada tarjeta puede tener varias vistas para elegir en su cabecera y un indicador con un total. También hay tarjetas de enlaces.

## Textos por idiomas

![Tabla de textos con el idioma principal y su traducción](img/textos-idiomas.png)

«Textos» enseña todos los de la aplicación con una columna por idioma. Marca los que faltan por traducir, los que nadie usa y las traducciones con huecos (`{0}`) distintos. Se escriben en la propia tabla y se guardan al salir de la casilla. Que un texto salga «sin usar» quiere decir que su clave no aparece escrita: el código podría componerla.

## Diseñar una vista

![Diseño de una vista: controles, árbol y propiedades](img/diseno-vista.png)

El comando «Diseñar una vista XML» la enseña como un árbol de controles. Los controles se arrastran desde la lista, se mueven dentro del árbol y se quitan, y sus propiedades se cambian a la derecha. Solo deja ponerlos donde SAPUI5 los admite. No dibuja la aplicación: para verla, deja abierta la vista previa, que se recarga con cada cambio.

«Deshacer» quita los cambios hechos en el diseño. Si después cambias la vista en su código, ya no se pueden deshacer desde aquí.

## Adaptar una aplicación de SAP

![Cambios de una adaptación y lo que se puede añadir](img/adaptacion.png)

«Adaptar una de SAP…» cambia una aplicación del sistema sin copiarla ni modificarla: crea otra que la usa y lleva encima tus cambios. Se pueden añadir controles, cambiar propiedades, añadir código a un controlador, poner anotaciones propias y usar otro servicio.

- En la vista previa, «Elegir un control…» permite pulsar el que quieres cambiar.
- «Comprobar con SAP» pide al sistema que una los cambios con la original. No guarda nada.
- «Desplegar…» los guarda en el sistema, en el paquete y la orden que elijas.

Solo se adaptan controles con identificador propio, y para clientes (capa `CUSTOMER_BASE`). Registrarla en el launchpad es un paso aparte.

## Proyectos CAP

![Servicios y entidades de un proyecto CAP en marcha](img/proyecto-cap.png)

«Proyecto CAP…» crea un proyecto de servicios en Node.js con su modelo, su servicio y datos de ejemplo. Desde su página se añaden entidades, se pone en marcha y se crea una aplicación Fiori sobre su servicio, que queda dentro del proyecto.

Hace falta tener Node.js. Instalar las dependencias y poner en marcha el servidor ejecutan programas en tu ordenador: el IDE enseña qué va a hacer y espera tu permiso. El servidor se para al cerrar el IDE.

## Revisar el código

![Avisos y completado en un controlador](img/codigo-sapui5.png)

Al escribir JavaScript o TypeScript se avisa de los métodos, opciones y módulos que SAPUI5 no tiene, de los valores que no valen y de lo que está obsoleto o desaparece en SAPUI5 2. También se completan los métodos y los nombres de los módulos. Las vistas avisan además de lo que falta para usarlas con un lector de pantalla, como un icono sin texto o un campo sin etiqueta.

«Comprobar todo el proyecto Fiori» lo revisa todo de una vez, sin abrir los ficheros. La API que se conoce es la de OpenUI5: lo que solo tiene SAPUI5 (`sap.fe`, `sap.ui.comp`, gráficos) no se comprueba en el código.

## Vista previa

![Vista previa con datos simulados y tamaño de móvil](img/vista-previa-movil.png)

La vista previa ejecuta el proyecto y se recarga al guardar. No abre ningún puerto. Los controladores en TypeScript también funcionan. Arriba se elige:

- **Datos**: los reales del sistema elegido, o **simulados**, que se inventan a partir de los metadatos y no necesitan conexión con SAP. Se pueden crear, cambiar y borrar registros: solo cambian en la memoria, y vuelven a los del principio con un botón.
- **Tamaño**: móvil, tableta o escritorio.
- **Idioma** y **tema**, con los de contraste alto, y la escritura de derecha a izquierda.

Si la aplicación usa direcciones de fuera de SAP y de SAPUI5, el IDE pregunta la primera vez si puede conectar con cada una. Solo se admiten lecturas por `https`. Si dices que no, vuelve a preguntar cuando abras otra vez la vista previa. [Por qué](seguridad.md).

«Crear datos simulados» los escribe en ficheros del proyecto (`localService/…/data`), para poner los que quieras. Las acciones y funciones propias del servicio contestan que ha ido bien, pero no hacen nada.

Los proyectos usan la estructura habitual (`webapp/manifest.json`), así que también se pueden abrir los creados con las herramientas de SAP.

## Herramientas de desarrollador

Con una aplicación en marcha, el botón «Herramientas de desarrollador» o `F12` abren las mismas que tiene Chrome, en su propia ventana. Valen para las aplicaciones ejecutadas desde SAP, para la vista previa de tus proyectos y para las demás páginas de SAP que se abren en el IDE. El botón y las teclas también las cierran.

| Pestaña | Para qué |
|---|---|
| Consola | Mensajes y errores, y probar código en la página |
| Red | Todas las llamadas, también las OData y los `$batch`: dirección, cabeceras, lo enviado, la respuesta y lo que tarda |
| Aplicación | Cookies, almacenamiento local y de sesión, y caché |
| Fuentes | Ver el código, poner puntos de ruptura y ejecutarlo paso a paso |

- La pestaña de red solo apunta lo que pasa mientras están abiertas: para ver la carga desde el principio, ábrelas y pulsa «Recargar» en el IDE.
- En la vista previa de un proyecto, la conexión con SAP la hace el IDE: se ven las llamadas de la aplicación, pero no las cookies de SAP. Al ejecutar la aplicación desde SAP se ven las dos cosas.
- En una transacción, `F12` sigue siendo «Cancelar»: usa el botón o `Ctrl+Mayús+I`, que dentro de la página funciona siempre.
- Las cookies y las cabeceras son las de tu sesión. No las compartas, tampoco en un fichero HAR.

## Pruebas

![Pruebas de una aplicación y el fallo de una de ellas](img/qunit-fiori.png)

«Pruebas», dentro del proyecto, ejecuta las de QUnit y OPA5 y enseña cuáles fallan y por qué. Siempre usan datos simulados: no tocan SAP.

«Crear pruebas de partida» prepara unas que comprueban que se crean los controladores y que la aplicación arranca. No cambia las que ya haya. En Fiori elements, la de arranque necesita `test/flpSandbox.html`, que tienen las aplicaciones creadas aquí.

## Desplegar en SAP

![Ficheros que se van a desplegar, con la opción de compilar](img/desplegar-ficheros.png)

Antes de desplegar se ve la lista de ficheros y se marca lo que sube. Las pruebas y los datos simulados quedan fuera de entrada.

Con «Compilar antes de desplegar» se convierte el TypeScript, se quitan comentarios y espacios y el código se junta en un solo fichero, para que la aplicación arranque más rápido. No hace falta Node.js ni instalar nada. El código original también sube, para poder depurar. Los nombres de variables no se acortan.

## Launchpad

![Entrada del launchpad de una aplicación y los datos para registrarla](img/launchpad.png)

«Launchpad», dentro del proyecto, define cómo se abre la aplicación: objeto semántico, acción, título, icono, parámetros y el número que enseña el mosaico.

- **Sistemas con diseñador del launchpad**: «Crear en el launchpad…» añade el mosaico y su asignación de destino a un catálogo propio que ya exista. Lo verán todos los usuarios que tengan ese catálogo. Los que ya estén no se cambian, y si algo falla no queda la mitad. No se apunta en una orden de transporte: si tiene que llegar a otros sistemas, asígnala en el diseñador. Los mosaicos que enseñan un número se crean sin él.
- **A mano**: también da los datos para copiar y abre el diseñador o el gestor de aplicaciones de SAP. Los catálogos y los grupos se crean allí.
- «Comprobar en el sistema» dice si tu usuario ya la abre o si ese destino lleva a otra aplicación.
- **ABAP Cloud**: SAP crea la entrada al desplegar. Falta dar acceso con una aplicación IAM ([RAP y OData](rap-odata.md)).

En los botones, tarjetas y filas que abren otra aplicación, «Elegir…» enseña los destinos que tu usuario tiene en el launchpad.

## SAP BTP

![Pasos para llevar una aplicación a SAP BTP](img/btp.png)

«Desplegar en SAP BTP…» lleva la aplicación al repositorio HTML5, para usarla desde SAP Build Work Zone. Escribe los ficheros del despliegue, la compila y lanza las herramientas de SAP, que tienes que tener instaladas: `mbt` y `make` para empaquetar, y `cf` con su extensión `multiapps` para desplegar.

La sesión de BTP se abre fuera del IDE, con `cf login`. Hace falta un destino en la subcuenta que lleve al sistema SAP. Comprueba antes la organización y el espacio con «¿Dónde se va a desplegar?»: el despliegue crea servicios que pueden tener coste.
