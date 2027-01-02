---
title: Inbox
description: El Inbox, donde se reúnen aprobaciones, preguntas, trabajo recibido y avisos. Los cuatro chips, cómo leer una aprobación, las decisiones anteriores y lo que has quitado.
---

# Inbox

Todo lo que necesita tu mano se reúne en un único **Inbox**: aprobaciones, preguntas, propuestas, el trabajo, los mensajes, los archivos y los flujos enviados por otros hubs, y los avisos que dejó el hub. El Inbox se abre siempre en lo que es para ti (**For you**), y dentro de eso, lo que espera tu decisión (**Waiting**) va arriba, y los avisos que solo tienes que leer (**Notices**), debajo. Lo que las sesiones se pasaron entre ellas no se borra: se guarda aparte tras el chip **Agents**.

![Una aprobación en el Inbox: el agente de una terminal quiere ejecutar un comando en el nodo srv, con Approve, Deny y Later.](/captures/guide/inbox.webp)

## Los cuatro chips

| Chip | Qué muestra |
|---|---|
| **For you** | Aprobaciones, preguntas, propuestas de documentos, avisos y las respuestas a las preguntas que enviaste con `Send…` a sesiones de otros hubs. El número de al lado es la cantidad de cosas que esperan tu decisión |
| **Agents** | Solo lo que se pasaron las sesiones entre ellas. Preguntas (`ask · waiting for an answer`), respuestas (`reply`), trabajo traspasado que aún no se ha cerrado (`handoff · open`) y lo que enviaste desde la pantalla de otra sesión (`person · mention`, `person · direct`). Cuando se sabe hasta dónde ha llegado un trabajo abierto, lo dice en lugar de `open` (ver más abajo) |
| **Decided** | Las aprobaciones ya decididas y lo que pasó después, empezando por las más recientes |
| **Removed** | Las filas que quitaste del Inbox. No se han borrado: siguen aquí y puedes recuperarlas |

El chip elegido no se recuerda. Si vas a otra pantalla y vuelves, estarás de nuevo en For you. Lo que escribes en el campo de búsqueda de arriba (filter…) recorre For you y Agents a la vez.

## Lo que espera y los avisos

El hub marca cada fila del Inbox como una de dos cosas: algo que te **espera** (una aprobación, una pregunta, una petición de conexión, trabajo por dejar entrar, un archivo que envió otra persona) o un **aviso** que solo hay que leer (el aviso de actualización, un aviso de token o de conexión, el aviso de que el almacenamiento se movió, un archivo colocado al momento desde tu propia máquina, la respuesta a una pregunta que enviaste, y sucesos como un nodo que no pudo despertar). For you los muestra en dos grupos, **Waiting** y **Notices**.

- Hay un solo número para lo que espera. Es el número de Inbox en la barra de iconos, y la pestaña Inbox, Needs you en el Summary, el grupo Waiting, el icono Inbox de la barra superior del teléfono y el grupo de otro hub en el panel Inbox muestran el mismo número. Lo cuenta el hub, así que todos los dispositivos muestran el mismo número.
- Lo que se pasaron las sesiones no se cuenta. El número de trabajos abiertos está aparte, en `open handoffs` del Summary, y al pulsarlo el Inbox se abre en Agents.
- Una fila de aviso no tiene `Approve` ni `Deny`. `Seen` solo la marca como leída y no cambia ningún número.
- Un aviso de actualización al que le queda algo obligatorio (`must`) va arriba de Notices, en negrita y con una píldora `must do`. Aun así no cuenta entre lo que espera.
- De los avisos que ya has visto, cada hub lista los 500 más recientes. `Mostrar todo`, debajo de la lista, trae los más antiguos, y `Mostrar menos` los vuelve a plegar. No se borra nada.
- El Summary tiene un solo botón principal relleno. Los avisos son una línea discreta bajo Needs you.
- En el teléfono, una banda sobre las pantallas que no son Home muestra lo siguiente que hay que hacer. Se oculta mientras tienes ese elemento abierto.
- En una terminal `hubctl inbox`, y para un agente la herramienta `hub_inbox_summary`, dan el mismo número, con los pocos que más tiempo llevan esperando y el número de avisos.

