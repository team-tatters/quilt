---
title: Téléphone et appareils
description: Associer les apps iPhone et Android au hub, approuver depuis une notification push, et rattacher un Mac ou un PC qui n'a que l'app. Les autorisations de chaque appareil.
---

# Téléphone et appareils

Un téléphone est un écran qui affiche les sessions, l'Inbox et les terminaux du hub auquel il est associé. Même l'app fermée, les approbations et les questions arrivent par notification push : appuyez sur la notification et décidez du pouce. Un Mac, un PC Windows ou un PC Linux qui fait tourner l'app sans hub est, de la même façon, un **appareil** qui se rattache au hub d'une autre machine. Un appareil se rattache avec un QR ou un lien à usage unique, puis utilise son propre jeton, sans mot de passe.

## Obtenir l'app

- **iPhone.** Obtenez-la par TestFlight. Acceptez l'invitation dans l'app TestFlight et installez-la ; sur l'écran d'accueil, elle apparaît sous le nom Quilt (son nom dans App Store Connect est Quilt Agent Hub).
- **Android.** Transférez le fichier APK signé sur le téléphone et ouvrez-le (Android 10 ou ultérieur). Si Android vous demande d'autoriser l'installation d'applis inconnues, autorisez-la. Pour une nouvelle version, installez par-dessus un APK signé avec la même clé : l'association et les réglages sont conservés.
- Installez aussi Tailscale sur le téléphone et connectez-vous.

## À la première ouverture

Une app de téléphone qui n'est pas encore rattachée à un hub s'ouvre sur son propre premier écran. Il dit d'abord que l'app est une télécommande de Quilt sur votre ordinateur et qu'elle ne fait rien toute seule : il lui faut l'app Quilt en marche sur un ordinateur de bureau (Mac, Windows ou Linux), et le téléphone connecté à elle. Viennent ensuite trois étapes.

1. Installez et ouvrez Quilt sur l'ordinateur de bureau où tournent vos agents.
2. Sur cette machine, ouvrez `Ajouter un appareil`. Un QR s'affiche.
3. Pointez l'app appareil photo du téléphone vers le QR. Quilt s'ouvre et demande de quel hub il s'agit avant de se connecter. Un lien envoyé depuis le Mac et ouvert sur le téléphone fonctionne aussi.

L'app n'a pas de scanner de QR intégré. Quand l'app Appareil photo lit le QR, Quilt s'ouvre par un lien `quilt://`, et l'app demande de quel hub il s'agit avant de se connecter (voir « Associer un téléphone » plus bas). Ouverte par un lien, elle va droit à cette question, sans passer par le premier écran.

Avant la connexion, le menu ≡ contient Terminals, Inbox, `Pas encore de hub` et Réglages, et les écrans Terminals et Inbox disent chacun en une phrase ce qu'ils montreront une fois connectés, avec un bouton `Se connecter à un hub` qui ramène au premier écran. `no hub`, au milieu de la barre du haut, ouvre aussi le premier écran. Le premier écran dit aussi que, pour joindre le Mac hors de chez vous, le Mac et le téléphone ont besoin de Tailscale, connecté avec le même compte, avec `Obtenir Tailscale`, et avertit de l'usage sur le même Wi-Fi seulement. Si vous ne pouvez pas viser le QR, ouvrez `Avancé — coller un lien` et collez le lien copié sur la machine du hub. `Réglages › Appareils et autres hubs › Se connecter à un hub`, dans Réglages, est le même endroit.

Quand un lien ne se connecte pas, une phrase dit quoi corriger, et les mots du hub lui-même sont repliés dessous, dans `the hub's words`.

- Lien incomplet : recopiez-le en entier depuis la machine du hub.
- Déjà utilisé ou expiré : un QR et son lien ne servent qu'une fois, dans les 10 minutes. Créez un nouveau QR sur la machine du hub.
- Le hub n'a pas répondu : vérifiez que sa machine est éveillée et que le téléphone est sur le même réseau (ou Tailscale).

