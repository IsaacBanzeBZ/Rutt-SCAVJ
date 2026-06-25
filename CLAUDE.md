# CLAUDE.md — Instructions pour l'IA de Développement

> **Projet :** SCVAJ — Système Centralisé de Vérification des Antécédents Judiciaires
> **Stack :** Laravel 11 + MySQL 8 + Tailwind CSS
> **Ce fichier est la référence absolue pour toute décision de développement.**
> **L'IA doit le lire en entier avant d'écrire la moindre ligne de code.**

---

## ⚠️ RÈGLES ABSOLUES (NON NÉGOCIABLES)

```
1. Ne jamais stocker un mot de passe en clair — toujours bcrypt
2. Ne jamais écrire de requêtes SQL brutes — utiliser Eloquent ORM
3. Ne jamais exposer les données judiciaires sans vérification de rôle
4. Ne jamais supprimer physiquement une donnée critique (voir DATA_DICTIONARY.md)
5. Ne jamais modifier la table historiques — INSERT ONLY
6. Toujours valider les données entrantes via Form Request Laravel
7. Toujours enregistrer une entrée dans historiques après chaque action métier
8. Ne jamais retourner un stack trace en production
9. Ne jamais committer de clés API, secrets, ou .env dans Git
10. Toujours paginer les listes (max 25 items/page)
```

---

## 1. Architecture du projet

### 1.1 Structure des dossiers Laravel

```
scvaj/
├── app/
│   ├── Console/
│   │   └── Commands/           # Commandes Artisan personnalisées
│   ├── Exceptions/
│   │   └── Handler.php         # Gestion globale des erreurs
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/            # Contrôleurs pour les endpoints API
│   │   │   │   ├── AuthController.php
│   │   │   │   ├── CitoyenController.php
│   │   │   │   ├── DossierJudiaireController.php
│   │   │   │   ├── CondamnationController.php
│   │   │   │   ├── VerificationController.php
│   │   │   │   ├── RapportController.php
│   │   │   │   └── HistoriqueController.php
│   │   │   └── Web/            # Contrôleurs pour les vues Blade
│   │   │       ├── DashboardController.php
│   │   │       └── UtilisateurController.php
│   │   ├── Middleware/
│   │   │   ├── CheckRole.php       # Vérification du rôle utilisateur
│   │   │   ├── LogApiAccess.php    # Log des accès API
│   │   │   └── EnsureUserIsActive.php # Vérif statut compte
│   │   └── Requests/           # Form Requests (validation)
│   │       ├── StoreUtilisateurRequest.php
│   │       ├── StoreCitoyenRequest.php
│   │       ├── StoreDossierRequest.php
│   │       ├── StoreCondamnationRequest.php
│   │       └── StoreVerificationRequest.php
│   ├── Models/
│   │   ├── Role.php
│   │   ├── Utilisateur.php
│   │   ├── Citoyen.php
│   │   ├── DossierJudiaire.php
│   │   ├── Condamnation.php
│   │   ├── Verification.php
│   │   ├── Rapport.php
│   │   └── Historique.php
│   ├── Policies/               # Autorisation fine (Laravel Policies)
│   │   ├── CitoyenPolicy.php
│   │   ├── DossierPolicy.php
│   │   └── VerificationPolicy.php
│   ├── Services/               # Logique métier (pas dans les contrôleurs)
│   │   ├── VerificationService.php
│   │   ├── RapportService.php
│   │   └── HistoriqueService.php
│   └── Http/Resources/         # API Resources (transformation JSON)
│       ├── CitoyenResource.php
│       ├── DossierResource.php
│       ├── CondamnationResource.php
│       └── VerificationResource.php
├── database/
│   ├── migrations/             # Une migration = une table
│   └── seeders/
│       ├── DatabaseSeeder.php
│       ├── RoleSeeder.php
│       └── AdminSeeder.php
├── resources/
│   └── views/
│       ├── layouts/
│       │   ├── app.blade.php       # Layout principal
│       │   └── auth.blade.php      # Layout authentification
│       ├── auth/
│       │   └── login.blade.php
│       ├── dashboard/
│       │   └── index.blade.php
│       ├── citoyens/
│       │   ├── index.blade.php
│       │   ├── create.blade.php
│       │   ├── edit.blade.php
│       │   └── show.blade.php
│       ├── dossiers/
│       ├── condamnations/
│       ├── verifications/
│       ├── rapports/
│       ├── utilisateurs/
│       └── historiques/
├── routes/
│   ├── web.php                 # Routes interface web (Blade)
│   └── api.php                 # Routes API REST (/api/v1/)
└── tests/
    ├── Feature/
    └── Unit/
```

