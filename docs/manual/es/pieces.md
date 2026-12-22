---
title: Nodos
description: Los tipos de nodo, los lugares donde trabajan los agentes; cómo añadirlos, la pantalla del nodo, cómo encargar trabajo a un nodo de shell y los servidores de solo lectura.
---

# Nodos

Un nodo es un lugar donde un agente trabaja aparte del resto. Pueden ser nodos una carpeta de esta máquina, un contenedor, una máquina virtual, otra máquina a la que llegas por SSH o una carpeta de documentos, y también un servidor Linux que solo envía (un nodo de solo lectura). Cuando el agente de un nodo hace algo más allá de leer, según las [reglas de aprobación](gate-policy.md) se permite, se bloquea o espera a una persona en el Inbox.

## Tipos

| Tipo | Qué es | Qué hace falta |
|---|---|---|
| Local folder | Una carpeta de esta máquina. Arranca al instante y comparte esta máquina | Nada (tmux para sesiones de shell) |
| Container | Una caja Linux aislada con navegador y escritorio | En el Mac, Docker Desktop; en Linux, Docker |
| Virtual machine | Una máquina Linux completa. Es la que aísla más y la que más tarda en despertar | En el Mac, QEMU; en Linux, KVM y QEMU |
| Remote machine | Un servidor u otro ordenador donde se ejecuta `quilt-piece`. Es ese lado el que se conecta primero a este hub, y el hub no instala nada ni inicia sesión allí | `quilt-piece` en esa máquina |
| Knowledge base | Una carpeta de documentos que todas las sesiones buscan y leen. No ejecuta ningún agente, y lo que se quiera cambiar llega al Inbox como propuesta. En la barra lateral aparece bajo Documents ([Documents y búsqueda en la KB](documents.md)) | Nada |
| Read-only | Un servidor Linux que solo envía de qué está hecho (sistema, paquetes, contenedores). El hub no abre en él ni terminales, ni comandos, ni archivos | `curl` en el servidor |
| Model server | LM Studio u Ollama de esta máquina, o el servidor SGLang de un equipo. Sin sesión ni carpeta; los nodos de agente, los agentes predeterminados y los flujos usan sus modelos ([Modelos locales](local-models.md)) | El servidor |

Si esta máquina no puede ejecutar un tipo, al elegirlo se bloquea y te muestra el motivo y cómo conseguirlo (`This device › Install and update` o `hub image`). Lo que funciona en cada sistema operativo está en la tabla de [Instalar, actualizar y revertir](install.md).

## Añadir

1. Ábrelo con el `+` de la fila Nodes en la barra lateral, con `Add a node` en la paleta de comandos (⌘K), o desde la parada Add a node de `This device › Setup`.
2. En **Find**, elige el tipo.
3. En **Choose**, fija el nombre, la carpeta (o la dirección) y el agente. La carpeta se elige en el árbol de carpetas que abre `choose…`. Ese árbol es el de la máquina donde se ejecuta el hub, así que también desde el móvil u otra máquina puedes elegir carpetas de esa máquina. El campo agents sigue el orden Claude Code · Codex · Antigravity, y los que no están en esa máquina aparecen desactivados con `not found on <máquina>`.
4. En **Changes**, revisa los ajustes que van a cambiar y aplícalos.
5. En **Check**, ves el resultado de despertarlo. Para los remotos y los de solo lectura aparece una línea para pegar en esa máquina. Si no te convence, `Undo`.

La suspensión, el modelo y los puertos se quedan con sus valores predeterminados, y los cambias más tarde en la tarjeta del nodo en `<hub> settings › Nodes`. El `add node` de esa sección añade a los ajustes una tarjeta de nodo sin asistente, para que rellenes los campos tú mismo. En la terminal, `hubctl piece add <nombre> --folder <carpeta>` crea un nodo de carpeta.

## Oficios de nodo: Node jobs

Un oficio de nodo es un rol que pones en un nodo. Es un paquete con habilidades, conectores (servidores MCP), un rol con sus instrucciones y unas reglas de aprobación; la lista predeterminada son las 22 plantillas de oficio públicas de Claude (engineering y similares). El paquete se descarga de las versiones publicadas de Quilt cuando eliges el oficio.

