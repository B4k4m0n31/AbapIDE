# Novedades

## 0.1.16

**Novedades**

- El depurador puede parar sin que marques una línea: cuando se lanza una excepción, se ejecuta una instrucción (como `COMMIT WORK`) o sale un mensaje concreto. Sirve para encontrar de dónde viene un error.
- El depurador también puede parar cuando cambia una variable, y dice qué valor tenía antes y cuál tiene ahora. Se puede poner una condición.
- Pasar un objeto de una orden de transporte a otra, o entre tareas de la misma, si el sistema lo permite.
- Quitar un objeto de una orden de transporte sin borrarlo ni cambiarlo, si el sistema lo permite.
- Borrar órdenes y tareas que no tienen objetos.
- Ver los registros de una orden: qué se ha hecho con ella y cómo ha ido su transporte.

## 0.1.15

**Correcciones**

- Si se abría el programa dos veces en el mismo instante justo después de actualizarlo, una de ellas podía quedarse parada con un error.

## 0.1.14

**Novedades**

- Comprobar una orden de transporte antes de liberarla: un solo informe con los objetos sin activar, lo que falta en la orden, los hallazgos de ATC y los tests que fallan. No cambia nada, y al liberar te recuerda lo que encontró.
- Transacciones de SAP agrupadas por tarea (tablas, jobs, IDocs, permisos…), con filtro, favoritas y recientes.
- Borrar objetos y cambiarlos de paquete sin salir del programa, con clic derecho en el explorador. Antes de borrar te dice qué otros objetos lo usan y te pide escribir el nombre. Los objetos de SAP no se pueden tocar.
- Buscar un texto en el código de todo un paquete y sus subpaquetes: clic derecho en el paquete o `Ctrl+Alt+F`. Los resultados salen por objeto, con la línea marcada, y se abren con un clic. Admite expresiones regulares y dejar fuera los comentarios.
- Si el programa se cierra de golpe, ya no se pierde lo que no habías guardado: vuelve a su pestaña, sin guardar, la próxima vez que lo abres. Si otra persona cambió el objeto mientras tanto, te avisa.

**Correcciones**

- La primera vez que se abría una versión, a veces el programa no arrancaba y salía un error, si el antivirus estaba revisando los ficheros en ese momento. Ahora espera a que termine.

## 0.1.13

**Mejoras**

- AbapIDE se abre antes: a partir de la segunda vez, la ventana tarda aproximadamente la mitad en estar lista.
- El ejecutable ocupa un 17 % menos (unos 90 MB en lugar de 108), así que cada actualización se descarga antes.
- Reorganización interna, sin cambios en lo que hace el programa.

## 0.1.12

**Novedades**

- Mapa del objeto RAP: un dibujo con las tablas, vistas, comportamientos, clases, pantallas y servicios de una aplicación. Al pulsar una pieza se abre, y avisa de lo que falta: métodos sin crear, vistas sin control de acceso, objetos sin activar o servicios sin publicar.
- Al añadir una acción a un comportamiento RAP, el asistente puede llevarla también a la proyección y poner su botón en la tabla y en la ficha de la aplicación.

## 0.1.11

**Novedades**

- Asistente para añadir una acción, una validación o una determinación a un comportamiento RAP: la escribe en la definición y crea su método en la clase. Lo deja sin guardar para revisarlo.
- Comportamientos RAP: crea en la clase los métodos que la definición declara y aún no están (acciones, validaciones, determinaciones, autorizaciones…), con sus parámetros. Si la clase no existe, la crea. Está en la paleta y en el botón derecho.
- Anotaciones CDS: al escribir `@` se proponen las anotaciones que conoce tu sistema, sus partes y los valores que admite cada una. Al pasar el ratón se explica qué hace.
- Control de acceso CDS: un asistente crea la regla que limita qué filas de una vista ve cada usuario, según sus autorizaciones, su nombre de usuario o las condiciones de otra vista. Los controles de acceso salen también en la vista «RAP y OData», en la búsqueda y al crear un objeto.

## 0.1.10

**Novedades**

- Renombrar en todo el sistema (`Mayús+Alt+R`): cambia el nombre de una variable, un método, un atributo… en todos los objetos que lo usan. Antes de guardar nada enseña qué va a cambiar en cada uno.
- Extraer método (`Mayús+Alt+M`): lleva las instrucciones seleccionadas a un método nuevo, con los parámetros que propone SAP, y deja la llamada en su lugar. También con vista previa.

**Correcciones**

- Después de cerrar una comparación de versiones o un plan de Claude Code, el botón derecho podía dejar de abrir el menú del editor.

## 0.1.9

**Novedades**

- Volcados (`ST22`) sin salir del programa: lista de los errores que han detenido un programa, tuyos o de otros usuarios, con la descripción, el código, la pila de llamadas y el volcado completo. Un botón abre la línea que falló, y se pueden poner puntos de ruptura en ella, en el resto del código y en cada nivel de la pila. Están en la paleta, en *Ejecución y depuración* y con `Ctrl+Alt+D`.

