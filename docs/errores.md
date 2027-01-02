# Análisis de errores

[← Índice](../README.md)

La vista *Análisis de errores*, en la barra de la izquierda o con `Ctrl+Mayús+X`, junta lo que sirve para saber qué ha fallado:

- Lo que hace el IDE: los registros, los volcados y [ejecutar una función o un método](depurador.md#ejecutar-funciones-y-métodos).
- Los [procesos de fondo, los IDoc y las llamadas RFC](integraciones.md).
- Las [trazas de rendimiento](#trazas-de-rendimiento) y los [puntos de registro](depurador.md#puntos-de-registro).
- Las transacciones de SAP, agrupadas: errores y registros (`ST22`, `SLG1`, `SM21`, `SU53`), SAP Gateway y servicios web, procesos parados o pendientes (`SM13`, `SM12`, `SM37`, colas RFC…) y trazas. Se abren en una pestaña, en el sistema del editor o en el que elijas.

## Registros

![Los registros de un sistema: volcados, SAP Gateway, log de aplicación y mensajes, con la vista de análisis de errores a la izquierda](img/registros.png)

«Registros», en esa vista, en la paleta o con `Ctrl+Alt+R`, enseña en una sola lista, por fecha:

| Origen | Qué es |
|---|---|
| Volcados | Los de `ST22` |
| SAP Gateway | Los errores de OData, como en `/IWFND/ERROR_LOG` |
| Log de aplicación | Los registros de `SLG1` |
| Mensajes del sistema | Los avisos de `SM02` que están en vigor |

Salen los tuyos de las últimas 24 horas. Se puede poner otro usuario o un asterisco para todos, elegir la última hora o 7 días, ver solo los errores y quitar orígenes. Los mensajes del sistema son para todos y salen siempre. Si uno de los orígenes no se puede leer, lo dice y los demás se ven igual.

![Un error de SAP Gateway con su servicio, su contexto y la pila de llamadas](img/registro-gateway.png)

Un error de Gateway enseña el servicio, el contexto y la pila, con enlaces al código cuando SAP los da. En algunos sistemas SAP falla al dar el detalle: entonces se ve el resumen y el motivo. De un registro de `SLG1` se ve la cabecera; «Leer los mensajes» trae los textos.

- Leer los mensajes de `SLG1` crea una clase temporal en `$TMP`, la ejecuta y la borra, así que pregunta antes y no funciona en los sistemas productivos. Allí, «Abrir SLG1».
- La lista trae como mucho 50 entradas de cada origen y 200 de `SLG1`. Un `+` junto al número avisa de que hay más.
- La hora de los registros de `SLG1` es la del servidor. Las demás son las de tu equipo.
- `SLG1` se lee de una tabla: hace falta permiso para ver datos, y en SAP BTP no se puede.

## Volcados

![Lista de volcados, con su fecha, usuario, error y programa](img/volcados.png)

«Volcados (ST22)», en la paleta, en las vistas *Análisis de errores* y *Ejecución y depuración* o con `Ctrl+Alt+D`, enseña los errores que han detenido un programa. Salen los tuyos de las últimas 24 horas; se puede poner otro usuario, un asterisco para ver los de todos, o elegir la última hora o todo lo que guarda SAP. Se cargan de 50 en 50, y el filtro busca entre los ya cargados.

![Un volcado: descripción, análisis, código con la línea que falló y pila de llamadas](img/volcado.png)

Al abrir uno se ve qué ha pasado, el código con la línea que falló y la pila de llamadas. «Ir a la línea del error» abre el programa en esa línea, y cada nivel de la pila abre la suya. El nombre del programa y el de la excepción también se abren.

**Puntos de ruptura.** Se ponen y se quitan sin abrir el código: el de la línea del error, con el botón de arriba; los demás, pulsando el número de línea del código o el círculo de cada nivel de la pila. Son los mismos que se ven en el editor. Al poner el primero se enciende el depurador, y basta con repetir lo que falló para que se pare ahí. En un sistema productivo avisa antes. Con doble clic en una línea se abre en el editor.

Debajo está el volcado completo por capítulos: variables, campos del sistema, entorno… Consultarlos no cambia nada en SAP, así que también vale en sistemas productivos.

- Se abre el código activo de ahora: si ha cambiado desde el error, la línea puede no ser la misma.
- Los textos salen en el idioma en el que los da SAP.
- Los sistemas antiguos, como 7.50, solo dan el resumen; el resto está en la transacción `ST22`.
- Algunas partes, como ciertos includes, llegan sin una dirección exacta: se abre el objeto por su nombre, y no se puede poner el punto de ruptura desde el volcado.

## Trazas de rendimiento

![Una traza con las llamadas ordenadas por el tiempo que gasta cada una](img/traza.png)

«Trazas de rendimiento», en la vista *Análisis de errores*, en la paleta o con `Ctrl+Alt+P`, hace lo mismo que `SAT` sin salir del IDE:

1. «Medir…» deja preparada una medición: qué clase de proceso, qué se ejecuta en él, de qué usuario y cuántas ejecuciones.
2. Ejecuta lo que quieras medir, en el IDE, en el navegador o en SAP GUI.
3. Pulsa «Actualizar»: la traza aparece en la lista.

Al abrirla se ve cuánto ha tardado en total, en ABAP y en base de datos, las llamadas con su tiempo propio y con lo que llaman, y los accesos a cada tabla. Las cabeceras ordenan y cada fila abre su línea.

En «Solo esto» se escribe la transacción, el programa, la función o la dirección web, y `*` vale por cualquier texto: `/sap/bc/adt/oo/classrun/*` mide las clases que ejecutes con `F9`, y `/sap/opu/odata/*`, los servicios OData. Hace falta si mides tus propias peticiones web, porque AbapIDE también las hace y gastaría la medición en una suya.

Una medición sin usar caduca en 24 horas y se puede cancelar. En los sistemas productivos se consultan las trazas, pero no se preparan ni se borran.
