# Novedades

## 0.2.0

**Novedades**

- El explorador enseña todos los paquetes del sistema, y aparte los propios (Z, Y), sin tener que añadirlos antes a favoritos.
- Crear una orden de transporte desde la vista de órdenes, sin tener que guardar antes un objeto. También de copias, que se llenan con los objetos de otra orden.
- Herramientas de desarrollador al ejecutar una aplicación Fiori o en su vista previa: consola, llamadas de red, cookies y código, como en Chrome. Con el botón o con `F12`.
- Buscar un texto en el código de todo el sistema, y no solo en un paquete. Al repetir una búsqueda se usa el código ya leído, en vez de pedirlo otra vez a SAP.
- Copiar un objeto con otro nombre, que se cambia en todo su código.
- Elegir el estilo con el que se da formato al código, y aplicarlo al guardar.
- Reglas de abaplint propias para los paquetes de cada proyecto, y reglas para vistas CDS.
- Modernizar el código antiguo: declaraciones en línea, `NEW`, `VALUE`, expresiones de tabla y plantillas de texto. Se ve cada cambio antes de aplicarlo.
- Ampliaciones de un programa estándar: BAdI, funciones de ampliación, user-exits, puntos explícitos e implícitos, con quién los usa ya.
- Pantallas, menús, Smart Forms y otros objetos clásicos salen en el explorador y se abren en SAP.
- Exportar un servicio OData a Postman o Insomnia, con todas sus operaciones y tus peticiones guardadas, y sin credenciales. También como descripción OpenAPI, para documentarlo o generar código.
- Usar un valor de una respuesta OData en la siguiente petición, como el número de lo que se acaba de crear.
- Cambiar el nombre de un objeto entero, también en todos los que lo usan. Se ve cada cambio antes de aplicarlo, y sus traducciones van con él.
- Las traducciones que se guardan desde «Textos por idioma» quedan en la orden de transporte, también las descripciones.
- Traducir los elementos de texto de programas, clases y grupos de funciones sin abrir SAP, en la misma pantalla que los demás textos.
- Poner a cada sistema el nombre que quieras, sin tocar su conexión ni desconectarlo.
- Borrar varios objetos de un paquete, o llevarlos a otro, de una sola vez.
- Añadir objetos a una orden de transporte sin tener que cambiarlos, y mover varios a la vez.
- Insertar en un test filas reales de una tabla o una vista CDS como datos de prueba.
- Crear el mosaico de una aplicación Fiori en el launchpad sin abrir su diseñador.
- Procesos de fondo: programar un programa a una hora, con un evento o cuando acabe otro proceso, y ver el estado, el registro y la salida de cada uno.
- IDoc con error y llamadas RFC paradas en una sola lista, con el motivo, el contenido y el código que los trata. Se pueden volver a procesar desde ahí, uno o varios a la vez.
- Workflow: flujos con error y pasos por tratar, buscar los de un pedido o de cualquier otro objeto, y ver sus pasos y sus datos.
- Autorizaciones: qué comprueba un programa y dónde, qué le ha fallado a un usuario y qué roles se lo darían.
- Formularios Adobe: descargar y subir el diseño, y hacer un PDF de prueba con los datos que escribas.

**Correcciones**

