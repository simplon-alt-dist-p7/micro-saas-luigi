# Charte graphique — Cockpit

| Information | Valeur |
| --- | --- |
| Version | 0.11 |
| Date | 31 décembre 2026 |
| Direction | Socle neutre, thème par organisation (marque blanche) et relief modéré (soft UI) |
| Périmètre | Interface interne et portail client de la V1 |

## 1. Intention

Cockpit est utilisé par des ESN qui présentent le portail à leurs propres clients. Le client doit reconnaître son prestataire, pas l’outil. L’interface repose donc sur un **socle neutre**, sans identité forte, sur lequel chaque organisation applique **son logo et ses couleurs**.

Trois principes orientent les interfaces :

- rendre immédiatement visibles l’état d’une mission et les actions attendues ;
- distinguer clairement l’espace de travail interne du portail client ;
- garantir l’accessibilité quelle que soit la charte de l’organisation : aucune personnalisation ne peut dégrader un contraste ni le sens d’un statut.

Le socle reçoit un **relief modéré** (soft UI) : les panneaux se détachent du fond par des ombres doubles plutôt que par des bordures, et les zones de dépôt apparaissent en creux. Ce relief organise les plans de lecture sans ajouter de couleur, ce qui le rend compatible avec n’importe quelle charte d’organisation. Il ne porte jamais seul une information ni la reconnaissance d’un élément interactif (voir la section 9).

Les versions précédentes de cette charte (« Signal » en v0.1, « Instrument » en v0.2) imposaient une identité propre à Cockpit. Elles ont été abandonnées : leur palette et leurs polices évoquaient des interfaces génériques et elles entraient en concurrence avec la marque de l’ESN. La v0.3 a posé le socle neutre et le thème d’organisation ; la v0.4 y ajoute le relief et met à jour les couleurs du socle en conséquence ; la v0.5 prépare la coquille multi-modules (accueil transverse, menu « Plus », paramètres des modules) sans modifier les couleurs ; la v0.6 fixe les indices qui rendent un élément cliquable reconnaissable et pose le portail client sur le fond général.

## 2. Nom et expression de marque

Le produit s’appelle **Cockpit**. Il n’apparaît dans le portail client que sous la forme d’une mention discrète en pied de page : « Propulsé par Cockpit ».

Le ton éditorial est direct, rassurant et professionnel. Les libellés utilisent des verbes précis, par exemple `Soumettre à validation`, `Valider le livrable` et `Demander une révision`. Le vocabulaire technique et les formulations promotionnelles sont évités dans l’interface.

## 3. Socle neutre

| Token | Couleur | Usage |
| --- | --- | --- |
| `color-bg` | `#DFE2E7` | fond général, visible autour des panneaux |
| `color-surface` | `#E9EBEE` | panneaux, barre latérale, volet, colonnes du Kanban, champs, boutons secondaires |
| `color-raised` | `#EEF0F3` | cartes posées sur une surface (cartes de tâche) |
| `color-chip` | `#DDE0E5` | puces, codes de livrables, avatars neutres, fond du badge neutre |
| `color-track` | `#D3D7DD` | piste des barres d’avancement, fil de l’historique |
| `color-text-strong` | `#18181B` | titres, focus |
| `color-text` | `#27272A` | texte courant |
| `color-text-secondary` | `#3F3F46` | texte sur puce, descriptions de dialogue |
| `color-text-muted` | `#52525B` | texte secondaire et métadonnées |
| `color-line` | `#DCDFE4` | séparateurs décoratifs |
| `color-line-strong` | `#73737C` | bordures des champs et des boutons secondaires |

Les fonds utilisent des gris froids très peu saturés, nécessaires au rendu des ombres claires du relief ; les textes restent des gris purs. Les deux s’accordent avec n’importe quelle couleur d’organisation.

## 4. Thème d’organisation

L’administrateur de l’organisation règle quatre éléments, stockés dans la table `organizations` (voir [DATA_MODEL.md](DATA_MODEL.md)) :

| Réglage | Champ | Règle |
| --- | --- | --- |
| Logo | `logo_type`, `logo_data` | PNG ou WebP, 256 Kio au maximum, format carré conseillé ; affiché sans déformation dans l’en-tête du portail (`40 px`) et en haut de la barre latérale (`48 px`). |
| Couleur principale | `brand_color` | Boutons principaux, avancement, élément de navigation actif, avatars, fonds teintés. |
| Couleur d’accent | `accent_color` | Usage décoratif uniquement ; ne porte jamais de texte ni d’information. |
| Style de navigation | `nav_style` | `light` : en-tête et barre latérale à la couleur de surface. `brand` : en-tête et barre latérale à la couleur principale. |

Sans réglage, l’interface utilise le socle neutre avec `#18181B` comme couleur principale.

