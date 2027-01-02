---
title: Règles d’approbation et approbations
description: Les règles d’approbation, qui décident ce qu'un agent peut faire sans demander et ce qui doit attendre une personne. Le tableau des règles, les points de départ, l'essai, et si l'agent par défaut y passe aussi.
---

# Règles d’approbation et approbations

Quand l'agent d’un nœud veut faire quelque chose au-delà de la lecture (modifier un fichier, exécuter une commande, faire une requête web), la demande passe par les **règles d’approbation**. Le résultat est l'un de trois : autorisée (allow), elle s'exécute aussitôt ; refusée (deny) ; ou retenue dans l'Inbox jusqu'à ce qu'une personne réponde (ask). C'est là que vous faites demander à une personne avant ce qui est difficile à défaire, comme un push ou un déploiement. Les règles se modifient, s'essaient et s'enregistrent dans le tableau de `Réglages › Approbations et sécurité › Règles d'approbation des nœuds`.

![Les règles d’approbation sous forme de tableau de règles, chacune avec allow, ask ou deny. Le hub enregistre les règles.](/captures/guide/gate.webp)

## Comment les règles d’approbation décident

Les règles sont examinées **de haut en bas**. La première règle qui correspond à l'appel décide.

- **allow** — l'appel s'exécute tel quel.
- **ask** — il attend une personne (ou [HighFive](highfive.md), s'il est activé). Il apparaît dans l'Inbox comme approbation.
- **deny** — il est refusé. Un appel refusé n'arrive même pas jusqu'à HighFive.

Si aucune règle ne correspond, c'est **default** qui décide. Une commande approuvée ne s'exécute qu'une seule fois. Si la même commande revient, la question est posée de nouveau.

## Le tableau des règles

Ouvrez `Réglages › Approbations et sécurité › Règles d'approbation des nœuds`. De haut en bas, on trouve :

- **Partir de** — quatre points de départ. En appuyer un remplace les règles du dessous, mais rien ne change tant que vous n'enregistrez pas.
  - **Lecture seule** : lire, chercher et parcourir seulement. Tout ce qui change quelque chose est refusé.
  - **Demander avant de changer** : la lecture et les commandes sans danger s'exécutent ; les modifications et les autres commandes vous attendent (ou attendent HighFive).
  - **Développement** : modifier des fichiers, compiler et tester se font seuls. Les commandes destructrices sont refusées, le reste est demandé.
  - **Développement, demander avant l'irréversible** : comme Développement, mais pousser, fusionner, déployer, modifier une base de données et créer un second checkout vous attendent.
