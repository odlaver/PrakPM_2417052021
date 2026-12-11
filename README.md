# Jadwalin

Android workout planner built as coursework for a Mobile Programming practicum. The interface is in Indonesian.

## Features

- Workout list loaded from a JSON file online, with search and category filter
- Detail page with steps, a timer and a video search link
- Favorites, workout history and streak, saved on the device
- Weekly activity chart and category chart
- BMI calculator, water tracker and daily time target

## Run

1. Open the project in Android Studio with Android SDK 36 installed.
2. Run the `app` module on a device or emulator with Android 7.0 (API 24) or newer.

Or build from the terminal:

```
./gradlew assembleDebug
```

An internet connection is needed to load the workout list and images.

## Built with

Kotlin, Jetpack Compose, Material 3, Navigation Compose, Retrofit, Gson, Coil.