- **Ponerlo.** Al añadir una Local folder, un Container o una Virtual machine, **Choose** tiene un selector `job`. Al elegir un oficio se ve enseguida lo que trae (cuántas habilidades y servidores MCP, y lo que ejecuta comandos), y al aplicar se guarda el nodo y se pone el oficio antes de despertarlo. Codex y Antigravity reciben solo el rol y las instrucciones. Lo que ejecuta comandos (hooks, ejecutables, servidores MCP que corren como un comando) entra solo si activas `Put what runs commands too`. Un nodo Local folder lo recibe en el `.claude` de esa carpeta; tus propios `~/.claude` y `~/.codex` no se tocan.
- **Un nodo que ya existe.** La tarjeta del nodo en `<hub> settings › Nodes` tiene una línea job: `Put a job…` y `Change…` ponen o cambian el oficio, y `Remove` lo quita. Llega al nodo la próxima vez que despierta.
- **Cuidar la lista.** La sección `Node jobs` de la misma página es la lista de la que eliges. Tiene `Use another list…` (una dirección https o un archivo), `Check for a new version`, `Add a job…`, `Edit…` y `Remove`, `Polish with the helper…` (cambia solo las sugerencias de nombre y descripción del modelo auxiliar que marques) y `Make a job…` (hace un oficio con plugins y habilidades que el Claude de este Mac tiene instalados). Otra lista o una versión nueva muestran primero lo que se añadiría, quitaría y cambiaría, y la lista cambia solo cuando pulsas `Use this list`. Quitar un oficio de la lista deja como están los nodos que ya lo tienen.

En la terminal, `hubctl templates` trabaja con la misma lista (`use`, `update`, `add`, `edit`, `remove`, `polish`). `use`, `update` y `polish` solo muestran lo que cambiaría; añade `--yes` para cambiarlo.

## La cuenta de cada agente

Cada agente de un nodo puede llegar a su cuenta a su manera. En **Choose** y en la tarjeta del nodo en `<hub> settings › Nodes`, `account of each agent` está bajo `where the model runs`, un bloque por agente:

| Opción | Significado |
|---|---|
| como el nodo | Lo que usa el nodo: la cuenta del agente, o el servidor o proveedor del nodo (por defecto) |
| un archivo de token | Un archivo en la máquina del hub con el token de suscripción del agente en una línea. El hub lo lee al iniciar la sesión; solo se guarda la ruta |
| en `<nombre>` | Ese nodo de servidor de modelos o proveedor de hub.json, solo para este agente |

Así, en un mismo nodo, Claude corre con su suscripción y Codex en LM Studio.

El archivo de token solo se ofrece a un agente que toma su token de suscripción del entorno: hoy, Claude Code. Cree el token en la máquina del hub con `claude setup-token` y guárdelo en una línea, por ejemplo en `~/.quilt/keys/<nodo>.claude`. Codex y Gemini CLI no tienen esa vía e inician sesión dentro del nodo (`codex login --device-auth` no pide pegar nada). Quilt no añade ninguna vía facturada por clave de API.

Si el archivo falta o está vacío, la sesión de ese agente no arranca y dice por qué: `token file ~/.quilt/keys/flowvm.claude for claude in piece flowvm is missing`. Un pack o una configuración exportada no lleva los archivos de token. En un terminal: `hubctl piece set <nodo> accounts.claude.token_file=~/.quilt/keys/<nodo>.claude`.

## Poner un token de suscripción en un nodo

<!-- Maintainers: the piece-settings steps below come with order 2026.12.18-02 task-03 (writing the token into the piece) and task-04 (console). Until both merge, this section describes the intended flow; today a node takes its token from the token file described above. Button and field names may change with task-04. -->

Algunos nodos no pueden abrir un navegador para el inicio de sesión propio de un agente: los nodos de contenedor, microVM y remotos, y las copias nuevas que un flujo hace de un nodo plantilla en cada ejecución. Para Claude Code en un nodo así, tú mismo creas un token de suscripción y lo escribes al crear el nodo o en sus ajustes. El hub lo escribe una vez dentro de ese nodo y no guarda nada de su lado. No necesitas abrir la consola del nodo.

