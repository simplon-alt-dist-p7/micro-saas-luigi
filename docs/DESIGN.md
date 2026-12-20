# Charte graphique — Cockpit

| Information | Valeur |
| --- | --- |
| Version | 0.3 |
| Date | 14 décembre 2026 |
| Direction | Socle neutre et thème par organisation (marque blanche) |
| Périmètre | Interface interne et portail client de la V1 |

## 1. Intention

Cockpit est utilisé par des ESN qui présentent le portail à leurs propres clients. Le client doit reconnaître son prestataire, pas l’outil. L’interface repose donc sur un **socle neutre**, sans identité forte, sur lequel chaque organisation applique **son logo et ses couleurs**.

Trois principes orientent les interfaces :

- rendre immédiatement visibles l’état d’une mission et les actions attendues ;
- distinguer clairement l’espace de travail interne du portail client ;
- garantir l’accessibilité quelle que soit la charte de l’organisation : aucune personnalisation ne peut dégrader un contraste ni le sens d’un statut.

Les versions précédentes de cette charte (« Signal » en v0.1, « Instrument » en v0.2) imposaient une identité propre à Cockpit. Elles ont été abandonnées : leur palette et leurs polices évoquaient des interfaces génériques et elles entraient en concurrence avec la marque de l’ESN.

## 2. Nom et expression de marque

Le produit s’appelle **Cockpit**. Il n’apparaît dans le portail client que sous la forme d’une mention discrète en pied de page : « Propulsé par Cockpit ».

Le ton éditorial est direct, rassurant et professionnel. Les libellés utilisent des verbes précis, par exemple `Soumettre à validation`, `Valider le livrable` et `Demander une révision`. Le vocabulaire technique et les formulations promotionnelles sont évités dans l’interface.

## 3. Socle neutre

| Token | Couleur | Usage |
| --- | --- | --- |
| `color-bg` | `#F7F7F8` | fond général |
| `color-surface` | `#FFFFFF` | cartes, panneaux, boîtes de dialogue |
| `color-sunken` | `#F4F4F5` | zones en creux, survol des boutons secondaires, citations |
| `color-column` | `#EFEFF1` | colonnes du Kanban |
| `color-text-strong` | `#18181B` | titres, focus |
| `color-text` | `#27272A` | texte courant |
| `color-text-muted` | `#52525B` | texte secondaire et métadonnées |
| `color-line` | `#E4E4E7` | séparateurs décoratifs |
| `color-line-strong` | `#8E8E96` | bordures de champs et de boutons secondaires |

Le socle n’utilise que des gris purs, sans teinte chaude ni froide, pour s’accorder avec n’importe quelle couleur d’organisation.

## 4. Thème d’organisation

L’administrateur de l’organisation règle quatre éléments, stockés dans la table `organizations` (voir [DATA_MODEL.md](DATA_MODEL.md)) :

| Réglage | Champ | Règle |
| --- | --- | --- |
| Logo | `logo_type`, `logo_data` | PNG ou WebP, 256 Kio au maximum ; affiché dans l’en-tête du portail et en haut de la barre latérale. |
| Couleur principale | `brand_color` | Boutons principaux, avancement, élément de navigation actif, avatars, fonds teintés. |
| Couleur d’accent | `accent_color` | Usage décoratif uniquement ; ne porte jamais de texte ni d’information. |
| Style de navigation | `nav_style` | `light` : en-tête et barre latérale blancs. `brand` : en-tête et barre latérale à la couleur principale. |

Sans réglage, l’interface utilise le socle neutre avec `#18181B` comme couleur principale.

### Tokens dérivés

Les couleurs saisies ne sont jamais utilisées telles quelles pour du texte ou un fond portant du texte. L’interface calcule à l’affichage trois tokens, non stockés :

| Token dérivé | Calcul | Usage |
| --- | --- | --- |
| `brand-ink` | La couleur principale est assombrie par paliers de 8 % jusqu’à atteindre un contraste de 4,5:1 avec le blanc. | Fond des boutons principaux (texte blanc), liens de marque, barres d’avancement. |
| `brand-soft` | Mélange de 10 % de la couleur principale et de 90 % de blanc. | Fonds teintés : encart d’action, élément actif, avatars. |
| `brand-on` | Blanc ou `#18181B`, selon le meilleur contraste avec le fond de navigation. | Texte de l’en-tête et de la barre latérale en style `brand`. |

Exemple : la couleur `#004069` atteint déjà 10,84:1 avec le blanc et reste inchangée. Une couleur claire comme `#FFE066` est assombrie automatiquement pour les boutons.

## 5. Couleurs des statuts

Les couleurs des statuts sont fixes et ne dépendent pas du thème, pour que leur sens reste le même d’une organisation à l’autre.

| État | Texte et icône | Fond | Libellés |
| --- | --- | --- | --- |
| En attente de décision | `#8A4B00` | `#FFF0D9` | À valider |
| Succès | `#09663A` | `#E2F2E9` | Validé, Terminée |
| Révision | `#B5360B` | `#FDE5DC` | À réviser, En révision, Révision demandée |
| Neutre | `#52525B` | `#F4F4F5` | Brouillon, En préparation |

Chaque badge associe une couleur, une icône et un libellé. Un changement d’état reste compréhensible en niveaux de gris ou sans perception des couleurs.

## 6. Contrastes vérifiés

