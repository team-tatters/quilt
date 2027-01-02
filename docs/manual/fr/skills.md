---
title: Skills et plugins
description: "Voir sur un seul écran les plugins · marketplaces · skills installés par les agents de cette machine, et les installer, mettre à jour et supprimer ligne par ligne. Les propositions des agents, et l'application depuis le téléphone."
---

# Skills et plugins

**Skills et plugins** montre ce qui est installé pour chaque agent de cette machine, et vous permet de le modifier ligne par ligne. Les plugins, marketplaces, skills et commandes sont lus dans les fichiers propres à chaque agent et avec ses commandes de liste, et les changements passent aussi par les commandes propres à l'agent (`claude plugin …`, `codex plugin …`). Quilt n'a pas de catalogue à lui et ne juge pas de ce qui est sûr. Il se contente de montrer d'où vient chaque élément et ce qui tourne de lui-même.

## Où l'ouvrir

Dans `Réglages › Démarrer`, appuyez sur `Ouvrir` dans la ligne **Skills et plugins**, sous les quatre étapes. Cette ligne n'est pas une étape indispensable pour utiliser Quilt : elle ne compte donc pas dans la progression de Démarrer. Les étapes sont Find → Choose → Changes → Check.

## Find : ce qui est installé

Une carte par agent, dans l'ordre Claude Code → Codex → Antigravity.

- **Plugins.** Le nom, la marketplace et le dépôt d'où il vient (ou un dossier local), la version et le commit, s'il est activé, et ce qui tourne de lui-même (hooks et serveurs MCP). Ce qui tourne de lui-même ne passe pas par les règles d’approbation comme des appels d'outils : leur nombre est donc compté à part, en couleur d'avertissement.
- **Marketplaces.** Le type (github, git, url, dossier), la source, et le commit de la copie actuelle.
- **Skills et commandes.** Ceux qui se trouvent hors des plugins, et leur emplacement.

Antigravity apparaît comme `Illisible dans cette version`. S'il y a des nœuds, choisissez à côté du titre entre cette machine et un nœud. Les listes des nœuds machine virtuelle, conteneur et distants sont en lecture seule. Pour changer ce que le pack apporte, changez le pack, pas le nœud.

## Choose · Changes · Check : modifier

1. Dans **Choose**, choisissez `Mise à jour` ou `Retirer` pour chaque plugin installé (pas pour ceux venus du pack). Ajoutez des plugins avec `Installer depuis une marketplace…` (seulement depuis les marketplaces enregistrées sur cette machine) et des marketplaces avec `Ajouter une marketplace…`. Chaque marketplace git a aussi une ligne `Refresh marketplace <nom>`. `Refresh marketplace <nom>` ne fait que récupérer une nouvelle copie de cette marketplace ; les plugins installés restent tels quels.
2. **Changes** déplie, pour chaque changement, la version et le commit actuels → nouveaux, les hooks et serveurs MCP qui apparaissent, et toutes les lignes de commande réellement exécutées. Vous les voyez avant l'exécution. Appuyez sur `Apply 1 change` (ou `Apply N changes`).
3. **Check** est le résultat relu après l'application. Ce que le hub peut annuler porte un `Undo` sur sa ligne.

Le hub ne passe jamais `-y`, `--yes` ni `--prune` aux agents. Une commande définie par une marketplace n'est acceptée que si elle est exactement celle que vous avez vue.

## Qui peut modifier

- **Seule une personne applique.** Depuis la console de cette machine, ou depuis un téléphone associé à ce hub. Sur le téléphone, tous les champs modifiés sont dépliés les uns sous les autres, avec Apply sous le pouce et Later en dessous.
- **Les agents ne font que proposer.** Quand un agent demande avec `hub_skill_propose` une installation, une mise à jour, une suppression ou l'ajout d'une marketplace, une ligne `skill` apparaît dans l'Inbox. Rien n'est installé. La ligne contient la raison écrite par l'agent (Why) et le changement demandé ; les boutons sont `Expliquer`, `Ouvrir dans Changes`, `Refuser` et `Later`. Il n'y a pas d'`Approve`. `Ouvrir dans Changes` place ce changement dans Changes et en montre toutes les lignes ; si vous faites Apply à cet endroit, la ligne de l'Inbox se ferme aussi.
- **Pendant votre absence.** Cover peut décider à votre place d'installer, de mettre à jour et de supprimer des skills et des plugins ([HighFive et Jobs](highfive.md)). Il vous laisse l'ajout d'une marketplace et l'installation dans les réglages propres d'un projet. Les Task scopes d'Explain ne répondent pas aux changements de skills.
- **Un hub relié est en lecture seule.** `Skills et plugins`, sur la carte de connexion dans `Réglages › Appareils et autres hubs › Autres hubs`, ouvre la liste de ce hub en lecture seule (si cette liaison autorise settings). Les modifications se font depuis la console de cette machine-là ou depuis un téléphone associé à cette machine.

Dans le terminal, `hubctl skills inventory` montre la même liste, et `hubctl skills plan` les commandes qui tourneront lors d'un changement. L'application se fait à l'écran.
