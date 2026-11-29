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
2. `planta-terreo.webp` e `planta-superior.webp` — a planta viva nova, que
   **não entra no acervo**: é prancha definitiva de terceiro, e o repositório
   é aberto. Elas vivem fora do git.

Então, antes de montar, copie as duas coisas para uma pasta de trabalho e
aponte o `--img` para ela.

### Se as duas plantas tiverem sumido

Elas se refazem dos PDFs definitivos, em `Z:\…\CAAB…\` — os arquivos
`CAAB-LEV-Implanta__o_legenda.pdf` (térreo) e
`CAAB-LEV-Implanta__o_legenda_superior.pdf` (superior):

    pdftoppm -r 300 -png -singlefile <entrada>.pdf planta
    # 4963 × 3509 px
    cwebp -q 82 planta.png -o planta-terreo.webp

Rasterizado de propósito: o `pdftocairo -svg` destes dois sai com **120 MB e
428 mil paths**, porque as hachuras do CAD vêm explodidas. Se a equipe
reexportar com hachura como padrão, o vetor passa a valer a pena e o zoom da
planta viva fica real.

## O que muda em relação à original

- saem os três slides institucionais do Estúdio Sarasá (o pacote `sarasa-sobre`)
- a marca é `prefeitura`, não `sarasa`: mesmas cores, mesma tipografia, mesmo
  grafismo, outra assinatura
- capa e contracapa assinadas por Prefeitura de São Paulo + SP Obras
- canto de toda prancha com o selo do Centro TEA — **provisório**, ver o
  comentário no `LOGO_CANTO` de `marca/prefeitura/bloco.html`
- contracapa com uma linha discreta de crédito ao Estúdio Sarasá
- na cópia de entrega, o chip "voltar ao acervo" não é desenhado
