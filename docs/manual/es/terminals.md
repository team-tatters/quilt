---
title: Terminales
description: Terminales que abres dentro de la app y que siguen funcionando al cerrarlas. Iconos e indicadores de estado, la barra de teclas del móvil y el puente de terminal que conecta al hub los agentes de una terminal.
---

# Terminales

**Terminals**, en la barra de iconos, abre dentro de la consola terminales de la máquina donde se ejecuta el hub. Estas terminales las mantiene un proceso guardián (`quilt-term`) que funciona aparte del hub, así que, aunque cierres la pestaña, salgas de la app o reinicies el hub, el programa que hay dentro sigue en marcha. Cuando la vuelves a abrir, regresa la pantalla de todo ese tiempo. Solo desaparecen al reiniciar la máquina. Un agente que inicias en una terminal se conecta al hub como **puente de terminal** y se intercambia trabajo con las demás sesiones.

## Abrir

1. Pulsa el `+` del panel Terminals y se abre el panel new terminal.
2. Elige la **carpeta**. Elígela en el árbol de carpetas de la máquina donde se ejecuta el hub, o escribe `~/…` en la línea de ruta. Las carpetas recientes y los nodos de carpeta de esta máquina aparecen arriba como accesos directos.
3. En **what to run**, elige qué iniciar: Shell, Claude Code, Codex o Antigravity. Los agentes que no están en esa máquina aparecen desactivados con `not found on <nombre del hub>`. En la línea de abajo puedes cambiar los argumentos de ejecución (por ejemplo, `claude --resume`).
4. Si el agente (Claude Code o Codex) tiene dos cuentas o más, debajo aparece **account**. Cada cuenta muestra el correo con la sesión iniciada y su uso de 5 horas y de 7 días; la última fila es la carpeta propia del agente (`~/.claude`, `~/.codex`), con la misma sesión que fuera de Quilt. Al elegir una, la línea que se ejecutará pasa a ser `hubctl account exec <cuenta> -- claude`: ves antes lo que se va a ejecutar, y no se ejecuta nada hasta que pulsas el botón. La última cuenta que elegiste, aquí o al cambiar la cuenta de una terminal, ya viene elegida. Una cuenta sin sesión iniciada o desactivada aparece deshabilitada, con el motivo.
5. Pulsa `open terminal` y la terminal aparece en una pestaña.

Aunque la abras con una línea, se ejecuta dentro de una shell de inicio de sesión, así que el PATH es el mismo que en tu terminal habitual, y al terminar el agente queda la shell. `new terminal`, en la paleta de comandos (⌘K), abre el mismo panel, y `new shell in home` abre una shell en tu carpeta de inicio sin preguntar.

La cuenta se aplica al agente que se inicia en ese momento. Si lo terminas y escribes solo `claude` en esa shell, se inicia con su propia carpeta. En una carpeta que esa cuenta no ha abierto antes, Claude Code puede preguntar en la terminal si confías en ella.

![Abrir una terminal nueva: eliges una carpeta de la máquina donde se ejecuta el hub y qué ejecutar en ella (shell, Claude Code, Codex, Antigravity).](/captures/topic-new-checked.webp)

## Sigue funcionando aunque la cierres

Cerrar una pestaña es separar la pantalla. La terminal se queda en la lista del panel Terminals y, si la pulsas para volver a conectarte, regresan la pantalla actual y la salida anterior (5.000 líneas por defecto). Varias pantallas (el Mac y el móvil) pueden estar conectadas a la vez a una terminal, y lo que escribes en una se ve al instante en la otra.

Hay dos formas de terminar una terminal. Si el programa de dentro termina (`exit` en la shell), desaparece sola de la lista. O bien, pulsa `close terminal` en el panel Name and icon que abre el `…` de la fila: termina el programa de dentro y la cierra (pregunta una vez).

## Iconos e indicadores de estado

Aquí es donde encuentras, cuando tienes varias terminales abiertas, la que espera tu turno. Las pestañas y las filas del panel muestran lo mismo. El **icono** delante del nombre indica qué se ejecuta (el símbolo de Claude Code, Codex o Antigravity; para lo demás, un icono de terminal), y la **marca** detrás del nombre indica qué ha pasado.

