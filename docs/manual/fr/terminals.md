---
title: Terminaux
description: "Des terminaux ouverts dans l'app, qui continuent de tourner une fois fermés : icônes et indicateurs d'état, barre de touches du téléphone, et pont de terminal qui rattache au hub l'agent d'un terminal."
---

# Terminaux

**Terminals**, dans la barre d'icônes, ouvre dans la console un terminal sur la machine où tourne le hub. Ce terminal est tenu par un processus gardien (`quilt-term`) qui tourne indépendamment du hub : fermer l'onglet, quitter l'app ou relancer le hub laisse le programme qu'il contient tourner. Quand vous le rouvrez, l'écran de tout ce qui s'est passé entre-temps revient. Le terminal disparaît quand vous redémarrez la machine ou quand vous y mettez fin vous-même. Un agent lancé dans un terminal se rattache au hub comme **pont de terminal** et échange du travail avec les autres sessions.

## Ouvrir un terminal

1. Appuyez sur le `+` du panneau Terminals : le panneau new terminal s'ouvre.
2. Choisissez le **dossier**. Choisissez-le dans l'arborescence de la machine où tourne le hub, ou tapez `~/…` dans la ligne du chemin. Les dossiers récents et les nœuds dossier de cette machine apparaissent en haut comme raccourcis.
3. Dans **what to run**, choisissez ce qu'il faut lancer : Shell, Claude Code, Codex ou Antigravity. Un agent absent de cette machine est désactivé avec `not found on <nom du hub>`. La ligne du dessous permet de modifier les arguments de lancement (par exemple `claude --resume`).
4. Si l'agent (Claude Code ou Codex) a au moins deux comptes, **account** apparaît en dessous. Chaque compte indique l'adresse connectée et son utilisation sur 5 heures et 7 jours ; la dernière ligne est le dossier propre à l'agent (`~/.claude`, `~/.codex`), avec la même connexion qu'en dehors de Quilt. En choisir un change la ligne à lancer en `hubctl account exec <compte> -- claude` : vous voyez d'abord ce qui sera lancé, et rien ne se lance avant d'appuyer sur le bouton. Le dernier compte choisi, ici ou en changeant le compte d'un terminal, est déjà sélectionné. Un compte à connecter ou désactivé est grisé, avec la raison.
5. **Dépôt** contient le nom du dépôt git du dossier, ou celui du dossier ; vous pouvez le modifier. Activez `Afficher dans l'Inbox des autres hubs` si les hubs reliés peuvent voir ce terminal et lui envoyer du travail. Il faut alors un **Sujet**, une ligne qui dit à quoi sert le terminal.
6. Appuyez sur `ouvrir le terminal` : le terminal s'ouvre dans un onglet.

Même lancé avec une ligne de commande, il tourne dans un shell de connexion : le PATH est donc le même que dans votre terminal habituel, et le shell reste quand vous quittez l'agent. `new terminal` dans la palette de commandes (⌘K) ouvre le même panneau, et `new shell in home` ouvre un shell dans le dossier personnel sans rien demander.

Le compte vaut pour l'agent lancé à ce moment-là. Si vous le quittez et retapez seulement `claude` dans ce shell, il démarre sur son propre dossier. Dans un dossier que ce compte n'a pas encore ouvert, Claude Code peut demander dans le terminal si vous lui faites confiance.

![Ouvrir un nouveau terminal : choisissez un dossier de la machine où tourne le hub, puis ce qui doit y tourner (shell, Claude Code, Codex, Antigravity).](/captures/topic-new-checked.webp)

## Il continue de tourner une fois fermé

Fermer un onglet, c'est seulement en détacher l'écran. Le terminal reste dans la liste du panneau Terminals ; appuyez dessus pour vous y rattacher, et l'écran actuel ainsi que la sortie précédente (5 000 lignes par défaut) reviennent. Plusieurs écrans (le Mac et le téléphone) peuvent être rattachés au même terminal, et ce que vous tapez d'un côté s'affiche aussitôt de l'autre.

Il y a deux façons de mettre fin à un terminal. Quand le programme qu'il contient se termine (`exit` dans le shell), il disparaît de lui-même de la liste. Ou bien, appuyez sur `fermer le terminal` dans le panneau Nom et icône qu'ouvre le `…` de sa ligne : Quilt demande une confirmation, puis arrête le programme et ferme le terminal. ⌃⌘W (Ctrl+Shift+W sous Windows et Linux) termine de la même façon le terminal au premier plan. Si un agent s'y trouve, vous pouvez lui faire écrire d'abord une passation, ou choisir `Terminer sans passation`.

## Icônes et indicateurs d'état

