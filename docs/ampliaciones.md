# Ampliaciones y objetos clásicos

## Ampliaciones de un programa

![Los puntos de ampliación de un programa y quién los usa](img/ampliaciones.png)

Con un programa, un include, una clase o un grupo de funciones abierto, «Ampliaciones del programa: BAdI, user-exits e implícitas», en la paleta, dice dónde se puede añadir código a un estándar sin modificarlo:

- **Código que ya hay puesto**: las ampliaciones del propio programa, con su código y el sitio exacto.
- **BAdI**: las que llama el programa, sus implementaciones, su clase y si están activas. Al pulsar una se abre su clase.
- **Funciones de ampliación** (`CALL CUSTOMER-FUNCTION`): a qué ampliación de SMOD pertenecen y en qué proyectos de CMOD se usan.
- **Rutinas USEREXIT**, **puntos y secciones de ampliación** y **ampliaciones implícitas**, al principio y al final de cada rutina.

En un programa se miran también sus includes, hasta 200. Lo que ya se usa sale primero, y lo que el sistema no deje leer se dice en «Sin leer». Solo se consulta: para implementar una ampliación se abre SAP.

Una BAdI cuyo nombre se decide al ejecutar sale sin nombre. La lista se saca del código: no aparecen las que se llamen desde otros programas.

## Pantallas, menús y Smart Forms

![Elegir cómo se abre un objeto en SAP](img/abrir-en-sap.png)

El explorador enseña también lo que solo se edita con las herramientas de SAP: pantallas y menús dentro de su programa, Smart Forms, transacciones y otros. Los formularios Adobe tienen [su propia página](formularios.md). Al pulsar uno de los demás se elige:

- **Abrir aquí**, en SAP GUI para HTML, dentro del programa.
- **Abrir en SAP GUI**, si el sistema tiene su identificador de SAP Logon.
- **Copiar el nombre y abrir la transacción** que toca, por ejemplo `SE51`, para pegarlo allí. Sirve si el sistema no abre el objeto directamente.

Cualquier otro objeto se abre igual con «Abrir en SAP…», en su menú del explorador, o con «Abrir el objeto en SAP…», en la paleta. En SAP BTP no hay transacciones.
