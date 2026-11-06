# Formato das roupas

Arquivo em `personalizados\roupas\<nome>.json`. Uma roupa é uma lista de **formas** desenhadas sobre o capacete do astronauta, e opcionalmente uma **cor do traje**.

```json
{
  "name": "Chapéu de mago",
  "category": "fantasy",
  "tint": ["#2e9e5b", "#1d6a3c"],
  "back":  [ ],
  "front": [ { "type": "polygon", "points": [[-0.75,-0.6],[0.1,-1.95],[0.75,-0.6]], "fill": "#6a3fd0" } ]
}
```

## O sistema de coordenadas

Tudo é medido em **unidades do capacete**: `(0, 0)` é o centro do capacete; `x` vai de `-1` (esquerda) a `1` (direita) e `y` de `-1` (topo) a `1` (base). Valores além de ±1 saem do capacete, como um chapéu (`y` de `-0.6` até `-2`). A viseira com os olhos fica no meio.

## Campos do topo

| Campo | Padrão | O que faz |
|---|---|---|
| `name` | "Sem nome" | Nome no guarda-roupa |
| `category` | `classic` | Aba do guarda-roupa: `classic`, `season`, `fantasy`, `hero`, `robot`, `anime`, `creature`, `job` |
| `tint` | nenhuma | `[corpo, capacete]`: muda a cor do traje enquanto a roupa está vestida |
| `back` | vazia | Formas **atrás** do capacete (cabelo longo, capa) |
| `front` | vazia | Formas **na frente** (chapéus, orelhas, óculos) |

Precisa de pelo menos uma forma em `front` ou `back`.

## Formas

Campos comuns a todas: `fill` (cor ou gradiente), `stroke` (cor do contorno), `width` (espessura do contorno em fração do capacete, 0–0.5, padrão 0.03), `alpha` (0–1), `rot` (rotação em radianos), `mirror` (true desenha também o lado oposto, ótimo para orelhas, chifres e asas).

| `type` | Campos |
|---|---|
| `polygon` | `points`: lista de `[x, y]` (fecha sozinho) |
| `line` | `points`: lista de `[x, y]` (só traço, use `stroke`) |
| `ellipse` | `cx`, `cy`, `rx`, `ry` |
| `rect` | `x`, `y`, `w`, `h`, `radius` (0–1, cantos arredondados) |
| `star` | `cx`, `cy`, `r`, `points` (3–12), `inner` (0.1–0.9) |
| `path` | `d`: caminho SVG (`M L C Q A Z` e números, até 4000 caracteres) |

### Preenchimento

Cor simples: `"fill": "#ffd84a"`. Gradiente:

```json
"fill": { "gradient": [[0, "#ffe27a"], [1, "#c98a10"]], "dir": "v" }
```

`dir` é `"v"` (de cima para baixo) ou `"h"` (da esquerda para a direita), ao longo da própria forma.

## Dicas

- Use `mirror` e desenhe só o lado direito.
- Contorno `rgba(24,16,14,0.6)` com `width: 0.03` combina com as roupas do Yami.
- Desenhe de trás para frente: a primeira forma de `front` fica embaixo.
- Cada forma tem no máximo 60 pontos; no total, 80 formas por roupa.
- A prévia do editor mostra o capacete com a roupa enquanto você digita.

## Exemplo: orelhas de gato

```json
{
  "name": "Orelhas de gato",
  "category": "anime",
  "front": [
    { "type": "polygon", "points": [[0.28,-0.8],[0.55,-1.4],[0.88,-0.55]], "fill": "#f2c27a", "stroke": "rgba(24,16,14,0.6)", "mirror": true },
    { "type": "polygon", "points": [[0.4,-0.85],[0.56,-1.17],[0.74,-0.7]], "fill": "#ff9db8", "mirror": true }
  ]
}
```

## Roupa de corpo inteiro

As formas não precisam ficar só na cabeça. Nas medidas do capacete (`x`: -1…1 = largura; `y`: 0 = centro do capacete, 1 = queixo), o corpo do astronauta ocupa `y` de ≈0,9 (ombros) a ≈2,0 (base), com meia largura de ≈0,64 (os limites aceitos são -3…3). Use `front` para peitoral, gravata, avental, cinto, botões, e `tint` para a cor do traje. A camada `back` é desenhada **por cima do corpo e atrás do capacete**: serve para a capa que aparece nas laterais (x > 0,64), não para uma capa que passe por trás do corpo. A prévia do editor mostra o astronauta inteiro. Modelos prontos: *Herói (corpo inteiro)*, *Terno e gravata*, *Chef de cozinha*.
