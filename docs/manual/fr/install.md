---
title: Installer, mettre à jour, revenir en arrière
description: Comment mettre en place un hub sur Mac, bureau Linux, Windows et serveur Linux, passer à une nouvelle version et revenir à la précédente. Ce qui fonctionne sur chaque système d'exploitation.
---

# Installer, mettre à jour, revenir en arrière

Quel que soit le système d'exploitation, mettre en place un hub revient au même `hub init`. Sur Mac et sur bureau Linux, `Réglages › Installation, mise à jour et sauvegarde` dans l'app le présente sous forme d'écran ; sous Windows, c'est une ligne `install.ps1` qui l'appelle, et sur un serveur Linux sans écran, c'est le shell. Le relancer sur un hub déjà en place, c'est une mise à jour. La mise à jour indique d'abord ce qui change, sauvegarde les réglages et le binaire précédent, et `hub rollback` revient en arrière.

## Ce qu'il vous faut

| Machine | Ce qu'il faut |
|---|---|
| Mac | Apple silicon. Un agent installé et connecté (Claude Code · Codex · Antigravity) qui servira d'agent par défaut. Tailscale pour relier d'autres appareils. Docker Desktop pour les nœuds conteneur, QEMU pour les nœuds VM, tmux pour les sessions shell |
| Bureau Linux | L'app n'a pas encore été vérifiée sur une vraie machine (voir plus bas). Un agent et Tailscale. `wl-clipboard` ou `xclip` pour coller des images dans le terminal. KVM et QEMU pour les nœuds VM, Docker pour les nœuds conteneur |
| PC Windows | Claude Code, Tailscale. Avec Git for Windows, les sessions shell tournent sous bash |
| Serveur Linux | Un agent et Tailscale. KVM et QEMU pour les nœuds VM |
| Serveur à rattacher comme ordinateur en lecture seule | Un chemin jusqu'au hub (Tailscale ou autre) et `curl`. Aucun agent n'est nécessaire |

## Mac

1. [Téléchargez Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg) (Apple silicon), ouvrez-le et placez Quilt dans le dossier Applications.
2. Ouvrez Quilt. L'app Mac est signée avec un Developer ID et notarisée par Apple : macOS demande seulement une fois s'il faut ouvrir une app téléchargée depuis Internet.
3. S'il n'y a pas de hub, la vérification de première installation de `Réglages › Installation, mise à jour et sauvegarde` apparaît. Vérifiez l'agent par défaut, les autres appareils, le service d'arrière-plan et ce que l'agent par défaut peut faire, puis appuyez sur `Configurer le hub`. L'ordre détaillé est dans [Premiers pas](getting-started.md).

Si vous avez besoin de nœuds VM ou conteneur, les groupes Nœuds à machine virtuelle et Nœuds conteneur de la même partie indiquent ce qui manque, et vous y obtenez aussi les images.

Le groupe **Autorisations** de la même partie montre ce que macOS a accordé à Quilt : Files and folders (accès complet au disque), Screen recording (agents qui capturent l'écran), Automation (agents qui pilotent d'autres apps), Local network. Sur chaque ligne, `Ouvrir les Réglages Système` ouvre l'endroit correspondant des Réglages Système.

Le hub d'un Mac mis en place avec l'app est un programme contenu dans l'app, que l'app enregistre comme son propre élément de connexion (un agent launchd). Il apparaît donc sous le nom Quilt dans les éléments de connexion et la liste des autorisations des Réglages Système. Si vous mettez à jour ou déplacez l'app, elle l'enregistre de nouveau à son prochain lancement.

## Bureau Linux

C'est la même app, avec les mêmes écrans que sur Mac. La release existe sous deux formes.

- **AppImage** : donnez-lui le droit d'exécution (`chmod +x`) et ouvrez-la. L'app détecte elle-même les nouvelles versions, et vous passez à la nouvelle avec `télécharger et redémarrer` sur la ligne de l'app dans Installation et mise à jour.
- **.deb** : installez-le avec `sudo apt install ./Quilt_….deb`. Pour une nouvelle version, téléchargez-la à la main et réinstallez-la.

Le hub tourne comme service utilisateur systemd. Pour qu'il continue de tourner après la déconnexion, un administrateur exécute `sudo loginctl enable-linger <utilisateur>`. L'app n'installe pas elle-même de paquets système ; s'il en manque, elle affiche une ligne `sudo apt install …`. Le code de l'app de bureau Linux est prêt, mais la compilation et l'exécution sur une vraie machine restent à vérifier.

