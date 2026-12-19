---
title: Hubs y el agente predeterminado
description: La barra lateral y la pantalla del hub en la consola, los dos lugares de los ajustes, y cómo elegir, nombrar y reiniciar el agente predeterminado.
---

# Hubs y el agente predeterminado

Un hub, junto con sus nodos y su agente predeterminado, es lo que ves como una unidad en la consola. Cada dispositivo ejecuta uno, y puedes tener varios en una misma máquina. La consola se abre en la pantalla del hub, y en la barra lateral solo se despliega como recuadro el hub que estás viendo. El agente predeterminado es la sesión propia del hub, no la de un nodo; está siempre disponible y recibe trabajo.

## La barra lateral

De arriba abajo, está organizada así.

- **Inbox.** Lo que te espera. El número de al lado es la cantidad de cosas que esperan tu decisión ([Inbox](inbox.md)).
- **Terminals.** Las terminales de la máquina donde está esta consola. Si un agente iniciado en una terminal está conectado al hub, aparece debajo una fila **Terminal bridges** ([Terminales](terminals.md)).
- **Hubs.** Los hubs que conoce esta consola. Solo el que estás viendo se despliega como recuadro; los demás son una línea con su nombre y estado. Al pulsar una fila cambias a ese hub. El `+` junto al título (`Connect a hub`) abre la cuarta parada de `This device › Setup`, `Other devices & hubs`, en esa rama. Traer otro dispositivo o el hub de otra máquina se hace siempre en esta parada ([Móviles y dispositivos](phone.md), [Pasar trabajo y conectar hubs](handoffs.md)). `New hub here`, que pone un hub más en esta máquina, está en `This device › Hubs here`, en la paleta de comandos y en una línea dentro de esa parada.
- **Filas de apps.** Al pulsar una fila marcada con `app`, como Claude, Codex o LM Studio, se abre un menú pequeño. `Open <app>` trae esa app al frente cuando estás en la app de escritorio y la app está en esta máquina. En LM Studio, `Models and Helper Model…` lleva a `<hub> settings › Helper model`; en la app de un agente, `Connect Agents…` lleva a Connect agents con ese agente elegido. Quilt no ve las conversaciones dentro de esas apps.
- Al final, **Settings** (**This device** en el móvil y el navegador), el signo de interrogación (**Guide**) y un número de uso (por ejemplo, `5h 59%`). Settings abre la página Setup mientras quede alguna de las cuatro paradas de Setup, y cuando todas están terminadas, la última página que miraste en la ventana de ajustes. Guide muestra qué funciona y qué falta en el hub que estás viendo. El número de uso es el límite de la cuenta del agente que usas ahora; al pulsarlo se abre `<hub> settings › Account limits`.

Dentro del recuadro desplegado del hub están Activity, el agente predeterminado (una fila como `claude-1 · default agent`), **Nodes** (una fila por nodo con su estado), **HighFive**, **Flows** (Beta), **Documents** y las colecciones de documentos. Nodes se pliega con ▾, y los nodos que esperan a una persona o que no pudieron arrancar siguen visibles aunque lo pliegues.

La franja fina de la parte inferior de la pantalla dice cómo está conectada esta consola al hub. A la izquierda, el nombre del hub y las credenciales; a la derecha, volver a cargar (↻), el intervalo de recarga automática (auto refresh, 10 segundos por defecto) y **connection**. La paleta de comandos (⌘K) busca pantallas, ajustes y sesiones por su nombre desde cualquier pantalla. Las teclas numéricas eligen las pestañas de arriba: de ⌘1 a ⌘9 (de Ctrl+1 a Ctrl+9 en Windows · Linux) traen al frente de la primera a la novena pestaña después de la del hub, y ⌘0 (Ctrl+0) abre el Overview del hub de esta máquina, cambiando al hub de esta máquina si se mostraba otro. Funcionan también con el teclado en una terminal, y el shell no las recibe; la disposición del teléfono no tiene estas teclas.

## La pantalla del hub

Se abre al pulsar el nombre de un hub en la barra lateral. Tiene tres pestañas; la app de escritorio no tiene la pestaña Settings, así que allí son dos, Overview y Activity (los ajustes están en una ventana de ajustes aparte).

