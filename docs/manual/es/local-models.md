---
title: Modelos locales
description: Cómo tener LM Studio u Ollama de esta máquina, o el servidor SGLang de un equipo, como nodo de servidor de modelos para que los nodos de agente, los agentes predeterminados y los flujos trabajen con sus modelos. Cargar y descargar modelos, y la pestaña para preguntar directamente.
---

# Modelos locales

Puedes usar desde Quilt LM Studio u Ollama en la máquina donde corre el hub, o el servidor SGLang de un equipo cuya dirección conoces. Ten un servidor como **nodo de servidor de modelos**: los nodos de agente y los agentes predeterminados trabajan con los modelos de ese servidor en lugar de con una cuenta, y el paso `ask` de un flujo les pregunta. Lo que envías a los modelos de esta máquina no sale de esta máquina.

Quilt no descarga modelos. Consíguelos antes en LM Studio u Ollama; cargarlos y descargarlos se hace en la pantalla del servidor de modelos de más abajo, solo después de ver el comando y permitirlo.

## Añadir un nodo de servidor de modelos

1. Abre Add a node con el `+` de la línea Nodes de la barra lateral y elige `Model server` en **Find**.
2. Elige el servidor en **Choose**. Aparecen con su estado el LM Studio y el Ollama que el hub encontró en esta máquina. Para SGLang, escribe la dirección del servidor.
3. Revisa **Changes** y aplica.

`Add as Model Server…` en el menú de la fila de la app LM Studio de la barra lateral abre el mismo lugar. Un nodo de servidor de modelos no tiene sesión ni carpeta, y nunca se despierta ni se duerme. En la barra lateral muestra `model server` en lugar de un estado.

## Elegirlo para un nodo de agente

Al añadir un nodo de agente, elige dónde corre su modelo en `where the model runs` de **Choose**.

| Opción | Significado |
|---|---|
| The agent's own account | La cuenta del agente (por defecto) |
| Un nodo de servidor de modelos | Los modelos de ese servidor. Solo se puede elegir un modelo cargado |
| Un servidor que aún no es nodo | Al elegirlo se crea también un nodo de servidor de modelos |
| hub.json provider | Un proveedor de los ajustes del hub |
| Other address… | Un servidor en otra dirección |

Al elegir un modelo, el hub comprueba una vez en qué formatos de petición responde el servidor. Claude Code necesita el formato de Anthropic, Codex el de OpenAI Responses y Antigravity el de Gemini; un agente al que le falta su formato se apaga con el motivo. LM Studio no ofrece el formato de Gemini, así que Antigravity queda apagado. El resultado de la comprobación se conserva cuando el hub vuelve a arrancar.

Cuando el nodo despierta y el servidor está apagado o no tiene modelo, sus sesiones no arrancan y dicen por qué, por ejemplo `piece dev is not started: model server lm: LM Studio is installed but not running on <máquina>`.

## Elegirlo para un agente predeterminado

Las partes de Claude Code y Codex de `<hub> settings › Default agent` tienen `where the model runs`. Elige la cuenta propia del agente, un nodo de servidor de modelos o un proveedor de hub.json. Un nodo de servidor de modelos se puede elegir aunque su servidor esté apagado ahora, y su línea muestra el estado actual. Un servidor que aún no es nodo aparece apagado: primero añádelo como nodo de servidor de modelos en Add a node.

El hub lee este valor al arrancar, así que tras cambiarlo reinicia el hub con `save and restart the hub`. Desde entonces el hub busca el servidor cada vez que arranca el agente predeterminado. Si el servidor está apagado, el agente predeterminado no arranca y dice por qué, como `claude.main is not started: …`.

## La pantalla del servidor de modelos

Haz clic en un nodo de servidor de modelos en la barra lateral para abrirlo.

- **Arriba.** El estado y la dirección del servidor, y los nodos de agente y los flujos que lo usan.
- **Los modelos.** Para cada modelo, si está cargado y su longitud de contexto, y los agentes que la última comprobación activó. Un modelo cargado tiene `Ask` y `Unload…`; uno sin cargar tiene `Load…`. Junto al `Load…` de LM Studio hay un campo de longitud de contexto; si lo dejas vacío, elige LM Studio.
- **Start server….** Aparece cuando el servidor está apagado.

`Load…`, `Unload…` y `Start server…` muestran primero el comando que el hub ejecutaría en esta máquina, con la ruta completa del programa, por ejemplo `/Users/<tú>/.lmstudio/bin/lms load qwen --context-length 32768 --yes`. Solo `Run it` ejecuta exactamente esa línea, una vez; el resultado y la salida quedan en su sitio y la tabla se vuelve a leer. `Cancel` no ejecuta nada. Cargar un modelo grande puede tardar unos minutos (cinco como mucho).

Si un Claude Code usa este nodo y la longitud de contexto elegida es menor que el contexto que Claude Code cree que tiene el modelo, bajo el comando aparece un aviso de que una sesión larga puede desbordarse antes de compactarse.

Un nodo SGLang, y un servidor en otra máquina, solo muestran su estado y no tienen comandos: el hub ejecuta comandos solo en su propia máquina.

## Preguntar directamente a un modelo

`Ask` en la pantalla del servidor de modelos, o `Ask <modelo>…` en la fila de la app LM Studio de la barra lateral, abre una pestaña de preguntas en el área de trabajo. Escribe un prompt y envíalo con `⌘ Enter`; bajo la respuesta aparecen el tiempo que tardó y los tokens, y lo que pensó el modelo queda plegado aparte en `Thinking`. Cambia de modelo arriba de la pestaña y vuelve a preguntar al servidor con `Refresh`.

La conversación solo dura mientras la pestaña está abierta y no se guarda en ninguna parte. Un modelo sin cargar aparece apagado con `Load it first`; si ese servidor tiene un nodo de servidor de modelos, `Load it on its model server…` lleva a esa pantalla.

## Preguntar desde un flujo

El paso `ask` del grupo work de un [flujo](flows.md) envía un prompt hecho con el texto de los pasos anteriores al modelo de un nodo de servidor de modelos, o a Claude o Codex (cuenta o proveedor) o Antigravity (proveedor), y pasa la respuesta al paso siguiente. Si el servidor está apagado o el modelo no está cargado, el paso falla con el motivo.

## Quién puede hacer qué

Preguntar a un modelo, comprobar un servidor y cargar, descargar o arrancar uno es solo para la persona de esta máquina (el token de operador o una consola emparejada). Los agentes no pueden, y un hub conectado solo ve los servidores de modelos de esta máquina. El uso a través de un nodo de servidor de modelos se cuenta aparte como `provider:<nombre del nodo>`.
