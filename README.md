<p align="center">
  <img src="docs/banner-light.png" alt="Tessera — your pixel-like launcher, now with the Cotton Candy identity">
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/kkilmik/tessera-launcher?color=5278E0&label=release" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/Android-5.0%2B-5278E0" alt="Android 5.0+">
  <img src="https://img.shields.io/badge/Material%20You-expressive-FFB1CC" alt="Material You">
  <img src="https://img.shields.io/badge/license-MIT-2C459C" alt="MIT License">
</p>

**Tessera** is an independent Android launcher written from scratch in Kotlin and XML: a Pixel-style home screen, Material You colors and the **Cotton Candy** identity (blue flower mark, pink surfaces). No Compose, no tracking and no internet permission.

**Current release:** 1.1.6.4 (versionCode 202) · Android 5.0+ · [Download the APK](../../releases/latest)

> [!WARNING]
> **New signing key (since 1.1.4):** Tessera 1.1.4 and later use a different key from **1.0.2.1 (178)** and earlier, so Android refuses to install over the old version. **Back up first** in the old app (**Settings → Backup & restore**), then uninstall the old Tessera, install the latest release and restore the backup. Uninstalling erases local data. Releases from 1.1.4 onward share the new key and install normally over each other.

## Screenshots

![Tessera home screen, app drawer and settings](docs/screens.png)

## What's new in 1.1.6.4

Tessera 1.1.6.4 (versionCode **202**) fixes icons disappearing in the app drawer and adds tablet support. Same signing key, same permissions, Android 5.0+.

- **Drawer icons no longer disappear** — the first row (and sometimes other icons) could stay invisible until the drawer was reopened. The RecyclerView item animator was competing with the drawer's staggered entrance; it is now disabled, the entrance always ends visible, and recycled tiles are reset before reuse.
- **Tablet support** — on tablets (smallest width ≥ 600 dp) the launcher rotates instead of staying in portrait; the home screen, drawer and widgets share an adaptive grid (4 columns on phones, 5 on tablet portrait, 6 on wide tablets); folders open larger, and the search bar, dock and drawer search field are centered on large screens. Phones keep the same look as before.

## What's new in 1.1.6.3

Tessera 1.1.6.3 (versionCode **201**) adds a true **HSV color picker** for the accent color and fixes all remaining untranslated English texts. Same signing key, same permissions, Android 5.0+.

- **True HSV accent picker** — drag in the saturation/brightness area, slide the hue bar, or type a `#RRGGBB` hex code; both directions stay in sync. The preview dot shows the *effective* theme color (dark theme clamps lightness ≥ 0.55, light theme clamps ≤ 0.72) while the hex field shows the raw picked value. A help line explains this.
- **Free RGB accent** — stored as `accent_index = 1000` + `custom_accent_rgb` in prefs; included in backups via the generic prefs dump.
- **Full backwards compatibility** — old custom palette indices (100…315) and existing backups keep working unchanged.
- **All English texts fixed** — widget menus ("Move", "Size", "Details"), crash dialog (time format, "What to do"), home screen date formats, "Reload apps" toast, rename app ("Rename app (now: Name)"), folder menu ("Delete folder"), web search button ("Search for … on the web"), backup extra lines, drawer index letters.
- **Free color everywhere** — Apply button, switches, option pills, blocked-feature badges, web search pill, index bubble, undo bar, picker circles (backup, locked, app/widget pickers), dialog buttons/choices, drawer headers, all XML drawables (`pill_selected`, `chip_selected`, `ic_lock`, `icon_circle_bg`, `index_bubble_bg`) resolved programmatically for the free color.
- **Technical cleanup** — `RuntimeAccentResources` removed; free color resolved directly in `Context.themeColor()` via `AccentColors.exactColorOrNull()`. `TesseraActivity.onResume` recreates when `customAccentRgb` changes while `accentIndex` stays at `EXACT_INDEX`. No new dependencies, minSdk 21 preserved.

## What's new in 1.1.6.2

Tessera 1.1.6.2 (versionCode **200**) redesigns the settings menus to match the Google Pixel look. Same signing key, same permissions and the same Android 5.0+ support.

- **Pixel-style settings** — neutral rounded cards, pastel circular icons with dark glyphs, compact title/subtitle rows and a search pill at the top. The large “Settings” hero, the live preview and the colorful category cards are gone.
- **Flat hubs** — Appearance, Home screen, Drawer & search, Language and Backup & restore now open with a flat back/title bar and small accent section headers; the large collapsing title and the section pills were removed.
- **Compact controls** — options are short 44 dp segmented pills (accent for the selected one, a thin outline for the others), switches sit on the right of the title, and the backup actions use the same rows as the rest of settings.
- **Search** — results keep the Pixel row style and are grouped by section; deep links and the “i” help stay unchanged.
- **Small details** — the search hint is now “Pesquisar ajustes” in Portuguese, repeated first section headings are hidden when they match the page title, and light/dark themes share the same neutral surfaces.

## What's new in 1.1.6.1

Tessera 1.1.6.1 (versionCode **199**) is a bug-fix release on top of 1.1.6, with the same signing key and no new permissions.