1. **Crea el token en tu propia máquina.** En una terminal de una máquina donde puedas iniciar sesión con un navegador, ejecuta `claude setup-token` e inicia sesión con tu propia cuenta en la pantalla de inicio de sesión de Anthropic. Imprime un token que dura aproximadamente un año.
2. **Escríbelo en el nodo.** Al crear el nodo, o después en su tarjeta en `<hub> settings › Nodes`, aparece el campo `Subscription token` cuando el agente es Claude. Pega el token y guarda. El hub lo escribe una vez dentro del nodo (el contenedor, la microVM o la máquina remota), legible solo allí, y no lo guarda en `hub.json`, en su carpeta de estado, en registros ni en eventos. El Claude del nodo lee su propia copia cada vez que arranca. El token no se vuelve a mostrar.
3. **Cuando falta.** Si el nodo se reconstruye o el token caduca, la pantalla del nodo dice que falta el token. Crea uno nuevo y escríbelo en el mismo campo.

La copia nueva de un flujo es un clon de su nodo plantilla, así que el token va con ella: basta con ponerlo una vez en la plantilla. Un nodo configurado a la manera antigua, con un archivo de token, sigue funcionando; para pasarlo a esta forma, escribe el token una vez en el campo del nodo. El hub no lo traslada por ti. Los nodos de Codex y Antigravity no reciben un token de suscripción de esta forma: inicia sesión una vez dentro del nodo (`codex login --device-auth` no pide pegar nada). El token pertenece a tu cuenta; no se lo des a nadie más.

## La pantalla del nodo

Se abre al pulsar la fila del nodo en la barra lateral. En la cabecera están el estado y `wake`, `sleep` y `stop`, y las pestañas son la sesión (Conversation o Console), Terminal, Files y Desktop. Un nodo despierta cuando le llega trabajo y se duerme si no se usa durante un tiempo.

Si la pestaña Terminal se corta (el servidor se reinició, se perdió la conexión o la shell terminó con `exit`), en la franja superior quedan `Disconnected` y `reconnect`. Púlsalo, o pulsa Enter en la terminal, y se vuelve a conectar en la misma pestaña.

## Encargar trabajo a un nodo de shell

También a un nodo que solo tiene una shell, sin agente, puedes encargarle trabajo con palabras.

- **`@nodo lo que quieres`**: si escribes esto en la pantalla de una sesión, el hub convierte tus palabras en una línea de comando y te la muestra, y solo se ejecuta cuando pulsas ejecutar. La salida aparece en esa pantalla, y el agente de la pantalla la lee y responde.
- **`#nodo comando`**: lo ejecuta tal como lo escribiste y solo devuelve la salida.

En la lista **sent**, a la derecha de la pantalla de la sesión, se acumula lo que esa sesión ha enviado a otras sesiones, con su estado (queued, waiting, answered).

## Comandos que envían los agentes: console commands

En la tarjeta de un nodo en `<hub> settings › Nodes`, **console commands** elige quién decide los comandos que los agentes envían al nodo (`hub_exec`, un comando enviado a su sesión de shell, el paso de comando de un flujo). Un comando que escribes tú nunca espera, elijas lo que elijas.

- **Preguntar siempre** (predeterminado) — todo lo que hace más que leer espera el sí de una persona.
- **Según las reglas de aprobación** — se ejecuta cuando las [reglas de aprobación](gate-policy.md) lo permiten (allow) y espera cuando preguntan (ask).
- **Enviar al momento — preguntar solo por comandos sensibles** — se ejecuta sin preguntar. Los comandos sensibles siguen esperando a una persona: borrar (`rm -rf` y similares), git forzado (`push --force`, `reset --hard`), discos y sistemas de archivos, permisos en bloque, apagado, terminar procesos en bloque, quitar paquetes, contenedores o recursos de Kubernetes, y cualquier forma que el hub no puede leer, como `sh -c`, `eval`, `$(…)` o `curl … | sh`. Un comando que coincide con una regla ask también espera, y uno que coincide con una regla deny siempre se rechaza. Una petición de otro hub conectado espera como con Preguntar siempre. Los comandos que se ejecutaron al momento también quedan registrados.

Enviar al momento es una protección contra errores, no un límite de seguridad: bloquea lo que nunca debe ejecutarse con una regla deny en las reglas de aprobación. Los nodos de solo lectura no tienen este ajuste.

## Nodo de solo lectura: un servidor que solo envía

Un nodo de solo lectura es un servidor Linux que solo envía al hub su sistema operativo, sus paquetes y contenedores, y registros como las conexiones de red, los inicios de sesión y las elevaciones de privilegios. A ese servidor no le llega ni una terminal, ni un comando, ni una petición de archivo. El hub las rechaza con un motivo (`read-only node: it only sends`), y el `quilt-piece` del servidor tampoco las acepta por su cuenta. Úsalo cuando quieras que un agente lea el estado de un servidor en producción sin poder tocarlo.

