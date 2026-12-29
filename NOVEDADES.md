# Novedades

## 0.1.18

**Novedades**

- ATC pendientes: lo que hay por corregir en el sistema, por objeto, mensaje o responsable, con las correcciones que propone SAP y la opción de volver a comprobar.
- Dos editores a la vez: una clase y sus tests, o una vista CDS y su comportamiento, uno al lado del otro.
- Guardar el código de un paquete para leerlo y buscar en él sin conexión. Se guarda cifrado en el equipo.
- Crear y editar tipos de tabla, objetos de bloqueo y ayudas de búsqueda con un formulario.
- Escribir los textos largos de los mensajes.
- Traducir también descripciones, campos con texto propio y objetos locales, y en sistemas antiguos.
- Registrar servicios de SAP Gateway sin abrir su transacción.
- Ver los proyectos de SEGW, con su modelo, y saltar al código de cada operación.
- Generar un objeto RAP completo a partir de varias tablas: cabecera, posiciones y subposiciones. Todo el código se ve antes de crearlo.
- Crear desde el mapa del objeto RAP lo que sus avisos dicen que falta.
- Añadir borradores a un objeto RAP que ya existe.
- Eventos de negocio: declararlos, lanzarlos al guardar y crear la clase que los recibe.
- Ampliar vistas, tablas, comportamientos y servicios de SAP o de otro equipo sin modificarlos.
- Dar acceso a un servicio en ABAP Cloud: aplicación IAM, catálogo de negocio y su publicación.
- Añadir a las aplicaciones Fiori columnas, secciones, botones y código propios, y elegir qué se abre al pulsar una fila.
- Textos de una aplicación Fiori en una tabla, con todos sus idiomas y lo que falta por traducir.
- Diseñar vistas SAPUI5 arrastrando controles y cambiando sus propiedades.
- Tarjetas de enlaces, con varias vistas y con indicador en las páginas de resumen.
- Adaptar aplicaciones de SAP sin modificarlas, eligiendo el control en la vista previa.
- Vista previa de las aplicaciones Fiori con datos simulados, sin conexión con SAP, y en tamaño de móvil o tableta, otros idiomas y otros temas.
- Revisar y completar el código JavaScript y TypeScript de SAPUI5, con lo que está obsoleto y lo que falta de accesibilidad.
- Crear y ejecutar pruebas de aplicaciones Fiori, unitarias y de pantalla, y ver qué falla.
- Claude Code puede pedir permiso para ejecutar tests, pasar el ATC, revisar una orden o estudiar un volcado. Eliges qué permites y ves lo que recibe.
- Las conversaciones con Claude Code se guardan cifradas en tu equipo, para verlas, continuarlas o borrarlas.
- Al desplegar una aplicación Fiori, elegir qué ficheros suben y compilarla, también con TypeScript, sin instalar nada.
- Definir cómo se abre una aplicación desde el launchpad y comprobar si ya está en el sistema. Los destinos se eligen de una lista.
- Preparar, empaquetar y desplegar aplicaciones Fiori en SAP BTP, con las herramientas de SAP.
- Crear proyectos CAP, ponerlos en marcha y hacer una aplicación Fiori sobre ellos.

**Arreglos**

- Pulsar una pestaña con la rueda del ratón la cierra.
- Al buscar un objeto, si varios se llaman igual se ve el tipo de cada uno.

## 0.1.17

**Novedades**

- Nueva vista «Análisis de errores» en la barra de la izquierda: junta los registros, los volcados y las transacciones de SAP que ayudan a encontrar un error.
- Los volcados, los errores de SAP Gateway, el log de aplicación (`SLG1`) y los mensajes del sistema se ven en una sola lista, por fecha, con filtros. Un error de Gateway enseña su detalle y lleva al código.
- Ejecutar módulos de función y métodos con un formulario, como en `SE37` y `SE24`. Las estructuras se rellenan campo a campo y las tablas por filas, que también se pueden pegar desde una hoja de cálculo. Los cambios pendientes se deshacen al terminar, salvo que se pida guardarlos.
- Trazas de rendimiento: cuánto tarda cada método y cada acceso a la base de datos, sin abrir `SAT`.
- Cobertura de los tests: el margen enseña en verde y rojo qué líneas se han probado.
- Generar el esqueleto de los tests de una clase o de una vista CDS, con dobles de las tablas que usan.
- Puntos de registro: guardan un valor cada vez que se pasa por una línea, sin parar el programa ni cambiarlo.
- Depurar lo que ejecuta otro usuario, como una petición de OData o un proceso de fondo.
- Pedir exenciones de ATC desde el propio hallazgo, con su motivo y quién la aprueba.
- Revisar en una sola página todos los cambios de una orden y anotar comentarios.
- Comparar un paquete o una orden entera con otro sistema: qué es distinto, qué falta y qué sobra.
- Repositorios de Git, con abapGit y gCTS: traer, ver qué ha cambiado, subir y cambiar de rama.
- Comprobar si un objeto o un paquete vale para ABAP Cloud, y con qué se sustituye lo que no vale.
- El probador de OData monta la consulta eligiendo campos, condiciones, asociaciones, orden y totales.
- También guía las acciones y funciones del servicio y el recorrido de un borrador: editar, preparar, activar y descartar. Avisa si alguien ha cambiado el registro desde que lo leíste.
- Enviar varias peticiones de OData en un solo lote, con la opción de que se hagan todas o ninguna.
- Guardar peticiones de OData en colecciones, con variables para cada sistema y comprobaciones de la respuesta, y ejecutarlas todas de una vez.
- Si una petición de OData falla, buscar en SAP el volcado o el registro que ha dejado, y abrirlo en su línea.
- Comparar el modelo de un servicio OData con el de antes o con el de otro sistema, y ver qué cambios rompen a quien ya lo usa.
- Ver qué servicios de SAP Gateway están sin registrar, sin activar o sin alias, e ir a SAP a registrarlos.
- El visor de tablas escribe y enseña los valores como `SE16N`: sin ceros delante, con las unidades y los idiomas de siempre.
- Pasar de una fila de una vista CDS a sus datos relacionados.
- Usar en el visor la misma ayuda de búsqueda que en SAP, también si tiene un programa propio.
- Ver de qué tabla sale cada campo de una vista CDS, todo lo que lee y el SQL que tiene en la base de datos.
- En las anotaciones CDS se proponen también los campos, asociaciones y vistas, y se avisa al momento de las que están mal escritas.
- Probar un objeto de negocio RAP con EML desde un formulario: leer, crear, modificar, borrar y ejecutar sus acciones, sin guardar nada si no se pide.
- Generar los tests de un comportamiento RAP, con dobles de sus tablas.
- Ver qué autorizaciones comprueba un objeto de negocio, qué roles las dan y qué falta para publicarlo en ABAP Cloud.
- Cambiar los atajos de teclado, con aviso si ya los usa otra orden.
- Importar los sistemas que ya tienes en SAP Logon o en Eclipse, y buscar su dirección.
- Extensiones del equipo: una carpeta compartida con órdenes propias y plantillas para crear objetos.
- Documentación técnica de un paquete: objetos, campos, métodos, servicios y tablas que usa, para leerla o guardarla en un fichero.
- Tareas de Jira en las órdenes de transporte: ver su estado, anotar la orden en la tarea y crear una orden desde una tarea.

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
