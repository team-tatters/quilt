---
title: Premiers pas
description: Sur un Mac, installer Quilt, mettre en place le hub, connecter les agents, puis confier un premier travail et l'approuver dans l'Inbox.
---

# Premiers pas

Ce chapitre vous accompagne sur un Mac, du tout début jusqu'à la première passation de travail. L'app de bureau Linux présente les mêmes écrans. Pour un PC Windows ou un serveur Linux sans écran, voyez [Installer, mettre à jour, revenir en arrière](install.md). Il y a quatre étapes : mettre en place le hub → connecter les agents → ajouter un nœud → confier un premier travail.

## Ce qu'il vous faut

- Un Mac Apple silicon.
- Un agent installé et connecté à son compte, qui servira d'agent par défaut : Claude Code, Codex ou Antigravity.
  - Claude Code : installez-le avec `curl -fsSL https://claude.ai/install.sh | bash` et connectez-vous avec `claude auth login`.
  - Codex : installez-le avec `npm install -g @openai/codex` et connectez-vous avec `codex login`.
  - Antigravity : connectez-vous avec votre compte Google au premier lancement de `agy`.
- Tailscale, pour relier un téléphone ou d'autres machines.
- tmux pour les sessions shell, Docker Desktop pour les nœuds conteneur.

Vous pouvez aussi installer un agent plus tard. Dans ce cas, mettez en place le hub sans agent par défaut et choisissez-le ensuite.

## 1. Ouvrir l'app et mettre en place le hub

1. [Téléchargez Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg), ouvrez-le et placez Quilt dans le dossier Applications. Pendant la CBT, le téléchargement public est l'app Mac.
2. Ouvrez Quilt. L'app Mac est signée avec un Developer ID et notarisée par Apple : macOS demande seulement une fois s'il faut ouvrir une app téléchargée depuis Internet.
3. S'il n'y a pas de hub sur cette machine, c'est la **fenêtre d'accueil** qui s'ouvre au lieu de la fenêtre de travail. Son rail, à gauche, contient Welcome, les quatre étapes de Setup (Set up the hub, Connect agents, puis Add a node et Other devices, marquées `optional`) et Done ; celle que vous choisissez s'affiche à droite. `Start` dans Welcome mène à Set up the hub, qui montre l'écran de vérification de la première installation. La console sur le téléphone et dans le navigateur n'a pas cette fenêtre : c'est `This device › Install and update` qui s'ouvre d'abord.

Avant que vous n'appuyiez sur quoi que ce soit, cet écran vous montre quatre choses et vous laisse choisir. Comme le dit la première ligne, rien ne change tant que vous n'appuyez pas sur `set up the hub`.

| Groupe | Ce que vous choisissez |
|---|---|
| **Default agent** | L'agent unique qui reste toujours lancé sur ce hub et reçoit le travail. Chaque ligne indique la version, le chemin et l'état de connexion (`logged in`, `not logged in`, `login expired`, `login not known`) ; parmi les agents connectés, le premier dans l'ordre Claude Code → Codex → Antigravity est présélectionné comme `recommended`. Sur une ligne non connectée, `log in` ouvre un panneau de terminal Quilt juste sous la ligne et y lance la commande de connexion de cet agent. Le replier avec `hide terminal` n'arrête pas la connexion, et quand elle se termine Quilt vérifie de nouveau tout seul. Pour Antigravity, le premier lancement est la connexion : elle ne se termine que lorsque vous en sortez ; appuyez alors sur `check again` |
| **Other devices** | `Let other devices in`. Activé, le hub accepte le téléphone et les autres hubs sur l'adresse Tailscale de cette machine. Sans Tailscale, il propose l'adresse de réseau privé de cette machine avec un avertissement ([Téléphone et appareils](phone.md)) |
| **Runs in the background** | `Keep the hub running`. Les agents et les connexions continuent même si vous fermez la fenêtre de Quilt. Sur Mac, l'app enregistre le hub qu'elle contient comme son propre élément de connexion : il apparaît donc sous le nom Quilt dans les éléments de connexion des Réglages Système. Dans la version actuelle, cette option est toujours activée |
| **What the default agent may do** | Ce que l'agent par défaut choisi fait sans demander, et les règles d’approbation utilisées au départ. Les nouveaux hubs soumettent aussi aux règles d’approbation les appels d'outils de l'agent par défaut lui-même ([Règles d’approbation et approbations](gate-policy.md)) |

