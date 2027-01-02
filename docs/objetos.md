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
- **Traducir elementos de texto**: «Traducir…» abre los [textos por idioma](#textos-por-idioma) del objeto, y allí «Incluir los elementos de texto…» añade los símbolos, los textos de selección y las cabeceras. Se traducen los que están activos. «Traducir en SAP» abre el objeto en `SE38` (programas y grupos de funciones) o `SE24` (clases), dentro del IDE o, si el sistema tiene SAP GUI configurado, donde elijas. Allí es *Pasar a → Traducción*. En SAP BTP no hay transacciones.

![Texto largo de un mensaje con su diagnóstico y lo que hay que hacer](img/mensaje-largo.png)

## Copiar un objeto

![Copiar una clase con otro nombre](img/copiar-objeto.png)

«Copiar objeto…» con clic derecho en el explorador, o «Copiar el objeto con otro nombre…» en la paleta para el que está abierto. Sirve para clases, interfaces, programas, includes, módulos de función, vistas CDS y sus extensiones y controles de acceso, definiciones de servicio, tablas, estructuras, tipos de tabla, elementos de datos y dominios. También para los de SAP.

- Eliges nombre, descripción y paquete; en una función, su grupo. En las vistas CDS antiguas, además, el nombre de la vista en la base de datos.
- El nombre se cambia donde sale entero, también en comentarios. Una clase se copia con sus tipos locales y sus tests, y un programa con sus elementos de texto.
- La copia queda guardada sin activar, para que la revises. No se copian traducciones, dynpros, menús ni variantes, ni un grupo de funciones entero.

## Cambiar el nombre de un objeto

![Lo que va a cambiar al ponerle otro nombre a una clase: el código de quien la usa, antes y después](img/renombrar-objeto.png)

«Cambiar de nombre…» con clic derecho en el explorador, o «Cambiar el nombre del objeto…» en la paleta. Sirve para los objetos propios de los tipos que se pueden copiar, salvo tablas y módulos de función: el contenido de una tabla no se puede llevar a la nueva.

SAP no sabe cambiarle el nombre a un objeto. El IDE crea uno nuevo con todo su código, cambia el nombre en los objetos que lo usan, lo activa todo y, si ya nadie usa el antiguo, lo borra. Antes enseña cada cambio, y no se hace nada hasta que lo confirmes.

- Si algo falla, se para y dice cómo ha quedado. **El original solo se borra al final**, cuando todo está activo y sin usos.
- No se cambian los nombres que se forman al ejecutar ni los guardados en tablas de configuración.
- Las traducciones van con el objeto nuevo, también las de los elementos de texto, y quedan en su orden. Se copian con clases temporales en `$TMP`, que se borran. Si alguna no se puede copiar, dice cuántas faltan y en qué idioma, y eliges entre seguir sin ellas o parar antes de tocar nada más. En las vistas CDS y sus extensiones no se copian.
- No se copian el historial de versiones ni las variantes de un programa, que se pierden. Si una transacción llama al programa, se avisa: hay que cambiarla en `SE93`.
- Un programa con dynpros o menús no se puede cambiar desde aquí: hazlo en `SE38`.

## Borrar y cambiar de paquete

![Confirmación antes de borrar un include: qué programa lo usa y que hay cambios sin guardar](img/borrar.png)

Con clic derecho en el explorador, o en la paleta para el objeto abierto. Solo se pueden borrar o mover objetos propios (`Z…`, `Y…` o con espacio de nombres), nunca los de SAP.

- **Borrar**: antes enseña qué otros objetos lo usan, qué contiene y en qué orden se registra, y hay que escribir el nombre para confirmarlo. **No se puede deshacer desde el IDE.** Un grupo de funciones se borra con sus módulos; un paquete, solo si está vacío. Si el objeto estaba abierto, se cierra su pestaña.
- **Cambiar de paquete**: eliges el nuevo, confirmas y, si hace falta, la orden de transporte. Al acabar se comprueba en SAP que el objeto está donde debe. Un módulo de función va siempre con su grupo.

### Varios objetos a la vez

![Marcar varios objetos de un paquete para llevarlos a otro](img/varios-objetos.png)

Con clic derecho en un paquete, «Cambiar varios objetos de paquete…» y «Borrar varios objetos…» dejan marcar los que quieras y filtrarlos por su nombre o su tipo. Salen los propios que están directamente en ese paquete.

Antes de borrar se comprueba quién los usa y se enseña, y hay que escribir cuántos son. Se borran en orden: primero los que no usa ningún otro de la lista. Si alguno falla, se sigue con los demás y al final se dice cuáles no se han podido borrar o mover, y por qué.

SAP puede negarse, por ejemplo si otra persona lo está editando o si tu sistema no ofrece el cambio de paquete por ADT: se enseña su mensaje.

## Textos por idioma

![Confirmación antes de guardar una traducción: qué texto cambia y en qué orden se registra](img/traducir-plan.png)

«Textos por idioma» (botón derecho en el explorador, paleta, o el botón del formulario de dominios y elementos de datos) enseña la descripción del objeto y los textos del diccionario junto a su traducción, y dice cuántos faltan en cada idioma: etiquetas de los elementos de datos, valores fijos de los dominios y campos de tablas y estructuras con texto propio. La descripción vale además para vistas, tipos de tabla, ayudas de búsqueda, clases, interfaces, programas, grupos y módulos de función, clases de mensajes, transacciones y paquetes.

**Traducir desde el IDE.** «Guardar traducción…» enseña antes qué va a cambiar y en qué orden queda, y no toca nada hasta que lo confirmas. Sirve para todos los textos de la lista.

Si el objeto es de un paquete que se transporta, **la traducción queda en una orden**: la que ya tiene el objeto o, si no tiene ninguna, la que elijas. En la orden sale como una entrada `LANG` con el nombre del objeto, una por cada idioma, dentro de tu tarea; si no tienes ninguna en esa orden, se crea. Primero se apunta en la orden y después se escribe: si SAP no acepta la orden, no se traduce nada. Al terminar, el IDE comprueba que está en la orden y te avisa si no aparece. Las traducciones de objetos locales no van en ninguna orden.

Se escribe con las herramientas de traducción de SAP, las mismas que usa `SE63`. Si el sistema no las tiene, se usa su API oficial (XCO), que solo admite las etiquetas de los elementos de datos y los valores fijos de los dominios.

Para escribir, el IDE crea una clase temporal en `$TMP`, la ejecuta y la borra. Después vuelve a leer los textos y avisa si algo no ha quedado como se pidió, si ha cambiado otro texto o si la clase no se ha podido borrar. Un texto se puede cambiar, pero no dejar vacío. Si SAP tiene dos textos iguales y no se puede saber cuál es cuál, no se escribe ninguno.

![Los textos de un programa en español y en inglés: su descripción, sus símbolos y el título de la lista](img/textos-traducir.png)

Los **elementos de texto** de un programa, una clase o un grupo de funciones no se pueden consultar en otros idiomas, así que hay que pedirlos con «Incluir los elementos de texto…»: los lee una clase temporal. Después se traducen igual que los demás. Los textos de selección que salen del diccionario no aparecen: se traducen en su elemento de datos.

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
