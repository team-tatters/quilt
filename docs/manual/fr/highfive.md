---
title: HighFive et Jobs
description: HighFive, qui répond à votre place aux approbations et aux questions pendant votre absence, les tableaux HighFive, qui montrent un objectif en cartes, Jobs, qui lance du travail selon un calendrier, et le renouvellement des sessions et la pause aux limites.
---

# HighFive et Jobs

**HighFive** répond pour vous aux approbations et aux questions pendant votre absence, pour que les sessions ne restent pas bloquées à attendre votre réponse. Il est désactivé au départ, et ne répond que dans la portée et avec la liberté que vous avez fixées, jusqu'à ce que vous le désactiviez ou que l'heure fixée arrive. Chacune de ses réponses est conservée avec sa raison. **Jobs**, dans la même partie While you're away, envoie un prompt à une session ou exécute un flux selon un calendrier. Les **tableaux** de HighFive déploient un objectif en cartes et montrent ce qui est décidé, ce qui attend votre décision, et ce qui est bloqué et pourquoi (section Tableaux plus bas).

## Activer HighFive

Ouvrez `<hub> settings › HighFive` (partie While you're away). Un appui long sur la ligne `Réponses à votre place` en bas du groupe HighFive de la barre latérale, ou son menu, et, quand il est activé, le bouton HighFive de la bande du bas ouvrent aussi cette section. Un simple appui sur cette ligne l'active ou le désactive.

![HighFive: scope, freedom et until, et le tableau de ce qui le retient en ce moment.](/captures/guide/highfive.webp)

Pour l'activer, vous réglez trois choses.

| Champ | Signification |
|---|---|
| `scope` | Des noms de sessions ou de nœuds, séparés par des virgules. Un nom de nœud couvre toutes les sessions de ce nœud. Vide, il couvre toutes les sessions |
| `freedom` | `low` : n'approuve rien (les demandes vous attendent). `medium` : pour chaque demande, le juge (un petit modèle) décide d'après la guidance que vous avez écrite, et refuse ce que la guidance ne couvre pas. Pour une question à laquelle vous pourriez répondre avec vos propres mots, quand aucun choix proposé ne convient, le juge peut aussi répondre avec ses propres mots ; cette réponse part comme si elle venait de vous, et ses mots restent dans l'historique. `high` : approuve toutes les demandes dans la portée |
| `until` | Une durée comme `8h` ou une heure comme `07:00`. Vide, jusqu'à ce que vous le désactiviez |

medium ne s'active que si vous avez écrit une guidance, et ne s'active pas si le hub n'a pas de juge. `turn on` et `turn off` enregistrent immédiatement.

**Set up HighFive…** est un assistant qui rédige un brouillon de guidance · scope · freedom. Le modèle d'assistance écrit des phrases à partir de vos propres mots (`Your words`) et, si vous le souhaitez, de l'historique de vos approbations et refus des 7 derniers jours (`Use my history`) ; chaque phrase indique d'où elle vient. Avant l'activation, le juge rejoue les demandes passées pour voir dans quelle mesure il s'accorde avec vos décisions. Cette vérification n'approuve rien.

## Ce qu'il ne fait pas, même activé

Quelle que soit la freedom, les éléments suivants ne reçoivent pas de réponse à votre place et vous attendent dans l'Inbox. La section `never decided for you` les affiche tels que le hub les indique.

- Les propositions (ce qui modifie quelque chose qui vous appartient) : propositions sur des documents, faire entrer ou non le travail envoyé par un autre hub, messages qui vous sont adressés depuis un autre hub.
- Les propositions d'installation · de mise à jour · de suppression de skills et de plugins ([Skills et plugins](skills.md)).
- La publication d'un flux, les questions et les commandes des étapes d'un flux, les flux partagés par un autre hub ([Flux et partage de flux](flows.md)).
- Les demandes de liaison entre hubs.
- Les fichiers envoyés par un autre hub ([Envoyer des fichiers](files.md)).

Un appel que les règles d’approbation ont réglé sur deny est refusé directement dans le nœud et n'arrive même pas à HighFive.

## Quand il se met en pause ou s'arrête de lui-même

- **Il se met en pause quand vous êtes à la console.** Si la fenêtre de la console est au premier plan et que vous l'avez touchée dans les 5 dernières minutes, le hub reporte la décision pendant 5 minutes après la dernière notification.
- Pendant que le hub a suspendu les tours automatiques parce que la limite d'utilisation est presque atteinte, le juge se met aussi en pause.
- Il se désactive quand l'heure de `until` arrive.
- Une fois désactivé, il ne prend plus de nouvelles décisions. Un tour déjà approuvé et en cours d'exécution va jusqu'au bout.

Ce qui retient HighFive en ce moment s'affiche dans le tableau `what holds it right now`, ligne par ligne (switch, scope, freedom, approval rules, presence, until), avec `holding` ou `open`. Quand il est désactivé, le même tableau devient `what it would be bound by` et montre à l'avance ce qui le limiterait une fois activé.

## L'historique : runs

Dans `runs`, chaque activation tient sur une ligne : quand il a été activé et désactivé, la freedom, la portée, comment cela s'est terminé, et le nombre d'approbations et de refus. Appuyez sur une ligne pour voir chaque décision dans l'ordre chronologique : `approved` ou `refused`, l'outil, la session et la raison. Chaque décision crée aussi une ligne de notification dans l'Inbox, et dans Decided, celui qui a décidé est indiqué comme `HighFive`.

**Pour un seul travail : Task scopes.** Avant de confier un travail, appuyez sur `Explain`, puis sur `Add for this task` pour un appel que ce travail demandera : HighFive approuvera cet appel à votre place pendant ce travail seulement. Cela prend fin quand le travail se termine, quand l'heure fixée arrive (4 heures par défaut, 24 heures au plus), ou quand vous appuyez sur `End scope`. Chacun figure sur une ligne dans `<hub> settings › HighFive › Task scopes`.

## Tableaux : un objectif en cartes

Un **tableau** déploie un objectif en cartes et montre sur un seul écran ce qui est décidé, ce qui attend votre décision, et ce qui est bloqué et pourquoi. Sur un tableau, vous répondez aux décisions, commentez, déplacez, créez et terminez des cartes, et fermez le tableau. Choisissez pour chaque tableau un **terminal qui le mène** : son agent tient les cartes en ordre et poursuit le travail, et ce terminal s'ouvre juste sous le tableau. La source d'un tableau, ce sont des fichiers du vault, et chaque changement est un fichier dans un commit (voir « D'où vient un tableau » plus bas).

Sur l'écran du tableau, les onglets, colonnes, boutons et noms d'état sont en anglais dans toutes les langues, comme sur les autres écrans ; le groupe HighFive de la barre latérale et le tiroir à côté d'un terminal s'affichent dans la langue de l'écran.

### Le groupe HighFive de la barre latérale

Appuyez sur `HighFive`, en haut du groupe, pour ouvrir la liste des tableaux, et sur le + à côté pour lancer un nouvel objectif. En dessous, une ligne par tableau ouvert. Chaque ligne porte le titre du tableau, le nombre de cartes qui attendent votre décision (`à décider n`), celui des cartes bloquées (`bloquées n`), les tâches terminées et une barre de progression ; un appui sur la ligne ouvre l'écran du tableau. Les tableaux fermés (terminés ou repliés) restent plus bas dans le repli `Tableaux fermés n`, avec leur date de fermeture, et ne sont pas supprimés. La ligne `Cover`, en bas du groupe, est l'interrupteur de Cover décrit plus haut. Sur un téléphone, le groupe a une ligne `All boards` et une ligne `Start a new goal`.

**Un nouvel objectif** commence quand vous écrivez l'objectif et l'envoyez à un terminal. L'agent de ce terminal propose un tableau, et le tableau est créé quand vous l'approuvez dans l'Inbox. Le terminal qui a proposé le tableau est le premier à le mener.

Pour que des tableaux apparaissent, le hub doit avoir un nœud KB local ouvert dont le vault contient `projects/<projet>/boards/<tableau>/board.md`. Les tableaux d'une KB empruntée n'apparaissent pas.

### La liste des tableaux

L'écran `Boards` montre chaque tableau ouvert sur une ligne. Les colonnes sont `Board` (le titre), `Lead · now` (le terminal qui le mène et ce qu'il fait maintenant), `Next` (la suite, en une ligne), `Decide`, `Blocked` et `Progress`. Les tableaux qu'aucun terminal ne mène (`no lead`) ou dont le terminal n'est pas connecté (`not connected`) viennent en premier, car rien n'y avance tant que vous n'en choisissez pas un. Une ligne ouvre son tableau ; les tableaux fermés sont dans le repli du bas, et `Start a new goal` est au pied. Sur un écran étroit, chaque tableau est une carte à part.

**Le nombre de bloquées ne compte que les vrais blocages.** Le nombre de bloquées de la barre latérale et de la liste, et `Blocked` en haut du tableau, comptent les cartes qu'une personne ou quelque chose d'extérieur doit libérer. Une carte qui attend seulement que les précédentes finissent n'est pas bloquée mais attend son tour ; elle est comptée à part dans `In turn`, en haut du tableau.

### L'écran du tableau

La première ligne du haut porte le titre et les nombres, `New card` et `Close the board`. Les nombres sont `Decide` (cartes qui attendent votre décision), `Blocked` (cartes qu'une personne ou quelque chose d'extérieur doit libérer), `In turn` (cartes qui attendent leur tour derrière d'autres), `From handoffs` (blocages lus dans les passations, seulement s'il y en a) et `Tasks` (terminées / toutes). `Problem`, `Scope` et `Done when` de l'objectif se déplient avec ▸. La deuxième ligne est le terminal qui mène le tableau (`Lead` ; voir « Le terminal qui mène un tableau » plus bas).

En dessous, sept colonnes.

| Colonne | Ce qu'elle contient |
|---|---|
| `Research` | Les cartes encore à l'étude |
| `Waiting on you` | Les cartes de décision qui attendent votre décision |
| `Decided` | Les décisions qui ont une réponse |
| `Mock` | Les cartes de maquette |
| `Order` | Les commandes et les tâches pas encore commencées |
| `Running · checking` | Les tâches en cours ou en revue |
| `Done` | Les commandes et tâches terminées — seules les commandes et les tâches arrivent dans cette colonne |

Une carte de commande montre ses tâches à l'intérieur, et les cartes de recherche et de maquette absorbées par une commande y entrent comme éléments repliés. Les cartes terminées sans passer par une commande restent sous les colonnes, dans `Cards ended outside an order`, en quatre groupes : `decided` (vers un enregistrement de décision), `knowledge` (vers la KB ou un artefact), `folded` (abandonnée, avec la raison) et `passed on` (vers un autre tableau ou projet). Les cartes terminées ne sont pas supprimées non plus, pour ne pas refaire la même recherche.

**Le blocage est à part de la colonne.** La face d'une carte bloquée montre pourquoi, par une marque et une ligne, et il y a six raisons : `prior card` (carte préalable), `decision on hold` (décision en attente), `subscription limit` (limite de l'abonnement), `outside integration` (intégration externe), `a person's task` (tâche d'une personne) et `conflict review` (revue de conflit). Une carte qui attend d'autres cartes nomme la première par son titre, `après <titre>`, ou `après <titre> et n de plus` s'il y en a plusieurs : vous voyez ce qui doit finir sans chercher de numéro de carte. En dessous, la ligne **`se libère quand`** dit ce qui libère la carte, avec les mots qui l'ont écrit : la condition du blocage, ou le `unblocked_by` de la tâche de la commande (par exemple « quand task-01 est fusionnée »). Elle est marquée à part pour ne pas se lire comme la raison.

Les onglets de l'écran sont `Board`, `Map`, `Flow`, `Plan` et `Report`.

- **Flow** montre le journal de flux du tableau jour par jour, dans l'ordre du temps : ce qui vient d'une conversation, la recherche, les terminaux et les exécutants, le dépôt (PR, fusions), les décisions, les commandes, la KB et les artefacts. Une ligne devenue carte ouvre cette carte quand on appuie dessus ; `To a card` sur une ligne qui ne l'est pas devenue ouvre une nouvelle carte avec les mots de la ligne déjà remplis. Les filtres du haut la réduisent aux lignes devenues cartes, à celles qui ne le sont pas, ou à une source. Le ruban de flux sous l'onglet Board montre le même journal : les points bleus sont devenus des cartes, les verts ont été décidés.
- **Plan** montre les commandes du tableau comme une proposition : pour chaque tâche, les jours qu'elle peut prendre et sur quelle base (les tâches terminées de la même couche ; avec moins de trois, toutes les tâches terminées, en disant que la fourchette est large), l'ordre des tâches selon `depends_on`, les arbres de travail qui pourraient tourner côte à côte (quatre au plus), les comptes à utiliser, le moins utilisé d'abord, les cartes liées à chaque commande, et les commandes suivantes que le tableau nomme sans fichier encore. Plan n'écrit rien et ne crée aucun arbre de travail. Le terminal qui mène le tableau peut écrire un fichier de commande en `status: draft` ; quand vous appuyez sur `Publish` pour cette commande et confirmez, son état passe de `draft` à `planned` (une ligne, un commit). La publication absorbe aussi dans la commande les cartes ouvertes de recherche, de fait, de maquette, de spécification et de correction qui lui sont liées, comme ses éléments repliés (rien n'est supprimé), et note l'estimation de Plan sur la carte de la commande : chaque carte fait un commit de plus, et la confirmation vous dit d'avance quelles cartes sont absorbées et que l'estimation est notée. Les cartes de décision ne sont pas absorbées. Une fois la commande terminée, la colonne `Estimate` de Plan montre l'estimation notée à la publication à côté des jours qu'elle a pris (de la date de la commande au jour où sa dernière tâche s'est terminée). Confier ses tâches aux exécutants est une étape à part, ensuite : `Ask the driving terminal to split` sur une commande publiée envoie au terminal qui mène le tableau un message lui demandant de proposer le partage du travail, et c'est vous qui lancez le partage.
- **Report** est un rapport qu'on lit sans demander : les nombres de `Now on this board`, ce qui attend votre décision, chaque carte bloquée avec sa raison et ce qui la libère, et les blocages écrits dans les passations qui ne désignent aucune carte.

Un tableau fermé s'ouvre de la même façon, et son haut dit quand et comment il a été fermé. Quand un autre hub écrit le tableau, son nom apparaît en haut, et une écriture depuis ici est refusée.

### Les cartes et les lignes de relation

Appuyez sur une carte et son tiroir s'ouvre à côté du tableau. On y trouve le type et l'état, d'où elle a été lue (`Read from`), `Now`, l'encadré du blocage (`Why`, `Since`, `Freed when`, `Who can free it`, `Meanwhile`), `Relations` (les cartes qui la bloquent, celles qu'elle bloque, les cartes liées et leur état — toutes les relations, y compris celles déjà libérées), `Chain to done` et `Free first`, les éléments dans l'ordre où ils se sont accumulés, les pièces jointes et les commentaires. La carte d'une tâche de commande montre aussi ce qu'il y a à faire (`To do`), comment le vérifier (`How to check`) et sa `Layer`.

**L'onglet Board ne dessine que les lignes qui bloquent encore.** Pointez une carte et, un instant après, ses lignes apparaissent ; appuyez pour les garder (sur un téléphone, seul l'appui les montre). Ce sont les cartes qui la bloquent et la chaîne avant elles (plus pâle à partir du deuxième maillon), les cartes qu'elle bloque et les cartes liées. Seule une ligne qui bloque porte un mot, `holds` ; les autres types se distinguent par leur couleur et la légende. Une relation déjà libérée (`freed`) n'est pas dessinée dans l'onglet Board : avec beaucoup de cartes terminées, les lignes libérées s'emmêlaient et devenaient difficiles à lire. Les relations libérées sont dans `Relations` de la carte et dans l'onglet Map.

**L'onglet Map** dessine toutes les relations de gauche à droite, dans l'ordre des colonnes (les libérées en gris). Une commande terminée se replie en un seul nœud et ne s'ouvre que lorsque la carte choisie est dedans. Les cartes terminées sont dans une bande en bas. Sur un téléphone, Map est une liste de haut en bas, les chaînes en attente d'abord.

### Écrire sur un tableau

Depuis le tiroir de la carte et le haut du tableau, vous pouvez :

- **Répondre à une décision.** Dans `Your answer` d'une carte de décision, choisissez une option (celle qu'un agent recommande porte `recommended`), ajoutez vos mots si vous voulez et appuyez sur `Answer`. La réponse va dans le fichier où se trouve la décision (la carte de décision du tableau, ou le `decisions_needed` de la commande), et la carte garde une ligne d'élément avec la réponse. L'enregistrement de décision (DEC) n'est pas écrit par le hub : c'est la session du projet qui l'écrit à partir de la réponse. Une carte répondue dit en une ligne qui la poursuit, et quand.
- **Commenter ou ajouter un élément.** `Comment`, ou `Add evidence` pour le garder comme élément. Ils s'ajoutent à la fin, donc ne sont pas refusés si quelqu'un a changé la carte entre-temps.
- **Déplacer ou terminer une carte.** Dans `Change the card`, `Move to` puis `Move`, ou `End as` puis `End`. Seules les colonnes et les fins que la carte accepte sont proposées. Seule une commande ou une tâche sans rien d'ouvert avant elle ni blocage propre peut aller dans `Done` ; des cartes comme les recherches et les maquettes ne vont jamais dans `Done` et ne se terminent que par l'une des fins.
- **Créer une carte.** `New card` en haut : choisissez `Kind`, `Column`, `Title`, `First evidence` et `Relation`, puis `Make the card`.
- **Fermer le tableau.** `Close the board`, puis `Close as done` ou `Fold the board` (replier demande une raison). Fermer comme terminé est refusé tant que des cartes restent ouvertes, et ces cartes sont nommées. Un tableau fermé se lit seulement.

Une carte lue depuis une commande ou un enregistrement de décision garde son état dans ce fichier : on ne peut pas la déplacer ni la terminer sur le tableau ; l'état d'une tâche de commande est écrit dans le fichier de la commande par la session qui la mène. Vous pouvez quand même répondre et commenter sur ces cartes. Si une carte a changé après que vous l'avez lue, l'écriture est refusée et `Read again` apparaît : relisez-la et recommencez sur ce qu'elle dit maintenant. Fusionner deux décisions en une, et diviser ou fusionner des tableaux, ne sont pas à l'écran ; utilisez `hubctl board` dans un terminal (`hubctl board help`).

Seul le hub d'origine du tableau (`home` dans `board.md`) l'écrit. Chaque changement est un fichier dans un commit, par `<personne>@<hub>`. Le hub ne fait que des commits ; l'envoi vers le dépôt distant est fait par la passation de la session.

### Épingles sur les maquettes

Quand une carte a une version d'artefact jointe, `Pins n` ouvre cette version. Passez d'une version à l'autre, posez une épingle sur un endroit avec `Place a pin` ou sur toute la version avec `Pin on the whole version`, et répondez dans le fil de chaque épingle avec `Reply`. `To a fix card` crée une carte pour corriger ce que dit l'épingle, et le fil garde un lien vers cette carte. Les épingles tiennent au contenu de la maquette : elles restent en place quand vous changez la largeur (1280, 768, 390) ou faites défiler. Seule la personne qui a posé une épingle peut la modifier ou la supprimer ; tout le monde peut faire `Close the pin` ou `Reopen`. Les épingles fermées sont pâlies et repliées sous `Closed pins n`.

### Le terminal qui mène un tableau

`Lead`, sur la deuxième ligne du haut du tableau, montre le nom du terminal qui le mène, son alias sur le hub (appuyez pour le copier), un point d'état et ce qu'il fait maintenant, en une ligne. `Change ▾` (`Pick ▾` s'il n'y en a aucun) choisit l'un des terminaux ouverts, et `Open terminal` l'ouvre. Un terminal non connecté reste en haut de la liste comme `not connected`. Si aucun terminal ouvert ne convient, choisissez `Folder` et `Agent` sous `Or open one here`, dans la même fenêtre, et appuyez sur `Open and lead` : le hub ouvre un terminal avec cet agent et, dès que l'agent se connecte au hub, ce terminal mène le tableau, sa première ligne lui demandant de lire le tableau. Le choix est gardé dans `board.md` comme `lead:`.

C'est le hub qui décide ce que le terminal qui mène le tableau peut faire ou non.

- Quand son agent crée une carte, soulève une carte de décision, déplace une carte, ajoute un blocage ou une relation, ou termine une carte comme connaissance, c'est écrit sur le tableau aussitôt, par `highfive`. Quand l'agent d'un autre terminal demande la même chose, cela attend votre approbation dans l'Inbox. Tout agent peut ajouter des éléments et des commentaires sans approbation.
- Répondre à une décision, fusionner des décisions, replier ou passer une carte, publier une commande, changer l'état d'une tâche, lancer le partage du travail, fusionner du code, fermer le tableau, passer à un autre compte du même agent, déployer et choisir le terminal qui mène le tableau vous reviennent, et le hub les refuse qui que ce soit qui les demande. Si c'est le terminal qui mène le tableau qui l'a demandé, le hub soulève une carte de décision « … — for the person » (« … — 사람이 할 일 » quand la langue du hub est le coréen) dans `Waiting on you`, et n'en soulève pas d'autre tant que la même est ouverte. Répondre à une décision ne soulève pas de carte : cette carte de décision vous attend déjà. Si c'est l'agent d'un autre terminal qui l'a demandé, rien n'est écrit.
- Quand une carte de décision que vous n'avez pas créée (soulevée par le terminal qui mène le tableau, une proposition que vous avez approuvée, ou une carte « for the person » du hub) arrive dans `Waiting on you`, vous recevez un avis dans l'Inbox et une notification push sur le téléphone pour cette carte, une fois. Quand vous y répondez, ou que la carte se termine ou quitte la colonne, l'avis se ferme. Les décisions lues depuis une commande ne sont pas signalées : c'est la session qui mène la commande qui les pose.
- Quand le compte du terminal qui mène le tableau atteint sa limite d'utilisation, le hub pose un blocage `subscription limit` sur la carte que menait ce terminal (sur une carte lue depuis une commande, une ligne d'élément à la place) et soulève, une fois par tableau, une carte de décision demandant s'il faut confier le travail à un autre agent. Quand la limite se libère, le blocage s'en va. Si vous avez activé `Passer à un autre agent` dans les réglages des comptes, le hub confie plutôt le travail à un autre agent avec un passage de relais : au lieu d'un blocage, les cartes reçoivent une ligne d'élément qui dit où le travail est allé, et le terminal qui mène le tableau devient la session qui l'a repris. Le hub ne passe jamais de lui-même à un autre compte du même agent.

**Ce que vous écrivez parvient au terminal qui mène le tableau.** Quand vous répondez à une décision, commentez, déplacez une carte ou publiez une commande, le hub dépose une ligne dans la boîte aux lettres du hub de ce terminal. La carte montre l'état de cette ligne : `Sent to <terminal> · not seen yet`, `Seen by <terminal> HH:MM` ou `Sent to <terminal> · not connected`. « Seen » veut dire que l'agent du terminal a pris la ligne dans sa boîte, pas qu'une personne a regardé le terminal. Si la ligne n'est pas vue dans les 10 minutes, si le terminal n'est pas connecté ou si le tableau n'en a aucun, vous recevez un avis dans l'Inbox et une notification push ; si elle est vue plus tard, cet avis se ferme. Une nouvelle carte et une épingle ne sont pas envoyées : le terminal les voit à sa prochaine lecture du tableau.

### Le terminal sous le tableau

Sur un ordinateur ou une tablette, un panneau de terminal se trouve sous les colonnes. Il montre le terminal qui mène le tableau (`Lead terminal`) et le suit quand vous en choisissez un autre. `Pick another ▾` montre un autre terminal pour un moment ; le terminal qui mène le tableau ne change pas. `Hide` et `Show` le replient et le déplient, et faire glisser son bord supérieur change sa hauteur. S'il est ouvert et sa hauteur sont gardés pour chaque tableau sur cet appareil, et un tableau mené par un terminal l'ouvre la première fois. Quand aucun terminal ne mène le tableau, qu'il n'est pas connecté ou qu'il tourne dans un terminal que cet écran ne peut pas montrer, le panneau dit pourquoi en une ligne et liste les terminaux ouverts à montrer (`Show`).

Sur un téléphone (720 de large ou moins), une seule puce de terminal se trouve sous le tableau ; appuyez dessus pour ouvrir le terminal dans une feuille de 85 % de la hauteur de l'écran. Faites-la glisser vers le bas, appuyez sur `Close`, revenez en arrière ou appuyez sur Échap pour la fermer.

### Les tableaux à côté d'un terminal

L'en-tête d'un terminal porte une puce, `À décider n`, tant que des cartes attendent votre décision. Sur un ordinateur, la puce ouvre et ferme un tiroir à droite du terminal. Le tiroir ne dispute pas la place aux volets divisés. Sur un téléphone, la même puce ouvre une feuille par le bas. Le tiroir montre, pour chaque tableau, les cartes qui attendent votre décision et les premiers blocages ; appuyez sur l'une pour ouvrir cette carte sur l'écran du tableau. Le hub ne dit pas encore quels tableaux chaque terminal a lus, donc le tiroir montre tous les tableaux ouverts.

### D'où vient un tableau

La source d'un tableau, ce sont des fichiers du vault ; le hub les lit et les indexe dans quilt.db. Les écrans et les agents lisent l'index, et quand un fichier change, la lecture suivante ne relit que ce qui a changé. Le hub examine les fichiers à chaque lecture, après chaque écriture, et toutes les 2 minutes même si personne ne demande.

- **Le dossier du tableau** `projects/<projet>/boards/<tableau>/` : la carte de l'objectif `board.md` (avec le terminal qui le mène, `lead`, et le hub d'origine, `home`), un fichier par carte dans `cards/<id>.md`, et un journal de flux par jour dans `flow/<date>.jsonl`. Un journal de flux a un évènement par ligne, ses mots dans `text`. Une ligne sans `text` n'est pas montrée comme une entrée vide : elle est signalée comme une ligne illisible.
- **Les cartes lues depuis les commandes** : dans le `_order.yaml` des commandes que liste `board.md` (ou que désigne une carte), chaque entrée de `decisions_needed` devient une carte de décision (décidée si elle a une réponse), et chaque tâche une carte de tâche. L'état de la tâche décide sa colonne, `depends_on` devient une relation, et ce qui est hors de la commande, comme la PR d'une autre commande, apparaît comme un blocage `prior card`. Le `summary`, `what`, `verify`, `layer`, `hold` (pourquoi elle attend) et `unblocked_by` (ce qui la libère) de la tâche apparaissent aussi sur sa carte.
- **Les enregistrements de décision** : les notes de décision que nomment le tableau et ses cartes deviennent des cartes décidées. Une décision remplacée reste comme `superseded` et est reliée à la nouvelle.
- **Les passations** : dans la dernière passation du projet, le blocker de chaque élément en cours devient un blocage. Si l'élément nomme une carte ou une tâche de commande, le blocage va sur cette carte ; sinon c'est un blocage de tout le tableau (`From handoffs`). Quand l'élément quitte la passation, le blocage part avec lui.

