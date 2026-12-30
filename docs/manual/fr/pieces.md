---
title: Nœuds
description: Un nœud est un ordinateur. Emplacement, connexion et autorisation, cet ordinateur et les emplacements d’exécution qu’il contient, les trois questions de Add a node, l'écran d’un nœud, comment confier du travail à un nœud shell, et les ordinateurs en lecture seule.
---

# Nœuds

Un nœud est un **ordinateur** sur lequel le hub exécute des commandes ou qu'il surveille. La liste des nœuds ne contient que des ordinateurs. Les documents et les artefacts sont devenus des fonctions de base du hub, réglées dans les écrans Documents et Artifacts de la barre d'icônes (sur le téléphone, `Réglages › Fonctions de base`) ; les serveurs de modèles sont devenus des adresses de modèles, dans `Réglages › Agents et modèles › Serveurs de modèles`. Les écrans de tous les jours sont Documents et Artifacts de la barre d'icônes. Rien de ce que vous pouviez faire n'a disparu. Quand l'agent d’un nœud fait quelque chose au-delà de la lecture, les [règles d’approbation](gate-policy.md) l'autorisent, le refusent ou le laissent en attente d'une personne dans l'Inbox.

## Les trois mots d'un ordinateur

Chaque ordinateur montre son emplacement, sa connexion et son autorisation, en tête de son écran et dans sa ligne de la liste des nœuds.

