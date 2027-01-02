---
title: Primeros pasos
description: En un Mac, desde instalar Quilt, poner en marcha el hub y conectar los agentes hasta pasar tu primer trabajo y aprobarlo en el Inbox.
---

# Primeros pasos

Este capítulo te acompaña en un Mac desde el principio hasta pasar tu primer trabajo. La app de escritorio para Linux tiene las mismas pantallas. Para un PC con Windows o un servidor Linux sin pantalla, consulta [Instalar, actualizar y revertir](install.md). Son cuatro pasos: poner en marcha el hub → conectar los agentes → añadir un nodo → pasar el primer trabajo.

## Lo que necesitas

- Un Mac con Apple silicon.
- Un agente instalado y con la sesión iniciada para usarlo como agente predeterminado: Claude Code, Codex o Antigravity.
  - Claude Code: instálalo con `curl -fsSL https://claude.ai/install.sh | bash` e inicia sesión con `claude auth login`.
  - Codex: instálalo con `npm install -g @openai/codex` e inicia sesión con `codex login`.
  - Antigravity: inicia sesión con tu cuenta de Google la primera vez que ejecutes `agy`.
- Tailscale, si quieres conectar un móvil u otras máquinas.
- tmux para usar sesiones de shell, y Docker Desktop para usar nodos de contenedor.

Puedes instalar el agente más tarde. En ese caso, pon en marcha el hub sin agente predeterminado y elígelo después.

## 1. Abrir la app y poner en marcha el hub

1. [Descarga Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg), ábrelo y mueve Quilt a la carpeta Aplicaciones. Durante la CBT, la descarga pública es la app para Mac.
2. Abre Quilt. La app para Mac está firmada con Developer ID y notarizada por Apple, así que macOS solo pregunta una vez si quieres abrir una app descargada de internet.
3. Si esta máquina no tiene hub, en lugar de la ventana de trabajo se abre la **ventana de bienvenida**. Su carril de la izquierda muestra Welcome, las cuatro paradas de Inicio (Configurar el hub, Conectar agentes, y dos marcadas `opcional`: Añadir un nodo y Otros dispositivos) y Listo. La que eliges aparece a la derecha. `Empezar` en Welcome lleva a Configurar el hub, que muestra la pantalla de revisión de la primera instalación. La consola del móvil y del navegador no tiene esta ventana: allí se abre primero `Ajustes › Instalación, actualización y copia`.

La pantalla de revisión te muestra cuatro cosas y te deja elegir antes de pulsar nada. Como dice su primera línea, nada cambia hasta que pulsas `Configurar el hub`.

| Grupo | Qué eliges |
|---|---|
| **Agente predeterminado** | El único agente de este hub que recibe trabajo. Cada fila muestra la versión, la ruta y el estado de la sesión (`sesión iniciada`, `sin sesión iniciada`, `login expired`, `login not known`). Entre los que tienen la sesión iniciada, el primero en el orden Claude Code, Codex y Antigravity viene elegido como `recomendado`. En una fila sin sesión iniciada, `Iniciar sesión` abre un panel de terminal de Quilt justo debajo de la fila y ejecuta allí el comando de inicio de sesión de ese agente. Plegar el panel de terminal con `hide terminal` no detiene el inicio de sesión, y cuando termina Quilt vuelve a comprobar solo. En Antigravity el primer arranque es el inicio de sesión, y ese arranque solo termina cuando sales de él. Pulsa `Comprobar de nuevo` después de salir |
| **Otros dispositivos** | `Permitir otros dispositivos`. Si lo dejas activado, el hub acepta móviles y otros hubs en la dirección de Tailscale de esta máquina. Si no tienes Tailscale, propone la dirección de red privada de esta máquina con un aviso ([Móviles y dispositivos](phone.md)) |
| **Se ejecuta en segundo plano** | `Mantener el hub en ejecución`. Los agentes y las conexiones siguen aunque cierres la ventana de Quilt. En el Mac, la app registra el hub que lleva dentro como su propio ítem de inicio, así que ese ítem aparece como Quilt en los ítems de inicio de los Ajustes del Sistema. En la versión actual está siempre activado |
| **Qué puede hacer el agente predeterminado** | Qué hace el agente predeterminado elegido sin preguntar, y las reglas de aprobación que se usan al principio. Los hubs nuevos también hacen pasar por las reglas de aprobación las llamadas a herramientas del propio agente predeterminado ([Reglas de aprobación](gate-policy.md)) |