Le nom de l’organisation est écrit à côté du logo dès que la place le permet (portail, connexion) : le logo est alors décoratif (`alt=""`). Dans la barre latérale, où il est seul, son alternative est le nom de l’organisation. Le logo est une image : il ne change pas avec les couleurs du thème. Les maquettes utilisent un emblème fictif, celui de Studio Lumen.

### Tokens dérivés

Les couleurs saisies ne sont jamais utilisées telles quelles pour du texte ou un fond portant du texte. L’interface calcule à l’affichage trois tokens, non stockés :

| Token dérivé | Calcul | Usage |
| --- | --- | --- |
| `brand-ink` | La couleur principale est assombrie par paliers de 8 % jusqu’à atteindre un contraste de 4,5:1 avec le blanc. | Fond des boutons principaux (texte blanc), liens de marque, barres d’avancement, texte sur `brand-soft`. |
| `brand-soft` | Mélange de 10 % de la couleur principale et de 90 % de blanc. | Fonds teintés : encart d’action, élément actif, avatars. |
| `brand-on` | Blanc ou `#18181B`, selon le meilleur contraste avec le fond de navigation. | Texte de l’en-tête et de la barre latérale en style `brand`. |

Exemple : la couleur `#004069` atteint déjà 10,84:1 avec le blanc et reste inchangée. Une couleur claire comme `#FFE066` est assombrie automatiquement pour les boutons.

`brand-soft` est presque aussi clair que la surface (`#E6ECF0` contre `#E9EBEE` pour `#004069`, soit un rapport de 1,00:1). Un fond teinté ne suffit donc jamais à signaler un état : voir la section 9.

## 5. Couleurs des statuts

Les couleurs des statuts sont fixes et ne dépendent pas du thème, pour que leur sens reste le même d’une organisation à l’autre.

| État | Texte et icône | Fond | Libellés |
| --- | --- | --- | --- |
| En attente de décision | `#8A4B00` | `#FFF0D9` | À valider |
| Succès | `#09663A` | `#E2F2E9` | Validé, Terminée |
| Révision | `#B5360B` | `#FDE5DC` | À réviser |
| Neutre | `#52525B` | `#DDE0E5` | Brouillon, En préparation, En cours |

Chaque badge associe une couleur, une icône et un libellé. Un changement d’état reste compréhensible en niveaux de gris ou sans perception des couleurs. Les badges restent plats : ils ne reçoivent ni ombre ni creux.

### Libellés

Un statut porte le même libellé sur tous les écrans, celui de [SPECS.md](SPECS.md) (section 3) :

- **Livrable** : `Brouillon`, `En préparation`, `À valider`, `À réviser`, `Validé`. La date peut compléter le statut (« Validé le 15/12/2026 »).
- **Portail client** : un livrable `Brouillon` s’affiche `En préparation`, car la distinction n’intéresse que l’équipe.
- **Mission** : `En cours` (`active`) et `Terminée` (`completed`). Quand un livrable attend une action, le badge le nomme : « LIV-03 · À réviser ».
- **Tâche** : « Retour client » n’est pas un statut, mais un repère posé sur une tâche issue d’une demande de révision ; son livrable est `À réviser`.

« Révision demandée » et « Soumis » décrivent un événement daté (historique, date, message de confirmation), jamais un statut.

Les échéances précisent leur objet : l’accueil 00b liste les tâches des 7 prochains jours, le tableau de bord 01 compte les livrables dus sous 7 jours.

## 6. Contrastes vérifiés

Rapports calculés selon la méthode WCAG utilisée par le RGAA 4.1.2, sur les couleurs du socle (inchangées depuis la v0.4) :

| Combinaison | Rapport |
| --- | ---: |
| titres sur fond général | `13,64:1` |
| titres sur surface | `14,83:1` |
| titres sur carte | `15,52:1` |
| texte courant sur fond général | `11,47:1` |
| texte courant sur surface | `12,47:1` |
| texte courant sur carte | `13,05:1` |
| texte courant sur puce | `11,25:1` |
| texte secondaire (`#3F3F46`) sur puce | `7,89:1` |
| texte atténué sur fond général | `5,95:1` |
| texte atténué sur surface | `6,47:1` |
| texte atténué sur carte | `6,77:1` |
| texte atténué sur puce (badge neutre) | `5,84:1` |
| bordure forte sur fond général | `3,62:1` |
| bordure forte sur surface | `3,93:1` |
| bordure forte sur carte | `4,11:1` |
| statut en attente sur son fond | `6,06:1` |
| statut succès sur son fond | `6,09:1` |
| statut révision sur son fond | `4,98:1` |
| blanc sur `brand-ink` | `4,5:1` au minimum, par construction |
| `brand-ink` sur `brand-soft` (exemple `#004069`) | `9,10:1` |
| contour de focus sur fond général | `13,64:1` |