- **Overview.** Lo que te espera y sus números, las sesiones (el agente predeterminado y las sesiones de los nodos), una línea por nodo, las tareas y lo que ha pasado. En la cabecera están `New terminal`, `Send file…` (cuando hay un hub conectado, [Enviar archivos](files.md)) y `Hand off work`. Cuando hay algo que hacer, arriba aparece una línea que te lleva a ello. Por ejemplo: esta máquina no tiene hub (This machine has no hub yet), hay un hub más nuevo (`update the hub`), el agente predeterminado no pudo arrancar, o se encontró un archivo de instrucciones. Si no hay nada que hacer, no hay línea.
- **Activity.** El registro de lo que ha pasado en este hub. Puedes seguir de principio a fin quién pasó qué a quién.
- **Settings.** Todos los ajustes de este hub (`<hub> settings`). Solo existe en el móvil y el navegador.

![El Overview de un hub: lo que te espera, los agentes predeterminados claude-1 y codex-1, los nodos y sus estados, el trabajo reciente junto con lo que sigue abierto, y las tareas.](/captures/guide/applique.webp)

## Los ajustes están en dos lugares

Los ajustes tienen dos dueños, y por eso dos lugares. El título de la pantalla dice de quién son.

**En la app de escritorio es una sola ventana de ajustes.** En las apps de Mac, Windows y Linux, los dos lugares se reúnen no en la ventana de trabajo sino en una única **ventana de ajustes** aparte. `Settings…` en el menú de la app (⌘,; en Windows y Linux, Ctrl+,) y `Settings` al final de la barra lateral abren esta ventana en Setup mientras Setup no esté terminado, y después, en la última página que miraste. La paleta de comandos y los enlaces de lugar repartidos por las pantallas la abren en su sección. Un enlace dentro de una frase en pantalla lleva el título real de esa sección (por ejemplo, `alpha settings › Default agent` o `This device › Setup`). Abrir los ajustes no toca las pestañas, la barra lateral ni las terminales de la ventana de trabajo, y si la ventana ya está abierta, pasa al frente. La barra lateral de la ventana tiene, de arriba abajo, Search Settings, **Setup**, los cinco apartados de **This device** (Appearance · Copy and links · Notifications · Hubs · Install and update) y los apartados del hub elegido con el selector de la cabecera **Hub**. Al guardar en la ventana de ajustes, la ventana de trabajo vuelve a leer el nuevo valor al instante. En el móvil y el navegador son, como se describe abajo, This device y la pestaña Settings de la pantalla del hub.

**This device**: los de esta consola y esta máquina. En la app de escritorio son los apartados This device de la ventana de ajustes; en el móvil se abre con el engranaje de la barra inferior, y en el navegador, con This device al final de la barra lateral.

| Apartado | Qué hace |
|---|---|
| Setup | Las cuatro paradas hasta empezar a usarlo y su estado ([Primeros pasos](getting-started.md)), y además Skills and plugins ([Skills y plugins](skills.md)) |
| Console | Appearance (tema, fuente de la conversación y tamaño del texto de la pantalla, text size: de 90 a 150 %, toda la pantalla crece en esa proporción y la terminal no la sigue), Copy and paste (las teclas de copiar y pegar, copiar al seleccionar y el tamaño de texto de la terminal solo para este dispositivo, text size; si lo dejas vacío vale `the hub's`, es decir, el tamaño elegido en Terminal look de ese hub), Terminal links (su última línea lleva a Terminal look del hub, donde se eligen la fuente, el tema y el cursor), Notifications. Solo se guardan en esta consola. En la ventana de ajustes del escritorio se reparte en tres apartados: Appearance, Copy and links (Copy and paste y Terminal links) y Notifications |
| Hubs | Hubs here (los hubs que conoce esta consola, añadir un hub a esta máquina con `New hub here` y quitarlo, y `Connect a hub` y `Add a device`, que abren la cuarta parada en esa rama), Connect to a hub (donde pegas un código de conexión que has recibido) |
| Install and update | Pone en marcha, revisa, actualiza, reinicia o detiene el hub de esta máquina ([Instalar, actualizar y revertir](install.md)) |

**`<hub> settings`**: los de ese hub. En la app de escritorio son los apartados de Hub de la ventana de ajustes; en el móvil y el navegador, la pestaña Settings de la pantalla del hub. Lee y escribe el archivo de ajustes del hub (`hub.json`).