1. El hub tiene que estar aceptando conexiones de nodos (`<hub> settings › Incoming: reach this one`).
2. En Add a node, elige **Read-only** y escribe un nombre.
3. En el último paso aparece una línea para pegar en el servidor. Pégala en la shell del servidor (Linux). El código de conexión de esa línea funciona una vez, en un plazo de 10 minutos. También aparece una línea para un servidor que ya tiene `quilt-piece`.

![El último paso para añadir un nodo de solo lectura: la línea que se pega en el servidor y la línea para un servidor que ya tiene quilt-piece. El pin de la clave y el código de un solo uso están enmascarados.](/captures/guide/pieces.webp)

La pantalla del nodo tiene cuatro vistas: Snapshot, Network, Audit y Containers. Snapshot muestra de qué está hecho el servidor (sistema operativo, paquetes, imágenes y contenedores), Network y Audit los grupos de conexiones y los inicios de sesión, cambios de privilegios y cambios de paquetes recibidos, y Containers, del más reciente al más antiguo, cuándo un contenedor arrancó, se detuvo o cambió de imagen. **View in Security ›**, en cada vista, abre en la pantalla Security lo que el núcleo de seguridad considera que necesita un parche en ese servidor. Para cambiar el tipo, borra el nodo y vuelve a añadirlo con otro tipo para recibir un código de conexión nuevo.

**Añadir una shell por SSH.** Si necesitas la shell de ese servidor, escribe la dirección, el usuario y el método de inicio de sesión (contraseña o archivo de clave) en la sección Remote shell (SSH) de la tarjeta de ese nodo en `<hub> settings › Nodes`. Así aparecen las pestañas Console y Terminal; las reglas de aprobación deciden sobre cada comando y, si no es solo de lectura, espera el permiso de una persona. Un nodo con la shell abierta se llama Remote shell en pantalla. Si quitas el SSH, vuelve a ser Read-only.

## Una máquina nueva para cada ejecución: Template

Un nodo de contenedor, microVM o VM puede ser plantilla de flujos. Activa **Template** en la tarjeta del nodo en `<hub> settings › Nodes`, y cada ejecución de un flujo cuyos pasos tengan `A fresh copy for each run` activado recibe su propia copia de este nodo. La copia se hace del disco de la plantilla en ese momento, así que las herramientas, los inicios de sesión y el oficio que pusiste allí van con ella, y los archivos de dos ejecuciones nunca se mezclan.

- La copia se llama `<plantilla>~<id de ejecución>` y aparece en la barra lateral como una línea sangrada bajo su plantilla. Al pulsarla se abre la pantalla de la copia, donde puedes mirar dentro con Terminal.
- Si la ejecución sale bien, la copia se duerme y su disco se borra en el acto. Si falla, se detiene o se le acaba el tiempo, la copia se guarda dormida 24 horas y luego se borra; mientras tanto muestra `kept` y `kept until <hora>`. Para borrarla antes, pulsa **Discard** en la pantalla de la copia. Una copia que una ejecución aún usa no se puede descartar.
- **at most** es cuántas copias de esta plantilla pueden estar en uso a la vez (vacío es 4). El límite de todo el hub, todas las plantillas juntas, es el campo Fresh machines de `<hub> settings › Flows` (vacío es 8). Pasado cualquiera de los dos, el paso dice `waiting for a machine` y espera hueco.
- Una plantilla no puede ser ephemeral (sus copias lo son). Los nodos locales, remotos y de solo lectura no tienen máquina que copiar y no pueden ser plantillas.

**cpuset.** Un nodo de contenedor puede limitarse a algunas CPU de Docker escribiendo sus números en `cpuset` (`0-1`, `2,3`). Son las CPU virtuales de la VM de Docker Desktop, no los núcleos físicos del Mac; sirve para que los contenedores no compitan por las mismas CPU. macOS no puede fijar una VM a núcleos concretos, así que en un microVM o VM solo se fija `cpus` (cuántas).

## Activar, desactivar y borrar nodos

En la tarjeta del nodo en `<hub> settings › Nodes` lo activas y desactivas, cambias sus ajustes y lo borras. Al borrarlo se corta la conexión de ese nodo y se revoca su token, así que, aunque lo vuelvas a añadir con el mismo nombre, el token antiguo ya no sirve.


## Nodo de alojamiento estático: Artifact host

