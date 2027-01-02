---
title: Flujos y compartir flujos
description: Los flujos (Beta), que unen como pasos agentes, personas, código, comandos y peticiones. Cómo se dibujan, se prueban, se publican y se ejecutan, y cómo se comparten y se reciben con los hubs conectados.
---

# Flujos y compartir flujos

Un **flujo** (Beta) es un grafo de pasos que el hub ejecuta en orden. Pones como pasos los agentes de los nodos, personas, código breve (pipe), comandos, peticiones HTTP · WebSocket, condiciones (if) y clasificaciones (classify), y los unes con caminos. El borrador se prueba con una ejecución de prueba y, cuando lo publicas y se aprueba en el Inbox, lo ejecutan una persona o una [tarea](highfive.md). Una versión aprobada se puede compartir con un hub conectado. El formato de definición está en beta y puede cambiar.

## Para qué sirven los flujos

Usa un flujo cuando un trabajo pasa por los mismos pasos cada vez: lo dibujas una vez y el hub lo repite. Lo que antes le decías a un agente paso a paso se vuelve una definición, y antes de un paso que no se puede deshacer el hub te pregunta.

**Encajan bien**

- **Trabajo repetido con un orden fijo** — los mismos pasos cada vez: elegir lo que cambió, que un agente lo trate, que una máquina lo compruebe, aprobarlo tú y luego registrarlo fuera.
- **Separar juicio, ejecución y decisión** — agentes solo donde hay que leer y juzgar, sus resultados comprobados por un pipe o un comando, y un paso de persona antes de cualquier escritura.
- **Muchos elementos** — decenas de pantallas, varias ejecuciones de una medición: el mismo trabajo por elemento. Un paso `flow` ejecuta tantos a la vez como indiques y reúne los resultados (ver Ejecutar otro flujo por cada elemento, más abajo).
- **Trabajo que corre mientras no estás** — trabajos periódicos iniciados por calendario o webhook. Si debe llegar al final, no pongas pasos de persona.
- **Una API pequeña** — recibir una petición, pasar por unos pasos y responder, con `/api/<flujo>` y un paso `respond`.
- **El mismo procedimiento en otra máquina** — envíalo con `Share…`; el lado que recibe lo completa para su máquina.

**No encajan**

- Trabajo de una sola vez — es más rápido decírselo a un agente.
- Exploración cuyo siguiente paso no se puede saber de antemano (depuración, pensar un diseño) — encaja mejor una sesión de agente.
- Ejecutar ramas distintas a la vez dentro de una ejecución y pasarse cosas entre ellas — no está soportado. Solo las ejecuciones de los elementos de una lista pueden ir a la vez.
- Trabajo que no tolera que cambie el formato de la definición — sigue en beta.

| Ejemplo | Cómo dibujarlo |
|---|---|
| QA en cada versión | leer el commit desplegado → elegir las pantallas cambiadas (pipe) → por cada pantalla, un agente que extrae y una prueba de navegador (paso `flow`) → un agente que juzga → la persona aprueba → registrar en el gestor de defectos (`http`) |
| Ejecutar una medición varias veces para comparar | varias ejecuciones del mismo montaje a la vez con un paso `flow` (ejecutar → calificar) → un pipe que reúne → la persona revisa |
| Repetir hasta que un texto se lea bien | escribir → revisar → un `if` elige corregir · terminar · otra vez (el ejemplo de Tu primer flujo, más abajo) |
| Revisión de PR | iniciado por un trabajo de webhook → un agente revisa → `classify` fija el riesgo → alto a una persona, bajo a un comentario por `http` |

## Tu primer flujo

Si no hay ningún flujo, la pantalla Flows muestra un ejemplo. La persona escribe un texto (generate) y lo revisa (check), y un `if` (route) elige el camino siguiente: por repair y de vuelta a la revisión si se puede corregir, a done si se lee bien o se ha intentado demasiadas veces, y si no, de vuelta al principio. Los nombres de los caminos van bajo el paso, y los caminos que vuelven hacia arriba pasan por el lado de los pasos. El ejemplo no se puede mover ni cambiar.

