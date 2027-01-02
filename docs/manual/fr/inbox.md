---
title: Inbox
description: L'Inbox où se rassemblent approbations, questions, travail reçu et notifications. Les quatre puces, comment lire une approbation, les décisions passées et ce que vous avez retiré.
---

# Inbox

Tout ce qui demande votre intervention arrive dans une seule **Inbox** : approbations, questions, propositions, travail · messages · fichiers · flux envoyés par d'autres hubs, notifications laissées par le hub. L'Inbox s'ouvre toujours sur ce qui est pour vous (**For you**) ; là, ce qui attend votre décision (**Waiting**) est tout en haut, et les avis qu'il suffit de lire (**Notices**) viennent en dessous. Ce que les sessions se sont transmis entre elles n'est pas supprimé, mais mis de côté derrière la puce **Agents**.

![Une approbation dans l'Inbox : l'agent d'un terminal veut exécuter une commande sur le nœud srv, avec Approve, Deny et Later.](/captures/guide/inbox.webp)

## Les quatre puces

| Puce | Ce qu'on y voit |
|---|---|
| **For you** | Les approbations, les questions, les propositions sur les documents, les notifications, et les réponses aux questions que vous avez envoyées avec `Send…` aux sessions d'un autre hub. Le nombre à côté est le nombre d'éléments qui attendent votre décision |
| **Agents** | Uniquement ce qui a circulé entre sessions. Les questions (`ask · waiting for an answer`), les réponses (`reply`), le travail confié et pas encore clos (`handoff · open`), et ce que vous avez envoyé depuis l'écran d'une autre session (`person · mention`, `person · direct`). Le travail ouvert, quand le hub sait jusqu'où il est allé, le dit à la place de `open` (voir plus bas) |
| **Decided** | Les approbations déjà décidées et ce qui s'est passé ensuite, les plus récentes d'abord |
| **Removed** | Les lignes que vous avez retirées de l'Inbox. Elles ne sont pas supprimées : elles restent ici et peuvent être rétablies |

La puce choisie n'est pas mémorisée. Si vous allez sur un autre écran et revenez, c'est de nouveau For you. Ce que vous tapez dans le champ de recherche du haut (filter…) parcourt à la fois For you et Agents.

## Ce qui attend et les avis

Le hub classe chaque ligne de l'Inbox dans l'une de deux catégories : ce qui vous **attend** (une approbation, une question, une demande de connexion, un travail à laisser entrer, un fichier envoyé par quelqu'un d'autre) ou un **avis** qu'il suffit de lire (l'avis de mise à jour, un avis de jeton ou de connexion, l'avis du déplacement du stockage, un fichier posé aussitôt depuis votre propre machine, la réponse à une question que vous avez envoyée, et des événements comme un nœud qui n'a pas pu se réveiller). For you les montre en deux groupes, **Waiting** et **Notices**.

- Il y a un seul nombre pour ce qui attend. C'est le nombre sur Inbox dans la barre d’icônes, et l'onglet Inbox, Needs you dans le Summary, le groupe Waiting, l'icône Inbox de la barre du haut du téléphone et le groupe d'un autre hub dans le panneau Inbox disent tous le même. Le hub le compte, donc chaque appareil affiche le même nombre.
- Ce que les sessions se sont transmis n'est pas compté. Le nombre de travaux ouverts figure à part dans `open handoffs` du Summary ; appuyez dessus pour ouvrir l'Inbox sur Agents.
- Une ligne d'avis n'a ni `Approve` ni `Deny`. `Seen` la marque seulement comme lue et ne change aucun nombre.
- Un avis de mise à jour où il reste quelque chose d'obligatoire (`must`) se place en haut de Notices, en gras, avec une pastille `must do`. Il n'est pas compté pour autant parmi ce qui attend.
- Parmi les avis que vous avez vus, chaque hub liste les 500 plus récents. `Tout afficher`, sous la liste, fait venir les plus anciens, et `Réduire` les replie. Rien n'est supprimé.
- Le Summary n'a qu'un seul bouton principal plein. Les avis sont une ligne discrète sous Needs you.
- Sur le téléphone, une bande au-dessus des écrans autres que Home montre la prochaine chose à faire. Elle se cache tant que cet élément est ouvert.
- Dans un terminal `hubctl inbox`, et pour un agent l'outil `hub_inbox_summary`, donnent le même nombre, avec les quelques éléments qui attendent depuis le plus longtemps et le nombre d'avis.

