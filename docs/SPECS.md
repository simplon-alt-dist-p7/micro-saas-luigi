# Spécifications fonctionnelles — Cockpit

| Information | Valeur |
| --- | --- |
| Version | 0.7 |
| Date | 31 décembre 2026 |
| Statut | Spécifications de la V1 |
| Epic | #41 — Spécifications & architecture |

## 1. Objet

La V1 fournit à une petite ESN ou agence numérique un espace commun pour suivre une mission client et faire valider ses livrables. L’équipe conserve un Kanban interne. Le client accède à une vue limitée aux informations qui lui sont destinées.

Ces spécifications décrivent des comportements métier observables. Elles ne prescrivent ni écran précis ni enchaînement de clics.

## 2. Acteurs

- **Administrateur :** dispose de tous les droits du chef de projet. Gère aussi l’organisation, les comptes et les rôles de l’équipe, l’apparence et les modules activés.
- **Chef de projet :** ajoute les clients et invite leurs contacts, crée les missions et livrables, y rattache collaborateurs et contacts, organise le travail interne et soumet les livrables.
- **Collaborateur :** consulte les tâches internes des missions auxquelles il est rattaché et met à jour celles qui lui sont assignées.
- **Client invité :** consulte uniquement les missions auxquelles il est rattaché et répond aux demandes de validation.

### Droits par rôle dans l’espace interne

| Action | Administrateur | Chef de projet | Collaborateur |
| --- | --- | --- | --- |
| Créer et piloter des missions, soumettre un livrable | oui | oui | non |
| Ajouter un client et inviter ses contacts | oui | oui | non |
| Rattacher des collaborateurs et des contacts à une mission | oui | oui | non |
| Inviter un membre de l’équipe et changer un rôle | oui | non | non |
| Régler l’apparence et activer les modules | oui | non | non |

Dans les scénarios de ce document, « un chef de projet » désigne aussi un administrateur, qui dispose des mêmes droits.

## 3. Vocabulaire métier

### Statuts d’une tâche interne

- `À faire` (`todo`)
- `En cours` (`in_progress`)
- `Terminé` (`done`)

### Statuts d’un livrable

- `Brouillon` (`draft`) : le livrable est prévu, mais son travail n’a pas commencé.
- `En préparation` (`in_progress`) : l’équipe produit le livrable.
- `À valider` (`to_validate`) : le chef de projet attend une décision du client.
- `À réviser` (`to_revise`) : le client a demandé une correction motivée.
- `Validé` (`validated`) : le client a accepté le livrable.

Dans le portail client, un livrable `Brouillon` s’affiche `En préparation`. Les autres libellés sont identiques pour l’équipe et le client.

### Avancement interne d’un livrable

Dans l’espace interne, chaque livrable affiche le nombre de tâches terminées sur le nombre de tâches rattachées. Ce compteur n’est jamais transmis au portail client. Il informe l’équipe : il ne modifie pas le statut du livrable et ne bloque pas sa soumission.

### Progression d’une mission

La progression visible par le client est le nombre de livrables au statut `Validé` divisé par le nombre total de livrables prévus. Une mission sans livrable affiche une progression de 0 %.

## 4. User Stories et scénarios Gherkin

Les scénarios utilisent la syntaxe française officielle de Gherkin : `Étant donné`, `Quand`, `Alors` correspondent à `Given`, `When`, `Then`.

### US1 — Créer une mission et ses livrables (#8)

> En tant que chef de projet, je veux créer une mission et ses livrables, afin de structurer le suivi client.

