# deck — o que se lê para montar

Documento de método, sem dado de cliente, no repositório público. Abre por URL
raw, sem token:
`https://raw.githubusercontent.com/steinvalente-dev/apresentacoes/main/sistemas/DECK-MONTAR.md`

**Este é o arquivo curto.** Criado em 29/08/2026, partindo o `DECK-MOTOR.md`, que
misturava três ocasiões de leitura num arquivo só de 9.300 tokens: montar,
consultar um gabarito específico, e entender quando algo quebra. Só a primeira
acontece toda vez.

**A máquina (03/09/2026):** montar uma peça é preencher um `deck.json` e rodar
dois comandos — `python3 sistemas/montar.py <slug> --marca <marca> --deck <deck.json>`
e `node sistemas/validar.mjs <slug>/apresentacao.html`. A ficha curta, com o
formato do JSON e o que fazer em cada falha, é **`DECK-JSON.md`** — para o
dia a dia é o que se lê, não este arquivo. Este arquivo é o método por trás:
o que não é negociável, de onde vêm as imagens, as armadilhas.

| você quer | leia |
|---|---|
| **montar uma peça** | `DECK-JSON.md` (a ficha) + este arquivo quando algo sair do comum |
| um gabarito com máquina própria | `gabaritos/<nome>.md` — só o que entrar na peça |
| um mapa de localização | `gabaritos/mapa-localizacao.md` · módulo em `modulos/mapa-localizacao.html` |
| uma prancha de referência | `gabaritos/prancha-referencia.md` · módulo em `modulos/prancha-referencia.html` |
| um render em tela cheia | `gabaritos/render-cheia.md` · módulo em `modulos/render-cheia.html` |
| entender por que algo é assim, ou consertar | `DECK-MOTOR.md` |
| a identidade | `../marca/MARCA-<nome>.md` |

---

## ⚑ O QUE NÃO É NEGOCIÁVEL — ler antes da receita

Sete coisas que o Michel reconhece de longe, e que **peça nenhuma decide por
conta própria**. Foram escritas aqui em 02/09/2026, depois de a peça EMEI
Presidente Dutra sair errada nas cinco primeiras. O objetivo é literal: *"diminuir a
fricção da construção desses decks, que isso seja o mais automático possível.
Você vai copiar certas informações, sem ter que criar, sem ter que verificar
muito — a verificação já está feita."*

**1 · TELA CHEIA. Sempre.** Sem tarja preta em cima nem embaixo, em monitor
nenhum. O esqueleto já sai assim desde 02/09; se aparecer letterbox, é
regressão, não escolha. A peça de referência pública é
`emei-presidente-dutra` — **abrir antes de montar** e comparar. (Até 02.09 as
referências eram `casa-ittb` e `tokyo-centro`; são peças de cliente e saíram
do público para a área de cliente do site — URLs no privado, em
`site/AREA-CLIENTE.md`. A EMEI é, de qualquer forma, a peça com a engine mais
recente.) Este
arquivo não substitui olhar peça publicada; foi o que a versão anterior
("este arquivo, e mais nada") causou.

**2 · A ÚNICA EXCEÇÃO DA TELA CHEIA É A PRANCHA DE IMAGEM.** O slide preenche
a tela, a imagem não estoura: `object-fit:contain`. Em tela de outra
proporção sobra campo de moldura nas bordas e a imagem entra **inteira**. Em
peça de arquitetura o que o `cover` cortava era desenho.

**3 · A ESCALA DE TEXTO E DE NAVEGAÇÃO É CONSTANTE.** Corpo, margem, faixa de
chrome e botão de seta saem iguais em toda peça, de toda frente. Os valores
estão no `:root` do esqueleto, calibrados na peça de origem (casa ITTB, 08/2026)
e conferidos na EMEI. **Não
recalibrar para caber conteúdo** — se não cabe, corta-se texto, não se
encolhe a tipografia.