Cuando hayas elegido, pulsa `Configurar el hub`. Verás los pasos uno tras otro: comprobar esta máquina, instalar el hub, escribir las reglas de aprobación, iniciar el agente predeterminado, aceptar otros dispositivos, registrar el servicio en segundo plano y comprobar que el hub responde. Si decidiste no aceptar otros dispositivos, ese paso desaparece y son seis. Cuando terminan los pasos, aparece la pantalla "The hub is running on …". Aunque salgas de la pantalla, la puesta en marcha continúa.

**Hasta que el hub responda: Hub en este Mac.** En un Mac, mientras el hub de esta máquina no responde, la parada Configurar el hub se convierte en la tarjeta `Hub en este Mac`. Las tres paradas siguientes y el `Siguiente` de la ventana quedan bloqueados (con el motivo en una frase al lado). Antes de preguntarte nada, Quilt intenta arreglar el problema por sí mismo, dos veces como mucho, y muestra lo que hace línea a línea:
  - vuelve a leer el estado del servicio
  - retira un hub antiguo y un archivo de servicio antiguo que hayan quedado (el archivo se mueve a `~/.quilt/service-backup/`, nunca se borra)
  - lo registra de nuevo y espera
  - busca al final del registro del hub un fallo conocido (puerto en uso, permisos de la carpeta personal, versiones distintas) y lo arregla. Cuando el hub responde, Quilt pasa a Conectar agentes sin que pulses nada. Si el hub aun así no responde, te queda una sola cosa que hacer:

- Quilt está desactivado en Ítems de inicio: un dibujo de dónde activarlo y `Abrir Ajustes del Sistema`. Actívalo y vuelve; Quilt lo nota y sigue.
- macOS rechazó el registro: el motivo de macOS en una línea y `Reintentar`. Las palabras originales de macOS quedan plegadas en `las palabras del hub`.
- El hub no responde: el diagnóstico en una línea, `Reintentar` y `Copiar diagnóstico`. Antes de que copies, Quilt muestra lo que se va a copiar: la versión, la versión de macOS, el estado del servicio, los intentos automáticos y las últimas 50 líneas del registro (con la carpeta personal como `~`).

Bajo la tarjeta, los permisos van en dos columnas. **Necesario ahora** tiene solo Run in the background (Ítems de inicio). Los de **Al activar una función**, como las notificaciones o la red local, se te piden cuando activas esa función.

![La pantalla final de la primera instalación: el hub en marcha, con el agente predeterminado, los demás dispositivos, el servicio en segundo plano y las reglas de aprobación en una línea cada uno, y debajo Conectar agentes. El nombre de la máquina está enmascarado.](/captures/guide/install.webp)

Si no hay ningún agente con la sesión iniciada, `Configurar el hub` se desactiva y aparece `configurar sin agente predeterminado`. Pulsa `configurar sin agente predeterminado` y elige el agente predeterminado más tarde en `Ajustes › Agentes y modelos › Agente predeterminado`. La fila del agente predeterminado en la pantalla final también dice `no hay agente predeterminado: elige uno en` seguido de un enlace a esa sección. Si un paso falla, su fila muestra el motivo junto con `Reintentar` y `Mostrar el registro`.

**Un hub montado sin agente predeterminado aún no está terminado.** La primera parada de Inicio, Configurar el hub, muestra `requiere atención`. Su fila dice qué hacer con cada agente: `Iniciar sesión` para un agente sin sesión iniciada, o `Hacerlo el agente predeterminado` (que lleva a la sección Agente predeterminado) para uno que la tiene. Los primeros pasos del Summary muestran la misma fila. La ventana de bienvenida se abre una vez más para este hub (hasta que pulses `Later` o Listo en él), y si llegas a Listo sin agente predeterminado, vuelves a esta primera parada en su lugar.

**Later y Listo en la ventana de bienvenida.** `Later`, abajo a la izquierda, cierra la ventana y guarda la parada y el paso donde te quedaste. Para seguir desde ahí, pulsa `Continuar` en la tarjeta Inicio del Summary de la ventana de trabajo o en `Ajustes › Inicio`. `Atrás` y `Siguiente: <parada siguiente>` a la derecha (`omitir` en una parada opcional que no has empezado) recorren el carril, y `Open Quilt` en Listo abre el Summary de la ventana de trabajo. La página de una parada muestra su título una sola vez, en la cabecera de la ventana; la fila de debajo es su estado (`hecho`, `requiere atención`, `todavía no`), el motivo y `Empezar` o `Abrir`. Mientras esta máquina no tenga hub, la ventana de bienvenida se abre cada vez que se abre la app. También puedes volver a abrirla con `Configurar el hub`, en la fila del Summary que dice "Esta máquina aún no tiene hub".