Le texte atteint au minimum `4,5:1`. Les bordures porteuses d’information et l’indicateur de focus atteignent au minimum `3:1` avec les couleurs adjacentes. L’ancienne bordure forte (`#8E8E96`) ne donnerait que `2,72:1` sur la surface soft UI : c’est la raison de son remplacement par `#73737C`.

### Contraste entre les plans

| Plans adjacents | Rapport |
| --- | ---: |
| surface sur fond général | `1,09:1` |
| carte sur surface | `1,05:1` |
| carte sur fond général | `1,14:1` |

**Décision (24 décembre 2026) : les trois gris sont conservés.** Un fond plus sombre et des surfaces plus claires ont été évalués (`#D8DCE2`, `#EEF0F3`, `#F7F8FA`) : le rapport ne dépasse pas `1,30:1`, très loin des `3:1` qui feraient du plan un repère fiable, et le relief perd sa douceur. L’interface ne compte donc jamais sur la différence entre deux plans pour signaler une action ou une information : ce rôle revient aux règles de la section 9 (« Reconnaître un élément cliquable ») et, sur demande, au mode de contraste renforcé.

Une correction accompagne cette décision : le portail client repose désormais sur le fond général `#DFE2E7`. Il utilisait la couleur de surface, si bien que ses panneaux avaient exactement la couleur de la page (`1,00:1`).

## 7. Typographie

L’interface utilise la **pile de polices système** : `-apple-system`, `BlinkMacSystemFont`, `Segoe UI`, `Roboto`, `Helvetica Neue`, `Arial`, `sans-serif`. Aucun fichier de police n’est téléchargé, ce qui allège les pages, supprime toute dépendance à un CDN et laisse la police d’entreprise de l’ESN hors du périmètre de licence de Cockpit.

| Token | Taille / interligne | Graisse | Usage |
| --- | --- | --- | --- |
| `text-display` | `44 / 52 px` | 700 | titre d’une mission ou d’un livrable dans le portail |
| `text-heading-1` | `30–32 / 38–40 px` | 700 | titre de page interne |
| `text-heading-2` | `18–22 / 28 px` | 700 | titre de section |
| `text-heading-3` | `14–16 / 20–24 px` | 600 | titre de carte ou de colonne |
| `text-body` | `15–16 / 22–24 px` | 400 | contenu courant |
| `text-body-small` | `14 / 20 px` | 400 | métadonnées |
| `text-label` | `14–15 / 20 px` | 600 | boutons et champs |

Les codes, dates et pourcentages utilisent des chiffres à chasse fixe (`font-variant-numeric: tabular-nums`) pour rester alignés, sans police à chasse fixe.

Le texte courant ne descend pas sous 14 pixels. Exceptions : les mentions d’aide, les codes de livrables et les libellés de la barre latérale (12 à 13 px), toujours associés à une icône ou à un libellé principal.

## 8. Grille, espaces et formes

L’espacement repose sur une unité de 4 pixels (`4`, `8`, `12`, `16`, `24`, `32`, `48` px). Les panneaux principaux sont détachés du bord de la fenêtre et entre eux par une marge de `16 px`, qui laisse apparaître le fond et rend le relief lisible.

Les rayons sont plus grands que sur une interface plate, car le relief s’appuie sur des formes douces :

| Élément | Rayon |
| --- | --- |
| barre latérale, zone de contenu principale | `28 px` |
| volet contextuel | `24 px` |
| panneau secondaire (livrables, décision) | `22 px` |
| colonne du Kanban | `18 px` |
| carte de tâche, encart de confirmation | `14 px` |
| champ, bouton, citation en creux | `12 px` |
| bouton d’icône, élément de liste du volet | `6 px` |
| code de livrable | `4 px` |
| badge, avatar | complet |

Les surfaces se distinguent par le relief (section 9), pas par des bordures. Les bordures sont réservées aux éléments interactifs, aux séparateurs de listes et au mode de contraste renforcé.

La largeur de lecture du portail client est limitée à `1200 px`. L’espace interne occupe toute la largeur disponible afin de préserver la visibilité des colonnes du Kanban.

## 9. Relief (soft UI)

### Principe

La lumière vient du coin supérieur gauche. Un élément en relief porte une ombre claire en haut à gauche et une ombre sombre en bas à droite ; un élément en creux porte les mêmes ombres à l’intérieur. Le relief est **modéré** : il hiérarchise trois plans au plus et reste lisible sans lui.

### Plans

| Plan | Couleur | Traitement | Éléments |
| --- | --- | --- | --- |
| Fond | `color-bg` `#DFE2E7` | aucun | arrière-plan de la fenêtre, page du portail client et des écrans mobiles |
| Surface en relief | `color-surface` `#E9EBEE` | `shadow-raised-lg` | barre latérale, zone de contenu, volet, panneau des livrables et de décision |
| Creux | `color-surface` `#E9EBEE` | `shadow-inset` | colonnes du Kanban, champs, citations, encart de confirmation |
| Carte | `color-raised` `#EEF0F3` | `shadow-raised` | cartes de tâche posées dans une colonne, pièces jointes, missions et livrables sur mobile |