**4 · A CAPA VEM DO MÓDULO DA FRENTE, e não se remonta.** Se a frente tem um
módulo de capa, ele é o template: copia-se, troca-se o título, e pronto.
**Ser versão provisória não é motivo para não usar** — decisão do Michel,
02/09. O chrome de laboratório do módulo (painéis de controle, dicas de
protótipo, atalhos de tecla) fica fora: o próprio módulo diz isso.

| frente | módulo de capa |
|---|---|
| Estúdio Sarasá | `modulos/capa-morph-sarasa.html` — dois momentos, ver abaixo |
| michel stein_ | `modulos/capa-morph.html` |

**E as imagens do morph também vêm do módulo — não se escolhem (09/09/2026).** O
`montar.py` lê o array de imagens do módulo da frente e embute pelo perfil
`fundo` (640 px WEBP). Nenhum bloco declara acervo de capa, nenhum `deck.json`
declara `capa_imgs`, nenhuma sessão escolhe imagem: **frente nova = módulo de
capa novo, e o resto anda sozinho.** Trocar as obras da capa é trocar o módulo,
num lugar só. O montar imprime a linha `capa — N imagem(ns), de <origem>`;
conferir que a origem é o módulo da frente é parte de olhar a saída.

⚠ **Por que embutidas, e não servidas.** Até 09/09 a michel stein_ apontava
`../fundo/*.webp`. Em `file://` o WebGL recusa a textura
(`SecurityError: texImage2D … cross-origin data`) e a capa caía em campo chapado
em toda peça aberta do disco — anexo de e-mail, download, conferência local — e
em toda peça fora do repositório público, como a área de cliente. Custo do
embutido, medido: ~0,45 MB (michel stein_, nove) e ~0,54 MB (Sarasá, sete).

**A capa da Sarasá tem dois momentos, num slide só:** o momento A fica parado
na tela enquanto a sala se acomoda; o clique em `começar` traz o **título da
apresentação** no lugar do bloco institucional; o clique seguinte corre a
cortina diagonal e entra no deck. Implementação: o momento B é um `.passo`, e
a pílula chama `avanca()` em vez de `go(cur+1)`.

**5 · O GIRO DO VISOR 3D É LENTO E INDEFINIDO.** Já vem assim do
`modulos/mapa-earth-3d.html` (`VOLTA` 140 s por volta, `RAMPA` 700 ms). Não é
preferência de peça. ⚠ A rotação é integrada por `requestAnimationFrame` e
**não** por `flyCameraAround`: a API não tem campo de easing, e o `rounds`
dela — deprecated — encaixa N voltas dentro da duração, o que já produziu
4,5 s por volta em peça publicada. Ler a nota no módulo antes de tocar.

**6 · GABARITO NOVO CUJO FUNDO SEJA IMAGEM OU VISOR ENTRA NA LISTA DO
`em-imagem`**, no `go()` do esqueleto. É o que inverte o chrome e lhe dá véu
próprio. Esquecer é falha silenciosa: nada quebra, o chrome só fica
ilegível sobre a imagem. Já custou duas correções no mesmo dia.

**7 · O LOGOTIPO NO CANTO SUPERIOR DIREITO É DECISÃO DA FRENTE, escrita no
arquivo da marca** (decisão do Michel, 02.09.2026). Padrão = **texto**: `michel
stein_`, `AMAZ`, `Lavrō`. **Estúdio Sarasá = logotipo pequeno**, trocando
positivo/negativo pelo tema do slide. A sessão infere a frente pelo Projeto em
que o chat começa e lê `../marca/MARCA-<nome>.md`; a escolha vem configurada
no bloco da marca, na constante `LOGO_CANTO` (`{modo:'texto',html:'…'}` ou
`{modo:'logo',svg:'…'}`). Não decidir por peça.

---

## A receita, em seis passos

O bloco da marca (`marca/<nome>/bloco.html`) entrega **quatro trechos**, cada um
com o lugar marcado no esqueleto: as `@font-face`, o `:root`, as **constantes
da marca** e a abertura/contracapa do `DECK`. Colar os quatro é trocar a marca
inteira — desde 03/09/2026 não há mais hex escrito à mão fora do `:root`.

