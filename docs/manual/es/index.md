---
title: Manual de Quilt
description: Desde poner en marcha Quilt por primera vez hasta las funciones de cada día y qué hacer cuando algo falla. Una página por capítulo.
---

# Manual de Quilt

Quilt es una herramienta que ejecuta los agentes de IA que usas con tu propia suscripción (Claude Code, Codex, Antigravity) reunidos en un hub por dispositivo. El hub inicia las sesiones de los agentes, pasa trabajo entre sesiones y, según una política, bloquea lo que un agente quiere hacer o se lo pregunta a una persona. Todo lo que necesita tu mano se reúne en un único Inbox, y lo decides ahí, desde el Mac o desde el móvil.

![El Overview de un hub: lo que te espera, los agentes predeterminados claude-1 y codex-1, los nodos y sus estados, el trabajo reciente junto con lo que sigue abierto, y las tareas.](/captures/guide/applique.webp)

## Cómo leer este manual

Si es tu primera vez, empieza por [Primeros pasos](getting-started.md). Te lleva de una vez desde poner en marcha el hub y conectar los agentes hasta pasar tu primer trabajo y aprobarlo en el Inbox. Después, elige el capítulo de la función que necesites.

| Capítulo | Léelo cuando |
|---|---|
| [Primeros pasos](getting-started.md) | Instalas por primera vez y pasas tu primer trabajo |
| [Hubs y el agente predeterminado](appliques.md) | Quieres conocer las pantallas de la consola, dónde están los ajustes o cambiar el agente predeterminado |
| [Nodos](pieces.md) | Añades una carpeta, un contenedor, otra máquina o un servidor de solo lectura donde trabajen los agentes |
| [Terminales](terminals.md) | Abres terminales dentro de la app, las dejas funcionando aunque las cierres, conectas al hub los agentes de una terminal y continúas en una conversación nueva cuando la conversación se llena |
| [Inbox](inbox.md) | Gestionas aprobaciones, preguntas, trabajo recibido, archivos y propuestas, y consultas decisiones anteriores |
| [Reglas de aprobación](gate-policy.md) | Decides qué pueden hacer los agentes sin preguntar y qué debe esperar a una persona |
| [Pasar trabajo y conectar hubs](handoffs.md) | Envías trabajo y mensajes entre sesiones, y a tus otras máquinas o al hub de un colega |
| [Repartir el trabajo](work-split.md) | Repartes un trabajo grande entre varias terminales |
| [Enviar archivos entre hubs](files.md) | Envías y recibes archivos con el hub de otra máquina |
| [Documents y búsqueda en la KB](documents.md) | Reúnes y buscas documentos, preguntas a los documentos y revisas las propuestas de las sesiones |
| [Flujos y compartir flujos](flows.md) | Conviertes en un grafo un trabajo que se repite, lo ejecutas y lo compartes con hubs conectados |
| [HighFive y Jobs](highfive.md) | Quieres que algo responda por ti mientras no estás, o ejecutar trabajo según un horario |
| [Skills y plugins](skills.md) | Ves y cambias los plugins y skills que han instalado los agentes |
| [Móviles y dispositivos](phone.md) | Conectas al hub la app del móvil u otro PC que solo tiene la app |
| [Instalar, actualizar y revertir](install.md) | Instalas en cada sistema operativo, actualizas a una versión nueva o vuelves a la anterior |
| [Solución de problemas y preguntas frecuentes](troubleshooting.md) | No llegas al hub o algo no aparece |
| [Glosario](glossary.md) | Quieres saber qué significan palabras como hub, nodo o puente |
| [Condiciones de los proveedores y aviso legal](vendor-terms.md) | Quieres saber qué cumple Quilt bajo las condiciones de cada empresa y de qué no es responsable |

## Los nombres de pantalla y el idioma

Los títulos de pantalla, menús, botones e indicadores de estado de Quilt están en inglés en todos los idiomas, con una excepción: los ajustes (sus páginas, secciones y campos) y los pasos y botones del asistente de configuración se muestran en el idioma de la pantalla. Los demás nombres de pantalla, este manual los escribe tal como aparecen en la app. Un lugar de los ajustes se escribe con los títulos en inglés que llevan los enlaces de la consola; esos nombres en inglés también sirven para buscar en los ajustes. Por ejemplo, `<hub> settings › Node approval rules` es la sección Node approval rules (en el apartado Safety) de los ajustes de ese hub, con el nombre del hub en lugar de `<hub>` (la consola muestra `alpha settings › Node approval rules`). Los de This device se escriben como `This device › Notifications`. Los ajustes del hub son, en la app de escritorio, los apartados de Hub de la ventana de ajustes aparte (⌘, o Ctrl+,, o Settings al final de la barra lateral), y en el móvil y el navegador, la pestaña Settings de la pantalla del hub. Las frases que explican están traducidas al español.

## Qué forma Quilt

- **Hub.** Un servicio en segundo plano que se ejecuta uno por dispositivo. Inicia las sesiones de los agentes, guarda un registro y se conecta con otros hubs. En la barra lateral de la consola, cada hub aparece como un recuadro con sus nodos y su agente predeterminado.
- **Consola.** La app con la que ves y manejas el hub. La app de escritorio para Mac y Linux, las apps para iPhone y Android y el navegador usan las mismas pantallas.
- **Nodo.** Un lugar donde un agente trabaja aparte del resto. Puede ser una carpeta de esta máquina, un contenedor, una máquina virtual, otra máquina o una carpeta de documentos.
- **hubctl.** El comando que hace lo mismo desde una terminal. En la máquina del hub, `~/.quilt/bin/hubctl` llega a ese hub sin configurar nada.

El significado de cada palabra está reunido en el [Glosario](glossary.md).

*Las pantallas se capturaron con las pruebas de extremo a extremo de la consola contra hubs de prueba. Nombres como alpha, beta y dev son datos de prueba, y los nombres de máquina, rutas, direcciones y códigos están enmascarados.*
