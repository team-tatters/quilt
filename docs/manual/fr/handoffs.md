---
title: Passations et liaison de hubs
description: Envoyer, demander et confier entre sessions, et relier votre hub à une autre de vos machines ou au hub d'un collègue. Full trust et Send work, les autorisations une par une, le chemin des messages, la carte de connexion.
---

# Passations et liaison de hubs

Les sessions se transmettent le travail de trois façons : **envoyer**, **demander** (la réponse revient dans le même appel) et **confier** (le destinataire clôt la passation avec un résultat). Qui a transmis quoi à qui reste dans l'historique jusqu'au bout. Une fois relié à un autre hub (une autre de vos machines ou celle d'un collègue), vous transmettez du travail à ses sessions de la même façon. Entre hubs, on trouve l'autre et on fait une demande, et la liaison s'établit quand la personne de l'autre côté l'autorise après avoir vérifié les mêmes quatre chiffres.

## Transmettre du travail entre sessions

- **Parler à l'agent d'un terminal.** Dites le travail à un agent rattaché par le pont de terminal : il envoie, demande ou confie le travail à d'autres sessions avec les outils du hub (`hub_send`). La saisie de l'agent par défaut est verrouillée au départ : le travail se donne donc par un terminal ([Hubs et agent par défaut](appliques.md)).
- **Demander avec @nom.** Dans le champ de saisie de l'écran d'une session, écrivez par exemple `@codex-1 …` pour interroger cette session. Une session d'un hub relié s'écrit `@<hub>/<nom>`.
- **Send… dans l'Inbox.** Choisissez parmi les sessions de ce hub et des hubs reliés, et envoyez un message ou une question. `Hand off work` dans le Summary ouvre le même panneau.
- **Répartir entre plusieurs terminaux.** Pour un gros travail, l'agent d'un terminal devient le builder et soumet un plan de répartition, qu'une personne vérifie et lance ([Répartir le travail](work-split.md)).

Le travail transmis par une session se rassemble dans l'onglet **Handed out** et la liste sent de l'écran de cette session, et le Summary compte celui qui n'est pas encore clos dans `open handoffs`. Les lignes échangées entre sessions se trouvent derrière la puce **Agents** de l'Inbox, et le travail ouvert indique jusqu'où il est allé ([Inbox](inbox.md)).

**Explain : voir avant de confier.** Partout où vous envoyez du travail, il y a un `Explain` à gauche du bouton principal. Il estime à l'avance ce que ce travail va faire, en cinq cases (What you need to do, What will happen, What will change, What may ask you, Risks and unknowns). Les faits connus du hub et les suppositions du modèle sont signalés séparément, et rien n'est exécuté.

## Relier deux hubs

### D'abord : ouvrir ce hub

Pour qu'un hub puisse en joindre un autre, les deux hubs doivent écouter sur le réseau privé. Dans le groupe Autres appareils de `Réglages › Installation, mise à jour et sauvegarde`, appuyez sur `autoriser les autres appareils` : le hub écoute alors sur l'adresse Tailscale de cette machine et redémarre une fois. Pour une machine sans Tailscale, et pour Reach, qui change la façon de joindre le hub, voyez [Téléphone et appareils](phone.md).

### Trouver, choisir, demander, obtenir l'autorisation

Ouvrez la quatrième étape de `Réglages › Démarrer`, **Autres appareils et hubs**, et choisissez `Connecter un autre hub`. Toutes les entrées vers la liaison ouvrent cette seule étape avec cette branche déjà choisie. Ces entrées sont `Connecter un hub` dans la palette de commandes, le `+` du panneau Hubs, le même bouton en tête de `Réglages › Appareils et autres hubs › Hubs ouverts par cette app` et de `Réglages › Appareils et autres hubs`, `Réglages › Appareils et autres hubs › Se connecter à un hub`, et connection dans la bande en bas de l'écran. Quand vous ouvrez l'étape depuis l'un de ces endroits, son en-tête indique `Setup · étape 4 sur 4 · ouvert depuis <cet endroit>`, et le bouton de retour (`Retour à <cet endroit>`) vous y ramène. L'écran se déroule en quatre phases : Trouver, Vérifier qui, Droits et Tester. Ce qui est déjà relié se trouve dans `Réglages › Appareils et autres hubs › Autres hubs`. Sur le téléphone, vous ne pouvez pas choisir cette branche : reliez depuis une machine qui a un hub.

1. **Trouver.** Le hub demande aux machines du réseau privé si Quilt y répond. Chaque ligne indique la machine, le système d'exploitation, la version de Quilt et soit un bouton `Choisir`, soit un état (`Déjà connecté`, `Pas de Quilt`, `Hors ligne`, `Autre clé`). Sur un réseau autre que Tailscale, saisissez les adresses dans `Adresses où chercher`, sous `Avancé — une adresse absente de la liste · un hub sans l'app · un code de connexion`.
2. **Choisir.** Appuyez sur `Choisir`, vérifiez de quel hub il s'agit, et appuyez sur `Suivant`. Indiquez ensuite à qui appartient la machine (`À moi` ou `À quelqu'un d'autre`) et, sous `Combien ?`, ce que vous autorisez.
   - **Tout dans les deux sens** — chacun lit les sessions, l'Inbox et l'historique de l'autre, le travail envoyé s'exécute aussitôt, et chacun utilise les terminaux, les fichiers, les nœuds et les réglages de l'autre. La machine d'une autre personne ne reçoit ni les nœuds ni les réglages.
   - **Seulement envoyer du travail** — chacun peut seulement confier du travail aux sessions de l'autre, et ce travail attend dans l'Inbox de l'autre jusqu'à ce qu'il le laisse entrer. Pas d'écrans, pas de terminaux.
3. **Demander.** Appuyez sur `Demander à <autre>` : quatre chiffres et le temps restant s'affichent. La demande arrive dans l'Inbox du hub de l'autre côté, et une notification push part vers les téléphones associés à ce hub.
4. **Autoriser.** La personne de l'autre côté voit, sur cette ligne de son Inbox, qui demande, ce qui est accordé dans chaque sens et les quatre chiffres. Si les chiffres sont les mêmes que sur votre écran, elle appuie sur `Autoriser`. Votre écran passe à `Connecté avec <autre>`. Si elle choisit `Refuser` ou si personne ne répond dans les 10 minutes, rien ne change. La fenêtre de votre côté montre alors ce que chaque côté peut faire. Les boutons sont `Ouvrir <autre>` (ou `Terminé` quand il n'y a pas d'écran à ouvrir) et `En connecter un autre`. Ce qui est autorisé se change plus tard, sur la carte du hub.

![Relier un autre hub avec Send work, ask first : chaque côté peut seulement confier du travail aux sessions de l'autre, retenu dans l'Inbox jusqu'à ce qu'on le laisse entrer.](/captures/guide/handoffs.webp)

Même entre vos propres machines, la liaison ne se fait pas sans l'autorisation de l'autre côté, car toutes les machines rattachées au même utilisateur Tailscale ne sont pas forcément les vôtres. Ni un agent ni HighFive ne décident de cette demande à votre place.

### Votre machine, ou celle de quelqu'un d'autre ?

Si vous choisissez `À quelqu'un d'autre`, le choix passe à Seulement envoyer du travail. Si vous donnez les terminaux de cette machine à la machine de quelqu'un d'autre, un avertissement s'affiche une fois : cela signifie que n'importe qui utilisant cette machine peut ouvrir un shell sur la vôtre et y exécuter n'importe quoi en votre nom. Vous ne pouvez faire la demande qu'après avoir confirmé avec `donner à <autre> les terminaux de cette machine`. Chaque hub ne garde la marque `À quelqu'un d'autre` que de son propre côté.

### Choisir élément par élément

Choisissez `Choisir un à un` pour activer et désactiver les éléments un par un dans chaque sens (de l'autre → ce côté, de ce côté → l'autre). Les éléments partent de l'état où le choix précédent les a laissés.

| Groupe | Élément | Signification |
|---|---|---|
| Read | sessions | La liste des sessions de l'autre et leur état |
| | Inbox | Ce qui attend entre les deux hubs |
| | activity | Les sorties et l'historique des conversations |
| Write | send work | Confier du travail : `Non accepté`, `Attend dans la boîte de réception` (jusqu'à ce qu'on le laisse entrer), `S'exécute aussitôt` (s'exécute tout de suite) |
| | terminals | Le shell de cette machine |
| | files | Envoyer des fichiers vers cette machine. Les fichiers envoyés par quelqu'un d'autre attendent dans l'Inbox ([Envoyer des fichiers](files.md)) |
| | nodes | Créer, modifier et lancer des nœuds, y compris les décisions dans l'Inbox |
| | settings | Les réglages |

