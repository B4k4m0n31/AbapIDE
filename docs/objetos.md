# Diccionario, textos y traducciones

[← Índice](../README.md)

## Tablas

Las tablas se crean y se editan como código fuente, con comprobación y activación.

## Dominios y elementos de datos

![Formulario de un dominio con su tipo, su longitud y dos valores fijos](img/formulario-dominio.png)

Se abren en un formulario, se crean con `Ctrl+N` y se guardan y activan como el código, con su orden de transporte.

- **Dominio**: tipo, longitud, salida, rutina de conversión, tabla de valores y valores fijos, también por intervalos.
- **Elemento de datos**: un dominio o un tipo predefinido, los cuatro textos con su longitud máxima, ayuda para búsqueda y parámetro SET/GET.

Los errores se ven mientras escribes y no se puede guardar con ellos. Al cambiar el tipo o la longitud avisa de que las tablas que lo usan pueden perder datos. Arriba a la derecha se puede ver el XML de SAP. Lo que el formulario no muestra se conserva tal cual.

## Tipos de tabla, objetos de bloqueo y ayudas de búsqueda

![Formulario de un objeto de bloqueo con su tabla, sus parámetros y las funciones que genera](img/bloqueo.png)

Se crean con `Ctrl+N` y se abren en un formulario, como los dominios:

- **Tipo de tabla**: de qué es cada fila, cómo se accede y qué claves tiene.
- **Objeto de bloqueo**: tabla principal y secundarias, modo de bloqueo y qué parámetros se piden. Enseña cómo se llaman las funciones que genera SAP. Su nombre empieza por `EZ` o `EY`.
- **Ayuda de búsqueda**: de qué tabla o vista salen los valores, y qué campos se enseñan y por cuáles se busca. «Traer los de la tabla» rellena la lista. Se crea en SAP la primera vez que la guardas.

![Definición de una ayuda de búsqueda: tabla de origen y campos de la lista](img/ayuda-definicion.png)

SAP no ofrece las ayudas de búsqueda por ADT, así que el IDE las guarda con una clase temporal que crea, ejecuta y borra. Las colectivas, que juntan otras, se ven aquí y se cambian en `SE11`. Tampoco se pueden guardar en SAP BTP.

## Elementos de texto y clases de mensajes

![Clase de mensajes con cada texto en español junto a su traducción al inglés](img/mensajes-traduccion.png)

- **Elementos de texto** (`Ctrl+Alt+L` en un programa, una clase o un grupo de funciones, o con el botón derecho en el explorador): símbolos de texto con su longitud máxima y, salvo en las clases, textos de selección y cabeceras de lista. «Añadir los que usa el código» busca en el objeto y en sus includes los `TEXT-001`, los `'Texto'(001)` y los parámetros que faltan en la lista. Se guardan y activan aparte del código.
- **Clases de mensajes**: se crean con `Ctrl+N` y se abren como cualquier objeto. Permite añadir, cambiar, quitar y filtrar mensajes, y buscar dónde se usa cada uno. Valen desde que se guardan. Dos personas pueden cambiar a la vez mensajes distintos de la misma clase; si es el mismo, pregunta antes de pisarlo.
- **Traducir mensajes**: «Traducir…» enseña cada mensaje junto a su texto en otro idioma, dice cuántos faltan y guarda todo a la vez con `Ctrl+S`. Una traducción se puede cambiar, pero no dejar vacía: SAP solo sabe borrar el mensaje en todos los idiomas.
- **Textos largos**: el botón de cada mensaje abre su explicación con sus cuatro apartados: diagnóstico, respuesta del sistema, qué hay que hacer y qué hace el administrador. Las variables del mensaje se escriben `&V1&` a `&V4&`. El formato que ya tenga el texto se ve entre corchetes y se conserva. Se guarda con una clase temporal; no funciona en SAP BTP.
- **Traducir elementos de texto**: SAP no lo permite por ADT. «Traducir en SAP» abre el objeto en `SE38` (programas y grupos de funciones) o `SE24` (clases), dentro del IDE o, si el sistema tiene SAP GUI configurado, donde elijas. Allí es *Pasar a → Traducción*. En SAP BTP no hay transacciones.

