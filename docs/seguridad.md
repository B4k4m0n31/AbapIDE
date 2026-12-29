# Seguridad

[← Índice](../README.md)

- Las contraseñas solo se guardan si lo marcas. Contraseñas, claves de servicio y tokens de renovación se cifran con el almacén del sistema operativo (DPAPI en Windows).
- Lo que escribes y aún no has guardado se copia **sin cifrar** en la carpeta de datos del programa, dentro de tu usuario de Windows, para recuperarlo si se cierra de golpe. Se borra al guardar, al deshacer y al elegir «Salir sin guardar».
- El código que descargas para consultarlo sin conexión se guarda cifrado (DPAPI en Windows) y solo cuando lo pides. Es código de tu empresa: comprueba que se permite tenerlo en tu equipo.
- La conexión vive en el proceso principal; la interfaz corre aislada y solo puede pedir una lista cerrada de operaciones.
- Claude Code solo ejecuta tests o ATC, y solo lee órdenes y volcados, si lo permites cada vez. Las conversaciones guardadas están cifradas con tu usuario de Windows y no salen del equipo hasta que continúas una.
- Empaquetar y desplegar en SAP BTP ejecutan `mbt` y `cf` en tu ordenador, siempre después de enseñar qué se va a lanzar. Usan tu sesión de `cf`: el IDE no pide ni guarda sus credenciales.
- Con datos simulados, la vista previa y las pruebas de una aplicación Fiori no llegan a SAP. El código del proyecto se ejecuta igualmente.
- Con los datos de SAP, la vista previa de un proyecto local puede leer y modificar datos reales del sistema elegido con tu usuario: abre solo proyectos de confianza. No tiene acceso a ADT ni a SAP GUI, abre las direcciones externas en tu navegador, y no puede enviar datos a otros servidores con POST y similares.
- Borrar un objeto exige escribir su nombre, y solo se pueden borrar o mover los propios: los de SAP se rechazan. Claude Code no puede borrar ni mover objetos.
- El usuario y la contraseña de un repositorio de Git se envían a SAP para que entre en él. No se guardan ni se escriben en ningún registro: se olvidan al cerrar el programa. Solo se admiten direcciones `https://`.
- En los sistemas productivos el IDE no escribe: rechaza guardar, renombrar, extraer métodos, activar, crear, borrar, cambiar de paquete, ejecutar clases, métodos, funciones y tests, leer los mensajes de `SLG1`, preparar trazas, poner puntos de registro, pedir exenciones de ATC, traer o subir a Git, transportar, publicar, traducir, desplegar y aplicar planes de Claude Code. Lo impide la parte que habla con SAP, no solo la ventana. Quedan fuera las transacciones, programas y aplicaciones que abras, donde mandan tus permisos de SAP: antes de abrirlas avisa. Es una ayuda contra despistes, no sustituye a las autorizaciones.
- Ejecutar un módulo de función o un método ejecuta código real con tu usuario. Se confirma la primera vez en cada objeto, y siempre que se vayan a guardar los cambios; sin marcarlo, al final se deshace lo pendiente. No deshace lo que el código guarde o envíe por su cuenta.
- Depurar a otro usuario para lo que esa persona ejecute. El IDE lo avisa y SAP comprueba el permiso.
- Para ejecutar código, leer los mensajes de `SLG1`, usar la ayuda de búsqueda de SAP, ver el SQL de una vista, probar un objeto de negocio con EML, traducir y guardar ayudas de búsqueda o textos largos, y registrar servicios de Gateway se crea una clase temporal en `$TMP`, que se borra al terminar. Si no se puede borrar, se dice su nombre.
- Las páginas de SAP se muestran sin acceso al editor, en una sesión propia por sistema que se borra al desconectar. Las credenciales solo se envían al servidor de ese sistema.
- Las extensiones del equipo son datos, no programas. Solo abren transacciones, programas, objetos y páginas `https` de un servidor fijo, o escriben código sin guardar. Aun así, elige una carpeta en la que solo escriba gente de confianza: una orden puede abrir una transacción con parámetros.
- Al importar sistemas no se leen contraseñas. Buscar la dirección de un servidor no envía usuario ni contraseña, y acepta cualquier certificado solo para esa pregunta; si no se puede verificar, el sistema importado queda marcado para aceptarlo y se puede quitar al editarlo.
- El token de Jira se guarda cifrado y solo se envía a la dirección configurada, que tiene que ser `https`. A Jira no se manda nada de SAP hasta que confirmas un comentario, y ves antes su texto. Lo podrá leer quien vea la tarea.
- El probador de OData modifica datos reales: POST, PATCH, PUT y DELETE se envían sin más confirmación, también en un lote. Solo pregunta antes de ejecutar una colección que escriba o descartar un borrador. Las peticiones guardadas y sus variables quedan sin cifrar en el equipo. En los productivos solo admite lecturas, igual que la vista previa de un proyecto local.
- Instalar las dependencias de un proyecto CAP y ponerlo en marcha ejecuta programas en tu ordenador con tu usuario. El IDE solo lanza órdenes fijas, enseña cuál y dónde, y espera tu permiso cada vez. Hazlo solo con proyectos de confianza.
- Lo que quitas de un proyecto local va a la papelera.