Les colonnes du Kanban sont en creux : elles se lisent comme des zones de dépôt dans lesquelles les cartes, en relief, sont posées.

### Styles d’ombre

| Token | Valeur CSS | Usage |
| --- | --- | --- |
| `shadow-raised-lg` | `-6px -6px 14px rgba(255,255,255,0.80), 8px 8px 20px rgba(110,118,132,0.30)` | grandes surfaces en relief |
| `shadow-raised` | `-3px -3px 8px rgba(255,255,255,0.85), 4px 4px 10px rgba(110,118,132,0.26)` | cartes, boutons secondaires |
| `shadow-inset` | `inset 3px 3px 8px rgba(110,118,132,0.28), inset -3px -3px 8px rgba(255,255,255,0.85)` | creux, survol et appui d’un bouton secondaire |
| `shadow-primary` | `4px 4px 10px rgba(110,118,132,0.35)` | bouton principal (ombre portée simple, sans reflet clair) |

### Reconnaître un élément cliquable

Le relief regroupe, il n’invite jamais à cliquer. Un élément cliquable se reconnaît **sans survol**, à l’un de ces indices :

| Élément | Indice visible en permanence |
| --- | --- |
| Commande | bouton plein (principal) ou bordé (secondaire) |
| Ligne ou carte qui ouvre un écran | chevron `›` en `brand-ink`, à droite ; toute la ligne est cliquable |
| Lien d’action qui ouvre un écran | texte `brand-ink`, graisse `600`, suivi d’un chevron (« Consulter › », « Ouvrir › ») |
| Autre lien ou action en texte | texte souligné (« Écrire à Antoine », « Télécharger », « Afficher 7 tâches de plus », pied de page) |
| Navigation | position constante, icône et libellé, élément actif signalé (barre latérale, onglets, fil d’Ariane) |

À l’inverse :

- une **information n’a pas sa propre tuile** : les chiffres et repères sont réunis dans une seule surface, en colonnes (ou en lignes sur mobile) séparées par un filet, sans ombre ;
- une ligne ou une carte qui n’ouvre rien n’a **pas de chevron** ; dans une liste de cartes ouvrables, elle est aussi à plat, avec un filet (livrable `En préparation` sur mobile) ;
- une ligne ne contient qu’**un seul lien**, porté par son titre et étendu à toute la ligne ; le chevron est décoratif (`aria-hidden`). Au survol, la ligne s’éclaircit et son titre est souligné.

### Bordures obligatoires sur les éléments interactifs

Une ombre claire sur un fond gris clair n’atteint pas `3:1` : le relief ne permet pas, à lui seul, de repérer un champ ou un bouton (RGAA, critère 3.3 ; WCAG 1.4.11). D’où les règles suivantes :

- les **champs** et les **boutons secondaires** ont une bordure `1 px` `color-line-strong` (`#73737C`), en plus de leur relief ou de leur creux ;
- le **bouton principal** est plein, en `brand-ink`, avec un texte blanc ;
- les boutons d’icône sans bordure (épingler, fermer) ont une cible de `44 px` et un intitulé accessible, et changent de fond au survol et au focus ;
- les cartes et colonnes, qui ne sont pas des commandes, n’ont pas de bordure, sauf le filet décoratif des cartes en lecture seule ou non ouvrables ; leurs commandes internes (menu « Changer de statut », lien) portent leurs propres indicateurs.

En mode de couleurs forcées (`forced-colors: active`), les navigateurs suppriment les ombres : les bordures garantissent alors que les champs et boutons restent identifiables.

### Contraste renforcé

Lorsque l’utilisateur demande un contraste renforcé (`prefers-contrast: more`), l’interface délimite aussi les plans par des bordures :

- les surfaces en relief, les colonnes en creux et les cartes reçoivent une bordure `1 px` `color-line-strong` (`#73737C`, de `3,62:1` à `4,11:1` selon le fond) ;
- les séparateurs décoratifs passent de `color-line` à `color-line-strong` ;
- les ombres sont conservées mais ne servent plus à distinguer les plans.

Ce mode ne modifie ni les couleurs de texte, déjà au-dessus de `4,5:1`, ni les couleurs de statut ou d’organisation.

### États

- **Survol et appui** d’un bouton secondaire : le relief passe en creux (`shadow-inset`). Le bouton principal s’assombrit (`brightness(0.88)`).
- **Élément actif** (navigation, mission courante) : le fond `brand-soft` est presque indiscernable de la surface ; l’état est donc toujours doublé par une graisse `600`, un texte ou une icône en `brand-ink`, et l’attribut `aria-current` ou `aria-pressed`.
- **Focus** : double anneau inchangé (section 10), jamais remplacé par un effet d’ombre.
- Les transitions d’ombre durent `150 ms` et sont désactivées avec `prefers-reduced-motion: reduce`.