```gherkin
# language: fr
Fonctionnalité: Création d’une mission client

  Scénario: Créer une mission comportant des livrables
    Étant donné un chef de projet authentifié dans une organisation
    Et un client enregistré dans cette organisation
    Quand il crée une mission comportant au moins un livrable
    Alors la mission et ses livrables sont rattachés au client et à l’organisation
    Et ils sont accessibles uniquement aux membres autorisés
    Et la progression initiale de la mission est de 0 %

  Scénario: Refuser la création d’une mission sans livrable
    Étant donné un chef de projet authentifié dans une organisation
    Quand il tente de créer une mission sans livrable
    Alors la création est refusée
    Et aucune mission incomplète n’est enregistrée

  Scénario: Refuser un livrable incomplet ou mal daté
    Étant donné un chef de projet qui prépare une mission
    Quand il saisit un livrable sans nom ou avec une date qui n’existe pas
    Alors le livrable n’est pas ajouté
    Et chaque champ à corriger est signalé

  Scénario: Corriger un livrable avant la création
    Étant donné un chef de projet qui a ajouté un livrable à la mission en préparation
    Quand il modifie son nom ou sa date prévue
    Alors la mission est créée avec les valeurs corrigées

  Scénario: Rattacher des personnes dès la création
    Étant donné un chef de projet qui crée une mission pour un client
    Quand il choisit des membres de l’équipe et des contacts de ce client
    Alors ces personnes, et elles seules, accèdent à la mission avec lui et les administrateurs

  Scénario: Refuser le contact d’un autre client
    Étant donné un chef de projet qui crée une mission pour un client
    Quand il tente de rattacher un contact d’un autre client
    Alors le rattachement est refusé
    Et la mission reste invisible pour ce contact

  Scénario: Avertir quand aucun contact n’est rattaché
    Étant donné un chef de projet qui n’a choisi aucun contact du client
    Quand il prépare la création de la mission
    Alors il est averti que personne ne pourra valider les livrables
    Et il peut tout de même créer la mission
```

### US2 — Mettre à jour les tâches internes (#6)

> En tant que collaborateur, je veux mettre à jour mes tâches internes, afin de refléter l’avancement réel de la mission.

```gherkin
# language: fr
Fonctionnalité: Suivi du travail interne

  Scénario: Modifier le statut d’une tâche autorisée
    Étant donné un collaborateur autorisé sur une mission
    Et une tâche interne qui lui est assignée
    Quand il modifie le statut de cette tâche
    Alors le nouveau statut est enregistré dans le Kanban de la mission
    Et la mise à jour est transmise aux membres autorisés
    Mais la tâche reste invisible pour le client

  Scénario: Changer le statut d’une tâche au clavier
    Étant donné un collaborateur autorisé sur une mission
    Et une tâche interne qui lui est assignée
    Quand il ouvre le menu de cette tâche au clavier et choisit un autre statut
    Alors le nouveau statut est enregistré comme après un glisser-déposer
    Et le changement est annoncé aux technologies d’assistance

  Scénario: Consulter la tâche d’un autre membre
    Étant donné un collaborateur autorisé sur une mission
    Et une tâche de cette mission assignée à un autre membre
    Quand il consulte le Kanban
    Alors cette tâche est signalée en lecture seule
    Et aucun changement de statut ne lui est proposé

  Scénario: Refuser la modification d’une tâche non autorisée
    Étant donné un collaborateur authentifié
    Et une tâche appartenant à une mission à laquelle il n’a pas accès
    Quand il tente de modifier le statut de cette tâche
    Alors la modification est refusée
    Et le statut de la tâche reste inchangé
```

### US3 — Consulter l’avancement d’une mission (#16)

> En tant que client invité, je veux consulter l’avancement de ma mission, afin de disposer d’une information fiable et actualisée.