## Windows

Décompressez le zip de la release (`quilt-windows-amd64.zip`) et, dans PowerShell, depuis ce dossier :

```powershell
powershell -ExecutionPolicy Bypass -File .\install.ps1 -Device my-mac
```

Le script débloque les fichiers, vérifie Claude Code et Tailscale et exécute `hub init`. `hub init` met en place le hub comme tâche planifiée qui démarre sous votre compte à l'ouverture de session, sans droits d'administrateur. Le script affiche ensuite un code de connexion pour la machine nommée avec `-Device`. Un hub Windows est un hub sans app : collez donc ce code dans `Hub sans l'app`, dans la console du Mac. Le champ se trouve dans le volet replié `Avancé — une adresse absente de la liste · un hub sans l'app · un code de connexion`, en bas de l'écran de connexion de `Connecter un autre hub`, à la quatrième étape de `Réglages › Démarrer` ([Passations et liaison de hubs](handoffs.md)).

## Serveur Linux

```bash
tar xzf quilt-linux-amd64.tar.gz && quilt-linux-amd64/bin/hub init
```

Le hub tourne comme service utilisateur systemd. Le premier nœud s'ajoute avec `hubctl piece add <nom> --folder <dossier>`. Ce que fait l'écran de vérification de l'app, le shell le fait avec des arguments.

```bash
hub init --plan          # ce qui change et ce qui reste, les candidats à l'agent par défaut et leur connexion. Ne change rien
hub init --lead codex    # met en place avec l'agent par défaut choisi : auto (par défaut), claude, codex, antigravity, none
hub init --listen none   # n'accepte pas les autres appareils
```

## Un serveur comme ordinateur en lecture seule

Sur un serveur Linux qui doit seulement envoyer son environnement, sans y mettre en place de hub, installez uniquement `quilt-piece`. Dans Ajouter un nœud sur le hub, choisissez `Un autre ordinateur` › `Il se connecte de son côté` et cochez `Envoi seul — il envoie son état et ses listes, et n’exécute rien`. Le hub vous donne alors la ligne à coller sur le serveur ([Nœuds](pieces.md)).

## Ce qui fonctionne sur chaque système d'exploitation

| Fonction | Mac | Linux | Windows |
|---|---|---|---|
| Première installation | App, ou `hub init` | App sur bureau, `hub init` sur serveur | `install.ps1` |
| Hub comme service | Élément de connexion de l'app (launchd). Mis en place avec `hub init`, un service launchd | Service utilisateur systemd | Tâche planifiée Windows (sans droits d'administrateur) |
| Sessions shell | tmux | tmux | bash si Git Bash est présent, sinon PowerShell |
| Terminal dans l'app (continue une fois fermé) | Oui | Inclus dans la version, pas encore vérifié | Non |
| Nœuds conteneur | Docker Desktop | Docker | Docker Desktop (WSL2), pas encore vérifié |
| Nœuds VM | QEMU + HVF | QEMU + KVM | Non |
| Ordinateurs en lecture seule (côté serveur) | Non | Oui | Non |
| App console | Oui (notarisée) | AppImage · .deb, pas encore vérifié | Code prêt seulement, pas encore vérifié |

Une fonction absente renvoie, quand vous essayez de l'utiliser, une erreur indiquant qu'elle n'existe pas encore sur cette plateforme.

Une étape de commande d'un flux sur un nœud Windows demande Git Bash : sans lui, ou avec `QUILT_WINDOWS_SHELL=powershell`, l'étape s'arrête et dit pourquoi.

## Mettre à jour

Refaire la même installation, c'est mettre à jour. Quand le hub est plus ancien que celui que contient l'app, l'app Mac ou Linux installée le met à jour toute seule à son démarrage, et le Summary dit comment cela s'est passé ; en cas d'échec, le Summary dit pourquoi, avec `Réessayer`. Là où l'app ne peut pas le faire, comme pour un hub que vous lancez à la main, le Summary affiche à la place une ligne `Mettre à jour le hub`. Appuyez dessus, et le bloc Mettre à jour le hub en haut de `Réglages › Installation, mise à jour et sauvegarde` vous montre, avant que vous n'appuyiez sur quoi que ce soit :

- **Ce qui change** : la version du binaire, le mod des règles d’approbation, les éléments des images, le redémarrage.
- **Ce qui reste** : les réglages, les règles d’approbation, les jetons et la clé du hub, les appareils · l'état · l'historique, les nœuds.

