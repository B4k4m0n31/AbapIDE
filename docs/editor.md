# Editor y navegación

[← Índice](../README.md)

El explorador muestra los paquetes y sus objetos; los objetos se abren en pestañas, como en VSCode. El código se comprueba y se completa contra SAP mientras escribes. Se pueden crear clases, interfaces, programas, includes, grupos y módulos de función, tablas, dominios, elementos de datos, tipos de tabla, objetos de bloqueo, ayudas de búsqueda, clases de mensajes, vistas CDS, controles de acceso CDS, extensiones de metadatos, comportamientos RAP y definiciones de servicio.

## Órdenes y atajos

| | Atajo |
|---|---|
| Abrir objeto por nombre, con comodines | `Ctrl+Mayús+A` / `Ctrl+P` |
| Ir a la definición; desde la definición, a la implementación | `F3` / `F12` / `Ctrl+clic` |
| Ir a la implementación | `Ctrl+F12` |
| Volver y avanzar por el historial | `Alt+←` / `Alt+→` |
| Dónde se usa | `Ctrl+Mayús+G` / `Mayús+F12` |
| Jerarquía de tipos | `F4` |
| Esquema del objeto | `Ctrl+O` |
| Buscar texto en el código de un paquete | `Ctrl+Alt+F` |
| Localizar en el explorador | `Mayús+Alt+L` |
| Guardar | `Ctrl+S` |
| Comprobar sintaxis (también al escribir) | `Ctrl+F2` |
| Activar / activar todo lo inactivo | `Ctrl+F3` / `Ctrl+Mayús+F3` |
| Pretty Printer | `Mayús+F1` |
| Tests unitarios | `Ctrl+Mayús+F10` |
| Análisis de errores | `Ctrl+Mayús+X` |
| Registros / volcados (`ST22`) / trazas de rendimiento | `Ctrl+Alt+R` / `Ctrl+Alt+D` / `Ctrl+Alt+P` |
| Ejecutar tests con cobertura | `Ctrl+Mayús+F11` |
| Ejecutar clase, método, módulo de función o programa | `F9` / `F8` |
| Ejecutar una transacción | `Ctrl+Alt+T` |
| Poner o quitar un punto de ruptura (o clic en el margen) | `Ctrl+Mayús+B` |
| Depurar: entrar, pasar por encima, salir, continuar | `F5` / `F6` / `F7` / `F8` |
| Depurar: ejecutar hasta el cursor / terminar | `Mayús+F8` / `Mayús+F5` |
| Vistas de depuración, RAP y OData, Fiori | `Ctrl+Mayús+D` / `R` / `I` |
| Órdenes de transporte | `Ctrl+Mayús+Y` |
| Herramientas de desarrollador de una aplicación o página de SAP | `F12` |
| Ver los datos de la tabla o vista CDS abierta | `F9` |
| Vista de tablas y consola SQL | `Ctrl+Mayús+T` |
| Consola SQL (`F9` ejecuta) | `Ctrl+Mayús+Q` |
| Comprobar con ATC | `Ctrl+Mayús+F2` |
| Corrección rápida | `Ctrl+1` / `Ctrl+.` |
| Historial de versiones y comparación | `Ctrl+Mayús+H` |
| Renombrar en todo el sistema | `Mayús+Alt+R` |
| Extraer método | `Mayús+Alt+M` |
| Insertar snippet | `Ctrl+Mayús+J` |
| Elementos de texto | `Ctrl+Alt+L` |
| Dividir el editor o volver a uno solo | `Ctrl+Alt+V` |
| Abrir al lado sus tests o su comportamiento | `Ctrl+Alt+B` |
| Ayuda ABAP | `F1` |
| Nuevo objeto | `Ctrl+N` |
| Paleta con todas las órdenes | `Ctrl+Mayús+P` |

## Dos editores a la vez

![Una vista CDS y su comportamiento, uno al lado del otro](img/dos-editores.png)

- `Ctrl+Alt+B` abre al lado lo que va junto: los tests de una clase, o el comportamiento de una vista CDS y al revés.
- `Ctrl+Alt+V` divide el editor con el mismo fichero en los dos lados. Otra vez, vuelve a uno.
- «Abrir al lado», con el botón derecho en una pestaña, pone ese objeto en el segundo editor.

