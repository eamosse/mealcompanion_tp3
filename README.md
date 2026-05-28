# TP mutualisé — Navigation + Architecture multi-module + Persistance (Modules 3 & 5)

> **MealCompanion** — passer d'une app mono-module à une app multi-écrans, multi-module, offline-first
> **Prérequis** : TP "État + Réseau" terminé (tag `tp-state-reseau-done`). L'app affiche TheMealDB et gère Loading/Success/Error.
> Repartir du tp précédent - changer le remote pour pointer vers ce répo 
> Copier le readme 
---

## Objectifs pédagogiques

À la fin de ce TP, vous saurez :

1. Mettre en place un **NavHost** + **routes type-safe** avec `@Serializable`.
2. Récupérer des arguments dans un ViewModel via `SavedStateHandle.toRoute()`.
3. Maîtriser `popUpTo`, `launchSingleTop`, `saveState` / `restoreState`.
4. **Découper une app Android en modules Gradle** avec des frontières de visibilité strictes.
5. Comprendre **pourquoi** un DTO ne doit pas être visible depuis la couche UI (et **comment** l'imposer par la structure).
6. Implémenter Room (`@Entity`, `@Dao`, `@Database`) et DataStore.
7. Appliquer le pattern **Single Source of Truth** (Room observe, le réseau alimente).
8. Brancher des **deeplinks**, un **partage natif**, et autres intégrations Android.

---

# Partie 1 — Navigation type-safe

## 1.1 Ajouter Navigation Compose

Dans `libs.versions.toml` :

```toml
[versions]
navigationCompose = "2.8.4"

[libraries]
androidx-navigation-compose = { module = "androidx.navigation:navigation-compose", version.ref = "navigationCompose" }
```

Ajoutez la dépendance dans `:app/build.gradle.kts`. Le plugin `kotlinx-serialization` est déjà là depuis le TP1 — on en a besoin pour les routes type-safe.

---

## 1.2 Déclarer les routes type-safe

Créez `meals/ui/navigation/Routes.kt` :

```kotlin
sealed interface Route {
    @Serializable data object MealList : Route
    @Serializable data class MealDetail(val id: String) : Route
    @Serializable data object Favorites : Route
}
```

> **Pourquoi des `@Serializable` ?** Compose Navigation 2.8+ sérialise les objets de route pour les passer dans le Bundle d'arguments. Un `data object` n'a pas d'arguments, un `data class` les porte directement comme propriétés.

---

## 1.3 Construire le NavHost

Créez `meals/ui/navigation/MealNavHost.kt` :

```kotlin
@Composable
fun MealNavHost(
    navController: NavHostController = rememberNavController(),
    modifier: Modifier = Modifier
) {
    NavHost(
        navController = navController,
        startDestination = Route.MealList,
        modifier = modifier
    ) {
        composable<Route.MealList> {
            MealListRoute(
                onMealClick = { id -> navController.navigate(Route.MealDetail(id)) },
                onOpenFavorites = { navController.navigate(Route.Favorites) }
            )
        }

        composable<Route.MealDetail> {
            MealDetailRoute(
                onBack = { navController.popBackStack() }
            )
        }

        composable<Route.Favorites> {
            FavoritesRoute(
                onMealClick = { id -> navController.navigate(Route.MealDetail(id)) },
                onBack = { navController.popBackStack() }
            )
        }
    }
}
```

Branchez-le dans `MainActivity` :

```kotlin
setContent {
    MealCompanionTheme {
        MealNavHost()
    }
}
```

---

## 1.4 Adapter `MealListRoute` pour propager les callbacks

```kotlin
@Composable
fun MealListRoute(
    onMealClick: (String) -> Unit,
    onOpenFavorites: () -> Unit,
    viewModel: MealListViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    MealListScreen(
        uiState = uiState,
        onMealClick = onMealClick,
        onOpenFavorites = onOpenFavorites,
        onRetry = viewModel::refresh
    )
}
```

> **Contrainte d'architecture** : le composable Screen ne reçoit **pas** le `NavController`. Il reçoit des callbacks `() -> Unit` ou `(String) -> Unit`. Le `NavController` reste dans `MealNavHost`.

Dans `MealListScreen`, propagez `onMealClick` jusqu'aux items (`MealRow`).

---

## 1.5 Créer `MealDetailScreen` + ViewModel avec arguments

`meals/ui/detail/MealDetailViewModel.kt` :

```kotlin
@HiltViewModel
class MealDetailViewModel @Inject constructor(
    savedStateHandle: SavedStateHandle,
    private val repository: MealRepository
) : ViewModel() {

    private val args: Route.MealDetail = savedStateHandle.toRoute()

    private val _uiState = MutableStateFlow<MealDetailUiState>(MealDetailUiState.Loading)
    val uiState: StateFlow<MealDetailUiState> = _uiState.asStateFlow()

    init {
        load()
    }

    private fun load() = viewModelScope.launch {
        _uiState.value = MealDetailUiState.Loading
        _uiState.value = when (val r = repository.getMealById(args.id)) {
            is NetworkResult.Success -> MealDetailUiState.Success(r.data)
            is NetworkResult.Error   -> MealDetailUiState.Error(r.message)
        }
    }
}
```

> Vous devez ajouter `suspend fun getMealById(id: String): NetworkResult<Meal>` à votre `MealRepository` interface, et l'implémenter dans `DefaultMealRepository` en appelant `api.lookup(id)`.

Côté écran (à vous d'écrire) :

- `MealDetailUiState.kt` avec une `sealed interface` Loading/Success(Meal)/Error.
- `MealDetailScreen.kt` stateless qui reçoit `uiState`, `onBack`, et un futur `onShare` / `onFavoriteToggle`.
- `MealDetailRoute.kt` qui collecte le state et passe à l'écran.

L'écran doit afficher au minimum : nom de la recette, image (utilisez **Coil** : `io.coil-kt:coil-compose`), zone d'origine, catégorie, instructions.

---

## 1.6 Tester la navigation

Lancez l'app, vérifiez :

- Cliquer sur une recette ouvre `MealDetailScreen` avec les bonnes données.
- Le bouton retour système revient à la liste.
- Tourner l'écran sur le détail : l'ID est conservé (merci `SavedStateHandle`).
- La navigation vers Favoris (depuis un bouton de la TopAppBar par exemple) fonctionne.

**Anti-pattern à NE PAS commettre** : `MealListScreen(navController = navController)`. Le composable Screen ne doit pas connaître la navigation. Si vous l'avez fait, refactorez maintenant.

`git commit -m "tp: partie 1 — navigation type-safe "`

---

# Partie 2 — Refonte multi-module 

## 2.1 Pourquoi ?

Aujourd'hui, votre projet a **un seul module** : `:app`. Tout le code y vit ensemble : DTOs, Entities (à venir), ViewModels, composables. Cela pose plusieurs problèmes :

- Un composable peut **accidentellement importer un `MealDto`** et la frontière DTO/Domain se brise.
- Le temps de build est linéaire : modifier un composable recompile tout.
- Les responsabilités sont visibles **par convention** (le package), pas **imposées** (la visibilité Kotlin ne s'arrête pas aux packages).

Un découpage en modules Gradle **impose** ces frontières : si `:app` ne déclare pas de dépendance vers `:api`, alors le compilateur **refuse** d'importer `MealDto` depuis un composable. C'est la garantie qu'on cherche.

---

## 2.2 Architecture cible

```
┌──────────────────────────────────┐
│              :app                │  UI, ViewModels, Navigation
│   (voit :data + :shared)         │
└──────────────────────────────────┘
              │
              ▼
┌──────────────────────────────────┐
│             :data                │  Repository (impl), orchestration
│   (voit :api + :persistence      │
│    + :shared)                    │
└──────────────────────────────────┘
       │                  │
       ▼                  ▼
┌──────────────┐   ┌───────────────────┐
│    :api      │   │    :persistence   │
│ Retrofit+DTO │   │ Room+Entities     │
│ Mappers      │   │ Mappers           │
│ (voit        │   │ (voit :shared)    │
│  :shared)    │   │                   │
└──────────────┘   └───────────────────┘
              ┌──────────┐
              │ :shared  │   Modèles domaine, contrat Repository
              │          │   (ne voit personne)
              └──────────┘
```

**Règles de visibilité** (imposées par les dépendances Gradle) :

- `:shared` est la **feuille** : il ne dépend de rien d'autre. Y vivent les **modèles métier** (`Meal`, `Ingredient`, `Category`) et l'**interface** `MealRepository`.
- `:api` ne voit que `:shared`. Ses DTOs (`MealDto`, `MealsResponse`) sont **invisibles** depuis `:data`, `:app`.
- `:persistence` ne voit que `:shared`. Ses Entities (`FavoriteMealEntity`) sont **invisibles** depuis `:data`, `:app`.
- `:data` voit `:api`, `:persistence`, `:shared`. Il **est le seul** à pouvoir orchestrer les deux sources.
- `:app` voit `:data` et `:shared`. Il ne voit **ni** `:api`, **ni** `:persistence`.

> **Conséquence forte** : un composable qui essaie d'importer `MealDto` aura une erreur de compilation **Unresolved reference**. Mission accomplie.

---

## 2.3 Préparer la migration

Avant de découper, faites un commit : `git commit -am "tp: avant refonte multi-module"`. C'est votre filet de sécurité.

## 2.4 Créer le module `:shared`

```bash
> Passer en mode Project sur Android Studio
> Clique droit sur le projet > nouveau > Module 
> Dans le type, choisissez Android Library
> Nommez le module : shared
> Utiliser le même package que dans :app
```
Dans `settings.gradle.kts`, ajoutez :

```kotlin
include(":app", ":shared")
```

Déplacez maintenant **dans `:shared`** :

- `meals/domain/model/Meal.kt`
- `meals/domain/model/Ingredient.kt` (si existant)
- `meals/domain/repository/MealRepository.kt` (l'**interface**, pas l'impl)
- `core/common/NetworkResult.kt`

---

## 2.5 Créer le module `:api`

```bash
> Répéter les mêmes opérations que `:shared`
```

`api/build.gradle.kts` :

```kotlin


dependencies {
    api(project(":shared"))            // ⚠️ api : :shared est visible aux consommateurs
    implementation(libs.retrofit)
    implementation(libs.retrofit.kotlinx.serialization)
    implementation(libs.okhttp)
    implementation(libs.okhttp.logging)
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

> **`api(project(":shared"))` vs `implementation(...)`** : on utilise `api` parce que les méthodes du `MealRepository` (qui vivent dans `:shared`) doivent rester visibles pour les modules qui consomment `:api`. Pour les libs **internes** à `:api` (Retrofit, OkHttp), on utilise `implementation` : aucun consommateur de `:api` ne doit voir `Retrofit` ou `MealDto`.

Dans `settings.gradle.kts`, ajoutez `":api"`.

Déplacez **dans `:api`** :

- `meals/data/remote/dto/` (tous les DTOs) → en `internal` !
- `meals/data/remote/api/MealApi.kt` → garde sa visibilité (les implémentations le créent)
- `meals/data/mapper/MealMapper.kt` → en `internal` !
- `di/NetworkModule.kt`

**Action importante** : passez tous les DTOs et le `MealMapper` en `internal` :

```kotlin
@Serializable
internal data class MealDto(...)

internal class MealMapper @Inject constructor() { ... }
```

> **Pourquoi `internal` ?** Parce que les DTOs ne sont utiles **qu'à l'intérieur de `:api`**. En `internal`, Kotlin les rend invisibles aux autres modules — même si quelqu'un ajoutait par erreur `implementation(project(":api"))` dans `:app`, il ne pourrait pas importer `MealDto`.

Le `MealApi` reste `public` parce que le module `:data` doit pouvoir injecter `MealApi`. Mais pour exposer `MealApi` de façon propre, créez une **façade** :

```kotlin
// :api → MealRemoteDataSource.kt (public)
interface MealRemoteDataSource {
    suspend fun getMealsByCategory(category: String): NetworkResult<List<Meal>>
    suspend fun getMealById(id: String): NetworkResult<Meal>
    suspend fun searchMeals(query: String): NetworkResult<List<Meal>>
    suspend fun getCategories(): NetworkResult<List<String>>
}

// :api → DefaultMealRemoteDataSource.kt (internal)
internal class DefaultMealRemoteDataSource @Inject constructor(
    private val api: MealApi,
    private val mapper: MealMapper
) : MealRemoteDataSource { /* ... */ }
```

> **Bénéfice** : maintenant `:data` injecte un `MealRemoteDataSource` (qui retourne du domaine), il ne sait même pas que Retrofit existe.

---

## 2.6 Créer le module `:persistence`

Même logique que `:api`.

`persistence/build.gradle.kts` :

```kotlin
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

dependencies {
    api(project(":shared"))
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    implementation(libs.androidx.datastore.preferences)
    ksp(libs.androidx.room.compiler)
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

Le module sera **vide** au début (vous allez le remplir dans la Partie 3). Créez tout de même les packages :

```
persistence/src/main/kotlin/com/<univ>/mealcompanion/persistence/
├── db/             # MealDb (à créer Partie 3)
├── entity/         # FavoriteMealEntity (à créer Partie 3) — INTERNAL
├── dao/            # FavoriteMealDao (à créer Partie 3) — INTERNAL
├── mapper/         # Entity → Domain — INTERNAL
├── datastore/      # UserPrefsRepository (à créer Partie 3)
└── di/             # DatabaseModule, DataStoreModule
```

Et la **façade publique** :

```kotlin
// :persistence → FavoritesLocalDataSource.kt (public)
interface FavoritesLocalDataSource {
    fun observeFavorites(): Flow<List<Meal>>
    suspend fun toggleFavorite(meal: Meal)
    suspend fun isFavorite(id: String): Boolean
}
```

---

## 2.7 Créer le module `:data`

`data/build.gradle.kts` :

```kotlin
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.ksp)
    alias(libs.plugins.hilt)
}

dependencies {
    api(project(":shared"))
    implementation(project(":api"))
    implementation(project(":persistence"))
    implementation(libs.hilt.android)
    ksp(libs.hilt.compiler)
}
```

> **`implementation` et pas `api`** pour `:api` et `:persistence`. C'est crucial : `:data` les utilise en interne, mais `:app` **ne doit pas** y avoir accès transitivement.

Dans `:data`, créez `DefaultMealRepository` (réécrit pour orchestrer la source distante **et** la source locale) :

```kotlin
class DefaultMealRepository @Inject constructor(
    private val remote: MealRemoteDataSource,
    private val favorites: FavoritesLocalDataSource
) : MealRepository {

    override suspend fun getMealsByCategory(category: String): NetworkResult<List<Meal>> =
        remote.getMealsByCategory(category)

    override suspend fun getMealById(id: String): NetworkResult<Meal> =
        remote.getMealById(id)

    override suspend fun searchMeals(query: String): NetworkResult<List<Meal>> =
        remote.searchMeals(query)

    override fun observeFavorites(): Flow<List<Meal>> = favorites.observeFavorites()

    override suspend fun toggleFavorite(meal: Meal) = favorites.toggleFavorite(meal)
}
```

(L'interface `MealRepository` côté `:shared` doit être enrichie de `observeFavorites` et `toggleFavorite`.)

Ajoutez `di/RepositoryModule.kt` qui `@Binds` `DefaultMealRepository` à `MealRepository`.

---

## 2.8 Nettoyer le module `:app`

`app/build.gradle.kts` ne doit plus déclarer **que** :

```kotlin
dependencies {
    implementation(project(":shared"))
    implementation(project(":data"))

    // UI, Compose, Hilt-Android, Navigation, Coil, ViewModel, etc.
}
```

**Pas** de Retrofit, **pas** de Room, **pas** de DataStore directement.

Si Gradle se plaint de classes introuvables (`MealDto`, `FavoriteMealEntity`...) **c'est gagné** : les frontières fonctionnent. Vous devez résoudre en passant par les façades (`MealRepository`, `MealRemoteDataSource`, `FavoritesLocalDataSource`).

---

## 2.9 Test de validation

Lancez `./gradlew :app:assembleDebug` puis l'app sur device. Tout doit fonctionner comme avant (Partie 1), mais avec une structure de modules.

Test critique : dans un composable, essayez `import com.<univ>.mealcompanion.api.dto.MealDto`. Le build **doit échouer** :

```
Unresolved reference 'MealDto'
```

Si ça compile, vos frontières fuient — vérifiez vos dépendances `api` vs `implementation` et vos modificateurs `internal`.

`git commit -m "tp: partie 2 — refonte multi-module OK"`

---

# Partie 3 — Persistance + bonus

Maintenant que les frontières sont en place, vous implémentez **dans le bon module** chaque concept. Choisissez **au moins 4 cas** parmi ci-dessous (les 3 premiers sont **obligatoires**).

---

## Cas 1 — Favoris (Room) [obligatoire]

**Module concerné** : `:persistence` pour la plomberie, `:data` pour l'exposition, `:app` pour l'UI.

**À implémenter** :

1. Dans `:persistence/entity/`, créer `FavoriteMealEntity` (id, name, thumbUrl, area, category, addedAt). Marquer la classe `internal`.
2. Dans `:persistence/dao/`, créer `FavoriteMealDao` `internal` avec :
   - `fun observeAll(): Flow<List<FavoriteMealEntity>>`
   - `suspend fun upsert(entity: FavoriteMealEntity)`
   - `suspend fun delete(id: String)`
   - `suspend fun exists(id: String): Boolean`
3. Dans `:persistence/db/`, créer `MealDb` (RoomDatabase) avec version 1.
4. Dans `:persistence/di/DatabaseModule.kt`, fournir la DB en `@Singleton` et le DAO.
5. Dans `:persistence/mapper/FavoriteMapper.kt` `internal`, écrire `toDomain(entity): Meal` et `toEntity(meal): FavoriteMealEntity`.
6. Dans `:persistence`, écrire `DefaultFavoritesLocalDataSource : FavoritesLocalDataSource` `internal` qui orchestre DAO + Mapper.
7. Dans `:persistence/di/`, `@Binds` la façade à son implémentation.
8. Côté UI (`:app`) : créer `FavoritesViewModel` qui observe `repository.observeFavorites()` et expose un `StateFlow<FavoritesUiState>`.
9. `FavoritesScreen.kt` + `FavoritesRoute.kt`, déjà branchés dans le NavHost (Partie 1).
10. Sur `MealDetailScreen`, ajouter un bouton **cœur** qui :
   - reflète l'état favori (observé via `Flow`),
   - bascule l'état au clic via le ViewModel.

**Critère de validation** : ajoutez un favori, fermez l'app, relancez. Le favori est toujours là. Allez sur l'écran Favoris : il s'affiche, et il **disparaît instantanément** quand vous décochez le cœur depuis le détail (Flow + Room = réactivité gratuite, slide 6 du Module 5).

---

## Cas 2 — DataStore : dernière catégorie consultée [obligatoire]

**Module concerné** : `:persistence` pour la plomberie, `:data` pour l'expose, `:app` pour la consommation.

**À implémenter** :

1. Dans `:persistence/datastore/UserPreferencesDataSource.kt` :

```kotlin
interface UserPreferencesDataSource {
    val lastCategory: Flow<String?>
    suspend fun setLastCategory(category: String)
}
```

Implémentation `internal` qui utilise `preferencesDataStore("user_prefs")`.

2. Fournir via Hilt dans `:persistence/di/DataStoreModule.kt`.
3. Dans `MealRepository` (`:shared`), exposer `val lastCategory: Flow<String?>` et `suspend fun setLastCategory(c: String)`. Implémenter dans `:data`.
4. Dans `MealListViewModel`, au démarrage, lire `lastCategory` ; à chaque changement de catégorie, sauvegarder.

**Critère** : sélectionnez "Beef", fermez l'app, relancez. La liste s'ouvre sur "Beef".

---

## Cas 3 — Single Source of Truth [obligatoire]

**Module concerné** : `:persistence` + `:data`.

**But** : la liste de recettes par catégorie doit s'afficher **instantanément depuis Room** dès le 2ᵉ lancement, et se rafraîchir en arrière-plan via l'API.

**À implémenter** :

1. Ajouter une entité `CachedMealEntity` (`internal`) dans `:persistence`, avec un champ `category` et `cachedAt: Long`.
2. DAO `internal` avec :
   - `fun observeByCategory(category: String): Flow<List<CachedMealEntity>>`
   - `suspend fun replaceCategory(category: String, items: List<CachedMealEntity>)` (en transaction : `DELETE WHERE category = ?` puis `INSERT`)
3. Côté `:data`, dans `DefaultMealRepository`, transformer `getMealsByCategory` :

```kotlin
override fun observeMealsByCategory(category: String): Flow<List<Meal>> = flow {
    emitAll(localCache.observeByCategory(category).map { it.map(::toDomain) })
}.onStart {
    refreshCategory(category)
}

private suspend fun refreshCategory(category: String) {
    when (val r = remote.getMealsByCategory(category)) {
        is NetworkResult.Success -> localCache.replaceCategory(category, r.data.map(::toEntity))
        is NetworkResult.Error   -> { /* log, événement, mais on ne crash pas */ }
    }
}
```

4. Côté ViewModel, passer de `suspend` + `MutableStateFlow` à une `StateFlow` construite via `repository.observeMealsByCategory(cat).map { ... }.stateIn(...)`.

**Critère** : passez en mode avion **après** un premier chargement réussi, tuez l'app, relancez. La liste de la dernière catégorie consultée **s'affiche**, depuis Room.

> Conseillé : montrer un `Snackbar` "Affichage hors-ligne" si le refresh échoue. Réutilisez le pattern du TP précédent.

---

## Cas 4 — Deeplink vers une recette

**Module concerné** : `:app`.

**But** : `adb shell am start -a android.intent.action.VIEW -d "mealapp://meal/52772"` ouvre directement l'écran détail sur la recette 52772.

**À implémenter** :

1. Dans `AndroidManifest.xml`, ajouter un `<intent-filter>` à `MainActivity` :

```xml
<intent-filter android:autoVerify="false">
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="mealapp" />
</intent-filter>
```

2. Dans `MealNavHost`, attacher un `navDeepLink` à `composable<Route.MealDetail>` :

```kotlin
composable<Route.MealDetail>(
    deepLinks = listOf(navDeepLink { uriPattern = "mealapp://meal/{id}" })
) { /* ... */ }
```

3. Tester avec `adb shell am start -W -a android.intent.action.VIEW -d "mealapp://meal/52772" <your_package>.mealcompanion`.

**Critère** : l'app s'ouvre directement sur le détail de la recette 52772, et le bouton retour revient à la liste (ou ferme l'app si la stack est vide — c'est OK).

**Bonus** : ajouter un deeplink HTTPS (App Link) pour `https://mealcompanion.example/meal/{id}` — nécessite `android:autoVerify="true"` et un fichier `.well-known/assetlinks.json` (non testable sans domaine, mais à coder).

---

## Cas 5 — Partage natif d'une recette

**Module concerné** : `:app`.

**But** : depuis `MealDetailScreen`, un bouton **Partager** ouvre le sélecteur Android (`Intent.ACTION_SEND`) avec le nom de la recette + un lien `mealapp://meal/{id}` pré-rempli.

**À implémenter** :

1. Dans `MealDetailRoute`, exposer un callback `onShare: (Meal) -> Unit`.
2. Dans le Route, récupérer `LocalContext.current` et déclencher :

```kotlin
val context = LocalContext.current
val onShare: (Meal) -> Unit = { meal ->
    val intent = Intent(Intent.ACTION_SEND).apply {
        type = "text/plain"
        putExtra(Intent.EXTRA_TEXT, "Découvrez la recette ${meal.name} : mealapp://meal/${meal.id}")
    }
    context.startActivity(Intent.createChooser(intent, "Partager la recette"))
}
```

3. Dans `MealDetailScreen`, ajouter une icône Share dans la TopAppBar qui appelle `onShare`.

**Critère** : cliquer sur l'icône ouvre le panneau de partage Android ; partager dans Messages affiche bien le texte attendu. Bonus : le partage récupéré dans une autre app ouvre `mealapp://meal/{id}` qui réouvre votre app sur la bonne recette.

---

## Cas 6 — Bottom navigation (Liste / Favoris) avec préservation d'état

**Module concerné** : `:app`.

**But** : remplacer le bouton "Favoris" de la TopAppBar par une vraie barre de navigation en bas, avec deux onglets `Recettes` et `Favoris`. Quand on revient sur Recettes, **la position de scroll est préservée**.

**À implémenter** :

1. Définir un `sealed interface TopLevelDestination` avec `MealList` et `Favorites`.
2. Dans `MealNavHost`, encapsuler le `NavHost` dans un `Scaffold(bottomBar = { ... })`.
3. Le clic sur un onglet utilise `popUpTo(graph.findStartDestination()) { saveState = true }`, `launchSingleTop = true`, `restoreState = true`. Référence : slide 8 du Module 3.

**Critère** : faire défiler la liste, basculer sur Favoris, revenir : le scroll est restauré.

---

## Cas 7 — Migration Room v1 → v2

**Module concerné** : `:persistence`.

**But** : ajouter une colonne `note: String?` à `FavoriteMealEntity` sans perdre les favoris existants.

**À implémenter** :

1. Ajouter le champ à l'entité.
2. Incrémenter `version = 2` dans `@Database`.
3. Écrire un objet `MIGRATION_1_2` :

```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE favorite_meals ADD COLUMN note TEXT")
    }
}
```

4. L'ajouter au builder.
5. Tester : installer la v1 (commit précédent), ajouter des favoris, upgrade vers v2, vérifier qu'ils sont **toujours là**.

**Bonus** : exposer un `TextField` "note personnelle" sur la fiche détail si la recette est favorite, qui écrit dans cette nouvelle colonne.

---

## Cas 8 — Test d'instrumentation du DAO avec Turbine

**Module concerné** : `:persistence`.

**À implémenter** :

1. Ajouter `androidTestImplementation` : `androidx.room:room-testing`, `app.cash.turbine:turbine`, `kotlinx-coroutines-test`.
2. Écrire `FavoriteMealDaoTest` (slide 11 du Module 5) avec :
   - `Room.inMemoryDatabaseBuilder(...)` dans `@Before`.
   - Un test `upsert_emitsNewItem` qui utilise `dao.observeAll().test { awaitItem() ... }`.
   - Un test `delete_removesItem`.

**Critère** : `./gradlew :persistence:connectedAndroidTest` passe au vert.

---
