---
title: HighFive y Jobs
description: HighFive, que responde aprobaciones y preguntas por ti mientras no estás; los tableros de HighFive, que muestran un objetivo en tarjetas; Jobs, que ejecuta trabajo según un horario; y la renovación de sesiones y la pausa por límite de uso.
---

# HighFive y Jobs

**HighFive** responde aprobaciones y preguntas por ti mientras no estás, para que las sesiones no se queden paradas esperando tu respuesta. Al principio está desactivado, y solo responde dentro del alcance y la libertad que fijes, hasta que lo desactives o llegue la hora que indicaste. Cada respuesta queda guardada con su motivo. **Jobs**, en la misma página Mientras no estás, envía un prompt a una sesión o ejecuta un flujo según un horario. Los **tableros** de HighFive despliegan un objetivo en tarjetas y muestran qué está decidido, qué espera tu decisión y qué está bloqueado y por qué (apartado Tableros, más abajo).

## Activar HighFive

Abre `Ajustes › Mientras no estás › HighFive`. También puedes abrir esta sección manteniendo pulsada la fila `Cover` al final del panel Boards, desde el menú de esa fila, o con el botón HighFive de la franja inferior mientras HighFive está activado. Una pulsación simple en esa fila activa o desactiva Cover.

![HighFive: alcance, libertad y hasta, y la tabla de lo que lo retiene en este momento.](/captures/guide/highfive.webp)

Al activarlo, fijas tres cosas.

| Campo | Significado |
|---|---|
| `alcance` | Nombres de sesión o de nodo, separados por comas. Un nombre de nodo incluye todas las sesiones de ese nodo. Si lo dejas vacío, todas las sesiones |
| `libertad` | `low`: no aprueba nada (las peticiones te esperan a ti). `medium`: en cada petición (la pida un terminal, una sesión que abrió el hub o un nodo) decide el juez (un modelo pequeño) según la guía que escribiste. Lo que la guía no cubre se te deja a ti, no se rechaza. Una llamada que tu guía prohíbe claramente se rechaza al momento, con el motivo. Esto vale también para lo que Cover nunca aprueba, como un borrado o un despliegue. Cuando tú podrías responder una pregunta con tus palabras y ninguna de las opciones encaja, el juez puede responder con sus propias palabras. Esa respuesta sale como si fuera tuya, y el registro guarda esas palabras. `high`: aprueba todas las peticiones dentro del alcance sin preguntar al juez, salvo lo que siempre se te deja a ti (apartado siguiente). Una pregunta recibe la respuesta que quien preguntó marcó como predeterminada o, si no, su primera opción. Si la pregunta o alguna de sus opciones menciona algo que no se puede deshacer, Cover no elige y te la deja a ti |
| `hasta` | Una duración como `8h` o una hora como `07:00`. Si lo dejas vacío, hasta que lo desactives |

medium solo se activa si escribes una guía, y no se activa si el hub no tiene juez. `activar` y `desactivar` guardan al instante. El juez solo sigue tu guía y lo que escribiste en las instrucciones del hub, en los ajustes. Los archivos de instrucciones de strata-kit que hay en una carpeta de trabajo solo llegan a los agentes de esa carpeta; el juez no los usa.

Hay una opción más, y empieza sin marcar cada vez que activas Cover: `Cover también acepta textos, archivos y flujos enviados desde equipos de otras personas`. Antes de que se active `medium` o `high`, la página muestra qué hace Cover, qué te deja a ti y qué no puede distinguir. Donde las condiciones conllevan un riesgo, lo confirmas con `Lo entiendo, activar`.

Cover responde en cuanto llega una petición. Para tener un tiempo de responder antes tú, actívalo con `hubctl highfive on --wait 5m` en un terminal fuera de Quilt.

En un terminal dentro de la app Quilt, `hubctl` no puede activar Cover ni decidir una aprobación. Tampoco puede cambiar los ajustes que afectan a Cover y a las aprobaciones, como las reglas de aprobación, las instrucciones del hub y los programas que se ejecutan como agentes. Cámbialos en la consola o en el móvil.

**Ventanas en la pantalla de un terminal.** Cuando Claude Code o Codex en un terminal muestran una ventana que pide ejecutar un solo comando, Cover puede pulsar una vez el sí simple, si el juez está de acuerdo. Solo pulsa cuando puede leer el comando entero y nada en él se te deja a ti. Nunca pulsa una opción que permita más que esa única vez, y nunca responde una ventana de confianza en una carpeta, de inicio de sesión o de límite de uso. No pulsa las ventanas de Antigravity. Para que deje de pulsar, pon `highfive.press_windows` en `false` en el archivo de ajustes del hub. Cover no escribe respuestas a las preguntas que un terminal hace en lenguaje corriente, salvo que `highfive.type_replies` sea `true` ahí.

**Configurar HighFive…** es un asistente que escribe un borrador de guía, alcance y libertad. El modelo auxiliar redacta las frases a partir de tus palabras (`Tus palabras`) y, si quieres, del registro de lo que aprobaste y rechazaste en los últimos 7 días (`Usar mi historial`), y cada frase indica de dónde sale. Antes de que actives HighFive, el asistente vuelve a pasar las preguntas anteriores por el juez para ver cuánto coinciden los resultados con tus decisiones. Esta comprobación no aprueba nada.

## Lo que no hace aunque esté activado

Sea cual sea la libertad, Cover nunca aprueba por ti lo siguiente. Te espera en el Inbox.

**Lo que no se puede deshacer, y el propio Cover.** Cover lee el comando, la ruta del archivo que una petición escribiría y las preguntas de los agentes con sus opciones, y te deja estas cosas a ti, sea cual sea el agente o el nodo que las pida. Si una pregunta o alguna de sus opciones habla de algo que no se puede deshacer, te la deja a ti. En caso de duda, también.

- **Borrar:** `rm` con `-r`, `-f` o un comodín (salvo dentro de una carpeta temporal como `/tmp`), eliminar paquetes, detener o eliminar contenedores, matar procesos por nombre y borrar cosas en una nube o un clúster.
- **Git que fuerza o tira trabajo:** un force push, `git reset --hard`, borrar una rama a la fuerza y una fusión que se salta la protección de la rama.
- **Lanzar y desplegar:** publicar un paquete, crear una release, subir una etiqueta de versión, `kubectl apply`, y un script o un objetivo de `make` cuyo nombre sea de despliegue, lanzamiento o publicación.
- **Gastar dinero:** crear o arrancar algo en una nube.
- **Claves, inicios de sesión y dispositivos:** crear una clave, iniciar o cerrar sesión, cambiar de cuenta, conectar o emparejar un dispositivo, y escribir archivos que guardan claves, como los de `~/.ssh`.
- **El propio Cover y lo que pueden hacer los agentes:** activar Cover, decidir una aprobación, cambiar las reglas de aprobación, detener el hub, iniciar un agente con más herramientas o con sus comprobaciones de permisos desactivadas, y escribir los ajustes del hub o de un agente, el `CLAUDE.md`, `AGENTS.md` o `.mcp.json` de un proyecto, los archivos `quilt-charter` y `quilt-piece` de strata-kit, o un archivo de arranque del shell.

También se te deja a ti una petición que no dice ni qué herramienta usa ni qué haría. Lo mismo una propuesta de cambiar a otra cuenta del mismo agente.

Un `git push` normal, una fusión normal (`gh pr merge`), borrar un único archivo nombrado con `rm` sin opciones y sobrescribir un archivo no están en esta lista. Con `high`, Cover los aprueba.

