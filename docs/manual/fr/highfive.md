---
title: HighFive et Jobs
description: HighFive, qui répond à votre place aux approbations et aux questions pendant votre absence, les tableaux HighFive, qui montrent un objectif en cartes, Jobs, qui lance du travail selon un calendrier, et le renouvellement des sessions et la pause aux limites.
---

# HighFive et Jobs

**HighFive** répond pour vous aux approbations et aux questions pendant votre absence, pour que les sessions ne restent pas bloquées à attendre votre réponse. Il est désactivé au départ, et ne répond que dans la portée et avec la liberté que vous avez fixées, jusqu'à ce que vous le désactiviez ou que l'heure fixée arrive. Chacune de ses réponses est conservée avec sa raison. **Jobs**, sur la même page Pendant votre absence, envoie un prompt à une session ou exécute un flux selon un calendrier. Les **tableaux** de HighFive déploient un objectif en cartes et montrent ce qui est décidé, ce qui attend votre décision, et ce qui est bloqué et pourquoi (section Tableaux plus bas).

## Activer HighFive

Ouvrez `Réglages › Pendant votre absence › HighFive`. Vous pouvez aussi ouvrir cette section par un appui long sur la ligne `Cover` en bas du panneau Boards, par le menu de cette ligne, ou avec le bouton HighFive de la bande du bas tant que HighFive est activé. Un simple appui sur cette ligne active ou désactive Cover.

![HighFive : portée, liberté, jusqu’à, et un tableau de ce qui le retient en ce moment.](/captures/guide/highfive.webp)

Pour l'activer, vous réglez trois choses.

| Champ | Signification |
|---|---|
| `portée` | Des noms de sessions ou de nœuds, séparés par des virgules. Un nom de nœud couvre toutes les sessions de ce nœud. Vide, il couvre toutes les sessions |
| `liberté` | `low` : n'approuve rien (les demandes vous attendent). `medium` : pour chaque demande, qu'elle vienne d'un terminal, d'une session lancée par le hub ou d'un nœud, le juge (un petit modèle) décide d'après la guidance que vous avez écrite. Ce que la guidance ne couvre pas vous est laissé, sans être refusé. Un appel que votre guidance interdit clairement est refusé sur-le-champ, avec la raison. Cela vaut aussi pour ce que Cover n'approuve jamais, comme une suppression ou un déploiement. Quand vous pourriez répondre à une question avec vos propres mots et qu'aucun choix proposé ne convient, le juge peut répondre avec ses propres mots. Cette réponse part comme si elle venait de vous, et l'historique garde ces mots. `high` : approuve toutes les demandes dans la portée sans consulter le juge, sauf ce qui vous est toujours laissé (section suivante). Une question reçoit la réponse que son auteur a marquée par défaut, ou sinon son premier choix. Si la question ou l'un de ses choix mentionne quelque chose qui ne peut pas être annulé, Cover ne choisit pas et vous la laisse |
| `jusqu’à` | Une durée comme `8h` ou une heure comme `07:00`. Vide, jusqu'à ce que vous le désactiviez |

medium ne s'active que si vous avez écrit une guidance, et ne s'active pas si le hub n'a pas de juge. `activer` et `désactiver` enregistrent immédiatement. Le juge ne suit que votre guidance et ce que vous avez écrit dans les instructions du hub, dans les réglages. Les fichiers d'instructions de strata-kit présents dans un dossier de travail ne sont transmis qu'aux agents de ce dossier ; le juge ne s'en sert pas.

Il y a encore un choix, décoché à chaque fois que vous activez Cover : `Cover accepte aussi les textes, fichiers et flux envoyés par les appareils d’autres personnes`. Avant que `medium` ou `high` ne s'active, la page montre ce que Cover fait, ce qu'il vous laisse et ce qu'il ne peut pas savoir. Quand les conditions comportent un risque, vous confirmez avec `J’ai compris, activer`.

Cover répond dès qu'une demande est faite. Pour avoir le temps de répondre d'abord, activez-le avec `hubctl highfive on --wait 5m` dans un terminal hors de Quilt.

Dans un terminal de l'app Quilt, `hubctl` ne peut ni activer Cover ni décider d'une approbation. Il ne peut pas non plus changer les réglages qui touchent à Cover et aux approbations, comme les règles d'approbation, les instructions du hub et les programmes lancés comme agents. Changez-les dans la console ou sur votre téléphone.

**Les fenêtres à l'écran d'un terminal.** Quand Claude Code ou Codex, dans un terminal, affiche une fenêtre qui demande à exécuter une seule commande, Cover peut appuyer une fois sur le simple oui, si le juge est d'accord. Il n'appuie que s'il peut lire toute la commande et que rien dans la commande ne vous est laissé. Il n'appuie jamais sur un choix qui autorise plus que cette seule fois, et ne répond jamais à une fenêtre de confiance dans un dossier, de connexion ou de limite d'utilisation. Il n'appuie pas sur les fenêtres d'Antigravity. Pour arrêter ces appuis, mettez `highfive.press_windows` à `false` dans le fichier de réglages du hub. Cover ne tape pas de réponses aux questions qu'un terminal pose en langage courant, sauf si `highfive.type_replies` y vaut `true`.

**Configurer HighFive…** est un assistant qui rédige un brouillon de guidance, de portée et de liberté. Le modèle d'assistance écrit des phrases à partir de vos propres mots (`Vos mots`) et, si vous le souhaitez, de l'historique de vos approbations et refus des 7 derniers jours (`Utiliser mon historique`) ; chaque phrase indique d'où elle vient. Avant que vous activiez HighFive, l'assistant fait rejouer les demandes passées par le juge pour voir dans quelle mesure les résultats s'accordent avec vos décisions. Cette vérification n'approuve rien.

## Ce qu'il ne fait pas, même activé

Quelle que soit la liberté, Cover n'approuve jamais à votre place ce qui suit. Cela vous attend dans l'Inbox.

**Ce qui ne peut pas être annulé, et Cover lui-même.** Cover lit la commande, le chemin du fichier qu'une demande écrirait, et les questions des agents avec leurs choix, et vous laisse les cas suivants, quel que soit l'agent ou le nœud qui demande. Si une question ou l'un de ses choix parle de quelque chose qui ne peut pas être annulé, elle vous est laissée. En cas de doute, elle l'est aussi.

- **Supprimer :** `rm` avec `-r`, `-f` ou un caractère générique (sauf dans un dossier temporaire comme `/tmp`), retirer des paquets, arrêter ou supprimer des conteneurs, tuer des processus par leur nom et supprimer des choses dans un cloud ou un cluster.
- **Git qui force ou qui jette du travail :** un force push, `git reset --hard`, la suppression forcée d'une branche et une fusion qui contourne la protection de la branche.
- **Publier des versions et déployer :** publier un paquet, créer une release, pousser un tag de version, `kubectl apply`, et un script ou une cible `make` dont le nom désigne un déploiement, une release ou une publication.
- **Dépenser de l'argent :** créer ou démarrer quelque chose dans un cloud.
- **Clés, connexions et appareils :** créer une clé, se connecter ou se déconnecter, changer de compte, connecter ou associer un appareil, et écrire des fichiers qui contiennent des clés, comme ceux de `~/.ssh`.
- **Cover lui-même et ce que les agents peuvent faire :** activer Cover, décider d'une approbation, changer les règles d'approbation, arrêter le hub, lancer un agent avec plus d'outils ou sans ses vérifications de permissions, et écrire les réglages du hub ou d'un agent, le `CLAUDE.md`, `AGENTS.md` ou `.mcp.json` d'un projet, les fichiers `quilt-charter` et `quilt-piece` de strata-kit, ou un fichier de démarrage du shell.

Une demande qui ne dit ni quel outil elle utilise ni ce qu'elle ferait vous est aussi laissée. De même pour une proposition de passer à un autre compte du même agent.

