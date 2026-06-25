# FEATURE_BACKLOG.md — Backlog Produit

> **Projet :** SCVAJ — Système Centralisé de Vérification des Antécédents Judiciaires
> **Auteure :** Ruth
> **Version :** 1.0.0
> **Méthode :** Priorisation MoSCoW (Must Have / Should Have / Could Have / Won't Have)

---

## Légende

| Statut | Signification |
|---|---|
| 🔴 À faire | Non commencé |
| 🟡 En cours | Développement actif |
| 🟢 Terminé | Implémenté et testé |
| ⚪ Reporté | Reporté à une version future |

| Priorité | Signification |
|---|---|
| P0 | Critique — Bloque le reste |
| P1 | Haute — MVP requis |
| P2 | Moyenne — V1 |
| P3 | Faible — V2 ou évolution |

---

## MVP — Version Minimale Viable

> **Objectif MVP :** Permettre à un agent judiciaire authentifié d'enregistrer un citoyen, créer un dossier, enregistrer une condamnation, et effectuer une vérification. L'administrateur peut gérer les comptes.

---

### F-001 — Authentification et Sécurité de base

| Champ | Valeur |
|---|---|
| **ID** | F-001 |
| **Nom** | Authentification sécurisée |
| **Priorité** | P0 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | Aucune |

**Description :**
Mise en place du système d'authentification complet : connexion par email/mot de passe, génération de token Sanctum, middleware de protection, déconnexion.

**Critères d'acceptation :**
- [ ] Un utilisateur peut se connecter avec email + mot de passe valides
- [ ] Un token Bearer est retourné après connexion réussie
- [ ] Un compte désactivé ne peut pas se connecter
- [ ] Après 5 tentatives échouées depuis la même IP, les tentatives sont bloquées pendant 15 minutes
- [ ] La déconnexion invalide le token
- [ ] Les mots de passe sont hachés en bcrypt
- [ ] Le token expire après 24h (web) / 30j (API)

---

### F-002 — Gestion des rôles et permissions

| Champ | Valeur |
|---|---|
| **ID** | F-002 |
| **Nom** | RBAC — Contrôle d'accès par rôle |
| **Priorité** | P0 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-001 |

**Description :**
Implémentation du système de rôles (Administrateur, Agent Judiciaire, Magistrat, Entreprise) avec middleware de vérification du rôle sur chaque route protégée.

**Critères d'acceptation :**
- [ ] 4 rôles sont définis et seedés en base de données
- [ ] Chaque route API est protégée par le rôle approprié
- [ ] Un accès non autorisé retourne HTTP 403 avec message explicite
- [ ] Le rôle de l'utilisateur est visible dans son profil
- [ ] Un Administrateur peut voir les ressources de tous les rôles

---

### F-003 — Gestion des utilisateurs (Admin)

| Champ | Valeur |
|---|---|
| **ID** | F-003 |
| **Nom** | CRUD Utilisateurs |
| **Priorité** | P0 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-001, F-002 |

**Description :**
L'Administrateur peut créer, consulter, modifier, désactiver et réactiver les comptes utilisateurs du système.

**Critères d'acceptation :**
- [ ] L'Admin peut créer un compte avec : nom, prénom, email, rôle, institution
- [ ] Le mot de passe initial est généré automatiquement et envoyé par notification
- [ ] L'Admin peut modifier le profil d'un utilisateur (sauf son propre rôle)
- [ ] L'Admin peut désactiver un compte (soft delete logique)
- [ ] Un compte désactivé est visuellement distingué dans la liste
- [ ] La liste des utilisateurs est paginée (25/page)
- [ ] La suppression physique est impossible

---

### F-004 — Enregistrement des citoyens

| Champ | Valeur |
|---|---|
| **ID** | F-004 |
| **Nom** | Gestion des citoyens |
| **Priorité** | P1 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-001, F-002 |

**Description :**
Les agents judiciaires peuvent enregistrer, consulter, modifier et rechercher des citoyens dans la base de données centralisée.

**Critères d'acceptation :**
- [ ] L'agent peut créer un citoyen avec tous les champs définis dans DATA_DICTIONARY.md
- [ ] Le `numero_national` est vérifié en unicité avant enregistrement
- [ ] Si le NIN existe déjà, une alerte est affichée (pas de doublon)
- [ ] Un identifiant interne est généré automatiquement
- [ ] La recherche fonctionne par : NIN, nom, prénom, date de naissance (combinaisons)
- [ ] La recherche supporte les noms avec accents et caractères spéciaux
- [ ] Les Entreprises n'ont pas accès à cette fonctionnalité
- [ ] L'action est enregistrée dans l'historique

---

### F-005 — Gestion des dossiers judiciaires

| Champ | Valeur |
|---|---|
| **ID** | F-005 |
| **Nom** | CRUD Dossiers judiciaires |
| **Priorité** | P1 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-004 |

**Description :**
Création et gestion des dossiers judiciaires associés à un citoyen enregistré.

**Critères d'acceptation :**
- [ ] Un dossier ne peut être créé que pour un citoyen existant
- [ ] Le `numero_dossier` est généré automatiquement au format `DJ-YYYY-{PROV}-{NNNNN}`
- [ ] Un dossier peut être `ouvert`, `clos` ou `archivé`
- [ ] Un dossier `clos` ne peut plus recevoir de condamnations
- [ ] La liste des dossiers d'un citoyen est accessible depuis sa fiche
- [ ] L'action est enregistrée dans l'historique

---

### F-006 — Enregistrement des condamnations

| Champ | Valeur |
|---|---|
| **ID** | F-006 |
| **Nom** | CRUD Condamnations |
| **Priorité** | P1 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-005 |

**Description :**
Enregistrement des décisions judiciaires de condamnation dans un dossier existant.

**Critères d'acceptation :**
- [ ] Une condamnation est obligatoirement liée à un dossier `ouvert`
- [ ] Les champs obligatoires sont : infraction, peine, tribunal, date de condamnation
- [ ] Une condamnation `definitive` ne peut plus être modifiée
- [ ] Une condamnation ne peut jamais être supprimée (physiquement ou logiquement)
- [ ] L'action est enregistrée dans l'historique avec snapshot des données

---

### F-007 — Vérification des antécédents judiciaires

| Champ | Valeur |
|---|---|
| **ID** | F-007 |
| **Nom** | Vérification antécédents (fonctionnalité centrale) |
| **Priorité** | P1 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-004, F-005, F-006 |

**Description :**
Fonctionnalité centrale du système. Permet à tout utilisateur autorisé de vérifier instantanément les antécédents judiciaires d'un citoyen.

**Critères d'acceptation :**
- [ ] La recherche accepte : NIN, ou nom + prénom + date de naissance
- [ ] Si aucun citoyen trouvé : message "Aucun citoyen trouvé pour ces critères"
- [ ] Si citoyen trouvé, casier vierge : affichage badge vert "Casier Judiciaire Vierge"
- [ ] Si citoyen trouvé, condamnations : affichage badge rouge + liste des condamnations
- [ ] Chaque vérification est enregistrée avec : opérateur, citoyen, résultat, horodatage, IP
- [ ] Le résultat de vérification est immuable après création
- [ ] Les données d'un mineur sont masquées pour les Entreprises
- [ ] Temps de réponse < 2 secondes

---

### F-008 — Journal d'historique (Audit Trail)

| Champ | Valeur |
|---|---|
| **ID** | F-008 |
| **Nom** | Historique des opérations |
| **Priorité** | P1 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-001 |

**Description :**
Enregistrement automatique et consultation de toutes les actions effectuées dans le système.

**Critères d'acceptation :**
- [ ] Toute action métier génère automatiquement une entrée dans `historiques`
- [ ] L'Administrateur peut consulter l'historique complet avec filtres (date, utilisateur, action)
- [ ] L'historique est paginé (25/page)
- [ ] Aucun utilisateur ne peut modifier ou supprimer un enregistrement de l'historique
- [ ] L'historique inclut : action, module, utilisateur, horodatage, IP, description

---

### F-009 — Dashboard et tableau de bord

| Champ | Valeur |
|---|---|
| **ID** | F-009 |
| **Nom** | Dashboard par rôle |
| **Priorité** | P1 |
| **Statut** | 🔴 À faire |
| **Phase** | MVP |
| **Dépendances** | F-001, F-002 |

**Description :**
Page d'accueil personnalisée selon le rôle de l'utilisateur, affichant les statistiques et actions rapides pertinentes.

**Critères d'acceptation :**
- [ ] Chaque rôle voit un dashboard adapté à ses permissions
- [ ] Admin : total citoyens, total dossiers, total vérifications, total utilisateurs
- [ ] Agent : mes dossiers créés ce mois, mes vérifications récentes
- [ ] Magistrat : vérifications récentes, rapports générés
- [ ] Entreprise : mes vérifications, résultats récents
- [ ] Le dashboard charge en < 2 secondes

---

## Version 1 — Enrichissement fonctionnel

---

### F-010 — Génération de rapports PDF

| Champ | Valeur |
|---|---|
| **ID** | F-010 |
| **Nom** | Génération et téléchargement de rapports PDF |
| **Priorité** | P2 |
| **Statut** | 🔴 À faire |
| **Phase** | V1 |
| **Dépendances** | F-007 |

**Description :**
Génération de rapports PDF sécurisés à partir d'une vérification effectuée.

**Critères d'acceptation :**
- [ ] Un rapport ne peut être généré que depuis une vérification existante
- [ ] Le rapport inclut : référence, citoyen, résultat, condamnations détaillées, opérateur, date
- [ ] Le rapport est téléchargeable en PDF via lien sécurisé (authentifié)
- [ ] Le lien de téléchargement expire après 24h
- [ ] Un seul rapport par vérification (contrainte technique)
- [ ] Le rapport généré est enregistré dans l'historique

---

### F-011 — Profil utilisateur

| Champ | Valeur |
|---|---|
| **ID** | F-011 |
| **Nom** | Gestion du profil personnel |
| **Priorité** | P2 |
| **Statut** | 🔴 À faire |
| **Phase** | V1 |
| **Dépendances** | F-001 |

**Description :**
Chaque utilisateur peut consulter et modifier son propre profil, et changer son mot de passe.

**Critères d'acceptation :**
- [ ] L'utilisateur peut modifier : nom, prénom, téléphone
- [ ] L'utilisateur peut changer son mot de passe (exige l'ancien)
- [ ] L'utilisateur ne peut pas modifier son email ou son rôle
- [ ] Le nouveau mot de passe suit les règles de complexité