**Cambios**

- El programa ya no incluye el sistema de demostración, el SAP simulado con datos de ejemplo. Tampoco pregunta por él al abrirse por primera vez ni aparece en los ajustes. Tus sistemas y ajustes no cambian.

**Correcciones**

- Al abrir un objeto en una línea concreta desde una página, como los ajustes o una orden, el editor a veces se quedaba al principio del código.

## 0.1.8

**Novedades**

- Estilos para el código, elegidos por separado para el modo oscuro y el claro: Monokai, Dracula, Nord, Solarized, GitHub, uno con los colores de SAP GUI y dos de alto contraste. Se puede cambiar cada color y guardar estilos propios. Están en *Ajustes → Editor*.

**Cambios**

- El aviso que sale mientras se instala una actualización solo dice que se está actualizando, sin el número de versión.
- El tema claro u oscuro se cambia solo en *Ajustes → General*: ya no hay un botón en la barra de la izquierda.

**Correcciones**

- Al cambiar el tamaño de letra o el tema en los ajustes, la página se recargaba y el campo perdía la selección.

## 0.1.7

**Novedades**

- Cada sistema lleva su tipo, con un color y su nombre: desarrollo (verde), calidad o pruebas (ámbar) y productivo (rojo). Se ve en el explorador, en las pestañas y en la barra de abajo. Al conectar se pregunta a SAP de qué tipo es, y se puede elegir a mano.

**Cambios**

- En los sistemas productivos ahora solo se puede consultar: no deja guardar, activar, crear, ejecutar clases ni tests, transportar, publicar ni desplegar. Tampoco puede hacerlo Claude Code. Antes de abrir una transacción o activar el depurador, avisa. Si SAP dice que un sistema que ya tenías es productivo, esto se le aplica al conectar.

## 0.1.6

**Cambios**

- El sistema de demostración, el SAP simulado para probar el programa, ahora es opcional. Al abrir AbapIDE por primera vez pregunta si lo quieres, y se puede poner o quitar en *Ajustes → General*. Quien ya usaba el programa lo conserva hasta que lo quite.
- En inglés, la opción «(ninguno)» de algunos desplegables de Fiori salía sin traducir.

## 0.1.5

**Cambios**

- Al guardar ajustes, sistemas, variantes o snippets podía salir un error si otro programa, como el antivirus, estaba leyendo el fichero en ese momento. Ahora espera un poco y lo vuelve a intentar.

## 0.1.4

**Cambios**

- En «Textos por idioma» ya se pueden escribir las traducciones de las etiquetas de los elementos de datos y de los valores fijos de los dominios, sin salir a SAP. Antes de guardar enseña qué va a cambiar y pide confirmación. Solo en sistemas recientes, que tengan la API XCO de SAP, y con objetos de paquetes que se transportan; lo demás se sigue traduciendo en SAP.
- Al cerrar una pestaña con traducciones sin guardar, pregunta antes de perderlas.
- Al apagar el depurador justo cuando volvía a esperar, SAP podía quedarse esperando a un depurador que ya no estaba. Corregido.
- La dirección de descarga pasa a ser github.com/B4k4m0n31/AbapIDE. Las versiones anteriores se siguen actualizando solas.

La traducción se ha probado con un SAP simulado, todavía no con uno real: pruébala antes con un objeto que no importe.

## 0.1.3

AbapIDE es un editor de escritorio para programar en SAP (ABAP, RAP, OData y Fiori) sin usar Eclipse.

**Cambios**

- El aviso que aparece al preparar el programa por primera vez sale en español si Windows lo tiene configurado y, si no, en inglés. Al actualizar, sale en el idioma elegido en el IDE. Antes salía siempre en los dos.
- Después de actualizar se borra el fichero descargado, que ocupaba unos 108 MB.

**Cómo actualizar:** si ya usas la 0.1.1 o una posterior, no tienes que hacer nada; se instala al cerrar el programa. Si es la primera vez, descarga el `.exe` y ábrelo. Windows puede pedir confirmación porque no lleva certificado.

## 0.1.2

**Cambios**

- Nueva página «Textos por idioma»: enseña la descripción de un objeto y los textos del diccionario (etiquetas, valores fijos, campos) junto a su traducción, y dice cuáles faltan. Es de solo lectura; el botón «Traducir en SAP» abre la transacción donde se traducen.
- Hasta que se elige un idioma, el IDE sale en español si Windows lo tiene configurado, sea de donde sea, y si no, en inglés.
- Al reiniciar para actualizar, el aviso dice que se está actualizando. Antes hablaba del primer uso.
- Al abrir un objeto, sus elementos de texto se distinguen del programa en la lista de abiertos.

## 0.1.1

Primera versión publicada, y la primera que se actualiza sola.

- Busca versiones nuevas al abrir y cada cuatro horas, las descarga y las instala al cerrar. Solo acepta las firmadas por quien publica.
- Al arrancar vuelven las pestañas que estaban abiertas.
- Los elementos de texto tienen un botón que abre SAP para traducirlos.