| Marca | Nombre | Significado |
|---|---|---|
| Anillo que gira | working | Está trabajando ahora |
| Punto relleno | needs you | Es tu turno. Lo que estaba trabajando se detuvo y no lo has mirado desde entonces, o el puente de esa terminal tiene algo sin leer |
| Anillo vacío (color de acento) | new output | Hubo una salida corta o una campana después de que lo miraras |
| Anillo vacío (color atenuado) | ended | El programa terminó con normalidad |
| Anillo vacío (color de error) | ended with an error | Terminó con un código distinto de 0. La información emergente muestra el código |

Las pestañas en needs you y new output cambian al color de acento, y vuelven a la normalidad cuando pones esa pestaña delante. Cada consola recuerda por su cuenta qué has visto.

**Cuánto se ha usado de la conversación.** En las terminales donde se ejecuta Claude Code, Codex o Antigravity, delante de la marca se ve cuánto se ha usado de la conversación, con un número y una barra corta (en la pestaña y en la cabecera del panel). A partir del 80 % se ve en color de aviso. En la fila del panel es, en cambio, un pequeño anillo: el arco es lo llena que está la conversación, verde por debajo del 60 %, color de aviso desde el 60 % y color de error desde el 80 %, y los números están en su información emergente. La fila del agente predeterminado muestra su sesión, la de un nodo su sesión más llena, y una fila sin lectura no tiene anillo. La información emergente dice de dónde y cuándo se leyó, y si no hay ningún valor leído o tiene más de 5 minutos, en lugar de 0 % aparece un guion con el motivo. Con este porcentaje se propone la continuidad que se explica más abajo.

**Cambiar el nombre y el icono.** Haz clic derecho en una pestaña o fila, o pulsa el `…` de la fila, y se abre el panel **Name and icon**. Escribe el nombre, elige un icono de la cuadrícula o escribe un carácter (también vale un emoji) en Or type, y pulsa `Save`. Sirve para distinguir varias terminales abiertas en la misma carpeta. Si dejas ambos vacíos y guardas, vuelven a los que se eligen automáticamente. Los cambios se guardan en el hub y son iguales en los demás dispositivos.

**Cambiar el dibujo de los iconos.** Los iconos de la cuadrícula son archivos SVG que están en `console/src/assets/terminal-icons/` del repositorio. Se cambian sobrescribiendo un archivo con el mismo nombre o añadiendo uno nuevo y volviendo a compilar la consola. Hay tres requisitos: que sea SVG, que tenga `viewBox="0 0 24 24"` y que el nombre del archivo tenga de 2 a 32 caracteres entre minúsculas inglesas, números y guiones. Si dibujas con `currentColor`, sigue el color del texto de alrededor. Esto es tarea de quien compila la app por su cuenta; los demás solo eligen en Name and icon.

## El aspecto de la terminal

La fuente, el tamaño de letra (8–32), el margen, el cursor y el tema se eligen en `Ajustes › Terminal › Apariencia del terminal`. La vista previa de arriba se dibuja igual que una terminal abierta y sigue visible al bajar. Mientras señalas una opción, como una fuente o una forma de cursor, la vista previa la muestra antes; al elegirla, las terminales abiertas también cambian. Se guarda en el hub, así que el Mac y el móvil conectados a ese hub ven el mismo aspecto.

- **Fuente.** Cada fila es una muestra escrita en esa fuente. Solo se ve si está instalada en el dispositivo; si falta, se avisa y se usa la fuente predeterminada.
- **Tamaño y margen.** El tamaño se cambia con `−` y `+`; el margen es Ninguno, Normal o Amplio. Para otro tamaño en un solo dispositivo, elige `Tamaño de letra en este dispositivo` (vacío, sigue el del hub).
- **Cursor.** La forma es Bloque, Barra o Subrayado, y el parpadeo se puede apagar. Un programa de la terminal puede cambiar el cursor.

### Temas

![Apariencia del terminal: la vista previa arriba; debajo, cómo elegir el tema y las tarjetas de temas.](/captures/guide/terminal-look.webp)

Los temas son tarjetas con una muestra de colores. Hay seis incluidos (Quilt, Catppuccin Frappe · Mocha · Latte, TokyoNight, GitHub Light Default). Pon `Cómo elegir` en `Según claro u oscuro` para elegir un tema para claro y otro para oscuro; las terminales siguen entonces el esquema de color (`Ajustes › Apariencia`) y, con Sistema, el brillo del dispositivo. `Un solo tema` usa el mismo en los dos.