---

### F-012 — Recherche avancée multi-critères

| Champ | Valeur |
|---|---|
| **ID** | F-012 |
| **Nom** | Recherche avancée de citoyens |
| **Priorité** | P2 |
| **Statut** | 🔴 À faire |
| **Phase** | V1 |
| **Dépendances** | F-004 |

**Description :**
Module de recherche avancée permettant de combiner plusieurs critères pour retrouver un citoyen.

**Critères d'acceptation :**
- [ ] Recherche par : NIN, nom, prénom, postnom, date de naissance, lieu de naissance, province
- [ ] Recherche insensible à la casse et aux accents
- [ ] Affichage des résultats avec pagination
- [ ] Un message clair si aucun résultat

---

### F-013 — Statistiques et tableaux de bord analytiques

| Champ | Valeur |
|---|---|
| **ID** | F-013 |
| **Nom** | Module statistiques |
| **Priorité** | P2 |
| **Statut** | 🔴 À faire |
| **Phase** | V1 |
| **Dépendances** | F-007, F-008 |

**Description :**
Tableaux de bord statistiques pour l'Administrateur et les Magistrats.

**Critères d'acceptation :**
- [ ] Nombre de vérifications par période (jour, mois, année)
- [ ] Ratio casiers vierges vs condamnés
- [ ] Top types d'infractions enregistrées
- [ ] Activité par utilisateur
- [ ] Vérifications par province