## 2. Conectar los agentes de la terminal: Conectar agentes

`Conectar agentes`, debajo de la pantalla final, abre un asistente. Conecta a este hub el Claude Code y el Codex que usas a diario en la terminal, y da un rol e instrucciones al agente predeterminado y a cada nodo. Los pasos son Buscar → Elegir → Cambios → Comprobar.

- En **Buscar** eliges los agentes que vas a conectar. Claude Desktop también aparece en la lista.
- En **Elegir**, al elegir un rol, se escribe un borrador de instrucciones en la tarjeta Instrucciones de al lado. Se usa el texto tal como lo dejes.
- **Cambios** muestra el diff de los archivos que van a cambiar y los ajustes que van a cambiar en una tabla `Ajuste · Ahora · Después`.
- En **Comprobar** ves el resultado de aplicar los cambios y, si no te convence, lo deshaces con `Deshacer`.

Si pulsas `later`, vas al Summary del hub. El mismo asistente sigue disponible en `Ajustes › Agentes y modelos › Roles e instrucciones` y en la paleta de comandos (⌘K). En la terminal, `hubctl mcp install` hace la misma conexión ([Terminales](terminals.md)).

## 3. Añadir un nodo

Añade un lugar donde trabajen los agentes. Para empezar, basta con una carpeta de proyecto.

1. Elige Nodes en la barra de iconos y pulsa `+` (`Añadir un nodo`) en su panel. `Añadir un nodo`, en la paleta de comandos (⌘K), y la parada Añadir un nodo de `Ajustes › Inicio` abren el mismo panel.
2. En **Dónde**, deja `Este equipo` y escribe un nombre. El campo del nombre ya trae uno; haz clic en el campo y lo que escribas lo sustituye. Pulsa `Siguiente`.
3. En **Cómo**, elige `Carpeta`. Con `elegir…`, delante del campo de carpeta, elige la carpeta del proyecto en el árbol de carpetas que te muestra el hub y luego elige los agentes que trabajarán en ese nodo.
4. Pulsa `Siguiente` y pasa por **Instalar el shell de ejecución** (para una carpeta no hay nada que instalar) y **Hasta dónde**, donde eliges `Ejecutar tras aprobación` o `Ejecutar de inmediato`.
5. **Comprobar** lista los ajustes que van a cambiar. Pulsa el botón `Aplicar` (también dice cuántos cambios) y el nodo queda creado.

Si la carpeta tiene un `CLAUDE.md` o un `AGENTS.md`, aparece en el Summary una línea que pregunta si quieres adoptar ese archivo como instrucciones del hub (`Aceptar`, `Editar instrucciones`, `Descartar`). Los demás tipos de nodo están en [Nodos](pieces.md).

## 4. Pasar el primer trabajo y aprobarlo

El trabajo se le da al agente de una terminal. El agente predeterminado retransmite mensajes entre las sesiones de este hub y otros hubs, así que el campo de texto de su pantalla está bloqueado al principio (ver más abajo).

1. Con el `+` del panel Terminals de la barra de iconos, abre el panel de terminal nueva, elige la carpeta del proyecto y Claude Code (o Codex), y pulsa `Abrir el terminal`. Si pasaste por Conectar agentes en el paso 2, este agente se conecta al hub por el puente de terminal ([Terminales](terminals.md)).
2. Dile al agente de la terminal lo que quieres hacer. Por ejemplo: "Ejecuta las pruebas en el nodo dev y dime el resultado". El agente pasa el trabajo a la sesión del nodo con las herramientas del hub, o ejecuta comandos en el nodo.
3. Si se intenta hacer algo más allá de leer (escribir archivos, ejecutar comandos) en el nodo, las reglas de aprobación deciden. Lo que esté fijado en `ask` aparece en el **Inbox** como una aprobación. Aparece un número en Inbox, en la barra de iconos, y llega una notificación.
4. Selecciona esa fila en el Inbox y verás qué (el comando), dónde (el nodo) y por qué. Pulsa `Approve` o `Deny` (puedes añadir una nota), o déjalo para después con `Later`. Con el teclado, A aprueba y D rechaza. Aun así, hay filas que solo se deciden con sus propios botones, como las peticiones de conexión, las propuestas de flujos y el trabajo enviado por otro hub ([Inbox](inbox.md)).