Un `git push` ordinaire, une fusion ordinaire (`gh pr merge`), la suppression d'un seul fichier nommé avec un `rm` sans option et l'écrasement d'un fichier ne sont pas dans cette liste. Avec `high`, Cover les approuve.

**Ce que Cover ne peut pas savoir.** Cover ne lit que la ligne de commande. Il ne voit pas ce qui se passe à l'intérieur d'un fichier de script, de `make` ou de `npm run`, ce qui est perdu quand un fichier est écrasé, ni ce que fait un outil externe quand son nom ne le dit pas. Certaines commandes ne peuvent pas être lues du tout, comme `curl … | sh`, `eval "$X"`, ou une écriture après un `cd` vers un dossier que la ligne ne nomme pas. `high` approuve une telle commande et la marque comme approuvée sans avoir été lue ; avec `medium`, c'est le juge qui décide. Cover ne vous la laisse que tant qu'il accepte les demandes venant des appareils d'autres personnes, ou quand les mots d'une autre personne sont parvenus à ce terminal. Cette vérification protège contre les erreurs et n'est pas une barrière de sécurité : bloquez ce qui ne doit jamais s'exécuter avec une règle deny dans les [règles d’approbation](gate-policy.md). Ces règles couvrent les nœuds et les agents par défaut. Elles ne jugent pas ce qu'un agent dans votre propre terminal exécute sur cette machine.

**Les demandes qui sont à vous par leur nature.** `jamais décidé à votre place`, dans la section, liste ces catégories telles que le hub les indique. La liste ci-dessus n'y figure pas.

- Les messages qui vous sont adressés depuis un autre hub, et le travail qu'a envoyé le hub d'une autre personne (sauf si vous avez choisi de laisser Cover l'accepter). Même alors, ce qu'une autre personne envoie à un terminal fermé vous est laissé. Cover peut décider du travail venant de vos autres appareils connectés avec Confiance totale.
- Une partie de ce que les agents proposent de changer dans les documents et les tableaux : un nouveau tableau, la fixation d'un jalon, la levée d'un blocage, la fin ou le déplacement d'une décision, un fichier de skill et les consignes des agents. Cover peut décider des autres propositions sur les documents et les tableaux.
- L'ajout d'un marketplace et l'installation d'un plugin dans les réglages propres à un projet. Cover peut décider des autres installations, mises à jour et suppressions de skills et de plugins ([Skills et plugins](skills.md)).
- Dans les flux, une étape qui ne peut pas être annulée, du code qu'il ne peut pas lire (du code en pipe, ou une commande qui exécute un fichier de script) et le flux d'une autre personne (sauf si vous avez choisi de laisser Cover l'accepter). Sinon, Cover peut décider de publier un flux, des commandes de ses étapes et des flux proposés depuis vos propres appareils. Il n'approuve une étape qui écrit à l'extérieur que si vous lui avez confié cette étape ([Flux et partage de flux](flows.md)). Il ne répond aux questions des étapes d'un flux qu'à l'intérieur de la limite ci-dessous.
- Les demandes de liaison entre hubs.
- Les fichiers qu'a envoyés le hub d'une autre personne, sauf si vous avez choisi de laisser Cover les accepter ([Envoyer des fichiers](files.md)). Quel que soit l'expéditeur, un fichier qui arriverait dans votre dossier personnel ou dans un dossier qui contient des clés vous est laissé, de même que plusieurs fichiers joints à un seul message. Si vous avez réglé les fichiers venant de vos propres appareils pour qu'ils vous demandent, Cover vous les laisse aussi.

Quand Cover vous laisse une demande, il ne la refuse pas. Celui qui a demandé est prévenu une fois, avec la raison : l'agent d'un terminal dans sa boîte aux lettres du hub, un autre hub par la connexion.

Un appel que les règles d’approbation ont réglé sur deny est refusé directement dans le nœud et n'arrive même pas à HighFive.

## Quand il répond aux questions d'un flux et publie des commandes

Cover répond à une question d'un flux ou publie une commande en brouillon du tableau HighFive seulement quand Cover est activé, que la liberté n'est pas `low`, et que le juge et vos consignes sont là. La limite a trois couches. Ce qui est sans risque, il le fait seul ; ce qu'on ne peut pas vérifier, il ne le fait que si vous l'avez confié une fois ; ce qui ne peut pas être annulé, il ne le fait pas, même confié. `Réglages › Pendant votre absence › HighFive` en donne la liste sous `Ce qui est décidé pour vous`.

**Questions d'un flux.** Dans l'exécution d'un flux publié, Cover choisit un seul des choix prévus et n'écrit rien.

- Seul : une étape qui ne faisait que lire et qui a échoué, ou une étape d'agent qui n'a jamais démarré, est refaite une fois. Quand il y a deux choix ou plus, le juge choisit d'après votre guidance parmi ceux qui n'écrivent rien à l'extérieur. Un choix qui confie du travail à un agent en fait partie quand cette étape d'agent s'est déjà exécutée dans cette exécution ou s'exécute sur une copie neuve.
- Seulement les étapes confiées : l'approbation avant d'écrire un résultat à l'extérieur, un choix dont on ne sait pas ce qui suit, et la dernière confirmation. Sur l'écran du flux, choisissez une étape humaine et appuyez sur `Confier à Cover` ; les commandes et adresses qui suivent s'affichent telles quelles, puis l'étape est confiée. Il n'est pas nécessaire de republier le flux, et si cette étape ou une étape suivante change dans une nouvelle version, la confiance est levée. Vous pouvez reprendre une étape confiée dans la liste de la même section.
- Jamais : une réponse qui mène à une étape irréversible, comme supprimer, déployer ou un force push, et une question sur ce que vous devez faire vous-même. Une question à un seul choix attend si vous ne l'avez pas confiée. Dans une exécution lancée par un webhook, une requête extérieure, un agent ou un hub connecté, il ne donne pas de réponse confiée.

Une fois la réponse arrêtée, il ne la met pas en œuvre tout de suite mais attend 5 minutes. L'Inbox et le téléphone reçoivent « Cover répondra '…' à HH:MM » avec la raison, et si vous répondez avant, c'est votre réponse qui reste. Une exécution prend jusqu'à trois réponses, et la même étape jusqu'à deux. Si vous répondez autrement que Cover ou arrêtez cette exécution, Cover ne répond plus à ce flux avant que vous le réactiviez. Le journal d'exécution note Cover comme l'auteur de la réponse.

**Publier une commande.** Avant que Cover publie une commande, tout ceci doit être vrai : le terminal qui mène le tableau a remis le brouillon au hub (`hub_board_submit`), vous avez répondu à toutes les décisions sur lesquelles repose la commande, et il y a une tâche qui peut démarrer maintenant. La ligne du brouillon sur le tableau montre, une ligne à la fois, ce qui manque.

- Seul : une commande dont toutes les tâches sont dans le code et les documents du projet et ne touchent pas un dossier toujours en attente.
- Seulement les commandes confiées : mesurer ou installer sur un appareil réel, spécifications et maquettes, notes de décision, un coffre ou un autre dépôt, ou une commande où apparaissent comptes, droits ou suppression. Appuyez sur `Confier à Cover` sur la ligne du brouillon du tableau. Si le terminal qui mène le tableau change une tâche, la confiance est levée.
- Jamais : une commande qui touche au déploiement, aux versions, aux stores, à l'argent, aux dépôts et sites publics, aux clés, aux liaisons d'appareils et aux règles d'approbation, ou aux droits de Cover lui-même.

Les **dossiers toujours en attente** se fixent par projet, avec le chemin du dépôt, sous `Ce qui est décidé pour vous`. Dans un projet sans liste, Cover ne publie pas seul. Cette liste et les confiances ne sont enregistrées que dans le hub ; un agent qui les écrit dans un fichier n'y change rien.

Les **nœuds toujours en attente** se fixent au même endroit, sous les dossiers de chaque projet : Cover ne publie jamais une commande dont la tâche dit qu'elle s'exécute sur l'un de ces nœuds. Choisissez un nœud dans la liste du hub et appuyez sur Ajouter. Seule la personne devant la console du hub lui-même peut modifier la liste des nœuds toujours en attente.

Quand Cover publie, l'Inbox et le téléphone reçoivent « Cover a publié la commande '…' », et le terminal qui mène le tableau est prévenu 5 minutes plus tard. `Annuler la publication` sur cette ligne, si personne n'y a encore touché, remet la commande en brouillon et rouvre la carte que la publication avait repliée. Si le fichier de la commande a changé, qu'une tâche a démarré, qu'un partage du travail a été proposé ou que la carte repliée a changé, il n'annule pas et montre pourquoi. `Confirmer` laisse la publication telle quelle et empêche de l'annuler. Un tableau a au plus une commande non terminée publiée par Cover, et trois en tout pendant une activation. Publier ne lance rien d'autre : Cover ne lance pas le partage du travail, ne crée pas d'arbres de travail, ne fusionne pas, ne déploie pas et ne publie pas de version de lui-même. La commande compte aussi comme terminée quand les terminaux qui en détiennent les tâches les déclarent terminées et que le fichier de la commande le dit ; l'Inbox vous le dit, il n'y a rien à appuyer, et on peut le reprendre avec `hubctl board cover-reopen`. Une session qui se termine sans son rapport laisse la commande ouverte, et l'Inbox le dit.

## Quand il se met en pause ou s'arrête de lui-même

- **HighFive se met en pause pour un terminal pendant que vous y tapez.** Un terminal où vous avez tapé dans les 2 dernières minutes attend, et seulement celui-là. Utiliser la console n'arrête pas HighFive. Ce que HighFive ne va pas décider (parce que cela vous est toujours laissé, ou parce que votre guidance ne le couvre pas), il vous le laisse sans le refuser. La demande reste ouverte tant que le hook du terminal attend. Puis le terminal demande, avec la raison à l’écran et une ligne dans l’Inbox.
- Pendant que le hub a suspendu les tours automatiques parce que la limite d'utilisation est presque atteinte, le juge se met aussi en pause. Seule une proposition de confier le travail à un autre agent est encore décidée.
- HighFive se désactive quand l'heure de `jusqu’à` arrive.
- Une fois désactivé, il ne prend plus de nouvelles décisions. Un tour déjà approuvé et en cours d'exécution va jusqu'au bout.

Ce qui retient HighFive en ce moment s'affiche dans le tableau `ce qui le retient en ce moment`, ligne par ligne (interrupteur, portée, liberté, règles d'approbation, présence, jusqu’à), avec `en attente` ou `ouvert`. La ligne de présence indique si vous êtes devant une console ; cela seul n'empêche pas HighFive de décider. Quand il est désactivé, le même tableau devient `ce qui le limiterait`, avant que vous l'activiez.

## L'historique : runs

Dans `exécutions`, chaque activation tient sur une ligne : quand il a été activé et désactivé, la liberté, la portée, comment cela s'est terminé, et le nombre d'approbations et de refus. Appuyez sur une ligne pour voir chaque décision dans l'ordre chronologique : `approuvé` ou `refusé`, l'outil, la session et la raison. Chaque décision crée aussi une ligne de notification dans l'Inbox, et dans Decided, celui qui a décidé est indiqué comme `HighFive`.

`La page à votre retour`, sur une ligne ouverte, rassemble cette exécution sur une seule page : ce que Cover a approuvé, ce qu'il vous a laissé et pourquoi, ce qui est dans `Approuvées sans avoir été lues`, et ce qu'il a laissé entrer depuis l'appareil d'une autre personne. Pour une commande de cette page, appuyez sur `Corriger` puis sur `Me laisser ce type de commande` : dès lors, Cover vous laisse les commandes de ce type.

Une commande qui s'est exécutée ne peut pas être annulée. Une modification de document ou de tableau que Cover a appliquée peut être rétablie depuis Decided ([Inbox](inbox.md)).

**Pour un seul travail : Périmètres de tâche.** Avant de confier un travail, appuyez sur `Expliquer`. Appuyez ensuite sur `Ajouter pour cette tâche` pour un appel que ce travail demandera. Cet appel est alors approuvé à votre place pour ce travail seulement, que HighFive soit activé ou non. Votre appui est l'approbation, cela vaut donc aussi pour un appel que Cover vous laisserait autrement, comme une suppression. Le périmètre de tâche prend fin quand le travail se termine, quand l'heure fixée arrive (4 heures par défaut, 24 heures au plus), ou quand vous appuyez sur `Terminer le périmètre`. Chacun figure sur une ligne dans `Réglages › Pendant votre absence › HighFive › Périmètres de tâche`.

## Tableaux : un objectif en cartes

Un **tableau** déploie un objectif en cartes. À son ouverture, son premier écran montre, de haut en bas, ce qui vous attend, le parcours vers l'objectif depuis ce qui est fait jusqu'à ce qui vient, et ce qui s'est passé jour par jour. Sur un tableau, vous répondez aux décisions, commentez, déplacez, créez et terminez des cartes, lancez des commandes, regardez des maquettes et fermez le tableau. Choisissez pour chaque tableau un **terminal qui le mène** : son agent tient les cartes en ordre et poursuit le travail, et ce terminal s'ouvre juste sous le tableau. La source d'un tableau, ce sont des fichiers du vault, et chaque changement est un fichier dans un commit (voir « D'où vient un tableau » plus bas).

