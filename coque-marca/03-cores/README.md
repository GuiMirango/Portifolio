# 03 · Cores

![Folha de cores](coque-folha-de-cores.png)

Quatro tintas de gráfica: amarelo, ciano, preto e branco, as tintas do jornal, do cartaz e do lambe-lambe. O preto domina; amarelo e ciano aparecem pouco e sempre com função.

## Paleta oficial

| Cor | HEX | RGB | CMYK | Pantone de referência | Uso |
|---|---|---|---|---|---|
| **Preto Arquibancada** | `#050505` | 5 5 5 | 0 0 0 100 (logo e texto) · **60 40 40 100** (fundo grande) | Black 6 C | Fundo principal, texto sobre claro |
| **Branco Papel** | `#FDFFFF` | 253 255 255 | 0 0 0 0 (papel) | Papel ou tinta branca | Fundo de notícia, texto sobre preto |
| **Amarelo Coque** | `#F2CF0C` | 242 207 12 | 2 16 100 0 | 7405 C | O C do logo, placar, destaque, campanha |
| **Ciano Gráfica** | `#0CEBF2` | 12 235 242 | 65 0 12 0 | 311 C | O q do logo, dados, serviço, links |

**Digital** (tela, site, redes, vídeo): use HEX/RGB.
**Impressão** (papel, lona, tecido): use CMYK. Em fundo preto grande, use o preto rico `60 40 40 100`. Em texto pequeno e no logo, use só `K 100`, para não sair borrado.

> Os valores CMYK e Pantone são a referência inicial, escolhidos para chegar o mais perto possível da cor de tela. O ciano `#0CEBF2` é mais brilhante do que a impressão CMYK consegue reproduzir; para máxima fidelidade em merch e sinalização, peça cor especial (Pantone) e **aprove sempre com prova de cor na gráfica**.

## Proporção 60/30/10

| Modo | 60% | 30% | 10% | Para |
|---|---|---|---|---|
| **Noite** (principal) | Preto | Branco | Amarelo ou ciano | Placar, manchete, perfil, vídeo, transmissão |
| **Papel** | Branco | Preto | Amarelo ou ciano | Notícia longa, título, serviço, site, newsletter |
| **Amarelo** | Amarelo | Preto | Branco | Resenha, contagem da Copa, campanha, merch |
| **Ciano** | Ciano | Preto | Branco | Número, dado, agenda, tabela |

No feed: cerca de 1 post amarelo ou ciano a cada 3.

## Contraste: o que pode ir em cima do quê

| Texto ↓ / Fundo → | Preto | Branco | Amarelo | Ciano |
|---|---|---|---|---|
| **Branco** | 20,3:1 · livre | — | 1,5:1 · nunca | 1,5:1 · nunca |
| **Preto** | — | 20,3:1 · livre | 13,3:1 · livre | 13,8:1 · livre |
| **Amarelo** | 13,3:1 · livre | 1,5:1 · nunca | — | 1,0:1 · nunca |
| **Ciano** | 13,8:1 · livre | 1,5:1 · nunca | 1,0:1 · nunca | — |

A regra é simples: amarelo e ciano só como texto sobre preto. Sobre os fundos claros, o texto é sempre preto.

## Arquivos

| Arquivo | Para |
|---|---|
| `coque-cores.ase` | Adobe Illustrator, InDesign, Photoshop (Amostras › Importar). Dois grupos: RGB e CMYK. |
| `coque-cores.gpl` | GIMP, Inkscape, Krita |
| `coque-cores.css` | Variáveis CSS (`--coque-amarelo` etc.) |
| `coque-cores.scss` | Variáveis Sass |
| `coque-cores.json` | Design tokens (Figma Tokens, apps, código) com HEX, RGB, CMYK e Pantone |
| `coque-folha-de-cores-cmyk.pdf` | Folha vetorial para mandar à gráfica junto com o arquivo |
| `coque-folha-de-cores-rgb.pdf` / `.png` / `.svg` | Referência rápida |