L'état d'une carte lue n'existe que dans son fichier d'origine. Même si le vault a un fichier de carte pour la même carte, l'état suit la commande ou l'enregistrement de décision, et le fichier de carte n'ajoute que des éléments et des commentaires. Vous pouvez modifier les fichiers du vault directement dans un éditeur ; le hub les suit à la lecture suivante. Si un fichier ou une ligne ne peut pas être lu, le tableau s'ouvre avec le reste et affiche `n fichiers illisibles`. Les fichiers sous `kb.never` du nœud KB ne sont montrés sur aucun écran ni à aucun agent.

### Comment les agents lisent et écrivent un tableau

Sur un hub qui a un nœud KB ouvert, les agents lisent les tableaux avec l'outil `hub_board_read`. Par défaut, c'est un résumé court. La première lecture ne donne que les nombres, les cartes qui attendent votre décision et les cartes bloquées ; ensuite, chaque lecture ne donne que les cartes qui ont changé depuis la précédente, une ligne chacune, et une seule ligne quand rien n'a changé. Dans la ligne des nombres, `blocked N (in turn T)`, N compte toutes les cartes bloquées et T celles d'entre elles qui attendent leur tour. La ligne d'une carte bloquée nomme par leur titre les cartes qu'elle attend et ajoute `frees when:` avec ce qui la libère. Pour lire une carte entière (avec ses relations, sa chaîne et ce qu'il faut libérer d'abord), l'agent donne `card` ; pour tout le tableau, `full`. Ainsi, après qu'une session a été vidée, un résumé suffit à l'agent pour retrouver les décisions et les blocages du tableau.

