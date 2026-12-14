# Athar | أثَر

**Independent mobile application project · Flutter & Dart · Android**

Athar is an Arabic-first Islamic mobile application designed to support daily Quran reading, remembrance and prayer through a consistent, calm user experience.

[Google Play listing](https://play.google.com/store/apps/details?id=com.islapp.athar)

## Engineering highlights

- **Location-aware prayer times:** runtime location permission handling, GPS coordinates, reverse geocoding, calculated daily prayer times and a live countdown.
- **Quran browsing:** surah catalog, search, Juz navigation, last-read tracking and locally persisted surah favorites.
- **Daily remembrance:** categorized adhkar and supplications, interactive counters and a digital tasbih with local preferences.
- **Mobile UI:** Arabic-first RTL navigation, reusable Material widgets, custom-painted decorative components, and a shared design theme.
- **Separation of concerns:** dedicated data, models, screens, services, themes and reusable widgets.

## Technology stack

| Area | Technology |
| --- | --- |
| Mobile application | Flutter, Dart |
| Location services | Geolocator, Geocoding |
| Prayer calculations | Adhan |
| Local persistence | SharedPreferences |
| Date and time formatting | Intl |
| UI | Material, CustomPainter, Arabic RTL |
| Development | Android Studio, Gradle |

## Architecture overview

```mermaid
flowchart TD
    UI[Flutter screens and reusable widgets]
    UI --> Q[Quran service]
    UI --> P[Prayer service]
    UI --> D[Local content models]
    Q --> S[SharedPreferences]
    P --> G[Location and geocoding]
    P --> A[Prayer time calculations]
    UI --> T[Shared application theme]
```

The architecture above is a high-level illustration, not a disclosure of proprietary implementation.

## My contribution

Independent developer responsible for designing and implementing the mobile UI, integrating location services, managing local state and persistence, organizing application components, debugging and Android release preparation.

## Scope of this showcase

The engineering highlights are based on a reviewed development snapshot. Community and group-chat interfaces, reading challenges and Khatma tracking are also present in that snapshot, with some functionality still at prototype stage. Complete Quran text, audio playback, scheduled notifications and a live community backend were not verified in the reviewed snapshot. The current store release may differ.

## Screenshots

Official product screenshots will be added separately.

## Intellectual property

This repository contains public-facing documentation only. The application source code, signing keys, private configuration and proprietary assets are not included. No license to copy or redistribute the proprietary application is granted by this showcase. Third-party components retain their respective licenses.

© Mostafa Sbetan / Athar Apps. All rights reserved for original proprietary content.