## Las filas que llegan al Inbox

La etiqueta del final de la fila dice qué es esa fila.

| Etiqueta | Qué es | Cómo se decide |
|---|---|---|
| `approval` | Una llamada a una herramienta o un comando de un agente espera tu permiso | `Approve`, `Deny`, `Later` |
| `question` | Una pregunta de un agente o de un paso de un flujo | Eliges o escribes la respuesta |
| `held` | El trabajo que otro hub envió a una sesión de este hub espera a que lo dejen pasar | `Let in` (puedes cambiar la sesión que lo recibe y el texto), `Refuse…` |
| `message` | Un mensaje que la sesión o la persona de otro hub envió a la persona de este hub | `Done` (leído; el trabajo del lado que envía se cierra), `Reply…`, `Hand to a terminal…` |
| `file` | Un archivo que envió otro hub ([Enviar archivos](files.md)) | `Accept`, `Decline`, `Later` |
| `flow` | Un flujo que compartió otro hub ([Flujos y compartir flujos](flows.md)) | `Accept` (encargas a una terminal que lo coloque, o lo rellenas tú con Fill it in myself), `Decline`, `Later` |
| `skill` | Un cambio de plugins o skills que pidió un agente ([Skills y plugins](skills.md)) | `Open in Changes`, `Decline`, `Later`. No hay `Approve` |
| `handoff` | La propuesta de continuar en una conversación nueva una terminal con la conversación llena ([Terminales](terminals.md)) | `Hand off now`, `Not now`, `Later` |
| `connect` | Otro hub pide conectarse ([Pasar trabajo y conectar hubs](handoffs.md)) | Compruebas los cuatro dígitos y pulsas `allow` o `deny` |

Además están las propuestas de documentos, las aprobaciones de publicación de flujos y los avisos del hub. Una vez decidida, la etiqueta cambia al resultado (`received`, `applied`, `declined` y similares). El reparto del trabajo que sube una terminal no es una fila del Inbox: se abre desde la notificación y la paleta de comandos ([Repartir el trabajo](work-split.md)). Una propuesta de documento o de tablero que aplicó Cover se puede deshacer (ver Decisiones anteriores más abajo).

### El aviso de actualización

Tras una actualización el hub deja un aviso: `Quilt was updated: what changed and what to do`. Su fila dice las versiones y cuántos cambios y tareas hay, con una marca `to do n` mientras quede algo. Al abrirlo tiene una parte por versión (también las saltadas): lo nuevo, lo que cambió, lo que se arregló y qué hacer — lo obligatorio primero, cada uno con un botón al lugar donde se hace (una sección de ajustes, o el Inbox) y `Done`. `Done` se guarda en el hub, así que tus otros dispositivos también lo ven hecho; cuando todo está hecho la marca desaparece. Lo que queda por hacer no cuenta en el número de lo que te espera. `Seen` lo marca como leído.

## Leer y decidir una aprobación

La fila de una aprobación dice qué se quiere hacer, quién y dónde. La línea de arriba es el qué (el comando que se ejecutará en un nodo; en otros casos, la herramienta y sus argumentos), y la de abajo, quién lo pidió y dónde.

- `notes terminal on gpu-server`: el agente de la terminal abierta en la carpeta notes quiere ejecutar un comando en el nodo gpu-server.
- Quien lo pide es `<carpeta> terminal` si es una terminal, `node <nodo>` si es la sesión de un nodo, y su nombre (`claude-1`) si es el agente predeterminado.

