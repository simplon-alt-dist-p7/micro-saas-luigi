# Modèle de données — Cockpit

| Information | Valeur |
| --- | --- |
| Version | 0.3 |
| Date | 15 décembre 2026 |
| SGBD cible | PostgreSQL |
| Périmètre | Ensemble des fonctionnalités prévues pour la V1 |

## 1. Livrables

- [MCD](diagrams/mcd.png), [source Draw.io](diagrams/mcd.drawio) et [source de contrôle Mocodo](diagrams/mcd.mcd) ;
- [MLD](diagrams/mld.png), [source Draw.io](diagrams/mld.drawio), [relations détaillées](diagrams/mld.md) et [source de contrôle Mocodo](diagrams/mld.mcd) ;
- [MPD](diagrams/mpd.png), [source Draw.io](diagrams/mpd.drawio), [source de contrôle Mocodo](diagrams/mpd.mcd) et [DDL PostgreSQL](database/schema.sql) ;
- [dictionnaire de données](data-dictionary.md).

## 2. Couverture fonctionnelle

| Fonction de la V1 | Entités ou relations principales |
| --- | --- |
| Organisations et comptes authentifiés | organization, user_account, organization_membership, session |
| Modules activés par organisation | organization_module |
| Apparence propre à chaque organisation | organization (brand_color, accent_color, nav_style, logo_type, logo_data) |
| Rôles et rattachement client | organization_membership, client, represents |
| Clients et missions | client, mission |
| Autorisations par mission | mission_access |
| Kanban interne | task, task_status_change |
| Livrables et références externes | deliverable |
| Validation ou demande de révision | deliverable_status_change |
| Progression de la mission | calcul depuis les livrables validés |
| Historique et traçabilité | task_status_change, deliverable_status_change, audit_event |
| Cloisonnement des organisations | organization_id et clés étrangères composites dans le MPD |

Le modèle couvre toute la V1 définie dans le PRD. Il n’ajoute aucune table pour la comptabilité, le CRM, les ressources humaines, l’édition collaborative, les champs personnalisés avancés ou l’IA, qui restent hors périmètre.

## 3. Conventions de nommage

- Le MCD utilise des noms conceptuels singuliers en anglais, écrits en capitales dans `diagrams/mcd.mcd` et en minuscules dans ce document.
- Le MLD et le MPD utilisent des noms de tables pluriels en anglais et en snake_case.
- Les clés primaires suivent la forme nom_singulier_id.
- Les clés étrangères reprennent exactement le nom de la clé référencée, sauf lorsqu’un rôle doit être précisé, comme actor_membership_id ou assignee_membership_id.
- Les dates techniques se terminent par _at ; les dates civiles se terminent par _date.
- Les contraintes et index suivent la forme table_colonnes_type.

Dans le MLD et le MPD, chaque clé étrangère indique explicitement sa table cible. Les pattes d’oie sont réservées aux relations structurantes afin de préserver la lisibilité ; le tableau des références du MLD et le DDL restent les sources exhaustives pour les couples complets.

## 4. Décisions structurantes

### Identifiants

Les clés primaires utilisent bigint generated always as identity. Cockpit fonctionne sur une base PostgreSQL unique par installation ; des identifiants séquentiels offrent donc une indexation compacte sans introduire d’extension supplémentaire. Les autorisations ne reposent jamais sur le caractère devinable ou non d’un identifiant.

### Cloisonnement

Les tables métier portent organization_id dans le MPD. Les clés étrangères composites empêchent une tâche, un livrable ou un accès d’être relié à une ressource d’une autre organisation. Les politiques Row-Level Security utilisent l’organisation placée dans le contexte de la transaction par l’API. Lors de la connexion initiale, avant que le contexte d’organisation ne soit connu, la résolution de l’adhésion passe exclusivement par la fonction dédiée `app_private.resolve_login_membership`.

### Accès aux missions

mission_accesses associe une adhésion d’organisation à une mission. Le rôle de l’adhésion détermine ensuite la vue autorisée : données internes pour l’équipe, vue limitée pour le client invité.

### Progression

La progression n’est pas persistée. Elle correspond au nombre de livrables validés divisé par le nombre total de livrables prévus. Ce calcul évite qu’une valeur stockée diverge de l’état réel.

### Modules de l’organisation