```gherkin
# language: fr
Fonctionnalité: Consultation du portail client

  Scénario: Consulter une mission autorisée
    Étant donné un client invité authentifié et rattaché à une mission
    Quand il consulte cette mission dans le portail client
    Alors il voit les livrables, leurs statuts et la progression calculée
    Mais il ne voit ni les tâches internes ni leurs estimations
    Et aucune autre mission ne lui est accessible

  Scénario: Rouvrir un livrable déjà traité
    Étant donné un client invité autorisé sur une mission
    Et un livrable au statut « Validé » ou « À réviser »
    Quand le client ouvre ce livrable
    Alors il voit ses fichiers, son historique et la décision prise
    Mais aucune décision ne lui est proposée

  Scénario: Refuser l’accès à une mission non rattachée
    Étant donné un client invité authentifié
    Et une mission à laquelle il n’est pas rattaché
    Quand il tente de consulter cette mission
    Alors l’accès est refusé
    Et aucune information sur la mission n’est révélée
    Et le message est le même que pour une mission inexistante

  Scénario: Choisir une mission parmi plusieurs
    Étant donné un client invité rattaché à plusieurs missions
    Quand il ouvre son portail
    Alors il voit uniquement les missions auxquelles il est rattaché
    Et celles qui attendent sa décision sont affichées en premier

  Scénario: Ouvrir directement une mission unique
    Étant donné un client invité rattaché à une seule mission
    Quand il ouvre son portail
    Alors cette mission s’affiche sans étape de choix

  Scénario: Consulter une mission sans livrable à valider
    Étant donné une mission dont aucun livrable n’est au statut « À valider »
    Quand le client la consulte
    Alors un message indique qu’aucune décision n’est attendue
    Et la prochaine échéance est indiquée si elle existe
```

### US4 — Valider un livrable (#11)

> En tant que client invité, je veux valider un livrable soumis, afin de confirmer officiellement son acceptation.

```gherkin
# language: fr
Fonctionnalité: Validation d’un livrable

  Scénario: Valider un livrable en attente
    Étant donné un livrable au statut « À valider »
    Et un client invité autorisé sur sa mission
    Quand le client valide ce livrable
    Alors le livrable passe au statut « Validé »
    Et la progression de la mission est recalculée
    Et la décision est ajoutée à l’historique avec son auteur et sa date
    Et l’équipe autorisée reçoit la mise à jour en temps réel

  Scénario: Refuser la validation d’un livrable qui n’est pas en attente
    Étant donné un livrable qui n’est pas au statut « À valider »
    Et un client invité autorisé sur sa mission
    Quand le client tente de valider ce livrable
    Alors la décision est refusée
    Et le statut et la progression restent inchangés

  Scénario: Demander une confirmation avant de valider
    Étant donné un livrable au statut « À valider »
    Et un client invité autorisé sur sa mission
    Quand le client choisit « Valider le livrable »
    Alors l’effet de la validation est rappelé et une confirmation lui est demandée
    Et le statut reste « À valider » tant qu’il n’a pas confirmé

  Scénario: Refuser une décision fondée sur un état dépassé
    Étant donné un livrable « À valider » affiché par deux clients invités de la même mission
    Et le premier client l’a validé
    Quand le second envoie à son tour une décision
    Alors sa décision est refusée et n’est pas ajoutée à l’historique
    Et l’auteur, la date et la décision enregistrée lui sont indiqués
    Et le motif qu’il avait éventuellement saisi reste affiché
```

### US5 — Demander une révision motivée (#32)

> En tant que client invité, je veux demander la révision d’un livrable avec un motif, afin d’expliquer les corrections attendues.

```gherkin
# language: fr
Fonctionnalité: Demande de révision d’un livrable

  Scénario: Demander une révision avec un motif
    Étant donné un livrable au statut « À valider »
    Et un client invité autorisé sur sa mission
    Quand le client demande une révision avec un motif non vide
    Alors le livrable passe au statut « À réviser »
    Et le motif, son auteur et sa date sont ajoutés à l’historique
    Et l’équipe autorisée reçoit la mise à jour en temps réel

  Scénario: Refuser une demande de révision sans motif
    Étant donné un livrable au statut « À valider »
    Et un client invité autorisé sur sa mission
    Quand le client demande une révision sans motif
    Alors la demande est refusée
    Et le statut du livrable reste inchangé
    Et aucun événement de révision n’est ajouté à l’historique

  Scénario: Conserver le motif quand la session expire
    Étant donné un client invité qui a saisi un motif de révision
    Et une session expirée
    Quand il envoie sa demande
    Alors la demande n’est pas enregistrée et une reconnexion lui est proposée sur place
    Et son motif est conservé après sa reconnexion
    Et la demande n’est envoyée que s’il l’envoie de nouveau
```

