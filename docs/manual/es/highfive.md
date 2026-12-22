---
title: HighFive y Jobs
description: HighFive, que responde aprobaciones y preguntas por ti mientras no estás; los tableros de HighFive, que muestran un objetivo en tarjetas; Jobs, que ejecuta trabajo según un horario; y la renovación de sesiones y la pausa por límite de uso.
---

# HighFive y Jobs

**HighFive** responde aprobaciones y preguntas por ti mientras no estás, para que las sesiones no se queden paradas esperando tu respuesta. Al principio está desactivado, y solo responde dentro del alcance y la freedom que fijes, hasta que lo desactives o llegue la hora que indicaste. Cada respuesta queda guardada con su motivo. **Jobs**, en el mismo apartado While you're away, envía un prompt a una sesión o ejecuta un flujo según un horario. Los **tableros** de HighFive despliegan un objetivo en tarjetas y muestran qué está decidido, qué espera tu decisión y qué está bloqueado y por qué (apartado Tableros, más abajo).

## Activar HighFive

Abre `<hub> settings › HighFive` (apartado While you're away). Mantener pulsada la fila `Respuestas en tu nombre` al final del grupo HighFive de la barra lateral, o usar su menú, y, cuando está activado, el botón HighFive de la franja inferior también abren esta sección. Una pulsación simple en esa fila lo activa o lo desactiva.

![HighFive: scope, freedom y until, y la tabla de lo que lo retiene en este momento.](/captures/guide/highfive.webp)

Al activarlo, fijas tres cosas.

| Campo | Significado |
|---|---|
| `scope` | Nombres de sesión o de nodo, separados por comas. Un nombre de nodo incluye todas las sesiones de ese nodo. Si lo dejas vacío, todas las sesiones |
| `freedom` | `low`: no aprueba nada (las preguntas te esperan a ti). `medium`: en cada pregunta decide un juez (un modelo pequeño) según la guidance que escribiste, y rechaza lo que la guidance no cubre. En las preguntas que se pueden responder con tus palabras, si no hay una opción adecuada, el juez a veces responde con sus propias palabras; esa respuesta va como si fuera tuya, y esas palabras quedan en el registro. `high`: aprueba todas las preguntas dentro del alcance |
| `until` | Una duración como `8h` o una hora como `07:00`. Si lo dejas vacío, hasta que lo desactives |

medium solo se activa si escribes una guidance, y no se activa si el hub no tiene juez. `turn on` y `turn off` guardan al instante.

**Set up HighFive…** es un asistente que escribe un borrador de guidance, scope y freedom. El modelo auxiliar redacta las frases a partir de tus palabras (`Your words`) y, si quieres, del registro de lo que aprobaste y rechazaste en los últimos 7 días (`Use my history`), y cada frase indica de dónde sale. Antes de activarlo, el juez vuelve a pasar por las preguntas anteriores para ver cuánto coincide con tus decisiones. Esta comprobación no aprueba nada.

## Lo que no hace aunque esté activado

Sea cual sea la freedom, lo siguiente no lo responde por ti y te espera en el Inbox. En `never decided for you`, dentro de la sección, aparece tal como lo indica el hub.

- Propuestas (cambiar algo que te pertenece): propuestas de documentos, si dejar pasar el trabajo que envía otro hub, y los mensajes que te llegan de otro hub.
- Propuestas de instalar, actualizar o eliminar skills y plugins ([Skills y plugins](skills.md)).
- Publicar un flujo, las preguntas y los comandos de los pasos de un flujo, y los flujos que comparte otro hub ([Flujos y compartir flujos](flows.md)).
- Peticiones para conectar hubs entre sí.
- Los archivos que envía otro hub ([Enviar archivos](files.md)).

Una llamada que las reglas de aprobación fijan en deny se rechaza directamente en el nodo y ni siquiera llega a HighFive.

## Cuándo descansa o se detiene solo

- **Descansa mientras estás en la consola.** Si la ventana de la consola está delante y la has tocado en los últimos 5 minutos, el hub aplaza las decisiones durante 5 minutos desde la última notificación.
- Mientras el hub detiene los turnos automáticos porque el límite de uso está casi lleno, el juez también descansa.
- Cuando llega la hora de `until`, se desactiva.
- Al desactivarlo, deja de tomar decisiones nuevas. Los turnos que ya se aprobaron y están en marcha siguen hasta el final.

Lo que retiene a HighFive en este momento aparece en la tabla `what holds it right now`, fila a fila (switch, scope, freedom, approval rules, presence, until), como `holding` u `open`. Cuando está desactivado, la misma tabla aparece como `what it would be bound by` y te enseña de antemano a qué estaría sujeto si lo activaras.

## El registro: runs

En `runs`, cada vez que lo activas es una fila. Tiene cuándo se activó y desactivó, la freedom, el alcance, cómo terminó y el número de aprobaciones y rechazos, y al pulsarla aparecen en orden cronológico, por cada decisión, `approved` o `refused`, la herramienta, la sesión y el motivo. Cada vez que decide, aparece también una fila de aviso en el Inbox, y en Decided queda `HighFive` como quien decidió.

**Encargar solo un trabajo: Task scopes.** Antes de pasar un trabajo, pulsa `Explain` y, en una llamada que ese trabajo vaya a preguntar, pulsa `Add for this task`: esa llamada se aprobará por ti solo mientras dure ese trabajo. Termina cuando acaba el trabajo, cuando llega la hora fijada (4 horas por defecto, 24 horas como máximo) o cuando pulsas `End scope`. Cada uno aparece como una fila en `<hub> settings › HighFive › Task scopes`.

## Tableros: un objetivo en tarjetas

Un **tablero** despliega un objetivo en tarjetas y muestra en una sola pantalla qué está decidido, qué espera tu decisión y qué está bloqueado y por qué. En un tablero respondes decisiones, comentas, mueves, creas y terminas tarjetas, y cierras el tablero. Elige para cada tablero un **terminal que lo lleve**: su agente mantiene las tarjetas en orden y sigue con el trabajo, y ese terminal se abre justo debajo del tablero. La fuente de un tablero son archivos del vault, y cada cambio queda como un archivo en un commit (ver «De dónde sale un tablero» más abajo).

En la pantalla del tablero, las pestañas, columnas, botones y nombres de estado están en inglés en todos los idiomas, como en las demás pantallas; el grupo HighFive de la barra lateral y el cajón junto a un terminal se muestran en el idioma de la pantalla.

### El grupo HighFive de la barra lateral

Pulsa `HighFive`, arriba del grupo, para abrir la lista de tableros, y el + a su lado para empezar un objetivo nuevo. Debajo hay una fila por cada tablero abierto. Cada fila tiene el título del tablero, el número de tarjetas que esperan tu decisión (`por decidir n`), el de tarjetas bloqueadas (`bloqueadas n`), las tareas terminadas y una barra de progreso; una pulsación en la fila abre la pantalla del tablero. Los tableros cerrados (terminados o plegados) quedan abajo, en el desplegable `Tableros cerrados n`, con la fecha en que se cerraron, y no se borran. La fila `Cover`, al final del grupo, es el interruptor de Cover descrito arriba. En el teléfono, el grupo tiene una fila `All boards` y una fila `Start a new goal`.

**Un objetivo nuevo** empieza cuando escribes el objetivo y lo envías a un terminal. El agente de ese terminal propone un tablero, y el tablero se crea cuando lo apruebas en el Inbox. El terminal que propuso el tablero es el primero que lo lleva.

Para que aparezcan tableros, el hub necesita un nodo KB local abierto cuyo vault tenga `projects/<proyecto>/boards/<tablero>/board.md`. Los tableros de una KB prestada no aparecen.

### La lista de tableros

La pantalla `Boards` muestra cada tablero abierto en una fila. Las columnas son `Board` (el título), `Lead · now` (el terminal que lo lleva y lo que está haciendo ahora), `Next` (lo siguiente, en una línea), `Decide`, `Blocked` y `Progress`. Los tableros que ningún terminal lleva (`no lead`) o cuyo terminal no está conectado (`not connected`) van primero, porque en ellos nada avanza hasta que eliges uno. Una fila abre su tablero; los tableros cerrados están en el desplegable de abajo, y `Start a new goal` está al pie. En una pantalla estrecha, cada tablero es una tarjeta propia.

**El número de bloqueadas cuenta solo los bloqueos reales.** El número de bloqueadas de la barra lateral y de la lista, y `Blocked` arriba del tablero, cuentan las tarjetas que debe liberar una persona o algo externo. Una tarjeta que solo espera a que terminen las anteriores no está bloqueada, sino esperando su turno, y se cuenta aparte en `In turn`, arriba del tablero.

### La pantalla del tablero

La primera línea de arriba tiene el título y los números, `New card` y `Close the board`. Los números son `Decide` (tarjetas que esperan tu decisión), `Blocked` (tarjetas que debe liberar una persona o algo externo), `In turn` (tarjetas que esperan su turno detrás de otras), `From handoffs` (bloqueos leídos de los traspasos, solo si los hay) y `Tasks` (terminadas / todas). `Problem`, `Scope` y `Done when` del objetivo se despliegan con ▸. La segunda línea es el terminal que lo lleva (`Lead`; ver «El terminal que lleva un tablero» más abajo).

Debajo hay siete columnas.

| Columna | Qué contiene |
|---|---|
| `Research` | Tarjetas que aún se investigan |
| `Waiting on you` | Tarjetas de decisión que esperan tu decisión |
| `Decided` | Decisiones que ya tienen respuesta |
| `Mock` | Tarjetas de maqueta |
| `Order` | Órdenes y tareas aún sin empezar |
| `Running · checking` | Tareas en curso o en revisión |
| `Done` | Órdenes y tareas terminadas — a esta columna solo llegan órdenes y tareas |

Una tarjeta de orden muestra sus tareas dentro, y las tarjetas de investigación y de maqueta absorbidas por una orden entran en esa tarjeta como evidencia plegada. Las tarjetas que terminaron sin pasar a una orden quedan bajo las columnas, en `Cards ended outside an order`, en cuatro grupos: `decided` (a un registro de decisión), `knowledge` (a la KB o a un artefacto), `folded` (descartada, con el motivo) y `passed on` (a otro tablero o proyecto). Las tarjetas terminadas tampoco se borran, para no repetir la misma investigación.

**El bloqueo va aparte de la columna.** La cara de una tarjeta bloqueada muestra el motivo con una marca y una línea, y hay seis motivos: `prior card` (tarjeta previa), `decision on hold` (decisión en espera), `subscription limit` (límite de la suscripción), `outside integration` (integración externa), `a person's task` (tarea de una persona) y `conflict review` (revisión de conflicto). Una tarjeta que espera a otras nombra la primera por su título, `después de <título>`, o `después de <título> y n más` si son varias, así sabes qué tiene que terminar sin buscar números de tarjeta. Debajo, la línea **`se libera cuando`** dice qué libera la tarjeta, con las palabras con que se escribió: la condición del bloqueo o el `unblocked_by` de la tarea de la orden (por ejemplo, «cuando se fusione task-01»). Va marcada aparte para que no se lea como el motivo.

Las pestañas de la pantalla son `Board`, `Map`, `Flow`, `Plan` y `Report`.

- **Flow** muestra el registro de flujo del tablero día a día, en orden de tiempo: lo que salió de una conversación, investigación, terminales y trabajadores, el repositorio (PR, fusiones), decisiones, órdenes, la KB y los artefactos. Una línea que se convirtió en tarjeta abre esa tarjeta al pulsarla; `To a card` en una línea que no lo hizo abre una tarjeta nueva con las palabras de la línea ya escritas. Los filtros de arriba la reducen a las líneas que se convirtieron en tarjeta, las que no, o un origen. La franja de flujo bajo la pestaña Board muestra el mismo registro: los puntos azules se convirtieron en tarjetas, los verdes se decidieron.
- **Plan** muestra las órdenes del tablero como propuesta: para cada tarea, los días que puede llevar y en qué se basa (las tareas terminadas de la misma capa; con menos de tres, todas las tareas terminadas, y dice que el rango es amplio), el orden de las tareas según `depends_on`, los árboles de trabajo que podrían ir en paralelo (cuatro como mucho), las cuentas que usar, empezando por la menos usada, las tarjetas ligadas a cada orden y las órdenes siguientes que el tablero nombra y aún no tienen archivo. Plan no escribe nada ni crea árboles de trabajo. El terminal que lleva el tablero puede escribir un archivo de orden como `status: draft`; cuando pulsas `Publish` en esa orden y confirmas, su estado pasa de `draft` a `planned` (una línea, un commit). Al publicar, las tarjetas abiertas de investigación, hecho, maqueta, especificación y corrección ligadas a esa orden se absorben en ella como su evidencia plegada (no se borra nada), y la estimación de Plan queda anotada en la tarjeta de la orden: cada tarjeta es un commit más, y la confirmación te dice antes qué tarjetas se absorben y que se anota la estimación. Las tarjetas de decisión no se absorben. Cuando la orden termina, la columna `Estimate` de Plan muestra la estimación anotada al publicar junto a los días que llevó (desde la fecha de la orden hasta el día en que terminó su última tarea). Pasar sus tareas a los trabajadores es un paso aparte, después: `Ask the driving terminal to split` en una orden publicada envía al terminal que lleva el tablero un mensaje para que proponga el reparto del trabajo, y el reparto lo ejecutas tú.
- **Report** es un informe que se lee sin preguntar: los números de `Now on this board`, lo que espera tu decisión, cada tarjeta bloqueada con su motivo y lo que la libera, y los bloqueos escritos en los traspasos que no apuntan a ninguna tarjeta.

Un tablero cerrado se abre igual, y arriba dice cuándo y cómo se cerró. Si otro hub escribe el tablero, su nombre aparece arriba, y una escritura desde aquí se rechaza.

### Tarjetas y líneas de relación

Pulsa una tarjeta y se abre su cajón junto al tablero. Tiene el tipo y el estado, de dónde se leyó (`Read from`), `Now`, el recuadro del bloqueo (`Why`, `Since`, `Freed when`, `Who can free it`, `Meanwhile`), `Relations` (las tarjetas que la bloquean, las que ella bloquea, las relacionadas y sus estados — todas las relaciones, también las ya liberadas), `Chain to done` y `Free first`, la evidencia en el orden en que se acumuló, los adjuntos y los comentarios. La tarjeta de una tarea de orden muestra además lo que hay que hacer (`To do`), cómo comprobarlo (`How to check`) y su `Layer`.

**La pestaña Board dibuja solo las líneas que siguen bloqueando.** Señala una tarjeta y, un momento después, aparecen sus líneas; púlsala para fijarlas (en el teléfono, solo al pulsar). Son las tarjetas que la bloquean y la cadena anterior (más tenue desde el segundo eslabón), las que ella bloquea y las relacionadas. Solo una línea que bloquea lleva palabra, `holds`; los demás tipos se distinguen por el color y la leyenda. Una relación ya liberada (`freed`) no se dibuja en la pestaña Board: con muchas tarjetas terminadas, las líneas liberadas se enredaban y costaba leerlas. Las relaciones liberadas están en `Relations` de la tarjeta y en la pestaña Map.

**La pestaña Map** dibuja todas las relaciones de izquierda a derecha, en el orden de las columnas (las liberadas en gris). Una orden terminada se pliega en un solo nodo y se abre solo cuando la tarjeta elegida está dentro. Las tarjetas terminadas están en una franja abajo. En el teléfono, Map es una lista de arriba abajo, empezando por las cadenas en espera.

### Escribir en un tablero

Desde el cajón de la tarjeta y la parte de arriba del tablero puedes:

- **Responder una decisión.** En `Your answer` de una tarjeta de decisión, elige una opción (la que recomienda un agente lleva `recommended`), añade tus palabras si quieres y pulsa `Answer`. La respuesta va al archivo donde está la decisión (la tarjeta de decisión del tablero o el `decisions_needed` de la orden), y la tarjeta guarda una línea de evidencia con la respuesta. El registro de decisión (DEC) no lo escribe el hub: lo escribe la sesión del proyecto a partir de la respuesta. Una tarjeta respondida dice en una línea quién sigue con ella y cuándo.
- **Comentar o añadir evidencia.** `Comment`, o `Add evidence` para guardarlo como evidencia. Se añaden al final, así que no se rechazan aunque alguien haya cambiado la tarjeta mientras tanto.
- **Mover o terminar una tarjeta.** En `Change the card`, `Move to` y luego `Move`, o `End as` y luego `End`. Solo se ofrecen las columnas y finales que la tarjeta admite. A `Done` solo llega una orden o tarea sin nada abierto antes ni bloqueo propio; tarjetas como investigaciones y maquetas nunca van a `Done` y terminan solo con uno de los finales.
- **Crear una tarjeta.** `New card`, arriba: elige `Kind`, `Column`, `Title`, `First evidence` y `Relation`, y pulsa `Make the card`.
- **Cerrar el tablero.** `Close the board`, y luego `Close as done` o `Fold the board` (plegarlo necesita un motivo). Cerrar como terminado se rechaza mientras queden tarjetas abiertas, y se nombran esas tarjetas. Un tablero cerrado es solo de lectura.

Una tarjeta leída de una orden o de un registro de decisión guarda su estado en ese archivo, así que no se puede mover ni terminar en el tablero; el estado de una tarea de orden lo escribe en el archivo de la orden la sesión que la lleva. Aun así puedes responder y comentar en esas tarjetas. Si una tarjeta cambió después de que la leíste, la escritura se rechaza y aparece `Read again`: léela otra vez y vuelve a hacerlo sobre lo que dice ahora. Unir dos decisiones en una, y dividir o unir tableros, no están en la pantalla; usa `hubctl board` en un terminal (`hubctl board help`).

Solo el hub de casa del tablero (`home` en `board.md`) lo escribe. Cada cambio es un archivo en un commit, de `<persona>@<hub>`. El hub solo hace commit; subirlo al repositorio remoto lo hace el traspaso de la sesión.

### Chinchetas en las maquetas

Cuando una tarjeta tiene adjunta una versión de un artefacto, `Pins n` abre esa versión. Pasa de una versión a otra, pon una chincheta en un punto con `Place a pin` o en toda la versión con `Pin on the whole version`, y responde en el hilo de cada chincheta con `Reply`. `To a fix card` crea una tarjeta para corregir lo que dice la chincheta, y el hilo guarda un enlace a esa tarjeta. Las chinchetas se pegan al contenido de la maqueta, así que siguen en su sitio cuando cambias el ancho (1280, 768, 390) o te desplazas. Solo quien puso una chincheta puede editarla o borrarla; cualquiera puede usar `Close the pin` o `Reopen`. Las chinchetas cerradas se ven atenuadas y se pliegan bajo `Closed pins n`.

### El terminal que lleva un tablero

`Lead`, en la segunda línea de arriba del tablero, muestra el nombre del terminal que lo lleva, su alias en el hub (púlsalo para copiarlo), un punto de estado y lo que está haciendo ahora, en una línea. `Change ▾` (`Pick ▾` si no hay ninguno) elige uno de los terminales abiertos, y `Open terminal` lo abre. Un terminal que no está conectado se queda arriba de la lista como `not connected`. Si no te sirve ningún terminal abierto, elige `Folder` y `Agent` en `Or open one here`, en la misma ventana, y pulsa `Open and lead`: el hub abre un terminal con ese agente y, cuando el agente se conecta al hub, ese terminal pasa a llevar el tablero, y su primera línea le pide que lea el tablero. La elección se guarda en `board.md` como `lead:`.

El hub decide lo que puede y no puede hacer el terminal que lleva el tablero.

- Cuando su agente crea una tarjeta, plantea una tarjeta de decisión, mueve una tarjeta, añade un bloqueo o una relación, o termina una tarjeta como conocimiento, se escribe en el tablero en el acto, por `highfive`. Cuando un agente de otro terminal pide lo mismo, espera tu aprobación en el Inbox. Cualquier agente puede añadir evidencia y comentarios sin aprobación.
- Responder una decisión, unir decisiones, plegar o pasar una tarjeta, publicar una orden, cambiar el estado de una tarea, ejecutar el reparto del trabajo, fusionar, cerrar el tablero, cambiar a otra cuenta del mismo agente, desplegar y elegir el terminal que lleva el tablero son cosas tuyas, y el hub las rechaza las pida quien las pida. Si lo pidió el terminal que lleva el tablero, el hub plantea una tarjeta de decisión «… — for the person» («… — 사람이 할 일» cuando el idioma del hub es el coreano) en `Waiting on you`, y no plantea otra mientras la misma siga abierta. Responder una decisión no plantea tarjeta: esa tarjeta de decisión ya te está esperando. Si lo pidió el agente de otro terminal, no se escribe nada.
- Cuando llega a `Waiting on you` una tarjeta de decisión que no creaste tú (la planteó el terminal que lleva el tablero, es una propuesta que aprobaste o es una tarjeta «for the person» del hub), recibes un aviso en el Inbox y una notificación push en el teléfono por esa tarjeta, una vez. Cuando la respondes, o la tarjeta termina o sale de la columna, el aviso se cierra. Las decisiones leídas de una orden no se avisan: las pregunta la sesión que lleva la orden.
- Cuando la cuenta del terminal que lleva el tablero llega a su límite de uso, el hub pone un bloqueo `subscription limit` en la tarjeta que llevaba ese terminal (en una tarjeta leída de una orden, una línea de evidencia en su lugar) y plantea, una vez por tablero, una tarjeta de decisión que pregunta si pasar el trabajo a otro agente. Cuando el límite se libera, el bloqueo se va. Si activaste `Pasar a otro agente` en los ajustes de cuentas, el hub pasa el trabajo a otro agente con un traspaso: en vez de un bloqueo, las tarjetas reciben una línea de evidencia que dice adónde fue el trabajo, y el terminal que lleva el tablero pasa a ser la sesión que lo tomó. El hub nunca cambia por sí solo a otra cuenta del mismo agente.

**Lo que escribes llega al terminal que lleva el tablero.** Cuando respondes una decisión, comentas, mueves una tarjeta o publicas una orden, el hub deja una línea en el buzón del hub de ese terminal. La tarjeta muestra el estado de esa línea: `Sent to <terminal> · not seen yet`, `Seen by <terminal> HH:MM` o `Sent to <terminal> · not connected`. «Seen» significa que el agente del terminal tomó la línea de su buzón, no que una persona mirara el terminal. Si la línea no se ve en 10 minutos, o el terminal no está conectado, o el tablero no tiene ninguno, recibes un aviso en el Inbox y una notificación push; si se ve más tarde, ese aviso se cierra. Una tarjeta nueva y una chincheta no se envían: el terminal las ve en su siguiente lectura del tablero.

### El terminal bajo el tablero

En un escritorio o una tableta hay un panel de terminal bajo las columnas. Muestra el terminal que lleva el tablero (`Lead terminal`) y lo sigue cuando eliges otro. `Pick another ▾` muestra otro terminal durante un rato; el terminal que lleva el tablero no cambia. `Hide` y `Show` lo pliegan y despliegan, y arrastrar su borde superior cambia su altura. Si está abierto y su altura se guardan por tablero en este dispositivo, y un tablero con terminal que lo lleva lo abre la primera vez. Cuando no hay terminal que lo lleve, no está conectado o corre en un terminal que esta pantalla no puede mostrar, el panel dice por qué en una línea y lista los terminales abiertos para `Show`.

En el teléfono (720 de ancho o menos) hay una sola ficha de terminal bajo el tablero; púlsala para abrir el terminal en una hoja del 85 % del alto de la pantalla. Deslízala hacia abajo, pulsa `Close`, vuelve atrás o pulsa Escape para cerrarla.

### Tableros junto a un terminal

La cabecera de un terminal tiene una ficha, `Por decidir n`, mientras hay tarjetas que esperan tu decisión. En el escritorio, la ficha abre y cierra un cajón a la derecha del terminal. El cajón no compite por espacio con los paneles divididos. En el teléfono, la misma ficha abre una hoja desde abajo. El cajón muestra, para cada tablero, las tarjetas que esperan tu decisión y los primeros bloqueos; pulsa una para abrir esa tarjeta en la pantalla del tablero. El hub todavía no dice qué tableros leyó cada terminal, así que el cajón muestra todos los tableros abiertos.

### De dónde sale un tablero

La fuente de un tablero son archivos del vault; el hub los lee y los indexa en quilt.db. Las pantallas y los agentes leen el índice, y cuando un archivo cambia, la siguiente lectura vuelve a leer solo lo que cambió. El hub revisa los archivos en cada lectura, después de cada escritura y cada 2 minutos aunque nadie pregunte.

- **La carpeta del tablero** `projects/<proyecto>/boards/<tablero>/`: la tarjeta del objetivo `board.md` (con el terminal que lo lleva, `lead`, y el hub de casa, `home`), un archivo por tarjeta en `cards/<id>.md` y un registro de flujo por día en `flow/<fecha>.jsonl`. Un registro de flujo tiene un suceso por línea, con sus palabras en `text`. Una línea sin `text` no se muestra como una entrada vacía: se informa como una línea que no se pudo leer.
- **Tarjetas leídas de órdenes**: del `_order.yaml` de las órdenes que lista `board.md` (o a las que apunta una tarjeta), cada entrada de `decisions_needed` se convierte en una tarjeta de decisión (decidida si tiene respuesta) y cada tarea en una tarjeta de tarea. El estado de la tarea decide su columna, `depends_on` se convierte en una relación, y lo que queda fuera de la orden, como el PR de otra orden, aparece como bloqueo `prior card`. El `summary`, `what`, `verify`, `layer`, `hold` (por qué espera) y `unblocked_by` (qué la libera) de la tarea también aparecen en su tarjeta.
- **Registros de decisión**: las notas de decisión que nombran el tablero y sus tarjetas se convierten en tarjetas decididas. Una decisión sustituida queda como `superseded` y se enlaza con la nueva.
- **Traspasos**: en el traspaso más reciente del proyecto, el blocker de cada elemento en curso se convierte en un bloqueo. Si el elemento nombra una tarjeta o una tarea de una orden, el bloqueo va a esa tarjeta; si no, es un bloqueo de todo el tablero (`From handoffs`). Cuando el elemento sale del traspaso, el bloqueo se va con él.

El estado de una tarjeta leída vive solo en su archivo original. Aunque el vault tenga un archivo de tarjeta para la misma tarjeta, el estado sigue a la orden o al registro de decisión, y el archivo de tarjeta solo añade evidencia y comentarios. Puedes editar los archivos del vault directamente con un editor; el hub los sigue en la siguiente lectura. Si algún archivo o línea no se puede leer, el tablero se abre con el resto y muestra `n archivos no se pudieron leer`. Los archivos bajo `kb.never` del nodo KB no se muestran en ninguna pantalla ni a ningún agente.

### Cómo leen y escriben un tablero los agentes

En un hub con un nodo KB abierto, los agentes leen los tableros con la herramienta `hub_board_read`. Por defecto da un resumen corto. La primera lectura da solo los números, las tarjetas que esperan tu decisión y las bloqueadas; después, cada lectura da solo las tarjetas que cambiaron desde la anterior, una línea cada una, y una sola línea cuando nada cambió. En la línea de números, `blocked N (in turn T)`, N son todas las tarjetas bloqueadas y T las que de ellas esperan su turno. La línea de una tarjeta bloqueada nombra por su título las tarjetas a las que espera y añade `frees when:` con lo que la libera. Para leer una tarjeta entera (con sus relaciones, su cadena y lo que liberar primero) el agente da `card`; para todo el tablero, `full`. Así, después de vaciar una sesión, un resumen basta para que el agente recupere las decisiones y bloqueos del tablero.

Los agentes añaden evidencia o comentarios a una tarjeta con `hub_board_note`, y piden una tarjeta, una tarjeta de decisión, un movimiento, un bloqueo, una relación, un final como conocimiento o un tablero nuevo con `hub_board_propose`. Lo que se escribe en el acto y lo que espera tu aprobación es como en «El terminal que lleva un tablero». Un tablero nuevo siempre espera tu aprobación, aunque lo pida el terminal que lleva el tablero.

En un terminal ves lo mismo: `hubctl board ls` lista los tableros con sus números, `hubctl board read [<tablero>]` da el resumen, `--card <id>` una tarjeta y `--full` el tablero entero. `hubctl board decide|comment|move|new|end|close|pin|absorb` hace lo mismo que las escrituras de la pantalla. Leer tableros requiere el mismo permiso que leer sesiones; otro hub conectado todavía no puede leer ni escribir los tableros de este hub.

## Jobs: ejecutar trabajo según un horario

Las tareas se crean en `<hub> settings › Jobs`. En cada fila eliges cuándo (un horario o un webhook) y, en el campo does, qué hacer.

- **send text**: envía un prompt a la sesión indicada. Si el destino es un agente predeterminado que todavía no ha arrancado, ese prompt lo arranca.
- **run a flow**: ejecuta un flujo publicado. Aparece en Jobs del Overview como `flow <nombre>`, y al pulsarlo vas a ese flujo en la pantalla Flows. Cómo se dibuja y se publica un flujo está en [Flujos y compartir flujos](flows.md). HighFive no responde a los pasos de persona de un flujo ni a la aprobación de publicación, así que no pongas pasos de persona en un flujo que tenga que ejecutarse hasta el final mientras no estás.

## Responder a las propuestas de continuidad de una terminal

Si nadie responde en 10 minutos (Wait for an answer, en `<hub> settings › Terminal continuity`) a la propuesta del Inbox de continuar en una conversación nueva una terminal con la conversación llena ([Terminales](terminals.md)), decide HighFive si está activado. `high` sigue adelante, `medium` pregunta al juez (si la respuesta es un rechazo, te lo deja a ti con el motivo), y `low` o desactivado te lo dejan a ti. Mientras estás delante de la consola, ese reloj se detiene.

## Renovación de sesiones y pausa por límite

Con independencia de HighFive, el hub hace dos cosas por su cuenta en todas las sesiones de agente que inicia el propio hub. Los umbrales se cambian en `<hub> settings › Sessions` (apartado Continuity).

- **Renovación.** Si el contexto de una sesión en reposo supera el 70 %, el hub le hace escribir un traspaso y reinicia la sesión con una conversación nueva para que lea ese traspaso y continúe. En la fila de la sesión del Overview aparecen `renewed` y `writing handoff`.
- **Pausa por límite.** Cuando, entre las ventanas de uso, la de 5 horas llega al 90 % o la semanal al 95 %, el hub deja de enviar los turnos que no envía una persona (tareas, pasos de agente de un flujo, decisiones de HighFive, renovaciones) hasta que la ventana se vuelve a abrir. Lo que envías tú no se detiene. Mientras dura la pausa, el Overview muestra una línea `automatic turns paused until …`. Cuánto se ha llenado cada ventana y cuándo se reinicia se ve en Account limits de `<hub> settings › Account limits` y en el número al final de la barra lateral.

## Modelo auxiliar

En `<hub> settings › Helper model` (en el apartado Accounts and models; también se abre con `Models and Helper Model…` en la fila de LM Studio de la barra lateral) eliges el modelo que escribe borradores (borradores de flujos, instrucciones de HighFive, Explain). Puede ser un modelo local de la máquina del hub (LM Studio, Ollama), un modelo de un servidor SGLang de tu equipo cuya dirección hayas escrito, un modelo de tu cuenta o ninguno. La dirección se escribe en Model servers, en la misma sección. El modelo auxiliar no decide nada, y es distinto del juez de HighFive. Lo que se envía a un modelo local se queda en esa máquina; lo que se envía a un modelo SGLang va a ese servidor, y un modelo de tu cuenta lo envía fuera.
