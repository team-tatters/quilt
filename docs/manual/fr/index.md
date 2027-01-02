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
| [Terminaux](terminals.md) | vous ouvrez un terminal dans l'app, le laissez tourner une fois son onglet fermé, rattachez son agent au hub, et le faites passer dans une nouvelle conversation quand la sienne est pleine |
| [Inbox](inbox.md) | vous traitez approbations, questions, travail reçu, fichiers et propositions, ou consultez vos décisions passées |
| [Règles d’approbation et approbations](gate-policy.md) | vous décidez ce qu'un agent peut faire sans demander et ce qui doit attendre une personne |
| [Passations et liaison de hubs](handoffs.md) | vous envoyez du travail et des messages entre sessions, vers une autre de vos machines ou vers le hub d'un collègue |
| [Répartir le travail](work-split.md) | vous répartissez un gros travail entre plusieurs terminaux |
| [Envoyer des fichiers entre hubs](files.md) | vous envoyez et recevez des fichiers avec le hub d'une autre machine |
| [Documents et recherche dans la KB](documents.md) | vous rassemblez et cherchez des documents, les interrogez, et examinez les propositions des sessions |
| [Flux et partage de flux](flows.md) | vous faites d'un travail répétitif un graphe que vous exécutez, et le partagez avec des hubs reliés |
| [HighFive et Jobs](highfive.md) | vous faites répondre quelqu'un à votre place pendant votre absence, ou lancez du travail selon un calendrier |
| [Modèles locaux](local-models.md) | vous faites tourner des agents ou des brouillons sur votre propre serveur de modèles |
| [Skills et plugins](skills.md) | vous consultez et modifiez les plugins et skills installés par les agents |
| [Téléphone et appareils](phone.md) | vous rattachez au hub l'app du téléphone ou un autre PC qui n'a que l'app |
| [Installer, mettre à jour, revenir en arrière](install.md) | vous installez selon le système d'exploitation, passez à une nouvelle version ou revenez à la précédente |
| [Dépannage et questions fréquentes](troubleshooting.md) | le hub est injoignable ou quelque chose ne s'affiche pas |
| [Glossaire](glossary.md) | vous cherchez le sens de mots comme hub, nœud ou pont de terminal |
| [Politique de confidentialité (en anglais)](https://quilt.tatters.io/docs/privacy/) | vous voulez savoir ce qui est conservé sur votre machine et ce qui en sort |
| [Conditions des éditeurs et avertissement](vendor-terms.md) | vous voulez savoir ce que Quilt respecte au regard des conditions de chaque éditeur, et ce dont il n'est pas responsable |

## Les noms d'écrans et la langue

Les réglages (leurs pages, sections et champs), les étapes et boutons de l'assistant de configuration et beaucoup d'autres noms d'écrans s'affichent dans la langue de l'écran. Ce manuel écrit en français les noms des réglages ; la plupart des autres noms d'écrans, il les écrit tels qu'ils apparaissent sur un écran en anglais. Un emplacement des réglages s'écrit avec les vrais titres de sa page et de sa section, par exemple `Réglages › Approbations et sécurité › Règles d'approbation des nœuds`. Les réglages sont uniques : ceux du hub choisi en tête et ceux de cet appareil sont sur les mêmes pages. Dans l'app de bureau, ils forment une fenêtre de réglages à part. Ouvrez-la avec ⌘, ou Ctrl+,, ou avec Réglages au pied de la barre d’icônes. Dans un navigateur, appuyez sur Réglages au pied de la barre d’icônes. Sur le téléphone, utilisez `Settings ↗` sur l'écran du hub ou Réglages dans le menu ≡.

## Ce qui compose Quilt

- **Hub.** Un service d'arrière-plan qui tourne sur chaque ordinateur, avec ses nœuds et son agent par défaut. Il lance les sessions d'agent, garde une trace de ce qui se passe et se relie aux autres hubs. Dans le panneau de la console, la liste de chaque zone est groupée par hub.
- **Console.** L'app qui permet de voir et de piloter le hub. Les apps de bureau Mac et Linux, les apps iPhone et Android et le navigateur utilisent les mêmes écrans.
- **Nœud.** Un ordinateur sur lequel le hub exécute des commandes ou qu'il surveille : cet ordinateur ou un autre. Les agents travaillent dans les dossiers, conteneurs et machines virtuelles qu'il contient.
- **hubctl.** La commande qui fait la même chose depuis un terminal. Sur la machine du hub, `~/.quilt/bin/hubctl` atteint ce hub sans aucune configuration.

Le sens des mots est rassemblé dans le [Glossaire](glossary.md).

*Les écrans ont été capturés par les tests de bout en bout de la console sur des hubs de test. Des noms comme alpha, beta et dev sont des données de test, et les noms de machine, chemins, adresses et codes sont masqués.*