### Motifs proscrits propres au relief

- ombres colorées ou ombres à la couleur de l’organisation ;
- relief ou creux sur un badge de statut ou sur un bloc de texte long ;
- plus de trois plans superposés (fond, surface, carte) ;
- élément interactif signalé par le seul relief ;
- tuile en relief autour d’une simple information.

## 10. Composants et interactions

- La hauteur minimale des cibles interactives est de `44 px`, liens du pied de page et liens isolés compris. Une carte ouvrable est cliquable sur toute sa surface.
- Le bouton principal utilise `brand-ink` avec un texte blanc et `shadow-primary` ; le bouton secondaire utilise la couleur de surface, une bordure forte et `shadow-raised`.
- Une seule action principale est mise en avant par zone.
- Les actions engageantes demandent une confirmation explicite (`Valider le livrable`, `Soumettre à validation`). L’encart de confirmation s’affiche en creux à l’emplacement de l’action.
- Une confirmation ne se déclenche jamais par inadvertance : la question prend la place du bouton qui a ouvert l’encart et le bouton d’engagement se trouve plus bas, hors de cet emplacement. Le focus va sur la question (`tabindex="-1"`), jamais sur un bouton. Un double clic ou un double appui sur Entrée ne fait donc qu’ouvrir l’encart. `Annuler` et Échap le referment et rendent le focus au bouton d’origine ; après confirmation, le focus va sur le résultat.
- Si des tâches restent ouvertes, l’encart de soumission commence par un avertissement (icône, texte, couleur « en attente ») et nomme les tâches. `Annuler` précède `Soumettre quand même`, tous deux en boutons secondaires.
- Après la soumission, l’encart laisse place au statut `À valider` et à un message annoncé aux technologies d’assistance (`role="status"`).
- Dans l’espace interne, chaque livrable indique ses tâches terminées (« 3/3 tâches terminées »). Le panneau précise « Visibles par le client, hors tâches ».
- Le focus clavier utilise un double anneau : contour `#18181B` de `2 px`, décalé de `2 px`, doublé d’un halo blanc de `4 px`. Il reste visible sur toutes les couleurs d’organisation.
- Les animations fonctionnelles durent de `120` à `200 ms` et sont désactivées lorsque l’utilisateur demande la réduction des mouvements.
- Les états chargement, vide, erreur, succès, accès refusé et données obsolètes sont prévus pour chaque écran concerné et suivent les règles ci-dessous.

### États particuliers

Chaque état dit ce qui se passe, ce qui est conservé et ce que la personne peut faire. Il garde la navigation et le titre de l’écran, et ne propose qu’une action principale.

| État | Règle | Exemple |
| --- | --- | --- |
| Vide, première utilisation | Les blocs sans contenu disparaissent. Un titre, une phrase et l’action de création les remplacent. Une personne qui n’a pas le droit de créer lit « Aucune mission ne vous est encore confiée », sans bouton. | 01b |
| Vide, rien à faire | Une ligne d’information entre deux filets, sans relief ni bouton, annonce que rien n’est attendu et donne la prochaine échéance. | 04c |
| Chargement | Le titre et les intitulés s’affichent tout de suite ; des blocs gris occupent la place des valeurs, sans animation. « Chargement des missions… » est écrit et annoncé (`role="status"`), les zones portent `aria-busy="true"` et les blocs sont masqués aux technologies d’assistance. | 01c |
| Données obsolètes | Si la connexion est coupée, les dernières données restent lisibles sous un bandeau neutre bordé qui donne leur heure et propose `Réessayer`. La nouvelle tentative est automatique. | 01d |
| Chargement impossible | Sans aucune donnée à montrer, un message remplace le contenu, avec `Réessayer` comme seule action. | 04d |
| Session expirée | La reconnexion se fait sur place, sans quitter l’écran. Le texte saisi est conservé dans la page, affiché et déclaré non envoyé. Après reconnexion, le focus revient dans le champ ; rien n’est envoyé sans une nouvelle action. Si un autre compte se connecte, le texte est effacé. | 05g |
| Décision déjà prise | L’auteur, la date et la décision enregistrée remplacent les boutons. La décision tentée est déclarée non envoyée et son motif reste lisible. | 05h |
| Accès refusé | Un même message couvre une page inexistante et une page interdite : il ne révèle pas qu’une ressource existe. Il rappelle le compte connecté et permet d’en changer. | 00c |

Les couleurs de statut (« à valider », « à réviser », « validé ») ne servent pas à signaler une panne : le bandeau et les messages d’erreur réseau restent neutres.

