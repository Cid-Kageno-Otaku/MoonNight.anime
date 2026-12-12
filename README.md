# MoonNight.anime — Android

Native Android companion app for Anime Night, built with Kotlin and Jetpack Compose.

## Current foundation

- Dedicated MoonNight dark visual identity (midnight surfaces, lunar purple and blue accents).
- Native bottom navigation for Discover, Search, My List, Community and Profile.
- Discover screen with a featured spotlight, trending anime cards and genre chips.
- Live trending catalogue request directly to AniList GraphQL.
- Standalone Android project; the website repository and deployment remain separate.

## Build

Requirements: JDK 17 and Android SDK Platform 35.

From the repository root:

```bash
gradle assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## Current limitations

This is the first native UI foundation, not a feature-complete mobile client yet. Search, authentication, watchlist, community, profile, push notifications, offline caching and full anime detail screens are planned for subsequent stages. The current non-Discovery tabs are design placeholders. AniList availability depends on the device's network and AniList service availability.

## Project

- Package: `anime.moonnight.app`
- Version: `0.1.0`
- Stack: Kotlin, Jetpack Compose, Material 3

## Trademark and brand

The MIT License covers the source code, not the project's name, logo, icons, or other branding. See [TRADEMARKS.md](TRADEMARKS.md) for the rules on attribution, forks, and brand use.

## Related project

**Website and main platform:** [Anime-night](https://github.com/Cid-Kageno-Otaku/Anime-night)

The website and platform backend are maintained in a separate repository. Visit it for the web application, community platform and backend development.
