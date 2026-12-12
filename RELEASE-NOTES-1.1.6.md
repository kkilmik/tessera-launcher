# Tessera 1.1.6

Tessera 1.1.6 (versionCode **198**) finishes the visual cleanup and makes Settings, Appearance and the setup wizard feel more alive, without new permissions or heavy dependencies.

## Changes

- **Real home preview in Settings.** The oversized hero and the fake-dot preview are gone. A compact 104 dp preview now draws the actual dock icons (read directly from `PackageManager`), folders, the search pill and the current colors. It refreshes when you return to Settings and never reads the wallpaper or asks for storage access.
- **Version label fixed.** The footer now reads “Versão 1.1.6” / “Version 1.1.6”, with the missing space.
- **Collapsing Appearance header.** Back and search stay in a fixed top bar; the 40 sp title fades and shrinks as you scroll while a 20 sp title fades in. The duplicate subtitle “Tema e cores · Fonte · Ícones” and the first “Tema e cores” header card were removed.
- **Theme and switches.** Auto, light and dark are now three drawn miniatures with a tonal container on the selected one. Scheduled theme, system colors and themed icons use real Material switches.
- **Accent swatches.** Selecting a color morphs the circle into a squircle with a check mark and applies the accent immediately. Section headers cycle through primary, secondary and tertiary roles and four simple shapes.
- **Wizard cleanup.** Confetti is gone, the wavy bar became a thin Material linear progress indicator, the color grid uses the same morphing swatches, and the final card has room to scroll clear of the buttons.
- **Fewer repeated flowers.** The eight-petal vector behind small settings icons became a plain tonal circle; simple category shapes are used outside the brand. The app icon is untouched.
- **“Animações de mosaico” → “Animações” / “Mosaic animations” → “Animations”** in the UI, help, search and comments.
- **Less repetitive text.** 37 subtitles that only repeated the “i” explanation were removed; the “i” stays on every row.

No new permissions, no new dependency, `minSdk 21`, `targetSdk 34` and the same signing key since 1.1.4.

## Validation

Debug and release (R8) builds completed with **zero warnings**. The release was installed on a Galaxy A32 (Android 13) and checked in dark and light themes: real dock preview, collapsing title, search for “Animações”, theme miniatures, switches, accent change, and the wizard through step 12 without confetti.

## Install

1. Download **Tessera-1.1.6-198-release.apk** below.
2. Install it over any Tessera 1.1.x release. Settings, icons, fonts and backups are preserved.
3. Coming from **1.0.2.1 or earlier**? The signing key changed in 1.1.4. Save a backup first, uninstall the old app, install this release and restore the backup.

`tessera.zip` is the complete source tree of this release. The keystore and its passwords are not included.

---

# Tessera 1.1.6 (português)

A versão 1.1.6 (versionCode **198**) termina a limpeza visual e deixa Ajustes, Aparência e a configuração inicial mais vivos, sem permissões novas nem dependências pesadas.

## Mudanças

- **Prévia real nos Ajustes.** O destaque gigante e a prévia de bolinhas falsas saíram. Uma prévia compacta de 104 dp desenha os ícones reais do dock (lidos direto do `PackageManager`), as pastas, a barra de busca e as cores atuais. Atualiza ao voltar para os Ajustes e nunca lê o papel de parede nem pede acesso ao armazenamento.
- **Versão corrigida.** O rodapé agora mostra “Versão 1.1.6” / “Version 1.1.6”, com o espaço que faltava.
- **Cabeçalho que encolhe.** Voltar e busca ficam numa barra fixa; o título de 40 sp some e encolhe ao rolar enquanto um título de 20 sp aparece. O subtítulo repetido “Tema e cores · Fonte · Ícones” e o primeiro cartão “Tema e cores” foram removidos.
- **Tema e interruptores.** Automático, claro e escuro agora são três miniaturas desenhadas, com container tonal na escolhida. Tema agendado, cores do sistema e ícones temáticos usam interruptores de verdade.
- **Bolinhas de destaque.** Ao escolher uma cor, o círculo vira um quadradinho arredondado com ✓ e o destaque é aplicado na hora. Os cabeçalhos alternam os papéis primary, secondary e tertiary e quatro formas simples.
- **Limpeza do wizard.** O confete saiu, a barra ondulada virou uma barra linear fina do Material, a grade de cores usa as mesmas bolinhas com forma e o cartão final tem espaço para rolar sem ficar sob os botões.
- **Menos flores repetidas.** O vetor de oito pétalas atrás dos ícones pequenos virou um círculo tonal; formas simples identificam as categorias fora da marca. O ícone do app não mudou.
- **“Animações de mosaico” → “Animações” / “Mosaic animations” → “Animations”** na interface, na ajuda, na busca e nos comentários.
- **Menos texto repetido.** 37 subtítulos que só repetiam a explicação do “i” foram removidos; o “i” continua em cada linha.

Sem permissão nova, sem dependência nova, `minSdk 21`, `targetSdk 34` e a mesma assinatura desde a 1.1.4.

## Validação

Builds debug e release (R8) com **zero avisos**. O release foi instalado num Galaxy A32 (Android 13) e conferido nos temas escuro e claro: prévia real do dock, título que encolhe, busca por “Animações”, miniaturas de tema, interruptores, troca de destaque e o wizard até o passo 12 sem confete.

## Instalação

1. Baixe **Tessera-1.1.6-198-release.apk** abaixo.
2. Instale por cima de qualquer versão 1.1.x. Ajustes, ícones, fontes e backups são preservados.
3. Vindo da **1.0.2.1 ou anterior**? A assinatura mudou na 1.1.4. Salve um backup, desinstale a versão antiga, instale esta versão e restaure o backup.

O `tessera.zip` contém o código-fonte completo desta versão. A chave de assinatura e as senhas não estão incluídas.
