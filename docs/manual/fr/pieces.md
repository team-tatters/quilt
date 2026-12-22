---
title: Nœuds
description: Les types de nœuds, les lieux où travaillent les agents, comment en ajouter, l'écran d’un nœud, comment confier du travail à un nœud shell, et les serveurs en lecture seule.
---

# Nœuds

Un nœud est un lieu où un agent travaille à l'écart du reste. Un dossier sur cette machine, un conteneur, une machine virtuelle, une autre machine joignable en SSH ou un dossier de documents peuvent être un nœud, tout comme un serveur Linux qui ne fait qu'envoyer (un nœud en lecture seule). Quand l'agent d’un nœud fait quelque chose au-delà de la lecture, les [règles d’approbation](gate-policy.md) l'autorise, le refuse ou le retient dans l'Inbox en attendant une personne.

## Types

| Type | Ce que c'est | Ce qu'il faut |
|---|---|---|
| Local folder | Un dossier sur cette machine. Il démarre tout de suite et partage cette machine | Rien (tmux pour les sessions shell) |
| Container | Une boîte Linux isolée qui contient un navigateur et un bureau | Docker Desktop sur Mac, Docker sur Linux |
| Virtual machine | Une machine Linux entière. L'isolation la plus forte, et le réveil le plus long | QEMU sur Mac, KVM et QEMU sur Linux |
| Remote machine | Un serveur ou un autre ordinateur où tourne `quilt-piece`. C'est lui qui se connecte d'abord à ce hub, et le hub n'y installe rien et ne s'y connecte pas | `quilt-piece` sur cette machine |
| Knowledge base | Un dossier de documents que toutes les sessions cherchent et lisent. Aucun agent n'y tourne, et ce qu'on voudrait y changer arrive dans l'Inbox comme proposition. Dans la barre latérale, il apparaît sous Documents ([Documents et recherche dans la KB](documents.md)) | Rien |
| Read-only | Un serveur Linux qui envoie seulement ce qui le compose (système, paquets, conteneurs). Le hub n'y ouvre ni terminal, ni commande, ni fichier | `curl` sur le serveur |
| Model server | LM Studio ou Ollama de cette machine, ou le serveur SGLang d'une équipe. Ni session ni dossier ; les nœuds d'agent, les agents par défaut et les flux utilisent ses modèles ([Modèles locaux](local-models.md)) | Le serveur |

Un type que cette machine ne peut pas exécuter est bloqué au moment du choix, avec la raison et le moyen de l'obtenir (`This device › Install and update` ou `hub image`). Ce qui fonctionne sur chaque système d'exploitation figure dans le tableau de [Installer, mettre à jour, revenir en arrière](install.md).

## Ajouter un nœud

