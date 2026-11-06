# Arquitetura

Tauri 2: o app é uma casca em **Rust** (`windows/src-tauri/src`) com páginas em **TypeScript** (`windows/src`) dentro do WebView2.

## Janelas

| Rótulo | Página | Para quê |
|---|---|---|
| `island` | `index.html` | A ilha (painel transparente fixo 720×320) |
| `settings` | `settings.html` | Configurações |
| `mochi` | `mochi.html` | O astronauta solto na área de trabalho |
| `pill` | `pill.html` | A pílula de ditado/voz |
| `desk` | `desk.html` | Tela cheia |
| `player` | `player.html` | Vídeo destacado (sempre no topo) |

## Mapa do código

**Rust**: `assistant.rs` (comandos, regras, notícias), `chat.rs` (provedores, `effective_provider`), `vision.rs`, `faces.rs`, `security.rs`, `media.rs`, `custom.rs` (pasta de personalizações), `desk.rs`, `operator.rs`, `models.rs`/`modelfit.rs`, `mail/*`, `settings.rs`, `lib.rs`.

**TypeScript**: `island/*` (ilha, câmera, rostos), `views/*` (telas da ilha, mídia, guarda-roupa), `desk/*` (tela cheia: `scenes.ts`, `intro.ts`, `main.ts`), `mochi/*` (astronauta e roupas: `costumes.ts`, `customcostume.ts`), `core/*` (estado, `bridge.ts`, `custom.ts`, `customdefs.ts`, `customtemplates.ts`), `settings/*` (páginas, `customize.ts`), `hub/*`, `i18n/*`.

## Como a personalização funciona

1. `custom.rs` guarda/lista/apaga os `.json` em `personalizados\{cenarios,roupas,huds}`; emite `custom-changed`.
2. `core/custom.ts` lê tudo (`custom_list`), valida cada arquivo em `core/customdefs.ts` e registra: cenários em `desk/scenes.ts` (`registerCustomScenes`), roupas em `mochi/customcostume.ts` (`registerCustomCostumes`, que põe as roupas em `COSTUMES` sob `meu:<arquivo>`), HUDs num mapa.
3. Cada janela que desenha algo chama `watchCustom()` (ilha, pílula, mochi, tela cheia, configurações) e relê quando chega `custom-changed`.
4. As configurações `deskScene` e `deskHud` escolhem o que a tela cheia usa; `mochiOutfit` aceita `meu:<arquivo>`.

Os arquivos são interpretados, nunca executados: veja `parseScene`, `parseCostume`, `parseHud`.

## Armadilhas conhecidas (já resolvidas, não repita)

- **`listen` ouve tudo.** O `listen` global do Tauri 2 também recebe eventos que o Rust mandou a **outras** janelas (`emit_to`). Por isso `onEvent` em `core/bridge.ts` escuta pela própria janela (`getCurrentWebviewWindow().listen`). Sem isso, a ilha escondida tocava o mesmo vídeo da tela cheia (eco) e respondia ao pedido de câmera.
- **Janela criada em comando síncrono trava no Windows** (abre em branco). Comandos que criam janelas (`media_popout`, `media_fullscreen`) são `async`.
- **Argumentos do WebView2 devem ser idênticos em todas as janelas** (`BROWSER_ARGS` em `lib.rs`, `tauri.conf.json`, `tauri.linux.conf.json`): `--disable-features=msWebOOUI,msPdfOOUI,msSmartScreenProtection,CalculateNativeWinOcclusion --autoplay-policy=no-user-gesture-required --disable-renderer-backgrounding --disable-background-timer-throttling --disable-backgrounding-occluded-windows`.
- **Vídeo (iframe) não combina com** `mix-blend-mode`, animação de opacidade ou `opacity` no iframe: congela e fica preto. No holograma do vídeo não há nada disso; o cenário é desenhado a ~25 fps enquanto há vídeo.
- **Um provedor sempre responde**: `chat::effective_provider` troca o Claude sem chave por um servidor dinâmico ou provedor com chave. Use-o em todo lugar que escolhia o provedor à mão.
- **Configurações novas** entram em quatro lugares: struct, `Default`, JSON de exemplo e lista de chaves do teste em `settings.rs`, mais `DEFAULT_SETTINGS` em `core/state.ts`.
- **Textos novos** vão em `src/i18n/extra.json` com os 13 idiomas; o teste falha se faltar algum.

## Testes

- TypeScript: `npx tsc --noEmit -p .` e `npm test` (inclui `tests/custom.test.mjs`: todo modelo de personalização precisa ser válido).
- Rust: `cargo test` em `windows/src-tauri`. Funções puras (`chat::pick_provider`, `custom::safe_name`, regras de comando) têm testes.

## Compatibilidade com Linux

O mesmo projeto (`windows/`) gera o app para Windows e para Linux (AppImage, `.deb` e `.rpm`, pelo workflow `linux.yml`, tag `linux-v*`). A ilha aparece na borda superior em compositores com layer-shell (COSMIC, KDE Plasma, Hyprland, Sway); no GNOME abre como janela comum.

**Verificado em Linux (Ubuntu 24.04, na nuvem):** `cargo check` do crate inteiro sem erros, `cargo test --workspace` (665 + 34 testes) e `tsc` + `npm test` (527). Tudo o que é interface em TypeScript (ilha, tela cheia, Personalizar, roupas, sons, reconhecimento de rostos) é o mesmo código nas duas plataformas.

**Só no Windows** (no Linux o comando existe e responde que não é suportado, ou não faz nada):
- trazer para a frente uma janela já aberta (`focus_existing_windows`), controlar o computador pela tela cheia (clique e teclado do sistema, `SetWindowDisplayAffinity`), esconder a barra de tarefas na tela cheia;
- instalar programas por voz (winget), PowerShell, atalhos do Spotify por janela;
- atualização automática por instalador (no Linux o atualizador só mostra a página da release).

**Não verificado em Linux (precisa de teste manual):** câmera e microfone no WebKitGTK (permissão do portal), áudio de vídeos do YouTube na janela de tela cheia, ambiente sonoro espacial, e o comportamento do layer-shell em cada compositor.

Para compilar em Linux é preciso: `libwebkit2gtk-4.1-dev libgtk-layer-shell-dev libayatana-appindicator3-dev librsvg2-dev libssl-dev libdbus-1-dev libasound2-dev` (o workflow instala). O `sherpa-onnx-sys` baixa uma biblioteca do GitHub na primeira compilação; sem internet, aponte `SHERPA_ONNX_ARCHIVE_DIR` para a pasta com o `.tar.bz2`.