1. Abrir `esqueleto/deck-esqueleto.html`. **Não partir do HTML de outra
   peça** — vem com a marca e o conteúdo dela junto. Módulo de capa e módulo
   de gabarito são outra coisa: esses **são** para copiar (§4 acima).
2. Colar as `@font-face` do bloco no lugar marcado. **Quantas depende da
   marca:** michel stein_ seis, Sarasá quatro, AMAZ quatro, Lavrō oito.
3. Colar o `:root` do bloco. São **nove tokens, com o mesmo nome nas quatro
   marcas** — `--papel --tinta --primaria --acento --escuro --acento-claro
   --f-display --f-corpo --f-mono`. **As linhas de escala não se tocam** —
   ver o item 3 acima, que diz por quê.
4. Colar as **constantes da marca** (logo abaixo do `DECK`, antes de
   `const palco`): `LOGO_CANTO` (texto ou logotipo no canto — item 7),
   `LOCKUP`, `GRAFISMO`, `QR`, `UNDERSCORE`. O bloco já traz os valores
   certos da frente; não se edita.
5. Pôr a **abertura e a contracapa do bloco** nas pontas do `DECK` (gabarito
   `marca`; o bloco traz o trecho pronto), e apontar `CAPA_IMGS` para o
   acervo da marca; `DIV_IMGS` para as imagens deste projeto, ou vazio.
6. Escrever o miolo do `DECK`.

⚠ **O que os tokens não trocam:** a postura tipográfica (itálico, caixa-baixa
nos títulos e no slogan) continua sendo a da michel stein_ no CSS do motor. A
EMEI resolveu isso com um bloco de CSS próprio da Sarasá. Enquanto não houver
decisão (tokens de postura ou um quinto trecho "CSS da marca" no bloco), peça
Sarasá/AMAZ/Lavrō copia esse bloco da EMEI. Pendência registrada no
DECK-REGISTRO (privado).

**A engine abaixo do `DECK` não se toca.** Blocos:
`../marca/michel-stein/bloco.html` · `../marca/sarasa/bloco.html` ·
`../marca/amaz/bloco.html` · `../marca/lavro/bloco.html`.

**O que o `tpl()` faz quando algo falta:** gabarito que não existe vira um
slide hachurado "gabarito desconhecido: <nome>"; campo obrigatório ausente vira
"gabarito X: falta Y". Os dois escrevem `console.error`. Nada quebra em
silêncio — se o slide saiu hachurado, a mensagem diz o quê.

---

## Os gabaritos do esqueleto

Implementados e testados no esqueleto. Não existe conjunto fixo: cada tipo de
argumento criou o seu, e a lista é a do código (histórico em `DECK-MOTOR.md`).

Tabela gerada por `sistemas/gerar-gabaritos.py` a partir do `tpl()` do esqueleto — não editar à mão; rodar o script.
<!-- GABARITOS:INICIO -->
Tabela gerada por `sistemas/gerar-gabaritos.py` a partir do `tpl()` do esqueleto — não editar à mão; rodar o script. Campos em **negrito** são obrigatórios (`EXIGE`): sem eles o slide vira aviso. O número entre parênteses é a aridade de cada item (`itens:[[a,b]]` = 2). Campos gerais (`sec kick t sub esc terra trama fundo div cel nota sang fecho pre largo`) valem em todo gabarito e não se repetem aqui.

**Estrutura**

