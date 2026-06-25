# USER_STORIES.md — User Stories

> **Projet :** SCVAJ — Système Centralisé de Vérification des Antécédents Judiciaires
> **Auteure :** Ruth
> **Version :** 1.0.0
> **Format :** En tant que [acteur] / Je veux [objectif] / Afin de [bénéfice]

---

## Table des matières

- [Module Authentification](#module-authentification)
- [Module Gestion des Utilisateurs](#module-gestion-des-utilisateurs)
- [Module Citoyens](#module-citoyens)
- [Module Dossiers Judiciaires](#module-dossiers-judiciaires)
- [Module Condamnations](#module-condamnations)
- [Module Vérification](#module-vérification)
- [Module Rapports](#module-rapports)
- [Module Historique](#module-historique)
- [Module Dashboard](#module-dashboard)

---

## Module Authentification

---

### US-001 — Connexion au système

**En tant qu'** utilisateur autorisé (tout rôle)
**Je veux** me connecter au système avec mon email et mon mot de passe
**Afin de** accéder aux fonctionnalités correspondant à mon rôle

#### Critères d'acceptation

- [ ] Je peux saisir mon adresse email et mon mot de passe dans un formulaire de connexion
- [ ] Si mes identifiants sont corrects et mon compte actif, je suis redirigé vers mon tableau de bord
- [ ] Si mon mot de passe est incorrect, un message d'erreur générique s'affiche ("Email ou mot de passe incorrect")
- [ ] Si mon compte est désactivé, un message spécifique s'affiche ("Votre compte a été désactivé. Contactez l'administrateur.")
- [ ] Après 5 tentatives échouées depuis la même IP, l'accès est bloqué pendant 15 minutes
- [ ] La session est maintenue pendant 24 heures

#### Cas limites

- Email inexistant en base → message générique (ne pas révéler si l'email existe)
- Email valide mais format non respecté → validation front avant envoi
- Connexion depuis un navigateur non supporté → message d'avertissement

#### Validation métier

- Le mot de passe n'est jamais affiché en clair
- Les tentatives échouées sont loguées dans `historiques` avec l'IP source

---

### US-002 — Déconnexion du système

**En tant qu'** utilisateur connecté (tout rôle)
**Je veux** pouvoir me déconnecter du système
**Afin de** sécuriser ma session et protéger les données judiciaires auxquelles j'ai accès

#### Critères d'acceptation

- [ ] Un bouton "Déconnexion" est visible en permanence dans la barre de navigation
- [ ] Après clic, le token est invalidé côté serveur
- [ ] Je suis redirigé vers la page de connexion
- [ ] Toute tentative d'accès avec l'ancien token retourne HTTP 401
- [ ] L'action est enregistrée dans l'historique

#### Cas limites

- Déconnexion après expiration naturelle du token → comportement identique
- Fermeture d'onglet sans déconnexion → le token reste valide jusqu'à expiration

---

### US-003 — Récupération de mot de passe

**En tant qu'** utilisateur ayant oublié son mot de passe
**Je veux** recevoir un lien de réinitialisation par email
**Afin de** retrouver accès à mon compte

#### Critères d'acceptation

- [ ] Un lien "Mot de passe oublié ?" est visible sur la page de connexion
- [ ] Je saisis mon email et reçois un email si l'adresse existe en base
- [ ] Le lien de réinitialisation expire après 60 minutes
- [ ] Le nouveau mot de passe doit respecter les règles de complexité (min 8 caractères, 1 majuscule, 1 chiffre)
- [ ] Après réinitialisation, tous mes tokens actifs sont révoqués

#### Cas limites

- Email non reconnu → même message qu'un email valide (sécurité : pas de révélation d'existence)
- Lien utilisé deux fois → le lien est invalidé après première utilisation

---

## Module Gestion des Utilisateurs

---

### US-004 — Créer un compte utilisateur

**En tant qu'** Administrateur
**Je veux** créer un compte pour un nouvel agent, magistrat ou entreprise
**Afin de** lui donner accès au système avec les permissions appropriées à son rôle

#### Critères d'acceptation

- [ ] Je peux renseigner : nom, prénom, email, rôle, institution/organisation
- [ ] L'email doit être unique dans le système
- [ ] Un mot de passe temporaire est généré automatiquement et notifié à l'utilisateur
- [ ] L'utilisateur est créé avec le statut "Actif" par défaut
- [ ] L'action est enregistrée dans l'historique avec mes informations d'Administrateur

#### Cas limites

- Email déjà utilisé → message "Cette adresse email est déjà associée à un compte"
- Rôle non sélectionné → validation bloquante
- Institution non renseignée → autorisé (champ optionnel)

#### Validation métier

- Seul un Administrateur peut créer des comptes
- L'Administrateur ne peut pas créer un compte avec un niveau de rôle supérieur au sien

---

### US-005 — Consulter la liste des utilisateurs

**En tant qu'** Administrateur
**Je veux** voir la liste de tous les utilisateurs du système
**Afin de** superviser les accès et identifier les comptes actifs et inactifs

#### Critères d'acceptation

- [ ] La liste affiche : nom, prénom, email, rôle, institution, statut, date de création
- [ ] Je peux filtrer par rôle, statut (actif/désactivé), et institution
- [ ] La liste est paginée (25 comptes par page)
- [ ] Les comptes désactivés sont visuellement distincts (texte grisé, badge "Désactivé")
- [ ] Je peux rechercher par nom ou email

#### Cas limites

- Aucun utilisateur en base → affichage d'un message "Aucun utilisateur enregistré"
- Recherche sans résultat → affichage "Aucun utilisateur ne correspond à votre recherche"

---

### US-006 — Désactiver un compte utilisateur

**En tant qu'** Administrateur
**Je veux** désactiver le compte d'un utilisateur sans le supprimer
**Afin de** révoquer son accès tout en conservant l'historique de ses actions

#### Critères d'acceptation

- [ ] Je peux désactiver tout compte sauf le mien
- [ ] Une modale de confirmation affiche "Désactiver le compte de [nom] ?" avant l'action
- [ ] Après désactivation, l'utilisateur est immédiatement déconnecté si connecté
- [ ] L'action est enregistrée dans l'historique
- [ ] Le compte désactivé peut être réactivé par un Administrateur

#### Cas limites

- Tentative de désactiver son propre compte → bloqué avec message explicite
- Utilisateur déjà désactivé → bouton "Désactiver" remplacé par "Réactiver"

---

## Module Citoyens

---

### US-007 — Enregistrer un nouveau citoyen

**En tant qu'** Agent Judiciaire
**Je veux** enregistrer un nouveau citoyen dans le système
**Afin de** créer sa fiche de base avant d'y associer des dossiers judiciaires

#### Critères d'acceptation

- [ ] Je peux renseigner : numéro national, nom, postnom, prénom, sexe, date de naissance, lieu de naissance, adresse, province, nationalité
- [ ] Le numéro national est validé en unicité avant enregistrement
- [ ] Si le NIN existe déjà, une alerte claire m'informe du doublon avec un lien vers la fiche existante
- [ ] Si le citoyen est mineur (< 18 ans), un indicateur visuel est affiché
- [ ] L'action est enregistrée dans l'historique

#### Cas limites

- NIN déjà enregistré → alerte + redirection vers fiche existante
- Date de naissance dans le futur → validation bloquante
- Caractères spéciaux dans le nom (accents, apostrophes) → acceptés

#### Validation métier

- Seuls les Agents Judiciaires et Administrateurs peuvent créer des citoyens
- Un citoyen créé ne peut jamais être supprimé physiquement

---

### US-008 — Rechercher un citoyen

**En tant qu'** Agent Judiciaire ou Magistrat
**Je veux** rechercher un citoyen par différents critères
**Afin de** retrouver rapidement sa fiche et accéder à ses dossiers judiciaires

#### Critères d'acceptation

- [ ] La recherche peut se faire par : NIN seul, ou nom + prénom + date de naissance
- [ ] La recherche est insensible à la casse et aux accents
- [ ] Les résultats affichent : nom complet, NIN, date de naissance, statut (mineur/majeur)
- [ ] Si aucun citoyen trouvé, un message "Aucun citoyen trouvé" est affiché
- [ ] Les résultats sont paginés si > 25 entrées

#### Cas limites

- Homonymes (même nom + prénom) → tous sont affichés, distingués par NIN et date de naissance
- Recherche avec un seul caractère → affichage d'un minimum de 3 caractères requis

---

### US-009 — Consulter la fiche d'un citoyen

**En tant qu'** Agent Judiciaire ou Magistrat
**Je veux** consulter la fiche complète d'un citoyen
**Afin de** voir ses informations personnelles et l'ensemble de ses dossiers judiciaires

#### Critères d'acceptation

- [ ] La fiche affiche toutes les informations du citoyen
- [ ] La liste de ses dossiers judiciaires est visible (numéro, statut, date, juridiction)
- [ ] Je peux accéder à un dossier depuis la fiche citoyen
- [ ] Les informations d'un citoyen mineur affichent un avertissement de confidentialité
- [ ] La consultation est enregistrée dans l'historique

---

## Module Dossiers Judiciaires

---

### US-010 — Créer un dossier judiciaire

**En tant qu'** Agent Judiciaire
**Je veux** créer un dossier judiciaire pour un citoyen enregistré
**Afin de** documenter une affaire judiciaire et y rattacher les condamnations

#### Critères d'acceptation

- [ ] Je dois d'abord sélectionner ou rechercher le citoyen concerné
- [ ] Je renseigne : juridiction, province, date d'ouverture, type d'affaire, observations
- [ ] Le numéro de dossier est généré automatiquement (format `DJ-YYYY-{PROV}-{NNNNN}`)
- [ ] Le dossier est créé avec le statut "Ouvert" par défaut
- [ ] Si le citoyen n'existe pas, un message m'invite à l'enregistrer d'abord
- [ ] L'action est enregistrée dans l'historique

#### Cas limites

- Citoyen mineur → avertissement affiché, création autorisée uniquement pour Admin/Agent senior
- Date d'ouverture dans le futur → bloquée

---

### US-011 — Clore un dossier judiciaire

**En tant qu'** Agent Judiciaire
**Je veux** clore un dossier judiciaire
**Afin d'** indiquer que l'affaire est terminée et empêcher l'ajout de nouvelles condamnations

#### Critères d'acceptation

- [ ] Je peux changer le statut d'un dossier de "Ouvert" à "Clos"
- [ ] Une modale de confirmation est affichée avant la clôture
- [ ] Un dossier clos ne peut plus recevoir de nouvelles condamnations
- [ ] L'action est enregistrée dans l'historique avec horodatage

#### Cas limites

- Tentative de clôture d'un dossier déjà clos → bouton grisé, action impossible

---

## Module Condamnations

---

### US-012 — Enregistrer une condamnation

**En tant qu'** Agent Judiciaire
**Je veux** enregistrer une décision de condamnation dans un dossier judiciaire ouvert
**Afin de** constituer l'antécédent judiciaire officiel du citoyen

#### Critères d'acceptation

- [ ] Je sélectionne d'abord le dossier judiciaire cible (statut "Ouvert" obligatoire)
- [ ] Je renseigne : infraction, articles visés, peine, durée, amende, tribunal, date de condamnation
- [ ] Je peux indiquer si le jugement est définitif ou susceptible d'appel
- [ ] Une condamnation "définitive" est verrouillée après enregistrement (non modifiable)
- [ ] Une condamnation ne peut jamais être supprimée
- [ ] L'action est enregistrée dans l'historique avec snapshot complet

#### Cas limites

- Tentative sur un dossier "Clos" → message "Ce dossier est clos. Aucune condamnation ne peut y être ajoutée."
- Date de condamnation antérieure à la date d'ouverture du dossier → bloquée

---

### US-013 — Modifier une condamnation

**En tant qu'** Agent Judiciaire
**Je veux** corriger les informations d'une condamnation non définitive
**Afin de** rectifier une erreur de saisie

#### Critères d'acceptation

- [ ] Seules les condamnations avec `est_definitive = false` peuvent être modifiées
- [ ] Une condamnation marquée "définitive" ne présente pas de bouton "Modifier"
- [ ] Toute modification enregistre un snapshot "avant/après" dans l'historique
- [ ] La modification nécessite une justification (champ texte obligatoire)

#### Cas limites

- Tentative de modification d'une condamnation définitive → bouton "Modifier" absent, accès impossible via URL

---

## Module Vérification

---

### US-014 — Vérifier les antécédents d'un citoyen (casier vierge)

**En tant qu'** Agent Judiciaire, Magistrat ou Entreprise Autorisée
**Je veux** vérifier les antécédents judiciaires d'un citoyen
**Afin de** obtenir une réponse instantanée et fiable sur son passé judiciaire

#### Critères d'acceptation

- [ ] Je peux lancer une vérification par NIN ou par nom + prénom + date de naissance
- [ ] Si le citoyen n'est pas trouvé : "Aucun citoyen enregistré pour ces critères"
- [ ] Si le citoyen est trouvé et son casier est vierge : affichage d'un badge vert "✓ Casier Judiciaire Vierge"
- [ ] La vérification est enregistrée avec : opérateur, citoyen, résultat, horodatage, IP
- [ ] La référence de vérification est affichée (ex: VRF-2025-00891)
- [ ] Temps de réponse < 2 secondes

---

### US-015 — Vérifier les antécédents d'un citoyen (condamnations)

**En tant qu'** Agent Judiciaire, Magistrat ou Entreprise Autorisée
**Je veux** consulter les condamnations d'un citoyen lors d'une vérification
**Afin de** connaître son passé judiciaire avec précision

#### Critères d'acceptation

- [ ] Si des condamnations existent : badge rouge "⚠ Condamnations Enregistrées (N)"
- [ ] La liste des condamnations affiche : infraction, peine, tribunal, date de condamnation
- [ ] Une Entreprise Autorisée voit uniquement le résultat synthétique (vierge/condamné) sans les détails des condamnations
- [ ] Un Magistrat ou Agent voit les détails complets
- [ ] Les condamnations d'un mineur sont masquées pour les Entreprises

#### Cas limites

- Citoyen avec dossiers mais sans condamnations → résultat "Casier Vierge"
- Citoyen mineur, consultation par Entreprise → résultat masqué, message "Consultation non autorisée pour un mineur"

---

### US-016 — Consulter l'historique de mes vérifications

**En tant qu'** Agent Judiciaire, Magistrat ou Entreprise
**Je veux** consulter la liste de mes vérifications précédentes
**Afin de** retrouver rapidement un résultat ou éviter les vérifications en double

#### Critères d'acceptation

- [ ] Je vois uniquement mes propres vérifications (pas celles des autres)
- [ ] La liste affiche : référence, citoyen vérifié, résultat, date, heure
- [ ] Je peux filtrer par date et par résultat
- [ ] Je peux accéder au détail d'une vérification précédente

---

## Module Rapports

---

### US-017 — Générer un rapport PDF de vérification

**En tant que** Magistrat ou Administrateur
**Je veux** générer un rapport PDF à partir d'une vérification effectuée
**Afin de** disposer d'un document officiel et téléchargeable attestant du résultat

#### Critères d'acceptation

- [ ] Je peux générer un rapport depuis la page de résultat d'une vérification
- [ ] Le rapport contient : en-tête institutionnel, référence, identité du citoyen, résultat, condamnations détaillées, opérateur, date/heure
- [ ] Le rapport est téléchargeable en format PDF
- [ ] Un seul rapport peut être généré par vérification
- [ ] L'action est enregistrée dans l'historique

#### Cas limites

- Tentative de génération d'un second rapport pour la même vérification → retourne le rapport existant
- Vérification sans condamnation → rapport "Casier Vierge" avec mention explicite

---

### US-018 — Télécharger un rapport existant

**En tant que** Magistrat, Administrateur ou Entreprise Autorisée
**Je veux** télécharger un rapport déjà généré
**Afin d'** utiliser ce document dans mes démarches administratives ou judiciaires

#### Critères d'acceptation

- [ ] Le téléchargement est disponible via un lien sécurisé (authentification requise)
- [ ] L'Entreprise ne peut télécharger que les rapports qu'elle a commandés
- [ ] Le téléchargement est enregistré dans l'historique
- [ ] Le fichier est nommé selon le format `RPT-{reference}-{date}.pdf`

---

## Module Historique

---

### US-019 — Consulter le journal d'activités (Admin)

**En tant qu'** Administrateur
**Je veux** consulter le journal complet de toutes les actions effectuées dans le système
**Afin de** surveiller l'activité, détecter les anomalies et auditer les opérations sensibles

#### Critères d'acceptation

- [ ] Je vois toutes les actions de tous les utilisateurs
- [ ] Chaque entrée affiche : date/heure, utilisateur, action, module, description, IP
- [ ] Je peux filtrer par : date, utilisateur, type d'action, module
- [ ] La liste est paginée (25 entrées/page)
- [ ] Je ne peux pas modifier ou supprimer une entrée de l'historique
- [ ] Un export CSV de l'historique filtré est disponible

#### Cas limites

- Historique vide → message "Aucune activité enregistrée pour les critères sélectionnés"

---

## Module Dashboard

---

### US-020 — Consulter mon tableau de bord (Administrateur)

**En tant qu'** Administrateur
**Je veux** voir un tableau de bord récapitulatif à mon arrivée
**Afin d'** avoir une vue globale de l'activité du système

#### Critères d'acceptation

- [ ] Affichage du nombre total : citoyens, dossiers, condamnations, vérifications, utilisateurs
- [ ] Graphique des vérifications des 30 derniers jours
- [ ] Liste des 5 dernières actions dans l'historique
- [ ] Liste des utilisateurs connectés récemment
- [ ] Le dashboard charge en < 2 secondes

---

### US-021 — Consulter mon tableau de bord (Agent Judiciaire)

**En tant qu'** Agent Judiciaire
**Je veux** voir un tableau de bord adapté à mon activité
**Afin de** retrouver rapidement mes dossiers récents et accéder aux fonctions principales

#### Critères d'acceptation

- [ ] Affichage : mes dossiers créés ce mois, mes vérifications ce mois
- [ ] Accès rapide aux boutons : "Nouveau citoyen", "Nouvelle vérification"
- [ ] Liste de mes 5 dernières vérifications

---

### US-022 — Consulter mon tableau de bord (Entreprise)

**En tant que** représentant d'une Entreprise Autorisée
**Je veux** voir uniquement les informations pertinentes à mes vérifications
**Afin de** gérer mes demandes de vérification de manière efficace

#### Critères d'acceptation

- [ ] Affichage : nombre de mes vérifications ce mois
- [ ] Liste de mes dernières vérifications avec résultats
- [ ] Accès rapide à "Nouvelle vérification"
- [ ] Aucune donnée judiciaire sensible non autorisée n'est visible

---

## Récapitulatif des User Stories

| ID | Module | Acteur principal | Priorité |
|---|---|---|---|
| US-001 | Auth | Tous | P0 |
| US-002 | Auth | Tous | P0 |
| US-003 | Auth | Tous | P2 |
| US-004 | Utilisateurs | Admin | P0 |
| US-005 | Utilisateurs | Admin | P1 |
| US-006 | Utilisateurs | Admin | P1 |
| US-007 | Citoyens | Agent | P1 |
| US-008 | Citoyens | Agent, Magistrat | P1 |
| US-009 | Citoyens | Agent, Magistrat | P1 |
| US-010 | Dossiers | Agent | P1 |
| US-011 | Dossiers | Agent | P1 |
| US-012 | Condamnations | Agent | P1 |
| US-013 | Condamnations | Agent | P2 |
| US-014 | Vérification | Tous (sauf Admin) | P1 |
| US-015 | Vérification | Tous (sauf Admin) | P1 |
| US-016 | Vérification | Agent, Magistrat, Entreprise | P2 |
| US-017 | Rapports | Magistrat, Admin | P2 |
| US-018 | Rapports | Magistrat, Admin, Entreprise | P2 |
| US-019 | Historique | Admin | P1 |
| US-020 | Dashboard | Admin | P1 |
| US-021 | Dashboard | Agent | P1 |
| US-022 | Dashboard | Entreprise | P1 |
