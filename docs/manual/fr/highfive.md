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

Un **tableau** déploie un objectif en cartes et montre sur un seul écran ce qui est décidé, ce qui attend votre décision, et ce qui est bloqué et pourquoi. Cette édition ne fait que lire. Le tableau est lu depuis son dossier dans le vault et depuis les commandes, les enregistrements de décision et les passations qu'il désigne, et le hub n'écrit rien dans le vault. Répondre à une décision depuis une carte, commenter, déplacer des cartes entre colonnes et fermer un tableau arrivent dans l'édition suivante (l'édition d'écriture).

### Le groupe HighFive de la barre latérale

En haut du groupe HighFive de la barre latérale se trouve le sélecteur de mode. **Mener**, où HighFive prend un objectif avec vous et le mène jusqu'au bout, est verrouillé et marqué `prochaine édition`. **Répondre pour vous** est le HighFive d'aujourd'hui décrit plus haut, qui répond à votre place pendant votre absence ; la ligne `Réponses à votre place` en bas du groupe est son interrupteur (un appui l'active ou le désactive ; un appui long, ou son menu, ouvre les réglages).

Entre les deux, chaque tableau ouvert a sa ligne. Chaque ligne porte le titre du tableau, le nombre de cartes qui attendent votre décision (`à décider n`), le nombre de cartes bloquées (`bloquées n`), les commandes et tâches terminées et une barre de progression. Un appui sur la ligne ouvre l'écran du tableau. Les tableaux fermés (terminés ou repliés) restent plus bas, dans le repli `Tableaux fermés n`, avec leur date de fermeture, et ne sont pas supprimés.

Pour que des tableaux apparaissent, le hub doit avoir un nœud KB local ouvert dont le vault contient `projects/<projet>/boards/<tableau>/board.md`. Les tableaux d'une KB empruntée n'apparaissent pas.

### L'écran du tableau

En tête se trouve la carte de l'objectif : `Problème`, `Portée`, `Terminé quand` et les chiffres actuels. En dessous, sept colonnes.

| Colonne | Ce qui s'y trouve |
|---|---|
| `Recherche` | Les cartes encore à l'étude |
| `Vous attendent` | Les cartes de décision qui attendent votre décision |
| `Décidé` | Les décisions qui ont une réponse |
| `Maquette` | Les cartes de maquette |
| `Ordre` | Les commandes et les tâches pas encore commencées |
| `En cours · vérification` | Les tâches en cours ou en revue |
| `Terminé` | Les commandes et tâches terminées — seules les commandes et les tâches arrivent dans cette colonne |

