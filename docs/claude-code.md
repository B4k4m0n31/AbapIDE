# Claude Code

[← Índice](../README.md)

![Plan de cambios de Claude con las diferencias exactas y los botones de aprobar y rechazar](img/claude-plan.png)

En las imágenes responde un programa que imita a Claude Code: los nombres de los modelos no son reales.

Una consola para pedir a Claude que lea código y proponga cambios en el sistema. Se activa sistema por sistema en Ajustes → Clientes y sistemas; **viene quitada, y sin la marca no se puede usar**. Si se quita con una conversación abierta, se corta al momento: el proceso de Claude se cierra, no sale ninguna petición más a SAP por su cuenta y lo que se estuviera leyendo ya no se envía. Lo enviado antes no se puede recuperar.

**La casilla marcada permite usar Claude; sin marcar, lo impide.** Además:

- **Vale para todo el SAP.** Si tienes el mismo servidor dado de alta varias veces, por ejemplo con otro mandante, basta con que una entrada no tenga la marca para que Claude no pueda usar ninguna: el código es común a todos los mandantes. El IDE las reconoce por el nombre del servidor, sin mirar el puerto, o por el mismo SID de SAP Logon dentro del mismo cliente. Dos entradas con nombres de servidor distintos y sin ese SID no las puede relacionar.
- **Se quita sola** al cambiar el servidor o el mandante de un sistema. Si pasa a ser otro SAP, se borran también sus conversaciones guardadas.
- **No sustituye a un control de la empresa:** quien usa el IDE puede volver a marcarla.

- **Local y con tu suscripción.** Usa el Claude Code instalado en tu equipo. El IDE no le pasa ninguna clave de API y, si detecta una, otro proveedor o que la suscripción pasa a uso adicional de pago, cierra la conversación.
- **Con los modelos de tu suscripción.** El IDE pregunta a Claude Code qué modelos tiene la cuenta, sin abrir una conversación, y muestra primero los actuales y aparte las versiones anteriores. Se elige en Ajustes → Claude Code o en la propia consola. Los que Claude Code marca como de pago aparte no se ofrecen.
- **Siempre con un plan.** Claude no puede escribir en SAP. Solo puede proponer un plan con las diferencias exactas; si lo apruebas, lo aplica el IDE, con sus comprobaciones y tu orden de transporte. Un plan rechazado, o uno anterior al último mensaje, ya no se puede aplicar.
- **A partir de un documento funcional.** «Adjuntar documento funcional…» admite Word (`.docx`), PDF, Markdown y texto, hasta 15 MB. Claude lo compara con lo que ya hay en el sistema y presenta un plan de acción: qué objetos crear o modificar y por qué, qué tendrás que hacer tú (por ejemplo, el diálogo de mantenimiento de una tabla), qué da por supuesto y qué dudas tiene. Puedes desmarcar objetos o pedir cambios. Al aprobarlo prepara el código por partes, y cada parte se aprueba con sus diferencias antes de guardarla. El IDE no acepta código de objetos que no estén en el plan de acción aprobado. De un Word se envían el texto y las imágenes PNG, JPEG, GIF o WebP; los diagramas en otro formato no, y el IDE avisa: en ese caso, usa el PDF.

  ![Plan de acción a partir de un documento, con lo que se crea, lo que se da por supuesto y las dudas](img/claude-plan-accion.png)
- **Tests, ATC, órdenes y volcados, con tu permiso.** Claude puede pedir que se ejecuten los tests unitarios de un objeto, pasarle el ATC a un objeto o a un paquete, o leer tus órdenes abiertas, una orden concreta y tus volcados. La consola enseña qué pide y para qué: marcas lo que permites, el IDE lo hace y puedes abrir lo mismo que ha recibido Claude. El permiso vale una sola vez. Los tests solo se ejecutan en los paquetes permitidos, si son inofensivos y nunca en un sistema productivo. De los volcados se quitan los valores de las variables, aunque el texto del análisis puede citar alguno.

  ![Claude pide permiso para ejecutar tests, pasar el ATC y leer volcados](img/claude-permiso.png)
- **Conversaciones guardadas.** «Conversaciones» enseña las 50 últimas de cada sistema. Al abrir una puedes seguir con ella: Claude la recibe con tu próximo mensaje, si es muy larga solo el final. Los planes antiguos ya no se pueden aprobar. Se guardan cifradas en este equipo; se quita en Ajustes → Claude Code y se borran una a una o todas. Quitar un sistema borra las suyas.
- **Con límites.** Puede buscar y leer objetos, ver dónde se usan y comprobar la sintaxis. Solo propone crear o modificar objetos en los paquetes que tú permitas, nunca en los de SAP. No ve datos de tablas, no ejecuta programas, no borra y no libera órdenes. Tampoco tiene acceso a tus ficheros ni a la consola del equipo.
- **Tablas, elementos de datos y dominios.** Puede crearlos y modificarlos, también con tu aprobación, y se activan junto con el código que los usa. De los dominios y elementos de datos el plan enseña una descripción legible en vez del XML. En lo que ya está activado el IDE solo deja añadir campos que no sean clave y cambiar textos, valores fijos y claves externas: rechaza quitar o mover campos y cambiar claves, tipos o longitudes, porque se podrían perder datos. Eso tendrás que hacerlo tú.
- **El código sale de tu equipo.** Lo que Claude lee se envía a Anthropic: asegúrate de tener permiso del cliente.

El IDE solo controla las conversaciones que se abren en él. No puede impedir que pegues código de un sistema sin marcar, o adjuntes un documento, en la consola de otro que sí lo esté. Tampoco que alguien use Claude Code por su cuenta, fuera del IDE, con sus propias credenciales de SAP.