### Motifs proscrits

Les motifs suivants sont exclus, car ils alourdissent l’interface ou la rendent générique :

- liserés colorés sur un seul côté d’une carte ou d’une citation ;
- dégradés décoratifs en fond ;
- émojis utilisés comme icônes ;
- couleur utilisée seule pour transmettre une information.

## 11. Différenciation des deux espaces

### Espace interne

L’espace de l’équipe privilégie la densité et l’efficacité : barre latérale étroite, Kanban horizontal et métadonnées compactes. Les tâches, estimations et informations internes y sont visibles selon les permissions, et une mention « Interne, jamais visible du client » le rappelle.

La barre latérale mesure `80 px` et prend la forme d’une pilule flottante en relief, détachée de `16 px` des bords. Elle contient le logo de l’organisation, puis au plus **cinq accès fixes** à icône et libellé toujours visibles (Accueil, Missions, Clients, Équipe, Plus), et en bas Paramètres et le compte. Cockpit étant modulaire, tout nouveau module apparaît dans le menu **« Plus »**, qui liste les modules activés et les outils (« Aller à… », aide, déclaration d’accessibilité) ; un module très utilisé peut ensuite devenir un accès fixe. La position et l’ordre des accès ne changent jamais d’un écran à l’autre (RGAA, critère 12.2). La palette « Aller à… » (Ctrl ou ⌘ + K) constitue le second système de navigation (critère 12.1).

Le glisser-déposer du Kanban n’est jamais le seul moyen d’agir. Chaque carte modifiable porte, en bas à droite, un bouton « ⋯ » de `44 × 44 px` dont le nom accessible reprend le titre de la tâche. Il ouvre le menu « Changer de statut » (`role="menu"`, `role="menuitemradio"`), où le statut courant est coché et signalé par « Actuel ». Les flèches parcourent les statuts, Entrée valide, Échap referme et rend le focus au bouton. Après un changement, la carte est placée en tête de sa nouvelle colonne, un message l’annonce (`role="status"`) et le focus suit la carte ; sur mobile, où une seule colonne est visible, il va sur l’onglet de la colonne d’arrivée.

Pour un collaborateur, les cartes des autres membres sont en lecture seule : à plat, délimitées par un filet, avec un cadenas (« Lecture seule » pour les technologies d’assistance) à la place du menu.

Les menus et volets s’ouvrent au clic ou au clavier, s’affichent par-dessus le contenu, restent ouverts tant que le pointeur ou le focus s’y trouve, se ferment avec Échap en rendant le focus au bouton d’origine (`aria-expanded`, `aria-controls`, RGAA 10.13).

Les clients et l’équipe se gèrent depuis la navigation, pas depuis Paramètres. Les mêmes écrans servent à tous les rôles ; seules les actions changent :

| Rôle | Clients | Équipe |
| --- | --- | --- |
| Administrateur | Tous les clients ; ajoute un client et invite des contacts (08, 08b) | Tous les membres et les invitations en attente ; invite un membre et change un rôle (09, 09b) |
| Chef de projet | Tous les clients ; ajoute un client et invite des contacts (08, 08b) | Tous les membres, en lecture seule (09c) |
| Collaborateur | Les clients de ses missions, en lecture seule (08c) | Tous les membres, en lecture seule (09c) |

En lecture seule, les commandes sont retirées et non grisées. Une ligne d’information entre deux filets, avec un cadenas, dit pourquoi et à qui s’adresser. Pour les clients, le collaborateur s’adresse à son chef de projet ; pour l’équipe, à l’administrateur. L’écran Équipe explique toujours ce que permet chaque rôle. L’administrateur unique d’une organisation ne peut pas changer son propre rôle, et l’écran le dit.

`Inviter un contact` ouvre le formulaire sous le client concerné et place le focus dans le premier champ ; `Annuler` rend le focus au lien. Choisir un autre rôle dans la liste n’applique rien : une question s’affiche sous le membre, avec les droits du nouveau rôle, `Annuler` et `Oui, changer le rôle`. Le focus reste dans la liste, car une liste déroulante peut changer de valeur au clavier sans intention de valider ; la question est annoncée aux technologies d’assistance. Une invitation en attente affiche sa date d’envoi et peut être renvoyée.

La création d’une mission (02) se termine par le bloc `Accès à la mission`, qui rattache les personnes en deux groupes de cases à cocher : l’équipe, puis les contacts du client choisi. Chaque groupe dit ce que les personnes cochées pourront voir et affiche leur nombre. Changer de client propose ses contacts sans en cocher aucun : un accès au portail est toujours un choix explicite. Sans contact coché, un message prévient que personne ne pourra valider les livrables, mais la création reste possible. Au-delà de huit personnes, un champ de recherche précède la liste.

