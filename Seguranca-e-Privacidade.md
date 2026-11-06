# Segurança e privacidade

## O que a câmera faz

- As imagens são analisadas **no próprio computador** (`human.js`, modelos em `public/eyecam/models/`) e **descartadas**. Nunca são gravadas em arquivo.
- O que fica guardado: o **texto** do que a câmera viu (opcional, 14 dias, `observacoes.txt`) e os **números do rosto** (1024 valores) com uma miniatura de 72 px (`rostos.json`). Nunca a foto inteira.
- A única vez que uma imagem sai do computador é em "o que você vê?" **se** o modelo de visão escolhido for online. Com um modelo local (Ollama), nada sai.

## Onde ficam os dados

Em `%LOCALAPPDATA%\Yami`:

| Arquivo/pasta | Conteúdo |
|---|---|
| `rostos.json` | pessoas e pets: nome, miniatura, números do rosto |
| `noticias-gosto.json` | peso de cada assunto de notícias |
| `ultimo-visto.txt` | quando o seu rosto foi visto pela última vez |
| `observacoes.txt` | texto do que a câmera viu |
| `personalizados\` | seus cenários, roupas e HUDs |

Senhas e chaves ficam no **cofre de credenciais do Windows**, nunca nos arquivos de configuração.

## Bloqueio por rosto

Configurações → Segurança. Com a opção ligada, o assistente não responde a nada até reconhecer o rosto marcado "Sou eu". **Não é uma barreira forte**: não há prova de vida (uma foto sua poderia enganar). Serve para impedir o uso casual. Se a câmera falhar, desligue a opção nas configurações: a janela de configurações não depende do rosto.

## Arquivos de personalização

São apenas dados, nunca código (veja [Personalizar](Personalizar)). Números são limitados, cores e caminhos SVG são validados, imagens só embutidas (`data:image`), e o CSS dos HUDs recusa `@import`, `url()` externo, `<script>` e `<style>`.

## Pedido de câmera e janelas

Em tela cheia, a janela da ilha fica escondida: o pedido de câmera vai só para a tela cheia, que usa a câmera já aberta (se "Olhos me seguem" estiver ligado) ou abre uma só para o quadro e a fecha.

## Modo offline

Com o modo offline, notícias, pesquisa e modelos online ficam desligados; o Yami só conversa com este computador.