`Hacer más legible el texto tenue` dibuja los colores tenues del tema actual para que destaquen del fondo. La línea dice cuántos colores cambian.

### Tus propios temas

`Tema nuevo` abre un editor que parte de los colores del tema en uso; `Copiar y editar` en una tarjeta incluida abre el mismo editor. Cambia el nombre, los seis colores del terminal (fondo, texto, cursor, texto bajo el cursor, selección, texto seleccionado) y los dieciséis colores ANSI, con un selector o como `#rrggbb`, y compruébalos en la vista previa del editor. Los colores difíciles de leer se señalan, pero puedes guardar. Las terminales abiertas no cambian hasta `Guardar y aplicar`, y al cerrar con cambios se pregunta antes.

La tarjeta de un tema tuyo tiene `Editar` y un menú `…` (renombrar, duplicar, eliminar). Eliminar solo lo quita de la lista, el archivo queda en el hub y, si está en uso, se dice a cuál vuelves. Si tienes un texto en formato de tema de Ghostty, pégalo en `Pegar un tema · escribirlo` y pulsa `Añadir tema`. Ahí se escriben también un nombre de fuente que no esté en la lista y el margen en píxeles.

Copiar, pegar y los enlaces son de cada dispositivo, así que la última línea de la apariencia del terminal lleva allí, y la última línea de la sección de enlaces vuelve.

## Los colores de la app: tema de la app

En `Ajustes › Apariencia`, en `Tema de la app`, elige Predeterminado, Lino, Vino o Resaltado. Cambia los colores de fondo, acento y líneas; claro y oscuro siguen el `Esquema de color` (Sistema, Claro, Oscuro). La elección se guarda solo en este dispositivo.

Con `Ajustar los terminales al tema de la app` activado, las terminales de este dispositivo usan la pareja del tema de la app (un tema para claro y otro para oscuro). El mismo interruptor está en la apariencia del terminal. Mientras está activado no se puede elegir un tema aparte; desactívalo para volver a elegir. Los temas del hub y los demás dispositivos no cambian. Guardar un tema nuevo con él activado lo desactiva.

## Cambiar los atajos de teclado

`Ajustes › Atajos de teclado` muestra los comandos de la consola por grupos. Busca por nombre o por tecla (por ejemplo `cmd+k`). Las apps del móvil no tienen esta página. Las teclas cambiadas se guardan solo en este dispositivo, y las ayudas emergentes muestran las nuevas. `Settings…` del menú de la app de Mac también sigue tu tecla.

![Atajos de teclado: cada comando por grupo, con dónde se escucha, sus teclas y el botón para cambiarlas.](/captures/guide/shortcuts.webp)

1. Pulsa `Cambiar` en una fila (`Asignar` si el comando no tiene tecla) y pulsa la combinación; se guarda al momento. Esc cancela y Backspace borra la tecla.
2. En los comandos con los números de pestaña (1–9) o las flechas, una combinación vale para todos.
3. `Deshacer` o `Restablecer` devuelven una fila; `Restablecer todo` (pregunta una vez) las devuelve todas.

Los choques se resuelven ahí mismo.

- **Una tecla que usa otro comando.** Elige `Pasar a este comando` o `Cancelar`. Si se escuchan en sitios distintos y no chocan, solo se avisa.
- **Una tecla que usan los programas de la terminal.** Se avisa de que el shell o el agente dejará de recibirla, con `Cancelar` preseleccionado. `Asignar igualmente` la mantiene.
- **Una tecla que el sistema toma antes**, o **una que se pulsa al escribir**, no se puede asignar. Para esta última, mantén Ctrl, Alt o ⌘.
- **Una tecla del menú de la app de Mac** no se puede mover.

Arriba se cuentan las teclas que se solapan y las que tapan teclas de la terminal; `Mostrar solo estas` deja solo esas filas. Para enviar una vez una tecla tapada a la terminal, asigna una tecla a `Enviar la siguiente tecla al terminal`, púlsala en la terminal y luego la tecla que quieras enviar. Al principio no tiene tecla.

