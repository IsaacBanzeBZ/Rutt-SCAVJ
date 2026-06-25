# APP_SPEC.md — Spécification Fonctionnelle et Technique

> **Projet :** Système Centralisé de Vérification des Antécédents Judiciaires (SCVAJ)
> **Auteure :** Ruth
> **Contexte :** Travail de Fin de Cycle (TFC) — Licence en Génie Logiciel
> **Version :** 1.0.0
> **Date :** 2025–2026

---

## Table des matières

1. [Présentation du projet](#1-présentation-du-projet)
2. [Contexte métier](#2-contexte-métier)
3. [Objectifs du système](#3-objectifs-du-système)
4. [Vision globale](#4-vision-globale)
5. [Utilisateurs concernés](#5-utilisateurs-concernés)
6. [Fonctionnement général](#6-fonctionnement-général)
7. [Contraintes métier](#7-contraintes-métier)
8. [Contraintes techniques](#8-contraintes-techniques)
9. [Architecture recommandée](#9-architecture-recommandée)
10. [Flux principaux](#10-flux-principaux)
11. [Parcours utilisateurs](#11-parcours-utilisateurs)
12. [Hypothèses](#12-hypothèses)
13. [Risques](#13-risques)

---

## 1. Présentation du projet

### 1.1 Nom du système

**SCVAJ** — Système Centralisé de Vérification des Antécédents Judiciaires

### 1.2 Résumé exécutif

Le SCVAJ est une application web sécurisée basée sur une API RESTful, conçue pour centraliser, gérer et permettre la vérification rapide des antécédents judiciaires des citoyens de la République Démocratique du Congo. Il remplace les procédures manuelles et les archives physiques dispersées par une plateforme numérique unifiée, accessible aux institutions judiciaires et partenaires autorisés.

### 1.3 Problème résolu

| Problème actuel | Solution apportée |
|---|---|
| Archives papier dispersées entre juridictions | Base de données centralisée unique |
| Délais de traitement de plusieurs jours/semaines | Vérification instantanée via API |
| Risque élevé de fraude documentaire | Génération de rapports numériques sécurisés |
| Absence d'interconnexion entre services | API REST sécurisée interopérable |
| Impossibilité de vérification interprovinciale | Centralisation nationale des données |

---

## 2. Contexte métier

### 2.1 Environnement institutionnel

La **Direction d'Identification Judiciaire Provinciale (DIJ-P)** est l'entité opérationnelle centrale. Elle s'articule autour de trois sections :

- **Coordination d'Identification du Casier Judiciaire** : identification des individus, fiche décadactylaire, gestion des antécédents
- **Bulletin Central de Signalement** : diffusion d'avis de recherche, mandats d'arrêt
- **Cellule des Statistiques Criminelles** : analyse des données locales pour les politiques de sécurité

### 2.2 Processus actuel (AS-IS)

```
Requérant → Réception → Identification (CIN) → Achat fiche décadactylaire
→ Paiement bancaire → Vérification antécédents → Empreintes digitales
→ Remise fiche → Archivage copie physique
```

**Durée estimée** : plusieurs jours à plusieurs semaines
**Risques** : perte de dossiers, falsification, absence de vérification nationale

### 2.3 Processus cible (TO-BE)

```
Utilisateur autorisé → Authentification SCVAJ → Saisie identité citoyen
→ Requête API sécurisée → Consultation BDD centralisée
→ Résultat instantané → Génération rapport numérique sécurisé
```

**Durée estimée** : quelques secondes
**Garanties** : traçabilité, intégrité, non-répudiation

---

## 3. Objectifs du système

### 3.1 Objectif principal

Concevoir et mettre en place un système centralisé basé sur une API sécurisée permettant la vérification rapide, fiable et sécurisée des antécédents judiciaires en RDC.

### 3.2 Objectifs spécifiques

| # | Objectif | Indicateur de succès |
|---|---|---|
| O1 | Centraliser les informations judiciaires | Une seule BDD nationale alimentée par plusieurs juridictions |
| O2 | Automatiser la délivrance des informations | Délai de réponse < 5 secondes |
| O3 | Garantir l'intégrité des données | Zéro modification non tracée |
| O4 | Réduire le temps de réponse | Réduction > 90% vs processus manuel |
| O5 | Sécuriser les données judiciaires | Chiffrement, authentification, journalisation |
| O6 | Assurer la traçabilité | Historique complet de toutes les opérations |
| O7 | Permettre l'interopérabilité | API consommable par systèmes partenaires |

---

## 4. Vision globale

Le SCVAJ se positionne comme l'**infrastructure numérique de référence** pour la gestion de l'identité judiciaire en RDC. Il constitue la première brique d'une transformation numérique du système judiciaire congolais, avec une architecture conçue pour évoluer vers :

- Une intégration avec les services d'état civil
- Une interconnexion avec les postes frontaliers
- Une API ouverte pour les partenaires institutionnels (CENI, DGM, etc.)

---

## 5. Utilisateurs concernés

### 5.1 Acteurs directs du système

| Acteur | Rôle | Niveau d'accès |
|---|---|---|
| **Administrateur** | Gestion globale du système, utilisateurs, rôles | Accès complet |
| **Agent Judiciaire** | Enregistrement citoyens, dossiers, condamnations | Accès opérationnel |
| **Magistrat** | Consultation dossiers, vérification, génération rapports | Accès lecture + rapports |
| **Entreprise Autorisée** | Demande de vérification d'antécédents | Accès limité aux résultats |

### 5.2 Acteurs externes (consommateurs API)

- Services gouvernementaux partenaires
- Systèmes d'identification (SSO)
- Autres systèmes partenaires autorisés

### 5.3 Acteurs indirects

- Les citoyens (sujets des vérifications, non-utilisateurs directs du système)
- L'État congolais (bénéficiaire institutionnel)

---

## 6. Fonctionnement général

### 6.1 Modules fonctionnels

```
┌─────────────────────────────────────────────────────────┐
│                        SCVAJ                            │
├──────────────┬──────────────┬──────────────┬────────────┤
│  Auth &      │  Gestion     │  Gestion     │  Vérifi-   │
│  Sécurité    │  Utilisateurs│  Judiciaire  │  cation    │
├──────────────┼──────────────┼──────────────┼────────────┤
│  Rapports    │  Historique  │  API REST    │  Admin     │
│  & Stats     │  & Audit     │  Sécurisée   │  Système   │
└──────────────┴──────────────┴──────────────┴────────────┘
```

### 6.2 Hiérarchie des données

```
Citoyen
  └── DossierJudiciaire (1..*)
        └── Condamnation (0..*)

Utilisateur
  └── Role (1)
  └── Verification (0..*)
        └── Rapport (0..1)

Historique ← [toutes les actions du système]
```

### 6.3 Cycle de vie d'une vérification

1. L'utilisateur s'authentifie
2. Il accède au module **Vérification**
3. Il saisit les informations d'identification du citoyen (NIN, nom, prénom, date de naissance)
4. Le système interroge la BDD centralisée
5. Le système retourne le statut judiciaire (casier vierge ou condamnations)
6. L'utilisateur peut générer un rapport PDF sécurisé
7. L'opération est enregistrée dans l'historique

---

## 7. Contraintes métier

### 7.1 Contraintes légales et réglementaires

- Les données judiciaires sont **strictement confidentielles** — accès limité aux entités légalement habilitées
- Toute consultation doit être **tracée et horodatée**
- Les informations relatives aux mineurs sont soumises à des règles d'accès spéciales (hypothèse : accès restreint à l'administrateur uniquement)
- Respect des dispositions légales congolaises sur la protection des données personnelles

### 7.2 Contraintes opérationnelles

- Le système doit fonctionner même avec une connexion Internet limitée (performance réseau africaine)
- Les agents de terrain peuvent avoir un niveau de formation informatique limité → interface simple et intuitive
- La saisie doit supporter les caractères spéciaux des noms locaux (Swahili, Lingala, Tshiluba)

### 7.3 Règles métier critiques

| Règle | Description |
|---|---|
| RMB-01 | Un citoyen ne peut avoir qu'un seul `numero_national` |
| RMB-02 | Un dossier judiciaire est toujours lié à un citoyen existant |
| RMB-03 | Une condamnation est toujours liée à un dossier judiciaire existant |
| RMB-04 | Seul un Administrateur peut créer/supprimer des comptes utilisateurs |
| RMB-05 | Toute vérification est enregistrée avec l'identité de l'opérateur |
| RMB-06 | Un rapport ne peut être généré que si une vérification existe |
| RMB-07 | Un compte utilisateur désactivé ne peut pas s'authentifier |
| RMB-08 | L'historique des opérations est en lecture seule (non modifiable, non supprimable) |

---

## 8. Contraintes techniques

### 8.1 Stack technologique imposée

| Composant | Technologie | Justification |
|---|---|---|
| Backend Framework | Laravel (PHP) | Imposé par le TFC, architecture MVC, Eloquent ORM |
| Base de données | MySQL | Intégration native Laravel, fiabilité |
| Frontend | Blade + Tailwind CSS | Imposé, responsive, utilitaire |
| ID | Imposé |
| Serveur local | XAMPP (Apache + MySQL) | Imposé, développement local |
| Tests API | Postman | Imposé |
| Versioning | Git + GitHub | Imposé |

### 8.2 Contraintes de sécurité

- Authentification par token (Laravel Sanctum ou Passport)
- Hachage des mots de passe (bcrypt minimum)
- Protection CSRF sur toutes les routes web
- Protection contre les injections SQL (via Eloquent ORM)
- Protection XSS (échappement Blade)
- HTTPS obligatoire en production
- Rate limiting sur les endpoints API

### 8.3 Contraintes de performance

- Temps de réponse des endpoints API : < 2 secondes
- Temps de génération d'un rapport PDF : < 5 secondes
- Pagination obligatoire sur toutes les listes (max 15 items/page)

### 8.4 Contraintes d'environnement

- Développement et tests sur XAMPP (PHP 8.x, MySQL 8.x)
- Compatible avec les navigateurs modernes (Chrome, Firefox, Edge)
- Design responsive (mobile + desktop)

---

## 9. Architecture recommandée

### 9.1 Architecture globale

```
┌─────────────────────────────────────────────────────────────┐
│                    CLIENTS / UTILISATEURS                    │
│         Navigateur Web (HTTPS) | Applications tierces        │
└─────────────────────┬───────────────────────────────────────┘
                      │ HTTPS
┌─────────────────────▼───────────────────────────────────────┐
│                  SERVEUR APPLICATIF                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              Application Laravel (MVC)               │    │
│  │  Routes → Middleware → Controllers → Services        │    │
│  │                    ↓                                 │    │
│  │              API REST Sécurisée                      │    │
│  │         (Laravel Sanctum / Token Auth)               │    │
│  └─────────────────────────────────────────────────────┘    │
└─────────────────────┬───────────────────────────────────────┘
                      │ SQL
┌─────────────────────▼───────────────────────────────────────┐
│              SERVEUR BASE DE DONNÉES MySQL                   │
│   [citoyens] [dossiers] [condamnations] [utilisateurs]      │
│   [roles] [verifications] [rapports] [historiques]          │
└─────────────────────────────────────────────────────────────┘
```

### 9.2 Structure des couches applicatives

```
Laravel Application
├── Routes (web.php / api.php)
├── Middleware (Auth, Role, RateLimit, Log)
├── Controllers
│   ├── AuthController
│   ├── UtilisateurController
│   ├── CitoyenController
│   ├── DossierJudiaireController
│   ├── CondamnationController
│   ├── VerificationController
│   ├── RapportController
│   └── HistoriqueController
├── Models (Eloquent)
├── Services (logique métier)
├── Requests (validation)
├── Resources (transformation API)
└── Policies (autorisation)
```

### 9.3 Stratégie d'API

- **Architecture** : RESTful (JSON)
- **Authentification** : Bearer Token (Laravel Sanctum)
- **Versioning** : `/api/v1/`
- **Format réponse** : JSON standardisé `{ success, data, message, errors }`
- **Documentation** : Postman Collection exportable

---

## 10. Flux principaux

### 10.1 Flux d'authentification

```
[Utilisateur] → saisit login/password
→ [AuthController] vérifie credentials en BDD
→ Si valide : génère token Sanctum → retourne token + profil
→ Si invalide : retourne erreur 401
→ [Frontend] stocke token → redirige vers dashboard
```

### 10.2 Flux d'enregistrement d'un citoyen

```
[Agent Judiciaire] → accède module Citoyens → saisit informations
→ [CitoyenController] valide données (unicité NIN)
→ Si NIN existant : alerte doublon
→ Si nouveau : insertion BDD → génération ID citoyen
→ Enregistrement historique
→ Confirmation à l'agent
```

### 10.3 Flux de vérification des antécédents

```
[Utilisateur autorisé] → accède module Vérification
→ saisit NIN ou nom/prénom/date naissance
→ [VerificationController] recherche citoyen
→ Si citoyen trouvé : récupère dossiers + condamnations
→ Génère résultat (casier vierge / condamnations listées)
→ Crée enregistrement Verification en BDD
→ Enregistrement Historique
→ Retourne résultat à l'utilisateur
```

### 10.4 Flux de génération de rapport

```
[Magistrat/Admin] → sélectionne vérification existante
→ [RapportController] collecte données
→ Génère document PDF structuré
→ Sauvegarde Rapport en BDD
→ Lien téléchargement retourné
→ Enregistrement Historique
```

---

## 11. Parcours utilisateurs

### 11.1 Administrateur

```
Login → Dashboard (stats globales)
→ Gestion Utilisateurs (CRUD + activation/désactivation)
→ Gestion Rôles
→ Consultation Historique complet
→ Génération rapports statistiques
→ Configuration système
```

### 11.2 Agent Judiciaire

```
Login → Dashboard (mes opérations récentes)
→ Enregistrer un citoyen
→ Créer/modifier un dossier judiciaire
→ Enregistrer une condamnation
→ Effectuer une vérification
→ Consulter mes historiques
```

### 11.3 Magistrat

```
Login → Dashboard
→ Consulter dossiers judiciaires
→ Effectuer une vérification
→ Générer et télécharger des rapports
→ Consulter statistiques
```

### 11.4 Entreprise Autorisée

```
Login → Dashboard (accès limité)
→ Soumettre demande de vérification (NIN du candidat)
→ Consulter résultat (casier vierge / condamné)
→ Télécharger rapport autorisé
```

---

## 12. Hypothèses

> Les éléments suivants ne sont pas explicitement définis dans le document source. Ils constituent des décisions d'architecture prises pour assurer la cohérence du système.

| ID | Hypothèse | Impact |
|---|---|---|
| H01 | Le `numero_national` (NIN) est l'identifiant unique universel du citoyen | Modèle de données |
| H02 | L'authentification se fait par email + mot de passe (pas de biométrie côté système) | Auth module |
| H03 | Les tokens d'API expirent après 24h pour les sessions web, 30 jours pour les API tierces | Sécurité |
| H04 | Les données des mineurs sont accessibles uniquement aux Administrateurs et Magistrats | Contrôle d'accès |
| H05 | La génération de rapports PDF utilise la bibliothèque `barryvdh/laravel-dompdf` | Stack technique |
| H06 | La plateforme est mono-langue (Français) en version initiale | UI/UX |
| H07 | L'Entreprise Autorisée doit être préalablement enregistrée par un Administrateur | Workflow |
| H08 | Un citoyen peut avoir plusieurs dossiers judiciaires (ex. multi-juridictions) | Modèle de données |
| H09 | Le résultat d'une vérification affiche uniquement "casier vierge" ou la liste des condamnations publiques | Confidentialité |
| H10 | Le système ne gère pas les paiements (les frais administratifs restent hors périmètre) | Périmètre |

---

## 13. Risques

| ID | Risque | Probabilité | Impact | Mitigation |
|---|---|---|---|---|
| R01 | Accès non autorisé aux données judiciaires | Élevée | Critique | Auth forte, RBAC strict, logs complets |
| R02 | Falsification des données par un agent interne | Moyenne | Critique | Historique immuable, double validation |
| R03 | Panne du serveur centralisé | Moyenne | Élevé | Sauvegardes régulières, mode dégradé |
| R04 | Duplication des citoyens (homonymes) | Élevée | Élevé | Validation NIN unique, recherche multi-critères |
| R05 | Résistance au changement des agents | Élevée | Moyen | Interface intuitive, formation |
| R06 | Infrastructure réseau insuffisante en RDC | Élevée | Moyen | Optimisation requêtes, pagination, cache |
| R07 | Données incomplètes lors de la migration | Élevée | Moyen | Processus de validation à la saisie |
| R08 | Attaque par injection SQL | Faible | Critique | ORM Eloquent, requêtes préparées |
| R09 | Vol de tokens d'authentification | Faible | Élevé | Expiration courte, révocation de tokens |
| R10 | Non-conformité légale (protection données) | Faible | Élevé | Audit légal, accès restreint, logs |
