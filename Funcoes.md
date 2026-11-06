# Funções do Yami para Windows

Documentação das funções acrescentadas ao fork Yami (Tauri 2, Windows e Linux) sobre o Coucou. Cada seção diz **o que faz**, **como usar**, **onde está o código** e **o que ainda precisa de confirmação no Windows**.

> Estado da verificação (0.5.12, no Windows): `npx tsc --noEmit -p .` passa, `npm test` passa (531 testes) e `cargo test` passa (682 + 30 testes, 5 ignorados). A parte que depende de câmera, WebView2, tela cheia ou do computador real só se confirma rodando o app (`rodar-yami.bat`); veja o [roteiro de teste](Roteiro-de-teste).


## 1. Contas de e-mail: SMTP, IMAP e POP3

**O que faz.** Além do Outlook clássico e do Gmail, o Yami agora envia por qualquer servidor **SMTP** e lê por **IMAP** ou **POP3**. A página *Email → Visão geral* ganhou "Contas de e-mail" e um quadro "O que cada conexão pode e não pode fazer".

| Conexão | Lê | Envia | Observações |
|---|---|---|---|
| Outlook (clássico, Windows) | sim | sim | só com o Outlook clássico aberto |
| Gmail (conta Google conectada) | sim | abre a página do Gmail | precisa reconectar uma vez pela nova permissão |
| SMTP | não | sim (anexos até 18 MB) | não guarda cópia em Enviados; Gmail/Outlook.com/Yahoo/iCloud exigem senha de app; OAuth não suportado |
| IMAP | sim | não (use SMTP) | marca lida/importante, move para pasta (cria se faltar), spam, com Desfazer; busca nas últimas 200 mensagens, só remetente e assunto |
| POP3 | só baixa | não | sem pastas nem spam: só "lida" e "importante", guardados no PC; nada é apagado no servidor |

**Como usar.** Configurações → Yami → Email → Visão geral. Escolha um provedor pronto (Gmail, Outlook.com, Yahoo, iCloud, UOL) ou preencha servidor, porta e segurança (STARTTLS ou SSL/TLS). "Enviar e-mail de teste" e "Testar conexão" validam antes de usar. Senhas vão para o cofre de credenciais do sistema, nunca para o arquivo de configurações.

**Código.** `src-tauri/src/mail/{smtp,imap,pop3,inbox,mime,net,gmail,mod}.rs`; página `src/hub/pages/mailaccounts.ts`. Os leitores de protocolo foram testados contra servidores falsos.

## 2. Câmera: olhos, "o que você vê?" e memória visual

- **Olhos seguem o rosto** (Configurações → Geral → "Olhos me seguem"): na barra fina da ilha, o astronauta olha para o seu rosto pela câmera. Detector `human.js` (BlazeFace) rodando no PC, imagens nunca salvas nem enviadas. Na **tela cheia** o astronauta também segue o rosto, se a opção estiver ligada.
- **"O que você vê?"** tira uma foto, manda a um modelo de visão e fala a descrição. O prompt foi refeito para descrever pessoas (quantas, o que fazem), objetos e ambiente, sem dar nome. Se a câmera estiver ocupada, o erro agora é claro; o tempo limite é de 240 s e o quadro foi reduzido (512 px) para modelos locais lentos.
- **Que objeto é esse?** identifica o que está na mão; se a certeza for baixa, pesquisa na web.
- **Lembrar do que a câmera vê** (opcional): de tempos em tempos guarda só um **texto** do que viu (por 14 dias), para responder "onde deixei a chave?".
- **Permissão da câmera**: o pop-up do Edge/WebView2 fora do tema foi removido; o Yami concede a câmera só às suas próprias páginas (`webview_drop.rs`).

**Código.** `src-tauri/src/vision.rs`, `src/island/eyecam.ts`, `src-tauri/src/webview_drop.rs`.

## 3. Modelos: classificação pelo hardware e "Usar"

- A página **Dependências** classifica cada modelo (texto, raciocínio, código, visão, embeddings) em **Ótimo / Bom / Lento / Não recomendado** conforme RAM, CPU e GPU do PC, e sugere os compatíveis em cada tipo. Cálculo: tokens/s estimados (CPU ≈ 15 × threads/8 ÷ GB do modelo; GPU ≈ 150 ÷ GB, com descarga parcial), tempo da primeira resposta de visão ≈ 5 + 22 × GB s, memória necessária ≈ GB × 1,25 + 2.
- Os modelos sugeridos entram como dependências baixáveis.
- **Usar** ajusta o modelo **do tipo certo** (texto, código, visão…) sem precisar mudar lá em cima.
- `testar-modelos.ps1` / `.bat` rodam um benchmark e geram `relatorio-modelos.txt` (não vai para o git).

