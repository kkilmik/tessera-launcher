# Tessera 1.0

Tessera 1.0.2.1 (versionCode 178) is the current published release of the project: a lightweight Android launcher written from scratch in Kotlin and XML, without Compose or heavy dependencies.

## What's new in 1.0.2.1

- **Play Protect fix** — the notification-listener service behind notification dots (`BIND_NOTIFICATION_LISTENER_SERVICE`) was removed. Signed APKs downloaded from GitHub are no longer blocked on install on Android 13+, and nothing in Tessera can read your notifications at all.
- **Notification dots removed** — the notification-dots option, its setup-wizard step and its search/help entries are gone. App icons are drawn plainly on the home screen, dock, drawer and folders. Old backups still restore: unknown keys are simply ignored.
- **Setup wizard** — now six animated mosaic steps instead of seven.
- **Version name** — now 1.0.2.1 (versionCode 178); nothing else in behavior changed compared to 1.0.2.

## What's new in 1.0.2

- **App opening** — tapping an icon grows it slightly and transitions straight into the app with the system fade; the mosaic wave no longer competes with the launch.
- **Live app drawer** — dragging a finger along the A–Z index makes only the apps starting with the active letter bounce in a subtle stagger. The letter balloon and highlight were already there.
- **Folder dolly zoom** — opening a folder starts at the icon you tapped while the home screen or drawer shrinks at the same time; the icons inside fade in with a short stagger. Closing restores the background in 280 ms, with no bounce.
- The version name shown inside the app now matches the published release.

## Highlights

- Portrait home screen with a four-column icon grid, five-app dock and a translucent search pill.
- App drawer with instant search, alphabetical index, sorting, most-used apps, hidden apps and themed icons.
- Widgets with previews, resizing, movement and crash-safe hosting.
- Rounded folders with large icons, inline name editing and a dolly-zoom open animation.
- Gestures, local ZIP backup and automatic reload after changing settings.
- Light, dark and scheduled themes; wallpaper colors by default (Material You), Tessera colors as a fallback, preset and custom accents, selectable fonts, and Portuguese/English interface.
- Six-step mosaic setup wizard.
- Visual language follows recent Pixel Launcher / Material You. Tessera's own identity lives in motion: mosaic tiles assembling and a wipe that grows from the icon you tapped.

## Build

Debug and release builds complete successfully with zero warnings. The release APK is minified with R8 and signed with the project's fixed key.