![La pantalla Flows sin flujos: bajo la explicación, el flujo de ejemplo release-note-check con las etiquetas de sus caminos y los caminos que suben por el lado, y debajo Start from this, New flow… y Blank flow.](/captures/guide/flows-intro.webp)

- **Start from this** — convierte el ejemplo, tal cual, en un borrador de este hub y abre el editor. Sus frases llegan en el idioma de la pantalla.
- **New flow…** · **Blank flow** — empieza por tus propias palabras o por un lienzo vacío, como en Dibujar, más abajo. **Blank flow** pide primero un nombre; `Cancel` o Esc lo cierra. Hasta que lo guardas, un flujo nuevo está solo en esta pantalla, salvo los archivos que adjuntas a un paso, que van enseguida al hub: `Discard`, en el menú ⋯, descarta el flujo y esos archivos se quedan.

## Dibujar

**Flows** en la barra de iconos abre un panel con una fila por cada hub. Pulsa una fila para abrir la pantalla Flows de ese hub. Si no hay flujos, empiezas de una de estas formas, o con `Start from this`, más arriba.

- **New flow…**: escribes con palabras normales lo que quieres hacer y el [modelo auxiliar](highfive.md) dibuja un borrador en el lienzo. Los pasos son Find → Choose → Changes → Check. Al modelo auxiliar solo le llegan, junto con tus palabras, los nombres de los nodos y las sesiones; no se le envían valores secretos ni tokens. Si no hay modelo auxiliar, empiezas con un lienzo vacío.
- **Blank flow**: solo le das un nombre a un lienzo vacío y lo dibujas tú.

El botón de añadir paso del lienzo abre los tipos de paso.

| Grupo | Pasos |
|---|---|
| work | `agent` (un turno enviado al agente de un nodo), `person` (una pregunta a una persona, que se responde en el Inbox), `ask` (un prompt a un modelo; su respuesta pasa al paso siguiente — [Modelos locales](local-models.md)), `flow` (otro flujo, una vez o por cada elemento de una lista — la sección de abajo) |
| code | `pipe` (ejecuta un pipe de este hub sobre lo que entra), `command` (un comando que se ejecuta en el hub o en un nodo) |
| network | `http`, `ws` (enviar, reunir lo que llega, preguntar y esperar), `respond` (la respuesta a la petición que inició la ejecución) |
| decide | `if` (elige un camino según una condición), `classify` (un modelo clasifica lo que entra en categorías) |

El paso elegido se edita en el panel de la derecha. `Save` escribe el borrador en el hub.

## Probar, publicar y ejecutar

- **Test run**: ejecuta el borrador tal como está. Cada comando pregunta primero. Con Cover activado, Cover puede responder algunos (más abajo).
- **Publish**: compila el borrador y pone en el Inbox una aprobación de publicación. Cuando se aprueba, la cabecera muestra `published` y el hash de la versión.
- **Run**: ejecuta la versión publicada y aprobada. Para ejecutarlo según un horario o un webhook, usa ejecutar un flujo en `Ajustes › Mientras no estás › Tareas programadas` ([HighFive y Jobs](highfive.md)).
- **Export**: exporta la versión aprobada como un ejecutable que funciona sin Quilt.

Si eliges una ejecución en la lista de abajo, el lienzo muestra el camino que recorrió esa ejecución y dónde está ahora. Cada paso pasa por las reglas de aprobación de su nodo. Con Cover activado, también puede responder por ti a la publicación de un flujo y a los comandos de sus pasos. Te deja a ti un paso que no se puede deshacer, código que no puede leer (código en tubería, o un comando que ejecuta un archivo de script) y el flujo de otra persona (salvo que hayas elegido que Cover lo acepte), y solo aprueba un paso que escribe fuera cuando le confiaste ese paso. Cover responde la pregunta de un paso de persona solo en una ejecución publicada, solo mientras está activado y solo dentro de su límite. Por sí solo elige una opción que no escribe nada fuera. Aprueba una escritura fuera, o da una confirmación final, solo en un paso que escogiste y confiaste con `Confiar a Cover` (véase «Cuándo responde preguntas de flujos y publica órdenes» en [HighFive y Jobs](highfive.md)). La lista de ejecuciones muestra de cada una quién la inició (tú, un terminal de agente, una programación o un webhook del hub, otro flujo) y si Cover respondió. No pongas pasos de persona en un flujo que tenga que ejecutarse hasta el final mientras no estás.