**Artifact host** es un nodo de servicio (sin sesiones ni despertar) donde cualquier agente o cuenta publica paquetes HTML, Markdown renderizado, imágenes y PDF en versiones inmutables (`v1`, `v2`, …) servidas desde un puerto HTTP estático de origen separado.

- **Aislamiento de origen y autenticación**: Los scripts de CDN externos quedan aislados en un puerto distinto al de la consola y la vista previa usa `<iframe sandbox="allow-scripts">` (nunca `allow-same-origin`). Admite protección opcional con `token` o `password`: Credentials, en la pestaña Network & sharing, guarda el token, o la contraseña con un hash lento, en el almacén de credenciales del hub (abajo); un archivo `0600` anterior se sigue leyendo y se copia allí.
- **Dónde se abre**: `bind: tailnet` solo abre en la dirección de Tailscale de esta máquina. Sin dirección de Tailscale, abre solo en esta máquina (`127.0.0.1`), nunca en todas las redes, y la pantalla dice por qué en una línea. Cuando Tailscale está activo, pasa a la dirección de Tailscale al volver a leer los nodos.
- **Versiones inmutables y borrado lógico**: Publicar el mismo `slug` acumula `v1`, `v2`, … con `created_by`; `Archive` devuelve 404 conservando los archivos en disco y `Restore` los restaura.
- **Publicación y exportación externa**: Disponible en la consola, `hubctl artifact` y MCP `hub_artifact_*`. La exportación a MinIO (path-style S3), S3, R2 o GitHub Pages exige aprobación explícita (`hubctl artifact export --approve`).
- **Miniaturas**: la lista muestra imágenes fijas, nunca páginas en vivo. Una imagen recibe una copia reducida que hace el hub; un HTML, Markdown o PDF puede traer la suya al publicarse (`hubctl artifact publish … --thumbnail shot.png`, MCP `thumbnail_path`); sin ninguna, la lista dibuja una tarjeta con el formato, el título y el primer encabezado.

### Publicar desde otra máquina, y una sola lista

Los artefactos existen para reunir en un solo lugar lo que hacen tus sesiones, uses las cuentas y máquinas que uses. Por eso un hub de otra máquina también puede publicar en este nodo.

- **Permiso.** En el hub que tiene el nodo, activa el elemento Write `Escribir páginas compartidas` (`write.artifacts`) de esa dirección en la [tarjeta de conexión](handoffs.md). Está desactivado por defecto. Una conexión Full trust hecha a partir de ahora lo incluye, pero una conexión hecha antes de que existiera lo tiene desactivado: actívalo. Entonces las sesiones de ese hub publican aquí dando a `hub_artifact_publish` el nombre de este hub (`hub`). La versión guarda el hub, el agente y la cuenta, y aparece en la lista enseguida. Sacarla fuera sigue siendo cosa de una persona en esta máquina.
- **Si el lado que recibe está apagado.** El hub que envía guarda el paquete 24 horas (`Artifact to send` en el Inbox) y lo envía cuando el otro lado vuelve. Pasadas 24 horas avisa con `Artifact not sent`, y el paquete se conserva, no se borra.
- **Un hub sin nodo de artefactos.** Cuando una sesión publica sin `hub`, va al lugar donde reúnes los artefactos. Si aún no hay ninguno, el Inbox pregunta una vez: `<hub> — from now on`, `This time only` (cuando hay un solo destino posible) o `Don't publish`. La sesión espera cinco minutos y luego sigue con el paquete guardado; cuando respondes, todo lo que esperaba se envía. Para cambiar el lugar más adelante, usa `hubctl artifact target set <hub>` o `hubctl artifact target clear`; todavía no hay pantalla de ajustes para ello.
- **Una sola lista.** La pantalla de artefactos muestra los de este hub y, agrupados por hub, los de los hubs conectados que dan a este su elemento Read `Lista de sesiones` (`read.sessions`). Un grupo al que no se llega conserva la lista vista por última vez con su hora; retirar el permiso quita el grupo. La versión de otro hub se previsualiza en su propia dirección, y Share está desactivado para ella, porque compartirla le toca a la persona de ese lado. Un hub sin nodo de artefactos tiene una fila Artifacts en la barra lateral cuando existe un hub conectado así.

### Compartir: quién lo abre

Elige una versión y pulsa **Share**: se abre un panel al lado (una hoja desde abajo en el teléfono), y su primera pregunta es quién lo abre. Cada camino termina en un enlace con `Copy link` y `QR`, y `Revoke` donde se puede retirar.