1. Ouvrez l'assistant avec le `+` de la ligne Nodes de la barre latérale, `Add a node` dans la palette de commandes (⌘K), ou l'étape Add a node de `This device › Setup`.
2. Dans **Find**, choisissez le type.
3. Dans **Choose**, définissez le nom, le dossier (ou l'adresse) et les agents. Le dossier se choisit dans l'arborescence qu'ouvre `choose…`. Cette arborescence est celle de la machine où tourne le hub : vous pouvez donc choisir un dossier de cette machine même depuis un téléphone ou une autre machine. Le champ agents suit l'ordre Claude Code · Codex · Antigravity, et ceux qui sont absents de la machine sont désactivés avec `not found on <machine>`.
4. Dans **Changes**, vérifiez les réglages qui vont changer et appliquez-les.
5. Dans **Check**, voyez le résultat du réveil. Pour un nœud distant ou en lecture seule, la ligne à coller sur cette machine s'affiche. Si cela ne vous convient pas, `Undo`.

Laissez la mise en veille, le modèle et les ports à leurs valeurs par défaut, et modifiez-les plus tard dans la carte du nœud, dans `<hub> settings › Nodes`. Le `add node` de cette section ajoute aux réglages une carte de nœud, sans assistant, dont vous remplissez vous-même les champs. Dans le terminal, `hubctl piece add <nom> --folder <dossier>` crée un nœud dossier.

## Métiers de nœud : Node jobs

Un métier de nœud est un rôle que vous mettez dans un nœud. C'est un paquet qui contient des compétences, des connecteurs (serveurs MCP), un rôle avec ses instructions et des règles d’approbation ; la liste par défaut, ce sont les 22 modèles de métier publics de Claude (engineering, entre autres). Le paquet est téléchargé depuis les versions publiées de Quilt quand vous choisissez le métier.

- **En mettre un.** Quand vous ajoutez un Local folder, un Container ou une Virtual machine, **Choose** propose un choix `job`. Dès que vous choisissez un métier, ce qu'il apporte (combien de compétences et de serveurs MCP, ce qui exécute des commandes) s'affiche, et l'application enregistre le nœud puis y met le métier avant le réveil. Codex et Antigravity ne reçoivent que le rôle et les instructions. Ce qui exécute des commandes (hooks, exécutables, serveurs MCP lancés par une commande) n'entre que si vous cochez `Put what runs commands too`. Un nœud Local folder le reçoit dans le `.claude` de ce dossier ; vos propres `~/.claude` et `~/.codex` ne sont pas touchés.
- **Un nœud qui existe déjà.** La carte du nœud dans `<hub> settings › Nodes` a une ligne job : `Put a job…` et `Change…` mettent ou changent le métier, `Remove` le retire. Il atteint le nœud à son prochain réveil.
- **Entretenir la liste.** La section `Node jobs` de la même page est la liste où vous choisissez. Elle propose `Use another list…` (une adresse https ou un fichier), `Check for a new version`, `Add a job…`, `Edit…` et `Remove`, `Polish with the helper…` (ne change que les suggestions de nom et de description du modèle d'assistance que vous cochez) et `Make a job…` (fait un métier des plugins et compétences installés dans le Claude de ce Mac). Une autre liste ou une nouvelle version montre d'abord ce qui serait ajouté, retiré et modifié, et la liste ne change que lorsque vous appuyez sur `Use this list`. Retirer un métier de la liste laisse tels quels les nœuds qui l'ont déjà.

Dans le terminal, `hubctl templates` travaille sur la même liste (`use`, `update`, `add`, `edit`, `remove`, `polish`). `use`, `update` et `polish` affichent seulement ce qui changerait ; ajoutez `--yes` pour le changer.

## Le compte de chaque agent

Chaque agent d’un nœud peut rejoindre son compte à sa façon. Dans **Choose** et sur la carte du nœud dans `<hub> settings › Nodes`, `account of each agent` se trouve sous `where the model runs`, un bloc par agent :

| Choix | Sens |
|---|---|
| comme le nœud | Ce que le nœud utilise : le compte de l'agent, ou le serveur ou fournisseur du nœud (par défaut) |
| un fichier de jeton | Un fichier sur la machine du hub contenant le jeton d'abonnement de l'agent sur une ligne. Le hub le lit au début de la session ; seul le chemin est gardé |
| sur `<nom>` | Ce modèle serveur ou ce fournisseur de hub.json, pour cet agent seulement |

Ainsi, dans un même nœud, Claude tourne sur son abonnement et Codex sur LM Studio.

Le fichier de jeton n'est proposé qu'à un agent qui prend son jeton d'abonnement dans l'environnement : Claude Code aujourd'hui. Créez le jeton sur la machine du hub avec `claude setup-token` et gardez-le sur une ligne, par exemple dans `~/.quilt/keys/<nœud>.claude`. Codex et Gemini CLI n'ont pas ce moyen et se connectent dans le nœud (`codex login --device-auth` n'a rien à coller). Quilt n'ajoute aucun chemin facturé par clé d'API.

Si le fichier manque ou est vide, la session de cet agent ne démarre pas et dit pourquoi : `token file ~/.quilt/keys/flowvm.claude for claude in piece flowvm is missing`. Un pack ou une configuration exportée laisse les fichiers de jeton derrière. Dans un terminal : `hubctl piece set <nœud> accounts.claude.token_file=~/.quilt/keys/<nœud>.claude`.

## Mettre un jeton d'abonnement dans un nœud

<!-- Maintainers: the piece-settings steps below come with order 2026.12.18-02 task-03 (writing the token into the piece) and task-04 (console). Until both merge, this section describes the intended flow; today a node takes its token from the token file described above. Button and field names may change with task-04. -->

Certains nœuds ne peuvent pas ouvrir de navigateur pour la connexion propre d'un agent : les nœuds conteneur, microVM et distants, ainsi que les copies neuves qu'un flow fait d’un nœud modèle à chaque exécution. Pour Claude Code dans un tel nœud, vous créez vous-même un jeton d'abonnement et le saisissez à la création du nœud ou dans ses réglages. Le hub l'écrit une fois dans ce nœud et ne garde rien de son côté. Vous n'avez pas besoin d'ouvrir la console du nœud.

1. **Créez le jeton sur votre propre machine.** Dans un terminal d'une machine où vous pouvez vous connecter par un navigateur, lancez `claude setup-token` et connectez-vous avec votre propre compte sur l'écran de connexion d'Anthropic. Il affiche un jeton valable environ un an.
2. **Saisissez-le dans le nœud.** À la création du nœud, ou plus tard sur sa carte dans `<hub> settings › Nodes`, le champ `Subscription token` apparaît quand l'agent est Claude. Collez le jeton et enregistrez. Le hub l'écrit une fois dans le nœud (le conteneur, la microVM ou la machine distante), lisible là seulement, et ne le garde ni dans `hub.json`, ni dans son dossier d'état, ni dans les journaux ou les événements. Le Claude du nœud lit sa propre copie à chaque démarrage. Le jeton n'est plus jamais affiché.
3. **Quand il manque.** Si le nœud est reconstruit ou si le jeton expire, l'écran du nœud indique que le jeton manque. Créez-en un nouveau et saisissez-le dans le même champ.

La copie neuve d'un flow est un clone de son nœud modèle, le jeton la suit donc : il suffit de le mettre une fois dans le modèle. Un nœud réglé à l'ancienne, avec un fichier de jeton, continue de fonctionner ; pour passer à cette façon, saisissez une fois le jeton dans le champ du nœud. Le hub ne le déplace pas pour vous. Les nœuds Codex et Antigravity ne prennent pas de jeton d'abonnement de cette façon : connectez-vous une fois dans le nœud (`codex login --device-auth` ne demande rien à coller). Le jeton appartient à votre compte ; ne le donnez à personne d'autre.

## L'écran d’un nœud

Il s'ouvre quand vous appuyez sur la ligne d’un nœud dans la barre latérale. En tête figurent son état et `wake`, `sleep`, `stop` ; les onglets sont la session (Conversation ou Console), Terminal, Files et Desktop. Un nœud se réveille quand du travail arrive, et se met en veille après un moment sans utilisation.

Si l'onglet Terminal est coupé (le serveur a redémarré, la connexion a été perdue, ou le shell s'est terminé avec `exit`), `Disconnected` et `reconnect` restent dans la bande du haut. Appuyez dessus ou tapez Entrée dans le terminal pour vous reconnecter dans le même onglet.

## Confier du travail à un nœud shell

Même à un nœud qui n'a qu'un shell, sans agent, vous pouvez confier du travail en langage courant.

- **`@nœud ce que vous voulez`** — écrit ainsi dans l'écran d'une session, le hub transforme votre phrase en une ligne de commande et vous la montre ; elle ne s'exécute que lorsque vous appuyez sur exécuter. La sortie s'affiche dans cet écran, et l'agent de l'écran la lit et répond.
- **`#nœud commande`** — exécute exactement ce que vous avez écrit et ne renvoie que la sortie.

La liste **sent**, à droite de l'écran d'une session, accumule ce que cette session a envoyé à d'autres sessions, avec leur état (queued, waiting, answered).

## Les commandes que les agents envoient : console commands

Sur la carte d'un nœud dans `<hub> settings › Nodes`, **console commands** choisit qui décide des commandes que les agents envoient au nœud (`hub_exec`, une commande envoyée à sa session shell, l'étape de commande d'un flux). Une commande que vous tapez vous-même n'attend jamais, quel que soit le choix.

- **Toujours demander** (par défaut) — tout ce qui fait plus que lire attend l'accord d'une personne.
- **Selon les règles d'approbation** — elle s'exécute quand les [règles d'approbation](gate-policy.md) l'autorisent (allow) et attend quand elles demandent (ask).
- **Envoyer tout de suite — ne demander que pour les commandes sensibles** — elle s'exécute sans demander. Les commandes sensibles attendent toujours une personne : supprimer (`rm -rf` et semblables), git forcé (`push --force`, `reset --hard`), disques et systèmes de fichiers, permissions en masse, alimentation, arrêt de processus en masse, retrait de paquets, de conteneurs ou de ressources Kubernetes, et toute forme que le hub ne peut pas lire, comme `sh -c`, `eval`, `$(…)` ou `curl … | sh`. Une commande qui correspond à une règle ask attend aussi, et une qui correspond à une règle deny est toujours refusée. Une demande d'un autre hub connecté attend comme avec Toujours demander. Les commandes exécutées tout de suite sont aussi enregistrées.

Envoyer tout de suite est une protection contre les erreurs, pas une limite de sécurité : bloquez ce qui ne doit jamais s'exécuter avec une règle deny dans les règles d'approbation. Les nœuds en lecture seule n'ont pas ce réglage.

## Nœud en lecture seule : un serveur qui ne fait qu'envoyer

Un nœud en lecture seule est un serveur Linux qui ne fait qu'envoyer au hub son système d'exploitation, ses paquets, ses conteneurs et des journaux comme les connexions réseau, les ouvertures de session et les élévations de privilèges. Aucun terminal, aucune commande, aucune requête de fichier ne part vers ce serveur. Le hub les refuse avec une raison (`read-only node: it only sends`), et le `quilt-piece` du serveur les refuse aussi de lui-même. Utilisez-le quand vous voulez qu'un agent lise l'état d'un serveur de production sans pouvoir y toucher.

1. Le hub doit accepter les connexions des nœuds (`<hub> settings › Incoming: reach this one`).
2. Dans Add a node, choisissez **Read-only** et saisissez un nom.
3. À la dernière étape, la ligne à coller sur le serveur s'affiche. Collez-la dans le shell du serveur (Linux). Le code de connexion de cette ligne ne sert qu'une fois, dans les 10 minutes. Une ligne destinée à un serveur qui a déjà `quilt-piece` est fournie aussi.

![La dernière étape de l'ajout d’un nœud en lecture seule : la ligne à coller sur le serveur, puis la même pour un serveur qui a déjà quilt-piece. La clé épinglée et le code à usage unique sont masqués.](/captures/guide/pieces.webp)

L'écran du nœud a quatre vues : Snapshot, Network, Audit et Containers. Snapshot montre de quoi le serveur est fait (système, paquets, images et conteneurs), Network et Audit les lots de connexions et les connexions, élévations de privilèges et changements de paquets reçus, et Containers, du plus récent au plus ancien, quand un conteneur a démarré, s'est arrêté ou a changé d'image. **View in Security ›**, sur chaque vue, ouvre sur l'écran Security ce que le noyau de sécurité juge à corriger sur ce serveur. Pour changer de type, supprimez le nœud et ajoutez-le de nouveau avec un autre type, pour recevoir un nouveau code de connexion.

**Ajouter un shell SSH.** Si vous avez besoin du shell de ce serveur, saisissez l'adresse, l'utilisateur et la méthode de connexion (mot de passe ou fichier de clé) dans la section Remote shell (SSH) de la carte de ce nœud, dans `<hub> settings › Nodes`. Les onglets Console et Terminal apparaissent alors ; les règles d’approbation tranchent chaque commande, et tout ce qui n'est pas de la simple lecture attend l'autorisation d'une personne. À l'écran, un nœud dont le shell est ouvert s'appelle Remote shell. Retirez SSH et il redevient Read-only.

## Une machine neuve à chaque exécution : Template

Un nœud conteneur, microVM ou VM peut servir de modèle aux flux. Activez **Template** sur la carte du nœud dans `<hub> settings › Nodes` : chaque exécution d’un flux dont des étapes ont `A fresh copy for each run` activé reçoit sa propre copie de ce nœud. La copie est faite à partir du disque du modèle à cet instant ; les outils, connexions et métier que vous y avez mis la suivent, et les fichiers de deux exécutions ne se mélangent jamais.

- Une copie s’appelle `<modèle>~<id d’exécution>` et apparaît dans la barre latérale comme une ligne en retrait sous son modèle. Un clic ouvre l’écran de la copie, où Terminal permet de regarder dedans.
- Quand l’exécution réussit, sa copie est mise en veille et son disque supprimé aussitôt. Quand elle échoue, s’arrête ou dépasse son temps, la copie est gardée en veille 24 heures puis supprimée ; entre-temps elle affiche `kept` et `kept until <heure>`. Pour la supprimer plus tôt, appuyez sur **Discard** sur l’écran de la copie. Une copie qu’une exécution utilise encore ne peut pas être supprimée.
- **at most** est le nombre de copies de ce modèle utilisables à la fois (vide : 4). La limite du hub entier, tous modèles confondus, est le champ Fresh machines de `<hub> settings › Flows` (vide : 8). Au-delà de l’une ou l’autre, l’étape indique `waiting for a machine` et attend une place.
- Un modèle ne peut pas être ephemeral (ses copies le sont). Les nœuds locaux, distants et en lecture seule n’ont pas de machine à copier et ne peuvent pas être des modèles.

**cpuset.** Un nœud conteneur peut être limitée à certains CPU de Docker en écrivant leurs numéros dans `cpuset` (`0-1`, `2,3`). Ce sont les CPU virtuels de la VM Docker Desktop, pas les cœurs physiques du Mac ; cela sert à éviter que des conteneurs se disputent les mêmes CPU. macOS ne peut pas attacher une VM à des cœurs précis : pour un microVM ou une VM, on ne fixe que `cpus` (combien).

## Activer, désactiver et supprimer un nœud

Dans la carte du nœud, dans `<hub> settings › Nodes`, vous l'activez, le désactivez, modifiez ses réglages et le supprimez. Une fois supprimé, la connexion de ce nœud est coupée et son jeton révoqué : même si vous l'ajoutez de nouveau sous le même nom, l'ancien jeton ne fonctionne plus.


## Nœud d'hébergement statique : Artifact host

**Artifact host** est un nœud de service (sans session, jamais réveillé) permettant à tout agent ou compte de publier des paquets HTML, Markdown rendu, images et PDF en versions immuables (`v1`, `v2`, …) sur un port HTTP statique à origine séparée.

- **Isolation d'origine et authentification** : Les scripts CDN externes sont isolés sur un port distinct de la console et l'aperçu utilise strictement `<iframe sandbox="allow-scripts">` (jamais `allow-same-origin`). Protection optionnelle par `token` ou `password` : Credentials, dans l'onglet Network & sharing, garde le jeton, ou le mot de passe haché lentement, dans le coffre d'identifiants du hub (ci-dessous) ; un ancien fichier `0600` est encore lu et copié dans le coffre.
- **Où il s'ouvre** : `bind: tailnet` n'ouvre que sur l'adresse Tailscale de cette machine. Sans adresse Tailscale, il n'ouvre que sur cette machine (`127.0.0.1`), jamais sur tous les réseaux, et l'écran dit pourquoi en une ligne. Une fois Tailscale actif, il passe à l'adresse Tailscale quand les nœuds sont relues.
- **Versions immuables et suppression logique** : Publier le même `slug` incrémente `v1`, `v2`, … avec `created_by` ; `Archive` renvoie 404 en conservant les fichiers sur disque et `Restore` les rétablit.
- **Publication et export externe** : Disponible dans la console, `hubctl artifact` et MCP `hub_artifact_*`. L'export vers MinIO (path-style S3), S3, R2 ou GitHub Pages nécessite une approbation explicite (`hubctl artifact export --approve`).
- **Vignettes** : la liste montre des images fixes, jamais des pages vivantes. Une image reçoit une copie réduite faite par le hub ; un HTML, Markdown ou PDF peut apporter la sienne à la publication (`hubctl artifact publish … --thumbnail shot.png`, MCP `thumbnail_path`) ; sans l'une ni l'autre, la liste dessine une carte avec le format, le titre et le premier intertitre.

### Publier depuis une autre machine, et une seule liste

Les artefacts servent à réunir en un seul endroit ce que font vos sessions, quel que soit le nombre de comptes et de machines. Un hub d'une autre machine peut donc publier lui aussi dans ce nœud.

- **Autorisation.** Sur le hub qui a le nœud, activez l'élément Write `Écrire des pages partagées` (`write.artifacts`) de ce sens sur la [carte de connexion](handoffs.md). Il est désactivé par défaut. Une liaison en Full trust faite désormais l'inclut, mais une liaison faite avant que l'élément existe l'a désactivé : activez-le. Les sessions de ce hub publient alors ici en donnant à `hub_artifact_publish` le nom de ce hub (`hub`). La version garde le hub, l'agent et le compte, et apparaît aussitôt dans la liste. La rendre visible à l'extérieur reste l'affaire d'une personne sur cette machine.
- **Quand le côté qui reçoit est éteint.** Le hub qui envoie garde le lot 24 heures (`Artifact to send` dans l'Inbox) et l'envoie quand l'autre côté revient. Après 24 heures il le signale par `Artifact not sent`, et le lot est conservé, pas supprimé.
- **Un hub sans nœud d'artefacts.** Quand une session publie sans `hub`, l'artefact va à l'endroit où vous les réunissez. S'il n'y en a pas encore, l'Inbox demande une fois : `<hub> — from now on`, `This time only` (quand il n'y a qu'une destination possible) ou `Don't publish`. La session attend cinq minutes puis repart avec le lot gardé ; quand vous répondez, tout ce qui attendait part. Pour changer l'endroit plus tard, utilisez `hubctl artifact target set <hub>` ou `hubctl artifact target clear` ; il n'y a pas encore d'écran de réglages pour cela.
- **Une seule liste.** L'écran des artefacts montre ceux de ce hub puis, groupés par hub, ceux des hubs reliés qui accordent à celui-ci leur élément Read `Liste des sessions` (`read.sessions`). Un groupe injoignable garde la liste vue en dernier avec son heure ; retirer l'autorisation enlève le groupe. La version d'un autre hub s'affiche à sa propre adresse, et Share est désactivé pour elle, car la partager revient à la personne de ce côté. Un hub sans nœud d'artefacts a une ligne Artifacts dans la barre latérale quand un tel hub relié existe.

### Partager : qui l'ouvre

Choisissez une version et appuyez sur **Share** : un tiroir s'ouvre à côté (une feuille par le bas sur un téléphone), et sa première question est qui l'ouvre. Chaque voie se termine par un lien avec `Copy link` et `QR`, et `Revoke` là où il peut être retiré.

1. **My devices** — vos Mac, téléphone et autres ordinateurs du même tailnet. L'adresse de l'hôte telle quelle ; aucun lien à créer ni à retirer.
2. **People outside — while this Mac is on** — un lien public Quilt par le tunnel (voir « Liens publics par un tunnel » plus bas). Il expire après `1 hour`, `1 day` ou `7 days` (1 jour par défaut) et peut être retiré à tout moment. Si Funnel est fermé, un seul oui à l'avertissement d'exposition à Internet l'ouvre et crée le lien. L'adresse du lien n'est montrée qu'une fois, à sa création ; la liste des liens extérieurs de cet artefact ne garde que son état : `Active`, `Expired` ou `Revoked` (rien n'est supprimé).
3. **People outside — always** — une copie publique sur GitHub Pages ou dans un bucket public. Elle s'ouvre même quand le hub dort et n'expire pas ; l'avertissement public est montré une fois avant de la choisir. `Revoke` supprime réellement les fichiers de cette version sur la cible (les objets du bucket, un commit de suppression sur Pages) et garde l'enregistrement de Quilt comme `Revoked`. Qui l'a déjà ouverte ou enregistrée garde ce qu'il a.

Les liens de bucket qui expiraient (presigned) pour S3, R2 et MinIO n'existent plus, car un tel lien porte l'identifiant de la clé d'accès. Une cible de bucket sans adresse publique (`public_url`) est refusée avant tout envoi : donnez l'adresse publique du bucket, ou partagez par un lien public Quilt. Un ancien `link_ttl` dans les réglages est lu et non utilisé.

### Network & sharing : portée, tunnel, cibles extérieures, identifiants

Ils se changent dans l'onglet Network & sharing de l'écran des artefacts. Avant d'enregistrer, `Review changes` liste chaque ligne qui change, avec `Opens wider` sur celle qui ouvre davantage et `Anyone` sur une copie publique. Un nouveau tunnel ou un autre nom d'hôte ne s'enregistre qu'une fois l'avertissement d'exposition à Internet coché. Quand il manque à Share un tunnel ou une cible, il vous amène ici, et l'enregistrement vous ramène à la même version et à la même voie.

- **Reach** — `local` ou `tailnet`.
- **Public way** — aucun, Funnel ou Cloudflare (un nom d'hôte et le jeton du tunnel).
- **Cibles extérieures** — ajoutez, modifiez ou retirez S3, Cloudflare R2, MinIO et GitHub Pages.
- **Credentials** — le jeton ou le mot de passe de l'hôte, la clé d'accès ou le jeton GitHub de chaque cible, et un test (un petit fichier est envoyé sous `.quilt-test/` ; pour GitHub, une vérification des droits qui n'écrit rien). Ils vont dans le coffre d'identifiants du hub : le Trousseau de macOS, Secret Service sous Linux ou, là où il n'y en a pas (un Linux sans écran, Windows pour l'instant), un fichier scellé en AES-256-GCM sous une clé d'appareil que vous seul pouvez lire. Aucun identifiant n'est écrit en clair dans les réglages, l'état du hub, les événements, les journaux ou les réponses MCP, et aucun n'est réaffiché.

Pour GitHub, utilisez un jeton fine-grained limité à **un seul dépôt** avec **contents: write** et une courte durée (7 à 30 jours), et saisissez sa date d'expiration : le hub prévient trois jours avant et refuse un jeton expiré. L'API de GitHub utilise encore un échange de clés classique (non post-quantique) ; c'est pourquoi le jeton doit vivre peu.

Un fichier d'identifiants utilisé auparavant (`credentials_file`, `token_file`, `auth_secret_file`, `objstore.key`) est lu une fois et copié dans le coffre ; Credentials demande ensuite s'il faut supprimer le fichier.

### Liens publics par un tunnel (avancé)

Un lien public ouvre un artefact, ou une version, hors du tailnet. Il est signé par le hub (HMAC-SHA256), expire quand vous le décidez et se retire un par un ou tous ensemble (ce qui change aussi la clé de signature). Un lien retiré ou expiré répond 403 à la requête suivante.

Les liens sortent par le Public way de Network & sharing (`artifact_host.public`) :

- **Tailscale Funnel** (`"tunnel": "funnel"`) — la politique de votre tailnet doit autoriser Funnel sur cette machine. Le hub monte l'hôte sous `/<nœud>` de l'adresse Funnel de la machine.
- **Cloudflare Named Tunnel** (`"tunnel": "cloudflared"`, `"hostname": "share.example.com"`) — dans Cloudflare, créez un tunnel, mettez son jeton dans le champ `Tunnel token` de Public way et routez le nom public vers l'adresse locale de cette machine (`http://127.0.0.1:<port>`). Le hub lance `cloudflared` à côté de lui, avec le jeton dans l'environnement, jamais sur la ligne de commande.

Ouvrir un tunnel affiche toujours l'avertissement d'exposition à Internet et attend votre accord ; il ne se rouvre pas seul après un redémarrage du hub, et le fermer bloque aussitôt tous les liens. Derrière le tunnel, le hub ne sert que ce qu'un lien ouvre, avec une Content-Security-Policy stricte ; le jeton ou le mot de passe de l'hôte ne sont jamais acceptés de l'extérieur. D'autres voies — votre propre DNS et proxy inverse, frp ou zrok — fonctionnent de même en relayant vers cette adresse locale.

## Plusieurs comptes, et confier le travail à un autre agent

Les comptes d'abonnement passent avant les clés d'API payantes. Sur ce Mac, les sessions Claude et Codex tournent, pour chaque compte, dans le propre dossier de réglages de cet agent (`~/.quilt/accounts/<agent>/<nom>` — `CLAUDE_CONFIG_DIR` pour Claude, `CODEX_HOME` pour Codex), et le hub retire de l'environnement les variables de clés payantes (`ANTHROPIC_API_KEY` et autres) pour qu'elles tournent sur l'abonnement seul. Sur ce Mac, Quilt ne lit, ne garde ni ne transmet de jeton d'abonnement ; il ne passe que le dossier. Les pauses d'usage sont par compte : un compte qui atteint sa limite ne met en pause que les sessions de ce compte.

N'enregistrez que des comptes qui sont les vôtres — par exemple un abonnement personnel et une licence fournie par votre employeur — et choisissez celui sur lequel tourne chaque travail. Chaque compte reste soumis aux conditions et aux limites de son fournisseur ; Quilt ne les relève pas et ne les contourne pas. Quand un compte atteint sa limite, Quilt ne fait pas passer le travail de lui-même sur un autre compte du même agent : il demande s'il faut attendre ou confier le travail à un autre agent (Codex, un modèle local). Passer sur un autre compte du même agent est votre choix, fait à la main. Voir aussi [Conditions des éditeurs et avertissement](vendor-terms.md).

- **Groupes de comptes et réglages propres à un nœud** : `<hub> settings › Accounts` (sur la page Accounts and models) montre chaque groupe avec ses comptes et si chacun est connecté, et le modèle local auquel confier le travail (dimensionné selon la mémoire de cette machine) ; `hubctl accounts` fait de même dans un terminal. Ajouter un compte crée son dossier, et le `Sign in here` de la ligne lance la connexion propre de l'agent (`claude auth login`, `codex login`) dans ce dossier, dans un terminal Quilt. Quand une connexion expire, reconnectez-vous au même endroit. Un compte Claude écrit autrefois comme fichier de jeton garde son fichier et indique qu'il faut se connecter dans son dossier. Il montre ce qui ira dans `hub.json` avant d'enregistrer, et n'enregistre que si vous appuyez. Les réglages propres d’un nœud (`token_files`, `pool`, `account_fallback`) se lisent et se remettent sur le groupe à tout moment ; les fichiers de jeton servent aux nœuds conteneur, VM et distantes, qui ne peuvent pas se connecter dans un navigateur.
- **À une limite, et Account switches** : Quand une session ou un terminal atteint sa limite ou que sa connexion expire, il reste où il est, et une ligne dans l'Inbox propose d'attendre (ou de se reconnecter, si elle a expiré) ou de confier le travail à un autre agent. Chaque changement est inscrit dans `<hub> settings › Account switches` (sur la page Continuity) et dans `hubctl accounts history`.
- **Changer à la main dans un terminal Quilt** : Choisissez un autre de vos comptes sur l'étiquette de compte de l'en-tête du terminal et confirmez (voir la section changer de compte dans [Terminaux](terminals.md)). Un terminal qui tourne dans un shell relance l'agent dans le même terminal après `/exit`, avec ` hubctl account exec <compte> -- <agent>` précédé d'une espace, dans le dossier de ce compte (aucun jeton n'apparaît à l'écran, dans l'historique ni dans `ps`) ; un terminal qui a lancé l'agent directement continue dans un nouveau terminal. Un terminal ouvert hors de Quilt ne reçoit que l'avis et la commande à lancer. Dans un terminal, `hubctl accounts switch` montre d'abord ce qui changerait et ne change qu'après votre confirmation.