---

### F-014 — Notifications internes

| Champ | Valeur |
|---|---|
| **ID** | F-014 |
| **Nom** | Système de notifications |
| **Priorité** | P2 |
| **Statut** | 🔴 À faire |
| **Phase** | V1 |
| **Dépendances** | F-003 |

**Description :**
Notifications internes pour informer les utilisateurs d'événements importants.

**Critères d'acceptation :**
- [ ] Notification lors de la création d'un compte (email avec mot de passe temporaire)
- [ ] Notification lors de la désactivation d'un compte
- [ ] Notification à l'Admin lors d'un accès API depuis une nouvelle IP
- [ ] Les notifications sont listées dans une cloche dans la topbar

---

## Version 2 — Évolutions avancées

---

### F-015 — API RESTful publique pour partenaires

| Champ | Valeur |
|---|---|
| **ID** | F-015 |
| **Nom** | API publique avec documentation |
| **Priorité** | P3 |
| **Statut** | ⚪ Reporté |
| **Phase** | V2 |
| **Dépendances** | F-007, F-010 |

**Description :**
Exposition d'une API REST documentée (OpenAPI/Swagger) permettant aux systèmes partenaires autorisés (gouvernements, institutions) de consommer les services de vérification.

**Critères d'acceptation :**
- [ ] Authentification par API Key (distinct des tokens Sanctum web)
- [ ] Documentation OpenAPI 3.0 générée automatiquement
- [ ] Rate limiting spécifique par clé API
- [ ] Logs d'accès dédiés aux appels externes