| Apartado | Secciones |
|---|---|
| General | This hub (su nombre y su versión; los costes se muestran siempre solo en dólares), Terminal look (tema, fuente, tamaño y margen de la terminal; se guardan en el hub y son iguales en todos los dispositivos; un tamaño de texto para un solo dispositivo, y copiar, pegar y los enlaces, son de cada dispositivo, y la última línea de la sección lleva a `This device › Copy and paste`), Built-in HUD (la línea de estado bajo un agente en una terminal: modo, disposición, elementos y una vista previa), Storage (el espacio que ocupa este hub en su máquina, y `Clear cache…`) |
| Agents and roles | Roles and instructions, Default agent |
| Accounts and models | Account limits (las ventanas de límite de cada cuenta de agente y su hora de reinicio, para toda la cuenta, incluido lo usado fuera de Quilt), This hub's sessions (los tokens, turnos y coste que han usado las sesiones de Quilt en este hub; el coste es una estimación en dólares con precios de la API, no lo que se factura), Accounts (grupos de cuentas, el orden en que las cuentas toman el relevo, las excepciones de cada nodo, los modelos locales a los que recurrir, y añadir una cuenta encontrada en esta máquina), Helper model (el modelo que escribe borradores: flujos, instrucciones de HighFive, Explain) |
| Continuity | Sessions (una conversación llena continúa en otra nueva; los turnos se pausan cerca de un límite de uso), Terminal continuity (la continuidad de los agentes de terminal y el aviso de correo — [Terminales](terminals.md)), Account switches (cada vez que una cuenta tomó el relevo de otra) |
| While you're away | Jobs, HighFive ([HighFive y Jobs](highfive.md)), Flows (cuántos se ejecutan a la vez) |
| Nodes | Nodes, Node kinds, Node jobs |
| Safety | Sends and approval rules, Node approval rules ([Reglas de aprobación](gate-policy.md)) |
| Connections | Incoming: connected here, Received files ([Enviar archivos](files.md)), Outgoing: other hubs, Incoming: reach this one, Hub key |
| Backup | Backup and moving (versiones anteriores de los ajustes, mover a otro hub) |
| Advanced | Settings file (edita el archivo completo con `raw json`) |

**Storage y Clear cache….** Storage, la última sección de General, muestra en tres filas el espacio que ocupa este hub en su máquina. `Database` es `quilt.db`, que guarda los registros, el correo de las terminales y el estado del hub; `Archives` son los registros antiguos que se movieron cuando los registros pasaron de 200 MB (`quilt-archive-<fecha>.db`); `Cache` es lo que se puede borrar (`show` abre sus elementos y por qué algunos se quedan esta vez). `Clear cache…` muestra primero qué borrará, qué moverá a la papelera y adónde, y qué se queda esta vez y por qué; solo `Clear cache` lo hace. Borra las copias de seguridad de actualización más allá de las tres más recientes, los adjuntos recibidos que pasaron su plazo y las cachés del HUD y de las sondas de modelos. Los archivos de archivo no se borran: van a la papelera del sistema, así que puedes recuperarlos (donde el hub no puede usar una papelera, como en Windows, van a `trash/<fecha>/` en la carpeta de inicio del hub). En esta versión los archivos de registro antiguos (`transcript.jsonl`, `terminals.json`, `state.json`) se quedan, para que todavía puedas volver a la versión anterior. `quilt.db`, los ajustes, las claves y los tokens nunca se tocan. Al terminar, una línea dice cuánto se liberó y se vuelven a leer los tamaños. El botón solo aparece en una consola abierta en la máquina de ese hub (el token del operador); el teléfono y las consolas de otras máquinas ven solo los tamaños. Desde una terminal es `hubctl storage` y `hubctl cache clear` (sin `--yes` solo lista).

**De quién son estos ajustes.** La cabecera de los ajustes de un hub dice quién es su dueño y dónde se ejecuta: `<hub> settings · this machine`, o `· on another machine` si es un hub al que llegas desde otro sitio. En ese caso, lo que solo puede cambiar la persona de esa máquina aparece desactivado, con el motivo al lado. La cabecera de This device indica su dueño con una etiqueta, `this machine`.

Cada sección se guarda con el `save` que hay justo debajo de sus campos. No hay un botón en la parte superior que lo guarde todo de una vez. Cada vez que guardas, la versión anterior queda en el hub y puedes restaurarla en Backup and moving. Si cambias un campo que el hub solo lee al arrancar, el botón pasa a ser `save and restart the hub`. Puedes buscar los nombres de las secciones con Search settings, arriba a la izquierda, y con la paleta de comandos.

