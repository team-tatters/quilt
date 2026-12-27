---
title: Hubs y el agente predeterminado
description: La barra de iconos, el panel, la primera pantalla y la pantalla del hub en la consola, los ajustes únicos ordenados según lo que vienes a hacer, la barra de menús, y cómo elegir, nombrar y reiniciar el agente predeterminado.
---

# Hubs y el agente predeterminado

Un hub, junto con sus nodos y su agente predeterminado, es lo que ves como una unidad en la consola. Cada dispositivo ejecuta uno, y puedes tener varios en una misma máquina. El agente predeterminado es la sesión propia del hub, no la de un nodo; está siempre disponible y recibe trabajo.

La ventana de trabajo tiene tres partes, de izquierda a derecha: la **barra de iconos**, una columna estrecha de iconos que siempre está; el **panel** a su lado, que muestra la lista de una sola área cada vez; y la pantalla, con sus pestañas arriba. La consola se abre en la pantalla del hub de esta máquina.

## La barra de iconos y el panel

La barra de iconos tiene un botón por área. De arriba abajo son Inbox, Terminals, Boards, Nodes, Flows, Artifacts, Documents, Security y Hubs; Ajustes y el signo de interrogación (**Guide**) están al pie. Los nombres de las áreas se muestran en el idioma de la consola y esta página los escribe en inglés; deja el puntero sobre un botón para ver su nombre. Al pulsar un área, su lista se abre en el panel junto con la pantalla de esa área que miraste por última vez, y al pulsar otra vez el mismo botón el panel se pliega y la pantalla gana ancho. También lo pliegan y lo despliegan la `‹` de la esquina del panel, el tirador que queda en el borde de la ventana y `⌘B` (`Ctrl+B` en Windows y Linux; en un terminal esa tecla va al terminal). Al elegir otra pestaña aparece la lista de su área. La consola recuerda el área que elegiste y si el panel estaba plegado.

El logotipo de Quilt, arriba del todo en la barra de iconos, abre la primera pantalla (más abajo). Las pestañas que tenías abiertas se quedan donde están.

La barra de iconos muestra un número solo para lo que espera a una persona: en Inbox, las cosas que esperan tu decisión ([Inbox](inbox.md)); en Boards, las decisiones que esperan los tableros y las tarjetas bloqueadas ([HighFive y Jobs](highfive.md)). Security muestra un punto cuando hay algo que mirar, y Ajustes lo muestra cuando hay una versión más nueva.

**Qué lista el panel de cada área.** Cuando la consola conoce más de un hub, el panel agrupa su lista por hub, bajo una cabecera con el nombre del hub y dónde se ejecuta (`this machine` o `on another machine`). Con un solo hub no hay cabecera.

