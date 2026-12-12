# Drug Store App

An Android app for an online pharmacy. Patients can browse medications, fill a cart, find pharmacies near them and call a pharmacist. Pharmacists manage their stock and take consultation calls. It's built with Kotlin and Jetpack Compose, with Firebase as the backend.

## Features

**Patients**
- Sign up and log in with Firebase Authentication
- Browse medications from the pharmacies in the database and add them to a cart
- See pharmacies around their current location on a map
- Start a voice consultation with a pharmacist who's online
- Edit their profile

**Pharmacists**
- Their own home screen after login
- Add and update medications and quantities
- Show as online and answer consultation calls
- Edit their profile

## Tech stack

- Kotlin, Jetpack Compose, Material 3, Navigation Compose, ViewModels
- Firebase Authentication and Realtime Database (`patients`, `pharmacists`, `pharmacies` and `carts` nodes)
- MapLibre for the map and Google Play Services for location
- Linphone SDK for SIP voice calls between patients and pharmacists

`Database_1.png` and `Database_2.png` show how the Realtime Database is structured.

## Running it

1. Open the project in Android Studio.
2. The app needs a Firebase project. Replace `app/google-services.json` with the one from your own Firebase project, and turn on Email/Password sign-in and the Realtime Database.
3. Voice calls need a SIP server. Each pharmacist record stores a `voipExtension` and `voipPassword`, and the server address is the `PBX_DOMAIN` constant used in `LoginScreen.kt`.
4. Build and run on a device or emulator with Android 13 (API 33) or newer.

## Project layout

```
app/src/main/java/com/example/drugstore/
  login/, register/        sign in and sign up
  home/, profile/          patient home and profile
  ui/patient/              medications, cart, consultation
  ui/pharmacist/           pharmacist home, stock, consultations, profile
  ui/calling/, data/voip/  calling screens and SIP setup
  map/, ui/map/            pharmacy map
  data/                    models and Firebase repositories
```
