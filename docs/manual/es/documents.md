---
title: Documents y búsqueda en la KB
description: Documents, donde tú y las sesiones compartís los documentos de un hub. Crear colecciones, buscar, preguntar a los documentos, subir archivos y revisar las propuestas de las sesiones.
---

# Documents y búsqueda en la KB

**Documents** es donde tú y las sesiones compartís los documentos de un hub. Una carpeta de Markdown que indicas o los archivos que subes (PDF, documentos de Office, tablas, correo, etc.) se convierten en documentos. Lo que encuentras tú y lo que encuentra una sesión con `kb_search` es lo mismo, y las sesiones no pueden editar un documento directamente: dejan una propuesta. Se abre con el panel Documents de la barra de iconos (`All documents`), y sus filas de colección lo abren con esa colección ya elegida. Tiene cuatro pestañas: Search, Ask, Manage y Proposals.

![Documents › Search: las líneas que coinciden bajo los títulos de sus secciones, y el documento abierto al lado.](/captures/guide/documents.webp)

## Crear colecciones

Los documentos van en colecciones (collection). Hay dos tipos.

- **Point at a folder**: indica una carpeta de Markdown que ya tienes. Los archivos se quedan donde están.
- **Upload here**: el hub guarda los archivos que subes.

En un equipo, una colección se crea en cuatro pasos: elegir la carpeta y un nombre (minúsculas inglesas, números y guiones), elegir quién la lee, crear el índice y probarla, lo que termina con un documento abierto. Un hub sin documentos muestra estos pasos enseguida; si ya los hay, pulsa `Añadir una colección`. `Editar`, sobre los documentos de la colección elegida, usa los mismos pasos para cambiar la carpeta o quién la lee. Los documentos de la carpeta anterior desaparecen de las búsquedas, y otros hubs leen la nueva solo si los eliges de nuevo. En un teléfono, `+ new collection`, en la pestaña Manage, pide el nombre y el tipo.

Las filas del panel izquierdo muestran el número de documentos de cada colección. Sobre los documentos de la colección elegida, una línea muestra cuántos hay, quién la lee, el tipo y el método de búsqueda. Quilt no tiene un indexador propio. Por defecto se usa plain scan, que recorre los documentos en cada búsqueda sin índice, y si en los ajustes de la colección escribes un motor de búsqueda (el comando de un servidor MCP que busca documentos), busca ese motor.

## Search: buscar

Si lo abres sin ninguna palabra, aparecen primero los documentos cambiados recientemente; si escribes palabras, busca. Los resultados muestran las líneas que coinciden y bajo qué sección (diapositiva, capítulo, título) está cada línea. Al pulsar un resultado, el documento se abre en un cajón a la derecha, y si tiene tres secciones o más, aparece un índice. `Abrir en grande` le da toda la pantalla, y un enlace a otro documento lo abre a continuación, con la vuelta al anterior. `Preguntar sobre esto`, bajo el documento, abre Ask para preguntar solo sobre ese documento.

## Ask: preguntar a los documentos

Quien responde no es el agente predeterminado, sino una **sesión dedicada a documentos**. Solo tiene herramientas para buscar y leer documentos, y responde solo con lo que está escrito en ellos. Al principio está desactivada; la activas con `turn on` en la pestaña Ask. Por ahora solo funciona con Claude Code, y se ejecuta con tu suscripción (no se introduce ninguna clave de API).

- **Alcance.** Si eliges una colección a la izquierda, responde solo a partir de ella; si no eliges ninguna, a partir de todas.
- **Fuentes.** Las frases de la respuesta llevan números, y debajo de la respuesta aparecen las fuentes en filas. Al pulsar una, se abre esa sección de ese documento.
- **read y not read.** read significa que la sesión leyó de verdad ese documento. not read significa que citó como fuente un documento que no leyó.
- **no sources** es una respuesta sin ninguna fuente leída, así que no se toma como algo que digan los documentos. **no answer** significa que los documentos no tienen la respuesta.

`new conversation` vacía la pantalla y hace que la sesión olvide lo que leyó. Si pasan 30 minutos sin preguntas después de la última, el proceso de la sesión se detiene, y la siguiente pregunta lo vuelve a arrancar.

## Manage: subir y editar

En una colección de archivos subidos, puedes subir documentos, cambiarles el nombre, sustituirlos por un archivo nuevo y quitarlos. Pulsa el botón Upload o arrastra los archivos a la pantalla. Hasta 20 MB por documento y 2.000 documentos por colección.

| Qué acepta | Ejemplos |
|---|---|
| Markdown, texto | `.md` `.markdown` `.mdx` `.txt` |
| Texto de datos | `.json` `.xml` `.yml` `.yaml` `.conf` `.log` `.sql` |
| Documentos | PDF, Word (`.docx`), PowerPoint (`.pptx`), libros electrónicos (`.epub`), páginas web (`.html`, `.htm`), correo (`.eml`) |
| Tablas | `.csv` `.tsv` `.xlsx` `.xlsm` |
| Imágenes | `.png` `.jpg` `.jpeg` `.webp`. No se buscan; si un documento Markdown las referencia, se ven en ese lugar |
| zip | Entra con sus carpetas. Solo incorpora los tipos aceptados que contiene y omite el resto |