- **Quand aucune phrase ne convient :** la décision quand aucune règle ne correspond.
- **Refuser**, **Demander**, **Autoriser** — le nombre de règles qui refusent, demandent et autorisent, sous forme de pastilles.
- **Les règles** — une ligne par règle, écrite comme une phrase, avec sa décision (Autoriser, Demander ou Refuser), ↑ ↓ pour changer l'ordre et `Modifier`. `Modifier` ouvre la règle : ce qu'elle concerne, la décision, `Avancé — l'écrire en motif` (l'outil et une expression régulière à faire correspondre) et `Retirer cette phrase`. `+ Ajouter une phrase`, sous les règles, en ajoute une.

Par exemple, si vous mettez l'outil `Bash` avec le motif `^git (status|diff|log)( |$)` sur Autoriser, ces commandes s'exécutent sans demander. Si vous placez en dessous `Bash` sans motif et le réglez sur Demander, les autres commandes attendent une personne. L'ordre compte. Une règle large placée en haut empêche d'atteindre les règles plus étroites du dessous.

## Essayer avant d'enregistrer

Choisissez quoi essayer et écrivez un appel (par exemple `Lancer une commande`, `git status`) dans **Essayer**, sous les règles. Avant d'enregistrer, vous voyez aussitôt quelle règle décide (comme `Autoriser — « … » (règle 10) décide.`). Une fois les modifications faites, appuyez sur `Enregistrer` : le hub écrit les règles d’approbation et les pousse vers les nœuds en cours d'exécution. Le résultat reste sur une ligne (`policy saved: default deny, 13 rules`). `Annuler` revient aux règles enregistrées. À chaque enregistrement, la version précédente reste sur le hub.

## L'agent par défaut passe aussi par les règles d’approbation

Les nouveaux hubs vérifient les appels d'outils au regard des règles d’approbation, ceux des nœuds comme ceux de l'agent par défaut (`claude.main`, `codex.main`). C'est l'interrupteur **Les règles d'approbation jugent aussi les agents par défaut**, dans la première carte de `Réglages › Approbations et sécurité`. Désactivé, l'agent par défaut travaille sans règles d’approbation ; les nœuds y passent toujours. Un changement prend effet après le redémarrage du hub. Le champ `fichier de politique d’approbation` de `Réglages › Approbations et sécurité › Envois et règles d'approbation`, sous `Avancé — envois réels · fichier des règles`, montre où se trouve le fichier que lit l'agent par défaut. Antigravity (`antigravity.main`) demande avant d'exécuter une commande, de modifier un fichier ou d'utiliser un outil. Interrupteur activé, les règles d’approbation répondent. Désactivé, c'est vous. Antigravity demande aussi avant d'écrire dans une commande déjà en cours, comme un `bash` ou un `python3` que vous avez autorisé. Avec un `agy` antérieur à 1.6.4, Antigravity ne peut pas écrire du tout dans une commande en cours. Il ne demande pas avant une recherche sur le web.

Ce que l'agent par défaut fait sans demander dépend de l'agent choisi. Claude Code travaille sans demander à chaque étape (`bypassPermissions`), et, avec l'interrupteur ci-dessus activé, les règles d’approbation tranchent par-dessus. Codex écrit dans son propre espace de travail et demande quand il lui faut davantage.

## Décider dans l'Inbox

Un appel réglé sur ask attend dans Needs you de l'Inbox. La ligne dit qui (`notes terminal`, `node dev`, `claude-1`), où (le nœud) et quoi (la commande), et vous décidez avec `Approve`, `Deny` (avec une note) ou `Later`. Décidez sur le Mac, ou sur le téléphone qui a reçu la notification. Ce qui est décidé reste dans Decided. Pour les détails, voyez [Inbox](inbox.md).

Pendant votre absence, vous pouvez laisser [HighFive](highfive.md) répondre à votre place dans les limites que vous avez fixées. Même alors, deny est toujours refusé, et ce qui est réglé sur ask suit la liberté de HighFive. Quelle que soit la liberté, HighFive vous laisse les suppressions forcées, les force push, les déploiements et publications de version, les dépenses d'argent, les clés et les connexions, et les modifications de HighFive ou de ces règles. Un `git push` ou une fusion ordinaires n'en font pas partie, donc `high` les approuve. Si une commande ne doit jamais s'exécuter, réglez-la sur deny au lieu de compter sur HighFive pour vous la laisser.

## À savoir

- La lecture que HighFive fait d'une commande, et la vérification sur un nœud réglé sur `Exécuter aussitôt` ([Nœuds](pieces.md)), protègent contre les erreurs. Ce ne sont pas des barrières de sécurité. Ce qui ne doit jamais s'exécuter, bloquez-le avec une règle deny.
- Les règles sont propres à chaque hub. Celles d'un autre hub se modifient dans les Réglages de ce hub.
- Même quand les sessions shell d'un hub Windows tournent sous PowerShell, Quilt compare leurs commandes aux règles Bash. Une commande qui n'est attrapée par aucune règle en syntaxe bash reçoit default.
- Dans le terminal, `hubctl approvals` montre ce qui attend. Dans un terminal hors de Quilt, `hubctl approve <id>` ou `hubctl deny <id>` décide. Dans un terminal de Quilt, un hub sous macOS ou Linux refuse ces deux commandes : décidez dans l'Inbox ou sur votre téléphone.