- **Inbox.** Lo que te espera en cada hub, cinco filas como máximo y el resto bajo `{n} más en la Bandeja`; lo que ya leíste y lo que se pasaron los agentes quedan plegados bajo `Read` y `Between agents`.
- **Terminals.** Las terminales de esta máquina, con `+` para una terminal nueva y la fila Terminals, que las abre todas. Agentes, terminales y apps se agrupan cuando hay más de un tipo. Una terminal cuyo programa terminó y que lleva más de siete días en silencio se pliega bajo `Past`. Los agentes iniciados en una terminal están en la pantalla del hub, en la pestaña **Terminal bridges** ([Terminales](terminals.md)). Después vienen las terminales de otras máquinas y las `Shared with you`.
- **Filas de apps.** En el grupo de apps de Terminals, al pulsar una fila como Claude, Codex o LM Studio se abre un menú pequeño. En la app de escritorio, `Open <app>` trae esa app al frente cuando está en esta máquina. En LM Studio, `Models and Helper Model…` lleva a `Ajustes › Agentes y modelos › Modelo de ayuda`; en la app de un agente, `Connect Agents…` lleva a Conectar agentes con ese agente elegido. Quilt no ve las conversaciones dentro de esas apps.
- **Boards.** Los tableros de cada hub, con `Start a new goal` y la fila Cover; los tableros cerrados quedan plegados ([HighFive y Jobs](highfive.md)).
- **Nodes.** Los equipos de cada hub: este equipo arriba, las carpetas, contenedores y máquinas virtuales de dentro debajo, luego los otros equipos con `conectado` o `no conectado`, y `Add a node`. Los documentos, los artefactos y los servidores de modelos no están aquí ([Nodos](pieces.md)). Los apagados se pliegan en una línea.
- **Flows, Artifacts, Documents, Security.** La fila de cada hub para esa pantalla; Documents lista además las colecciones de documentos ([Documents](documents.md)).
- **Hubs.** Los hubs que conoce esta consola, cada uno con su estado. Al pulsar uno cambias a ese hub. Al pulsar el hub de otra persona se abren sus Connection y Send work; si solo recibe trabajo, o no responde, los abre sin cambiar de hub. El `+` (`Connect a hub`) abre la cuarta parada de `Ajustes › Inicio`, `Otros dispositivos y hubs`, en esa rama. Traer otro dispositivo o el hub de otra máquina empieza ahí, o en los dos botones de la cabecera de `Ajustes › Dispositivos y otros hubs` ([Móviles y dispositivos](phone.md), [Pasar trabajo y conectar hubs](handoffs.md)). `New hub here`, que pone un hub más en esta máquina, está en `Ajustes › Dispositivos y otros hubs › Hubs que abre esta app`, en la paleta de comandos y en una línea dentro de esa parada.

Al pie del panel están el idioma y el número de uso (por ejemplo, `5h 59%`), el límite de la cuenta del agente que usas ahora; al pulsarlo se abre `Ajustes › Agentes y modelos › Límites de las cuentas`. Ajustes, al pie de la barra de iconos, abre la página Inicio mientras quede alguna de las cuatro paradas de Inicio, y cuando todas están terminadas, la última página que miraste. Guide muestra qué funciona y qué falta en el hub que estás viendo.

**Cambiar la barra de iconos.** `Ajustes › Apariencia › Barra de iconos` lista las áreas en el orden de la barra. Arrastra una fila, o muévela con Alt+↑/↓, y desactiva las áreas que no uses. Inbox se muestra siempre, y Ajustes se queda al pie. `Reset rail` devuelve el orden inicial. El hub guarda esto, así que todas tus consolas muestran la misma barra.

**Ventanas más estrechas.** Entre 721 y 1023 píxeles de ancho, la barra de iconos se queda y el panel se abre sobre la pantalla; al elegir una fila, se cierra. Con 720 píxeles o menos, la consola adopta la disposición del teléfono ([Móviles y dispositivos](phone.md)).

La franja fina de la parte inferior de la pantalla dice cómo está conectada esta consola al hub. A la izquierda, el nombre del hub y las credenciales; a la derecha, volver a cargar (↻), el intervalo de recarga automática (auto refresh, 10 segundos por defecto) y **connection**. La paleta de comandos (⌘K) busca pantallas, ajustes y sesiones por su nombre desde cualquier pantalla. Las teclas numéricas eligen las pestañas de arriba: de ⌘1 a ⌘9 (de Ctrl+1 a Ctrl+9 en Windows · Linux) traen al frente de la primera a la novena pestaña después de la del hub, y ⌘0 (Ctrl+0) abre el Summary del hub de esta máquina, cambiando al hub de esta máquina si se mostraba otro. Funcionan también con el teclado en una terminal, y el shell no las recibe; la disposición del teléfono no tiene estas teclas.

## La primera pantalla

Cuando no hay ninguna pestaña delante (todas están cerradas, o pulsaste el logotipo de Quilt), se muestra la primera pantalla.

- **La línea de búsqueda.** "Where to?" abre la paleta de comandos (⌘K), que encuentra una pantalla, una terminal, un tablero o un comando.
- **Pinned.** Los hubs, tableros, terminales y nodos que abres a menudo. `Add pin` busca uno para fijar, y el pin de una fila de Recent fija esa fila; × quita un pin. El hub guarda los pins, así que son los mismos en cada una de tus consolas. Un hub demasiado antiguo para guardarlos lo dice, y entonces los pins se quedan solo en este dispositivo.
- **Recent.** Lo último que abriste en este dispositivo, lo más nuevo primero, seis como máximo.
- **Inbox.** Abajo, cuántas cosas te esperan, con enlace al Inbox.