Al seleccionar la fila, a la derecha aparecen el comando completo, Why, Where, Asked by y hasta cuándo espera (`waits until …`). Why dice primero, con palabras sencillas, qué tipo de acto ven en ello las reglas de aprobación (un despliegue, un push, una publicación, un borrado) y después el motivo del propio agente. Where es el nodo, o `<hub> · this machine` si se trata de algo en la propia máquina del hub; la sesión que lo pidió aparece en Asked by. Hay tres botones para decidir. Mientras el hub no responde, Approve y Deny están desactivados, y una línea bajo Needs you en Home lo indica.

- **Approve**: permite esa llamada una vez. Un comando aprobado se ejecuta exactamente una vez.
- **Deny**: la rechaza. La nota que escribas en el campo note de abajo le llega al agente.
- **Later**: lo deja sin decidir por ahora. Si nadie responde antes de la hora fijada, el hub lo retira.

Con el teclado, J · K mueven entre filas, A aprueba, D rechaza y E quita. A y D no funcionan con algunos tipos de fila. Las peticiones de conexión y las propuestas de flujos solo se deciden con los botones de su fila, las propuestas de skills no se aprueban con A, y el trabajo enviado por otro hub se deja pasar con la sesión y el texto que eliges en el detalle, así que A no funciona. Si no estás delante del Mac, haces lo mismo desde el móvil que recibió la notificación ([Móviles y dispositivos](phone.md)).

## Decisiones anteriores: Decided

Al pulsar **Decided**, el hub lee del registro las aprobaciones decididas y las ordena empezando por las más recientes. Se ven también después de reiniciar el hub. Cada fila tiene tres partes.

1. Qué: el comando, la herramienta y sus argumentos, o la pregunta.
2. Quién · dónde, y la hora de la decisión.
3. La decisión (`approved`, `refused`, `withdrawn` …), quién la tomó y qué pasó después.

Quien decide puede ser `this machine` (la consola o hubctl de esta máquina, donde se ejecuta el hub), el nombre de un dispositivo emparejado (por ejemplo, un móvil), `HighFive`, `policy`, `gate` o `the hub` (nadie respondió y el hub lo retiró). Lo que pasó es, si se ejecutó un comando, el código de salida y el tiempo empleado, como `exit 0 · 0.4s`; si no, `no result`.

Al seleccionar una fila, a la derecha aparece todo, y `show output` despliega el final de la salida que conserva el hub. El campo de búsqueda también filtra esta lista por nombre de nodo, un fragmento del comando, la carpeta de la terminal o el nombre del dispositivo. Al principio carga 50 entradas, y `show more` añade más.

**Deshacer lo que aplicó Cover.** Cuando Cover aplicó una propuesta de documento o de tablero, selecciona su fila en Decided y a la derecha aparece `Deshacer`. Al pulsarlo pregunta otra vez: `Deshacer` repone lo que había antes, y `Dejarlo` deja el cambio. Si el archivo cambió después, no se repone nada y la fila lo dice. Puedes deshacer desde la consola de este hub, desde un dispositivo emparejado o con `hubctl undo <id>` en un terminal fuera de Quilt; un hub conectado no puede. Los comandos que se ejecutaron, los archivos que se dejaron entrar y las propuestas que aprobaste tú no tienen aquí `Deshacer`.

## Quitar y recuperar: Removed

Las filas leídas se pueden quitar del Inbox. Usa `Remove` a la derecha de la fila (tecla E), o `remove all past (n)`, arriba, para quitar de una vez las filas leídas y todos los avisos (pregunta antes si hay avisos sin ver). También puedes elegir varias filas con `Select` y quitarlas. Las filas quitadas quedan en **Removed**, y desde ahí las eliges y las recuperas con `bring back`. Una aprobación que todavía espera tu decisión no se puede quitar: primero hay que decidirla. Una solicitud que el hub no puede responder (solo se responde en la app del proveedor) sí se puede quitar sin decidirla.

## Cuando hay varios hubs

Si hay hubs conectados, junto al título Inbox aparece un selector de hub: `every hub`, el hub que estás viendo y los hubs conectados. Con every hub, cada fila indica a qué hub pertenece (`codex-1 in alpha`). Así se distinguen aunque dos máquinas tengan sesiones con el mismo nombre.

