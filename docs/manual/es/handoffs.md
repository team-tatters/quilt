---
title: Pasar trabajo y conectar hubs
description: Enviar, preguntar y traspasar entre sesiones, y cómo conectar con tus otras máquinas o con el hub de un colega. Full trust y Send work, los permisos uno por uno, cómo llegan los mensajes y la tarjeta de conexión.
---

# Pasar trabajo y conectar hubs

Las sesiones se pasan trabajo de tres formas: **enviar**, **preguntar** (la respuesta vuelve en la misma llamada) y **traspasar** (quien lo recibe lo cierra con un resultado). Quién pasó qué a quién queda en el registro de principio a fin. Si conectas otro hub (tu otra máquina o la de un colega), también pasas trabajo a sus sesiones de la misma forma. Entre hubs, uno busca y lo pide, y la conexión se hace cuando la persona del otro lado comprueba los mismos cuatro dígitos y lo permite.

## Pasar trabajo entre sesiones

- **Hablarle al agente de una terminal.** Si le dices un trabajo a un agente conectado por el puente de terminal, ese agente usa las herramientas del hub (`hub_send`) para enviar, preguntar o traspasar trabajo a otras sesiones. El campo de texto del agente predeterminado está bloqueado al principio, así que el trabajo se da por una terminal ([Hubs y el agente predeterminado](appliques.md)).
- **Preguntar con @nombre.** En el campo de texto de la pantalla de una sesión, escribe `@codex-1 …` para preguntarle a esa sesión. Las sesiones de un hub conectado son `@<hub>/<nombre>`.
- **Send… en el Inbox.** Elige entre las sesiones de este hub y de los hubs conectados, y envía un mensaje o una pregunta. `Hand off work`, en el Summary, abre el mismo panel.
- **Repartir entre varias terminales.** Para un trabajo grande, el agente de una terminal pasa a ser el constructor y sube una propuesta de reparto, y una persona la revisa y la ejecuta ([Repartir el trabajo](work-split.md)).

El trabajo que pasa una sesión se reúne en la pestaña **Handed out** y en la lista sent de la pantalla de esa sesión, y el Summary cuenta lo que aún no se ha cerrado como `open handoffs`. Las filas que se pasaron las sesiones entre ellas están tras el chip **Agents** del Inbox, y el trabajo abierto dice hasta dónde ha llegado ([Inbox](inbox.md)).

**Explain: verlo antes de traspasar.** En todos los lugares donde sacas trabajo, a la izquierda del botón principal está `Explain`. Al pulsarlo, estima de antemano lo que hará ese trabajo en cinco apartados (What you need to do, What will happen, What will change, What may ask you, Risks and unknowns). Los hechos que conoce el hub y las suposiciones del modelo se marcan por separado, y no se ejecuta nada.

## Conectar un hub con otro

### Primero: abrir este hub

Para que un hub pueda llegar a otro, los dos hubs tienen que escuchar en la red privada. Si pulsas `dejar entrar a otros dispositivos` en el grupo Otros dispositivos de `Ajustes › Instalación, actualización y copia`, el hub escucha en la dirección de Tailscale de esta máquina y se reinicia una vez. Para una máquina sin Tailscale, y para Reach, que cambia cómo se llega al hub, consulta [Móviles y dispositivos](phone.md).

### Buscar, elegir, pedir y obtener permiso

Abre la cuarta parada de `Ajustes › Inicio`, **Otros dispositivos y hubs**, y elige `Conectar otro hub`. Todas las entradas para conectar abren esta misma parada con esa rama ya elegida. Las entradas son `Conectar un hub` en la paleta de comandos, el `+` del panel Hubs, el mismo botón en la cabecera de `Ajustes › Dispositivos y otros hubs › Hubs que abre esta app` y de `Ajustes › Dispositivos y otros hubs`, `Ajustes › Dispositivos y otros hubs › Conectar a un hub` y conexión en la franja inferior de la pantalla. Cuando abres la parada desde uno de esos sitios, su cabecera dice `Setup · estación 4 de 4 · abierto desde <ese lugar>`, y el botón para volver (`Volver a <ese lugar>`) te devuelve a ese lugar. La pantalla tiene cuatro pasos: Buscar, Comprobar quién, Permisos y Probar. Lo que ya está conectado está en `Ajustes › Dispositivos y otros hubs › Otros hubs`. En el móvil no se puede elegir esta rama; conecta desde una máquina que tenga un hub.