## Les lignes qui arrivent dans l'Inbox

La pastille au bout d'une ligne dit ce qu'est cette ligne.

| Pastille | Ce que c'est | Comment décider |
|---|---|---|
| `approval` | Un appel d'outil ou une commande d'un agent attend votre autorisation | `Approve`, `Deny`, `Later` |
| `question` | Une question posée par un agent ou par une étape de flux | Choisir ou écrire une réponse |
| `held` | Du travail envoyé par un autre hub à une session de ce hub attend qu'on le laisse entrer | `Let in` (vous pouvez modifier la session destinataire et le texte), `Refuse…` |
| `message` | Un message envoyé à la personne de ce hub par une session ou la personne d'un autre hub | `Done` (lu ; le travail de l'expéditeur se clôt), `Reply…`, `Hand to a terminal…` |
| `file` | Un fichier envoyé par un autre hub ([Envoyer des fichiers](files.md)) | `Accept`, `Decline`, `Later` |
| `flow` | Un flux partagé par un autre hub ([Flux et partage de flux](flows.md)) | `Accept` (confier la mise en place à un terminal, ou remplir vous-même avec Fill it in myself), `Decline`, `Later` |
| `skill` | Un changement de plugin · skill demandé par un agent ([Skills et plugins](skills.md)) | `Open in Changes`, `Decline`, `Later`. Il n'y a pas d'`Approve` |
| `handoff` | Une proposition de faire passer un terminal dont la conversation est pleine dans une nouvelle conversation ([Terminaux](terminals.md)) | `Hand off now`, `Not now`, `Later` |
| `connect` | Un autre hub demande une liaison ([Passations et liaison de hubs](handoffs.md)) | Vérifier les quatre chiffres, puis `allow` ou `deny` |

S'y ajoutent les propositions sur les documents, les approbations de publication de flux et les notifications du hub. Une fois décidée, la pastille devient le résultat (`received`, `applied`, `declined`, etc.). Une répartition du travail soumise par un terminal ne s'ouvre pas par une ligne de l'Inbox, mais par une notification et la palette de commandes ([Répartir le travail](work-split.md)). Vous pouvez annuler une proposition sur un document ou un tableau que Cover a appliquée (voir Décisions passées plus bas).

### L'avis de mise à jour

Après une mise à jour, le hub laisse un avis : `Quilt was updated: what changed and what to do`. Sa ligne dit les versions et combien de changements et de choses à faire, avec une marque `to do n` tant qu'il en reste. Ouvert, il a une partie par version (celles sautées aussi) : le nouveau, ce qui a changé, ce qui a été corrigé, et ce qu'il faut faire — l'obligatoire d'abord, chacun avec un bouton vers l'endroit où cela se fait (une section des réglages, ou l'Inbox) et `Done`. `Done` est gardé sur le hub, donc vos autres appareils le voient fait aussi ; quand tout est fait, la marque disparaît. Ce qui reste à faire ne compte pas dans le nombre de ce qui vous attend. `Seen` le marque comme lu.

## Lire une approbation et décider

La ligne d'une approbation dit quoi, qui et où. La ligne du haut est le quoi (la commande à exécuter sur un nœud, sinon l'outil et ses arguments), et celle du bas dit qui l'a demandé et où.

- `notes terminal on gpu-server` : l'agent du terminal ouvert dans le dossier notes veut exécuter une commande sur le nœud gpu-server.
- Le demandeur s'écrit `<dossier> terminal` pour un terminal, `node <nœud>` pour la session d’un nœud, et par son nom (`claude-1`) pour l'agent par défaut.

Choisissez une ligne : à droite s'affichent la commande entière, Why, Where, Asked by et jusqu'à quand elle attend (`waits until …`). Why dit d'abord, en mots simples, quel genre d'acte les règles d’approbation y voient (un déploiement, un push, une publication, une suppression), puis la raison donnée par l'agent. Where est le nœud, ou `<hub> · this machine` pour une action sur la machine du hub lui-même ; la session qui a demandé figure sous Asked by. Il y a trois boutons de décision. Tant que le hub ne répond pas, Approve et Deny sont désactivés, et une ligne sous Needs you dans Home le signale.

