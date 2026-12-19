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

Un **tablero** despliega un objetivo en tarjetas y muestra en una sola pantalla qué está decidido, qué espera tu decisión y qué está bloqueado y por qué. Esta edición solo lee. El tablero se lee de su carpeta en el vault y de las órdenes, registros de decisión y traspasos a los que apunta, y el hub no escribe nada en el vault. Responder una decisión desde una tarjeta, comentar, mover tarjetas entre columnas y cerrar un tablero llegan en la siguiente edición (la edición de escritura).

### El grupo HighFive de la barra lateral

Arriba del grupo HighFive de la barra lateral está el interruptor de modo. **Dirigir**, en el que HighFive toma un objetivo contigo y lo lleva hasta el final, está bloqueado y marcado `próxima edición`. **Responder por ti** es el HighFive de hoy descrito arriba, que responde por ti mientras no estás; la fila `Respuestas en tu nombre` al final del grupo es su interruptor (una pulsación lo activa o lo desactiva; mantenla pulsada, o usa su menú, para abrir los ajustes).

Entre ambos hay una fila por cada tablero abierto. Cada fila tiene el título del tablero, cuántas tarjetas esperan tu decisión (`por decidir n`), cuántas están bloqueadas (`bloqueadas n`), las órdenes y tareas terminadas y una barra de avance. Una pulsación en la fila abre la pantalla del tablero. Los tableros cerrados (hechos o plegados) quedan abajo, en el plegable `Tableros cerrados n`, con la fecha en que se cerraron, y no se borran.

Para que aparezcan tableros, el hub necesita un nodo KB local abierto cuyo vault tenga `projects/<proyecto>/boards/<tablero>/board.md`. Los tableros de una KB prestada no aparecen.

### La pantalla del tablero

Arriba está la tarjeta del objetivo: `Problema`, `Alcance`, `Hecho cuando` y las cifras de ahora. Debajo hay siete columnas.

| Columna | Qué hay en ella |
|---|---|
| `Investigación` | Tarjetas que aún se están investigando |
| `Te esperan` | Tarjetas de decisión que esperan tu decisión |
| `Decidido` | Decisiones que ya tienen respuesta |
| `Maqueta` | Tarjetas de maqueta |
| `Orden` | Órdenes y tareas aún no empezadas |
| `En marcha · verificación` | Tareas en curso o en revisión |
| `Hecho` | Órdenes y tareas terminadas — a esta columna solo llegan órdenes y tareas |

Una tarjeta de orden muestra dentro sus tareas, y las tarjetas de investigación y de maqueta absorbidas por una orden entran en esa tarjeta como evidencia plegada. Las tarjetas que terminaron sin pasar a una orden quedan bajo las columnas, en `Tarjetas terminadas fuera de una orden`, en cuatro grupos: `decidido` (a un registro de decisión), `conocimiento` (a la KB o a un artefacto), `plegado` (descartado, con el motivo) y `traspasado` (a otro tablero o proyecto). Tampoco se borran las tarjetas terminadas, para no repetir la misma investigación.

**El bloqueo va aparte de la columna.** La cara de una tarjeta bloqueada muestra el motivo con una marca y una línea, y hay seis motivos: `tarjeta previa`, `decisión en espera`, `límite de suscripción`, `integración externa`, `tarea de una persona` y `revisión por conflicto`.

Pulsa una tarjeta y se abre a un lado su tarjeta de incidencia. Tiene el estado y el tipo, de dónde se leyó, `Ahora`, el recuadro del bloqueo (`Por qué`, `Desde`, `Se libera cuando`, `Quién puede liberarla`, `Mientras tanto`), `Relaciones` (las tarjetas que la bloquean, las que ella bloquea, las relacionadas y sus estados), `Cadena hasta hecho` y `Liberar primero`, la evidencia en el orden en que se acumuló, los adjuntos (las versiones de artefactos como tarjetas de vista previa en lugar del original) y los comentarios. Al elegir una tarjeta, el tablero resalta también las tarjetas que la bloquean y las que ella bloquea.

Una tarea con tarjetas previas aún abiertas no puede pasar a hecho, y tarjetas como las de investigación y maqueta solo terminan por los caminos de arriba, nunca en la columna de hecho. El hub guarda estas reglas; en esta edición el tablero solo las muestra (mover tarjetas es de la edición de escritura).

Las pestañas de la pantalla son `Board`, `Flow` y `Report`.