- Si el antivirus tenía ocupada la copia de lo que no habías guardado justo al abrir el programa, se perdía sin avisar. Ahora espera un poco y, si sigue ocupada, lo avisa y la conserva.
- Guardar un fichero de un proyecto Fiori mientras otro programa lo tenía ocupado podía borrar los cambios que hubiera hecho otra persona. Ahora no se guarda hasta poder comprobarlo.
- Abrir el programa varias veces seguidas justo después de instalar una versión podía dejar en el disco una copia de más hasta el siguiente arranque. Ahora se borra enseguida.
- Un sistema importado de SAP Logon con datos manipulados ya no puede colar otra transacción al abrir SAP GUI.
- Instalar dependencias, poner en marcha un proyecto CAP, empaquetar y desplegar en SAP BTP se confirman ahora en un diálogo de Windows.
- Seguridad: la vista previa de un proyecto podía enviar datos de SAP a cualquier servidor en una dirección. Ahora solo conecta con SAPUI5, y para lo demás te pregunta.
- Seguridad: al instalar dependencias, compilar o desplegar, se podía ejecutar un programa que viniera dentro del propio proyecto. Ahora solo se usan los instalados en el equipo.
- Seguridad: si el certificado de un servidor no se puede verificar, ves su huella antes de conectar y solo se acepta ese. A los sistemas que ya tenías así se les pregunta una vez.
- Seguridad: en un sistema de solo lectura, un lote de peticiones OData escrito de forma rara podía pasar por lectura. Ahora se rechaza lo que no se entienda del todo.
- Seguridad: al conectar por `http` con inicio de sesión único o con la contraseña guardada, se avisa de que viaja sin cifrar.
- Seguridad: dejar de tratar un sistema como productivo, activar Claude Code y elegir su programa se confirman en diálogos de Windows. La ruta de Claude Code ya no se escribe: se elige.
- Seguridad: en la vista previa de un proyecto, una redirección de SAP podía llevar datos a otro servidor sin preguntarte. Ahora se pregunta igual que con cualquier otra dirección.
- Seguridad: con la contraseña mal escrita, conectar podía contar como varios intentos en SAP y bloquear tu usuario. Ahora es uno solo.
- Seguridad: al cambiar la dirección o el mandante de un sistema se conservaba su tipo, y uno productivo podía quedar como desarrollo. Ahora hay que volver a saberlo.
- Seguridad: el programa instalado comprueba que nadie ha cambiado su código y no admite opciones de depuración.
- Los sistemas importados de SAP Logon o Eclipse salían vacíos en el explorador al conectar. Ahora enseñan tus objetos locales, también los que ya habías importado, y desde ahí puedes añadir tus paquetes.
- Al importar sistemas de SAP Logon, si había muchos, no se podía bajar por la lista. Pasaba también en otras listas largas, como la compatibilidad con ABAP Cloud, la comparación de paquetes o los ATC pendientes.
- Al conectar se piden menos cosas a SAP: las listas de RAP y Fiori esperan a que abras su vista, y al activar solo se vuelven a mirar los objetos inactivos del sistema en el que has cambiado algo.
- Las tareas que leen muchos objetos, como buscar textos en el código de un grupo de funciones o las proyecciones de un objeto RAP, ya no lanzan decenas de peticiones a la vez, que podían dejar a otros usuarios sin procesos en SAP.
- Desplegar aplicaciones Fiori con ficheros de miles de líneas tarda menos en prepararlas.
- Los ficheros de una aplicación BSP se abren mucho antes: ya no se descarga la aplicación entera para ver uno.
- Los datos de una vista CDS salen antes: se leen una sola vez, sin esperar a conocer el formato de cada campo.
- Si la tarjeta gráfica o su controlador fallan, AbapIDE avisa y la próxima vez funciona sin ella. También se puede elegir en los ajustes.
- Las tablas con cientos de columnas se dibujan por partes, y cargan menos la ventana.
- Los programas, las clases, las vistas CDS y otros objetos con código se abren antes: el código se pide a SAP a la vez que los datos del objeto, y no después.
- AbapIDE se ve antes al abrirlo: primero aparece «Abriendo AbapIDE…», luego la ventana con el explorador, y el editor de código se prepara después. Lo que se pida mientras tanto se abre en cuanto está listo.
- En algunos equipos, el programa de seguridad dejaba la ventana parada varios segundos al abrir objetos. Hay un ajuste nuevo para evitarlo: «Evitar parones por el programa de seguridad», en Ajustes → General.
- Un sistema sin la casilla de Claude Code queda bloqueado en más casos: también si el mismo SAP está dado de alta otra vez con la casilla marcada. La casilla se quita sola al cambiar de servidor o de mandante, y quitarla ya no puede fallar por la lista de paquetes. Al quitarla mientras Claude lee, el IDE ya no termina la lectura que estaba a medias: antes aún podía pedir algo más a SAP, aunque a Claude no le llegaba.
- Al conectar con un sistema que ha pasado a ser productivo, el IDE podía dejar hacer cambios hasta que SAP contestaba de qué tipo es. Ahora los cambios esperan a la respuesta.
- En el visor de tablas, los importes en monedas sin dos decimales, como el yen, salían divididos entre cien. Ahora salen como en SAP.
- Las consultas de la consola SQL se perdían al cerrar el programa. Ahora vuelven al abrirlo, también tras un cierre de golpe.
- «Dónde se usa» fallaba por tiempo con los objetos que se usan en muchos sitios. Ahora espera hasta diez minutos, dice cuánto lleva y se puede parar.
- Un sistema del que no se sabe si es productivo, como los de SAP BTP, se podía modificar. Ahora solo se puede consultar hasta que elijas su tipo.
- Si un mandante pasaba a productivo con la sesión abierta, el IDE no se enteraba hasta volver a conectar. Ahora lo vuelve a preguntar, avisa y deja de admitir cambios.
- Al listar las órdenes de transporte en los sistemas recientes, el IDE cambiaba un momento tu filtro guardado en SAP, el mismo que usa Eclipse, también en los productivos. Ahora solo lee.
- Al buscar funciones por su tipo, o al elegir una para ejecutarla, no salía ninguna.
- Guardar una traducción desde el IDE no funcionaba con los objetos locales ni con los que ya estaban en una orden: decía que el sistema no tiene con qué traducir. Ahora se guarda, y si no puede quedar en la orden, lo avisa.
- Al quitar o mover una traducción de una orden que tenía el mismo objeto en varios idiomas, el IDE decía que seguía allí aunque se hubiera hecho bien.
- Los grupos del explorador salen con su nombre («Clases», «Elementos de datos»…) en lugar del código de SAP (`CLAS/OC`, `DTEL/DE`…).
- Las consultas largas fallaban en sistemas reales con errores como «ORDE is invalid here»: SAP corta cada línea a los 255 caracteres. Afectaba a la consola SQL, a los procesos de fondo, los workflows, las autorizaciones y el log de aplicación.
- Al filtrar los datos de una tabla, algunos sistemas decían que no la encontraban.
- En sistemas recientes, «Buscar usos» no encontraba nada. Fallaba también lo que se apoya en ello, como saber quién usa un objeto antes de borrarlo.
- En sistemas recientes, extraer un método daba siempre un error.
- Los puntos de registro no se podían crear y, una vez creados, salían sin valores.
- La ayuda de búsqueda de SAP acababa en un volcado en lugar de enseñar los valores.
- Las trazas de rendimiento medían una petición del propio AbapIDE en vez de lo que querías medir. Ahora se dice qué se mide.
- Los tests que se generan para un comportamiento RAP no se podían activar.
- Al ampliar un servicio, el código llevaba una anotación y unos nombres que SAP rechaza.
- La página «Launchpad» de una aplicación seguía pidiendo que la desplegaras después de haberlo hecho.
- La dirección de un servicio OData sin publicar salía vacía si su nombre lleva espacio de nombres.
- Al guardar el texto largo de un mensaje, dos palabras podían quedar pegadas en SAP si una acababa justo al final del renglón.
- Si te cambiaban la contraseña con la sesión abierta, AbapIDE seguía probando con la antigua y SAP podía bloquear tu usuario. Ahora para al primer rechazo, la olvida y te pide que vuelvas a conectar.
- «Actualizar» en un texto largo o en una ayuda de búsqueda borraba lo que no habías guardado. Ahora pregunta antes, y lo que escribes mientras se guarda se queda.
- «Deshacer» en el diseño de una vista XML borraba lo que hubieras cambiado después en su código.
- Al desconectar de un sistema y cancelar el aviso de cambios sin guardar, se desconectaba igual.
- Si una parte de un objeto tardaba en abrirse, aparecía encima de lo que estuvieras viendo, aunque ya la hubieras cerrado o estuvieras en el otro editor.
- Al cerrar el programa ya no pregunta por cambios sin guardar cuando todo está guardado.
- Si otro programa tiene ocupada tu lista de sistemas o de proyectos Fiori al abrir AbapIDE, ahora te avisa y puedes volver a intentarlo. Antes aparecía vacía, como si se hubiera borrado, o el programa no abría.
- Activar, publicar un servicio, cambiar un nombre o mover un objeto daban error si SAP tardaba más de un minuto. Ahora se espera hasta diez.
- Si el editor de código no se podía cargar al arrancar, las órdenes dejaban de responder hasta reiniciar. Ahora se avisa y se vuelve a intentar.
- El generador RAP usaba la misma tabla de borrador para dos entidades de nombre parecido, y se saltaba los campos con `//` o `;` en su etiqueta.
- La clase que recibe eventos RAP no se podía activar si dos entidades tenían un evento con el mismo nombre.
- Al copiar o renombrar una vista CDS antigua no siempre se pedía otro nombre para su vista de base de datos.
- En proyectos CAP, al añadir una entidad podían faltar o repetirse tipos importados, y al ofrecerla en un servicio con `@restrict` se escribía donde no era.
- En aplicaciones Fiori con OData V2, los botones propios fallaban al pulsarlos en algunos controladores, y a veces no se podían añadir ni quitar páginas.
- «Modernizar» podía borrar instrucciones que estuvieran entre dos cambios, o cambiar lo que hacía el programa. Ahora esos casos no se proponen.
- Los tests generados podían escribir en la tabla de verdad cuando el código la cambiaba con `UPDATE … FROM` o `DELETE … FROM TABLE`. Ahora usan la de prueba.
- Con objetos abiertos ya no se puede cambiar la dirección de su sistema: al guardarlos se habrían escrito en el nuevo.
- Lo que se escribía mientras se guardaba al cerrar una pestaña, o en otra casilla de los textos y del diseño de una aplicación Fiori, se perdía.
- Un fichero de reglas de abaplint dañado se sobrescribía al cambiar una regla. Ahora se avisa y no se toca.
- Si se cerraba la página mientras se creaban los objetos de un generador, se quedaban a medias. Ahora se terminan y se avisa.
- El código que se genera (tests, datos de prueba, instrucciones EML y modernizado) podía tener líneas de más de 255 caracteres, que SAP no admite.
- Los generadores rechazaban vistas CDS escritas sin `define` y estructuras que incluyen dos veces la misma con distinto sufijo.
- En aplicaciones Fiori, añadir una anotación, un botón o un texto podía perder la primera anotación o cambios sin guardar del mismo fichero. Un valor como `007` se guardaba como `7`.
- Las vistas XML guardadas con los finales de línea de Windows no dejaban deshacer en el diseño.
- En proyectos CAP, añadir una entidad hija dejaba el modelo roto si faltaba el último punto y coma.
- Al comparar con otro sistema, un fallo de lectura parecía una diferencia. Ahora se dice que no se ha podido leer.
- Si se paraba un programa en dos sistemas a la vez, el primero se quedaba parado sin botones para seguir.
- «Cancelar» cerraba una ventana que ya se estaba enviando, como si no se hubiera hecho. Ahora espera a que termine.
- Los errores de una activación fallida se quedaban en «Problemas» aunque el objeto se activara después por otro lado.
- Si no se puede borrar una clase temporal, ahora se dice su nombre también cuando la tarea falla.
- Al diseñar una vista XML, una comilla simple en el valor de una propiedad podía estropear el fichero.
- Un apóstrofo dentro de una plantilla de texto escondía el código siguiente al preparar los tests de una clase.
- Los puntos de ruptura saltaban a otra línea cuando el IDE escribía en el código: al recuperar una versión, dar formato, modernizar o usar un asistente. Ahora siguen en la suya.
- Si se pedía conectar dos veces seguidas con el mismo sistema, una de las sesiones se quedaba abierta en SAP. Y al desconectar mientras se conectaba, acababa conectado.
- Al cambiar dos ajustes a la vez, uno se podía perder.
- Un corte mientras se guardaba la lista de proyectos Fiori podía dejarla vacía. Ahora queda la anterior, y si el fichero está dañado se guarda aparte.
- Si buscabas otra cosa antes de que acabara la búsqueda anterior, podían salir los resultados de la primera.
- Al crear los tests de una clase, el IDE podía decir que había fallado cuando ya estaban creados.
- Al abrir y cerrar muchas páginas de proyectos Fiori o de los ajustes, el programa iba acumulando trabajo de las ya cerradas.
- Si abrías algo mientras volvían las pestañas de la última vez, podía no llegar a abrirse o quedar tapado por otra. Ahora se queda a la vista lo que has pedido.
- Si te desconectabas, apagabas el depurador o cambiabas de usuario mientras se estaba encendiendo o cambiando los puntos de ruptura, podía quedarse encendido o con puntos puestos en SAP. Ahora se apaga del todo.
- Si al generar un objeto RAP cerrabas la página justo después de confirmar, podía no crearse nada y salir un aviso sin sentido. Ahora se crea todo.
- Si el depurador se paraba solo, por ejemplo porque otra herramienta ya depuraba a ese usuario, dejaba una sesión abierta en SAP. Ahora la cierra.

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
