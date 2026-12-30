---
title: Règles d’approbation et approbations
description: Les règles d’approbation, qui décident ce qu'un agent peut faire sans demander et ce qui doit attendre une personne. Le tableau des règles, les points de départ, l'essai, et si l'agent par défaut y passe aussi.
---

# Règles d’approbation et approbations

Quand l'agent d’un nœud veut faire quelque chose au-delà de la lecture (modifier un fichier, exécuter une commande, faire une requête web), la demande passe par les **règles d’approbation**. Le résultat est l'un de trois : autorisée (allow), elle s'exécute aussitôt ; refusée (deny) ; ou retenue dans l'Inbox jusqu'à ce qu'une personne réponde (ask). C'est là que vous faites demander à une personne avant ce qui est difficile à défaire, comme un push ou un déploiement. Les règles se modifient, s'essaient et s'enregistrent dans le tableau de `<hub> settings › Node approval rules`.

![Les règles d’approbation sous forme de tableau de règles, chacune avec allow, ask ou deny, enregistré via le hub.](/captures/guide/gate.webp)

## Comment les règles d’approbation décident

Les règles sont examinées **de haut en bas**. La première règle qui correspond à l'appel décide.

- **allow** — l'appel s'exécute tel quel.
- **ask** — il attend une personne (ou [HighFive](highfive.md), s'il est activé). Il apparaît dans l'Inbox comme approbation.
- **deny** — il est refusé. Un appel refusé n'arrive même pas jusqu'à HighFive.

Si aucune règle ne correspond, c'est **default** qui décide. Une commande approuvée ne s'exécute qu'une seule fois. Si la même commande revient, la question est posée de nouveau.

## Le tableau des règles

Ouvrez `<hub> settings › Node approval rules`. De haut en bas, on trouve :

- **start from** — trois points de départ. En appuyer un remplace les règles du dessous, mais rien ne change tant que vous n'enregistrez pas.
  - **Read-only** : lire, chercher et parcourir seulement. Tout ce qui change quelque chose est refusé.
  - **Ask before changes** : la lecture et les commandes sans danger s'exécutent ; les modifications et les autres commandes vous attendent (ou attendent HighFive).
  - **Development** : modifier des fichiers, compiler et tester se font seuls. Les commandes destructrices sont refusées, le reste est demandé.
- **asks before**, **refuses** — les règles qui demandent et celles qui refusent en ce moment, visibles d'un coup d'œil sous forme de pastilles.
- **default** — la décision quand aucune règle ne correspond.
- **Le tableau des règles** — une ligne par règle. De gauche à droite : quoi (l'outil : `run commands (Bash)`, `change files (Edit, Write)`, `read files (Read)`, `WebFetch`, `hub and extension tools (MCP)`, etc.), le texte à faire correspondre (une expression régulière ; vide, il couvre tout l'outil), la décision (allow · ask · deny), ↑ ↓ pour changer l'ordre, et `remove`.

Par exemple, si vous mettez `^git (status|diff|log)( |$)` sur `run commands (Bash)` en allow, ces commandes s'exécutent sans demander ; si vous ajoutez en dessous `run commands (Bash)` vide en ask, les autres commandes attendent une personne. L'ordre compte. Une règle large placée en haut empêche d'atteindre les règles plus étroites du dessous.

## Essayer avant d'enregistrer

Saisissez un outil et un appel (par exemple Bash, `git status`) dans **try a call**, sous le tableau : vous voyez aussitôt, avant d'enregistrer, quelle règle décide (comme `allow · rule 10`). Une fois les modifications faites, appuyez sur `save policy` : le hub écrit les règles et les pousse vers les nœuds en cours d'exécution. Le résultat reste sur une ligne à côté du bouton (`policy saved: default deny, 13 rules`). `reload` relit les règles actuelles du hub. À chaque enregistrement, la version précédente reste sur le hub.

## L'agent par défaut passe aussi par les règles d’approbation

Les nouveaux hubs soumettent aux règles d’approbation non seulement les nœuds, mais aussi les appels d'outils de l'agent par défaut lui-même (`claude.main`, `codex.main`). C'est l'interrupteur **approval rules for the host session** de `<hub> settings › Sends and approval rules`. Désactivé, l'agent par défaut travaille sans règles d’approbation, tandis que les nœuds y passent toujours. Après un changement, il faut relancer le hub pour qu'il s'hub. **approval rules file**, dans la même section, est l'emplacement du fichier de règles que lit l'agent par défaut. Antigravity (`antigravity.main`) demande avant d'exécuter une commande, de modifier un fichier ou d'utiliser un outil : interrupteur activé, les règles d'approbation répondent ; désactivé, c'est vous. Il demande aussi avant d'écrire dans une commande déjà en cours, comme un `bash` ou un `python3` que vous avez autorisé. Avec un `agy` antérieur à 1.6.4, il ne peut pas y écrire. Il ne demande pas avant une recherche sur le web.

Ce que l'agent par défaut fait sans demander dépend de l'agent choisi. Claude Code travaille sans demander à chaque étape (`bypassPermissions`), et les règles d’approbation tranchent par-dessus. Codex écrit dans son propre espace de travail et demande quand il lui faut davantage.

## Décider dans l'Inbox

Un appel réglé sur ask attend dans Needs you de l'Inbox. La ligne dit qui (`terminal · notes`, `piece dev`, `claude-1`), où (le nœud) et quoi (la commande), et vous décidez avec `Approve`, `Deny` (avec une note) ou `Later`. Décidez sur le Mac, ou sur le téléphone qui a reçu la notification. Ce qui est décidé reste dans Decided. Pour les détails, voyez [Inbox](inbox.md).

Pendant votre absence, vous pouvez laisser [HighFive](highfive.md) répondre à votre place dans les limites que vous avez fixées. Même alors, deny est toujours refusé, et ask est tranché selon la freedom de HighFive.

## À savoir

- Les règles sont propres à chaque hub. Celles d'un autre hub se modifient dans les Settings de ce hub.
- Même quand les sessions shell d'un hub Windows tournent sous PowerShell, les règles d’approbation les comparent aux règles Bash. Une commande qui n'est attrapée par aucune règle en syntaxe bash reçoit default.
- Dans le terminal, `hubctl approvals` montre ce qui attend. Dans un terminal hors de Quilt, `hubctl approve <id>` ou `hubctl deny <id>` décide. Dans un terminal de Quilt, un hub sous macOS ou Linux refuse ces deux commandes : décidez dans l'Inbox ou sur votre téléphone.