### US6 — Personnaliser l’apparence de l’organisation (#47)

> En tant qu’administrateur, je veux appliquer le logo et les couleurs de mon organisation à l’espace interne et au portail client, afin que mes clients reconnaissent mon entreprise et non l’outil.

```gherkin
# language: fr
Fonctionnalité: Personnalisation de l’apparence d’une organisation

  Scénario: Appliquer le logo et la couleur principale
    Étant donné un administrateur authentifié
    Quand il enregistre un logo PNG d’au plus 256 Kio et une couleur principale au format « #RRGGBB »
    Alors le thème est enregistré pour son organisation
    Et un client invité de cette organisation voit ce logo et cette couleur dans son portail
    Et une modification de l’apparence est ajoutée au journal d’audit

  Scénario: Préserver le contraste d’une couleur trop claire
    Étant donné une organisation dont la couleur principale offre un contraste inférieur à 4,5:1 avec le blanc
    Quand un utilisateur affiche un bouton principal
    Alors la couleur du bouton est assombrie jusqu’à un contraste d’au moins 4,5:1
    Et la couleur enregistrée reste celle choisie par l’administrateur

  Scénario: Refuser un logo non conforme
    Étant donné un administrateur authentifié
    Quand il envoie un logo au format SVG ou de plus de 256 Kio
    Alors l’enregistrement est refusé
    Et le thème existant reste inchangé

  Scénario: Refuser la modification à un rôle non administrateur
    Étant donné un chef de projet authentifié
    Quand il tente de modifier l’apparence de son organisation
    Alors la modification est refusée
    Et le thème existant reste inchangé
```

### US7 — Activer ou désactiver un module (#49)

> En tant qu’administrateur, je veux choisir les modules disponibles pour mon organisation, afin de ne proposer à mon équipe et à mes clients que les fonctionnalités que nous utilisons.

```gherkin
# language: fr
Fonctionnalité: Activation des modules d’une organisation

  Scénario: Désactiver un module sans perdre ses données
    Étant donné un administrateur authentifié
    Et le module Missions activé avec des missions existantes
    Quand il désactive le module Missions et confirme
    Alors l’accès au module disparaît de la navigation de l’équipe et du portail client
    Et les missions existantes sont conservées
    Et le changement est ajouté au journal d’audit

  Scénario: Réactiver un module
    Étant donné le module Missions désactivé
    Quand l’administrateur le réactive
    Alors les missions existantes sont de nouveau accessibles selon les droits habituels

  Scénario: Refuser l’accès à un module désactivé
    Étant donné le module Missions désactivé
    Quand un utilisateur de l’organisation appelle l’API du module Missions
    Alors la requête est refusée
    Et aucune donnée du module n’est renvoyée

  Scénario: Refuser l’activation à un rôle non administrateur
    Étant donné un chef de projet authentifié
    Quand il tente de modifier l’activation d’un module
    Alors la modification est refusée
```

### US8 — Soumettre un livrable à validation (#50)

> En tant que chef de projet, je veux soumettre un livrable à validation, afin que le client puisse décider.

```gherkin
# language: fr
Fonctionnalité: Soumission d’un livrable à validation

  Scénario: Soumettre un livrable prêt
    Étant donné un livrable au statut « Brouillon », « En préparation » ou « À réviser »
    Et un chef de projet autorisé sur sa mission
    Quand il soumet ce livrable à validation
    Alors le livrable passe au statut « À valider »
    Et le changement est ajouté à l’historique avec son auteur et sa date
    Et le client invité de la mission voit le livrable en attente de décision

  Scénario: Demander une confirmation avant la soumission
    Étant donné un livrable dont toutes les tâches sont terminées
    Quand le chef de projet choisit de le soumettre
    Alors une confirmation lui est demandée
    Et le statut du livrable reste inchangé tant qu’il n’a pas confirmé

  Scénario: Avertir quand des tâches restent ouvertes
    Étant donné un livrable dont au moins une tâche n’est pas terminée
    Quand le chef de projet choisit de le soumettre
    Alors un avertissement indique le nombre de tâches ouvertes et leur nom
    Et il peut annuler ou soumettre quand même

  Scénario: Refuser la soumission par un collaborateur
    Étant donné un collaborateur authentifié sur la mission
    Quand il tente de soumettre un livrable à validation
    Alors la soumission est refusée
    Et le statut du livrable reste inchangé

  Scénario: Refuser la soumission d’un livrable déjà soumis ou validé
    Étant donné un livrable au statut « À valider » ou « Validé »
    Quand le chef de projet tente de le soumettre
    Alors la soumission est refusée
    Et le statut du livrable reste inchangé
```

