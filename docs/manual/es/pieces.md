---
title: Nodos
description: Un nodo es un equipo. Lugar, conexión y permiso, este equipo y los lugares de ejecución que tiene dentro, las tres preguntas de Añadir un nodo, la pantalla del nodo, cómo encargar trabajo a un nodo de shell y los equipos de solo ver.
---

# Nodos

Un nodo es un **equipo** en el que el hub ejecuta comandos o que vigila. La lista de nodos solo tiene equipos. Los documentos y los artefactos pasaron a ser funciones básicas del hub y se configuran en las pantallas Documents y Artifacts de la barra de iconos (en el teléfono, `Ajustes › Funciones básicas`); los servidores de modelos pasaron a ser direcciones de modelos y están en `Ajustes › Agentes y modelos › Servidores de modelos`. Las pantallas de cada día son Documents y Artifacts de la barra de iconos. No se ha perdido nada de lo que podías hacer. Cuando el agente de un nodo hace algo más allá de leer, según las [reglas de aprobación](gate-policy.md) se permite, se bloquea o espera a una persona en el Inbox.

## Las tres palabras de un equipo

Cada equipo muestra su lugar, su conexión y su permiso, en la cabecera de su pantalla y en su fila de la lista de nodos.

- **Lugar** es dónde está el equipo: `Este equipo` (donde se ejecuta el hub), `Otro equipo` (un servidor de casa o del trabajo, otro Mac o PC) o `Nube`.
- **Conexión** es cómo llega el hub a él: `Directa` (el equipo donde se ejecuta el hub), SSH (el hub inicia sesión en él) o `Se conecta desde su lado` (él se conecta al hub, así que en él no se abre ningún puerto).
- **Permiso** es hasta dónde puede llegar un agente allí: `Solo ver` (solo llegan su estado y sus listas; no se abre ningún comando ni terminal), `Ejecutar tras aprobación` (los comandos que leen se ejecutan al instante; los que cambian algo esperan tu aprobación) o `Ejecutar de inmediato` (los comandos se ejecutan sin preguntar; solo esperan los de una lista fija, como el borrado forzado, los discos y el apagado).

Lo que se enciende y se apaga muestra `activado` y `desactivado`; un equipo que se conecta muestra `conectado` o `no conectado`, con cuándo se vio por última vez. A un equipo que se conecta nunca se le llama «detenido». Añadir un nodo todavía no puede añadir un servidor de nube como tal: `Nube` está desactivada ahí. Por ahora, añádelo como otro equipo.

Los archivos donde se guardan los nodos mantienen sus tipos y campos. El hub calcula el lugar, la conexión y el permiso a partir de la definición que ya existe y se lo dice a la pantalla, así que los nodos que creaste antes se leen igual. Con un hub antiguo que no envía esos tres datos, la pantalla se ve como antes.

## Este equipo

`Este equipo` es uno por hub, está siempre arriba en la lista de nodos y no se puede borrar. Un equipo de otro hub no se llama «este equipo»: se le llama por el nombre o el alias de ese hub. La pantalla de este equipo muestra su lugar, su conexión y su permiso, y los lugares de ejecución y los contenedores que tiene dentro.

## Lugares de ejecución dentro de un equipo

Dentro de un equipo están los lugares donde los agentes trabajan aparte del resto. En la lista de nodos van bajo el equipo, y la pantalla del equipo lista en `Places to run` los que creó Quilt.

| Lugar | Qué es | Qué necesita |
|---|---|---|
| Carpeta | Una carpeta de este equipo. Arranca al instante y comparte este equipo | Nada (las sesiones de shell usan tmux) |
| Contenedor | Un entorno Linux aislado con navegador y escritorio | Docker Desktop en Mac, Docker en Linux |
| Máquina virtual | Un equipo Linux entero. El aislamiento más fuerte y el más lento de despertar | QEMU en Mac, KVM y QEMU en Linux |

Un lugar que este equipo no puede ejecutar se muestra desactivado al elegir, con el motivo y cómo prepararlo (`Ajustes › Instalación, actualización y copia` o `hub image`). Lo que funciona en cada sistema operativo está en la tabla de [Instalar, actualizar y revertir](install.md).

**Contenedores que ya estaban.** También se listan los contenedores que Quilt no creó, bajo `Containers on it` en la pantalla del equipo, con nombre, imagen, activado o desactivado y el número de GPU si usan alguna. Los que creó Quilt llevan `creado por Quilt`. Se leen solo con comandos de lectura, al abrir la pantalla y al pulsar `Leer de nuevo`, nunca en bucle. De un equipo que se conecta desde su lado ves la lista que envió por última vez y cuándo. Cuando una lectura falla, el motivo es una frase propia: Docker no está instalado allí, la cuenta que usa Quilt quizá no pueda leerlo (grupo docker), Docker no responde, el hub no llega a ese equipo, o las reglas de aprobación de ese equipo rechazan la lectura.