Una fila de Pinned o Recent cuyo hub ya no existe, no está conectado o no responde se queda con una línea que dice por qué.

## La pantalla del hub

Pulsa un hub en el panel Hubs (o ⌘0 para el hub de esta máquina) para abrirlo. Sus pestañas son **Summary**, **Agents**, **Terminal bridges**, **Activity** y **Connection**; la cabecera permanece sobre todas ellas. El hub de otra persona tiene dos pestañas, **Connection** y **Send work**.

- **Summary.** La cabecera tiene el nombre del hub, dónde se ejecuta, una línea con cuántas sesiones trabajan y cuántos nodos están despiertos, y `New terminal`, `Send file…` (cuando hay un hub conectado, [Enviar archivos](files.md)) y `Hand off work`. Debajo van, por orden: **Needs you**, lo que te espera con `Open Inbox`, y las líneas de aviso (por ejemplo, esta máquina no tiene hub todavía, hay un hub más nuevo —`update the hub`—, se encontró un archivo de instrucciones); **Try these first**, hasta que las tres estén hechas ([Primeros pasos](getting-started.md)); una tarjeta cuando el agente predeterminado no pudo arrancar; **Recent work** con los traspasos abiertos; la tarjeta **Nodes**; y las tareas. El Summary no tiene tarjeta para los agentes: están en la pestaña Agents.
- **Agents.** Los agentes predeterminados del hub y las sesiones de sus nodos, cada uno con su estado. Pulsa uno para abrirlo ahí; `‹ Agents` vuelve a la lista (el agente de un nodo abre su nodo).
- **Terminal bridges.** Los agentes iniciados en una terminal y conectados a este hub ([Terminales](terminals.md)). El número de la pestaña es cuántos están ahora, y los mensajes sin leer se cuentan al lado.
- **Activity.** El registro de lo que ha pasado en este hub. Puedes seguir de principio a fin quién pasó qué a quién.
- **Connection.** Cómo se llega al hub (red, dirección, última vez visto), qué puede hacer cada uno de los dos hubs en el otro, qué probar cuando no se alcanza (con `Comprobar la conexión de nuevo`) y las formas de conectar un hub o añadir un dispositivo. Cuando el hub de otra persona deja que esta consola mire dentro, aquí aparecen sus agentes y su actividad.
- **Send work** (hub de otra persona). Las sesiones de allí que reciben trabajo, cada una abriendo el `Send…` del Inbox dirigido a ella, y `Send file…` donde la conexión lo permite.

En una pantalla de ancho de escritorio, la pantalla del hub no tiene pestaña Ajustes; Ajustes está al pie de la barra de iconos. En un teléfono las pestañas son Summary, Activity, una por cada agente predeterminado, y Settings.

![El Summary de un hub: lo que te espera, los nodos y sus estados, el trabajo reciente junto con lo que sigue abierto, y las tareas.](/captures/guide/applique.webp)

## Ajustes

Los ajustes son uno solo, ordenados según lo que vienes a hacer, e iguales en todas las plataformas: la ventana de ajustes de la app de escritorio, un navegador y un móvil muestran las mismas páginas en el mismo orden. Elige un hub en la cabecera y sus ajustes aparecen en las mismas páginas que los de este dispositivo. Una sección que se guarda solo en este dispositivo dice `Solo este dispositivo` junto a su nombre; todas las demás pertenecen al hub elegido y leen y escriben el archivo de ajustes de ese hub (`hub.json`).