`Ajouter un livrable` laisse place à une saisie dans le bloc `Livrables` (02c) : nom obligatoire, date prévue facultative au format `jj/mm/aaaa`. Le code du livrable à venir (`LIV-03`) est affiché dès l’ouverture. Le focus va au premier champ, la touche Entrée enregistre, puis le focus revient au bouton pour enchaîner et l’ajout est annoncé. Sans date, la ligne affiche `À planifier`. Le crayon d’une ligne ouvre la même saisie à la place de la ligne (02d) et retrouve le focus à la fermeture.

Un nom vide ou une date impossible, comme le `31/02/2027`, est signalé sous le champ, par un contour, une icône et un texte reliés au champ (`aria-invalid`, `aria-describedby`). Une saisie commencée n’est jamais perdue : créer la mission ou modifier une autre ligne demande d’abord de l’enregistrer ou de l’annuler.

À la validation, le focus va au premier élément à corriger, relié à son message (`aria-describedby`), puis au lien `Ouvrir l’espace mission` en cas de succès : sur mobile, l’alerte placée en haut du formulaire serait sinon hors de vue. Retirer un livrable rend le focus au bouton `Ajouter un livrable`. Sur mobile, les champs sont empilés et l’aperçu côté client est remplacé par un court texte.

Un module s’active par un interrupteur (`role="switch"`, `aria-checked`) dont le nom accessible contient celui du module (« Module Missions ») et dont l’état est aussi écrit en toutes lettres. La désactivation demande une confirmation ; le nouvel état est annoncé aux technologies d’assistance.

Sur mobile, la barre latérale devient une barre d’onglets en bas d’écran avec les mêmes cinq accès (Accueil, Missions, Clients, Équipe, Plus). Le Kanban s’affiche une colonne à la fois, par des onglets d’état avec compteurs ; le changement de statut passe par le menu de la carte, le glissement n’étant jamais obligatoire.

### Portail client

Le portail client privilégie la compréhension : logo et couleur de l’ESN, avancement, prochaine échéance, interlocuteur, livrables et décisions attendues. Il ne reprend ni le Kanban interne ni ses données. Les décisions `Valider le livrable` et `Demander une révision` sont présentées sans ambiguïté, et le panneau de décision indique l’effet de la validation sur l’avancement, y compris pendant la confirmation.

Un client rattaché à une seule mission arrive directement sur celle-ci. S’il en suit plusieurs, il choisit d’abord dans une liste (04b), où les missions qui attendent sa décision viennent en premier ; un lien `Vos missions`, au-dessus du titre, permet ensuite d’en changer. La liste ne montre que les missions auxquelles il est rattaché.

Sur mobile, la décision se prend après la lecture. L’ordre est le même pour tous les écrans 05 : titre et statut, aperçu, contenu, pièce jointe, panneau de décision, historique. Juste sous le titre, un lien mène au panneau sans tout faire défiler ; son intitulé suit l’état (`Aller à votre décision`, `Voir la décision`, `Reprendre votre demande`). Aucune barre fixe ne recouvre le contenu, ce qui préserve la lecture à un zoom de 200 %. Les boutons d’un même choix sont empilés sur toute la largeur, l’action principale en premier.

La saisie du motif reste utilisable avec le clavier ouvert : l’intitulé, le champ et les deux boutons tiennent dans la hauteur restante (`544 px` sur un écran de `844 px`). Le texte des champs mesure au moins `16 px`, sans quoi certains navigateurs mobiles agrandissent la page à la saisie. La page ne défile jamais d’elle-même à l’ouverture d’une confirmation : un bouton d’engagement pourrait arriver sous le doigt et transformer un double appui en décision.

La barre d’avancement a une légende chiffrée, sur ordinateur comme sur mobile (« Validé : 2 », « À réviser : 1 », « À valider : 1 », selon les statuts présents), et un équivalent écrit (« 2 livrables validés sur 5 »). Les repères reprennent la forme des segments, pleine ou bordée. L’information reste ainsi complète sans la couleur.

Tout livrable partagé reste consultable : `Consulter` ouvre un livrable `Validé` ou `À réviser` en lecture seule, avec ses fichiers, son historique et la décision prise (date, auteur, motif éventuel). `Examiner` est réservé au livrable `À valider`. Un livrable `En préparation` n’a pas de lien. Les textes affichés s’adressent au client : aucune note technique n’apparaît dans l’interface.

## 12. Accessibilité des maquettes

Les maquettes et le prototype documentent :