**Lo que Cover no puede distinguir.** Cover solo lee la línea de comandos. No ve qué ocurre dentro de un archivo de script, de `make` o de `npm run`, qué se pierde al sobrescribir un archivo, ni qué hace una herramienta externa cuando su nombre no lo dice. Algunos comandos no se pueden leer de ninguna manera, como `curl … | sh`, `eval "$X"` o una escritura después de un `cd` a una carpeta que la línea no nombra. `high` aprueba un comando así y lo marca como aprobado sin haberse leído; con `medium`, decide el juez. Cover solo te lo deja a ti mientras acepta peticiones de equipos de otras personas, o cuando las palabras de otra persona han llegado a ese terminal. Esta comprobación protege de errores y no es una barrera de seguridad: bloquea lo que nunca debe ejecutarse con una regla deny en las [reglas de aprobación](gate-policy.md). Esas reglas cubren los nodos y los agentes predeterminados. No juzgan lo que un agente de tu propio terminal ejecuta en esta máquina.

**Peticiones que son tuyas por su tipo.** `nunca se decide por ti`, dentro de la sección, lista estos tipos tal como los indica el hub. La lista de arriba no está ahí.

- Mensajes dirigidos a ti desde otro hub, y trabajo que envía el hub de otra persona (salvo que hayas elegido que Cover lo acepte). Aun así, lo que otra persona envía a un terminal cerrado se te deja a ti. Cover puede decidir sobre el trabajo de tus otros equipos conectados con confianza total.
- Parte de lo que los agentes proponen cambiar en documentos y tableros: un tablero nuevo, fijar un hito, liberar un bloqueo, terminar o mover una decisión, un archivo de skill y las indicaciones de los agentes. Cover puede decidir sobre las demás propuestas de documentos y tableros.
- Añadir un marketplace e instalar un plugin en los ajustes propios de un proyecto. Cover puede decidir sobre las demás instalaciones, actualizaciones y eliminaciones de skills y plugins ([Skills y plugins](skills.md)).
- En los flujos, un paso que no se puede deshacer, código que no puede leer (código en tubería, o un comando que ejecuta un archivo de script) y el flujo de otra persona (salvo que hayas elegido que Cover lo acepte). Fuera de eso, Cover puede decidir sobre publicar un flujo, sobre los comandos de sus pasos y sobre los flujos ofrecidos desde tus propios equipos. Solo aprueba un paso que escribe fuera cuando le confiaste ese paso ([Flujos y compartir flujos](flows.md)). Las preguntas de los pasos de un flujo solo las responde dentro del límite de abajo.
- Peticiones para conectar hubs entre sí.
- Los archivos que envía el hub de otra persona, salvo que hayas elegido que Cover los acepte ([Enviar archivos](files.md)). Venga de quien venga, un archivo que caería en tu carpeta de inicio o en una carpeta que guarda claves se te deja a ti, igual que varios archivos adjuntos a un mismo mensaje. Si configuraste que los archivos de tus propios equipos te pregunten, Cover también te los deja a ti.

Cuando Cover te deja una petición, no la rechaza. A quien la pidió se le avisa una vez, con el motivo: al agente de un terminal, en su buzón del hub; a otro hub, a través de la conexión.

Una llamada que las reglas de aprobación fijan en deny se rechaza directamente en el nodo y ni siquiera llega a HighFive.

## Cuándo responde preguntas de flujos y publica órdenes

Cover responde una pregunta de un flujo o publica una orden en borrador del tablero HighFive solo cuando Cover está activado, la libertad no es `low`, y están el juez y tu guía. El límite tiene tres capas. Cover hace solo lo que es seguro. Lo que no se puede comprobar lo hace únicamente cuando se lo has confiado una vez. Lo que no se puede deshacer no lo hace, ni aunque se lo hayas confiado. `Ajustes › Mientras no estás › HighFive` tiene esta lista en `Lo que se decide por usted`.

**Preguntas de un flujo.** En la ejecución de un flujo publicado, Cover elige una sola de las opciones fijadas y no escribe nada.

- Solo: un paso que solo leía y falló, o un paso de agente que nunca arrancó, se repite una vez. Cuando hay dos o más opciones, el juez elige según tu guía entre las que no escriben nada fuera. Una opción que entrega trabajo a un agente cuenta como una de ellas cuando ese paso de agente ya se ha ejecutado en esta ejecución o se ejecuta sobre una copia nueva.
- Solo los pasos confiados: la aprobación antes de escribir un resultado fuera, una opción de la que no se sabe qué sigue, y la confirmación final. En la pantalla del flujo, elige un paso de persona y pulsa `Confiar a Cover`. Los comandos y direcciones que siguen al paso se muestran tal cual y entonces se confía el paso. No hace falta volver a publicar el flujo, y si en una versión nueva cambia ese paso o uno de los siguientes, la confianza se retira. Puedes retirar un paso confiado desde la lista de la misma sección.
- No hace: una respuesta que lleva a un paso que no se puede deshacer, como borrar, desplegar o un force push, y una pregunta sobre algo que debes hacer tú. Una pregunta con una sola opción espera si no la confiaste. En una ejecución iniciada por un webhook, una petición externa, un agente o un hub conectado, no da respuestas confiadas.

Una vez que Cover se decide por una respuesta, no la aplica de inmediato sino que espera 5 minutos. El Inbox y el teléfono reciben «Cover responderá '…' a las HH:MM» con el motivo, y si respondes antes, queda tu respuesta. Una ejecución admite hasta tres respuestas, y el mismo paso hasta dos. Si respondes distinto de Cover o detienes esa ejecución, Cover no responde a ese flujo hasta que vuelvas a activar Cover. El registro de la ejecución anota a Cover como quien respondió.

**Publicar una orden.** Antes de que Cover publique una orden, tiene que cumplirse todo esto: el terminal que lleva el tablero ha entregado el borrador al hub (`hub_board_submit`), has respondido todas las decisiones en las que se apoya la orden y hay una tarea que puede empezar ahora. La fila de cada borrador en el tablero muestra, una línea por vez, lo que falta.

- Solo: una orden cuyas tareas están todas dentro del código y los documentos del proyecto y no tocan una carpeta siempre en espera.
- Solo las órdenes confiadas: medir o instalar en un dispositivo real, especificaciones y maquetas, registros de decisión, una bóveda u otro repositorio, o una orden donde aparezcan cuentas, permisos o borrado. Pulsa `Confiar a Cover` en la fila del borrador del tablero. Si el terminal que lleva el tablero cambia una tarea, la confianza se retira.
- No hace: una orden que toque despliegue, lanzamientos, tiendas, dinero, repositorios y sitios públicos, claves, vínculos de dispositivos y reglas de aprobación, o los permisos del propio Cover.

Las **carpetas siempre en espera** se fijan por proyecto, con la ruta del repositorio, en `Lo que se decide por usted`. En un proyecto sin lista, Cover no publica solo. Esta lista y las confianzas se guardan solo en el hub; que un agente las escriba en un archivo no cuenta.

Los **nodos siempre en espera** se fijan en el mismo lugar, bajo las carpetas de cada proyecto: Cover nunca publica una orden cuya tarea dice que se ejecuta en uno de esos nodos. Elige un nodo de la lista del hub y pulsa Añadir. Solo la persona ante la consola del propio hub puede cambiar la lista de nodos siempre en espera.

