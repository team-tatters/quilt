---
title: Envoyer des fichiers entre hubs
description: "Les trois façons d'envoyer un fichier à un hub relié (le hub d'une autre machine), le dossier et les autorisations côté destinataire, la taille et la reprise d'un envoi."
---

# Envoyer des fichiers entre hubs

Un fichier envoyé à un hub relié (le hub d'une autre machine) est déposé dans un dossier de cette machine, et qui a envoyé quoi et quand reste inscrit sur les deux hubs. Il n'y a pas d'accès à distance à ouvrir en plus. La liaison doit autoriser les fichiers : sur la [carte de connexion](handoffs.md), l'élément Write `files` de ce sens doit être activé ; une liaison en Full trust l'inclut.

## Trois façons d'envoyer

- **Send file…** — `Send file…` en tête de l'Overview du hub (visible seulement quand un hub est relié), ou le menu de la ligne d'un hub relié dans la barre latérale. Dans le panneau, choisissez le destinataire (To), le fichier et, si vous le souhaitez, un terminal de cette machine à qui passer le chemin (`Hand the path to`, vos machines seulement). Chaque ligne de To indique ce qui se passe si vous y envoyez : sur votre machine, le fichier est déposé aussitôt ; sur la machine de quelqu'un d'autre, il doit d'abord être accepté dans l'Inbox de l'autre côté ; sur une liaison qui n'autorise pas les fichiers, seule la raison s'affiche et la ligne ne peut pas être choisie.
- **Glisser ou coller dans le terminal d'une autre machine** — si vous faites glisser ou collez un fichier dans le terminal d'une autre machine, une bande sous le terminal vous demande une fois (vers quelle machine, où il sera déposé, et que le chemin sera saisi dans la ligne de saisie de ce terminal). `Send` l'envoie ; à la fin, le chemin reçu est saisi dans la ligne de saisie (sans appuyer sur Entrée). Dans un terminal de cette machine, seul le chemin est saisi, comme jusqu'ici ([Terminaux](terminals.md)).
- **Pièce jointe dans Send…** — joignez un fichier au message que vous envoyez à la session d'un autre hub avec `Send…` de l'Inbox. Le fichier est téléversé dès que vous le joignez, et Send ne s'active que quand tout est téléversé. Le message part après le dépôt du fichier, avec son chemin. Si c'est la session de quelqu'un d'autre, le fichier et le message attendent ensemble que cette personne accepte.

Le téléphone peut seulement envoyer. Il ne reçoit pas de fichiers.

## Le côté destinataire : `<hub> settings › Received files`

C'est le hub destinataire qui décide où les fichiers sont déposés. L'expéditeur ne peut pas choisir de chemin sur la machine qui reçoit. Cela se règle dans la section **Received files**, partie Connections de `<hub> settings`.

| Champ | Signification |
|---|---|
| Folder | Le dossier où sont déposés les fichiers reçus. Vide, c'est `~/Downloads`. Si un fichier du même nom existe, il n'est pas écrasé : un numéro est ajouté après le nom (`budget (2).xlsx`). Quilt ne supprime pas les fichiers reçus |
| From someone else's hubs | `Always ask`. Les fichiers venant du hub de quelqu'un d'autre attendent toujours d'être acceptés dans l'Inbox. Ne peut pas être désactivé |
| From my devices | Les fichiers venant de vos machines reliées en Full trust. Avec `Place at once, without asking` activé, ils sont déposés aussitôt ; désactivé, même ceux de vos machines sont soumis à votre accord |
| Largest file | 2 Go par fichier. C'est une valeur fixée par le hub ; un fichier plus gros est refusé avant l'envoi |
| Unanswered files | Un fichier non accepté est gardé une journée par l'expéditeur, puis devient `not received` |

Un fichier qui attend d'être accepté arrive dans l'Inbox comme ligne `file`. Vous y voyez qui l'a envoyé, son nom et sa taille, son sha256 et le message qui l'accompagne, et vous choisissez `Accept`, `Decline` (la note va à l'expéditeur) ou `Later`. HighFive n'accepte pas de fichiers à votre place.

## Pendant l'envoi et après

- **Pendant l'envoi.** La bande et la ligne montrent les octets reçus et le temps restant ; `Stop` arrête l'envoi.
- **En cas de coupure.** `Resume` (reprendre à partir de ce qui a déjà été reçu) et `Discard` apparaissent, avec la raison.
- **À la fin.** Le chemin reçu, le sha256 et `Copy path` apparaissent.
- **Historique.** Envoi · réception · refus · non-réception · échec restent inscrits sur les deux hubs. Le contenu des fichiers n'est pas conservé dans l'historique.

Dans le terminal, `hubctl file send <hub> <fichier…>` envoie (`--terminal`, `--session`, `--message`), `hubctl file ls` affiche la liste, `hubctl file accept · decline` prend la décision côté destinataire, et `hubctl file stop · resume · cancel` agit sur un envoi en cours.