---

## 2. Conventions de nommage

### 2.1 PHP / Laravel

| Élément | Convention | Exemple |
|---|---|---|
| Classes | PascalCase | `CitoyenController`, `DossierJudiaire` |
| Méthodes | camelCase | `getCondamnations()`, `verifierAntecedents()` |
| Variables | camelCase | `$citoyenId`, `$dateNaissance` |
| Constantes | UPPER_SNAKE_CASE | `MAX_RESULTATS_PAGE` |
| Tables BDD | snake_case pluriel | `dossiers_judiciaires` |
| Colonnes BDD | snake_case | `date_naissance`, `numero_national` |
| Routes (URL) | kebab-case | `/api/v1/dossiers-judiciaires` |
| Routes (name) | dot.notation | `citoyens.show`, `verifications.store` |
| Migrations | timestamp_snake | `2025_01_15_create_citoyens_table` |

### 2.2 Blade / Frontend

| Élément | Convention | Exemple |
|---|---|---|
| Composants Blade | kebab-case | `x-nav-link`, `x-alert` |
| Classes CSS (Tailwind) | utilitaires directs | `text-sm font-medium text-gray-700` |
| IDs HTML | kebab-case | `form-citoyen`, `btn-soumettre` |
| Variables JS | camelCase | `citoyenData`, `searchQuery` |

---

## 3. Règles de développement

### 3.1 Contrôleurs

```php
// ✅ BON : Contrôleur léger, logique dans le Service
class VerificationController extends Controller
{
    public function __construct(private VerificationService $verificationService) {}

    public function store(StoreVerificationRequest $request): JsonResponse
    {
        $resultat = $this->verificationService->effectuerVerification(
            $request->validated(),
            auth()->user()
        );
        return response()->json(['success' => true, 'data' => $resultat], 201);
    }
}

// ❌ MAUVAIS : Logique métier dans le contrôleur
class VerificationController extends Controller
{
    public function store(Request $request)
    {
        $citoyen = Citoyen::where('numero_national', $request->nin)->first();
        $dossiers = DossierJudiaire::where('citoyen_id', $citoyen->id)->get();
        // ... 50 lignes de logique ici — INTERDIT
    }
}
```

### 3.2 Modèles Eloquent

```php
// ✅ Définir toujours $fillable (jamais $guarded = [])
protected $fillable = ['nom', 'prenom', 'numero_national', ...];

// ✅ Définir les casts de types
protected $casts = [
    'date_naissance' => 'date',
    'est_mineur' => 'boolean',
    'statut' => 'boolean',
];

// ✅ Définir les hidden (données sensibles)
protected $hidden = ['mot_de_passe', 'remember_token'];

// ✅ Toujours définir les relations
public function dossiers(): HasMany
{
    return $this->hasMany(DossierJudiaire::class, 'citoyen_id');
}
```

### 3.3 Validation (Form Requests)

