---
title: Instalar, actualizar y revertir
description: Cómo poner en marcha el hub en un Mac, un escritorio Linux, Windows o un servidor Linux, actualizarlo a una versión nueva y volver a la anterior. Qué funciona en cada sistema operativo.
---

# Instalar, actualizar y revertir

En cualquier sistema operativo, poner en marcha el hub es el mismo `hub init`. En el Mac y en el escritorio Linux, la app lo muestra como una pantalla en `Ajustes › Instalación, actualización y copia`. En Windows lo ejecuta una línea de `install.ps1`. En un servidor Linux sin pantalla, lo ejecutas en la shell. Ejecutarlo de nuevo sobre un hub ya instalado es una actualización. La actualización dice primero qué cambia y hace copia de seguridad de los ajustes y del binario anterior. `hub rollback` revierte la actualización.

## Lo que necesitas

| Máquina | Qué hace falta |
|---|---|
| Mac | Apple silicon. Un agente instalado y con la sesión iniciada para usarlo como agente predeterminado (Claude Code, Codex o Antigravity). Tailscale, para conectar otros dispositivos. Docker Desktop para nodos de contenedor, QEMU para nodos de máquina virtual y tmux para sesiones de shell |
| Escritorio Linux | La app todavía no se ha comprobado en una máquina real (ver más abajo). Un agente y Tailscale. `wl-clipboard` o `xclip` para pegar imágenes en la terminal. KVM y QEMU para nodos de máquina virtual, y Docker para nodos de contenedor |
| PC con Windows | Claude Code y Tailscale. Si tienes Git for Windows, las sesiones de shell se ejecutan con bash |
| Servidor Linux | Un agente y Tailscale. KVM y QEMU para nodos de máquina virtual |
| Servidor que conectarás como equipo de solo ver | Una vía para llegar al hub (Tailscale u otra) y `curl`. No hace falta ningún agente |

## Mac

1. [Descarga Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg) (Apple silicon), ábrelo y mueve Quilt a la carpeta Aplicaciones.
2. Abre Quilt. La app para Mac está firmada con Developer ID y notarizada por Apple, así que macOS solo pregunta una vez si quieres abrir una app descargada de internet.
3. Si no hay hub, aparece la revisión de la primera instalación en `Ajustes › Instalación, actualización y copia`. Comprueba el agente predeterminado, los demás dispositivos, el servicio en segundo plano y lo que puede hacer el agente predeterminado, y pulsa `Configurar el hub`. El orden detallado está en [Primeros pasos](getting-started.md).

Si necesitas nodos de máquina virtual o de contenedor, los grupos Nodos de máquina virtual y Nodos de contenedor del mismo apartado muestran qué falta, y ahí mismo consigues también las imágenes.

El grupo **Permisos** del mismo apartado muestra lo que macOS ha permitido a Quilt: Files and folders (acceso total al disco), Screen recording (agentes que hacen capturas de pantalla), Automation (agentes que manejan otras apps) y Local network. En cada fila, `Abrir Ajustes del Sistema` abre ese lugar de los Ajustes del Sistema.

El hub de un Mac puesto en marcha con la app es un programa que va dentro de la app, y la app lo registra como su propio ítem de inicio (un agente de launchd). Por eso aparece como Quilt en los ítems de inicio y en la lista de permisos de los Ajustes del Sistema. Si actualizas o mueves la app, la app lo vuelve a registrar la próxima vez que se abra.

## Escritorio Linux

Es la misma app que en el Mac, con las mismas pantallas. Cada versión se publica en dos formatos.

- **AppImage**: dale permiso de ejecución (`chmod +x`) y ábrela. La app detecta sola las versiones nuevas, y la actualizas con `descargar y reiniciar` en la fila de la app de Instalación y actualización.
- **.deb**: instálalo con `sudo apt install ./Quilt_….deb`. Las versiones nuevas las descargas tú y las vuelves a instalar.

El hub se ejecuta como servicio de usuario de systemd. Para que siga funcionando después de cerrar sesión, un administrador ejecuta `sudo loginctl enable-linger <usuario>`. La app no instala paquetes del sistema por su cuenta; si falta alguno, muestra una línea `sudo apt install …`. El código de la app de escritorio para Linux está completo, pero todavía falta comprobar la compilación y la ejecución en una máquina real.