**Uso.** El número al final de la barra lateral (por ejemplo, `5h 59%`) es la misma lectura que Account limits en el apartado Accounts and models. Si cambias de cuenta (por ejemplo, de tu cuenta personal a la del trabajo para un proyecto del trabajo), al final de la barra solo queda la cuenta que usas ahora, y Account limits muestra, para cada cuenta, las sesiones que la usan y las líneas de los cambios recientes. Una cuenta que ya no usas queda abajo, en `Other accounts seen on this hub` (plegado), con los últimos números leídos, para que veas cuándo se libera su límite. El final de la barra no cambia; lo llena que está la conversación de cada sesión se ve en el anillo de su fila ([Terminales](terminals.md)).

**Añadir una cuenta.** Accounts empieza con `Found on this Mac` (`Found on this computer` en otros sistemas): los agentes con sesión iniciada en la máquina del hub, una fila cada uno con el agente, la cuenta y dónde se guarda su sesión, y `Add` en la fila. No se lee ni se muestra ningún token ni otro secreto, y una consola en otra máquina ve el agente y su estado sin el correo de la cuenta. La sesión de Claude Code se renueva sola en esa máquina y no se puede prestar, así que `Add` muestra dos pasos: 1. ejecuta `claude setup-token` en una terminal de la máquina del hub e inicia sesión en el navegador; 2. pega el token que imprime en `Token`. El hub lo guarda en su carpeta de claves, solo tú puedes leerlo y no se vuelve a mostrar. Para Codex, pon nombre a la cuenta nueva: el hub le crea una carpeta propia, inicias sesión una vez en esa carpeta con la línea que muestra (`CODEX_HOME=… codex login`, con botón para copiar) y pulsas `Look again`; tu propia sesión de Codex queda como estaba. Desde entonces, una sesión de Codex en un nodo local se abre con la primera cuenta lista del grupo. Cuando esa cuenta llega a su límite o su sesión caduca, el Inbox (o HighFive) pregunta si esperar (o volver a iniciar sesión) o pasar el trabajo a otro agente; Quilt no la cambia por sí solo a otra cuenta de Codex. Una sesión de Claude Code en un nodo local funciona igual con las cuentas de Claude del grupo; una cuenta cuyo token se rechaza queda marcada como caducada. Pasar un trabajo a otra cuenta del mismo agente es decisión tuya ([Nodos](pieces.md)). `claude.main` y tus propias terminales siguen siempre con tu propia sesión. Antigravity se encuentra pero queda `used as it is`: su sesión es una sola entrada del llavero que no se puede dividir en cuentas. Si no se encuentra nada, una línea dice por qué (sin sesión iniciada, o solo en el llavero). El JSON y el archivo de token están plegados en `Other ways`.

Los ajustes de un hub conectado solo se abren si esa conexión es Full trust. Si no, alegir ese hub aparece una línea con el motivo en lugar de sus apartados, y los ajustes de ese hub se cambian en su propia máquina.

## El agente predeterminado

El agente predeterminado es uno de `claude.main`, `codex.main` y `antigravity.main`. No arranca a la vez que el hub; lo arranca el primer mensaje que llega a esa sesión. Lo que envías desde la consola, `hubctl send`, el relevo de otra sesión, una tarea o HighFive lo arrancan, así que no hace falta pulsar ningún botón para iniciarlo. Una sesión sin arrancar se muestra como un anillo vacío, y encima del campo de texto aparece "not started yet — the first message starts it". Es un estado normal y no hay nada que arreglar.

Al pulsar la fila del agente predeterminado se abre su pantalla. Las pestañas son Conversation (la conversación), Terminal (la shell del hub y tomar el relevo de la conversación), Handed out (el trabajo que esta sesión ha pasado) y What it is told (las instrucciones que lee esta sesión).

What it is told es una vista previa de solo lectura. Muestra lo que lee cada capa, pero allí no se edita nada: el enlace de la línea `Edited in one place, with Changes and Undo:` bajo su cabecera (`<hub> settings › Roles and instructions`) lleva al único lugar donde se editan las instrucciones, que primero muestra qué cambiaría y lo deshace con Undo.

### Escribir directamente al agente predeterminado: Type to default agent

El agente predeterminado es el agente que retransmite mensajes entre las sesiones de este hub y otros hubs, así que encargarle trabajo directamente desde la pantalla no suele salir bien. Por eso el campo de texto de la pantalla del agente predeterminado está bloqueado al principio, y el trabajo se encarga a los agentes de las terminales.