Avant de remplacer le binaire, la mise à jour copie les réglages · jetons · clés · état et le binaire précédent dans `~/.quilt/backups/<horodatage>-<version précédente>` (les trois plus récentes sont conservées) ; à la fin, elle vérifie que les réglages · les règles d’approbation · les jetons · les clés sont intacts et vous le dit. Dans le shell, `hub init --plan` indique la même chose. Les autres hubs de cette machine qui tournaient sont relancés avec le même binaire. Les terminaux ouverts ne sont pas coupés par la mise à jour.

### Ce qui a changé et ce qu'il reste à faire

Chaque version a un journal des changements : ce qui est nouveau, ce qui a changé, ce qui a été corrigé, et ce qu'il faut faire après la mise à jour. Avant la mise à jour, la carte de la nouvelle version dans `Réglages › Installation, mise à jour et sauvegarde` en montre trois lignes, ce qu'il faut faire (l'obligatoire d'abord) et `Journal des modifications complet` ; une version antérieure aux journaux montre ses notes seules.

Après la mise à jour, la première fois que le hub démarre avec la nouvelle version, il laisse un avis dans l'Inbox : `Quilt a été mis à jour : ce qui a changé et ce qu’il reste à faire`. Si vous avez sauté des versions (de 1.0.0-beta.14 à 17), elles sont dans un seul avis, une partie chacune ([Inbox](inbox.md)). La console l'affiche aussi une fois : une petite fenêtre en haut à droite (qui arrive du bas sur un téléphone). S'il y a quelque chose que vous devez faire, ou si vous avez sauté des versions, c'est la page de mise à jour qui s'ouvre.

Quand l'app du téléphone est plus ancienne que le hub, une ligne sous la barre du haut du téléphone le dit (`Hub 1.0.0-beta.17 : mettez cette app à jour pour profiter des nouveautés`), et la ligne de ce téléphone dans `Réglages › Appareils et autres hubs › Mes appareils` sur le Mac dit la même chose. Un hub connecté d'une version plus ancienne a la même ligne sur sa carte. Un agent qui se connecte pour la première fois après la mise à jour apprend une fois quels outils ont changé, et lit le journal avec `hub_docs`.

## Revenir en arrière

```bash
hub rollback            # revient au binaire de la sauvegarde la plus récente
hub rollback --files    # revient aussi aux réglages · jetons · clés · état de cette sauvegarde
hub rollback --list     # liste des sauvegardes
```

Sans `--files`, les réglages modifiés après la mise à jour sont conservés. Pour ramener un seul réglage à une version antérieure, restaurez cette version dans `Réglages › Installation, mise à jour et sauvegarde › Sauvegarde et déplacement`.

Une sauvegarde de mise à jour contient aussi une copie de `quilt.db`. `hub rollback --files` ne supprime pas le `quilt.db` actuel : il le déplace dans `replaced/<heure>/` puis remet celui de la sauvegarde. La version qui a déplacé les enregistrements dans `quilt.db` (2026-12-15) importe une fois les anciens fichiers (`transcript.jsonl`, `terminals.json`, `state.json`) à son premier démarrage et continue de les écrire pendant cette version. Ainsi, si vous revenez à la version précédente, les enregistrements, le courrier et l'état de l'intervalle sont toujours là. Quand vous remettez à jour, ce que la version précédente a écrit entre-temps entre aussi dans `quilt.db`.

## Le dossier du hub

Tout ce qu'utilise le hub se trouve dans `~/.quilt` (sous Windows, `%USERPROFILE%\.quilt`). Les hubs supplémentaires créés sur une même machine se trouvent dans `~/.quilt/appliques/<nom>/`, avec la même structure. Ne modifiez pas les fichiers de ce dossier à la main : passez par les Réglages de l'app ou par `hubctl`.

| Emplacement | Contenu |
|---|---|
| `hub.json` | Réglages du hub, des agents, des nœuds et des tâches planifiées |
| `policy.json` | Règles d’approbation |
| `operator.token` | Le jeton de la personne (l'opérateur). Il ne quitte jamais cette machine |
| `quilt.db` | Enregistrements, courrier des terminaux et état du hub (depuis la version du 2026-12-15). Quand les enregistrements dépassent 200 Mo, les plus anciens vont dans `quilt-archive-<date>.db`, à côté, et ne sont pas supprimés. Les tailles se voient dans `Réglages › Installation, mise à jour et sauvegarde › Stockage` |
| `history/`, `backups/` | Versions précédentes des réglages, sauvegardes d'avant mise à jour |
| `lead/work/` | Le dossier où travaille l'agent par défaut |