- **Flow** muestra el registro de flujo del tablero día a día y en orden de tiempo: lo que salió de una conversación, investigación, terminales y trabajadores, el repositorio (PR, fusiones), decisiones, órdenes, la KB y artefactos. Una línea que se convirtió en tarjeta abre esa tarjeta al pulsarla; `A una tarjeta`, en una línea que no lo hizo, funciona en la edición de escritura. Los filtros de arriba lo reducen a las líneas que se convirtieron en tarjeta, las que no, o una fuente. La franja de flujo bajo la pestaña Board muestra el mismo registro: los puntos azules se convirtieron en tarjetas y los verdes se decidieron.
- **Report** es un informe que puedes leer sin preguntar: las cifras de `Ahora en este tablero`, lo que espera tu decisión, cada tarjeta bloqueada con por qué lo está y qué la libera, y los bloqueos escritos en traspasos que no apuntan a ninguna tarjeta.

Un tablero cerrado se abre igual, y su cabecera dice cuándo y cómo se cerró.

### Tableros junto a un terminal

La cabecera de un terminal tiene un chip `Tableros`, con un número cuando hay tarjetas esperando tu decisión. En el escritorio, el chip abre y cierra un cajón a la derecha del terminal. El cajón no compite por espacio con los paneles divididos. En el teléfono, el mismo chip abre una hoja desde abajo.

El cajón muestra, por tablero, las tarjetas que esperan tu decisión y los primeros bloqueos; pulsa uno para abrir esa tarjeta en la pantalla del tablero. Un terminal no está atado a ningún tablero. En esta edición el hub todavía no dice qué tableros leyó cada terminal, así que el cajón muestra todos los tableros abiertos. La lista `Tarjetas de esta terminal` se llena en la edición de escritura.

### De dónde sale un tablero

La verdad de un tablero son archivos del vault; el hub los lee y los indexa en quilt.db. Las pantallas y los agentes leen el índice y, cuando un archivo cambia, la siguiente lectura vuelve a leer solo lo que cambió. El hub revisa los archivos en cada lectura y, si nadie pregunta, cada 2 minutos.

- **La carpeta del tablero** `projects/<proyecto>/boards/<tablero>/`: la tarjeta del objetivo `board.md`, un archivo por tarjeta en `cards/<id>.md` y un registro de flujo por día en `flow/<fecha>.jsonl`.
- **Tarjetas leídas de órdenes**: del `_order.yaml` de las órdenes que lista `board.md` (o a las que apunta una tarjeta), cada entrada de `decisions_needed` se convierte en una tarjeta de decisión (decidida si tiene respuesta) y cada tarea en una tarjeta de tarea. El estado de la tarea decide su columna, `depends_on` se convierte en relación, y lo que queda fuera de la orden, como el PR de otra orden, aparece como un bloqueo de `tarjeta previa`.
- **Registros de decisión**: las notas de decisión que nombran el tablero y sus tarjetas se convierten en tarjetas decididas. Una decisión reemplazada queda como `reemplazado` y enlazada con la nueva.
- **Traspasos**: en el traspaso más reciente del proyecto, el blocker de cada elemento en curso se convierte en un bloqueo. Si el elemento nombra una tarjeta o una tarea de una orden, el bloqueo va en esa tarjeta; si no, es un bloqueo de todo el tablero. Cuando el elemento sale del traspaso, el bloqueo también se va.

El estado de una tarjeta leída vive solo en su archivo original. Aunque el vault tenga un archivo de tarjeta para la misma tarjeta, el estado sigue a la orden o al registro de decisión, y el archivo de tarjeta solo añade evidencia y comentarios. Puedes editar los archivos del vault directamente en un editor; el hub los sigue en la siguiente lectura. Si algún archivo no se puede leer, el tablero se abre con el resto y muestra `n archivos no se pudieron leer`. Los archivos bajo `kb.never` del nodo KB no se muestran en ninguna pantalla ni a ningún agente.

### Cómo leen un tablero los agentes

En un hub con un nodo KB abierto, los agentes leen tableros con la herramienta `hub_board_read`. Por defecto da un resumen breve. La primera lectura da solo las cifras, las tarjetas que esperan tu decisión y las bloqueadas; después, cada lectura da solo las tarjetas que cambiaron desde la anterior, una línea cada una, y una sola línea cuando nada cambió. Para leer una tarjeta entera (con sus relaciones, su cadena y qué liberar primero) el agente pasa `card`; para todo el tablero, `full`. Así, después de vaciar una sesión, al agente le basta un resumen para recuperar las decisiones y los bloqueos del tablero.

Tú ves lo mismo en un terminal: `hubctl board ls` lista los tableros con sus cifras, `hubctl board read [<tablero>]` da el resumen, `--card <id>` una tarjeta y `--full` todo el tablero. Leer tableros requiere el mismo permiso que leer sesiones; otro hub conectado aún no puede leer los tableros de este hub (llega con la edición de escritura).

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
