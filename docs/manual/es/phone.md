---
title: Móviles y dispositivos
description: Cómo emparejar las apps de iPhone y Android con el hub, aprobar desde las notificaciones push y conectar un Mac o un PC que solo tiene la app. Los permisos de cada dispositivo.
---

# Móviles y dispositivos

Un móvil es una pantalla que muestra las sesiones, el Inbox y las terminales del hub con el que está emparejado. Aunque tengas la app cerrada, las aprobaciones y preguntas llegan como notificaciones push, y decides con el pulgar al pulsar la notificación. Un Mac, un PC con Windows o un PC con Linux que solo ejecuta la app, sin hub, también es un **dispositivo** que se conecta del mismo modo al hub de otra máquina. Un dispositivo se conecta con un QR o un enlace de un solo uso y, una vez conectado, usa su propio token, sin contraseña.

## Conseguir la app

- **iPhone.** Se consigue con TestFlight. Acepta la invitación en la app TestFlight e instálala; en la pantalla de inicio aparece como Quilt (en App Store Connect se llama Quilt Agent Hub).
- **Android.** Pasa el archivo APK firmado al móvil y ábrelo (Android 10 o posterior). Si Android pregunta si permites instalar aplicaciones desconocidas, permítelo. Para una versión nueva, instala encima un APK firmado con la misma clave y se conservan el emparejamiento y los ajustes.
- Instala también Tailscale en el móvil e inicia sesión.

## La primera vez que lo abres

Una app de móvil que aún no está conectada a un hub se abre en su propia primera pantalla. Dice primero que la app es un mando a distancia de Quilt en tu ordenador y que por sí sola no hace nada: necesita la app de Quilt en marcha en un ordenador de escritorio (Mac, Windows o Linux), y el móvil conectado a ella. Después vienen tres pasos.

1. Instala y abre Quilt en el ordenador de escritorio donde funcionan tus agentes.
2. En esa máquina, abre `Añadir un dispositivo`. Muestra un QR.
3. Apunta la app de cámara del móvil al QR. Quilt se abre y pregunta qué hub es antes de conectar. También vale un enlace enviado desde el Mac y abierto en el móvil.

La app no tiene escáner de QR propio. Cuando la app de cámara lee el QR, Quilt se abre con un enlace `quilt://`, y la app pregunta qué hub es antes de conectarse (ver «Emparejar un móvil» más abajo). Si se abre con un enlace, va directo a esa pregunta, sin pasar por la primera pantalla.

Antes de conectarlo, el menú ≡ contiene Terminals, Inbox, `Aún no hay hubs` y Ajustes. Las pantallas Terminals e Inbox dicen cada una en una frase qué mostrarán una vez conectado, y cada una tiene un botón `Conectar a un hub` que vuelve a la primera pantalla. `no hub`, en el centro de la barra superior, también abre la primera pantalla. La primera pantalla dice además que, para llegar al Mac fuera de casa, el Mac y el móvil necesitan Tailscale con la sesión iniciada en la misma cuenta, y muestra `Obtener Tailscale`. También avisa sobre usar solo la misma Wi-Fi. Si no puedes apuntar la cámara al QR, abre `Avanzado — pegar un enlace` y pega el enlace copiado en la máquina del hub. `Ajustes › Dispositivos y otros hubs › Conectar a un hub`, en Ajustes, es el mismo lugar.

Cuando un enlace no conecta, una frase dice qué corregir y las palabras del propio hub quedan plegadas debajo, en `the hub's words`.

- No es un enlace completo: vuelve a copiarlo entero desde la máquina del hub.
- Ya usado o caducado: un QR y su enlace funcionan una vez, en un plazo de 10 minutos. Crea un QR nuevo en la máquina del hub.
- El hub no respondió: comprueba que su máquina esté despierta y que el móvil esté en la misma red (o en Tailscale).

### Vista previa: echar un vistazo sin hub

`Look around`, al pie de la primera pantalla, muestra Inbox · Home · Terminals con datos inventados que trae la app. Cada pantalla tiene arriba una franja «Vista previa — no es un hub real», y los botones que decidirían algo, como Approve, están desactivados y dicen por qué. La vista previa no envía nada a ningún hub ni a la red. `Leave preview` vuelve a la primera pantalla.

### Reconectar

