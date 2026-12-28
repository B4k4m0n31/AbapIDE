# Ejecutar y depurar

[← Índice](../README.md)

## Depurador

![Programa parado en una línea, con variables, tabla interna vigilada y pila de llamadas](img/depurador.png)

Al poner el primer punto de ruptura se enciende el depurador del sistema. Se para cualquier proceso de tu usuario que pase por él: clases, tests, programas, transacciones o llamadas OData. Muestra pila, variables, tablas internas y expresiones vigiladas; permite condiciones y cambiar valores. Solo una herramienta por usuario puede escuchar a la vez: si Eclipse está depurando, uno de los dos se detiene.

## Volcados

![Lista de volcados, con su fecha, usuario, error y programa](img/volcados.png)

«Volcados (ST22)», en la paleta, en la vista *Ejecución y depuración* o con `Ctrl+Alt+D`, enseña los errores que han detenido un programa. Salen los tuyos de las últimas 24 horas; se puede poner otro usuario, un asterisco para ver los de todos, o elegir la última hora o todo lo que guarda SAP. Se cargan de 50 en 50, y el filtro busca entre los ya cargados.

![Un volcado: descripción, análisis, código con la línea que falló y pila de llamadas](img/volcado.png)

Al abrir uno se ve qué ha pasado, el código con la línea que falló y la pila de llamadas. «Ir a la línea del error» abre el programa en esa línea, y cada nivel de la pila abre la suya. El nombre del programa y el de la excepción también se abren.

**Puntos de ruptura.** Se ponen y se quitan sin abrir el código: el de la línea del error, con el botón de arriba; los demás, pulsando el número de línea del código o el círculo de cada nivel de la pila. Son los mismos que se ven en el editor. Al poner el primero se enciende el depurador, y basta con repetir lo que falló para que se pare ahí. En un sistema productivo avisa antes. Con doble clic en una línea se abre en el editor.

Debajo está el volcado completo por capítulos: variables, campos del sistema, entorno… Consultarlos no cambia nada en SAP, así que también vale en sistemas productivos.

- Se abre el código activo de ahora: si ha cambiado desde el error, la línea puede no ser la misma.
- Los textos salen en el idioma en el que los da SAP.
- Los sistemas antiguos, como 7.50, solo dan el resumen; el resto está en la transacción `ST22`.
- Algunas partes, como ciertos includes, llegan sin una dirección exacta: se abre el objeto por su nombre, y no se puede poner el punto de ruptura desde el volcado.

## Programas y transacciones

Se abren en una pestaña con SAP GUI para HTML (nodo SICF `/sap/bc/gui/sap/its/webgui`). Si rellenas la entrada de SAP Logon del sistema, también en SAP GUI para Windows. BTP ABAP Environment no tiene transacciones ni programas: allí se ejecutan clases.

`Ctrl+Alt+T` ejecuta una transacción por su código o su descripción. «Transacciones por tarea», en la paleta o en el botón de lista de «Ejecución y depuración», abre una página con las más usadas agrupadas por lo que quieres hacer: tablas, parametrización, errores, jobs, IDocs, permisos, transportes…

![Las transacciones agrupadas por tarea, con una favorita](img/transacciones.png)

- El filtro busca por código, por descripción y por tarea, y también entre las transacciones del sistema, con las tuyas. `Intro` abre la primera, o la que coincida con el código.
- La estrella guarda una transacción en favoritas. Las favoritas y las recientes salen las primeras y valen para todos los sistemas de este equipo.
- Si el sistema tiene entrada de SAP Logon, cada línea lleva un botón para abrirla en SAP GUI para Windows.

La lista es fija: que salga una transacción no quiere decir que exista en tu sistema ni que tengas permiso. Eso lo dice SAP al abrirla.
