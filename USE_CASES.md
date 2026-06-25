# USE_CASES.md — Cas d'Utilisation

> **Projet :** SCVAJ — Système Centralisé de Vérification des Antécédents Judiciaires
> **Auteure :** Ruth
> **Version :** 1.0.0
> **Notation :** Basé sur UML Use Case (Booch, Rumbaugh, Jacobson)

---

## Table des matières

| ID | Nom | Acteur principal |
|---|---|---|
| UC-01 | Authentification des utilisateurs | Tous |
| UC-02 | Gestion des utilisateurs | Administrateur |
| UC-03 | Désactivation d'un compte utilisateur | Administrateur |
| UC-04 | Enregistrement d'un citoyen | Agent Judiciaire |
| UC-05 | Recherche d'un citoyen | Agent Judiciaire, Magistrat |
| UC-06 | Création d'un dossier judiciaire | Agent Judiciaire |
| UC-07 | Clôture d'un dossier judiciaire | Agent Judiciaire |
| UC-08 | Enregistrement d'une condamnation | Agent Judiciaire |
| UC-09 | Vérification des antécédents judiciaires | Agent, Magistrat, Entreprise |
| UC-10 | Génération d'un rapport de vérification | Magistrat, Administrateur |
| UC-11 | Téléchargement d'un rapport | Magistrat, Admin, Entreprise |
| UC-12 | Consultation de l'historique des opérations | Administrateur |
| UC-13 | Consultation du tableau de bord | Tous |

---

## UC-01 — Authentification des utilisateurs

| Champ | Détail |
|---|---|
| **Nom** | Authentification des utilisateurs |
| **Acteur principal** | Administrateur, Agent Judiciaire, Magistrat, Entreprise Autorisée |
| **Acteurs secondaires** | Système de journalisation (Historique) |
| **Description** | Permet à un utilisateur disposant d'un compte valide de s'authentifier auprès du système afin d'accéder aux fonctionnalités correspondant à son rôle. |
| **Préconditions** | L'utilisateur dispose d'un compte créé par un Administrateur. Le compte est actif (`statut = 1`). |
| **Déclencheur** | L'utilisateur accède à la page de connexion et soumet ses identifiants. |

### Scénario principal

1. L'utilisateur accède à la page de connexion.
2. Il saisit son adresse email.
3. Il saisit son mot de passe.
4. Le système vérifie l'existence du compte et la correspondance du mot de passe haché.
5. Le système vérifie que le statut du compte est "Actif".
6. Le système identifie le rôle de l'utilisateur.
7. Le système génère un token d'authentification (Sanctum).
8. Le système enregistre l'action `LOGIN_SUCCESS` dans l'historique.
9. L'utilisateur est redirigé vers le tableau de bord correspondant à son rôle.

### Scénarios alternatifs

- **4a.** Email ou mot de passe incorrect :
  4a.1. Le système incrémente le compteur de tentatives échouées pour cette IP.
  4a.2. Le système affiche "Email ou mot de passe incorrect."
  4a.3. Le système enregistre l'action `LOGIN_FAILED` dans l'historique.
  4a.4. Retour à l'étape 2.

- **5a.** Compte désactivé :
  5a.1. Le système affiche "Votre compte a été désactivé. Contactez l'administrateur."
  5a.2. Le système enregistre l'action `LOGIN_FAILED` (motif : compte désactivé).

### Exceptions

- **E1.** Plus de 5 tentatives échouées depuis la même IP en moins de 15 minutes : le système bloque temporairement les tentatives de connexion depuis cette IP et affiche "Trop de tentatives. Réessayez dans 15 minutes."
- **E2.** Erreur serveur lors de la génération du token : le système affiche un message d'erreur générique et logue l'exception sans exposer de détails techniques.

### Postconditions

- L'utilisateur est authentifié et dispose d'un token valide.
- L'action est tracée dans l'historique.

---

## UC-02 — Gestion des utilisateurs

