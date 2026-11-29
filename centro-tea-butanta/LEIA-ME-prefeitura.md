# CAAB · versão prefeitura — a fonte mora aqui, a peça não

Segunda versão do deck do Centro TEA, para apresentação ao prefeito em nome
da SMPED e da Secretaria de Obras. A primeira versão continua em
`centro-tea-butanta/`, intacta.

**No acervo existe só o `deck.json`** — este arquivo e o
`deck-prefeitura.json` ao lado. A peça montada **não entra aqui**: é peça de
cliente, e o repositório é aberto a qualquer um. O `montar-indice.py` recusa
`cliente:true`, e também recusa pasta de peça com arquivo ignorado — então
não adianta esconder no `.gitignore`.

A peça montada mora na área de cliente do site, com slug não adivinhável,
registrada em `site/AREA-CLIENTE.md`, no repositório privado.

## Remontar — e limpar depois

⚑ O `montar` grava em `centro-tea-butanta-prefeitura/`, na raiz do clone.
**Essa pasta é temporária.** Depois de publicar, apague-a: enquanto ela
estiver lá, o `montar-indice.py` falha, porque enxerga o disco e não o git.

    python3 sistemas/montar.py centro-tea-butanta-prefeitura \
      --marca prefeitura \
      --deck centro-tea-butanta/deck-prefeitura.json \
      --img  <pasta de fonte montada>   # ver abaixo

⚑ **A pasta de fonte não existe pronta no acervo.** Ela é a união de duas
coisas:

1. `centro-tea-butanta/fonte/` — as imagens da peça original, que são as
   mesmas. Ficam só lá de propósito: duplicá-las somava 55 MB ao repositório.
2. As **seis folhas da planta** (`planta-terreo`, `planta-superior`,
   `planta-usos`, `planta-construir`, `planta-demolir`, `planta-fluxos`,
   todas `.webp`), que **não entram no acervo**: são pranchas definitivas de
   terceiro, e o repositório é aberto. Elas vivem fora do git.

Então, antes de montar, copie as duas coisas para uma pasta de trabalho e
aponte o `--img` para ela.

### Se as seis plantas tiverem sumido — a receita inteira

Elas se refazem dos PDFs em `Z:\…\CAAB…\`. Todos são A3, 1191 × 842 pt, uma
página. **Mas vêm com enquadramentos diferentes**, e isso é o ponto: o
gabarito `camadas` só funciona se o desenho não se mexer ao trocar de vista.

Deslocamento de cada folha em relação ao térreo, medido por correlação de
fase a 150 dpi e confirmado com resíduo zero (escala 1,000 em todas — é
translação pura, não há erro de zoom):

| folha | PDF | dx | dy |
|---|---|---|---|
| térreo | `CAAB-LEV-Implanta__o_legenda.pdf` | 0 | 0 |
| superior | `CAAB-LEV-Implanta__o_legenda_superior.pdf` | −32 | +124 |
| usos | `CAAB_layout_usos.pdf` | +71 | +2 |
| construir | `CAAB_layout_construir.pdf` | +71 | +2 |
| demolir | `CAAB_layout_demolir.pdf` | +71 | +2 |
| fluxos | `CAAB_layout_fluxos.pdf` | +71 | +2 |

As quatro de layout são idênticas entre si — a equipe acertou nelas; quem
destoa é a superior.

A 300 dpi (dobro dos valores acima) a janela comum é **4755 × 3261**, e o
recorte de cada folha sai com `pdftoppm -r 300 -x <x> -y <y> -W 4755 -H 3261`:

    térreo     -x 142 -y 248          superior   -x 208 -y   0
    usos       -x   0 -y 244          construir  -x   0 -y 244
    demolir    -x   0 -y 244          fluxos     -x   0 -y 244

(o `-x 208` da superior já traz o acerto de 2 px que a correlação a 300 dpi
ainda acusava depois do recorte.)

Depois, reduzir para **3600 px de largura** e gravar em WebP q84. Por que
3600: a 2600 a linha já borra no zoom da lupa, e 4755 custa 4,6 MB a mais
sem ganho visível. Se o Michel quiser zoom mais fundo, é trocar esse número.

⚑ O slide pede `tipo:'desenho'`. Sem ele o `montar` aplica o perfil `padrao`
e reduz a planta a 1800 px — foi o que aconteceu na primeira versão, com o
perfil `sequencia`, e os nomes dos ambientes sumiram.

Rasterizado de propósito: o `pdftocairo -svg` destes sai com **120 MB e
428 mil paths**, porque as hachuras do CAD vêm explodidas. Se a equipe
reexportar com hachura como padrão, o vetor passa a valer a pena.

### As duas pranchas de implantação, na escala do parque

`CAAB_circulacao_colorido_1.pdf` e `CAAB_circulacao_PB_1.pdf`. São **A1**
(2384 × 1684 pt), não A3, e estão em registro perfeito uma com a outra
(resíduo zero) — mas **vieram giradas 90° em relação a todo o resto**.

O giro certo é **270° no sentido anti-horário** (= 90° horário). Medido por
histograma de orientação de gradiente (90° de defasagem, mod 180) e o sentido
resolvido por correlação contra a planta superior, confirmado no olho: só a
270° o auditório, a mancha laranja e a diagonal do terreno caem onde a
referência os tem.

    pdftoppm -r 300 -png -singlefile <entrada>.pdf r300
    # girar 270° com expand, depois recortar a 300 dpi:
    #   x 78 … 6786   y 92 … 8458     -> 6708 x 8366
    # reduzir para 2600 px de largura, WebP q84 -> ar 0,802

O recorte tira só papel vazio: medido por densidade de linha e de coluna, com
limiar de 2% de tinta. O `ar:0.802` no slide é obrigatório — sem ele o
gabarito assume proporção de prancha deitada e sobra faixa.

⚑ **O giro vira os rótulos junto.** "CENTRO TEA", "CHÁCARA DO JOCKEY", "ema",
"PISTA DE CORRIDA" e os ícones de pedestre, ônibus e automóvel passam a ler
de lado. É inerente a girar um raster. A correção limpa é a equipe reexportar
as duas pranchas já na orientação do conjunto — do lado deles é girar o
viewport. Enquanto isso não vem, fica assim, por decisão de que a orientação
do desenho importa mais que a dos rótulos.

### O que as folhas NÃO trazem

Nenhuma das quatro de layout tem legenda — só escala gráfica. Então **não há
no material o que significa cada cor dos usos, nem o que é a seta vermelha e
o que é a azul nos fluxos.** As legendas do deck dizem o que é seguro dizer e
param aí. Confirmar com a equipe antes de afirmar mais.

## O que muda em relação à original

- saem os três slides institucionais do Estúdio Sarasá (o pacote `sarasa-sobre`)
- a marca é `prefeitura`, não `sarasa`: mesmas cores, mesma tipografia, mesmo
  grafismo, outra assinatura
- capa e contracapa assinadas por Prefeitura de São Paulo + SP Obras
- canto de toda prancha com o selo do Centro TEA — **provisório**, ver o
  comentário no `LOGO_CANTO` de `marca/prefeitura/bloco.html`
- contracapa com uma linha discreta de crédito ao Estúdio Sarasá
- na cópia de entrega, o chip "voltar ao acervo" não é desenhado
- a planta viva é o gabarito `camadas`: seis vistas em registro, pílula para
  trocar e lupa com zoom que não se perde na troca
- um slide de orçamento preliminar, último antes do fecho