**En la app de escritorio es una sola ventana de ajustes.** En las apps de Mac, Windows y Linux, los ajustes no están en la ventana de trabajo sino en una única **ventana de ajustes** aparte. `Settings…` en el menú de la app (⌘,; en Windows y Linux, Ctrl+,) y Ajustes al pie de la barra de iconos la abren en Inicio mientras Inicio no esté terminado, y después, en la última página que miraste. La paleta de comandos y los enlaces de ajustes repartidos por las pantallas la abren en su sección, y un enlace dentro de una frase en pantalla lleva el nombre real de esa sección (por ejemplo, `Ajustes › Agentes y modelos › Agente predeterminado`). Abrir los ajustes no toca las pestañas, el panel ni las terminales de la ventana de trabajo, y si la ventana ya está abierta, pasa al frente. Al guardar en la ventana de ajustes, la ventana de trabajo vuelve a leer el nuevo valor al instante. En el móvil, `Ajustes` al final del menú ≡ abre las mismas páginas como una lista. En un navegador, Ajustes al pie de la barra de iconos las abre como una pantalla, y el panel pasa a ser la lista de las páginas de ajustes; pulsa Ajustes otra vez para plegarlo.

Primero va Inicio, y luego cuatro grupos: Cada día, Conexiones, Espacio de trabajo y Gestión. Cada página dice en una frase para qué sirve, y una página que tiene un estado que mostrar empieza con una tarjeta que lo muestra ahora (Aprobaciones y seguridad, Red, Dispositivos y otros hubs); lo que cambias está debajo de esa tarjeta.

| Página | Secciones y para qué sirven |
|---|---|
| Inicio | Las cuatro paradas hasta el primer uso y su estado ([Primeros pasos](getting-started.md)), y Skills y plugins ([Skills y plugins](skills.md)) |
| Agentes y modelos | Agente predeterminado (qué agente, su modelo y su esfuerzo), Roles e instrucciones (las instrucciones del hub, escritas ahí mismo), Harness, Límites de las cuentas (las ventanas de límite de cada cuenta de agente y su hora de reinicio, para toda la cuenta, incluido lo usado fuera de Quilt), Cuentas (tus cuentas, el orden en que toman el relevo, las excepciones de cada nodo, los modelos locales a los que recurrir), Uso de este hub (los tokens, turnos y coste que han usado las sesiones de Quilt en este hub; el coste es una estimación en dólares con precios de la API, no lo que se factura), Modelo de ayuda (el modelo que escribe borradores: flujos, instrucciones de HighFive, Explain), Continuidad de sesiones (una conversación llena continúa en otra nueva; los turnos se pausan cerca de un límite de uso), Cambios de cuenta (cada vez que una cuenta tomó el relevo de otra) |
| Aprobaciones y seguridad | Primero, una tabla de lo que cada uno hace sin preguntarte y cuándo pregunta: el agente predeterminado, los agentes de nodo, los agentes de terminal, el trabajo que envían otros hubs y mientras no estás. Después, Envíos y reglas de aprobación, y Reglas de aprobación de nodos: cada regla se lee como una frase, `Añadir una frase` añade una, y un patrón solo se escribe en el apartado Avanzado de la regla ([Reglas de aprobación](gate-policy.md)) |
| Mientras no estás | Tareas programadas, Cover ([HighFive y Jobs](highfive.md)), Flujos (cuántos se ejecutan a la vez) |
| Notificaciones | Qué llega a este dispositivo y cuándo (Solo este dispositivo) |
| Red | Ahora (Tailscale, el perfil de red en uso, quién llega a este hub), Puertas que abre este Mac (apps y móviles, servidores remotos, vista previa web, páginas compartidas: quién llega a cada una), Llegar a otros hubs (la dirección por la que se llega a cada hub conectado y su último contacto), Perfiles de red (`Cambiar de red…` abre el asistente que lo cambia) |
| Dispositivos y otros hubs | Ahora, con `Añadir un dispositivo` y `Conectar otro hub` en la cabecera; Mis dispositivos (una tarjeta por dispositivo; lo que puede hacer está en `Permisos`), Otros hubs (las dos direcciones en una tarjeta), Hubs que abre esta app (Solo este dispositivo: los hubs que conoce esta consola, `New hub here` y quitar uno), Conectar a un hub (Solo este dispositivo: donde pegas un enlace que recibiste) |
| Archivos recibidos | Dónde quedan los archivos que envían otros dispositivos y hubs, y cuándo se te pregunta ([Enviar archivos](files.md)) |
| Nodos | Lista de nodos, Preparación por tipo, Plantillas de nodo ([Nodos](pieces.md)). Los ajustes propios de un nodo también están en la pestaña Ajustes de su pantalla |
| Terminal | Apariencia del terminal (tema, fuente, tamaño y margen, guardados en el hub e iguales en todos los dispositivos), Copiar y pegar (Solo este dispositivo: teclas de copiar y pegar, copiar al seleccionar, y un tamaño de texto del terminal para este dispositivo; si se deja vacío, el que eligió Apariencia del terminal), Enlaces del terminal (Solo este dispositivo), Línea de estado (la línea de estado bajo un agente en un terminal: modo, disposición, elementos y una vista previa) |
| Conversaciones largas | Continuidad del terminal (seguir en una conversación nueva, y los avisos de correo, para los agentes de terminal — [Terminales](terminals.md)) |
| Apariencia | Apariencia (Solo este dispositivo: tema, fuente de la conversación, tamaño del texto de la pantalla del 90 al 150 %; el terminal no lo sigue; en la app de escritorio también Barra de menús y Dock, ver La barra de menús más abajo), Este hub (su nombre y versión; los costes se muestran en todas partes solo en dólares) |
| Instalación, actualización y copia | Instalación y actualización (Solo este dispositivo: poner en marcha, comprobar, actualizar, reiniciar o detener el hub de esta máquina — [Instalar, actualizar y revertir](install.md)), Almacenamiento (el espacio que ocupa este hub en su máquina, y `Clear cache…`), Copia y traslado (versiones anteriores de los ajustes, mover a otro hub) |
| Ayuda | Los documentos que trae este hub: el manual, la guía que leen sus agentes y lo que cambió en cada versión |
| Avanzado | Archivo de ajustes (edita el archivo completo con `raw json`), Detalles de conexión (la clave del hub, el socket y el archivo de token), Desarrollador (Solo este dispositivo) |