- **Approve** — autorise cet appel une fois. Une commande approuvée s'exécute exactement une fois.
- **Deny** — refuse. La note que vous écrivez dans le champ note en dessous est transmise à l'agent.
- **Later** — laisse la décision pour plus tard. Si personne ne répond avant l'heure fixée, le hub retire la demande.

Au clavier, J · K se déplacent entre les lignes, A approuve, D refuse et E retire. A et D n'agissent pas sur tous les types de lignes. Les demandes de liaison et les propositions de flux ne se décident qu'avec les boutons de leur ligne, une proposition de skill ne s'approuve pas avec A, et le travail envoyé par un autre hub entre avec la session et le texte choisis dans le détail : A n'agit donc pas dessus. Si vous n'êtes pas devant le Mac, faites la même chose sur le téléphone qui a reçu la notification ([Téléphone et appareils](phone.md)).

## Décisions passées : Decided

Quand vous appuyez sur **Decided**, le hub lit les approbations décidées dans son historique et les affiche, les plus récentes d'abord. Elles restent visibles même après un redémarrage du hub. Chaque ligne a trois parties.

1. Quoi : la commande, l'outil et ses arguments, ou la question.
2. Qui · où, et l'heure de la décision.
3. La décision (`approved`, `refused`, `withdrawn` …), qui a décidé et ce qui s'est passé ensuite.

Qui a décidé s'écrit `this machine` (la console ou hubctl de la machine où tourne le hub), le nom d'un appareil associé (par exemple un téléphone), `HighFive`, `policy`, `gate` ou `the hub` (personne n'a répondu et le hub a retiré la demande). Ce qui s'est passé est, si la commande s'est exécutée, son code de sortie et sa durée, comme `exit 0 · 0.4s`, et sinon `no result`.

Choisissez une ligne : tout s'affiche à droite, et `show output` déplie la fin de la sortie conservée par le hub. Le champ de recherche filtre aussi cette liste par nom de nœud, fragment de commande, dossier de terminal ou nom d'appareil. 50 éléments sont lus au départ, et `show more` en ajoute.

**Annuler ce que Cover a appliqué.** Quand Cover a appliqué une proposition sur un document ou un tableau, choisissez sa ligne dans Decided : à droite se trouve `Annuler`. Appuyez dessus et une confirmation est demandée : `Annuler` remet ce qu'il y avait avant, et `Le garder` laisse la modification. Si le fichier a changé depuis, rien n'est remis et la ligne le dit. Vous pouvez annuler depuis la console de ce hub, depuis un appareil associé ou avec `hubctl undo <id>` dans un terminal hors de Quilt ; un hub relié ne le peut pas. Les commandes exécutées, les fichiers qu'on a laissés entrer et les propositions que vous avez approuvées vous-même n'ont pas d'`Annuler` ici.

## Retirer et rétablir : Removed

Les lignes lues peuvent être retirées de l'Inbox. `Remove` à droite d'une ligne (touche E), ou `remove all past (n)` en haut, qui retire d'un coup les lignes lues et toutes les notifications (il demande d'abord s'il y en a de non vues). Vous pouvez aussi choisir plusieurs lignes avec `Select` et les retirer. Les lignes retirées restent dans **Removed**, où vous les choisissez pour les rétablir avec `bring back`. Une approbation qui attend encore votre décision ne peut pas être retirée : il faut d'abord décider. Une demande à laquelle le hub ne peut pas répondre (on n'y répond que dans l'application du fournisseur) peut être retirée sans être décidée.

## Quand il y a plusieurs hubs

Si vous avez des hubs reliés, un sélecteur de hub apparaît à côté du titre Inbox : `every hub`, le hub que vous regardez, et les hubs reliés. Avec every hub, chaque ligne indique de quel hub elle vient (`codex-1 in alpha`). Ainsi, même si deux machines ont une session du même nom, vous les distinguez.

## Envoyer : Send…

`Send…`, en haut, envoie directement depuis l'Inbox un message ou une question à une session. `Hand off work` dans le Summary ouvre le même panneau. La liste contient les sessions de ce hub et celles des hubs reliés, regroupées par hub.

Au départ, la liste ne montre que les lignes utilisables maintenant : les agents par défaut, les sessions des nœuds, les terminaux qui ont un sujet et sont attachés ou brièvement absents, les terminaux ouverts des hubs reliés et la personne d'un hub. Elle montre aussi les trois destinataires auxquels cet appareil a envoyé en dernier (même s'ils ne sont pas ouverts maintenant) et la ligne choisie. Le reste (des terminaux sans sujet ou fermés depuis des jours, par exemple) est laissé de côté, et une ligne à la fin de toute la liste dit combien il y en a et qu'ils apparaissent quand vous cherchez. Taper dans le champ de recherche cherche dans toutes les lignes, celles-là comprises. Les derniers destinataires ne sont mémorisés que sur cet appareil. La feuille Send du téléphone et les sélecteurs `Let in to` et `Hand to a terminal` d'une demande retenue utilisent la même liste.