1. **My devices** — tus Mac, tu teléfono y otros ordenadores de la misma tailnet. La dirección del host tal cual; no hay enlace que crear ni retirar.
2. **People outside — while this Mac is on** — un enlace público de Quilt a través del túnel (ver 'Enlaces públicos a través de un túnel' más abajo). Caduca tras `1 hour`, `1 day` o `7 days` (1 día por defecto) y puedes retirarlo cuando quieras. Si Funnel está cerrado, un solo sí al aviso de exposición a Internet lo abre y crea el enlace. La dirección del enlace se muestra una sola vez, al crearlo; la lista de enlaces exteriores de este artefacto guarda solo su estado: `Active`, `Expired` o `Revoked` (no se borra nada).
3. **People outside — always** — una copia pública en GitHub Pages o en un bucket público. Se abre aunque el hub duerma y no caduca; el aviso público se muestra una vez antes de elegirla. `Revoke` borra de verdad los archivos de esa versión en el destino (los objetos del bucket, un commit de borrado en Pages) y deja el registro de Quilt como `Revoked`. Quien ya la abrió o la guardó conserva lo que tiene.

Los enlaces de bucket que caducaban (presigned) en S3, R2 y MinIO ya no existen, porque ese enlace lleva el id de la clave de acceso. Un destino de bucket sin dirección pública (`public_url`) se rechaza antes de subir nada: indica la dirección pública del bucket o comparte con un enlace público de Quilt. Un `link_ttl` antiguo en la configuración se lee y no se usa.

### Network & sharing: alcance, túnel, destinos exteriores, credenciales

Se cambian en la pestaña Network & sharing de la pantalla de artefactos. Antes de guardar, `Review changes` lista cada línea que cambia, con `Opens wider` en la que abre más y `Anyone` en una copia pública. Un túnel nuevo u otro nombre de host solo se guarda tras marcar el aviso de exposición a Internet. Cuando a Share le falta un túnel o un destino te trae aquí, y al guardar vuelves a la misma versión y al mismo camino.

- **Reach** — `local` o `tailnet`.
- **Public way** — ninguno, Funnel o Cloudflare (un nombre de host y el token del túnel).
- **Destinos exteriores** — añade, cambia o quita S3, Cloudflare R2, MinIO y GitHub Pages.
- **Credentials** — el token o la contraseña del host, la clave de acceso o el token de GitHub de cada destino, y una prueba (se sube un archivo pequeño bajo `.quilt-test/`; en GitHub, una comprobación de permisos que no escribe nada). Van al almacén de credenciales del hub: el Llavero de macOS, Secret Service en Linux o, donde no hay ninguno (un Linux sin pantalla, Windows por ahora), un archivo sellado con AES-256-GCM bajo una clave del dispositivo que solo tú puedes leer. Ninguna credencial se escribe en claro en la configuración, el estado del hub, los eventos, los registros ni las respuestas MCP, y no se vuelve a mostrar.

Para GitHub, usa un token fine-grained para **un solo repositorio** con **contents: write** y una caducidad corta (7–30 días), e indica la fecha: el hub avisa tres días antes y rechaza un token caducado. La API de GitHub todavía usa un intercambio de claves clásico (no poscuántico); por eso el token debe vivir poco.

Un archivo de credenciales que usabas antes (`credentials_file`, `token_file`, `auth_secret_file`, `objstore.key`) se lee una vez y se copia al almacén; después Credentials pregunta si quieres borrarlo.

### Enlaces públicos a través de un túnel (avanzado)

Un enlace público abre un artefacto, o una versión, fuera de la tailnet. Lo firma el hub (HMAC-SHA256), caduca cuando eliges y se puede retirar uno a uno o todos a la vez (lo que también cambia la clave de firma). Un enlace retirado o caducado responde 403 en la siguiente petición.

Los enlaces salen por el Public way de Network & sharing (`artifact_host.public`):

- **Tailscale Funnel** (`"tunnel": "funnel"`) — la política de tu tailnet debe permitir Funnel en esta máquina. El hub monta el host en `/<nodo>` de la dirección Funnel de la máquina.
- **Cloudflare Named Tunnel** (`"tunnel": "cloudflared"`, `"hostname": "share.example.com"`) — en Cloudflare, crea un túnel, pon su token en el campo `Tunnel token` de Public way y dirige el nombre público a la dirección local de esta máquina (`http://127.0.0.1:<puerto>`). El hub ejecuta `cloudflared` a su lado con el token en el entorno, nunca en la línea de órdenes.