**Almacenamiento y Clear cache….** `Ajustes › Instalación, actualización y copia › Almacenamiento` muestra en tres filas el espacio que ocupa este hub en su máquina. `Database` es `quilt.db`, que guarda los registros, el correo de las terminales y el estado del hub; `Archives` son los registros antiguos que se movieron cuando los registros pasaron de 200 MB (`quilt-archive-<fecha>.db`); `Cache` es lo que se puede borrar (`show` abre sus elementos y por qué algunos se quedan esta vez). `Clear cache…` muestra primero qué borrará, qué moverá a la papelera y adónde, y qué se queda esta vez y por qué; solo `Clear cache` lo hace. Borra las copias de seguridad de actualización más allá de las tres más recientes, los adjuntos recibidos que pasaron su plazo y las cachés del HUD y de las sondas de modelos. Los archivos de archivo no se borran: van a la papelera del sistema, así que puedes recuperarlos (donde el hub no puede usar una papelera, como en Windows, van a `trash/<fecha>/` en la carpeta de inicio del hub). En esta versión los archivos de registro antiguos (`transcript.jsonl`, `terminals.json`, `state.json`) se quedan, para que todavía puedas volver a la versión anterior. `quilt.db`, los ajustes, las claves y los tokens nunca se tocan. Al terminar, una línea dice cuánto se liberó y se vuelven a leer los tamaños. El botón solo aparece en una consola abierta en la máquina de ese hub (el token del operador); el teléfono y las consolas de otras máquinas ven solo los tamaños. Desde una terminal es `hubctl storage` y `hubctl cache clear` (sin `--yes` solo lista).

**De quién son estos ajustes.** La cabecera de los ajustes nombra el hub elegido y dónde se ejecuta: `this machine`, o `on another machine` si es un hub al que llegas desde otro sitio. En ese caso, lo que solo puede cambiar la persona de esa máquina aparece desactivado, con el motivo al lado.

