# Calidad: tests, ATC, correcciones y abaplint

[← Índice](../README.md)

![Hallazgos de ATC en el panel inferior y marcados en el código](img/atc.png)

- **Tests unitarios** (`Ctrl+Mayús+F10`): ejecuta los de la clase o el programa abierto y muestra los resultados en su panel.
- **Cobertura** (`Ctrl+Mayús+F11`): ejecuta los mismos tests y dice qué parte del código han recorrido.
- **Generar tests**: escribe el esqueleto de los tests de una clase o de una vista CDS.
- **ATC** comprueba el objeto abierto, u otro objeto o un paquete desde su menú en el explorador, con la variante del sistema o la que elijas. Los hallazgos salen en su panel, en Problemas y marcados en el código, y desde ahí se puede pedir una exención.
- **ABAP Cloud**: dice qué usa tu código que allí no vale y con qué se sustituye.
- **Correcciones rápidas**: las que propone SAP para esa posición y las de los avisos de abaplint. Los cambios quedan sin guardar y se deshacen con `Ctrl+Z`.
- **abaplint** revisa clases, interfaces, programas, módulos de función y vistas CDS mientras escribes, sin enviar nada fuera: rendimiento (accesos a base de datos en bucles, `FOR ALL ENTRIES` sin comprobar la tabla…), seguridad, errores probables y estilo. Los errores de sintaxis los sigue decidiendo SAP. En «Reglas de abaplint» se eligen las reglas y se importa o exporta un `abaplint.json`. Valen para todo lo que no sea de un proyecto. Si el fichero guardado está dañado, se avisa y las reglas no se pueden cambiar hasta importar uno bueno, para no perder las que tenías. Sus mensajes están en inglés.

La **versión de ABAP** se detecta al conectar y se ve abajo a la derecha. Al pulsarla se puede elegir otra a mano. Si es más antigua que la del sistema, abaplint avisa también de la sintaxis que allí no existe, y los snippets que no valdrían dejan de ofrecerse.

### Reglas para un proyecto

![Reglas de abaplint de un proyecto, con sus paquetes](img/abaplint-proyecto.png)

En «Reglas de abaplint», «Nuevo proyecto…» crea unas reglas aparte para los paquetes que digas y sus subpaquetes, en un sistema o en todos. Empiezan como las que tengas a la vista. Si un objeto encaja en varios proyectos, manda el que nombra su paquete más cercano. Para compartirlas con el equipo, se exportan y se importan como un `abaplint.json`.

Las **vistas CDS** tienen su propio grupo de reglas: nombres de asociaciones, orden de los campos, comentarios antiguos, vistas del modelo anterior y otras. Lo que abaplint no entiende de una vista no se da como error. Si ya habías elegido tus reglas, las de CDS empiezan apagadas.

## Modernizar la sintaxis

![Cada cambio con el código de antes y el de después](img/modernizar.png)

«Modernizar la sintaxis antigua…», en la paleta, busca en el código abierto lo que hoy se escribe de otra forma: declaraciones en línea, `NEW`, filas con `VALUE`, `line_exists` y expresiones de tabla, plantillas de texto, llamadas a métodos, valores lógicos e instrucciones obsoletas. Se marcan los cambios que quieras y se aplican sin guardar; `Ctrl+Z` los deshace.

- Solo propone lo que existe en la versión de ABAP del sistema.
- Deja como está lo que podría cambiar el resultado: si después se mira `sy-subrc` o `sy-tabix`, si la fila se usa más adelante, si hay un comentario en medio o si cambiaría el tipo de la variable.
- Dos cambios sobre las mismas líneas se aplican en pasadas distintas.
- Vale para clases, interfaces, programas y módulos de función. Comprueba la sintaxis y pasa los tests antes de activar.

## Cobertura de los tests

![El margen en verde y rojo y, debajo, el porcentaje de cada método](img/cobertura.png)

El margen queda en verde donde ha pasado algún test y en rojo donde no. En el panel salen los porcentajes de instrucciones y ramas del objeto y de cada método; al pulsar uno se abre. «Quitar las marcas» limpia el editor. Los porcentajes son del código activo: tras cambiarlo hay que volver a medir.

## Generar tests

![La lista de métodos de una clase para generar sus tests, con los dobles de las tablas](img/generar-tests.png)

«Generar tests de la clase, de la vista CDS o del comportamiento…», en la paleta:

