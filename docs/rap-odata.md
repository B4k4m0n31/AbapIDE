# RAP y OData

[← Índice](../README.md)

![Un servicio OData V4 publicado y el resultado de una petición GET](img/odata.png)

- **Generar aplicación desde una tabla:** usa el generador RAP de SAP (CDS, comportamiento, proyección, servicio) y publica el resultado.
- **Generar desde varias tablas:** cabecera, posiciones y lo que cuelgue de ellas, en un solo objeto. Está [más abajo](#generar-un-objeto-desde-varias-tablas).
- **Crear OData desde una vista CDS:** crea la definición y el enlace de servicio, los activa y los publica, en V2 o V4.
- **Probador:** al abrir un enlace de servicio puedes publicarlo o retirarlo, lanzar GET, POST, PATCH, PUT y DELETE (gestiona el token CSRF y propone el cuerpo a partir de `$metadata`) y abrir la vista previa de Fiori Elements. Lo que ayuda a escribir, guardar y comprobar peticiones está en el apartado siguiente.

## Probar un servicio

Escribe la petición arriba o monta una con los botones de debajo. Los puntos que hay al principio de cada fila del resultado abren lo que se puede hacer con ese registro.

### Construir la consulta

![Una consulta con una condición y una asociación, y la ruta que resulta](img/odata-consulta.png)

«Construir la consulta» enseña los campos del servicio para elegir condiciones, qué campos y asociaciones se traen, el orden y cuántas filas. En V4 también agrupa y calcula sumas, medias, mínimos y máximos. La ruta se escribe sola arriba, donde se puede retocar; lo que cambies a mano no vuelve al formulario.

### Exportar a Postman, Insomnia u OpenAPI

![Elegir el programa y qué se incluye al exportar](img/odata-exportar.png)

«Exportar…» guarda el servicio en un fichero. Para **Postman** o **Insomnia** se importa en el programa, para seguir allí o dárselo a otro equipo. Lleva una petición por cada operación de cada entidad, sus asociaciones, las acciones y funciones, y las peticiones que hayas guardado, también con tus variables.

- El **usuario y la contraseña no se incluyen nunca**: se escriben en las variables `user` y `password` del programa. Solo sirven los sistemas con usuario y contraseña.
- Se puede quitar la dirección del sistema, las peticiones que cambian datos y los valores de tus variables.
- El token CSRF que pide SAP para escribir se busca solo.
- Las comprobaciones guardadas y los valores que se guardan de la respuesta pasan a Postman. Insomnia no los recibe.
- Los cuerpos y los parámetros llevan valores de ejemplo: cámbialos antes de enviar. Las claves de cada registro son variables.

La **descripción OpenAPI** es un fichero JSON (versión 3.0) con las entidades, sus campos y todas las operaciones del servicio. Sirve para documentarlo, generar código que lo llame o darlo de alta en un gestor de API. No lleva tus peticiones guardadas ni tus variables, y se puede quitar la dirección del sistema y lo que cambia datos.

### Encadenar peticiones

![Guardar un valor de la respuesta para usarlo en otra petición](img/odata-valores.png)

«Guardar valores», debajo de la petición, toma campos de la respuesta y los deja en variables: por ejemplo, el número del pedido que se acaba de crear. En la siguiente petición se escribe `{{variable}}` en la ruta o en el cuerpo. El valor es el del primer registro y se vuelve a tomar cada vez que envías. Si la respuesta no lo trae, se avisa y la variable queda como estaba. Al guardar la petición se guarda también qué valores toma.

### Acciones y funciones

«Acciones y funciones…» lista las del servicio, pide el registro y los datos que necesitan y deja la petición escrita. No se envía hasta que pulsas «Enviar».

### Borradores y versión del registro

![Lo que se puede hacer con un registro que admite borradores](img/odata-borrador.png)

En una entidad con borradores, el menú de la fila hace el recorrido completo: editar en un borrador, modificarlo, prepararlo, activarlo o descartarlo. Estos pasos sí se envían al pulsarlos. Se reconocen en V4; en V2, usa las funciones del servicio.

Al modificar o borrar aparece la **versión del registro** (`If-Match`). Si has leído el registro, lleva la suya, y SAP rechaza el cambio si alguien lo ha tocado después. Con `*` se escribe de todas formas.

### Varias peticiones juntas

![Un lote con una acción y una lectura, y sus respuestas](img/odata-lote.png)

«Lote ($batch)» reúne varias peticiones y las envía en una, como hacen las aplicaciones Fiori. Con «Todo o nada», si una escritura falla no se hace ninguna. Las lecturas van antes que las escrituras.

### Comprobaciones y colecciones

![Una petición con dos comprobaciones que se cumplen](img/odata-comprobaciones.png)

En «Comprobaciones» dices qué esperas: el código, el tiempo máximo, el número de filas o el valor de un campo, que tiene que cumplirse en todas las filas. Se pasan en cada envío y salen en verde o rojo.

«Guardar…» conserva la petición con sus comprobaciones en una colección. El botón de ejecutar que hay junto a la colección las envía todas en orden y dice cuáles fallan. Si alguna escribe, pide confirmación. Sirven en cualquier sistema que tenga el mismo servicio.

Para lo que cambia de un sistema a otro, escribe `{{nombre}}` en la ruta o en el cuerpo y pon su valor en «Variables…»: cada sistema tiene los suyos. Todo se guarda en tu equipo sin cifrar, así que no pongas contraseñas.

### De un error a su causa

![Una petición con error, con el volcado y el registro que ha dejado en SAP](img/odata-error.png)

Cuando una petición falla, «Buscar la causa en SAP» mira los volcados y los errores de Gateway de ese momento. Al pulsar uno se abre con la línea en la que falló. «Es este error» quiere decir que coincide su identificador; «Del mismo momento», que solo coincide la hora, así que puede ser de otra persona. Si el error lleva un mensaje de SAP, también se puede abrir.

Si no aparece nada, lo normal es que el propio programa haya rechazado la petición: pon un punto de ruptura en la clase del servicio.

## Comparar el modelo de un servicio

«Comparar el modelo…», en la página del servicio, dice qué ha cambiado y lo separa en tres grupos: lo que rompe a quien ya usa el servicio, lo que puede dar problemas y lo que no afecta. Se puede comparar con un modelo guardado antes (se conservan los cinco últimos, en tu equipo) o con el de otro sistema conectado. No compara las anotaciones.

## Servicios de SAP Gateway

![Los servicios hechos con clases y si están registrados](img/gateway.png)

El comando **Servicios de SAP Gateway: ver y registrar** enseña los servicios V2 y si están registrados, activos y con alias de sistema. Desde cada uno se abre su clase o el probador.

**Registrar un servicio.** «Registrar…» pide el alias de sistema y el paquete, y si se transporta, la orden. Antes de hacerlo enseña qué va a pasar. SAP no ofrece este paso por ADT, así que el IDE crea una clase temporal, la ejecuta y la borra; después comprueba que el servicio aparece registrado. Si no se puede (por permisos, por la versión o porque tu mandante apunta los ajustes en una orden), lo dice y ofrece abrir la transacción con el nombre copiado.

«Administrar en SAP…» lleva a las transacciones de OData V2 y V4, a la de servicios HTTP y a la de vaciar la memoria de modelos. Los servicios que se crean aquí con un enlace no hay que registrarlos: se publican con su botón. Los grupos de OData V4 se publican en SAP.

## Proyectos de SEGW

![Un proyecto de SEGW con sus conjuntos, sus funciones y las propiedades de una entidad](img/segw.png)

**Proyectos de SEGW: ver el modelo y su código** enseña los proyectos clásicos del constructor de servicios: entidades con sus propiedades y navegaciones, conjuntos, funciones y clases.

- «Código propio» dice qué operaciones de cada conjunto están programadas. Al pulsar una se abre la clase en ese método.
- Los botones de arriba abren las clases. Se programa en las dos primeras: las generadas se pierden al volver a generar el proyecto.
- El modelo es de solo lectura. Para cambiarlo y generar las clases, «Abrir SEGW en SAP».

## Mapa del objeto

![Mapa de un objeto RAP: tablas, vistas, proyección, servicio y enlace, con avisos](img/mapa-rap.png)

Una aplicación RAP se reparte en muchos objetos. «Mapa del objeto RAP» los dibuja juntos, de los datos al enlace del servicio, con las líneas que los unen. Se pide desde cualquiera de sus piezas (vista, comportamiento, clase, extensión de metadatos, control de acceso, definición o enlace de servicio): en la paleta, con el botón derecho en el código o en la vista «RAP y OData».

- **Pulsa una pieza para abrirla.** La que lleva una marca azul es desde la que has pedido el mapa.
- De cada vista cuelgan su comportamiento, sus clases, su control de acceso y su pantalla. Las entidades hijas salen debajo, unidas con una línea de puntos.
- **«Actualizar»** vuelve a leerlo. Enseña lo que está guardado en SAP, no los cambios sin guardar.

Avisa de lo que falta o está a medias:

| Aviso | Qué significa |
|---|---|
| Sin activar | Tienes cambios guardados que aún no están activos |
| Faltan métodos | La clase no tiene todos los que pide el comportamiento. Se crean con la orden del apartado siguiente |
| No existe | El comportamiento nombra una clase que no está en el sistema |
| Pide control de acceso y no lo tiene | La vista lleva `#CHECK` o `#MANDATORY` y no se ha encontrado su control de acceso |
| No está en el comportamiento | La entidad hija no aparece en la definición |
| Sin comportamiento | La proyección solo permite consultar |
| Sin campos de pantalla | Ni la vista ni una extensión de metadatos dicen qué campos se ven |
| Ningún servicio la ofrece, no se encuentra su enlace, sin publicar | Lo que falta para poder usarla desde fuera |

Debajo de la pieza sale un botón para crear lo que falta: el control de acceso, los campos de pantalla, el servicio (con las entidades hijas), el comportamiento de la proyección o los métodos. Los campos de pantalla y el comportamiento se enseñan antes de crearlos, y puedes cambiar el código.

![El mapa con los botones para crear lo que falta](img/mapa-crear.png)

Un aviso no siempre es un error: una proyección puede ser solo de consulta a propósito. Si algo no se puede leer, por ejemplo por permisos, el mapa lo dice arriba y sale incompleto.

## Generar un objeto desde varias tablas

![Elegir la tabla de cabecera y sus tablas hijas](img/rap-varias-tablas.png)

«Generar objeto RAP desde varias tablas…», en la paleta y en la vista «RAP y OData», crea un objeto de negocio entero a partir de tus tablas. No usa el generador de SAP, así que vale para sistemas que no lo tienen, desde ABAP 7.55.

1. Elige la tabla de la cabecera y añade las que cuelgan de ella: posiciones, subposiciones…
2. Pon nombre a cada una. Las tablas se unen por los campos clave de la de arriba, que la hija tiene que llevar también. Si no los tiene, lo dice y no te deja seguir.
3. **«Ver los objetos»** enseña el código de todo: vistas, comportamiento, clase, proyecciones, campos de pantalla y servicio. Todavía no hay nada en SAP y puedes cambiar lo que quieras.
4. **«Crear en SAP…»** pide confirmación y la orden de transporte, los crea y los activa a la vez. Si quieres, crea también el enlace del servicio y lo publica.

![El código de todos los objetos, antes de crearlos](img/rap-objetos.png)

- **Con borradores:** añade sus tablas y sus acciones. La cabecera necesita un campo de tipo `ABP_LASTCHANGE_TSTMPL`.
- Los campos de usuario y fecha con los tipos de SAP (`ABP_CREATION_USER` y parecidos) y las claves UUID se rellenan solos.
- Si un nombre ya existe no crea nada. Si algo falla a mitad, dice en cuál: corrige su código ahí mismo y vuelve a pulsar.
- Las autorizaciones quedan por escribir: el método está creado, vacío, en la clase.

## Añadir borradores a un objeto que ya existe

«Añadir borradores al objeto RAP…», desde el comportamiento base o su clase. Un borrador guarda lo que el usuario escribe antes de confirmarlo.

Propone una tabla de borradores por entidad, con los campos y tipos de sus vistas, y pregunta qué campo lleva la hora del último cambio. Cuando las confirmas, las crea y escribe en el comportamiento y en su proyección lo que hace falta. **Esos cambios quedan sin guardar** para que los revises. Si un campo se calcula, su tipo no se puede saber: sale como comentario y lo escribes tú.

Solo en comportamientos gestionados (`managed`).

## Eventos de negocio

![Un evento, quién lo lanza y quién lo recibe](img/rap-eventos.png)

Con un evento, un objeto avisa de que algo ha pasado («pedido creado») y otras clases reaccionan sin que él las conozca. «Eventos de negocio del objeto RAP» enseña los que declara, si su clase los lanza y qué clases los reciben. Hace falta ABAP 7.57 o ABAP Cloud.

- **Declarar un evento:** lo escribe en la definición. Puede llevar datos: con sus campos se crea la entidad que los describe.
- **Lanzarlo al guardar:** escribe el código en la clase del comportamiento, al crear, al modificar o al borrar.
- **Crear clase que lo recibe:** una clase con un método vacío por evento.

Lo que se escribe en objetos que ya existen queda sin guardar. Enviar los eventos a otros sistemas se configura en SAP.

## Ampliar objetos de SAP o de otro equipo

«Ampliar un objeto de SAP o de otro equipo…» añade cosas sin modificar el original:

| Qué | Para qué |
|---|---|
| Vista CDS o su proyección | Más campos |
| Tabla o estructura | Campos propios, que empiezan por `ZZ` |
| Comportamiento RAP | Acciones, validaciones y determinaciones. Crea también su clase |
| Definición de servicio | Exponer más vistas, con nombres que empiezan por `ZZ` |

Lee primero el original y avisa si su dueño no lo ha abierto a ampliaciones, porque entonces SAP no lo activará. Dice también si SAP lo ofrece como interfaz estable. El código se enseña antes de crearlo.

## Aplicaciones IAM y catálogos

![Una aplicación IAM con su servicio, publicada](img/iam.png)

En ABAP Cloud nadie puede usar un servicio hasta que una aplicación IAM lo incluye, un catálogo de negocio incluye la aplicación y un administrador pone el catálogo en un rol. «Aplicaciones IAM y catálogos (ABAP Cloud)» hace las dos primeras partes.

- **Dar acceso a un servicio:** eliges el enlace y crea la aplicación, le añade el servicio, la pone en el catálogo (lo crea si no existe) y publica los dos en ese sistema. Cada paso dice cómo ha ido.
- También puedes ver las que hay, añadir un servicio, ponerlas en otro catálogo o publicarlas por separado.

Publicar puede tardar: si SAP no lo da por hecho, lo dice. El rol lo cambia un administrador desde sus propias aplicaciones.

## Métodos de un comportamiento

![Métodos que declara un comportamiento y que su clase aún no tiene](img/metodos-rap.png)

Cuando una definición de comportamiento declara una acción, una validación o una determinación, su clase necesita un método que la atienda. «Crear los métodos que faltan en el comportamiento RAP…» compara las dos y añade los que faltan. Está en la paleta y en el botón derecho del editor, tanto en la definición como en la clase.

1. Enseña la lista, para quitar los que no quieras.
2. Los añade vacíos, con los parámetros que les tocan, y te lleva al primero. Lo que ya había no se toca.
3. **Quedan sin guardar**: revísalos y escribe su código. Se deshace con `Ctrl+Z`.

Si la clase no existe, la crea en SAP con el paquete que elijas, y su código también queda sin guardar. Activa el comportamiento antes que la clase.

Entran las acciones, funciones, validaciones, determinaciones, permisos por registro o generales, autorizaciones, comprobaciones previas, numeración y guardado propio. En los comportamientos no gestionados, también crear, modificar, borrar, leer, bloquear y las asociaciones. No salen los que resuelve SAP, como guardar en uno gestionado o las acciones de borrador.

### Añadir una acción, validación o determinación

![Asistente para añadir una acción a un comportamiento](img/accion-rap.png)

«Añadir acción, validación o determinación al comportamiento RAP…», también en la paleta y en el botón derecho, la escribe en la definición y crea su método en la clase:

- **Acción:** algo que se pide hacer. Eliges si actúa sobre registros, es general, crea un registro nuevo o solo se llama desde el código, qué devuelve, si pide datos y si solo se permite en algunos casos.
- **Validación:** comprueba los datos al guardar. Eliges si se ejecuta al crear, al modificar, al borrar o al cambiar unos campos.
- **Determinación:** calcula datos sola, en cuanto cambian otros o al guardar.

Si el comportamiento usa borradores, puede ejecutarse también al prepararlos. **La definición y la clase quedan sin guardar.** Guarda y activa primero la definición.

Una acción nueva puede llegar también a la aplicación en el mismo paso. El asistente busca las proyecciones de la entidad y propone:

- **Llevarla a la proyección:** añade su `use action` en el comportamiento de la proyección. Si hay varias, eliges en cuáles.
- **Poner su botón:** lo añade en la tabla y en la ficha del registro, o solo en la tabla si la acción es general. Se escribe en la extensión de metadatos o, si no la hay, en la propia vista cuando ya tiene lista de campos.
- **Texto del botón:** si lo dejas vacío, se saca del nombre: `validarFecha` da «Validar fecha».

En ese caso, guarda y activa en este orden: comportamiento, clase, comportamiento de la proyección y botón. Hasta que actives el primero, la proyección marca la acción como desconocida. Las acciones internas no se llevan, porque solo se llaman desde el código.

## Probar un objeto de negocio con EML

![Una reserva creada con EML, sin guardar, y la instrucción que se ha ejecutado](img/eml.png)

«Probar el objeto de negocio con EML», en la paleta con el comportamiento o su clase abiertos, o en el menú del comportamiento, ejecuta sus operaciones sin montar un servicio ni una aplicación:

1. Elige la entidad y qué hacer: leer, crear, modificar, borrar, ir por una asociación o ejecutar una acción o función.
2. Rellena la clave y los datos. En las tablas se pueden pegar celdas copiadas de una hoja de cálculo. Los campos vacíos no se envían; para dejar uno en blanco escribe `''`.
3. «Ejecutar» enseña los mensajes del comportamiento, lo que ha rechazado y por qué, y cómo queda la instancia después de sus determinaciones.

**Si no marcas «Guardar», todo se deshace al final.** Las validaciones al guardar solo se ejecutan si la marcas, y entonces se pide confirmación. «Ver la instrucción» enseña el EML para copiarlo a tu código.

Se usa lo que está activo en SAP y con tus autorizaciones. Lo ejecuta una clase temporal que se borra al terminar, así que no está en los sistemas productivos.

## Autorizaciones de un objeto de negocio

![Qué se comprueba en cada pieza, qué roles lo dan y qué falta en ABAP Cloud](img/autorizaciones.png)

«Autorizaciones del objeto de negocio», en la paleta con cualquiera de sus piezas abierta, responde a tres preguntas:

- **Qué se comprueba**: el control de acceso de cada vista y los `AUTHORITY-CHECK` del comportamiento. Avisa de las vistas que enseñan todas las filas y de los comportamientos que cambian datos sin comprobar nada.
- **Qué roles lo dan** y si el usuario que escribas los tiene. Se leen los roles PFCG; los niveles de organización y los perfiles sueltos, como `SAP_ALL`, no se miran.
- **Qué falta para publicarlo en ABAP Cloud**: servicio publicado, aplicación IAM y catálogo de negocio. Los que faltan se crean en Eclipse o en el launchpad. «Comprobaciones fallidas» lleva a [lo que le ha fallado a ese usuario](autorizaciones.md#comprobaciones-fallidas).

## Origen de los datos de una vista CDS

![Qué lee una vista, de qué tabla sale cada campo y su SQL](img/origen-cds.png)

«Origen de los datos», en el menú de la vista o en la paleta de comandos, enseña:

- **Qué lee**, capa a capa hasta las tablas, con sus uniones. Sirve para ver por qué una consulta es lenta.
- **De dónde sale cada campo**: su tabla y su campo, aunque haya varias vistas por medio, y cómo se calcula si no es un campo tal cual.
- **El SQL** con el que está creada en la base de datos. Hace falta SAP HANA, y se lee con una clase temporal que se borra al terminar, así que no está en los sistemas productivos.

## Control de acceso de una vista CDS

![Asistente que limita qué filas de una vista ve cada usuario](img/control-acceso.png)

Un control de acceso (DCL) limita qué filas de una vista ve cada usuario. «Crear control de acceso para una vista CDS…» está en la paleta y en el botón derecho de la vista en el explorador. Pregunta qué puede ver cada uno:

| Opción | Qué filas ve el usuario |
|---|---|
| Según sus autorizaciones | Las que le permite un objeto de autorización (PFCG): eliges el campo de la vista, el objeto, su campo y la actividad |
| Solo lo suyo | Las que tienen su nombre de usuario en el campo que elijas |
| Como otra vista | Las mismas que en otra vista que ya tenga su control de acceso |
| Todo, sin límites | Todas |

El objeto se crea en SAP, pero el código queda sin guardar para que lo revises. **Hasta que lo guardas y lo activas no protege nada.** Para condiciones más complejas, sigue a partir de ese código.

Avisa si la vista ya tiene un control de acceso con su nombre, porque SAP suma los dos y se ve lo que permita cualquiera de ellos. También avisa si la vista lleva `#NOT_ALLOWED`, que hace que SAP no lo aplique.

Los controles de acceso salen además en la vista «RAP y OData», en la búsqueda y en «Nuevo objeto», que lo crea vacío.