## Ejecutar otro flujo por cada elemento: el paso flow

Un paso `flow` ejecuta otro flujo de este hub (un subflujo). Cuando un paso anterior pasa una lista, el paso `flow` ejecuta el subflujo una vez por elemento, tantos a la vez como se indique, y cuando todos terminan pasa los resultados al paso siguiente, en el orden de los elementos. Volver a dibujar 94 pantallas una a una, o calificar muchas ejecuciones en paralelo, cabe en un paso.

Lo que eliges en el inspector:

| Campo | Qué es |
|---|---|
| flow | El flujo que ejecuta. Al lado se ve su versión aprobada, y `Open` abre ese flujo. Un flujo no puede ejecutarse a sí mismo |
| each | El lugar que contiene la lista (`{{input.items}}`, el `{{out.screens}}` de un agente anterior). Vacío, se ejecuta una vez. Hasta 500 elementos por paso |
| input of each run | La entrada de cada ejecución, en filas clave = valor. Las fichas `{{item}}` · `{{index}}` ponen el elemento y su número. Vacío, la entrada es el elemento mismo |
| at once | Cuántas ejecuciones van a la vez, de 1 al límite de este hub |
| when one fails | `Stop all` (no se inician más, se detienen las que corren y este paso falla) o `Go on` (se ejecutan todas y los fallos van en el resultado) |

- El paso siguiente recibe `{ items, done, failed, stopped, results }`; `results` guarda la última salida de cada hijo en el orden de los elementos. Para tomar otro camino cuando alguno falló, pon un `if` detrás del paso `flow` y mira `out.failed`. Un resultado de más de 1MB guarda solo el id de la ejecución en lugar de la salida.
- Los pasos de un hijo siguen las reglas de aprobación y las aprobaciones del flujo hijo; la aprobación del padre no las sustituye. Los agentes de ejecuciones simultáneas comparten los límites de su suscripción.
- **Test run** ejecuta los borradores de los hijos como prueba. **Publish** fija en la versión publicada del padre la versión del hijo aprobada en ese momento, y el What it runs de la aprobación de publicación muestra los flujos que llama y sus versiones bajo `Flows it calls`. Si un hijo no tiene versión aprobada, la publicación se rechaza.
- Un flujo que se llama a sí mismo, un ciclo de llamadas que vuelve y las llamadas de más de 3 niveles se rechazan al guardar, y la lista de problemas da el mismo motivo.
- Al elegir una ejecución, la cabecera del paso y la lista de ejecuciones muestran `37 of 94 · 2 failed`, con una tabla de las ejecuciones hijas (número · elemento · estado · tiempo) debajo, para cada paso. `failed only` deja solo las fallidas; una fila abre esa ejecución hija en el lienzo, y `← <padre> run <id>, item N` en su cabecera vuelve.
- Las preguntas y comandos de los hijos de una ejecución padre se juntan en el Inbox en una línea, `<flujo padre> · N questions`, que se abre al pulsarla.
- Detener el padre, o el límite de tiempo del padre, detiene los hijos que corren. Cuando el hub vuelve a arrancar, sigue desde los elementos aún no iniciados. Un paso `flow` no se puede exportar con Export.

Los dos límites están en `Ajustes › Mientras no estás › Flujos`: el de un paso (16 si está vacío) y el de todo el hub (32 si está vacío). Las ejecuciones que pasan del límite esperan a que haya sitio, y su paso lo indica. En la terminal, `hubctl flow runs` muestra la misma línea y `hubctl flow children <run> [--failed]` la tabla de los hijos.

## Valores de pasos anteriores en un comando

`{{out.text}}` en la línea de un comando inserta un valor del paso anterior. El valor entra como texto: con o sin comillas, llega al programa tal cual, y un comando que contenga no se ejecuta.

Si en un lugar el valor solo puede leerse como un comando, la publicación y la ejecución de prueba se rechazan, e indican el paso, el lugar y cómo escribirlo. Son:

- las comillas invertidas, los here-document, `${ }` y las cuentas
- el nombre del programa que se ejecuta
- el texto que `eval`, `sh -c`, `awk`, `sed`, `sqlite3` o `ssh` leen como código
- una tubería hacia un shell, o hacia un programa escrito solo con una variable

Pasa el valor como argumento: `sh -c 'echo "$1"' sh {{out.text}}`.

Algunas líneas no se rechazan aunque su programa pueda ejecutar el valor:

- un programa que lee sus propios argumentos como código (`make NAME={{out.text}}`, un script tuyo que usa `eval`, `sh -c 'eval "$1"' sh {{out.text}}`)
- una imagen cuyo programa nombra el valor (`docker run image {{out.text}}`)

No pongas ahí texto que venga de fuera. En un nodo al que se llega por ssh y cuyo shell de inicio de sesión es csh o tcsh, lo que sigue a un salto de línea en un valor se ejecuta como comando, en cualquier línea: cambia el shell de esa cuenta o no envíes ahí esos valores.

Un valor puede tener hasta 128 KB en este equipo, 64 KB en un nodo o un contenedor y 31 KB en Windows. Si es mayor no se recorta: el paso falla y dice por qué. Lee los valores grandes por stdin. Un valor que empieza por `-` puede leerse como una opción; pon `--` delante si el programa lo admite.

## Dónde se ejecuta un paso

El inspector de un paso de comando y de un paso pipe tiene dos campos para elegir dónde se ejecuta el paso.

- **En qué equipo** — este equipo, u otro equipo de este hub. Un equipo de solo ver aparece desactivado, porque allí no se ejecuta ningún comando.
- **Qué tan aislado** — tres opciones, de la separación más débil a la más fuerte.
  - **Local** — se ejecuta en ese propio equipo. En este equipo también puede ejecutarse en un nodo de carpeta.
  - **Contenedor** — se ejecuta en un nodo de contenedor de este equipo. Un contenedor marcado como plantilla (Template) da una copia nueva a cada ejecución, que se borra cuando la ejecución tiene éxito y se conserva 24 horas cuando falla. Un pipe también puede usar el contenedor propio del flujo.
  - **Máquina virtual** — se ejecuta en un nodo de máquina virtual de este equipo. La regla de la plantilla es la misma que para un contenedor.

En otro equipo solo se ofrece Local. Un pipe se ejecuta solo en este equipo. Los pasos de persona, de preguntar a un modelo y de condición no tienen lugar de ejecución, así que no tienen estos campos. Una opción que no se puede elegir está desactivada, con el motivo en una línea. El archivo del flujo conserva sus campos de antes, de modo que los flujos creados antes se ejecutan sin cambios. Las copias y su limpieza se explican abajo en «En una máquina nueva para cada ejecución» y en Template de [Nodos](pieces.md).

## En una máquina nueva para cada ejecución: fresh

Cuando un nodo es una plantilla, un paso que corre en él muestra **A fresh copy for each run** en el inspector. Esto vale para un paso agent, un paso command y un paso pipe cuyo lugar es un nodo. Actívalo y cada ejecución recibe su propia copia del nodo, compartida por los pasos fresh de esa ejecución. Dos ejecuciones a la vez tienen dos máquinas, así que sus archivos nunca se mezclan; los hijos de un subflujo (paso flow) también son ejecuciones, así que cada elemento tiene su copia.

- La aprobación de publicación muestra en What it runs una línea `Fresh machines`: qué plantillas se copian y cuántas como mucho a la vez.
- La copia de una ejecución que sale bien se borra en el acto; la de una que falla se guarda 24 horas para que puedas mirar dentro (→ Template en [Nodos](pieces.md)).
- Un paso marcado fresh en un nodo que no es plantilla corre en el propio nodo, y el resumen de publicación lo dice.

**Un pipe en un nodo.** Elige el nodo en `En qué equipo`, `Qué tan aislado` y `En cuál` de un paso pipe, y el pipe se construye y corre dentro de ese nodo con sus propias herramientas (un venv para python, node_modules para node, go build para go). La misma versión no se vuelve a construir. Si al nodo le falta el runtime, el paso falla con, por ejemplo, `python3 is not in node <nodo>`. Un paso pipe que corre en un nodo queda fuera de un Export.

