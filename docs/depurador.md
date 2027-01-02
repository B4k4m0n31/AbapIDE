# Ejecutar y depurar

[← Índice](../README.md)

## Depurador

![Programa parado en una línea, con variables, tabla interna vigilada y pila de llamadas](img/depurador.png)

Al poner el primer punto de ruptura se enciende el depurador del sistema. Se para cualquier proceso de tu usuario que pase por él: clases, tests, programas, transacciones o llamadas OData. Muestra pila, variables, tablas internas y expresiones vigiladas; permite condiciones y cambiar valores. Solo una herramienta por usuario puede escuchar a la vez: si Eclipse está depurando, uno de los dos se detiene.

### Parar sin saber la línea

![El programa parado en un COMMIT WORK, con el motivo a la izquierda](img/depurador-parar.png)

«Parar cuando ocurra algo…», bajo los puntos de ruptura o en la paleta, detiene el programa allí donde pase:

- **Una excepción**: al lanzarse, aunque el programa la capture después. Sirve para encontrar de dónde sale un error.
- **Una instrucción**, como `COMMIT WORK` o `CALL FUNCTION`. La lista la da el sistema.
- **Un mensaje** de una clase de mensajes, de cualquier tipo o solo de uno.

Quedan en la misma lista que los demás, con las mismas opciones menos la condición. Al parar se abre la línea y, si SAP lo dice, aparece el motivo. Una instrucción muy común, como `SELECT`, para continuamente: desactívala cuando no la necesites.

### Parar cuando cambie una variable

![El programa parado porque ha cambiado LV_COUNT, con el valor de antes y el de ahora](img/depurador-variable.png)

Con el programa parado, clic derecho en una variable y «Parar cuando cambie». Al continuar se detiene en la instrucción siguiente al cambio y dice el valor de antes y el de ahora. También está en «Parar cuando ocurra algo…», donde puedes escribir el nombre y una condición.

La variable tiene que verse donde el programa está parado. Estos puntos salen en la lista de puntos de ruptura y desaparecen al terminar el programa.

### Depurar a otro usuario

Para peticiones de OData, RFC o procesos de fondo que van con otro usuario: «Depurar a otro usuario…», en la paleta o con clic derecho en el depurador del sistema. Mientras esté puesto, en la lista sale su nombre y lo tuyo no se para. Para volver, repítelo con el campo vacío.

Todo lo que ejecute esa persona se queda parado hasta que continúes: avísala antes. SAP decide si tienes permiso para hacerlo.

Si depuras en dos sistemas y se para un programa en cada uno, se ve primero el que se paró antes. El otro espera, con un aviso, y aparece cuando el primero sigue.

## Puntos de registro

![Los datos de un punto de registro: qué se guarda, la condición, el usuario y cuánto dura](img/punto-registro.png)

Guardan un valor cada vez que se pasa por una línea, sin parar el programa ni cambiar el código. Con el cursor en la línea, «Poner un punto de registro…», en la paleta. Se elige qué guardar (el valor de una expresión, varios campos o la pila de llamadas), una condición, de qué usuario y durante cuánto tiempo.

«Puntos de registro», en la vista *Análisis de errores*, enseña los que hay, cuántas veces se ha pasado y los valores guardados. El código tiene que estar guardado y activo. En los sistemas productivos se ven, pero no se ponen ni se quitan.

## Ejecutar funciones y métodos

![El formulario de un módulo de función, con una tabla de entrada y su resultado](img/ejecutar-funcion.png)

Con un módulo de función o una clase abiertos, `F9` enseña un formulario con sus parámetros, como `SE37` y `SE24`. También está en la paleta, «Ejecutar módulo de función o método…», y en la vista *Análisis de errores*. En una clase se elige el método; si no es estático, se piden también los datos para crear la instancia. Una clase de consola se sigue ejecutando como siempre: para sus métodos, usa la paleta.

- Los valores simples se escriben tal cual: `20261231` para una fecha, punto en los decimales y `X` para verdadero. Lo que se deja vacío y es opcional no se envía.
- Las estructuras se rellenan campo a campo, y las tablas, por filas con «Añadir fila». Cada campo lleva su descripción si es del diccionario. Lo que se deja vacío va con su valor inicial.
- En una tabla se pueden pegar varias celdas copiadas de una hoja de cálculo: se reparten desde donde está el cursor y se añaden las filas que falten.
- Una estructura o una tabla dentro de otra se abre con «Rellenar».
- Los números y las fechas se comprueban antes de ejecutar. Los campos de bytes se escriben en hexadecimal.
- Si no se pueden leer los campos de un tipo, el formulario lo dice y se escribe en JSON, con las fechas como `2026-12-31`.
- A la derecha está el tipo de cada parámetro. No se puede cambiar, salvo que en el código sea genérico, como `ANY TABLE`: entonces hay que decir cuál usar.
- El resultado enseña cada valor devuelto, con las tablas en filas, o la excepción y su mensaje. Una tabla o una estructura dentro de otra se abre pulsándola.

**Se ejecuta de verdad.** Al terminar se deshacen los cambios pendientes, salvo que marques «Guardar los cambios al terminar», que siempre pide confirmación. Lo que el propio código guarde, envíe o borre por su cuenta no se puede deshacer. En los sistemas productivos no se puede ejecutar.

SAP no ofrece un servicio para esto: el IDE crea una clase temporal en `$TMP`, la ejecuta y la borra. Si no la puede borrar, dice su nombre. Los puntos de ruptura que tengas puestos paran también aquí.

## Programas y transacciones

Se abren en una pestaña con SAP GUI para HTML (nodo SICF `/sap/bc/gui/sap/its/webgui`). Si rellenas la entrada de SAP Logon del sistema, también en SAP GUI para Windows. BTP ABAP Environment no tiene transacciones ni programas: allí se ejecutan clases.

`Ctrl+Alt+T` ejecuta una transacción por su código o su descripción. Las que sirven para buscar errores están además en la vista [Análisis de errores](errores.md). «Transacciones por tarea», en la paleta o en el botón de lista de «Ejecución y depuración», abre una página con las más usadas agrupadas por lo que quieres hacer: tablas, parametrización, errores, jobs, IDocs, permisos, transportes…

![Las transacciones agrupadas por tarea, con una favorita](img/transacciones.png)

- El filtro busca por código, por descripción y por tarea, y también entre las transacciones del sistema, con las tuyas. `Intro` abre la primera, o la que coincida con el código.
- La estrella guarda una transacción en favoritas. Las favoritas y las recientes salen las primeras y valen para todos los sistemas de este equipo.
- Si el sistema tiene entrada de SAP Logon, cada línea lleva un botón para abrirla en SAP GUI para Windows.

La lista es fija: que salga una transacción no quiere decir que exista en tu sistema ni que tengas permiso. Eso lo dice SAP al abrirla.