**Tres teclas cambiadas en Windows y Linux.**

- Dentro de una terminal, Ctrl+3 a Ctrl+8 van al programa de la terminal. Ctrl+1, 2 y 9, y Ctrl+1 a 9 fuera de una terminal, siguen trayendo una pestaña al frente.
- Una ventana de terminal aparte se cierra con Ctrl+F4.
- Ctrl+Shift+W en esa ventana aparte termina la terminal, como en la ventana de trabajo.

## Pulsar rutas y URL

Las URL y las rutas de archivos y carpetas que aparecen en la terminal se subrayan y se pueden pulsar. Una URL se abre en el navegador o se copia; un archivo se abre con su programa predeterminado, se muestra en el Finder o se copia su ruta; una carpeta se abre en el Finder o abre una terminal nueva en ella. Si pulsas manteniendo ⌘, se hace la acción predeterminada directamente, sin panel. La acción predeterminada se elige en `This device › Terminal links`. Un archivo ejecutable no se abre, elijas lo que elijas; solo se muestra en el Finder.

![Una terminal que mantiene el hub. Al pulsar una ruta de la salida, abres la carpeta, abres ahí mismo una terminal nueva o copias la ruta.](/captures/terminal-link-folder.webp)

**Introducir archivos como rutas (app de escritorio).** Si arrastras un archivo del Finder a la terminal, o pegas con Cmd+V un archivo copiado, se escribe la ruta de ese archivo. Si en el portapapeles solo hay una imagen, como una captura de pantalla, se guarda como PNG y se escribe su ruta. Sirve para enseñarle una pantalla al agente. Si lo sueltas en la terminal de otra máquina, el archivo se envía a esa máquina y se escribe la ruta donde se recibió ([Enviar archivos](files.md)).

**Copiar.** En el Mac, Cmd+C copia el texto seleccionado; en Linux y Windows, Ctrl+Shift+C. Ctrl+C siempre es de la terminal. El menú del clic derecho tiene Copy, Copy as shown, Paste, Select All y Clear. Lo que copia por su cuenta un programa dentro de la terminal (OSC 52; por ejemplo, el texto que seleccionas con el ratón en la pantalla de Claude Code, o tmux y vim al otro lado de ssh) también va al portapapeles si es la terminal que acabas de pulsar o en la que acabas de escribir. Copiar al seleccionar se activa en `This device › Copy and paste` (al principio está desactivado).

## Líneas guardadas

Si guardas en el hub las líneas que escribes a menudo, puedes usarlas en todas las pantallas conectadas a ese hub. En el panel de terminal nueva las eliges como lo que vas a iniciar, y en una terminal conectada las insertas pulsándolas en commands. En cada línea decides si también se pulsa Enter, y las editas en edit saved lines…. Caben hasta 50 líneas.

## En el móvil

Con el ancho de un móvil, debajo de la terminal aparece una **barra de teclas**. Tiene el lápiz (campo de texto), el clip (adjuntar archivos), Esc, Tab, ⇧Tab, Ctrl y las flechas, y al deslizarla de lado aparecen `/ - | ~`. Los botones del extremo derecho despliegan las líneas guardadas, el agente (la lista de comandos de barra), la shell, vim y el grupo de teclas F.

- El **lápiz** abre sobre la barra un campo de texto normal. Escribe aquí el texto que necesita composición con un método de entrada (por ejemplo, coreano o japonés), o los textos largos, y pulsa `insert` (solo lo inserta) o `send ↵` (lo inserta y pulsa Enter).
- El **clip** sube una foto o un archivo a la máquina del hub y pone su ruta en la línea de entrada. Hasta 25 MB por archivo, y se borra al cabo de un día.
- Mantén pulsado para seleccionar texto y pulsa Copy. Copy vuelve a unir las líneas cortadas por el ancho de la pantalla; si necesitas el texto tal como se ve, usa Copy as shown.

![Escribir en una terminal desde el móvil. Las teclas que no tiene el teclado del móvil están en la barra de teclas de abajo.](/captures/android-phone-terminal-write-412.webp)

Los demás dispositivos (el móvil, la consola de otro PC) necesitan permiso para usar las terminales de esta máquina. En la máquina del hub, activa machine terminals para ese dispositivo en `<hub> settings › Incoming: connected here`. Estas terminales son una shell fuera de los nodos, es decir, la propia máquina, así que dáselas solo a dispositivos de confianza. Los detalles están en [Móviles y dispositivos](phone.md).

