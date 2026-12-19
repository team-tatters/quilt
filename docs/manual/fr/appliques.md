---
title: Hubs et agent par défaut
description: La barre latérale de la console et l'écran du hub, les deux emplacements des réglages, et comment choisir l'agent par défaut, le nommer et le relancer.
---

# Hubs et agent par défaut

Un hub, avec ses nœuds et son agent par défaut, forme l’unité que vous voyez dans la console. Chaque appareil en fait tourner un, et une même machine peut en accueillir plusieurs. La console s'ouvre sur l'écran du hub, et dans la barre latérale seul le hub que vous regardez se déplie en bloc. L'agent par défaut est la session propre du hub, et non celle d’un nœud : il reste toujours lancé et reçoit le travail.

## La barre latérale

De haut en bas, on trouve :

- **Inbox.** Ce qui vous attend. Le nombre à côté est le nombre d'éléments qui attendent votre décision ([Inbox](inbox.md)).
- **Terminals.** Les terminaux de la machine où se trouve cette console. Quand un agent lancé dans un terminal est rattaché au hub, une ligne **Terminal bridges** apparaît en dessous ([Terminaux](terminals.md)).
- **Hubs.** Les hubs que connaît cette console. Seul celui que vous regardez se déplie en bloc ; les autres tiennent sur une ligne, avec leur nom et leur état. Appuyez sur une ligne pour passer à ce hub. Le `+` à côté du titre (`Connect a hub`) ouvre la quatrième étape de `This device › Setup`, `Other devices & hubs`, sur cette branche. Faire entrer un autre appareil ou le hub d'une autre machine se fait toujours dans cette étape ([Téléphone et appareils](phone.md), [Passations et liaison de hubs](handoffs.md)). `New hub here`, qui ajoute un hub de plus sur cette machine, se trouve dans `This device › Hubs here`, dans la palette de commandes et sur une ligne à l'intérieur de cette étape.
- **Lignes d'apps.** Appuyer sur une ligne marquée `app`, comme Claude, Codex ou LM Studio, ouvre un petit menu. `Open <app>` fait passer cette app au premier plan, dans l'app de bureau, quand elle est installée sur cette machine. Pour LM Studio, `Models and Helper Model…` mène à `<hub> settings › Helper model` ; pour l'app d'un agent, `Connect Agents…` mène à Connect agents avec cet agent choisi. Quilt ne voit pas les conversations à l'intérieur de ces apps.
- Tout en bas, **Settings** (**This device** sur le téléphone et dans le navigateur), le point d'interrogation (**Guide**) et un chiffre d'utilisation (par exemple `5h 59%`). Settings ouvre la page Setup tant qu'il reste une des quatre étapes de Setup, et une fois tout terminé, la dernière page que vous avez regardée dans la fenêtre de réglages. Guide montre ce qui fonctionne et ce qui manque sur le hub que vous regardez. Le chiffre d'utilisation est la limite du compte d'agent que vous utilisez en ce moment ; appuyez dessus pour ouvrir `<hub> settings › Account limits`.

Dans le bloc d'un hub déplié se trouvent Activity, l'agent par défaut (une ligne comme `claude-1 · default agent`), **Nodes** (une ligne par nœud avec son état), **HighFive**, **Flows** (Beta), **Documents** et les collections de documents. Nodes se replie avec ▾, mais un nœud qui attend une personne ou qui n'a pas réussi à démarrer reste visible même repliée.

La fine bande en bas de l'écran indique comment cette console est rattachée au hub. À gauche, le nom du hub et vos droits ; à droite, le rechargement (↻), l'intervalle de rechargement automatique (auto refresh, 10 secondes par défaut) et **connection**. La palette de commandes (⌘K) retrouve par leur nom les écrans, les réglages et les sessions, où que vous soyez. Les touches numériques choisissent les onglets du haut : de ⌘1 à ⌘9 (de Ctrl+1 à Ctrl+9 sous Windows · Linux) mettent devant le premier au neuvième onglet après celui du hub, et ⌘0 (Ctrl+0) ouvre l'Overview du hub de cette machine, en passant au hub de cette machine si un autre était affiché. Elles marchent aussi avec le clavier dans un terminal, et le shell ne les reçoit pas ; la disposition du téléphone n'a pas ces touches.