1. **Buscar.** El hub pregunta a las máquinas de la red privada si Quilt responde. Cada fila muestra la máquina, el sistema operativo, la versión de Quilt y, o bien un botón `Elegir`, o bien un estado (`Ya conectado`, `Sin Quilt`, `Desconectado`, `Otra clave`). Si la red no es Tailscale, escribe las direcciones en `Direcciones donde buscar`, bajo `Avanzado — una dirección que no aparece · un hub sin la app · un código de conexión`.
2. **Elegir.** Pulsa `Elegir`, comprueba de qué hub se trata y pulsa `Siguiente`. Luego elige de quién es esa máquina (`Mío` o `De otra persona`) y, bajo `¿Cuánto?`, qué permitir.
   - **Todo en ambos sentidos**: cada lado lee las sesiones, el Inbox y el registro del otro, el trabajo enviado se ejecuta al instante, y usa las terminales, los archivos, los nodos y los ajustes. La máquina de otra persona no recibe nodos ni ajustes.
   - **Solo enviar trabajo**: cada lado solo puede pasar trabajo a las sesiones del otro, y ese trabajo espera en el Inbox del otro lado hasta que lo dejen pasar. No hay pantallas ni terminales.
3. **Pedir.** Al pulsar `Preguntar a <el otro>`, aparecen cuatro dígitos y el tiempo que queda. La petición entra en el Inbox del otro hub, y llega una notificación push a los móviles emparejados con ese hub.
4. **Permitir.** La persona del otro lado ve en esa fila de su Inbox quién lo pide, qué se permite en cada dirección y los cuatro dígitos. Si los dígitos son los mismos que en la pantalla de este lado, pulsa `Permitir`. La pantalla de este lado cambia a `Conectado con <el otro>`. Si pulsa `Decir que no`, o nadie responde en 10 minutos, no cambia nada. Entonces la ventana de este lado muestra lo que puede hacer cada lado. Los botones son `Abrir <el otro>` (o `Hecho` cuando no hay pantalla que abrir) y `Conectar otro`. Lo permitido se cambia más tarde, en la tarjeta del hub.

![Conectar otro hub con Send work, ask first: cada lado solo puede pasar trabajo a las sesiones del otro, y ese trabajo espera en el Inbox hasta que se le deja pasar.](/captures/guide/handoffs.webp)

Aunque sean máquinas tuyas, no se conectan sin el permiso del otro lado. No todas las máquinas que aparecen con el mismo usuario de Tailscale son tuyas. Esta petición no la decide por ti ni un agente ni HighFive.

### ¿Tu máquina o la de otra persona?

Si eliges `De otra persona`, la opción cambia a Solo enviar trabajo. Si vas a dar las terminales de esta máquina a la máquina de otra persona, aparece una advertencia una vez. Significa que cualquiera que use esa máquina podrá abrir una shell en esta y ejecutar cualquier cosa como tú. Tienes que confirmarlo pulsando `dar a <el otro> los terminales de esta máquina` para poder pedirlo. Cada hub guarda la marca `De otra persona` solo en su lado.

### Elegir elemento por elemento

Si eliges `Elegir uno a uno`, activas y desactivas los elementos uno a uno para cada dirección (del otro → a este, de este lado → al otro). Los elementos empiezan como los dejó la opción elegida antes.

| Grupo | Elemento | Significado |
|---|---|---|
| Read | sessions | La lista de sesiones del otro y su estado |
| | Inbox | Lo que espera entre los dos hubs |
| | activity | La salida y el historial de conversaciones |
| Write | send work | Pasar trabajo: `No se acepta`, `Espera en la bandeja de entrada` (hasta que lo dejen pasar), `Se ejecuta al momento` (se ejecuta enseguida) |
| | terminals | La shell de esa máquina |
| | files | Enviar archivos a esa máquina. Los archivos que envía otra persona esperan en el Inbox ([Enviar archivos](files.md)) |
| | nodes | Crear, cambiar y ejecutar nodos, incluidas las decisiones del Inbox |
| | settings | Los ajustes |

La máquina de otra persona no recibe nodes ni settings de esta máquina, y esos dos campos están bloqueados y muestran el motivo. Ampliar lo que el otro puede hacer en este lado le corresponde a la persona de este lado, así que desde la pantalla del otro lado solo se puede reducir.

## Después de conectar

El hub conectado entra como una fila en el panel Hubs, y aparece como **tarjeta de conexión** en `Ajustes › Dispositivos y otros hubs › Otros hubs`. La tarjeta dice cuándo y por qué vía (la misma máquina, Tailscale directo o por relé) se conectó, y tiene dos frases: "de este lado → al otro" y "del otro → a este".