Cuando Cover publica, el Inbox y el teléfono reciben «Cover publicó la orden '…'», y al terminal que lleva el tablero se le avisa 5 minutos después. `Deshacer la publicación` en esa fila, si nadie ha tocado nada todavía, devuelve la orden a borrador y vuelve a abrir la tarjeta que la publicación plegó. Si el archivo de la orden cambió, una tarea empezó, se propuso un reparto del trabajo o la tarjeta plegada cambió, no deshace y muestra el motivo. `Confirmar` deja la publicación como está y hace que ya no se pueda deshacer. Un tablero solo puede tener una orden sin terminar publicada por Cover, y tres como mucho en total durante una activación de Cover. Publicar no inicia nada más: Cover no ejecuta el reparto del trabajo, no crea árboles de trabajo, no fusiona, no despliega y no lanza por sí solo. La orden también cuenta como terminada cuando los terminales que tienen sus tareas las dan por terminadas y el archivo de la orden lo dice; el Inbox te lo avisa, no hay nada que pulsar, y se puede retirar con `hubctl board cover-reopen`. Una sesión que termina sin su informe deja la orden abierta, y el Inbox lo dice.

## Cuándo descansa o se detiene solo

- **HighFive descansa para un terminal mientras escribes en él.** Un terminal en el que has escrito en los últimos 2 minutos espera, y solo ese. Usar la consola no detiene a HighFive. Lo que HighFive no va a decidir (porque siempre se te deja a ti, o porque tu guía no lo cubre) te lo deja a ti y no lo rechaza. La petición sigue abierta mientras espera el hook del terminal. Después el terminal pregunta, con el motivo en pantalla y una línea en el Inbox.
- Mientras el hub detiene los turnos automáticos porque el límite de uso está casi lleno, el juez también descansa. Solo se sigue decidiendo una propuesta de pasar el trabajo a otro agente.
- HighFive se desactiva cuando llega la hora de `hasta`.
- Al desactivarlo, deja de tomar decisiones nuevas. Los turnos que ya se aprobaron y están en marcha siguen hasta el final.

Lo que retiene a HighFive en este momento aparece en la tabla `qué lo mantiene en espera ahora mismo`, fila a fila (interruptor, alcance, libertad, reglas de aprobación, presencia, hasta), como `en espera` o `abierto`. La fila de presencia indica si estás en una consola; eso por sí solo no impide que HighFive decida. Cuando está desactivado, la misma tabla aparece como `a qué quedaría sujeto`, antes de que lo actives.

## El registro: runs

En `ejecuciones`, cada vez que activaste HighFive es una fila. La fila tiene cuándo se activó y desactivó, la libertad, el alcance, cómo terminó y el número de aprobaciones y rechazos. Pulsa la fila para listar cada decisión en orden cronológico, con `aprobado` o `rechazado`, la herramienta, la sesión y el motivo. Cada decisión añade además una fila de aviso en el Inbox, y en Decided queda `HighFive` como quien decidió.

`La página al volver`, en una fila abierta, reúne esa ejecución en una sola página: lo que Cover aprobó, lo que te dejó a ti y por qué, lo que tiene en `Aprobados sin haberse leído` y lo que dejó entrar desde el equipo de otra persona. En un comando de esa página, pulsa `Corregir` y luego `Dejarme a mí los comandos así`, y desde entonces Cover te deja a ti los comandos como ese.

Un comando que ya se ejecutó no se puede deshacer. Un cambio de documento o de tablero que aplicó Cover se puede restaurar desde Decided ([Inbox](inbox.md)).

**Encargar solo un trabajo: Alcances de tarea.** Antes de pasar un trabajo, pulsa `Explicar`. Luego pulsa `Añadir para esta tarea` en una llamada que ese trabajo vaya a preguntar. Esa llamada queda entonces aprobada por ti solo para ese trabajo, esté HighFive activado o no. Tu pulsación es la aprobación, así que esto vale también para una llamada que Cover te dejaría a ti, como un borrado. El alcance de tarea termina cuando acaba el trabajo, cuando llega la hora fijada (4 horas por defecto, 24 horas como máximo) o cuando pulsas `Terminar alcance`. Cada uno es una fila en `Ajustes › Mientras no estás › HighFive › Alcances de tarea`.

## Tableros: un objetivo en tarjetas

Un **tablero** despliega un objetivo en tarjetas. Al abrirlo, su primera pantalla muestra de arriba abajo lo que espera por ti, el flujo hacia el objetivo desde lo que está hecho hasta lo que viene, y lo que pasó día a día. En un tablero respondes decisiones, comentas, mueves, creas y terminas tarjetas, inicias órdenes, miras bocetos y cierras el tablero. Elige para cada tablero un **terminal que lo lleve**: su agente mantiene las tarjetas en orden y sigue con el trabajo, y ese terminal se abre justo debajo del tablero. La fuente de un tablero son archivos del vault, y cada cambio queda como un archivo en un commit (ver «De dónde sale un tablero» más abajo).

En la pantalla del tablero, los nombres de las pestañas, los nombres de las columnas, los nombres de estado y la mayoría de los botones están en inglés en todos los idiomas, como en las demás pantallas. Las frases, los nombres de listas y los títulos, y el panel Boards y el cajón junto a un terminal, se muestran en el idioma de la pantalla.

### El grupo HighFive del panel Boards

Pulsa `HighFive`, arriba del grupo, para abrir la lista de tableros, y el + a su lado para empezar un objetivo nuevo. Debajo hay una fila por cada tablero abierto. Cada fila tiene el título del tablero, el número de tarjetas que esperan tu decisión (`por decidir n`), el de tarjetas bloqueadas (`bloqueadas n`), las tareas terminadas y una barra de progreso; una pulsación en la fila abre la pantalla del tablero. Los tableros cerrados (terminados o plegados) quedan abajo, en el desplegable `Tableros cerrados n`, con la fecha en que se cerraron, y no se borran. La fila `Cover`, al final del grupo, es el interruptor de Cover descrito arriba. En el teléfono, Boards se abre primero en la lista de tableros: cada tablero abierto en una fila con su terminal que lo lleva y lo que viene después. Al pie de la lista, `Boards by hub` abre los tableros agrupados por hub, donde `All boards` devuelve a la lista y `Start a new goal` empieza un objetivo; la lista tiene también su propio `Start a new goal` al pie.

**Un objetivo nuevo** empieza cuando escribes el objetivo y lo envías a un terminal. El agente de ese terminal propone un tablero, y el tablero se crea cuando lo apruebas en el Inbox. El terminal que propuso el tablero es el primero que lo lleva.

Para que aparezcan tableros, el hub necesita una carpeta de documentos (una KB local) abierta cuyo vault tenga `projects/<proyecto>/boards/<tablero>/board.md`. La carpeta de documentos se configura en la pantalla Documents de la barra de iconos (en el teléfono, `Ajustes › Funciones básicas › Documentos`); si aún no hay ninguna, se te pregunta una vez al crear tu primer tablero. Los tableros de una KB prestada no aparecen.

### La lista de tableros

La pantalla `Boards` muestra una fila por cada tablero abierto. Las columnas son `Board` (el título), `Lead · now` (el terminal que lo lleva y lo que está haciendo ahora), `Next` (lo siguiente, en una línea), `Decide`, `Blocked` y `Progress`. Los tableros que ningún terminal lleva (`no lead`) o cuyo terminal no está conectado (`not connected`) van primero, porque en ellos nada avanza hasta que eliges uno. Una fila abre su tablero; los tableros cerrados están en el desplegable de abajo, y `Start a new goal` está al pie. En una pantalla estrecha, cada tablero es una tarjeta propia.