**Código.** `src-tauri/src/{models,modelfit}.rs`, `src/settings/main.ts`, `src/core/bridge.ts`.

## 4. Mídia: imagem grande, YouTube, janela destacável

**Imagem.** Ao perguntar "o que você vê?", a ilha abre com a foto como **miniatura holográfica** (moldura ciano, linhas de varredura, feixe saindo do astronauta) e a descrição ao lado, com rolagem e espaçamento. **Clique na miniatura para ampliar** e clique de novo para recolher. O rosto reconhecido ganha um anel com o nome, e os olhos do astronauta o seguem. Fica na tela até você fechar (a narração não a derruba).

**YouTube.** "Quero ver o último vídeo do Winderson Nunes" abre o vídeo **dentro da ilha**. Botões em ícones: abrir no navegador, **destacar** (janela flutuante sempre no topo, arrastável pela barra), tela cheia e fechar. Falar "abre no navegador" / "destaca" / "tela cheia" / "fecha" também funciona.
- Se o YouTube recusar o embed (erro 153) ou o vídeo ficar parado 6 s, aparece a miniatura com os botões de destacar e navegador.
- **Argumentos do WebView2** foram alterados em todas as janelas para evitar congelamento de vídeo em janela transparente: `--disable-features=…,CalculateNativeWinOcclusion --disable-renderer-backgrounding --disable-background-timer-throttling --disable-backgrounding-occluded-windows` (em `BROWSER_ARGS`, `tauri.conf.json` e `tauri.linux.conf.json`, que devem ser **idênticos**).

**Pilha de notificações e prévias.** Uma nova mensagem ou prévia não derruba o que está na tela: o item em foco continua grande e os demais ficam numa faixa de miniaturas (até 20 itens). Clique numa miniatura para colocá-la em foco e use o X para dispensá-la. Código da pilha: `src/core/layout.ts`, `src/views/views.ts`, `src/views/media.css`, `src/island/island.ts` e `src-tauri/src/media.rs`.

**Código.** `src-tauri/src/media.rs`, `src/views/media.{ts,css}`, `src/player/main.ts` + `player.html`, `src/island/voicenote.ts`, CSP em `tauri.conf.json` (`frame-src` do YouTube, `img-src` de `i.ytimg.com`), permissão `core:window:allow-start-dragging`.

## 5. Reconhecimento de pessoas e pets

**O que faz.** O rosto vira 1024 números (`human.js`, modelo `faceres`) **no PC**. "O que você vê?" passa a dizer "Reconheço você, Eduardo. Reconheço Clécio." e nomeia os anéis na imagem (ilha e tela cheia).

**Cadastro** (Configurações → **Segurança** → Pessoas que o Yami conhece):
- **Câmera**: 3 fotos suas na hora.
- **Fotos**: digite o nome e escolha uma ou mais fotos.
- **Pasta de fotos**: o nome vem da pasta da pessoa (`Pasta/Ana/1.jpg`) ou do arquivo (`Clécio 1.jpg`).
- **Arquivo de rostos**: importar/exportar `yami-rostos.json` (só números e miniaturas), para levar a outro PC.
- **Por voz**: com a foto na ilha, "esse sou eu" ou "esse é o Clécio" cadastra o rosto; "esse é minha cachorra Lua" cadastra um pet.
- Marque **"Sou eu"** na sua entrada (usada no bloqueio e nas boas-vindas).

**Pets.** Cachorro e gato são achados pelo modelo de objetos (`centernet`) e diferenciados pela **pelagem** (cores e distribuição de claro/escuro). É uma aproximação, bem menos precisa que um rosto: funciona melhor com um pet diferente dos outros animais mostrados à câmera. Animais não cadastrados não são mencionados.

**Limiares** (constantes em `src/island/faces.ts`): rosto `MATCH = 0.62` com folga `LEAD = 0.04` sobre o segundo colocado; pet `PET_MATCH = 0.93`. São valores iniciais: ajuste se errar ou não reconhecer.

**Código.** `src/island/faces.ts`, `src/settings/people.ts`, `src-tauri/src/faces.rs` (lista em disco e frase), modelos em `public/eyecam/models/` (`faceres`, `centernet`, `blazeface`).