- **No crash on Android 5.0–7.1 with profiles** — `LauncherApps.getProfiles()` is only called from Android 8.0 (API 26), and app shortcuts are only advertised from Android 7.1 (API 25). The old default path could throw `NoSuchMethodError`.
- **Safer backup restore** — a structurally invalid backup fails before anything is changed; malformed entries, unknown types, broken widget lists and missing gallery files are rejected. Widget restore only replaces current widgets on the first attempt, finishes immediately for an empty list and stays inside the grid.
- **Settings preview updates** — the dock preview reloads when you come back from Settings.
- **Small fixes** — Save/Restore survives activity recreation, folder names normalize tab and pipe characters, “Remove widgets” resumes the widget host after a crash, and the reveal animation no longer starts after being cancelled.
- **Theme compatibility** — the display-cutout attribute lives in `values-v27`, so the base theme still works on Android 5.0–7.1.

## What's new in 1.1.6

- **Real home preview** — Settings now shows a compact preview with the actual dock icons, folders, search pill and current colors. No wallpaper read and no storage permission.
- **Collapsing Appearance header** — back and search stay fixed while the large title shrinks; the duplicated subtitle and the first section header card are gone.
- **Theme and switches** — auto, light and dark as three drawn miniatures; real switches for scheduled theme, system colors and themed icons; accent swatches morph into a squircle with a check.
- **Wizard cleanup** — no confetti, a thin linear progress bar, matching color swatches and room for the final card to scroll clear of the buttons.
- **Interface cleanup** — “Animações de mosaico” is now “Animações” / “Animations”, 37 redundant subtitles were removed, and repeated flowers outside the brand became simple tonal shapes. The app icon is untouched.
- **Version label** — “Versão 1.1.6”, with the missing space fixed.

## Features

- **Home screen** — a single adaptive grid (4 columns on phones, 5/6 on tablets), customizable dock with up to five apps, translucent search pill, app or web search, and controls for accent, corner radius, opacity, outline and search icon. Phones are locked to portrait; tablets rotate freely.
- **App opening** — System, Zoom or Reveal, chosen in Settings or in the setup wizard. `startActivity` runs before any local effect.
- **App drawer** — instant search with smart matching, A–Z index, sorting, most-used and recent rows, hidden apps, themed icons and a subtle letter-by-letter bounce when dragging the index.
- **Folders** — create and manage folders in the drawer and dock, including drag and drop. The open folder is a rounded square with large icons, inline renaming and a dolly-zoom open animation.
- **Widgets** — add, preview, resize, move and remove widgets. Host views are isolated so a broken widget cannot crash the launcher.
- **Personalization** — light, dark or scheduled themes; wallpaper colors by default (Material You); Tessera colors as a fallback; preset and custom accents; imported fonts; and gestures.
- **Setup wizard** — 12 steps covering language, theme, color, icon shape, drawer, dock and search, app opening, gestures, default launcher and optional backup. Available in Portuguese and English, with Back and Skip.
- **Settings** — Pixel-style grouped rows with pastel icons, a search pill, help explanations behind every “i”, unified primary color and the same icon shapes used on the home screen.
- **Backup and restore** — a local `.zip` file containing settings, icons, fonts and widgets. Backups restore across versions; unknown keys are ignored.
- **Privacy** — no internet permission, no analytics, no tracking and no access to notifications.
- **Accessibility** — TalkBack labels, 48 dp touch targets and animations that respect the system animation scale.

## Installing

> [!IMPORTANT]
> **Coming from 1.0.2.1 (178) or earlier?** The signing key changed. Save a backup first, uninstall the old app, then install the latest release and restore the backup. Without a backup, uninstalling erases your settings, icons, fonts and widgets.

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
| `RELEASE-NOTES-1.1.6.4.md` | Full notes for the current release |
| `.github/workflows/` | CI build that validates `tessera.zip` |

## Credits

- Developed from scratch, without forks or copied launcher code.
- Visual inspiration from recent Pixel Launcher and Material You; the Lawnchair community is credited in the About screen.
- No third-party launcher code, logos or bundled typefaces are distributed with Tessera. You can import your own font.

## License

Tessera is released under the **MIT License**. See [LICENSE](LICENSE).

## Português

O **Tessera** é um launcher Android independente, feito do zero em Kotlin e XML. A identidade **Algodão doce** combina a flor azul da marca, superfícies rosas e movimento expressivo. A versão atual é **1.1.6.4 (202)**, compatível do Android 5.0 ao 14. Nesta versão, os ícones que sumiam ao abrir a gaveta foram corrigidos e o Tessera ganhou suporte a tablets: grade adaptativa de 5 ou 6 colunas e rotação livre em telas com 600 dp ou mais. No celular nada muda.

> [!WARNING]
> **A assinatura mudou na 1.1.4.** Versões a partir da 1.1.4 **não instalam por cima da 1.0.2.1 (178)** nem de versões anteriores. Antes de desinstalar o app antigo, salve um backup em **Ajustes → Backup e restauração**. A desinstalação apaga os dados locais. Depois instale a versão mais recente e restaure o backup. Da 1.1.4 em diante, todas usam a mesma chave e instalam normalmente por cima.