**El número de bloqueadas cuenta solo los bloqueos reales.** El número de bloqueadas del panel Boards y de la lista cuenta las tarjetas que debe liberar una persona o algo externo. Una tarjeta que solo espera a que terminen las anteriores no está bloqueada, sino esperando su turno, y no se cuenta ahí.

### La pantalla del tablero

La primera línea de arriba tiene el título, cuánto está terminado y el menú `⋯` (`New card`, `Edit the goal`, el terminal que lo lleva, `Close the board`).

La pantalla tiene las pestañas `Your turn`, `Flow`, `Board`, `Mocks` y `History` (el móvil tiene las tres primeras). Un tablero se abre en `Your turn`, y después en la pestaña que usaste por última vez en él. `Board` es donde se ordenan las tarjetas.

### La pestaña Flow

**La frase de cabecera** dice cuántos grupos quedan hasta el objetivo, cuántas tarjetas se están haciendo y cuántas esperan por ti. Un tablero sin grupos dice solo las dos últimas.

**Tu turno** lista, una tarjeta cada una, lo que espera por ti: una decisión, un bloqueo que solo tú puedes liberar, una tarea escrita como tuya, una orden que espera a que la inicies y un boceto que aún no has mirado. Cada tarjeta dice en palabras sencillas qué es y, tras `Frees:`, qué sigue cuando te ocupes de ella. Púlsala y se abre el lugar adecuado: una decisión o un bloqueo abre el cajón de la tarjeta, una orden que espera para empezar abre la ventana de reparto, y un boceto abre su visor. El número de la cabecera es el número de tarjetas de esta lista. Un bloqueo que no está en ninguna tarjeta no se cuenta.

**El flujo hacia el objetivo** tiene una banda por cada grupo, con su nombre y una frase. De izquierda a derecha las columnas son `Done`, `Now`, `Next`, `Then` y `Goal`. Done muestra la última tarjeta terminada de cada grupo y `n hechas antes`; Now contiene lo que está en curso, lo que espera por ti y lo que puede empezar ya; Next contiene lo que espera a las tarjetas de Now, y Then lo que viene después; lo que queda más lejos se pliega en `n más después`. Cada tarjeta dice en palabras sencillas qué hace y su estado: `En curso`, `Tu turno`, `Lista para empezar`, o `Waits on` y la tarjeta que espera. Las tarjetas que se esperan unas a otras en círculo lo dicen.

**Solo se dibuja una línea donde una tarjeta abierta bloquea a otra tarjeta abierta**, y siempre va hacia la derecha. Una línea continua es un orden escrito en el tablero; una línea discontinua hacia el objetivo significa que nadie ha decidido aún si el objetivo necesita ese grupo. Los bloqueos ya liberados, de dónde vino una tarjeta y las tarjetas relacionadas no se dibujan; los lees cuando eliges la tarjeta.

**Elige una tarjeta** y solo quedan nítidas las tarjetas anteriores y posteriores a ella; las demás se atenúan. Bajo el flujo aparecen las palabras de la tarjeta: `Why`, `Qué cambia`, `Qué entrega`, `Requiere` (las tarjetas que espera, las liberadas marcadas, y de dónde vino) y `Related`, y `Open card` abre su cajón. Con el teclado, ← y → pasan a la tarjeta que espera y a la que ella bloquea, y ↑ y ↓ a la tarjeta anterior y a la siguiente. Una tarjeta sin palabras sencillas muestra `Aún sin descripción` junto a su título original; no se inventa nada para ella.

Los **bocetos** van bajo el flujo cuando el tablero tiene alguno (ver «Bocetos y chinchetas» más abajo). **Orders not tied to the goal** lista las órdenes que no pertenecen a ningún grupo, cada una con su nombre y una línea. Una orden en borrador o que puede empezar ya tiene `Repartir el trabajo`; una orden que el tablero nombra y aún no tiene archivo dice `Aún no escrita`; las demás dicen cuántas de sus tareas están hechas.

**Historial** muestra, día a día, las tarjetas terminadas y las decisiones que tomaste, cuatro días al principio y más con `More`. Las `n notas` de un día abren las líneas del registro de flujo de ese día. Al final del todo, `Todas las notas por día` despliega todo el registro de flujo con sus filtros: lo que salió de una conversación, investigación, terminales y trabajadores, el repositorio, decisiones, órdenes, la KB y los artefactos. Una línea que se convirtió en tarjeta abre esa tarjeta; `To a card` en una línea que no lo hizo abre una tarjeta nueva con las palabras de la línea ya escritas.

En el teléfono, Tu turno va primero (tres tarjetas, luego `+n`), y debajo cada grupo va de arriba abajo como Now, Next y Then. El orden y las palabras `Waits on` ocupan el lugar de las líneas.

**De dónde salen las palabras sencillas.** Una orden, sus tareas y una tarjeta pueden tener cada una un título corto y cuatro líneas en palabras sencillas: qué hace, por qué, qué cambia cuando termina y qué pasa al siguiente trabajo. Los agentes las escriben al crear una orden o una tarjeta; cuando falta una, la respuesta de la herramienta la nombra en una línea y nada se detiene. Un tablero nombra sus grupos en `board.md`, y una orden dice a qué grupo pertenece. Si el objetivo necesita una orden (`needed`, `not needed` o sin decidir) solo lo fijas tú: el hub lo rechaza venga de cualquier agente, también del terminal que lleva el tablero. La pantalla aún no tiene botón para ello; usa `hubctl board goal-need <order> --to needed|not_needed|undecided`.

### La pestaña Board

La pestaña Board es donde se ordenan las tarjetas. Su barra tiene, desde la izquierda, el selector de qué tarjetas ver, una casilla de búsqueda, `View`, `?` y `New card`. `En el objetivo` son las tarjetas del objetivo, `Órdenes sin relación con el objetivo` las órdenes abiertas sin relación con él (ahí puedes usar `Repartir el trabajo`) y `Terminadas fuera de una orden` las tarjetas que terminaron sin entrar en una orden. Un grupo sin tarjetas no aparece en el selector. La búsqueda recorre todos los grupos por título o número de tarjeta y, si la coincidencia está solo en otro grupo, ofrece ir allí.

Debajo hay cinco columnas.

| Columna | Qué contiene |
|---|---|
| `Research` | Tarjetas que aún se investigan y tarjetas de boceto |
| `Waiting on you` | Tarjetas de decisión que esperan tu decisión |
| `Decided` | Decisiones ya respondidas y órdenes sin empezar |
| `Running · checking` | Tareas en curso o en revisión |
| `Done` | Órdenes, tareas y correcciones terminadas. Empieza plegada en una banda estrecha; púlsala para abrirla |

Los archivos siguen teniendo siete estados; solo la pantalla los agrupa en cinco. Una columna vacía se reduce a una banda estrecha. Cada columna muestra cinco tarjetas, `n más` muestra más y `Ver menos` vuelve a acortarla. Si la tarjeta que eliges está después de la quinta, su columna se despliega sola.

**Cómo leer una tarjeta.** Columnas y tarjetas se distinguen por el tono, sin líneas. Se lee primero el título, luego el estado y después el tipo y el número. Solo la tarjeta que espera tu respuesta tiene fondo azul, con `A la espera de respuesta`. Una tarjeta retenida tiene un borde discontinuo del color de aviso y dice el motivo bajo el título. Una tarjeta que espera a otras anteriores nombra la primera de ellas, `después de <título>`, o `después de <título> y n más`. Hay seis motivos de retención: `prior card`, `decision on hold`, `subscription limit`, `outside integration`, `a person's task` y `conflict review`. Una tarea con condiciones de terminado muestra además cuántas se han comprobado.