---

### F-016 — Import en masse de données judiciaires

| Champ | Valeur |
|---|---|
| **ID** | F-016 |
| **Nom** | Import CSV/Excel des données existantes |
| **Priorité** | P3 |
| **Statut** | ⚪ Reporté |
| **Phase** | V2 |
| **Dépendances** | F-004, F-005, F-006 |

**Description :**
Module permettant l'import en masse des données judiciaires existantes depuis des fichiers CSV ou Excel (migration depuis les archives physiques numérisées).

---

### F-017 — Authentification deux facteurs (2FA)

| Champ | Valeur |
|---|---|
| **ID** | F-017 |
| **Nom** | 2FA par SMS ou TOTP |
| **Priorité** | P3 |
| **Statut** | ⚪ Reporté |
| **Phase** | V2 |
| **Dépendances** | F-001 |

**Description :**
Ajout d'une couche d'authentification à deux facteurs pour les comptes Administrateur et Magistrat.

---

### F-018 — Vérification par QR Code

| Champ | Valeur |
|---|---|
| **ID** | F-018 |
| **Nom** | QR Code de vérification d'authenticité |
| **Priorité** | P3 |
| **Statut** | ⚪ Reporté |
| **Phase** | V2 |
| **Dépendances** | F-010 |

**Description :**
Chaque rapport PDF généré contient un QR Code unique permettant à un tiers de vérifier l'authenticité du document via une URL publique sécurisée.

---

### F-019 — Gestion multi-langues

| Champ | Valeur |
|---|---|
| **ID** | F-019 |
| **Nom** | Internationalisation (FR + EN) |
| **Priorité** | P3 |
| **Statut** | ⚪ Reporté |
| **Phase** | Évolutions futures |
| **Dépendances** | Toutes |

---

### F-020 — Application mobile (consultation)

| Champ | Valeur |
|---|---|
| **ID** | F-020 |
| **Nom** | Application mobile iOS/Android |
| **Priorité** | P3 |
| **Statut** | ⚪ Reporté |
| **Phase** | Évolutions futures |
| **Dépendances** | F-015 |

---

## Récapitulatif du backlog

| Phase | Nombre de features | Priorités |
|---|---|---|
| **MVP** | 9 (F-001 à F-009) | P0 + P1 |
| **Version 1** | 5 (F-010 à F-014) | P2 |
| **Version 2** | 4 (F-015 à F-018) | P3 |
| **Évolutions futures** | 2 (F-019 à F-020) | P3 |
| **TOTAL** | **20 features** | |

## Ordre de développement recommandé (MVP)

```
Sprint 1 (Base technique)
  → F-001 : Authentification
  → F-002 : Rôles et permissions
  → F-009 : Dashboard (structure)

Sprint 2 (Données judiciaires)
  → F-004 : Gestion citoyens
  → F-005 : Dossiers judiciaires
  → F-006 : Condamnations

Sprint 3 (Fonctionnalité centrale)
  → F-007 : Vérification antécédents ← CŒUR DU SYSTÈME
  → F-008 : Historique et audit

Sprint 4 (Administration)
  → F-003 : Gestion utilisateurs
  → Tests + stabilisation
```
