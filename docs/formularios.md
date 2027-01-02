# Formularios Adobe

[← Índice](../README.md)

![Un formulario Adobe: su diseño y los datos de prueba](img/formulario-adobe.png)

Se abren desde el explorador, en «Formularios Adobe» de su paquete, o con «Formulario Adobe: diseño y prueba…» en la paleta.

## El diseño

«Descargar el diseño…» guarda el `.xdp`, que se cambia con Adobe LiveCycle Designer. «Subir un diseño…» lo sustituye en SAP y lo activa.

- Al subirlo se pierde el que hay: descárgalo antes si lo quieres conservar. Se confirma siempre, y se registra en una orden si el paquete se transporta.
- Solo cambia el diseño. Los datos del formulario, su interfaz y las traducciones se cambian en `SFP`.
- Si SAP lo guarda pero no lo activa, lo dice, con el motivo que haya dado. Se activa en `SFP`.
- Hasta 1 MB. Uno más grande se sube desde `SFP`.

## Probar con datos

«Ver los datos que pide» enseña un campo por cada dato de su interfaz, con las estructuras y las tablas [como al ejecutar una función](depurador.md). «Crear el PDF…» hace el mismo PDF que saldría al imprimirlo y pregunta dónde guardarlo.

- Se ejecuta el código del formulario, como en una impresión de verdad. Los cambios que deje pendientes se deshacen, pero no lo que ese código guarde por su cuenta. No se manda a ninguna impresora.
- El sistema tiene que tener conexión con el servidor de formularios (ADS). Si falla, se ve el mensaje que da.
- El país cambia el formato de fechas e importes. El idioma es el de tu conexión.
- Los formularios que vienen de un Smart Form, con su misma interfaz, se prueban en `SFP`.

Todo se hace con una clase temporal en `$TMP`, que se ejecuta y se borra. Pregunta antes, y no funciona en los sistemas productivos ni en SAP BTP.
