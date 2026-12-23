---
title: Hubs et agent par défaut
description: La barre d’icônes, le panneau, le premier écran et l'écran du hub de la console, les réglages uniques rangés selon ce que vous venez faire, la barre des menus, et comment choisir l'agent par défaut, le nommer et le relancer.
---

# Hubs et agent par défaut

Un hub, avec ses nœuds et son agent par défaut, forme l’unité que vous voyez dans la console. Chaque appareil en fait tourner un, et une même machine peut en accueillir plusieurs. L'agent par défaut est la session propre du hub, et non celle d’un nœud : il reste toujours lancé et reçoit le travail.

La fenêtre de travail comporte trois parties, de gauche à droite : la **barre d’icônes**, une colonne étroite d'icônes toujours présente ; le **panneau** à côté, qui liste une seule zone à la fois ; et l'écran, avec ses onglets en haut. La console s'ouvre sur l'écran du hub de cette machine.

## La barre d’icônes et le panneau

La barre d’icônes a un bouton par zone. De haut en bas, ce sont Inbox, Terminals, Boards, Agents, Nodes, Flows, Artifacts, Documents, Security et Hubs ; Réglages et le point d'interrogation (**Guide**) sont tout en bas. Les noms des zones sont en anglais quelle que soit la langue ; laissez le pointeur sur un bouton pour voir son nom. Appuyer sur une zone ouvre sa liste dans le panneau, et appuyer de nouveau sur le même bouton replie le panneau pour donner plus de largeur à l'écran. La console retient la zone que vous avez choisie et si le panneau était replié.

Le logo Quilt, tout en haut de la barre d’icônes, ouvre le premier écran (voir plus bas). Les onglets que vous aviez ouverts restent où ils sont.

La barre d’icônes n'affiche un nombre que pour ce qui attend une personne : sur Inbox, les éléments qui attendent votre décision ([Inbox](inbox.md)) ; sur Boards, les décisions que les tableaux attendent et les cartes bloquées ([HighFive et Jobs](highfive.md)). Security affiche un point quand il y a quelque chose à regarder, et Réglages en affiche un quand une version plus récente est sortie.

**Ce que liste le panneau de chaque zone.** Quand la console connaît plus d'un hub, le panneau groupe sa liste par hub, sous un en-tête avec le nom du hub et l'endroit où il tourne (`this machine` ou `on another machine`). Avec un seul hub, il n'y a pas d'en-tête.

- **Inbox.** Ce qui vous attend sur chaque hub, cinq lignes au plus et le reste sous `{n} de plus dans la Réception` ; ce que vous avez lu et ce qui a circulé entre agents sont repliés sous `Read` et `Between agents`.
- **Terminals.** Les terminaux de cette machine, avec `+` pour un nouveau terminal et la ligne Terminals qui les ouvre tous. Agents, terminaux et apps sont groupés quand il y a plus d'un genre. Un terminal dont le programme s'est terminé et qui est resté silencieux plus de sept jours se replie sous `Past`. Quand un agent lancé dans un terminal est rattaché au hub, une ligne **Terminal bridges** apparaît ici ([Terminaux](terminals.md)). Viennent ensuite les terminaux des autres machines et ceux `Shared with you`.
- **Lignes d'apps.** Dans le groupe des apps de Terminals, appuyer sur une ligne comme Claude, Codex ou LM Studio ouvre un petit menu. Dans l'app de bureau, `Open <app>` fait passer cette app au premier plan quand elle est sur cette machine. Pour LM Studio, `Models and Helper Model…` mène à `Réglages › Agents et modèles › Modèle d'aide` ; pour l'app d'un agent, `Connect Agents…` mène à Connecter des agents avec cet agent choisi. Quilt ne voit pas les conversations à l'intérieur de ces apps.
- **Boards.** Les tableaux de chaque hub, avec `Start a new goal` et la ligne Cover ; les tableaux fermés sont repliés ([HighFive et Jobs](highfive.md)).
- **Agents.** Les agents par défaut de chaque hub et les sessions des nœuds.
- **Nodes.** Les ordinateurs de chaque hub : cet ordinateur en haut, les dossiers, conteneurs et machines virtuelles qu'il contient dessous, puis les autres ordinateurs avec `connecté` ou `non connecté`, et `Add a node`. Les documents, les artefacts et les serveurs de modèles n'y sont pas ([Nœuds](pieces.md)). Ceux qui sont éteints se replient sur une ligne.
- **Flows, Artifacts, Documents, Security.** La ligne de chaque hub pour cet écran ; Documents liste aussi les collections de documents ([Documents](documents.md)).
- **Hubs.** Les hubs que connaît cette console, chacun avec son état. Appuyer sur un fait passer à ce hub, et Activity se place sous le hub au premier plan. Le `+` (`Connect a hub`) ouvre la quatrième étape de `Réglages › Démarrer`, `Autres appareils et hubs`, sur cette branche. Faire entrer un autre appareil ou le hub d'une autre machine commence là, ou avec les deux boutons en tête de `Réglages › Appareils et autres hubs` ([Téléphone et appareils](phone.md), [Passations et liaison de hubs](handoffs.md)). `New hub here`, qui ajoute un hub de plus sur cette machine, se trouve dans `Réglages › Appareils et autres hubs › Hubs ouverts par cette app`, dans la palette de commandes et sur une ligne à l'intérieur de cette étape.