| Champ | Détail |
|---|---|
| **Nom** | Gestion des utilisateurs (création) |
| **Acteur principal** | Administrateur |
| **Acteurs secondaires** | Système de notification (email), Historique |
| **Description** | Permet à l'Administrateur de créer un nouveau compte utilisateur avec un rôle spécifique. |
| **Préconditions** | L'Administrateur est authentifié et possède le rôle `administrateur`. |
| **Déclencheur** | L'Administrateur sélectionne "Ajouter un utilisateur" dans le module Utilisateurs. |

### Scénario principal

1. L'Administrateur accède au module Utilisateurs.
2. Il sélectionne l'option "Ajouter un utilisateur".
3. Il renseigne : nom, prénom, email, rôle, institution, téléphone (optionnel).
4. Il valide le formulaire.
5. Le système vérifie l'unicité de l'adresse email.
6. Le système génère un mot de passe temporaire sécurisé.
7. Le système enregistre le nouvel utilisateur avec statut "Actif".
8. Le système envoie une notification à l'utilisateur avec ses identifiants temporaires.
9. Le système enregistre l'action `CREATE_USER` dans l'historique.
10. Le système affiche une confirmation à l'Administrateur.

### Scénarios alternatifs

- **5a.** L'email existe déjà :
  5a.1. Le système affiche "Cette adresse email est déjà associée à un compte."
  5a.2. L'Administrateur corrige l'email ou annule l'opération.

- **3a.** Informations incomplètes (champ requis manquant) :
  3a.1. Le système signale les champs obligatoires en rouge sous chaque champ concerné.
  3a.2. Retour à l'étape 3.

### Exceptions

- **E1.** Échec d'envoi de la notification email : le compte est créé malgré tout ; l'Administrateur est informé que la notification n'a pas pu être envoyée et peut consulter/communiquer manuellement le mot de passe temporaire.

### Postconditions

- Le nouvel utilisateur est enregistré en base de données avec un rôle défini.
- Une entrée est créée dans l'historique.

---

## UC-03 — Désactivation d'un compte utilisateur

| Champ | Détail |
|---|---|
| **Nom** | Désactivation d'un compte utilisateur |
| **Acteur principal** | Administrateur |
| **Acteurs secondaires** | Historique |
| **Description** | Permet de révoquer l'accès d'un utilisateur sans supprimer ses données ni son historique. |
| **Préconditions** | L'Administrateur est authentifié. Le compte cible existe et est différent du compte de l'Administrateur connecté. |
| **Déclencheur** | L'Administrateur clique sur "Désactiver" depuis la fiche d'un utilisateur. |

### Scénario principal

1. L'Administrateur consulte la liste des utilisateurs.
2. Il sélectionne un utilisateur à désactiver.
3. Il clique sur "Désactiver le compte".
4. Le système affiche une modale de confirmation.
5. L'Administrateur confirme l'action.
6. Le système met à jour le statut de l'utilisateur (`statut = 0`).
7. Le système révoque tous les tokens actifs de cet utilisateur.
8. Le système enregistre l'action `DISABLE_USER` dans l'historique.
9. Le système affiche une confirmation.

### Scénarios alternatifs

- **5a.** L'Administrateur annule la confirmation : aucune modification n'est effectuée.

### Exceptions

- **E1.** Tentative de désactivation de son propre compte : le système bloque l'action et affiche "Vous ne pouvez pas désactiver votre propre compte."

### Postconditions

- Le compte est désactivé et ne peut plus s'authentifier.
- L'utilisateur, si connecté, est déconnecté immédiatement (token révoqué).

---

## UC-04 — Enregistrement d'un citoyen

| Champ | Détail |
|---|---|
| **Nom** | Enregistrement d'un citoyen |
| **Acteur principal** | Agent Judiciaire |
| **Acteurs secondaires** | Administrateur (accès équivalent), Historique |
| **Description** | Permet d'enregistrer les informations d'identité d'un citoyen dans la base centralisée, préalable à toute création de dossier judiciaire. |
| **Préconditions** | L'agent est authentifié avec le rôle `agent_judiciaire` ou `administrateur`. |
| **Déclencheur** | L'agent sélectionne "Ajouter un citoyen" dans le module Citoyens. |