**La tarjeta de una orden** contiene sus tareas. Bajo el número de terminadas y una barra muestra hasta dos tareas en curso o retenidas; `Ver todas las tareas` las despliega todas y `Ver menos` las pliega. Las líneas hacia tareas que no se muestran llegan a la tarjeta de la orden. Las tarjetas de investigación y de boceto absorbidas por una orden quedan dentro de ella como evidencia. Las que terminaron sin entrar en una orden quedan en `Terminadas fuera de una orden`, en cuatro grupos: `decided` (a un registro de decisión), `knowledge` (a la base de conocimiento o a un artefacto), `folded` (descartada, con el motivo) y `passed on` (a otro tablero o proyecto). No se borran.

Un tablero cerrado se abre igual, y arriba dice cuándo y cómo se cerró. Cuando otro hub escribe el tablero, su nombre aparece arriba y desde aquí no se puede escribir.

### Elegir qué muestra una tarjeta: View

`View` decide qué muestra la cara de una tarjeta. El cambio se ve en las tarjetas al momento, con la ventana abierta.

![La pestaña Board con la ventana del signo de interrogación abierta: la tarjeta discontinua y los puntos, los seis motivos de retención y las cinco líneas de relación.](/captures/guide/board-marks.webp)

- Elegir de una vez: `None` (solo título y estado), `Recommended` (hasta las tarjetas que retiene; es el valor inicial) y `All` (las ocho).
- Las ocho: cuántas tarjetas retiene, qué la libera, número de evidencias, número de comentarios, quién sigue tras la respuesta y si se leyó, cuántas tarjetas absorbió, etiquetas de tareas de una orden y el número de su orden.
- Bajo la línea: marca de tipo, número y etiqueta del motivo de retención, y el nombre del hito cuando el tablero tiene hitos. Los tres grupos de arriba las dejan encendidas.

Si la elección difiere del valor inicial, el botón `View` lleva un punto. Se guarda para cada tablero en este dispositivo. Lo que apagues sigue legible en el cajón de la tarjeta. Pulsa `?` para ver qué significan las marcas; vuelve a pulsarlo, pulsa Esc o fuera para cerrarlo.

### La pestaña Board en el móvil

En el móvil, las listas `Esperan tu decisión`, `Esperan Publish` e `En curso` están arriba como líneas plegables. Debajo, `View` y `?` abren hojas desde el pie de la pantalla, que se cierran arrastrándolas hacia abajo, pulsando fuera o volviendo atrás. Los botones de columna son una fila que se desliza, y al pulsar uno se va a esa columna. Una columna ocupa el ancho de la pantalla y una vacía escribe su nombre en horizontal. Bajo las columnas están `Cards ended outside an order` y la cinta `Flujo` del registro.

### La ventana de reparto: iniciar una orden

La ventana de reparto muestra las tareas que le quedan a una orden antes de iniciarla. Se abre con `Repartir el trabajo` en una orden bajo Orders not tied to the goal, con una orden que espera para empezar en Tu turno, o con `Publish` en la lista Esperan Publish. Ya no hay una tabla de plan fija.

- **A la izquierda** están las tandas de izquierda a derecha: qué va primero y qué puede ir en paralelo. Cada tarea dice qué hace, quién la hace (`Trabajador n`, o ◆ `Tú` si es una tarea tuya) y los días que puede llevar. Una tarea que espera a otra orden lo dice y no entra en ninguna tanda. Las tareas terminadas no se cuentan.
- **A la derecha** están la estimación de todas las tareas y en qué se basa (las tareas terminadas de la misma capa; con menos de tres, todas las tareas terminadas, y entonces dice que el rango es amplio), cuántas van a la vez y cuántos árboles de trabajo hacen falta, y las cuentas a las que entregarlas, con el uso de 5 horas de cada una. Tú eliges la cuenta; la primera elección es una sugerencia, la menos usada. Los árboles de trabajo se crean solo cuando pulsas `Start`, y solo se fusiona lo que pasó sus pruebas.
- **`Start`** es el único botón. Para una orden en borrador, la ventana muestra primero la confirmación de publicación y las tarjetas que se pliegan en la orden; al pulsar `Start` se publica y se envía al terminal que lleva el tablero una petición para que proponga el reparto del trabajo, con la cuenta que elegiste. Publicar pasa el estado de la orden de `draft` a `planned` (una línea, un commit), pliega en ella como evidencia plegada las tarjetas abiertas de investigación, hecho, boceto, especificación y corrección ligadas a la orden (no se borra nada; las tarjetas de decisión no se pliegan), y anota la estimación en la tarjeta de la orden. Para una orden ya publicada, `Start` solo envía la petición.
- Cuando el tablero no tiene terminal que lo lleve, la ventana ofrece un terminal para elegir y `Lead` en lugar de `Start`. Cuando el hub rechaza la petición, su motivo se queda en la ventana. Cuando la orden se publicó pero la petición no salió, la ventana lo dice y `Send again` envía solo la petición. `Later` no cambia nada. En el tablero de otro hub, la ventana es de solo lectura.

El reparto del trabajo, los árboles de trabajo y la fusión los ejecutas tú; la ventana solo pide al terminal que lleva el tablero que los proponga.

### Tarjetas y líneas de relación

Pulsa una tarjeta y se abre su cajón junto al tablero. Tiene el tipo y el estado, de dónde se leyó (`Read from`), `Now`, el recuadro del bloqueo (`Why`, `Since`, `Freed when`, `Who can free it`, `Meanwhile`), `Relations` (las tarjetas que la bloquean, las que ella bloquea, las relacionadas y sus estados — todas las relaciones, también las ya liberadas), `Chain to done` y `Free first`, la evidencia en el orden en que se acumuló, los adjuntos y los comentarios. La tarjeta de una tarea de orden muestra además lo que hay que hacer (`To do`), cómo comprobarlo (`How to check`) y su `Layer`.

**La pestaña Board dibuja solo las líneas que siguen bloqueando.** Señala una tarjeta y, un momento después, aparecen sus líneas; púlsala para fijarlas (en el teléfono, solo al pulsar). Son las tarjetas que la bloquean y la cadena anterior (más tenue desde el segundo eslabón), las que ella bloquea y las relacionadas. Solo una línea que bloquea lleva palabra, `holds`; los demás tipos se distinguen por el color y la leyenda. Una relación ya liberada (`freed`) no se dibuja: la encuentras en `Relations` de la tarjeta y en las palabras de la tarjeta en la pestaña Flow.

### Escribir en un tablero

Desde el cajón de la tarjeta y la parte de arriba del tablero puedes:

- **Responder una decisión.** En `Your answer` de una tarjeta de decisión, elige una opción (la que recomienda un agente lleva `recommended`), añade tus palabras si quieres y pulsa `Answer`. La respuesta va al archivo donde está la decisión (la tarjeta de decisión del tablero o el `decisions_needed` de la orden), y la tarjeta guarda una línea de evidencia con la respuesta. El registro de decisión (DEC) no lo escribe el hub: lo escribe la sesión del proyecto a partir de la respuesta. Una tarjeta respondida dice en una línea quién sigue con ella y cuándo.
- **Comentar o añadir evidencia.** `Comment`, o `Add evidence` para guardarlo como evidencia. Se añaden al final, así que no se rechazan aunque alguien haya cambiado la tarjeta mientras tanto.
- **Mover o terminar una tarjeta.** En `Change the card`, `Move to` y luego `Move`, o `End as` y luego `End`. Solo se ofrecen las columnas y finales que la tarjeta admite. A `Done` solo puede ir una orden, una tarea o una tarjeta de corrección sin nada abierto antes ni bloqueo propio; cuando queda algo, el hub lo nombra. Tarjetas como investigaciones y bocetos nunca van a `Done` y terminan solo con uno de los finales.
- **Crear una tarjeta.** `New card`, arriba: elige `Kind`, `Column`, `Title`, `First evidence` y `Relation`, y pulsa `Make the card`.
- **Cerrar el tablero.** `Close the board`, y luego `Close as done` o `Fold the board` (plegarlo necesita un motivo). Cerrar como terminado se rechaza mientras queden tarjetas abiertas, y se nombran esas tarjetas. Un tablero cerrado es solo de lectura.

