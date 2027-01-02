---
title: Flux et partage de flux
description: "Les flux (Beta), qui relient sous forme d’étapes des agents · des personnes · du code · des commandes · des requêtes. Comment les dessiner, les essayer, les publier et les exécuter, et comment partager et recevoir des flux avec des hubs reliés."
---

# Flux et partage de flux

Un **flux** (Beta) est un graphe d'étapes que le hub exécute l'une après l'autre. Vous y placez sous forme d’étapes les agents des nœuds, des personnes, du code court (pipe), des commandes, des requêtes HTTP · WebSocket, des conditions (if) et des classements (classify), et vous les reliez par des chemins. Un brouillon s'essaie avec un essai ; une fois publié et approuvé dans l'Inbox, une personne ou une [tâche planifiée](highfive.md) l'exécute. Une version approuvée peut être partagée avec un hub relié. Le format de définition est en bêta et peut changer.

## À quoi servent les flux

Utilisez un flux quand un travail passe chaque fois par les mêmes étapes : vous le dessinez une fois et le hub le répète. Ce que vous disiez à un agent étape par étape devient une définition, et avant une étape irréversible le hub vous demande.

**Bien adaptés**

- **Travail répété dans un ordre fixe** — les mêmes étapes chaque fois : choisir ce qui a changé, le confier à un agent, le faire vérifier par une machine, l'approuver vous-même, puis l'enregistrer à l'extérieur.
- **Séparer jugement, exécution et décision** — des agents seulement là où il faut lire et juger, leurs résultats vérifiés par un pipe ou une commande, et une étape de personne avant toute écriture.
- **Beaucoup d'éléments** — des dizaines d'écrans, plusieurs exécutions d'une mesure : le même travail pour chaque élément. Une étape `flow` en exécute autant à la fois que demandé et rassemble les résultats (voir Exécuter un autre flux pour chaque élément, plus bas).
- **Travail qui tourne pendant votre absence** — tâches régulières lancées par un calendrier ou un webhook. S'il doit aller jusqu'au bout, n'y mettez pas d'étape de personne.
- **Une petite API** — recevoir une requête, passer par quelques étapes et répondre, avec `/api/<flux>` et une étape `respond`.
- **La même procédure sur une autre machine** — envoyez-la avec `Share…` ; le destinataire la complète pour sa machine.

**Peu adaptés**

- Un travail ponctuel — le dire directement à un agent est plus rapide.
- Une exploration dont la prochaine étape ne se connaît pas d'avance (débogage, réflexion de conception) — une session d'agent convient mieux.
- Exécuter des branches différentes en même temps dans une exécution et faire passer des choses entre elles — non pris en charge. Seules les exécutions pour les éléments d'une liste peuvent aller en même temps.
- Un travail qui ne supporte pas que le format de définition change — il est encore en bêta.

