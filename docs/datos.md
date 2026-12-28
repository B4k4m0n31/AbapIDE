# Datos y consola SQL

[← Índice](../README.md)

![Selección de una tabla, con opción, desde y hasta para cada campo](img/visor-seleccion.png)

La vista **Datos** del menú izquierdo busca tablas, vistas y CDS (con comodines, `Z*FLIGHT`), recuerda las recientes y abre la consola SQL. Todo es de solo lectura, con tu usuario y tus autorizaciones.

**Visor de tablas**, al estilo de `SE16N` y sin escribir SQL. Primero aparece la selección, con todos los campos:

- Opción, desde y hasta. `*` vale por cualquier texto. Con `+` se añaden más valores al mismo campo, y se puede pegar una columna copiada de Excel.
- Las casillas de la izquierda eligen qué campos se muestran.
- `F8`, `F9` o `Intro` ejecutan; «Número de entradas» solo cuenta.
- En el resultado se ordena, se busca y se exporta a CSV. Con doble clic se ve la fila entera.

El orden y la búsqueda actúan sobre las filas cargadas (100 por defecto). A diferencia de `SE16N`, los valores se escriben en el formato interno: el IDE no conoce la conversión de cada campo. Si no hay resultados, propone probar en mayúsculas o con ceros a la izquierda.

![Resultado con 135 filas ordenadas por precio](img/visor-resultado.png)

**Consola SQL**: admite cualquier `SELECT`, propone tablas y recuerda las consultas anteriores. Desde el visor se puede llevar allí la selección ya convertida en SQL.

**Ayuda de búsqueda**: `F4` en un campo, o el botón que hay a su lado. Muestra los valores fijos del dominio o, si no los tiene, la tabla de comprobación con sus textos. Se pueden marcar varios. Si el campo no tiene ninguna de las dos, se pueden buscar los valores que ya hay en la tabla. Las ayudas que en SAP ejecutan un programa propio no están disponibles.

![Ayuda de búsqueda de una compañía aérea, con sus valores y textos](img/ayuda-busqueda.png)

**Variantes**: «Guardar variante…» recuerda las condiciones, los campos mostrados y el máximo de filas. Valen para esa tabla en todos los sistemas, y una se puede cargar sola al abrirla.
