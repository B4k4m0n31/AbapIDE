# Empezar

[← Índice](../README.md)

## Instalar

Descarga [AbapIDE.exe](https://github.com/B4k4m0n31/AbapIDE/releases/latest/download/AbapIDE.exe) y ábrelo. El enlace lleva siempre a la última versión y el nombre no cambia, así que puedes crear accesos directos. Es un único fichero: no se instala ni necesita Node.js. **La primera vez** se descomprime en `%LOCALAPPDATA%\AbapIDE\programa` (unos 325 MB) y tarda unos segundos; después abre directamente. Cada versión nueva repite ese paso una vez y quita la copia anterior. No está firmado, así que Windows puede pedir confirmación la primera vez. Los sistemas se guardan en `%APPDATA%\AbapIDE`.

## Conectar

![Pantalla de inicio, con el botón para añadir un sistema SAP](img/inicio.png)

Pulsa «Añadir sistema SAP» y elige cómo entras:

- **Usuario y contraseña:** la misma dirección HTTP(S) que usa Eclipse.
- **SSO:** abre una ventana de navegador para SAML, Kerberos o certificado y usa la sesión que SAP crea en ella. Si la dirección es `http`, avisa antes de que la sesión viajará sin cifrar.
- **SAP BTP:** pega la clave de servicio (JSON) de la instancia ABAP Environment. El token se renueva solo.

En SAP hacen falta el nodo `/sap/bc/adt` activo en `SICF` y las autorizaciones de desarrollo habituales de ADT (`S_ADT_RES`, `S_DEVELOP`).

### Importar de SAP Logon o Eclipse

«Importar sistemas de SAP Logon o Eclipse…» lee los sistemas que ya tienes en este equipo. De Eclipse salen también el mandante, el usuario y el idioma. Si no están en su sitio habitual, elige el fichero o la carpeta de trabajo.

Ninguno de los dos guarda siempre la dirección HTTP, así que «Buscar sus direcciones» pregunta a cada servidor marcado en los puertos habituales. Lo hace sin enviar tu usuario. Si no contesta, la dirección se ve en SAP, en `SMICM → Servicios`. Las contraseñas no se leen: se piden al conectar.

## Los paquetes del explorador

Al conectar, el explorador enseña tres cosas:

- **Tus favoritos**, arriba. Mientras no elijas ninguno sale `$TMP`, con tus objetos locales (en SAP BTP, `ZLOCAL`).
- **Paquetes propios (Z, Y)**: los del cliente. Los que están dentro de otro salen al desplegarlo. Si no tienes favoritos, aparece ya abierto.
- **Todos los paquetes**: los del sistema entero, también los de SAP y los de otros espacios de nombres.

Dentro de un paquete, los objetos van agrupados por tipo: «Clases», «Programas», «Elementos de datos»… Los nombres salen en el idioma de AbapIDE. Si un tipo es poco común sale el nombre que le da SAP o, si no lo da, su código.

Con el botón derecho, «Añadir a favoritos» deja un paquete arriba. También con el botón **+** de la línea del sistema, que lo busca por su nombre. El último favorito que queda no se puede quitar.

Los propios se leen de la tabla `TDEVC`. Sin permiso para ella, o en SAP BTP, se buscan por el nombre: salen todos seguidos, también los que están dentro de otro, y hasta 5000 de cada letra.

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
| Sin clasificar | Aviso en ámbar | Solo consultar, hasta que elijas el tipo |

Al conectar, el IDE pregunta a SAP de qué tipo es el mandante. Si SAP tarda en contestar, se puede leer, pero los cambios esperan a la respuesta. Para elegirlo a mano, clic derecho sobre el sistema y «Tipo de sistema…», o desde *Ajustes → Clientes y sistemas*. Lo elegido a mano manda, pero se olvida al cambiar la dirección o el mandante del sistema, salvo que lo marcaras como productivo. Para cambiarlos hay que cerrar antes los objetos que tengas abiertos de ese sistema; si SAP dice que es productivo y lo has marcado como otra cosa, avisa cada vez que conectas. Con la sesión abierta se vuelve a preguntar cada cinco minutos, al volver a la ventana o antes de un cambio: si el mandante ha pasado a productivo, avisa y deja de admitir cambios. En SAP BTP, o si no tienes permiso para leer ese dato, queda «Sin clasificar» y **solo se puede consultar** hasta que lo elijas, con «Elegir el tipo…» en el aviso de arriba.

**En un productivo** se puede leer y comparar código, ver datos, usar la consola SQL, pasar ATC y ver órdenes. No se puede guardar, activar, crear, ejecutar clases ni tests, transportar, publicar, traducir ni desplegar. Las transacciones, los programas, las aplicaciones y el depurador se pueden abrir, pero antes avisa: ahí el IDE no puede impedir los cambios. Para permitirlos, cambia el tipo de sistema; pide confirmación.