| Exemple | Comment le dessiner |
|---|---|
| QA à chaque version | lire le commit déployé → choisir les écrans modifiés (pipe) → pour chaque écran, un agent qui extrait et un test navigateur (étape `flow`) → un agent qui juge → la personne approuve → enregistrer dans le suivi des défauts (`http`) |
| Exécuter une mesure plusieurs fois pour comparer | plusieurs exécutions de la même configuration à la fois avec une étape `flow` (exécuter → noter) → un pipe qui rassemble → la personne relit |
| Recommencer jusqu'à ce qu'un texte se lise bien | rédiger → vérifier → un `if` choisit corriger · terminé · encore (l'exemple de Votre premier flux, plus bas) |
| Revue de PR | lancé par une tâche webhook → un agent relit → `classify` fixe le risque → élevé vers une personne, faible vers un commentaire via `http` |

## Votre premier flux

Quand il n’y a aucun flux, l’écran Flows montre un exemple. La personne rédige un texte (generate) et le vérifie (check), et un `if` (route) choisit la suite : par repair puis retour à la vérification s’il peut être corrigé, vers done s’il se lit bien ou a été essayé trop souvent, sinon retour au début. Les noms des chemins sont sous l’étape, et les chemins qui remontent passent sur le côté des étapes. L’exemple ne peut être ni déplacé ni modifié.

![L’écran Flows sans flux : sous l’explication, le flux d’exemple release-note-check avec les étiquettes de ses chemins et les chemins qui remontent sur le côté, et dessous Start from this, New flow… et Blank flow.](/captures/guide/flows-intro.webp)

- **Start from this** — fait de l’exemple, tel quel, un brouillon sur ce hub et ouvre l’éditeur. Ses phrases arrivent dans la langue de l’écran.
- **New flow…** · **Blank flow** — partez de vos propres mots ou d’un canevas vide, comme dans Dessiner ci-dessous. **Blank flow** demande d’abord un nom ; `Cancel` ou Échap le ferme. Tant que vous ne l’avez pas enregistré, un nouveau flux n’existe que sur cet écran, sauf les fichiers joints à une étape, qui vont aussitôt au hub : `Discard`, dans le menu ⋯, abandonne le flux, et ces fichiers restent.

## Dessiner

**Flows** dans la barre d'icônes ouvre un panneau avec une ligne pour chaque hub. Appuyez sur une ligne pour ouvrir l'écran Flows de ce hub. S'il n'y a pas de flux, commencez de l'une de ces façons, ou avec `Start from this` ci-dessus.

- **New flow…** — écrivez en langage courant ce que vous voulez faire : le [modèle d'assistance](highfive.md) dessine un brouillon sur le canevas. Les étapes sont Find → Choose → Changes → Check. Seuls les noms des nœuds et des sessions partent vers l'assistant avec votre texte ; les secrets et les jetons ne sont pas envoyés. Sans modèle d'assistance, vous partez d'un canevas vide.
- **Blank flow** — donnez seulement un nom et dessinez vous-même sur un canevas vide.

Le bouton d'ajout d'étape du canevas ouvre les types d'étapes.

| Groupe | Étapes |
|---|---|
| work | `agent` (un tour envoyé à l'agent d’un nœud), `person` (une question posée à une personne, qui répond dans l'Inbox), `ask` (un prompt envoyé à un modèle ; sa réponse passe à l'étape suivante — [Modèles locaux](local-models.md)), `flow` (un autre flux, une fois ou pour chaque élément d'une liste — la section plus bas) |
| code | `pipe` (exécute un pipe de ce hub sur ce qui arrive), `command` (une commande qui tourne sur le hub ou sur un nœud) |
| network | `http`, `ws` (envoyer, rassembler ce qui arrive, demander et attendre), `respond` (la réponse à la requête qui a lancé l'exécution) |
| decide | `if` (choisir un chemin selon une condition), `classify` (un modèle range ce qui arrive dans des catégories) |

L’étape choisie se modifie dans le panneau de droite. `Save` écrit le brouillon sur le hub.

## Essayer, publier, exécuter

- **Test run** — exécute le brouillon tel qu'il est. Chaque commande demande d'abord. Tant que Cover est activé, il peut répondre pour certaines d'entre elles (voir plus bas).
- **Publish** — compile le brouillon et place dans l'Inbox une approbation de publication. Une fois approuvé, l'en-tête porte `published` et l'empreinte (hash) de la version.
- **Run** — exécute la version publiée approuvée. Pour l'exécuter selon un calendrier ou un webhook, utilisez lancer un flux dans `Réglages › Pendant votre absence › Tâches planifiées` ([HighFive et Jobs](highfive.md)).
- **Export** — exporte la version approuvée sous forme d'exécutable qui tourne sans Quilt.

Choisissez une exécution dans la liste du bas : le canevas montre le chemin qu'elle a suivi et où elle en est. Chaque étape passe par les règles d’approbation de son nœud. Tant que Cover est activé, il peut aussi répondre à votre place à la publication d'un flux et aux commandes des étapes d'un flux. Il vous laisse une étape qui ne peut pas être annulée, du code qu'il ne peut pas lire (du code en pipe, ou une commande qui exécute un fichier de script) et le flux d'une autre personne (sauf si vous avez choisi de laisser Cover l'accepter), et il n'approuve une étape qui écrit à l'extérieur que si vous lui avez confié cette étape. Cover ne répond à la question d'une étape de personne que dans une exécution publiée, seulement tant qu'il est activé, et seulement dans sa limite. Seul, il prend un choix qui n'écrit rien à l'extérieur. Il approuve une écriture à l'extérieur, ou donne une dernière confirmation, seulement pour une étape que vous avez choisie et confiée avec `Confier à Cover` (voir « Quand il répond aux questions d'un flux et publie des commandes » dans [HighFive et Jobs](highfive.md)). La liste des exécutions montre pour chacune qui l'a lancée (vous, un terminal d'agent, une planification ou un webhook du hub, un autre flux) et si Cover a répondu. Ne mettez pas d'étape de personne dans un flux qui doit aller jusqu'au bout pendant votre absence.