Las órdenes, los botones y lo que abras van al editor en el que estás, que se distingue por su línea azul. La barra del medio cambia el ancho. Los formularios y las páginas ocupan todo el espacio y no se ponen al lado. Al cerrar el programa no se recuerda la división.

## Consultar código sin conexión

![Código de un paquete guardado en el equipo, con una búsqueda](img/sin-conexion.png)

Con el botón derecho en un paquete, «Guardar para consultar sin conexión…» descarga su código y el de sus subpaquetes. Después, sin conectar, «Código guardado en este equipo» (botón derecho en el sistema) deja leerlo y buscar en él por nombre o por texto.

- Es una copia de solo lectura, y dice de qué día es. «Descargar otra vez» la pone al día; si se para a medias, se queda la anterior.
- Solo se guarda lo que tú descargues, cifrado para tu usuario de Windows. Se borra con su botón o al quitar el sistema.
- No incluye lo que no tiene código, como dominios o clases de mensajes, y no se puede ir a la definición ni comprobar.

## Buscar en el código de un paquete

![Resultados de una búsqueda: los objetos y, en cada uno, las líneas con el texto marcado](img/buscar-texto.png)

Encuentra un texto —una tabla, un literal, una llamada— en todo el código de un paquete. Se abre con clic derecho en el paquete, con `Ctrl+Alt+F` o desde la vista de búsqueda. Si tienes algo seleccionado en el editor, ya viene escrito. Al pulsar un resultado se abre esa línea.

- **Dónde busca:** clases (con sus tests y tipos locales), interfaces, programas, includes, módulos de función, tablas y estructuras, vistas CDS, controles de acceso, extensiones de metadatos, comportamientos y definiciones de servicio.
- **Opciones:** entrar en los subpaquetes, contar los comentarios, distinguir mayúsculas y usar una expresión regular, que se aplica línea a línea.
- **Lo que tienes abierto** se busca tal como está en el editor, con los cambios sin guardar.
- **En `$TMP`** solo mira tus objetos.

El IDE lee los objetos uno a uno, porque la búsqueda propia de SAP no está en todos los sistemas. En un paquete con cientos de objetos, la primera búsqueda puede tardar varios minutos: los resultados salen según llegan, y se puede parar en cualquier momento. Las siguientes usan lo ya leído durante media hora y tardan un instante. Lo que guardas desde el IDE se vuelve a leer; si otra persona ha cambiado algo, pulsa «Volver a leer». Ese código solo está en memoria: no se guarda en el equipo. Los objetos que no se pueden leer se dicen al final.

### En todo el sistema

![Búsqueda en todo el sistema, con los objetos en los que sale el texto](img/buscar-sistema.png)

«Buscar en el código de todo el sistema…», en la vista de búsqueda o con `Ctrl+Alt+Mayús+F`. Escribe el texto y en qué objetos se busca, por el principio de su nombre: `Z* Y*` por defecto, `ZCL_VENTAS*` para acotar, o `SAPMV45A*` para uno de SAP. En las funciones cuenta el nombre de su grupo.

- SAP mira primero qué objetos tienen el texto, con una clase temporal en `$TMP` que se borra al acabar, y el IDE lee solo esos. Va por trozos de menos de un minuto, y se puede parar entre uno y otro.
- **Dónde busca:** programas, includes, clases, interfaces, funciones, comportamientos, vistas CDS y sus controles de acceso.
- La expresión regular la entiende SAP, que en los sistemas antiguos admite menos que el IDE.
- No funciona en un sistema productivo, porque crea una clase, ni en ABAP Cloud, que no deja leer código desde una clase. Allí se busca por paquetes.

## Dar formato al código

![Elegir el estilo del código y si se aplica al guardar](img/formato.png)

`Mayús+F1` da formato al código abierto. «Formato del código: estilo y al guardar…», en la paleta o en los ajustes, elige cómo:

- **Mayúsculas y minúsculas** y **sangrado**. SAP lo guarda con tu usuario, así que también cambia en Eclipse.
- **Dar formato al guardar**, en este equipo y por sistema. Se aplica antes de escribir en SAP y se deshace con `Ctrl+Z`. Si SAP no puede dar formato, se guarda como está y se avisa.

Es para ABAP: SAP no da formato a las vistas CDS.

## Cómo se guarda

Al guardar, el objeto se bloquea, se compara con lo que cargaste, se escribe y se desbloquea. Si otra persona lo cambió, pregunta antes de sobrescribir. Si el paquete se transporta, pide la orden. A diferencia de Eclipse, **no** mantiene el bloqueo mientras editas.

