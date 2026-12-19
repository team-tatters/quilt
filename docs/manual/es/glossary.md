---
title: Glosario
description: El significado de las palabras que usa Quilt, como hub, nodo, agente predeterminado, puente de terminal o HighFive.
---

# Glosario

Quilt reúne en un hub por dispositivo los lugares donde trabajan los agentes (los nodos) y conecta los hubs entre sí. Los nombres de pantalla están en inglés en todos los idiomas, salvo los ajustes y el asistente de configuración, que se muestran en el idioma de la pantalla. La segunda columna de esta tabla recoge el nombre en inglés, que también sirve para buscar en los ajustes.

| Término | En pantalla | Significado |
|---|---|---|
| Hub | hub | Un servicio en segundo plano que se ejecuta uno por dispositivo. Inicia las sesiones de los agentes, pasa trabajo, guarda un registro y se conecta con otros hubs |
| Nodo | node | Un lugar donde un agente trabaja aparte del resto: una carpeta de esta máquina, un contenedor, una máquina virtual, otra máquina, una carpeta de documentos o un servidor de solo lectura. En pantalla, el conjunto de nodos es Nodes |
| Agente predeterminado | default agent | La sesión propia del hub, no la de un nodo (`claude.main`, `codex.main`, `antigravity.main`). Está siempre disponible, recibe trabajo y arranca con el primer mensaje. En pantalla aparece con un nombre como `claude-1` |
| Sesión | session | Una sesión de agente (Claude Code · Codex · Antigravity que ejecuta el hub), una sesión de shell (cada turno es un comando y la salida es la respuesta) o una conversación que una persona usa desde una terminal |
| Consola | console | La app con la que ves y manejas el hub. Las apps de Mac y Linux, las apps del móvil y el navegador tienen las mismas pantallas |
| Dispositivo | device | Una pantalla para ver y manejar el hub desde otro lugar: un móvil, o un PC que solo ejecuta la app, sin hub. Se conecta con un código de conexión |
| Inbox | Inbox | Donde se reúne todo lo que necesita la mano de una persona: aprobaciones, preguntas, propuestas, trabajo recibido y avisos |
| Aprobación | approval | Que una persona permita o rechace lo que un agente quiere hacer. Aparece en el Inbox |
| Reglas de aprobación | Node approval rules | La tabla de reglas que fija allow · ask · deny para cada llamada de un agente |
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
| Nodo de servidor de modelos | model server | Un nodo que tiene un servidor LM Studio, Ollama o SGLang. Los nodos de agente y los agentes predeterminados trabajan con sus modelos en lugar de con una cuenta ([Modelos locales](local-models.md)) |
| Skills y plugins | Skills and plugins | Los plugins, marketplaces y skills que han instalado los agentes. Solo una persona los aplica; los agentes solo proponen |
| Código de conexión | connection code | Un código de un solo uso para conectar un dispositivo o un hub. Funciona una vez, en un plazo de 10 minutos |
| Tarjeta de conexión | connection card | La tarjeta que muestra un hub conectado y los permisos en cada dirección. Está en `<hub> settings › Incoming: connected here` |
| Full trust | Full trust, both ways | Una conexión entre hubs en la que cada lado abre las pantallas y terminales del otro, y el trabajo enviado se ejecuta al instante |
| Send work | Send work, ask first | Una conexión entre hubs en la que cada lado solo pasa trabajo al otro, y ese trabajo espera hasta que el otro lado lo deja pasar |
| Nodo de solo lectura | Read-only | Un servidor Linux que solo envía su propio entorno. El hub no abre nada en él |
| hubctl | hubctl | El comando para manejar el hub desde una terminal |
| Carpeta de inicio del hub | `~/.quilt` | La carpeta con los ajustes, tokens y registros que usa el hub |
