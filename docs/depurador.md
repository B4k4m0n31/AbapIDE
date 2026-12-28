# Ejecutar y depurar

[← Índice](../README.md)

## Depurador

![Programa parado en una línea, con variables, tabla interna vigilada y pila de llamadas](img/depurador.png)

Al poner el primer punto de ruptura se enciende el depurador del sistema. Se para cualquier proceso de tu usuario que pase por él: clases, tests, programas, transacciones o llamadas OData. Muestra pila, variables, tablas internas y expresiones vigiladas; permite condiciones y cambiar valores. Solo una herramienta por usuario puede escuchar a la vez: si Eclipse está depurando, uno de los dos se detiene.

## Programas y transacciones

Se abren en una pestaña con SAP GUI para HTML (nodo SICF `/sap/bc/gui/sap/its/webgui`). Si rellenas la entrada de SAP Logon del sistema, también en SAP GUI para Windows. BTP ABAP Environment no tiene transacciones ni programas: allí se ejecutan clases.