Les agents ajoutent des éléments ou des commentaires à une carte avec `hub_board_note`, et demandent une carte, une carte de décision, un déplacement, un blocage, une relation, une fin comme connaissance ou un nouveau tableau avec `hub_board_propose`. Ce qui est écrit aussitôt et ce qui attend votre approbation est comme dans « Le terminal qui mène un tableau ». Un nouveau tableau attend toujours votre approbation, même quand c'est le terminal qui mène le tableau qui le demande.

Dans un terminal, vous voyez la même chose : `hubctl board ls` liste les tableaux avec leurs nombres, `hubctl board read [<tableau>]` donne le résumé, `--card <id>` une carte et `--full` le tableau entier. `hubctl board decide|comment|move|new|end|close|pin|absorb` fait ce que font les écritures de l'écran. Lire les tableaux demande la même permission que lire les sessions ; un autre hub connecté ne peut pas encore lire ni écrire les tableaux de ce hub.

## Jobs : lancer du travail selon un calendrier

Créez les tâches planifiées dans `<hub> settings › Jobs`. Pour chaque ligne, choisissez quand (un calendrier ou un webhook) et, dans le champ does, ce qu'il faut faire.

- **send text** — envoie un prompt à la session choisie. Si la cible est un agent par défaut qui n'a pas encore démarré, ce prompt le lance.
- **run a flow** — exécute un flux publié. Il apparaît dans Jobs de l'Overview comme `flow <nom>`, et y appuyer vous amène à ce flux dans l'écran Flows. La façon de dessiner et de publier un flux est décrite dans [Flux et partage de flux](flows.md). HighFive ne répond ni aux étapes humaines d'un flux ni à l'approbation de sa publication : un flux qui doit aller jusqu'au bout pendant votre absence ne doit donc pas contenir d'étape humaine.

