---
title: Reglas de aprobación
description: Las reglas de aprobación, que deciden qué pueden hacer los agentes sin preguntar y qué debe esperar a una persona. La tabla de reglas, los puntos de partida, las pruebas y si el agente predeterminado también pasa por ellas.
---

# Reglas de aprobación

Cuando el agente de un nodo intenta hacer algo más allá de leer (cambiar archivos, ejecutar comandos, peticiones web), pasa por las **reglas de aprobación**. El resultado es uno de tres: se permite (allow) y se ejecuta al instante, se rechaza (deny), o espera en el Inbox hasta que responda una persona (ask). Es donde haces que se pregunte a una persona antes de cosas difíciles de deshacer, como un push o un despliegue. Las reglas se editan, se prueban y se guardan en la tabla de `<hub> settings › Node approval rules`.

![Las reglas de aprobación como una tabla de reglas, cada una con allow, ask o deny, guardadas a través del hub.](/captures/guide/gate.webp)

## Cómo deciden las reglas de aprobación

Las reglas se miran **de arriba abajo**. Decide la primera regla que coincide con la llamada.

- **allow**: se ejecuta tal cual.
- **ask**: espera a una persona (o a [HighFive](highfive.md), si está activado). Aparece en el Inbox como una aprobación.
- **deny**: se rechaza. Una llamada rechazada ni siquiera llega a HighFive.

Si no coincide ninguna regla, decide **default**. Un comando aprobado se ejecuta solo una vez exactamente. Si vuelve a llegar el mismo comando, se pregunta de nuevo.

## La tabla de reglas

Abre `<hub> settings › Node approval rules`. De arriba abajo, hay esto.

- **start from**: tres puntos de partida. Al pulsar uno, las reglas de abajo se sustituyen por las suyas, pero nada cambia hasta que guardas.
  - **Read-only**: solo leer, buscar y explorar. Todo lo que cambie algo se rechaza.
  - **Ask before changes**: la lectura y los comandos inofensivos se ejecutan; los cambios y los demás comandos te esperan a ti (o a HighFive).
  - **Development**: cambiar archivos, compilar y probar, por su cuenta. Los comandos destructivos se rechazan, y lo demás se pregunta.
- **asks before**, **refuses**: las reglas que ahora preguntan y las que rechazan, de un vistazo, como pastillas.
- **default**: la decisión cuando no coincide ninguna regla.
- **La tabla de reglas**: cada fila es una regla. De izquierda a derecha: qué (la herramienta: `run commands (Bash)`, `change files (Edit, Write)`, `read files (Read)`, `WebFetch`, `hub and extension tools (MCP)`, etc.), el texto que debe coincidir (una expresión regular; si lo dejas vacío, toda esa herramienta), la decisión (allow · ask · deny), ↑ ↓ para cambiar el orden y `remove`.

Por ejemplo, si pones `^git (status|diff|log)( |$)` en `run commands (Bash)` como allow, esos comandos se ejecutan sin preguntar, y si debajo pones `run commands (Bash)` vacío como ask, el resto de comandos espera a una persona. El orden importa. Si pones una regla amplia arriba, nunca se llega a las reglas más concretas de abajo.

## Probar antes de guardar

Si escribes una herramienta y una llamada (por ejemplo, Bash y `git status`) en **try a call**, debajo de la tabla, ves al instante qué regla decide (como `allow · rule 10`) antes de guardar. Cuando hayas hecho cambios, pulsa `save policy`: el hub escribe las reglas y las envía a los nodos en marcha. El resultado queda en una línea junto al botón (`policy saved: default deny, 13 rules`). `reload` vuelve a leer la política actual del hub. Cada vez que guardas, la versión anterior queda en el hub.

## El agente predeterminado también pasa por las reglas de aprobación

En los hubs nuevos, las reglas de aprobación deciden no solo sobre los nodos, sino también sobre las llamadas a herramientas del propio agente predeterminado (`claude.main`, `codex.main`). Es el interruptor **approval rules for the host session** de `<hub> settings › Sends and approval rules`. Si lo desactivas, el agente predeterminado trabaja sin reglas de aprobación; los nodos siempre pasan por ellas. Si lo cambias, hay que reiniciar el hub para que se aplique. **approval rules file**, en la misma sección, es la ubicación del archivo de política que lee el agente predeterminado. Antigravity (`antigravity.main`) pregunta antes de ejecutar un comando, cambiar un archivo o usar una herramienta: con el interruptor activado responden las reglas de aprobación; desactivado, respondes tú. También pregunta antes de escribir en un comando que ya está en marcha, como un `bash` o un `python3` que hayas permitido. Con un `agy` anterior a 1.6.4 no puede escribir ahí. Antes de una búsqueda en la web no pregunta.

Lo que el agente predeterminado hace sin preguntar depende del agente elegido. Claude Code trabaja sin preguntar en cada paso (`bypassPermissions`), y las reglas de aprobación deciden por encima. Codex escribe dentro de su propio espacio de trabajo y pregunta si necesita más.

## Decidir en el Inbox

Las llamadas fijadas en ask aparecen en Needs you del Inbox. La fila dice quién (`terminal · notes`, `piece dev`, `claude-1`), dónde (el nodo) y qué (el comando), y decides con `Approve`, `Deny` (con una nota) o `Later`. Decides en el Mac, o en el móvil que recibió la notificación. Lo decidido queda en Decided. Los detalles están en [Inbox](inbox.md).

Cuando no estés, puedes hacer que [HighFive](highfive.md) responda por ti dentro del alcance que fijes. Aun así, deny siempre se rechaza, y ask se decide según la freedom de HighFive.

## Para tener en cuenta

- Las reglas son independientes en cada hub. Las de otro hub se cambian en los Settings de ese hub.
- Aunque la sesión de shell de un hub de Windows se ejecute en PowerShell, las reglas de aprobación la comparan con las reglas de Bash. A los comandos que no coinciden con reglas de sintaxis bash se les aplica default.
- En la terminal, `hubctl approvals` muestra lo que está esperando. En una terminal fuera de Quilt, `hubctl approve <id>` y `hubctl deny <id>` deciden. Dentro de una terminal de Quilt, un hub en macOS o Linux rechaza estos dos comandos, así que decide en el Inbox o en el teléfono.
