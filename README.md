<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.png">
  <img alt="Tessera, a Pixel-style Android launcher" src="docs/banner-dark.png">
</picture>

Tessera is a lightweight Android home screen built from scratch in Kotlin and XML. Its visual language follows recent Pixel Launcher / Material You: rounded surfaces, dynamic color from the wallpaper, squircle-ready icons and a five-app dock. Tessera's own identity lives in **motion** — mosaic tiles assembling, a wipe that grows from the icon you tapped, and a folder that opens with a dolly zoom.

Version 1.0.2 (versionCode 177) is the current release in this repository.

## Screenshots

![Tessera home screen, app drawer, settings and setup wizard](docs/screens.png)

## Features

- **Home screen** — four-column grid in portrait, customizable dock (up to 5 apps) and a translucent search pill. Choose Apps or Web mode, where the bar sits, accent color, corner radius, opacity, outline and search-engine icon.
- **App opening** — tapping an icon grows it slightly and transitions straight into the app with the system fade, without a mosaic wave on launch.
- **App drawer** — instant search with smart matching, alphabetical index, sorting, recent and most-used rows, hidden apps and themed icons. Dragging a finger along the A–Z index makes only the apps starting with that letter bounce in a subtle stagger.
- **Widgets** — add, preview, resize, move and remove widgets. Host views are isolated so a broken widget cannot crash the launcher.
- **Folders** — create and manage folders in the drawer and dock, including creation by drag and drop. The open folder is a rounded square with large icons and an inline name editor; it opens with a dolly zoom that starts at the icon you tapped while the home screen or drawer shrinks.
- **Personalization** — light, dark or scheduled themes, wallpaper colors by default (Material You), Tessera colors as a fallback, preset and custom accents, system or imported fonts, notification dots and gestures.
- **Backup and restore** — a local `.zip` file containing settings, icons, fonts and widgets.
- **Setup wizard** — seven animated mosaic steps, available in Portuguese and English.
- **Privacy** — no internet access, no analytics and no reading of notification content.

## Installing

Download the signed APK from the [Releases](../../releases) page, allow installation from unknown sources, and install it over an existing copy. The signing key is fixed, so settings are preserved on update. To make Tessera the default launcher, press Home and select Tessera.

## Building from source

Requirements: JDK 17, Gradle 8.9, Android SDK 34.

1. Extract `tessera.zip` into an empty folder. `settings.gradle.kts` must be at the root of the extracted tree.
2. To produce a signed build, place `tessera.keystore` at that root and set `TESSERA_STORE_PASSWORD` and `TESSERA_KEY_PASSWORD` in the environment. Both are optional: unsigned builds work without them, and the keystore and passwords are never bundled in the source archive.
3. Run `gradle assembleDebug --no-daemon` or `gradle assembleRelease --no-daemon`.
4. The APK is written to `app/build/outputs/apk/debug/` or `app/build/outputs/apk/release/`.

GitHub Actions unpacks `tessera.zip`, builds an **unsigned test APK** and uploads it as an artifact. The signed release APK is built locally and published manually as a release asset; neither the keystore nor its passwords are stored in this public repository.

## Credits

- Developed from scratch, without forks or copied launcher code.
- Visual inspiration from recent Pixel Launcher and Material You; Lawnchair is credited in the About screen.
- You can import your own font. The bundled Newsreader font is distributed under the SIL Open Font License 1.1.

## License

Tessera is released under the MIT License. See [LICENSE](LICENSE). The bundled Newsreader font is distributed under the SIL Open Font License 1.1.
