# Ajustes, idioma y pestañas

[← Índice](../README.md)

![Ajustes generales: idioma, tema, letra, pestañas y actualizaciones](img/ajustes.png)

El engranaje de abajo a la izquierda (`Ctrl+,`) reúne el idioma (español o inglés), el tema, la letra, el editor, Claude Code y **Clientes y sistemas**, donde los sistemas se agrupan por la empresa a la que pertenecen. Hasta que elijas uno, el idioma es el español si Windows lo tiene configurado, sea del país que sea, y si no, el inglés. Cambiar de idioma recarga la ventana. Los textos que envía SAP salen en el idioma de conexión de cada sistema.

![Sistemas agrupados por cliente, con sus datos de conexión](img/clientes-sistemas.png)

**Estilo del editor.** En *Ajustes → Editor* se eligen los colores del código, uno para el modo oscuro y otro para el claro; se usa el del tema que esté puesto. Por defecto hay seis oscuros (Oscuro, Monokai, Dracula, Nord, Solarized y alto contraste) y cinco claros (Claro, Clásico de SAP GUI, GitHub, Solarized y alto contraste).

Se puede cambiar cada color, poner los comentarios en cursiva y las palabras clave en negrita. Al tocar un estilo por defecto se crea una copia tuya, a la que puedes cambiar el nombre, devolver sus colores o eliminar. Los cambios se ven al momento y se guardan solos, en este equipo. El estilo vale para el código; el resto de la ventana sigue el tema.

![Estilo personalizado, con la muestra y sus colores](img/estilo-propio.png)

**Nombre de cada sistema.** Clic derecho sobre el sistema en el explorador, o en *Ajustes → Clientes y sistemas*, y «Cambiar el nombre…». Pon el que mejor lo identifique, por ejemplo «Aceros · Preproducción»: solo cambia cómo lo ves en el IDE, y ni se desconecta ni pierde la contraseña guardada. Las pestañas que ya tenías abiertas pueden conservar el nombre anterior en su título hasta que las vuelvas a abrir.

**Tipo de sistema.** Se cambia en cada sistema con «Tipo de sistema…». Se explica en [Empezar](empezar.md#tipo-de-sistema).

**Pestañas al arrancar.** Vuelven los objetos abiertos, con el cursor donde estaba, y también las tablas, las consolas SQL, órdenes, servicios OData, aplicaciones y ficheros de proyectos. Si la contraseña del sistema está recordada, se conecta solo; si no, vuelven al conectar. No se reabren las transacciones, las conversaciones con Claude ni el sistema de ejemplo, ni lo que descartas al salir sin guardar. Lo que quedó a medias por un [cierre de golpe](editor.md#si-el-programa-se-cierra-de-golpe) vuelve siempre, aunque quites esta opción. Se quita en *Ajustes → General*.

**Tarjeta gráfica.** Si la pantalla parpadea, se queda en negro o Windows reinicia el controlador gráfico, quita «Usar la tarjeta gráfica» en *Ajustes → General* y vuelve a abrir el programa. Todo funciona igual, algo menos fluido. Si la tarjeta falla con AbapIDE abierto, se quita solo y te avisa.

**Parones por el programa de seguridad.** Algunos antivirus y programas de protección de empresa revisan el código que AbapIDE prepara mientras funciona, y la ventana se queda parada varios segundos al abrir objetos. Si te pasa, marca «Evitar parones por el programa de seguridad» en *Ajustes → General* y vuelve a abrir el programa. El programa de seguridad sigue protegiendo igual: lo que cambia es que AbapIDE prepara menos código. A cambio, lo que da mucho trabajo va más despacio: revisar un programa de 4.000 líneas pasa de dos décimas a segundo y medio. No lo marques si no notas parones.

## Atajos de teclado

![Las órdenes con sus atajos, algunos cambiados](img/atajos.png)

En *Ajustes → Atajos de teclado* están todas las órdenes. «Cambiar» espera a que pulses las teclas nuevas, «Quitar» deja la orden sin atajo y «Por defecto» le devuelve el suyo. Tienen que llevar `Ctrl` o `Alt`, o ser una tecla de función.

Si el atajo ya lo usa otra orden, eliges entre quitárselo o compartirlo: cuando lo comparten, se ejecuta la que valga para lo que tengas abierto. Las órdenes de las extensiones también salen aquí.

## Extensiones del equipo

![La carpeta del equipo, con un fichero correcto y otro con un error](img/extensiones.png)

Un equipo puede compartir sus propias órdenes y plantillas en una carpeta, por ejemplo de red. Se elige en *Ajustes → Extensiones*, y «Crear un ejemplo» escribe en ella un fichero para partir de él. Al arrancar se leen todos los `.json`; lo que esté mal se explica ahí y el resto funciona.

```json
{
  "name": "Mi equipo",
  "commands": [
    { "title": "Mantener parámetros", "key": "Ctrl+Alt+1", "transaction": "SM30 VIEWNAME=ZPARAMETROS;" },
    { "title": "Buscar en la wiki", "types": ["CLAS", "PROG"], "url": "https://wiki.example.com/buscar?q=${object}" }
  ],
  "templates": [
    { "title": "Clase de servicio", "type": "CLAS/OC", "name": "ZCL_", "questions": [{ "id": "metodo", "label": "Primer método" }],
      "source": ["CLASS ${name} DEFINITION PUBLIC.", "  PUBLIC SECTION.", "    METHODS ${metodo}.", "ENDCLASS."] }
  ]
}
```

- Las **órdenes** salen en la paleta con el nombre del equipo delante. Cada una hace una sola cosa: `transaction`, `program`, `url`, `object` (con `type` y `name`) o `snippet`, que escribe código en el cursor. Con `"desktop": true` se usa SAP GUI para Windows, y `types` dice con qué objetos abiertos se ofrece.
- Las **plantillas** se usan con «Nuevo objeto desde una plantilla del equipo…»: crean el objeto y dejan su código sin guardar.
- En los textos se puede poner `${object}`, `${type}`, `${user}`, `${system}`, `${client}`, `${date}` y, en las plantillas, `${name}`, `${description}` y `${package}`. Con `questions` se pregunta lo que haga falta antes de empezar.

Los ficheros no pueden ejecutar programas en tu equipo, y nada se lanza hasta que tú lo eliges.
