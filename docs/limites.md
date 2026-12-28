# Límites conocidos

[← Índice](../README.md)

- Solo se ha probado con un SAP simulado, no con un sistema SAP real. Las aplicaciones generadas sí se han arrancado con SAPUI5 auténtico, pero con datos simulados. Lo más sensible a la versión del sistema es el depurador, la publicación V4, la vista previa de Fiori y el inicio de sesión de BTP.
- El tipo de sistema sale de la configuración del mandante en SAP. Si no se puede leer, o en SAP BTP, queda «Sin clasificar» y **no se bloquea nada**: hay que elegirlo a mano.
- El generador RAP exige un sistema que lo ofrezca por ADT (S/4HANA o BTP recientes).
- No crea proyectos clásicos de SEGW; se puede abrir la transacción `SEGW`.
- Los ficheros de una aplicación UI5 desplegada se ven, pero se editan en tu carpeta local.
- De las herramientas Fiori no se incluyen: generadores Yeoman de terceros, servidor MCP, edición visual de páginas con «building blocks», proyectos CAP (CDS) ni proyectos de adaptación. No se comprueba el código JavaScript o TypeScript contra la API de UI5. Los ficheros se despliegan tal como están, sin compilar ni minificar; TypeScript hay que compilarlo antes y desplegar `dist`.
- En ATC no se pueden pedir exenciones. El historial y la comparación entre sistemas van objeto a objeto, no por paquete u orden. abaplint no conoce los demás objetos del sistema, así que omite lo que dependa de ellos, y no revisa includes sueltos.
- De los volcados, SAP solo ofrece por ADT los de los últimos días, y el IDE no los puede conservar ni borrar. Los sistemas antiguos solo dan el resumen.
- «Renombrar» no cambia el nombre de un objeto entero, como una clase o un programa: solo lo que hay dentro del código. Lo que se usa de forma dinámica, con el nombre en un texto, no lo encuentra SAP. Todos los cambios van a una sola orden. Los sistemas antiguos pueden no ofrecer estas funciones.
- Los valores de las anotaciones CDS que son nombres (campos, vistas, asociaciones) no se proponen: hay que escribirlos. El asistente de control de acceso crea una sola condición, y solo reconoce uno que ya exista si se llama como la vista. Las anotaciones y condiciones que admite cada sistema dependen de su versión.
- Los métodos de un comportamiento RAP se deducen de su definición, sin preguntar a SAP. En los sistemas anteriores a ABAP 7.55 se usa la forma antigua de declararlos. No se crean los opcionales del guardado (`finalize`, `check_before_save`, `cleanup`) ni los de jerarquías, y no se avisa de los que sobran. El asistente que añade acciones no crea la entidad del parámetro ni la extensión de metadatos si falta, y no las lleva a las interfaces RAP (`interface`) ni a las proyecciones de otra proyección.
- El mapa del objeto RAP se apoya en «dónde se usa»: lo que SAP no dé ahí, no sale. No enseña las ampliaciones (`extend`) ni las tablas de borradores, y como mucho mira 60 usos de cada vista.
- Tras un cierre de golpe puede faltar lo escrito en el último segundo. No se recuperan las consultas de la consola SQL ni los diálogos a medio rellenar.
- La búsqueda en el código de un paquete se para a los 2000 resultados. No mira los objetos sin código, como dominios, mensajes o elementos de texto, ni las pantallas, los formularios o las ampliaciones. Cada búsqueda vuelve a leerlo todo de SAP.
- Los objetos se borran y se cambian de paquete de uno en uno. Quién los usa sale de «dónde se usa» de SAP: no cuenta los usos dinámicos, con el nombre en un texto. No se pueden mover paquetes enteros ni borrar los objetos que ADT no maneja, como las transacciones.
- La comprobación de una orden busca lo que falta por los nombres escritos en el código, hasta 200. No ve los nombres compuestos al ejecutar ni lo que usan los objetos sin código, y no sabe qué existe ya en el sistema de destino.
- En las órdenes de transporte no se pueden borrar órdenes, quitar objetos ni ver los registros de transporte.
- Los objetos sin código fuente (tipos de tabla, ayudas de búsqueda…) se ven como XML de solo lectura. Los dominios y elementos de datos tienen formulario, pero en él no se cambia la descripción del objeto. De sus traducciones se pueden escribir las etiquetas y los valores fijos, solo en sistemas con XCO y en paquetes que se transportan.
- Los elementos de texto se editan solo en el idioma original del objeto; para traducirlos se abre SAP. Los mensajes se pueden traducir, pero no la descripción de la clase. Los textos largos de los mensajes se conservan, pero se escriben en `SE91`. Los sistemas antiguos pueden no ofrecer los elementos de texto por ADT; el IDE lo avisa.