Cada contenedor tiene `Ver registro`, que lee y muestra su registro. Es solo lectura. Quilt no crea, detiene ni borra contenedores. Ejecutar un comando dentro de un contenedor sigue el permiso y las reglas de aprobación de ese equipo, y en un equipo de solo ver no se puede ejecutar ninguno. Cuando un contenedor parece un servidor de modelos, `Añadir a los modelos` abre el formulario de añadir de `Ajustes › Agentes y modelos › Servidores de modelos` con su dirección; una persona confirma antes de añadirlo ([Modelos locales](local-models.md)).

Un agente o un flujo pueden ejecutar un comando en un contenedor que ya estaba allí. El agente nombra el contenedor cuando pide al hub que ejecute el comando, y el paso de comando de un flujo lo nombra en el archivo del flujo. El comando espera tu aprobación. Todavía no hay un botón para esto en la pantalla, y un equipo de solo ver no ejecuta comandos en sus contenedores.

## Añadir un nodo

1. Ábrelo desde `Añadir un nodo` del panel Nodes de la barra de iconos, desde `Añadir un nodo` en la paleta de comandos (⌘K) o desde la estación Añadir un nodo de `Ajustes › Inicio`.
2. Son cinco pasos: **Dónde**, **Cómo**, **Instalar el shell de ejecución**, **Hasta dónde** y **Comprobar**. A la derecha ves lo que se añade y **lo que queda en ese equipo**. `Siguiente` avanza cuando el paso está rellenado.
   - **Dónde** — `Este equipo` (una carpeta, un contenedor o una máquina virtual del equipo donde se ejecuta el hub), `Otro equipo` o `Nube` (desactivada por ahora). Aquí también escribes el nombre del nodo. El campo ya trae un nombre libre; haz clic en el campo y lo que escribas lo sustituye. Con más de un hub, también eliges a qué hub se añade el nodo.
   - **Cómo** — en este equipo: una carpeta (la más rápida; comparte este equipo), un contenedor (aparte de este equipo; necesita Docker), una máquina virtual (el aislamiento más fuerte; tarda en arrancar). En otro equipo: `Inicio de sesión SSH` (el hub inicia sesión en ese equipo) o `Se conecta desde su lado` (bueno para un servidor tras un cortafuegos; en ese equipo se ejecuta un comando). Con `Inicio de sesión SSH`, pulsa `Probar esta dirección`: solo avanza una dirección a la que el hub ha llegado. Con `Se conecta desde su lado`, marca `Solo enviar — envía su estado y listas, y no ejecuta nada` para un equipo de solo ver. Aquí también eliges los agentes.
   - **Instalar el shell de ejecución** — solo para `Se conecta desde su lado`. `Crear la línea de instalación` guarda el nodo y da una línea para pegar en ese equipo. Las otras formas no tienen nada que instalar.
   - **Hasta dónde** — `Solo ver`, `Ejecutar tras aprobación` o `Ejecutar de inmediato`. Solo ver es para un equipo que se conecta desde su lado y se ha puesto a solo enviar. Un lugar que el hub crea en este equipo ejecuta lo que permitas, así que eliges una de las otras dos. `Ejecutar de inmediato` equivale a poner `console commands` del nodo en enviar directamente (abajo).
   - **Comprobar** — lista los ajustes que cambiarán, y el botón `Aplicar` crea el nodo. En un equipo que se conecta desde su lado muestra hasta dónde llegó la instalación, y pulsas `Guardar hasta dónde y terminar`.
3. Rellena solo los campos que necesita la forma elegida: una carpeta o dirección, cómo iniciar sesión. La carpeta se elige en la lista que abre «Choose…». Esa lista es la del equipo del hub, así que desde un teléfono o desde otro equipo eliges igualmente una carpeta del equipo del hub.
4. Una opción que no se puede elegir está desactivada, con el motivo en una línea. Lo que necesita (Docker, por ejemplo) se muestra una sola vez abajo.
5. Una vez creado el nodo, `Deshacer` lo vuelve a quitar.

En un teléfono o en una ventana estrecha, las mismas preguntas están en una sola página. Pulsa `Revisar cambios` para ver los ajustes que cambiarán y después `Aplicar`. En un teléfono solo puedes añadir otro equipo; este se añade desde el propio equipo.

Lo que queda en ese equipo depende de lo elegido. Una carpeta no deja nada nuevo. Un contenedor o una máquina virtual dejan en este equipo un contenedor creado con la imagen de Quilt o el disco de una máquina virtual. El inicio de sesión SSH con contraseña deja allí una línea, la clave del hub, en `~/.ssh/authorized_keys` (así el próximo inicio de sesión no pide contraseña); con un archivo de clave no deja nada. `Se conecta desde su lado` ejecuta allí el programa de conexión `quilt-piece`; con solo ver se ejecuta en modo de solo envío y envía de qué está hecho el equipo y registros como conexiones de red, inicios de sesión y cambios de privilegios.

