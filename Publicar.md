# Publicar

## Código

Use o **`publicar-yami.bat`** (na pasta acima do projeto, ao lado do `rodar-yami.bat`). Ele:

1. Verifica TypeScript e testes (`npx tsc --noEmit -p .` e `npm test`) e para se algo falhar.
2. Mostra o que mudou, pede a mensagem do commit (há uma padrão) e faz o commit de tudo (`git add -A`).
3. Faz `git pull --rebase` e `git push` para `git@github.com:YamiTec/yamitec-yami.git` (branch `main`).
4. Se existir `docs\wiki`, publica também o **wiki**.

Pré-requisitos: Git for Windows, Node 20+ e uma chave SSH cadastrada em github.com/settings/keys.

O `.gitignore` já ignora `*.tgz`, `relatorio-modelos.txt` e `yami-log.txt`.

## Wiki

O wiki do GitHub é outro repositório (`yamitec-releases.wiki.git`, público) e **só existe depois de criar a primeira página** pela interface (github.com/YamiTec/yamitec-releases/wiki → *Create the first page*). Depois disso o `publicar-yami.bat` clona o wiki, copia os arquivos de `docs\wiki\*.md`, faz o commit e o push. As páginas de origem ficam no repositório principal (`docs/wiki`), então o histórico delas também fica versionado.

Para publicar só o wiki: `publicar-yami.bat wiki`.

## Versão

Número de versão, `CHANGELOG.md` e `whats-new.json` seguem as regras do `CLAUDE.md` do repositório (use `scripts/release.sh`). O `publicar-yami.bat` não muda a versão.

> Para lançar uma release (tags `windows-v*` e `linux-v*`), veja [Publicar uma release](Publicar-uma-release): `lancar-release.bat`.
