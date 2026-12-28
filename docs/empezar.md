# Empezar

[← Índice](../README.md)

## Instalar

Descarga [AbapIDE.exe](https://github.com/B4k4m0n31/AbapIDE/releases/latest/download/AbapIDE.exe) y ábrelo. El enlace lleva siempre a la última versión y el nombre no cambia, así que puedes crear accesos directos. Es un único fichero: no se instala ni necesita Node.js. **La primera vez** se descomprime en `%LOCALAPPDATA%\AbapIDE\programa` (unos 325 MB) y tarda unos segundos; después abre directamente. Cada versión nueva repite ese paso una vez y quita la copia anterior. No está firmado, así que Windows puede pedir confirmación la primera vez. Los sistemas se guardan en `%APPDATA%\AbapIDE`.

### Sistema de demostración

Al abrir el programa por primera vez pregunta si quieres el sistema de demostración: un SAP simulado, con datos inventados, para probarlo sin conectarse a ninguno. Si dices que no, no aparece en ningún menú ni se puede iniciar. Se cambia cuando quieras en *Ajustes → General*. Las piezas de la demostración van siempre dentro del `.exe`, porque es un único fichero para todos: quitarla la desactiva, pero no reduce lo que ocupa.

![Pregunta de la primera vez: incluir el sistema de demostración, no quererlo o decidir más tarde](img/demostracion.png)

## Conectar

![Pantalla de inicio, con los botones para añadir un sistema SAP o probar con datos de ejemplo](img/inicio.png)

- **Sin SAP a mano:** «Probar con datos de ejemplo» abre un sistema simulado dentro de la propia aplicación. Es opcional: la primera vez pregunta si lo quieres.
- **Con tu sistema:** «Añadir sistema SAP» y elige cómo entras:
  - **Usuario y contraseña:** la misma dirección HTTP(S) que usa Eclipse.
  - **SSO:** abre una ventana de navegador para SAML, Kerberos o certificado y usa la sesión que SAP crea en ella.
  - **SAP BTP:** pega la clave de servicio (JSON) de la instancia ABAP Environment. El token se renueva solo.

En SAP hacen falta el nodo `/sap/bc/adt` activo en `SICF` y las autorizaciones de desarrollo habituales de ADT (`S_ADT_RES`, `S_DEVELOP`).

## Qué necesita internet

El IDE no necesita internet, solo llegar por red a tu servidor SAP. Sí hace falta para SAP BTP, para un proveedor de SSO en la nube, para Guided Answers, para Claude Code, para la lista de versiones y la ayuda de las librerías exclusivas de SAPUI5, y para la vista previa Fiori con SAPUI5 de `ui5.sap.com` (se puede usar en su lugar el del propio sistema).

## Tipo de sistema

![Un sistema productivo: aviso en rojo y código en solo lectura](img/productivo.png)

Cada sistema se marca con un color y su nombre en el explorador, en las pestañas y en la barra de abajo:

| Tipo | Color | Qué se puede hacer |
|---|---|---|
| Desarrollo | Verde | Todo |
| Calidad o pruebas | Ámbar | Todo |
| Productivo | Rojo | Solo consultar |

Al conectar, el IDE pregunta a SAP de qué tipo es el mandante. Para elegirlo a mano, clic derecho sobre el sistema y «Tipo de sistema…», o desde *Ajustes → Clientes y sistemas*. Lo elegido a mano manda; si SAP dice que es productivo y lo has marcado como otra cosa, avisa cada vez que conectas. En SAP BTP, o si no tienes permiso para leer ese dato, queda «Sin clasificar» y no se bloquea nada: elígelo tú.

**En un productivo** se puede leer y comparar código, ver datos, usar la consola SQL, pasar ATC y ver órdenes. No se puede guardar, activar, crear, ejecutar clases ni tests, transportar, publicar, traducir ni desplegar. Las transacciones, los programas, las aplicaciones y el depurador se pueden abrir, pero antes avisa: ahí el IDE no puede impedir los cambios. Para permitirlos, cambia el tipo de sistema; pide confirmación.