C'est là que vous repérez, parmi plusieurs terminaux ouverts, ceux où c'est votre tour. Les onglets et les lignes du panneau montrent la même chose. L'**icône** devant le nom indique ce qui tourne (le symbole de Claude Code, Codex ou Antigravity, sinon une icône de terminal), et l'**indicateur** après le nom indique ce qui s'est passé.

| Indicateur | Nom | Signification |
|---|---|---|
| Anneau qui tourne | working | En train de travailler |
| Point plein | needs you | C'est votre tour. Ce qui travaillait s'est arrêté et vous n'avez pas regardé depuis, ou le pont de ce terminal a des éléments non lus |
| Anneau vide (couleur d'accent) | new output | Une courte sortie ou une sonnerie a eu lieu depuis que vous avez regardé |
| Anneau vide (couleur atténuée) | ended | Le programme s'est terminé normalement |
| Anneau vide (couleur d'erreur) | ended with an error | Terminé avec un code différent de 0. Le code figure dans l'infobulle |

Un onglet en needs you ou new output passe à la couleur d'accent, et revient à la normale quand vous le mettez au premier plan. Ce que vous avez vu est mémorisé séparément pour chaque console.

**Quelle part de la conversation est utilisée.** Pour un terminal où tourne Claude Code · Codex · Antigravity, la part de la conversation déjà utilisée s'affiche devant l'indicateur, en chiffre et en courte barre (onglet, en-tête du panneau). À partir de 80 %, elle passe à la couleur d'avertissement. Sur la ligne du panneau, c'est à la place un petit anneau : l'arc est le remplissage de la conversation, vert sous 60 %, couleur d'avertissement dès 60 % et couleur d'erreur dès 80 %, et les chiffres sont dans son infobulle. La ligne de l'agent par défaut montre sa session, celle d’un nœud sa session la plus remplie, et une ligne sans valeur lue n'a pas d'anneau. L'infobulle dit où et quand la valeur a été lue ; si aucune valeur n'a été lue ou si elle date de plus de 5 minutes, un tiret et la raison s'affichent à la place de 0 %. C'est d'après ce pourcentage que la continuation ci-dessous est proposée.

**Comment s'appelle un terminal.** L'onglet, la ligne du panneau et la ligne au-dessus du terminal montrent le même nom. C'est le sujet s'il y en a un, sinon le nom que vous avez donné, sinon le titre de la fenêtre ou le dossier. Appuyez sur le crayon au-dessus du terminal pour écrire un sujet (`Add topic`). Un agent du terminal peut aussi en écrire un ; `défini par` et le nom de l'agent figurent alors à côté, et dès que vous enregistrez vous-même un sujet, l'agent ne le change plus.

**Changer le nom et l'icône.** Appuyez sur le `…` de la ligne, ou faites un clic droit sur un onglet ou une ligne et choisissez `Nom et icône…` : le panneau **Nom et icône** s'ouvre. Le nom donné ici ne s'affiche pas tant que le terminal a un sujet. Saisissez un nom, choisissez une icône dans la grille ou mettez un seul caractère (un emoji fonctionne aussi) dans Ou saisir, puis appuyez sur `Enregistrer`. C'est utile pour distinguer plusieurs terminaux ouverts dans le même dossier. Si vous videz les deux et enregistrez, la valeur automatique revient. Les modifications sont enregistrées sur le hub et sont identiques sur les autres appareils.

**Changer le dessin des icônes.** Les icônes de la grille sont des fichiers SVG placés dans `console/src/assets/terminal-icons/` du dépôt. Remplacez un fichier par un autre du même nom ou ajoutez-en un nouveau, puis recompilez la console. Trois règles : un fichier SVG, avec `viewBox="0 0 24 24"`, et un nom de fichier de 2 à 32 caractères en lettres minuscules non accentuées, chiffres et traits d'union. Dessiné avec `currentColor`, il prend la couleur du texte qui l'entoure. Cela concerne les personnes qui compilent l'app elles-mêmes ; les autres se contentent de choisir dans Nom et icône.

## L'apparence du terminal

La police, la taille de texte (8 à 32), la marge, le curseur et le thème se choisissent dans `Réglages › Terminal › Apparence du terminal`. L'aperçu du haut est dessiné comme un terminal ouvert et reste visible quand vous faites défiler. Tant que vous pointez un choix, comme une police ou une forme de curseur, l'aperçu le montre d'abord ; une fois choisi, les terminaux ouverts le prennent aussi. Les choix sont gardés sur le hub : le Mac et le téléphone rattachés à ce hub voient la même apparence.

- **Police.** Chaque ligne est un exemple dans cette police ; appuyez sur une ligne pour la choisir. Tapez une partie d'un nom dans `Rechercher une police` pour en trouver une. Dans l'app de bureau, la liste contient les polices installées sur l'ordinateur que vous utilisez. Elle n'affiche que les polices à chasse fixe ; désactivez `chasse fixe seulement` pour voir les autres. `Actualiser` relit les polices après que vous en avez installé une. Dans un navigateur ou sur un téléphone, la liste contient les polices de terminal courantes trouvées sur cet appareil. Quand le navigateur peut lister les polices, `Afficher toutes les polices de cet appareil` lui demande les autres. Une police choisie qui n'est pas sur l'appareil utilisé garde sa ligne, qui le dit, et la police par défaut y est affichée.
- **Taille et marge.** La taille se change avec `−` et `+` ; la marge est Aucune, Normale ou Large. Pour une autre taille sur un seul appareil, choisissez `Taille du texte sur cet appareil` (vide, elle suit celle du hub).
- **Curseur.** La forme est Bloc, Barre ou Soulignement, et le clignotement peut être coupé. Un programme du terminal peut changer le curseur.

### Thèmes

![Apparence du terminal : l’aperçu en haut, puis le mode de choix et les cartes de thèmes.](/captures/guide/terminal-look.webp)

Les thèmes sont des cartes montrant leurs couleurs. Six sont fournis (Quilt, Catppuccin Frappe · Mocha · Latte, TokyoNight, GitHub Light Default). Réglez `Mode de choix` sur `Selon clair ou sombre` pour choisir un thème en clair et un en sombre ; les terminaux suivent alors le jeu de couleurs (`Réglages › Apparence`) et, en Système, l'appareil. `Un seul thème` emploie le même dans les deux cas.

`Rendre le texte pâle plus lisible` dessine les couleurs pâles du thème actuel pour qu'elles ressortent sur le fond. La ligne dit combien de couleurs changent.

### Vos propres thèmes

`Nouveau thème` ouvre un éditeur qui part des couleurs du thème utilisé ; `Copier et modifier` sur une carte fournie ouvre le même éditeur. Changez le nom, les six couleurs du terminal (fond, texte, curseur, texte sous le curseur, sélection, texte sélectionné) et les seize couleurs ANSI, avec un sélecteur ou en `#rrggbb`, et vérifiez-les dans l'aperçu de l'éditeur. Les couleurs difficiles à lire sont signalées, et vous pouvez enregistrer. Les terminaux ouverts ne changent pas avant `Enregistrer et appliquer`, et fermer avec des changements demande confirmation.

La carte d'un thème que vous avez créé porte `Modifier` et un menu `…` (renommer, dupliquer, supprimer). Supprimer ne le retire que de la liste, le fichier reste sur le hub et, s'il est utilisé, on vous dit auquel vous revenez. Si vous avez un texte au format de thème Ghostty, collez-le sous `Coller un thème · le saisir` et appuyez sur `Ajouter le thème`. On y saisit aussi la marge en pixels.

La copie, le collage et les liens sont propres à chaque appareil : la dernière ligne de l'apparence du terminal y mène, et la dernière ligne de la section des liens y ramène.

## Les couleurs de l'application : thème de l'app

Dans `Réglages › Apparence`, sous `Thème de l’app`, choisissez Par défaut, Lin, Vin ou Surbrillance. Il change les couleurs du fond, d'accent et des lignes ; clair et sombre suivent le `Jeu de couleurs` (Système, Clair, Sombre). Le choix est gardé sur cet appareil seulement.

Avec `Accorder les terminaux au thème de l’app`, les terminaux de cet appareil utilisent la paire du thème de l'app (un thème en clair, un en sombre). Le même interrupteur figure dans l'apparence du terminal. Tant qu'il est activé, on ne choisit pas de thème à part ; désactivez-le pour choisir de nouveau. Les thèmes du hub et les autres appareils ne changent pas. Enregistrer un nouveau thème quand il est activé le désactive.

## Changer les raccourcis clavier

`Réglages › Raccourcis clavier` liste les commandes de la console par groupe. Cherchez par nom ou par touche (par exemple `cmd+k`). Les applications du téléphone n'ont pas cette page. Les touches changées sont gardées sur cet appareil seulement, et les info-bulles montrent les nouvelles. `Réglages…` du menu de l'application Mac suit aussi votre touche.

![Raccourcis clavier : chaque commande par groupe, avec l’endroit où elle est écoutée, ses touches et le bouton pour les changer.](/captures/guide/shortcuts.webp)

1. Appuyez sur `Modifier` sur une ligne (`Définir` pour une commande sans touche), puis sur la combinaison ; elle est enregistrée aussitôt. Échap arrête, Retour arrière efface la touche.
2. Pour les commandes sur les numéros d'onglet (1–9) ou les flèches, une combinaison vaut pour toutes.
3. `Annuler` ou `Réinitialiser` rétablit une ligne ; `Tout réinitialiser` (demande une fois) les rétablit toutes.

Un conflit se règle sur place.

- **Une touche d'une autre commande.** Choisissez `Déplacer vers cette commande` ou `Arrêter`. Si les deux sont écoutées à des endroits différents, on vous le signale seulement.
- **Une touche utilisée par les programmes du terminal.** On vous prévient que le shell ou l'agent ne la recevra plus, `Arrêter` étant présélectionné. `Définir quand même` la garde.
- **Une touche que le système prend d'abord**, ou **qu'on presse en tapant**, ne peut pas être définie. Pour la seconde, maintenez Ctrl, Alt ou ⌘.
- **Une touche du menu de l'application Mac** ne se déplace pas.

Le haut de la page compte les touches qui se chevauchent et celles qui masquent des touches du terminal ; `Afficher seulement ceux-ci` n'affiche que ces lignes. Pour envoyer une fois une touche masquée au terminal, donnez une touche à `Envoyer la prochaine touche au terminal`, appuyez-la dans le terminal puis appuyez sur la touche à envoyer. Elle n'a pas de touche au départ.

**Trois touches changées sous Windows et Linux.**

- Dans un terminal, Ctrl+3 à Ctrl+8 vont au programme du terminal. Ctrl+1, 2 et 9, et Ctrl+1 à 9 hors d'un terminal, amènent toujours un onglet au premier plan.
- Une fenêtre de terminal séparée se ferme avec Ctrl+F4.
- Ctrl+Shift+W dans cette fenêtre séparée termine le terminal, comme dans la fenêtre de travail.

## Fichiers à côté d'un terminal

Appuyez sur `Files` au-dessus d'un terminal pour ouvrir son dossier dans un tiroir à côté. Le tiroir a deux onglets, `Files` et `Board`. Dans un volet étroit, `Files` se trouve dans le menu `…`. Le dossier est celui où le terminal a été ouvert, même si le shell s'est déplacé depuis. Files sert à lire : rien ne s'y crée, ne s'y modifie ni ne s'y supprime.

- **Trouver un fichier.** Ouvrez des dossiers dans l'arborescence, ou tapez dans `Chercher un fichier par nom`. Les noms qui commencent par un point s'affichent quand `Fichiers cachés` est activé.
- **Lire un fichier.** Appuyez sur un fichier pour l'ouvrir dans le tiroir : code, Markdown ou image, jusqu'à 2 MB. Le contenu d'un fichier secret, comme `.env` ou une clé, n'est pas affiché.
- **À côté ou en dessous.** Faites un clic droit sur un fichier, ou appuyez sur son `…`, pour `Ouvrir dans le volet à côté`, `Ouvrir dans le volet du dessous` et `Ouvrir dans un onglet`. Vous pouvez aussi faire glisser le fichier vers le bord droit ou inférieur du terminal. Un onglet contient un seul volet de fichier. S'il n'y a pas assez de place à côté, le fichier s'ouvre en dessous, et si un volet devait être trop petit ou que l'onglet en a déjà quatre, il s'ouvre dans un onglet. `Renvoyer au tiroir` remet le fichier dans le tiroir.
- **Mettre le chemin dans le terminal.** Appuyez sur `Insérer dans le terminal` ou faites glisser le fichier sur le terminal. Le chemin arrive dans la ligne de saisie et Entrée n'est pas envoyée. Maintenez ⌘ (Ctrl sous Windows et Linux) et appuyez sur des fichiers pour en choisir plusieurs. `Mettre comme @chemin`, dans le menu du fichier, écrit le chemin précédé d'un `@`.
- **Aller à un nom dans le code.** Maintenez ⌘ (Ctrl sous Windows et Linux) et appuyez sur un nom pour aller là où il est déclaré. Le menu du clic droit contient `Go to Declaration` et `Find Usages` ; sur un téléphone, appuyez longuement sur le nom. La flèche de retour vous ramène à la ligne que vous lisiez. Quilt cherche le nom d'après ses seules lettres : la liste peut donc contenir d'autres éléments du même nom. Les déclarations sont trouvées dans les fichiers Go, TypeScript, JavaScript, Python et shell.

Sur un autre appareil, Files ne s'ouvre que si cet appareil peut ouvrir les terminaux de cette machine (voir plus bas). Le terminal d'un nœud n'a pas Files ici ; ses fichiers sont dans l'onglet Files de l'écran du nœud ([Nœuds](pieces.md)).

## Cliquer sur les chemins et les URL

Les URL et les chemins de fichiers et de dossiers affichés dans le terminal sont soulignés et cliquables. Une URL s'ouvre dans le navigateur ou se copie ; un fichier s'ouvre avec l'app par défaut, s'affiche dans le Finder ou voit son chemin copié ; un dossier s'ouvre dans le Finder ou ouvre un nouveau terminal à cet endroit. Avec ⌘ enfoncé, l'action par défaut s'exécute directement, sans panneau. L'action par défaut se choisit dans `Réglages › Terminal › Liens du terminal`. Un fichier exécutable n'est jamais ouvert, quel que soit votre choix : il est seulement affiché dans le Finder.

![Un terminal gardé par le hub. Cliquer sur un chemin de la sortie ouvre le dossier, ouvre un nouveau terminal à cet endroit ou copie le chemin.](/captures/terminal-link-folder.webp)

**Insérer un fichier sous forme de chemin (app de bureau).** Faites glisser un fichier du Finder dans le terminal, ou collez un fichier copié avec Cmd+V : son chemin est saisi. Si le presse-papiers ne contient qu'une image, comme une capture d'écran, elle est enregistrée en PNG et son chemin est saisi. C'est utile pour montrer un écran à un agent. Si vous le déposez dans le terminal d'une autre machine, le fichier est envoyé vers cette machine et le chemin reçu est saisi ([Envoyer des fichiers](files.md)).

**Copier.** Sur Mac, Cmd+C copie le texte sélectionné ; sous Linux · Windows, c'est Ctrl+Shift+C. Ctrl+C appartient toujours au terminal. Le menu du clic droit contient Copy, Copy as shown, Paste, Select All et Clear. Ce qu'un programme du terminal copie de lui-même (OSC 52, par exemple le texte sélectionné à la souris dans l'écran de Claude Code, ou tmux · vim au-delà de ssh) arrive aussi dans le presse-papiers si c'est le terminal où vous venez de cliquer ou de taper. La copie dès la sélection s'active dans `Réglages › Terminal › Copier et coller` (désactivée au départ).

## Lignes enregistrées

Les lignes que vous tapez souvent peuvent être enregistrées sur le hub, et servent alors sur tous les écrans rattachés à ce hub. Dans le panneau de nouveau terminal, choisissez-en une comme ce qu'il faut lancer ; dans un terminal ouvert, insérez-la depuis commands. Pour chaque ligne, vous décidez si Entrée est aussi envoyée, et vous les modifiez dans edit saved lines…. Jusqu'à 50 lignes.

## Sur le téléphone

À la largeur d'un téléphone, une **barre de touches** apparaît sous le terminal. Elle contient le crayon (champ de saisie), le trombone (joindre un fichier), Esc, Tab, ⇧Tab, Ctrl et les flèches ; en la faisant glisser sur le côté, `/ - | ~` apparaissent. Le bouton à l'extrémité droite déplie les lignes enregistrées, l'agent (liste des commandes slash), le shell, vim et les touches F.

- Le **crayon** ouvre un champ de saisie ordinaire au-dessus de la barre. Écrivez-y le texte qui demande une composition, comme le coréen, ou un texte long, puis appuyez sur `insert` (insérer seulement) ou `send ↵` (insérer puis Entrée).
- Le **trombone** téléverse une photo ou un fichier sur la machine du hub et insère son chemin dans la ligne de saisie. Jusqu'à 25 Mo par fichier, supprimé au bout d'un jour.
- Appuyez longuement pour sélectionner du texte, puis appuyez sur Copy. Copy recolle les lignes coupées par la largeur de l'écran ; si vous voulez le texte exactement tel qu'il s'affiche, utilisez Copy as shown.

![Écrire dans un terminal sur le téléphone. Les touches absentes du clavier du téléphone sont dans la barre de touches en bas.](/captures/android-phone-terminal-write-412.webp)

Les autres appareils (téléphone, console d'un autre PC) doivent recevoir une autorisation pour utiliser les terminaux de cette machine. Sur la machine du hub, activez machine terminals pour cet appareil dans `Réglages › Appareils et autres hubs › Mes appareils`. Ces terminaux sont des shells hors de tout nœud, c'est-à-dire la machine elle-même : ne les accordez qu'aux appareils de confiance. Pour les détails, voyez [Téléphone et appareils](phone.md).

## Rattacher au hub l'agent d'un terminal

Les Claude Code, Codex et Antigravity (`agy`) que vous lancez comme d'habitude dans un terminal peuvent être rattachés au hub. Il suffit de le configurer une fois, avec l'assistant `Connecter des agents` ([Premiers pas](getting-started.md)) ou avec une commande dans le terminal.

```bash
hubctl mcp install          # tous les agents que Quilt connaît sur cette machine, dont Claude Code, Codex et Antigravity (ajoutez claude, codex ou antigravity pour un seul)
hubctl mcp remove           # annuler
```

Ensuite, quand vous lancez un agent dans un terminal, ce terminal se rattache au hub comme session `term.<nom du dossier>`. C'est ce qu'on appelle un **pont de terminal**. Ce qui est envoyé au pont attend dans la boîte aux lettres de cette session que l'agent du terminal vienne le lire. Si l'agent est au repos sans regarder son courrier, le hub tape une ligne dans le terminal pour le prévenir (voir le rappel de courrier plus bas).

- **Recevoir.** Ce que vous envoyez depuis l'app, les questions et les tâches des autres sessions attendent sur le pont. L'agent les lit avec `hub_inbox` et répond avec `hub_reply`.
- **Demander.** Quand l'agent appelle `hub_send` avec ask et wait, la réponse revient dans le même appel.
- **Noms approximatifs.** Vous pouvez dire par exemple « trouve hello.txt dans le nœud dev de l'app Quilt ». Le hub indique à l'agent les nœuds, les collections de documents et les hubs reliés, et si un nom ne correspond qu'à un seul, il est accepté.
- **Réveil immédiat (Claude Code seulement).** Lancé avec `claude --dangerously-load-development-channels server:quilt`, un tour commence dès qu'un envoi arrive. Sinon, l'envoi attend que l'agent regarde sa boîte aux lettres, ou que le rappel de courrier du hub tape sa ligne.

### L'écran Terminal bridges

L'écran du hub a un onglet **Terminal bridges** (la palette de commandes l'ouvre aussi) ; il montre les ponts du hub que vous regardez. Sur un téléphone, il reste sous `Terminals › Bridges`. À gauche, un tableau avec une ligne par pont (dossier, agent, terminal concerné, état here · away · left, nombre de non-lus) ; à droite, l'historique de ce qui est passé par le pont choisi. Les lignes entrantes de l'historique indiquent leur état avec `waiting · not read`, `read 14:02` ou `answered`.

- **Send a message** envoie un message à ce pont.
- **Go to terminal** vous amène au terminal, si c'est Quilt qui l'a ouvert.
- **Forget** retire du hub un pont qui est parti. Un pont parti sans rien de non lu disparaît de lui-même au bout de 7 jours.

![L'écran Terminal bridges : une ligne par agent lancé dans un terminal (état et nombre de non-lus), et l'historique de ce qui est passé par le pont choisi. Les chemins de dossier sont masqués.](/captures/guide/terminals.webp)

Un terminal rattaché suit les mêmes règles que les autres sessions du hub. Une commande qui n'est pas de la lecture (`hub_exec`) passe par les règles d’approbation et le consentement d'une personne.

## Continuation : Terminal continuity

Les Claude Code · Codex · Antigravity que vous avez lancés dans un terminal peuvent eux aussi passer dans une nouvelle conversation quand la leur est pleine. Le hub propose, et une personne (ou HighFive) choisit. Le renouvellement des sessions que lance le hub (70 %) est une chose distincte ([HighFive et Jobs](highfive.md)).

1. **Proposition.** Quand la conversation atteint 65 % ou plus et que le terminal est au repos (ni sortie ni frappe pendant 20 secondes), une ligne « <nom> is at N% and idle » (pastille `handoff`) apparaît dans Needs you de l'Inbox, et une notification part. Elle n'apparaît qu'une fois par conversation ; si le pourcentage monte, seul le chiffre change.
2. **Décider.** `Passer le relais maintenant` procède. Après `Pas maintenant`, le hub ne redemande pas avant que cette conversation atteigne 90 %. `Later` ne fait que mettre la ligne de côté. Si HighFive est activé pour ce terminal, il décide aussitôt, ou après le délai avec lequel vous l'avez activé (par exemple `hubctl highfive on --wait 5m`). Sinon, la proposition vous attend.
3. **Le passage.** Le hub avance d'un pas chaque fois que le terminal est au repos : il demande d'écrire un fichier de passation ; une fois le fichier créé, il tape la commande de nouvelle conversation (`/clear` pour Claude Code · Antigravity, `/new` pour Codex), puis demande de lire ce fichier et de continuer. Une bande sous l'en-tête du panneau montre les trois pas et `Arrêter`.
4. **Quand il s'arrête.** Si vous tapez entre-temps, il s'arrête (`Reprendre`, `Annuler le relais`) ; si le fichier n'apparaît pas dans les 3 minutes, il s'arrête sans changer de conversation. Il ne traite qu'un terminal à la fois, et ne fait rien pendant que les tours automatiques sont suspendus par la limite d'utilisation.

**Réglages.** `Réglages › Longues conversations › Continuité du terminal` contient ceux-ci. `Proposer à` vaut 65 % par défaut et peut être désactivé. `Attendre une réponse` vaut 10 minutes par défaut. Il ne s'applique pas quand HighFive est activé pour le terminal : HighFive utilise alors le délai avec lequel vous l'avez activé. `Pendant que vous écrivez` arrête le passage quand quelqu'un tape et ne peut pas être désactivé. `Nouveau courrier du hub` est le rappel de courrier, ci-dessous. **Signaux** indique où le pourcentage est lu : chaque agent d'un terminal dit à Quilt à quel point sa conversation est remplie, et c'est ce chiffre qui déclenche la proposition ci-dessus. Regardez ici quand un terminal plein ne reçoit jamais de proposition. Claude Code et Antigravity le signalent par leur ligne d'état : il faut donc appuyer sur `Installer` ici pour la ligne d'état. Avant le changement, l'avant et l'après du statusLine du fichier de réglages s'affichent ; la sortie de la ligne d'état d'origine reste visible, et `Retirer` rétablit la commande d'origine telle quelle. Pour Codex, il n'y a rien à installer : le hub lit l'historique de ce terminal.

### Autorisations et questions

Quand Claude Code dans un terminal demande une autorisation ou vous pose une question, et que vous êtes devant une console (utilisée dans les 5 dernières minutes) ou venez de taper dans ce terminal (dans les 2 minutes), il demande dans le terminal comme avant. Si HighFive est activé pour ce terminal, être devant une console ne compte pas : la demande arrive dans l’Inbox et HighFive répond aussitôt (`hubctl highfive on --wait 5m` vous laisse d’abord ce délai), sauf pendant que vous y tapez : la demande attend alors la fin de la saisie, et une touche pressée pendant qu’une question attend l’amène aussitôt dans le terminal. Quand personne n’est là, la demande attend dans l’Inbox, et votre réponse depuis une console ou un téléphone revient à l’agent. Une autorisation a `Allow` et `Deny` ; une question a ses choix et une case pour vos propres mots, et plusieurs questions se répondent dans un seul élément. Quand HighFive est désactivé, la demande attend jusqu’à 10 minutes et le terminal redemande. Codex ne transmet que les autorisations ; Antigravity ne transmet rien. Pour installer le hook, appuyez sur `Installer` pour chaque agent dans `Réglages › Longues conversations › Continuité du terminal › Permissions et questions`. Les hooks du fichier de réglages sont d’abord montrés avant et après, vos propres hooks restent, et `Retirer` ne retire que ce que Quilt a mis. Hub arrêté, le hook ne fait rien et le terminal demande.

### Rappel de courrier

Quand la boîte aux lettres du pont contient du courrier non lu et que le terminal est au repos (ni sortie ni frappe pendant 20 secondes), le hub tape une ligne dans ce terminal et appuie sur Entrée : `[Quilt] New mail waits in your hub mailbox. Read it with hub_inbox and handle it (answer each with hub_reply).` Le courrier n’est considéré comme traité que lorsque l’agent le lit avec `hub_inbox`. S’il n’est toujours pas lu, le hub le signale à nouveau 5 minutes plus tard, puis encore 20 minutes après. Il signale le même courrier trois fois au maximum. Tant qu’un courrier déjà signalé dans un terminal n’est pas lu, le nouveau courrier est signalé avec lui, au plus tôt 5 minutes après le dernier rappel. Pour un agent qui ouvre lui-même un tour à l’arrivée du courrier, comme un Claude Code lancé avec le réveil immédiat, il ne tape d’abord rien, puis tape la même ligne si le courrier n’est toujours pas lu au bout de 2 minutes. Tant que vous tapez dans ce terminal, il repousse le rappel, et le fait quand vous n’avez rien tapé depuis 1 minute et que le terminal est au repos.

Tant que le terminal attend votre réponse à une autorisation ou à une question, il ne tape rien : une ligne au-dessus du terminal dit que le courrier n’a pas été signalé, et le hub le signale une fois que vous avez répondu et que le terminal est au repos. Il ne tape rien non plus si l’écran ne peut pas être lu ou ne montre pas de ligne de saisie au repos. Pour l’instant, il ne reconnaît que celles de Claude Code, Codex et Antigravity : les autres agents ne reçoivent pas cette ligne. Il ne tape rien non plus s’il ne peut pas confirmer qu’un agent est au premier plan dans le terminal : quand vous utilisez l’agent dans tmux, quand un autre programme est au premier plan, ou sous Windows. Il peut aussi ne pas reconnaître un agent lancé avec `npx` ou par votre propre script shell. Dans un tel terminal, la ligne n’est pas tapée, et l’Inbox vous signale le courrier toujours non lu au bout de 20 minutes.

Si l’agent a quitté le terminal et n’est pas revenu au bout de 3 minutes, l’Inbox vous indique le nom du terminal et qui a envoyé le courrier. Le courrier arrivé depuis plus d’un jour n’y figure pas. L’Inbox vous signale aussi le courrier toujours non lu 20 minutes après le troisième rappel, et le courrier que le hub n’a pas pu signaler pendant 20 minutes, par exemple parce qu’une demande d’autorisation reste ouverte. Si c’est parce que l’agent travaillait, la notification le dit, et le hub signale le courrier dans le terminal à la fin du tour. Cette notification se ferme quand l’agent lit le courrier ou quand la session est supprimée. Si vous désactivez `Nouveau courrier du hub` dans `Réglages › Longues conversations › Continuité du terminal`, rien n’est tapé dans le terminal. Même alors, l’Inbox vous signale le courrier d’un terminal que son agent a quitté.

## Changer de compte

Quand l'agent d'un terminal (Claude Code ou Codex) a un groupe de comptes avec deux comptes ou plus, une étiquette de compte apparaît dans l'en-tête du terminal. Appuyez dessus pour voir les comptes du groupe avec leur usage sur 5 heures et sur 7 jours ; le compte actuel et un compte arrivé à sa limite ne peuvent pas être choisis. Choisissez-en un : il montre d'abord ce qui va changer (le terminal, le compte d'après, la conversation), et ne change que si vous appuyez sur `Switch`. `Cancel` ne change rien.

- Si l'agent tournait dans un shell, Quilt tape `/exit`, relance l'agent avec ce compte dans le même terminal et, une fois l'invite revenue, tape une phrase pour qu'il continue. Un terminal qui a ouvert l'agent directement, sans shell, continue dans un nouveau terminal dans le même dossier.
- Si vous tapez pendant le changement, il s'arrête là.
- Seul un terminal où Claude Code ou Codex tourne au premier plan et qui est relié au hub peut changer de compte. Un terminal avec seulement un shell, ou un autre programme, dit pourquoi en une ligne.
- À une limite, Quilt ne passe pas tout seul à un autre compte du même agent. L'Inbox vous prévient et propose d'attendre ou de confier le travail à un autre agent (voir la section sur plusieurs comptes dans [Nœuds](pieces.md)). Les changements sont inscrits dans `Réglages › Agents et modèles › Changements de compte`.

## Ce qui ne fonctionne pas

- Si la machine redémarre, les terminaux et les programmes qu'ils contiennent disparaissent.
- Sur un Mac, des terminaux peuvent rester d'une session de connexion terminée, par exemple après une déconnexion forcée. Ils continuent de tourner et vous pouvez toujours les ouvrir et les fermer, mais ce qui y tourne n'atteint plus les services d'une session macOS. Une ligne au-dessus d'un tel terminal dit `Left from an ended login · open a new terminal`, et une notification dit la même chose. Ouvrez un nouveau terminal et continuez là : les nouveaux terminaux s'ouvrent dans la session où vous êtes maintenant.
- Les terminaux des nœuds (serveurs distants, conteneurs) ne sont pas conservés.
- Un hub Windows n'a pas cette fonction. Sous Linux, elle est incluse dans la version, mais aucun essai n'a été enregistré.
- La ligne entière est visible dans le `ps` de la machine : n'y mettez pas de secrets.


## HUD intégré : Built-in HUD

`hub-mcp --statusline` embarque un moteur de rendu Go sans dépendance externe. Les barres d'état de Claude Code et Antigravity restent synchronisées avec `TerminalHead` dans la console. Un seul aller-retour `terminal_context` transporte le modèle, le remplissage du contexte, le compte actif, le quota sur 5 heures et 7 jours, le courrier non lu, les approbations en attente, HighFive et l'état de la passation.

- **Trois modes**. `Intégrée` est le mode par défaut : le rendu se fait directement en Go et la commande existante est conservée, de sorte que `Retirer` la rétablit à l'octet près. `La vôtre d'abord` exécute votre commande avec un délai de 1.5s, et utilise `Intégrée` si la commande échoue ou n'imprime rien. `Envelopper l'existante` laisse passer la sortie standard de votre commande.
- **Disposition et options** : Configurez `Deux lignes`, `Une ligne` ou `Auto` (<96 colonnes sur une ligne) ainsi que chaque segment (coût et lignes modifiées désactivés par défaut) dans `Réglages › Terminal › Ligne d'état` ou via `hubctl hud status|preview|set`. La ligne d'état ne bloque pas : elle donne 200ms au hub et 80ms à Git. Avec ces limites et `~/.quilt/hud-cache.json`, la TUI ne se fige jamais hors ligne.
- **Outil MCP (`hub_hud_status`)** : Codex et les autres clients MCP peuvent interroger à la demande le même HUD intégré.
