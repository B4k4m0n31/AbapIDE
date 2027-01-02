# Procesos de fondo, IDoc, RFC y workflow

[← Índice](../README.md)

Están en la vista *Análisis de errores*, en la barra de la izquierda, y en la paleta. Las tres listas funcionan como la de [registros](errores.md#registros): un filtro, el usuario, desde cuándo, y qué se ve. Si algo no se puede leer, lo dice y lo demás se ve igual.

## Procesos de fondo

![Procesos de fondo: cancelados, en curso, programados y terminados](img/procesos.png)

«Procesos de fondo» enseña los tuyos: los cancelados y terminados de las últimas 24 horas, y todos los que están en curso o programados. Un asterisco enseña los de todos.

![Un proceso cancelado, con sus pasos y su registro](img/proceso.png)

Al abrir uno se ven sus fechas y sus pasos, con el programa, la variante y el usuario de cada uno. Pulsando el programa se abre su código.

- «Leer el registro» trae sus mensajes, como en `SM37`.
- «Ver la salida» trae la lista que ha dejado un paso: las 2000 primeras líneas. Una salida que no sea una lista ABAP se mira en `SP01`.
- «Borrar…» lo borra de SAP, tras confirmar. No se puede deshacer. Uno en curso no se puede borrar.

### Programar un programa

![Programar un programa: variante, comienzo y repetición](img/programar.png)

«Programar un programa en segundo plano…», en la paleta, o «Programar…» en la lista. Con un programa abierto lo propone. Pide la variante y cuándo empieza, y se ejecuta con tu usuario. Puede empezar:

- **Ya, o a una hora**, la del servidor, y repetirse cada cierto tiempo.
- **Cuando ocurra un evento** de los que hay en `SM62`, con su parámetro si hace falta: solo la próxima vez, o cada vez que ocurra. Si el evento no existe en ese sistema, lo dice.
- **Cuando acabe otro proceso** de los tuyos que esté programado o en curso, siempre o solo si termina bien.

![Un proceso que empieza cuando ocurre un evento](img/programar-evento.png)

Ten en cuenta:

- Un programa con pantalla de selección y sin variante se ejecuta con sus valores por defecto.
- Sin permiso para liberar procesos, SAP lo deja sin liberar y el IDE avisa: no empieza hasta que alguien lo libera.
- Los comienzos en un servidor concreto, en un día laborable o al cambiar el modo de operación se programan en `SM36`.

## IDoc y RFC

![IDoc con error y llamadas RFC paradas en una sola lista](img/mensajes.png)

«IDoc y RFC» junta los IDoc cuyo último estado es un error, las llamadas de RFC transaccional (`SM58`) y las colas de salida y de entrada (`SMQ1`, `SMQ2`). Marca «Los demás IDoc» para ver también los correctos. El usuario filtra las llamadas RFC, no los IDoc.

![Un IDoc: el motivo del error, el código que lo trata, sus estados y su contenido por segmentos](img/idoc.png)

De un IDoc se ven los interlocutores, el historial de estados con su texto y el código: las funciones que admiten ese mensaje de entrada, según `WE57`, y los programas que han escrito cada estado. «Ver el contenido» enseña los segmentos con sus campos, sin los que están vacíos.

- El contenido puede llevar datos personales o de clientes. Hace falta el permiso `S_IDOCMON`, el mismo que pide `WE02`, y no se guarda en tu equipo.
- Se leen hasta 1000 segmentos. Los que ya no están en el diccionario se ven enteros, sin repartir en campos.
- El contenido de un IDoc no se puede cambiar aquí: para eso los botones abren `WE19` o `WE02`.
- Las llamadas de bgRFC no salen: se miran en `SBGRFCMON`.

### Volver a procesar

![Confirmación antes de volver a procesar un IDoc](img/idoc-reprocesar.png)

«Volver a procesar…», en la ficha de un IDoc, una llamada o una cola, o «Volver a procesar varios…» en la lista, hasta 50 a la vez. Al acabar dice cuáles han salido y cuáles no, con el estado en el que quedan.

- **Es de verdad**: puede crear pedidos, facturas o lo que haga ese mensaje, y no se puede deshacer. Corrige antes la causa del error.
- **IDoc de entrada** con error, o esperando a que alguien los procese. Los de salida se reenvían en `BD87`.
- **Llamadas de `SM58`**, una a una. Una **cola** de `SMQ1` o `SMQ2` se pone en marcha entera, con todas sus llamadas.
- Usa los programas de SAP que hay detrás de esas transacciones. Antes comprueba que en tu sistema dejan elegir un solo mensaje; si no, no los ejecuta y lo dice.

## Workflow

![Flujos con error, pasos por tratar y flujos en curso](img/workflow.png)

«Workflow» enseña los flujos con error, los que están en curso y los pasos que esperan a alguien. Marca «Flujos terminados» para ver también esos. El usuario filtra solo los pasos por tratar.

«Buscar por objeto…», o «Buscar el workflow de un objeto…» en la paleta, encuentra los flujos que tratan de un pedido, una factura o lo que sea, por su clave o parte de ella. También vale el número del flujo.

![Un flujo con error: el objeto del que trata, sus pasos y su contenedor](img/workflow-instancia.png)

Al abrir uno se ven su tarea, el objeto del que trata y sus pasos, con el estado y quién los trata. Si el objeto es de una clase, se abre su código. «Ver el contenedor» enseña sus datos.

- La fecha es la de creación. Un flujo que se creó hace un mes y ha fallado hoy no sale en las últimas 24 horas: búscalo por su objeto.
- El contenedor puede llevar datos personales o de clientes, y no se guarda en tu equipo. Los objetos que lleva dentro salen solo con su clave.
- El IDE no reinicia, completa ni reenvía nada: los botones abren `SWI1`, `SWPR` y `SWDD`.
- Los flujos archivados no salen.

## Lo que hace falta

- Las listas se leen de tablas de SAP: hace falta permiso para ver datos, y en SAP BTP no se puede. Traen como mucho 200 de cada clase.
- Leer un registro, una salida, el contenido de un IDoc o el contenedor de un flujo, programar o borrar un proceso y volver a procesar un mensaje crea una clase temporal en `$TMP`, la ejecuta y la borra. Pregunta antes, y no funciona en los sistemas productivos.
- Las horas son las del servidor.
