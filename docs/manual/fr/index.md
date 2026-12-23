---
title: Manuel de Quilt
description: De la première installation de Quilt aux fonctions de tous les jours, jusqu'à ce qu'il faut faire quand quelque chose ne va pas. Une page par chapitre.
---

# Manuel de Quilt

Quilt est un outil qui réunit, sur un hub par appareil, les agents IA que vous utilisez avec votre propre abonnement (Claude Code, Codex, Antigravity). Le hub lance les sessions d'agent, transmet le travail d'une session à l'autre, et bloque par une politique ce qu'un agent veut faire ou le soumet à une personne. Tout ce qui demande votre intervention arrive dans une seule Inbox, et vous décidez là, sur le Mac comme sur le téléphone.

![Le Summary d'un hub : ce qui vous attend, les nœuds et leurs états, le travail récent avec ce qui reste ouvert, et les tâches planifiées.](/captures/guide/applique.webp)

## Comment lire ce manuel

Si vous débutez, commencez par [Premiers pas](getting-started.md). Vous y suivrez d'un trait la mise en place du hub, la connexion des agents, la première passation de travail et son approbation dans l'Inbox. Ensuite, choisissez le chapitre de la fonction dont vous avez besoin.

| Chapitre | À lire quand |
|---|---|
| [Premiers pas](getting-started.md) | vous installez Quilt pour la première fois et confiez un premier travail |
| [Hubs et agent par défaut](appliques.md) | vous voulez comprendre les écrans de la console, trouver un réglage ou changer d'agent par défaut |
| [Nœuds](pieces.md) | vous ajoutez un ordinateur (celui-ci ou un autre) et les dossiers, conteneurs et machines virtuelles qu'il contient |
| [Terminaux](terminals.md) | vous ouvrez un terminal dans l'app, le laissez tourner une fois fermé, rattachez son agent au hub, et le faites passer dans une nouvelle conversation quand la sienne est pleine |
| [Inbox](inbox.md) | vous traitez approbations, questions, travail reçu, fichiers et propositions, ou consultez vos décisions passées |
| [Règles d’approbation et approbations](gate-policy.md) | vous décidez ce qu'un agent peut faire sans demander et ce qui doit attendre une personne |
| [Passations et liaison de hubs](handoffs.md) | vous envoyez du travail et des messages entre sessions, vers une autre de vos machines ou vers le hub d'un collègue |
| [Répartir le travail](work-split.md) | vous répartissez un gros travail entre plusieurs terminaux |
| [Envoyer des fichiers entre hubs](files.md) | vous envoyez et recevez des fichiers avec le hub d'une autre machine |
| [Documents et recherche dans la KB](documents.md) | vous rassemblez et cherchez des documents, les interrogez, et examinez les propositions des sessions |
| [Flux et partage de flux](flows.md) | vous faites d'un travail répétitif un graphe que vous exécutez, et le partagez avec des hubs reliés |
| [HighFive et Jobs](highfive.md) | vous faites répondre quelqu'un à votre place pendant votre absence, ou lancez du travail selon un calendrier |
| [Skills et plugins](skills.md) | vous consultez et modifiez les plugins · skills installés par les agents |
| [Téléphone et appareils](phone.md) | vous rattachez au hub l'app du téléphone ou un autre PC qui n'a que l'app |
| [Installer, mettre à jour, revenir en arrière](install.md) | vous installez selon le système d'exploitation, passez à une nouvelle version ou revenez à la précédente |
| [Dépannage et questions fréquentes](troubleshooting.md) | le hub est injoignable ou quelque chose ne s'affiche pas |
| [Glossaire](glossary.md) | vous cherchez le sens de mots comme hub, nœud ou pont |
| [Conditions des éditeurs et avertissement](vendor-terms.md) | vous voulez savoir ce que Quilt respecte au regard des conditions de chaque éditeur, et ce dont il n'est pas responsable |

## Les noms d'écrans et la langue

Les titres d'écrans, menus, boutons et états de Quilt sont en anglais, quelle que soit la langue, à une exception près : les réglages (leurs pages, sections et champs) et les étapes et boutons de l'assistant de configuration s'affichent dans la langue de l'écran. Les autres noms d'écrans, ce manuel les écrit tels qu'ils apparaissent dans l'app. Un emplacement des réglages s'écrit avec les titres anglais que portent les liens de la console ; ces noms anglais servent aussi à chercher dans les réglages. Par exemple, `<hub> settings › Node approval rules` désigne la section Node approval rules (dans la partie Safety) des réglages de ce hub, avec le nom du hub à la place de `<hub>` (la console affiche `alpha settings › Node approval rules`). Ceux de This device s'écrivent comme `This device › Notifications`. Les réglages du hub sont, dans l'app de bureau, les parties Hub de la fenêtre de réglages à part (⌘, ou Ctrl+,, ou Réglages au pied de la barre d’icônes) dans l'app de bureau, Réglages au pied de la barre d’icônes dans un navigateur, et `Settings ↗` sur l'écran du hub ou Réglages dans le menu ≡ sur le téléphone. Les phrases d'explication sont traduites en français.

## Ce qui compose Quilt

- **Hub.** Un service d'arrière-plan qui tourne à raison d'un par appareil. Il lance les sessions d'agent, garde une trace de ce qui se passe et se relie aux autres hubs. Dans le panneau de la console, la liste de chaque zone est groupée par hub.
- **Console.** L'app qui permet de voir et de piloter le hub. Les apps de bureau Mac et Linux, les apps iPhone et Android et le navigateur utilisent les mêmes écrans.
- **Nœud.** Un lieu où un agent travaille à l'écart du reste. Ce peut être un dossier sur cette machine, un conteneur, une machine virtuelle, une autre machine ou un dossier de documents.
- **hubctl.** La commande qui fait la même chose depuis un terminal. Sur la machine du hub, `~/.quilt/bin/hubctl` atteint ce hub sans aucune configuration.

Le sens des mots est rassemblé dans le [Glossaire](glossary.md).

*Les écrans ont été capturés par les tests de bout en bout de la console sur des hubs de test. Des noms comme alpha, beta et dev sont des données de test, et les noms de machine, chemins, adresses et codes sont masqués.*
