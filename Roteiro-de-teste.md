# Roteiro de teste no Windows

O Rust completo e a parte visual só se confirmam rodando o app. Rode `rodar-yami.bat` e siga a lista.

## Antes

```
cd windows
npx tsc --noEmit -p .
npm test
cd src-tauri
cargo check
cargo test
```

## No app

1. **Abre normalmente?** Ilha, configurações e tela cheia devem aparecer (não em branco). Os argumentos do WebView2 são os mesmos em todas as janelas.
2. **E-mail**: configure um SMTP/IMAP de teste, envie e leia.
3. **Câmera**: "o que você vê?" → foto holográfica na ilha; clique para ampliar; o quadro com o nome fica **em volta do rosto**.
4. **Pessoas**: Segurança → cadastre-se pela câmera, marque "Sou eu"; peça de novo e veja "Reconheço você". Cadastre um pet.
5. **YouTube na ilha**: "quero ver o último vídeo do <canal>": toca **uma vez só**. O botão destacar abre a janelinha com o vídeo e a ilha o solta. O botão fechar para o vídeo na hora.
6. **Bloqueio por rosto**: ligue, saia da frente: o astronauta dorme e o Yami não responde. Volte: destrava.
7. **Boas-vindas**: ajuste a ausência para 10 min, afaste-se, volte: saudação, resumo, notícias.
8. **Notícias**: "as últimas três notícias de tecnologia" → notícias de tecnologia (não manchetes gerais).
9. **Tela cheia**: diga "tela cheia", "o modo tela cheia" e "sair do modo tela cheia": todas funcionam e **nenhuma pede chave do Claude**. A nave chega; foto e vídeo aparecem como holograma (um só som); o vídeo não trava; um novo comando some com a foto.
10. **Operar o computador pela tela cheia**: "abre o bloco de notas e escreve olá": a tela ao vivo aparece, os cliques chegam aos programas.
11. **Personalizar**: Configurações → Ilha → Personalizar. Crie um cenário a partir de um modelo, salve, escolha em *Cenário da tela cheia* e abra a tela cheia. Repita com uma roupa (guarda-roupa) e um HUD. Solte um `.json` na pasta e use **Recarregar**.
12. **Pilha de prévias**: com um vídeo ou foto aberto, receba outras mensagens: o item em foco continua e os novos entram na faixa. Clique numa miniatura para trocar o foco e dispense com o X. Confira também a tela de avisos.
13. **Página Skills**: Configurações → Skills. Crie um pacote, edite, importe um arquivo e uma pasta. Tente criar com um `id` que já existe (deve recusar) e confira que os embutidos não podem ser alterados.
14. **Ilha durante o trabalho**: peça algo que demore: a ilha fica aberta na voz com a prévia e o texto até terminar ou você cancelar, mesmo com o mouse fora.

## Se algo falhar

Mande o `yami-log.txt` (fica ao lado do `rodar-yami.bat`).
