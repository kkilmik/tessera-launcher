# Tessera 1.0

Tessera 1.0.2 (versionCode 177) is the current published release of the project: a lightweight Android launcher written from scratch in Kotlin and XML, without Compose or heavy dependencies.

## What's new in 1.0.2

- **App opening** — tapping an icon grows it slightly and transitions straight into the app with the system fade; the mosaic wave no longer competes with the launch.
- **Live app drawer** — dragging a finger along the A–Z index makes only the apps starting with the active letter bounce in a subtle stagger. The letter balloon and highlight were already there.
- **Folder dolly zoom** — opening a folder starts at the icon you tapped while the home screen or drawer shrinks at the same time; the icons inside fade in with a short stagger. Closing restores the background in 280 ms, with no bounce.
- The version name shown inside the app now matches the published release: 1.0.2 (versionCode 177).

## Highlights

- Portrait home screen with a four-column icon grid, five-app dock and a translucent search pill.
- App drawer with instant search, alphabetical index, sorting, most-used apps, hidden apps and themed icons.
- Widgets with previews, resizing, movement and crash-safe hosting.
- Rounded folders with large icons, inline name editing and a dolly-zoom open animation.
- Gestures, notification dots, local ZIP backup and automatic reload after changing settings.
- Light, dark and scheduled themes; wallpaper colors by default (Material You), Tessera colors as a fallback, preset and custom accents, selectable fonts, and Portuguese/English interface.
- Seven-step mosaic setup wizard.
- Visual language follows recent Pixel Launcher / Material You. Tessera's own identity lives in motion: mosaic tiles assembling and a wipe that grows from the icon you tapped.

## Build

Debug and release builds complete successfully with zero warnings. The release APK is minified with R8 and signed with the project's fixed key.