Una tarjeta leída de una orden o de un registro de decisión guarda su estado en ese archivo, así que no se puede mover ni terminar en el tablero; el estado de una tarea de orden lo escribe en el archivo de la orden la sesión que la lleva. Aun así puedes responder y comentar en esas tarjetas. Si una tarjeta cambió después de que la leíste, la escritura se rechaza y aparece `Read again`: léela otra vez y vuelve a hacerlo sobre lo que dice ahora. Unir dos decisiones en una, y dividir o unir tableros, no están en la pantalla; usa `hubctl board` en un terminal (`hubctl board help`).

Solo el hub de casa del tablero (`home` en `board.md`) lo escribe. Cada cambio es un archivo en un commit, de `<persona>@<hub>`. El hub solo hace commit; subirlo al repositorio remoto lo hace el traspaso de la sesión.

### Bocetos y chinchetas

**La lista de bocetos** de la pestaña Flow muestra los bocetos del tablero con una vista previa, el título, la versión y el estado, cuatro al principio y el resto con `Ver todo`. Su cabecera cuenta cada estado. Los estados son `To see` (aún sin abrir), `Commented`, `Seen` (abierto, sin comentario y sin aceptar) y `Accepted`, y van en ese orden. To see es también una línea en Tu turno, contada una vez; Seen sale de Tu turno y se queda en la lista. Un tablero sin bocetos no tiene lista.

**Los bocetos se unen solos a su tarjeta.** Cuando un agente publica un boceto y nombra el tablero y la tarjeta, esa versión se adjunta a la tarjeta, y sus versiones siguientes la siguen sin volver a nombrarla. Cuando el agente no nombra ninguna tarjeta, la herramienta lo dice en una línea y el boceto se publica igualmente. Los bocetos que no están en ninguna tarjeta se reúnen bajo `n bocetos no están en ninguna tarjeta`, solo los del proyecto del tablero; `Pick a card` te deja elegir el boceto por su vista previa y la tarjeta por su título sencillo, y luego `Ponerlo en esta tarjeta`. Los bocetos cuyo proyecto no se conoce solo aparecen dentro de `Ver todo`.

**El visor.** Pulsa un boceto y se abre con sus chinchetas al lado; una chincheta y su hilo se señalan mutuamente. Elige la versión y el ancho (1280, 768, 390) arriba. `Place a pin` y luego un punto pone una chincheta ahí, y `Pin on the whole version` pone una en toda la versión. `−` y `+` reducen y amplían el boceto, el número entre ellos lo muestra a su tamaño real y el botón que los sigue lo ajusta de nuevo a su sitio; en un trackpad, dos dedos sobre el boceto hacen lo mismo. Un boceto más grande que su sitio se desplaza dentro de él. Las chinchetas se pegan al contenido del boceto, así que siguen en su sitio cuando cambias el ancho, amplías o te desplazas. Una versión que abres mientras está To see pasa a Seen.

**Envía tus comentarios de una vez.** Una chincheta nueva, una edición y una respuesta esperan como `aún sin enviar`, y aún puedes cambiarlas o borrarlas. `Enviar n comentarios` los envía juntos al terminal que hizo el boceto, o al terminal que lleva el tablero cuando ese está cerrado; si no hay ninguno, se quedan en el tablero. Una línea dice adónde fueron. Una chincheta con comentarios sin enviar te pide enviarlos antes de cerrarla. Las chinchetas puestas antes de 1.0.0-beta.29 cuentan como enviadas. Las chinchetas puestas desde una app más antigua sin el botón de enviar se muestran en el acto, como antes, y no van a ningún terminal.

**`Accept`** es solo tuyo; el hub lo rechaza si lo pide un agente. Cuando llega una versión nueva después de que aceptaras, el boceto vuelve a To see, y la versión aceptada queda en el registro.

`Reply` responde en el hilo de una chincheta, y `To a fix card` crea una tarjeta para corregir lo que dice la chincheta; el hilo guarda un enlace a esa tarjeta. Solo quien puso una chincheta puede editarla o borrarla; cualquiera puede usar `Close the pin` o `Reopen`. Las chinchetas cerradas se ven atenuadas y se pliegan bajo `Closed pins n`. Desde el cajón de la tarjeta, `Pins n` junto a una versión adjunta abre el mismo visor. En el teléfono la lista tiene un boceto por fila y el visor llena la pantalla. Comparar una versión lado a lado con la anterior, y poner una chincheta con una pulsación larga en el teléfono, aún no existen.

### El terminal que lleva un tablero

La línea al pie del tablero muestra el nombre del terminal que lo lleva, su alias en el hub (púlsalo para copiarlo), un punto de estado y si está trabajando. `Cambiar el terminal a cargo`, en el menú `⋯` del tablero (`Conectar un terminal` si no hay ninguno), abre un cajón donde puedes elegir un terminal abierto, hacer que deje de llevarlo o pulsar `Open terminal` para abrir el terminal que lo lleva. En un teléfono, `Lead`, arriba en el tablero, muestra lo mismo, y eliges con `Change ▾` (`Pick ▾`). Un terminal que no está conectado se queda arriba de la lista como `not connected`. Si no te sirve ningún terminal abierto, elige `Folder` y `Agent` en `Or open one here`, en la misma ventana, y pulsa `Open and lead`: el hub abre un terminal con ese agente y, cuando el agente se conecta al hub, ese terminal pasa a llevar el tablero, y su primera línea le pide que lea el tablero. La elección se guarda en `board.md` como `lead:`.

El hub decide lo que puede y no puede hacer el terminal que lleva el tablero.

