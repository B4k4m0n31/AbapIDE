# Calidad: tests, ATC, correcciones y abaplint

[← Índice](../README.md)

![Hallazgos de ATC en el panel inferior y marcados en el código](img/atc.png)

- **Tests unitarios** (`Ctrl+Mayús+F10`): ejecuta los de la clase o el programa abierto y muestra los resultados en su panel.
- **ATC** comprueba el objeto abierto, u otro objeto o un paquete desde su menú en el explorador, con la variante del sistema o la que elijas. Los hallazgos salen en su panel, en Problemas y marcados en el código.
- **Correcciones rápidas**: las que propone SAP para esa posición y las de los avisos de abaplint. Los cambios quedan sin guardar y se deshacen con `Ctrl+Z`.
- **abaplint** revisa clases, interfaces, programas y módulos de función mientras escribes, sin enviar nada fuera: rendimiento (accesos a base de datos en bucles, `FOR ALL ENTRIES` sin comprobar la tabla…), seguridad, errores probables y estilo. Los errores de sintaxis los sigue decidiendo SAP. En «Reglas de abaplint» se eligen las reglas y se importa o exporta un `abaplint.json`. Valen para todos tus sistemas, no por proyecto. Sus mensajes están en inglés.

La **versión de ABAP** se detecta al conectar y se ve abajo a la derecha. Al pulsarla se puede elegir otra a mano. Si es más antigua que la del sistema, abaplint avisa también de la sintaxis que allí no existe, y los snippets que no valdrían dejan de ofrecerse.