Un servidor de modelos y un host de artefactos no son equipos, así que no son opciones de Añadir un nodo. Los enlaces `Servidor de modelos` y `Host de artefactos` que hay bajo las opciones abren el formulario de cada uno.

Reposo, modelo y puertos se dejan con sus valores por defecto; cámbialos después en la pestaña Settings de la pantalla del nodo (en un equipo, también en su pestaña `Lugar · conexión · permiso` y en el menú `…`). Donde este capítulo dice la pestaña Settings del nodo, en el teléfono es la tarjeta del nodo en `Ajustes › Nodos › Lista de nodos`. En un terminal, `hubctl piece add <nombre> --folder <carpeta>` crea un nodo de carpeta.

## Adónde se ha movido cada cosa

- **Documentos (KB)** — la pantalla Documents de la barra de iconos (en el teléfono, `Ajustes › Funciones básicas › Documentos`) (la carpeta de documentos, su historial y las reglas de trabajo strata-kit; las reglas de trabajo son opcionales). No hace falta crear antes una carpeta de documentos: la primera vez que se crea un tablero se pregunta una vez, en el momento ([Documents y búsqueda en la KB](documents.md)).
- **Artefactos** — la pantalla Artifacts de la barra de iconos (en el teléfono, `Ajustes › Funciones básicas › Artefactos`) (dónde guardarlos y dónde pueden verse). La primera vez que publicas una maqueta o un artefacto se pregunta una vez, en el momento, dónde guardarlos. Mira «Guardar artefactos: Host de artefactos» más abajo.
- **Servidores de modelos** — `Ajustes › Agentes y modelos › Servidores de modelos` ([Modelos locales](local-models.md)).
- **Equipos remotos** — son `Otro equipo`. **Solo lectura** no es un tipo sino un permiso: otro equipo con el permiso `Solo ver` (abajo).

## Plantillas de nodo

Una plantilla de nodo (en algunas pantallas, un puesto) es un rol que pones en un nodo. Es un paquete con habilidades, conectores (servidores MCP), un rol con sus instrucciones y unas reglas de aprobación; la lista predeterminada son las 22 plantillas de puesto públicas de Claude (engineering y similares). El paquete se descarga de las versiones publicadas de Quilt cuando eliges el puesto.

- **Ponerlo.** Al añadir una Local folder, un Container o una Virtual machine, el paso **Cómo** tiene un selector `job` (en un teléfono o en una ventana estrecha está en la única página). Al elegir un puesto se ve enseguida lo que trae: cuántas habilidades y servidores MCP, y lo que ejecuta comandos. Al aplicar, Quilt guarda el nodo y pone el puesto antes de que el nodo despierte. Codex y Antigravity reciben solo el rol y las instrucciones. Lo que ejecuta comandos (hooks, ejecutables, servidores MCP que corren como un comando) entra solo si activas `Poner también lo que ejecuta comandos`. Un nodo Local folder recibe el puesto en el `.claude` de esa carpeta; tus propios `~/.claude` y `~/.codex` no se tocan.
- **Un nodo que ya existe.** La pestaña Settings de la pantalla del nodo tiene una línea job: `Poner un puesto…` y `Cambiar…` ponen o cambian el puesto, y `Quitar` lo quita. El cambio llega al nodo la próxima vez que despierta.
- **Cuidar la lista.** La sección `Plantillas de nodo` de `Ajustes › Conjuntos y tipos de nodos` (en el teléfono, `Ajustes › Nodos`) muestra las plantillas que usan tus nodos. Allí, `Administrar plantillas…` abre la ventana `Plantillas de nodo` con la lista entera. Tiene un buscador, `Añadir…`, `Usar otra lista…` (una dirección https o un archivo) y `Buscar una versión nueva`, y `Editar…` y `Quitar` en cada plantilla. También tiene `Pulir con el asistente…` (el modelo auxiliar sugiere cambios solo en el nombre y la descripción, y tú los marcas) y `Crear…` (hace una plantilla con plugins y habilidades que el Claude de este Mac tiene instalados). Otra lista o una versión nueva muestran primero lo que se añadiría, quitaría y cambiaría, y la lista cambia solo cuando pulsas `Usar esta lista`. Quitar un puesto de la lista deja como están los nodos que ya lo tienen.

En la terminal, `hubctl templates` trabaja con la misma lista (`use`, `update`, `add`, `edit`, `remove`, `polish`). `use`, `update` y `polish` solo muestran lo que cambiaría; añade `--yes` para cambiarlo.

## La cuenta de cada agente

Cada agente de un nodo puede llegar a su cuenta a su manera. En el paso **Cómo** de Añadir un nodo y en la pestaña Settings de la pantalla del nodo, `cuenta de cada agente` está bajo `dónde corre el modelo`, un bloque por agente:

| Opción | Significado |
|---|---|
| como el nodo | Lo que usa el nodo: la cuenta del agente, o el servidor o proveedor del nodo (por defecto) |
| en `<nombre>` | Ese servidor de modelos o proveedor del hub, solo para este agente |

Así, en un mismo nodo, Claude corre con su suscripción y Codex en LM Studio.

Claude Code en un contenedor, una máquina virtual u otro equipo usa un token de suscripción, que pones en el nodo (abajo). Codex no usa token de suscripción, así que inicias sesión dentro del nodo (`codex login --device-auth` no pide pegar nada). Antigravity corre en un nodo como Gemini CLI con un proveedor de modelos que tiene una dirección de Google, no con tu cuenta de Google. Quilt no añade ninguna vía facturada por clave de API.

Un archivo de token configurado en una versión anterior ya no se lee. Los ajustes del nodo lo dicen junto al agente: pon el token en el nodo una vez y después pulsa `Quitarlo`. El archivo se queda hasta que lo borres.

## Poner un token de suscripción en un nodo

Algunos nodos no pueden abrir un navegador para el inicio de sesión propio de un agente: los nodos de contenedor, microVM y remotos, y las copias nuevas que un flujo hace de un nodo plantilla en cada ejecución. Para Claude Code en un nodo así, tú mismo creas un token de suscripción y lo escribes al crear el nodo o en sus ajustes. El hub lo escribe una vez dentro de ese nodo y no guarda nada de su lado. No necesitas abrir la consola del nodo.

1. **Crea el token en tu propia máquina.** En una terminal de una máquina donde puedas iniciar sesión con un navegador, ejecuta `claude setup-token` e inicia sesión con tu propia cuenta en la pantalla de inicio de sesión de Anthropic. Imprime un token que dura aproximadamente un año.
2. **Ponlo en el nodo.** El campo `Token de suscripción` aparece cuando el agente es Claude y usa su propia suscripción. Al crear el nodo, pega ahí el token. Más tarde, pégalo en los ajustes del nodo y pulsa `Poner en el nodo`; entra al momento, aparte de `Guardar`. En un equipo que se conecta desde su lado, pon el token después de que se haya conectado. El hub lo escribe una vez dentro del nodo (el contenedor, la microVM o la máquina remota), legible solo allí, y no lo guarda en `hub.json`, en su carpeta de estado, en registros ni en eventos. El Claude del nodo lee su propia copia cada vez que arranca. El token no se vuelve a mostrar.
3. **Cuando falta.** Si el nodo se reconstruye o el token caduca, los ajustes del nodo muestran `sin token` junto al agente. Crea uno nuevo y ponlo en el mismo campo.

La copia nueva de un flujo es un clon de su nodo plantilla, así que el token va con la copia: basta con ponerlo una vez en la plantilla. Un nodo de Codex no recibe un token de suscripción de esta forma: inicia sesión una vez dentro del nodo (`codex login --device-auth` no pide pegar nada). El token pertenece a tu cuenta; no se lo des a nadie más.

**Abrir el puerto web de un nodo en el navegador.** Un puerto web que publica un nodo se abre con su botón en la pantalla del nodo o desde `Ajustes › Red`. El enlace sirve una sola vez, durante 2 minutos; después el navegador mantiene la sesión 12 horas. Los dispositivos emparejados no tienen estos botones. En un hub sin la app, como un servidor Linux, `hubctl routes` muestra los puertos y `hubctl routes link <nodo> <nombre del puerto>` imprime un enlace. Las direcciones con un token (`?token=`) ya no se abren.

## La pantalla del nodo

Pulsa la fila de un equipo en el panel Nodes de la barra de iconos para abrirla. En la lista de nodos este equipo está siempre arriba, las carpetas, contenedores y máquinas virtuales de dentro van debajo, y siguen los otros equipos con `conectado` o `no conectado, visto por última vez …`. El hub recuerda el orden como una sola lista, así que es igual en todas las consolas. La pantalla Nodes pone los equipos de todos los hubs en una tabla, para comparar cómo está cada uno, dónde está, cómo se conecta y qué pueden hacer allí los agentes. Si no se llega a un equipo, el botón `Solución de problemas` de su fila abre esa pestaña al momento, y un hub cuyos nodos no se pudieron leer aparece nombrado bajo la tabla. En la pantalla de un equipo, `‹ Nodos` sobre el nombre vuelve a la tabla, con la fila y el desplazamiento como estaban. En el teléfono la lista es la de antes. La pantalla de un equipo tiene cinco pestañas. **Resumen** muestra lo que hay dentro, qué se puede ver en él (su Console, sus Files), su lugar, conexión y permiso, y cómo está ahora; **Terminal** abre un shell allí; **Lugar · conexión · permiso** permite cambiar su conexión y su permiso, cada uno con su botón `Editar`, y guarda el nombre del nodo, desactivarlo y quitarlo, y sus otros ajustes; **Instalar y comprobar** vuelve a crear la línea de instalación y prueba la conexión; **Solución de problemas** dice por qué el hub no recibe respuesta y qué probar, por orden. La cabecera muestra su estado y `sleep`, `stop` o `wake`. El botón `…` de la cabecera abre el mismo cambio de nombre, desactivar y quitar. La conexión de un nodo al que se llega por SSH se cambia en la misma pestaña, y los valores escritos se prueban antes de guardarse. Una carpeta, un contenedor o una máquina virtual tiene como pestañas su sesión (Conversation o Console), Terminal, Files y Settings; un contenedor o una máquina virtual tiene además Desktop. En el teléfono, un equipo tiene el mismo tipo de pestañas que una carpeta, y `Contenido`, que lista sus contenedores. Un nodo se despierta cuando llega trabajo y se duerme tras un rato sin uso. Un agente solo arranca en un nodo cuando los archivos del hub, entre ellos las reglas de aprobación, ya están allí. Hasta entonces, la pantalla del nodo muestra una línea con el motivo, `Esperando los archivos del hub: …`, y el hub sigue intentándolo.