## Si el programa se cierra de golpe

Mientras escribes, lo que no has guardado se copia en tu equipo cada segundo. Si se va la luz, se apaga Windows o el programa falla, la próxima vez vuelve a su pestaña, **sin guardar**, y un aviso dice de qué objetos se trata:

- Revísalo y guárdalo. `Ctrl+Z` vuelve a lo que hay en SAP.
- Si otra persona cambió el objeto mientras tanto, te avisa, y al guardar eliges con qué versión te quedas.
- Los cambios de un sistema vuelven al conectar con él. Si recuerdas su contraseña, se conecta solo.
- Si el objeto ya no existe, puedes guardar tu texto en un fichero.

Vale para el código, las consultas de la consola SQL, los formularios, los textos, las traducciones y los ficheros de proyectos Fiori. Si sales y eliges «Salir sin guardar», no se conserva nada.

## Renombrar y extraer método

![Vista previa de un cambio de nombre: los objetos afectados y, en el primero, la línea antes y después](img/renombrar.png)

**Renombrar** (`Mayús+Alt+R`, o clic derecho en el código) cambia el nombre que hay bajo el cursor —una variable, un método, un atributo, un parámetro…— en todos los sitios donde se usa, también en otros objetos.

**Extraer método** (`Mayús+Alt+M`) lleva las instrucciones seleccionadas a un método nuevo de la misma clase y deja en su lugar la llamada. SAP propone los parámetros; tú eliges el nombre, quién lo puede usar y si es estático.

En los dos casos los cambios los calcula SAP, y funciona así:

1. SAP trabaja con el código guardado: si tienes cambios sin guardar, se pregunta antes.
2. Se abre una página con todos los objetos afectados y sus diferencias. Hasta aquí no se ha cambiado nada, y «Descartar» lo deja como estaba.
3. «Aplicar los cambios» pide la orden de transporte si hace falta y los guarda en SAP. Si alguien ha cambiado uno de esos objetos desde la vista previa, no se guarda ninguno.
4. Los objetos quedan guardados sin activar. El botón de esa página los activa todos juntos.

**No se deshace con `Ctrl+Z`**, porque ya está guardado en SAP: para volver atrás, renómbralo otra vez. En los sistemas productivos no se puede aplicar.

## Anotaciones CDS

![Valores posibles de una anotación mientras se escribe](img/anotaciones.png)

Al escribir `@` en una vista CDS, una extensión de metadatos, un control de acceso o una definición de servicio, se proponen las anotaciones, sus partes y los valores que admite cada una. También dentro de llaves y corchetes, como en `@UI.lineItem: [{ … }]`. Las que no corresponden a ese sitio (la cabecera o un campo) salen al final. Con el ratón encima se ve el tipo, los valores, el valor por defecto y, en las más usadas, para qué sirve.

La lista es la que publica cada sistema SAP, así que coincide con su versión. Si el sistema no la ofrece, o si no estás conectado, se usa una lista propia con las más habituales.

Si el valor es un campo, una asociación o una vista, también se propone dentro de las comillas. En una extensión de metadatos, los campos son los de la vista que amplía.

![Aviso de una anotación mal escrita](img/anotaciones-aviso.png)

Mientras escribes, se avisa de las anotaciones que no existen en el sistema, de los valores que no admiten y de los campos que la vista no tiene. No hace falta guardar ni preguntar a SAP. Si el sistema no publica su lista de anotaciones, no se avisa de los nombres, porque la lista propia no está completa.

## Historial de versiones

![Dos versiones de una clase comparadas, con las líneas añadidas en verde](img/historial.png)

Muestra quién cambió cada fuente, cuándo y con qué orden. Compara una versión con lo que hay en el editor, con otra versión o con el mismo objeto en otro sistema conectado, y permite recuperarla (queda sin guardar). SAP guarda las versiones al liberar órdenes y en algún otro caso, no en cada guardado.

## Snippets

Hay snippets por defecto para ABAP, CDS, comportamiento RAP y XML. Se usan escribiendo su abreviatura y `Tab`. «Snippets: ver, crear e importar» permite crear los tuyos, copiar uno por defecto para cambiarlo y compartirlos en un fichero con el formato de VSCode. Además de las variables de VSCode, entienden `$SAP_OBJECT`, `$SAP_USER` y `$SAP_SYSTEM`.