- `Cambiar permisos…` cambia los permisos. Lo que este lado puede hacer en el otro solo se puede reducir; ampliarlo lo hace la persona del otro lado.
- `Desconectar…` pregunta una vez y borra, en los dos hubs, el token del otro y su lugar en el panel Hubs.

**Cuando cambia una dirección.** Los hubs conectados se reconocen por sus claves. Cada vez que se saludan, intercambian las direcciones en las que se les puede llegar. Cuando uno cambia su perfil de red en Reach, comunica su nueva dirección a los hubs conectados al momento. Un hub que no se encuentra en ninguna dirección se queda en su tarjeta con su dirección antigua. Escribe la nueva dirección en esa tarjeta y pulsa `Usar esta dirección`. Entonces el hub pregunta al hub que alcanzó las direcciones actuales de los demás hubs conectados y arregla también las conexiones perdidas. Si hay dos o más perdidos, una línea encima de las tarjetas lo dice; basta con arreglar uno. Una dirección que responde con otra clave no se acepta.

**Un hub conectado con Send work.** Como no se abren sus pantallas, su fila en el panel Hubs lleva `sends work only` y no se abre al pulsarla. El trabajo se envía desde el final de la lista `Send…` del Inbox (`<hub>/<sesión> · sends work only`). El trabajo se ejecuta cuando la persona de ese lado lo deja pasar, o cuando lo hace su Cover: eso solo ocurre si eligió que Cover acepte lo que envían las máquinas de otras personas ([HighFive y Jobs](highfive.md)). Cuando llega la respuesta, aparece en For you de este lado. Si lo rechaza, se cierra con su nota; si no llega en un día, se cierra como cancelado.

## Por dónde llega un mensaje

Adónde va el trabajo enviado a una terminal de un hub conectado depende de si esa terminal está abierta a otros hubs.

- **Terminales abiertas y cerradas.** En la edición del tema (topic) de la cabecera de la terminal está el interruptor `Mostrar en el Inbox de otros hubs`. Si lo activas, los otros hubs ven esa terminal con su proyecto y su tema, y lo que envían llega a esa terminal. Si lo desactivas (por defecto), los otros hubs solo ven su nombre como `closed`, y el trabajo enviado espera a una persona en el Inbox de este lado (`held`). La persona lo deja pasar a esa terminal o a otra sesión con `Let in`, o lo rechaza con `Refuse…`. Cover nunca deja pasar lo que otra persona envía a una terminal cerrada.
- **Entre tus máquinas, directo.** Lo que llega de otra máquina tuya conectada con Full trust entra directamente, incluso en una terminal cerrada.
- **Enviar a la persona.** `<hub> — its person` en `Send…`, o el `hub_send` de un agente (con destino `<hub>/person`), no va a una sesión sino a la persona de ese hub. Aparece como una fila `message` en el Inbox del lado que recibe, y no entra en ninguna sesión hasta que esa persona elige entre `Done` (leído; el trabajo del lado que envía se cierra), `Reply…` (la respuesta va al lado que envía) y `Hand to a terminal…` (lo pasa a una terminal de ese lado).
- **Hasta dónde ha llegado.** En el chip Agents del Inbox del lado que envía, el trabajo abierto dice dónde está ahora con frases como `on its way to <hub>`, `waits for the person on <hub>` o `delivered, not answered yet` ([Inbox](inbox.md)). Si el hub del otro lado lo rechaza, llega con el motivo al Inbox y como notificación.

## Un hub sin app, con un código

Un servidor Linux sin pantalla o un hub de Windows puesto en marcha con `install.ps1` no tienen pantalla para recibir la petición. Estos hubs se conectan pegando un código en `Hub sin la app`, dentro del plegable `Avanzado — una dirección que no aparece · un hub sin la app · un código de conexión`, al final de la pantalla Connect.

| Hub | En ese lado | Código |
|---|---|---|
| Servidor Linux | `bin/hubctl pair code <este hub>` después de `bin/hub init` | El código impreso, en el campo de este lado |
| Hub de Windows | `install.ps1 -Device <este hub>` | El código que imprime el script, en el campo de este lado |

Un código de conexión funciona una vez, en un plazo de 10 minutos. Entre los dispositivos y el hub se usa TLS 1.3, y el intercambio de claves es X25519MLKEM768, que añade un método resistente a la computación cuántica.