## Compartir con un hub conectado: Share…

Un flujo con una versión publicada y aprobada se puede enviar a un hub conectado con `Share…`, en la cabecera. Si no lo has publicado o la versión espera aprobación, el botón está desactivado y el motivo aparece debajo.

1. El panel que abre `Share…` muestra la versión que se envía (el hash), el hub que la recibe (To) y lo que irá vacío, por grupos. Las conexiones que no permiten Send work siguen en la lista con su motivo, pero no se pueden elegir.
2. Los lugares de los valores secretos (archivos de clave, nombres de variables de entorno, tokens), la carpeta de trabajo de los comandos, las cabeceras, los comandos y los valores de entorno escritos a mano, y los valores de consulta de las peticiones solo envían su nombre; el valor siempre va vacío. No hay nada que elegir. El código de un pipe va tal cual.
3. Pulsa `Send to <hub>`. En la tarjeta **Shared** del flujo queda, por cada versión enviada, el estado del lado que recibe (waiting, accepted, declined, not received, refused con su motivo).

Los flujos que llama un paso `flow` no van con él: `Share…` los nombra primero, y solo se ejecuta en el lado que recibe si allí hay flujos aprobados con esos nombres. Si después publicas una versión nueva y la vuelves a enviar, es una propuesta nueva. El flujo del lado que recibe no cambia siguiendo al lado que envía. En la terminal, `hubctl flow share <flujo> --to <hub>` muestra primero lo que irá vacío y, con `--yes`, lo envía.

## Colocar un flujo recibido

Un flujo que envía otro hub aparece en el Inbox como una fila `flow`. Aunque lo envíe otra máquina tuya con Full trust, siempre espera primero en el Inbox, y no se escribe nada en la carpeta del hub hasta que lo colocas. La fila muestra quién lo envió y por qué conexión, el flujo y la versión, si aquí hay un flujo con el mismo nombre, el número de campos que llegaron vacíos y What it runs, en el mismo orden que la aprobación de publicación. El código de un pipe se lee al desplegarlo.

- **Accept**: se abre el panel **Place … with a terminal**, donde eliges cómo colocarlo.
  - Encargárselo a una terminal de este hub: eliges la terminal adecuada y su motivo, el prompt (que puedes editar) y cómo termina (`Let me check before it's saved`, por defecto, hace que lo colocado vuelva al Inbox para que lo revises; o `Save as draft directly`, con el que la terminal lo guarda directamente como borrador), y pulsas `Send to <terminal>`. El agente de la terminal rellena los valores que llegaron vacíos para que encajen con esta máquina, y los valores secretos no se los inventa: te los pregunta. No se pueden elegir terminales de otros hubs.
  - `Fill it in myself`: abre la pantalla de recepción y rellenas tú los campos que llegaron vacíos. Los campos que se rellenaron de antemano porque coincidía el nombre llevan la marca `check needed`. Si hay un flujo con el mismo nombre, lo colocas con otro nombre o como un borrador nuevo de ese flujo.
- **Decline**: lo cierra sin dejar nada. Si no se decide en un día, se cierra solo.

Para revisar lo que colocó una terminal, mira la tabla de la fila (qué rellenó y cómo) y elige entre `Approve`, `Send back…` (lo devuelve a la misma terminal con una nota), `Fill it in myself` y `Later`. Sea cual sea el camino, lo que se coloca es solo un borrador: tiene que pasar por la aprobación de publicación de este hub para ejecutarse, y cada paso sigue las reglas de aprobación de este hub. Con Cover activado, puede colocar por sí solo una propuesta como borrador cuando viene de tu propio equipo (o del de otra persona, si elegiste que Cover la acepte), no queda nada por rellenar y aún no hay aquí un flujo con ese nombre. Las demás te las deja a ti.

En la terminal, `hubctl flow offers` muestra las propuestas que esperan, y `offers accept <id> --map <archivo>` y `offers decline <id> --note <texto>` las deciden.
