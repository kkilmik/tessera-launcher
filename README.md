<picture>
  <source media="(prefers-color-scheme: light)" srcset="docs/banner-light.png">
  <img alt="Tessera, your pixel-like launcher" src="docs/banner-dark.png">
</picture>

Tessera is a lightweight Android home screen built from scratch in Kotlin and XML. It follows the clean Pixel-style layout while carrying its own visual identity: square mosaic tiles, thin grout lines, and a restrained red accent.

Version 1.0 is the first release published in this repository.

## Screenshots

![Tessera home screen, app drawer, settings and setup wizard](docs/screens.png)

## Features

- **Home screen** — a single four-column grid in portrait, with a customizable dock and a search bar. Configure position, Apps or Web mode, accent color, corner radius, opacity, outline, and search-engine logo.
- **App drawer** — instant search with smart matching, alphabetical index, sorting, recent and most-used rows, and hidden apps.
- **Widgets** — add, preview, resize, move, and remove widgets. Host views are isolated so a broken widget cannot crash the launcher.
- **Folders** — create and manage folders in the drawer and the dock, including creation by drag and drop.
- **Personalization** — light and dark themes, Tessera or system colors, preset and custom accent colors, system or imported fonts, notification dots, and gestures.
- **Backup and restore** — a local `.zip` file containing settings, icons, fonts, and widgets.
- **Setup wizard** — seven animated mosaic steps, available in Portuguese and English.
- **Privacy** — no internet access, no analytics, and no reading of notification content.

## Installing

Download `Tessera-1.0-release.apk` from the [Releases](../../releases) page, allow installation from unknown sources, and install it over an existing copy. The signing key is fixed, so settings are preserved on update. To make Tessera the default launcher, press Home and select Tessera.

## Building from source

Requirements: JDK 17, Gradle 8.9, Android SDK 34.

1. Extract `tessera.zip` into an empty folder. `settings.gradle.kts` must be at the root of the extracted tree.
2. Place `tessera.keystore` at that root. The keystore is intentionally not bundled inside the archive.
3. Run `gradle assembleDebug --no-daemon` or `gradle assembleRelease --no-daemon`.
4. The APK is written to `app/build/outputs/apk/debug/` or `app/build/outputs/apk/release/`.

The GitHub Actions workflow performs the same steps and publishes test builds to the `ultima` release.

## Credits

- Developed from scratch, without forks or copied launcher code.
- Inspired by Lawnchair, with links to the project in the About screen.
- Newsreader font distributed under the SIL Open Font License 1.1.

## License

Tessera is released under the MIT License. See [LICENSE](LICENSE). The bundled Newsreader font is distributed under the SIL Open Font License 1.1.

The signing key is not part of this repository or the source archive. Public CI builds an unsigned test APK; the signed release APK is published as a release asset.
