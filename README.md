# SmartEvent — Application Android

> Application mobile Android (Kotlin + Jetpack Compose) de gestion d'événements pour l'ISET : authentification par jeton JWT et appels REST (Retrofit) vers le backend Spring Boot `SmartEventBackend`.

## Technologies

- Kotlin
- Jetpack Compose + Navigation Compose
- Retrofit + Gson
- Android minSdk 24 / targetSdk 37
- Gradle (Kotlin DSL)

## Installation

1. Installer Android Studio (version récente) et le SDK Android.
2. Démarrer d'abord le backend `SmartEventBackend` (port 8081).
3. L'adresse du serveur se règle dans l'écran « Adresse du serveur » de l'application (IPv4 du PC visible avec `ipconfig` ; `10.0.2.2` pour l'émulateur Android Studio). Par défaut : l'adresse du point d'accès Wi-Fi mobile de Windows.
4. Ouvrir le dossier dans Android Studio → *Sync Gradle*.

## Lancement

Choisir un émulateur ou un téléphone, puis cliquer sur **Run ▶**.

## Notes

- Contrat d'API : voir `API_CONTRAT.md`.

## Auteur

**Omar Kochtane** — ISET Kélibia