Au pied du panneau se trouvent la langue et le chiffre d'utilisation (par exemple `5h 59%`), la limite du compte de l'agent utilisé en ce moment ; appuyer dessus ouvre `Réglages › Agents et modèles › Limites des comptes`. Réglages, au pied de la barre d’icônes, ouvre la page Démarrer tant qu'il reste une des quatre étapes de Démarrer, et une fois tout terminé, la dernière page que vous avez regardée. Guide montre ce qui fonctionne et ce qui manque sur le hub que vous regardez.

**Changer la barre d’icônes.** `Réglages › Apparence › Barre d’icônes` liste les zones dans l'ordre de la barre. Faites glisser une ligne, ou déplacez-la avec Alt+↑/↓, et désactivez les zones que vous n'utilisez pas. Inbox est toujours affiché, et Réglages reste au pied. `Reset rail` remet l'ordre initial. Le hub garde ce réglage, donc toutes vos consoles affichent la même barre.

**Fenêtres plus étroites.** Entre 721 et 1023 pixels de large, la barre d’icônes reste et le panneau s'ouvre par-dessus l'écran ; choisir une ligne le ferme. À 720 pixels et moins, la console prend la disposition du téléphone ([Téléphone et appareils](phone.md)).

La fine bande en bas de l'écran indique comment cette console est rattachée au hub. À gauche, le nom du hub et vos droits ; à droite, le rechargement (↻), l'intervalle de rechargement automatique (auto refresh, 10 secondes par défaut) et **connection**. La palette de commandes (⌘K) retrouve par leur nom les écrans, les réglages et les sessions, où que vous soyez. Les touches numériques choisissent les onglets du haut : de ⌘1 à ⌘9 (de Ctrl+1 à Ctrl+9 sous Windows · Linux) mettent devant le premier au neuvième onglet après celui du hub, et ⌘0 (Ctrl+0) ouvre l'Summary du hub de cette machine, en passant au hub de cette machine si un autre était affiché. Elles marchent aussi avec le clavier dans un terminal, et le shell ne les reçoit pas ; la disposition du téléphone n'a pas ces touches.

## Le premier écran

Quand aucun onglet n'est au premier plan (tous les onglets sont fermés, ou vous avez appuyé sur le logo Quilt), le premier écran s'affiche.

- **La ligne de recherche.** « Where to? » ouvre la palette de commandes (⌘K), qui retrouve un écran, un terminal, un tableau ou une commande.
- **Pinned.** Les hubs, tableaux, terminaux et nœuds que vous ouvrez souvent. `Add pin` cherche un élément à épingler, et l'épingle d'une ligne de Recent épingle cette ligne ; × retire une épingle. Le hub garde les épingles, elles sont donc les mêmes sur chacune de vos consoles. Un hub trop ancien pour les garder le dit, et les épingles restent alors sur cet appareil seulement.
- **Recent.** Ce que vous avez ouvert en dernier sur cet appareil, le plus récent d'abord, six au plus.
- **Inbox.** En bas, combien d'éléments vous attendent, avec un lien vers l'Inbox.

Une ligne de Pinned ou de Recent dont le hub a disparu, n'est pas relié ou ne répond pas reste affichée avec une ligne qui en dit la raison.

## L'écran du hub

Appuyez sur un hub dans le panneau Hubs (ou ⌘0 pour le hub de cette machine) pour l'ouvrir. Ses onglets sont **Summary**, **Activity** et un onglet par agent par défaut, avec son nom, son état et ses tours non lus.