La machine d'une autre personne ne reçoit ni les nodes ni les settings de cette machine : ces deux cases sont verrouillées et affichent la raison. Seule la personne de ce côté peut élargir ce que l'autre peut faire ici : depuis l'écran de l'autre, on peut seulement réduire ces autorisations.

## Une fois reliés

Un hub relié apparaît sur une ligne dans le panneau Hubs, et comme **carte de connexion** dans `Réglages › Appareils et autres hubs › Autres hubs`. La carte indique quand et par quel chemin (même machine, Tailscale direct · relais) la liaison s'est faite, avec deux phrases : « de ce côté → l'autre » et « de l'autre → ce côté ».

- `Changer les droits…` modifie les autorisations. Ce que vous pouvez faire chez l'autre, vous pouvez seulement le réduire ; c'est la personne de l'autre côté qui l'élargit.
- `Déconnecter…` demande une confirmation, puis efface sur les deux hubs le jeton de l'autre et sa place dans le panneau Hubs.

**Quand une adresse change.** Les hubs reliés se reconnaissent à leurs clés et échangent, à chaque salut, les adresses où on les joint. Quand l'un change de profil réseau dans Reach, il donne aussitôt sa nouvelle adresse aux hubs reliés. Un hub introuvable à toutes les adresses reste sur sa carte avec son ancienne adresse. Écrivez la nouvelle adresse sur cette carte et appuyez sur `Utiliser cette adresse` : le hub demande au hub joint les adresses actuelles des autres hubs reliés et répare aussi les connexions perdues. Quand deux ou plus sont perdus, une ligne au-dessus des cartes le dit ; en réparer un suffit. Une adresse qui répond avec une autre clé n'est pas acceptée.