## 5. Règles transverses

```gherkin
# language: fr
Fonctionnalité: Cloisonnement des organisations

  Scénario: Isoler les données de deux organisations
    Étant donné deux utilisateurs authentifiés appartenant à des organisations différentes
    Quand chacun consulte ou modifie une ressource métier
    Alors chacun accède uniquement aux ressources de son organisation
    Et l’identifiant d’une ressource externe ne permet pas de contourner ce cloisonnement
```

```gherkin
# language: fr
Fonctionnalité: Traçabilité des décisions

  Scénario: Conserver une transition de statut
    Étant donné un utilisateur autorisé qui provoque un changement de statut
    Quand le changement est accepté
    Alors l’état précédent, le nouvel état, l’auteur et la date sont conservés
    Et l’historique existant n’est pas modifié
```

```gherkin
# language: fr
Fonctionnalité: États d’affichage des écrans

  Scénario: Guider la première utilisation
    Étant donné un chef de projet dont l’organisation n’a aucune mission
    Quand il ouvre la liste des missions
    Alors l’écran explique ce qu’est une mission et propose d’en créer une

  Scénario: Signaler des données qui ne sont plus à jour
    Étant donné une liste de missions déjà affichée
    Quand la connexion est interrompue
    Alors les dernières données restent lisibles avec leur heure
    Et une nouvelle tentative a lieu automatiquement ou à la demande

  Scénario: Signaler un chargement impossible
    Étant donné un écran dont aucune donnée n’a été reçue
    Quand le chargement échoue
    Alors un message l’indique et permet de réessayer
```

## 6. Exigences non fonctionnelles associées

- Les autorisations sont vérifiées par l’API pour chaque ressource.
- Une transaction garantit la cohérence entre décision, statut, progression et historique.
- Les mises à jour utiles sont diffusées en temps réel sans interrogation fréquente du serveur.
- Les listes sont paginées et ne renvoient que les données nécessaires au rôle courant.
- Les erreurs d’autorisation ne révèlent pas l’existence d’une ressource d’une autre organisation.
- Le parcours principal reste utilisable au clavier et vise la conformité RGAA 4.1.2.

## 7. Matrice de traçabilité

| User Story | Scénario principal | Cas d’erreur principal | Cas d’utilisation UML |
| --- | --- | --- | --- |
| US1 (#8) | Créer une mission comportant des livrables et y rattacher des personnes | Mission sans livrable ou contact d’un autre client | Créer une mission et définir ses livrables |
| US2 (#6) | Modifier le statut d’une tâche autorisée | Tâche non autorisée | Mettre à jour une tâche interne |
| US3 (#16) | Consulter une mission autorisée | Mission non rattachée | Consulter l’avancement client |
| US4 (#11) | Valider un livrable en attente | Statut incompatible | Valider un livrable |
| US5 (#32) | Demander une révision avec un motif | Motif absent | Demander une révision motivée |
| US6 (#47) | Appliquer le logo et la couleur principale | Logo non conforme ou rôle non administrateur | Personnaliser l’apparence de l’organisation |
| US7 (#49) | Désactiver un module sans perdre ses données | Rôle non administrateur ou module désactivé | Activer ou désactiver un module |
| US8 (#50) | Soumettre un livrable prêt | Rôle collaborateur ou livrable déjà soumis | Soumettre un livrable à validation |
