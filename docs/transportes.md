# Órdenes de transporte

[← Índice](../README.md)

![Una orden abierta con sus tareas y objetos](img/orden.png)

La vista lista tus órdenes abiertas o las de otro usuario y, si lo marcas, también las liberadas; en los sistemas recientes, solo las de las últimas cuatro semanas. Al abrir una se ven sus tareas y objetos, y cada objeto se abre con un clic si tiene editor aquí. Puedes cambiar el dueño de la orden o de una tarea, añadir usuarios y liberar.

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

## Liberar

Liberar no se puede deshacer. Antes de hacerlo, el IDE vuelve a leer la orden y pide confirmación con sus objetos, su destino y las tareas abiertas que se liberarán primero. Si SAP lo rechaza, se detiene ahí y muestra el motivo y lo que sí se ha liberado. No permite saltarse las comprobaciones de SAP (bloqueos o ATC); para eso, usa `SE09`.
