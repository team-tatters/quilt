---
title: Répartir le travail
description: "Comment l'agent d'un terminal devient le builder et soumet un plan qui répartit le travail entre plusieurs terminaux, et comment une personne le vérifie et le lance avec Plan · Arrange · Decide · Run."
---

# Répartir le travail

À utiliser pour confier un gros travail à plusieurs terminaux (ceux de cette machine et ceux des hubs reliés). Ce n'est pas à l'agent par défaut que vous parlez, mais à l'**agent d'un terminal**. Par exemple : « faisons ça en le partageant avec le Mac du bureau ». Ce terminal devient le **builder** et soumet un plan de répartition ; le travail ne part que quand une personne l'a vérifié et a appuyé sur `Run`. L'agent par défaut n'intervient à aucune étape.

## Ce que fait le builder

1. Il écrit un fichier de commande (`_order.yaml`) dans la KB du projet, en suivant le modèle de commande que le hub fournit aux agents (`orders` dans `hub_docs`). Aucun plugin ni skill n'est nécessaire ; un projet qui utilise strata-kit peut écrire le même fichier avec le kit. Le plan de répartition doit désigner ce fichier de commande ; si le hub ne connaît pas le vault, il ne l'accepte que sous forme de chemin absolu.
2. Il interroge les candidats sur leur situation. Les candidats sont les terminaux d'agent de cette machine, puis les terminaux des hubs reliés. L'agent par défaut et les nœuds ne sont pas candidats.
3. Il soumet le plan de répartition avec `hub_plan_propose`. Chaque tâche a sa couche, les fichiers qu'elle touche, la façon de la vérifier, son texte complet et sa cible. Le hub ne fait que garder le plan reçu et ne l'envoie nulle part.

## Ce que fait la personne : Plan · Arrange · Decide · Run

Quand un plan de répartition est soumis, la notification `<builder> proposes a work split` apparaît. Appuyez dessus pour ouvrir le panneau de répartition. Il s'ouvre aussi depuis le groupe `work split` de la palette de commandes (⌘K). Le panneau a la même forme que les étapes de Setup, et comporte quatre étapes.

- **Plan** — le plan de répartition soumis par le builder. Il apparaît comme une étape déjà terminée.
- **Arrange** — une colonne par cible, et une carte par tâche. La colonne d'un autre hub indique si, par cette liaison, le travail part directement, doit être laissé entrer par la personne de l'autre côté, ou ne peut pas être envoyé. Si vous confiez une carte à une autre colonne avec `Move to…`, le builder réécrit la tâche pour cette cible et soumet une nouvelle version. Si deux tâches touchent le même fichier, une marque de chevauchement apparaît et Run est bloqué. Résoudre le chevauchement ou corriger le texte revient au builder : demandez-lui, dans son terminal, de refaire le plan.
- **Decide** — répondez aux décisions que le builder a posées. Si plusieurs tâches utilisent la même extraction (checkout), choisissez comment les exécuter : l'une après l'autre (`Lancer à tour de rôle`) ou en alternance (`Alterner`). Quand le builder a proposé des worktrees, vous pouvez aussi les exécuter côte à côte (`Utiliser un worktree`). La réponse va au builder et est inscrite comme décision de la commande. À droite apparaît ce qui a changé dans la version refaite par le builder.
- **Run** — ne s'active que si rien ne bloque. Rien n'est envoyé avant que vous appuyiez. Quand vous appuyez, une passation part du builder vers la cible pour chaque tâche, et une tâche qui attend la précédente part quand celle-ci est terminée.

Après Run, le même panneau devient un panneau de suivi, qui montre pour chaque tâche où elle en est (dans la boîte aux lettres, en cours, attend la personne de l'autre côté, bloquée, terminée) et son résultat. `Stop the rest` n'envoie pas ce qui reste. Quand tout est terminé, l'ensemble des résultats part une fois vers le builder, et la notification `A work split is done` apparaît.

## À savoir

- Une tâche destinée au terminal d'un autre hub part directement ou attend une personne dans l'Inbox de l'autre côté, selon cette liaison et selon que ce terminal est ouvert aux autres hubs ([Passations et liaison de hubs](handoffs.md)).
- Un plan de répartition exige une commande (order). Si le hub ne trouve pas ou ne peut pas lire le fichier de commande, il refuse et indique au builder le modèle de commande (`orders` dans `hub_docs`).
- Quand les tâches de la commande portent un `model_tier` (deep, standard, light), le hub le lit et le plan montre pour chaque tâche son tier et son modèle (deep est opus ; standard et light, sonnet). S'il n'y en a pas, il affiche `No tier written` ; pour une valeur que le hub ne connaît pas, `Tier not known` et pourquoi. Un terminal tourne avec les réglages Claude de sa personne : son modèle n'est pas changé (`Runs on that terminal’s model`), et la première ligne de la passation indique le tier, par exemple `tier: standard (sonnet)`. Pour voir ce que la répartition par tier a économisé, comparez les jetons et les tours de chaque modèle dans Usage, sous `each model, the last 30 days`.
- Les déplacements, les décisions, le mode d'extraction, l'annulation et Run sont réservés à une personne. Avec le jeton d'un agent, ils sont refusés.
