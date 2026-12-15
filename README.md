# Geofence: Location Reminders

Android app that reminds you of something when you arrive at a place. Built as a Udacity project.

## Features

- Sign in with email or Google (FirebaseUI Auth)
- Create a reminder and pick its location on Google Maps
- Get a notification when you enter the reminder's geofence
- Open the notification to see the reminder details
- Reminders stored locally with Room

## Technology

- Kotlin and Coroutines
- MVVM with LiveData and Data Binding
- Navigation Component
- Room
- Koin for dependency injection
- Google Maps and Location Services (geofencing)
- Firebase Authentication

## Setup

1. Clone the repository and open it in Android Studio.
2. Create a Firebase project, enable Email and Google sign-in, and place your own `google-services.json` in `app/`.
3. Set your own Google Maps API key in `app/src/debug/res/values/google_maps_api.xml`.
4. Run the `app` configuration and grant the location permissions, including background location, which geofencing needs.

## Tests

Instrumented tests in `app/src/androidTest` cover the Room DAO, the local repository, the reminder list screen and the main reminders flow:

```bash
./gradlew connectedAndroidTest
```