**Un hub relié par Send work.** Vous ne pouvez pas ouvrir ses écrans : sa ligne dans le panneau Hubs porte `sends work only` et ne s'ouvre pas quand vous appuyez dessus. Le travail s'envoie depuis la fin de la liste `Send…` de l'Inbox (`<hub>/<session> · sends work only`). Le travail s'exécute quand la personne de l'autre côté le laisse entrer, ou quand son Cover le fait : cela n'arrive que si elle a choisi de laisser Cover accepter ce qu'envoient les machines d'autres personnes ([HighFive et Jobs](highfive.md)). Quand une réponse arrive, elle apparaît dans For you de ce côté. S'il est refusé, il se clôt avec la note de cette personne ; s'il n'est pas reçu dans la journée, il se clôt comme annulé.

## Le chemin des messages

Où va le travail envoyé au terminal d'un hub relié dépend de l'ouverture de ce terminal aux autres hubs.

- **Terminaux ouverts et fermés.** L'édition du sujet (topic), en tête du terminal, comporte un interrupteur `Afficher dans l'Inbox des autres hubs`. Activé, les autres hubs voient ce terminal avec son projet et son sujet, et ce qu'ils envoient parvient à ce terminal. Désactivé (par défaut), les autres hubs ne voient que son nom, avec `closed`, et le travail envoyé attend une personne dans l'Inbox de ce côté (`held`). La personne le laisse entrer dans ce terminal ou une autre session avec `Let in`, ou le refuse avec `Refuse…`. Cover ne laisse jamais entrer ce qu'une autre personne envoie à un terminal fermé.
- **Directement entre vos machines.** Ce qui vient d'une autre de vos machines reliée en Full trust entre directement, même dans un terminal fermé.
- **Envoyer à une personne.** `<hub> — its person` dans `Send…`, ou le `hub_send` d'un agent (cible `<hub>/person`), va non pas à une session mais à la personne de ce hub. Cela attend dans l'Inbox du destinataire comme ligne `message`, et n'entre dans aucune session tant que cette personne n'a pas choisi entre `Done` (lu ; le travail de l'expéditeur se clôt), `Reply…` (la réponse va à l'expéditeur) et `Hand to a terminal…` (transmis à un terminal de ce côté).
- **Jusqu'où c'est allé.** Dans la puce Agents de l'Inbox de l'expéditeur, le travail ouvert dit où il en est, avec des mots comme `on its way to <hub>`, `waits for the person on <hub>` ou `delivered, not answered yet` ([Inbox](inbox.md)). Si le hub de l'autre côté refuse, vous recevez le refus et sa raison dans l'Inbox et en notification.

## Un hub sans app se relie par un code

Un serveur Linux sans écran ou un hub Windows mis en place avec `install.ps1` n'a pas d'écran pour recevoir une demande. Reliez un tel hub en collant un code dans `Hub sans l'app`, dans le repli `Avancé — une adresse absente de la liste · un hub sans l'app · un code de connexion` tout en bas de l'écran Connect.

| Hub | De ce côté-là | Code |
|---|---|---|
| Serveur Linux | `bin/hub init`, puis `bin/hubctl pair code <ce hub>` | Le code affiché, à coller dans le champ de ce côté-ci |
| Hub Windows | `install.ps1 -Device <ce hub>` | Le code affiché par le script, à coller dans le champ de ce côté-ci |

Un code de connexion ne sert qu'une fois, dans les 10 minutes. Les connexions entre appareils et hubs utilisent TLS 1.3, et l'échange de clés est X25519MLKEM768, qui y superpose une méthode résistante aux ordinateurs quantiques.
