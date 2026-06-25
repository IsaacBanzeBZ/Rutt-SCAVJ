# DATA_DICTIONARY.md — Dictionnaire de Données

> **Projet :** SCVAJ — Système Centralisé de Vérification des Antécédents Judiciaires
> **Auteure :** Ruth
> **Version :** 1.0.0
> **SGBD :** MySQL 8.x | **ORM :** Laravel Eloquent

---

## Table des matières

1. [Vue d'ensemble du modèle de données](#1-vue-densemble-du-modèle-de-données)
2. [Table : roles](#2-table--roles)
3. [Table : utilisateurs](#3-table--utilisateurs)
4. [Table : utilisateur_role](#4-table--utilisateur_role)
5. [Table : citoyens](#5-table--citoyens)
6. [Table : dossiers_judiciaires](#6-table--dossiers_judiciaires)
7. [Table : condamnations](#7-table--condamnations)
8. [Table : verifications](#8-table--verifications)
9. [Table : rapports](#9-table--rapports)
10. [Table : historiques](#10-table--historiques)
11. [Récapitulatif des relations](#11-récapitulatif-des-relations)
12. [Index et performance](#12-index-et-performance)
13. [Règles de validation globales](#13-règles-de-validation-globales)

---

## 1. Vue d'ensemble du modèle de données

### 1.1 Diagramme des entités (textuel)

```
roles (1) ──────────────────── (*) utilisateur_role (*) ──────────────────── (1) utilisateurs
                                                                                      │
                                                                    ┌─────────────────┤
                                                                    │                 │
                                                              verifications (*)   historiques (*)
                                                                    │
                                                              rapports (0..1)

citoyens (1) ──── (*) dossiers_judiciaires (1) ──── (*) condamnations
     │
     └──── (*) verifications
```

### 1.2 Conventions de nommage

| Convention | Règle |
|---|---|
| Noms de tables | Pluriel, snake_case, en français |
| Noms de colonnes | snake_case, en français |
| Clés primaires | `id` (BIGINT UNSIGNED AUTO_INCREMENT) |
| Clés étrangères | `{table_singulier}_id` |
| Timestamps | `created_at`, `updated_at` (gérés par Eloquent) |
| Soft delete | `deleted_at` (où applicable) |
| Booléens | Préfixe `is_` ou `est_` |

---

## 2. Table : `roles`

**Description :** Définit les rôles disponibles dans le système. Chaque rôle détermine le niveau d'accès aux fonctionnalités.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant unique du rôle |
| `nom_role` | VARCHAR(50) | NON | — | UNIQUE, NOT NULL | Nom du rôle (ex: `administrateur`, `agent_judiciaire`, `magistrat`, `entreprise`) |
| `description` | TEXT | OUI | NULL | — | Description des permissions associées |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date de création (Eloquent) |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de mise à jour (Eloquent) |

### Valeurs initiales (Seeders)

| id | nom_role | description |
|---|---|---|
| 1 | `administrateur` | Accès complet à toutes les fonctionnalités du système |
| 2 | `agent_judiciaire` | Enregistrement et gestion des dossiers judiciaires |
| 3 | `magistrat` | Consultation et génération de rapports judiciaires |
| 4 | `entreprise` | Vérification d'antécédents pour le recrutement |

### Relations

| Type | Table liée | Via |
|---|---|---|
| hasMany | `utilisateur_role` | `role_id` |
| belongsToMany | `utilisateurs` | `utilisateur_role` |

### Règles de validation

- `nom_role` : requis, chaîne, max 50 caractères, unique, in:`administrateur,agent_judiciaire,magistrat,entreprise`

---

## 3. Table : `utilisateurs`

**Description :** Comptes des utilisateurs autorisés à accéder au système. Gérés exclusivement par l'Administrateur.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant unique |
| `nom` | VARCHAR(100) | NON | — | NOT NULL | Nom de famille |
| `prenom` | VARCHAR(100) | NON | — | NOT NULL | Prénom(s) |
| `email` | VARCHAR(191) | NON | — | UNIQUE, NOT NULL | Adresse email (identifiant de connexion) |
| `mot_de_passe` | VARCHAR(255) | NON | — | NOT NULL | Mot de passe haché (bcrypt) |
| `telephone` | VARCHAR(20) | OUI | NULL | — | Numéro de téléphone professionnel |
| `institution` | VARCHAR(150) | OUI | NULL | — | Institution d'appartenance |
| `statut` | TINYINT(1) | NON | 1 | NOT NULL | 1=Actif, 0=Désactivé |
| `role_id` | BIGINT UNSIGNED | NON | — | FK → roles.id | Rôle de l'utilisateur |
| `derniere_connexion` | TIMESTAMP | OUI | NULL | — | Horodatage dernière connexion réussie |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date de création |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de mise à jour |
| `deleted_at` | TIMESTAMP | OUI | NULL | — | Soft delete (SoftDeletes Eloquent) |

### Relations

| Type | Table liée | Via |
|---|---|---|
| belongsTo | `roles` | `role_id` |
| hasMany | `verifications` | `utilisateur_id` |
| hasMany | `historiques` | `utilisateur_id` |
| hasMany | `personal_access_tokens` | `tokenable_id` (Sanctum) |

### Règles de validation

- `nom` : requis, chaîne, max 100 caractères
- `prenom` : requis, chaîne, max 100 caractères
- `email` : requis, format email valide, unique dans `utilisateurs`
- `mot_de_passe` : requis, min 8 caractères, doit contenir majuscule + chiffre
- `telephone` : optionnel, format E.164 recommandé
- `role_id` : requis, doit exister dans `roles.id`
- `statut` : requis, in: 0,1

### Règles métier

- Un compte désactivé (`statut = 0`) ne peut pas s'authentifier
- La suppression est logique (soft delete) — les données sont conservées pour l'audit
- Le mot de passe ne doit jamais être stocké en clair

---

## 4. Table : `utilisateur_role`

> ⚠️ **Note architecturale :** Le document source utilise une relation directe `utilisateur → role_id`. Pour permettre l'évolution vers un système multi-rôles, une table pivot est recommandée. En version MVP, `role_id` direct sur `utilisateurs` est suffisant. Cette table est prévue pour la V2.

**Description :** Table pivot pour l'association multiple utilisateur-rôle (V2).

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant |
| `utilisateur_id` | BIGINT UNSIGNED | NON | — | FK → utilisateurs.id | Référence utilisateur |
| `role_id` | BIGINT UNSIGNED | NON | — | FK → roles.id | Référence rôle |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date d'assignation |

---

## 5. Table : `citoyens`

**Description :** Registre centralisé des citoyens dont les informations judiciaires sont gérées par le système.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant interne |
| `numero_national` | VARCHAR(20) | NON | — | UNIQUE, NOT NULL | Numéro d'identification national (NIN) — identifiant unique citoyen |
| `nom` | VARCHAR(100) | NON | — | NOT NULL | Nom de famille |
| `postnom` | VARCHAR(100) | OUI | NULL | — | Postnom (spécificité nominale RDC) |
| `prenom` | VARCHAR(100) | NON | — | NOT NULL | Prénom(s) |
| `sexe` | ENUM('M','F') | NON | — | NOT NULL | Sexe biologique |
| `date_naissance` | DATE | NON | — | NOT NULL | Date de naissance |
| `lieu_naissance` | VARCHAR(150) | NON | — | NOT NULL | Lieu de naissance (ville, province) |
| `adresse` | VARCHAR(255) | OUI | NULL | — | Adresse de résidence actuelle |
| `province` | VARCHAR(100) | OUI | NULL | — | Province de résidence |
| `nationalite` | VARCHAR(50) | NON | `Congolaise` | NOT NULL | Nationalité |
| `photo_path` | VARCHAR(255) | OUI | NULL | — | Chemin vers photo d'identité (stockage local) |
| `est_mineur` | TINYINT(1) | NON | 0 | NOT NULL | Calculé : 1 si < 18 ans à la date du jour |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date d'enregistrement dans le système |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de dernière mise à jour |

### Relations

| Type | Table liée | Via |
|---|---|---|
| hasMany | `dossiers_judiciaires` | `citoyen_id` |
| hasMany | `verifications` | `citoyen_id` |

### Règles de validation

- `numero_national` : requis, chaîne, max 20, unique, alphanumérique
- `nom` : requis, chaîne, max 100, regex: `[A-Za-zÀ-ÿ\s\-']`
- `postnom` : optionnel, chaîne, max 100
- `prenom` : requis, chaîne, max 100
- `sexe` : requis, in:`M,F`
- `date_naissance` : requis, format date, antérieure à aujourd'hui, max 120 ans
- `lieu_naissance` : requis, chaîne, max 150
- `nationalite` : requis, chaîne, max 50

### Règles métier

- `numero_national` est l'identifiant d'unicité — aucun doublon autorisé
- `est_mineur` est recalculé automatiquement à chaque consultation
- Un citoyen mineur déclenche des restrictions d'accès supplémentaires
- La recherche doit supporter les noms avec accents et caractères spéciaux

---

## 6. Table : `dossiers_judiciaires`

**Description :** Dossier judiciaire d'un citoyen créé lors d'une mise en cause judiciaire. Un citoyen peut avoir plusieurs dossiers (multi-juridictions, multi-affaires).

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant interne |
| `numero_dossier` | VARCHAR(30) | NON | — | UNIQUE, NOT NULL | Référence du dossier (ex: DJ-2025-KIN-00412) |
| `citoyen_id` | BIGINT UNSIGNED | NON | — | FK → citoyens.id | Citoyen concerné |
| `juridiction` | VARCHAR(150) | NON | — | NOT NULL | Tribunal ou parquet d'origine |
| `province` | VARCHAR(100) | NON | — | NOT NULL | Province judiciaire |
| `date_creation` | DATE | NON | — | NOT NULL | Date d'ouverture du dossier |
| `date_cloture` | DATE | OUI | NULL | — | Date de clôture (NULL si ouvert) |
| `statut` | ENUM('ouvert','clos','archive') | NON | `ouvert` | NOT NULL | Statut du dossier |
| `type_affaire` | VARCHAR(100) | OUI | NULL | — | Catégorie de l'affaire (ex: Vol, Homicide, Fraude) |
| `observations` | TEXT | OUI | NULL | — | Notes internes (visibles agents/magistrats) |
| `cree_par` | BIGINT UNSIGNED | NON | — | FK → utilisateurs.id | Agent ayant créé le dossier |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date de création en BDD |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de mise à jour |

### Relations

| Type | Table liée | Via |
|---|---|---|
| belongsTo | `citoyens` | `citoyen_id` |
| hasMany | `condamnations` | `dossier_id` |
| belongsTo | `utilisateurs` | `cree_par` |

### Règles de validation

- `numero_dossier` : requis, unique, format: `DJ-YYYY-{PROV}-{NNNNN}`
- `citoyen_id` : requis, doit exister dans `citoyens.id`
- `juridiction` : requis, chaîne, max 150
- `date_creation` : requis, format date, ≤ date du jour
- `date_cloture` : optionnel, format date, doit être ≥ `date_creation`
- `statut` : requis, in:`ouvert,clos,archive`

### Règles métier

- Un dossier ne peut être supprimé que par un Administrateur (soft delete)
- Un dossier `clos` ou `archivé` ne peut plus recevoir de nouvelles condamnations
- Le `numero_dossier` est généré automatiquement par le système lors de la création

---

## 7. Table : `condamnations`

**Description :** Enregistre les décisions judiciaires de condamnation liées à un dossier judiciaire. C'est la donnée centrale pour la vérification des antécédents.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant interne |
| `dossier_id` | BIGINT UNSIGNED | NON | — | FK → dossiers_judiciaires.id | Dossier judiciaire associé |
| `infraction` | VARCHAR(200) | NON | — | NOT NULL | Qualification juridique de l'infraction |
| `articles_vises` | VARCHAR(255) | OUI | NULL | — | Articles du code pénal visés |
| `peine` | VARCHAR(200) | NON | — | NOT NULL | Description de la peine prononcée |
| `duree_peine` | VARCHAR(100) | OUI | NULL | — | Durée de la peine (ex: "5 ans", "Perpétuité") |
| `amende` | DECIMAL(15,2) | OUI | NULL | — | Montant de l'amende en CDF |
| `tribunal` | VARCHAR(150) | NON | — | NOT NULL | Tribunal ayant prononcé la condamnation |
| `date_condamnation` | DATE | NON | — | NOT NULL | Date du jugement |
| `date_fin_peine` | DATE | OUI | NULL | — | Date de fin de peine (si applicable) |
| `est_definitive` | TINYINT(1) | NON | 0 | NOT NULL | 1 si jugement définitif (non susceptible d'appel) |
| `observations` | TEXT | OUI | NULL | — | Informations complémentaires |
| `cree_par` | BIGINT UNSIGNED | NON | — | FK → utilisateurs.id | Agent ayant saisi la condamnation |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date de saisie |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de modification |

### Relations

| Type | Table liée | Via |
|---|---|---|
| belongsTo | `dossiers_judiciaires` | `dossier_id` |
| belongsTo | `utilisateurs` | `cree_par` |

### Règles de validation

- `dossier_id` : requis, doit exister dans `dossiers_judiciaires.id`, dossier doit être `ouvert`
- `infraction` : requis, chaîne, max 200
- `peine` : requis, chaîne, max 200
- `tribunal` : requis, chaîne, max 150
- `date_condamnation` : requis, format date, ≤ date du jour
- `date_fin_peine` : optionnel, format date, doit être ≥ `date_condamnation`
- `amende` : optionnel, numérique, ≥ 0

### Règles métier

- Une condamnation ne peut être modifiée qu'avec une justification enregistrée dans l'historique
- Une condamnation ne peut pas être supprimée — uniquement archivée
- `est_definitive = 1` bloque toute modification ultérieure

---

## 8. Table : `verifications`

**Description :** Enregistre chaque opération de vérification d'antécédents effectuée par un utilisateur autorisé. Garantit la traçabilité totale.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant interne |
| `reference` | VARCHAR(30) | NON | — | UNIQUE, NOT NULL | Référence unique (ex: VRF-2025-00891) |
| `citoyen_id` | BIGINT UNSIGNED | NON | — | FK → citoyens.id | Citoyen vérifié |
| `utilisateur_id` | BIGINT UNSIGNED | NON | — | FK → utilisateurs.id | Utilisateur ayant effectué la vérification |
| `date_verification` | TIMESTAMP | NON | CURRENT_TIMESTAMP | NOT NULL | Horodatage de la vérification |
| `resultat` | ENUM('vierge','condamne') | NON | — | NOT NULL | Résultat synthétique |
| `nombre_condamnations` | INT UNSIGNED | NON | 0 | NOT NULL | Nombre de condamnations trouvées |
| `motif` | VARCHAR(255) | OUI | NULL | — | Motif de la vérification (recrutement, enquête, etc.) |
| `ip_origine` | VARCHAR(45) | OUI | NULL | — | Adresse IP de la requête |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date de création |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de mise à jour |

### Relations

| Type | Table liée | Via |
|---|---|---|
| belongsTo | `citoyens` | `citoyen_id` |
| belongsTo | `utilisateurs` | `utilisateur_id` |
| hasOne | `rapports` | `verification_id` |

### Règles de validation

- `citoyen_id` : requis, doit exister dans `citoyens.id`
- `utilisateur_id` : requis, doit exister dans `utilisateurs.id`
- `resultat` : requis, in:`vierge,condamne`
- `motif` : optionnel, chaîne, max 255

### Règles métier

- Une vérification est **immuable** après création (READ-ONLY)
- La référence est générée automatiquement
- L'IP d'origine est capturée automatiquement pour audit

---

## 9. Table : `rapports`

**Description :** Rapports générés à partir d'une vérification. Un seul rapport peut être généré par vérification.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant interne |
| `verification_id` | BIGINT UNSIGNED | NON | — | FK → verifications.id, UNIQUE | Vérification source |
| `reference_rapport` | VARCHAR(30) | NON | — | UNIQUE, NOT NULL | Référence (ex: RPT-2025-00134) |
| `type_rapport` | ENUM('standard','confidentiel','simplifie') | NON | `standard` | NOT NULL | Niveau de détail du rapport |
| `date_generation` | TIMESTAMP | NON | CURRENT_TIMESTAMP | NOT NULL | Horodatage de génération |
| `genere_par` | BIGINT UNSIGNED | NON | — | FK → utilisateurs.id | Utilisateur ayant demandé le rapport |
| `fichier_path` | VARCHAR(255) | OUI | NULL | — | Chemin vers le fichier PDF généré |
| `contenu_json` | JSON | OUI | NULL | — | Données structurées du rapport (snapshot) |
| `est_telecharge` | TINYINT(1) | NON | 0 | NOT NULL | 1 si le fichier a déjà été téléchargé |
| `created_at` | TIMESTAMP | OUI | NULL | — | Date de création |
| `updated_at` | TIMESTAMP | OUI | NULL | — | Date de mise à jour |

### Relations

| Type | Table liée | Via |
|---|---|---|
| belongsTo | `verifications` | `verification_id` |
| belongsTo | `utilisateurs` | `genere_par` |

### Règles de validation

- `verification_id` : requis, unique, doit exister dans `verifications.id`
- `type_rapport` : requis, in:`standard,confidentiel,simplifie`
- `genere_par` : requis, doit exister dans `utilisateurs.id`

### Règles métier

- Un seul rapport par vérification (contrainte UNIQUE sur `verification_id`)
- Le contenu JSON est un snapshot figé des données au moment de la génération
- Les fichiers PDF sont stockés dans `storage/app/rapports/` avec accès protégé

---

## 10. Table : `historiques`

**Description :** Journal d'audit immuable de toutes les actions effectuées dans le système. Aucune donnée ne peut être modifiée ou supprimée dans cette table.

### Attributs

| Colonne | Type | Nullable | Défaut | Contraintes | Description |
|---|---|---|---|---|---|
| `id` | BIGINT UNSIGNED | NON | AUTO_INCREMENT | PK | Identifiant |
| `utilisateur_id` | BIGINT UNSIGNED | OUI | NULL | FK → utilisateurs.id | Utilisateur ayant effectué l'action (NULL si système) |
| `action` | VARCHAR(100) | NON | — | NOT NULL | Type d'action (ex: `CREATION_CITOYEN`, `VERIFICATION`, `LOGIN`) |
| `module` | VARCHAR(50) | NON | — | NOT NULL | Module concerné (ex: `citoyens`, `verifications`, `auth`) |
| `entite_type` | VARCHAR(100) | OUI | NULL | — | Classe de l'entité affectée (ex: `Citoyen`, `DossierJudiciaire`) |
| `entite_id` | BIGINT UNSIGNED | OUI | NULL | — | ID de l'entité affectée |
| `description` | TEXT | NON | — | NOT NULL | Description lisible de l'action |
| `donnees_avant` | JSON | OUI | NULL | — | État de la donnée avant modification |
| `donnees_apres` | JSON | OUI | NULL | — | État de la donnée après modification |
| `ip_adresse` | VARCHAR(45) | OUI | NULL | — | IP de la requête |
| `user_agent` | VARCHAR(500) | OUI | NULL | — | Navigateur/Client utilisé |
| `date_action` | TIMESTAMP | NON | CURRENT_TIMESTAMP | NOT NULL | Horodatage précis de l'action |

> **⚠️ CONTRAINTE ABSOLUE :** Aucun `UPDATE` ni `DELETE` n'est autorisé sur cette table. Elle est en mode `INSERT ONLY`. Les droits MySQL doivent être restreints en conséquence.

### Actions référencées

| Code action | Description |
|---|---|
| `LOGIN_SUCCESS` | Connexion réussie |
| `LOGIN_FAILED` | Échec de connexion |
| `LOGOUT` | Déconnexion |
| `CREATE_USER` | Création d'un compte utilisateur |
| `UPDATE_USER` | Modification d'un compte |
| `DISABLE_USER` | Désactivation d'un compte |
| `CREATE_CITOYEN` | Enregistrement d'un citoyen |
| `UPDATE_CITOYEN` | Modification des données d'un citoyen |
| `CREATE_DOSSIER` | Création d'un dossier judiciaire |
| `UPDATE_DOSSIER` | Modification d'un dossier |
| `CREATE_CONDAMNATION` | Enregistrement d'une condamnation |
| `UPDATE_CONDAMNATION` | Modification d'une condamnation |
| `VERIFICATION` | Vérification d'antécédents effectuée |
| `GENERATE_RAPPORT` | Génération d'un rapport |
| `DOWNLOAD_RAPPORT` | Téléchargement d'un rapport |
| `API_ACCESS` | Accès via API externe |

---

## 11. Récapitulatif des relations

| Table source | Relation | Table cible | Clé étrangère | Cardinalité |
|---|---|---|---|---|
| `utilisateurs` | belongsTo | `roles` | `role_id` | N:1 |
| `utilisateurs` | hasMany | `verifications` | `utilisateur_id` | 1:N |
| `utilisateurs` | hasMany | `historiques` | `utilisateur_id` | 1:N |
| `citoyens` | hasMany | `dossiers_judiciaires` | `citoyen_id` | 1:N |
| `citoyens` | hasMany | `verifications` | `citoyen_id` | 1:N |
| `dossiers_judiciaires` | belongsTo | `citoyens` | `citoyen_id` | N:1 |
| `dossiers_judiciaires` | hasMany | `condamnations` | `dossier_id` | 1:N |
| `condamnations` | belongsTo | `dossiers_judiciaires` | `dossier_id` | N:1 |
| `verifications` | belongsTo | `citoyens` | `citoyen_id` | N:1 |
| `verifications` | belongsTo | `utilisateurs` | `utilisateur_id` | N:1 |
| `verifications` | hasOne | `rapports` | `verification_id` | 1:0..1 |
| `rapports` | belongsTo | `verifications` | `verification_id` | N:1 |

---

## 12. Index et performance

```sql
-- Table citoyens
CREATE INDEX idx_citoyens_numero_national ON citoyens(numero_national);
CREATE INDEX idx_citoyens_nom_prenom ON citoyens(nom, prenom);
CREATE INDEX idx_citoyens_date_naissance ON citoyens(date_naissance);

-- Table dossiers_judiciaires
CREATE INDEX idx_dossiers_citoyen ON dossiers_judiciaires(citoyen_id);
CREATE INDEX idx_dossiers_numero ON dossiers_judiciaires(numero_dossier);
CREATE INDEX idx_dossiers_statut ON dossiers_judiciaires(statut);

-- Table condamnations
CREATE INDEX idx_condamnations_dossier ON condamnations(dossier_id);
CREATE INDEX idx_condamnations_date ON condamnations(date_condamnation);

-- Table verifications
CREATE INDEX idx_verifications_citoyen ON verifications(citoyen_id);
CREATE INDEX idx_verifications_utilisateur ON verifications(utilisateur_id);
CREATE INDEX idx_verifications_date ON verifications(date_verification);

-- Table historiques
CREATE INDEX idx_historiques_utilisateur ON historiques(utilisateur_id);
CREATE INDEX idx_historiques_action ON historiques(action);
CREATE INDEX idx_historiques_date ON historiques(date_action);
CREATE INDEX idx_historiques_entite ON historiques(entite_type, entite_id);
```

---

## 13. Règles de validation globales

### Formats de référence automatiques

| Entité | Format | Exemple |
|---|---|---|
| Dossier judiciaire | `DJ-{YYYY}-{PROVINCE}-{NNNNN}` | `DJ-2025-KIN-00412` |
| Vérification | `VRF-{YYYY}-{NNNNN}` | `VRF-2025-00891` |
| Rapport | `RPT-{YYYY}-{NNNNN}` | `RPT-2025-00134` |

### Règles de suppression (DELETE)

| Table | Suppression physique | Suppression logique |
|---|---|---|
| `roles` | Interdit | N/A |
| `utilisateurs` | Interdit | `deleted_at` (SoftDelete) |
| `citoyens` | Interdit | Jamais (données judiciaires) |
| `dossiers_judiciaires` | Interdit | Statut `archive` |
| `condamnations` | Interdit | Jamais (données probatoires) |
| `verifications` | Interdit | Jamais (audit trail) |
| `rapports` | Interdit (fichier peut être régénéré) | N/A |
| `historiques` | **STRICTEMENT INTERDIT** | N/A |

### Encodage et internationalisation

- Charset BDD : `utf8mb4` (support des caractères spéciaux, emojis)
- Collation : `utf8mb4_unicode_ci` (comparaisons insensibles à la casse et aux accents)
- Timezone serveur : `Africa/Lubumbashi` (UTC+2)