Cada sección se guarda con el `save` que hay justo debajo de sus campos; un interruptor que dice que se guarda al momento lo hace al pulsarlo. No hay un botón que lo guarde todo de una vez. Cada vez que guardas, la versión anterior queda en el hub y puedes restaurarla en Copia y traslado. Si cambias un campo que el hub solo lee al arrancar, el botón pasa a ser `save and restart the hub`. `Buscar ajustes`, arriba a la izquierda, y la paleta de comandos encuentran páginas y secciones por sus nombres y palabras, en el idioma de la pantalla y en inglés (por ejemplo, `red` o `phone`).

**Uso.** El número al pie del panel (por ejemplo, `5h 59%`) es la misma lectura que `Ajustes › Agentes y modelos › Límites de las cuentas`. Si cambias de cuenta (por ejemplo, de tu cuenta personal a la del trabajo para un proyecto del trabajo), al pie del panel solo queda la cuenta que usas ahora, y Límites de las cuentas muestra, para cada cuenta, las sesiones que la usan y las líneas de los cambios recientes. Una cuenta que ya no usas queda abajo, en `Other accounts seen on this hub` (plegado), con los últimos números leídos, para que veas cuándo se libera su límite. El pie del panel no cambia; lo llena que está la conversación de cada sesión se ve en el anillo de su fila ([Terminales](terminals.md)).

**Añadir una cuenta.** `Ajustes › Agentes y modelos › Cuentas` guarda tus propias cuentas de suscripción, cada una en una carpeta propia en la máquina del hub donde inicias sesión con el inicio de sesión del propio agente; Quilt no guarda ningún token de ellas. `Añadir una cuenta` empieza con `Encontrado en este Mac` (`Encontrado en este ordenador` en otros sistemas): los agentes con sesión iniciada en la máquina del hub, una fila cada uno con el agente, la cuenta y dónde se guarda su sesión, y `Add` en la fila. No se lee ni se muestra ningún token ni otro secreto, y una consola en otra máquina ve el agente y su estado sin el correo de la cuenta. `Una cuenta nueva por nombre` añade una que aún no tiene sesión iniciada: elige el agente, ponle un nombre, marca que la cuenta es tuya y pulsa `Add`. El hub le crea una carpeta propia; inicia sesión una vez en esa carpeta con `Iniciar sesión aquí`, que abre ahí una terminal con el inicio de sesión del propio agente, o copiando la línea que muestra (por ejemplo, `CODEX_HOME=… codex login`) en una terminal de la máquina del hub, y luego pulsa `Buscar de nuevo`. Una carpeta que ya usas, como `~/.company-codex`, se añade tal cual en `Una carpeta con la sesión ya iniciada`. Tu propia sesión queda como estaba. Desde entonces, una sesión en un nodo local se abre con la primera cuenta lista de su agente. Cuando esa cuenta llega a su límite o su sesión caduca, el Inbox (o HighFive) pregunta si esperar (o volver a iniciar sesión) o pasar el trabajo a otro agente; Quilt no lo pasa por sí solo a otra cuenta del mismo agente, y pasarlo es decisión tuya ([Nodos](pieces.md)). `claude.main` y tus propias terminales siguen siempre con tu propia sesión. Antigravity se encuentra pero queda `used as it is`: su sesión es una sola entrada del llavero que no se puede dividir en cuentas. Si no se encuentra nada, una línea dice por qué (sin sesión iniciada, o solo en el llavero).

Los ajustes de un hub conectado solo se abren si esa conexión es Full trust. Si no, al elegir ese hub aparece una línea con el motivo en lugar de sus páginas, y los ajustes de ese hub se cambian en su propia máquina.

## La barra de menús

La app de escritorio se queda en la barra de menús del Mac (la bandeja del área de notificaciones en Windows y Linux) aunque cierres su ventana. Su icono muestra lo que te espera, y al pulsarlo se abre un menú corto. El menú es un menú del sistema, no una pantalla, y el hub sigue funcionando por su cuenta tanto si la app está abierta como si no. Las palabras del menú siguen el idioma de la pantalla de la consola.