Abrir un túnel siempre muestra el aviso de exposición a Internet y espera tu confirmación; no se vuelve a abrir solo tras reiniciar el hub, y cerrarlo bloquea todos los enlaces al instante. Tras el túnel, el hub sirve solo lo que abre un enlace, con una Content-Security-Policy estricta; el token o la contraseña del host nunca se aceptan desde fuera. Otras vías — tu propio DNS y proxy inverso, frp o zrok — funcionan igual reenviando a esa dirección local.

## Varias cuentas, y pasar el trabajo a otro agente

Las cuentas de suscripción tienen prioridad sobre las claves de API de pago. En este Mac, las sesiones de Claude y Codex corren, para cada cuenta, en la propia carpeta de ajustes de ese agente (`~/.quilt/accounts/<agente>/<nombre>` — `CLAUDE_CONFIG_DIR` para Claude, `CODEX_HOME` para Codex), y el hub quita del entorno las variables de claves de pago (`ANTHROPIC_API_KEY` y similares) para que corran solo con la suscripción. En este Mac, Quilt no lee, no guarda ni transmite tokens de suscripción; solo pasa la carpeta. Las pausas por uso son por cuenta: si una cuenta llega a su límite, solo se pausan las sesiones de esa cuenta.

Registra solo cuentas que sean tuyas —por ejemplo, una suscripción personal y una licencia que te dio tu empresa— y elige con cuál se ejecuta cada trabajo. Cada cuenta sigue sujeta a las condiciones y los límites de su proveedor; Quilt no los amplía ni los elude. Cuando una cuenta llega a su límite, Quilt no pasa el trabajo por sí solo a otra cuenta del mismo agente: pregunta si esperar o pasar el trabajo a otro agente (Codex, un modelo local). Pasar a otra cuenta del mismo agente es decisión tuya, y se hace a mano. Consulta también [Condiciones de los proveedores y aviso legal](vendor-terms.md).

- **Grupos de cuentas y ajustes propios de un nodo**: `<hub> settings › Accounts` (en la página Accounts and models) muestra cada grupo con sus cuentas y si cada una tiene la sesión iniciada, y el modelo local al que pasar el trabajo (dimensionado según la memoria de esta máquina); `hubctl accounts` hace lo mismo en una terminal. Al añadir una cuenta el hub crea su carpeta, y el `Sign in here` de la fila ejecuta el propio inicio de sesión del agente (`claude auth login`, `codex login`) en esa carpeta, en una terminal de Quilt. Cuando una sesión caduca, vuelve a iniciarla desde el mismo lugar. Una cuenta de Claude escrita antes como archivo de token conserva el archivo y muestra que necesita iniciar sesión en su carpeta. Antes de guardar muestra lo que entrará en `hub.json`, y solo guarda cuando lo pulsas. Los ajustes propios de un nodo (`token_files`, `pool`, `account_fallback`) se pueden leer y devolver al grupo en cualquier momento; los archivos de token son para nodos de contenedor, VM y remotos, que no pueden iniciar sesión en un navegador.
- **Al llegar a un límite, y Account switches**: Cuando una sesión o una terminal llega a su límite o su sesión caduca, se queda donde está, y una línea en el Inbox propone esperar (o volver a iniciar sesión, si caducó) o pasar el trabajo a otro agente. Cada cambio queda registrado en `<hub> settings › Account switches` (en la página Continuity) y en `hubctl accounts history`.
- **Cambiar a mano en una terminal de Quilt**: Elige otra de tus cuentas en la etiqueta de cuenta de la cabecera de la terminal y confírmalo (ver la sección de cambiar de cuenta en [Terminales](terminals.md)). Una terminal que corre dentro de un shell vuelve a arrancar el agente en la misma terminal tras `/exit`, con ` hubctl account exec <cuenta> -- <agente>` precedido de un espacio, en la carpeta de esa cuenta (ningún token aparece en pantalla, en el historial ni en `ps`); una terminal que ejecutó el agente directamente continúa en una terminal nueva. Una terminal abierta fuera de Quilt solo recibe el aviso y la orden que ejecutar. En una terminal, `hubctl accounts switch` muestra primero lo que cambiaría y solo cambia después de que confirmes.
