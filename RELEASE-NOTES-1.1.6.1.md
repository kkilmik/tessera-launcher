# Tessera 1.1.6.1

Tessera 1.1.6.1 (versionCode **199**) is a bug-fix release on top of 1.1.6. Same signing key, same permissions and the same Android 5.0+ support.

## Fixes

- **Crash on Android 5.0–7.1 with profiles.** `LauncherApps.getProfiles()` only exists from Android 8.0 (API 26); calls are now guarded, and app shortcuts are only advertised from Android 7.1 (API 25). Previously the default profile path could throw `NoSuchMethodError`, which `catch (Exception)` did not catch.
- **Settings preview refresh.** The dock preview now reloads when you return from Settings instead of showing a cached image.
- **Backup validation.** A structurally invalid backup now fails before changing anything; invalid entries, unknown types, a malformed widget list and a missing gallery PNG in the zip are rejected. An icon saved as `"file"` is recognized as well as `"file:"`.
- **Widget restore.** Only the first restore attempt replaces the widgets on the device; later attempts no longer erase widgets added afterwards. An empty widget list finishes immediately. Restored widgets are only placed in rows that exist on the page.
- **Save/Restore after rotation.** Backup save and restore no longer lose the pending action when the activity is recreated with the file picker open.
- **Folder names.** Tab and pipe characters are normalized consistently when creating a folder and when building the home key.
- **“Remove widgets” after a crash.** The widget host is resumed, so widgets can be added again.
- **Reveal animation.** Cancelling the reveal removes the pending callback, so it cannot start after the view is detached.
- **Theme on Android 5.0–7.1.** The display-cutout attribute moved to `values-v27`, keeping the base theme compatible with older versions.
- **Small UI fixes.** Eight layouts now use `app:tint` instead of `android:tint`; the profile string uses `%1$d` for the app count.

No new permissions, no new dependency, `minSdk 21`, `targetSdk 34` and the same signing key since 1.1.4.

## Validation

- `lintDebug`: **0 errors, 126 warnings** (the 1.1.6 baseline had 19 errors).
- Debug and release (R8) builds completed successfully.
- The debug APK and then the release APK were installed over the existing Tessera installation (same signing key), preserving data. Both opened without crashes and reported version 1.1.6.1 (199) on a Galaxy A32 (Android 13).
- Not tested on Android 5.0–7.1 devices; the API guards were validated statically.

## Install

1. Download **Tessera-1.1.6.1-199-release.apk** below.
2. Install it over any Tessera 1.1.x release. Settings, icons, fonts and backups are preserved.
3. Coming from **1.0.2.1 or earlier**? The signing key changed in 1.1.4. Save a backup first, uninstall the old app, install this release and restore the backup.

`tessera.zip` is the complete source tree of this release. The keystore and its passwords are not included.

---

# Tessera 1.1.6.1 (português)

A versão 1.1.6.1 (versionCode **199**) corrige bugs da 1.1.6. Mesma assinatura, mesmas permissões e o mesmo suporte do Android 5.0 em diante.

## Correções

- **Travamento no Android 5.0–7.1 com perfis.** `LauncherApps.getProfiles()` só existe a partir do Android 8.0 (API 26); as chamadas agora são protegidas, e os atalhos de apps só aparecem a partir do Android 7.1 (API 25). Antes, o caminho padrão podia lançar `NoSuchMethodError`, que o `catch (Exception)` não capturava.
- **Prévia dos Ajustes.** A prévia do dock recarrega ao voltar dos Ajustes em vez de mostrar uma imagem em cache.
- **Validação de backup.** Um backup com estrutura inválida agora falha antes de mudar qualquer coisa; entradas inválidas, tipos desconhecidos, lista de widgets malformada e PNG de galeria ausente no zip são rejeitados. O ícone salvo como `"file"` também é reconhecido, além de `"file:"`.
- **Restauração de widgets.** Só a primeira tentativa substitui os widgets do aparelho; as seguintes não apagam mais widgets adicionados depois. Lista vazia conclui na hora. Widgets restaurados só ocupam linhas que existem na página.
- **Salvar/Restaurar após rotação.** A ação pendente não se perde mais quando a tela é recriada com o seletor de arquivos aberto.
- **Nomes de pasta.** Tab e pipe são normalizados na criação da pasta e na chave da home.
- **“Remover widgets” após travamento.** O host de widgets volta a funcionar, permitindo adicionar widgets de novo.
- **Animação de revelação.** Cancelar remove o callback pendente, que não pode mais começar depois que a view é desanexada.
- **Tema no Android 5.0–7.1.** O atributo de recorte de tela foi movido para `values-v27`, mantendo o tema base compatível com versões antigas.
- **Pequenos ajustes de interface.** Oito layouts usam `app:tint` em vez de `android:tint`; o texto de perfil usa `%1$d` para a contagem de apps.

Sem permissão nova, sem dependência nova, `minSdk 21`, `targetSdk 34` e a mesma assinatura desde a 1.1.4.

## Validação

- `lintDebug`: **0 erros, 126 avisos** (a base da 1.1.6 tinha 19 erros).
- Builds debug e release (R8) concluídos com sucesso.
- O APK debug e depois o release foram instalados por cima da instalação existente do Tessera (mesma chave), preservando os dados. Os dois abriram sem travamento e mostraram a versão 1.1.6.1 (199) num Galaxy A32 (Android 13).
- Não testado em aparelhos Android 5.0–7.1; as proteções de API foram validadas estaticamente.

## Instalação

1. Baixe **Tessera-1.1.6.1-199-release.apk** abaixo.
2. Instale por cima de qualquer versão 1.1.x. Ajustes, ícones, fontes e backups são preservados.
3. Vindo da **1.0.2.1 ou anterior**? A assinatura mudou na 1.1.4. Salve um backup, desinstale a versão antiga, instale esta versão e restaure o backup.

O `tessera.zip` contém o código-fonte completo desta versão. A chave de assinatura e as senhas não estão incluídas.