![Una aprobación en el Inbox: el agente de una terminal quiere ejecutar un comando en el nodo srv, con Approve, Deny y Later.](/captures/guide/inbox.webp)

Un comando aprobado se ejecuta exactamente una vez, y el resultado queda en **Decided** del Inbox, con quién lo decidió y qué pasó después. Los detalles están en [Inbox](inbox.md).

**Para escribir directamente al agente predeterminado.** Abre el agente predeterminado (por ejemplo, `claude-1`) desde la pestaña **Agents** de la pantalla del hub. En lugar del campo de texto hay una línea, "Typing to the default agent is off — give work through a terminal", y un enlace `Terminals`. Si aun así quieres escribirle directamente, activa `Escribir al agente predeterminado` en el extremo derecho de la línea de cabecera de esa pantalla. El estado activado solo se queda en este dispositivo ([Hubs y el agente predeterminado](appliques.md)).

## Lo que ves la primera vez: tarjetas de guía y Prueba esto primero

La primera vez que abres el Summary, Terminals y el Inbox, aparece una vez arriba una tarjeta de guía breve. Trae dos frases sobre qué es la pantalla y para qué sirve, un botón para probarlo, `Cerrar` y un enlace a esa página del manual. En el Summary sale primero la tarjeta del hub y, al cerrarla, la de los nodos. En la tarjeta de nodos, `Crear una carpeta KB` abre el formulario de nueva colección de Documents y `Crear una carpeta de artifacts` abre Añadir un nodo con Host de artefactos elegido. Los dos botones preguntan primero el nombre y el lugar, y pulsarlos no crea nada todavía. Una tarjeta cerrada no vuelve a salir en este dispositivo; `Mostrarlos de nuevo` en la fila `Tarjetas de guía` de la página Apariencia de los ajustes las devuelve.

Bajo Te esperan, en el Summary, la tarjeta **Prueba esto primero** propone tres cosas: abrir una terminal, crear un nodo de KB o de artefactos y enviar una pregunta de prueba al Inbox (el agente predeterminado envía una pregunta corta). Cada botón hace lo suyo una vez, solo cuando lo pulsas, y lo que el hub ya tiene se marca solo. Cuando las tres están hechas, o pulsas `Ocultar`, la tarjeta desaparece. Las pantallas de nodos, Terminals e Inbox, mientras están vacías, dicen en una frase para qué sirven, con un enlace al manual.

## Ver hasta dónde has llegado: Ajustes › Inicio

**Ajustes › Inicio** muestra en una pantalla las cuatro paradas anteriores (Configurar el hub, Conectar agentes, Añadir un nodo, Otros dispositivos y hubs). Cada parada lleva `hecho`, `requiere atención` (con una línea de motivo) o `todavía no`, y `Abrir` o `Empezar` te lleva a continuar donde lo dejaste. La tarjeta Inicio del Summary del hub muestra lo mismo en una línea y desaparece cuando las cuatro están terminadas.

En la app de escritorio, el botón `Ajustes` al pie de la barra de iconos abre esta página Inicio mientras quede alguna de las cuatro paradas. Cuando todas están terminadas, abre la última página que miraste en la ventana de ajustes. `Ajustes…` en el menú de la app (⌘,; en Windows y Linux, Ctrl+,) hace lo mismo.

Debajo de las cuatro paradas hay una fila aparte, **Skills y plugins**. Puedes usar Quilt sin ella, así que no cuenta como parada. `Abrir` muestra los plugins y skills que han instalado los agentes de esta máquina ([Skills y plugins](skills.md)).

## Qué leer después

- Para aprobar desde el móvil, [Móviles y dispositivos](phone.md).
- Para ampliar o reducir lo que los agentes hacen sin preguntar, [Reglas de aprobación](gate-policy.md).
- Para abrir terminales e iniciar agentes dentro de la app, [Terminales](terminals.md).
- Para repartir un trabajo grande entre varias terminales, [Repartir el trabajo](work-split.md).
