---
title: Enviar archivos entre hubs
description: Las tres formas de enviar archivos a un hub conectado (el hub de otra máquina), la carpeta y los permisos del lado que recibe, el tamaño y la reanudación de envíos.
---

# Enviar archivos entre hubs

Si envías un archivo a un hub conectado (el hub de otra máquina), se coloca en una carpeta de esa máquina, y quién envió qué y cuándo queda registrado en los dos hubs. No hace falta abrir un acceso remoto aparte. La conexión tiene que permitir archivos: en la [tarjeta de conexión](handoffs.md), el elemento Write `files` de esa dirección tiene que estar activado. Las conexiones Full trust lo incluyen.

## Tres formas de enviar

- **Enviar archivo…**: `Enviar archivo…`, en la cabecera del Summary del hub (solo aparece cuando hay un hub conectado), o el menú de la fila del hub conectado en el panel Hubs. En el panel `Enviar archivo…` eliges el archivo y el destino (To). Si quieres, elige también la terminal de esa máquina a la que pasar la ruta (`Pasar la ruta a`, solo en tus máquinas). Cada fila de To indica qué pasa si lo envías ahí. En tu propia máquina conectada con Full trust, el archivo se coloca al instante, salvo que ese hub esté configurado para preguntar. En la máquina de otra persona, esa persona tiene que aceptarlo primero en su Inbox. La fila de una conexión que no permite archivos solo muestra el motivo, y no puedes elegirla.
- **Soltar o pegar en la terminal de otra máquina**: arrastra un archivo a la terminal de otra máquina, o pégalo ahí. El archivo también puede venir del árbol o del archivo abierto en Files, junto a una terminal de esta máquina ([Terminales](terminals.md)). Una pregunta sobre la terminal pregunta una vez: a qué máquina va el archivo, dónde se coloca, y que la ruta entrará en la línea de entrada de esta terminal. `Copiar e insertar` lo envía y, al terminar, la ruta donde se recibió entra en la línea de entrada (no se pulsa Enter). Si lo sueltas en una terminal de esta máquina, solo se escribe la ruta, como siempre ([Terminales](terminals.md)).
- **Adjuntos de Send…**: adjuntas archivos a un mensaje que envías con `Send…` del Inbox a una sesión de otro hub. Los archivos se suben en cuanto los adjuntas, y Send solo se puede pulsar cuando se han subido todos. El mensaje va, con esas rutas, después de que se coloquen los archivos. Si es la sesión de otra persona, los archivos y el mensaje esperan juntos hasta que esa persona pulse aceptar.

El móvil solo puede enviar. No recibe archivos.

## El lado que recibe: `Ajustes › Archivos recibidos`

El lugar donde se reciben lo decide el hub que recibe. El lado que envía no puede elegir la ruta de la máquina que recibe. Se fija en `Ajustes › Archivos recibidos`, con el hub que recibe elegido.

| Campo | Significado |
|---|---|
| Carpeta | La carpeta donde se colocan los archivos recibidos. Si la dejas vacía, `~/Downloads`. Si ya existe uno con el mismo nombre, no lo sobrescribe: añade un número detrás del nombre (`budget (2).xlsx`). Quilt no borra los archivos recibidos |
| De hubs de otras personas | `Preguntar siempre`. Los archivos que llegan del hub de otra persona siempre esperan en el Inbox a que los aceptes. No puedes desactivar `Preguntar siempre` |
| De mis dispositivos | Los archivos que llegan de tus máquinas conectadas con Full trust. Si `Colocar al instante, sin preguntar` está activado, se colocan al instante. Si lo desactivas, Quilt también te pregunta por los de tus máquinas |
| Archivo más grande | 2 GB por archivo. Es un valor que fija el hub, y los archivos que lo superan se rechazan antes de enviarse |
| Archivos sin responder | Un archivo que no se acepta lo retiene el lado que envía durante un día, y después pasa a `not received` |

Un archivo que espera ser aceptado aparece en el Inbox como una fila `file`. Muestra quién lo envió, el nombre y el tamaño, el sha256 y el mensaje que llegó con él, y eliges `Aceptar`, `Rechazar` (la nota va al lado que envía) o `Later`. Mientras Cover está activado, puede aceptar por ti un archivo de tus propios equipos; uno del hub de otra persona, solo si elegiste que también los acepte.

## Mientras se envía y al terminar

- **Mientras se envía.** La franja y la fila muestran los bytes recibidos y el tamaño total, y `Detener` lo detiene.
- **Si se corta.** En los archivos soltados o pegados en una terminal, aparecen el motivo, `Copiar el resto` y `Dejarlo`.
- **Al terminar.** Aparecen la ruta donde se recibió, el sha256 y `Copiar ruta`.
- **Registro.** En los dos hubs queda enviado · recibido · rechazado · no recibido · fallido. El contenido del archivo no queda en el registro.

En la terminal, `hubctl file send <hub> <archivo…>` envía, con las opciones `--terminal`, `--session` y `--message`. `hubctl file ls` muestra la lista, el lado que recibe decide con `hubctl file accept` o `hubctl file decline`, y `hubctl file stop`, `hubctl file resume` y `hubctl file cancel` manejan lo que se está enviando.