Si la pestaña Terminal se corta (el servidor se reinició, se perdió la conexión o la shell terminó con `exit`), en la franja superior quedan `Disconnected` y `reconnect`. Pulsa `reconnect`, o pulsa Enter en la terminal, y se vuelve a conectar en la misma pestaña.

## Encargar trabajo a un nodo de shell

También a un nodo que solo tiene una shell, sin agente, puedes encargarle trabajo con palabras.

- **`@nodo lo que quieres`**: si escribes esto en la pantalla de una sesión, el hub convierte tus palabras en una línea de comando y te la muestra, y solo se ejecuta cuando pulsas ejecutar. La salida aparece en esa pantalla, y el agente de la pantalla la lee y responde.
- **`#nodo comando`**: lo ejecuta tal como lo escribiste y solo devuelve la salida.

En la lista **sent**, a la derecha de la pantalla de la sesión, se acumula lo que esa sesión ha enviado a otras sesiones, con su estado (queued, waiting, answered).

## Comandos que envían los agentes: console commands

**console commands** elige quién decide los comandos que los agentes envían a un nodo (`hub_exec`, un comando enviado a su sesión de shell, el paso de comando de un flujo). Para otro equipo se elige en la pestaña `Lugar · conexión · permiso` de su pantalla, con `Editar` junto a Permiso: `Ejecutar tras aprobación` (Preguntar siempre, abajo), `Según las reglas de aprobación` o `Ejecutar de inmediato` (Enviar al momento, abajo). Abrirlo más pide confirmación antes. En carpetas, contenedores y máquinas virtuales está en la pestaña Settings del nodo. Un comando que escribes tú nunca espera, elijas lo que elijas.

- **Preguntar siempre** (predeterminado) — todo lo que hace más que leer espera el sí de una persona.
- **Según las reglas de aprobación** — se ejecuta cuando las [reglas de aprobación](gate-policy.md) lo permiten (allow) y espera cuando preguntan (ask).
- **Enviar al momento — preguntar solo por comandos sensibles** — se ejecuta sin preguntar. Los comandos sensibles siguen esperando a una persona: borrar a la fuerza o de forma recursiva (`rm -rf` y similares), git forzado (`push --force`, `reset --hard`), discos y sistemas de archivos, permisos en bloque, apagado, terminar procesos en bloque, quitar paquetes, contenedores o recursos de Kubernetes, detener o reiniciar contenedores, esos mismos comandos dentro de un contenedor (`docker exec web rm -rf …`), y cualquier forma que el hub no puede leer, como `sh -c`, `eval`, `$(…)` o `curl … | sh`. Un comando que coincide con una regla ask también espera, y uno que coincide con una regla deny siempre se rechaza. Una petición de otro hub conectado espera como con Preguntar siempre. Detener un servicio con `systemctl`, terminar un proceso con `kill` y borrar un solo archivo no están en la lista, así que se ejecutan al momento. Los comandos que se ejecutaron al momento también quedan registrados.

Enviar al momento es una protección contra errores, no un límite de seguridad: bloquea lo que nunca debe ejecutarse con una regla deny en las reglas de aprobación. Un equipo de solo ver tiene este ajuste únicamente si le has añadido un shell SSH.

## Equipos de solo ver: servidores que solo envían

Un equipo con el permiso `Solo ver` es un servidor Linux que solo envía al hub su sistema operativo, sus paquetes, sus contenedores y registros como conexiones de red, inicios de sesión y elevaciones de privilegios. A él no va ningún terminal, comando ni petición de archivos. El hub lo rechaza con un motivo (`read-only node: it only sends`), y el `quilt-piece` del servidor tampoco acepta nada por sí mismo. Se usa cuando los agentes deben leer el estado de un servidor de producción sin tocarlo. Solo ver solo se puede elegir para un equipo que se conecta desde su lado; los lugares que el hub crea en este equipo no lo tienen.

