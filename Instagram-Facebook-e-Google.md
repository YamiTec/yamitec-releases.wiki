# Instagram, Facebook e Google

O Yami conversa com essas contas por voz ou pelo chat. Você usa o seu próprio app da Meta e o seu próprio cliente OAuth do Google; os tokens ficam no cofre de senhas do sistema. Toda resposta é confirmada antes de ser enviada.

## Instagram e Facebook

Funciona com **Páginas do Facebook** e **contas profissionais do Instagram**. A API da Meta não dá acesso ao feed pessoal.

### Conectar

1. Crie um app em [developers.facebook.com](https://developers.facebook.com).
2. Em Configurações, na seção da conta Meta, cole o ID e o segredo do app.
3. Redirecionamento: deixe vazio para usar `http://localhost:47831/`. Se o app estiver publicado (*live*), aponte um túnel Cloudflare para esse endereço, cadastre o endereço https no app da Meta e digite-o no campo.
4. Diga **"conectar meta"**, **"conectar instagram"** ou **"conectar facebook"**.

### Comandos

| Diga | O que faz |
|---|---|
| "tem comentário novo no instagram" | Mostra comentários e curtidas das publicações recentes |
| "novidades no facebook" | O mesmo para as suas Páginas |
| "responda ao comentário do instagram *texto*" | Responde ao comentário, após confirmação |
| "responda ao comentário do facebook *texto*" | Responde ao comentário, após confirmação |

Permissões pedidas: `pages_show_list`, `pages_read_engagement`, `pages_manage_engagement`, `instagram_basic`, `instagram_manage_comments`.

## Google

### Conectar

1. No Google Cloud, crie um cliente OAuth do tipo **app para computador**.
2. Em Configurações, na seção da conta Google, cole o ID e o segredo do cliente.
3. Diga **"conectar google"**.

### Comandos

| Ferramenta | Diga | Acesso |
|---|---|---|
| Gmail | "meus emails", "emails não lidos", "novos emails"; responder e enviar | Leitura e envio, com confirmação |
| Agenda | "minha agenda", "agenda de hoje", "o que tenho hoje", "meus compromissos" | Somente leitura |
| Tarefas | "minhas tarefas" | Somente leitura |
| Contatos | Usados para achar o destinatário de um e-mail | Somente leitura |
| YouTube | "vídeos novos", "meus comentários", "comentários novos", "responda ao comentário *texto*" | Leitura e resposta, com confirmação |
| Drive | "abrir drive" | Só abre o site; não há integração com os arquivos |

O Yami não cria nem altera eventos e tarefas. Instagram, Facebook, Gmail, Drive e Agenda também podem ser abertos no navegador pelo nome.

Para outras contas de e-mail (SMTP, IMAP, POP3), veja [Funções](Funcoes).
