<p align="center">
  <img src="docs/banner-light.png" alt="Tessera — your pixel-like launcher, now with the Cotton Candy identity">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/kkilmik/tessera-launcher?color=5278E0&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Android-5.0%2B-5278E0" alt="Android 5.0+">
  <img src="https://img.shields.io/badge/Material%20You-expressive-FFB1CC" alt="Material You">
  <img src="https://img.shields.io/badge/license-MIT-2C459C" alt="MIT License">
</p>

**Tessera** is an independent Android launcher built from scratch in Kotlin and XML. It brings the clarity of Pixel Launcher and Material You to a softer place: the **Cotton Candy** identity — a blue flower mark, pink surfaces and motion that answers touch.

**Current release:** 1.1.4 (versionCode 196) · Android 5.0+ · [Download the APK](../../releases/latest)

> [!WARNING]
> **New signing key:** Tessera 1.1.4 is signed with a different key from **1.0.2.1 (178)** and earlier. Android will refuse to install it over the old version. **Back up first** in the old app (**Settings → Backup & restore**), then uninstall the old Tessera, install 1.1.4 and restore the backup. Uninstalling erases local data. Future 1.1.x updates use the new key and install normally over each other.

## Screenshots

![Tessera home screen, app drawer and settings](docs/screens.png)

## What's new in 1.1.4

- **Cotton Candy identity** — the flower icon supplied by the project author, preserved exactly, now guides the palette: pink `#FFD6E4`/`#FFB1CC`, blue `#5278E0`/`#2C459C`, soft blue `#A9C8FF` and white.
- **Setup rebuilt** — 11 steps, one decision per screen, a live home preview that reacts to every choice, a wavy progress bar, celebration at the end, and **Back / Skip / Continue** in a thumb-friendly bottom bar.
- **Settings rebuilt** — expressive shell with a live preview at the top, search, segmented categories, tonal cards, Material 3 sliders and eight-petal flower illustrations replacing the old star shapes.
- **About rewritten** — new texts in English and Portuguese, project principles, direct GitHub and email actions, community channels listed by name only, and no social logos.
- **Skip fixed** — “Skip” moved out of the status-bar area and into the bottom navigation, so it is never clipped, including with larger system fonts.
- **Cleaner source** — the unused Newsreader font, its OFL license and the old font-credit strings were removed.

## Features

- **Home screen** — a four-column portrait grid, customizable dock with up to five apps, translucent search pill, app or web search, and controls for accent, corner radius, opacity, outline and search icon.
- **App opening** — the tapped icon grows slightly and transitions straight into the app with the system fade; no heavy wave competes with the launch.
- **App drawer** — instant search with smart matching, A–Z index, sorting, most-used and recent rows, hidden apps, themed icons and a subtle letter-by-letter bounce when dragging the index.
- **Folders** — create and manage folders in the drawer and dock, including drag and drop. The open folder is a rounded square with large icons, inline renaming and a dolly-zoom open animation.
- **Widgets** — add, preview, resize, move and remove widgets. Host views are isolated so a broken widget cannot crash the launcher.
- **Personalization** — light, dark or scheduled themes; wallpaper colors by default (Material You); Tessera colors as a fallback; preset and custom accents; imported fonts; and gestures.
- **Setup wizard** — 11 expressive steps covering language, theme, color, icon shape, drawer, dock and search, gestures, default launcher, optional backup and a final celebration. Available in Portuguese and English, with Back and Skip.
- **Settings** — live preview, expressive search, help explanations behind every “i”, unified primary color and the same icon shapes used on the home screen.
- **Backup and restore** — a local `.zip` file containing settings, icons, fonts and widgets. Backups restore across versions; unknown keys are ignored.
- **Privacy** — no internet permission, no analytics, no tracking and no access to notifications.
- **Accessibility** — TalkBack labels, 48 dp touch targets and animations that respect the system animation scale.

## Installing

> [!IMPORTANT]
> **Coming from 1.0.2.1 (178) or earlier?** The signing key changed. Save a backup first, uninstall the old app, then install 1.1.4 and restore the backup. Without a backup, uninstalling erases your settings, icons, fonts and widgets.

1. **If you are on 1.0.2.1 or earlier:** open the old Tessera and save a backup in **Settings → Backup & restore**. Keep the `.zip` outside the app folder.
2. Uninstall the old Tessera.
3. Open the [Releases](../../releases) page and install the latest signed APK. Allow installation from unknown sources if asked.
4. Open Tessera, restore the backup in **Settings → Backup & restore**, and press Home to choose **Tessera** as the default launcher.

Tessera runs on **Android 5.0 (API 21)** and newer, with `targetSdk 34`.

## Building from source

Requirements: **JDK 17**, **Gradle 8.9** and **Android SDK 34**.

1. Download `tessera.zip` and extract it into an empty folder. `settings.gradle.kts` must be at the root of the extracted tree.
2. For a signed build, place `tessera.keystore` at that root and set `TESSERA_STORE_PASSWORD` and `TESSERA_KEY_PASSWORD` in the environment. Both are optional: unsigned builds work without them, and the keystore and passwords are never included in the source archive.
3. Run `gradle assembleDebug --no-daemon` or `gradle assembleRelease --no-daemon`.
4. The APK is written to `app/build/outputs/apk/debug/` or `app/build/outputs/apk/release/`.

GitHub Actions unpacks `tessera.zip`, builds an **unsigned test APK** and uploads it as an artifact. The signed release APK is built locally and published manually as a release asset; neither the keystore nor its passwords are stored in this public repository.

## Project layout

| Path | Contents |
|---|---|
| `tessera.zip` | Complete Android source tree, ready to build |
| `docs/` | Banners, app icon, screenshots and social preview |
| `RELEASE-NOTES-1.1.4.md` | Full notes for the current release |
| `.github/workflows/` | CI build that validates `tessera.zip` |

## Credits

- Developed from scratch, without forks or copied launcher code.
- Visual inspiration from recent Pixel Launcher and Material You; the Lawnchair community is credited in the About screen.
- No third-party launcher code, logos or bundled typefaces are distributed with Tessera. You can import your own font.

## License

Tessera is released under the **MIT License**. See [LICENSE](LICENSE).

## Português

O **Tessera** é um launcher Android independente, feito do zero em Kotlin e XML. A identidade **Algodão doce** combina a flor azul da marca, superfícies rosas e movimento expressivo. A versão atual é **1.1.4 (196)**, compatível do Android 5.0 ao 14.

> [!WARNING]
> **A assinatura mudou.** O APK 1.1.4 **não instala por cima da 1.0.2.1 (178)** nem de versões anteriores. Antes de desinstalar o app antigo, salve um backup em **Ajustes → Backup e restauração**. A desinstalação apaga os dados locais. Depois instale a 1.1.4 e restaure o backup. As próximas atualizações 1.1.x usam a mesma chave nova e instalam normalmente por cima.