## 6. Segurança: bloqueio por rosto

Configurações → **Segurança** (aba própria):
- **Só funcionar depois de reconhecer meu rosto**: a câmera fica ligada e o assistente **não responde a nada** (voz, chat, ofertas) até reconhecer quem está marcado como "Sou eu". Volta a bloquear depois do tempo escolhido sem o seu rosto (1, 2, 5, 10, 30 min).
- Bloqueado e sem te reconhecer, o astronauta **dorme** (olhos fechados, "zz").
- **Saída de emergência**: se a câmera falhar, desligue a opção nesta aba: as configurações não dependem do rosto.

**Código.** `src/island/faceguard.ts` (vigia a câmera a cada 3 s), `src-tauri/src/security.rs` (`security_present` / `security_absent`, `locked()`), gancho no topo de `assistant.rs::run_with_inner` e em `quiet()`.

## 7. Boas-vindas ao voltar, ausência e notícias

Com **"Dar boas-vindas ao voltar"** ligado e após o tempo de ausência escolhido (10 min a 2 h):
1. O Yami cumprimenta por horário ("Boa tarde, Eduardo! Bem-vindo de volta") e pergunta se quer continuar de onde pararam.
2. Se você quiser, conta o que aconteceu **enquanto você esteve fora**: mensagens do WhatsApp, notificações e agentes que terminaram (registrados por `security::note`).
3. Depois oferece as **últimas notícias**.

**Gosto de notícias.** Ele conta quantas vezes você pede cada assunto (tecnologia, esportes, economia, política, ciência, games, saúde, entretenimento, mundo). Depois de duas vezes, as boas-vindas oferecem notícias **desse** assunto (busca na web + resumo). Você também pode dizer "gosto de notícias de tecnologia". Guardado em `noticias-gosto.json`.

**Código.** `src-tauri/src/security.rs` (parte pura testada: saudação, resumo, gosto), `assistant.rs::news_about`, `recap.rs` (agente terminou).

## 8. Tela cheia: chegada da nave, holograma, controle do computador

- **Abrir direto em tela cheia**: Configurações → Geral → "Abrir em tela cheia" (3,5 s depois de iniciar).
- **Chegada**: uma nave desce, pousa (poeira), abre a escotilha, o astronauta sai, caminha até o centro e cumprimenta com um cartão de texto. A nave fica estacionada ao lado. Pulada se já houver foto ou vídeo na tela.
- **Holograma**: foto e vídeo aparecem projetados pelo astronauta, que segue a pessoa da foto com os olhos (ou "estuda" a imagem se não houver rosto). **Um novo comando oculta** a foto e a descrição.
- **Controlar o computador pela tela cheia**: ao operar (ex.: "abre o bloco de notas e escreve…"), a janela de tela cheia deixa o mouse e o teclado passarem, não pega foco e sai das capturas de tela (`SetWindowDisplayAffinity`, Windows 10 2004+). O modelo vê e clica nos programas reais por baixo, enquanto o holograma mostra **a tela ao vivo** com a legenda do passo ("Clicando…") e os olhos do astronauta seguindo o ponto do clique. Ao terminar, devolve o controle. Em Windows mais antigo, a janela se esconde durante o trabalho. **Para interromper**: diga "para" ou "cancela" (o Esc não funciona enquanto opera).

- **Sons da tela cheia**: ao abrir, toca a mesma musiquinha de abertura ("greeting") da ilha. Enquanto o Yami está em espera (sem ouvir, pensar, falar nem mostrar imagem ou vídeo), toca um **som ambiente espacial** baixinho, gerado no próprio app (um pad grave que "respira" e notas agudas suaves com eco, como estrelas). Entra em fade de 3 s e sai em 1 s assim que o Yami começa a ouvir, pensar, falar ou mostrar algo, e o áudio é fechado quando fica em silêncio. Segue "Sons" nas Configurações (ligado/desligado e volume). Código: `src/core/ambient.ts`, `src/desk/main.ts` (`syncAmbient`, `applySound`).

**Código.** `src/desk/{main,intro}.ts`, `desk.html`, `src-tauri/src/desk.rs` (`operating`, `operating_frame`), `src-tauri/src/operator.rs` (`DeskGuard`, quadros), `src-tauri/src/lib.rs` (abrir em tela cheia).

## 9. Configurações novas

Todas em `settings.json` (camelCase) e em `src/core/state.ts` (`DEFAULT_SETTINGS`) / `src-tauri/src/settings.rs`:

