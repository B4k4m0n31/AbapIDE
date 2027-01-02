# Datos y consola SQL

[← Índice](../README.md)

![Selección de una tabla, con opción, desde y hasta para cada campo](img/visor-seleccion.png)

La vista **Datos** del menú izquierdo busca tablas, vistas y CDS (con comodines, `Z*FLIGHT`), recuerda las recientes y abre la consola SQL. Todo es de solo lectura, con tu usuario y tus autorizaciones.

**Visor de tablas**, al estilo de `SE16N` y sin escribir SQL. Primero aparece la selección, con todos los campos:

- Opción, desde y hasta. `*` vale por cualquier texto. Con `+` se añaden más valores al mismo campo, y se puede pegar una columna copiada de Excel.
- Las casillas de la izquierda eligen qué campos se muestran.
- `F8`, `F9` o `Intro` ejecutan; «Número de entradas» solo cuenta.
- En el resultado se ordena, se busca y se exporta a CSV. Con doble clic se ve la fila entera.

El orden y la búsqueda actúan sobre las filas cargadas (100 por defecto).

En una vista CDS con muchas capas, los datos salen primero como están guardados y pasan a su formato en cuanto se sabe cuál es. Si pones condiciones, antes de leer se espera a saberlo, cinco segundos como mucho. Lo leído al abrir se aprovecha si ejecutas sin condiciones durante el primer minuto; vuelve a ejecutar para leerlo de nuevo.

Los valores se escriben y se enseñan como en `SE16N`: el cliente `0000004711` es `4711`. Valen los números con ceros delante, los materiales, los idiomas, las unidades de medida, las fechas invertidas y los campos que solo guardan mayúsculas. En los demás campos con conversión, el IDE lo avisa y hay que poner el valor interno. Con «Formato interno» se ve todo como está guardado.

**Datos relacionados**: en una vista CDS, haz doble clic en una fila para ver sus asociaciones y abrir los datos del otro lado, ya filtrados. También las heredadas de la vista de debajo. Si lleva un triángulo amarillo, tiene condiciones que el IDE no aplica y puede traer filas de más.

![Una reserva y el acceso a sus extras](img/visor-asociaciones.png)

![Resultado con 135 filas ordenadas por precio](img/visor-resultado.png)

**Importes**: SAP los guarda como si todas las monedas tuvieran dos decimales, así que 1000 yenes están guardados como `10.00`. El visor los enseña con los decimales de su moneda, si la moneda está en la misma tabla o vista. Al buscar por un importe, escríbelo como está guardado; «Formato interno» lo enseña así.

**Consola SQL**: admite cualquier `SELECT`, propone tablas y recuerda las consultas anteriores. Desde el visor se puede llevar allí la selección ya convertida en SQL. Las consolas abiertas vuelven al arrancar con lo que tenían escrito, también si el programa se cerró de golpe. Los valores salen como están guardados, sin conversiones.

**Ayuda de búsqueda**: `F4` en un campo, o el botón que hay a su lado. Muestra los valores fijos del dominio o, si no los tiene, la tabla de comprobación con sus textos. Se pueden marcar varios. Si el campo no tiene ninguna de las dos, se pueden buscar los valores que ya hay en la tabla. «Usar la ayuda de SAP» usa la misma que saldría en SAP, también si tiene un programa propio: crea una clase temporal, la ejecuta y la borra, así que no está en los sistemas productivos.

![Ayuda de búsqueda de una compañía aérea, con sus valores y textos](img/ayuda-busqueda.png)

**Variantes**: «Guardar variante…» recuerda las condiciones, los campos mostrados y el máximo de filas. Valen para esa tabla en todos los sistemas, y una se puede cargar sola al abrirla.
