---
title: Passations et liaison de hubs
description: Envoyer, demander et confier entre sessions, et relier votre hub à une autre de vos machines ou au hub d'un collègue. Full trust et Send work, les autorisations une par une, le chemin des messages, la carte de connexion.
---

# Passations et liaison de hubs

Les sessions se transmettent le travail de trois façons : **envoyer**, **demander** (la réponse revient dans le même appel) et **confier** (le destinataire clôt la passation avec un résultat). Qui a transmis quoi à qui reste dans l'historique jusqu'au bout. Une fois relié à un autre hub (une autre de vos machines ou celle d'un collègue), vous transmettez du travail à ses sessions de la même façon. Entre hubs, on trouve l'autre et on fait une demande, et la liaison s'établit quand la personne de l'autre côté l'autorise après avoir vérifié les mêmes quatre chiffres.

## Transmettre du travail entre sessions

- **Parler à l'agent d'un terminal.** Dites le travail à un agent rattaché par le pont de terminal : il envoie, demande ou confie le travail à d'autres sessions avec les outils du hub (`hub_send`). La saisie de l'agent par défaut est verrouillée au départ : le travail se donne donc par un terminal ([Hubs et agent par défaut](appliques.md)).
- **Demander avec @nom.** Dans le champ de saisie de l'écran d'une session, écrivez par exemple `@codex-1 …` pour interroger cette session. Une session d'un hub relié s'écrit `@<hub>/<nom>`.
- **Send… dans l'Inbox.** Choisissez parmi les sessions de ce hub et des hubs reliés, et envoyez un message ou une question. `Hand off work` dans l'Overview ouvre le même panneau.
- **Répartir entre plusieurs terminaux.** Pour un gros travail, l'agent d'un terminal devient le builder et soumet un plan de répartition, qu'une personne vérifie et lance ([Répartir le travail](work-split.md)).

Le travail transmis par une session se rassemble dans l'onglet **Handed out** et la liste sent de l'écran de cette session, et l'Overview compte celui qui n'est pas encore clos dans `open handoffs`. Les lignes échangées entre sessions se trouvent derrière la puce **Agents** de l'Inbox, et le travail ouvert indique jusqu'où il est allé ([Inbox](inbox.md)).

**Explain : voir avant de confier.** Partout où vous envoyez du travail, il y a un `Explain` à gauche du bouton principal. Il estime à l'avance ce que ce travail va faire, en cinq cases (What you need to do, What will happen, What will change, What may ask you, Risks and unknowns). Les faits connus du hub et les suppositions du modèle sont signalés séparément, et rien n'est exécuté.

## Relier deux hubs

### D'abord : ouvrir ce hub

Pour qu'un autre hub puisse le joindre, les deux hubs doivent écouter sur le réseau privé. Dans le groupe Other devices de `This device › Install and update`, appuyez sur `let other devices in` : le hub écoute alors sur l'adresse Tailscale de cette machine et redémarre une fois. Une machine sans Tailscale, et Reach, qui change la façon de joindre le hub, sont dans [Téléphone et appareils](phone.md).

### Trouver, choisir, demander, obtenir l'autorisation

Ouvrez la quatrième étape de `This device › Setup`, **Other devices & hubs**, et choisissez `Connect a hub`. Toutes les entrées vers la liaison ouvrent cette seule étape : `Connect a hub` dans la palette de commandes, le `+` d'Hubs dans la barre latérale, le même bouton en tête de `This device › Hubs here` et de `<hub> settings › Connections`, `This device › Connect to a hub` et connection dans la bande en bas de l'écran l'ouvrent avec cette branche déjà choisie. Ouverte depuis l'une d'elles, elle commence à Choose (Find est passé), son en-tête indique `Setup · station 4 of 4 · opened from <that place>`, et le bouton de retour (`Back to <that place>`) y ramène. L'écran de connexion se trouve dans Choose, à cette étape, et la ligne `Connected now: …` en dessous désigne ce qui est déjà relié, dans `<hub> settings › Incoming: connected here`. Sur le téléphone, cette branche ne peut pas être choisie : la liaison se fait sur la machine où se trouve le hub.

1. **Trouver.** Le hub demande aux machines du réseau privé si Quilt y répond. Chaque ligne indique la machine, le système d'exploitation, la version de Quilt et l'état (`answers`, `no answer`, `offline`, `connected`, `this machine`). Sur un réseau autre que Tailscale, saisissez les adresses dans `addresses to ask`.
2. **Choisir.** Appuyez sur `connect`, puis indiquez à qui appartient cette machine (`Mine` ou `Someone else's`) et ce que vous autorisez.
   - **Full trust, both ways** — chacun lit les sessions, l'Inbox et l'historique de l'autre, le travail envoyé s'exécute aussitôt, et chacun utilise les terminaux, les fichiers, les nœuds et les réglages de l'autre. La machine d'une autre personne ne reçoit ni les nœuds ni les réglages.
   - **Send work, ask first** — chacun peut seulement confier du travail aux sessions de l'autre, et ce travail attend dans l'Inbox de l'autre jusqu'à ce qu'il le laisse entrer. Pas d'écrans, pas de terminaux.
3. **Demander.** Appuyez sur `ask <autre>` : quatre chiffres et le temps restant s'affichent. La demande arrive dans l'Inbox du hub de l'autre côté, et une notification push part vers les téléphones associés à ce hub.
4. **Autoriser.** La personne de l'autre côté regarde, sur cette ligne de son Inbox, qui demande, ce qui est accordé dans chaque sens et les quatre chiffres ; si les chiffres sont les mêmes que sur votre écran, elle appuie sur `allow`. Votre écran passe à `connected`. Si elle choisit `deny` ou si personne ne répond dans les 10 minutes, rien ne change. La fenêtre de votre côté montre alors ce que chaque côté peut faire : ce que l'autre hub peut faire ici se change sur place, et ce que ce hub peut faire là-bas est décidé par la personne de l'autre côté, donc seulement affiché. `Done` enregistre le changement et ferme ; `Keep the defaults` ferme avec ce qui a été autorisé.

![Relier un autre hub avec Send work, ask first : chaque côté peut seulement confier du travail aux sessions de l'autre, retenu dans l'Inbox jusqu'à ce qu'on le laisse entrer.](/captures/guide/handoffs.webp)

Même entre vos propres machines, la liaison ne se fait pas sans l'autorisation de l'autre côté, car toutes les machines rattachées au même utilisateur Tailscale ne sont pas forcément les vôtres. Ni un agent ni HighFive ne décident de cette demande à votre place.

### Votre machine, ou celle de quelqu'un d'autre ?

Si vous choisissez `Someone else's`, le choix passe à Send work, ask first. Si vous donnez les terminaux de cette machine à la machine de quelqu'un d'autre, un avertissement s'affiche une fois : cela signifie que n'importe qui utilisant cette machine peut ouvrir un shell sur la vôtre et y exécuter n'importe quoi en votre nom. Vous ne pouvez faire la demande qu'après avoir confirmé avec `give <autre> this machine's terminals`. Chaque hub ne garde cette marque que de son propre côté.

### Choisir élément par élément

Dépliez `choose each item` pour activer et désactiver les éléments un par un dans chaque sens (de l'autre → ce côté, de ce côté → l'autre). Tous les éléments sont désactivés tant que vous ne les activez pas.

| Groupe | Élément | Signification |
|---|---|---|
| Read | sessions | La liste des sessions de l'autre et leur état |
| | Inbox | Ce qui attend entre les deux hubs |
| | activity | Les sorties et l'historique des conversations |
| Write | send work | Confier du travail : `off`, `held in Inbox` (attend dans l'Inbox jusqu'à ce qu'on le laisse entrer), `runs at once` (s'exécute aussitôt) |
| | terminals | Le shell de cette machine |
| | files | Envoyer des fichiers vers cette machine. Les fichiers envoyés par quelqu'un d'autre attendent dans l'Inbox ([Envoyer des fichiers](files.md)) |
| | nodes | Créer, modifier et lancer des nœuds, jusqu'aux décisions de l'Inbox |
| | settings | Les réglages |

La machine d'une autre personne ne reçoit ni les nodes ni les settings de cette machine : ces deux cases sont verrouillées, avec la raison. Élargir ce que l'autre peut faire de ce côté revient à la personne de ce côté : depuis l'écran de l'autre, on peut seulement réduire.

## Une fois reliés

Un hub relié apparaît sur une ligne dans Hubs de la barre latérale, et comme **carte de connexion** tout en haut de `<hub> settings › Incoming: connected here`. La carte indique quand et par quel chemin (même machine, Tailscale direct · relais) la liaison s'est faite, avec deux phrases : « de ce côté → l'autre » et « de l'autre → ce côté ».

- `change` modifie les autorisations. Ce que vous pouvez faire chez l'autre, vous pouvez seulement le réduire ; c'est la personne de l'autre côté qui l'élargit.
- `cut off` demande une confirmation, puis efface sur les deux hubs le jeton de l'autre et sa place dans la barre latérale.

**Quand une adresse change.** Les hubs reliés se reconnaissent à leurs clés et échangent, à chaque salut, les adresses où on les joint. Quand l'un change de profil réseau dans Reach, il donne aussitôt sa nouvelle adresse aux hubs reliés. Une connexion introuvable reste sur sa carte avec son ancienne adresse. Écrivez la nouvelle adresse sur cette carte et appuyez sur `use this address` : le hub demande au hub joint les adresses actuelles des autres hubs reliés et répare aussi ceux qui étaient perdus. Quand deux ou plus sont perdus, une ligne au-dessus des cartes le dit ; en réparer un suffit. Une adresse qui répond avec une autre clé n'est pas acceptée.

**Un hub relié par Send work.** Ses écrans ne s'ouvrent pas : sa ligne dans la barre latérale porte `sends work only` et ne s'ouvre pas quand vous appuyez dessus. Le travail s'envoie depuis la fin de la liste `Send…` de l'Inbox (`<hub>/<session> · sends work only`). Il s'exécute quand la personne de l'autre côté le laisse entrer, et la réponse remonte dans votre For you. S'il est refusé, il se clôt avec la note de cette personne ; s'il n'est pas reçu dans la journée, il se clôt comme annulé.

## Le chemin des messages

Où va le travail envoyé au terminal d'un hub relié dépend de l'ouverture de ce terminal aux autres hubs.

- **Terminaux ouverts et fermés.** L'édition du sujet (topic), en tête du terminal, comporte un interrupteur `Show in other hubs' Inbox`. Activé, les autres hubs voient ce terminal avec son projet et son sujet, et ce qu'ils envoient parvient à ce terminal. Désactivé (par défaut), les autres hubs ne voient que son nom, avec `closed`, et le travail envoyé attend une personne dans l'Inbox de ce côté (`held`). La personne le laisse entrer dans ce terminal ou une autre session avec `Let in`, ou le refuse avec `Refuse…`.
- **Directement entre vos machines.** Ce qui vient d'une autre de vos machines reliée en Full trust entre directement, même dans un terminal fermé.
- **Envoyer à une personne.** `<hub> — its person` dans `Send…`, ou le `hub_send` d'un agent (cible `<hub>/person`), va non pas à une session mais à la personne de ce hub. Cela attend dans l'Inbox du destinataire comme ligne `message`, et n'entre dans aucune session tant que cette personne n'a pas choisi entre `Done` (lu ; le travail de l'expéditeur se clôt), `Reply…` (la réponse va à l'expéditeur) et `Hand to a terminal…` (transmis à un terminal de ce côté).
- **Jusqu'où c'est allé.** Dans la puce Agents de l'Inbox de l'expéditeur, le travail ouvert dit où il en est, avec des mots comme `on its way to <hub>`, `waits for the person on <hub>` ou `delivered, not answered yet` ([Inbox](inbox.md)). Si le hub de l'autre côté refuse, la raison arrive dans l'Inbox et en notification.

## Un hub sans app se relie par un code

Un serveur Linux sans écran ou un hub Windows mis en place avec `install.ps1` n'a pas d'écran pour recevoir une demande. Ces hubs se relient en collant un code dans le champ replié tout en bas de l'écran Connect, `a hub without the app (a server, a Windows hub)`.

| Hub | De ce côté-là | Code |
|---|---|---|
| Serveur Linux | `bin/hub init`, puis `bin/hubctl pair code <ce hub>` | Le code affiché, à coller dans le champ de ce côté-ci |
| Hub Windows | `install.ps1 -Device <ce hub>` | Le code affiché par le script, à coller dans le champ de ce côté-ci |

Un code de connexion ne sert qu'une fois, dans les 10 minutes. Entre un appareil et le hub, la connexion est en TLS 1.3, et l'échange de clés est X25519MLKEM768, qui y superpose une méthode résistante aux ordinateurs quantiques.
