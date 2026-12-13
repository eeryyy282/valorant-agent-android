# Valorant Agent Android

Native Android application built with Kotlin, Clean Architecture, and a multi-module structure (including Dynamic Feature Modules) for exploring Valorant agents, reading Valorant-related news, bookmarking favorite agents, and customizing a local user profile.

The app consumes agent data from the public [Valorant API](https://valorant-api.com/v1/) and gaming news from [NewsAPI](https://newsapi.org/), with offline-first Room caching encrypted via SQLCipher and automated CI checks on CircleCI.

## Key Features

- **Home Dashboard (`HomeFragment`):** Displays a featured Valorant agent card with dynamic gradient backgrounds parsed from API color tokens, a horizontal top agents carousel, and a vertical Valorant news feed (`q=valorant`, sorted by `publishedAt`) that opens full articles in the device browser.
- **Agent Directory & Search (`AgentFragment`):** Highlights a randomly selected Agent of the Day card, lists all cached agents, and supports live search filtering directly against the local Room database.
- **Agent Detail, Bookmarks & Sharing (`DetailAgentActivity`):** Presents full agent portraits, icons, developer names, descriptions, and gradient backgrounds, with a favorite toggle persisted in Room and a native share sheet (`Intent.ACTION_SEND`).
- **Favorites Dynamic Feature (`:favorite`):** Launched from the main screen floating action button via the deep link `valorantagentandroid://favorite`, displaying bookmarked agents in a 2-column grid with empty-state handling and detail navigation.
- **Settings & On-Demand Profile Editor (`SettingsFragment` + `:profile`):** Persists dark mode preferences in Jetpack DataStore and applies theme updates across activities via `AppCompatDelegate`. Tapping Edit Profile launches the on-demand `:profile` module (`valorantagentandroid://profile`) to update username, bio, and select an agent icon avatar from a 4-column grid with confirmation prompts.
- **Offline-First Caching & Transport Security:** Uses a generic `NetworkBoundResource` flow to cache agents (`Agent.db`) and news articles (`News.db`) in SQLCipher-encrypted Room databases, alongside OkHttp TLS `CertificatePinner` for `valorant-api.com` and `newsapi.org`.

## Multi-Module & Clean Architecture

The repository is organized into four Gradle modules separating the base application, shared core layers, and dynamic feature modules:

| Module | Gradle Plugin | Role & Dependencies |
| --- | --- | --- |
| `:app` | `com.android.application` | Base APK entry point (`MyApplication`, `SplashScreen`, `MainActivity`, Home, Agent, Detail, Settings screens, and Koin `useCaseModule` / `viewModelModule`). Depends on `:core` and declares `dynamicFeatures = setOf(":favorite", ":profile")`. |
| `:core` | `com.android.library` | Shared Clean Architecture data, domain, UI adapter, utility, and DI layers (`databaseModule`, `networkModule`, `repositoryModule`), plus unit tests for database entities. |
| `:favorite` | `com.android.dynamic-feature` | Install-time dynamic feature (`dist:instant="true"`) hosting `FavoriteActivity`, `FavoriteViewModel`, and `favoriteModule` loaded at runtime via `loadKoinModules`. Depends on `:app` and `:core`. |
| `:profile` | `com.android.dynamic-feature` | On-demand dynamic feature (`dist:fusing dist:include="true"`) hosting `ProfileActivity`, `ProfileViewModel`, and `profileModule` loaded at runtime via `loadKoinModules`. Depends on `:app` and `:core`. |

### Layer & Package Structure

```text
.
├── .circleci/
│   └── config.yml                        # CircleCI 2.1 workflow (ktlintCheck, build, lint, test)
├── app/
│   └── src/main/java/com/submission/valorantagentandroid/
│       ├── MyApplication.kt              # Koin bootstrap (core + app modules)
│       ├── di/AppModule.kt               # Use case and ViewModel Koin bindings
│       └── presentation/
│           ├── SplashScreen.kt           # Edge-to-edge splash with theme sync
│           ├── MainActivity.kt           # BottomNavigationView + FAB to :favorite
│           ├── home/                     # HomeFragment, HomeViewModel
│           ├── agent/                    # AgentFragment, AgentViewModel
│           ├── detail/                   # DetailAgentActivity, DetailAgentViewModel
│           └── settings/                 # SettingsFragment, SettingsViewModel
├── core/
│   └── src/
│       ├── main/java/com/submission/valorantagentandroid/core/
│       │   ├── data/
│       │   │   ├── NetworkBoundResource.kt
│       │   │   ├── Resource.kt
│       │   │   ├── repository/           # AgentRepository, NewsRepository, SettingRepository
│       │   │   └── source/
│       │   │       ├── local/            # Room DAOs, AgentDatabase, NewsDatabase, SettingPreference
│       │   │       └── remote/           # Retrofit services (AgentApiService, NewsApiService), DTOs
│       │   ├── di/CoreModule.kt          # Room + SQLCipher, OkHttp + CertificatePinner, Retrofit, Repos
│       │   ├── domain/
│       │   │   ├── model/                # Agent, News
│       │   │   ├── repository/           # IAgentRepository, INewsRepository, ISettingRepository
│       │   │   └── usecase/              # AgentUseCase, NewsUseCase, SettingUseCase + Interactors
│       │   ├── ui/                       # Shared RecyclerView adapters
│       │   └── utils/                    # Data mappers, gradient/image/date helpers, AppExecutors
│       └── test/                         # JUnit entity tests (AgentEntityTest, NewsEntityTest)
├── favorite/
│   └── src/main/java/com/submission/valorantagentandroid/favorite/
│       ├── FavoriteActivity.kt           # Deep link: valorantagentandroid://favorite
│       ├── FavoriteModule.kt             # Dynamic Koin module
│       └── FavoriteViewModel.kt
└── profile/
    └── src/main/java/com/submission/valorantagentandroid/profile/
        ├── ProfileActivity.kt            # Deep link: valorantagentandroid://profile
        ├── ProfileModule.kt              # Dynamic Koin module
        └── ProfileViewModel.kt
```

## Tech Stack & CI/CD

| Category | Configuration / Libraries |
| --- | --- |
| Android SDK | `minSdk 24`, `targetSdk 34`, `compileSdk 34` |
| Language & Toolchain | Kotlin `1.9.0`, JDK `17` (`jvmTarget = "17"`), Gradle `8.7`, AGP `8.5.2`, KSP `1.9.10-1.0.13`, Core Library Desugaring `2.1.2` |
| UI & Navigation | XML Layouts, ViewBinding, Material Components `1.12.0`, ConstraintLayout `2.1.4`, AndroidX Navigation `2.8.0`, Glide `4.16.0` |
| Dependency Injection | Koin `3.5.6` (`koin-bom`, `koin-core`, `koin-android`) with dynamic feature `loadKoinModules` |
| Networking & Security | Retrofit `2.9.0`, Gson Converter `2.9.0`, OkHttp Logging Interceptor `4.11.0`, OkHttp `CertificatePinner` |
| Local Persistence & Pagination | Room `2.6.1` (`room-ktx`, `room-paging`, KSP `room-compiler`), SQLCipher `4.4.0`, `sqlite-ktx` `2.4.0`, DataStore Preferences `1.1.1`, Paging 3 (`paging-runtime-ktx` `3.3.2`, declared in Gradle; repositories currently stream Room `Flow` via `NetworkBoundResource`) |
| Concurrency & Lifecycle | Kotlin Coroutines (`core` `1.6.1`, `android` `1.7.3`), `Flow`, Lifecycle ViewModel & LiveData `2.8.5` |
| Quality, Debugging & Minification | LeakCanary `2.10` (`debugImplementation` in `:app`), ktlint Gradle plugin `11.5.1`, R8 / ProGuard (`isMinifyEnabled = true` in `:app` and `:core`) |
| Testing | JUnit `4.13.2`, Mockito `4.4.0`, Mockito-Kotlin `4.0.0`, Coroutines Test `1.6.0`, Arch Core Testing `2.2.0`, Koin Test `3.5.6`, Espresso `3.6.1` |
| CI/CD | CircleCI `2.1` (`circleci/android@2.3.0`, `cimg/android:2023.08`, Java `17`): caches Gradle/Android deps, runs `./gradlew ktlintCheck`, `./gradlew build`, and `./gradlew lint test`, and stores ktlint reports, test results, and debug APKs |

## Local Setup & Build Instructions

### Prerequisites

- Android Studio (Koala or newer recommended for AGP `8.5.2`)
- JDK `17`
- Android SDK Platform `34`

### Setup Steps

1. Clone the repository:

   ```bash
   git clone https://github.com/eeryyy282/valorant-agent-android.git
   cd valorant-agent-android
   ```

2. Configure `local.properties` at the repository root:

   Android Studio creates `local.properties` automatically with your local `sdk.dir` path. To load live Valorant news articles from NewsAPI (`NewsApiService`), copy the key entry from [`local.properties.example`](./local.properties.example) into `local.properties` and supply your own NewsAPI key:

   ```properties
   API_KEY_NEWS_API=your_newsapi_key_here
   ```

   If `API_KEY_NEWS_API` is omitted (for example in CI builds), Gradle falls back to an empty string so compilation still succeeds, while live news requests require a valid key. Never commit `local.properties`.

3. Open the project in Android Studio and sync Gradle, or build from the command line:

   ```bash
   # Build debug APK (macOS / Linux)
   ./gradlew assembleDebug

   # Build debug APK (Windows PowerShell / CMD)
   .\gradlew.bat assembleDebug
   ```

### Useful Gradle Tasks

| Command | Description |
| --- | --- |
| `./gradlew assembleDebug` | Assemble debug APKs across modules |
| `./gradlew ktlintCheck` | Run Kotlin code style verification (same check used in CircleCI) |
| `./gradlew test` | Run local JVM unit tests |
| `./gradlew lint test` | Run Android Lint and unit tests |
| `./gradlew build` | Run full build, checks, and tests |

## License

This project is licensed under the **MIT License**. See [`LICENSE`](./LICENSE) for details.

Valorant game data, agent artwork, and related trademarks belong to Riot Games, Inc. and are accessed via the community-maintained [Valorant API](https://valorant-api.com/).
