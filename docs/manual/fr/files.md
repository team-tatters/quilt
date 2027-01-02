---
title: Envoyer des fichiers entre hubs
description: "Les trois façons d'envoyer un fichier à un hub relié (le hub d'une autre machine), le dossier et les autorisations côté destinataire, la taille et la reprise d'un envoi."
---

# Envoyer des fichiers entre hubs

Un fichier envoyé à un hub relié (le hub d'une autre machine) est déposé dans un dossier de cette machine, et qui a envoyé quoi et quand reste inscrit sur les deux hubs. Il n'y a pas d'accès à distance à ouvrir en plus. La liaison doit autoriser les fichiers : sur la [carte de connexion](handoffs.md), l'élément Write `files` de ce sens doit être activé ; une liaison en Full trust l'inclut.

## Trois façons d'envoyer

- **Envoyer un fichier…** — `Envoyer un fichier…` en tête du Summary du hub (visible seulement quand un hub est relié), ou le menu de la ligne d'un hub relié dans le panneau Hubs. Dans le panneau `Envoyer un fichier…`, choisissez le fichier et sa destination (`À`). Si vous le souhaitez, choisissez aussi un terminal de cette machine à qui passer le chemin (`Confier le chemin à`, vos machines seulement). Chaque ligne de `À` indique ce qui se passe si vous y envoyez. Sur votre propre machine reliée en Full trust, le fichier est déposé aussitôt, sauf si ce hub est réglé pour demander. Sur la machine de quelqu'un d'autre, cette personne doit d'abord l'accepter dans son Inbox. La ligne d'une liaison qui n'autorise pas les fichiers n'affiche que la raison, et vous ne pouvez pas la choisir.
- **Glisser ou coller dans le terminal d'une autre machine** — faites glisser un fichier dans le terminal d'une autre machine, ou collez-le là. Le fichier peut aussi venir de l'arborescence ou du fichier ouvert dans Files, à côté d'un terminal de cette machine ([Terminaux](terminals.md)). Une question au-dessus du terminal demande une fois : vers quelle machine va le fichier, où il sera déposé, et que le chemin sera saisi dans la ligne de saisie de ce terminal. `Copier et insérer` l'envoie et, à la fin, le chemin reçu est saisi dans la ligne de saisie (sans appuyer sur Entrée). Dans un terminal de cette machine, seul le chemin est saisi, comme jusqu'ici ([Terminaux](terminals.md)).
- **Pièce jointe dans Send…** — joignez un fichier au message que vous envoyez à la session d'un autre hub avec `Send…` de l'Inbox. Le fichier est téléversé dès que vous le joignez, et Send ne s'active que quand tout est téléversé. Le message part après le dépôt du fichier, avec son chemin. Si c'est la session de quelqu'un d'autre, le fichier et le message attendent ensemble que cette personne accepte.

Le téléphone peut seulement envoyer. Il ne reçoit pas de fichiers.

## Le côté destinataire : `Réglages › Fichiers reçus`

C'est le hub destinataire qui décide où les fichiers sont déposés. L'expéditeur ne peut pas choisir de chemin sur la machine qui reçoit. Cela se règle dans `Réglages › Fichiers reçus`, avec le hub destinataire choisi.

| Champ | Signification |
|---|---|
| Dossier | Le dossier où sont déposés les fichiers reçus. Vide, c'est `~/Downloads`. Si un fichier du même nom existe, il n'est pas écrasé : un numéro est ajouté après le nom (`budget (2).xlsx`). Quilt ne supprime pas les fichiers reçus |
| Depuis les hubs d’autres personnes | `Toujours demander`. Les fichiers venant du hub de quelqu'un d'autre attendent toujours d'être acceptés dans l'Inbox. Vous ne pouvez pas désactiver `Toujours demander` |
| Depuis mes appareils | Les fichiers venant de vos machines reliées en Full trust. Avec `Placer aussitôt, sans demander` activé, ils sont déposés aussitôt. Si vous le désactivez, Quilt vous demande aussi votre accord pour les fichiers de vos propres machines |
| Fichier le plus volumineux | 2 GB par fichier. C'est une valeur fixée par le hub ; un fichier plus gros est refusé avant l'envoi |
| Fichiers sans réponse | Un fichier non accepté est gardé une journée par l'expéditeur, puis devient `not received` |

Un fichier qui attend d'être accepté arrive dans l'Inbox comme ligne `file`. La ligne montre qui a envoyé le fichier, son nom et sa taille, son sha256 et le message qui l'accompagne. Vous choisissez `Accepter`, `Refuser` (la note va à l'expéditeur) ou `Later`. Quand Cover est activé, il peut accepter à votre place un fichier de vos propres ordinateurs ; un fichier du hub de quelqu'un d'autre, seulement si vous avez choisi qu'il les accepte aussi.

## Pendant l'envoi et après

- **Pendant l'envoi.** La bande et la ligne montrent les octets reçus et la taille totale ; `Arrêter` arrête l'envoi.
- **En cas de coupure.** Pour les fichiers glissés ou collés dans un terminal, `Copier le reste` et `Abandonner` apparaissent, avec la raison.
- **À la fin.** Le chemin reçu, le sha256 et `Copier le chemin` apparaissent.
- **Historique.** Envoi · réception · refus · non-réception · échec restent inscrits sur les deux hubs. Le contenu des fichiers n'est pas conservé dans l'historique.

Dans le terminal, `hubctl file send <hub> <fichier…>` envoie (`--terminal`, `--session`, `--message`), `hubctl file ls` affiche la liste, le côté destinataire décide avec `hubctl file accept` ou `hubctl file decline`, et `hubctl file stop`, `hubctl file resume` et `hubctl file cancel` agissent sur un envoi en cours.