- **`closed`.** Un terminal que la personne de ce hub n'a pas ouvert aux autres hubs. Seul son nom est visible, et ce que vous envoyez attend dans l'Inbox de ce hub jusqu'à ce que la personne de l'autre côté le laisse entrer. Dans la liste, un terminal `closed` fait partie des lignes repliées.
- **`<hub> — its person`.** Un message adressé non pas à une session mais à la personne de ce hub. Il attend dans son Inbox jusqu'à ce qu'elle le lise, y réponde ou le transmette à un terminal de son côté.
- **Lignes de même nom.** Quand deux lignes ou plus ont la même première ligne (un sujet ou un nom de dossier), la deuxième ligne de chacune se termine par l'agent et le moment où il a été vu pour la dernière fois (`Claude Code · il y a 3 j`), pour les distinguer.
- **Pièces jointes.** Vous pouvez joindre des fichiers à un message ([Envoyer des fichiers](files.md)).

La réponse à une question envoyée à un autre hub arrive dans For you ([Passations et liaison de hubs](handoffs.md)).

## Jusqu'où est allé le travail ouvert

Dans la puce Agents, le travail ouvert dit, quand le hub le sait, jusqu'où il est allé au lieu de `open`.

- Le travail parti vers une session d'un autre hub affiche l'un de ces textes :
  - `on its way to <hub>` : pas encore arrivé.
  - `waits for the person on <hub>` : attend que la personne de l'autre côté le laisse entrer. S'il attend parce que le terminal est fermé, la raison est ajoutée.
  - `let in on <hub>, not answered yet`.
  - `delivered, not answered yet`. Si la personne de l'autre côté travaille dans un autre terminal du même projet, ce terminal est aussi indiqué.
- Le travail parti vers un terminal de ce hub : `in its mailbox, not read yet`, `read, not answered yet`.

## Notifications

Tant que la console est ouverte, une notification système apparaît quand survient un événement que vous avez choisi. Ce qui est notifié se choisit dans `Réglages › Notifications` : quand un appel d'outil attend votre décision, quand un agent pose une question, quand un tour se termine ou échoue, quand quelque chose dans l'Inbox est pour vous (une réponse à ce que vous avez demandé, ce qu'on partage avec vous, un travail qui n'est pas arrivé), quand les agents se passent du travail ou se répondent (désactivé sauf si vous l'activez), quand un nœud se réveille ou se met en veille, l'activité de HighFive, et quand une session pleine se poursuit dans une nouvelle conversation ou que les tours automatiques se mettent en pause ou reprennent près d'une limite d'utilisation. Ces choix sont gardés pour chaque appareil. Un téléphone ou une console qui a enregistré ses choix quand une seule ligne couvrait tout le travail de l'Inbox les garde : si la ligne de ce qui est pour vous y est désactivée, activez-la vous-même. Vous ne recevez aucune notification pour l'écran que vous avez sous les yeux. Vous êtes aussi notifié des approbations et des questions des hubs reliés, avec le nom de ce hub devant le titre.