| Chave | Padrão | Função |
|---|---|---|
| `eyeCamera` | `false` | olhos seguem o rosto (já existia; agora vale também na tela cheia) |
| `visionMemory` | `false` | guardar texto do que a câmera vê |
| `faceLock` | `false` | bloqueio por rosto |
| `faceLockMinutes` | `2` | minutos de ausência para bloquear |
| `welcomeBack` | `false` | boas-vindas ao voltar |
| `welcomeMinutes` | `30` | minutos que contam como "um tempo" |
| `openFullscreen` | `false` | iniciar em tela cheia |

Ao acrescentar uma chave, atualize também a lista de chaves no teste de `settings.rs`.

## 10. Arquivos guardados no PC

Na pasta local do Yami (`%LOCALAPPDATA%\Yami`):

| Arquivo | Conteúdo |
|---|---|
| `rostos.json` | pessoas e pets: nome, miniatura 72 px, números do rosto. Nunca a foto inteira |
| `noticias-gosto.json` | peso de cada assunto de notícias |
| `ultimo-visto.txt` | quando o seu rosto foi visto pela última vez |
| `observacoes.txt` | texto do que a câmera viu (14 dias) |

Senhas de e-mail ficam no cofre de credenciais do sistema.

## Limitações conhecidas

- Reconhecimento de pets por pelagem é aproximado; reconhecimento de rosto não tem prova de vida.
- A câmera fica ligada enquanto o bloqueio ou as boas-vindas estiverem ligados.
- O YouTube pode recusar o embed em alguns vídeos; o travamento depende do WebView2 (mitigado pelos novos argumentos).
- "Use o computador para…" e "abra X e faça Y" consultam as habilidades antes de mexer na tela (o "abra X" sozinho só abre o app; "use o navegador" não consulta): se uma ação combinar, ela roda após a confirmação do comando exato; assuntos especializados sem habilidade (banco de dados, SQL, DBeaver, produção, deploy) recebem "Não tenho essa habilidade"; o resto segue pela tela.
- Enquanto controla o computador, a ilha fica aberta com a prévia, o passo atual e o botão Cancelar até terminar ou ser cancelada; qualquer pedido por voz ou chat recebe "Estou ocupado executando…", e "cancelar" interrompe sem esperar o modelo. Um clique do modelo embaixo da ilha aberta cai na ilha.
- Controle do computador pela tela cheia depende de `WDA_EXCLUDEFROMCAPTURE` (Windows 10 2004+) e de os cliques atravessarem a janela; não testado em vídeo real.
- Pilha de prévias: a oferta de tocar por voz (`offering_play`) só vê o item em foco; a tela cheia não mostra a faixa de miniaturas; um vídeo que volta do fundo recomeça do zero; `show_image` com o player destacado o interrompe; o item em foco fica até ser fechado.
- `windows/public/eyecam` acrescenta cerca de 13 MB ao repositório.
- Chaves de i18n, `CHANGELOG.md` e `whats-new.json` seguem as regras de release do `CLAUDE.md`; esta documentação não faz um release.

## Comandos de voz que valem a pena conhecer

| Diga | O que acontece |
|---|---|
| "o que você vê?" | Foto da câmera como holograma, com quem foi reconhecido |
| "esse sou eu" / "esse é o Clécio" | Cadastra o rosto da foto na tela |
| "quero ver o último vídeo do <canal>" | Toca na ilha (ou na tela cheia) |
| "destaca" / "abre no navegador" / "tela cheia" / "fecha" | Controla o vídeo ou a foto na tela |
| "tela cheia", "o modo tela cheia", "sair do modo tela cheia" | Entra e sai da tela cheia |
| "últimas notícias" / "as últimas três notícias de tecnologia" | Manchetes, ou do assunto pedido |
| "eu gosto de notícias de esportes" | O Yami aprende o seu gosto |
| "mude o cenário para <nome>" | Troca o cenário da tela cheia |

## Um cérebro que sempre responde

O Yami usa o provedor escolhido em *Chat*. Se ele for o Claude **sem chave e sem o Claude CLI**, o Yami passa sozinho para o primeiro servidor dinâmico configurado (Ollama, LM Studio, OmniRoute/compatível com OpenAI) ou para o primeiro provedor de nuvem que tenha chave. Assim nada pede a chave do Claude quando outro cérebro já está pronto. Isso vale para o chat, comandos soltos, visão, operar o computador e a voz.