| gabarito | o que é | campos próprios |
|---|---|---|
| `marca` | abertura e contracapa. Vêm do bloco da marca, não se inventam | `assinatura` · `credito` · `descritor` · `lockup` · `papel` · `pe` · `pisca` · `qr` · `sigla` · `site` · `slogan` |
| `capa` | nome do projeto, endereço e três metas | `metas` |
| `divisor` | abre seção e ganha um ponto no chrome | `_dn` · `dn` · `ds` · **`dt`** · `subdiv` |
| `fim` | próximos passos. É o que o cliente leva embora | `alt` · **`itens` (2)** · `leg` · `src` |
| `escolha` | a bifurcação: dois ou três botões que saltam para outro trecho. Cada opção declara `para` com o NOME de um gabarito e o motor procura o próximo slide daquele gabarito — nunca índice | `opcoes` |
| `logo` | a entrada da marca: vídeo em sangria total, véu na cor da sub-marca e o lockup revelado por varredura. Portado da AMAZ — `marca`, `vsrc`, `ante`, `dep` | `alt` · `ante` · `dep` · `marca` · `marcasvg` · `vsrc` |
| `sumario` | o argumento inteiro em blocos, logo depois da capa. 4o elemento de cada item, opcional: lista de subitens | `cols` · `grade` · **`itens` (4)** |

**Texto**

| gabarito | o que é | campos próprios |
|---|---|---|
| `frase` | uma ideia por tela, tipo grande | — |
| `jogadas` | duas ou três jogadas numeradas, com apoio longo | **`itens` (3)** |
| `conceitos` | três círculos desenhados lado a lado, um por clique: o anel está na tela desde a chegada e o miolo acende. `itens:[{q,x,imgs,slot}]` — `imgs` vira uma pilha que roda DENTRO do disco; sem ela, slot hachurado | **`itens`** |
| `trio` | três blocos curtos lado a lado | **`itens` (2)** |
| `lista` | itens numerados, entram por clique | `alt` · **`itens` (2)** · `leg` · `src` |
| `duasfrentes` | o pacote se fechando; caixa que cresce a cada item | **`dir`** · `dirfora` · **`esq`** · `esqfora` |

**Dado**

| gabarito | o que é | campos próprios |
|---|---|---|
| `unit` | números-chave com apoio no ponteiro | **`cards` (5)** |
| `porte` | tabela de faixas | `alto` · **`cols`** · `iso` · **`linhas`** · `meia` · `nota2` · `troca` |
| `tabela` | comparação | **`cols`** · **`linhas`** |
| `plug` | diagrama de encaixe | **`ancoras`** · `rodape` |
| `players` | atores do mesmo mercado, em faixas. `casas`, não `cols` | **`casas` (5)** |
| `avulso` | preço por frente, dentro e fora do pacote | **`grupos`** |

**Imagem**

