# Tessera 1.1.6.4

Tessera 1.1.6.4 (versionCode **202**) fixes disappearing icons in the app drawer and adds tablet support. Same signing key, same permissions, no new dependency, `minSdk 21` and `targetSdk 34`.

## What changed

- **Disappearing drawer icons fixed** — the first row (and sometimes other icons) could stay invisible until the drawer was reopened. The RecyclerView item animator was fighting the drawer's staggered entrance over the same alpha/scale; the item animator is now disabled (the drawer has its own opening animation), the staggered entrance always ends visible even when cancelled, stale spring callbacks can no longer touch the current drawer, and recycled tiles are reset before being shown again.
- **Tablet support**:
  - On tablets (smallest width ≥ 600 dp) the launcher is no longer locked to portrait; phones stay in portrait.
  - The home screen, drawer and widgets share one adaptive grid: 4 columns on phones, 5 in tablet portrait and 6 on wide tablets (≥ 840 dp).
  - The drawer uses at least the columns chosen in Settings and grows automatically (up to 6).
  - Widget sizes are clamped to the current grid and backups adapt to the device restoring them.
  - Folders open larger on tablets (4 columns, up to 4 visible rows).
  - The search bar, dock and drawer search field are centered with a comfortable width on large screens; new `values-sw600dp-land` dimensions for landscape tablets.

## Validation

- Debug and release (R8) builds completed with **zero compiler warnings**; 98 XML resources validated; `aapt` confirms **202 / 1.1.6.4**, `minSdk 21` and `targetSdk 34`; signature SHA-256 `cb8abd80…59e41ccd`.
- Installed on a Galaxy A32 (Android 13). Drawer stress test: 6 rapid open/close cycles and 5 reloads during opening, always with the first row visible.
- Tablet layout simulated with `wm size`/`wm density` (1200×1920 and 1920×1200 at 240 dpi): home screen with 5/6 columns, drawer with 5/6 columns, larger folder and live rotation between portrait and landscape. The device display was restored afterwards.
- Not tested on a physical tablet or on Android 5.0–7.1 devices.

## Install

1. Download **Tessera-1.1.6.4-202-release.apk** below.
2. Install it over any Tessera 1.1.x release. Settings, icons, fonts and backups are preserved.
3. Coming from **1.0.2.1 or earlier**? The signing key changed in 1.1.4. Save a backup first, uninstall the old app, install this release and restore the backup.

`tessera.zip` is the complete source tree of this release. The keystore and its passwords are not included.

---

# Tessera 1.1.6.4 (português)

A versão 1.1.6.4 (versionCode **202**) corrige o sumiço de ícones na gaveta e adiciona suporte a tablets. Mesma assinatura, mesmas permissões, nenhuma dependência nova, `minSdk 21` e `targetSdk 34`.

## O que mudou

- **Sumiço de ícones na gaveta corrigido** — a primeira fileira (e às vezes outros ícones) podia ficar invisível até fechar e reabrir a gaveta. A animação padrão de itens do RecyclerView disputava o alpha/escala com a entrada em cascata; ela foi desligada (a gaveta tem animação própria), a entrada em cascata sempre termina visível mesmo se cancelada, um fim de mola antigo não mexe mais na gaveta atual e as células recicladas são restauradas antes de aparecer de novo.
- **Suporte a tablets**:
  - Em tablets (lado menor de 600 dp ou mais) o app não fica mais travado em retrato; celulares continuam em retrato.
  - A tela inicial, a gaveta e os widgets usam a mesma grade adaptativa: 4 colunas no celular, 5 em tablet em retrato e 6 em telas largas (840 dp ou mais).
  - A gaveta usa no mínimo as colunas escolhidas nos Ajustes e cresce sozinha (até 6).
  - Tamanhos de widget são limitados à grade atual e os backups se adaptam ao aparelho que restaura.
  - Pastas abrem maiores em tablet (4 colunas, até 4 linhas visíveis).
  - Barra de busca, dock e campo de busca da gaveta ficam centralizados e com largura confortável em telas grandes; novas medidas em `values-sw600dp-land` para tablet deitado.

## Validação

- Builds debug e release (R8) com **zero avisos de compilação**; 98 XMLs validados; `aapt` confirma **202 / 1.1.6.4**, `minSdk 21` e `targetSdk 34`; assinatura SHA-256 `cb8abd80…59e41ccd`.
- Instalado no Galaxy A32 (Android 13). Teste de estresse da gaveta: 6 aberturas/fechamentos rápidos e 5 recargas durante a abertura, sempre com a primeira fileira visível.
- Layout de tablet simulado com `wm size`/`wm density` (1200×1920 e 1920×1200 a 240 dpi): tela inicial com 5/6 colunas, gaveta com 5/6 colunas, pasta maior e rotação ao vivo entre retrato e paisagem. A tela do aparelho foi restaurada depois.
- Não testado em tablet físico nem em aparelhos Android 5.0–7.1.

## Instalar

1. Baixe o **Tessera-1.1.6.4-202-release.apk** abaixo.
2. Instale por cima de qualquer versão 1.1.x do Tessera. Ajustes, ícones, fontes e backups são mantidos.
3. Vindo da **1.0.2.1 ou anterior**? A assinatura mudou na 1.1.4. Salve um backup antes, desinstale o app antigo, instale esta versão e restaure o backup.

`tessera.zip` é a árvore de código completa desta versão. O keystore e as senhas não estão incluídos.
