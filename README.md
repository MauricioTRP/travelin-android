# Travelin Android

A modular Android travel app built as a **SoftServe Project Lab**, designed as a hands-on training project for developers preparing to contribute to a real-world travel product context (SoftServe / Expedia project).

The app covers a realistic travel-booking flow: onboarding and authentication, discovering activities and hotels, viewing details, saving favorites, managing itineraries, and completing a booking flow.

## Project context

This repository was developed as part of a **SoftServe Project Lab**. The lab was structured to teach practical Android delivery patterns and team workflows aligned with the expectations of the **SoftServe "Expedia" project**.

### Team / roles

- **Mauricio Fuentes** ([MauricioTRP](https://github.com/MauricioTRP)) — *Technical Mentor*  
  Led the project lab as technical mentor, guiding the team through Android architecture, implementation practices, and delivery.
- **Andrés Pelaez** ([andrespelaezp](https://github.com/andrespelaezp)) — *Project Expert*  
  Collaborated in defining what to teach and the technical focus areas to fit the SoftServe "Expedia" project.
- **Luis Jaramillo** ([luis-jaramillo-dev](https://github.com/luis-jaramillo-dev)) — *Project Expert*  
  Collaborated in defining what to teach and the technical focus areas to fit the SoftServe "Expedia" project.

## Features

- **Onboarding** — introductory flow before authentication.
- **Authentication** — login, registration, and profile screens (Firebase Auth).
- **Home / discovery** — home screen with recommended activities and hotels.
- **Search** — search flows for activities and hotels (location-aware search support).
- **Details** — activity and hotel detail screens.
- **Booking** — hotel booking flow with booking success confirmation.
- **Favorites** — save and browse favorite items.
- **Itineraries** — itinerary listing/screen for planned trips.
- **Location-aware experiences** — integrates device location services for travel discovery.

## Architecture

The project follows a **multi-module, clean layered architecture** with feature-oriented modules and shared `core` modules.

```text
travelin-android/
├── app/                         # Application entry point, NavigationRoot, Hilt app
├── auth/
│   ├── domain/                  # Auth contracts/models
│   ├── data/                    # Auth data implementation
│   └── presentation/            # Login/Register/Profile/Successful screens
├── booking/
│   ├── domain/                  # Booking domain
│   ├── data/                    # Booking data (network/repository integrations)
│   └── presentation/            # Home, search, detail, booking, favorites, itineraries UI
├── feature/
│   └── onboarding/
│       ├── domain/
│       ├── data/
│       └── presentation/
├── core/
│   ├── domain/                  # Shared domain models/contracts
│   ├── data/                    # Shared data layer (API config, network/data utilities)
│   ├── database/                # Local database module
│   └── presentation/
│       ├── designsystem/        # Shared theme/components (TravelinTheme, UI building blocks)
│       └── ui/                  # Shared UI utilities/components
├── navigation/                  # Navigation commands/shared navigation definitions
├── build-logic/                 # Convention plugins (Gradle)
├── jacoco.gradle                # Coverage configuration
└── .github/workflows/           # CI pipeline
```

### Notable implementation details

- **Jetpack Compose UI** with a shared design system module (`core/presentation/designsystem`).
- **Hilt** for dependency injection across modules.
- **Navigation Compose** with a centralized `NavigationRoot` and typed screen routes.
- **Retrofit/OkHttp/Gson** for network access (Amadeus-based travel API configuration).
- **Firebase** integration (Auth / Firestore) via Google Services.
- **Mapbox** maps dependency for map-related travel UI.
- **Proto DataStore / local persistence** modules included in the architecture.
- **Convention plugins (`build-logic`)** for consistent module configuration (Compose, Hilt, library/app setup, Jacoco).
- **Jacoco coverage tasks** and **GitHub Actions CI** (tests, checks, coverage report).

## Tech stack

- **Language:** Kotlin
- **UI:** Jetpack Compose, Material 3
- **Architecture:** Multi-module, clean/layered (domain / data / presentation), feature modules
- **DI:** Hilt (Dagger) + KSP
- **Navigation:** Navigation Compose
- **Networking:** Retrofit, OkHttp, Gson
- **Backend/services:** Firebase Auth, Firestore
- **Maps/Location:** Mapbox, Google Play Services Location/Maps
- **Local storage:** Room / Proto DataStore (core modules)
- **Images:** Coil
- **Testing / quality:** JUnit, AndroidX test, Mockito, Compose UI tests, Jacoco
- **Build:** Gradle Kotlin DSL, version catalog, convention plugins

## Getting started

### Prerequisites

- Android Studio (recent stable)
- Android SDK
- JDK 17 (used by CI; project is configured with Java 11 target)
- A Firebase project configuration (`google-services.json`) for the `app` module
- Travel API credentials (Amadeus-compatible configuration)

### 1. Clone

```bash
git clone https://github.com/MauricioTRP/travelin-android.git
cd travelin-android
```

### 2. Configure API keys

Create or edit `local.properties` in the project root and add:

```properties
API_KEY=YOUR_KEY
API_SECRET=YOUR_SECRET
BASE_URL=THE_BASE_URL_OF_THE_API_USED
```

> The project is configured around an Amadeus-style travel API (`API_KEY`, `API_SECRET`, `BASE_URL` are read into `BuildConfig`).

### 3. Configure Firebase

Add your Firebase `google-services.json` file to:

```text
app/google-services.json
```

### 4. Run

Open the project in Android Studio, let Gradle sync, and run the `app` configuration on an emulator or device.

## Testing

Run unit tests:

```bash
./gradlew test
```

Run checks:

```bash
./gradlew check
```

### Coverage reports

The project includes Jacoco report tasks. The CI pipeline uses the `debug` variant:

```bash
./gradlew createDebugCombinedReport     # debug variant (used in CI)
./gradlew createReleaseCombinedReport   # release variant
```

## CI

GitHub Actions (`.github/workflows/android-cicd.yml`) runs on pull requests to `main` and performs:

- `google-services.json` setup from repository secrets
- JDK 17 setup
- Gradle cache
- tests (`./gradlew test`)
- code checks (`./gradlew check`)
- debug combined coverage report generation
- minimum coverage enforcement

## Notes

- This is a project-lab/training codebase and may evolve as a learning/reference implementation.
- Some integrations (Firebase, travel API, maps) require valid local credentials/configuration to run fully.

## Acknowledgments

Built as a SoftServe Project Lab with the collaboration of **Mauricio Fuentes** (Technical Mentor), **Andrés Pelaez** (Project Expert), and **Luis Jaramillo** (Project Expert), with a curriculum/technical focus aligned to the SoftServe "Expedia" project context.
