# Tela cheia, WhatsApp e voz (0.5.9)

## Prévia unificada
A mesma prévia usada para a foto que o Yami vê e para vídeos do YouTube mostra agora:
- **WhatsApp:** foto, figurinha, link e reação recebidos. Aparece na ilha ou, em tela cheia, como holograma.
- **Cartões:** o que não tem imagem própria (reação, link) vira um cartão desenhado pelo Yami (`media::show_card`).
- Um vídeo em reprodução nunca é derrubado por um aviso; modo silêncio e "não perturbe" das mensagens são respeitados.
- Várias prévias se empilham numa faixa de miniaturas na ilha (até 20): o item em foco continua e os outros esperam sua vez. A tela cheia não mostra a faixa.
- A foto ou figurinha é baixada para a memória só para a prévia (GOWA `GET /message/{id}/download`) e descartada. Vídeos e áudios continuam só com rótulo.
- O webhook do GOWA agora também assina `message.reaction`.

## Print pelo WhatsApp (API)
"Tire um print e mande para o Fulano no WhatsApp" envia a imagem pelo GOWA (`POST /send/image`, multipart), sem mexer em janelas. Só para conversas que já estão na caixa de entrada do Yami; se a API recusar, o Yami usa o caminho antigo (busca do WhatsApp, cola o print e a mensagem, Enter). Respeita o mesmo limite de envios por minuto.

## Ditado na tela cheia com a janela ao vivo
- Em tela cheia, enquanto você dita (tecla de mãos livres ou "OK Yami, modo ditado"), o holograma mostra **ao vivo só a janela em primeiro plano** (cerca de 3 quadros por segundo), com o título dela.
- A tela cheia deixa teclado e mouse passarem e fica fora das capturas (Windows 10 2004+). Se o Windows não permitir, a janela some durante o ditado e não há holograma.
- Para ditar em outro programa: deixe-o em primeiro plano (Alt+Tab), dite e toque a tecla uma vez para colar. Para enviar: "OK Yami, aperte enter".
- O holograma some uns segundos depois do fim do ditado. No Linux o recurso não existe.

## Gravação de tela com áudio
"Grave a tela" grava a imagem, o microfone e, quando o Windows expõe, o som do computador (Mixagem estéreo / Stereo Mix). O Yami diz o que está sendo gravado.

## Voz
- **Piper/Kokoro:** o app bloqueava áudio `data:` (CSP). Corrigido.
- **Kokoro local:** baixe "Kokoro · on this computer" em Dependências (350 MB). Funciona sem servidor; o servidor do Orchestrator é opcional.

## Notificações do WhatsApp
Ofertas de leitura não respondidas expiram em 1 minuto; mensagens seguidas esperam a vez; o aviso nativo do Windows do WhatsApp não duplica a oferta; cada mensagem não narrada registra o motivo no log.

## Android
Textos visíveis trocados para Yami/YamiTec (créditos de Coucou e do autor do app Android preservados). Pacote, esquema `coucou://pair` e protocolo ficam iguais para continuar pareando com o desktop.
