---
title: Modèles locaux
description: Mettre LM Studio et Ollama de cet ordinateur, un serveur SGLang d'équipe et des adresses compatibles OpenAI dans la liste des serveurs de modèles, et faire travailler les nœuds d'agent, l'agent par défaut et les flux avec leurs modèles. Charger et décharger des modèles, et l'onglet pour interroger directement.
---

# Modèles locaux

Vous pouvez utiliser dans Quilt LM Studio ou Ollama sur l'ordinateur où tourne le hub, un serveur SGLang d'équipe dont vous connaissez l'adresse, et tout serveur compatible OpenAI. Ce ne sont pas des nœuds mais des **adresses de modèles**, réunies dans une seule liste dans `Réglages › Agents et modèles › Serveurs de modèles`. Les nœuds d'agent et l'agent par défaut travaillent avec les modèles d'un serveur au lieu d'un compte, et le modèle d'assistance et l'étape `ask` d'un flux peuvent eux aussi les choisir. Ce que vous envoyez à un modèle de cet ordinateur ne quitte pas cet ordinateur.

Quilt ne télécharge pas de modèles. Vous les récupérez dans LM Studio ou Ollama ; charger et décharger ne se fait que depuis l'écran du serveur de modèles ci-dessous, après avoir vu la commande et l'avoir autorisée.

## La liste des serveurs de modèles

`Réglages › Agents et modèles › Serveurs de modèles` a deux groupes.