```php
// ✅ TOUJOURS utiliser un Form Request — jamais valider dans le contrôleur
class StoreCitoyenRequest extends FormRequest
{
    public function authorize(): bool
    {
        return $this->user()->can('create', Citoyen::class);
    }

    public function rules(): array
    {
        return [
            'numero_national' => ['required', 'string', 'max:20', 'unique:citoyens'],
            'nom' => ['required', 'string', 'max:100', 'regex:/^[A-Za-zÀ-ÿ\s\-\']+$/'],
            'prenom' => ['required', 'string', 'max:100'],
            'sexe' => ['required', 'in:M,F'],
            'date_naissance' => ['required', 'date', 'before:today'],
        ];
    }

    public function messages(): array
    {
        return [
            'numero_national.unique' => 'Ce numéro national est déjà enregistré dans le système.',
            'date_naissance.before' => 'La date de naissance doit être antérieure à aujourd\'hui.',
        ];
    }
}
```

### 3.4 Service Layer

```php
// ✅ Structure d'un Service
class VerificationService
{
    public function __construct(private HistoriqueService $historiqueService) {}

    public function effectuerVerification(array $data, Utilisateur $operateur): array
    {
        // 1. Récupérer le citoyen
        $citoyen = Citoyen::where('numero_national', $data['numero_national'])->firstOrFail();

        // 2. Récupérer les condamnations
        $condamnations = $this->getCodamnationsActives($citoyen);

        // 3. Créer l'enregistrement de vérification
        $verification = Verification::create([
            'citoyen_id' => $citoyen->id,
            'utilisateur_id' => $operateur->id,
            'resultat' => $condamnations->isEmpty() ? 'vierge' : 'condamne',
            'nombre_condamnations' => $condamnations->count(),
            'reference' => $this->genererReference(),
            'ip_origine' => request()->ip(),
        ]);

        // 4. Enregistrer dans l'historique
        $this->historiqueService->enregistrer(
            action: 'VERIFICATION',
            module: 'verifications',
            entite: $verification,
            utilisateur: $operateur,
            description: "Vérification antécédents citoyen #{$citoyen->id}"
        );

        return new VerificationResource($verification->load('citoyen', 'condamnations'));
    }
}
```

---

## 4. Format de réponse API

### 4.1 Standard de réponse JSON

```php
// ✅ Succès
{
    "success": true,
    "message": "Vérification effectuée avec succès.",
    "data": { ... },
    "meta": {
        "page": 1,
        "per_page": 25,
        "total": 150
    }
}

// ✅ Erreur de validation
{
    "success": false,
    "message": "Les données fournies sont invalides.",
    "errors": {
        "numero_national": ["Ce numéro national est déjà enregistré."],
        "date_naissance": ["La date de naissance est requise."]
    }
}

// ✅ Erreur serveur
{
    "success": false,
    "message": "Une erreur interne est survenue. Veuillez réessayer.",
    "code": "ERR_500"
}
```

### 4.2 Codes HTTP à utiliser

| Situation | Code | Usage |
|---|---|---|
| Succès lecture | 200 | GET réussi |
| Création réussie | 201 | POST réussi |
| Pas de contenu | 204 | DELETE réussi |
| Données invalides | 422 | Validation échouée |
| Non authentifié | 401 | Token manquant/expiré |
| Accès interdit | 403 | Rôle insuffisant |
| Non trouvé | 404 | Ressource inexistante |
| Trop de requêtes | 429 | Rate limit atteint |
| Erreur serveur | 500 | Erreur non gérée |

---

## 5. Sécurité

### 5.1 Authentification (Laravel Sanctum)

```php
// routes/api.php
Route::prefix('v1')->group(function () {
    // Routes publiques
    Route::post('/auth/login', [AuthController::class, 'login']);

    // Routes protégées
    Route::middleware(['auth:sanctum', 'ensure.user.active'])->group(function () {
        Route::post('/auth/logout', [AuthController::class, 'logout']);

        // Routes par rôle
        Route::middleware('role:administrateur')->group(function () {
            Route::apiResource('/utilisateurs', UtilisateurController::class);
        });

        Route::middleware('role:administrateur,agent_judiciaire')->group(function () {
            Route::apiResource('/citoyens', CitoyenController::class);
        });
    });
});
```

### 5.2 Middleware CheckRole