Cuando el hub ya no acepta un móvil que estuvo conectado (se quitó el dispositivo en la máquina del hub o caducó su token), el móvil muestra **Reconectar**, no la primera pantalla: qué hub era y una frase sobre qué no funciona. Crea un QR nuevo en ese hub (`Añadir un dispositivo`) y vuelve a conectarte. `Conectar a otro hub` olvida este hub y va a la primera pantalla. Cuando el hub solo deja de responder un rato (el Mac se durmió, cambió la red), la conexión sigue, y el aviso bajo la barra superior con `reintentar` es el camino.

## Primero: que el hub acepte otros dispositivos

En la máquina del hub, pulsa `Permitir otros dispositivos` en el grupo Otros dispositivos de `Ajustes › Instalación, actualización y copia`. El hub escucha en la dirección de Tailscale de esta máquina y se reinicia una vez. Si activaste `Permitir otros dispositivos` en la primera instalación, este paso ya está hecho.

**Una máquina sin Tailscale.** `Permitir otros dispositivos` propone la dirección de red privada de esta máquina (por ejemplo `192.168.0.12:7788`) en lugar de una de Tailscale, con un aviso de que cualquiera en esa red puede llegar a este puerto. Pasa lo mismo en una wifi pública, como la de una cafetería o un hotel. Aun así, un dispositivo necesita un QR o un enlace creado aquí para entrar. Si tampoco hay dirección de red privada, no puedes permitir otros dispositivos, y la pantalla dice por qué. Lo más seguro es instalar Tailscale.

### Elegir cómo se llega: Reach

`Choose how it is reached…`, en `Ajustes › Red`, abre la ventana Reach.

1. **Find** muestra la dirección en la que escucha ahora y el perfil de red en uso. `Scan` solo lee las direcciones de esta máquina y no escribe nada.
2. **Choose** pone Tailscale primero, como recomendado. Las direcciones IPv4 y los nombres DNS solo aparecen con `Also offer IPv4 addresses and DNS names` activado, y al elegir uno se añade un aviso de quién puede llegar a ese puerto. Marca `I understand who can reach this port` para seguir. Los perfiles guardados antes están en `Saved profiles`.
3. **Changes** muestra cada ajuste que cambia, ahora y después, uno al lado del otro.
4. La forma elegida se guarda como perfil de red y se usa al momento. El hub mueve su dirección de escucha sin reiniciarse y comunica su nueva dirección a los hubs conectados. `Undo`, en **Check**, vuelve al perfil que se usaba antes.

Guarda como perfiles los sitios entre los que te mueves, como la LAN de casa, la tailnet A y la tailnet B; al cambiar, elige uno en Reach. Un perfil solo cambia cuando una persona lo elige. También puedes editar `hub.network_profiles` directamente en el archivo de ajustes.

## Emparejar un móvil

1. En la máquina del hub, abre **Añadir un dispositivo**. La misma parada se abre desde cualquiera de estos sitios: `Ajustes › Dispositivos y otros hubs › Hubs que abre esta app`, la cabecera de `Ajustes › Dispositivos y otros hubs`, la paleta de comandos o la parada Otros dispositivos y hubs de `Ajustes › Inicio`. Abierta desde uno de ellos, su cabecera dice desde dónde (`opened from …`) y el botón de volver lleva allí. Mientras el hub aún no acepta otros dispositivos, va primero un paso de **Red**: tres párrafos sobre qué es Tailscale y por qué hace falta, y luego el camino a elegir. `Use Tailscale` marca tres cosas según su estado real: instalado en el Mac, sesión iniciada y el móvil visible en la misma tailnet. Las vuelve a leer al volver a la app, y `Continuar` se activa cuando el Mac está en la tailnet. `Solo la misma Wi-Fi` dice que el móvil no llegará al Mac fuera de casa y avisa de las Wi-Fi públicas; marcas el aviso para seguir. Un hub que ya acepta dispositivos muestra las mismas comprobaciones desde `Cómo llega un teléfono a este Mac`, en el paso **Qué**.
2. Elige el móvil como tipo de dispositivo y el paso **Conectar** muestra un QR. Encima están el nombre con el que el móvil mostrará este hub (su alias) y `Renombrar`. Debajo está `Copiar enlace`, y el texto para pegar cuando no se puede usar la cámara queda plegado en `Avanzado: pegar en el teléfono en su lugar`.
3. Apunta la app de cámara del móvil (la cámara integrada del iPhone, por ejemplo) al QR y Quilt se abre. Si no puedes, pega el enlace o el texto en la primera pantalla del móvil o en Advanced de `Ajustes › Dispositivos y otros hubs › Conectar a un hub`. Ese lugar indica dónde se crea el QR: `On the hub's machine: Settings › Setup › Other devices & hubs.` Antes de conectar, el móvil no puede saber en qué máquina (Mac · Linux · Windows) está el hub, así que solo dice "la máquina del hub".
4. La app no se conecta enseguida: primero te muestra de qué hub se trata, con el nombre del hub, su dirección y el principio del pin de la clave. Si es tu hub, `connect`; si no, `cancel`.
5. En la máquina del hub, la misma ventana espera a que se use el QR y luego pregunta `<dispositivo> está conectado: ¿qué puede hacer?`. Encima hay dos nombres, el del hub y el del dispositivo, cada uno con `Renombrar`. Un nombre no es un secreto. Cambia el nombre del hub o del dispositivo en cualquiera de los dos lados, y la lista de dispositivos y las notificaciones del otro muestran el mismo nombre. Debajo están las terminales de esta máquina, los nodos en los que el dispositivo puede abrir terminales y dónde se eligen sus notificaciones (en el móvil, en `Ajustes › Notificaciones`). Todo empieza apagado; `Listo` guarda lo que activaste y cierra. Si el QR caduca sin usarse, la ventana dice que puedes configurarlo más tarde en `Ajustes › Dispositivos y otros hubs`.