- **L'emplacement** dit où est l'ordinateur : `Cet ordinateur` (celui où tourne le hub), `Autre ordinateur` (un serveur à la maison ou au travail, un autre Mac ou PC) ou `Cloud`.
- **La connexion** dit comment le hub l'atteint : `Direct` (l'ordinateur où tourne le hub), SSH (le hub s'y connecte) ou `Se connecte depuis son côté` (c'est lui qui se connecte au hub, donc aucun port ne s'ouvre chez lui).
- **L'autorisation** dit jusqu'où un agent peut aller : `Lecture seule` (seuls son état et ses listes arrivent ; aucune commande ni aucun terminal ne s'ouvre), `Exécuter après approbation` (les commandes qui lisent s'exécutent aussitôt ; celles qui modifient quelque chose attendent votre feu vert) ou `Exécuter aussitôt` (les commandes s'exécutent sans demander ; seules celles d'une liste définie attendent, comme la suppression forcée, les disques et l'alimentation).

Ce qui s'allume et s'éteint affiche `activé` et `désactivé` ; un ordinateur qui se connecte affiche `connecté` ou `non connecté`, avec la dernière fois où il a été vu. On ne dit jamais d'un ordinateur qui se connecte qu'il est « arrêté ». La connexion à un serveur cloud (AWS SSM, Google Cloud, Azure) n'est pas encore faite ; dans Add a node, ces choix sont désactivés.

Les fichiers qui enregistrent les nœuds gardent leurs types et leurs champs. Le hub calcule l'emplacement, la connexion et l'autorisation à partir de la définition existante et les transmet à l'écran, si bien que les nœuds créés avant se lisent comme avant. Avec un ancien hub qui n'envoie pas ces trois informations, l'écran garde son ancien aspect.

## Cet ordinateur

`Cet ordinateur` est unique pour chaque hub, toujours en haut de la liste des nœuds, et ne peut pas être supprimé. L'ordinateur d'un autre hub ne s'appelle pas « cet ordinateur » : on l'appelle par le nom ou l'alias de ce hub. L'écran de cet ordinateur montre son emplacement, sa connexion et son autorisation, ainsi que les emplacements d’exécution et les conteneurs qu'il contient.

## Les emplacements d’exécution dans un ordinateur

Dans un ordinateur se trouvent les lieux où les agents travaillent à l'écart du reste. Dans la liste des nœuds ils se placent sous l'ordinateur, et l'écran de l'ordinateur liste dans `Places to run` ceux que Quilt a créés.

| Emplacement | Ce que c'est | Ce qu'il faut |
|---|---|---|
| Dossier | Un dossier de cet ordinateur. Démarre aussitôt et partage cet ordinateur | Rien (les sessions shell utilisent tmux) |
| Conteneur | Un environnement Linux isolé avec navigateur et bureau | Docker Desktop sur Mac, Docker sur Linux |
| Machine virtuelle | Un ordinateur Linux entier. L'isolation la plus forte, et la plus lente à réveiller | QEMU sur Mac, KVM et QEMU sur Linux |

Un emplacement que cet ordinateur ne peut pas exécuter est affiché désactivé au moment du choix, avec la raison et la façon de s'y préparer (`Réglages › Installation et mises à jour` ou `hub image`). Ce qui fonctionne sur chaque système d'exploitation est dans le tableau de [Installer, mettre à jour, revenir en arrière](install.md).

**Les conteneurs déjà présents.** Les conteneurs que Quilt n'a pas créés sont aussi listés, sous `Containers on it` sur l'écran de l'ordinateur, avec nom, image, activé ou désactivé, et le nombre de GPU s'ils en utilisent. Ceux que Quilt a créés portent `créé par Quilt`. Ils sont lus avec des commandes de lecture seulement, à l'ouverture de l'écran et quand vous appuyez sur `Relire`, jamais en boucle. Pour un ordinateur qui se connecte depuis son côté, vous voyez la dernière liste qu'il a envoyée, et quand. Quand une lecture échoue, la raison est une phrase à part : Docker n'est pas installé là-bas, le compte que Quilt utilise ne peut peut-être pas le lire (groupe docker), Docker ne répond pas, le hub n'atteint pas cet ordinateur, ou les règles d'approbation de cet ordinateur refusent la lecture.

Chaque conteneur a `Voir le journal`, qui lit et affiche son journal. C'est de la lecture seulement. Quilt ne crée, n'arrête ni ne supprime aucun conteneur. Exécuter une commande dans un conteneur suit l'autorisation et les règles d'approbation de cet ordinateur, et ne s'ouvre pas sur un ordinateur en lecture seule. Quand un conteneur ressemble à un serveur de modèles, `Ajouter aux modèles` ouvre le formulaire d'ajout de `Réglages › Agents et modèles › Serveurs de modèles` avec son adresse ; une personne confirme avant l'ajout ([Modèles locaux](local-models.md)).

Pas encore fait : choisir un conteneur déjà présent comme lieu de travail d'un agent ou d'un flux, et se connecter à des ordinateurs du cloud (AWS SSM, Google Cloud, Azure).

## Ajouter un nœud

1. Ouvrez-le depuis `Add a node` du panneau Nodes de la barre d'icônes, `Add a node` dans la palette de commandes (⌘K), ou l'étape d'ajout d'un nœud de `Réglages › Démarrer`. Sur un téléphone, seul un autre ordinateur s'ajoute ; ajoutez celui-ci depuis l'ordinateur.
2. Il y a trois questions, et à droite vous voyez toujours ce qui est ajouté et **ce qui reste sur cet ordinateur**.
   - **Où** — `Cet ordinateur` (un dossier, un conteneur ou une machine virtuelle de l'ordinateur où tourne le hub), `Un autre ordinateur` ou `Cloud`.
   - **Comment** — sur cet ordinateur : un dossier (le plus rapide ; il partage cet ordinateur), un conteneur (à part de cet ordinateur ; demande Docker), une machine virtuelle (l'isolation la plus forte ; elle met du temps à démarrer). Sur un autre ordinateur : `Connexion SSH` (le hub se connecte à cet ordinateur) ou `Il se connecte de son côté` (adapté à un serveur derrière un pare-feu ; une commande s'exécute sur cet ordinateur). Pour le cloud, AWS SSM, Google Cloud et Azure sont listés mais désactivés.
   - **Jusqu'où** — `Lecture seule`, `Exécuter après approbation` ou `Exécuter aussitôt`. La lecture seule vaut pour un ordinateur qui se connecte depuis son côté. Un emplacement que le hub crée sur cet ordinateur exécute ce que vous autorisez : vous choisissez donc l'une des deux autres. `Exécuter aussitôt` revient à régler les `console commands` du nœud sur envoi direct (plus bas).
3. Ne remplissez que les champs que la façon choisie exige : un nom, un dossier ou une adresse, la manière de se connecter. Le champ du dossier se choisit dans la liste qu'ouvre « Choisir… ». Cette liste est celle de l'ordinateur du hub : depuis un téléphone ou un autre ordinateur, vous choisissez donc quand même un dossier de cet ordinateur. Les agents et les modèles se choisissent sur le nœud une fois créé.
4. Un choix impossible est désactivé, avec la raison en une ligne. Ce qu'il faut (Docker, par exemple) est affiché une seule fois en dessous.
5. Dans **Ce qui change**, vous voyez les réglages qui vont changer, puis vous appliquez. Avec `Il se connecte de son côté` et `Lecture seule`, la dernière étape donne une ligne à coller sur cet ordinateur. Si cela ne vous convient pas, « Annuler ».

Ce qui reste sur cet ordinateur dépend du choix. Un dossier ne laisse rien de nouveau. Un conteneur ou une machine virtuelle laisse sur cet ordinateur un conteneur créé à partir de l'image de Quilt, ou le disque d'une machine virtuelle. SSH avec un mot de passe laisse là-bas une ligne, la clé du hub, dans `~/.ssh/authorized_keys` (la prochaine connexion se fait sans mot de passe) ; avec un fichier de clé, rien ne reste. `Il se connecte de son côté` et `Lecture seule` y font tourner le programme de connexion `quilt-piece` ; en lecture seule il tourne en mode envoi seul et n'envoie que ce dont l'ordinateur est fait.

Un serveur de modèles et un hôte d'artefacts ne sont pas des ordinateurs : ils ne font donc pas partie des choix de Add a node, et un lien hors de la liste indique où ils se trouvent maintenant.

La mise en veille, le modèle et les ports restent à leurs valeurs par défaut ; changez-les ensuite dans l'onglet Settings de l'écran du nœud (pour un ordinateur, aussi dans son onglet `Emplacement · connexion · autorisation` et le menu `…`). Là où ce chapitre parle de l'onglet Settings du nœud, sur le téléphone c'est la carte du nœud dans `Réglages › Nœuds`. Dans un terminal, `hubctl piece add <nom> --folder <dossier>` crée un nœud de dossier.

## Où les choses sont passées

- **Documents (KB)** — l'écran Documents de la barre d'icônes (sur le téléphone, `Réglages › Fonctions de base › Documents`) (le dossier de documents, son historique, les règles de travail strata-kit ; les règles de travail sont facultatives). Inutile de créer un dossier de documents d'avance : la première fois qu'on crée un tableau, la question est posée une fois, sur place ([Documents et recherche dans la KB](documents.md)).
- **Artefacts** — l'écran Artifacts de la barre d'icônes (sur le téléphone, `Réglages › Fonctions de base › Artefacts`) (où les garder et où on peut les voir). La première fois que vous publiez une maquette ou un artefact, on vous demande une fois, sur place, où les garder. Voir « Garder les artefacts : Artifact host » plus bas.
- **Serveurs de modèles** — `Réglages › Agents et modèles › Serveurs de modèles` ([Modèles locaux](local-models.md)).
- **Ordinateurs distants** — ce sont des `Autre ordinateur`. **Lecture seule** n'est pas un type mais une autorisation : un autre ordinateur dont l'autorisation est `Lecture seule` (plus bas).

## Métiers de nœud : Node jobs

Un métier de nœud est un rôle que vous mettez dans un nœud. C'est un paquet qui contient des compétences, des connecteurs (serveurs MCP), un rôle avec ses instructions et des règles d’approbation ; la liste par défaut, ce sont les 22 modèles de métier publics de Claude (engineering, entre autres). Le paquet est téléchargé depuis les versions publiées de Quilt quand vous choisissez le métier.

- **En mettre un.** Quand vous ajoutez un Local folder, un Container ou une Virtual machine, **Choose** propose un choix `job`. Dès que vous choisissez un métier, ce qu'il apporte (combien de compétences et de serveurs MCP, ce qui exécute des commandes) s'affiche, et l'application enregistre le nœud puis y met le métier avant le réveil. Codex et Antigravity ne reçoivent que le rôle et les instructions. Ce qui exécute des commandes (hooks, exécutables, serveurs MCP lancés par une commande) n'entre que si vous cochez `Put what runs commands too`. Un nœud Local folder le reçoit dans le `.claude` de ce dossier ; vos propres `~/.claude` et `~/.codex` ne sont pas touchés.
- **Un nœud qui existe déjà.** L'onglet Settings de l'écran du nœud a une ligne job : `Put a job…` et `Change…` mettent ou changent le métier, `Remove` le retire. Il atteint le nœud à son prochain réveil.
- **Entretenir la liste.** La section `Node jobs` de `<hub> settings › Ensembles et types de nœuds` (sur le téléphone, `Réglages › Nœuds`) est la liste où vous choisissez. Elle propose `Use another list…` (une adresse https ou un fichier), `Check for a new version`, `Add a job…`, `Edit…` et `Remove`, `Polish with the helper…` (ne change que les suggestions de nom et de description du modèle d'assistance que vous cochez) et `Make a job…` (fait un métier des plugins et compétences installés dans le Claude de ce Mac). Une autre liste ou une nouvelle version montre d'abord ce qui serait ajouté, retiré et modifié, et la liste ne change que lorsque vous appuyez sur `Use this list`. Retirer un métier de la liste laisse tels quels les nœuds qui l'ont déjà.

Dans le terminal, `hubctl templates` travaille sur la même liste (`use`, `update`, `add`, `edit`, `remove`, `polish`). `use`, `update` et `polish` affichent seulement ce qui changerait ; ajoutez `--yes` pour le changer.

## Le compte de chaque agent

Chaque agent d’un nœud peut rejoindre son compte à sa façon. Dans **Choose** et dans l'onglet Settings de l'écran du nœud, `account of each agent` se trouve sous `where the model runs`, un bloc par agent :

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
2. **Saisissez-le dans le nœud.** À la création du nœud, ou plus tard dans l'onglet Settings de son écran, le champ `Subscription token` apparaît quand l'agent est Claude. Collez le jeton et enregistrez. Le hub l'écrit une fois dans le nœud (le conteneur, la microVM ou la machine distante), lisible là seulement, et ne le garde ni dans `hub.json`, ni dans son dossier d'état, ni dans les journaux ou les événements. Le Claude du nœud lit sa propre copie à chaque démarrage. Le jeton n'est plus jamais affiché.
3. **Quand il manque.** Si le nœud est reconstruit ou si le jeton expire, l'écran du nœud indique que le jeton manque. Créez-en un nouveau et saisissez-le dans le même champ.

La copie neuve d'un flow est un clone de son nœud modèle, le jeton la suit donc : il suffit de le mettre une fois dans le modèle. Un nœud réglé à l'ancienne, avec un fichier de jeton, continue de fonctionner ; pour passer à cette façon, saisissez une fois le jeton dans le champ du nœud. Le hub ne le déplace pas pour vous. Les nœuds Codex et Antigravity ne prennent pas de jeton d'abonnement de cette façon : connectez-vous une fois dans le nœud (`codex login --device-auth` ne demande rien à coller). Le jeton appartient à votre compte ; ne le donnez à personne d'autre.

## L'écran d’un nœud

Appuyez sur la ligne d'un ordinateur dans le panneau Nodes de la barre d'icônes pour l'ouvrir. Dans la liste des nœuds, cet ordinateur est toujours en haut, les dossiers, conteneurs et machines virtuelles qu'il contient viennent dessous, puis les autres ordinateurs avec `connecté` ou `non connecté, vu pour la dernière fois …`. Le hub retient l'ordre comme une seule liste, donc il est identique dans toutes les consoles. L'écran Nodes réunit les ordinateurs de tous les hubs dans un tableau, pour comparer leur état, leur emplacement, leur connexion et ce que les agents peuvent y faire. Quand un ordinateur est injoignable, le bouton `Dépannage` de sa ligne ouvre cet onglet, et un hub dont les nœuds n'ont pas pu être lus est nommé sous le tableau. Sur l'écran d'un ordinateur, `‹ Nœuds` au-dessus du nom ramène au tableau, avec la ligne et le défilement tels que vous les aviez laissés. Sur un téléphone, la liste reste comme avant. L'écran d'un ordinateur a cinq onglets. **Aperçu** montre ce qu'il contient, ce qu'on peut voir sur lui (sa Console, ses Files), son emplacement, sa connexion et son autorisation, et son état actuel ; **Terminal** y ouvre un shell ; **Emplacement · connexion · autorisation** permet de modifier sa connexion et son autorisation, chacune avec son bouton `Modifier`, et contient le nom du nœud, sa désactivation et son retrait, et ses autres réglages ; **Installer et vérifier** refait la ligne d'installation et teste la connexion ; **Dépannage** dit pourquoi le hub ne reçoit pas de réponse et quoi essayer, dans l'ordre. L'en-tête montre son état et `sleep`, `stop` ou `wake`. Le bouton `…` de l'en-tête ouvre le même renommage, la désactivation et le retrait. La connexion d'un nœud atteint par SSH se modifie dans le même onglet, et les valeurs saisies sont essayées avant d'être enregistrées. Un dossier, un conteneur ou une machine virtuelle a pour onglets sa session (Conversation ou Console), Terminal, Files, Desktop et Settings. Sur un téléphone, chaque nœud garde ses onglets comme avant. Un nœud se réveille quand du travail arrive et s'endort après un moment sans usage.

Si l'onglet Terminal est coupé (le serveur a redémarré, la connexion a été perdue, ou le shell s'est terminé avec `exit`), `Disconnected` et `reconnect` restent dans la bande du haut. Appuyez dessus ou tapez Entrée dans le terminal pour vous reconnecter dans le même onglet.

## Confier du travail à un nœud shell

Même à un nœud qui n'a qu'un shell, sans agent, vous pouvez confier du travail en langage courant.

- **`@nœud ce que vous voulez`** — écrit ainsi dans l'écran d'une session, le hub transforme votre phrase en une ligne de commande et vous la montre ; elle ne s'exécute que lorsque vous appuyez sur exécuter. La sortie s'affiche dans cet écran, et l'agent de l'écran la lit et répond.
- **`#nœud commande`** — exécute exactement ce que vous avez écrit et ne renvoie que la sortie.

La liste **sent**, à droite de l'écran d'une session, accumule ce que cette session a envoyé à d'autres sessions, avec leur état (queued, waiting, answered).

## Les commandes que les agents envoient : console commands

**console commands** choisit qui décide des commandes que les agents envoient à un nœud (`hub_exec`, une commande envoyée à sa session shell, l'étape de commande d'un flux). Pour un autre ordinateur, on le choisit dans l'onglet `Emplacement · connexion · autorisation` de son écran, avec `Modifier` à côté de l'autorisation : `Exécuter après approbation` (Toujours demander ci-dessous), `Selon les règles d'approbation` ou `Exécuter aussitôt` (Envoyer tout de suite ci-dessous). Ouvrir davantage demande d'abord une confirmation. Pour les dossiers, conteneurs et machines virtuelles, c'est dans l'onglet Settings du nœud. Une commande que vous tapez vous-même n'attend jamais, quel que soit le choix.

- **Toujours demander** (par défaut) — tout ce qui fait plus que lire attend l'accord d'une personne.
- **Selon les règles d'approbation** — elle s'exécute quand les [règles d'approbation](gate-policy.md) l'autorisent (allow) et attend quand elles demandent (ask).
- **Envoyer tout de suite — ne demander que pour les commandes sensibles** — elle s'exécute sans demander. Les commandes sensibles attendent toujours une personne : supprimer de force ou récursivement (`rm -rf` et semblables), git forcé (`push --force`, `reset --hard`), disques et systèmes de fichiers, permissions en masse, alimentation, arrêt de processus en masse, retrait de paquets, de conteneurs ou de ressources Kubernetes, arrêt ou redémarrage de conteneurs, ces mêmes commandes dans un conteneur (`docker exec web rm -rf …`), et toute forme que le hub ne peut pas lire, comme `sh -c`, `eval`, `$(…)` ou `curl … | sh`. Une commande qui correspond à une règle ask attend aussi, et une qui correspond à une règle deny est toujours refusée. Une demande d'un autre hub connecté attend comme avec Toujours demander. Arrêter un service avec `systemctl`, mettre fin à un processus avec `kill` et supprimer un seul fichier ne figurent pas sur la liste : ces commandes s'exécutent tout de suite. Les commandes exécutées tout de suite sont aussi enregistrées.

Envoyer tout de suite est une protection contre les erreurs, pas une limite de sécurité : bloquez ce qui ne doit jamais s'exécuter avec une règle deny dans les règles d'approbation. Un ordinateur en lecture seule n'a ce réglage que si vous lui avez ajouté un shell SSH.

## Ordinateurs en lecture seule : des serveurs qui ne font qu'envoyer

Un ordinateur dont l'autorisation est `Lecture seule` est un serveur Linux qui ne fait qu'envoyer au hub son système, ses paquets, ses conteneurs et des traces comme les connexions réseau, les ouvertures de session et les élévations de privilèges. Aucun terminal, aucune commande, aucune demande de fichier n'y va. Le hub refuse avec une raison (`read-only piece: it only sends`), et le `quilt-piece` du serveur n'en accepte pas non plus de lui-même. On s'en sert quand des agents doivent lire l'état d'un serveur de production sans y toucher. La lecture seule ne se choisit que pour un ordinateur qui se connecte depuis son côté ; les emplacements que le hub crée sur cet ordinateur ne l'ont pas.

1. Le hub doit accepter les connexions des nœuds (`Réglages › Réseau`).
2. Dans Add a node, choisissez `Autre ordinateur` › `Il se connecte de son côté` › `Lecture seule`, et saisissez un nom.
3. La dernière étape donne une ligne à coller sur le serveur. Collez-la dans le shell du serveur (Linux). Le code de connexion de cette ligne ne sert qu'une fois, dans les 10 minutes. Il y a aussi une ligne pour un serveur qui a déjà `quilt-piece`.

![La dernière étape de l'ajout d'un ordinateur en lecture seule : la ligne à coller sur le serveur, et la ligne pour un serveur qui a déjà quilt-piece. L'empreinte de la clé et le code à usage unique sont masqués.](/captures/guide/pieces.webp)

Ouvrez Snapshot, Network, Audit et Containers sous **À voir sur cet ordinateur**, dans son onglet Aperçu. Snapshot montre de quoi le serveur est fait (système, paquets, images et conteneurs). Network et Audit montrent les lots de connexions reçues et les ouvertures de session, élévations de privilèges et changements de paquets. Containers montre le démarrage et l'arrêt des conteneurs et les changements d'image, du plus récent au plus ancien. **View in Security ›** sur chacun d'eux ouvre, dans l'écran Security, ce que le cœur de sécurité juge à corriger sur ce serveur. Pour changer l'autorisation, supprimez le nœud et reconnectez-vous depuis ce serveur pour obtenir un nouveau code de connexion.

**Ajouter un shell SSH.** Si vous avez besoin du shell de ce serveur, dans l'onglet `Emplacement · connexion · autorisation` de son écran, appuyez sur `Modifier` à côté de la connexion et choisissez `Il envoie, et un shell s’ouvre par SSH`. Saisissez l'adresse, l'utilisateur et la manière de se connecter, puis appuyez sur `Essayer la connexion`. Seule une connexion qui a abouti peut être enregistrée, et comme cela ouvre davantage, vous le confirmez d'abord. Son onglet Terminal s'ouvre alors et Console s'ajoute à Aperçu. Ce shell est celui d'une personne. Les commandes des agents qui lisent s'exécutent aussitôt. Pour celles qui modifient quelque chose, appuyez sur `Modifier` à côté de l'autorisation dans le même onglet (sur un téléphone, sur la carte du nœud dans `Réglages › Nœuds`) et choisissez comme dans [console commands](#les-commandes-que-les-agents-envoient--console-commands) ci-dessus : `Exécuter après approbation` (la valeur à l'ajout du shell), `Selon les règles d'approbation` ou `Exécuter aussitôt`. Si vous changez l'adresse, vous confirmez de nouveau l'autorisation. L'étape de commande d'un flux ne s'y exécute pas. À l'écran, le nœud s'appelle Lecture seule (agents) avec `Exécuter après approbation` et Shell distant avec les deux autres ; sur un téléphone, il s'appelle toujours Shell distant. Sur un téléphone, c'est toujours l'élément Remote shell (SSH) de l'onglet Settings. Retirez le SSH et il redevient en lecture seule, et ce réglage disparaît.

## Une machine neuve à chaque exécution : Template

Un nœud conteneur, microVM ou VM peut servir de modèle aux flux. Activez **Template** dans l'onglet Settings de l'écran du nœud : chaque exécution d’un flux dont des étapes ont `A fresh copy for each run` activé reçoit sa propre copie de ce nœud. La copie est faite à partir du disque du modèle à cet instant ; les outils, connexions et métier que vous y avez mis la suivent, et les fichiers de deux exécutions ne se mélangent jamais.

- Une copie s’appelle `<modèle>~<id d’exécution>` et apparaît dans le panneau Nodes comme une ligne en retrait sous son modèle. Un clic ouvre l'écran de la copie, où vous pouvez regarder à l'intérieur avec Terminal.
- Quand l’exécution réussit, sa copie est mise en veille et son disque supprimé aussitôt. Quand elle échoue, s’arrête ou dépasse son temps, la copie est gardée en veille 24 heures puis supprimée ; entre-temps elle affiche `kept` et `kept until <heure>`. Pour la supprimer plus tôt, appuyez sur **Discard** sur l’écran de la copie. Une copie qu’une exécution utilise encore ne peut pas être supprimée.
- **at most** est le nombre de copies de ce modèle utilisables à la fois (vide : 4). La limite du hub entier, tous modèles confondus, est le champ Fresh machines de `<hub> settings › Flows` (vide : 8). Au-delà de l’une ou l’autre, l’étape indique `waiting for a machine` et attend une place.
- Un modèle ne peut pas être ephemeral (ses copies le sont). Les nœuds locaux, distants et en lecture seule n’ont pas de machine à copier et ne peuvent pas être des modèles.

**cpuset.** Un nœud conteneur peut être limitée à certains CPU de Docker en écrivant leurs numéros dans `cpuset` (`0-1`, `2,3`). Ce sont les CPU virtuels de la VM Docker Desktop, pas les cœurs physiques du Mac ; cela sert à éviter que des conteneurs se disputent les mêmes CPU. macOS ne peut pas attacher une VM à des cœurs précis : pour un microVM ou une VM, on ne fixe que `cpus` (combien).

## Activer, désactiver et supprimer un nœud

Pour un ordinateur, `Désactiver` (et réactiver) et `Retirer le nœud` se trouvent sur son propre écran, dans l'onglet `Emplacement · connexion · autorisation` ou derrière le bouton `…`. Sur le téléphone, l'interrupteur dans `Réglages › Nœuds` l'active et le désactive toujours. Désactivé, ses sessions quittent le hub et rien ne le réveille ; rien n'est supprimé.

`Retirer le nœud` montre d'abord ce qui part et ce qui reste. Les réglages du nœud dans le hub et ses sessions partent. Les fichiers de cet ordinateur, les enregistrements antérieurs et le `quilt-piece` qui y est installé restent. **Retirer un nœud coupe aussitôt cet ordinateur.** Pour un ordinateur qui se connecte de son côté (y compris en lecture seule), la connexion, les terminaux ouverts, les sessions d'agent et les jetons prennent fin, et les codes de connexion inutilisés sont annulés. Même ajouté de nouveau sous le même nom, ou après restauration des réglages, il lui faut un nouveau code de connexion. Pour un ordinateur que le hub joint en SSH, les jetons des agents qui s'y trouvent prennent fin et les écrans d'agent que vous avez ouverts se ferment. Un autre terminal que vous y avez ouvert peut rester ; fermez-le vous-même. Sur un hub Windows, un écran ouvert en SSH reste jusqu'à ce que vous le fermiez, mais le jeton d'agent qu'il contient est refusé. Le renommer coupe aussi aussitôt la connexion sous l'ancien nom.

Pour le récupérer, `Réglages › Installation, mise à jour et sauvegarde` garde les 20 dernières versions des réglages du hub. En restaurer une d'avant le retrait ramène le nœud et annule aussi toute modification ultérieure des réglages. Après avoir renommé un ordinateur qui se connecte de son côté, exécutez-y une nouvelle ligne d'installation pour qu'il se connecte sous le nouveau nom.

Les dossiers, conteneurs et machines virtuelles s'activent, se désactivent, se modifient et se suppriment toujours dans l'onglet Settings du nœud.


## Garder les artefacts : Artifact host

L'**Artifact host** est la fonction de base du hub qui garde et montre les artefacts. Il n'est pas dans la liste des nœuds ; on le gère dans l'écran Artifacts de la barre d'icônes (sur le téléphone, `Réglages › Fonctions de base › Artefacts`). S'il n'y a pas encore d'endroit où les garder, créez-en un depuis le lien `Artifact host` de Add a node. Il n'a pas de sessions et n'est jamais réveillé. N'importe quel agent (Claude, Codex, Antigravity, sLLM local) ou compte peut y publier des maquettes HTML et des lots, du Markdown (affiché en HTML sûr), des images et des PDF sous forme de versions immuables (`v1`, `v2`, …), servies depuis un port HTTP statique d'origine distincte.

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
- **Une seule liste.** L'écran des artefacts montre ceux de ce hub puis, groupés par hub, ceux des hubs reliés qui accordent à celui-ci leur élément Read `Liste des sessions` (`read.sessions`). Un groupe injoignable garde la liste vue en dernier avec son heure ; retirer l'autorisation enlève le groupe. La version d'un autre hub s'affiche à sa propre adresse, et Share est désactivé pour elle, car la partager revient à la personne de ce côté. Un hub sans endroit où garder des artefacts a une ligne dans le panneau Artifacts quand un tel hub relié existe.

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