Sur l'écran du tableau, les noms des onglets, les noms des colonnes, les noms d'état et la plupart des boutons sont en anglais dans toutes les langues, comme sur les autres écrans. Les phrases, les noms de listes et les titres, ainsi que le panneau Boards et le tiroir à côté d'un terminal, s'affichent dans la langue de l'écran.

### Le groupe HighFive du panneau Boards

Appuyez sur `HighFive`, en haut du groupe, pour ouvrir la liste des tableaux, et sur le + à côté pour lancer un nouvel objectif. En dessous, une ligne par tableau ouvert. Chaque ligne porte le titre du tableau, le nombre de cartes qui attendent votre décision (`à décider n`), celui des cartes bloquées (`bloquées n`), les tâches terminées et une barre de progression ; un appui sur la ligne ouvre l'écran du tableau. Les tableaux fermés (terminés ou repliés) restent plus bas dans le repli `Tableaux fermés n`, avec leur date de fermeture, et ne sont pas supprimés. La ligne `Cover`, en bas du groupe, est l'interrupteur de Cover décrit plus haut. Sur un téléphone, Boards s'ouvre d'abord sur la liste des tableaux : chaque tableau ouvert sur une ligne, avec son terminal principal et la suite prévue. Au bas de la liste, `Boards by hub` ouvre les tableaux groupés par hub, où `All boards` ramène à la liste et `Start a new goal` lance un objectif ; la liste a aussi son propre `Start a new goal` en bas.

**Un nouvel objectif** commence quand vous écrivez l'objectif et l'envoyez à un terminal. L'agent de ce terminal propose un tableau, et le tableau est créé quand vous l'approuvez dans l'Inbox. Le terminal qui a proposé le tableau est le premier à le mener.

Pour que des tableaux apparaissent, le hub doit avoir un dossier de documents (une KB locale) ouvert dont le vault contient `projects/<projet>/boards/<tableau>/board.md`. Le dossier de documents se règle dans l'écran Documents de la barre d'icônes (sur le téléphone, `Réglages › Fonctions de base › Documents`) ; s'il n'y en a pas encore, la question est posée une fois à la création de votre premier tableau. Les tableaux d'une KB empruntée n'apparaissent pas.

### La liste des tableaux