## Enviar: Send…

`Send…`, arriba, envía un mensaje o una pregunta a una sesión directamente desde el Inbox. `Hand off work`, en el Summary, abre el mismo panel. En la lista están las sesiones de este hub y las de los hubs conectados, agrupadas por hub.

Al principio la lista muestra solo las filas que puedes usar ahora: los agentes predeterminados, las sesiones de los nodos, las terminales que tienen un tema y están conectadas o ausentes un momento, las terminales abiertas de los hubs conectados y la persona de un hub. También muestra los tres destinos a los que este dispositivo envió por última vez (aunque no estén abiertos ahora) y la fila que elegiste. El resto (terminales sin tema o cerradas hace días, por ejemplo) no aparece, y una línea al final de toda la lista dice cuántas son y que se muestran al buscar. Al escribir en el cuadro de búsqueda se busca en todas las filas, también en esas. Los últimos destinos se recuerdan solo en este dispositivo. La hoja Send del teléfono y los selectores `Let in to` y `Hand to a terminal` de una petición retenida usan la misma lista.

- **`closed`.** Una terminal que la persona de ese hub no ha abierto a otros hubs. Solo se ve su nombre, y lo que envías espera en el Inbox de ese hub hasta que la persona de ese lado lo deja pasar. En la lista, una terminal `closed` está entre las filas plegadas.
- **`<hub> — its person`.** Un mensaje para la persona de ese hub, no para una sesión. Espera en el Inbox de ese lado hasta que esa persona lo lea, lo responda o lo pase a una terminal de ese lado.
- **Filas con el mismo nombre.** Cuando dos o más filas comparten la primera línea (un tema o el nombre de una carpeta), la segunda línea de cada una termina con el agente y cuándo se vio por última vez (`Claude Code · hace 3 d`), para distinguirlas.
- **Adjuntos.** Puedes adjuntar archivos al mensaje ([Enviar archivos](files.md)).

La respuesta a una pregunta enviada a otro hub llega a For you ([Pasar trabajo y conectar hubs](handoffs.md)).

## Hasta dónde ha llegado el trabajo abierto

El trabajo abierto del chip Agents dice, cuando el hub lo sabe, hasta dónde ha llegado en lugar de `open`.

- El trabajo enviado a una sesión de otro hub muestra uno de estos textos:
  - `on its way to <hub>`: todavía no ha llegado.
  - `waits for the person on <hub>`: espera a que la persona de ese lado lo deje pasar. Si espera porque la terminal está cerrada, se añade ese motivo.
  - `let in on <hub>, not answered yet`.
  - `delivered, not answered yet`. Si la persona de ese lado está trabajando en otra terminal del mismo proyecto, también se menciona esa terminal.
- Trabajo que fue a una terminal de este hub: `in its mailbox, not read yet`, `read, not answered yet`.

## Notificaciones

Mientras la consola está abierta, cuando ocurre algo de lo que elegiste aparece una notificación del sistema. Qué notificar se elige en `Ajustes › Notificaciones`: cuando una llamada a una herramienta espera tu decisión, cuando un agente pregunta, cuando un turno termina o falla, cuando en el Inbox hay algo para ti (una respuesta a lo que preguntaste, algo compartido contigo, trabajo que no llegó), cuando los agentes se pasan trabajo o responden (desactivado salvo que lo actives), cuando un nodo despierta o se duerme, lo que hace HighFive, y cuando una sesión llena continúa en una conversación nueva o los turnos automáticos se pausan o se reanudan cerca de un límite de uso. Estas opciones se guardan por dispositivo. Un teléfono o una consola que guardó sus opciones cuando una sola línea cubría todo lo del Inbox las conserva: si allí la línea de lo que es para ti está desactivada, actívala tú. No recibes notificaciones de la pantalla que tienes delante. También se te notifican las aprobaciones y preguntas de los hubs conectados, con el nombre de ese hub delante del título.