Une fois vos choix faits, appuyez sur `set up the hub`. Les étapes s'affichent l'une après l'autre (vérifier cette machine, installer le hub, écrire les règles d’approbation, lancer l'agent par défaut, accepter les autres appareils, enregistrer le service d'arrière-plan, vérifier que le hub répond ; si vous avez choisi de ne pas accepter les autres appareils, cette étape disparaît et il en reste six), et à la fin l'écran « The hub is running on … » apparaît. La mise en place continue même si vous quittez l'écran.

**Jusqu'à ce que le hub réponde : Hub on this Mac.** Sur un Mac, tant que le hub de cette machine ne répond pas, la station Set up the hub devient la carte `Hub on this Mac`, et les trois stations suivantes ainsi que le `Next` de la fenêtre sont verrouillés (avec la raison en une phrase à côté). Avant de vous demander quoi que ce soit, Quilt essaie de réparer lui-même, deux fois au plus, et montre ce qu'il fait ligne par ligne : relire l'état du service, écarter un ancien hub et un ancien fichier de service restés en place (le fichier est déplacé dans `~/.quilt/service-backup/`, jamais supprimé), enregistrer de nouveau et attendre, et chercher à la fin du journal du hub un échec connu (port occupé, droits du dossier personnel, versions différentes) pour le corriger. Quand le hub répond, il passe à Connect agents sans rien à appuyer. Sinon, il ne vous reste qu'une chose à faire :