## Répondre aux propositions de continuation des terminaux

Si personne ne répond dans les 10 minutes (Wait for an answer, dans `<hub> settings › Terminal continuity`) à une proposition de l'Inbox de faire passer un terminal dont la conversation est pleine dans une nouvelle conversation ([Terminaux](terminals.md)), HighFive décide quand il est activé. `high` procède, `medium` demande au juge (en cas de refus, la décision vous revient, avec la raison), `low` et l'état désactivé vous la laissent. Tant que vous êtes devant la console, ce compte à rebours s'arrête.

## Renouvellement des sessions et pause aux limites

Indépendamment de HighFive, le hub fait de lui-même deux choses pour toutes les sessions d'agent qu'il a lancées. Les seuils se modifient dans `<hub> settings › Sessions` (partie Continuity).

- **Renouvellement.** Quand le contexte d'une session au repos dépasse 70 %, le hub lui fait écrire une note de passation, la relance dans une nouvelle conversation, et lui fait lire cette note pour continuer. La ligne de la session dans l'Overview porte `renewed` ou `writing handoff`.
- **Pause aux limites.** Quand, parmi les fenêtres d'utilisation, la fenêtre de 5 heures atteint 90 % ou la fenêtre hebdomadaire 95 %, le hub n'envoie plus, jusqu'à la réouverture de la fenêtre, les tours qui ne viennent pas d'une personne (tâches planifiées, étapes d'agent des flux, décisions de HighFive, renouvellements). Ce que vous envoyez vous-même n'est pas arrêté. Pendant la pause, l'Overview affiche une ligne `automatic turns paused until …`. Le remplissage de chaque fenêtre et l'heure de sa réinitialisation se voient dans Account limits de `<hub> settings › Account limits` et dans le chiffre en bas de la barre latérale.

## Le modèle d'assistance

Dans `<hub> settings › Helper model` (dans la partie Accounts and models ; il s'ouvre aussi avec `Models and Helper Model…` sur la ligne LM Studio de la barre latérale), choisissez le modèle qui rédige les brouillons (brouillons de flux, instructions de HighFive, Explain). C'est l'un des choix suivants : un modèle local sur la machine du hub (LM Studio, Ollama), un modèle d'un serveur SGLang de votre équipe dont vous avez indiqué l'adresse, un modèle de votre compte, ou aucun. L'adresse s'indique dans Model servers, dans la même section. Le modèle d'assistance ne décide de rien, et il est distinct du juge de HighFive. Ce qui est envoyé à un modèle local reste sur cette machine, ce qui est envoyé à un modèle SGLang va à ce serveur, et un modèle de votre compte l'envoie à l'extérieur.
