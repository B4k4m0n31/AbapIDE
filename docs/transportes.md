# Órdenes de transporte

[← Índice](../README.md)

![Una orden abierta con sus tareas y objetos](img/orden.png)

La vista lista tus órdenes abiertas o las de otro usuario y, si lo marcas, también las liberadas; en los sistemas recientes, solo las de las últimas cuatro semanas. Al abrir una se ven sus tareas y objetos, y cada objeto se abre con un clic si tiene editor aquí. Puedes cambiar el dueño de la orden o de una tarea, añadir usuarios y liberar.

## Crear una orden

![El formulario de una orden nueva](img/orden-crear.png)

El botón **+** de la vista, o «Crear una orden de transporte…» en la paleta, crea una orden vacía a tu nombre y la abre. Se pide:

- **Descripción**, de hasta 60 caracteres. Si usas [tareas de Jira](#tareas-de-jira), «De una tarea…» la toma de una.
- **Clase**: workbench, para programas y demás objetos; customizing, para la configuración; o copias, para llevar objetos a otro sistema, normalmente el de pruebas, sin liberar la orden en la que están. Las dos primeras se crean con una tarea tuya; las de copias no tienen tareas.
- **Destino**: el sistema al que irá. Se propone el de tus otras órdenes. Si lo dejas vacío, la orden es local y no llega a ningún otro sistema. En las de copias es obligatorio.

### Llenar una orden de copias

![Confirmación antes de incluir en una orden de copias los objetos de otra](img/orden-copias.png)

Una orden de copias se crea vacía. En su página, «Incluir objetos de otra orden…» apunta en ella los de otra, contando los de sus tareas. Vale una orden tuya, también liberada, o el número de una de otra persona, y se puede repetir con varias. La orden de origen y los objetos no cambian. Al liberar, los objetos viajan como estén activos en ese momento.

SAP no lo ofrece por ADT, así que el IDE crea una clase temporal en `$TMP`, la ejecuta y la borra. Después vuelve a leer la orden y dice qué objetos no ha incluido SAP, si falta alguno. Solo puede hacerlo el dueño de la orden de copias, y no funciona en SAP BTP ni en los sistemas productivos.

Al guardar un objeto que pida orden, SAP la ofrece si su destino sirve para ese paquete. En los sistemas antiguos que no permiten crearla así, el IDE lo dice y hay que usar `SE09` o crearla al guardar un objeto. En un sistema productivo no se puede.

## Añadir objetos a mano

![Elegir los objetos que se añaden a una orden](img/orden-anadir.png)

«Añadir objetos…» registra en la orden los que elijas, sin tener que cambiarlos. Se buscan por su nombre y se pueden marcar varios de distintas búsquedas. Van enteros: para llevar solo un método o un módulo de función, cámbialo y guárdalo con esa orden.

- En una orden de workbench, SAP los pone en tu tarea y **quedan bloqueados**: nadie podrá registrarlos en otra orden hasta que se libere. Si otra persona los tiene en la suya, SAP lo rechaza.
- En una de copias no se bloquean, y viajan como estén activos al liberar.
- Los objetos locales no se pueden añadir: llévalos antes a un paquete que se transporte. Las órdenes de customizing llevan contenido de tablas, no objetos.

También usa una clase temporal, y no funciona en SAP BTP ni en los sistemas productivos. Al acabar se vuelve a leer la orden y se dice cuáles faltan.

## Tareas de Jira

![Una orden con su tarea de Jira y el estado en el que está](img/tareas.png)

En *Ajustes → Tareas* se dice dónde lleva las tareas tu equipo: Jira en la nube, un Jira propio u otro programa del que solo se abre la página. En los dos primeros hace falta un token tuyo, que se guarda cifrado en este equipo.

- La página de una orden enseña sus tareas, con su estado y quién las lleva. Se reconocen solas si su número, como `VEN-12`, está en la descripción de la orden. Con «Relacionar una tarea…» se añade otra; esa relación se guarda en este equipo, no en SAP.
- El botón del comentario anota la orden en la tarea. Antes enseña el texto, que se puede cambiar, y solo se publica al confirmarlo.
- Al guardar un objeto que pide orden, «Crear una orden desde una tarea…» toma la descripción de una de tus tareas abiertas. SAP admite 60 caracteres; lo demás se corta.

## Mover objetos a otra orden

![Confirmación antes de pasar un objeto a otra tarea de la orden](img/orden-mover.png)

Las flechas que hay junto a cada objeto lo pasan a otra tarea de la misma orden o a otra orden abierta. Sale la lista de las tuyas; para una de otra persona, escribe su número. Si la orden elegida tiene varias tareas abiertas, eliges cuál. El objeto no cambia: solo viaja con la otra orden.

Para pasar varios de una vez, usa el botón con las flechas que hay en la cabecera de cada tarea: marcas los objetos y eliges el destino. Se mueven uno a uno, y al final se dice cuáles siguen donde estaban.

Las dos órdenes tienen que ser de la misma clase (workbench o customizing). Después de mover, el IDE vuelve a leer las dos para comprobar que el objeto ha cambiado de sitio. Como al quitar objetos, el botón solo sale si el sistema lo permite.

## Quitar objetos y borrar órdenes

El botón del guion, junto a cada objeto, lo quita de su tarea. El objeto no se borra ni cambia, pero lo que hayas modificado en él ya no viaja con esa orden. El IDE lee la orden justo antes y justo después, y avisa si SAP dice que lo ha quitado y sigue ahí. El botón solo sale en órdenes abiertas y si el sistema lo permite; en los antiguos hay que usar `SE09`.

«Borrar orden…» y la papelera de una tarea borran solo lo que está abierto y no tiene objetos. No se puede deshacer.

## Registros

![Lo que se ha hecho con una orden y sus registros de transporte](img/orden-registros.png)

«Ver registros» enseña lo que se ha hecho con la orden (quién la creó, qué se añadió o se quitó) y los registros de su transporte. Si el sistema no los da, lo dice y remite a `SE09`.

## Comprobar una orden

![El informe de una orden, con un objeto sin activar y dos avisos de ATC](img/orden-comprobar.png)

«Comprobar orden» reúne en un solo informe lo que conviene arreglar antes de liberar. Mira la orden y todas sus tareas:

- **Objetos sin activar.**
- **Lo que falta en la orden**: objetos propios (`Z`, `Y` o con espacio de nombres) que salen en el código y no van a llegar. Es un error si son locales, porque no se transportan. Es un aviso si tienen cambios en otra orden sin liberar: solo importa el orden si son nuevos o si dependes de esos cambios.
- **ATC**, con la variante del sistema o la que hayas elegido. Los hallazgos de prioridad 1 cuentan como error; los demás, como aviso.
- **Tests unitarios** de clases, programas y grupos de funciones. No se lanzan en un sistema productivo.

Cada línea abre el objeto en su sitio. En órdenes grandes puede tardar; se ve por dónde va y se puede parar. Lo que no se ha podido comprobar se dice, para no darlo por bueno.

El informe no cambia nada ni impide liberar. Al pulsar «Liberar orden…» te recuerda qué encontró, si no la has comprobado o si ha cambiado desde entonces.

Lo que falta se busca por los nombres escritos en el código, así que puede dejarse algo: nombres compuestos al ejecutar, o lo que usan los objetos sin código, como el dominio de un elemento de datos. También puede avisar de algo que solo se nombra en un texto. Mira como mucho 200 nombres por orden. No sabe si un objeto existe ya en el sistema de destino.

## Revisar los cambios

![Los cambios de una orden, con un comentario](img/revisar-orden.png)

«Revisar los cambios» junta en una página todo lo que cambia la orden: cada parte de cada objeto, comparada con la última versión que había antes de ella. Si la orden está liberada se compara lo que dejó ella, no lo que hay ahora. Puedes anotar comentarios junto a cada cambio y copiarlos todos para enviarlos. Se guardan solo en tu equipo: SAP no los ve, ni tus compañeros.

Lo que no tiene código, como un dominio, se nombra al final sin diferencias. SAP guarda versiones al liberar, así que un objeto cambiado en dos órdenes abiertas enseña los cambios de las dos.

## Comparar con otro sistema

![Un paquete comparado con el mismo en otro sistema](img/comparar-sistemas.png)

«Comparar con otro sistema…», en una orden o en el menú de un paquete, dice qué objetos son distintos, cuáles no están en el otro sistema y, en un paquete, cuáles están solo allí. Al desplegar uno se ven sus diferencias. Hay que estar conectado a los dos. Solo lee, así que también sirve con uno productivo.

Se compara el código activo o guardado y la definición de tablas, dominios y elementos de datos. Lo demás sale como «Sin comparar». En paquetes grandes tarda y se puede parar.

## Repositorios de Git

![Los repositorios de Git vinculados a un sistema](img/git.png)

«Repositorios de Git», en la paleta, reúne los de abapGit y gCTS del sistema:

- **abapGit**: vincular un repositorio a un paquete, ver qué ha cambiado en SAP y subir lo que elijas con su mensaje, traer lo que hay en Git, cambiar de rama o crearla y desvincular. El sistema necesita la parte de abapGit para ADT, que en SAP BTP viene incluida; el informe `ZABAPGIT` suelto no basta.
- **gCTS**: traer, cambiar de rama, subir lo que hay en una orden y ver el historial. Los repositorios se crean y configuran en SAP.

Traer de Git sobrescribe lo que haya en SAP: se avisa y se pide confirmación. Antes de subir se vuelve a leer lo que hay, por si ha cambiado.

El usuario y la contraseña o token de un repositorio privado se piden aquí, van a SAP, que es quien entra en Git, y se olvidan al cerrar el programa. gCTS usa los que tenga guardados SAP.

## Liberar

Liberar no se puede deshacer. Antes de hacerlo, el IDE vuelve a leer la orden y pide confirmación con sus objetos, su destino y las tareas abiertas que se liberarán primero. Si SAP lo rechaza, se detiene ahí y muestra el motivo y lo que sí se ha liberado. No permite saltarse las comprobaciones de SAP (bloqueos o ATC); para eso, usa `SE09`.