1. El hub debe estar aceptando conexiones de nodos (`Ajustes › Red`).
2. En Añadir un nodo elige `Otro equipo` y escribe un nombre. En **Cómo**, elige `Se conecta desde su lado` y marca `Solo enviar — envía su estado y listas, y no ejecuta nada`. **Hasta dónde** queda entonces en `Solo ver`.
3. En **Instalar el shell de ejecución**, `Crear la línea de instalación` da una línea para pegar en el servidor. Pégala en el shell del servidor (Linux). El código de conexión de esa línea se usa una vez, en 10 minutos. También hay una línea para un servidor que ya tiene `quilt-piece`.

![Añadir un equipo de solo ver, en la pantalla de una versión anterior: la línea para pegar en el servidor y la línea para un servidor que ya tiene quilt-piece. El pin de la clave y el código de un solo uso están ocultos.](/captures/guide/pieces.webp)

Abre Snapshot, Network, Audit y Containers en **Qué ver en este equipo**, en su pestaña Resumen. Snapshot muestra de qué está hecho el servidor (sistema operativo, paquetes, imágenes y contenedores). Network y Audit muestran los grupos de conexiones recibidas y los inicios de sesión, elevaciones de privilegios y cambios de paquetes. Containers muestra cuándo arrancan y se detienen los contenedores y cuándo cambian las imágenes, lo más reciente primero. **View in Security ›** en cada uno de ellos abre en la pantalla Security lo que el núcleo de seguridad cree que necesita un parche en ese servidor. Para cambiar el permiso, borra el nodo y vuelve a conectar desde ese servidor para obtener un código de conexión nuevo.

