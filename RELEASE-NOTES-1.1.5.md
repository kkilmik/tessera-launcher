# Tessera 1.1.5

Tessera 1.1.5 (versionCode **197**) improves animation performance, adds the app opening style to the setup wizard and cleans up the source tree.

## Changes

- **Smoother drawer and home entrances.** No rotation, a capped 150 ms total stagger, shorter durations and hardware layers only while animating. Springs used for layout movement no longer bounce; the playful spring remains for small details.
- **Cheaper blur.** Menus apply a fixed-radius blur instead of animating the radius every frame. Folders use scale and dimming only. Blur is disabled on low-RAM devices and when animations are off.
- **Faster app launches.** `startActivity` runs before any local effect, and the drawer close delay follows the actual animation speed.
- **Transitions between Tessera screens.** A short fade for Settings, Setup, About and the settings hub, using `overrideActivityTransition` on API 34+ and `overridePendingTransition` below. Disabled when animations are off.
- **New setup step: App opening.** System, Zoom or Reveal, right after the Dock step. The wizard now has 12 steps and shows an animated miniature preview of each style. It writes the same preference as **Settings → Home screen → App opening**, which backups already include.
- **Source cleanup.** 524 hash-named string keys renamed to semantic names in both languages, two unused view classes removed (779 lines), 66 unused strings, 12 unused drawables and one unused layout deleted, and comments and UI text revised in English and Portuguese.

## Measured on a Galaxy A32 (Android 13)

Same gesture script before and after, with `dumpsys gfxinfo framestats`:

| Scenario | Janky frames | Slow UI thread | Missed vsync |
|---|---|---|---|
| App menu (before) | 37.7% | 86 | 33 |
| App menu (after) | 19.8–23.7% | 14 | 7 |
| Drawer (before) | 4.7% | 2 | 3 |
| Drawer (after) | 3.5% | 0 | 0 |

Debug and release (R8) builds completed with **zero warnings**. The app was also exercised with the system animation scale set to 0, 1 and 10.

## Install

1. Download **Tessera-1.1.5-197-release.apk** below.
2. Install it over any Tessera 1.1.x release. Settings, icons, fonts and backups are preserved.
3. Coming from **1.0.2.1 or earlier**? Follow the clean-install steps in the [1.1.4 release notes](RELEASE-NOTES-1.1.4.md) first (the signing key changed in 1.1.4).

`tessera.zip` is the complete source tree of this release. The keystore and its passwords are not included.

---

# Tessera 1.1.5 (português)

A versão 1.1.5 (versionCode **197**) melhora o desempenho das animações, leva a escolha de abertura de apps para a configuração inicial e limpa o código-fonte.

## Mudanças

- **Gaveta e tela inicial mais fluidas.** Sem rotação, atraso total limitado a 150 ms, durações menores e camada de hardware só durante a animação. As molas de layout não quicam mais; o exagero ficou só para detalhes.
- **Desfoque mais barato.** Os menus aplicam raio fixo em vez de animar o desfoque a cada quadro. As pastas usam só escala e escurecimento. O desfoque fica desligado em aparelhos com pouca memória e com as animações desligadas.
- **Abertura de app mais rápida.** O `startActivity` roda antes de qualquer efeito local, e o atraso para fechar a gaveta acompanha a velocidade real da animação.
- **Transição entre telas do Tessera.** Um fade curto em Ajustes, Configuração inicial, Sobre e hubs, com `overrideActivityTransition` na API 34+ e `overridePendingTransition` nas anteriores. Desligada quando as animações estão desligadas.
- **Nova etapa: Abertura de apps.** Sistema, Zoom ou Revelar, logo depois do Dock. O wizard passa a ter 12 etapas e demonstra cada estilo em miniatura. Grava a mesma preferência de **Ajustes → Tela inicial → Abertura de apps**, que já entra no backup.
- **Limpeza do código.** 524 chaves de strings com nome de hash renomeadas nos dois idiomas, duas classes de view sem uso removidas (779 linhas), 66 strings, 12 drawables e um layout sem uso excluídos, além de revisão de comentários e textos em português e inglês.

## Medido no Galaxy A32 (Android 13)

Mesmo roteiro de gestos antes e depois, com `dumpsys gfxinfo framestats`:

| Cenário | Quadros fora do prazo | UI lenta | Vsync perdido |
|---|---|---|---|
| Menu de app (antes) | 37,7% | 86 | 33 |
| Menu de app (depois) | 19,8–23,7% | 14 | 7 |
| Gaveta (antes) | 4,7% | 2 | 3 |
| Gaveta (depois) | 3,5% | 0 | 0 |

Builds debug e release (R8) com **zero avisos**. O app também foi exercitado com a escala de animação do sistema em 0, 1 e 10.

## Instalação

1. Baixe **Tessera-1.1.5-197-release.apk** abaixo.
2. Instale por cima de qualquer versão 1.1.x. Ajustes, ícones, fontes e backups são preservados.
3. Vindo da **1.0.2.1 ou anterior**? Siga antes os passos de instalação limpa das [notas da 1.1.4](RELEASE-NOTES-1.1.4.md) (a assinatura mudou na 1.1.4).

O `tessera.zip` contém o código-fonte completo desta versão. A chave de assinatura e as senhas não estão incluídas.