## Windows

Descomprime el zip de la versión (`quilt-windows-amd64.zip`) y, en PowerShell, dentro de esa carpeta:

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

Desbloquea los archivos, comprueba Claude Code y Tailscale y ejecuta `hub init`. `hub init` configura el hub como una tarea programada que arranca con tu cuenta al iniciar sesión, sin permisos de administrador. Después el script imprime un código de conexión para la máquina que nombraste con `-Device`. Un hub de Windows es un hub sin app, así que pega ese código en `Hub sin la app` en la consola del Mac. El campo está en el apartado plegado `Avanzado — una dirección que no aparece · un hub sin la app · un código de conexión`, al final de la pantalla de conexión de `Conectar otro hub`, en la cuarta parada de `Ajustes › Inicio` ([Pasar trabajo y conectar hubs](handoffs.md)).

## Servidor Linux

```bash
tar xzf quilt-linux-amd64.tar.gz && quilt-linux-amd64/bin/hub init
```

El hub se ejecuta como servicio de usuario de systemd. Para añadir el primer nodo, ejecuta `hubctl piece add <nombre> --folder <carpeta>`. Lo que hace la pantalla de revisión de la app, en la shell se hace con argumentos.

```bash
hub init --plan          # qué cambia y qué se mantiene, los candidatos a agente predeterminado y su sesión. No cambia nada
hub init --lead codex    # lo pone en marcha con el agente predeterminado elegido: auto (predeterminado), claude, codex, antigravity, none
hub init --listen none   # no acepta otros dispositivos
```

## Un servidor como equipo de solo ver

En un servidor Linux que solo debe enviar su entorno, sin poner en marcha un hub, instala solo `quilt-piece`. En Añadir un nodo del hub elige `Otro equipo` › `Se conecta desde su lado` y marca `Solo enviar — envía su estado y listas, y no ejecuta nada`. El hub te da entonces una línea para pegar en el servidor ([Nodos](pieces.md)).

## Qué funciona en cada sistema operativo

| Función | Mac | Linux | Windows |
|---|---|---|---|
| Primera instalación | La app, o `hub init` | En escritorio, la app; en servidor, `hub init` | `install.ps1` |
| El hub como servicio | Ítem de inicio de la app (launchd). Si lo pones en marcha con `hub init`, un servicio de launchd | Servicio de usuario de systemd | Tarea programada (sin permisos de administrador) |
| Sesiones de shell | tmux | tmux | bash si hay Git Bash; si no, PowerShell |
| Terminales dentro de la app (siguen al cerrarlas) | Sí | Incluido en la compilación, sin comprobar | No |
| Nodos de contenedor | Docker Desktop | Docker | Docker Desktop (WSL2), sin comprobar |
| Nodos de máquina virtual | QEMU + HVF | QEMU + KVM | No |
| Equipos de solo ver (lado del servidor) | No | Sí | No |
| App de consola | Sí (notarizada) | AppImage · .deb, sin comprobar | Solo el código, sin comprobar |

Si intentas usar una función que no está disponible, aparece un error que dice que todavía no existe en esta plataforma.

Un paso de comando de un flujo en un nodo Windows necesita Git Bash: sin él, o con `QUILT_WINDOWS_SHELL=powershell`, el paso se detiene y dice por qué.

## Actualizar

Repetir la misma instalación es una actualización. Cuando el hub es más antiguo que el que trae la app, la app instalada de Mac o de Linux lo actualiza sola al arrancar, y el Summary dice cómo fue; si falló, el Summary dice por qué, con `Reintentar`. Donde la app no puede hacerlo, como en un hub que ejecutas a mano, el Summary muestra en su lugar una línea `actualizar el hub`. Púlsala, y el recuadro Actualizar el hub, arriba de `Ajustes › Instalación, actualización y copia`, te muestra antes de que pulses nada:

- **Lo que cambia**: la versión del binario, el mod de las reglas de aprobación, los materiales de imagen y un reinicio.
- **Lo que se mantiene**: los ajustes, las reglas de aprobación, los tokens y la clave del hub, los dispositivos, el estado y el registro, y los nodos.

