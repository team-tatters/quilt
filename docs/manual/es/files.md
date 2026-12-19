---
title: Enviar archivos entre hubs
description: Las tres formas de enviar archivos a un hub conectado (el hub de otra máquina), la carpeta y los permisos del lado que recibe, el tamaño y la reanudación de envíos.
---

# Enviar archivos entre hubs

Si envías un archivo a un hub conectado (el hub de otra máquina), se coloca en una carpeta de esa máquina, y quién envió qué y cuándo queda registrado en los dos hubs. No hace falta abrir un acceso remoto aparte. La conexión tiene que permitir archivos: en la [tarjeta de conexión](handoffs.md), el elemento Write `files` de esa dirección tiene que estar activado. Las conexiones Full trust lo incluyen.

## Tres formas de enviar

- **Send file…**: `Send file…`, en la cabecera del Overview del hub (solo aparece cuando hay un hub conectado), o el menú de la fila del hub conectado en la barra lateral. En el panel eliges el destino (To), el archivo y, si quieres, la terminal de esa máquina a la que pasar la ruta (`Hand the path to`, solo en tus máquinas). Cada fila de To indica qué pasa si lo envías ahí: si es tu máquina, se coloca al instante; si es la máquina de otra persona, primero tienen que aceptarlo en su Inbox; y si la conexión no permite archivos, solo muestra el motivo y no se puede elegir.
- **Soltar o pegar en la terminal de otra máquina**: si arrastras o pegas un archivo en la terminal de otra máquina, una franja bajo la terminal pregunta una vez (a qué máquina, dónde se coloca, y que la ruta entrará en la línea de entrada de esta terminal). Lo envías con `Send` y, al terminar, la ruta donde se recibió entra en la línea de entrada (no se pulsa Enter). Si lo sueltas en una terminal de esta máquina, solo se escribe la ruta, como siempre ([Terminales](terminals.md)).
- **Adjuntos de Send…**: adjuntas archivos a un mensaje que envías con `Send…` del Inbox a una sesión de otro hub. Los archivos se suben en cuanto los adjuntas, y Send solo se puede pulsar cuando se han subido todos. El mensaje va, con esas rutas, después de que se coloquen los archivos. Si es la sesión de otra persona, los archivos y el mensaje esperan juntos hasta que esa persona pulse aceptar.

El móvil solo puede enviar. No recibe archivos.

## El lado que recibe: `<hub> settings › Received files`

El lugar donde se reciben lo decide el hub que recibe. El lado que envía no puede elegir la ruta de la máquina que recibe. Se fija en la sección **Received files** del apartado Connections de `<hub> settings`.

| Campo | Significado |
|---|---|
| Folder | La carpeta donde se colocan los archivos recibidos. Si la dejas vacía, `~/Downloads`. Si ya existe uno con el mismo nombre, no lo sobrescribe: añade un número detrás del nombre (`budget (2).xlsx`). Quilt no borra los archivos recibidos |
| From someone else's hubs | `Always ask`. Los archivos que llegan del hub de otra persona siempre esperan en el Inbox a que los aceptes. No se puede desactivar |
| From my devices | Los archivos que llegan de tus máquinas conectadas con Full trust. Si `Place at once, without asking` está activado, se colocan al instante; si lo desactivas, también se pregunta por los de tus máquinas |
| Largest file | 2 GB por archivo. Es un valor que fija el hub, y los archivos que lo superan se rechazan antes de enviarse |
| Unanswered files | Un archivo que no se acepta lo retiene el lado que envía durante un día, y después pasa a `not received` |

Un archivo que espera ser aceptado aparece en el Inbox como una fila `file`. Muestra quién lo envió, el nombre y el tamaño, el sha256 y el mensaje que llegó con él, y eliges entre `Accept`, `Decline` (la nota va al lado que envía) y `Later`. HighFive no acepta archivos por ti.

## Mientras se envía y al terminar

- **Mientras se envía.** La franja y la fila muestran los bytes recibidos y el tiempo que queda, y se detiene con `Stop`.
- **Si se corta.** Aparecen el motivo, `Resume` (continúa enviando desde lo que ya se recibió) y `Discard`.
- **Al terminar.** Aparecen la ruta donde se recibió, el sha256 y `Copy path`.
- **Registro.** En los dos hubs queda enviado · recibido · rechazado · no recibido · fallido. El contenido del archivo no queda en el registro.

En la terminal, `hubctl file send <hub> <archivo…>` envía (`--terminal`, `--session`, `--message`), `hubctl file ls` muestra la lista, `hubctl file accept · decline` toma la decisión del lado que recibe, y `hubctl file stop · resume · cancel` maneja lo que se está enviando.