- **Summary.** L'en-tête porte le nom du hub, l'endroit où il tourne, une ligne indiquant combien de sessions travaillent et combien de nœuds sont éveillés, et `New terminal`, `Send file…` (quand un hub est relié, [Envoyer des fichiers](files.md)) et `Hand off work`. Viennent ensuite, dans l'ordre : **Needs you**, ce qui vous attend avec `Open Inbox`, et les lignes d'avis (par exemple, cette machine n'a pas encore de hub, un hub plus récent est disponible — `update the hub` —, un fichier d'instructions a été trouvé) ; **Try these first**, jusqu'à ce que les trois soient faits ([Premiers pas](getting-started.md)) ; une carte quand l'agent par défaut n'a pas pu démarrer ; **Recent work** avec les passations ouvertes ; la carte **Nodes** ; et les tâches planifiées. Le Summary n'a pas de carte pour les agents : chaque agent par défaut a son propre onglet.
- **Activity.** L'historique de ce qui s'est passé dans ce hub. Vous pouvez y suivre jusqu'au bout qui a confié quoi à qui.
- **L'onglet d'un agent par défaut.** Le même écran que celui décrit plus bas dans L'agent par défaut.

Sur un écran de largeur bureau, l'écran du hub n'a pas d'onglet Réglages ; Réglages est au pied de la barre d’icônes.