### Scénario principal

1. L'agent accède au module Citoyens.
2. Il sélectionne "Ajouter un citoyen".
3. Il saisit : numéro national, nom, postnom, prénom, sexe, date de naissance, lieu de naissance, adresse, province.
4. Il valide le formulaire.
5. Le système vérifie l'unicité du numéro national.
6. Le système calcule automatiquement `est_mineur` à partir de la date de naissance.
7. Le système enregistre les données du citoyen.
8. Le système génère un identifiant interne.
9. Le système enregistre l'action `CREATE_CITOYEN` dans l'historique.
10. Le système confirme l'enregistrement et affiche la fiche du citoyen créé.

### Scénarios alternatifs

- **5a.** Le numéro national existe déjà :
  5a.1. Le système affiche une alerte de doublon avec un lien direct vers la fiche existante.
  5a.2. L'enregistrement est annulé.

### Exceptions

- **E1.** Date de naissance future ou invalide : validation bloquante avant soumission.
- **E2.** Caractères non autorisés dans le nom/prénom : message d'erreur précisant les caractères acceptés.

### Postconditions

- Le citoyen est enregistré de manière définitive (aucune suppression physique possible).
- Une entrée est créée dans l'historique.

---

## UC-05 — Recherche d'un citoyen

| Champ | Détail |
|---|---|
| **Nom** | Recherche d'un citoyen |
| **Acteur principal** | Agent Judiciaire, Magistrat |
| **Acteurs secondaires** | Aucun |
| **Description** | Permet de retrouver la fiche d'un citoyen déjà enregistré à partir de différents critères. |
| **Préconditions** | L'utilisateur est authentifié avec un rôle autorisé. |
| **Déclencheur** | L'utilisateur saisit des critères dans le module de recherche. |

### Scénario principal

1. L'utilisateur accède au module Recherche (ou Citoyens).
2. Il saisit le numéro national, ou une combinaison nom + prénom + date de naissance.
3. Le système exécute la recherche en base de données.
4. Le système affiche la liste des citoyens correspondants.
5. L'utilisateur sélectionne un citoyen dans les résultats.
6. Le système affiche la fiche complète du citoyen.

### Scénarios alternatifs

- **4a.** Plusieurs résultats correspondent (homonymes) :
  4a.1. Le système affiche tous les résultats avec NIN et date de naissance pour différenciation.

### Exceptions

- **E1.** Aucun citoyen trouvé : le système affiche "Aucun citoyen trouvé pour ces critères." et propose d'enregistrer un nouveau citoyen.

### Postconditions

- Le citoyen recherché est affiché, ou l'absence de résultat est clairement signalée.

---

## UC-06 — Création d'un dossier judiciaire

| Champ | Détail |
|---|---|
| **Nom** | Création d'un dossier judiciaire |
| **Acteur principal** | Agent Judiciaire |
| **Acteurs secondaires** | Historique |
| **Description** | Permet de créer un dossier judiciaire rattaché à un citoyen existant, point d'entrée pour l'enregistrement futur de condamnations. |
| **Préconditions** | Le citoyen concerné doit déjà exister dans le système. L'agent est authentifié. |
| **Déclencheur** | L'agent sélectionne "Créer un dossier" depuis la fiche d'un citoyen. |

### Scénario principal

1. L'agent recherche un citoyen (cf. UC-05).
2. Il sélectionne le citoyen concerné.
3. Il sélectionne "Créer un nouveau dossier judiciaire".
4. Il renseigne : juridiction, province, date de création, type d'affaire, observations.
5. Le système génère automatiquement le numéro de dossier (`DJ-YYYY-{PROV}-{NNNNN}`).
6. Le système enregistre le dossier avec le statut "Ouvert".
7. Le système enregistre l'action `CREATE_DOSSIER` dans l'historique.
8. Le système confirme la création et affiche le dossier créé.

