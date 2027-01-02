---
title: Modelos locales
description: Cómo poner LM Studio y Ollama de este equipo, un servidor SGLang del equipo de trabajo y direcciones compatibles con OpenAI en la lista de servidores de modelos, y hacer que los nodos de agente, el agente predeterminado y los flujos trabajen con sus modelos. Cargar y descargar modelos, y la pestaña para preguntar directamente.
---

# Modelos locales

Puedes usar dentro de Quilt LM Studio u Ollama del equipo donde se ejecuta el hub, un servidor SGLang de tu equipo de trabajo cuya dirección conozcas y cualquier servidor compatible con OpenAI. Esto no son nodos sino **direcciones de modelos**, y están en una sola lista en `Ajustes › Agentes y modelos › Servidores de modelos`. Los nodos de agente y el agente predeterminado trabajan con los modelos de un servidor en vez de con una cuenta, y el modelo auxiliar y el paso `ask` de un flujo también pueden elegirlos. Lo que envías a un modelo de este equipo no sale de este equipo.

Quilt no descarga modelos. Los consigues en LM Studio u Ollama; cargar y descargar se hace solo desde la pantalla del servidor de modelos de abajo, después de ver el comando y permitirlo.

## La lista de servidores de modelos

`Ajustes › Agentes y modelos › Servidores de modelos` tiene dos grupos.

- **Encontrado en este equipo.** El LM Studio, Ollama y SGLang que el hub encontró en sus sitios habituales de este equipo. Si no hay ninguno, dice que no necesitas uno. Uno instalado pero que no se está ejecutando se muestra como tal.
- **Direcciones añadidas.** `Añadir una dirección` añade una dirección que responde como lo hace OpenAI (un servidor de inferencia del equipo de trabajo o un servidor de otro equipo). Escribe la dirección y un nombre y pulsa `Check`: el hub pregunta de verdad a esa dirección, muestra si responde y su lista de modelos, y solo después puedes pulsar `Add`. Que no responda, que el certificado https no sea de confianza, que pida una clave, que rechace la clave y que no sea compatible con OpenAI son frases distintas. La clave que necesite se guarda en el almacén de credenciales del hub y no se vuelve a mostrar.

Cada línea muestra si responde (responde · no responde), cuántos modelos tiene y **quién lo usa** (el agente predeterminado, el modelo auxiliar, un agente de un nodo, un flujo). Si un servidor está apagado, la línea dice qué hacen entonces quienes lo usan (usar la cuenta propia del agente, usar otro proveedor o fallar hasta que se cambie). Si intentas quitar una dirección que alguien usa, se te avisa primero y se pregunta `Quitar de todos modos` o `Dejarlo`. Esta lista no arranca un servidor ni carga o descarga un modelo.

**Desde un contenedor.** Cuando un contenedor de la pantalla de un equipo parece un servidor de modelos, `Añadir a los modelos` abre el formulario de añadir de esta lista con su dirección. Pulsar `Añadir a los modelos` no añade el servidor por sí solo; una persona pulsa `Add` tras comprobarlo.

Un servidor que configuraste antes como nodo de servidor de modelos sigue funcionando. En el resto de este capítulo, «nodo de servidor de modelos» se refiere a eso.


## Elegirlo para un nodo de agente

Al añadir un nodo de agente, elige dónde corre su modelo en `dónde corre el modelo` de **Choose**.

| Opción | Significado |
|---|---|
| The agent's own account | La cuenta del agente (por defecto) |
| Un nodo de servidor de modelos | Los modelos de ese servidor. Solo se puede elegir un modelo cargado |
| Un servidor que aún no es nodo | Al elegirlo se crea también un nodo de servidor de modelos |
| hub.json provider | Un proveedor de los ajustes del hub |
| Other address… | Un servidor en otra dirección |

Al elegir un modelo, el hub comprueba una vez en qué formatos de petición responde el servidor. Claude Code necesita el formato de Anthropic, Codex el de OpenAI Responses y Antigravity el de Gemini; un agente al que le falta su formato se apaga con el motivo. LM Studio no ofrece el formato de Gemini, así que Antigravity queda apagado. El resultado de la comprobación se conserva cuando el hub vuelve a arrancar.