L'écran `Boards` montre chaque tableau ouvert sur une ligne. Les colonnes sont `Board` (le titre), `Lead · now` (le terminal qui le mène et ce qu'il fait maintenant), `Next` (la suite, en une ligne), `Decide`, `Blocked` et `Progress`. Les tableaux qu'aucun terminal ne mène (`no lead`) ou dont le terminal n'est pas connecté (`not connected`) viennent en premier, car rien n'y avance tant que vous n'en choisissez pas un. Une ligne ouvre son tableau ; les tableaux fermés sont dans le repli du bas, et `Start a new goal` est au pied. Sur un écran étroit, chaque tableau est une carte à part.

**Le nombre de bloquées ne compte que les vrais blocages.** Le nombre de bloquées du panneau Boards et de la liste compte les cartes qu'une personne ou quelque chose d'extérieur doit libérer. Une carte qui attend seulement que les précédentes finissent n'est pas bloquée mais attend son tour ; elle n'y est pas comptée.

### L'écran du tableau

La première ligne du haut porte le titre, ce qui est terminé et le menu `⋯` (`New card`, `Edit the goal`, le terminal qui mène, `Close the board`).

L'écran a les onglets `Your turn`, `Flow`, `Board`, `Mocks` et `History` (le téléphone a les trois premiers). Un tableau s'ouvre sur `Your turn`, puis sur l'onglet que vous avez utilisé en dernier sur lui. `Board` est l'endroit où l'on range les cartes.

### L'onglet Flow

**La phrase d'en-tête** dit combien de groupes restent avant l'objectif, combien de cartes sont en cours, et combien vous attendent. Un tableau sans groupes ne dit que les deux derniers.

**À vous** liste, une carte chacune, ce qui vous attend : une décision, un blocage que vous seul pouvez libérer, une tâche écrite comme la vôtre, une commande qui attend que vous la lanciez, et une maquette que vous n'avez pas encore regardée. Chaque carte dit en mots simples ce que c'est et, après `Frees:`, ce qui continue une fois que vous vous en êtes occupé. Appuyez dessus et le bon endroit s'ouvre : une décision ou un blocage ouvre le tiroir de la carte, une commande qui attend son lancement ouvre la fenêtre de partage, et une maquette ouvre sa visionneuse. Le nombre de l'en-tête est le nombre de cartes de cette liste. Un blocage qui n'est sur aucune carte n'est pas compté.

**Le parcours vers l'objectif** a une bande par groupe, avec son nom et une phrase. De gauche à droite, les colonnes sont `Done`, `Now`, `Next`, `Then` et `Goal`. Done montre la dernière carte terminée de chaque groupe et `n terminées avant` ; Now contient ce qui est en cours, ce qui vous attend et ce qui peut démarrer maintenant ; Next contient ce qui attend les cartes de Now, et Then ce qui vient après ; ce qui est plus loin se replie dans `n de plus ensuite`. Chaque carte dit en mots simples ce qu'elle fait et son état : `En cours`, `À vous`, `Prête à démarrer`, ou `Waits on` et la carte qu'elle attend. Les cartes qui s'attendent l'une l'autre en boucle le disent.

**Une ligne n'est tracée que là où une carte ouverte bloque une autre carte ouverte**, et elle va toujours vers la droite. Une ligne pleine est un enchaînement écrit sur le tableau ; une ligne en tirets vers l'objectif veut dire que personne n'a encore décidé si l'objectif a besoin de ce groupe. Les blocages libérés, l'origine d'une carte et les cartes liées ne sont pas tracés ; vous les lisez quand vous choisissez la carte.

**Choisissez une carte** et seules les cartes avant et après elle restent nettes ; les autres pâlissent. Sous le parcours apparaissent les mots de la carte : `Why`, `Ce qui change`, `Ce qui est livré`, `Nécessite` (les cartes qu'elle attend, les libérées marquées, et d'où elle vient) et `Liés`, et `Open card` ouvre son tiroir. Au clavier, ← et → vont à la carte qu'elle attend et à la carte qu'elle bloque, et ↑ et ↓ à la carte précédente et à la suivante. Une carte sans mots simples montre `Pas encore de description` à côté de son titre d'origine ; rien n'est inventé pour elle.

Les **maquettes** viennent sous le parcours quand le tableau en a (voir « Maquettes et épingles » plus bas). **Orders not tied to the goal** liste les commandes qui n'appartiennent à aucun groupe, chacune avec son nom et une ligne. Une commande en brouillon ou qui peut démarrer maintenant a `Répartir le travail` ; une commande que le tableau nomme et qui n'a pas encore de fichier dit `Pas encore écrit` ; les autres disent combien de leurs tâches sont terminées.

**Historique** montre, jour par jour, les cartes terminées et les décisions que vous avez prises, quatre jours au début et davantage avec `More`. Les `n notes` d'un jour ouvrent les lignes du journal de flux de ce jour. Tout en bas, `Toutes les notes par jour` déplie tout le journal de flux avec ses filtres : ce qui vient d'une conversation, la recherche, les terminaux et les exécutants, le dépôt, les décisions, les commandes, la KB et les artefacts. Une ligne devenue carte ouvre cette carte ; `To a card` sur une ligne qui ne l'est pas devenue ouvre une nouvelle carte avec les mots de la ligne déjà remplis.

Sur un téléphone, À vous vient en premier (trois cartes, puis `+n`), et dessous chaque groupe va de haut en bas comme Now, Next et Then. L'enchaînement et les mots `Waits on` prennent la place des lignes.

**D'où viennent les mots simples.** Une commande, ses tâches et une carte peuvent chacune avoir un titre court et quatre lignes en mots simples : ce qu'elle fait, pourquoi, ce qui change quand elle est finie, et ce qu'elle passe au travail suivant. Les agents les écrivent quand ils créent une commande ou une carte ; quand l'une manque, la réponse de l'outil la nomme en une ligne et rien n'est retenu. Un tableau nomme ses groupes dans `board.md`, et une commande dit à quel groupe elle appartient. Savoir si l'objectif a besoin d'une commande (`needed`, `not needed`, ou pas décidé) n'est à fixer que par vous : le hub le refuse de la part de tout agent, le terminal qui mène le tableau compris. L'écran n'a pas encore de bouton pour cela ; utilisez `hubctl board goal-need <order> --to needed|not_needed|undecided`.

### L'onglet Board

L'onglet Board est l'endroit où l'on range les cartes. Sa barre porte, depuis la gauche, le choix des cartes à voir, un champ de recherche, `View`, `?` et `New card`. `Dans l’objectif` correspond aux cartes de l'objectif, `Ordres sans lien avec l’objectif` aux commandes ouvertes sans lien avec lui (vous pouvez y utiliser `Répartir le travail`) et `Terminées hors d’un ordre` aux cartes terminées sans entrer dans une commande. Un ensemble sans carte n'est pas proposé. La recherche parcourt tous les ensembles par titre ou numéro de carte et, si le résultat n'est que dans un autre ensemble, propose d'y aller.

En dessous se trouvent cinq colonnes.

| Colonne | Ce qu'elle contient |
|---|---|
| `Research` | Les cartes encore à l'étude et les cartes de maquette |
| `Waiting on you` | Les cartes de décision qui attendent votre décision |
| `Decided` | Les décisions qui ont une réponse et les commandes pas encore commencées |
| `Running · checking` | Les tâches en cours ou en relecture |
| `Done` | Les commandes, tâches et correctifs terminés. Elle commence repliée en une bande étroite ; appuyez pour l'ouvrir |

Les fichiers gardent leurs sept états ; seul l'écran les regroupe en cinq. Une colonne vide se réduit à une bande étroite. Une colonne montre cinq cartes, `n de plus` en montre davantage et `Voir moins` la raccourcit. Quand la carte choisie est au-delà de la cinquième, sa colonne se déplie d'elle-même.

**Lire une carte.** Colonnes et cartes se distinguent par la nuance, sans traits. On lit d'abord le titre, puis l'état, puis le type et le numéro. Seule la carte qui attend votre réponse a un fond bleu, avec `En attente d’une réponse`. Une carte retenue a une bordure en pointillés de la couleur d'alerte et indique la raison sous son titre. Une carte qui attend des cartes précédentes nomme la première d'entre elles, `après <titre>`, ou `après <titre> et n de plus`. Il y a six raisons de blocage : `prior card`, `decision on hold`, `subscription limit`, `outside integration`, `a person's task` et `conflict review`. Une tâche avec des conditions de fin montre aussi combien sont vérifiées.

