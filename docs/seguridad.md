# Seguridad

[← Índice](../README.md)

- Las contraseñas solo se guardan si lo marcas. Contraseñas, claves de servicio y tokens de renovación se cifran con el almacén del sistema operativo (DPAPI en Windows).
- La conexión vive en el proceso principal; la interfaz corre aislada y solo puede pedir una lista cerrada de operaciones.
- La vista previa de un proyecto local puede leer y modificar datos reales del sistema elegido con tu usuario: abre solo proyectos de confianza. No tiene acceso a ADT ni a SAP GUI, abre las direcciones externas en tu navegador, y no puede enviar datos a otros servidores con POST y similares.
- Las páginas de SAP se muestran sin acceso al editor, en una sesión propia por sistema que se borra al desconectar. Las credenciales solo se envían al servidor de ese sistema.
- El probador de OData modifica datos reales: POST, PATCH, PUT y DELETE se envían sin más confirmación.