## Conectar al hub los agentes de una terminal

Puedes conectar al hub el Claude Code, el Codex y el Antigravity (`agy`) que inicias en una terminal como siempre. Basta con configurarlo una vez, con el asistente `Connect agents` ([Primeros pasos](getting-started.md)) o con un comando en la terminal.

```bash
hubctl mcp install          # todos los de esta máquina: Claude Code, Codex y Antigravity (con claude, codex o antigravity, solo uno)
hubctl mcp remove           # deshacerlo
```

A partir de ahí, cuando inicias un agente en una terminal, esa terminal se conecta al hub como la sesión `term.<nombre de la carpeta>`. Ese lugar es el **puente de terminal**. Lo que se envía al puente espera en el buzón de esa sesión hasta que el agente de la terminal lo lea. Si el agente está en reposo sin mirar el correo, el hub escribe una línea en la terminal para avisarle (ver el aviso de correo, más abajo).

- **Recibir.** Lo que envías desde la app, y las preguntas y tareas de otras sesiones, esperan en el puente. El agente los lee con `hub_inbox` y responde con `hub_reply`.
- **Preguntar.** Si el agente llama a `hub_send` con ask y wait, la respuesta vuelve en la misma llamada.
- **Nombres aproximados.** Puedes decir algo como "busca hello.txt en el nodo dev de la app Quilt". El hub le comunica al agente los nodos, las colecciones de documentos y los hubs conectados, y si un nombre coincide con uno solo, vale.
- **Despertar al instante (solo Claude Code).** Si lo inicias con `claude --dangerously-load-development-channels server:quilt`, el turno empieza en cuanto llega lo enviado. Si no, espera hasta que el agente mire su buzón o hasta que el hub escriba el aviso de correo.

### La pantalla Terminal bridges

La pantalla del hub tiene una pestaña **Terminal bridges** (también se abre desde la paleta de comandos); muestra los puentes del hub que estás mirando. En un teléfono sigue en `Terminals › Bridges`. A la izquierda aparece una tabla con una fila por puente (carpeta, agente, qué terminal es, estado here · away · left y número de no leídos), y a la derecha, el registro de lo que pasó por el puente elegido. Las filas entrantes del registro indican su estado con `waiting · not read`, `read 14:02` o `answered`.

- **Send a message** envía un mensaje a ese puente.
- **Go to terminal** te lleva a esa terminal, si es una terminal que abrió Quilt.
- **Forget** quita del hub un puente que se ha ido. Un puente que se ha ido y no tiene nada sin leer desaparece solo al cabo de 7 días.

![La pantalla Terminal bridges: una fila por cada agente iniciado en una terminal (estado y número de no leídos) y el registro de lo que pasó por el puente elegido. Las rutas de carpeta están enmascaradas.](/captures/guide/terminals.webp)

Una terminal conectada sigue las mismas reglas que las demás sesiones del hub. Los comandos que no son de lectura (`hub_exec`) pasan por las reglas de aprobación y el consentimiento de una persona.

## Continuidad: Terminal continuity

El Claude Code, el Codex o el Antigravity de una terminal que abriste tú también pueden continuar en una conversación nueva cuando la conversación se llena. El hub lo propone y una persona (o HighFive) decide. La renovación de las sesiones que inicia el hub (70 %) es aparte ([HighFive y Jobs](highfive.md)).

1. **Propuesta.** Cuando la conversación está al 80 % o más y esa terminal está en reposo (20 segundos sin salida ni pulsaciones), aparece en Needs you del Inbox una fila "<nombre> is at N% and idle" (etiqueta `handoff`) y llega una notificación. Aparece una sola vez por conversación; si el porcentaje sube, solo cambia el número.
2. **Decidir.** `Hand off now` sigue adelante, `Not now` no vuelve a preguntar hasta que esa conversación llegue al 90 %, y `Later` solo la aparta. Si no hay respuesta en 10 minutos y HighFive está activado, decide HighFive.
3. **El paso.** Cada vez que la terminal está en reposo, el hub escribe un paso: le pide que escriba un archivo de traspaso; cuando el archivo existe, escribe el comando de conversación nueva (`/clear` en Claude Code y Antigravity, `/new` en Codex), y le pide que lea ese archivo y continúe. Una franja bajo la cabecera del panel muestra los tres pasos y `Stop`.
4. **Cuándo se detiene.** Si escribes algo mientras tanto, se detiene (`Resume`, `Cancel handoff`), y si el archivo no aparece en 3 minutos, se detiene sin cambiar la conversación. Lo hace con una terminal cada vez, y no lo hace mientras los turnos automáticos están detenidos por el límite de uso.