**Activarla y desactivarla.** En la app de escritorio, `Ajustes › Apariencia › Apariencia` tiene un grupo `Barra de menús y Dock` (Solo este dispositivo). `Mantener Quilt en la barra de menús` viene activado: al cerrar la ventana, Quilt se queda en la barra de menús y solo `Salir de Quilt`, en el menú, lo termina. Si lo desactivas, cerrar la última ventana termina Quilt. En un Mac hay un segundo interruptor, `Mostrar en el Dock sin ventanas abiertas`, desactivado de entrada: mientras esté desactivado, Quilt sale del Dock cuando no tiene ventana y vuelve en cuanto se abre una. Solo se puede cambiar mientras el primero está activado. Los dos interruptores se guardan en el momento en que los pulsas. Un navegador y un móvil no tienen barra de menús y no muestran el grupo.

**Qué hay en el menú.** El menú pregunta al hub cada 15 segundos y otra vez cuando el puntero llega al icono, así que los números son los del propio hub. De arriba abajo:

- **En espera.** Cuántas cosas te esperan y las cinco primeras. Una aprobación de herramienta corriente abre un pequeño submenú con `Aprobar`, `Denegar` y `Abrir en Quilt`; cualquier otro tipo abre la ventana en ese elemento. Si hay avisos sin leer, una línea dice cuántos.
- **Atención.** Cuentas que pasaron su límite de uso, sesiones con la conversación casi llena, trabajo que otro hub pasó aquí y actualizaciones que debes hacer: tres líneas como mucho, y una más para el resto. Un límite abre `Ajustes › Agentes y modelos › Límites de las cuentas`; las demás abren esa sesión o el Inbox.
- **Enviar….** Las cinco sesiones a las que este dispositivo envió por última vez. En un Mac, un pequeño cuadro pregunta qué enviar y una notificación dice cómo fue; en Windows y Linux, y antes de que hayas enviado nada, se abre el `Enviar…` de la ventana ([Inbox](inbox.md)).
- **Artefactos recientes.** Los cinco artefactos más recientes (más abajo).
- **Uso.** Una línea con cuánto ha usado la cuenta del agente predeterminado de su límite de la sesión actual, como al pie del panel.
- **Ventanas de terminal.** Los terminales que abriste en su propia ventana, por título. Siguen abiertos cuando se cierra la ventana de trabajo, y aquí es donde los encuentras.
- `Abrir Quilt`, `Ajustes…` y `Salir de Quilt`. Cuando el hub no responde, el menú dice `Hub sin conexión` y solo conserva Enviar…, Artefactos recientes y estas tres.

**Al cerrar la ventana.** Cerrar la ventana de trabajo no la oculta: quita del todo la ventana y su página web, así que la memoria que usaba la pantalla se libera. La ventana de ajustes se cierra con ella; las ventanas de terminal se quedan, y por lo demás solo queda el icono. `Abrir Quilt`, cualquier línea que abre un elemento o (en un Mac) el icono del Dock vuelven a crear la ventana, en ese elemento si lo hay. El hub, sus sesiones y sus terminales no se tocan.

**Notificaciones.** Mientras no hay ninguna ventana de Quilt abierta, un elemento que empieza a esperar se muestra una vez como notificación del sistema, `Quilt — algo te espera`, con su título. Como el menú, la notificación sigue el idioma de la pantalla de la consola. Lo que ya esperaba al iniciar la app no se anuncia, y el mismo elemento nunca se anuncia dos veces. Con una ventana abierta, de esto se encargan las notificaciones de la propia ventana ([Inbox](inbox.md)). Pulsar la notificación abre la ventana en ese elemento. En Windows hay que pulsarla mientras está en pantalla; pulsada más tarde en el Centro de actividades, no lleva a ese elemento.

**Artefactos recientes.** Los cinco artefactos más recientes de este hub y de los hubs conectados cuyos artefactos incluye su lista. Las filas de este hub llevan una pequeña imagen fija de la página. Al elegir uno se abre su dirección en el navegador predeterminado. En un Mac, mantener ⌥ al elegir un artefacto de este hub lo abre en Vista Rápida en su lugar; la fila de un hub conectado no tiene imagen ni Vista Rápida. `Todos los artefactos en Quilt` abre la lista completa en la ventana. Cuando no hay lista, una línea dice por qué: este hub no tiene nodo de artefactos, los artefactos no están disponibles o aún no hay artefactos.

