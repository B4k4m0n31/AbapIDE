# Seguridad

[← Índice](../README.md)

- Las contraseñas solo se guardan si lo marcas. Contraseñas, claves de servicio y tokens de renovación se cifran con el almacén del sistema operativo (DPAPI en Windows).
- Lo que escribes y aún no has guardado se copia **sin cifrar** en la carpeta de datos del programa, dentro de tu usuario de Windows, para recuperarlo si se cierra de golpe. Se borra al guardar, al deshacer y al elegir «Salir sin guardar».
- La conexión vive en el proceso principal; la interfaz corre aislada y solo puede pedir una lista cerrada de operaciones.
- La vista previa de un proyecto local puede leer y modificar datos reales del sistema elegido con tu usuario: abre solo proyectos de confianza. No tiene acceso a ADT ni a SAP GUI, abre las direcciones externas en tu navegador, y no puede enviar datos a otros servidores con POST y similares.
- Borrar un objeto exige escribir su nombre, y solo se pueden borrar o mover los propios: los de SAP se rechazan. Claude Code no puede borrar ni mover objetos.
- En los sistemas productivos el IDE no escribe: rechaza guardar, renombrar, extraer métodos, activar, crear, borrar, cambiar de paquete, ejecutar clases y tests, transportar, publicar, traducir, desplegar y aplicar planes de Claude Code. Lo impide la parte que habla con SAP, no solo la ventana. Quedan fuera las transacciones, programas y aplicaciones que abras, donde mandan tus permisos de SAP: antes de abrirlas avisa. Es una ayuda contra despistes, no sustituye a las autorizaciones.
- Las páginas de SAP se muestran sin acceso al editor, en una sesión propia por sistema que se borra al desconectar. Las credenciales solo se envían al servidor de ese sistema.
- El probador de OData modifica datos reales: POST, PATCH, PUT y DELETE se envían sin más confirmación. En los productivos solo admite lecturas, igual que la vista previa de un proyecto local.
