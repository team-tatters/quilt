---
title: HighFive et Jobs
description: HighFive, qui répond à votre place aux approbations et aux questions pendant votre absence, les tableaux HighFive, qui montrent un objectif en cartes, Jobs, qui lance du travail selon un calendrier, et le renouvellement des sessions et la pause aux limites.
---

# HighFive et Jobs

**HighFive** répond pour vous aux approbations et aux questions pendant votre absence, pour que les sessions ne restent pas bloquées à attendre votre réponse. Il est désactivé au départ, et ne répond que dans la portée et avec la liberté que vous avez fixées, jusqu'à ce que vous le désactiviez ou que l'heure fixée arrive. Chacune de ses réponses est conservée avec sa raison. **Jobs**, dans la même partie While you're away, envoie un prompt à une session ou exécute un flux selon un calendrier. Les **tableaux** de HighFive déploient un objectif en cartes et montrent ce qui est décidé, ce qui attend votre décision, et ce qui est bloqué et pourquoi (section Tableaux plus bas).

## Activer HighFive

Ouvrez `<hub> settings › HighFive` (partie While you're away). Un appui long sur la ligne `Réponses à votre place` en bas du panneau Boards, ou son menu, et, quand il est activé, le bouton HighFive de la bande du bas ouvrent aussi cette section. Un simple appui sur cette ligne l'active ou le désactive.

![HighFive: scope, freedom et until, et le tableau de ce qui le retient en ce moment.](/captures/guide/highfive.webp)

Pour l'activer, vous réglez trois choses.

| Champ | Signification |
|---|---|
| `scope` | Des noms de sessions ou de nœuds, séparés par des virgules. Un nom de nœud couvre toutes les sessions de ce nœud. Vide, il couvre toutes les sessions |
| `freedom` | `low` : n'approuve rien (les demandes vous attendent). `medium` : pour chaque demande, le juge (un petit modèle) décide d'après la guidance que vous avez écrite, et ce que la guidance ne couvre pas n'est pas refusé : cela vous est laissé, que la demande vienne d'un terminal, d'une session lancée par le hub ou d'un nœud. Ce que la guidance interdit clairement est refusé sur-le-champ, avec la raison, y compris ce que Cover n'approuve jamais, comme une suppression ou un déploiement. Pour une question à laquelle vous pourriez répondre avec vos propres mots, quand aucun choix proposé ne convient, le juge peut aussi répondre avec ses propres mots ; cette réponse part comme si elle venait de vous, et ses mots restent dans l'historique. `high` : approuve toutes les demandes dans la portée |
| `until` | Une durée comme `8h` ou une heure comme `07:00`. Vide, jusqu'à ce que vous le désactiviez |

medium ne s'active que si vous avez écrit une guidance, et ne s'active pas si le hub n'a pas de juge. `turn on` et `turn off` enregistrent immédiatement.

**Set up HighFive…** est un assistant qui rédige un brouillon de guidance · scope · freedom. Le modèle d'assistance écrit des phrases à partir de vos propres mots (`Your words`) et, si vous le souhaitez, de l'historique de vos approbations et refus des 7 derniers jours (`Use my history`) ; chaque phrase indique d'où elle vient. Avant l'activation, le juge rejoue les demandes passées pour voir dans quelle mesure il s'accorde avec vos décisions. Cette vérification n'approuve rien.

## Ce qu'il ne fait pas, même activé

Quelle que soit la freedom, les éléments suivants ne reçoivent pas de réponse à votre place et vous attendent dans l'Inbox. La section `never decided for you` les affiche tels que le hub les indique.

- Les propositions (ce qui modifie quelque chose qui vous appartient) : propositions sur des documents, faire entrer ou non le travail envoyé par un autre hub, messages qui vous sont adressés depuis un autre hub.
- Les propositions d'installation · de mise à jour · de suppression de skills et de plugins ([Skills et plugins](skills.md)).
- La publication d'un flux, les commandes des étapes d'un flux, les flux partagés par un autre hub ([Flux et partage de flux](flows.md)). Les questions des étapes d'un flux ne reçoivent de réponse qu'à l'intérieur de la limite ci-dessous.
- Les demandes de liaison entre hubs.
- Les fichiers envoyés par un autre hub ([Envoyer des fichiers](files.md)).

Un appel que les règles d’approbation ont réglé sur deny est refusé directement dans le nœud et n'arrive même pas à HighFive.

## Quand il répond aux questions d'un flux et publie des commandes

Cover répond à une question d'un flux ou publie une commande en brouillon du tableau HighFive seulement quand Cover est activé, que la freedom n'est pas `low`, et que le modèle de jugement et vos consignes sont là. La limite a trois couches. Ce qui est sans risque, il le fait seul ; ce qu'on ne peut pas vérifier, il ne le fait que si vous l'avez confié une fois ; ce qui ne peut pas être annulé, il ne le fait pas, même confié. `<hub> settings › HighFive` en donne la liste sous `decided for you`.

**Questions d'un flux.** Dans l'exécution d'un flux publié, Cover choisit un seul des choix prévus et n'écrit rien.

- Seul : une étape qui ne faisait que lire et qui échoue est refaite une fois. Quand il y a deux choix ou plus, il prend celui qui n'a pas d'effet à l'extérieur.
- Seulement les étapes confiées : l'approbation avant d'écrire un résultat à l'extérieur, un choix dont on ne sait pas ce qui suit, et la dernière confirmation. Sur l'écran du flux, choisissez une étape humaine et appuyez sur `Hand to Cover` ; les commandes et adresses qui suivent s'affichent telles quelles, puis l'étape est confiée. Il n'est pas nécessaire de republier le flux, et si cette étape ou une étape suivante change dans une nouvelle version, la confiance est levée. Vous pouvez reprendre une étape confiée dans la liste de la même section.
- Jamais : une réponse qui mène à une étape irréversible, comme supprimer, déployer ou un force push, et une question sur ce que vous devez faire vous-même. Une question à un seul choix attend si vous ne l'avez pas confiée. Dans une exécution lancée par un webhook, une requête extérieure ou un agent, il ne donne pas de réponse confiée.

Une fois la réponse arrêtée, il ne la met pas en œuvre tout de suite mais attend 5 minutes. L'Inbox et le téléphone reçoivent « Cover répondra '…' à HH:MM » avec la raison, et si vous répondez avant, c'est votre réponse qui reste. Une exécution prend jusqu'à trois réponses, et la même étape jusqu'à deux. Si vous répondez autrement que Cover ou arrêtez cette exécution, Cover ne répond plus à ce flux avant que vous le réactiviez. Le journal d'exécution note Cover comme l'auteur de la réponse.

**Publier une commande.** Le terminal qui mène le tableau a remis le brouillon au hub (`hub_board_submit`), vous avez répondu à toutes les décisions sur lesquelles repose la commande, et il y a une tâche qui peut démarrer maintenant. La ligne du brouillon sur le tableau montre, une ligne à la fois, ce qui manque.

- Seul : une commande dont toutes les tâches sont dans le code et les documents du projet et ne touchent pas un dossier toujours en attente.
- Seulement les commandes confiées : mesurer ou installer sur un appareil réel, spécifications et maquettes, notes de décision, un coffre ou un autre dépôt, ou une commande où apparaissent comptes, droits ou suppression. Appuyez sur `Hand to Cover` sur la ligne du brouillon du tableau. Si le terminal qui mène le tableau change une tâche, la confiance est levée.
- Jamais : une commande qui touche au déploiement, aux versions, aux stores, à l'argent, aux dépôts et sites publics, aux clés, aux liaisons d'appareils et aux règles d'approbation, ou aux droits de Cover lui-même.

Les **dossiers toujours en attente** se fixent par projet, avec le chemin du dépôt, sous `decided for you`. Dans un projet sans liste, Cover ne publie pas seul. Cette liste et les confiances ne sont enregistrées que dans le hub ; un agent qui les écrit dans un fichier n'y change rien.

Les **nœuds toujours en attente** se fixent au même endroit, sous les dossiers de chaque projet : Cover ne publie jamais un ordre dont la tâche dit qu'il s'exécute sur l'un de ces nœuds. Choisissez un nœud dans la liste du hub et appuyez sur Ajouter. Seule la personne devant la console du hub lui-même peut le modifier.

Quand Cover publie, l'Inbox et le téléphone reçoivent « Cover a publié la commande '…' », et le terminal qui mène le tableau est prévenu 5 minutes plus tard. `Undo the publish` sur cette ligne, si personne n'y a encore touché, remet la commande en brouillon, publie et rouvre la carte repliée. Si le fichier de la commande a changé, qu'une tâche a démarré, qu'un partage du travail a été proposé ou que la carte repliée a changé, il n'annule pas et montre pourquoi. `Confirm` laisse la publication telle quelle et empêche de l'annuler. Un tableau a au plus une commande non terminée publiée par Cover, et trois en tout pendant une activation. Le partage du travail, les arbres de travail, la fusion, le déploiement et la publication de version vous reviennent toujours. La commande compte aussi comme terminée quand les terminaux qui en détiennent les tâches les déclarent terminées et que le fichier de la commande le dit ; l'Inbox vous le dit, il n'y a rien à appuyer, et on peut le reprendre avec `hubctl board cover-reopen`. Une session qui se termine sans son rapport laisse la commande ouverte, et l'Inbox le dit.

## Quand il se met en pause ou s'arrête de lui-même

- **Il se met en pause pendant que vous tapez dans ce terminal.** Seul le terminal où vous avez tapé dans les 2 dernières minutes attend ; utiliser la console ne l’arrête pas. Ce qu’il ne décide pas (ce qui ne peut pas être annulé, ou une question à laquelle vos consignes ne permettent pas de répondre), il le laisse sans le refuser : la demande reste ouverte tant que le hook du terminal attend, puis le terminal demande avec la raison à l’écran et une ligne reste dans l’Inbox.
- Pendant que le hub a suspendu les tours automatiques parce que la limite d'utilisation est presque atteinte, le juge se met aussi en pause.
- Il se désactive quand l'heure de `until` arrive.
- Une fois désactivé, il ne prend plus de nouvelles décisions. Un tour déjà approuvé et en cours d'exécution va jusqu'au bout.

Ce qui retient HighFive en ce moment s'affiche dans le tableau `what holds it right now`, ligne par ligne (switch, scope, freedom, approval rules, presence, until), avec `holding` ou `open`. Quand il est désactivé, le même tableau devient `what it would be bound by` et montre à l'avance ce qui le limiterait une fois activé.

## L'historique : runs

Dans `runs`, chaque activation tient sur une ligne : quand il a été activé et désactivé, la freedom, la portée, comment cela s'est terminé, et le nombre d'approbations et de refus. Appuyez sur une ligne pour voir chaque décision dans l'ordre chronologique : `approved` ou `refused`, l'outil, la session et la raison. Chaque décision crée aussi une ligne de notification dans l'Inbox, et dans Decided, celui qui a décidé est indiqué comme `HighFive`.

**Pour un seul travail : Task scopes.** Avant de confier un travail, appuyez sur `Explain`, puis sur `Add for this task` pour un appel que ce travail demandera : HighFive approuvera cet appel à votre place pendant ce travail seulement. Cela prend fin quand le travail se termine, quand l'heure fixée arrive (4 heures par défaut, 24 heures au plus), ou quand vous appuyez sur `End scope`. Chacun figure sur une ligne dans `<hub> settings › HighFive › Task scopes`.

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

**Une ligne n'est tracée que là où une carte ouverte bloque une autre carte ouverte**, et elle va toujours vers la droite. Une ligne pleine est un ordre écrit sur le tableau ; une ligne en tirets vers l'objectif veut dire que personne n'a encore décidé si l'objectif a besoin de ce groupe. Les blocages libérés, l'origine d'une carte et les cartes liées ne sont pas tracés ; vous les lisez quand vous choisissez la carte.

**Choisissez une carte** et seules les cartes avant et après elle restent nettes ; les autres pâlissent. Sous le parcours apparaissent les mots de la carte : `Why`, `Ce qui change`, `Ce qui est livré`, `Nécessite` (les cartes qu'elle attend, les libérées marquées, et d'où elle vient) et `Liés`, et `Open card` ouvre son tiroir. Au clavier, ← et → vont à la carte qu'elle attend et à la carte qu'elle bloque, et ↑ et ↓ à la carte précédente et à la suivante. Une carte sans mots simples montre `Pas encore de description` à côté de son titre d'origine ; rien n'est inventé pour elle.

Les **maquettes** viennent sous le parcours quand le tableau en a (voir « Maquettes et épingles » plus bas). **Orders not tied to the goal** liste les commandes qui n'appartiennent à aucun groupe, chacune avec son nom et une ligne. Une commande en brouillon ou qui peut démarrer maintenant a `Répartir le travail` ; une commande que le tableau nomme et qui n'a pas encore de fichier dit `Pas encore écrit` ; les autres disent combien de leurs tâches sont terminées.

**Historique** montre, jour par jour, les cartes terminées et les décisions que vous avez prises, quatre jours au début et davantage avec `More`. Les `n notes` d'un jour ouvrent les lignes du journal de flux de ce jour. Tout en bas, `Toutes les notes par jour` déplie tout le journal de flux avec ses filtres : ce qui vient d'une conversation, la recherche, les terminaux et les exécutants, le dépôt, les décisions, les commandes, la KB et les artefacts. Une ligne devenue carte ouvre cette carte ; `To a card` sur une ligne qui ne l'est pas devenue ouvre une nouvelle carte avec les mots de la ligne déjà remplis.

Sur un téléphone, À vous vient en premier (trois cartes, puis `+n`), et dessous chaque groupe va de haut en bas comme Now, Next et Then. L'ordre et les mots `Waits on` prennent la place des lignes.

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

**Lire une carte.** Colonnes et cartes se distinguent par la nuance, sans traits. On lit d'abord le titre, puis l'état, puis le type et le numéro. Seule la carte qui attend votre réponse a un fond bleu, avec `En attente d’une réponse`. Une carte retenue a une bordure en pointillés de la couleur d'alerte et indique la raison sous son titre. Une carte qui attend des cartes précédentes nomme le titre de celle qu'elle attend. Il y a six raisons de blocage : `prior card`, `decision on hold`, `subscription limit`, `outside integration`, `a person's task` et `conflict review`. Une tâche avec des conditions de fin montre aussi combien sont vérifiées.

**La carte d'une commande** contient ses tâches. Sous le nombre de tâches finies et une barre, elle montre jusqu'à deux tâches en cours ou retenues ; `Voir toutes les tâches` les déplie toutes et `Voir moins` les replie. Les lignes vers des tâches non affichées rejoignent la carte de la commande. Les cartes de recherche et de maquette absorbées par une commande se trouvent dedans, comme preuves. Celles terminées sans entrer dans une commande restent dans `Terminées hors d’un ordre`, en quatre groupes : `decided` (vers un registre de décision), `knowledge` (vers la base de connaissances ou un artefact), `folded` (abandonnée, avec la raison) et `passed on` (vers un autre tableau ou projet). Elles ne sont pas supprimées.

Un tableau fermé s'ouvre de la même façon, et son haut dit quand et comment il a été fermé. Quand un autre hub écrit le tableau, son nom s'affiche en haut et une écriture depuis ici est refusée.

### Choisir ce que montre une carte : View

`View` règle ce que montre la face d'une carte. Un changement se voit aussitôt sur les cartes, fenêtre ouverte.

![L'onglet Board avec la fenêtre du point d'interrogation ouverte : la carte en pointillés et les points, les six raisons de blocage et les cinq lignes de relation.](/captures/guide/board-marks.webp)

- Choisir en une fois : `None` (titre et état seulement), `Recommended` (jusqu'aux cartes qu'elle retient ; valeur initiale) et `All` (les huit).
- Les huit : nombre de cartes retenues, ce qui la libère, nombre de preuves, nombre de commentaires, qui poursuit après la réponse et si c'est lu, nombre de cartes absorbées, étiquettes des tâches d'un ordre et numéro de son ordre.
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

**Envoyez vos commentaires d'un coup.** Une nouvelle épingle, une modification et une réponse attendent comme `pas encore envoyé`, et vous pouvez encore les changer ou les supprimer. `Envoyer n commentaires` les envoie ensemble au terminal qui a fait la maquette, ou au terminal qui mène le tableau quand celui-là est fermé ; sans l'un ni l'autre, ils restent sur le tableau. Une ligne dit où ils sont allés. Une épingle avec des commentaires non envoyés vous demande de les envoyer avant de la fermer. Les épingles posées avant ce changement comptent comme envoyées. Les épingles posées depuis une ancienne app sans le bouton d'envoi se montrent aussitôt, comme avant, et ne vont à aucun terminal.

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

L'état d'une carte lue n'existe que dans son fichier d'origine. Même si le vault a un fichier de carte pour la même carte, l'état suit la commande ou l'enregistrement de décision, et le fichier de carte n'ajoute que des éléments et des commentaires. Vous pouvez modifier les fichiers du vault directement dans un éditeur ; le hub les suit à la lecture suivante. Si un fichier ou une ligne ne peut pas être lu, le tableau s'ouvre avec le reste et affiche `n fichiers illisibles`. Ouvrez cette ligne pour voir chaque fichier et la raison. Une commande illisible y figure aussi, sur le tableau que nomme sa ligne `board`. Un tableau, une commande ou une carte écrits avant les groupes et les mots simples s'ouvrent tels quels, avec ces parties vides. Les fichiers sous `kb.never` du nœud KB ne sont montrés sur aucun écran ni à aucun agent.

### Comment les agents lisent et écrivent un tableau

Sur un hub qui a un dossier de documents (KB) ouvert, les agents lisent les tableaux avec l'outil `hub_board_read`. Par défaut, c'est un résumé court. La première lecture ne donne que les nombres, ce qui vous attend et les cartes bloquées ; ensuite, chaque lecture ne donne que les cartes qui ont changé depuis la précédente, une ligne chacune, et une seule ligne quand rien n'a changé. Dans la ligne des nombres, `blocked N (in turn T)`, N compte toutes les cartes bloquées et T celles d'entre elles qui attendent leur tour. La ligne d'une carte bloquée nomme par leur titre les cartes qu'elle attend et ajoute `frees when:` avec ce qui la libère. Pour lire une carte entière (avec ses relations, sa chaîne et ce qu'il faut libérer d'abord), l'agent donne `card` ; pour tout le tableau, `full`. Ainsi, après qu'une session a été vidée, un résumé suffit à l'agent pour retrouver les décisions et les blocages du tableau.

Les agents ajoutent des éléments ou des commentaires à une carte avec `hub_board_note`, et demandent une carte, une carte de décision, un déplacement, un blocage, une relation, une fin comme connaissance, un changement de mots simples ou du groupe d'une commande, ou un nouveau tableau avec `hub_board_propose`. Ce qui est écrit aussitôt et ce qui attend votre approbation est comme dans « Le terminal qui mène un tableau ». Un nouveau tableau attend toujours votre approbation, même quand c'est le terminal qui mène le tableau qui le demande. Un agent joint une maquette à une carte en donnant le tableau et la carte à `hub_artifact_publish`. Avec un élément, ils donnent un résumé d'une ligne (140 caractères au plus) et sa source (une PR, une décision ou un document) à part du texte complet, et le fichier de la carte garde les trois. Les anciens éléments sans résumé restent tels quels, et leur première phrase sert de résumé.

Dans un terminal, vous voyez la même chose : `hubctl board ls` liste les tableaux avec leurs nombres, `hubctl board read [<tableau>]` donne le résumé, `--card <id>` une carte et `--full` le tableau entier. `hubctl board decide|comment|move|new|end|close|pin|absorb|goal-need|lane|plain|mock` fait ce que font les écritures de l'écran, et `hubctl board mocks` liste les maquettes d'un tableau. Lire les tableaux demande la même permission que lire les sessions ; un autre hub connecté ne peut pas encore lire ni écrire les tableaux de ce hub.

## Jobs : lancer du travail selon un calendrier

Créez les tâches planifiées dans `<hub> settings › Jobs`. Pour chaque ligne, choisissez quand (un calendrier ou un webhook) et, dans le champ does, ce qu'il faut faire.

- **send text** — envoie un prompt à la session choisie. Si la cible est un agent par défaut qui n'a pas encore démarré, ce prompt le lance.
- **run a flow** — exécute un flux publié. Il apparaît dans Jobs de l'Overview comme `flow <nom>`, et y appuyer vous amène à ce flux dans l'écran Flows. La façon de dessiner et de publier un flux est décrite dans [Flux et partage de flux](flows.md). HighFive ne répond ni aux étapes humaines d'un flux ni à l'approbation de sa publication : un flux qui doit aller jusqu'au bout pendant votre absence ne doit donc pas contenir d'étape humaine.

## Répondre aux propositions de continuation des terminaux

Si personne ne répond dans les 10 minutes (Wait for an answer, dans `<hub> settings › Terminal continuity`) à une proposition de l'Inbox de faire passer un terminal dont la conversation est pleine dans une nouvelle conversation ([Terminaux](terminals.md)), HighFive décide quand il est activé. `high` procède, `medium` demande au juge (en cas de refus, la décision vous revient, avec la raison), `low` et l'état désactivé vous la laissent.

## Renouvellement des sessions et pause aux limites

Indépendamment de HighFive, le hub fait de lui-même deux choses pour toutes les sessions d'agent qu'il a lancées. Les seuils se modifient dans `<hub> settings › Sessions` (partie Continuity).

- **Renouvellement.** Quand le contexte d'une session au repos dépasse 70 %, le hub lui fait écrire une note de passation, la relance dans une nouvelle conversation, et lui fait lire cette note pour continuer. La ligne de la session dans l'Overview porte `renewed` ou `writing handoff`.
- **Pause aux limites.** Quand, parmi les fenêtres d'utilisation, la fenêtre de 5 heures atteint 90 % ou la fenêtre hebdomadaire 95 %, le hub n'envoie plus, jusqu'à la réouverture de la fenêtre, les tours qui ne viennent pas d'une personne (tâches planifiées, étapes d'agent des flux, décisions de HighFive, renouvellements). Ce que vous envoyez vous-même n'est pas arrêté. Pendant la pause, l'Overview affiche une ligne `automatic turns paused until …`. Le remplissage de chaque fenêtre et l'heure de sa réinitialisation se voient dans Account limits de `<hub> settings › Account limits` et dans le chiffre en bas du panneau.

## Le modèle d'assistance

Dans `<hub> settings › Helper model` (dans la partie Accounts and models ; il s'ouvre aussi avec `Models and Helper Model…` sur la ligne LM Studio du panneau Terminals), choisissez le modèle qui rédige les brouillons (brouillons de flux, instructions de HighFive, Explain). C'est l'un des choix suivants : un modèle local sur la machine du hub (LM Studio, Ollama), un modèle d'un serveur SGLang de votre équipe dont vous avez indiqué l'adresse, un modèle de votre compte, ou aucun. L'adresse s'indique dans Model servers, dans la même section. Le modèle d'assistance ne décide de rien, et il est distinct du juge de HighFive. Ce qui est envoyé à un modèle local reste sur cette machine, ce qui est envoyé à un modèle SGLang va à ce serveur, et un modèle de votre compte l'envoie à l'extérieur.
