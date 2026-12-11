# Tessera 1.1.4

Tessera 1.1.4 (versionCode **196**) is the **Cotton Candy** release: a softer identity, a rebuilt setup wizard, expressive Settings and a completely new About page. It is still a lightweight launcher written from scratch in Kotlin and XML, with no Compose, no tracking and no internet permission.

> [!WARNING]
> **New signing key — this APK does not install over 1.0.2.1 (178) or earlier.**
> The signing certificate changed (`451d3227…` → `cb8abd80…`), so Android will reject an update over the old app. **Save a backup first** in the old Tessera (**Settings → Backup & restore**), uninstall the old app, install 1.1.4 and restore the backup. Uninstalling erases local data.
>
> **Nova assinatura:** o APK 1.1.4 não instala por cima da 1.0.2.1 (178). Salve um backup em **Ajustes → Backup e restauração**, desinstale a versão antiga, instale a 1.1.4 e restaure o backup. A desinstalação apaga os dados locais. As próximas atualizações 1.1.x usam a chave nova e instalam normalmente por cima.

![Tessera home screen, app drawer and settings](https://raw.githubusercontent.com/kkilmik/tessera-launcher/main/docs/screens.png)

## Highlights

- **New identity: Cotton Candy.** The flower icon supplied by the project author is preserved exactly and now guides the palette: pink `#FFD6E4`/`#FFB1CC`, blue `#5278E0`/`#2C459C`, soft blue `#A9C8FF` and white. Legacy PNG icons for Android 5–7 were regenerated from the same vectors, and the monochrome version is kept for themed icons.
- **Setup wizard rebuilt.** 11 steps, one main decision per screen, a live home preview that reacts to every choice, a wavy progress bar, spring selection, a final celebration and **Back / Skip / Continue** in a thumb-friendly bottom bar. Available in Portuguese and English.
- **Settings rebuilt.** Expressive shell with a live home preview, search, segmented categories, tonal cards, Material 3 sliders, help explanations behind every “i” and eight-petal flower illustrations replacing the old pointed stars.
- **About rewritten.** New texts in English and Portuguese, project principles, direct GitHub and email actions, community channels listed only by name, credits, transparency and device diagnostics. The old social images and the unused font license section are gone.
- **Skip fixed.** “Skip” moved out of the status-bar area and into the bottom navigation, so it is never clipped, including with larger system fonts.
- **Cleaner source.** The unused Newsreader font, its OFL license and the old font-credit strings were removed.

## Under the hood

- Kotlin + XML/Views, Material 3 components, minSdk **21**, targetSdk **34**, Java 17.
- Debug and release builds complete with **zero warnings**; release is minified with R8.
- Predictive back on Android 14+, animated RenderEffect blur on supported devices and reduced-motion support through the system animation scale.
- TalkBack labels and 48 dp touch targets throughout the new flow.

## Install

1. **On 1.0.2.1 or earlier:** save a backup in the old app under **Settings → Backup & restore**.
2. Uninstall the old Tessera. This removes its local data; the backup is what preserves your choices.
3. Install **Tessera-1.1.4-196-release.apk** below and allow installation from unknown sources if asked.
4. Open Tessera, restore the backup under **Settings → Backup & restore**, and press Home to choose **Tessera**.
5. Future 1.1.x updates use the new signing key and install normally over each other.

## Checksums

```text
SHA-256  Tessera-1.1.4-196-release.apk
2720b9bd806c9a5cbda3b3d086c3a93eb9728e173bff11766282cb70452ab7e1

SHA-256  tessera.zip
5ff30af821d949ac8f04217e0c6a8c4762aeaa7517b769ff2eff21504a04f468
```

## License

Tessera is released under the MIT License. See [LICENSE](https://github.com/kkilmik/tessera-launcher/blob/main/LICENSE).