Antes de cambiar el binario, la actualización copia los ajustes, los tokens, las claves, el estado y el binario anterior en `~/.quilt/backups/<hora>-<versión anterior>` (conserva las tres más recientes) y, al terminar, comprueba que los ajustes, las reglas de aprobación, los tokens y las claves siguen igual, y te lo dice. En la shell, `hub init --plan` también dice qué cambia y qué se mantiene. Los demás hubs de esta máquina que estaban en marcha también se reinician con el mismo binario. Las terminales abiertas no se cortan al actualizar.

### Qué cambió y qué hacer

Cada versión tiene un registro de cambios: lo nuevo, lo que cambió, lo que se arregló y qué hacer después de actualizar. Antes de actualizar, la tarjeta de la versión nueva en `Ajustes › Instalación, actualización y copia` muestra tres líneas del registro de cambios, qué hacer (lo obligatorio primero) y `Registro de cambios completo`; una versión anterior a los registros de cambios muestra solo sus notas.

Después de actualizar, la primera vez que el hub arranca con la versión nueva deja un aviso en el Inbox: `Quilt se actualizó: qué cambió y qué hacer`. Si te saltaste versiones (de 1.0.0-beta.14 a 17), van en un solo aviso, una parte por versión ([Inbox](inbox.md)). La consola también lo muestra una vez: una ventana pequeña arriba a la derecha (desde abajo en un móvil). Si hay algo que debes hacer, o te saltaste versiones, se abre en su lugar la página de actualización.

Cuando la app del teléfono es más antigua que el hub, una línea bajo la barra superior del teléfono lo dice (`Hub 1.0.0-beta.17: actualiza esta app para usar lo nuevo`), y la fila de ese teléfono en `Ajustes › Dispositivos y otros hubs › Mis dispositivos` del Mac dice lo mismo. Un hub conectado de una versión más antigua tiene la misma línea en su tarjeta. Un agente que se conecta por primera vez tras la actualización recibe una vez qué herramientas cambiaron, y lee el registro con `hub_docs`.

## Revertir

```bash
hub rollback            # al binario de la copia de seguridad más reciente
hub rollback --files    # también los ajustes, tokens, claves y estado de esa copia
hub rollback --list     # lista de copias de seguridad
```

Si reviertes sin `--files`, se conservan los ajustes que cambiaste después de actualizar. Para devolver un solo ajuste a una versión anterior, restaura esa versión en `Ajustes › Instalación, actualización y copia › Copia y traslado`.

La copia de seguridad de una actualización también guarda una copia de `quilt.db`. `hub rollback --files` no borra el `quilt.db` actual: lo mueve a `replaced/<hora>/` y repone el de la copia. La versión que movió los registros a `quilt.db` (2026-12-15) importa una vez los archivos antiguos (`transcript.jsonl`, `terminals.json`, `state.json`) al arrancar por primera vez y sigue escribiéndolos durante esa versión. Así, si vuelves a la versión anterior, los registros, el correo y el estado de ese intervalo siguen ahí. Cuando vuelves a actualizar, lo que la versión anterior escribió mientras tanto también entra en `quilt.db`.

## La carpeta de inicio del hub

Todo lo que usa el hub está en `~/.quilt` (en Windows, `%USERPROFILE%\.quilt`). Los hubs adicionales de una máquina están en `~/.quilt/appliques/<nombre>/`, con la misma estructura. Los archivos de esta carpeta no se editan a mano; se cambian desde Ajustes en la app o con `hubctl`.

| Ubicación | Contenido |
|---|---|
| `hub.json` | Ajustes del hub, los agentes, los nodos y las tareas |
| `policy.json` | Las reglas de aprobación |
| `operator.token` | El token de la persona (el operador). Nunca sale de esta máquina |
| `quilt.db` | Registros, correo de las terminales y estado del hub (desde la versión del 2026-12-15). Cuando los registros pasan de 200 MB, los más antiguos se mueven a `quilt-archive-<fecha>.db`, a su lado, y no se borran. Los tamaños se ven en `Ajustes › Instalación, actualización y copia › Almacenamiento` |
| `history/`, `backups/` | Versiones anteriores de los ajustes y copias de seguridad previas a cada actualización |
| `lead/work/` | La carpeta donde trabaja el agente predeterminado |