- l’ordre de tabulation et le focus visible ;
- les intitulés accessibles des boutons comportant uniquement une icône ;
- les textes alternatifs des images informatives, dont le logo de l’organisation ;
- les erreurs de formulaire associées à leurs champs (`aria-invalid`, `aria-describedby`) ;
- l’état courant des onglets, menus et éléments sélectionnés (`aria-current`, `aria-expanded`, `aria-pressed`) ;
- une alternative textuelle à toute progression graphique ;
- le comportement à un zoom de 200 % et aux largeurs mobiles ;
- l’absence de gestes complexes obligatoires (le glisser-déposer du Kanban a une alternative par menu) ;
- la lisibilité des éléments interactifs sans les ombres (couleurs forcées) et le rendu en contraste renforcé.

La conformité ne pourra être déclarée qu’après contrôle des maquettes puis de l’interface implémentée. En attendant, le portail affiche la mention « Accessibilité : partiellement conforme ».

## 13. Répartition des livrables

La source de référence des maquettes est le fichier pen.dev `docs/maquettes/cockpit.pen`, versionné dans le dépôt :

- **Design system** : couleurs, contrastes, thèmes, typographie, relief, rayons, espacements, règles d’usage ;
- **Composants** : bouton, badge de statut, code livrable, avatar, champ, élément de navigation, carte de tâche, barre latérale, en-tête et pied de page du portail ;
- **Maquettes HD** : connexion, accueil transverse et écrans 01 à 09 (ordinateur et mobile, sauf les paramètres 06 et 07, sur ordinateur uniquement), vue collaborateur de l’espace mission (03d), états (erreurs, confirmations, soumission avec tâches ouvertes, soumis, validé, révision demandée, livrable rouvert en lecture seule, menu « Plus » ouvert, menu d’une tâche ouvert, première mission, chargement, connexion interrompue, session expirée, décision déjà prise, accès refusé), démonstration des thèmes Forêt et Violet ;
- **Accessibilité (RGAA)** : écrans annotés (ordre de tabulation, structure, noms accessibles, erreurs) ;
- **Wireframes** : tous les écrans des maquettes HD (ordinateur, états et mobile), hors démonstration des thèmes, avec le thème `fidelite: wireframe` ;
- **Parcours** : schéma d’enchaînement des écrans, puis un storyboard par utilisateur (chef de projet, client invité, collaborateur, administrateur, mobile) où chaque élément cliqué porte un repère numéroté relié par une flèche à l’écran suivant ;
- **Dossier** : 17 planches A4 paysage (écrans, utilisateur, exigences couvertes et points d’accessibilité) destinées au dossier de projet ;
- **Propositions mobile** et **Navigation évolutive** : options étudiées, intégration des futurs modules et liste de contrôle d’accessibilité des nouvelles fonctionnalités.

Les pages Maquettes HD, Wireframes et Accessibilité regroupent les écrans par utilisateur, chaque écran mobile étant placé à côté de l’écran d’ordinateur correspondant :

| Utilisateur | Écrans |
| --- | --- |
| Commun à tous les rôles | 00 connexion, 00c accès refusé |
| Chef de projet | 00b accueil, 01 tableau de bord, 01b première mission, 01c chargement, 01d connexion interrompue, 02 à 02d création de mission, accès et saisie des livrables (ordinateur et mobile), 03 et 03c espace mission, 03e à 03g soumission d’un livrable (confirmation, tâches ouvertes, soumis), 03h changement de statut d’une tâche ; 08 clients, 08b ajouter un client ; 09c équipe en lecture seule, comme le collaborateur |
| Collaborateur | 03d espace mission en lecture seule hors de ses tâches : ni création de tâche, ni soumission de livrable ; 08c clients et 09c équipe en lecture seule |
| Client invité | 04 portail, 04b choix de la mission, 04c aucun livrable à valider, 04d chargement impossible, 05 à 05e décision sur un livrable (confirmation, motif, validé, révision demandée), 05f livrable rouvert en lecture seule, 05g session expirée, 05h décision déjà prise, saisie du motif avec le clavier ouvert (mobile), thèmes Forêt et Violet |
| Administrateur | Tous les écrans du chef de projet, et : 06 apparence et 07 modules, sur ordinateur uniquement ; 09 équipe, 09b inviter un membre |

Les écrans sont exportés en PNG (échelle 1) dans [maquettes/exports/](maquettes/exports/README.md), dans le même classement ; le PDF destiné au dossier se régénère depuis pen.dev et n’est pas versionné.

Les axes de thème `esn` (marine, foret, violet) et `fidelite` (hd, wireframe) appliquent la marque blanche et la basse fidélité sans dupliquer les écrans. pen.dev ne proposant pas de mode prototype, la version cliquable du parcours, destinée à la démonstration, est sur la toile Claude Design « Cockpit — Wireframes V1 » (page « Prototype V1 ») ; le fichier Figma est une étape antérieure conservée pour mémoire.

## 14. Référence d’accessibilité

- [RGAA 4.1.2 — critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/)
- [WCAG 2.1 — critère 1.4.11, contraste du contenu non textuel](https://www.w3.org/WAI/WCAG21/Understanding/non-text-contrast.html)
