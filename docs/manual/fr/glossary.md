---
title: Glossaire
description: Le sens des mots utilisés dans Quilt, comme hub, nœud, agent par défaut, pont de terminal ou HighFive.
---

# Glossaire

Quilt réunit sur un hub par ordinateur les lieux où travaillent les agents (les nœuds) et relie les hubs entre eux. La deuxième colonne de ce tableau donne le mot que vous voyez sur un écran en anglais ; dans une autre langue, les réglages, l'assistant de configuration et beaucoup d'autres noms d'écran s'affichent dans la langue de l'écran.

| Terme | À l'écran | Signification |
|---|---|---|
| Hub | hub | Le service d'arrière-plan d'un appareil, avec ses nœuds et son agent par défaut. Il lance les sessions d'agent, transmet le travail, garde l'historique et se relie aux autres hubs. À l'écran chaque hub est une ligne du panneau Hubs, son agent par défaut est dans l'onglet Agents de l'écran du hub, et ses nœuds sont groupés par hub dans le panneau Nodes. Un hub tourne sur chaque ordinateur, et plusieurs hubs sur un même ordinateur fonctionnent aussi |
| Nœud | node | Un ordinateur sur lequel le hub exécute des commandes ou qu'il surveille. Il se décrit par emplacement, connexion et autorisation. À l'écran, la liste des nœuds s'appelle Nodes |
| Ordinateur | This computer · Other computer | Une ligne de la liste des nœuds. Chaque hub a un `Cet ordinateur`, qui ne peut pas être supprimé ; tout autre ordinateur affiche `connecté` ou `non connecté` |
| Emplacement · connexion · autorisation | Place · Connection · Permission | Les trois mots d'un ordinateur : où il est, comment le hub l'atteint et jusqu'où un agent peut aller |
| Emplacements d’exécution | Places to run | Dans un ordinateur, là où un agent travaille à l'écart du reste : un dossier, un conteneur, une machine virtuelle |
| Agent par défaut | default agent | La session propre du hub, et non celle d’un nœud (`claude.main`, `codex.main`, `antigravity.main`). Il reçoit le travail et démarre au premier message, pas avec le hub. À l'écran, il apparaît sous un nom comme `claude-1` |
| Session | session | Une session d'agent (Claude Code · Codex · Antigravity lancé par le hub), une session shell (chaque tour est une commande et la sortie est la réponse), ou une conversation qu'une personne mène dans un terminal |
| Console | console | L'app qui permet de voir et de piloter le hub. Les apps Mac · Linux, l'app du téléphone et le navigateur ont les mêmes écrans |
| Appareil | device | Un écran qui voit et pilote le hub depuis ailleurs : un téléphone, un PC qui fait tourner l'app sans hub. Il se rattache avec un code de connexion |
| Inbox | Inbox | L'endroit où arrive tout ce qui demande l'intervention d'une personne : approbations, questions, propositions, travail reçu, notifications |
| Approbation | approval | Une personne autorise ou refuse ce qu'un agent veut faire. Elle attend dans l'Inbox |
| Règles d’approbation | Approval rules | Le tableau de règles qui décide allow · ask · deny pour chaque appel d'un agent |
| Passation | handoff | Une session confie du travail à une autre session, et le destinataire la clôt avec un résultat. Avec envoyer (send) et demander (ask), c'est l'une des trois façons de transmettre du travail |
| Pont de terminal | terminal bridge | La place sur le hub d'un agent qu'une personne a lancé dans un terminal (`term.<dossier>`). Les requêtes y passent, et c'est l'agent de ce terminal qui les lit et y répond |
| Processus gardien | quilt-term | Le processus qui tient les terminaux de l'app. Il les fait continuer de tourner même quand l'app ou le hub redémarre |
| HighFive | HighFive | Un mode du hub qui, pendant votre absence, répond à votre place aux approbations et aux questions, dans la portée, la liberté et le délai que vous avez fixés |
| Tâche planifiée | Jobs | Envoie un prompt ou exécute un flux selon un calendrier ou un webhook |
| Flux | Flows | Un graphe qui relie sous forme d’étapes des agents, des personnes, du code et des requêtes (Beta). Une version approuvée peut être partagée avec un hub relié |
| Répartition du travail | work split | Un plan de répartition par lequel l'agent d'un terminal (le builder) divise un travail entre plusieurs terminaux. Rien ne part tant qu'une personne ne l'a pas vérifié et n'a pas appuyé sur Run |
| Builder | builder | L'agent de terminal qui soumet le plan d'une répartition du travail |
| Continuation | Terminal continuity | Faire passer un agent dont la conversation est pleine dans une nouvelle conversation, avec un fichier de passation. Pour un terminal, le passage prend la forme d'une proposition, et c'est une personne ou HighFive qui décide |
| Rappel de courrier | New hub mail | Quand la boîte aux lettres d'un terminal au repos contient du courrier, le hub tape une ligne dans le terminal pour le signaler |
| Collection de documents | collection | Un ensemble de documents dans Documents. Un dossier désigné, ou des fichiers téléversés |
| Modèle d'assistance | Helper model | Le modèle qui rédige les brouillons des flux, des instructions de HighFive et d'Explain. Il ne décide de rien |
| Serveurs de modèles | Model servers | Les adresses de modèles. Les LM Studio, Ollama et SGLang trouvés sur cet ordinateur et les adresses compatibles OpenAI que vous avez ajoutées sont dans une seule liste dans `Réglages › Agents et modèles › Serveurs de modèles`. Ce ne sont pas des nœuds ([Modèles locaux](local-models.md)) |
| Fonctions de base | Basic features | Les documents et les artefacts. Là où tableaux, maquettes et recherche gardent leurs fichiers ; ce ne sont pas des nœuds. Sur le téléphone, `Réglages › Fonctions de base` ; sur les autres écrans, Documents et Artifacts de la barre d'icônes |
| Skills et plugins | Skills and plugins | Les plugins · marketplaces · skills installés par les agents. Seule une personne applique les changements ; les agents ne font que proposer |
| Code de connexion | connection code | Un code à usage unique qui relie un appareil ou un hub. Il ne sert qu'une fois, dans les 10 minutes |
| Carte de connexion | connection card | La carte qui montre un hub relié et les autorisations dans chaque sens. Elle se trouve dans `Réglages › Appareils et autres hubs › Autres hubs` |
| Tout dans les deux sens | Everything both ways | Une liaison de hubs où chacun ouvre les écrans et les terminaux de l'autre, et où le travail envoyé s'exécute aussitôt |
| Seulement envoyer du travail | Only send work | Une liaison de hubs où chacun ne fait que confier du travail à l'autre, et où ce travail attend que l'autre le laisse entrer |
| Lecture seule | View only | Une autorisation : seuls l'état et les listes de l'autre côté arrivent ; aucune commande ne s'exécute et aucun terminal ne s'ouvre. Un serveur qui se connecte depuis son côté peut l'avoir |
| hubctl | hubctl | La commande qui pilote le hub depuis un terminal |
| Dossier du hub | `~/.quilt` | Le dossier qui contient les réglages, les jetons et l'historique qu'utilise le hub |