![Quilt en un móvil tras escanear un código QR: el nombre, la dirección y el pin de la clave del hub, con connect y cancel.](/captures/guide/phone.webp)

Un QR y su enlace funcionan una sola vez, en un plazo de 10 minutos. Si escaneas uno ya usado o caducado, la app te dice el motivo y no hace nada, así que crea uno nuevo. Un móvil solo tiene el token de un hub, y los demás hubs conectados a ese hub aparecen a través de él en Hubs, en el menú ≡.

## Cuando cambia la red

Un móvil, o un PC que solo tiene la app, reconoce su hub por su clave, no por su dirección. Guarda las direcciones del código de conexión y las que el hub le comunica, y cuando la dirección que tiene deja de responder, saluda a las demás con la misma clave. Si el hub no está en ninguna, pregunta la dirección de esa clave a los otros hubs a los que este dispositivo llega directamente. Cuando lo encuentra, pasa a esa dirección sin ruido y sigue, así que no hace falta volver a emparejar.

Si una dirección responde con otra clave, ese hub no se usa y la línea de conexión lo dice en una línea (`… answered with another key`). Significa que no es el hub con el que emparejaste. Si montaste el hub de nuevo, vuelve a emparejar con un QR nuevo.

## Usar el móvil

El móvil es un mando a distancia: la terminal en la que trabajas ocupa toda la pantalla, y todo lo demás está a un toque.

**La barra superior** es la misma en todas las pantallas. A la izquierda está ≡, el menú de las áreas. A la derecha está el icono de Inbox con el número de cosas que te esperan; abre el Inbox como una hoja desde cualquier pantalla. En el centro está lo que estás mirando:

- **En una terminal**, el nombre de la terminal, su hub y su estado con ▾. Púlsalo para ver la lista de terminales, agrupadas por hub: cada fila con la palabra de su estado y ×, `New terminal on <machine>` para cada hub, y las terminales que terminaron plegadas bajo `Past terminals`. × termina la terminal y siempre pregunta antes; la terminal de un agente puede terminar con o sin escribir un traspaso. Desliza hacia un lado sobre el nombre para ir a la terminal en marcha siguiente o anterior. Mantén pulsada una fila para +30 min, `Change to watch only`, `Take back`, `Share with…` y `Reorder`.
- **En otras pantallas**, el nombre de esa área. En la pantalla de un hub y en Flows, Artifacts, Documents y Security, ▾ elige el hub cuando hay más de uno; en Boards y en un tablero, ▾ elige el tablero.

**La franja bajo la barra superior** aparece solo en una terminal, y muestra tema, cuenta, Archivos, Boards y ⚙.

