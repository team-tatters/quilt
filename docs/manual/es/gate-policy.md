---
title: Reglas de aprobación
description: Las reglas de aprobación, que deciden qué pueden hacer los agentes sin preguntar y qué debe esperar a una persona. La tabla de reglas, los puntos de partida, las pruebas y si el agente predeterminado también pasa por ellas.
---

# Reglas de aprobación

Cuando el agente de un nodo intenta hacer algo más allá de leer (cambiar archivos, ejecutar comandos, peticiones web), pasa por las **reglas de aprobación**. El resultado es uno de tres: se permite (allow) y se ejecuta al instante, se rechaza (deny), o espera en el Inbox hasta que responda una persona (ask). Es donde haces que se pregunte a una persona antes de cosas difíciles de deshacer, como un push o un despliegue. Las reglas se editan, se prueban y se guardan en la tabla de `Ajustes › Aprobaciones y seguridad › Reglas de aprobación de nodos`.

![Las reglas de aprobación como una tabla de reglas, cada una con allow, ask o deny. El hub guarda las reglas.](/captures/guide/gate.webp)

## Cómo deciden las reglas de aprobación

Las reglas se miran **de arriba abajo**. Decide la primera regla que coincide con la llamada.

- **allow**: se ejecuta tal cual.
- **ask**: espera a una persona (o a [HighFive](highfive.md), si está activado). Aparece en el Inbox como una aprobación.
- **deny**: se rechaza. Una llamada rechazada ni siquiera llega a HighFive.

Si no coincide ninguna regla, decide **default**. Un comando aprobado se ejecuta solo una vez exactamente. Si vuelve a llegar el mismo comando, Quilt pregunta de nuevo.

## La tabla de reglas

Abre `Ajustes › Aprobaciones y seguridad › Reglas de aprobación de nodos`. De arriba abajo, hay esto.

- **Empezar desde**: cuatro puntos de partida. Al pulsar uno, las reglas de abajo se sustituyen por las suyas, pero nada cambia hasta que guardas.
  - **Solo lectura**: solo leer, buscar y explorar. Todo lo que cambie algo se rechaza.
  - **Preguntar antes de cambiar**: la lectura y los comandos inofensivos se ejecutan; los cambios y los demás comandos te esperan a ti (o a HighFive).
  - **Desarrollo**: cambiar archivos, compilar y probar, por su cuenta. Los comandos destructivos se rechazan, y lo demás se pregunta.
  - **Desarrollo, preguntar antes de lo irreversible**: como Desarrollo, pero hacer push, fusionar, desplegar, cambiar una base de datos y crear un segundo checkout te esperan a ti.
- **Cuando ninguna frase encaja:** la decisión cuando no coincide ninguna regla.
- **Rechazar**, **Preguntar**, **Permitir**: cuántas reglas rechazan, preguntan y permiten, como pastillas.
- **Las reglas**: cada fila es una regla, escrita como una frase, con su decisión (Permitir, Preguntar o Rechazar), ↑ ↓ para cambiar el orden y `Cambiar`. `Cambiar` abre la regla: de qué trata, la decisión, `Avanzado — escribirla como patrón` (la herramienta y una expresión regular que debe coincidir) y `Quitar esta frase`. `+ Añadir una frase`, debajo de las reglas, añade una.

Por ejemplo, si pones la herramienta `Bash` con el patrón `^git (status|diff|log)( |$)` en Permitir, esos comandos se ejecutan sin preguntar. Si debajo pones `Bash` sin patrón y en Preguntar, los demás comandos esperan a una persona. El orden importa. Si pones una regla amplia arriba, nunca se llega a las reglas más concretas de abajo.

## Probar antes de guardar