**La carte d'une commande** contient ses tâches. Sous le nombre de tâches finies et une barre, elle montre jusqu'à deux tâches en cours ou retenues ; `Voir toutes les tâches` les déplie toutes et `Voir moins` les replie. Les lignes vers des tâches non affichées rejoignent la carte de la commande. Les cartes de recherche et de maquette absorbées par une commande se trouvent dedans, comme preuves. Celles terminées sans entrer dans une commande restent dans `Terminées hors d’un ordre`, en quatre groupes : `decided` (vers un registre de décision), `knowledge` (vers la base de connaissances ou un artefact), `folded` (abandonnée, avec la raison) et `passed on` (vers un autre tableau ou projet). Elles ne sont pas supprimées.

Un tableau fermé s'ouvre de la même façon, et son haut dit quand et comment il a été fermé. Quand un autre hub écrit le tableau, son nom s'affiche en haut et une écriture depuis ici est refusée.

### Choisir ce que montre une carte : View

`View` règle ce que montre la face d'une carte. Un changement se voit aussitôt sur les cartes, fenêtre ouverte.

![L'onglet Board avec la fenêtre du point d'interrogation ouverte : la carte en pointillés et les points, les six raisons de blocage et les cinq lignes de relation.](/captures/guide/board-marks.webp)

- Choisir en une fois : `None` (titre et état seulement), `Recommended` (jusqu'aux cartes qu'elle retient ; valeur initiale) et `All` (les huit).
- Les huit : nombre de cartes retenues, ce qui la libère, nombre de preuves, nombre de commentaires, qui poursuit après la réponse et si c'est lu, nombre de cartes absorbées, étiquettes des tâches d'une commande et numéro de sa commande.
- Sous le trait : marque du type, numéro et puce de la raison du blocage, et le nom du jalon quand le tableau en a. Les trois ensembles ci-dessus les laissent allumés.

Si le choix diffère de la valeur initiale, le bouton `View` porte un petit point. Il est gardé pour chaque tableau sur cet appareil. Ce que vous éteignez reste lisible dans le tiroir de la carte. Appuyez sur `?` pour le sens des repères ; un nouvel appui, Échap ou un appui à l'extérieur le ferme.

### L'onglet Board sur le téléphone

Sur le téléphone, les listes `Attendent votre décision`, `Attendent Publish` et `En cours` sont en haut, en lignes repliables. Au-dessous, `View` et `?` ouvrent des panneaux depuis le bas de l'écran, fermés en les tirant vers le bas, en appuyant à l'extérieur ou en revenant en arrière. Les boutons de colonne forment une rangée qu'on fait glisser ; en appuyer un mène à la colonne. Une colonne occupe la largeur de l'écran, et une colonne vide écrit son nom à l'horizontale. Sous les colonnes se trouvent `Cards ended outside an order` et le ruban `Flux` du journal.

### La fenêtre de partage : lancer une commande

La fenêtre de partage montre les tâches qui restent d'une commande avant que vous la lanciez. Ouvrez-la avec `Répartir le travail` sur une commande sous Orders not tied to the goal, avec une commande qui attend son lancement dans À vous, ou avec `Publish` dans la liste Attendent Publish. Il n'y a plus de tableau de plan permanent.

- **À gauche** se trouvent les vagues, de gauche à droite : ce qui passe en premier, et ce qui peut aller côte à côte. Chaque tâche dit ce qu'elle fait, qui la fait (`Exécutant n`, ou ◆ `Vous` pour une tâche à vous) et les jours qu'elle peut prendre. Une tâche qui attend une autre commande le dit et n'est mise dans aucune vague. Les tâches terminées ne sont pas comptées.
- **À droite** se trouvent l'estimation de toutes les tâches et sur quoi elle repose (les tâches terminées de la même couche ; avec moins de trois, toutes les tâches terminées, et elle dit alors que la fourchette est large), combien tournent en même temps et combien d'arbres de travail cela demande, et les comptes à qui les confier, avec l'usage sur 5 heures de chacun. Vous choisissez le compte ; le premier choix est une suggestion, le moins utilisé. Les arbres de travail ne sont créés qu'après votre appui sur `Start`, et seul ce qui a passé ses tests est fusionné.
- **`Start`** est le seul bouton. Pour une commande en brouillon, la fenêtre montre d'abord la confirmation de publication et les cartes qui se replient dans la commande ; appuyer sur `Start` la publie alors et envoie au terminal qui mène le tableau une demande de proposer le partage du travail, avec le compte que vous avez choisi. Publier fait passer l'état de la commande de `draft` à `planned` (une ligne, un commit), absorbe dans la commande, comme éléments repliés, les cartes ouvertes de recherche, de fait, de maquette, de spécification et de correction qui lui sont liées (rien n'est supprimé ; les cartes de décision ne sont pas absorbées), et note l'estimation sur la carte de la commande. Pour une commande déjà publiée, `Start` n'envoie que la demande.
- Quand le tableau n'a pas de terminal qui le mène, la fenêtre propose un terminal à choisir et `Lead` à la place de `Start`. Quand le hub refuse, sa raison reste dans la fenêtre. Quand la commande a été publiée mais que la demande n'est pas partie, la fenêtre le dit et `Send again` n'envoie que la demande. `Later` ne change rien. Sur le tableau d'un autre hub, la fenêtre ne fait que montrer.

Le partage du travail, les arbres de travail et la fusion, c'est vous qui les lancez ; la fenêtre ne fait que demander au terminal qui mène le tableau de les proposer.

### Les cartes et les lignes de relation

Appuyez sur une carte et son tiroir s'ouvre à côté du tableau. On y trouve le type et l'état, d'où elle a été lue (`Read from`), `Now`, l'encadré du blocage (`Why`, `Since`, `Freed when`, `Who can free it`, `Meanwhile`), `Relations` (les cartes qui la bloquent, celles qu'elle bloque, les cartes liées et leur état — toutes les relations, y compris celles déjà libérées), `Chain to done` et `Free first`, les éléments dans l'ordre où ils se sont accumulés, les pièces jointes et les commentaires. La carte d'une tâche de commande montre aussi ce qu'il y a à faire (`To do`), comment le vérifier (`How to check`) et sa `Layer`.

**L'onglet Board ne dessine que les lignes qui bloquent encore.** Pointez une carte et, un instant après, ses lignes apparaissent ; appuyez pour les garder (sur un téléphone, seul l'appui les montre). Ce sont les cartes qui la bloquent et la chaîne avant elles (plus pâle à partir du deuxième maillon), les cartes qu'elle bloque et les cartes liées. Seule une ligne qui bloque porte un mot, `holds` ; les autres types se distinguent par leur couleur et la légende. Une relation déjà libérée (`freed`) n'est pas dessinée : vous la trouvez dans `Relations` de la carte et dans les mots de la carte sur l'onglet Flow.

### Écrire sur un tableau

Depuis le tiroir de la carte et le haut du tableau, vous pouvez :

- **Répondre à une décision.** Dans `Your answer` d'une carte de décision, choisissez une option (celle qu'un agent recommande porte `recommended`), ajoutez vos mots si vous voulez et appuyez sur `Answer`. La réponse va dans le fichier où se trouve la décision (la carte de décision du tableau, ou le `decisions_needed` de la commande), et la carte garde une ligne d'élément avec la réponse. L'enregistrement de décision (DEC) n'est pas écrit par le hub : c'est la session du projet qui l'écrit à partir de la réponse. Une carte répondue dit en une ligne qui la poursuit, et quand.
- **Commenter ou ajouter un élément.** `Comment`, ou `Add evidence` pour le garder comme élément. Ils s'ajoutent à la fin, donc ne sont pas refusés si quelqu'un a changé la carte entre-temps.
- **Déplacer ou terminer une carte.** Dans `Change the card`, `Move to` puis `Move`, ou `End as` puis `End`. Seules les colonnes et les fins que la carte accepte sont proposées. Seule une commande, une tâche ou une carte de correction sans rien d'ouvert avant elle ni blocage propre peut aller dans `Done` ; quand il reste quelque chose, le hub le nomme. Des cartes comme les recherches et les maquettes ne vont jamais dans `Done` et ne se terminent que par l'une des fins.
- **Créer une carte.** `New card` en haut : choisissez `Kind`, `Column`, `Title`, `First evidence` et `Relation`, puis `Make the card`.
- **Fermer le tableau.** `Close the board`, puis `Close as done` ou `Fold the board` (replier demande une raison). Fermer comme terminé est refusé tant que des cartes restent ouvertes, et ces cartes sont nommées. Un tableau fermé se lit seulement.