![Le Summary d'un hub : ce qui vous attend, les nœuds et leurs états, le travail récent avec ce qui reste ouvert, et les tâches planifiées.](/captures/guide/applique.webp)

## Réglages

Les réglages sont uniques, rangés selon ce que vous venez faire, et identiques sur toutes les plateformes : la fenêtre de réglages de l'app de bureau, un navigateur et un téléphone montrent les mêmes pages dans le même ordre. Choisissez un hub en tête, et ses réglages se placent sur les mêmes pages que ceux de cet appareil. Une section gardée sur cet appareil seulement porte `Cet appareil uniquement` à côté de son nom ; toutes les autres sections appartiennent au hub choisi et lisent et écrivent le fichier de réglages de ce hub (`hub.json`).

**Dans l'app de bureau, c'est une seule fenêtre de réglages.** Dans les apps Mac, Windows et Linux, les réglages ne sont pas dans la fenêtre de travail mais dans une seule **fenêtre de réglages** à part. `Settings…` dans le menu de l'app (⌘, ; sous Windows et Linux, Ctrl+,) et Réglages au pied de la barre d’icônes l'ouvrent sur Démarrer tant que Démarrer n'est pas terminé, et ensuite sur la dernière page que vous avez regardée. La palette de commandes et les liens de réglages placés un peu partout dans les écrans l'ouvrent sur leur section, et un lien dans une phrase à l'écran porte le vrai nom de cette section (par exemple `Réglages › Agents et modèles › Agent par défaut`). Ouvrir les réglages laisse intacts les onglets, le panneau et les terminaux de la fenêtre de travail, et si la fenêtre est déjà ouverte, elle passe au premier plan. Quand vous enregistrez dans la fenêtre de réglages, la fenêtre de travail relit aussitôt la nouvelle valeur. Sur le téléphone, `Réglages` à la fin du menu ≡ ouvre les mêmes pages sous forme de liste. Dans un navigateur, Réglages au pied de la barre d’icônes les ouvre comme un écran, et le panneau devient la liste des pages de réglages ; appuyez de nouveau sur Réglages pour le replier.

Démarrer vient d'abord, puis quatre groupes : Au quotidien, Connexions, Espace de travail et Gestion. Chaque page dit en une phrase à quoi elle sert, et une page qui a un état à montrer commence par une carte qui le montre maintenant (Approbations et sécurité, Réseau, Appareils et autres hubs) ; ce que vous modifiez est sous cette carte.

| Page | Sections et ce qu'elles font |
|---|---|
| Démarrer | Les quatre étapes jusqu'à la première utilisation et leur état ([Premiers pas](getting-started.md)), et Skills et plugins ([Skills et plugins](skills.md)) |
| Agents et modèles | Agent par défaut (quel agent, son modèle et son effort), Rôles et consignes (les consignes du hub, écrites sur place), Harness, Limites des comptes (les fenêtres de limite de chaque compte d'agent et leur heure de réinitialisation, pour tout le compte, y compris ce qui a été utilisé hors de Quilt), Comptes (vos comptes, l'ordre dans lequel ils prennent le relais, les exceptions par nœud, les modèles locaux de repli), Utilisation de ce hub (les jetons, tours et coûts consommés par les sessions Quilt sur ce hub — le coût est une estimation en dollars aux tarifs de l'API, pas le montant facturé), Modèle d'aide (le modèle qui rédige les brouillons : flux, instructions de HighFive, Explain), Continuité des sessions (une conversation pleine se poursuit dans une nouvelle ; les tours sont mis en pause près d'une limite d'utilisation), Changements de compte (chaque fois qu'un compte a pris le relais d'un autre) |
| Approbations et sécurité | D'abord, un tableau de ce que chacun fait sans vous demander et du moment où il demande : l'agent par défaut, les agents de nœud, les agents de terminal, le travail envoyé par d'autres hubs, et pendant votre absence. Ensuite Envois et règles d'approbation, et Règles d'approbation des nœuds : chaque règle se lit comme une phrase, `Ajouter une phrase` en ajoute une, et un motif ne s'écrit que sous Avancé dans la règle ([Règles d’approbation et approbations](gate-policy.md)) |
| Pendant votre absence | Tâches planifiées, Cover ([HighFive et Jobs](highfive.md)), Flux (combien tournent à la fois) |
| Notifications | Ce qui arrive sur cet appareil, et quand (Cet appareil uniquement) |
| Réseau | Maintenant (Tailscale, le profil réseau utilisé, qui joint ce hub), Portes ouvertes par ce Mac (apps et téléphones, serveurs distants, aperçu web, pages partagées : qui joint chacune), Joindre les autres hubs (l'adresse par laquelle chaque hub relié est joint, et son dernier contact), Profils réseau (`Changer de réseau…` ouvre l'assistant qui le change) |
| Appareils et autres hubs | Maintenant, avec `Ajouter un appareil` et `Connecter un autre hub` en tête ; Mes appareils (une carte par appareil ; ce qu'il peut faire est sous `Droits`), Autres hubs (les deux sens sur une seule carte), Hubs ouverts par cette app (Cet appareil uniquement : les hubs que connaît cette console, `New hub here`, et le retrait d'un hub), Se connecter à un hub (Cet appareil uniquement : là où vous collez un lien reçu) |
| Fichiers reçus | Où arrivent les fichiers envoyés par d'autres appareils et hubs, et quand on vous demande ([Envoyer des fichiers](files.md)) |
| Nœuds | Liste des nœuds, Préparation par type, Modèles de nœud ([Nœuds](pieces.md)). Les réglages propres d'un nœud sont aussi dans l'onglet Réglages de son écran |
| Terminal | Apparence du terminal (thème, police, taille, marges, gardés sur le hub et identiques sur tous les appareils), Copier et coller (Cet appareil uniquement : touches de copie et de collage, copie à la sélection, et une taille de texte du terminal pour cet appareil — laissée vide, la taille choisie dans Apparence du terminal), Liens du terminal (Cet appareil uniquement), Ligne d'état (la ligne d'état sous un agent dans un terminal : mode, disposition, éléments et un aperçu) |
| Longues conversations | Continuité du terminal (poursuivre dans une nouvelle conversation, et les rappels de courrier, pour les agents de terminal — [Terminaux](terminals.md)) |
| Apparence | Apparence (Cet appareil uniquement : thème, police des conversations, taille du texte de l'écran de 90 à 150 % — le terminal ne la suit pas ; dans l'app de bureau aussi Barre des menus et Dock, voir La barre des menus plus bas), Ce hub (son nom et sa version ; les coûts sont partout en dollars uniquement) |
| Installation, mise à jour et sauvegarde | Installation et mise à jour (Cet appareil uniquement : installer, vérifier, mettre à jour, redémarrer ou arrêter le hub de cette machine — [Installer, mettre à jour, revenir en arrière](install.md)), Stockage (la place que prend ce hub sur sa machine, et `Clear cache…`), Sauvegarde et déplacement (versions précédentes des réglages, déplacement vers un autre hub) |
| Aide | Les documents que ce hub contient : le manuel, le guide que lisent ses agents, et ce qui a changé dans chaque version |
| Avancé | Fichier de réglages (modifier tout le fichier avec `raw json`), Détails de connexion (la clé du hub, le socket et le fichier de jeton), Développeur (Cet appareil uniquement) |

**Stockage et Clear cache….** `Réglages › Installation, mise à jour et sauvegarde › Stockage` montre en trois lignes la place que prend ce hub sur sa machine. `Database` est `quilt.db`, qui contient les enregistrements, le courrier des terminaux et l'état du hub ; `Archives` sont les enregistrements anciens déplacés quand les enregistrements ont dépassé 200 Mo (`quilt-archive-<date>.db`) ; `Cache` est ce qui peut être supprimé (`show` ouvre ses éléments et la raison pour laquelle certains restent cette fois). `Clear cache…` montre d'abord ce qui sera supprimé, ce qui ira à la corbeille et où, et ce qui reste cette fois et pourquoi ; seul `Clear cache` le fait. Il supprime les sauvegardes de mise à jour au-delà des trois plus récentes, les pièces jointes reçues dont le délai est passé, et les caches du HUD et des sondes de modèles. Les fichiers d'archive ne sont pas supprimés : ils vont à la corbeille du système, d'où vous pouvez les récupérer (là où le hub ne peut pas utiliser de corbeille, comme sous Windows, dans `trash/<date>/` du dossier du hub). Dans cette version, les anciens fichiers d'enregistrement (`transcript.jsonl`, `terminals.json`, `state.json`) restent, pour que vous puissiez encore revenir à la version précédente. `quilt.db`, les réglages, les clés et les jetons ne sont jamais touchés. À la fin, une ligne dit combien a été libéré et les tailles sont relues. Le bouton n'existe que dans une console ouverte sur la machine de ce hub (le jeton de l'opérateur) ; le téléphone et les consoles d'autres machines ne voient que les tailles. Depuis un terminal, c'est `hubctl storage` et `hubctl cache clear` (sans `--yes`, il ne fait que lister).

**À qui sont ces réglages.** L'en-tête des réglages nomme le hub choisi et l'endroit où il tourne : `this machine`, ou `on another machine` pour un hub que vous joignez d'ailleurs. Dans ce cas, ce que seule la personne de cette machine peut modifier est désactivé, avec la raison à côté.

L'enregistrement se fait section par section, avec le `save` placé juste sous ses champs ; un interrupteur qui dit s'enregistrer aussitôt le fait dès qu'on appuie dessus. Il n'y a pas de bouton pour tout enregistrer d'un coup. À chaque enregistrement, la version précédente reste sur le hub et peut être restaurée dans Sauvegarde et déplacement. Si vous modifiez un champ que le hub ne lit qu'au démarrage, le bouton devient `save and restart the hub`. `Rechercher un réglage`, en haut à gauche, et la palette de commandes retrouvent les pages et les sections par leur nom et leurs mots, dans la langue de l'écran et en anglais (par exemple `réseau` ou `phone`).

**Utilisation.** Le chiffre au pied du panneau (par exemple `5h 59%`) est la même lecture que `Réglages › Agents et modèles › Limites des comptes`. Si vous changez de compte (par exemple de votre compte personnel vers votre compte professionnel pour un projet du travail), seul le compte utilisé en ce moment reste au pied du panneau, et Limites des comptes montre pour chaque compte les sessions qui l'utilisent et les lignes des changements récents. Un compte que vous n'utilisez plus reste plus bas, dans `Other accounts seen on this hub` (replié), avec les derniers chiffres lus, pour que vous voyiez quand sa limite se libère. Le pied du panneau ne change pas ; le remplissage de la conversation de chaque session s'affiche en anneau sur sa ligne ([Terminaux](terminals.md)).

**Ajouter un compte.** `Réglages › Agents et modèles › Comptes` contient vos propres comptes d'abonnement, chacun dans un dossier à lui sur la machine du hub, où vous vous connectez avec la connexion propre à l'agent ; Quilt ne garde aucun jeton de ces comptes. `Ajouter un compte` commence par `Trouvé sur ce Mac` (`Trouvé sur cet ordinateur` sur les autres systèmes) : les agents connectés sur la machine du hub, une ligne chacun avec l'agent, le compte et l'endroit où sa connexion est gardée, et `Add` sur la ligne. Aucun jeton ni autre secret n'est lu ou affiché, et une console sur une autre machine voit l'agent et son état sans l'e-mail du compte. `Un nouveau compte par son nom` en ajoute un qui n'est pas encore connecté : choisissez l'agent, donnez-lui un nom, cochez que le compte est à vous, et appuyez sur `Add`. Le hub lui crée un dossier à lui ; connectez-vous une fois dans ce dossier avec `Se connecter ici`, qui y ouvre un terminal avec la connexion propre à l'agent, ou en copiant la ligne affichée (par exemple `CODEX_HOME=… codex login`) dans un terminal de la machine du hub, puis appuyez sur `Chercher à nouveau`. Un dossier que vous utilisez déjà, comme `~/.company-codex`, s'ajoute tel quel sous `Un dossier déjà connecté`. Votre propre connexion reste telle quelle. Dès lors, une session sur un nœud local s'ouvre avec le premier compte prêt de son agent. Quand ce compte atteint sa limite ou que sa connexion expire, l'Inbox (ou HighFive) demande s'il faut attendre (ou se reconnecter) ou confier le travail à un autre agent ; Quilt ne le fait pas passer de lui-même sur un autre compte du même agent, et c'est à vous de choisir de le faire ([Nœuds](pieces.md)). `claude.main` et vos propres terminaux restent toujours sur votre propre connexion. Antigravity est trouvé mais `used as it is` : sa connexion est une seule entrée du trousseau, qui ne peut pas être répartie en comptes. Quand rien n'est trouvé, une ligne dit pourquoi (pas connecté, ou seulement dans le trousseau).

Les réglages d'un hub relié ne s'ouvrent que si cette liaison est en Full trust. Sinon, quand vous choisissez ce hub, une ligne donnant la raison s'affiche à la place de ses pages, et les réglages de ce hub se modifient sur sa propre machine.

## La barre des menus

L'app de bureau reste dans la barre des menus du Mac (la zone de notification sous Windows et Linux) même sa fenêtre fermée. Son icône montre ce qui vous attend, et un clic ouvre un menu court. Ce menu est un menu du système, pas un écran, et le hub continue de tourner de son côté, que l'app soit ouverte ou non. Les mots du menu suivent la langue d'écran de la console.

**L'activer et la désactiver.** Dans l'app de bureau, `Réglages › Apparence › Apparence` contient un groupe `Barre des menus et Dock` (Cet appareil uniquement). `Garder Quilt dans la barre des menus` est activé par défaut : fermer la fenêtre laisse Quilt dans la barre des menus, et seul `Quitter Quilt`, dans le menu, le termine. Désactivé, fermer la dernière fenêtre termine Quilt. Sur un Mac, un second interrupteur, `Afficher dans le Dock sans fenêtre ouverte`, est désactivé par défaut : tant qu'il l'est, Quilt quitte le Dock quand il n'a plus de fenêtre et y revient dès qu'une fenêtre s'ouvre. Il ne se change que si le premier est activé. Les deux interrupteurs s'enregistrent dès que vous les touchez. Un navigateur et un téléphone n'ont pas de barre des menus et n'affichent pas ce groupe.

**Ce que contient le menu.** Le menu interroge le hub toutes les 15 secondes et de nouveau quand le pointeur atteint l'icône : les nombres sont donc ceux du hub. De haut en bas :

- **En attente.** Combien de choses vous attendent, puis les cinq premières. Une approbation d'outil ordinaire ouvre un petit sous-menu `Approuver`, `Refuser` et `Ouvrir dans Quilt` ; tout autre type ouvre la fenêtre sur cet élément. S'il y a des avis non lus, une ligne en donne le nombre.
- **Attention.** Les comptes qui ont dépassé leur limite d'utilisation, les sessions dont la conversation est presque pleine, le travail qu'un autre hub a confié ici et les mises à jour à faire : trois lignes au plus, et une de plus pour le reste. Une limite ouvre `Réglages › Agents et modèles › Limites des comptes` ; les autres ouvrent la session ou l'Inbox.
- **Envoyer….** Les cinq sessions auxquelles cet appareil a envoyé en dernier. Sur un Mac, une petite boîte demande quoi envoyer et une notification dit comment ça s'est passé ; sous Windows et Linux, et tant que vous n'avez rien envoyé, c'est le `Envoyer…` de la fenêtre qui s'ouvre ([Inbox](inbox.md)).
- **Artefacts récents.** Les cinq artefacts les plus récents (plus bas).
- **Utilisation.** Une ligne avec la part de la limite de la session en cours que le compte de l'agent par défaut a utilisée, comme au pied du panneau.
- **Fenêtres de terminal.** Les terminaux ouverts dans leur propre fenêtre, par titre. Ils restent ouverts quand la fenêtre de travail se ferme, et c'est ici qu'on les retrouve.
- `Ouvrir Quilt`, `Réglages…` et `Quitter Quilt`. Quand le hub ne répond pas, le menu dit `Hub non connecté` et ne garde qu'Envoyer…, Artefacts récents et ces trois lignes.

**Quand vous fermez la fenêtre.** Fermer la fenêtre de travail ne la cache pas : la fenêtre et sa page web sont entièrement retirées, et la mémoire qu'utilisait l'écran est rendue. La fenêtre de réglages se ferme avec elle ; les fenêtres de terminal restent, et sinon seule l'icône demeure. `Ouvrir Quilt`, une ligne qui ouvre un élément ou (sur un Mac) l'icône du Dock recréent la fenêtre, sur cet élément s'il y en a un. Le hub, ses sessions et ses terminaux ne sont pas touchés.

**Notifications.** Tant qu'aucune fenêtre de Quilt n'est ouverte, un élément qui se met à attendre s'affiche une fois en notification du système, `Quilt — quelque chose vous attend`, avec son titre. Comme le menu, elle suit la langue de l'écran de la console. Ce qui attendait déjà au lancement de l'app n'est pas annoncé, et le même élément ne l'est jamais deux fois. Quand une fenêtre est ouverte, ce sont ses propres notifications qui s'en chargent ([Inbox](inbox.md)). Toucher la notification ouvre la fenêtre sur cet élément. Sous Windows, il faut la toucher tant qu'elle est à l'écran ; touchée plus tard dans le Centre de notifications, elle ne mène pas à cet élément.

**Artefacts récents.** Les cinq artefacts les plus récents de ce hub et des hubs connectés dont sa liste reprend les artefacts. Les lignes de ce hub portent une petite image fixe de la page. En choisir un ouvre son adresse dans le navigateur par défaut. Sur un Mac, maintenir ⌥ en choisissant un artefact de ce hub l'ouvre plutôt dans Coup d'œil ; la ligne d'un hub connecté n'a ni image ni Coup d'œil. `Tous les artefacts dans Quilt` ouvre la liste complète dans la fenêtre. Sans liste, une ligne dit pourquoi : aucun nœud d'artefacts sur ce hub, artefacts injoignables, ou aucun artefact pour l'instant.

**Windows et Linux.** Le même menu se trouve dans la zone de notification. Seul le Mac affiche le nombre en attente à côté de l'icône ; sous Windows, le nombre est dans l'info-bulle de l'icône, et sur les deux c'est la première ligne du menu. L'interrupteur du Dock, la petite boîte d'envoi et Coup d'œil sont propres au Mac. Sous Linux, l'icône est dessinée avec AppIndicator : le .deb installe `libayatana-appindicator3-1` et l'AppImage l'embarque. GNOME n'affiche pas d'icônes de zone de notification par lui-même : il faut l'extension AppIndicator (activée par défaut sur Ubuntu).

## L'agent par défaut

L'agent par défaut est l'un de `claude.main`, `codex.main` ou `antigravity.main`. Il ne démarre pas avec le hub : c'est le premier message adressé à cette session qui le lance. Ce que vous envoyez depuis la console, `hubctl send`, le relais d'une autre session, une tâche planifiée et HighFive le lancent tous : vous n'avez donc pas besoin d'appuyer sur un bouton de démarrage. Une session non démarrée apparaît comme un anneau vide, avec « not started yet — the first message starts it » au-dessus du champ de saisie. C'est un état normal, il n'y a rien à corriger.

Appuyez sur l'onglet de l'agent par défaut sur l'écran du hub, ou sur sa ligne dans le panneau Agents, pour ouvrir son écran. Ses onglets sont Conversation (la conversation), Terminal (le shell du hub et la reprise de la conversation), Handed out (le travail que cette session a transmis) et What it is told (les instructions que lit cette session).

What it is told est un aperçu en lecture seule. Il montre ce que lit chaque couche, mais rien ne s'y modifie : le lien de la ligne `Edited in one place, with Changes and Undo:` sous son en-tête (`<hub> settings › Roles and instructions`) mène au seul endroit où se modifient les instructions, qui montre d'abord ce qui changerait et l'annule avec Undo.

### Écrire directement à l'agent par défaut : Type to default agent

L'agent par défaut relaie les messages entre les sessions de ce hub et les autres hubs : lui donner du travail directement depuis son écran fonctionne mal. C'est pourquoi le champ de saisie de l'écran de l'agent par défaut est verrouillé au départ, et le travail se confie aux agents des terminaux.

- **Quand il est verrouillé.** À la place du champ de saisie se trouvent la ligne « Typing to the default agent is off — give work through a terminal » et un lien `Terminals`. L'historique de la conversation, les approbations et l'état restent visibles.
- **Le déverrouiller.** Activez l'interrupteur `Type to default agent`, tout à droite de la ligne d'en-tête. Activé, la saisie et `@` fonctionnent comme avant ; désactivé, le champ se verrouille de nouveau.
- **Sur cet appareil seulement.** L'état activé reste sur cet appareil jusqu'à ce que vous le désactiviez. Les autres appareils (téléphone, autre Mac) démarrent verrouillés.
- **Seule votre saisie directe est verrouillée.** Le `hub_send` d'une autre session, les tâches planifiées, les flux, les réponses aux questions et le `Send…` de l'Inbox parviennent à l'agent par défaut même verrouillé. Les sessions des nœuds et les terminaux n'ont pas cet interrupteur et ne sont jamais verrouillés.

### Choisir l'agent par défaut et le relancer

Dans `<hub> settings › Default agent`, choisissez Claude Code, Codex ou Antigravity. Chaque ligne indique s'il a été trouvé sur cette machine (sinon, il est désactivé avec `not found on <machine>`), son état de connexion et ce qui tourne en ce moment (`current`, `running now as <session>`). Seuls les champs de l'agent choisi apparaissent en dessous : pour Claude Code, le modèle et l'effort, working folder, permission mode, launch arguments ; pour Codex, le modèle et l'effort, MCP tool approval ; pour Antigravity, le modèle et hub tools.

Le hub ne lit qu'au démarrage quel agent par défaut activer. Si vous en choisissez un autre, une bande `Applies after restart.` apparaît et le bouton devient `save and restart the hub`. D'ici là, l'agent par défaut actuel continue de travailler. `undo` revient à celui qui est utilisé maintenant. Le hub d'une autre machine se relance sur cette machine.

### Le nom

À l'écran, l'agent par défaut apparaît sous un nom plutôt que sous son id de session. Si vous n'en choisissez pas, c'est le type suivi d'un numéro, comme `claude-1` ou `codex-1` ; le Claude du deuxième hub devient `claude-2`.

- **Le modifier.** Appuyez sur le nom en tête de l'écran de l'agent par défaut : il devient un champ de saisie. Entrée enregistre, Échap annule. Si vous le videz et enregistrez, le nom automatique revient.
- **Noms refusés.** Plus de 64 caractères, un saut de ligne ou un `/`, ou un nom déjà utilisé par un autre agent par défaut de cette machine. Les caractères non latins (comme le coréen) et les espaces sont acceptés.
- **L'appeler.** Le nom sert aussi d'adresse. Dans le champ de saisie de l'écran d'une session, `@claude-1` interroge cet agent par défaut ; l'agent par défaut d'un autre hub s'écrit `<hub>/<nom>`.

### Quand l'agent par défaut n'a pas pu démarrer

Si le programme de l'agent par défaut est absent de la machine ou ne démarre pas, une carte apparaît dans l'Summary. Copiez la commande d'installation avec `copy the install command`, installez-le, puis relancez-le avec `restart`. Pour qu'un autre agent présent sur cette machine devienne l'agent par défaut, allez dans `Default agent`.

### Quand Codex ou Antigravity est l'agent par défaut

Sur un hub dont l'agent par défaut est Codex, les passations, les questions, les nœuds, les tâches planifiées, l'Inbox et HighFive fonctionnent de la même façon. Ce qui n'existe qu'avec Claude : Ask dans Documents, la lecture des pages d'un PDF, l'onglet Terminal de l'écran de l'agent par défaut et la lecture de l'utilisation du compte. Antigravity ne lit les serveurs MCP que dans la configuration propre à `agy` : pour lui donner les outils du hub, ajoutez le serveur quilt à la configuration de `agy`.

## Ajouter et retirer des hubs

Dans `This device › Hubs here`, vous ajoutez (`New hub here`, qui s'ouvre aussi depuis la palette de commandes et une ligne à l'intérieur de la quatrième étape) et retirez des hubs sur cette machine. Ce n'est pas une étape indispensable pour utiliser Quilt, c'est pourquoi elle est en dehors de Setup. Les hubs d'une même machine sont des hubs distincts : leurs réglages, leurs nœuds et leur Inbox sont séparés.

- `remove` : arrête le service et le retire de la liste. Le dossier reste.
- `delete` : supprime aussi le dossier. Les réglages, les règles d’approbation, les sessions, l'Inbox, les appareils associés et l'historique des conversations disparaissent, sans retour possible. L'écran vous conseille d'abord d'exporter les réglages avec `export its settings`.