### Aperçu : regarder sans hub

`Look around`, au pied du premier écran, montre Inbox · Home · Terminals avec des données fictives fournies par l'app. Chaque écran porte en haut un bandeau « Aperçu — pas un vrai hub », et les boutons qui décideraient, comme Approve, sont désactivés et disent pourquoi. L'aperçu n'envoie rien à un hub ni au réseau. `Leave preview` revient au premier écran.

### Se reconnecter

Quand le hub n'accepte plus un téléphone qui y était rattaché (l'appareil a été supprimé sur la machine du hub, ou son jeton a expiré), le téléphone affiche **Se reconnecter**, pas le premier écran : quel hub c'était et une phrase sur ce qui ne marche pas. Créez un nouveau QR sur ce hub (`Ajouter un appareil`) et reconnectez-vous. `Se connecter à un autre hub` oublie ce hub et va au premier écran. Quand le hub ne répond simplement plus un moment (le Mac s'est mis en veille, le réseau a changé), la connexion reste, et l'avis sous la barre du haut avec `réessayer` est le chemin.

## D'abord : laisser le hub accepter d'autres appareils

Sur la machine du hub, appuyez sur `Autoriser les autres appareils` dans le groupe Autres appareils de `Réglages › Installation, mise à jour et sauvegarde`. Le hub écoute alors sur l'adresse Tailscale de cette machine et redémarre une fois. Si vous avez activé `Autoriser les autres appareils` lors de la première installation, c'est déjà fait.

**Une machine sans Tailscale.** `Autoriser les autres appareils` propose l'adresse de réseau privé de cette machine (par exemple `192.168.0.12:7788`) au lieu d'une adresse Tailscale, avec un avertissement : n'importe qui sur ce réseau peut joindre ce port. C'est vrai aussi sur un Wi-Fi public, celui d'un café ou d'un hôtel. Un appareil a quand même besoin d'un QR ou d'un lien créé ici pour entrer. Sans adresse de réseau privé non plus, vous ne pouvez pas autoriser les autres appareils, et l'écran dit pourquoi. Le plus sûr est d'installer Tailscale.

### Choisir comment on le joint : Reach

`Choose how it is reached…`, dans `Réglages › Réseau`, ouvre la fenêtre Reach.

1. **Find** montre l'adresse d'écoute actuelle et le profil réseau utilisé. `Scan` lit seulement les adresses de cette machine et n'écrit rien.
2. **Choose** place Tailscale en tête, comme recommandé. Les adresses IPv4 et les noms DNS n'apparaissent qu'avec `Also offer IPv4 addresses and DNS names` activé, et en choisir un ajoute un avertissement sur qui peut joindre ce port. Cochez `I understand who can reach this port` pour continuer. Les profils enregistrés auparavant sont sous `Saved profiles`.
3. **Changes** montre chaque réglage qui change, avant et après, côte à côte.
4. Le chemin choisi est enregistré comme profil réseau et utilisé aussitôt. Le hub déplace son adresse d'écoute sans redémarrer et donne sa nouvelle adresse aux hubs reliés. `Undo`, dans **Check**, revient au profil utilisé auparavant.

Enregistrez comme profils les lieux entre lesquels vous passez, comme le réseau local de la maison, le tailnet A et le tailnet B ; quand vous changez, choisissez-en un dans Reach. Un profil ne change que lorsqu'une personne le choisit. Vous pouvez aussi modifier directement `hub.network_profiles` dans le fichier de réglages.

## Associer un téléphone