**Windows y Linux.** El mismo menú está en la bandeja. Solo el Mac muestra el número en espera junto al icono; en Windows el número está en la información sobre el icono, y en ambos es la primera línea del menú. El interruptor del Dock, el pequeño cuadro de envío y Vista Rápida son del Mac. En Linux el icono se dibuja con AppIndicator: el .deb instala `libayatana-appindicator3-1` y la AppImage la lleva dentro. GNOME no muestra iconos de bandeja por sí solo, así que hace falta la extensión AppIndicator (Ubuntu la trae activada).

## El agente predeterminado

El agente predeterminado es uno de `claude.main`, `codex.main` y `antigravity.main`. No arranca a la vez que el hub; lo arranca el primer mensaje que llega a esa sesión. Lo que envías desde la consola, `hubctl send`, el relevo de otra sesión, una tarea o HighFive lo arrancan, así que no hace falta pulsar ningún botón para iniciarlo. Una sesión sin arrancar se muestra como un anillo vacío, y encima del campo de texto aparece "not started yet — the first message starts it". Es un estado normal y no hay nada que arreglar.

Pulsa la fila del agente predeterminado en la pestaña Agents de la pantalla del hub para abrir su pantalla (en un teléfono, su pestaña o su fila en Agents). Las pestañas son Conversation (la conversación), Terminal (la shell del hub y tomar el relevo de la conversación), Handed out (el trabajo que esta sesión ha pasado) y What it is told (las instrucciones que lee esta sesión).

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

Si el programa del agente predeterminado no está en esa máquina o no pudo arrancar, aparece una tarjeta en el Summary. Copia el comando de instalación con `copy the install command`, instálalo y vuelve a arrancarlo con `restart`. Para que lo dirija otro agente que sí está en esa máquina, ve a `Default agent`.

### Cuando el agente predeterminado es Codex o Antigravity

Un hub con Codex como agente predeterminado también puede enviar, preguntar, usar nodos, tareas, el Inbox y HighFive igual que siempre. Lo que solo existe con Claude es el Ask de Documents, la lectura de páginas de PDF, la pestaña Terminal de la pantalla del agente predeterminado y la lectura del uso de la cuenta.

**Un hub solo con Antigravity.** Lo que funciona: conectar al hub un `agy` iniciado en una terminal y enviar y recibir mensajes ahí, las herramientas del hub dentro de ella, y preguntar y responder a otros agentes ([Terminales](terminals.md)). Lo que no funciona en esta versión: el agente predeterminado que inicia el hub (`antigravity.main`) no recibe por sí solo las herramientas, las instrucciones ni las reglas de aprobación del hub (`hubctl mcp install antigravity` es para `agy` en una terminal, que se conecta como una sesión de terminal aparte); un nodo no puede ejecutar Antigravity con una cuenta de suscripción, porque el Antigravity de un nodo es Gemini CLI, que necesita la dirección de un proveedor de modelos; y no hay modelo para juzgar (el nivel medium de HighFive): juzgar necesita Claude Code o Codex. Los borradores también pueden usar un modelo local.

## Añadir y quitar hubs

En `This device › Hubs here` añades hubs a esta máquina (`New hub here`, que también se abre con la paleta de comandos y con una línea dentro de la cuarta parada) y los quitas. No es un paso imprescindible para usar Quilt, así que está fuera de Setup. Los hubs de una misma máquina son hubs distintos, así que sus ajustes, nodos e Inbox van por separado.

- `remove`: detiene el servicio y lo quita de la lista. La carpeta se conserva.
- `delete`: borra también la carpeta. Se pierden los ajustes, las reglas de aprobación, las sesiones, el Inbox, los dispositivos emparejados y el historial de conversaciones, y no se puede deshacer. El panel te recomienda exportar antes los ajustes con `export its settings`.