![Texto largo de un mensaje con su diagnóstico y lo que hay que hacer](img/mensaje-largo.png)

## Borrar y cambiar de paquete

![Confirmación antes de borrar un include: qué programa lo usa y que hay cambios sin guardar](img/borrar.png)

Con clic derecho en el explorador, o en la paleta para el objeto abierto. Solo se pueden borrar o mover objetos propios (`Z…`, `Y…` o con espacio de nombres), nunca los de SAP.

- **Borrar**: antes enseña qué otros objetos lo usan, qué contiene y en qué orden se registra, y hay que escribir el nombre para confirmarlo. **No se puede deshacer desde el IDE.** Un grupo de funciones se borra con sus módulos; un paquete, solo si está vacío. Si el objeto estaba abierto, se cierra su pestaña.
- **Cambiar de paquete**: eliges el nuevo, confirmas y, si hace falta, la orden de transporte. Al acabar se comprueba en SAP que el objeto está donde debe. Un módulo de función va siempre con su grupo.

Se hace objeto a objeto. SAP puede negarse, por ejemplo si otra persona lo está editando o si tu sistema no ofrece el cambio de paquete por ADT: se enseña su mensaje.

## Textos por idioma

![Confirmación antes de guardar una traducción: qué texto cambia y en qué orden se registra](img/traducir-plan.png)

«Textos por idioma» (botón derecho en el explorador, paleta, o el botón del formulario de dominios y elementos de datos) enseña la descripción del objeto y los textos del diccionario junto a su traducción, y dice cuántos faltan en cada idioma: etiquetas de los elementos de datos, valores fijos de los dominios y campos de tablas y estructuras con texto propio. La descripción vale además para vistas, tipos de tabla, ayudas de búsqueda, clases, interfaces, programas, grupos y módulos de función, clases de mensajes, transacciones y paquetes.

**Traducir desde el IDE.** «Guardar traducción…» enseña antes qué va a cambiar y no toca nada hasta que lo confirmas. Hay dos caminos, y el IDE elige el que sirve:

- **Con la API oficial de SAP (XCO)**, en S/4HANA reciente: etiquetas de los elementos de datos y valores fijos de los dominios de un paquete que se transporta. La traducción queda en la orden que elijas.
- **Con las herramientas de traducción de SAP**, las mismas que usa `SE63`: descripciones, campos con texto propio, objetos locales y sistemas sin XCO. La traducción **no se apunta en ninguna orden**: para llevarla a otro sistema hay que transportarla aparte, por ejemplo con `SLXT`.

Para escribir, el IDE crea una clase temporal en `$TMP`, la ejecuta y la borra. Después vuelve a leer los textos y avisa si algo no ha quedado como se pidió, si ha cambiado otro texto o si la clase no se ha podido borrar. Un texto se puede cambiar, pero no dejar vacío. Si SAP tiene dos textos iguales y no se puede saber cuál es cuál, no se escribe ninguno.

**SAP BTP** no deja leer las tablas de textos, así que allí no está disponible.

**Lo que no se pueda, en SAP.** «Traducir en SAP» abre `SE11`, `SE24`, `SE38`, `SE91` o `SE93` con el objeto puesto, o `SE63` para lo demás; al volver, «Actualizar».

## Documentación técnica de un paquete

![Los objetos de un paquete por tipos, con los campos de una tabla](img/documentacion.png)

«Documentación técnica», en el menú de un paquete o en la paleta, lee su código y el de sus subpaquetes y reúne:

- Los servicios, con su versión y lo que exponen, y las operaciones y acciones de cada comportamiento RAP.
- Los campos y asociaciones de tablas, estructuras y vistas CDS.
- Los métodos públicos y los módulos de función, con sus parámetros, sus excepciones y su comentario ABAP Doc (`"!`).
- Las tablas y vistas que usa el paquete, y qué objetos las usan.

«Guardar como Markdown…» lo escribe en un fichero para una wiki o un repositorio. Solo cuenta lo que dice el código: no explica para qué sirve. Los datos de las tablas no se leen.