```php
class CheckRole
{
    public function handle(Request $request, Closure $next, string ...$roles): Response
    {
        if (!$request->user() || !in_array($request->user()->role->nom_role, $roles)) {
            return response()->json([
                'success' => false,
                'message' => 'Vous n\'avez pas les permissions nécessaires pour cette action.'
            ], 403);
        }
        return $next($request);
    }
}
```

### 5.3 Rate Limiting

```php
// app/Providers/AppServiceProvider.php
RateLimiter::for('api', function (Request $request) {
    return Limit::perMinute(60)->by($request->user()?->id ?: $request->ip());
});

RateLimiter::for('auth', function (Request $request) {
    return Limit::perMinute(5)->by($request->ip()); // Anti-bruteforce
});
```

### 5.4 Règles de sécurité supplémentaires

- **Headers de sécurité** : Configurer CSP, X-Frame-Options, X-Content-Type-Options
- **CORS** : Configurer `config/cors.php` — autoriser uniquement les origines connues
- **Logs** : Ne jamais logger les mots de passe ou tokens dans les fichiers de log
- **Uploads** : Valider le type MIME et la taille des fichiers uploadés (photos)
- **PDF** : Les rapports PDF sont servis via une route authentifiée, jamais exposés publiquement

---

## 6. Gestion de l'historique

### 6.1 HistoriqueService (à appeler après CHAQUE action métier)

```php
class HistoriqueService
{
    public function enregistrer(
        string $action,
        string $module,
        string $description,
        ?Model $entite = null,
        ?Utilisateur $utilisateur = null,
        ?array $donneesAvant = null,
        ?array $donneesApres = null
    ): void {
        Historique::create([
            'utilisateur_id' => $utilisateur?->id ?? auth()->id(),
            'action' => $action,
            'module' => $module,
            'entite_type' => $entite ? get_class($entite) : null,
            'entite_id' => $entite?->id,
            'description' => $description,
            'donnees_avant' => $donneesAvant ? json_encode($donneesAvant) : null,
            'donnees_apres' => $donneesApres ? json_encode($donneesApres) : null,
            'ip_adresse' => request()->ip(),
            'user_agent' => request()->userAgent(),
            'date_action' => now(),
        ]);
    }
}
```

---

## 7. Standards de qualité

### 7.1 Qualité de code

- **PSR-12** : Standard de codage PHP respecté
- **Méthodes** : Maximum 20 lignes par méthode
- **Contrôleurs** : Maximum 5 méthodes publiques (CRUD standard)
- **Services** : Une responsabilité unique par service
- **Commentaires** : DocBlocks sur toutes les méthodes publiques

### 7.2 Messages en français

```php
// ✅ Tous les messages visibles par l'utilisateur sont en français
'messages' => [
    'required' => 'Le champ :attribute est obligatoire.',
    'unique' => 'Cette valeur est déjà utilisée.',
    'email' => 'L\'adresse email n\'est pas valide.',
]
```

### 7.3 Transactions de base de données

```php
// ✅ TOUJOURS utiliser une transaction pour les opérations multi-tables
DB::transaction(function () use ($data, $operateur) {
    $citoyen = Citoyen::create($data['citoyen']);
    $dossier = DossierJudiaire::create([...$data['dossier'], 'citoyen_id' => $citoyen->id]);
    $this->historiqueService->enregistrer('CREATE_CITOYEN', 'citoyens', ...);
});
```

---

## 8. Stratégie de test

### 8.1 Tests à écrire (priorité MVP)

```
tests/
├── Feature/
│   ├── Auth/
│   │   ├── LoginTest.php           # Test connexion/déconnexion
│   │   └── RoleAccessTest.php      # Test accès par rôle
│   ├── Citoyens/
│   │   ├── CreateCitoyenTest.php
│   │   └── SearchCitoyenTest.php
│   ├── Verifications/
│   │   └── VerificationTest.php    # Test central du système
│   └── Rapports/
│       └── GenerateRapportTest.php
└── Unit/
    ├── VerificationServiceTest.php
    └── HistoriqueServiceTest.php
```