**Ajustes.** En `<hub> settings › Terminal continuity` fijas `Propose at` (80 % por defecto, se puede desactivar), `Wait for an answer` (10 minutos por defecto; después, HighFive si está activado), `While you type` (se detiene si alguien escribe; no se puede desactivar) y `New hub mail` (el aviso de correo, más abajo). **Signals** es de dónde se lee el porcentaje: cada agente de una terminal le dice a Quilt lo llena que está su conversación, y ese número es lo que dispara la propuesta de arriba. Mira aquí cuando una terminal llena nunca recibe una propuesta. Claude Code y Antigravity lo comunican con la línea de estado, así que aquí se hace `Install`. Antes de cambiar nada, muestra el statusLine del archivo de ajustes antes y después; la salida de la línea de estado original se sigue viendo, y con `Remove` vuelve el comando original tal cual. Codex no necesita instalar nada: el hub lee el registro de esa terminal.

### Permisos y preguntas

Cuando Claude Code en un terminal pide un permiso o te hace una pregunta, y estás en una consola (usada en los últimos 5 minutos) o acabas de escribir en ese terminal (en 2 minutos), pregunta en el terminal como antes. Si HighFive está activado para ese terminal, estar ante una consola no cuenta: la petición llega a la Inbox y HighFive responde al momento (`hubctl highfive on --wait 5m` te deja ese tiempo primero), salvo mientras escribes allí: entonces espera a que dejes de teclear, y una tecla pulsada mientras espera una pregunta la lleva al terminal al momento. Cuando no hay nadie, espera en la Inbox, y tu respuesta desde una consola o un teléfono vuelve al agente. Un permiso tiene `Allow` y `Deny`; una pregunta tiene sus opciones y una casilla para tus propias palabras, y varias preguntas se responden en un solo elemento. Con HighFive desactivado, espera hasta 10 minutos y el terminal vuelve a preguntar. Codex solo pasa los permisos; Antigravity no pasa nada. Haz `Install` por agente en `<hub> settings › Terminal continuity › Permissions & questions`. Antes se muestran los hooks del archivo de ajustes antes y después, tus propios hooks se quedan, y `Remove` solo quita lo que Quilt puso. Con el hub apagado, el hook no hace nada y el terminal pregunta.

### Aviso de correo

Si en el buzón del puente hay correo sin leer y la terminal está en reposo (20 segundos sin salida ni pulsaciones), el hub escribe una línea en esa terminal y pulsa Enter: `[Quilt] New mail waits in your hub mailbox. Read it with hub_inbox and handle it (answer each with hub_reply).` El correo solo se da por atendido cuando el agente lo lee con `hub_inbox`. Si sigue sin leer, el hub vuelve a avisar a los 5 minutos, y otra vez 20 minutos después. Avisa como máximo tres veces del mismo correo. Mientras en una terminal haya sin leer correo del que ya avisó, avisa del correo nuevo junto con ese, como pronto 5 minutos después del último aviso. A los agentes que abren un turno por su cuenta cuando llega correo, como un Claude Code iniciado con despertar al instante, al principio no les escribe nada, y escribe la misma línea si el correo sigue sin leer pasados 2 minutos. Mientras estás escribiendo en esa terminal, aplaza el aviso, y lo da cuando llevas 1 minuto sin escribir y la terminal está en reposo.