## Exécuter un autre flux pour chaque élément : l’étape flow

Une étape `flow` exécute un autre flux de ce hub (un sous-flux). Quand une étape précédente transmet une liste, l'étape `flow` exécute le sous-flux une fois par élément, autant à la fois que demandé, et quand tous ont fini elle transmet les résultats à l'étape suivante, dans l'ordre des éléments. Redessiner 94 écrans un par un, ou noter de nombreuses exécutions côte à côte, tient en une étape.

Ce que vous choisissez dans l'inspecteur :

| Champ | Ce que c'est |
|---|---|
| flow | Le flux qu'il exécute. Sa version approuvée s'affiche à côté, et `Open` ouvre ce flux. Un flux ne peut pas s'exécuter lui-même |
| each | L'emplacement qui contient la liste (`{{input.items}}`, le `{{out.screens}}` d'un agent précédent). Vide, il s'exécute une fois. Jusqu'à 500 éléments par étape |
| input of each run | L'entrée de chaque exécution, en lignes clé = valeur. Les pastilles `{{item}}` · `{{index}}` insèrent l'élément et son numéro. Vide, l'entrée est l'élément lui-même |
| at once | Combien d'exécutions à la fois, de 1 à la limite de ce hub |
| when one fails | `Stop all` (plus aucune ne démarre, celles en cours s'arrêtent et cette étape échoue) ou `Go on` (toutes s'exécutent et les échecs figurent dans le résultat) |

- L'étape suivante reçoit `{ items, done, failed, stopped, results }` ; `results` contient la dernière sortie de chaque enfant dans l'ordre des éléments. Pour prendre un autre chemin quand certains ont échoué, placez un `if` après l'étape `flow` et regardez `out.failed`. Un résultat de plus de 1MB ne garde que l'id de l'exécution au lieu de la sortie.
- Les étapes d'un enfant suivent les règles d’approbation et les approbations du flux enfant ; l'approbation du parent ne les remplace pas. Les agents des exécutions simultanées se partagent les limites de leur abonnement.
- **Test run** exécute les brouillons des enfants comme essais. **Publish** fige dans la version publiée du parent la version de l'enfant approuvée à ce moment, et le What it runs de l'approbation de publication montre les flux appelés et leurs versions sous `Flows it calls`. La publication est refusée tant qu'un enfant n'a pas de version approuvée.
- Un flux qui s'appelle lui-même, une boucle d'appels qui revient et des appels de plus de 3 niveaux sont refusés à l'enregistrement, et la liste des problèmes donne la même raison.
- Choisissez une exécution : l'en-tête de l'étape et la liste des exécutions montrent `37 of 94 · 2 failed`, avec en dessous, pour chaque étape, un tableau des exécutions enfants (numéro · élément · état · durée). `failed only` ne garde que les échecs ; une ligne ouvre cette exécution enfant sur le canevas, et `← <parent> run <id>, item N` dans son en-tête permet de revenir.
- Les questions et commandes des enfants d'une même exécution parente se regroupent dans l'Inbox en une ligne, `<flux parent> · N questions`, qui s'ouvre d'un clic.
- Arrêter le parent, ou atteindre sa limite de temps, arrête les enfants en cours. Au redémarrage du hub, il reprend à partir des éléments pas encore lancés. Une étape `flow` ne peut pas être exportée avec Export.

Les deux limites se trouvent dans `Réglages › Pendant votre absence › Flux` : celle d'une étape (16 si vide) et celle de tout le hub (32 si vide). Les exécutions au-delà attendent une place, et leur étape le signale. Dans le terminal, `hubctl flow runs` affiche la même ligne et `hubctl flow children <run> [--failed]` le tableau des enfants.

## Valeurs des étapes précédentes dans une commande

`{{out.text}}` dans la ligne d'une commande insère une valeur de l'étape précédente. La valeur entre comme du texte : avec ou sans guillemets, elle arrive telle quelle au programme, et une commande qu'elle contient ne s'exécute pas.

Là où une valeur ne pourrait être lue que comme une commande, la publication et l'exécution de test sont refusées, avec l'étape, l'endroit et la façon de l'écrire. Ce sont :