El texto en CP949 (EUC-KR) y UTF-16 se convierte al recibirlo. Las direcciones web dentro de un documento no se abren directamente al pulsarlas: se muestra la dirección completa y se ofrecen `open in browser` y `copy address`.

## Sharing: dejar que otro hub lea

Puedes dejar que otro hub del mismo Mac busque y lea una de tus colecciones. Por ejemplo, los documentos de metodología que guardas en tu hub personal también se pueden leer en el del trabajo. El uso compartido solo se activa desde el hub que tiene los documentos (el propietario). El lado que recibe no puede traerse la colección de otro.

- **Dónde se activa.** En Manage del hub propietario, elige una colección y verás la tarjeta Sharing. Elige otro hub de este Mac y pulsa `share`. La tarjeta muestra en una línea cada hub que la lee ahora, y `stop sharing` en esa línea la retira. La línea sobre los documentos de la colección también dice qué hubs la leen.
- **El lado que recibe.** En Documents del hub que recibe aparece como `<colección>@<propietario>` con `shared by <propietario>`. La persona y las sesiones de ese hub (el agente predeterminado, las sesiones de los nodos y la sesión solo de documentos) la buscan y la leen.
- **Solo lectura.** En el lado que recibe se bloquean las propuestas, las subidas y los cambios de ajustes. Los cambios se hacen en el hub propietario. El original es uno solo y lo tiene el propietario.
- **Lo que queda oculto.** Los documentos que el propietario guarda para sí con las rutas ocultas de la colección y con never en `_meta/share.yaml` no aparecen en el lado que recibe, porque lo que se lee allí va al modelo con la cuenta del hub que recibe.
- **Solo dentro de este Mac.** Solo la persona y las sesiones del hub que recibe ven la colección compartida. Los hubs conectados de otras máquinas no llegan a ella, ni siquiera a través del hub que recibe.
- **Retirarla.** Si se retira el uso compartido, o el propietario apaga o quita la colección, deja de verse al instante en el lado que recibe. El uso compartido queda en los ajustes del propietario y sigue tras reiniciar el hub.
- **Desde el terminal.** `hubctl kb share-read <colección> <hub>`, `hubctl kb unshare-read <colección> <hub>`.

Hay dos cosas que conviene saber. El primer hub de una máquina figura con el nombre de sus ajustes, así que si lo cambias se cortan los usos compartidos hechos con el nombre antiguo; retíralos en el propietario y vuelve a compartir. Y la línea sobre colecciones compartidas de las instrucciones de una sesión es la del momento en que empezó. Un cambio en el uso compartido se aplica enseguida a buscar y leer, pero el texto de las instrucciones solo cambia al reiniciar la sesión.

## Proposals: las propuestas de las sesiones

Las sesiones no pueden editar un documento directamente; dejan una propuesta. Al elegir una propuesta pendiente, las líneas que cambian se muestran con los colores de lo añadido y lo quitado, y la apruebas o rechazas con una nota. Si la apruebas, el hub la escribe (si la carpeta es un repositorio git, hace un commit) y el resultado queda en la propuesta. La misma propuesta aparece también en el Inbox. No se puede proponer sobre texto extraído de un original, como un PDF o un documento de Office.

## Qué se oculta

- Las rutas ocultas que escribas en los ajustes de una colección no se muestran a nadie de este hub: ni en pantalla ni a las sesiones.
- Un never escrito en `_meta/share.yaml` de la carpeta de documentos solo impide exportar a la KB central. En este hub sigue viéndose y encontrándose.
- En una colección compartida para lectura con otro hub, las dos cosas anteriores también quedan ocultas en el lado que recibe (ver Sharing).

En un hub que solo tiene Codex, Ask y la lectura de páginas de PDF quedan desactivados, y lo demás funciona.

## Cómo encuentran los agentes los documentos de Quilt

El hub lleva consigo los documentos de Quilt: este manual (seis idiomas), una guía para agentes (qué herramienta llamar en cada tarea y en qué orden, flujos, nodos, una referencia de todas las herramientas), el registro de cambios de cada versión y la especificación del hub. No hay nada que instalar, y los documentos son siempre de la versión del hub. Cuando el hub arranca por primera vez con una versión nueva, los indexa en quilt.db (alrededor de un segundo).

- **Los agentes** los buscan y leen con la herramienta `hub_docs`. Los agentes predeterminados, los agentes de los nodos y los de las terminales conectadas al hub reciben `hub_docs`, y sus instrucciones llevan una línea que dice que busquen con `hub_docs` cómo hace Quilt algo. Si pides, por ejemplo, «un flujo que espere mi aprobación», el agente lee primero el paso de aprobación de la persona en la guía de flujos y luego lo construye.
- **Tú** ves los mismos documentos en una terminal: `hubctl docs` los lista, `hubctl docs --search flow approval` busca, `hubctl docs flows#the-person-approval-step` lee esa sección.
- Si no se indica idioma, responde en el idioma del hub (`hub.roster`) y luego en inglés. Las palabras de dos caracteres o menos se buscan sin el índice, y lo avisa.
- Los agentes que trabajan desde el teléfono o desde la consola de un hub conectado reciben los mismos documentos. Un hub conectado necesita el permiso `Lista de sesiones` para leer los documentos de este hub.
- La búsqueda de documentos no usa ningún servicio ni modelo externo.
