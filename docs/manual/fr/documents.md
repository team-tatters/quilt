---
title: Documents et recherche dans la KB
description: Documents, où vous et les sessions partagez les documents d'un hub. Créer une collection, chercher, interroger les documents, téléverser, examiner les propositions des sessions.
---

# Documents et recherche dans la KB

**Documents** est l'endroit où vous et les sessions partagez les documents d'un hub. Un dossier Markdown que vous désignez ou des fichiers que vous téléversez (PDF, fichiers Office, tableaux, e-mails, etc.) deviennent des documents. Ce que vous trouvez et ce que trouvent les sessions avec `kb_search` sont les mêmes résultats ; les sessions ne peuvent pas modifier un document directement et laissent une proposition. Le panneau Documents de la barre d’icônes l'ouvre (`All documents`) ; ses lignes de collection l'ouvrent avec cette collection choisie. Il y a quatre onglets : Search, Ask, Manage et Proposals.

![Documents › Search : les lignes correspondantes sous les titres de leurs sections, et le document ouvert à côté.](/captures/guide/documents.webp)

## Créer une collection

Les documents sont rangés dans des collections. Il en existe deux types.

- **Point at a folder** — désigne un dossier Markdown que vous possédez. Les fichiers restent là où ils sont.
- **Upload here** — le hub conserve les fichiers que vous téléversez.

Sur un ordinateur, quatre étapes créent une collection : choisir le dossier et un nom (lettres minuscules non accentuées, chiffres, tirets), choisir qui la lit, créer l'index, puis l'essayer, ce qui se termine par un document ouvert. Un hub sans documents affiche ces étapes tout de suite ; sinon, appuyez sur `Ajouter une collection`. `Modifier`, au-dessus des documents de la collection choisie, reprend les mêmes étapes pour changer de dossier ou de lecteurs. Les documents de l'ancien dossier disparaissent des recherches, et les autres hubs ne lisent le nouveau que si vous les choisissez à nouveau. Sur un téléphone, `+ new collection`, dans l'onglet Manage, demande le nom et le type.

Les lignes du panneau de gauche indiquent le nombre de documents de chaque collection. Au-dessus des documents de la collection choisie, une ligne indique leur nombre, qui la lit, le type et la méthode de recherche. Quilt n'a pas d'indexeur à part. Par défaut, c'est plain scan, qui parcourt les documents à chaque recherche sans index ; si vous indiquez un moteur de recherche (la commande d'un serveur MCP qui trouve les documents) dans les réglages de la collection, c'est ce moteur qui cherche.

## Search : chercher

Ouvert sans mot-clé, il affiche d'abord les documents modifiés récemment ; saisissez des mots pour chercher. Les résultats montrent les lignes correspondantes et la section (diapositive, chapitre, titre) sous laquelle elles se trouvent. Appuyez sur un résultat pour ouvrir le document dans un tiroir à droite ; s'il a au moins trois sections, une table des matières apparaît. `Ouvrir en grand` lui donne tout l'écran, et un lien vers un autre document l'ouvre à la suite, avec un retour au précédent. `Poser une question à ce sujet`, sous le document, ouvre Ask pour interroger ce seul document.

## Ask : interroger les documents