Cuando el nodo despierta y el servidor está apagado o no tiene modelo, sus sesiones no arrancan y dicen por qué, por ejemplo `node dev is not started: model server lm: LM Studio is installed but not running on <máquina>`.

## Elegirlo para un agente predeterminado

En `Ajustes › Agentes y modelos › Agente predeterminado`, los campos de Claude Code y Codex tienen `dónde corre el modelo`. Elige entre la cuenta propia del agente, un servidor de modelos o un proveedor de hub.json. Un nodo de servidor de modelos se puede elegir aunque su servidor esté apagado, y su línea muestra su estado actual. Un servidor que aún no es un nodo aparece como una línea desactivada.

El hub lee este valor al arrancar, así que tras cambiarlo reinicia el hub con `save and restart the hub`. Desde entonces el hub busca el servidor cada vez que arranca el agente predeterminado. Si el servidor está apagado, el agente predeterminado no arranca y dice por qué, como `claude.main is not started: …`.

## La pantalla del servidor de modelos

Es la pantalla de un servidor configurado como nodo de servidor de modelos.

- **Arriba.** El estado y la dirección del servidor, y los nodos de agente y los flujos que lo usan.
- **Los modelos.** Para cada modelo, si está cargado y su longitud de contexto, y los agentes que la última comprobación activó. Un modelo cargado tiene `Ask` y `Unload…`; uno sin cargar tiene `Load…`. Junto al `Load…` de LM Studio hay un campo de longitud de contexto; si lo dejas vacío, elige LM Studio.
- **Start server….** Aparece cuando el servidor está apagado.

`Load…`, `Unload…` y `Start server…` muestran primero el comando que el hub ejecutaría en esta máquina, con la ruta completa del programa, por ejemplo `/Users/<tú>/.lmstudio/bin/lms load qwen --context-length 32768 --yes`. Solo `Run it` ejecuta exactamente esa línea, una vez; el resultado y la salida quedan en su sitio y la tabla se vuelve a leer. `Cancel` no ejecuta nada. Cargar un modelo grande puede tardar unos minutos (cinco como mucho).

Si un Claude Code usa este nodo y la longitud de contexto elegida es menor que el contexto que Claude Code cree que tiene el modelo, bajo el comando aparece un aviso de que una sesión larga puede desbordarse antes de compactarse.

Un nodo SGLang, y un servidor en otra máquina, solo muestran su estado y no tienen comandos: el hub ejecuta comandos solo en su propia máquina.

## Preguntar directamente a un modelo

`Ask` en la pantalla del servidor de modelos, o `Ask <modelo>…` en la fila de la app LM Studio del panel Terminals, abre una pestaña de preguntas en el área de trabajo. Escribe un prompt y envíalo con `⌘ Enter` (`Ctrl+Enter` en Windows y Linux); bajo la respuesta aparecen el tiempo que tardó y los tokens, y lo que pensó el modelo queda plegado aparte en `Thinking`. Cambia de modelo arriba de la pestaña y vuelve a preguntar al servidor con `Refresh`.

La conversación solo dura mientras la pestaña está abierta y no se guarda en ninguna parte. Un modelo sin cargar no se puede elegir y aparece marcado con `Load it first`; si ese servidor tiene un nodo de servidor de modelos, `Cargarlo en su servidor de modelos…` lleva a esa pantalla.

## Preguntar desde un flujo

El paso `ask` del grupo work de un [flujo](flows.md) envía un prompt hecho con el texto de los pasos anteriores al modelo de un nodo de servidor de modelos, o a Claude o Codex (cuenta o proveedor) o Antigravity (proveedor), y pasa la respuesta al paso siguiente. Si el servidor está apagado o el modelo no está cargado, el paso falla con el motivo.

## Quién puede hacer qué

Preguntar a un modelo, comprobar un servidor y cargar, descargar o arrancar uno es solo para la persona de esta máquina (el token de operador o una consola emparejada). Los agentes no pueden, y un hub conectado solo ve los servidores de modelos de esta máquina. El uso a través de un nodo de servidor de modelos se cuenta aparte como `provider:<nombre del nodo>`.