### Scénarios alternatifs

- **2a.** Le citoyen n'existe pas encore dans le système :
  2a.1. Le système propose de créer le citoyen au préalable (renvoi vers UC-04).
  2a.2. Une fois le citoyen créé, l'agent reprend la création du dossier.

### Exceptions

- **E1.** Date de création postérieure à la date du jour : validation bloquante.

### Postconditions

- Le dossier judiciaire est créé et lié au citoyen.
- Le dossier peut désormais recevoir des condamnations.

---

## UC-07 — Clôture d'un dossier judiciaire

| Champ | Détail |
|---|---|
| **Nom** | Clôture d'un dossier judiciaire |
| **Acteur principal** | Agent Judiciaire |
| **Acteurs secondaires** | Historique |
| **Description** | Permet de marquer un dossier judiciaire comme clos, empêchant l'ajout de nouvelles condamnations. |
| **Préconditions** | Le dossier existe et a le statut "Ouvert". L'agent est authentifié. |
| **Déclencheur** | L'agent sélectionne "Clore le dossier" depuis la fiche du dossier. |

### Scénario principal

1. L'agent consulte la fiche d'un dossier judiciaire ouvert.
2. Il sélectionne "Clore le dossier".
3. Le système affiche une modale de confirmation.
4. L'agent confirme.
5. Le système met à jour le statut du dossier à "Clos" avec horodatage (`date_cloture`).
6. Le système enregistre l'action `UPDATE_DOSSIER` dans l'historique.
7. Le système confirme la clôture.

### Scénarios alternatifs

- **4a.** L'agent annule la confirmation : aucune modification n'est effectuée.

### Exceptions

- **E1.** Le dossier est déjà clos ou archivé : le bouton "Clore" n'est pas disponible.

### Postconditions

- Le dossier ne peut plus recevoir de nouvelles condamnations.
- Le dossier reste consultable en lecture.

---

## UC-08 — Enregistrement d'une condamnation

| Champ | Détail |
|---|---|
| **Nom** | Enregistrement d'une condamnation |
| **Acteur principal** | Agent Judiciaire |
| **Acteurs secondaires** | Historique |
| **Description** | Permet d'enregistrer une décision de condamnation au sein d'un dossier judiciaire ouvert. |
| **Préconditions** | Le dossier judiciaire cible existe et a le statut "Ouvert". L'agent est authentifié. |
| **Déclencheur** | L'agent sélectionne "Ajouter une condamnation" depuis la fiche d'un dossier. |

### Scénario principal

1. L'agent ouvre un dossier judiciaire (statut "Ouvert").
2. Il sélectionne "Ajouter une condamnation".
3. Il saisit : infraction, articles visés, peine, durée, amende (optionnel), tribunal, date de condamnation, caractère définitif (oui/non).
4. Il valide les données.
5. Le système vérifie que le dossier est toujours au statut "Ouvert".
6. Le système enregistre la condamnation.
7. Le système enregistre l'action `CREATE_CONDAMNATION` dans l'historique avec snapshot des données.
8. Le système confirme l'enregistrement.

### Scénarios alternatifs

- **3a.** Informations incomplètes :
  3a.1. Le système refuse l'enregistrement et signale les champs manquants.
  3a.2. Retour à l'étape 3.

### Exceptions

- **E1.** Le dossier cible est "Clos" ou "Archivé" : le système refuse l'opération avec le message "Ce dossier est clos. Aucune condamnation ne peut y être ajoutée."
- **E2.** Date de condamnation antérieure à la date de création du dossier : validation bloquante.

### Postconditions

- La condamnation est enregistrée de manière permanente (non supprimable).
- Si `est_definitive = true`, la condamnation devient non modifiable.

---

## UC-09 — Vérification des antécédents judiciaires

