# AbapIDE

Editor de escritorio para ABAP con el aspecto y los atajos de VSCode, conectado a SAP por los mismos servicios REST que usan las ABAP Development Tools de Eclipse (`/sap/bc/adt`). No necesita Eclipse instalado. Está en español y en inglés.

> Solo se ha probado con un SAP simulado. Empieza en un sistema de desarrollo, con objetos que no importen.

![El editor con un programa abierto, el explorador de paquetes y la lista de dónde se usa una clase](docs/img/editor-oscuro.png)

Las imágenes de la documentación son de un SAP simulado, con datos inventados.

## Empezar en dos minutos

1. Descarga [AbapIDE.exe](https://github.com/B4k4m0n31/AbapIDE/releases/latest/download/AbapIDE.exe), siempre la última versión, y ábrelo. No se instala nada más y se actualiza solo.
2. Elige «Añadir sistema SAP» para conectar el tuyo con contraseña, SSO o SAP BTP.

Los detalles, en [Empezar](docs/empezar.md).

## Qué puede hacer

| Apartado | Para qué |
|---|---|
| [Editor y navegación](docs/editor.md) | Escribir, comprobar, activar y moverse por el código; buscar en todo un paquete; renombrar y extraer métodos, atajos, anotaciones CDS, historial de versiones y snippets |
| [Diccionario, textos y traducciones](docs/objetos.md) | Tablas, dominios, elementos de datos, elementos de texto, clases de mensajes y textos por idioma; borrar y cambiar de paquete; documentación técnica |
| [Datos y consola SQL](docs/datos.md) | Ver tablas y vistas al estilo de `SE16N`, con ayudas de búsqueda y variantes, o con SQL |
| [Calidad](docs/calidad.md) | Tests unitarios, ATC, correcciones rápidas y abaplint |
| [Ejecutar y depurar](docs/depurador.md) | Depurador, parar en excepciones, mensajes o al cambiar una variable, ejecutar funciones, métodos y clases de consola, programas y transacciones por tarea |
| [Análisis de errores](docs/errores.md) | Volcados, errores de SAP Gateway, `SLG1` y mensajes del sistema en una lista, y las transacciones para buscar errores |
| [Órdenes de transporte](docs/transportes.md) | Consultar, repartir, comprobar, mover y quitar objetos, ver registros, liberar y borrar; tareas de Jira |
| [RAP y OData](docs/rap-odata.md) | Generar, publicar y probar servicios; mapa del objeto; métodos de los comportamientos; control de acceso de las vistas CDS |
| [Fiori](docs/fiori.md) | Crear, editar, ver y desplegar aplicaciones Fiori y SAPUI5 |
| [Claude Code](docs/claude-code.md) | Pedir cambios a Claude, siempre con un plan que apruebas tú |
| [Ajustes, idioma y pestañas](docs/ajustes.md) | Idioma, tema, sistemas por cliente y qué se reabre al arrancar; atajos y extensiones del equipo |

## Antes de usarlo

- [Límites conocidos](docs/limites.md): lo que no hace.
- [Seguridad](docs/seguridad.md): qué se guarda, qué sale del equipo y qué puede modificar datos.
- [Novedades](NOVEDADES.md): qué cambia en cada versión.

No es un producto de SAP ni contiene código de sus extensiones.