Ce n'est pas l'agent par défaut qui répond, mais une **session dédiée aux documents**. Elle n'a que des outils pour chercher et lire les documents, et ne répond qu'à partir de ce qui y est écrit. Elle est désactivée au départ : activez-la avec `turn on` dans l'onglet Ask. Pour l'instant, seul Claude Code fonctionne, sur votre propre abonnement (aucune clé API n'est saisie).

- **Portée.** Si vous choisissez une collection à gauche, la réponse vient de cette collection seulement ; sinon, de toutes les collections.
- **Sources.** Les phrases de la réponse portent des numéros, et les sources sont listées sous la réponse. Appuyez sur l'une d'elles pour ouvrir la section correspondante du document.
- **read et not read.** read signifie que la session a réellement lu ce document. not read signifie qu'elle a cité comme source un document qu'elle n'a pas lu.
- **no sources** désigne une réponse sans aucune source lue : ne la prenez pas pour ce que disent les documents. **no answer** signifie que les documents ne contiennent pas la réponse.

`new conversation` vide l'écran et fait oublier à la session ce qu'elle a lu. Sans question pendant 30 minutes après la dernière, le processus de la session s'arrête, et la question suivante le relance.

## Manage : téléverser et modifier

Dans une collection téléversée, vous téléversez des documents, les renommez, les remplacez par un nouveau fichier et les retirez. Appuyez sur le bouton Upload ou faites glisser des fichiers sur l'écran. Jusqu'à 20 Mo par document et 2 000 documents par collection.

| Accepté | Exemples |
|---|---|
| Markdown, texte | `.md` `.markdown` `.mdx` `.txt` |
| Texte de données | `.json` `.xml` `.yml` `.yaml` `.conf` `.log` `.sql` |
| Documents | PDF, Word (`.docx`), PowerPoint (`.pptx`), livre numérique (`.epub`), page web (`.html`, `.htm`), e-mail (`.eml`) |
| Tableaux | `.csv` `.tsv` `.xlsx` `.xlsm` |
| Images | `.png` `.jpg` `.jpeg` `.webp`. Elles ne sont pas indexées pour la recherche, mais s'affichent à leur place quand un document Markdown les référence |
| zip | Entre avec ses dossiers. Seuls les types acceptés qu'il contient entrent ; le reste est ignoré |

Les textes en CP949 (EUC-KR) et en UTF-16 sont convertis à l'import. Les adresses web contenues dans un document ne s'ouvrent pas directement quand vous appuyez dessus : l'adresse complète s'affiche d'abord, avec `open in browser` et `copy address`.

## Sharing : laisser un autre hub lire

Vous pouvez laisser un autre hub du même Mac chercher et lire l'une de vos collections. Par exemple, les documents de méthode gardés dans votre hub personnel peuvent aussi être lus depuis celui du travail. Le partage se met en place uniquement depuis le hub qui détient les documents (le propriétaire). Le côté qui reçoit ne peut pas tirer à lui la collection d'un autre.

- **Où le mettre en place.** Dans Manage du hub propriétaire, choisissez une collection : la carte Sharing s'y trouve. Choisissez un autre hub de ce Mac et appuyez sur `share`. La carte affiche sur une ligne chaque hub qui la lit, et `stop sharing` sur une ligne retire le partage. La ligne au-dessus des documents de la collection dit aussi quels hubs la lisent.
- **Le côté qui reçoit.** Dans Documents du hub qui reçoit, elle apparaît sous le nom `<collection>@<propriétaire>` avec `shared by <propriétaire>`. La personne et les sessions de ce hub (l'agent par défaut, les sessions des nœuds, la session réservée aux documents) la cherchent et la lisent.
- **Lecture seule.** Côté réception, les propositions, les téléversements et les changements de réglages sont tous bloqués. Les modifications se font dans le hub propriétaire. L'original est unique et c'est le propriétaire qui l'a.
- **Ce qui reste masqué.** Les documents que le propriétaire garde chez lui avec les chemins à masquer de la collection ou marque never dans `_meta/share.yaml` n'apparaissent pas côté réception, car ce qui y est lu part vers le modèle avec le compte du hub qui reçoit.
- **Seulement sur ce Mac.** Seules la personne et les sessions du hub qui reçoit voient la collection partagée. Les hubs connectés d'autres machines ne l'atteignent pas, même en passant par le hub qui reçoit.
- **Retirer le partage.** Si le partage est retiré, ou si le propriétaire désactive ou retire la collection, elle disparaît aussitôt côté réception. Un partage reste dans les réglages du propriétaire et continue après un redémarrage du hub.
- **Depuis le terminal.** `hubctl kb share-read <collection> <hub>`, `hubctl kb unshare-read <collection> <hub>`.

Deux choses à savoir. Le premier hub d'une machine est enregistré sous le nom de ses réglages : le renommer coupe les partages faits sous l'ancien nom ; retirez-les chez le propriétaire et partagez à nouveau. Et la ligne sur les collections partagées dans les instructions d'une session est celle du moment où la session a démarré. Un changement de partage s'applique tout de suite à la recherche et à la lecture, mais le texte des instructions ne change qu'au redémarrage de la session.

## Proposals : les propositions des sessions

Les sessions ne peuvent pas modifier un document directement : elles laissent une proposition. Choisissez une proposition en attente : les lignes modifiées s'affichent avec les couleurs de l'ajout et de la suppression, et vous l'approuvez ou la refusez avec une note. Une fois approuvée, le hub l'écrit (et fait un commit si le dossier est un dépôt git), et le résultat reste sur la proposition. La même proposition apparaît aussi dans l'Inbox. On ne peut pas faire de proposition sur un texte extrait d'un original, comme un PDF ou un fichier Office.

## Ce qui est masqué

- Les chemins à masquer indiqués dans les réglages d'une collection n'apparaissent à personne sur ce hub, ni à l'écran ni pour les sessions.
- never, écrit dans `_meta/share.yaml` du dossier de documents, empêche seulement l'export vers la KB centrale. Sur ce hub, ces documents restent visibles et trouvables.
- Dans une collection partagée en lecture avec un autre hub, ces deux éléments sont aussi masqués côté réception (voir Sharing).

Sur un hub qui n'a que Codex, Ask et la lecture des pages d'un PDF restent désactivés ; le reste fonctionne.

## Comment les agents trouvent les documents de Quilt

Le hub embarque les documents de Quilt : ce manuel (six langues), un guide pour les agents (quel outil appeler pour chaque tâche et dans quel ordre, les flux, les nœuds, une référence de tous les outils), le journal des changements de chaque version et la spécification du hub. Rien à installer, et les documents sont toujours ceux de la version du hub. Quand le hub démarre pour la première fois dans une nouvelle version, il les indexe dans quilt.db (environ une seconde).

- **Les agents** les cherchent et les lisent avec l'outil `hub_docs`. Les agents par défaut, les agents des nœuds et ceux des terminaux rattachés au hub ont tous `hub_docs`, et leurs instructions portent une ligne qui leur dit de chercher avec `hub_docs` comment Quilt fait une chose. Demandez par exemple « un flux qui attend mon approbation » : l'agent lit d'abord l'étape d'approbation par la personne dans le guide des flux, puis le construit.
- **Vous** voyez la même chose dans un terminal : `hubctl docs` les liste, `hubctl docs --search flow approval` cherche, `hubctl docs flows#the-person-approval-step` lit cette section.
- Sans langue donnée, il répond dans la langue du hub (`hub.roster`), puis en anglais. Les mots de deux caractères ou moins sont cherchés sans l'index, et il le signale.
- Les agents qui travaillent depuis le téléphone ou la console d'un hub connecté reçoivent les mêmes documents. Un hub connecté a besoin de la permission `Liste des sessions` pour lire les documents de ce hub.
- La recherche de documents n'utilise aucun service ni modèle extérieur.