**Añadir un shell SSH.** Si necesitas el shell de ese servidor, en la pestaña `Lugar · conexión · permiso` de su pantalla pulsa `Editar` junto a Conexión y elige `Envía, y se abre un shell por SSH`. Escribe la dirección, el usuario y cómo iniciar sesión, y pulsa `Probar la conexión`. Solo se puede guardar una conexión que se haya alcanzado, y como lo abre más, antes lo confirmas. Entonces se abre su pestaña Terminal y Console se añade a Resumen. Ese shell es para una persona. Los comandos de los agentes que leen se ejecutan de inmediato. Para los que cambian algo, pulsa `Editar` junto a Permiso en la misma pestaña (en el teléfono, en la tarjeta del nodo en `Ajustes › Nodos › Lista de nodos`) y elige como en [console commands](#comandos-que-envían-los-agentes-console-commands), arriba: `Ejecutar tras aprobación` (con lo que empieza al añadir el shell), `Según las reglas de aprobación` o `Ejecutar de inmediato`. Si cambias la dirección, vuelves a confirmar el permiso. El paso de comando de un flujo no se ejecuta allí. En pantalla el nodo se llama Solo lectura (agentes) con `Ejecutar tras aprobación` y Shell remota con los otros dos; en el teléfono siempre se llama Shell remota. En el teléfono sigue siendo el elemento Remote shell (SSH) de la pestaña Settings. Quita el SSH y vuelve a ser de solo ver, y el ajuste de permiso desaparece.

## Una máquina nueva para cada ejecución: Template

Un nodo de contenedor, microVM o VM puede ser plantilla de flujos. Activa **Template** en la pestaña Settings de la pantalla del nodo, y cada ejecución de un flujo cuyos pasos tengan `A fresh copy for each run` activado recibe su propia copia de este nodo. La copia se hace del disco de la plantilla en ese momento, así que las herramientas, los inicios de sesión y el puesto que pusiste allí van con ella, y los archivos de dos ejecuciones nunca se mezclan.

- La copia se llama `<plantilla>~<id de ejecución>` y aparece en el panel Nodes como una línea sangrada bajo su plantilla. Al pulsarla se abre la pantalla de la copia y puedes mirar dentro con Terminal.
- Si la ejecución sale bien, la copia se duerme y su disco se borra en el acto. Si falla, se detiene o se le acaba el tiempo, la copia se guarda dormida 24 horas y luego se borra; mientras tanto muestra `kept` y `kept until <hora>`. Para borrarla antes, pulsa **Discard** en la pantalla de la copia. Una copia que una ejecución aún usa no se puede descartar.
- **como máximo** es cuántas copias de esta plantilla pueden estar en uso a la vez (vacío es 4). El límite de todo el hub, todas las plantillas juntas, es el campo Máquinas nuevas de `Ajustes › Mientras no estás › Flujos` (vacío es 8). Pasado cualquiera de los dos, el paso dice `waiting for a machine` y espera hueco.
- Una plantilla no puede ser ephemeral (sus copias lo son). Los nodos locales, remotos y de solo lectura no tienen máquina que copiar y no pueden ser plantillas.

**cpuset.** Un nodo de contenedor puede limitarse a algunas CPU de Docker escribiendo sus números en `cpuset` (`0-1`, `2,3`). Son las CPU virtuales de la VM de Docker Desktop, no los núcleos físicos del Mac; sirve para que los contenedores no compitan por las mismas CPU. macOS no puede fijar una VM a núcleos concretos, así que en un microVM o VM solo se fija `cpus` (cuántas).

## Activar, desactivar y borrar nodos

En un equipo, `Desactivar` (y volver a activar) y `Quitar el nodo` están en su propia pantalla, en la pestaña `Lugar · conexión · permiso` o tras el botón `…`. En el teléfono, el interruptor de `Ajustes › Nodos › Lista de nodos` sigue activándolo y desactivándolo. Desactivado, sus sesiones salen del hub y nada lo despierta; no se borra nada.

`Quitar el nodo` muestra primero qué se va y qué se queda. Se van los ajustes del nodo en el hub y sus sesiones. Se quedan los archivos de ese equipo, los registros anteriores y el `quilt-piece` instalado allí. **Al quitar un nodo, ese equipo se desconecta al momento.** En un equipo que se conecta desde su lado (también uno de solo ver) terminan la conexión, los terminales abiertos, las sesiones de agente y los tokens, y se anulan los códigos de conexión sin usar. Aunque lo añadas de nuevo con el mismo nombre o restaures los ajustes, necesita un código de conexión nuevo. En un equipo al que el hub llega por SSH terminan los tokens de los agentes de allí y se cierran las pantallas de agente que abriste tú. Otro terminal que hayas abierto allí puede seguir abierto; ciérralo tú. En un hub con Windows, una pantalla que abriste por SSH sigue hasta que la cierres, pero el token del agente que hay en ella se rechaza. Al cambiarle el nombre, la conexión con el nombre antiguo también se corta al momento.

Para recuperarlo, `Ajustes › Instalación, actualización y copia` guarda las últimas 20 versiones de los ajustes del hub. Restaurar una anterior a la retirada recupera el nodo y también deshace todos los cambios de ajustes posteriores. Después de cambiar el nombre de un equipo que se conecta desde su lado, ejecuta allí una línea de instalación nueva; hasta entonces no se conecta con el nombre nuevo.

Las carpetas, contenedores y máquinas virtuales se siguen activando, desactivando, cambiando y borrando en la pestaña Settings del nodo.


## Guardar artefactos: Host de artefactos

El **Host de artefactos** es la función básica del hub que guarda y muestra los artefactos. No está en la lista de nodos; se maneja en la pantalla Artifacts de la barra de iconos (en el teléfono, `Ajustes › Funciones básicas › Artefactos`). Si todavía no hay dónde guardarlos, créalo desde el enlace `Host de artefactos` de Añadir un nodo. No tiene sesiones y nunca se despierta. Cualquier agente (Claude, Codex, Antigravity, sLLM local) o cuenta puede publicar allí maquetas HTML y paquetes, Markdown (se muestra como HTML seguro), imágenes y PDF como versiones inmutables (`v1`, `v2`, …), servidas desde un puerto HTTP estático de origen distinto.

- **Aislamiento de origen y autenticación**: Los scripts de CDN externos (Chart.js, Mermaid, etc.) quedan aislados en un puerto distinto al de la consola y la vista previa dentro de la consola usa siempre `<iframe sandbox="allow-scripts">` (nunca `allow-same-origin`). Admite protección opcional con `token` o `password`: Credentials, en la pestaña Network & sharing, guarda el token, o la contraseña con un hash lento, en el almacén de credenciales del hub (abajo); un archivo `0600` anterior se sigue leyendo y se copia allí.
- **Dónde se abre**: `bind: tailnet` solo abre en la dirección de Tailscale de esta máquina. Sin dirección de Tailscale, abre solo en esta máquina (`127.0.0.1`), nunca en todas las redes, y la pantalla dice por qué en una línea. Cuando Tailscale está activo, pasa a la dirección de Tailscale al volver a leer los nodos.
- **Versiones inmutables y borrado lógico**: Volver a publicar el mismo `slug` desde cualquier agente o cuenta añade `v1`, `v2`, … con `created_by`. `Archive` oculta el artefacto y devuelve HTTP 404 conservando los archivos en disco; `Restore` lo recupera.
- **Publicación y exportación externa**: Publica desde la consola, con `hubctl artifact publish|ls|open|archive|restore` o con MCP `hub_artifact_publish|list|read|archive`. La exportación externa en un segundo paso a MinIO (path-style S3), AWS S3, Cloudflare R2 o GitHub Pages exige la aprobación explícita de una persona (`hubctl artifact export --approve`) y anota la URL externa en los metadatos de la versión.
- **Miniaturas**: la lista muestra imágenes fijas, nunca páginas en vivo. Una imagen recibe una copia reducida que hace el hub; un HTML, Markdown o PDF puede traer la suya al publicarse (`hubctl artifact publish … --thumbnail shot.png`, MCP `thumbnail_path`); sin ninguna, la lista dibuja una tarjeta con el formato, el título y el primer encabezado.

### Publicar desde otra máquina, y una sola lista

Los artefactos existen para reunir en un solo lugar lo que hacen tus sesiones, uses las cuentas y máquinas que uses. Por eso un hub de otra máquina también puede publicar aquí.

- **Permiso.** En el hub que tiene el Host de artefactos, activa el elemento Write `Escribir páginas compartidas` (`write.artifacts`) de esa dirección en la [tarjeta de conexión](handoffs.md). Está desactivado por defecto. Una conexión Full trust hecha a partir de ahora lo incluye, pero una conexión hecha antes de que existiera lo tiene desactivado: actívalo. Entonces las sesiones de ese hub publican aquí dando a `hub_artifact_publish` el nombre de este hub (`hub`). La versión guarda el hub, el agente y la cuenta, y aparece en la lista enseguida. Sacarla fuera sigue siendo cosa de una persona en esta máquina.
- **Si el lado que recibe está apagado.** El hub que envía guarda el paquete 24 horas (`Artifact to send` en el Inbox) y lo envía cuando el otro lado vuelve. Pasadas 24 horas avisa con `Artifact not sent`, y el paquete se conserva, no se borra.
- **Un hub sin Host de artefactos.** Cuando una sesión publica sin `hub`, el artefacto va al lugar donde reúnes los artefactos. Si aún no hay ninguno, el Inbox pregunta una vez: `<hub> — from now on`, `This time only` (cuando hay un solo destino posible) o `Don't publish`. La sesión espera cinco minutos y luego sigue con el paquete guardado; cuando respondes, todo lo que esperaba se envía. Para cambiar el lugar más adelante, usa `hubctl artifact target set <hub>` o `hubctl artifact target clear`; todavía no hay pantalla de ajustes para ello.
- **Una sola lista.** La pantalla de artefactos muestra los de este hub y, agrupados por hub, los de los hubs conectados que dan a este su elemento Read `Lista de sesiones` (`read.sessions`). Un grupo al que no se llega conserva la lista vista por última vez con su hora; retirar el permiso quita el grupo. La versión de otro hub se previsualiza en su propia dirección, y Share está desactivado para ella, porque compartirla le toca a la persona de ese lado. Un hub sin sitio donde guardar artefactos tiene una fila en el panel Artifacts cuando existe un hub conectado así.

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

- **Grupos de cuentas y ajustes propios de un nodo**: `Ajustes › Agentes y modelos › Cuentas` muestra cada grupo con sus cuentas y si cada una tiene la sesión iniciada, y el modelo local al que pasar el trabajo (dimensionado según la memoria de esta máquina); `hubctl accounts` hace lo mismo en una terminal. Al añadir una cuenta el hub crea su carpeta, y el `Iniciar sesión aquí` de la fila ejecuta el propio inicio de sesión del agente (`claude auth login`, `codex login`) en esa carpeta, en una terminal de Quilt. Cuando una sesión caduca, vuelve a iniciarla desde el mismo lugar. Una cuenta de Claude escrita antes como archivo de token conserva el archivo y muestra que necesita iniciar sesión en su carpeta. La pantalla muestra antes de guardar lo que entrará en `hub.json`, y solo guarda cuando pulsas el botón. Los ajustes propios de un nodo (`token_files`, `pool`, `account_fallback`) se pueden leer y devolver al grupo en cualquier momento. Los archivos de token ya no se leen.
- **Al llegar a un límite, y Cambios de cuenta**: Cuando una sesión o una terminal llega a su límite o su sesión caduca, se queda donde está, y una línea en el Inbox propone esperar (o volver a iniciar sesión, si caducó) o pasar el trabajo a otro agente. Cada cambio queda registrado en `Ajustes › Agentes y modelos › Cambios de cuenta` y en `hubctl accounts history`.
- **Cambiar a mano en una terminal de Quilt**: Elige otra de tus cuentas en la etiqueta de cuenta de la cabecera de la terminal y confírmalo (ver la sección de cambiar de cuenta en [Terminales](terminals.md)). Una terminal que corre dentro de un shell vuelve a arrancar el agente en la misma terminal tras `/exit`, con ` hubctl account exec <cuenta> -- <agente>` precedido de un espacio, en la carpeta de esa cuenta (ningún token aparece en pantalla, en el historial ni en `ps`); una terminal que ejecutó el agente directamente continúa en una terminal nueva. Una terminal abierta fuera de Quilt solo recibe el aviso y la orden que ejecutar. En una terminal, `hubctl accounts switch` muestra primero lo que cambiaría y solo cambia después de que confirmes.
