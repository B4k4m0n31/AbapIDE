# Autorizaciones

[← Índice](../README.md)

Para saber por qué SAP no deja hacer algo, y qué autorizaciones necesita un programa. Aquí solo se mira: los roles se cambian en `PFCG`. Las de un objeto RAP tienen [su propia página](rap-odata.md#autorizaciones-de-un-objeto-de-negocio).

## Qué comprueba un programa

![Las comprobaciones de un programa, sus transacciones y los roles que las dan](img/autorizaciones-programa.png)

Con un programa, una clase o un grupo de funciones abierto, «Autorizaciones que comprueba el programa», en la paleta, lee todo su código, con sus includes, y enseña:

- **Qué comprueba el código**: cada `AUTHORITY-CHECK`, con su objeto, sus campos y la línea, que se abre al pulsarla. Avisa si justo después no se mira `sy-subrc`: entonces da igual que la comprobación falle.
- **Transacciones**: las que abren ese programa, con lo que propone `SU24` para cada una. Avisa de lo que el código comprueba y no está en `SU24`, porque los roles que se hagan no lo llevarán.
- **Qué roles lo dan**, y si el usuario de arriba tiene alguno.

No entra en las funciones ni en las clases a las que llama. Cuando el objeto está en una variable, dice que se decide al ejecutar. Se leen los 200 primeros includes. Las transacciones con parámetros o variante no salen.

## Comprobaciones fallidas

![Comprobaciones fallidas de un usuario, con sus valores y los roles que las dan](img/autorizaciones-fallidas.png)

«Autorizaciones fallidas», en la vista *Análisis de errores*, o «Comprobaciones de autorización fallidas (SU53)» en la paleta. Junta tres sitios:

| Origen | Qué tiene |
|---|---|
| SU53 | Las últimas de cada usuario, que cada servidor guarda un rato en memoria. Se leen al pulsar «Leer SU53» |
| Traza de usuarios | Las que ha apuntado `STUSERTRACE`. Solo hay algo si está activa en el sistema |
| Última vista en SU53 | La que había la última vez que ese usuario entró en `SU53`. Puede ser antigua, y no tiene fecha |

De cada una se ve el objeto, los valores que faltaban, la transacción y el programa, que se abre al pulsarlo. Una que se repite sale una vez, con la fecha más reciente. Debajo están los roles que darían cada una.

Lo normal es repetir lo que falla y pulsar «Leer SU53» enseguida.

## Lo que hace falta

- Permiso para ver datos de tablas. Si falta para alguna, lo dice y lo demás se ve igual. En SAP BTP no se puede.
- «Leer SU53» crea una clase temporal en `$TMP`, la ejecuta y la borra. Pregunta antes, y no funciona en los sistemas productivos: allí se mira en `SU53`.
- Para ver lo de otro usuario, SAP pide el permiso `S_USER_GRP`.
- En sistemas antiguos `SU53` solo guarda una, y «Leer SU53» dice que no está disponible.
