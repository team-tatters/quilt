# Quilt

Langues : [English](README.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [简体中文](README.zh.md) · [Español](README.es.md) · **Français**

Quilt est une app Mac qui réunit, sur un hub par machine, les agents IA que vous utilisez avec votre propre abonnement (Claude Code, Codex, Antigravity).
Le hub lance les sessions d'agent et transmet le travail de l'une à l'autre ; ce qu'un agent ne doit pas faire, les règles d'approbation le bloquent ou vous le demandent d'abord.
Tout ce qui demande votre intervention arrive dans une seule Inbox, et vous décidez là.

![L'Overview d'un hub : ce qui vous attend, les agents par défaut claude-1 et codex-1, les nœuds et leurs états, le travail récent et les tâches planifiées.](captures/guide/applique.webp)

**[Télécharger Quilt.dmg](https://github.com/team-tatters/quilt/releases/latest/download/Quilt.dmg)** (Apple silicon) · [Manuel](https://quilt.tatters.io/fr/docs/) · [Premiers pas](docs/manual/fr/getting-started.md) · [Versions](https://github.com/team-tatters/quilt/releases)

Ce dépôt contient les versions signées et notarisées de l'app, le manuel et le guide pour les agents. Le code source n'est pas public.

## Installer

1. Téléchargez `Quilt.dmg` depuis la [dernière version](https://github.com/team-tatters/quilt/releases/latest).
2. Ouvrez-le et déplacez Quilt dans le dossier Applications.
3. Au premier lancement, mettez en place le hub de ce Mac dans This device › Install and update.

Chaque version est signée avec Developer ID Application: Tatters Lab INC. et notarisée par Apple.

## Ce qu'il vous faut

- Un Mac Apple silicon.
- Un agent qui servira d'agent par défaut (Claude Code, Codex ou Antigravity), installé et connecté avec votre propre abonnement.
- Tailscale, pour relier un téléphone ou d'autres machines.
- Au besoin : Docker Desktop pour les nœuds conteneur, QEMU pour les nœuds VM, tmux pour les sessions shell.

Le détail, et ce qu'il faut sur les autres systèmes, se trouve dans [Installer, mettre à jour, revenir en arrière](docs/manual/fr/install.md).

## Un aperçu

| | |
|---|---|
| ![Une approbation dans l'Inbox : l'agent d'un terminal veut lancer une commande sur le nœud srv, avec Approve, Deny et Later.](captures/guide/inbox.webp) | ![Les règles d'approbation : un tableau avec allow, ask ou deny sur chaque règle, et une case pour essayer un appel avant d'enregistrer.](captures/guide/gate.webp) |
| **Inbox.** Approbations, questions et travail qui vous est confié, décidés au même endroit. | **Règles d'approbation.** Ce que les agents peuvent faire sans demander, et ce qui vous attend. |
| ![Un nouveau flux esquissé par un modèle d'aide local sur le canevas Flows : des étapes ask, http et respond, et les champs laissés vides marqués à revoir.](captures/value/flows.webp) | ![Relier un autre hub : choisir à qui appartient la machine et ce que chaque côté peut faire ; rien ne change tant qu'une personne de l'autre côté ne l'a pas permis.](captures/guide/handoffs.webp) |
| **Flux.** Faites du travail répété un graphe que le hub exécute. | **Relier des hubs.** Confiez du travail à vos autres machines ou au hub d'un collègue. |

## Documentation

- Le [manuel](https://quilt.tatters.io/fr/docs/) sur quilt.tatters.io, en six langues. Les mêmes pages sont dans ce dépôt sous [docs/manual](docs/manual/fr/index.md).
- [Premiers pas](docs/manual/fr/getting-started.md) : de la mise en place du hub à l'approbation de votre premier travail.
- [Dépannage et questions fréquentes](docs/manual/fr/troubleshooting.md).
- [Quilt for agents](docs/agent/index.md) (en anglais) : ce qu'un agent fait dans Quilt et les outils du hub qu'il utilise.

## Mettre à jour

L'app vérifie elle-même les nouvelles versions. Quand il y en a une, This device en bas de la barre latérale porte une marque ; appuyez sur `download and restart` dans This device › Install and update, et l'app la télécharge puis redémarre. Si l'app embarque un hub plus récent, l'app installée met à jour elle-même le hub de cette machine au démarrage, et le Summary dit comment cela s'est passé. Là où elle ne le peut pas, par exemple pour un hub que vous lancez à la main, le Summary affiche une ligne `update the hub`, et le hub change lorsque vous le mettez à jour à cet endroit.

## Fichiers de chaque version

| Fichier | À quoi il sert |
|---|---|
| `Quilt.dmg` | Première installation |
| `Quilt.app.tar.gz`, `Quilt.app.tar.gz.sig` | La mise à jour que l'app télécharge quand vous appuyez sur `download and restart`, et sa signature |
| `latest.json` | Les informations sur la dernière version, que l'app demande |
| `quilt-pieces-<platform>.tar.gz`, `.minisig` | Les programmes de nœud pour les machines Linux et Windows que l'app n'embarque pas, et leurs signatures |

## Retours et sécurité

Signalez un bug ou demandez une fonctionnalité avec une [issue](https://github.com/team-tatters/quilt/issues/new/choose). Signalez une vulnérabilité en privé, comme l'explique [SECURITY.md](SECURITY.md).

## Conditions d'utilisation

© Tatters Lab INC. All rights reserved.

Quilt exécute Claude Code, Codex et Antigravity sous les conditions de chaque éditeur ; ce que Quilt respecte et les limites de sa responsabilité : [Conditions des éditeurs et avertissement](https://quilt.tatters.io/fr/docs/vendor-terms/).