| gabarito | o que é | campos próprios |
|---|---|---|
| `galeria` | mosaico de miniaturas com lupa: clique abre a vista grande, com setas e contador. As miniaturas entram quando o slide chega, não na carga | `fotos` |
| `cheia` | o render em tela cheia. É o padrão para render — ver `gabaritos/render-cheia.md` | `abre` · `cap` · `h2` · `lbl` · `src` |
| `video` | vídeo em sangria total: mudo, em laço e com botão de pausa. `vsrc` entra como data-URI pelo montar.py, com teto de 3 MB — comprimir antes | `cap` · `h2` · `lbl` · `vsrc` |
| `carrossel` | uma pilha de desenhos passando em cross-fade, com o texto por cima. Para mostrar VOLUME de trabalho, não para ler desenho | `cap` · `h2` · `imgs` · `lbl` |
| `duo` | duas imagens lado a lado | `alto` · **`figs` (4)** · **`leg`** |
| `meia` | meio a meio: texto à esquerda, desenho à direita. `cap` é o texto, `leg` a legenda sob a imagem. `imgs:[...]` troca o desenho por um carrossel que não reinicia, com uma legenda por imagem em `legs`. `estados:[{kick,t,lead,cap,src}]` mantém a metade direita PARADA e troca só a coluna da esquerda, um clique por estado (cada estado aceita `serif`, `manchete`, `dados`, `servicos`, `lead`, `lk` (o logotipo dentro da coluna), `linha:[[ano,texto],…]` e `botao:{t,url}`); `sangra` leva a figura até a borda do papel, `espelho` troca os lados, `mosaico` troca a pilha por três colunas que correm, e `inst` tira o logotipo do chrome — era o que antes se fazia com três slides iguais, ao custo de embutir as imagens uma vez por slide | `cap` · `espelho` · `estados` · `imgs` · `leg` · `legs` · `mosaico` · `sangra` · `src` |
| `sequencia` | uma coisa só, camada por camada: texto em 1/3 à esquerda, imagem em 2/3 à direita, uma por vez em crossfade, com controle próprio no slide que anda a sequência sem trocar de slide. `items:[{src,t,cap}]`; a primeira é o estado de chegada | **`items`** |
| `tempo` | o mesmo recorte geográfico ao longo do tempo: imagem em sangria à esquerda, texto à direita e uma régua PROPORCIONAL ao ano embaixo. Entra rebobinando do levantamento mais recente até o primeiro. Pan e zoom compartilhados entre as camadas, com escala gráfica a partir de `cobre` (metros do lado do recorte). `items:[{ano,x,src,ficha,t,cap,vazio}]` — item sem `src` é lacuna declarada e mostra `vazio`; `ficha` é a procedência, e fica logo abaixo do ano | `ate` · `de` · **`items`** |
| `fotos` | linha do tempo ilustrada | `cols` · **`itens`** |
| `prancha` | grade de 2 a 4 imagens sobre um tema. Retrato 3–4 colunas, deitada 2. `cols` aqui é NÚMERO — ver `gabaritos/prancha-referencia.md` | `ar` · `caber` · `cols` · `items` · `top` |
| `viva` | a peça vizinha rodando DENTRO do slide, em quadro de sangria total. `src` relativo (mesma pasta, ou `../modulos/` no acervo); o slide fica travado e só as setas trocam. `recarrega` remonta o quadro a cada chegada, para peça que abre sozinha; `semtopo` tira o chrome do topo, para peça que já tem cabeçalho próprio — `gabaritos/viva.md` | `alt` · `cap` · `h2` · **`src`** |
| `modelo-3d` | o que o projeto é: o modelo do SketchUp, vivo. Exige modelo PÚBLICO no 3D Warehouse — `gabaritos/modelo.md` | `cap` · `compacto` · `h2` · `lead` · **`modelo`** · `res` |
| `earth-3d` | onde o projeto está: o globo do Google Earth, girando devagar. Só por link — `gabaritos/mapa-earth-3d.md` | `alt` · `anot` · `cafe` · `cap` · `compacto` · `fluxo` · `fotos` · `fotosRot` · `h2` · **`lat`** · `lead` · **`lng`** · `ruas` · `temas` · `tulha` |
| `mapa` | o cadastro desenhado, com hover por lote. Exige o objeto `MAP` — `gabaritos/mapa-lotes.md` | `chave` · `hint` · `leg` (2) · `which` |
| `confronto` | — | `etapas` · **`lados`** |
| `camadas` | — | `ar` · **`items`** · `pontos` · `ptRot` · `zmRot` · `zooms` |
<!-- GABARITOS:FIM -->

**Campos de fecho e nota:** `sumario`, `tabela`, `players` e `porte` aceitam
`fecho` — a linha que fecha o slide, abaixo do conteúdo. `avulso`, `tabela` e
`porte` aceitam `nota`, o rodapé pequeno.

**Na dúvida, ler o gabarito no esqueleto** — `esqueleto/deck-esqueleto.html`, no
`tpl()`. O código é a fonte; esta tabela é a conveniência.

---

## De onde vêm as imagens

Quatro caminhos, e **a pergunta se faz antes de montar**, não depois:

1. **Michel manda pelo chat.** Chegam anexadas; ficam disponíveis na sessão.
2. **Buscar no Drive dele.** Cada projeto tem a árvore padrão; as referências
   ficam em `<projeto> › 02_Apresentação e conceito`, subdivididas em
   `00 - Fotos referência`, `01 - Croquis` e `02 - Imagens`. Render de projeto
   costuma estar em `<projeto> › 04_Imagens`.