- Quilt est désactivé dans les éléments de connexion : un dessin de l'endroit où l'activer et `Open System Settings`. Activez-le et revenez ; Quilt le remarque et continue.
- macOS a refusé l'enregistrement : la raison de macOS en une ligne et `Try again`. Les mots d'origine de macOS sont repliés sous `the hub's words`.
- Le hub ne répond pas : le diagnostic en une ligne, `Try again` et `Copy diagnostics`. Ce qui est copié (la version, la version de macOS, l'état du service, les essais automatiques, les 50 dernières lignes du journal, avec le dossier personnel en `~`) est montré avant la copie.

Sous la carte, les autorisations sont en deux colonnes. **Needed now** ne contient que Run in the background (éléments de connexion) ; celles de **When you turn a feature on**, comme les notifications ou le réseau local, sont demandées quand vous activez la fonction.

![L'écran de fin de la première installation : le hub tourne, avec l'agent par défaut, les autres appareils, le service d'arrière-plan et les règles d’approbation sur une ligne chacun, puis Connect agents en dessous. Le nom de la machine est masqué.](/captures/guide/install.webp)

Si aucun agent n'est connecté, `set up the hub` est désactivé et `set up without a default agent` apparaît. Mettez le hub en place avec cette option, puis choisissez l'agent par défaut plus tard dans `<hub> settings › Default agent`. La ligne de l'agent par défaut sur l'écran de fin indique aussi `no default agent — choose one in`, suivi d'un lien vers cette section. Si une étape échoue, sa ligne indique pourquoi, avec `try again` et `show the log`.

**Un hub mis en place sans agent par défaut n'est pas encore terminé.** La première étape de Setup, Set up the hub, est en `needs attention`, et sa ligne dit quoi faire pour chaque agent : `Log in` pour un agent non connecté, `Make it the default agent` (qui mène à la section Default agent) pour un agent connecté. Les premiers pas du Summary montrent la même ligne. La fenêtre d'accueil s'ouvre encore une fois pour ce hub (jusqu'à ce que vous appuyiez sur `Later` ou Done pour lui), et arriver à Done sans agent par défaut vous ramène plutôt à cette première étape.

**Later et Done dans la fenêtre d'accueil.** `Later`, en bas à gauche, ferme la fenêtre et garde l'étape et le pas où vous vous êtes arrêté ; la carte Setup du Summary de la fenêtre de travail et `This device › Setup` reprennent de là avec `Continue`. `Back` et `Next: <next station>` à droite (`Skip` pour une étape optional pas encore commencée) font avancer et reculer sur le rail, et `Open Quilt` dans Done ouvre le Summary de la fenêtre de travail. La page d'une étape n'affiche son titre qu'une fois, en tête de la fenêtre ; la ligne en dessous donne son état (`done`, `needs attention`, `not yet`), la raison, et `Start` ou `Open`. Tant que cette machine n'a pas de hub, la fenêtre d'accueil s'ouvre à chaque lancement de l'app, et `Set up the hub` sur la ligne This machine has no hub yet du Summary la rouvre.

## 2. Connecter les agents du terminal : Connect agents

`Connect agents`, en bas de l'écran de fin, ouvre un assistant. Il rattache à ce hub les Claude Code et Codex que vous utilisez d'habitude dans le terminal, et donne un rôle et des instructions à l'agent par défaut et à chaque nœud. Les étapes sont Find → Choose → Changes → Check.

- Dans **Find**, choisissez les agents à rattacher. Claude Desktop figure aussi dans la liste.
- Dans **Choose**, quand vous choisissez un rôle, un brouillon d'instructions s'écrit dans la carte Instructions à côté. Le texte, tel que vous l'avez modifié, est utilisé tel quel.
- **Changes** montre le diff des fichiers qui vont changer et les réglages modifiés dans un tableau `Setting · Now · After`.
- Dans **Check**, voyez le résultat une fois les changements faits et, s'il ne vous convient pas, revenez en arrière avec `Undo`.

`later` vous amène au Summary du hub. Le même assistant reste disponible dans `<hub> settings › Roles and instructions` et dans la palette de commandes (⌘K). Dans le terminal, `hubctl mcp install` établit la même connexion ([Terminaux](terminals.md)).

## 3. Ajouter un nœud

Ajoutez un lieu où un agent travaillera. Au début, un seul dossier de projet suffit.

1. Choisissez Nodes dans la barre d’icônes et appuyez sur `+` (`Add a node`) dans son panneau. `Add a node` dans la palette de commandes (⌘K) et l'étape Add a node de `This device › Setup` ouvrent le même panneau.
2. Comme type, choisissez **Local folder**.
3. Avec `choose…` devant le champ du dossier, choisissez le dossier du projet dans l'arborescence que vous montre le hub.
4. Dans le champ agents, choisissez les agents qui travailleront dans ce nœud, puis créez-le.

Si le dossier contient un `CLAUDE.md` ou un `AGENTS.md`, une ligne apparaît dans le Summary pour vous demander si ce fichier doit devenir les instructions du hub (`accept`, `Edit instructions`, `dismiss`). Les autres types de nœuds sont décrits dans [Nœuds](pieces.md).

## 4. Confier un premier travail et l'approuver

Le travail se confie aux agents des terminaux. L'agent par défaut relaie les messages entre les sessions de ce hub et les autres hubs : la saisie de son écran est donc verrouillée au départ (voir plus bas).

1. Avec le `+` du panneau Terminals de la barre d’icônes, ouvrez le panneau d'un nouveau terminal, choisissez le dossier du projet et Claude Code (ou Codex), puis appuyez sur `open terminal`. Si vous êtes passé par Connect agents à l'étape 2, cet agent est rattaché au hub par le pont de terminal ([Terminaux](terminals.md)).
2. Dites à l'agent du terminal ce que vous voulez faire. Par exemple : « lance les tests dans le nœud dev et dis-moi le résultat ». L'agent confie le travail à la session du nœud avec les outils du hub, ou exécute des commandes dans le nœud.
3. Quand quelque chose au-delà de la lecture doit se faire dans le nœud (écrire un fichier, exécuter une commande), les règles d’approbation tranchent. Ce qui est réglé sur `ask` attend dans l'**Inbox** comme approbation. Un nombre s'affiche sur Inbox, dans la barre d’icônes, et une notification apparaît.
4. Dans l'Inbox, choisissez la ligne : elle montre quoi (la commande), où (le nœud) et pourquoi. Appuyez sur `Approve` ou `Deny` (vous pouvez joindre une note), ou remettez à plus tard avec `Later`. Au clavier, A approuve et D refuse. Certaines lignes, cependant, ne se décident qu'avec leurs propres boutons, comme les demandes de connexion, les propositions de flux et le travail envoyé par un autre hub ([Inbox](inbox.md)).

![Une approbation dans l'Inbox : l'agent d'un terminal veut exécuter une commande sur le nœud srv, avec Approve, Deny et Later.](/captures/guide/inbox.webp)

Une commande approuvée s'exécute exactement une fois, et le résultat reste dans **Decided** de l'Inbox, avec qui a décidé et ce qui s'est passé. Pour les détails, voyez [Inbox](inbox.md).

**Pour écrire directement à l'agent par défaut.** Sur l’onglet de l'agent par défaut de l’écran du hub (par exemple `claude-1`), la ligne « Typing to the default agent is off — give work through a terminal » et un lien `Terminals` occupent la place du champ de saisie. Pour lui écrire directement malgré tout, activez `Type to default agent`, tout à droite de la ligne d'en-tête de cet écran. L'état activé ne reste que sur cet appareil ([Hubs et agent par défaut](appliques.md)).

## Ce que vous voyez la première fois : cartes de guide et Try these first

La première fois que vous ouvrez le Summary, Terminals et l'Inbox, une courte carte de guide s'affiche une fois en haut : ce qu'est l'écran et à quoi il sert en deux phrases, un bouton pour essayer, `Close`, et un lien vers cette page du manuel. Sur le Summary, la carte du hub vient d'abord, puis, une fois fermée, celle des nœuds. Sur la carte des nœuds, `Make a KB folder` ouvre le formulaire de nouvelle collection de Documents et `Make an artifact folder` ouvre Add a node avec Artifact host choisi ; tous deux demandent d'abord le nom et l'emplacement, et les appuyer ne crée encore rien. Une carte fermée ne revient pas sur cet appareil ; `Show them again` sur la ligne `guide cards` de la page Apparence (Appearance) des réglages les fait revenir.

Sous Needs you, sur le Summary, la carte **Try these first** propose trois choses : ouvrir un terminal, créer un nœud de KB ou d'artefacts, et envoyer une question de test à l'Inbox (l'agent par défaut envoie une courte question). Chaque bouton agit une fois, seulement quand vous l'appuyez, et ce que le hub a déjà est coché tout seul. Quand les trois sont faites, ou si vous appuyez sur `Hide`, la carte disparaît. Les écrans des nœuds, de Terminals et de l'Inbox, tant qu'ils sont vides, disent en une phrase à quoi ils servent, avec un lien vers le manuel.

## Voir où vous en êtes : This device › Setup

**This device › Setup** montre sur un seul écran les quatre étapes ci-dessus (Set up the hub, Connect agents, Add a node, Other devices & hubs). Chaque étape porte `done`, `needs attention` (avec une ligne d'explication) ou `not yet`, et `Open` ou `Start` vous permet de reprendre là où vous vous étiez arrêté. La carte Setup du Summary du hub montre la même chose sur une ligne, et disparaît quand les quatre sont terminées.

Dans l'app de bureau, le bouton `Réglages` au pied de la barre d’icônes ouvre cette page Setup tant qu'il reste une des quatre étapes, et une fois tout terminé, la dernière page que vous avez regardée dans la fenêtre de réglages. `Settings…` dans le menu de l'app (⌘, ; sous Windows et Linux, Ctrl+,) fait de même.

Sous les quatre étapes se trouve une ligne à part, **Skills and plugins**. Ce n'est pas indispensable pour utiliser Quilt, elle ne compte donc pas comme une étape ; `Open` ouvre les plugins et les skills installés par les agents de cette machine ([Skills et plugins](skills.md)).

## À lire ensuite

- Pour approuver depuis le téléphone : [Téléphone et appareils](phone.md).
- Pour élargir ou restreindre ce qu'un agent fait sans demander : [Règles d’approbation et approbations](gate-policy.md).
- Pour ouvrir un terminal dans l'app et y lancer un agent : [Terminaux](terminals.md).
- Pour répartir un gros travail entre plusieurs terminaux : [Répartir le travail](work-split.md).