- les accents graves, les here-documents, `${ }` et les calculs
- le nom du programme exécuté
- le texte que `eval`, `sh -c`, `awk`, `sed`, `sqlite3` ou `ssh` lisent comme du code
- un pipe vers un shell ou vers un programme désigné seulement par une variable

Passez la valeur en argument : `sh -c 'echo "$1"' sh {{out.text}}`.

Certaines lignes ne sont pas refusées alors que leur programme peut exécuter la valeur :

- un programme qui lit ses propres arguments comme du code (`make NAME={{out.text}}`, un script à vous qui utilise `eval`, `sh -c 'eval "$1"' sh {{out.text}}`)
- une image dont la valeur nomme le programme (`docker run image {{out.text}}`)

N'y mettez pas de texte venu de l'extérieur. Sur un nœud joint par ssh dont le shell de connexion est csh ou tcsh, ce qui suit un saut de ligne dans une valeur s'exécute comme une commande, quelle que soit la ligne : changez le shell de ce compte, ou n'y envoyez pas de telles valeurs.

Une valeur peut faire jusqu'à 128 Ko sur cet ordinateur, 64 Ko dans un nœud ou un conteneur et 31 Ko sous Windows. Au-delà, elle n'est pas coupée : l'étape échoue et dit pourquoi. Lisez les grandes valeurs sur stdin. Une valeur qui commence par `-` peut être lue comme une option ; mettez `--` devant si le programme l'accepte.

## Où une étape s'exécute

L'inspecteur d'une étape de commande et d'une étape pipe a deux champs pour choisir où l'étape s'exécute.

- **Sur quel ordinateur** — cet ordinateur, ou un autre ordinateur de ce hub. Un ordinateur en lecture seule est affiché désactivé, car aucune commande n'y tourne.
- **Degré d’isolation** — trois choix, de la séparation la plus faible à la plus forte.
  - **Local** — s'exécute sur cet ordinateur lui-même. Sur cet ordinateur, elle peut aussi s'exécuter dans un nœud de dossier.
  - **Conteneur** — s'exécute dans un nœud conteneur de cet ordinateur. Un conteneur marqué modèle (Template) donne une copie neuve à chaque exécution, supprimée quand l'exécution réussit et gardée 24 heures quand elle échoue. Un pipe peut aussi utiliser le conteneur propre du flux.
  - **Machine virtuelle** — s'exécute dans un nœud machine virtuelle de cet ordinateur. La règle du modèle est la même que pour un conteneur.

Sur un autre ordinateur, seul Local est proposé. Un pipe s'exécute sur cet ordinateur uniquement. Les étapes de personne, de question à un modèle et de condition n'ont pas de lieu d'exécution, donc pas ces champs. Un choix impossible est désactivé, avec la raison en une ligne. Le fichier du flux garde ses anciens champs, si bien que les flux créés avant s'exécutent sans changement. Les copies et leur nettoyage sont décrits plus bas dans « Sur une machine neuve à chaque exécution » et dans Template de [Nœuds](pieces.md).

## Sur une machine neuve à chaque exécution : fresh

Quand un nœud est un modèle, une étape qui y tourne affiche **A fresh copy for each run** dans l’inspecteur. Cela vaut pour une étape agent, une étape command et une étape pipe dont le lieu est un nœud. Activez-le : chaque exécution reçoit sa propre copie du nœud, partagée par les étapes fresh de cette exécution. Deux exécutions simultanées ont deux machines, leurs fichiers ne se mélangent donc jamais ; les enfants d’un sous-flux (étape flow) sont aussi des exécutions, chaque élément a donc sa copie.

- L’approbation de publication montre dans What it runs une ligne `Fresh machines` : quels modèles sont copiés, et combien au plus à la fois.
- La copie d’une exécution réussie est supprimée aussitôt ; celle d’une exécution échouée est gardée 24 heures pour que vous puissiez regarder dedans (→ Template dans [Nœuds](pieces.md)).
- Une étape marquée fresh sur un nœud qui n’est pas un modèle tourne sur le nœud lui-même, et le résumé de publication le dit.

**Un pipe dans un nœud.** Choisissez le nœud dans `Sur quel ordinateur`, `Degré d’isolation` et `Dans quoi` d’une étape pipe, et le pipe est construit et exécuté dans ce nœud avec ses propres outils (un venv pour python, node_modules pour node, go build pour go). La même version n’est pas reconstruite. S’il manque le runtime dans le nœud, l’étape échoue avec par exemple `python3 is not in node <nœud>`. Une étape pipe qui tourne dans un nœud est laissée hors d’un Export.