Mientras la terminal espera tu respuesta a un permiso o a una pregunta, no escribe nada: una línea sobre la terminal dice que no se ha avisado del correo, y el hub avisa cuando hayas respondido y la terminal esté en reposo. Tampoco escribe si no puede leer la pantalla o si no se ve una línea de entrada en reposo. Por ahora solo reconoce las de Claude Code, Codex y Antigravity, así que a otros agentes no les escribe esa línea. Tampoco escribe si no puede confirmar que hay un agente en primer plano en la terminal: cuando usas el agente dentro de tmux, cuando hay otro programa en primer plano o en Windows. Tampoco reconoce siempre a un agente iniciado con `npx` o con tu propio script de shell. En una terminal así no se escribe la línea, y del correo que sigue sin leer a los 20 minutos te avisa el Inbox.

Si el agente ha salido de la terminal y no ha vuelto pasados 3 minutos, el Inbox te dice el nombre de la terminal y quién envió el correo. Aquí no se incluye el correo que llegó hace más de un día. El Inbox también te avisa del correo que sigue sin leer 20 minutos después del tercer aviso, y del correo del que el hub no ha podido avisar durante 20 minutos, por ejemplo porque sigue abierta una petición de permiso. Si fue porque el agente estaba trabajando, la notificación lo dice, y el hub avisa en la terminal cuando termina el turno. Esa notificación se cierra cuando el agente lee el correo o cuando se elimina la sesión. Si desactivas `New hub mail`, en `<hub> settings › Terminal continuity`, no se escribe nada en la terminal. Aun así, el Inbox te sigue avisando del correo de una terminal de la que el agente ha salido.

## Cambiar de cuenta

Cuando el agente de una terminal (Claude Code o Codex) tiene un grupo de cuentas con dos o más, aparece una etiqueta de cuenta en la cabecera de la terminal. Púlsala para ver las cuentas del grupo con su uso de 5 horas y de 7 días; la cuenta actual y una que ha llegado a su límite no se pueden elegir. Elige una y primero se muestra qué cambiará (la terminal, la cuenta de después, la conversación); solo cambia cuando pulsas `Switch`. `Cancel` no cambia nada.

- Si el agente corría dentro de un shell, Quilt escribe `/exit`, vuelve a arrancar el agente con esa cuenta en la misma terminal y, cuando aparece el prompt, escribe una frase para que continúe. Una terminal que abrió el agente directamente, sin shell, continúa en una terminal nueva en la misma carpeta.
- Si escribes mientras cambia, se detiene ahí.
- Solo se puede cambiar una terminal en la que Claude Code o Codex corre en primer plano y que está unida al hub. Una terminal con solo un shell, o con otro programa, dice el motivo en una línea.
- Al llegar a un límite, Quilt no cambia por sí solo a otra cuenta del mismo agente. El Inbox te avisa y ofrece esperar o pasar el trabajo a otro agente (ver la sección de varias cuentas de [Nodos](pieces.md)). Los cambios quedan en Account switches, en la página Continuity de los ajustes.

## Lo que no funciona

- Si reinicias la máquina, las terminales y los programas que hay dentro desaparecen.
- Las terminales de los nodos (servidores remotos, contenedores) no se conservan.
- Los hubs de Windows no tienen esta función. En Linux está incluida en la compilación, pero no hay constancia de que se haya probado.
- La línea completa aparece en `ps` de esa máquina, así que no pongas secretos en la línea.


## HUD integrado: Built-in HUD

`hub-mcp --statusline` incluye un renderizador Go sin dependencias externas. Las líneas de estado de Claude Code y Antigravity se sincronizan con `TerminalHead` en la consola en un único viaje `terminal_context` (modelo, contexto, cuenta, cuota 5h/7d, correo, aprobaciones y HighFive).

- **Tres modos**: `Built-in` (predeterminado en Go, conservando el comando previo para restaurarlo byte a byte al hacer `Remove`), `Fallback` (ejecuta tu comando con límite de 1.5 s y recurre al HUD integrado si falla o queda vacío) y `Wrap existing`.
- **Diseño e interruptores**: Configura `Two lines`, `Compact` o `Auto` (<96 columnas en una línea) y cada segmento (coste y líneas modificadas desactivados por defecto) en `<hub> settings › Built-in HUD` o con `hubctl hud status|preview|set`. Los límites no bloqueantes (200 ms hub, 80 ms Git) y `~/.quilt/hud-cache.json` evitan bloquear la TUI.
- **Herramienta MCP (`hub_hud_status`)**: Codex y otros clientes MCP pueden consultar el mismo HUD integrado mediante `hub_hud_status`.
