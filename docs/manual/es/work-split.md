---
title: Repartir el trabajo
description: Cómo el agente de una terminal pasa a ser el constructor y sube una propuesta para repartir trabajo entre varias terminales, y cómo una persona la revisa y la ejecuta con Plan · Arrange · Decide · Run.
---

# Repartir el trabajo

Sirve para repartir un trabajo grande entre varias terminales (las de esta máquina y las de los hubs conectados). No se lo dices al agente predeterminado, sino al **agente de una terminal**. Por ejemplo: "Vamos a repartir esto con el Mac del trabajo". Esa terminal pasa a ser el **constructor** y sube una propuesta de reparto, y el trabajo solo sale cuando una persona la revisa y pulsa `Run`. El agente predeterminado no interviene en ningún paso.

## Lo que hace el constructor

1. Escribe un archivo de orden (`_order.yaml`) en la KB del proyecto, siguiendo la plantilla de orden que el hub lleva para los agentes (`orders` en `hub_docs`). No hace falta ningún plugin ni skill; un proyecto que usa strata-kit puede escribir el mismo archivo con el kit. La propuesta de reparto tiene que apuntar a ese archivo de orden, y si el hub no conoce el vault, solo la acepta con una ruta absoluta.
2. Pregunta a los candidatos por su situación. Los candidatos son las terminales de agente de esta máquina y, después, las terminales de los hubs conectados. El agente predeterminado y los nodos no son candidatos.
3. Sube la propuesta de reparto con `hub_plan_propose`. Cada encargo tiene su capa, los archivos que toca, cómo se comprueba, el texto completo y el destino. El hub solo guarda la propuesta; no la envía a ningún sitio.

## Lo que hace la persona: Plan · Arrange · Decide · Run

Cuando se sube una propuesta de reparto, aparece la notificación `<constructor> proposes a work split`. Al pulsarla se abre el panel de reparto. También se abre desde el grupo `work split` de la paleta de comandos (⌘K). El panel tiene el mismo formato que las paradas de Setup, y son cuatro pasos.

- **Plan**: la propuesta de reparto que subió el constructor. Aparece como un paso ya terminado.
- **Arrange**: una columna por destino, y cada encargo es una tarjeta. La columna de otro hub dice si con esa conexión el trabajo llega al instante, si la persona de ese lado tiene que dejarlo pasar, o si no se puede enviar. Si con `Move to…` de una tarjeta lo encargas a otra columna, el constructor reescribe el encargo para ese destino y sube una versión nueva. Si dos encargos tocan el mismo archivo, llevan una marca de solapamiento y Run queda bloqueado. Resolver el solapamiento o corregir el texto le corresponde al constructor, así que pídele en su terminal que lo vuelva a organizar.
- **Decide**: respondes a las decisiones que preguntó el constructor. Si varios encargos usan un mismo checkout, eliges cómo ejecutarlos: uno detrás de otro (`Ejecutar por turnos`) o alternándose (`Alternar`). Cuando el constructor propuso worktrees, también puedes ejecutarlos en paralelo (`Usar un worktree`). La respuesta va al constructor y queda registrada como decisión de la orden. A la derecha se ve lo que cambió en la versión que volvió a organizar el constructor.
- **Run**: solo se activa cuando no hay nada que lo bloquee. Hasta que lo pulsas, no se envía nada. Al pulsarlo, por cada encargo sale un traspaso del constructor al destino, y los encargos que esperan a otro salen cuando ese termina.

Después de pulsar Run, el mismo panel pasa a ser un panel de progreso y muestra, por cada encargo, hasta dónde ha llegado (en el buzón, trabajando, esperando a la persona de ese lado, bloqueado, terminado) y el resultado. `Stop the rest` no envía lo que queda. Cuando todo termina, el conjunto de resultados va una vez al constructor y aparece la notificación `A work split is done`.

## Conviene saber

- Un encargo que va a una terminal de otro hub llega al instante o espera a una persona en el Inbox de ese lado, según esa conexión y según si esa terminal está abierta a otros hubs ([Pasar trabajo y conectar hubs](handoffs.md)).
- La propuesta de reparto necesita una orden. Si no encuentra o no puede leer el archivo de orden, el hub la rechaza e indica al constructor la plantilla de orden (`orders` en `hub_docs`).
- Si los encargos de la orden llevan un `model_tier` (deep, standard, light), el hub lo lee y la propuesta muestra en cada encargo su tier y su modelo (deep es opus; standard y light, sonnet). Si no hay ninguno escrito, muestra `No tier written`; si es un valor que el hub no conoce, `Tier not known` y el motivo. Una terminal funciona con la configuración de Claude de su persona, así que no se le cambia el modelo (`Runs on that terminal’s model`); la primera línea del traspaso dice el tier, por ejemplo `tier: standard (sonnet)`. Para ver lo que ahorró repartir por tier, compara los tokens y turnos de cada modelo en Usage, en `each model, the last 30 days`.
- Mover, decidir, la forma de usar el checkout, cancelar y Run solo los hace una persona. Con el token de un agente se rechazan.