| Champ | Détail |
|---|---|
| **Nom** | Vérification des antécédents judiciaires |
| **Acteur principal** | Agent Judiciaire, Magistrat, Entreprise Autorisée |
| **Acteurs secondaires** | Historique |
| **Description** | Cas d'utilisation central du système. Permet à un utilisateur autorisé de vérifier instantanément si un citoyen possède des antécédents judiciaires. |
| **Préconditions** | L'utilisateur est authentifié avec un rôle autorisé à effectuer des vérifications. |
| **Déclencheur** | L'utilisateur accède au module Vérification et soumet les critères d'identification d'un citoyen. |

### Scénario principal

1. L'utilisateur accède au module Vérification.
2. Il saisit les informations d'identification du citoyen (NIN, ou nom + prénom + date de naissance).
3. Le système effectue la recherche du citoyen.
4. Le système consulte l'ensemble des dossiers judiciaires liés au citoyen.
5. Le système récupère les condamnations actives associées.
6. Le système génère le résultat de vérification (`vierge` ou `condamne`).
7. Le système crée un enregistrement `Verification` (référence, citoyen, opérateur, résultat, horodatage, IP).
8. Le système enregistre l'action `VERIFICATION` dans l'historique.
9. Le résultat est affiché à l'utilisateur.

### Scénarios alternatifs

- **3a.** Aucun citoyen trouvé :
  3a.1. Le système affiche "Aucun citoyen trouvé pour ces critères."
  3a.2. Aucun enregistrement de vérification n'est créé.

- **6a.** Le citoyen est mineur et l'acteur est une Entreprise Autorisée :
  6a.1. Le système masque le détail des condamnations.
  6a.2. Le système affiche "Consultation non autorisée pour un mineur."

### Exceptions

- **E1.** Erreur de connexion à la base de données : le système affiche un message d'erreur générique et logue l'incident technique sans exposer de détails au demandeur.

### Postconditions

- Le résultat de la vérification est disponible et affiché.
- Une trace immuable de l'opération est conservée dans `verifications` et `historiques`.

---

## UC-10 — Génération d'un rapport de vérification

| Champ | Détail |
|---|---|
| **Nom** | Génération d'un rapport de vérification |
| **Acteur principal** | Magistrat, Administrateur |
| **Acteurs secondaires** | Historique, Service de génération PDF |
| **Description** | Permet de produire un document PDF officiel à partir du résultat d'une vérification existante. |
| **Préconditions** | Une vérification a déjà été effectuée (UC-09). L'utilisateur est authentifié avec un rôle autorisé. |
| **Déclencheur** | L'utilisateur sélectionne "Générer rapport" depuis le résultat d'une vérification. |

### Scénario principal

1. L'utilisateur sélectionne "Générer rapport" depuis une vérification existante.
2. Le système vérifie qu'aucun rapport n'existe déjà pour cette vérification.
3. Le système collecte les informations nécessaires (citoyen, condamnations, opérateur).
4. Le système génère le document PDF structuré.
5. Le système enregistre le rapport en base de données avec référence unique.
6. Le système enregistre l'action `GENERATE_RAPPORT` dans l'historique.
7. Le rapport est affiché/proposé au téléchargement.

### Scénarios alternatifs

- **2a.** Un rapport existe déjà pour cette vérification :
  2a.1. Le système retourne directement le rapport existant sans en générer un nouveau.

### Exceptions

- **E1.** Échec de génération du PDF (erreur technique) : le système affiche "Une erreur est survenue lors de la génération du rapport. Veuillez réessayer." et logue l'erreur.

### Postconditions

- Le rapport est généré et associé de manière unique à la vérification source.

---

## UC-11 — Téléchargement d'un rapport

| Champ | Détail |
|---|---|
| **Nom** | Téléchargement d'un rapport |
| **Acteur principal** | Magistrat, Administrateur, Entreprise Autorisée |
| **Acteurs secondaires** | Historique |
| **Description** | Permet de télécharger un rapport déjà généré, via un accès sécurisé et authentifié. |
| **Préconditions** | Le rapport existe. L'utilisateur dispose des droits d'accès à ce rapport (propriétaire ou rôle habilité). |
| **Déclencheur** | L'utilisateur clique sur "Télécharger" depuis la liste des rapports. |

