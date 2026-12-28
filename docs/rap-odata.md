# RAP y OData

[← Índice](../README.md)

![Un servicio OData V4 publicado y el resultado de una petición GET](img/odata.png)

- **Generar aplicación desde una tabla:** usa el generador RAP de SAP (CDS, comportamiento, proyección, servicio) y publica el resultado.
- **Crear OData desde una vista CDS:** crea la definición y el enlace de servicio, los activa y los publica, en V2 o V4.
- **Probador:** al abrir un enlace de servicio puedes publicarlo o retirarlo, lanzar GET, POST, PATCH, PUT y DELETE (gestiona el token CSRF y propone el cuerpo a partir de `$metadata`) y abrir la vista previa de Fiori Elements.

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
