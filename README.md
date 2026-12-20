# FlyNow

FlyNow is an Android flight-booking application. It guides a traveler from account access and airport search through flight selection, seat selection, passenger information, checkout, payment, confirmation, history, favorites, and notifications.

## Product purpose

The app is designed to make a flight purchase understandable as a sequence of focused steps instead of one overloaded form. It separates search, decision-making, passenger data, payment, and post-booking management into explicit screens and data flows.

## Traveler flow

```text
Register or log in
  -> choose departure and arrival airports
  -> choose travel date and search flights
  -> inspect flight details and fare
  -> select passenger seats
  -> enter booker and passenger information
  -> review checkout
  -> complete payment in the payment WebView
  -> show success/confirmation
  -> access booking history and notifications
```

Supporting flows include destination history, favorite flights, forgotten-password/OTP handling, and local user preferences.

## Features represented in the code

- Authentication and user account flow
- Airport search and destination selection
- Flight search and flight-detail views
- Date selection
- Seat selection per passenger
- Booker and passenger biodata forms
- Checkout and payment WebView
- Booking confirmation
- Booking history
- Favorite flights
- Destination history
- Notifications and notification details
- Local persistence for destination history and user preferences

## Application architecture

```text
Presentation (Activities, Fragments, ViewModels)
              -> Repository interfaces
              -> API/local data sources
              -> Retrofit services or Room database
              -> DTO-to-domain mappers
              -> UI state and rendered screens
```

Important areas:

- `presentation/`: screens, adapters, and ViewModels
- `data/repository/`: feature-facing data contracts
- `data/datasource/`: remote and local data access
- `data/source/network/`: API DTOs and Retrofit service
- `data/source/local/`: Room database and preferences
- `data/mapper/`: translation between transport, persistence, and domain models
- `di/`: dependency-injection modules

## Feature data flow

### Flight search

```text
ChooseDestinationFragment
  -> Flight ViewModel
  -> FlightRepository
  -> FlightDataSource / FlynowApiService
  -> FlightMapper
  -> Flight model
  -> search result adapter
```

### Booking

```text
Flight detail
  -> seat selection
  -> passenger forms
  -> checkout detail
  -> payment WebView
  -> booking result
  -> history and notification refresh
```

### Local experience

Destination history and user preferences are stored locally so the app can restore useful context without requesting the server for every interaction.

## Technology stack

- Kotlin
- Android SDK
- Gradle Kotlin DSL
- Retrofit-style network service layer
- Room persistence
- ViewModels and repository pattern
- XML layouts and Android fragments/activities
- Firebase configuration is present in the project and must be supplied securely

## Build and run

1. Open the repository in Android Studio.
2. Install the Android SDK version required by `app/build.gradle.kts`.
3. Provide development-only Firebase and API configuration through a secure local setup.
4. Sync Gradle.
5. Run the `app` configuration on an emulator or Android device.

Command-line build:

```bash
./gradlew assembleDebug
```

Run tests:

```bash
./gradlew test
./gradlew connectedAndroidTest
```

## Security notes

Do not publish production credentials, signing keys, API tokens, or private Firebase configuration. Review `google-services.json` before distributing this repository publicly; if it contains project credentials, replace it with a documented setup process and rotate exposed keys.

## Project status

This is a portfolio/academic Android application demonstrating a complete booking-oriented user experience. Production readiness still requires secure backend configuration, payment-provider verification, input hardening, automated UI tests, and release-signing configuration.

## Design

[Figma design](https://www.figma.com/design/mmh42kd1nTWWSIYkIKw5V2/FlyNow-Design?node-id=0-1&t=fzPkCP0f3qCdpKtb-1)