## Partager avec un hub relié : Share…

Un flux qui a une version publiée approuvée peut être envoyé à un hub relié avec `Share…`, en tête. Si la version n'est pas publiée ou attend encore son approbation, le bouton est désactivé et la raison s'affiche en dessous.

1. Le panneau qu'ouvre `Share…` montre la version à envoyer (son empreinte), le hub destinataire (To), et ce qui partira vide, groupe par groupe. Les liaisons qui n'autorisent pas Send work restent dans la liste avec leur raison, mais ne peuvent pas être choisies.
2. Les emplacements des secrets (fichiers de clés, noms de variables d'environnement, jetons), le dossier de travail des commandes, les en-têtes · commandes · valeurs d'environnement écrits à la main et les valeurs de requête (query) des requêtes ne partent que par leur nom : leur valeur part toujours vide. Il n'y a rien à choisir. Le code des pipes part tel quel.
3. Appuyez sur `Send to <hub>`. La carte **Shared** du flux garde, pour chaque version envoyée, l'état côté destinataire (waiting, accepted, declined, not received, refused, avec la raison).

Les flux qu'appelle une étape `flow` ne partent pas avec elle : `Share…` les nomme d'abord, et elle ne s'exécute chez le destinataire que si des flux approuvés de ces noms s'y trouvent. Si vous publiez ensuite une nouvelle version et l'envoyez de nouveau, c'est une nouvelle proposition. Le flux du destinataire ne suit pas de lui-même celui de l'expéditeur. Dans le terminal, `hubctl flow share <flux> --to <hub>` montre d'abord ce qui partira vide, et l'envoie si vous ajoutez `--yes`.

## Mettre en place un flux reçu

Un flux envoyé par un autre hub arrive dans l'Inbox comme ligne `flow`. Même s'il vient d'une autre de vos machines reliée en Full trust, il attend toujours une personne, et rien n'est écrit dans le dossier du hub avant sa mise en place. La ligne indique qui l'a envoyé et par quelle liaison, le flux et sa version, si un flux du même nom existe ici, le nombre de champs arrivés vides, et What it runs, dans le même ordre que pour l'approbation de publication. Le code des pipes se lit en le dépliant.

- **Accept** — ouvre le panneau **Place … with a terminal**, où vous choisissez comment le mettre en place.
  - Le confier à un terminal de ce hub : choisissez le terminal adapté (avec la raison de ce choix), le prompt modifiable et la façon de finir (`Let me check before it's saved`, par défaut, renvoie le résultat mis en place dans l'Inbox pour que vous le vérifiiez ; avec `Save as draft directly`, le terminal l'enregistre directement en brouillon), puis appuyez sur `Send to <terminal>`. L'agent du terminal remplit les valeurs arrivées vides selon cette machine ; il n'invente pas les secrets, il vous les demande. Les terminaux d'un autre hub ne peuvent pas être choisis.
  - `Fill it in myself` : ouvre l'écran de réception, où vous remplissez vous-même les champs arrivés vides. Les champs préremplis parce que les noms correspondent sont marqués `check needed`. Si un flux du même nom existe déjà, vous le mettez en place sous un autre nom ou comme nouveau brouillon de ce flux.
- **Decline** — ferme sans rien garder. Sans décision dans la journée, il se ferme de lui-même.

Pour vérifier ce qu'un terminal a mis en place, regardez le tableau de la ligne (ce qui a été rempli et comment), puis choisissez `Approve`, `Send back…` (le renvoie au même terminal avec une note), `Fill it in myself` ou `Later`. Quel que soit le chemin, seul un brouillon est mis en place : il ne s'exécute qu'après l'approbation de publication de ce hub, et chaque étape suit les règles d’approbation de ce hub. Tant que Cover est activé, il peut mettre en place de lui-même une proposition comme brouillon quand elle vient de votre propre ordinateur (ou de celui d'une autre personne, si vous avez choisi de laisser Cover l'accepter), qu'il ne reste rien à remplir et qu'aucun flux de ce nom n'existe encore ici. Il vous laisse les autres.

Dans le terminal, `hubctl flow offers` montre les propositions en attente, et `offers accept <id> --map <fichier>` et `offers decline <id> --note <texte>` en décident.
