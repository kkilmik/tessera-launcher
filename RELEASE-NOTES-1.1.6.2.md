# Tessera 1.1.6.2

Tessera 1.1.6.2 (versionCode **200**) rebuilds the settings menus in the Google Pixel style. Same signing key, same permissions, no new dependency, `minSdk 21` and `targetSdk 34`.

## What changed

- **Main Settings** — the large “Settings” hero, the live preview, the version label and the colorful category cards are gone. The screen now opens with a search pill and seven compact rows: Appearance, Home screen, Drawer & search, Language, Backup & restore, Setup wizard and About. Each row keeps a short title, a summary of the current values and a pastel circular icon.
- **Hubs** — Appearance, Home screen, Drawer & search, Language and Backup & restore use a flat back/title/search bar, small accent section headers and the same neutral cards. The large collapsing title and the section pills were removed. A first section header is hidden when it repeats the page title.
- **Rows** — a new `PixelSettings` helper draws 76 dp rows with a 40 dp pastel circle, a dark glyph, a 16 sp title, a 14 sp summary and the help “i” only when an explanation exists.
- **Controls** — option groups are now 44 dp segmented pills: the selected choice uses the accent color and the others use a thin outline. Switches sit on the right of the title row. Sliders keep the Material 3 track and the value bubble.
- **Backup** — the two backup actions use the same pixel rows as the rest of settings; the old backup header was removed.
- **Search** — results use the pixel rows and are grouped by section, preserving deep links and the highlight behavior.
- **Details** — the Portuguese hint is now “Pesquisar ajustes”; cards use `ts_card_bg`, accent is reserved for headers and selections, and light/dark themes share the same neutral surfaces.

## Validation

- Release (R8) build completed successfully with **zero compiler warnings**; `aapt` confirms **200 / 1.1.6.2**, `minSdk 21` and `targetSdk 34`; signature SHA-256 `cb8abd80…59e41ccd`, the same key used since 1.1.4.
- The APK was installed over 1.1.6.1 on a Galaxy A32 (Android 13), preserving data.
- Checked in dark and light themes: main Settings, Appearance, Home screen, Drawer & search, Language and Backup & restore; search for “cor”; switches (scheduled theme), theme change, bar outline slider (1 → 2 → 1 dp), backup screen and back navigation. No crashes were found in logcat.
- Not tested on Android 5.0–7.1 devices.

## Install

1. Download **Tessera-1.1.6.2-200-release.apk** below.
2. Install it over any Tessera 1.1.x release. Settings, icons, fonts and backups are preserved.
3. Coming from **1.0.2.1 or earlier**? The signing key changed in 1.1.4. Save a backup first, uninstall the old app, install this release and restore the backup.

`tessera.zip` is the complete source tree of this release. The keystore and its passwords are not included.

---

# Tessera 1.1.6.2 (português)

A versão 1.1.6.2 (versionCode **200**) redesenha os menus de Ajustes no visual do Google Pixel. Mesma assinatura, mesmas permissões, nenhuma dependência nova, `minSdk 21` e `targetSdk 34`.

## O que mudou

- **Ajustes principal** — o título gigante “Ajustes”, a prévia ao vivo, o texto da versão e os cartões coloridos de categoria saíram. A tela abre com uma pílula de pesquisa e sete linhas compactas: Aparência, Tela inicial, Gaveta e pesquisa, Idioma, Backup e restauração, Configuração inicial e Sobre. Cada linha mantém um título curto, um resumo dos valores atuais e um ícone em círculo pastel.
- **Telas internas** — Aparência, Tela inicial, Gaveta e pesquisa, Idioma e Backup e restauração usam uma barra fixa com voltar, título e pesquisa, cabeçalhos pequenos na cor de destaque e os mesmos cartões neutros. O título grande que encolhia e as pílulas de navegação entre seções foram removidos. O primeiro cabeçalho é escondido quando repete o título da tela.
- **Linhas** — o novo `PixelSettings` desenha linhas de 76 dp com círculo pastel de 40 dp, glifo escuro, título de 16 sp, resumo de 14 sp e o “i” de ajuda só quando existe explicação.
- **Controles** — os grupos de opções agora são pílulas curtas de 44 dp: a escolha usa a cor de destaque e as outras ficam com contorno fino. Os switches ficam à direita do título. Os sliders mantêm a trilha do Material 3 e a bolha com o valor.
- **Backup** — as duas ações de backup usam as mesmas linhas do resto dos Ajustes; o cabeçalho antigo do backup foi removido.
- **Pesquisa** — os resultados usam as linhas do Pixel e são agrupados por seção, mantendo os atalhos internos e o destaque.
- **Detalhes** — a dica em português agora é “Pesquisar ajustes”; os cartões usam `ts_card_bg`, o destaque fica reservado para cabeçalhos e seleções, e os temas claro e escuro compartilham as mesmas superfícies neutras.

## Validação

- Build release (R8) concluído com **zero avisos de compilação**; o `aapt` confirma **200 / 1.1.6.2**, `minSdk 21` e `targetSdk 34`; assinatura SHA-256 `cb8abd80…59e41ccd`, a mesma chave desde a 1.1.4.
- O APK foi instalado por cima da 1.1.6.1 num Galaxy A32 (Android 13), preservando os dados.
- Conferidos nos temas escuro e claro: Ajustes principal, Aparência, Tela inicial, Gaveta e pesquisa, Idioma e Backup e restauração; busca por “cor”; switches (tema agendado), troca de tema, slider de contorno da barra (1 → 2 → 1 dp), tela de backup e navegação de voltar. Nenhum travamento no logcat.
- Não testado em aparelhos Android 5.0–7.1.

## Instalação

1. Baixe **Tessera-1.1.6.2-200-release.apk** abaixo.
2. Instale por cima de qualquer versão 1.1.x. Ajustes, ícones, fontes e backups são preservados.
3. Vindo da **1.0.2.1 ou anterior**? A assinatura mudou na 1.1.4. Salve um backup, desinstale a versão antiga, instale esta versão e restaure o backup.

O `tessera.zip` contém o código-fonte completo desta versão. A chave de assinatura e as senhas não estão incluídas.
