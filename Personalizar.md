# Personalizar: cenários, roupas e HUD

Você pode criar **cenários da tela cheia**, **roupas do astronauta** e **visuais do HUD** sem reinstalar nem recompilar. Cada um é um arquivo `.json` numa pasta do Yami, lido enquanto o app roda.

## O caminho mais curto

1. Abra **Configurações → Ilha → Personalizar**.
2. Escolha a aba (**Cenários**, **Roupas** ou **HUDs**).
3. (O editor fica à esquerda e a prévia ao vivo à direita; em janela estreita, uma sobre a outra.) Em *Criar a partir deste modelo*, escolha um modelo e clique no botão. O arquivo é criado na sua pasta e abre no editor.
4. Edite o JSON. O editor avisa na hora se algo está errado e mostra uma **prévia ao vivo** (cenários e roupas).
5. Clique em **Salvar**. O Yami já usa o arquivo: não precisa reiniciar.
6. Escolha o resultado:
   - **Cenário da tela cheia** e **HUD da tela cheia**: nos seletores do topo da página.
   - **Roupa**: no guarda-roupa da ilha (clique direito no astronauta). As suas aparecem na aba da categoria escolhida no arquivo.

## A pasta

`%LOCALAPPDATA%\Yami\personalizados\` (no Linux, a pasta de dados locais do Yami), com três subpastas:

| Pasta | O que vai nela |
|---|---|
| `cenarios\` | cenários da tela cheia |
| `roupas\` | roupas do capacete |
| `huds\` | visuais do HUD |

O botão **Abrir pasta** abre o Explorador nela. Você pode copiar arquivos para lá à mão (ou receber de um amigo): clique em **Recarregar** e eles entram. Para compartilhar, basta enviar o `.json`.

O nome do arquivo (sem `.json`) vira o identificador: `praia.json` é `meu:praia`. Só letras, números, `-` e `_`.

## Modelos que acompanham o Yami

| Tipo | Modelos |
|---|---|
| Cenários | Praia ao pôr do sol · Cidade neon · Floresta de vaga-lumes · Em branco |
| Roupas | Chapéu de mago · Orelhas de gato · Coroa dourada · Traje verde com viseira · **Herói (corpo inteiro)** · **Terno e gravata** · **Chef de cozinha** |
| HUDs | Ciano holográfico · Terminal verde · Minimalista |

Todos são arquivos completos e válidos: copie e mude os números e as cores.

## Segurança dos arquivos

Os arquivos são **só dados**: nada neles é executado. O Yami limita números, aceita só cores, caminhos SVG simples e imagens embutidas (`data:image`), e recusa `@import`, `url()` externo, `<script>` e `<style>`. Um arquivo com erro não derruba nada: ele aparece com ⚠ na lista e o motivo na dica; os outros continuam funcionando.

## Limites

- Até 4 MB por arquivo; até 60 camadas por cenário (`layers` + `front`); até 80 formas por roupa (`front` + `back`).
- Imagens precisam estar embutidas no JSON (botão **Inserir imagem** do editor), máximo de 3 MB cada.

## Dicas

- Coordenadas de cenário vão de 0 a 1 (esquerda→direita, topo→baixo); tamanhos de planeta, lua e sol são frações do menor lado da tela.
- Coordenadas de roupa são do capacete: `0,0` é o centro, `-1` é a borda de cima/esquerda e `1` a de baixo/direita. Um chapéu fica em `y` entre `-0.6` e `-2`.
- Faça uma coisa por vez e salve: a prévia mostra o efeito na hora.

## Por voz

Depois de salvo, o cenário ou a roupa atende pelo **nome que está dentro do arquivo** (`"name"`): "mude o cenário para Floresta de Neon", "vista a fantasia Herói corpo inteiro". Vale o nome mais longo que aparecer na frase. Nomes com menos de 3 letras não são reconhecidos.