Une carte lue depuis une commande ou un enregistrement de décision garde son état dans ce fichier : on ne peut pas la déplacer ni la terminer sur le tableau ; l'état d'une tâche de commande est écrit dans le fichier de la commande par la session qui la mène. Vous pouvez quand même répondre et commenter sur ces cartes. Si une carte a changé après que vous l'avez lue, l'écriture est refusée et `Read again` apparaît : relisez-la et recommencez sur ce qu'elle dit maintenant. Fusionner deux décisions en une, et diviser ou fusionner des tableaux, ne sont pas à l'écran ; utilisez `hubctl board` dans un terminal (`hubctl board help`).

Seul le hub d'origine du tableau (`home` dans `board.md`) l'écrit. Chaque changement est un fichier dans un commit, par `<personne>@<hub>`. Le hub ne fait que des commits ; l'envoi vers le dépôt distant est fait par la passation de la session.

### Maquettes et épingles

**La liste des maquettes** de l'onglet Flow montre les maquettes du tableau avec un aperçu, le titre, la version et l'état, quatre au début et les autres avec `Tout voir`. Son en-tête compte chaque état. Les états sont `To see` (pas encore ouverte), `Commented`, `Seen` (ouverte, sans commentaire et non acceptée) et `Accepted`, et ils se suivent dans cet ordre. To see est aussi une ligne dans À vous, comptée une fois ; Seen quitte À vous et reste dans la liste. Un tableau sans maquettes n'a pas de liste.

**Les maquettes rejoignent leur carte d'elles-mêmes.** Quand un agent publie une maquette et nomme le tableau et la carte, cette version est jointe à la carte, et ses versions suivantes la suivent sans qu'on la renomme. Quand l'agent ne nomme aucune carte, l'outil le dit en une ligne et la maquette est quand même publiée. Les maquettes sur aucune carte se rassemblent sous `n maquettes ne sont sur aucune carte`, seulement celles du projet du tableau ; `Pick a card` vous laisse choisir la maquette par son aperçu et la carte par son titre simple, puis `La mettre sur cette carte`. Les maquettes dont le projet n'est pas connu ne se montrent que dans `Tout voir`.

**La visionneuse.** Appuyez sur une maquette et elle s'ouvre avec ses épingles à côté ; une épingle et son fil se désignent l'un l'autre. Choisissez la version et la largeur (1280, 768, 390) en haut. `Place a pin` puis un endroit y pose une épingle, et `Pin on the whole version` en pose une sur toute la version. `−` et `+` réduisent et agrandissent la maquette, le nombre entre les deux l'affiche à sa taille réelle, et le bouton qui suit l'ajuste de nouveau à sa place ; sur un pavé tactile, deux doigts sur la maquette font de même. Une maquette plus grande que sa place y défile. Les épingles tiennent au contenu de la maquette, donc elles restent en place quand vous changez la largeur, agrandissez ou faites défiler. Une version que vous ouvrez pendant qu'elle est To see devient Seen.

**Envoyez vos commentaires d'un coup.** Une nouvelle épingle, une modification et une réponse attendent comme `pas encore envoyé`, et vous pouvez encore les changer ou les supprimer. `Envoyer n commentaires` les envoie ensemble au terminal qui a fait la maquette, ou au terminal qui mène le tableau quand celui-là est fermé ; sans l'un ni l'autre, ils restent sur le tableau. Une ligne dit où ils sont allés. Une épingle avec des commentaires non envoyés vous demande de les envoyer avant de la fermer. Les épingles posées avant 1.0.0-beta.29 comptent comme envoyées. Les épingles posées depuis une ancienne app sans le bouton d'envoi se montrent aussitôt, comme avant, et ne vont à aucun terminal.

**`Accept`** est à vous seul ; le hub le refuse de la part d'un agent. Quand une nouvelle version vient après que vous avez accepté, la maquette repasse à To see, et la version acceptée reste dans l'enregistrement.

`Reply` répond dans le fil d'une épingle, et `To a fix card` crée une carte pour corriger ce que dit l'épingle ; le fil garde un lien vers cette carte. Seule la personne qui a posé une épingle peut la modifier ou la supprimer ; tout le monde peut faire `Close the pin` ou `Reopen`. Les épingles fermées sont pâlies et repliées sous `Closed pins n`. Depuis le tiroir de la carte, `Pins n` à côté d'une version jointe ouvre la même visionneuse. Sur un téléphone, la liste a une maquette par ligne et la visionneuse remplit l'écran. Comparer une version côte à côte avec la précédente, et poser une épingle par un appui long sur un téléphone, n'existent pas encore.

### Le terminal qui mène un tableau

La ligne au pied du tableau montre le nom du terminal qui le mène, son alias sur le hub (appuyez pour le copier), un point d'état et s'il travaille. `Changer le terminal responsable`, dans le menu `⋯` du tableau (`Connecter un terminal` s'il n'y en a aucun), ouvre un tiroir où choisir l'un des terminaux ouverts ou retirer celui qui mène, et `Open terminal` l'ouvre de là. Sur un téléphone, `Lead`, en haut du tableau, dit la même chose et `Change ▾` (`Pick ▾`) choisit. Un terminal non connecté reste en haut de la liste comme `not connected`. Si aucun terminal ouvert ne convient, choisissez `Folder` et `Agent` sous `Or open one here`, dans la même fenêtre, et appuyez sur `Open and lead` : le hub ouvre un terminal avec cet agent et, dès que l'agent se connecte au hub, ce terminal mène le tableau, sa première ligne lui demandant de lire le tableau. Le choix est gardé dans `board.md` comme `lead:`.

C'est le hub qui décide ce que le terminal qui mène le tableau peut faire ou non.