Elige qué probar y escribe una llamada (por ejemplo, `Ejecutar un comando`, `git status`) en **Probar**, debajo de las reglas. Antes de guardar, ves al instante qué regla decide (como `Permitir — decide «…» (regla 10).`). Cuando hayas hecho cambios, pulsa `Guardar`: el hub escribe las reglas de aprobación y las envía a los nodos en marcha. El resultado queda en una línea (`policy saved: default deny, 13 rules`). `Deshacer` vuelve a las reglas guardadas. Cada vez que guardas, la versión anterior queda en el hub.

## El agente predeterminado también pasa por las reglas de aprobación

En los hubs nuevos, las llamadas a herramientas se comprueban contra las reglas de aprobación, tanto las que vienen de los nodos como las del agente predeterminado (`claude.main`, `codex.main`). Es el interruptor **Las reglas de aprobación juzgan también a los agentes predeterminados** de la primera tarjeta de `Ajustes › Aprobaciones y seguridad`. Si lo desactivas, el agente predeterminado trabaja sin reglas de aprobación; los nodos siempre pasan por ellas. Si lo cambias, hay que reiniciar el hub para que se aplique. El campo `archivo de política de aprobación`, en `Ajustes › Aprobaciones y seguridad › Envíos y reglas de aprobación`, bajo `Avanzado — envíos reales · archivo de reglas`, muestra dónde está el archivo que lee el agente predeterminado. Antigravity (`antigravity.main`) pregunta antes de ejecutar un comando, cambiar un archivo o usar una herramienta. Con el interruptor activado responden las reglas de aprobación. Desactivado, respondes tú. Antigravity también pregunta antes de escribir en un comando que ya está en marcha, como un `bash` o un `python3` que hayas permitido. Con un `agy` anterior a 1.6.4, Antigravity no puede escribir en un comando en marcha. Antes de una búsqueda en la web no pregunta.

Lo que el agente predeterminado hace sin preguntar depende del agente elegido. Claude Code trabaja sin preguntar en cada paso (`bypassPermissions`), y, con el interruptor de arriba activado, las reglas de aprobación deciden por encima. Codex escribe dentro de su propio espacio de trabajo y pregunta si necesita más.

## Decidir en el Inbox

Las llamadas fijadas en ask aparecen en Needs you del Inbox. La fila dice quién (`notes terminal`, `node dev`, `claude-1`), dónde (el nodo) y qué (el comando), y decides con `Approve`, `Deny` (con una nota) o `Later`. Decides en el Mac, o en el móvil que recibió la notificación. Lo decidido queda en Decided. Los detalles están en [Inbox](inbox.md).

Cuando no estés, puedes hacer que [HighFive](highfive.md) responda por ti dentro del alcance que fijes. Aun así, deny siempre se rechaza. Lo que está en ask sigue la libertad de HighFive. Sea cual sea la libertad, HighFive te deja a ti los borrados forzados, los force push, los despliegues y lanzamientos, el gasto de dinero, las claves e inicios de sesión y los cambios en HighFive o en estas reglas. Un `git push` o una fusión normales no están entre ellos, así que `high` los aprueba. Si un comando no debe ejecutarse nunca, ponlo en deny en vez de confiar en que HighFive te lo deje.

## Para tener en cuenta

- La lectura que HighFive hace de un comando, y la comprobación en un nodo fijado en `Ejecutar de inmediato` ([Nodos](pieces.md)), protegen de errores. No son una barrera de seguridad. Lo que nunca debe ejecutarse, bloquéalo con una regla deny.
- Las reglas son independientes en cada hub. Las de otro hub se cambian en los Ajustes de ese hub.
- Aunque la sesión de shell de un hub de Windows se ejecute en PowerShell, Quilt compara sus comandos con las reglas de Bash. A los comandos que no coinciden con reglas de sintaxis bash se les aplica default.
- En la terminal, `hubctl approvals` muestra lo que está esperando. En una terminal fuera de Quilt, `hubctl approve <id>` y `hubctl deny <id>` deciden. Dentro de una terminal de Quilt, un hub en macOS o Linux rechaza estos dos comandos, así que decide en el Inbox o en el teléfono.
