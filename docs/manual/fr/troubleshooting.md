---
title: Dépannage et questions fréquentes
description: Ce qu'il faut vérifier quand le hub est injoignable, quand l'agent par défaut ne démarre pas, quand les notifications n'arrivent pas sur le téléphone ou quand un terminal ne s'ouvre pas.
---

# Dépannage et questions fréquentes

Commencez par regarder deux endroits. Le point d'interrogation (**Guide**) au pied de la barre d’icônes montre ce qui fonctionne et ce qui manque sur le hub que vous regardez, et où le corriger. **This device › Setup** signale, parmi les quatre étapes jusqu'à la première utilisation, celles qui demandent une intervention, avec `needs attention` et une ligne d'explication. Voici les situations fréquentes et la marche à suivre.

## Le hub est injoignable

Si le hub ouvert n'est pas joignable, un message apparaît juste sous la bande du haut : quel hub (nom et adresse) est injoignable, ce qui s'est passé (délai dépassé, connexion refusée, nom introuvable, clé qui ne correspond pas, hub de cette machine arrêté), et ce que vous pouvez essayer.

![Le message quand le hub est injoignable : quel hub, ce qui s'est passé, ce qu'il faut essayer, avec retry et connection. Le chemin du socket est masqué.](/captures/guide/hub-unreachable.webp)

- Vérifiez que vous êtes sur le même réseau, ou que Tailscale est activé des deux côtés.
- Vérifiez que le Mac du hub n'est pas en veille.
- Si vous venez de changer de réseau, patientez un instant : l'app cherche d'elle-même les autres adresses du hub ([Téléphone et appareils](phone.md)). `answered with another key` signifie que le hub à cette adresse n'est pas celui que vous avez associé.
- S'il s'agit du hub de cette machine, démarrez-le depuis `This device › Install and update`.
- `retry` réessaie aussitôt, et `connection` ouvre le panneau de connexion. Le texte d'origine de l'erreur s'affiche en dépliant `original error`.

Quand le hub répond de nouveau, le message disparaît de lui-même.

## L'agent par défaut ne démarre pas

- **« not started yet — the first message starts it »** n'est pas une erreur. Il démarre quand vous envoyez le premier message.
- Si l'agent est absent de la machine, une carte apparaît dans le Summary. Installez-le avec `copy the install command`, puis appuyez sur `restart`. Pour qu'un autre agent devienne l'agent par défaut, choisissez-le dans `<hub> settings › Default agent`, puis `save and restart the hub`.
- Si la connexion de l'agent a expiré, reconnectez-vous dans le terminal (`claude auth login`, `codex login`, `agy`). `check again`, dans `<hub> settings › Default agent`, relit l'état.
- Même un agent installé avec nvm, asdf ou Homebrew est trouvé par le hub dans le PATH du shell de connexion. S'il reste introuvable, indiquez son chemin dans Advanced › command de Default agent.

## Les notifications n'arrivent pas sur le téléphone

1. Regardez la ligne `push`, tout en haut de `This device › Notifications` sur le téléphone. Si elle indique `off`, ce qui manque y est écrit.
2. Le dossier du hub doit contenir les clés de notification push. Pour un iPhone installé par TestFlight, la clé de production ; pour Android, `fcm/service-account.json` ([Téléphone et appareils](phone.md)).
3. Tant que vous êtes devant la console du Mac, les notifications push ne sont volontairement pas envoyées.
4. Si l'autorisation des notifications du système est désactivée, activez-la dans l'app des réglages, sous Notifications › Quilt. Vérifiez qu'elles arrivent avec `send a test notification`.
5. Si elles arrivent en retard sur Android, autorisez l'exécution en arrière-plan dans les réglages de batterie de Quilt.

## Le code de connexion ne fonctionne pas

Un code ne sert qu'une fois, dans les 10 minutes. S'il a expiré ou a déjà été utilisé, créez-en un nouveau. Les codes destinés à un téléphone ou à une console se collent dans `This device › Connect to a hub`, et ceux destinés à un autre hub dans le champ replié tout en bas de l'écran de connexion de `Connect a hub` (la quatrième étape). Vérifiez aussi que le hub accepte les autres appareils (`let other devices in`).

## La liaison avec un autre hub ne se fait pas

- Si l'autre hub apparaît comme `no answer` dans la liste de recherche, Quilt est absent de cette machine, arrêté, ou n'écoute pas. Activez `let other devices in` sur cette machine. Les deux côtés doivent écouter.
- La personne de l'autre côté doit appuyer sur `allow` dans les 10 minutes. Vérifiez ensemble que les quatre chiffres sont les mêmes.

## Une approbation n'arrive pas dans l'Inbox

- Les règles d’approbation ont peut-être réglé cet appel sur allow ou deny. Vérifiez quelle règle décide avec try a call dans `<hub> settings › Node approval rules`.
- Si HighFive est activé, il a peut-être répondu à votre place. Dans Decided de l'Inbox, vérifiez si celui qui a décidé est `HighFive`.
- Ce que les sessions se sont transmis se trouve dans la puce Agents, et non dans For you.

## Un terminal ne s'ouvre pas

- Si Terminals indique qu'il n'est pas utilisable, le hub n'a pas de processus gardien (`quilt-term`). Mettez le hub à jour.
- Si, après une mise à jour de l'app, la nouvelle version indique qu'elle ne correspond pas à l'ancien processus gardien, terminez le travail en cours dans les terminaux ouverts, puis redémarrez l'ordinateur. Le redémarrage met fin aux terminaux ouverts et à l'ancien processus gardien, et le nouveau prend en charge les terminaux ouverts ensuite.
- Depuis un autre appareil, le terminal ne s'ouvre que si machine terminals a été activé pour cet appareil sur la machine du hub.
- Si la machine redémarre, les terminaux disparaissent.

## Le Mac empêche l'app de s'ouvrir

L'app Mac est notarisée par Apple : cela signifie en général que le fichier ne vient pas de la page des versions. Téléchargez de nouveau Quilt.dmg depuis la [dernière version](https://github.com/team-tatters/quilt/releases/latest). Si macOS la bloque encore, faites Contrôle-clic › Ouvrir dans le Finder, ou cliquez sur « Ouvrir quand même » dans Réglages Système › Confidentialité et sécurité.

## Quelque chose ne va pas après une mise à jour

`hub rollback` revient au binaire de la sauvegarde la plus récente. Pour revenir aussi aux réglages, utilisez `hub rollback --files` ([Installer, mettre à jour, revenir en arrière](install.md)).

## Questions fréquentes

**Quilt envoie-t-il mon code ou mes conversations quelque part ?** Non. Le hub tourne sur votre machine, et les agents tournent sur votre abonnement. Entre les appareils et le hub, tout passe par un réseau privé comme Tailscale et par TLS. Le texte des notifications push ne contient que ce qui se passe et qui est concerné.

**Faut-il une clé API ?** Non. Les agents tournent avec la connexion de l'utilisateur de cette machine.

**Peut-on avoir plusieurs hubs sur une même machine ?** Oui. Ajoutez-les dans `This device › Hubs here`. Chaque hub a ses propres réglages, nœuds et règles d’approbation.

**Peut-on activer plusieurs agents par défaut ?** Vous choisissez un seul agent par défaut. Les autres agents se rattachent comme agents de terminal avec Connect agents, ou tournent dans des nœuds.

**Peut-on utiliser seulement le téléphone, sans hub ?** Le téléphone est un écran qui affiche un hub : il faut au moins une machine où tourne un hub.