- Quand son agent crée une carte, soulève une carte de décision, déplace une carte, ajoute un blocage ou une relation, ou termine une carte comme connaissance, c'est écrit sur le tableau aussitôt, par `highfive`. Mais retirer ou recouvrir un blocage qui vous attend ou qui attend une décision reportée, terminer comme connaissance une décision à laquelle vous n'avez pas répondu ou une carte portant un tel blocage, déplacer vers une autre colonne une décision qui attend votre réponse, et retirer une attente sur votre propre tâche ou sur une décision ouverte, directe ou à travers une autre carte (ou terminer cette carte tant que d'autres l'attendent), attendent votre approbation dans l'Inbox, même de la part de son propre terminal. Quand l'agent d'un autre terminal demande la même chose, cela attend votre approbation dans l'Inbox. Tout agent peut ajouter des éléments et des commentaires sans approbation.
- Répondre à une décision, fusionner des décisions, replier ou passer une carte, publier une commande, changer l'état d'une tâche, lancer le partage du travail, fusionner du code, fermer le tableau, passer à un autre compte du même agent, déployer et choisir le terminal qui mène le tableau vous reviennent, et le hub les refuse qui que ce soit qui les demande. Seule la publication d'une commande est aussi faite par Cover, quand il est activé et que toutes les conditions ci-dessus sont réunies (une publication demandée par le terminal qui mène le tableau est alors toujours refusée). Si c'est le terminal qui mène le tableau qui l'a demandé, le hub soulève une carte de décision « … — for the person » (« … — 사람이 할 일 » quand la langue du hub est le coréen) dans `Waiting on you`, et n'en soulève pas d'autre tant que la même est ouverte. La carte dit en une phrase quoi faire et porte le bouton qui le fait : `Publish order` pour une commande en brouillon, et `Move`, `End`, `Merge`, `Make it lead` ou `Close as done` quand le tableau peut faire ce qui est demandé ; la carte se termine une fois la chose faite. Pour ce qui se fait ailleurs (fusionner du code, déployer, lancer le partage du travail, changer de compte), elle dit où, et `I did it` ou `Not doing it` prévient le terminal qui mène le tableau. Répondre à une décision ne soulève pas de carte : cette carte de décision vous attend déjà. Si c'est l'agent d'un autre terminal qui l'a demandé, rien n'est écrit.
- Quand une carte de décision que vous n'avez pas créée (soulevée par le terminal qui mène le tableau, une proposition que vous avez approuvée, ou une carte « for the person » du hub) arrive dans `Waiting on you`, vous recevez un avis dans l'Inbox et une notification push sur le téléphone pour cette carte, une fois. Quand vous y répondez, ou que la carte se termine ou quitte la colonne, l'avis se ferme. Les décisions lues depuis une commande ne sont pas signalées : c'est la session qui mène la commande qui les pose.
- Quand le compte du terminal qui mène le tableau atteint sa limite d'utilisation, le hub pose un blocage `subscription limit` sur la carte que menait ce terminal (sur une carte lue depuis une commande, une ligne d'élément à la place) et soulève, une fois par tableau, une carte de décision demandant s'il faut confier le travail à un autre agent. Quand la limite se libère, le blocage s'en va. Si vous avez activé `Passer à un autre agent` dans les réglages des comptes, le hub confie plutôt le travail à un autre agent avec un passage de relais : au lieu d'un blocage, les cartes reçoivent une ligne d'élément qui dit où le travail est allé, et le terminal qui mène le tableau devient la session qui l'a repris. Le hub ne passe jamais de lui-même à un autre compte du même agent.

**Ce que vous écrivez parvient au terminal qui mène le tableau.** Quand vous répondez à une décision, commentez, déplacez une carte ou publiez une commande, le hub dépose une ligne dans la boîte aux lettres du hub de ce terminal. La carte montre l'état de cette ligne : `Sent to <terminal> · not seen yet`, `Seen by <terminal> HH:MM` ou `Sent to <terminal> · not connected`. « Seen » veut dire que l'agent du terminal a pris la ligne dans sa boîte, pas qu'une personne a regardé le terminal. Si la ligne n'est pas vue dans les 10 minutes, si le terminal n'est pas connecté ou si le tableau n'en a aucun, vous recevez un avis dans l'Inbox et une notification push ; si elle est vue plus tard, cet avis se ferme. Une nouvelle carte n'est pas envoyée : le terminal la voit à sa prochaine lecture du tableau. Les épingles ne partent que quand vous appuyez sur `Envoyer n commentaires`.

### Le terminal sous le tableau

Sur un ordinateur ou une tablette, un panneau de terminal se trouve sous les colonnes. Il montre le terminal qui mène le tableau (`Qui le mène`) et le suit quand vous en choisissez un autre. Il commence sur une seule ligne : `Déplier` l'ouvre, `Replier` le replie, et faire glisser son bord supérieur change sa hauteur. Quand il est ouvert, `Voir un autre terminal` montre un autre terminal pour un moment ; le terminal qui mène le tableau ne change pas. S'il est ouvert et sa hauteur sont gardés pour chaque tableau sur cet appareil. Ouvrir ou fermer le tiroir d'une carte ne le déplace pas : le terminal reste sous la liste et le tiroir à côté des deux. Échap ferme celui des deux ouvert en dernier ; pendant que vous tapez dans le terminal, Échap est au terminal. Quand aucun terminal ne mène le tableau ou qu'il n'est pas connecté, la ligne le dit, avec un bouton pour en connecter un. Quand il tourne dans un terminal que cet écran ne peut pas montrer, la ligne dit seulement cela. Dans tous les cas, `Déplier` liste les terminaux ouverts (`Afficher`).

Sur un téléphone (720 de large ou moins), une seule puce de terminal se trouve sous le tableau ; appuyez dessus pour ouvrir le terminal dans une feuille de 85 % de la hauteur de l'écran. Faites-la glisser vers le bas, appuyez sur `Close`, revenez en arrière ou appuyez sur Échap pour la fermer.

### Les tableaux à côté d'un terminal

L'en-tête d'un terminal a un bouton `Board` ; tant que des cartes vous attendent, il affiche `Board · À vous n`. Sur un ordinateur, il ouvre et ferme un tiroir à droite du terminal, qui ne dispute pas la place aux volets divisés. Le tiroir montre un tableau, de sorte que vous pouvez le suivre en travaillant sans aller à l'écran du tableau, et il n'affiche pas de numéros de carte. De haut en bas :

- **L'en-tête** : le nom du tableau et un sélecteur pour les autres tableaux, une marque `Lead` quand ce terminal le mène, `Flow` pour ouvrir l'écran du tableau, et `Close`. Le tableau que ce terminal mène vient en premier. Dans un onglet divisé en volets, le tiroir suit le tableau du volet sur lequel vous avez appuyé en dernier, et choisir un tableau ne change que ce que montre le tiroir.
- **À vous** : la première décision se répond sur place, avec ses options et `Answer` ; cela écrit le même enregistrement que répondre dans le tiroir de la carte. Les suivantes viennent deux lignes à la fois avec `n de plus`. Les commandes qui attendent que vous les lanciez, et les maquettes à voir, sont aussi ici ; appuyez sur l'une pour l'ouvrir sur l'écran du tableau.
- **Travail de ce terminal** : les cartes dont la commande ou la carte nomme ce terminal comme celui qui les fait, chacune avec son état et, après `then:`, ce qui suit quand elle est finie. Rien n'est deviné d'après qui mène ; s'il n'y en a aucune, il dit `Aucun travail assigné ici.`
- **Vers l’objectif** : une ligne par groupe, ce qui est en cours et ce qui vient ensuite. Appuyez dessus pour voir ce qui vient après.
- **Autres tableaux** : une ligne chacun, avec le nombre de cartes qui vous attendent.

Un tableau d'un autre Mac qui n'est pas connecté montre quand il a été lu pour la dernière fois, et ne fait que montrer : il n'a pas de `Answer`. Sur un téléphone, `Boards` dans la bande sous la barre du haut d'un terminal ouvre le même contenu dans une feuille par le bas.

### D'où vient un tableau

La source d'un tableau, ce sont des fichiers du vault ; le hub les lit et les indexe dans quilt.db. Les écrans et les agents lisent l'index, et quand un fichier change, la lecture suivante ne relit que ce qui a changé. Le hub examine les fichiers à chaque lecture, après chaque écriture, et toutes les 2 minutes même si personne ne demande.

