# Mobile Architecture (Flutter)

## Overview

The farmer app is a Flutter application (Dart 3) organized by feature. It targets Android first (application ID registered for Play Store distribution) and includes iOS, web and macOS project scaffolding.

![Mobile architecture](../architecture/mobile-architecture.png)

## Layers

| Layer | Contents |
| --- | --- |
| `features/` | One folder per feature, each with `presentation` (screens, widgets), `providers` (Riverpod) and, where needed, `services` |
| `core/` | Configuration, constants, error handling, localization, network client, routing, theme, cross-feature services |
| `shared/` | Reusable widgets and a shared location module (models, providers, screens) |
| `l10n/` | ARB resources and generated localizations for en, te, hi, kn |

## Feature modules

Splash, language selection, auth, home, AI assistant, orchard planning, disease help, fertilizer guide, consultation, expert consultation, expert portal, farm labour, farm machinery, crop buying and selling, weather, notifications, activity, videos, farm records, profile, legal.

## State and navigation

- **Riverpod** providers hold feature state and call services; screens watch providers.
- **GoRouter** defines declarative routes, including the phone-auth and OTP-verification flow.

## Networking

- A single **Dio** client sets the API base URL, attaches the bearer token through an interceptor, and centralizes error handling.
- The session token is persisted with `shared_preferences` and restored at start-up.
- Authentication uses the backend's phone OTP endpoints (`send-phone-otp`, `verify-phone-otp`) and logout.

## Device capabilities

| Capability | Package | Used for |
| --- | --- | --- |
| Location | geolocator | Farm location and boundary capture |
| Maps | google_maps_flutter | Boundary drawing and display |
| Camera and files | image_picker, file_picker | Land and crop photos, documents |
| Voice input | speech_to_text | Voice queries and form dictation |
| Voice output | flutter_tts | Spoken step-by-step guidance |
| Audio recording | platform-specific recording service | Voice notes on requests |
| Permissions | permission_handler | Runtime permission prompts |
| Charts | fl_chart | Weather and activity visualizations |
| Video | video_player | Educational videos |

## Media upload

Images are uploaded to Cloudinary and the resulting URLs are attached to requests. Audio first tries the backend audio endpoint, then falls back to Cloudinary.

## Offline behaviour

An offline sync service keeps a persistent queue of pending submissions in local storage. It retries every 60 seconds while items are pending and exposes a sync-state notifier (idle, syncing, success, failed) that the UI displays. Drafts are saved locally so a farmer can complete a form without connectivity.

## Localization

All user-facing strings come from ARB files in four languages. Language is chosen on first launch and stored with the farmer profile.

## Quality

Unit and widget tests cover consultation, home, notifications, orchard planning, profile and weather screens, and run in CI alongside `flutter analyze`.