3. **Michel cola o caminho.** Quando ele já sabe qual pasta.
4. **Vêm de um pacote.** Caminho que começa por `pacotes/` resolve da **raiz do
   clone**, não da pasta de fontes da peça — é a única exceção do `montar`
   (função `acha()`). Serve a bloco pronto que várias peças compartilham, como
   `pacotes/sarasa-sobre/`, os três slides institucionais da Sarasá. Vale
   qualquer que seja o `--img`, e o arquivo em `img/` sai com o nome de sempre,
   porque o nome gerado é só o stem.

**Confirmar antes de embutir.** Uma pasta de referência costuma ter mais imagens
do que entram na peça, e a seleção é dele. O certo é listar o que se achou,
propor a seleção e o agrupamento por tema, e só então montar.

**O que fazer com elas:**

| destino | largura | qualidade | peso típico |
|---|---|---|---|
| `cheia` | 2200 px | JPEG q80 | 500–650 KB |
| `duo`, `prancha` | 1800 px | JPEG q82 | 400–500 KB |
| croqui e planta | resolução nativa do recorte | JPEG q88 | — |

Vão **embutidas em base64** dentro do HTML — é o que faz a peça rodar sem
internet. Acima de ~8 MB no total, avisar: passa do limite de anexo de e-mail.

**A exceção, e quando ela vale:** peça com mais de ~15 renders passa dos 8 MB
só de imagem, e aí o base64 deixa de ser vantagem — a primeira prancha espera
por todas. Nesse caso os renders vão como **arquivo ao lado**, numa pasta
`img/` da própria peça, com `data-src` trocado no `go()` (o slide atual e o
seguinte). **Consequência que precisa ser dita ao Michel:** a peça passa a
precisar da PASTA, não só do `.html`, e se entrega por link. Feito assim na
EMEI Presidente Dutra: 24 renders, 7 MB de imagem, HTML em 266 KB.
Peça com slide `earth-3d` já se entrega por link de qualquer forma — a Maps
API recusa `file://`. Nesse caso a escolha é livre.

**A chave da Maps segue o `--cliente`, e o validador cobra (10/09/2026).**
Peça deste repositório carrega a chave pela tag
`<script src="../modulos/ms-maps-chave.js">` — trocar a chave um dia é editar
um arquivo, não vinte decks. Peça de cliente mora fora daqui, o caminho
relativo não resolve, e o `montar.py` embute o conteúdo do módulo no lugar da
tag. Os dois defeitos, ambos vistos no mesmo dia: sem embutir, o slide abriu
com "Sem chave da Maps Platform" na área de cliente; embutindo aqui dentro, a
guarda do repositório público barrou o push, com razão. O check `chave-maps`
agora FALHA nos dois casos, em vez de só avisar.

⚑ **Ensaio local:** `file://` não serve. Na porta 8765, que é a cadastrada —
aqui `npx --yes http-server -p 8765 -c-1`; **na máquina do Michel não há Node
nem Python**, e o caminho é `ferramentas/servir-local/servir.ps1`.

**Croqui: recortar todos com o mesmo retângulo**, nunca cada um no seu limite —
senão as plantas não se registram de um slide para o outro. Método no
`DECK-MOTOR.md`.

---

## ⚑ DESENHO DE TRAÇO: fundo transparente, slide claro (10/09/2026)

Regra do Michel, dada montando a Fazenda Lageado. Planta, corte, fachada,
implantação e mosaico de pranchas são **traço escuro sobre papel**. Três coisas,
e as três juntas:

**1 · O campo claro é do slide, não do arquivo.** `{g:'cheia', claro:1}` — o
slide vira campo Cal e o chrome volta a ser escuro. Antes disso a saída era
escurecer o pé do próprio arquivo de imagem para a legenda aparecer: resolvia na
tela e sujava o acervo de desenho com um degradê que não é do desenho.

