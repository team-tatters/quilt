---
title: Glosario
description: El significado de las palabras que usa Quilt, como hub, nodo, agente predeterminado, puente de terminal o HighFive.
---

# Glosario

Quilt reúne en un hub por equipo los lugares donde trabajan los agentes (los nodos) y conecta los hubs entre sí. La segunda columna de esta tabla recoge la palabra que ves en una pantalla en inglés; en otro idioma, los ajustes, el asistente de configuración y muchos otros nombres de pantalla se muestran en el idioma de la pantalla.

| Término | En pantalla | Significado |
|---|---|---|
| Hub | hub | El servicio en segundo plano de un equipo, junto con sus nodos y su agente predeterminado. Inicia las sesiones de los agentes, pasa trabajo, guarda un registro y se conecta con otros hubs. En pantalla cada hub es una fila del panel Hubs, su agente predeterminado está en la pestaña Agents de la pantalla del hub, y sus nodos se agrupan por hub en el panel Nodes. Hay un hub en cada equipo, y también funcionan varios hubs en un mismo equipo |
| Nodo | node | Un equipo en el que el hub ejecuta comandos o que vigila. Se describe con lugar, conexión y permiso. En pantalla, la lista de nodos es Nodes |
| Equipo | This computer · Other computer | Una fila de la lista de nodos. Cada hub tiene un `Este equipo`, que no se puede borrar; cualquier otro equipo muestra `conectado` o `no conectado` |
| Lugar · conexión · permiso | Place · Connection · Permission | Las tres palabras de un equipo: dónde está, cómo llega a él el hub y hasta dónde puede llegar un agente allí |
| Lugares de ejecución | Places to run | Dentro de un equipo, donde un agente trabaja aparte del resto: una carpeta, un contenedor, una máquina virtual |
| Agente predeterminado | default agent | La sesión propia del hub, no la de un nodo (`claude.main`, `codex.main`, `antigravity.main`). Recibe trabajo y arranca con el primer mensaje, no con el hub. En pantalla aparece con un nombre como `claude-1` |
| Sesión | session | Una sesión de agente (Claude Code · Codex · Antigravity que ejecuta el hub), una sesión de shell (cada turno es un comando y la salida es la respuesta) o una conversación que una persona usa desde una terminal |
| Consola | console | La app con la que ves y manejas el hub. Las apps de Mac y Linux, las apps del móvil y el navegador tienen las mismas pantallas |
| Dispositivo | device | Una pantalla para ver y manejar el hub desde otro lugar: un móvil, o un PC que solo ejecuta la app, sin hub. Se conecta con un código de conexión |
| Inbox | Inbox | Donde se reúne todo lo que necesita la mano de una persona: aprobaciones, preguntas, propuestas, trabajo recibido y avisos |
| Aprobación | approval | Que una persona permita o rechace lo que un agente quiere hacer. Aparece en el Inbox |
| Reglas de aprobación | Approval rules | La tabla de reglas que fija allow · ask · deny para cada llamada de un agente |
| Traspaso | handoff | Que una sesión encargue trabajo a otra sesión. Quien lo recibe lo cierra con un resultado. Junto con enviar (send) y preguntar (ask), es una de las tres formas de pasar trabajo |
| Puente de terminal | terminal bridge | El lugar donde un agente que una persona inició en una terminal se conecta al hub (`term.<carpeta>`). Por ahí pasan las peticiones, y quien lee y responde es el agente de esa terminal |
| Proceso guardián | quilt-term | El proceso que mantiene las terminales dentro de la app. Hace que las terminales sigan funcionando aunque reinicies la app o el hub |
| HighFive | HighFive | El modo del hub que, mientras no estás, responde aprobaciones y preguntas por ti dentro del alcance, la freedom y la hora que fijes |
| Tarea | Jobs | Enviar un prompt o ejecutar un flujo según un horario o un webhook |
| Flujo | Flows | Un grafo que une como pasos agentes, personas, código y peticiones (Beta). Una versión aprobada se puede compartir con un hub conectado |
| Reparto del trabajo | work split | Una propuesta de reparto con la que el agente de una terminal (el constructor) reparte trabajo entre varias terminales. Solo sale cuando una persona la revisa y pulsa Run |
| Constructor | builder | El agente de una terminal que sube la propuesta de reparto del trabajo |
| Continuidad | Terminal continuity | Pasar un agente con la conversación llena a una conversación nueva junto con un archivo de traspaso. En las terminales, la propuesta la decide una persona o HighFive |
| Aviso de correo | New hub mail | Que el hub escriba una línea en una terminal en reposo para avisar de que hay correo en su buzón |
| Colección | collection | Un conjunto de documentos dentro de Documents. Es una carpeta indicada o archivos subidos |
| Modelo auxiliar | Helper model | El modelo que escribe borradores de flujos, instrucciones de HighFive y Explain. No decide nada |
| Servidores de modelos | Model servers | Las direcciones de modelos. El LM Studio, Ollama y SGLang encontrados en este equipo y las direcciones compatibles con OpenAI que añadiste están en una sola lista en `Ajustes › Agentes y modelos › Servidores de modelos`. No son nodos ([Modelos locales](local-models.md)) |
| Funciones básicas | Basic features | Documentos y artefactos. Donde tableros, maquetas y búsqueda guardan sus archivos; no son nodos. En el teléfono, `Ajustes › Funciones básicas`; en las demás pantallas, Documents y Artifacts de la barra de iconos |
| Skills y plugins | Skills and plugins | Los plugins, marketplaces y skills que han instalado los agentes. Solo una persona los aplica; los agentes solo proponen |
| Código de conexión | connection code | Un código de un solo uso para conectar un dispositivo o un hub. Funciona una vez, en un plazo de 10 minutos |
| Tarjeta de conexión | connection card | La tarjeta que muestra un hub conectado y los permisos en cada dirección. Está en `Ajustes › Dispositivos y otros hubs › Otros hubs` |
| Todo en ambos sentidos | Everything both ways | Una conexión entre hubs en la que cada lado abre las pantallas y terminales del otro, y el trabajo enviado se ejecuta al instante |
| Solo enviar trabajo | Only send work | Una conexión entre hubs en la que cada lado solo pasa trabajo al otro, y ese trabajo espera hasta que el otro lado lo deja pasar |
| Solo ver | View only | Un permiso: solo llegan el estado y las listas del otro lado, y no se ejecuta ningún comando ni se abre ninguna terminal. Puede tenerlo un servidor que se conecta desde su lado |
| hubctl | hubctl | El comando para manejar el hub desde una terminal |
| Carpeta de inicio del hub | `~/.quilt` | La carpeta con los ajustes, tokens y registros que usa el hub |