Rapports calculés selon la méthode WCAG utilisée par le RGAA 4.1.2 :

| Combinaison | Rapport |
| --- | ---: |
| titres sur fond général | `16,55:1` |
| texte courant sur surface | `14,89:1` |
| texte courant sur fond général | `13,91:1` |
| texte secondaire sur surface | `7,73:1` |
| texte secondaire sur fond général | `7,22:1` |
| bordure forte sur surface | `3,25:1` |
| bordure forte sur fond général | `3,04:1` |
| statut en attente sur son fond | `6,06:1` |
| statut succès sur son fond | `6,09:1` |
| statut révision sur son fond | `4,98:1` |
| statut neutre sur son fond | `7,03:1` |
| blanc sur `brand-ink` | `4,5:1` au minimum, par construction |

Le texte atteint au minimum `4,5:1`. Les bordures porteuses d’information et l’indicateur de focus atteignent au minimum `3:1` avec les couleurs adjacentes.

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

L’espacement repose sur une unité de 4 pixels (`4`, `8`, `12`, `16`, `24`, `32`, `48` px).

Les cartes et panneaux utilisent un rayon de `8 px`, les champs et boutons `6 px`, et les badges un rayon complet. Une bordure de `1 px` structure les surfaces ; les ombres sont réservées aux éléments superposés (volet de navigation, panneau de décision).

La largeur de lecture du portail client est limitée à `1200 px`. L’espace interne occupe toute la largeur disponible afin de préserver la visibilité des colonnes du Kanban.

## 9. Composants et interactions

- La hauteur minimale des cibles interactives est de `44 px`.
- Le bouton principal utilise `brand-ink` avec un texte blanc ; le bouton secondaire est blanc avec une bordure forte.
- Une seule action principale est mise en avant par zone.
- Les actions engageantes demandent une confirmation explicite (`Valider le livrable`, `Soumettre à validation`).
- Le focus clavier utilise un double anneau : contour `#18181B` de `2 px`, décalé de `2 px`, doublé d’un halo blanc de `4 px`. Il reste visible sur toutes les couleurs d’organisation.
- Les animations fonctionnelles durent de `120` à `200 ms` et sont désactivées lorsque l’utilisateur demande la réduction des mouvements.
- Les états chargement, vide, erreur, succès, accès refusé et données obsolètes sont prévus pour chaque écran concerné.

### Motifs proscrits

Les motifs suivants sont exclus, car ils alourdissent l’interface ou la rendent générique :

- liserés colorés sur un seul côté d’une carte ou d’une citation ;
- dégradés décoratifs en fond ;
- émojis utilisés comme icônes ;
- couleur utilisée seule pour transmettre une information.

## 10. Différenciation des deux espaces

### Espace interne

L’espace de l’équipe privilégie la densité et l’efficacité : barre latérale étroite, Kanban horizontal et métadonnées compactes. Les tâches, estimations et informations internes y sont visibles selon les permissions, et une mention « Interne, jamais visible du client » le rappelle.

La barre latérale mesure `80 px` (logo de l’organisation, puis icône et libellé toujours visibles). L’entrée « Missions » ouvre un volet contextuel de `272 px` (favorites, récentes, création) au survol, au focus ou au clic. Le volet s’affiche par-dessus le contenu, reste ouvert tant que le pointeur ou le focus s’y trouve, se ferme avec Échap et peut être épinglé, auquel cas il décale le contenu (RGAA, critère 10.13).

### Portail client

Le portail client privilégie la compréhension : logo et couleur de l’ESN, avancement, prochaine échéance, interlocuteur, livrables et décisions attendues. Il ne reprend ni le Kanban interne ni ses données. Les décisions `Valider le livrable` et `Demander une révision` sont présentées sans ambiguïté, et le panneau de décision indique l’effet de la validation sur l’avancement.

## 11. Accessibilité des maquettes

Les maquettes et le prototype documentent :

- l’ordre de tabulation et le focus visible ;
- les intitulés accessibles des boutons comportant uniquement une icône ;
- les textes alternatifs des images informatives, dont le logo de l’organisation ;
- les erreurs de formulaire associées à leurs champs (`aria-invalid`, `aria-describedby`) ;
- l’état courant des onglets, menus et éléments sélectionnés (`aria-current`, `aria-expanded`, `aria-pressed`) ;
- une alternative textuelle à toute progression graphique ;
- le comportement à un zoom de 200 % et aux largeurs mobiles ;
- l’absence de gestes complexes obligatoires (le glisser-déposer du Kanban a une alternative par menu).

La conformité ne pourra être déclarée qu’après contrôle des maquettes puis de l’interface implémentée. En attendant, le portail affiche la mention « Accessibilité : partiellement conforme ».

## 12. Répartition des livrables

Les wireframes, les maquettes haute fidélité et le prototype interactif du parcours principal sont réalisés dans Claude Design, sur la toile « Cockpit — Wireframes V1 » :

- page **Wireframes** : les cinq écrans en basse fidélité, le composant de barre latérale et le schéma d’enchaînement des écrans ;
- page **Maquettes HD** : les cinq écrans sur le socle neutre avec thème configurable, ainsi que deux exemples de thème de l’écran de décision (direction « Instrument » et charte d’une ESN existante).

## 13. Référence d’accessibilité

- [RGAA 4.1.2 — critères et tests](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/)