1. Sur la machine du hub, ouvrez **Ajouter un appareil**. La même étape s'ouvre depuis n'importe lequel de ces endroits : `Réglages › Appareils et autres hubs › Hubs ouverts par cette app`, l'en-tête de `Réglages › Appareils et autres hubs`, la palette de commandes ou l'étape Autres appareils et hubs de `Réglages › Démarrer`. Ouverte depuis l'un d'eux, son en-tête indique d'où (`opened from …`) et le bouton de retour y ramène. Tant que le hub n'accepte pas encore d'autres appareils, une étape **Réseau** vient d'abord : trois paragraphes sur ce qu'est Tailscale et pourquoi il faut l'avoir, puis le chemin à choisir. `Use Tailscale` coche trois choses d'après leur état réel — installé sur le Mac, connecté, le téléphone visible sur le même tailnet — et les relit quand vous revenez dans l'app ; `Continuer` s'active une fois le Mac sur le tailnet. `Même Wi-Fi uniquement` dit que le téléphone ne joindra pas le Mac hors de chez vous et avertit sur les Wi-Fi publics ; cochez l'avertissement pour continuer. Un hub qui accepte déjà des appareils montre les mêmes vérifications depuis `Comment un téléphone joint ce Mac`, à l'étape **Quoi**.
2. Choisissez le téléphone comme type d'appareil, et l'étape **Connexion** montre un QR. Au-dessus figurent le nom sous lequel le téléphone affichera ce hub (son alias) et `Renommer` ; en dessous, `Copier le lien`, et le texte à coller quand l'appareil photo ne peut pas servir est replié sous `Avancé : coller plutôt sur le téléphone`.
3. Pointez l'app appareil photo du téléphone (celle de l'iPhone, par exemple) vers le QR et Quilt s'ouvre. Sinon, collez le lien ou le texte sur le premier écran du téléphone ou sous Advanced dans `Réglages › Appareils et autres hubs › Se connecter à un hub`. Cet endroit indique où le QR se crée : `On the hub's machine: Settings › Setup › Other devices & hubs.` Avant la connexion, le téléphone ne peut pas savoir sur quelle machine (Mac · Linux · Windows) se trouve le hub, il dit donc seulement « la machine du hub ».
4. L'app ne se connecte pas tout de suite : elle montre d'abord de quel hub il s'agit, avec son nom, son adresse et le début de la clé épinglée. Si c'est bien votre hub, `connect` ; sinon, `cancel`.
5. Sur la machine du hub, la même fenêtre attend que le QR soit utilisé, puis demande `<appareil> est connecté — que peut-il faire ?`. Au-dessus figurent deux noms, celui du hub et celui de l'appareil, chacun avec `Renommer`. Un nom n'est pas un secret. Renommez le hub ou l'appareil d'un côté ou de l'autre, et la liste des appareils et les notifications de l'autre côté affichent le même nom. En dessous : les terminaux de cette machine, les nœuds dont l'appareil peut ouvrir les terminaux, et où se choisissent ses notifications (sur le téléphone, dans `Réglages › Notifications`). Tout commence désactivé ; `Terminé` enregistre ce que vous avez activé et ferme. Si le QR expire sans être utilisé, la fenêtre indique que vous pourrez le régler plus tard dans `Réglages › Appareils et autres hubs`.

![Quilt sur un téléphone après avoir scanné un code QR : le nom, l'adresse et la clé épinglée du hub, avec connect et cancel.](/captures/guide/phone.webp)

Un QR et son lien ne servent qu'une fois, dans les 10 minutes. Si vous scannez un QR déjà utilisé ou expiré, l'app vous dit pourquoi et ne fait rien : créez-en un nouveau. Le téléphone ne détient le jeton que d'un seul hub, et les autres hubs reliés à ce hub apparaissent en passant par lui, sous Hubs dans le menu ≡.

## Quand le réseau change

Un téléphone, ou un PC qui n'a que l'app, reconnaît son hub à sa clé, pas à son adresse. Il garde les adresses du code de connexion et celles que le hub lui donne ; quand l'adresse qu'il détient ne répond plus, il salue les autres avec la même clé. Si le hub n'est à aucune d'elles, il demande l'adresse de cette clé aux autres hubs que cet appareil joint directement. Une fois le hub trouvé, il passe à cette adresse sans bruit et continue : inutile d'associer de nouveau.

Si une adresse répond avec une autre clé, ce hub n'est pas utilisé et la ligne de connexion le dit en une ligne (`… answered with another key`). Cela veut dire que ce n'est pas le hub associé. Si vous avez remis le hub en place, associez de nouveau avec un nouveau QR.

## Utiliser le téléphone

Le téléphone est une télécommande : le terminal dans lequel vous travaillez occupe tout l'écran, et tout le reste est à un geste.

**La barre du haut** est la même sur tous les écrans. À gauche se trouve ≡, le menu des zones. À droite se trouve l'icône Inbox avec le nombre d'éléments qui vous attendent ; elle ouvre l'Inbox comme une feuille depuis n'importe quel écran. Au milieu se trouve ce que vous regardez :

- **Sur un terminal**, le nom du terminal, son hub et son état avec ▾. Appuyez dessus pour la liste des terminaux, groupés par hub : chaque ligne avec le mot de son état et ×, `New terminal on <machine>` pour chaque hub, et les terminaux terminés repliés sous `Past terminals`. × termine le terminal et demande toujours confirmation avant ; le terminal d'un agent peut se terminer avec ou sans écrire une passation. Balayez sur le côté sur le nom pour passer au terminal en cours suivant ou précédent. Maintenez une ligne pour +30 min, `Change to watch only`, `Take back`, `Share with…` et `Reorder`.
- **Ailleurs**, le nom de cette zone. Sur l'écran d'un hub et sur Flows, Artifacts, Documents et Security, ▾ choisit le hub quand il y en a plus d'un ; sur Boards et sur un tableau, ▾ choisit le tableau.

**La bande sous la barre du haut** n'apparaît que sur un terminal, et affiche sujet · compte · Fichiers · Boards · ⚙.

- **Sujet** ouvre `Nom, sujet et icône` : le nom, le sujet, le dépôt, si le terminal apparaît dans l'Inbox des autres hubs, et l'icône.
- **Compte** (pour Claude et Codex) ouvre les comptes de l'agent avec ce que chacun a utilisé, `Sign in or add an account…` et `Hand work to another agent…`, qui ouvre `Envoyer…`.
- **Fichiers** ouvre le dossier du terminal en plein écran. Maintenez un fichier ou appuyez sur son `…` pour `Mettre le chemin dans le terminal`, `Mettre comme @chemin`, `Copier le chemin` et `Ouvrir dans la visionneuse` ([Terminaux](terminals.md)). Fichiers n'est là que si ce téléphone peut ouvrir les terminaux de cette machine et si le hub est assez récent pour montrer leurs fichiers.
- **Boards** ouvre, dans une feuille par le bas, ce que le tiroir à côté d'un terminal montre sur un ordinateur : un tableau, avec d'abord ce qui vous attend, puis le travail de ce terminal, les groupes vers l'objectif et les autres tableaux ([HighFive et Jobs](highfive.md)).
- **⚙** ouvre les réglages du terminal : ce qui s'y exécute et son modèle, comme quoi il est rattaché, son compte, son utilisation, son contexte et son état, puis `Nom, sujet et icône…`, `Changer de compte…`, Boards, `Afficher dans d’autres hubs`, `Passerelle de terminal`, `Copy folder` et le partage, et `End terminal…` tout en bas.

**Le menu ≡** arrive par la gauche. De haut en bas : Terminals, avec jusqu'à quatre terminaux récents dessous pour y aller directement et `Show all · New terminal` ; Inbox ; Boards ; Hubs, une ligne par hub ; et sous More, Agents, Nodes, Flows, Artifacts, Documents, Security et Réglages. L'endroit où vous êtes est mis en évidence. Maintenez la ligne d'un hub pour réordonner les hubs.

**Choisir une zone** ferme le menu et la zone occupe tout l'écran. En haut, `Retour à <terminal>` revient au dernier terminal que vous avez regardé. Terminals va au dernier terminal ; s'il n'y en a aucun d'ouvert, il ouvre l'écran des terminaux, dont les onglets sont Open, Past et Bridges. Sous Past, `Effacer les terminaux passés` les masque sur ce téléphone et ne supprime rien. Un hub ouvre son écran avec les mêmes onglets que sur le bureau (Summary, Activity, un par agent par défaut) et `Settings ↗`. Sous le nom du hub, le Summary indique où tourne le hub et sa version (par exemple `Quilt 1.0.0-beta.35`) ; `Réglages › Apparence › Ce hub` montre aussi la version. Agents et Nodes sont des listes groupées par hub.

**Boards** liste chaque tableau ouvert sur une ligne, son terminal pilote et ce qu'il fait, la prochaine étape, et ce qui attend une décision ou est bloqué. Les tableaux qu'aucun terminal ne dirige, ou dont le pilote n'est pas connecté, viennent en premier. `Tableaux par hub` et `Démarrer un nouvel objectif` sont sous la liste. Un tableau s'ouvre sur `Your turn` ; les onglets `Flow` et `Board` sont en haut. Les boutons de colonne et les panneaux `View` et `?` de l'onglet `Board` sont décrits dans [HighFive et Jobs](highfive.md).

- **Inbox.** La feuille de l'icône montre ce qui attend ; les approbations s'y décident directement avec Approve, Deny (avec une note) ou Later, et `Open Inbox` ouvre l'Inbox entier, comme Inbox dans le menu ≡. Dans l'Inbox, ce qui demande votre intervention vient d'abord, ce qu'il suffit de lire en dessous.
- **Terminaux.** Il y a la barre de touches, un champ de saisie de texte, et l'envoi de photos ou de fichiers ([Terminaux](terminals.md)). Maintenir le texte donne Copy, Copy as shown, Paste et Select All.
- **Réglages.** Vous y voyez les réglages du hub. Les étapes qui ne peuvent se faire que sur la machine du hub l'indiquent avec « Applies on <machine> ». Exception : les changements de skills et de plugins s'appliquent aussi depuis un téléphone associé ([Skills et plugins](skills.md)).

**Retour sur Android** ferme d'abord ce qui est le plus proche : une feuille, puis la liste des terminaux ou le menu ≡, puis l'écran de la zone, qui revient au dernier terminal. Sur un terminal, retour met l'app en arrière-plan.

![Sur le téléphone : codex-1 veut exécuter une commande. Approuvez-la, refusez-la avec une note, ou remettez-la à plus tard.](/captures/android-phone-approval-412.webp)

## Notifications push

Un téléphone associé sonne même quand l'app est fermée. Le hub envoie directement, par le service de notifications push d'Apple (APNs) pour l'iPhone, et par Firebase Cloud Messaging (FCM) pour Android. Aucun autre serveur ne se trouve entre les deux.

- Ce qui est notifié se choisit dans `Réglages › Notifications` sur le téléphone. Au départ, tous les interrupteurs sont activés sauf `Entre agents : travail transmis ou répondu` ; la réponse à ce que vous avez demandé, ce qu'on partage avec vous et le travail qui n'est pas arrivé sont sous `Pour vous`. Le hub conserve ce choix pour ce téléphone.
- La ligne `push`, tout en haut de la section, indique la situation actuelle : `on (APNs production)` ou `on (FCM)` signifie que l'envoi fonctionne ; `off` indique ce qui manque.
- Le texte d'une notification ne contient que ce qui se passe et qui est concerné (par exemple `claude.main asks to run a tool`). Une répartition du travail proposée ajoute son titre, et une décision sur un tableau ajoute la carte et le début de sa question. Les arguments et la sortie des outils n'y figurent pas, car ils passeraient par les serveurs d'Apple ou de Google. Pour le contenu, ouvrez l'app.
- Quand quelqu'un est devant la console du Mac, le hub retient la notification push.
- Le hub associé suit aussi les approbations des hubs reliés et les envoie au téléphone, avec le nom de ce hub devant le titre.
- La même notification n'arrive jamais deux fois. Associé à plusieurs hubs, le téléphone ne sonne qu'une fois pour un même événement, et une demande qui attend une réponse et une approbation n'est qu'une notification. Quand l'app est au premier plan, le téléphone n'affiche pas de bannière ; l'app la montre une fois, à l'intérieur.
- Quand vous écrivez plusieurs fois de suite sur un même tableau, la première écriture sonne aussitôt ; celles des 2 minutes suivantes arrivent en une seule notification qui en donne le nombre. Ce qui vous attend, comme une décision ou une approbation, n'est jamais regroupé et arrive toujours aussitôt.
- Le courrier que les agents envoient à un terminal ne sonne pas quand il arrive dans la boîte aux lettres. Les approbations, les questions qui vous sont posées et les tours réellement terminés sonnent comme avant.

Ce qui active les notifications push, ce sont des fichiers de clés que la personne qui gère le hub place dans le dossier du hub (`~/.quilt`). Pour l'iPhone, la clé d'Apple (`apns/AuthKey_<Key ID>.p8` et la section `push` de `hub.json`) ; pour Android, la clé de compte de service Firebase (`fcm/service-account.json`). L'app iPhone installée par TestFlight a besoin de la clé de production (`production_key_id`). Certains téléphones Android retardent les notifications des apps fermées pour économiser la batterie. Si elles arrivent en retard, autorisez l'exécution en arrière-plan dans les réglages de batterie de Quilt sur ce téléphone.

## Rattacher un Mac ou un PC qui n'a que l'app

Un Mac, un PC Windows ou un PC Linux qui fait tourner l'app sans hub est un écran qui affiche le hub d'une autre machine.

1. Sur ce PC, connectez-vous à Tailscale, puis installez et ouvrez Quilt. Comme il n'y a pas de hub, la fenêtre d'accueil s'ouvre d'abord. Si vous ne mettez pas de hub en place sur ce PC, fermez-la avec `Later`.
2. Sur la machine du hub, choisissez le type de ce PC dans `Ajouter un appareil` ; `Ajouter un appareil` affiche alors un texte à coller.
3. Collez-le dans `Réglages › Appareils et autres hubs › Se connecter à un hub` sur ce PC (la ligne Un hub sur une autre machine, tout en bas d'Installation et mise à jour, mène au même endroit).

Une machine qui a son propre hub n'est pas un appareil, mais un hub. Ces machines se relient entre elles avec Connect, décrit dans [Passations et liaison de hubs](handoffs.md).

## Les autorisations de chaque appareil

Les appareils rattachés apparaissent dans `Réglages › Appareils et autres hubs › Mes appareils`, avec l'heure à laquelle ils ont été vus pour la dernière fois et leur chemin.

![Les réglages Connections d'un hub : les consoles et téléphones associés, les nœuds dont chaque appareil peut ouvrir les terminaux, et si le travail envoyé par d'autres hubs s'exécute aussitôt ou attend dans l'Inbox.](/captures/devices.webp)

- **machine terminals.** Les terminaux de la machine où tourne le hub elle-même. Désactivés au départ, ils ne s'activent que depuis la machine du hub. Chaque appui part aussitôt vers le hub : il n'y a rien à enregistrer. Une fois désactivés, l'écran de terminal de cet appareil se détache en moins d'une seconde, mais les terminaux et leurs programmes restent.
- **Terminaux et fichiers des nœuds.** Ils s'autorisent nœud par nœud. Un ordinateur dont l'autorisation est la lecture seule ne s'ouvre depuis aucun appareil.
- `Déconnecter cet appareil…` déconnecte ce seul appareil. L'adresse de notification push du téléphone disparaît aussi.