- Cuando su agente crea una tarjeta, plantea una tarjeta de decisión, mueve una tarjeta, añade un bloqueo o una relación, o termina una tarjeta como conocimiento, se escribe en el tablero en el acto, por `highfive`. Pero quitar o tapar un bloqueo que te espera a ti o a una decisión aplazada, terminar como conocimiento una decisión que no has respondido o una tarjeta con ese bloqueo, mover a otra columna una decisión que espera tu respuesta, y quitar una espera sobre tu propia tarea o sobre una decisión abierta, directa o a través de otra tarjeta (o terminar esa tarjeta mientras otras la esperan), esperan tu aprobación en el Inbox, aunque lo haga su propio terminal. Cuando un agente de otro terminal pide lo mismo, espera tu aprobación en el Inbox. Cualquier agente puede añadir evidencia y comentarios sin aprobación.
- Responder una decisión, unir decisiones, plegar o pasar una tarjeta, publicar una orden, cambiar el estado de una tarea, ejecutar el reparto del trabajo, fusionar, cerrar el tablero, cambiar a otra cuenta del mismo agente, desplegar y elegir el terminal que lleva el tablero son cosas tuyas, y el hub las rechaza las pida quien las pida. Solo la publicación de una orden la hace también Cover, cuando está activado y se cumplen todas las condiciones anteriores (una publicación que pide el terminal que lleva el tablero se rechaza también entonces). Si lo pidió el terminal que lleva el tablero, el hub plantea una tarjeta de decisión «… — for the person» («… — 사람이 할 일» cuando el idioma del hub es el coreano) en `Waiting on you`, y no plantea otra mientras la misma siga abierta. La tarjeta dice en una frase qué hacer y trae el botón que lo hace: `Publish order` para una orden en borrador, y `Move`, `End`, `Merge`, `Make it lead` o `Close as done` cuando el tablero puede hacer lo pedido; la tarjeta termina cuando está hecho. Lo que se hace en otro sitio (fusionar código, desplegar, ejecutar el reparto del trabajo, cambiar de cuenta) dice dónde, y `I did it` o `Not doing it` avisa al terminal que lleva el tablero. Responder una decisión no plantea tarjeta: esa tarjeta de decisión ya te está esperando. Si lo pidió el agente de otro terminal, no se escribe nada.
- Cuando llega a `Waiting on you` una tarjeta de decisión que no creaste tú (la planteó el terminal que lleva el tablero, es una propuesta que aprobaste o es una tarjeta «for the person» del hub), recibes un aviso en el Inbox y una notificación push en el teléfono por esa tarjeta, una vez. Cuando la respondes, o la tarjeta termina o sale de la columna, el aviso se cierra. Las decisiones leídas de una orden no se avisan: las pregunta la sesión que lleva la orden.
- Cuando la cuenta del terminal que lleva el tablero llega a su límite de uso, el hub pone un bloqueo `subscription limit` en la tarjeta que llevaba ese terminal (en una tarjeta leída de una orden, una línea de evidencia en su lugar) y plantea, una vez por tablero, una tarjeta de decisión que pregunta si pasar el trabajo a otro agente. Cuando el límite se libera, el bloqueo se va. Si activaste `Pasar a otro agente` en los ajustes de cuentas, el hub pasa el trabajo a otro agente con un traspaso: en vez de un bloqueo, las tarjetas reciben una línea de evidencia que dice adónde fue el trabajo, y el terminal que lleva el tablero pasa a ser la sesión que lo tomó. El hub nunca cambia por sí solo a otra cuenta del mismo agente.

**Lo que escribes llega al terminal que lleva el tablero.** Cuando respondes una decisión, comentas, mueves una tarjeta o publicas una orden, el hub deja una línea en el buzón del hub de ese terminal. La tarjeta muestra el estado de esa línea: `Sent to <terminal> · not seen yet`, `Seen by <terminal> HH:MM` o `Sent to <terminal> · not connected`. «Seen» significa que el agente del terminal tomó la línea de su buzón, no que una persona mirara el terminal. Si la línea no se ve en 10 minutos, o el terminal no está conectado, o el tablero no tiene ninguno, recibes un aviso en el Inbox y una notificación push; si se ve más tarde, ese aviso se cierra. Una tarjeta nueva no se envía: el terminal la ve en su siguiente lectura del tablero. Las chinchetas solo van cuando pulsas `Enviar n comentarios`.

### El terminal bajo el tablero

En un escritorio o una tableta hay un panel de terminal bajo las columnas. Muestra el terminal que lleva el tablero (`Quien lo lleva`) y lo sigue cuando eliges otro. Empieza como una sola línea: `Desplegar` lo abre, `Plegar` lo pliega, y arrastrar su borde superior cambia su altura. Mientras está abierto, `Ver otra terminal` muestra otro terminal durante un rato; el terminal que lleva el tablero no cambia. Si está abierto y su altura se guardan por tablero en este dispositivo. Abrir o cerrar el cajón de una tarjeta no lo mueve: el terminal queda bajo la lista y el cajón al lado de ambos. Esc cierra el último de los dos que abriste; mientras escribes en el terminal, Esc es del terminal. Cuando no hay terminal que lo lleve o no está conectado, la línea lo dice, con un botón para conectar uno. Cuando corre en un terminal que esta pantalla no puede mostrar, la línea lo dice, sin ese botón. En todos los casos, `Desplegar` lista los terminales abiertos, cada uno con un botón `Mostrar`.

En el teléfono (720 de ancho o menos) hay una sola ficha de terminal bajo el tablero; púlsala para abrir el terminal en una hoja del 85 % del alto de la pantalla. Deslízala hacia abajo, pulsa `Close`, vuelve atrás o pulsa Escape para cerrarla.

### Tableros junto a un terminal

La cabecera de un terminal tiene un botón `Board`; mientras hay tarjetas que esperan por ti dice `Board · Tu turno n`. En el escritorio abre y cierra un cajón a la derecha del terminal, que no compite por espacio con los paneles divididos. El cajón muestra un tablero, así que puedes seguirlo mientras trabajas sin ir a la pantalla del tablero, y no muestra números de tarjeta. De arriba abajo:

- **La cabecera**: el nombre del tablero y un selector de los otros tableros, una marca `Lead` cuando este terminal lo lleva, `Flow` para abrir la pantalla del tablero y `Close`. El tablero que lleva este terminal va primero. En una pestaña dividida en paneles, el cajón sigue el tablero del panel que pulsaste por última vez, y elegir un tablero solo cambia lo que muestra el cajón.
- **Tu turno**: la primera decisión se responde ahí mismo, con sus opciones y `Answer`; esto escribe el mismo registro que responder en el cajón de la tarjeta. Las demás siguen de dos en dos líneas con `n más`. Las órdenes que esperan a que las inicies y los bocetos por ver también están aquí; púlsalos para abrirlos en la pantalla del tablero.
- **Trabajo de esta terminal**: las tarjetas cuya orden o tarjeta nombra a este terminal como quien las hace, cada una con su estado y, tras `then:`, lo que sigue cuando termina. No se adivina nada por quién lleva el tablero; si no hay ninguna, dice `No hay trabajo asignado aquí.`
- **Hacia el objetivo**: una línea por grupo, lo que está ahora y lo que sigue. Púlsala para ver lo que viene después.
- **Otros tableros**: una línea cada uno, con cuántas tarjetas esperan por ti.

Un tablero de otro Mac que no está conectado muestra cuándo se leyó por última vez, y solo puedes leerlo: no tiene `Answer`. En el teléfono, `Boards` en la franja bajo la barra superior de un terminal abre el mismo contenido en una hoja desde abajo.

### De dónde sale un tablero

La fuente de un tablero son archivos del vault; el hub los lee y los indexa en quilt.db. Las pantallas y los agentes leen el índice, y cuando un archivo cambia, la siguiente lectura vuelve a leer solo lo que cambió. El hub revisa los archivos en cada lectura, después de cada escritura y cada 2 minutos aunque nadie pregunte.

