# Ajustes, idioma y pestañas

[← Índice](../README.md)

![Ajustes generales: idioma, tema, letra, pestañas y actualizaciones](img/ajustes.png)

El engranaje de abajo a la izquierda (`Ctrl+,`) reúne el idioma (español o inglés), el tema, la letra, el editor, Claude Code y **Clientes y sistemas**, donde los sistemas se agrupan por la empresa a la que pertenecen. Hasta que elijas uno, el idioma es el español si Windows lo tiene configurado, sea del país que sea, y si no, el inglés. Cambiar de idioma recarga la ventana. Los textos que envía SAP salen en el idioma de conexión de cada sistema.

![Sistemas agrupados por cliente, con sus datos de conexión](img/clientes-sistemas.png)

**Estilo del editor.** En *Ajustes → Editor* se eligen los colores del código, uno para el modo oscuro y otro para el claro; se usa el del tema que esté puesto. Por defecto hay seis oscuros (Oscuro, Monokai, Dracula, Nord, Solarized y alto contraste) y cinco claros (Claro, Clásico de SAP GUI, GitHub, Solarized y alto contraste).

Se puede cambiar cada color, poner los comentarios en cursiva y las palabras clave en negrita. Al tocar un estilo por defecto se crea una copia tuya, a la que puedes cambiar el nombre, devolver sus colores o eliminar. Los cambios se ven al momento y se guardan solos, en este equipo. El estilo vale para el código; el resto de la ventana sigue el tema.

![Estilo personalizado, con la muestra y sus colores](img/estilo-propio.png)

**Tipo de sistema.** Se cambia en cada sistema con «Tipo de sistema…». Se explica en [Empezar](empezar.md#tipo-de-sistema).

**Sistema de demostración.** Se pone o se quita en *Ajustes → General*. Al quitarlo se cierran sus pestañas y, si hay cambios sin guardar, pregunta antes.

**Pestañas al arrancar.** Vuelven los objetos abiertos, con el cursor donde estaba, y también las tablas, órdenes, servicios OData, aplicaciones y ficheros de proyectos. Si la contraseña del sistema está recordada, se conecta solo; si no, vuelven al conectar. No se reabren las transacciones, las consolas SQL, las conversaciones con Claude ni el sistema de ejemplo, y **lo que no se guardó no se conserva**. Se quita en *Ajustes → General*.
