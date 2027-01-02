# Quilt

Idiomas: [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh.md) · **Español** · [Français](README.fr.md)

Quilt es una app para Mac que ejecuta los agentes de IA que usas con tu propia suscripción (Claude Code, Codex, Antigravity) reunidos en un hub por máquina.
El hub inicia las sesiones de los agentes y pasa trabajo entre ellas; lo que un agente no debe hacer, las reglas de aprobación lo bloquean o te lo preguntan primero.
Todo lo que necesita tu mano se reúne en un único Inbox, y lo decides ahí.

![El Overview de un hub: lo que te espera, los agentes predeterminados claude-1 y codex-1, los nodos y sus estados, el trabajo reciente y las tareas.](captures/guide/applique.webp)

**[Descargar Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)** (Apple silicon) · [Manual](https://quilt.tatters.io/es/docs/) · [Primeros pasos](docs/manual/es/getting-started.md) · [Versiones](https://github.com/team-tatters/quilt/releases)

Este repositorio contiene las versiones firmadas y notarizadas de la app, el manual y la guía para agentes. El código fuente no es público.

## Instalar

1. Descarga `Quilt.dmg` de la [última versión](https://github.com/team-tatters/quilt/releases/latest).
2. Ábrelo y mueve Quilt a la carpeta Applications.
3. La primera vez que lo abras, pon en marcha el hub de este Mac en This device › Install and update.

Cada versión está firmada con Developer ID Application: Tatters Lab INC. y notarizada por Apple.

## Lo que necesitas

- Un Mac con Apple silicon.
- Un agente para usar como agente predeterminado (Claude Code, Codex o Antigravity), instalado y con la sesión iniciada con tu propia suscripción.
- Tailscale, si quieres conectar un móvil u otras máquinas.
- Si hace falta: Docker Desktop para nodos de contenedor, QEMU para nodos de máquina virtual y tmux para sesiones de shell.

El detalle, y lo que necesitan otros sistemas operativos, está en [Instalar, actualizar y revertir](docs/manual/es/install.md).

## Un vistazo

| | |
|---|---|
| ![Una aprobación en el Inbox: el agente de una terminal quiere ejecutar un comando en el nodo srv, con Approve, Deny y Later.](captures/guide/inbox.webp) | ![Las reglas de aprobación: una tabla con allow, ask o deny en cada regla, y un campo para probar una llamada antes de guardar.](captures/guide/gate.webp) |
| **Inbox.** Aprobaciones, preguntas y trabajo que te pasan, decididos en un solo sitio. | **Reglas de aprobación.** Lo que los agentes pueden hacer sin preguntar y lo que espera a una persona. |
| ![Un flujo nuevo esbozado por un modelo auxiliar local en el lienzo de Flows: pasos ask, http y respond, y los campos que dejó en blanco marcados para revisar.](captures/value/flows.webp) | ![Conectar otro hub: elegir de quién es la máquina y qué puede hacer cada lado; nada cambia hasta que una persona del otro lado lo permite.](captures/guide/handoffs.webp) |
| **Flujos.** Convierte el trabajo repetido en un grafo que ejecuta el hub. | **Conectar hubs.** Pasa trabajo a tus otras máquinas o al hub de un compañero. |

## Documentación

- El [manual](https://quilt.tatters.io/es/docs/) en quilt.tatters.io, en seis idiomas. Las mismas páginas están en este repositorio en [docs/manual](docs/manual/es/index.md).
- [Primeros pasos](docs/manual/es/getting-started.md): desde poner en marcha el hub hasta aprobar tu primer trabajo.
- [Solución de problemas y preguntas frecuentes](docs/manual/es/troubleshooting.md).
- [Quilt for agents](docs/agent/index.md) (en inglés): lo que hace un agente en Quilt y las herramientas del hub que usa.

## Actualizar

La app busca versiones nuevas por sí sola. Cuando hay una, This device, abajo en la barra lateral, lleva una marca; pulsa `download and restart` en This device › Install and update y la app la descarga y se reinicia. Si la app trae un hub más nuevo, la app instalada actualiza por sí sola el hub de este equipo al arrancar, y el Summary dice cómo fue. Donde no puede, como con un hub que ejecutas a mano, el Summary muestra una línea `update the hub`, y el hub cambia cuando lo actualizas allí.

## Archivos de cada versión

| Archivo | Para qué sirve |
|---|---|
| `Quilt.dmg` | Primera instalación |
| `Quilt.app.tar.gz`, `Quilt.app.tar.gz.sig` | La actualización que la app descarga cuando pulsas `download and restart`, y su firma |
| `latest.json` | La información de la última versión, que la app consulta |
| `quilt-pieces-<platform>.tar.gz`, `.minisig` | Los programas de nodo para máquinas Linux y Windows que la app no trae, y sus firmas |

## Comentarios y seguridad

Informa de un error o pide una función con una [issue](https://github.com/team-tatters/quilt/issues/new/choose). Informa de una vulnerabilidad en privado, como explica [SECURITY.md](SECURITY.md).

## Condiciones de uso

© Tatters Lab INC. All rights reserved.

Quilt ejecuta Claude Code, Codex y Antigravity bajo los términos de cada empresa; lo que Quilt respeta y dónde termina su responsabilidad: [Términos de cada empresa y descargo](https://quilt.tatters.io/es/docs/vendor-terms/).