- **Cuando está bloqueado.** En lugar del campo de texto hay una línea, "Typing to the default agent is off — give work through a terminal", y un enlace `Terminals`. El historial de la conversación, las aprobaciones y el estado se siguen viendo.
- **Abrirlo.** Activa el interruptor `Type to default agent`, en el extremo derecho de la línea de cabecera. Al activarlo, el texto y `@` funcionan como antes; al desactivarlo, se vuelve a bloquear.
- **Solo en este dispositivo.** El estado activado se queda en este dispositivo hasta que lo desactives. Los demás dispositivos (el móvil, otro Mac) empiezan bloqueados.
- **Solo bloquea lo que escribe directamente una persona.** El `hub_send` de otras sesiones, las tareas, los flujos, las respuestas a preguntas y el `Send…` del Inbox llegan al agente predeterminado igual aunque esté bloqueado. Las sesiones de los nodos y las terminales no tienen este interruptor ni se bloquean.

### Elegir y reiniciar el agente predeterminado

En `<hub> settings › Default agent` eliges uno entre Claude Code, Codex y Antigravity. Cada fila muestra si se encontró en esa máquina (si no, aparece desactivada con `not found on <máquina>`), el estado de la sesión y cuál se está ejecutando ahora (`current`, `running now as <sesión>`). Debajo solo aparecen los campos del agente elegido: para Claude Code, el modelo y el effort, working folder, permission mode y launch arguments; para Codex, el modelo y el effort, y MCP tool approval; para Antigravity, el modelo y hub tools.

El hub solo lee qué agente predeterminado activar al arrancar. Por eso, si eliges otro, aparece la franja `Applies after restart.` y el botón es `save and restart the hub`. Hasta entonces, el agente predeterminado actual sigue trabajando. `undo` vuelve al que se está usando. El hub de otra máquina se reinicia en esa máquina.

### Nombre

En pantalla, el agente predeterminado se muestra con un nombre, no con su id de sesión. Si no le pones uno, es el tipo y un número, como `claude-1` o `codex-1`, y el Claude del segundo hub pasa a ser `claude-2`.

- **Cambiarlo.** Pulsa el nombre en la cabecera de la pantalla del agente predeterminado y se convierte en un campo de texto. Enter guarda y Esc cancela. Si lo dejas vacío y guardas, vuelve al nombre automático.
- **Nombres que no se aceptan.** Los de más de 64 caracteres, los que contienen un salto de línea o `/`, y los que ya usa otro agente predeterminado de esta máquina. Se admiten letras de cualquier idioma, como el coreano, y los espacios.
- **Llamarlo.** El nombre también sirve como dirección. En el campo de texto de la pantalla de una sesión, `@claude-1` le pregunta a ese agente predeterminado, y el agente predeterminado de otro hub es `<hub>/<nombre>`.

### Cuando el agente predeterminado no pudo arrancar

Si el programa del agente predeterminado no está en esa máquina o no pudo arrancar, aparece una tarjeta en el Overview. Copia el comando de instalación con `copy the install command`, instálalo y vuelve a arrancarlo con `restart`. Para que lo dirija otro agente que sí está en esa máquina, ve a `Default agent`.

### Cuando el agente predeterminado es Codex o Antigravity

Un hub con Codex como agente predeterminado también puede enviar, preguntar, usar nodos, tareas, el Inbox y HighFive igual que siempre. Lo que solo existe con Claude es el Ask de Documents, la lectura de páginas de PDF, la pestaña Terminal de la pantalla del agente predeterminado y la lectura del uso de la cuenta. Antigravity solo lee servidores MCP desde los ajustes propios de `agy`, así que, para darle las herramientas del hub, añade el servidor quilt a los ajustes de `agy`.

## Añadir y quitar hubs

En `This device › Hubs here` añades hubs a esta máquina (`New hub here`, que también se abre con la paleta de comandos y con una línea dentro de la cuarta parada) y los quitas. No es un paso imprescindible para usar Quilt, así que está fuera de Setup. Los hubs de una misma máquina son hubs distintos, así que sus ajustes, nodos e Inbox van por separado.

- `remove`: detiene el servicio y lo quita de la lista. La carpeta se conserva.
- `delete`: borra también la carpeta. Se pierden los ajustes, las reglas de aprobación, las sesiones, el Inbox, los dispositivos emparejados y el historial de conversaciones, y no se puede deshacer. El panel te recomienda exportar antes los ajustes con `export its settings`.
