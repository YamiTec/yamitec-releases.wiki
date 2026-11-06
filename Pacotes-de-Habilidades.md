# Pacotes de habilidades

Um pacote ensina um assunto ao Yami e, se você quiser, adiciona ações que ele executa depois da sua confirmação. Tecnologia, saúde, terapia, desenvolvimento de software, contador, especialista em IA e especialista em criptomoedas já vêm embutidos.

## Estrutura

Cada pacote é uma pasta com dois arquivos:

```
vinhos/
  skill.json        obrigatório
  conhecimento.md   opcional
```

## Habilidade de conhecimento (diálogo)

`skill.json`:

```json
{
  "id": "vinhos",
  "name": "Vinhos",
  "keywords": ["vinho", "malbec", "harmonização"]
}
```

`conhecimento.md` traz o conteúdo em texto livre. Quando sua frase contém uma das `keywords`, o texto entra na conversa como material de consulta. Até 6000 caracteres são usados por pergunta; cada arquivo pode ter até 512 KB.

- `id`: letras, números, `-` e `_`.
- `keywords`: palavras ou expressões inteiras, sem diferenciar acentos ou maiúsculas.

## Habilidade de execução

Acrescente `actions`:

```json
{
  "id": "backup",
  "name": "Backup",
  "actions": [
    {
      "name": "backup das fotos",
      "triggers": ["fazer backup das fotos"],
      "command": ["robocopy", "C:\\Fotos", "D:\\Fotos", "/E"]
    }
  ]
}
```

Ao ouvir um `trigger`, o Yami mostra o comando exato e espera você dizer **confirmo** em até 60 segundos. Qualquer outra resposta cancela.

O comando roda diretamente, sem shell: `|`, `>` e `&&` não funcionam. O primeiro item é o programa e os demais são argumentos fixos.

## Instalar

Por chat ou voz:

```
instale a habilidade de C:\Users\voce\Downloads\vinhos
```

Ou copie a pasta para a pasta de configuração do Yami, em `habilidades/<id>/`. Instalar de novo com o mesmo `id` atualiza o pacote. Para ver o que está instalado: **quais habilidades você tem?**

Para remover, apague a pasta do pacote.

### Pela página Skills

Em **Configurações → Skills** você vê todos os pacotes e pode:

- **Criar** um pacote: id, nome, palavras-chave, conhecimento e ações. O contador mostra quanto do conhecimento será usado (limite de 6000 caracteres).
- **Editar** um pacote instalado. Os embutidos são somente leitura.
- **Importar** um arquivo `skill.json` (até 512 KB; a pasta dele é importada) ou **Importar pasta** de um pacote.

Criar e importar recusam um `id` que já exista; só a edição de um pacote atualiza o que está lá. A janela de escolha de arquivo é aberta pelo Rust, e os comandos de importação não recebem caminho da página.

## Segurança

- Instale apenas pacotes de quem você confia, e leia o `command` de cada ação antes de confirmar.
- O texto de um pacote é tratado como informação. Ordens escritas nele não devem ser obedecidas e nunca disparam ações.
- A instalação usa apenas pastas locais; o Yami não baixa pacotes.
- Saúde e terapia trazem informação geral e apoio. Não substituem médico ou terapeuta. Em emergência, ligue 192; o CVV atende pelo 188.
- Contador e criptomoedas também são informação geral: para decisões fiscais, procure um contador com registro no CRC; o pacote de criptomoedas não dá recomendação de investimento nem previsão de preço, e nunca compartilhe sua frase-semente ou chave privada.
- As notas de desenvolvimento de software servem para explicar. O Yami não afirma ter executado deploy, migração ou comando, e o pacote não dá permissão para agir em servidores, bancos de dados ou produção.