**2 · A imagem entra com alfa, não com papel branco.** Só a tinta viaja; o campo
vem do slide. Papel branco embutido desenha um retângulo branco sobre o Cal, que
aparece. O `montar.py` detecta transparência e grava **WEBP** em vez de JPEG —
JPEG não tem alfa e o fundo sairia preto. Vale igual para foto recortada, como
uma ortofoto com máscara.

**3 · Linha fina não pode sumir.** Reduzir um A1 de 400 dpi para 2200 px apaga
hairline: em 10/09 uma parede inteira da casa sede desapareceu do render, e foi o
Michel que viu. O antídoto é **filtro de mínimo (raio 1) na resolução alta antes
de reduzir** — engrossa o traço escuro em 1 px onde ele ainda existe — e, ao
converter papel em alfa, uma **gama de ~0,7** no canal alfa, que levanta o cinza
fraco. Conferir sempre em zoom antes de entregar: o erro é silencioso e some no
tamanho da tela.

**A margem também é transparente.** Para o desenho não encostar na borda nem
sumir sob a legenda, a folga entra como pixel transparente no próprio arquivo
(~5,5% nas laterais e no topo, ~15% no pé). Campo pintado nenhum.

---

## `anexos` — mídia que nenhum slide usa

Campo do **topo do deck.json**, não de slide:

```json
{ "projeto": "...", "anexos": ["adm-porta.png", "sala-jantar.mp4"], "deck": [...] }
```

O `montar` copia esses arquivos para `img/` mesmo sem nenhum slide referenciá-los.
Imagem passa pelo moinho no perfil `cheia`; vídeo passa reto, já vem comprimido.
Só funciona em modo `arquivo` — em base64 não há pasta para preencher, e o montar
avisa.

**Para que serve.** A peça vizinha do gabarito `viva` — a planta interativa — tem
pinos que apontam para `img/...` por caminho escrito à mão. Enquanto o mesmo
render estava num slide **e** num pino, os dois viviam do mesmo arquivo. No dia em
que o slide sai do deck, o arquivo para de ser copiado e **o pino vira 404 sem
erro em lugar nenhum** — o validador olha a apresentação, não a peça ao lado.
`anexos` declara a dependência em vez de deixá-la implícita.

Pago em 18/09/2026, ao enxugar 19 slides do Lageado que a planta já mostrava: 30
arquivos teriam sumido da pasta.

---

## Campos que valem em qualquer gabarito

| campo | efeito |
|---|---|
| `sec:'nome'` | abre seção e cria um ponto no chrome. Cinco a nove por deck |
| `kick` | o olho, acima do título |
| `t` | o título. Aceita `<br>` e `<mark>` |
| `sub` | a linha de apoio |
| `esc` | tema escuro neste slide |
| `claro:1` | **só em `cheia`**: campo Cal em vez da moldura escura, e o chrome volta a ser escuro. É o par da imagem com fundo transparente — ver abaixo |
| `terra` | tema acento neste slide |
| `trama` | trama de fundo |
| `fundo:true` | liga o morph neste slide |
| `div:1` | usa o canvas do divisor, não o da marca |
| `cel:1` | ajuste de composição para tela pequena |
| `nota` | rodapé pequeno do slide |
| `sang` | sangria total |
| `juntar:1` | **só em `prancha` de 2 colunas com `caber`**: puxa as duas imagens para o meio do slide. Desenho alto e estreito centralizado em célula de meia tela deixa o vazio no centro e gruda o par nas bordas — ver `gabaritos/prancha-referencia.md` |

---

### `atalho` — um ponto de navegação que vai direto a este slide

```json
{ "g": "viva", "atalho": "a planta, viva", "src": "planta-interativa.html" }
```

A fileira de pontos do alto leva às **seções**. `atalho` acrescenta um ponto de
**destino**: anel vazado no fim da fileira, separado por uma folga, com o
rótulo aparecendo ao passar o mouse. Clicar leva ao slide de qualquer lugar da
apresentação, sem paginar; o anel acende quando o slide está em tela.