Une carte de commande montre ses tâches à l'intérieur, et les cartes de recherche et de maquette absorbées par une commande y entrent comme éléments repliés. Les cartes terminées sans passer par une commande restent sous les colonnes, dans `Cartes terminées hors d'un ordre`, en quatre groupes : `décidé` (vers un enregistrement de décision), `connaissance` (vers la KB ou un artefact), `replié` (abandonné, avec la raison) et `transmis` (vers un autre tableau ou projet). Les cartes terminées ne sont pas supprimées non plus, pour ne pas refaire la même recherche.

**Un blocage est distinct de la colonne.** La face d'une carte bloquée montre la raison par une marque et une ligne, et il y a six raisons : `carte préalable`, `décision en attente`, `limite d'abonnement`, `intégration externe`, `tâche d'une personne` et `revue après conflit`.

Appuyez sur une carte et sa fiche s'ouvre à côté du tableau. Elle montre l'état et le type, d'où elle a été lue, `Maintenant`, l'encadré du blocage (`Pourquoi`, `Depuis`, `Libérée quand`, `Qui peut la libérer`, `En attendant`), les `Relations` (les cartes qui la bloquent, celles qu'elle bloque, les cartes liées et leurs états), `Chaîne jusqu'à terminé` et `À libérer d'abord`, les éléments dans l'ordre où ils se sont accumulés, les pièces jointes (les versions d'artefact en cartes d'aperçu plutôt que l'original) et les commentaires. Choisir une carte met aussi en évidence, sur le tableau, les cartes qui la bloquent et celles qu'elle bloque.

Une tâche dont des cartes préalables sont encore ouvertes ne peut pas passer à terminé, et des cartes comme la recherche ou les maquettes ne se terminent que par les voies ci-dessus, jamais dans la colonne terminé. Le hub tient ces règles ; dans cette édition le tableau ne fait que les montrer (déplacer des cartes relève de l'édition d'écriture).

Les onglets de l'écran sont `Board`, `Flow` et `Report`.

- **Flow** montre le journal de flux du tableau jour par jour, dans l'ordre du temps : ce qui vient d'une conversation, de la recherche, des terminaux et des exécutants, du dépôt (PR, fusions), des décisions, des commandes, de la KB et des artefacts. Une ligne devenue carte ouvre cette carte quand on appuie dessus ; `En carte`, sur une ligne qui ne l'est pas devenue, fonctionne dans l'édition d'écriture. Les filtres en haut ne gardent que les lignes devenues cartes, celles qui ne le sont pas, ou une source. Le ruban de flux sous l'onglet Board montre le même journal : les points bleus sont devenus des cartes, les verts ont été décidés.
- **Report** est un rapport à lire sans avoir à demander : les chiffres de `Maintenant sur ce tableau`, ce qui attend votre décision, chaque carte bloquée avec la raison et ce qui la libère, et les blocages écrits dans les passations qui ne désignent aucune carte.

Un tableau fermé s'ouvre de la même façon, et sa tête dit quand et comment il a été fermé.

### Les tableaux à côté d'un terminal

La tête d'un terminal porte une puce `Tableaux`, avec un nombre quand des cartes attendent votre décision. Sur ordinateur, la puce ouvre et ferme un tiroir à droite du terminal. Le tiroir ne dispute pas la place aux panneaux divisés. Sur téléphone, la même puce ouvre une feuille depuis le bas.

Le tiroir montre, pour chaque tableau, les cartes qui attendent votre décision et les premiers blocages ; un appui ouvre cette carte sur l'écran du tableau. Un terminal n'est lié à aucun tableau. Dans cette édition le hub ne dit pas encore quels tableaux chaque terminal a lus, donc le tiroir montre tous les tableaux ouverts. La liste `Cartes de ce terminal` sera remplie dans l'édition d'écriture.

### D'où vient un tableau

La vérité d'un tableau, ce sont des fichiers du vault ; le hub les lit et les indexe dans quilt.db. Les écrans et les agents lisent l'index, et quand un fichier change, la lecture suivante ne relit que ce qui a changé. Le hub regarde les fichiers à chaque lecture, et toutes les 2 minutes quand personne ne demande.

- **Le dossier du tableau** `projects/<projet>/boards/<tableau>/` : la carte de l'objectif `board.md`, un fichier par carte dans `cards/<id>.md` et un journal de flux par jour dans `flow/<date>.jsonl`.
- **Cartes lues depuis les commandes** : dans le `_order.yaml` des commandes que liste `board.md` (ou qu'une carte désigne), chaque entrée de `decisions_needed` devient une carte de décision (décidée si elle a une réponse) et chaque tâche une carte de tâche. Le statut de la tâche décide de sa colonne, `depends_on` devient une relation, et ce qui est hors de la commande, comme la PR d'une autre commande, apparaît comme un blocage `carte préalable`.
- **Enregistrements de décision** : les notes de décision que nomment le tableau et ses cartes deviennent des cartes décidées. Une décision remplacée reste comme `remplacé` et est liée à la nouvelle.
- **Passations** : dans la passation la plus récente du projet, le blocker de chaque élément en cours devient un blocage. Si l'élément nomme une carte ou une tâche d'une commande, le blocage va sur cette carte ; sinon c'est un blocage de tout le tableau. Quand l'élément quitte la passation, le blocage disparaît aussi.

L'état d'une carte lue n'existe que dans son fichier d'origine. Même si le vault a un fichier de carte pour la même carte, l'état suit la commande ou l'enregistrement de décision, et le fichier de carte n'ajoute que des éléments et des commentaires. Vous pouvez modifier directement les fichiers du vault dans un éditeur ; le hub les suit à la lecture suivante. Si un fichier ne peut pas être lu, le tableau s'ouvre avec le reste et affiche `n fichiers illisibles`. Les fichiers sous le `kb.never` du nœud KB ne sont montrés sur aucun écran ni à aucun agent.

### Comment les agents lisent un tableau

Sur un hub qui a un nœud KB ouvert, les agents lisent les tableaux avec l'outil `hub_board_read`. Par défaut il donne un résumé court. La première lecture ne donne que les chiffres, les cartes qui attendent votre décision et les cartes bloquées ; ensuite, chaque lecture ne donne que les cartes qui ont changé depuis la précédente, une ligne chacune, et une seule ligne quand rien n'a changé. Pour lire une carte entière (avec ses relations, sa chaîne et ce qu'il faut libérer d'abord), l'agent passe `card` ; pour tout le tableau, `full`. Ainsi, après qu'une session a été vidée, un seul résumé suffit à l'agent pour retrouver les décisions et les blocages du tableau.

Vous voyez la même chose dans un terminal : `hubctl board ls` liste les tableaux avec leurs chiffres, `hubctl board read [<tableau>]` donne le résumé, `--card <id>` une carte et `--full` tout le tableau. Lire les tableaux demande la même permission que lire les sessions ; un autre hub connecté ne peut pas encore lire les tableaux de ce hub (cela vient avec l'édition d'écriture).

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