- **Tema** abre `Nombre, tema e icono`: el nombre, el tema, el repositorio, si se muestra en el Inbox de otros hubs, y el icono.
- **Cuenta** (en Claude y Codex) abre las cuentas del agente con lo que ha usado cada una, `Sign in or add an account…` y `Hand work to another agent…`, que abre `Enviar…`.
- **Archivos** abre la carpeta de la terminal a pantalla completa. Mantén pulsado un archivo o pulsa su `…` para `Poner la ruta en la terminal`, `Poner como @ruta`, `Copiar ruta` y `Abrir en el visor` ([Terminales](terminals.md)). Archivos solo está cuando este móvil puede abrir las terminales de esa máquina y el hub es lo bastante nuevo para mostrar sus archivos.
- **Boards** abre, en una hoja desde abajo, lo que el cajón junto a un terminal muestra en el escritorio: un tablero, con lo que espera por ti primero, luego el trabajo de esta terminal, los grupos hacia el objetivo y los otros tableros ([HighFive y Jobs](highfive.md)).
- **⚙** abre los ajustes de la terminal: qué se ejecuta en ella y su modelo, como qué está conectada, su cuenta, uso, contexto y estado, y luego `Nombre, tema e icono…`, `Cambiar de cuenta…`, Boards, `Mostrar en otros hubs`, `Puente de terminal`, `Copy folder` y compartir, y `End terminal…` al final del todo.

**El menú ≡** entra desde la izquierda. De arriba abajo: Terminals, con hasta cuatro terminales recientes debajo para ir directo a ellas y `Show all · New terminal`; Inbox; Boards; Hubs, una fila por hub; y bajo More, Agents, Nodes, Flows, Artifacts, Documents, Security y Ajustes. Donde estás ahora aparece resaltado. Mantén pulsada la fila de un hub para reordenar los hubs.

**Al elegir un área**, el menú se cierra y el área ocupa toda la pantalla. Arriba, `Volver a <terminal>` vuelve a la última terminal que miraste. Terminals va a la última terminal; si no hay ninguna abierta, abre la pantalla de terminales, cuyas pestañas son Open, Past y Bridges. En Past, `Borrar terminales anteriores` las oculta en este móvil y no borra nada. Un hub abre su pantalla con las mismas pestañas que en el escritorio (Summary, Activity, una por agente predeterminado) y `Settings ↗`. Bajo el nombre del hub, el Summary dice dónde se ejecuta el hub y su versión (por ejemplo, `Quilt 1.0.0-beta.35`); `Ajustes › Apariencia › Este hub` también muestra la versión. Agents y Nodes son listas agrupadas por hub.

**Boards** lista cada tablero abierto en una fila, su terminal líder y lo que está haciendo, el siguiente paso, y lo que espera una decisión o está bloqueado. Los tableros que ninguna terminal dirige, o cuyo líder no está conectado, van primero. `Tableros por hub` y `Empezar un objetivo nuevo` están debajo de la lista. Un tablero se abre en `Your turn`; arriba están las pestañas `Flow` y `Board`. Los botones de columna y las hojas `View` y `?` de la pestaña `Board` se describen en [HighFive y Jobs](highfive.md).

- **Inbox.** La hoja del icono muestra lo que espera; las aprobaciones se deciden ahí mismo con Approve, Deny (con una nota) o Later, y `Open Inbox` abre el Inbox completo, igual que Inbox en el menú ≡. En el Inbox, primero lo que necesita tu mano, y debajo lo que solo tienes que leer.
- **Terminales.** Tienen barra de teclas, campo de texto y adjuntos de fotos y archivos ([Terminales](terminals.md)). Al mantener pulsado el texto salen Copy, Copy as shown, Paste y Select All.
- **Ajustes.** Ves los ajustes de ese hub. Los pasos que solo se pueden hacer en la máquina del hub dicen "Applies on <máquina>". La excepción son los cambios de skills y plugins, que también se aplican desde un móvil emparejado ([Skills y plugins](skills.md)).

**Atrás en Android** cierra primero lo más cercano: una hoja, luego la lista de terminales o el menú ≡, luego la pantalla del área, que vuelve a la última terminal. En una terminal, atrás deja la app en segundo plano.

![En el móvil: codex-1 quiere ejecutar un comando. Lo apruebas, lo rechazas con una nota o lo dejas para después.](/captures/android-phone-approval-412.webp)

## Notificaciones push

Un móvil emparejado suena aunque tengas la app cerrada. El hub envía directamente al iPhone a través del servicio de notificaciones push de Apple (APNs), y a Android a través de Firebase Cloud Messaging (FCM). No hay ningún otro servidor por medio.