### Scénario principal

1. L'utilisateur accède à la liste de ses rapports (ou des rapports auxquels il a accès).
2. Il sélectionne un rapport.
3. Le système vérifie les droits d'accès de l'utilisateur sur ce rapport.
4. Le système sert le fichier PDF.
5. Le système enregistre l'action `DOWNLOAD_RAPPORT` dans l'historique.

### Scénarios alternatifs

- Aucun scénario alternatif identifié pour ce cas d'utilisation.

### Exceptions

- **E1.** L'utilisateur n'a pas les droits sur ce rapport (ex: Entreprise tentant d'accéder au rapport d'une autre entreprise) : le système retourne HTTP 403 avec message "Vous n'avez pas accès à ce document."
- **E2.** Le fichier physique est introuvable (incohérence système) : le système propose de régénérer le rapport à partir des données JSON conservées.

### Postconditions

- Le fichier PDF est transmis à l'utilisateur.
- Le téléchargement est tracé.

---

## UC-12 — Consultation de l'historique des opérations

| Champ | Détail |
|---|---|
| **Nom** | Consultation de l'historique des opérations |
| **Acteur principal** | Administrateur |
| **Acteurs secondaires** | Aucun |
| **Description** | Permet à l'Administrateur de consulter et filtrer l'ensemble des actions réalisées dans le système, à des fins d'audit et de supervision. |
| **Préconditions** | L'Administrateur est authentifié. |
| **Déclencheur** | L'Administrateur ouvre le module Historique. |

### Scénario principal

1. L'Administrateur ouvre le module Historique.
2. Le système affiche les opérations enregistrées (les plus récentes en premier), paginées.
3. L'Administrateur applique éventuellement des filtres (date, utilisateur, type d'action, module).
4. Le système affiche les résultats correspondants.
5. L'Administrateur peut consulter le détail d'une entrée (données avant/après si applicable).

### Scénarios alternatifs

- **3a.** L'Administrateur exporte les résultats filtrés en CSV :
  3a.1. Le système génère un fichier CSV téléchargeable des résultats actuels.

### Exceptions

- **E1.** Aucun historique disponible pour les filtres sélectionnés : le système affiche "Aucune activité enregistrée pour ces critères."

### Postconditions

- L'historique est consulté ; aucune donnée n'est modifiée (lecture seule stricte).

---

## UC-13 — Consultation du tableau de bord

| Champ | Détail |
|---|---|
| **Nom** | Consultation du tableau de bord |
| **Acteur principal** | Administrateur, Agent Judiciaire, Magistrat, Entreprise Autorisée |
| **Acteurs secondaires** | Aucun |
| **Description** | Affiche à l'utilisateur, dès sa connexion, une vue synthétique adaptée à son rôle. |
| **Préconditions** | L'utilisateur est authentifié. |
| **Déclencheur** | Connexion réussie ou clic sur "Tableau de bord" dans la navigation. |

### Scénario principal

1. L'utilisateur se connecte ou navigue vers le tableau de bord.
2. Le système identifie le rôle de l'utilisateur.
3. Le système charge les statistiques et raccourcis pertinents pour ce rôle.
4. Le système affiche le tableau de bord personnalisé.

### Scénarios alternatifs

- **3a.** Rôle Administrateur : statistiques globales (citoyens, dossiers, vérifications, utilisateurs).
- **3b.** Rôle Agent Judiciaire : mes dossiers récents, mes vérifications récentes.
- **3c.** Rôle Magistrat : vérifications récentes, rapports générés.
- **3d.** Rôle Entreprise : mes vérifications, résultats récents.

### Exceptions

- **E1.** Aucune donnée disponible (nouvel utilisateur) : affichage d'un état vide avec suggestions d'actions ("Effectuer ma première vérification").

### Postconditions

- Le tableau de bord est affiché avec des données à jour au moment du chargement.
