---
title: Manual de Quilt
description: Desde poner en marcha Quilt por primera vez hasta las funciones de cada día y qué hacer cuando algo falla. Una página por capítulo.
---

# Manual de Quilt

Quilt es una herramienta que ejecuta los agentes de IA que usas con tu propia suscripción (Claude Code, Codex, Antigravity) reunidos en un hub por dispositivo. El hub inicia las sesiones de los agentes, pasa trabajo entre sesiones y, según una política, bloquea lo que un agente quiere hacer o se lo pregunta a una persona. Todo lo que necesita tu mano se reúne en un único Inbox, y lo decides ahí, desde el Mac o desde el móvil.

![El Summary de un hub: lo que te espera, los nodos y sus estados, el trabajo reciente junto con lo que sigue abierto, y las tareas.](/captures/guide/applique.webp)

## Cómo leer este manual

Si es tu primera vez, empieza por [Primeros pasos](getting-started.md). Te lleva de una vez desde poner en marcha el hub y conectar los agentes hasta pasar tu primer trabajo y aprobarlo en el Inbox. Después, elige el capítulo de la función que necesites.

| Capítulo | Léelo cuando |
|---|---|
| [Primeros pasos](getting-started.md) | Instalas por primera vez y pasas tu primer trabajo |
| [Hubs y el agente predeterminado](appliques.md) | Quieres conocer las pantallas de la consola, dónde están los ajustes o cambiar el agente predeterminado |
| [Nodos](pieces.md) | Añades un equipo (este u otro) y las carpetas, contenedores y máquinas virtuales de dentro |
| [Terminales](terminals.md) | Abres terminales dentro de la app, las dejas funcionando aunque cierres su pestaña, conectas al hub los agentes de una terminal y continúas en una conversación nueva cuando la conversación se llena |
| [Inbox](inbox.md) | Gestionas aprobaciones, preguntas, trabajo recibido, archivos y propuestas, y consultas decisiones anteriores |
| [Reglas de aprobación](gate-policy.md) | Decides qué pueden hacer los agentes sin preguntar y qué debe esperar a una persona |
| [Pasar trabajo y conectar hubs](handoffs.md) | Envías trabajo y mensajes entre sesiones, y a tus otras máquinas o al hub de un colega |
| [Repartir el trabajo](work-split.md) | Repartes un trabajo grande entre varias terminales |
| [Enviar archivos entre hubs](files.md) | Envías y recibes archivos con el hub de otra máquina |
| [Documents y búsqueda en la KB](documents.md) | Reúnes y buscas documentos, preguntas a los documentos y revisas las propuestas de las sesiones |
| [Flujos y compartir flujos](flows.md) | Conviertes en un grafo un trabajo que se repite, lo ejecutas y lo compartes con hubs conectados |
| [HighFive y Jobs](highfive.md) | Quieres que algo responda por ti mientras no estás, o ejecutar trabajo según un horario |
| [Modelos locales](local-models.md) | Ejecutas agentes o borradores en un servidor de modelos propio |
| [Skills y plugins](skills.md) | Ves y cambias los plugins y skills que han instalado los agentes |
| [Móviles y dispositivos](phone.md) | Conectas al hub la app del móvil u otro PC que solo tiene la app |
| [Instalar, actualizar y revertir](install.md) | Instalas en cada sistema operativo, actualizas a una versión nueva o vuelves a la anterior |
| [Solución de problemas y preguntas frecuentes](troubleshooting.md) | No llegas al hub o algo no aparece |
| [Glosario](glossary.md) | Quieres saber qué significan palabras como hub, nodo o puente de terminal |
| [Política de privacidad (en inglés)](https://quilt.tatters.io/docs/privacy/) | Quieres saber qué se guarda en tu máquina y qué sale de ella |
| [Condiciones de los proveedores y aviso legal](vendor-terms.md) | Quieres saber qué cumple Quilt bajo las condiciones de cada empresa y de qué no es responsable |

## Los nombres de pantalla y el idioma

Los ajustes (sus páginas, secciones y campos), los pasos y botones del asistente de configuración y muchos otros nombres de pantalla se muestran en el idioma de la pantalla. Este manual escribe en español los nombres de los ajustes; la mayoría de los demás nombres de pantalla los escribe tal como aparecen en una pantalla en inglés. Un lugar de los ajustes se escribe con los títulos reales de su página y su sección, por ejemplo `Ajustes › Aprobaciones y seguridad › Reglas de aprobación de nodos`. Los ajustes son uno solo: los del hub elegido arriba y los de este dispositivo están en las mismas páginas. En la app de escritorio son una ventana de ajustes aparte. Ábrela con ⌘, o Ctrl+,, o con Ajustes al pie de la barra de iconos. En un navegador, pulsa Ajustes al pie de la barra de iconos. En el móvil, usa `Settings ↗` en la pantalla del hub o Ajustes en el menú ≡.

## Qué forma Quilt

- **Hub.** Un servicio en segundo plano que se ejecuta uno por equipo, junto con sus nodos y su agente predeterminado. Inicia las sesiones de los agentes, guarda un registro y se conecta con otros hubs. En el panel de la consola, la lista de cada área está agrupada por hub.
- **Consola.** La app con la que ves y manejas el hub. La app de escritorio para Mac y Linux, las apps para iPhone y Android y el navegador usan las mismas pantallas.
- **Nodo.** Un equipo en el que el hub ejecuta comandos o que vigila: este equipo u otro. Los agentes trabajan en las carpetas, contenedores y máquinas virtuales que tiene dentro.
- **hubctl.** El comando que hace lo mismo que la consola desde una terminal. En la máquina del hub, `~/.quilt/bin/hubctl` llega a ese hub sin configurar nada.

El significado de cada palabra está reunido en el [Glosario](glossary.md).

*Las pantallas se capturaron con las pruebas de extremo a extremo de la consola contra hubs de prueba. Nombres como alpha, beta y dev son datos de prueba, y los nombres de máquina, rutas, direcciones y códigos están enmascarados.*
