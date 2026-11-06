# Formato dos cenários

Arquivo em `personalizados\cenarios\<nome>.json`. Um cenário é um **céu** (gradiente) com **camadas** desenhadas de trás para frente, mais camadas de **frente** que passam por cima do astronauta.

```json
{
  "name": "Praia ao pôr do sol",
  "horizon": 0.66,
  "float": false,
  "sky": [[0, "#2b1b4a"], [0.5, "#c2456b"], [1, "#ffd08a"]],
  "hud": ["#ffb36b", "#fff0dc", "rgba(60,20,30,0.55)", "rgba(255,180,120,0.4)"],
  "layers": [ { "type": "stars", "density": 0.35 } ],
  "front":  [ { "type": "particles", "kind": "dust" } ]
}
```

## Campos do topo

| Campo | Tipo | Padrão | O que faz |
|---|---|---|---|
| `name` | texto (40) | "Sem nome" | Nome mostrado na lista e no título da missão |
| `horizon` | 0.2–0.95 | 0.65 | Altura do chão (fração da tela): onde o astronauta pisa |
| `float` | true/false | false | O astronauta flutua em vez de andar no chão |
| `sky` | lista de `[posição 0–1, cor]` | escuro | Gradiente do céu, de cima para baixo (2 a 8 paradas) |
| `hud` | `[destaque, texto, vidro, linha]` | cores do cenário padrão | Cores do HUD que combinam com o cenário |
| `layers` | lista de camadas | vazia | Desenhadas **atrás** do astronauta, na ordem |
| `front` | lista de camadas | vazia | Desenhadas **na frente** dele |

Cores aceitas: `#rgb`, `#rrggbb`, `#rrggbbaa`, `rgb()`, `rgba()`, `hsl()`, `hsla()` e nomes simples (`red`). Qualquer outra coisa é trocada por um padrão.

## Camadas

Cada camada é um objeto com `"type"`. Coordenadas `x` e `y` são frações da tela (0–1). `r` é fração do menor lado.

| `type` | O que desenha | Campos (padrão) |
|---|---|---|
| `stars` | Estrelas cintilantes | `density` 0–1 (0.7), `color` ("#e3edff"), `alpha` (1) |
| `milkyway` | Faixa da Via Láctea | `rgb` ("190,180,255") |
| `constellations` | Linhas de constelações | `alpha` (0.22) |
| `shooting` | Estrelas cadentes | `every` segundos entre elas (6) |
| `planet` | Planeta com sombra | `x`,`y`,`r`, `a` e `b` (cores claro/escuro), `night` 0–1, `ring` true/false, `tilt`, `ringColor` |
| `moon` | Lua com crateras | `x`,`y`,`r`, `tone` |
| `sun` | Sol com brilho | `x`,`y`,`r`, `color`, `glow` |
| `circle` | Círculo simples | `x`,`y`,`r`, `color`, `alpha`, `glow` (px) |
| `rect` | Retângulo | `x`,`y`,`w`,`h`, `color`, `alpha`, `radius` (px) |
| `hills` | Colinas/chão que rola com o passeio | `y` (0.62), `amp` (14), `freq` (0.006), `seed`, `parallax` (1), `colors` (gradiente) |
| `waves` | Ondas animadas | `y`, `amp`, `freq`, `speed`, `color`, `count` 1–6 |
| `buildings` | Skyline com janelas acesas | `y`, `count` 3–60, `minH`, `maxH`, `seed`, `color`, `windows`, `parallax` |
| `fog` | Faixa de névoa | `y`, `height`, `color` |
| `glow` | Brilho radial | `x`,`y`,`r`, `color` |
| `particles` | Partículas animadas | `kind`, `count` 1–400, `color`, `size`, `speed` |
| `text` | Texto | `text` (80), `x`,`y`,`size`, `color`, `alpha`, `align` (left/center/right), `font` |
| `image` | Imagem embutida | `src` (data:image…), `x`,`y`,`w`, `alpha`, `parallax`, `fit` ("box" ou "cover") |

### Tipos de partícula (`kind`)

`snow` (neve), `dust` (poeira), `confetti` (confete colorido), `spores` (vaga-lumes que sobem), `rain` (chuva), `bubbles` (bolhas), `embers` (brasas).

### Parallax

`parallax` multiplica o quanto a camada rola quando o astronauta passeia: `0` fica parada, `1` acompanha o chão, valores menores dão sensação de distância. Coloque colinas distantes com `parallax` baixo e as próximas com `1`.

## Dicas

- Ordem importa: céu → estrelas → astros → montanhas distantes → chão → névoa.
- Use `front` para chuva, neve, névoa baixa e brilhos que passam na frente do astronauta.
- Para uma imagem de fundo inteira, use `{ "type": "image", "src": "...", "fit": "cover" }` como primeira camada.
- Os valores são sempre limitados: número fora da faixa vira o limite mais próximo, nunca um erro.

## Exemplo completo (resumo do modelo "Cidade neon")

```json
{
  "name": "Cidade neon",
  "horizon": 0.72,
  "sky": [[0, "#0a0620"], [0.6, "#2a0f4a"], [1, "#6a1b7a"]],
  "layers": [
    { "type": "stars", "density": 0.5 },
    { "type": "moon", "x": 0.78, "y": 0.2, "r": 0.06, "tone": "#8a7fb0" },
    { "type": "buildings", "y": 0.72, "count": 22, "minH": 0.1, "maxH": 0.36, "seed": 3, "color": "#120a2a", "windows": "#ff9be8", "parallax": 0.3 },
    { "type": "fog", "y": 0.66, "height": 0.18, "color": "rgba(200,120,255,0.18)" }
  ],
  "front": [ { "type": "particles", "kind": "rain", "count": 120, "color": "rgba(180,200,255,0.5)" } ]
}
```
