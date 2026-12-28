# Órdenes de transporte

[← Índice](../README.md)

![Una orden abierta con sus tareas y objetos](img/orden.png)

La vista lista tus órdenes abiertas o las de otro usuario y, si lo marcas, también las liberadas; en los sistemas recientes, solo las de las últimas cuatro semanas. Al abrir una se ven sus tareas y objetos, y cada objeto se abre con un clic si tiene editor aquí. Puedes cambiar el dueño de la orden o de una tarea, añadir usuarios y liberar.

Liberar no se puede deshacer. Antes de hacerlo, el IDE vuelve a leer la orden y pide confirmación con sus objetos, su destino y las tareas abiertas que se liberarán primero. Si SAP lo rechaza, se detiene ahí y muestra el motivo y lo que sí se ha liberado. No permite saltarse las comprobaciones de SAP (bloqueos o ATC); para eso, usa `SE09`.