- Qué notificar se elige en `Ajustes › Notificaciones` del móvil. Al principio todos los interruptores están activados salvo `Entre agentes: trabajo entregado o respondido`; la respuesta a lo que preguntaste, algo compartido contigo y el trabajo que no llegó están en `Para ti`. El hub guarda esta elección para ese móvil.
- La fila `push`, arriba de la sección, dice la situación actual: `on (APNs production)` u `on (FCM)` significa que está enviando; `off` dice qué falta.
- El texto de la notificación solo dice qué pasa y quién (por ejemplo, `claude.main asks to run a tool`). Un reparto del trabajo propuesto añade su título, y una decisión en un tablero añade la tarjeta y el principio de su pregunta. Los argumentos y la salida de las herramientas no se incluyen, porque pasarían por los servidores de Apple o de Google. El contenido lo ves al abrir la app.
- Si hay alguien delante de la consola del Mac, no se envía la notificación push y se espera.
- Las aprobaciones de los hubs conectados también las sigue el hub emparejado y las envía al móvil. Llevan el nombre de ese hub delante del título.
- La misma notificación no llega dos veces. Aunque el móvil esté emparejado con varios hubs, un mismo hecho suena una sola vez, y una solicitud que espera una respuesta y también una aprobación es una sola notificación. Con la app en primer plano, el móvil no muestra el banner; la app lo muestra una vez dentro.
- Si escribes varias veces seguidas en un mismo tablero, la primera suena al momento y las de los 2 minutos siguientes llegan en una sola notificación con su número. Lo que te espera a ti, como una decisión o una aprobación, nunca se agrupa y llega siempre al momento.
- El correo que los agentes envían a un terminal no suena al llegar al buzón. Las aprobaciones, las preguntas para ti y los turnos que han terminado de verdad suenan como antes.

Lo que activa las notificaciones push son los archivos de clave que la persona que administra el hub coloca en la carpeta de inicio del hub (`~/.quilt`). Para iPhone, la clave de Apple (`apns/AuthKey_<Key ID>.p8` y la sección `push` de `hub.json`); para Android, la clave de la cuenta de servicio de Firebase (`fcm/service-account.json`). La app de iPhone instalada con TestFlight necesita la clave de producción (`production_key_id`). Algunos móviles Android retrasan las notificaciones de las apps cerradas para ahorrar batería. Si llegan tarde, permite la actividad en segundo plano en los ajustes de batería de Quilt en ese móvil.

## Conectar un Mac o un PC que solo tiene la app

Un Mac, un PC con Windows o un PC con Linux que solo ejecuta la app, sin hub, es una pantalla para ver el hub de otra máquina.

1. En ese PC, inicia sesión en Tailscale, instala Quilt y ábrelo. Como no tiene hub, se abre primero la ventana de bienvenida. Si no vas a montar un hub en este PC, ciérrala con `Later`.
2. En la máquina del hub, elige el tipo de ese PC en `Añadir un dispositivo`; `Añadir un dispositivo` muestra entonces un texto para pegar.
3. Pégalo en `Ajustes › Dispositivos y otros hubs › Conectar a un hub` de ese PC (la fila Un hub en otra máquina, al final de Instalación y actualización, es el mismo lugar).

Una máquina con su propio hub no es un dispositivo, sino un hub. Esas máquinas se conectan entre sí con Connect, en [Pasar trabajo y conectar hubs](handoffs.md).

## Los permisos de cada dispositivo

Los dispositivos conectados aparecen en `Ajustes › Dispositivos y otros hubs › Mis dispositivos` con la hora en que se vieron por última vez y su vía.

![Los ajustes Connections de un hub: las consolas y móviles emparejados, los nodos en los que cada dispositivo puede abrir terminales, y si el trabajo enviado por otros hubs se ejecuta al instante o espera en el Inbox.](/captures/devices.webp)

- **machine terminals.** Las terminales de la propia máquina donde se ejecuta el hub. Al principio están desactivadas, y solo se activan en la máquina del hub. Cada pulsación llega al hub directamente, así que no hay que guardar aparte. Al desactivarlas, la pantalla de terminal de ese dispositivo se cae en menos de 1 segundo, y la terminal y el programa que hay dentro siguen.
- **Terminales y archivos de los nodos.** Se permiten nodo por nodo. Un equipo con permiso de solo ver no se abre desde ningún dispositivo.
- `Desconectar este dispositivo…` desconecta solo ese dispositivo. Al desconectar el móvil también se borra su dirección de notificaciones push.