⚑ Anel e não disco: na mesma fileira, um disco cheio a mais se leria como mais
uma seção. Destino não é capítulo.

Vale em qualquer gabarito. Use com parcimônia — dois ou três atalhos numa
apresentação ainda se leem; dez viram outra barra de navegação.

## Três armadilhas que mordem na hora de montar

**`cols` é campo reservado.** Quem usa `cols` tem de trazer `linhas` logo em
seguida. Um gabarito novo que use `cols` para outra coisa quebra o deck inteiro
com `Cannot read properties of undefined (reading 'map')`, e o sintoma que
aparece depois é `cur is not defined`. Foi o que aconteceu com o `players`, que
por isso usa `casas`.

**`duo` sem `leg` escreve "undefined" na tela.** E sem `ar` a coluna estica e o
`object-fit:cover` come o desenho.

**O `mapa` de lotes exige o objeto `MAP` do projeto.** Sem ele o slide vira
estado vazio — hachurado, com o título e a nota do que falta. Não derruba o deck,
mas também não desenha nada. Montar o `MAP` é levantamento, não redação.

**`mapa` é dois gabaritos com o mesmo nome.** O de localização é um embed de
satélite, sem dado e dependente de internet; o de lotes é SVG gerado de um objeto
`MAP`, roda offline e exige levantamento. Herdaram o nome em decks diferentes.
Ao pedir "um mapa", dizer qual.

**Slot de imagem vazio é recurso, não falha.** `src:''` renderiza retângulo
hachurado com o nome do slot. Dá para entregar a estrutura antes de a imagem
existir — que é como o Michel trabalha.

---

## A linha obrigatória

Última coisa antes do `</body>`, em **toda** peça publicada:

```html
<script defer src="../modulos/ms-voltar.js"></script>
```

Sem ela a peça abre sem saída: o índice abre em aba nova, e aba nova não tem
histórico. Já vem no esqueleto.

---

## Antes de entregar

```
node sistemas/validar.mjs <slug>/apresentacao.html        # tem de imprimir tudo "ok"
```

O validador faz, em ~7 segundos, o que esta lista pedia à mão: `sintaxe`
(node --check), `gabaritos` (laço do `tpl()`, nenhum aviso de gabarito
desconhecido ou campo faltando), `undefined`, `console` (zero erro),
`fontes` (≥ 4 faces em base64), `voltar` (linha do `ms-voltar.js`; ausente
com `--cliente`), `em-imagem`, `hex` (nenhuma cor à mão fora do `:root`),
`proporcoes` (uma página redimensionada em sete tamanhos — 21:9, 16:9 ×2,
16:10, 3:2, 4:3 ×2 — todos os passos revelados, transbordo e letterbox
medidos), `peso` (aviso acima de 8 MB) e `chave-maps` (peça com `earth-3d`: FALHA se a
chave não chegar pela via certa — tag aqui dentro, embutida com `--cliente`).
FALHA em qualquer um = não publica. O que
fazer em cada falha está na tabela do `DECK-JSON.md`.

Peça antiga (anterior a 03/09) não passa no `hex` — tem cor à mão. Não se
reabre peça publicada para isso; o validador é para peça nova.

## A lição do teste de montagem

Em 29/08/2026 um deck de dezesseis slides montado só por este arquivo quebrou
em dois pontos — os dois eram erro de documentação, não de código (relato em
`DECK-MOTOR.md`, "Histórico do método"). O que fica:

**Rodar o laço de verificação antes de entregar**, não depois —

```js
for(let i=0;i<DECK.length;i++){ try{ tpl(DECK[i]) }catch(e){ console.log(i, DECK[i].g, e.message) } }
```

Um gabarito quebrado não quebra só o próprio slide: **derruba o deck inteiro**, e
o sintoma que aparece no console é `cur is not defined`, que não diz nada sobre a
causa.
