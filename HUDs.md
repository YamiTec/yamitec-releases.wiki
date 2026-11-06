# Formato dos HUDs

Arquivo em `personalizados\huds\<nome>.json`. O HUD é a moldura da tela cheia: cantos, título da missão, relógio, data e o botão de sair.

```json
{
  "name": "Terminal verde",
  "colors": { "accent": "#39ff6a", "text": "#b8ffcb", "glass": "rgba(0,18,6,0.7)", "line": "rgba(57,255,106,0.45)" },
  "font": "Consolas, monospace",
  "mission": "> yami --scene {scene}",
  "clockAt": "tl",
  "seconds": true,
  "hour12": false,
  "show": { "corners": true, "mission": true, "clock": true, "date": true, "leave": true },
  "css": "#clock { text-shadow: 0 0 14px rgba(57,255,106,0.7); }"
}
```

Todos os campos são opcionais. Sem `colors`, o HUD usa as cores do cenário.

| Campo | Padrão | O que faz |
|---|---|---|
| `name` | "Sem nome" | Nome na lista |
| `colors` | do cenário | `accent` (destaques), `text`, `glass` (fundo dos painéis), `line` (bordas) |
| `font` | do sistema | Família de fonte (letras, números, espaço, vírgula, aspas, hífen) |
| `mission` | `Yami · <cenário>` | Título no canto; `{scene}` vira o nome do cenário e `{sol}` o dia marciano |
| `clockAt` | `tr` | Posição do relógio: `tr` (topo direita), `tl`, `br`, `bl` |
| `seconds` | false | Mostra os segundos |
| `hour12` | false | Relógio de 12 horas |
| `show` | tudo | Liga/desliga `corners`, `mission`, `clock`, `date`, `leave` |
| `css` | vazio | CSS seu, até 6000 caracteres, aplicado só à tela cheia |

## Seletores úteis para `css`

`#hud`, `.corner`, `#mission`, `#mission .title`, `#time`, `#clock`, `#date`, `#leave`, `#console`, `#card` (balão de fala), `#answer`, `#bar` (barra de comando), `#orb`, `#status`, `#cmd`, `#discord`, `#holo` (holograma).

Variáveis de cor que o HUD define e você pode usar: `--rust` (destaque), `--sand` (texto), `--glass`, `--line`.

## O que o `css` não pode ter

`@import`, `url()` para endereços de fora (só `url(data:image/…)`), `expression()`, `javascript:`, `<script>` e `<style>`. O arquivo com isso é recusado, com o motivo.

## Escolher o HUD

Configurações → Ilha → Personalizar → **HUD da tela cheia**. "Automático" usa as cores do cenário.
