---
title: Skills y plugins
description: Cómo ver en una pantalla los plugins, marketplaces y skills que han instalado los agentes de esta máquina, e instalarlos, actualizarlos y quitarlos uno a uno. Las propuestas de los agentes y aplicar cambios desde el móvil.
---

# Skills y plugins

**Skills y plugins** es el lugar que muestra qué tiene instalado cada agente de esta máquina y te deja hacer los cambios uno a uno. Lee los plugins, marketplaces, skills y comandos de los propios archivos y comandos de listado de cada agente, y para cambiarlos también usa los propios comandos del agente (`claude plugin …`, `codex plugin …`). Quilt no tiene un catálogo propio ni juzga qué es seguro. Solo muestra de dónde viene cada cosa y qué se ejecuta por su cuenta.

## Dónde se abre

En `Ajustes › Inicio`, pulsa `Abrir` en la fila **Skills y plugins**, debajo de las cuatro paradas. Esta fila no es una parada imprescindible para usar Quilt, así que no cuenta en el progreso de Setup. Los pasos son Find → Choose → Changes → Check.

## Find: qué hay instalado

Aparece una tarjeta por agente, en el orden Claude Code → Codex → Antigravity.

- **Plugins.** El nombre, de qué marketplace y repositorio viene (o una carpeta local), la versión y el commit, si está activado, y lo que se ejecuta por su cuenta (hooks y servidores MCP). Lo que se ejecuta por su cuenta no pasa por las reglas de aprobación como llamadas a herramientas, así que se cuenta aparte en color de aviso.
- **Marketplaces.** El tipo (github, git, url, carpeta), el origen y el commit de la copia que tienes ahora.
- **Skills y comandos.** Los que están fuera de los plugins, y dónde están.

Antigravity aparece como `No se puede leer en esta versión`. Si hay nodos, junto al título eliges esta máquina o un nodo. Las listas de los nodos de máquina virtual, de contenedor y remotos solo se leen; para cambiar lo que trae el pack, cambia el pack, no el nodo.

## Choose · Changes · Check: cambiar

1. En **Choose** eliges `Actualización` o `Quitar` para cada plugin instalado (no para los que vinieron del pack). Añade plugins con `Instalar desde un marketplace…` (solo desde marketplaces registrados en esta máquina) y marketplaces con `Añadir un marketplace…`. Cada marketplace de git tiene también una fila `Refresh marketplace <nombre>`. `Refresh marketplace <nombre>` solo vuelve a descargar la copia de ese marketplace; los plugins instalados se quedan como están.
2. **Changes** despliega, para cada cambio, la versión y el commit actuales → nuevos, los hooks y servidores MCP que aparecen, y las líneas de comando que se ejecutarán de verdad. Lo ves antes de que se ejecute. Pulsa `Apply 1 change` (o `Apply N changes`).
3. **Check** es el resultado de volver a leer después de aplicar. Lo que el hub puede deshacer tiene `Undo` en su fila.

El hub no les pasa `-y`, `--yes` ni `--prune` a los agentes. Los comandos que fija un marketplace solo se aceptan si son exactamente los que viste.

## Quién puede cambiarlos

- **Solo una persona los aplica.** Desde la consola de esta máquina, o desde un móvil emparejado con este hub. En el móvil, los campos que cambian aparecen todos desplegados, uno debajo de otro, con Apply al alcance del pulgar y Later debajo.
- **Los agentes solo proponen.** Cuando un agente pide con `hub_skill_propose` una instalación, actualización o eliminación, o añadir un marketplace, aparece una fila `skill` en el Inbox. No se instala nada. La fila tiene el motivo que escribió el agente (Why) y el cambio pedido, y los botones son `Explicar`, `Abrir en Changes`, `Rechazar` y `Later`. No hay `Approve`. `Abrir en Changes` lleva ese cambio a Changes y muestra todas las líneas, y si lo aplicas ahí, la fila del Inbox también se cierra.
- **Mientras no estás.** Cover puede decidir por ti sobre instalar, actualizar y quitar skills y plugins ([HighFive y Jobs](highfive.md)). Te deja a ti añadir un marketplace e instalar en los ajustes propios de un proyecto. Los Task scopes de Explain no responden a los cambios de skills.
- **Los hubs conectados solo leen.** `Skills y plugins`, en la tarjeta de conexión de `Ajustes › Dispositivos y otros hubs › Otros hubs`, abre en solo lectura la lista de ese hub (si esa conexión permite settings). Los cambios se hacen desde la consola de esa máquina o desde un móvil emparejado con esa máquina.

En la terminal, `hubctl skills inventory` muestra la misma lista, y `hubctl skills plan`, los comandos que se ejecutarían al cambiar. Se aplica desde la pantalla.
