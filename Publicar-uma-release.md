# Publicar uma release (Windows e Linux)

Passo a passo para não esquecer. Tudo parte de **uma tag** no GitHub: o GitHub Actions compila, empacota e publica sozinho.

| Tag | Workflow | O que publica |
|---|---|---|
| `windows-vX.Y.Z` | `.github/workflows/windows.yml` | `Yami-Windows-X.Y.Z-setup.exe`, `Yami-Windows-X.Y.Z.msi` e a release rolante `windows-latest` |
| `linux-vX.Y.Z` | `.github/workflows/linux.yml` | `.AppImage`, `.deb`, `.rpm`, `SHA256SUMS` e a release rolante `linux-latest` |

As tags do Mac (`vX.Y.Z`) e do Android são de outros workflows: não use esse prefixo aqui.

## Onde ficam as releases (configuração única)

O código pode ficar **privado**; as releases vão para um repositório **público** só para elas, `YamiTec/yamitec-releases`. Foi preciso porque o atualizador do Yami consulta o GitHub sem login, e um repositório privado responde 404 a quem não está logado.

1. Crie o repositório **público** `YamiTec/yamitec-releases`, já com um commit (marque "Add a README file"). As tags das releases são criadas na branch principal dele.
2. Crie um token em github.com/settings/personal-access-tokens → *Fine-grained token*: dono `YamiTec`, repositório **só** `yamitec-releases`, permissão *Contents: Read and write*. Copie o valor.
3. No repositório do código (`yamitec-yami`) → Settings → Secrets and variables → Actions → *New repository secret*: nome `RELEASES_TOKEN`, valor o token.
4. Pronto. Sem o segredo, os workflows de tag param no primeiro passo ("The RELEASES_TOKEN secret is not set"), antes de gastar minutos de compilação.

As tags `windows-vX.Y.Z` e `linux-vX.Y.Z` continuam sendo criadas no repositório do código (é o que dispara o build); a **release** com os instaladores é criada em `yamitec-releases`.

## O caminho curto

1. **Teste** com `rodar-yami.bat` (ou instale com `instalar-yami.bat`).
2. **Envie o código**: `publicar-yami.bat` (verifica TypeScript e testes, faz commit e push).
3. **Lance a release**: `lancar-release.bat 0.6.0` (troque pelo número novo).
   - Sobe a versão nos 4 arquivos (`tauri.conf.json`, `package.json`, `Cargo.toml`, `Cargo.lock`), faz o commit "Yami 0.6.0" e o push da branch.
   - Cria as tags `windows-v0.6.0` e `linux-v0.6.0` e envia as duas.
4. **Acompanhe** em github.com/YamiTec/yamitec-yami/actions. Quando os dois workflows ficarem verdes, a release está em github.com/YamiTec/yamitec-releases/releases.

Variações do `lancar-release.bat`:

| Comando | Efeito |
|---|---|
| `lancar-release.bat` | tags da versão que já está nos arquivos, Windows e Linux |
| `lancar-release.bat 0.6.0` | sobe a versão, commit, push e as duas tags |
| `lancar-release.bat windows` / `linux` | só uma plataforma (combina: `lancar-release.bat 0.6.0 linux`) |
| `lancar-release.bat --dry` | só mostra o que faria, sem alterar nada |

O script **para antes de fazer qualquer coisa** quando: as versões dos arquivos divergem; a tag já existe (aqui ou no GitHub); há mudança não commitada; ou há commits locais que ainda não estão no GitHub. A mensagem diz o que fazer.

## Opção local, sem GitHub Actions

`release-local.bat` chama `windows/scripts/release-local.mjs`: compila o Windows nesta máquina e o Linux no WSL2 (distro Ubuntu, via `windows/scripts/build-linux-wsl.sh`), passa o Defender nos instaladores e publica com `gh` em `YamiTec/yamitec-releases`, junto com as releases rolantes `*-latest`. Aceita `--dry` e `windows` ou `linux`.

Ele para quando há mudança não commitada em arquivo versionado, commits locais fora do GitHub, versões divergentes ou uma release que já existe. Compila o commit atual (`git archive`), e o `sudo apt-get` do WSL pode pedir senha se faltar algum pacote.

## Antes de lançar (checklist de versão nova)

- [ ] `CHANGELOG.md`: seção da versão.
- [ ] Linha da versão na tabela do `README.md`.
- [ ] "O que há de novo" em `windows/src/whats-new/whats-new.json` (1 a 4 itens, nos 14 idiomas). Verifique com `python3 scripts/test-whats-new.py`.
- [ ] `npx tsc --noEmit -p .` e `npm test` em `windows/` (o `publicar-yami.bat` já faz).
- [ ] Teste o app em Windows (`rodar-yami.bat`) e, se puder, em Linux.
- [ ] Opcional: rode o workflow à mão (Actions → Windows / Linux → *Run workflow*) para gerar os instaladores sem publicar, e confira o antivírus.

## Por que a versão precisa bater

O workflow compara a tag com `tauri.conf.json`, `package.json` e `Cargo.toml` e **recusa** se algum divergir. Por isso o script sobe os quatro juntos. Para o app instalado enxergar a atualização, a versão da release precisa ser **maior** que a instalada.

## Como o app se atualiza

- Em Configurações → Geral → Atualizações (ou na pergunta da ilha), o usuário permite a checagem. Depois disso o Yami consulta `api.github.com/repos/YamiTec/yamitec-releases/releases` ao abrir e a cada 6 horas.
- Só considera tags `windows-v*` (Windows) ou `linux-v*` (Linux). As tags rolantes `*-latest` são ignoradas.
- **Windows** (instalado pelo `setup.exe` ou `.msi`): baixa o instalador da própria release, confere o SHA-256 publicado pelo GitHub e roda. O app fecha, o instalador atualiza por cima e reabre. As configurações em `%LOCALAPPDATA%\Yami` não são tocadas.
- **Linux** e o `yami.exe` solto: mostram a página da release; atualiza-se do mesmo jeito que se instalou.

## Quando algo dá errado

| Sintoma | O que fazer |
|---|---|
| "a tag já existe" | Cada release precisa de versão nova: `lancar-release.bat 0.6.1`. Para refazer a mesma versão com falha de build: apague a tag no GitHub (Releases/Tags) e local (`git tag -d windows-v0.6.0`), corrija e lance de novo. |
| "versões divergem" | Rode `lancar-release.bat <versão>` (ele alinha os quatro arquivos). |
| "mudanças não commitadas" / "commits locais" | Rode `publicar-yami.bat` primeiro. |
| Workflow vermelho | Abra o log da execução em Actions, copie o erro. O primeiro passo que falha costuma ser a compilação do Rust. |
| `git push` pede permissão | Adicione sua chave SSH em github.com/settings/keys. |
| SmartScreen avisa ao instalar | O instalador ainda não é assinado: *Mais informações → Executar assim mesmo*. |

## Arquivos envolvidos

- `lancar-release.bat` (ao lado do `publicar-yami.bat`) chama `windows/scripts/release.mjs`.
- `release-local.bat` chama `windows/scripts/release-local.mjs` e `windows/scripts/build-linux-wsl.sh`.
- `windows/scripts/pack.mjs` copia os pacotes do Tauri para `windows/release/` com os nomes publicados (o atualizador procura exatamente esses nomes).
- `.github/workflows/windows.yml` e `linux.yml`.
