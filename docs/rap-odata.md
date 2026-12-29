# RAP y OData

[← Índice](../README.md)

![Un servicio OData V4 publicado y el resultado de una petición GET](img/odata.png)

- **Generar aplicación desde una tabla:** usa el generador RAP de SAP (CDS, comportamiento, proyección, servicio) y publica el resultado.
- **Crear OData desde una vista CDS:** crea la definición y el enlace de servicio, los activa y los publica, en V2 o V4.
- **Probador:** al abrir un enlace de servicio puedes publicarlo o retirarlo, lanzar GET, POST, PATCH, PUT y DELETE (gestiona el token CSRF y propone el cuerpo a partir de `$metadata`) y abrir la vista previa de Fiori Elements. Lo que ayuda a escribir, guardar y comprobar peticiones está en el apartado siguiente.

## Probar un servicio

Escribe la petición arriba o monta una con los botones de debajo. Los puntos que hay al principio de cada fila del resultado abren lo que se puede hacer con ese registro.

### Construir la consulta

![Una consulta con una condición y una asociación, y la ruta que resulta](img/odata-consulta.png)

«Construir la consulta» enseña los campos del servicio para elegir condiciones, qué campos y asociaciones se traen, el orden y cuántas filas. En V4 también agrupa y calcula sumas, medias, mínimos y máximos. La ruta se escribe sola arriba, donde se puede retocar; lo que cambies a mano no vuelve al formulario.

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

Registrarlos se hace en SAP: «Registrar en SAP…» copia el nombre y abre la transacción. «Administrar en SAP…» lleva también a la de OData V4, a la de servicios HTTP y a la de vaciar la memoria de modelos. Los servicios que se crean aquí con un enlace no lo necesitan: se publican con su botón.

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

Un aviso no siempre es un error: una proyección puede ser solo de consulta a propósito. Si algo no se puede leer, por ejemplo por permisos, el mapa lo dice arriba y sale incompleto.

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
- **Qué falta para publicarlo en ABAP Cloud**: servicio publicado, aplicación IAM y catálogo de negocio. Los que faltan se crean en Eclipse o en el launchpad.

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