Cockpit est un espace de travail modulaire. Le catalogue des modules (clé, nom, icône, routes, permissions) est défini dans le code et versionné avec lui ; la base ne conserve que l’état d’activation par organisation dans `organization_modules`, dont la clé primaire est le couple `(organization_id, module_key)`.

- La V1 ne connaît qu’un module, `missions`, activé par défaut à la création de l’organisation. Chaque nouveau module étend la contrainte `CHECK` de `module_key` par une migration.
- Désactiver un module ne supprime aucune donnée : les tables du module restent intactes et redeviennent accessibles à la réactivation.
- Les données propres à un module (missions, tâches, livrables) restent rattachées à l’organisation, et non à l’activation, ce qui évite toute cascade de suppression.
- La politique RLS de cloisonnement s’applique comme pour les autres tables. La modification est réservée au rôle `admin` par l’API et donne lieu à un événement d’audit.

### Thème d’organisation

Chaque organisation peut personnaliser l’apparence de son espace et du portail de ses clients : logo, couleur principale, couleur d’accent et style de navigation (`light` ou `brand`). Ces attributs restent dans `organizations`, car ils dépendent uniquement de l’organisation et ne justifient pas une entité distincte en troisième forme normale.

- Les couleurs sont stockées telles que choisies, au format `#RRGGBB`. La version assombrie qui garantit un contraste de 4,5:1 avec le blanc est calculée à l’affichage et n’est pas persistée, selon le même principe que la progression.
- Le logo est stocké en base (`bytea`, 256 Kio au maximum) afin d’être couvert par les sauvegardes PostgreSQL et par le cloisonnement RLS, sans dépendre d’un service de stockage externe. Seuls les formats PNG et WebP sont acceptés : le SVG est exclu car il peut embarquer du code exécutable.
- Les couleurs des statuts de livrables ne sont pas personnalisables, pour que leur signification reste identique d’une organisation à l’autre.
- La politique RLS existante permet au client invité de lire le thème de l’organisation qui l’a invité. La modification est réservée au rôle `admin` par l’API et donne lieu à un événement d’audit.

### Historique

Les changements de statut possèdent leur propre relation avec l’ancien état, le nouvel état, l’auteur et la date. Une demande de révision exige un motif non vide. Les politiques RLS des historiques autorisent la lecture et l’ajout, mais pas leur modification ni leur suppression par le rôle applicatif courant.

Un événement d’audit appartient toujours à une organisation. Son acteur est facultatif afin de représenter aussi les événements automatiques produits par le système.

## 5. Valeurs contrôlées

| Attribut | Valeurs |
| --- | --- |
| organization_memberships.role | admin, project_manager, collaborator, client_guest |
| organizations.nav_style | light, brand |
| organizations.logo_type | image/png, image/webp |
| organization_modules.module_key | missions |
| missions.status | draft, active, completed, archived |
| tasks.status | backlog, todo, in_progress, done |
| deliverables.status | draft, in_progress, to_validate, validated, to_revise |

Les libellés techniques restent en anglais dans la base. L’interface fournit leur traduction française.

## 6. Régénération des diagrammes

Les livrables visuels sont produits avec Draw.io Desktop afin de maîtriser leur organisation et le routage des relations.

```bash
drawio --export --theme light --border 20 --width 3000 --format png --output docs/diagrams/mcd.png docs/diagrams/mcd.drawio
drawio --export --theme light --border 20 --width 3000 --format png --output docs/diagrams/mld.png docs/diagrams/mld.drawio
drawio --export --theme light --border 20 --width 3000 --format png --output docs/diagrams/mpd.png docs/diagrams/mpd.drawio
```

Les sources Mocodo 4.3.3 sont conservées comme contrôle textuel et peuvent être validées dans un dossier temporaire sans remplacer les exports Draw.io.

```bash
mkdir -p /tmp/cockpit-mocodo/{mcd,mld,mpd}
mocodo --input docs/diagrams/mcd.mcd --output_dir /tmp/cockpit-mocodo/mcd --detect_overlaps
mocodo --input docs/diagrams/mld.mcd --output_dir /tmp/cockpit-mocodo/mld --detect_overlaps
mocodo --input docs/diagrams/mpd.mcd --output_dir /tmp/cockpit-mocodo/mpd --detect_overlaps
```