- De una **clase** se eligen los métodos públicos, también los de sus interfaces. Cada test prepara los datos, llama al método y compara el resultado. Las interfaces que pide el constructor se sustituyen por dobles, y las tablas que lee o escribe el código, por un entorno de pruebas de SQL. Se añaden a la parte de tests de la clase; si no la tiene, se crea.
- De una **vista CDS** se crea una clase nueva con dobles de las tablas y vistas de las que lee.
- De un **comportamiento RAP** se eligen sus validaciones, determinaciones y acciones que ya tienen código. Los tests van a la clase del comportamiento y llaman a cada método con dobles de sus tablas: de cada validación salen dos, uno con datos buenos y otro con datos que debe rechazar. Para que puedan llamar a los métodos, que son privados, la definición de la clase local se cambia también: declara amiga (`FRIENDS`) a la de tests.

![Tests de una validación en la clase del comportamiento](img/tests-comportamiento.png)

Todo queda sin guardar. Los datos de entrada y los valores esperados hay que rellenarlos: el IDE no sabe qué debería devolver tu código. Los entornos de pruebas de SQL y CDS existen a partir de ABAP 7.52 o 7.53.

### Datos de prueba

![Filas de una tabla escritas en ABAP dentro de un test](img/datos-prueba.png)

«Insertar datos de prueba de una tabla o vista CDS…», en la paleta, lee filas del sistema y las escribe en ABAP donde está el cursor. Pide la tabla, una condición como la de un `WHERE` y cuántas filas, hasta 50; después eliges los campos. Si el código ya tiene un entorno de pruebas de SQL o CDS, añade la línea que le pasa los datos.

**Son datos reales y quedan escritos en el código**: deja fuera los campos con datos personales o de clientes. Los campos vacíos, el mandante y los binarios no se escriben.

## Exenciones de ATC

![El formulario para pedir la exención de un hallazgo](img/exencion.png)

El escudo que hay junto a un hallazgo pide que no se tenga en cuenta. Eliges el motivo, lo explicas, dices quién la aprueba y si vale solo para ese hallazgo o para el mismo mensaje en todo el objeto o el paquete. El hallazgo sigue saliendo, marcado «Con exención», hasta que alguien la apruebe en SAP: aquí no se aprueban. Si la variante o el sistema no admiten exenciones, sale el motivo que da SAP.

## ATC pendientes del sistema

![Los hallazgos por corregir de la última comprobación, agrupados por objeto](img/atc-pendientes.png)

«ATC pendientes», en la vista *Análisis de errores* y en la paleta, enseña lo que las ejecuciones de ATC guardadas en SAP dicen que hay que corregir. Primero sale el resultado activo, si el sistema tiene uno; en la lista se elige otra ejecución de los últimos 90 días. Si no hay ninguna, «Comprobar un paquete…» hace una en ese momento.

Se agrupa por objeto, mensaje, paquete o responsable, y se filtra por prioridad o para ver solo lo tuyo. Para corregir:

- La **bombilla** abre el código en el hallazgo y enseña las correcciones que propone SAP.
- **«Aplicar correcciones de SAP»** hace todas las de un objeto en las que SAP propone una sola cosa. Quedan sin guardar, para revisarlas.
- El **libro** abre la explicación de SAP, y el **escudo** pide una exención.
- **«Pedir ayuda a Claude»** deja escrito el encargo en la consola de Claude Code, si el sistema la tiene activada. Lo envías tú, y Claude solo propone un plan que tienes que aprobar.
- **«Volver a comprobar»** repite ATC en ese objeto y quita lo que ya está bien. Mira el código activo: guarda y activa antes.

## Compatibilidad con ABAP Cloud

![Los usos de un paquete que no valen en ABAP Cloud, con su sustituta](img/abap-cloud.png)

«Comprobar para ABAP Cloud», en la paleta para el objeto abierto o en el menú de un paquete, enseña dos cosas: instrucciones que allí no existen (`WRITE`, `SUBMIT`, `PERFORM`…) y tablas, clases, funciones y tipos de SAP que no están liberados. Cuando se conoce, dice qué usar en su lugar. Cada línea abre el código en su sitio.

Lo que está liberado lo dice el sistema al que estás conectado. Los antiguos no lo saben: entonces solo se avisa de una lista corta con lo más usado. Es una ayuda para hacerse una idea, no sustituye a la variante de ATC `ABAP_CLOUD_READINESS` ni al compilador: no ve los nombres compuestos al ejecutar ni los elementos que se usan dentro de una vista CDS.