- **La carpeta del tablero** `projects/<proyecto>/boards/<tablero>/`: la tarjeta del objetivo `board.md` (con el terminal que lo lleva, `lead`, el hub de casa, `home`, y los grupos, `lanes`), un archivo por tarjeta en `cards/<id>.md` y un registro de flujo por día en `flow/<fecha>.jsonl`. Un registro de flujo tiene un suceso por línea, con sus palabras en `text`. Una línea sin `text` no se muestra como una entrada vacía: se informa como una línea que no se pudo leer.
- **Tarjetas leídas de órdenes**: del `_order.yaml` de las órdenes que lista `board.md` (o a las que apunta una tarjeta), cada entrada de `decisions_needed` se convierte en una tarjeta de decisión (decidida si tiene respuesta) y cada tarea en una tarjeta de tarea. El estado de la tarea decide su columna, `depends_on` se convierte en una relación, y lo que queda fuera de la orden, como el PR de otra orden, aparece como bloqueo `prior card`. El `summary`, `what`, `verify`, `layer`, `hold` (por qué espera) y `unblocked_by` (qué la libera) de la tarea también aparecen en su tarjeta. Una orden puede tener además `plain` (las palabras sencillas), `lane` y `goal_need`, y una tarea `plain` y `owner` (quién la hace; `person` o `사람` marca una tarea tuya).
- **Registros de decisión**: las notas de decisión que nombran el tablero y sus tarjetas se convierten en tarjetas decididas. Una decisión sustituida queda como `superseded` y se enlaza con la nueva.
- **Traspasos**: en el traspaso más reciente del proyecto, el blocker de cada elemento en curso se convierte en un bloqueo. Si el elemento nombra una tarjeta o una tarea de una orden, el bloqueo va a esa tarjeta; si no, es un bloqueo de todo el tablero (`From handoffs`). Cuando el elemento sale del traspaso, el bloqueo se va con él.

El estado de una tarjeta leída de una orden o de un registro de decisión vive solo en su archivo original. Aunque el vault tenga un archivo de tarjeta para la misma tarjeta, el estado sigue a la orden o al registro de decisión, y el archivo de tarjeta solo añade evidencia y comentarios. Puedes editar los archivos del vault directamente con un editor; el hub los sigue en la siguiente lectura. Si algún archivo o línea no se puede leer, el tablero se abre con el resto y muestra `n archivos no se pudieron leer`. Abre esa línea para ver cada archivo y el motivo. Una orden que no se pudo leer también aparece ahí, en el tablero que nombra su línea `board`. Un tablero, una orden o una tarjeta escritos antes de los grupos y las palabras sencillas se abren tal cual, con esas partes vacías. Los archivos bajo `kb.never` del nodo KB no se muestran en ninguna pantalla ni a ningún agente.

### Cómo leen y escriben un tablero los agentes

En un hub con una carpeta de documentos (KB) abierta, los agentes leen los tableros con la herramienta `hub_board_read`. Por defecto da un resumen corto. La primera lectura da solo los números, lo que espera por ti y las tarjetas bloqueadas; después, cada lectura da solo las tarjetas que cambiaron desde la anterior, una línea cada una, y una sola línea cuando nada cambió. En la línea de números, `blocked N (in turn T)`, N son todas las tarjetas bloqueadas y T las que de ellas esperan su turno. La línea de una tarjeta bloqueada nombra por su título las tarjetas a las que espera y añade `frees when:` con lo que la libera. Para leer una tarjeta entera (con sus relaciones, su cadena y lo que liberar primero) el agente da `card`; para todo el tablero, `full`. Así, después de vaciar una sesión, un resumen basta para que el agente recupere las decisiones y bloqueos del tablero.

Los agentes añaden evidencia o comentarios a una tarjeta con `hub_board_note`, y piden una tarjeta, una tarjeta de decisión, un movimiento, un bloqueo, una relación, un final como conocimiento, un cambio de palabras sencillas o del grupo de una orden, o un tablero nuevo con `hub_board_propose`. Lo que se escribe en el acto y lo que espera tu aprobación es como en «El terminal que lleva un tablero». Un tablero nuevo siempre espera tu aprobación, aunque lo pida el terminal que lleva el tablero. Un agente adjunta un boceto a una tarjeta dando el tablero y la tarjeta a `hub_artifact_publish`. Con la evidencia dan un resumen de una línea (hasta 140 caracteres) y su fuente (un PR, una decisión o un documento) aparte del texto completo, y el archivo de la tarjeta guarda las tres cosas. La evidencia antigua sin resumen no se cambia, y su primera frase sirve de resumen.

En un terminal ves lo mismo: `hubctl board ls` lista los tableros con sus números, `hubctl board read [<tablero>]` da el resumen, `--card <id>` una tarjeta y `--full` el tablero entero. `hubctl board decide|comment|move|new|end|close|pin|absorb|goal-need|lane|plain|mock` hace lo mismo que las escrituras de la pantalla, y `hubctl board mocks` lista los bocetos de un tablero. Leer tableros requiere el mismo permiso que leer sesiones; otro hub conectado puede leer los tableros de este hub cuando su conexión permite `Boards`, y todavía no puede escribirlos.

## Jobs: ejecutar trabajo según un horario

Las tareas se crean en `Ajustes › Mientras no estás › Tareas programadas`. En cada fila eliges cuándo (un horario o un webhook) y, en el campo does, qué hacer.

- **enviar texto**: envía un prompt a la sesión indicada. Si el destino es un agente predeterminado que todavía no ha arrancado, ese prompt lo arranca.
- **ejecutar un flujo**: ejecuta un flujo publicado. Aparece en Jobs del Overview como `flow <nombre>`, y al pulsarlo vas a ese flujo en la pantalla Flows. Cómo se dibuja y se publica un flujo está en [Flujos y compartir flujos](flows.md). Cover responde los pasos de persona y las aprobaciones de publicación de un flujo solo dentro de los límites descritos arriba, y lo demás te espera, así que no pongas pasos de persona en un flujo que tenga que ejecutarse hasta el final mientras no estás.

## Responder a las propuestas de continuidad de una terminal

Una propuesta del Inbox puede pedir continuar en una conversación nueva la conversación llena de una terminal ([Terminales](terminals.md)). Si HighFive está activado para esa terminal, decide al momento, o tras la espera con la que lo activaste. `high` sigue adelante, `medium` pregunta al juez (si el juez dice que no, HighFive te lo deja a ti con el motivo), y `low` o desactivado te lo dejan a ti.

## Renovación de sesiones y pausa por límite

Con independencia de HighFive, el hub hace dos cosas por su cuenta en todas las sesiones de agente que inicia el propio hub. Los umbrales se cambian en `Ajustes › Agentes y modelos › Continuidad de sesiones`.

- **Renovación.** Si el contexto de una sesión en reposo supera el 70 %, el hub le hace escribir un traspaso y reinicia la sesión con una conversación nueva para que lea ese traspaso y continúe. En la fila de la sesión del Overview aparecen `renewed` y `writing handoff`.
- **Pausa por límite.** Cuando, entre las ventanas de uso, la de 5 horas llega al 90 % o la semanal al 95 %, el hub deja de enviar los turnos que no envía una persona (tareas, pasos de agente de un flujo, decisiones de HighFive, renovaciones) hasta que la ventana se vuelve a abrir. Lo que envías tú no se detiene. Mientras dura la pausa, el Overview muestra una línea `automatic turns paused until …`. Cuánto se ha llenado cada ventana y cuándo se reinicia se ve en `Ajustes › Agentes y modelos › Límites de las cuentas` y en el número al final del panel.

## Modelo auxiliar

En `Ajustes › Agentes y modelos › Modelo de ayuda` eliges el modelo que escribe borradores (borradores de flujos, guía de HighFive, Explicar). También puedes abrir esta sección desde `Modelos y modelo auxiliar…` en la fila de LM Studio del panel Terminals. Puedes elegir una de estas opciones: un modelo local de la máquina del hub (LM Studio, Ollama), un modelo de un servidor SGLang de tu equipo cuya dirección hayas escrito, un modelo de tu cuenta o ninguno. La dirección se escribe en Servidores de modelos, en la misma sección. El modelo auxiliar no decide nada, y no es el juez de HighFive. Lo que envías a un modelo local se queda en esa máquina, lo que envías a un modelo SGLang va a ese servidor, y lo que envías al modelo de una cuenta sale fuera.