## L'écran du hub

Il s'ouvre quand vous appuyez sur le nom d'un hub dans la barre latérale. Il a trois onglets ; l'app de bureau n'a pas d'onglet Settings, il n'y en a donc que deux, Overview et Activity (les réglages sont dans une fenêtre de réglages à part).

- **Overview.** Ce qui vous attend et les compteurs, les sessions (l'agent par défaut et les sessions des nœuds), une ligne par nœud, les tâches planifiées et ce qui s'est passé. En tête se trouvent `New terminal`, `Send file…` (quand un hub est relié, voir [Envoyer des fichiers](files.md)) et `Hand off work`. Quand il y a quelque chose à faire, une ligne qui y mène apparaît tout en haut. Par exemple : il n'y a pas encore de hub sur cette machine (This machine has no hub yet), un hub plus récent est disponible (`update the hub`), l'agent par défaut n'a pas pu démarrer, un fichier d'instructions a été trouvé. S'il n'y a rien à faire, il n'y a pas de ligne.
- **Activity.** L'historique de ce qui s'est passé dans ce hub. Vous pouvez y suivre jusqu'au bout qui a confié quoi à qui.
- **Settings.** Tous les réglages de ce hub (`<hub> settings`). Uniquement sur le téléphone et dans le navigateur.

![L'Overview d'un hub : ce qui vous attend, les agents par défaut claude-1 et codex-1, les nœuds et leurs états, le travail récent avec ce qui reste ouvert, et les tâches planifiées.](/captures/guide/applique.webp)

## Les réglages sont à deux endroits

Les réglages ont deux propriétaires, et donc deux emplacements. Le titre de l'écran indique le propriétaire.

**Dans l'app de bureau, c'est une seule fenêtre de réglages.** Dans les apps Mac, Windows et Linux, les deux emplacements sont réunis non pas dans la fenêtre de travail mais dans une seule **fenêtre de réglages** à part. `Settings…` dans le menu de l'app (⌘, ; sous Windows et Linux, Ctrl+,) et `Settings` en bas de la barre latérale ouvrent cette fenêtre sur Setup tant que Setup n'est pas terminé, et ensuite sur la dernière page que vous avez regardée. La palette de commandes et les liens de réglages placés un peu partout dans les écrans l'ouvrent sur leur section. Un lien dans une phrase à l'écran porte le vrai titre de cette section (par exemple `alpha settings › Default agent` ou `This device › Setup`). Ouvrir les réglages laisse intacts les onglets, la barre latérale et les terminaux de la fenêtre de travail, et si la fenêtre est déjà ouverte, elle passe au premier plan. La barre latérale de la fenêtre contient, de haut en bas, Search Settings, **Setup**, les cinq parties de **This device** (Appearance · Copy and links · Notifications · Hubs · Install and update), puis les parties du hub choisi avec le sélecteur de l'en-tête **Hub**. Quand vous enregistrez dans la fenêtre de réglages, la fenêtre de travail relit aussitôt la nouvelle valeur. Sur le téléphone et dans le navigateur, ce sont, comme ci-dessous, This device et l'onglet Settings de l'écran du hub.

**This device** — ce qui appartient à cette console et à cette machine. Dans l'app de bureau, ce sont les parties This device de la fenêtre de réglages ; sur le téléphone, l'engrenage de la barre du bas l'ouvre, et dans le navigateur, This device tout en bas de la barre latérale.

| Partie | Ce qu'elle fait |
|---|---|
| Setup | Les quatre étapes jusqu'à la première utilisation, et leur état ([Premiers pas](getting-started.md)), ainsi que Skills and plugins ([Skills et plugins](skills.md)) |
| Console | Appearance (thème, police des conversations, taille du texte de l'écran text size : de 90 à 150 %, tout l'écran grandit dans cette proportion et le terminal ne suit pas), Copy and paste (touches de copie et de collage, copie à la sélection, taille du texte du terminal propre à cet appareil text size — vide, elle vaut `the hub's`, c'est-à-dire la taille choisie dans Terminal look de ce hub), Terminal links (sa dernière ligne mène au Terminal look du hub, où se choisissent police, thème et curseur), Notifications. Ces réglages ne restent que dans cette console. Dans la fenêtre de réglages du bureau, ils se répartissent en trois parties : Appearance, Copy and links (Copy and paste et Terminal links) et Notifications |
| Hubs | Hubs here (les hubs que connaît cette console, en ajouter un sur cette machine avec `New hub here` et en retirer, ainsi que `Connect a hub` et `Add a device`, qui ouvrent la quatrième étape sur la branche correspondante), Connect to a hub (où coller un code de connexion reçu) |
| Install and update | Mettre en place, vérifier, mettre à jour, relancer ou arrêter le hub de cette machine ([Installer, mettre à jour, revenir en arrière](install.md)) |

**`<hub> settings`** — ce qui appartient à ce hub. Dans l'app de bureau, ce sont les parties Hub de la fenêtre de réglages ; sur le téléphone et dans le navigateur, l'onglet Settings de l'écran du hub. Il lit et écrit le fichier de réglages du hub (`hub.json`).

| Partie | Sections |
|---|---|
| General | This hub (son nom et sa version ; les coûts sont partout en dollars seulement), Terminal look (thème · police · taille · marges du terminal, conservés sur le hub et identiques sur tous les appareils ; une taille de texte pour un seul appareil, ainsi que la copie, le collage et les liens, sont propres à chaque appareil, et la dernière ligne de la section mène à `This device › Copy and paste`), Built-in HUD (la ligne d'état sous un agent dans un terminal : mode, disposition, éléments et aperçu), Storage (la place que prend ce hub sur sa machine, et `Clear cache…`) |
| Agents and roles | Roles and instructions, Default agent |
| Accounts and models | Account limits (les fenêtres de limite de chaque compte d'agent et leur heure de réinitialisation, pour tout le compte, y compris ce qui a été utilisé hors de Quilt), This hub's sessions (les jetons, tours et coûts consommés par les sessions Quilt sur ce hub — le coût est une estimation en dollars aux tarifs de l'API, pas le montant facturé), Accounts (groupes de comptes, ordre dans lequel les comptes prennent le relais, exceptions par nœud, modèles locaux de repli, et l'ajout d'un compte trouvé sur cette machine), Helper model (le modèle qui rédige les brouillons : flux, instructions de HighFive, Explain) |
| Continuity | Sessions (une conversation pleine se poursuit dans une nouvelle ; les tours sont mis en pause près d'une limite d'utilisation), Terminal continuity (la continuation et le rappel de courrier des agents de terminal — [Terminaux](terminals.md)), Account switches (chaque fois qu'un compte a pris le relais d'un autre) |
| While you're away | Jobs, HighFive ([HighFive et Jobs](highfive.md)), Flows (combien tournent à la fois) |
| Nodes | Nodes, Node kinds, Node jobs |
| Safety | Sends and approval rules, Node approval rules ([Règles d’approbation et approbations](gate-policy.md)) |
| Connections | Incoming: connected here, Received files ([Envoyer des fichiers](files.md)), Outgoing: other hubs, Incoming: reach this one, Hub key |
| Backup | Backup and moving (versions précédentes des réglages, déplacement vers un autre hub) |
| Advanced | Settings file (modifier tout le fichier avec `raw json`) |

**Storage et Clear cache….** Storage, la dernière section de General, montre en trois lignes la place que prend ce hub sur sa machine. `Database` est `quilt.db`, qui contient les enregistrements, le courrier des terminaux et l'état du hub ; `Archives` sont les enregistrements anciens déplacés quand les enregistrements ont dépassé 200 Mo (`quilt-archive-<date>.db`) ; `Cache` est ce qui peut être supprimé (`show` ouvre ses éléments et la raison pour laquelle certains restent cette fois). `Clear cache…` montre d'abord ce qui sera supprimé, ce qui ira à la corbeille et où, et ce qui reste cette fois et pourquoi ; seul `Clear cache` le fait. Il supprime les sauvegardes de mise à jour au-delà des trois plus récentes, les pièces jointes reçues dont le délai est passé, et les caches du HUD et des sondes de modèles. Les fichiers d'archive ne sont pas supprimés : ils vont à la corbeille du système, d'où vous pouvez les récupérer (là où le hub ne peut pas utiliser de corbeille, comme sous Windows, dans `trash/<date>/` du dossier du hub). Dans cette version, les anciens fichiers d'enregistrement (`transcript.jsonl`, `terminals.json`, `state.json`) restent, pour que vous puissiez encore revenir à la version précédente. `quilt.db`, les réglages, les clés et les jetons ne sont jamais touchés. À la fin, une ligne dit combien a été libéré et les tailles sont relues. Le bouton n'existe que dans une console ouverte sur la machine de ce hub (le jeton de l'opérateur) ; le téléphone et les consoles d'autres machines ne voient que les tailles. Depuis un terminal, c'est `hubctl storage` et `hubctl cache clear` (sans `--yes`, il ne fait que lister).

**À qui sont ces réglages.** L'en-tête des réglages d'un hub indique son propriétaire et l'endroit où il tourne : `<hub> settings · this machine`, ou `· on another machine` pour un hub que vous joignez d'ailleurs. Dans ce cas, ce que seule la personne de cette machine peut modifier est désactivé, avec la raison à côté. L'en-tête de This device indique son propriétaire par une étiquette, `this machine`.

L'enregistrement se fait section par section, avec le `save` placé juste sous ses champs. Il n'y a pas de bouton en haut de l'écran pour tout enregistrer d'un coup. À chaque enregistrement, la version précédente reste sur le hub et peut être restaurée dans Backup and moving. Si vous modifiez un champ que le hub ne lit qu'au démarrage, le bouton devient `save and restart the hub`. Search settings, en haut à gauche, et la palette de commandes retrouvent les sections par leur nom.

**Utilisation.** Le chiffre en bas de la barre latérale (par exemple `5h 59%`) est la même lecture que Account limits dans la partie Accounts and models. Si vous changez de compte (par exemple de votre compte personnel vers votre compte professionnel pour un projet du travail), seul le compte utilisé en ce moment reste en bas de la barre, et Account limits montre pour chaque compte les sessions qui l'utilisent et les lignes des changements récents. Un compte que vous n'utilisez plus reste plus bas, dans `Other accounts seen on this hub` (replié), avec les derniers chiffres lus, pour que vous voyiez quand sa limite se libère. Le bas de la barre ne change pas ; le remplissage de la conversation de chaque session s'affiche en anneau sur sa ligne ([Terminaux](terminals.md)).

**Ajouter un compte.** Accounts commence par `Found on this Mac` (`Found on this computer` sur les autres systèmes) : les agents connectés sur la machine du hub, une ligne chacun avec l'agent, le compte et l'endroit où sa connexion est gardée, et `Add` sur la ligne. Aucun jeton ni autre secret n'est lu ou affiché, et une console sur une autre machine voit l'agent et son état sans l'e-mail du compte. La connexion de Claude Code se renouvelle seule sur cette machine et ne peut pas être prêtée, donc `Add` montre deux étapes : 1. lancez `claude setup-token` dans un terminal de la machine du hub et connectez-vous dans le navigateur ; 2. collez le jeton qu'il affiche dans `Token`. Le hub l'écrit dans son dossier de clés, vous seul pouvez le lire, et il n'est plus affiché. Pour Codex, nommez le nouveau compte : le hub lui crée un dossier à lui, vous vous connectez une fois dans ce dossier avec la ligne affichée (`CODEX_HOME=… codex login`, avec un bouton pour copier), puis appuyez sur `Look again` ; votre propre connexion Codex reste telle quelle. Dès lors, une session Codex sur un nœud local s'ouvre avec le premier compte prêt du groupe. Quand ce compte atteint sa limite ou que sa connexion expire, l'Inbox (ou HighFive) demande s'il faut attendre (ou se reconnecter) ou confier le travail à un autre agent ; Quilt ne la fait pas passer de lui-même sur un autre compte Codex. Une session Claude Code sur un nœud local fonctionne de la même façon avec les comptes Claude du groupe ; un compte dont le jeton est refusé est marqué expiré. Passer un travail sur un autre compte du même agent, c'est à vous de le choisir ([Nœuds](pieces.md)). `claude.main` et vos propres terminaux restent toujours sur votre propre connexion. Antigravity est trouvé mais `used as it is` : sa connexion est une seule entrée du trousseau, qui ne peut pas être répartie en comptes. Quand rien n'est trouvé, une ligne dit pourquoi (pas connecté, ou seulement dans le trousseau). Le JSON et le fichier de jeton sont repliés sous `Other ways`.

Les réglages d'un hub relié ne s'ouvrent que si cette liaison est en Full trust. Sinon, quand vous choisissez ce hub, une ligne donnant la raison s'affiche à la place des parties, et les réglages de ce hub se modifient sur sa propre machine.

## L'agent par défaut

L'agent par défaut est l'un de `claude.main`, `codex.main` ou `antigravity.main`. Il ne démarre pas avec le hub : c'est le premier message adressé à cette session qui le lance. Ce que vous envoyez depuis la console, `hubctl send`, le relais d'une autre session, une tâche planifiée et HighFive le lancent tous : vous n'avez donc pas besoin d'appuyer sur un bouton de démarrage. Une session non démarrée apparaît comme un anneau vide, avec « not started yet — the first message starts it » au-dessus du champ de saisie. C'est un état normal, il n'y a rien à corriger.

Appuyez sur la ligne de l'agent par défaut pour ouvrir son écran. Ses onglets sont Conversation (la conversation), Terminal (le shell du hub et la reprise de la conversation), Handed out (le travail que cette session a transmis) et What it is told (les instructions que lit cette session).

What it is told est un aperçu en lecture seule. Il montre ce que lit chaque couche, mais rien ne s'y modifie : le lien de la ligne `Edited in one place, with Changes and Undo:` sous son en-tête (`<hub> settings › Roles and instructions`) mène au seul endroit où se modifient les instructions, qui montre d'abord ce qui changerait et l'annule avec Undo.

### Écrire directement à l'agent par défaut : Type to default agent

L'agent par défaut relaie les messages entre les sessions de ce hub et les autres hubs : lui donner du travail directement depuis son écran fonctionne mal. C'est pourquoi le champ de saisie de l'écran de l'agent par défaut est verrouillé au départ, et le travail se confie aux agents des terminaux.

- **Quand il est verrouillé.** À la place du champ de saisie se trouvent la ligne « Typing to the default agent is off — give work through a terminal » et un lien `Terminals`. L'historique de la conversation, les approbations et l'état restent visibles.
- **Le déverrouiller.** Activez l'interrupteur `Type to default agent`, tout à droite de la ligne d'en-tête. Activé, la saisie et `@` fonctionnent comme avant ; désactivé, le champ se verrouille de nouveau.
- **Sur cet appareil seulement.** L'état activé reste sur cet appareil jusqu'à ce que vous le désactiviez. Les autres appareils (téléphone, autre Mac) démarrent verrouillés.
- **Seule votre saisie directe est verrouillée.** Le `hub_send` d'une autre session, les tâches planifiées, les flux, les réponses aux questions et le `Send…` de l'Inbox parviennent à l'agent par défaut même verrouillé. Les sessions des nœuds et les terminaux n'ont pas cet interrupteur et ne sont jamais verrouillés.

### Choisir l'agent par défaut et le relancer

Dans `<hub> settings › Default agent`, choisissez Claude Code, Codex ou Antigravity. Chaque ligne indique s'il a été trouvé sur cette machine (sinon, il est désactivé avec `not found on <machine>`), son état de connexion et ce qui tourne en ce moment (`current`, `running now as <session>`). Seuls les champs de l'agent choisi apparaissent en dessous : pour Claude Code, le modèle et l'effort, working folder, permission mode, launch arguments ; pour Codex, le modèle et l'effort, MCP tool approval ; pour Antigravity, le modèle et hub tools.

Le hub ne lit qu'au démarrage quel agent par défaut activer. Si vous en choisissez un autre, une bande `Applies after restart.` apparaît et le bouton devient `save and restart the hub`. D'ici là, l'agent par défaut actuel continue de travailler. `undo` revient à celui qui est utilisé maintenant. Le hub d'une autre machine se relance sur cette machine.

### Le nom

À l'écran, l'agent par défaut apparaît sous un nom plutôt que sous son id de session. Si vous n'en choisissez pas, c'est le type suivi d'un numéro, comme `claude-1` ou `codex-1` ; le Claude du deuxième hub devient `claude-2`.

- **Le modifier.** Appuyez sur le nom en tête de l'écran de l'agent par défaut : il devient un champ de saisie. Entrée enregistre, Échap annule. Si vous le videz et enregistrez, le nom automatique revient.
- **Noms refusés.** Plus de 64 caractères, un saut de ligne ou un `/`, ou un nom déjà utilisé par un autre agent par défaut de cette machine. Les caractères non latins (comme le coréen) et les espaces sont acceptés.
- **L'appeler.** Le nom sert aussi d'adresse. Dans le champ de saisie de l'écran d'une session, `@claude-1` interroge cet agent par défaut ; l'agent par défaut d'un autre hub s'écrit `<hub>/<nom>`.

### Quand l'agent par défaut n'a pas pu démarrer

Si le programme de l'agent par défaut est absent de la machine ou ne démarre pas, une carte apparaît dans l'Overview. Copiez la commande d'installation avec `copy the install command`, installez-le, puis relancez-le avec `restart`. Pour qu'un autre agent présent sur cette machine devienne l'agent par défaut, allez dans `Default agent`.

### Quand Codex ou Antigravity est l'agent par défaut

Sur un hub dont l'agent par défaut est Codex, les passations, les questions, les nœuds, les tâches planifiées, l'Inbox et HighFive fonctionnent de la même façon. Ce qui n'existe qu'avec Claude : Ask dans Documents, la lecture des pages d'un PDF, l'onglet Terminal de l'écran de l'agent par défaut et la lecture de l'utilisation du compte. Antigravity ne lit les serveurs MCP que dans la configuration propre à `agy` : pour lui donner les outils du hub, ajoutez le serveur quilt à la configuration de `agy`.

## Ajouter et retirer des hubs

Dans `This device › Hubs here`, vous ajoutez (`New hub here`, qui s'ouvre aussi depuis la palette de commandes et une ligne à l'intérieur de la quatrième étape) et retirez des hubs sur cette machine. Ce n'est pas une étape indispensable pour utiliser Quilt, c'est pourquoi elle est en dehors de Setup. Les hubs d'une même machine sont des hubs distincts : leurs réglages, leurs nœuds et leur Inbox sont séparés.

- `remove` : arrête le service et le retire de la liste. Le dossier reste.
- `delete` : supprime aussi le dossier. Les réglages, les règles d’approbation, les sessions, l'Inbox, les appareils associés et l'historique des conversations disparaissent, sans retour possible. L'écran vous conseille d'abord d'exporter les réglages avec `export its settings`.