### 8.2 Template de test

```php
class VerificationTest extends TestCase
{
    use RefreshDatabase;

    public function test_agent_peut_verifier_citoyen_vierge(): void
    {
        $agent = Utilisateur::factory()->agentJudiciaire()->create();
        $citoyen = Citoyen::factory()->create();

        $response = $this->actingAs($agent, 'sanctum')
            ->postJson('/api/v1/verifications', [
                'numero_national' => $citoyen->numero_national,
            ]);

        $response->assertStatus(201)
            ->assertJson(['success' => true])
            ->assertJsonPath('data.resultat', 'vierge');
    }

    public function test_entreprise_ne_peut_pas_creer_citoyen(): void
    {
        $entreprise = Utilisateur::factory()->entreprise()->create();

        $response = $this->actingAs($entreprise, 'sanctum')
            ->postJson('/api/v1/citoyens', [...]);

        $response->assertStatus(403);
    }
}
```

---

## 9. Migrations

### 9.1 Ordre d'exécution des migrations

```
1. create_roles_table
2. create_utilisateurs_table
3. create_utilisateur_role_table
4. create_citoyens_table
5. create_dossiers_judiciaires_table
6. create_condamnations_table
7. create_verifications_table
8. create_rapports_table
9. create_historiques_table
10. create_personal_access_tokens_table (Sanctum)
```

### 9.2 Template de migration

```php
// ✅ Template à respecter
Schema::create('citoyens', function (Blueprint $table) {
    $table->id();
    $table->string('numero_national', 20)->unique();
    $table->string('nom', 100);
    $table->string('postnom', 100)->nullable();
    $table->string('prenom', 100);
    $table->enum('sexe', ['M', 'F']);
    $table->date('date_naissance');
    $table->string('lieu_naissance', 150);
    $table->string('adresse', 255)->nullable();
    $table->string('province', 100)->nullable();
    $table->string('nationalite', 50)->default('Congolaise');
    $table->string('photo_path', 255)->nullable();
    $table->boolean('est_mineur')->default(false);
    $table->timestamps();

    // Index
    $table->index('nom');
    $table->index('prenom');
    $table->index('date_naissance');
});
```

---

## 10. Interdictions formelles

```
❌ Ne JAMAIS utiliser dd() ou dump() en dehors du développement local
❌ Ne JAMAIS utiliser DB::statement() pour des requêtes de données
❌ Ne JAMAIS utiliser $request->all() sans validation
❌ Ne JAMAIS désactiver la vérification CSRF
❌ Ne JAMAIS mettre des secrets dans le code source
❌ Ne JAMAIS retourner les données d'un mineur à une Entreprise
❌ Ne JAMAIS permettre la suppression physique de citoyens, dossiers ou condamnations
❌ Ne JAMAIS bypasser le middleware d'authentification pour un endpoint métier
❌ Ne JAMAIS modifier un enregistrement Historique
❌ Ne JAMAIS ignorer les erreurs — toujours les logger
```

---

## 11. Configuration de l'environnement (.env)

### Variables requises

```env
APP_NAME="SCVAJ"
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000
APP_TIMEZONE=Africa/Lubumbashi
APP_LOCALE=fr

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=scvaj_db
DB_USERNAME=root
DB_PASSWORD=

SANCTUM_STATEFUL_DOMAINS=localhost:3000,localhost:8000

LOG_CHANNEL=daily
LOG_LEVEL=debug

FILESYSTEM_DISK=local
RAPPORTS_DISK=local
```

---

## 12. Commandes de démarrage du projet

```bash
# Installation
composer install
npm install

# Configuration
cp .env.example .env
php artisan key:generate

# Base de données
php artisan migrate
php artisan db:seed

# Développement
php artisan serve
npm run dev

# Tests
php artisan test
php artisan test --filter=VerificationTest

# Cache (production)
php artisan config:cache
php artisan route:cache
php artisan view:cache
```