- **Le dossier du tableau** `projects/<projet>/boards/<tableau>/` : la carte de l'objectif `board.md` (avec le terminal qui le mène, `lead`, le hub d'origine, `home`, et les groupes, `lanes`), un fichier par carte dans `cards/<id>.md`, et un journal de flux par jour dans `flow/<date>.jsonl`. Un journal de flux a un évènement par ligne, ses mots dans `text`. Une ligne sans `text` n'est pas montrée comme une entrée vide : elle est signalée comme une ligne illisible.
- **Les cartes lues depuis les commandes** : dans le `_order.yaml` des commandes que liste `board.md` (ou que désigne une carte), chaque entrée de `decisions_needed` devient une carte de décision (décidée si elle a une réponse), et chaque tâche une carte de tâche. L'état de la tâche décide sa colonne, `depends_on` devient une relation, et ce qui est hors de la commande, comme la PR d'une autre commande, apparaît comme un blocage `prior card`. Le `summary`, `what`, `verify`, `layer`, `hold` (pourquoi elle attend) et `unblocked_by` (ce qui la libère) de la tâche apparaissent aussi sur sa carte. Une commande peut aussi avoir `plain` (les mots simples), `lane` et `goal_need`, et une tâche `plain` et `owner` (qui la fait ; `person` ou `사람` marque une tâche à vous).
- **Les enregistrements de décision** : les notes de décision que nomment le tableau et ses cartes deviennent des cartes décidées. Une décision remplacée reste comme `superseded` et est reliée à la nouvelle.
- **Les passations** : dans la dernière passation du projet, le blocker de chaque élément en cours devient un blocage. Si l'élément nomme une carte ou une tâche de commande, le blocage va sur cette carte ; sinon c'est un blocage de tout le tableau (`From handoffs`). Quand l'élément quitte la passation, le blocage part avec lui.

L'état d'une carte lue depuis une commande ou un enregistrement de décision n'existe que dans son fichier d'origine. Même si le vault a un fichier de carte pour la même carte, l'état suit la commande ou l'enregistrement de décision, et le fichier de carte n'ajoute que des éléments et des commentaires. Vous pouvez modifier les fichiers du vault directement dans un éditeur ; le hub les suit à la lecture suivante. Si un fichier ou une ligne ne peut pas être lu, le tableau s'ouvre avec le reste et affiche `n fichiers illisibles`. Ouvrez cette ligne pour voir chaque fichier et la raison. Une commande illisible y figure aussi, sur le tableau que nomme sa ligne `board`. Un tableau, une commande ou une carte écrits avant les groupes et les mots simples s'ouvrent tels quels, avec ces parties vides. Les fichiers sous `kb.never` du nœud KB ne sont montrés sur aucun écran ni à aucun agent.

### Comment les agents lisent et écrivent un tableau

Sur un hub qui a un dossier de documents (KB) ouvert, les agents lisent les tableaux avec l'outil `hub_board_read`. Par défaut, c'est un résumé court. La première lecture ne donne que les nombres, ce qui vous attend et les cartes bloquées ; ensuite, chaque lecture ne donne que les cartes qui ont changé depuis la précédente, une ligne chacune, et une seule ligne quand rien n'a changé. Dans la ligne des nombres, `blocked N (in turn T)`, N compte toutes les cartes bloquées et T celles d'entre elles qui attendent leur tour. La ligne d'une carte bloquée nomme par leur titre les cartes qu'elle attend et ajoute `frees when:` avec ce qui la libère. Pour lire une carte entière (avec ses relations, sa chaîne et ce qu'il faut libérer d'abord), l'agent donne `card` ; pour tout le tableau, `full`. Ainsi, après qu'une session a été vidée, un résumé suffit à l'agent pour retrouver les décisions et les blocages du tableau.

Les agents ajoutent des éléments ou des commentaires à une carte avec `hub_board_note`, et demandent une carte, une carte de décision, un déplacement, un blocage, une relation, une fin comme connaissance, un changement de mots simples ou du groupe d'une commande, ou un nouveau tableau avec `hub_board_propose`. Ce qui est écrit aussitôt et ce qui attend votre approbation est comme dans « Le terminal qui mène un tableau ». Un nouveau tableau attend toujours votre approbation, même quand c'est le terminal qui mène le tableau qui le demande. Un agent joint une maquette à une carte en donnant le tableau et la carte à `hub_artifact_publish`. Avec un élément, ils donnent un résumé d'une ligne (140 caractères au plus) et sa source (une PR, une décision ou un document) à part du texte complet, et le fichier de la carte garde les trois. Les anciens éléments sans résumé restent tels quels, et leur première phrase sert de résumé.

Dans un terminal, vous voyez la même chose : `hubctl board ls` liste les tableaux avec leurs nombres, `hubctl board read [<tableau>]` donne le résumé, `--card <id>` une carte et `--full` le tableau entier. `hubctl board decide|comment|move|new|end|close|pin|absorb|goal-need|lane|plain|mock` fait ce que font les écritures de l'écran, et `hubctl board mocks` liste les maquettes d'un tableau. Lire les tableaux demande la même permission que lire les sessions ; un autre hub connecté peut lire les tableaux de ce hub quand sa connexion autorise `Boards`, et ne peut pas encore les écrire.

## Jobs : lancer du travail selon un calendrier

Créez les tâches planifiées dans `Réglages › Pendant votre absence › Tâches planifiées`. Pour chaque ligne, choisissez quand (un calendrier ou un webhook) et, dans le champ does, ce qu'il faut faire.

- **envoyer du texte** — envoie un prompt à la session choisie. Si la cible est un agent par défaut qui n'a pas encore démarré, ce prompt le lance.
- **lancer un flux** — exécute un flux publié. Il apparaît dans Jobs de l'Overview comme `flow <nom>`, et y appuyer vous amène à ce flux dans l'écran Flows. La façon de dessiner et de publier un flux est décrite dans [Flux et partage de flux](flows.md). Cover ne répond aux étapes humaines d'un flux et aux approbations de publication que dans les limites décrites plus haut, et le reste vous attend : un flux qui doit aller jusqu'au bout pendant votre absence ne doit donc pas contenir d'étape humaine.

## Répondre aux propositions de continuation des terminaux

Une proposition de l'Inbox peut demander de poursuivre dans une nouvelle conversation la conversation pleine d'un terminal ([Terminaux](terminals.md)). Si HighFive est activé pour ce terminal, il décide tout de suite, ou après le délai avec lequel vous l'avez activé. `high` procède, `medium` demande au juge (si le juge dit non, HighFive vous le laisse, avec la raison), et `low` ou désactivé vous le laisse.

## Renouvellement des sessions et pause aux limites

Indépendamment de HighFive, le hub fait de lui-même deux choses pour toutes les sessions d'agent qu'il a lancées. Les seuils se modifient dans `Réglages › Agents et modèles › Continuité des sessions`.

- **Renouvellement.** Quand le contexte d'une session au repos dépasse 70 %, le hub lui fait écrire une note de passation, la relance dans une nouvelle conversation, et lui fait lire cette note pour continuer. La ligne de la session dans l'Overview porte `renewed` ou `writing handoff`.
- **Pause aux limites.** Quand, parmi les fenêtres d'utilisation, la fenêtre de 5 heures atteint 90 % ou la fenêtre hebdomadaire 95 %, le hub n'envoie plus, jusqu'à la réouverture de la fenêtre, les tours qui ne viennent pas d'une personne (tâches planifiées, étapes d'agent des flux, décisions de HighFive, renouvellements). Ce que vous envoyez vous-même n'est pas arrêté. Pendant la pause, l'Overview affiche une ligne `automatic turns paused until …`. Le remplissage de chaque fenêtre et l'heure de sa réinitialisation se voient dans `Réglages › Agents et modèles › Limites des comptes` et dans le chiffre en bas du panneau.

## Le modèle d'assistance

Dans `Réglages › Agents et modèles › Modèle d'aide`, choisissez le modèle qui rédige les brouillons (brouillons de flux, instructions de HighFive, Expliquer). Vous pouvez aussi ouvrir cette section avec `Modèles et modèle assistant…` sur la ligne LM Studio du panneau Terminals. C'est l'un des choix suivants : un modèle local sur la machine du hub (LM Studio, Ollama), un modèle d'un serveur SGLang de votre équipe dont vous avez indiqué l'adresse, un modèle de votre compte, ou aucun. L'adresse s'indique dans Serveurs de modèles, dans la même section. Le modèle d'assistance ne décide de rien, et il est distinct du juge de HighFive. Ce qui est envoyé à un modèle local reste sur cette machine, ce qui est envoyé à un modèle SGLang va à ce serveur, et ce qui est envoyé au modèle d'un compte sort à l'extérieur.
