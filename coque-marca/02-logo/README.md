# 02 · Logo

![Visão geral dos logos](visao-geral.png)

O monograma junta o C e o q de Coque. O C, de pontas redondas, passa por cima do q. O anel é o coque preso; as hastes são as pontas que sobem e descem. Ao lado da palavra em Comfortaa, o anel tem exatamente a altura das letras minúsculas.

Todos os arquivos têm o texto convertido em contorno: abrem iguais em qualquer computador, sem precisar instalar fonte. Todos já incluem a área de proteção em volta.

## Formatos de arquivo

| Pasta | Formato | Cor | Para quê |
|---|---|---|---|
| `svg/` | SVG vetorial | RGB | Site, app, Figma, apresentações. Amplia sem perder qualidade. |
| `pdf-rgb/` | PDF vetorial | RGB | Apresentações, documentos digitais, Canva. |
| `pdf-cmyk/` | PDF vetorial | CMYK | **Gráfica.** Banner, lona, camisa, adesivo, fachada, outdoor, qualquer tamanho. |
| `eps-cmyk/` | EPS vetorial | CMYK | Gráficas, bordado e serigrafia que ainda pedem EPS. |
| `png-impressao/` | PNG 8.000 px no lado maior, 300 dpi | RGB | Para quem só aceita imagem. Dá 68 cm a 300 dpi e 1,35 m a 150 dpi. |
| `png-digital/` | PNG 2.000 px no lado maior | RGB | Posts, stories, slides, e-mail, site. |

Para impressão grande (lona, empena, painel de LED, fachada), use sempre **PDF CMYK** ou **EPS CMYK**. Por ser vetor, o logo pode ser ampliado para qualquer medida sem pixelar. Os PDFs saem em 34 cm de largura (assinatura) e 12,7 cm de altura (símbolo) só como tamanho de partida.

## Formatos do logo (com texto e sem texto)

| Nome no arquivo | O que é | Quando usar |
|---|---|---|
| `assinatura-horizontal` | Símbolo + palavra lado a lado. **É a assinatura principal.** | Cabeçalho de site, post, vídeo, documento. |
| `assinatura-vertical` | Símbolo em cima, palavra embaixo | Espaços quadrados ou altos: camisa, cartaz, credencial. |
| `assinatura-com-frase` | Assinatura + "FUTEBOL FEMININO É DE TODO MUNDO" | Fim de vídeo, campanha, rodapé de manual e de apresentação. |
| `simbolo` | Só o monograma C + q (sem texto) | Avatar, favicon, bordado, peças pequenas, marca-d'água. Abaixo de 32 px use só o símbolo. |
| `logotipo-texto` | Só a palavra "coque" (sem símbolo) | Quando o símbolo já aparece na mesma peça, ou em texto corrido de parceiros. |

## Versões de cor (com fundo e sem fundo)

Nome do arquivo: `coque-{formato}-{versão}.{extensão}`. Ex.: `coque-simbolo-principal-sem-fundo.png`.

| Versão | Fundo | C | q | Texto | Uso |
|---|---|---|---|---|---|
| `principal-fundo-preto` | Preto | Amarelo | Ciano | Branco | **Versão principal.** A única em que as duas cores do símbolo aparecem com força total. |
| `principal-sem-fundo` | Transparente | Amarelo | Ciano | Branco | Sobre preto ou foto escura. |
| `positiva-fundo-branco` | Branco | Preto | Ciano | Preto | Fundo claro, quando é preciso manter cor. |
| `positiva-sem-fundo` | Transparente | Preto | Ciano | Preto | Sobre branco ou foto clara. |
| `mono-preto-fundo-amarelo` | Amarelo | Preto | Preto | Preto | Modo amarelo: resenha, contagem da Copa, merch. |
| `mono-preto-fundo-ciano` | Ciano | Preto | Preto | Preto | Modo ciano: número, dado, agenda. |
| `mono-preto-fundo-branco` | Branco | Preto | Preto | Preto | Documento, fax, carimbo, impressão em uma cor. |
| `mono-preto-sem-fundo` | Transparente | Preto | Preto | Preto | Sobre fundos claros, gravação, serigrafia em 1 cor. |
| `mono-branco-fundo-preto` | Preto | Branco | Branco | Branco | Peças em uma cor sobre preto. |
| `mono-branco-sem-fundo` | Transparente | Branco | Branco | Branco | Sobre foto, vídeo e fundos escuros. |

O `logotipo-texto` não tem versão "positiva" (ela seria igual à mono preto).

## Avatar, favicon e capas

Pasta `avatar-e-favicon/`:

- `coque-avatar-redes-preto-1080.png`: foto de perfil para Instagram, TikTok, X, YouTube e LinkedIn. O símbolo cabe inteiro no recorte redondo.
- `coque-avatar-redes-amarelo-1080.png`: alternativa para campanhas (contagem da Copa).
- `favicon.svg`, `favicon.ico`, `favicon-16.png`, `favicon-32.png`, `apple-touch-icon-180.png`, `icone-app-192/512/1024.png`.
- Capas: YouTube (2560 × 1440, com o logo dentro da área segura), X (1500 × 500) e LinkedIn (1584 × 396).

Código para o `<head>` do site:

```html
<link rel="icon" href="/favicon.svg" type="image/svg+xml">
<link rel="icon" href="/favicon.ico" sizes="any">
<link rel="apple-touch-icon" href="/apple-touch-icon-180.png">
```

## Construção e regras

Pasta `construcao/`: grade do símbolo, área de proteção e usos incorretos.

- **Módulo u** = espessura do traço. Anel com raio externo 3u e interno 2u; hastes de 1u, com 6u a partir do centro. Pontas cortadas a 45° com curva suave.
- **Área de proteção:** metade do diâmetro do anel em volta de toda a assinatura. Nada entra nesse espaço, nem a marca parceira. Os arquivos já vêm com essa margem.
- **Tamanho mínimo:** símbolo com 20 px de altura na tela ou 6 mm impresso; assinatura com 96 px ou 25 mm de largura.
- Abaixo de 32 px, use só o símbolo. A palavra fica ilegível antes do monograma.

**Não faça:** esticar ou achatar; girar; trocar as cores (nem por magenta ou rosa); aplicar sombra, brilho ou contorno; usar amarelo ou ciano sobre branco pequeno; trocar a fonte da palavra.

![Usos incorretos](construcao/usos-incorretos.png)