- **Trouvé sur cet ordinateur.** Les LM Studio, Ollama et SGLang que le hub a trouvés à leurs emplacements habituels sur cet ordinateur. S'il n'y en a aucun, il est dit que vous n'en avez pas besoin. Un serveur installé mais qui ne tourne pas est affiché comme tel.
- **Adresses ajoutées.** `Ajouter une adresse` ajoute une adresse qui répond comme le fait OpenAI (un serveur d'inférence d'équipe, ou un serveur d'un autre ordinateur). Saisissez l'adresse et un nom puis appuyez sur `Check` : le hub interroge vraiment cette adresse, montre si elle répond et sa liste de modèles, et ce n'est qu'ensuite que vous pouvez appuyer sur `Add`. Pas de réponse, certificat https non fiable, clé demandée, clé refusée et incompatibilité avec OpenAI sont chacun une phrase distincte. La clé dont elle a besoin est gardée dans le coffre d'identifiants du hub et n'est plus jamais affichée.

Chaque ligne montre si l'adresse répond (répond · ne répond pas), son nombre de modèles et **qui l'utilise** (l'agent par défaut, le modèle d'assistance, un agent d'un nœud, un flux). Si un serveur est éteint, la ligne dit ce que font alors ceux qui l'utilisent (utiliser le compte propre de l'agent, utiliser un autre fournisseur, ou échouer jusqu'à changement). Si vous essayez de retirer une adresse que quelque chose utilise, on vous prévient d'abord et on vous demande `Retirer quand même` ou `Le garder`. Cette liste ne démarre pas de serveur et ne charge ni ne décharge de modèle.

**Depuis un conteneur.** Quand un conteneur de l'écran d'un ordinateur ressemble à un serveur de modèles, `Ajouter aux modèles` ouvre le formulaire d'ajout de cette liste avec son adresse. Appuyer sur `Ajouter aux modèles` n'ajoute pas le serveur tout seul ; une personne appuie sur `Add` après vérification.

Un serveur que vous aviez réglé avant comme nœud serveur de modèles continue de fonctionner. Dans la suite de ce chapitre, « nœud serveur de modèles » désigne cela.


## Choisir un serveur de modèles pour un nœud d'agent

En ajoutant un nœud d'agent, choisissez où tourne son modèle sous `où tourne le modèle` dans **Choose**.

| Choix | Signification |
|---|---|
| The agent's own account | Le compte de l'agent (par défaut) |
| Un nœud serveur de modèles | Les modèles de ce serveur. Seul un modèle chargé peut être choisi |
| Un serveur qui n'est pas encore un nœud | Le choisir crée aussi un nœud serveur de modèles |
| hub.json provider | Un fournisseur des réglages du hub |
| Other address… | Un serveur à une autre adresse |

Quand vous choisissez un modèle, le hub vérifie une fois dans quels formats de requête le serveur répond. Claude Code a besoin du format Anthropic, Codex du format OpenAI Responses et Antigravity du format Gemini ; un agent dont le format manque est désactivé avec la raison. LM Studio n'offre pas le format Gemini, donc Antigravity y est désactivé. Le résultat de la vérification reste quand le hub redémarre.

Quand le nœud se réveille et que le serveur est arrêté ou n'a pas de modèle, ses sessions ne démarrent pas et disent pourquoi, par exemple `node dev is not started: model server lm: LM Studio is installed but not running on <machine>`.

## Choisir un serveur de modèles pour un agent par défaut

Dans `Réglages › Agents et modèles › Agent par défaut`, les champs de Claude Code et de Codex ont `où tourne le modèle`. Choisissez le compte propre de l'agent, un serveur de modèles ou un fournisseur de hub.json. Un nœud serveur de modèles peut être choisi même si son serveur est éteint, et sa ligne montre son état actuel. Un serveur qui n'est pas encore un nœud apparaît comme une ligne désactivée.

Le hub lit cette valeur au démarrage ; après un changement, redémarrez le hub avec `save and restart the hub`. Ensuite, le hub cherche le serveur à chaque démarrage de l'agent par défaut. Si le serveur est arrêté, l'agent par défaut ne démarre pas et dit pourquoi, comme `claude.main is not started: …`.

## L'écran du serveur de modèles

C'est l'écran d'un serveur réglé comme nœud serveur de modèles.

- **En haut.** L'état et l'adresse du serveur, et les nœuds d'agent et les flux qui l'utilisent.
- **Les modèles.** Pour chaque modèle, s'il est chargé et sa longueur de contexte, et les agents que la dernière vérification a activés. Un modèle chargé a `Ask` et `Unload…` ; un modèle non chargé a `Load…`. À côté du `Load…` de LM Studio se trouve un champ de longueur de contexte ; laissé vide, LM Studio choisit.
- **Start server….** Affiché quand le serveur est arrêté.

`Load…`, `Unload…` et `Start server…` montrent d'abord la commande que le hub exécuterait sur cette machine, avec le chemin complet du programme, par exemple `/Users/<vous>/.lmstudio/bin/lms load qwen --context-length 32768 --yes`. Seul `Run it` exécute exactement cette ligne, une fois ; le résultat et la sortie restent sur place et le tableau est relu. `Cancel` n'exécute rien. Charger un gros modèle peut prendre quelques minutes (cinq au plus).

Claude Code attend d'un modèle une certaine longueur de contexte. Si Claude Code utilise ce nœud et que la longueur de contexte que vous choisissez est plus courte, un avertissement sous la commande indique qu'une longue session peut déborder avant d'être compactée.

Un nœud SGLang, et un serveur sur une autre machine, ne montrent que leur état et n'ont pas de commandes : le hub n'exécute des commandes que sur sa propre machine.

## Interroger un modèle directement

`Ask` dans l'écran du serveur de modèles, ou `Ask <modèle>…` sur la ligne de l'app LM Studio du panneau Terminals, ouvre un onglet de questions dans la zone de travail. Écrivez un prompt et envoyez-le avec `⌘ Enter` (`Ctrl+Enter` sous Windows et Linux) ; sous la réponse s'affichent le temps pris et les jetons, et ce que le modèle a pensé est replié à part sous `Thinking`. Changez de modèle en haut de l'onglet, et réinterrogez le serveur avec `Refresh`.

La conversation ne reste que tant que l'onglet est ouvert et n'est enregistrée nulle part. Un modèle non chargé ne peut pas être choisi et porte la mention `Load it first` ; si ce serveur a un nœud serveur de modèles, `Le charger sur son serveur de modèles…` mène à cet écran.

## Interroger depuis un flux

L’étape `ask` du groupe work d'un [flux](flows.md) envoie un prompt fait du texte des étapes précédentes au modèle d’un nœud serveur de modèles, ou à Claude ou Codex (compte ou fournisseur) ou Antigravity (fournisseur), et passe la réponse à l'étape suivante. Si le serveur est arrêté ou le modèle n'est pas chargé, l'étape échoue avec la raison.

## Qui peut faire quoi

Interroger un modèle, vérifier un serveur, et charger, décharger ou démarrer un serveur sont réservés à la personne de cette machine (le jeton d'opérateur ou une console appairée). Les agents ne le peuvent pas, et un hub connecté ne fait que voir les serveurs de modèles de cette machine. L'usage via un nœud serveur de modèles est compté à part comme `provider:<nom du nœud>`.
