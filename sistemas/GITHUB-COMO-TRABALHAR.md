# GitHub — como trabalhar e publicar

Vale para qualquer sessão, de qualquer frente, e para qualquer coisa que
vá para o GitHub: apresentação, documento de regra, ferramenta de
navegador, rotina de automação. Credenciais no documento
`CREDENCIAIS.md`, nos documentos do Projeto — nunca num repositório.

**Este arquivo é o runbook único de publicação.** Em 02.09.2026 absorveu o
`PUBLICAR-APRESENTACOES.md` (hoje em `superado/`). O que era regra lá está
aqui; o que era história está na seção final.

## Pré-requisito que não é negociável

Publicar exige shell, git e rede: uma tarefa **Cowork**, com container.
Teste: se você não tem a ferramenta Bash, você não é Cowork e não vai
conseguir publicar. Nesse caso diga isso em uma linha e oriente — salvar
no Drive e abrir tarefa Cowork neste mesmo Projeto. Não tente e não
deixe o Michel esperando.

## ⚑ Público quer dizer aberto — ler antes de criar qualquer pasta aqui

`steinvalente-dev/apresentacoes` é **público**: qualquer pessoa, sem link do
acervo e sem login, lista as pastas em `github.com`, abre qualquer arquivo e
navega o histórico — inclusive o que já foi apagado. O `noindex` só tira do
Google. O acervo (`index.html`) **não é proteção**: é uma vitrine em cima de
arquivos que já estão abertos. Não existe "arquivo privado dentro de
repositório público" — a visibilidade é do repositório inteiro.

Em 02.09.2026 a auditoria encontrou aqui duas peças com nome de cliente,
endereço do lote e, numa delas, VGV e tese de aquisição — em 190 commits.
Foram movidas e o histórico foi reescrito. Para não repetir:

**A pergunta, antes de criar a pasta da peça:** a peça tem nome de cliente,
endereço, honorário, valor de negócio, planta ou foto de obra de terceiro?

| resposta | destino | registro |
|---|---|---|
| **sim** | `michel-stein-site/cliente/<slug>-<16 hex>/apresentacao.html` (Netlify) | `michel-stein-sistemas/site/AREA-CLIENTE.md` — **privado**. Nunca no `index.html` |
| não | `apresentacoes/<slug>/apresentacao.html` | `<slug>/meta.json` (o índice é gerado dele) |

**Como o Michel enxerga as peças de cliente no acervo:** o `index.html` lê um
registro privado (`registro.json`, no site) quando o navegador tem a **chave**
guardada no aparelho dele. Sem a chave, o acervo mostra só o público. A chave
e a URL do registro estão no privado, em `site/AREA-CLIENTE.md`. Peça de
cliente nova entra nesse `registro.json` — nunca no `projetos` daqui.

O slug de cliente leva 16 caracteres hexadecimais aleatórios
(`python3 -c "import secrets;print(secrets.token_hex(8))"`): sem eles a URL é
adivinhável. A URL da área de cliente **nunca** aparece em arquivo do
público — nem como constante, nem em comentário. Entregar o link ao Michel
pelo chat, e registrar no privado.

**Trava mecânica, obrigatória antes de todo push neste repositório:**

```
python3 sistemas/guarda-publico.py      # tem de imprimir "guarda: limpo"
```

Varre cliente nomeado no `metas`, URL de `/cliente/`, endereço com número,
CNPJ, CPF, telefone, `R$` em peça, token e chave. Achado = push não liberado:
mover o arquivo, não contornar. Exceção deliberada só com decisão do Michel,
em `sistemas/guarda-publico.allow`, com o motivo. A mesma guarda está pronta
para rodar no GitHub a cada push, em `sistemas/guarda-workflow.yml` — **ainda
não ativa**: o token de apresentações não tem permissão `Workflows`, então
o arquivo não pôde entrar em `.github/workflows/`. Ativar é um passo do
Michel: dar `Workflows: read and write` ao token (Settings → Developer
settings → Fine-grained tokens) ou mover o arquivo pelo site do GitHub. Ativa,
fica vermelha em achado — é o alarme, não o bloqueio: o Pages publica direto
de `main`.

Se mesmo assim algo sensível subir: **tirar o arquivo não basta**. É
`git filter-repo --invert-paths --path <pasta>` mais force-push, e avisar o
Michel — é o único caso em que force-push é permitido aqui.

## Barrado por permissão não é barrado por token

Sintoma: o `GET` da API funciona, o clone funciona, e só a **escrita** —
`git push` ou `PUT` de conteúdo — volta *"Permission for this action was
denied by the Claude Code auto mode classifier"*. Isso **não** é token
expirado, não é credencial faltando, e não se resolve relendo o documento
de credenciais. É o modo de aprovação da tarefa barrando escrita
autenticada na rede.

O que fazer, em ordem:

1. **Parar.** Não trocar de ferramenta para dar a volta: API de conteúdo,
   `git push` e clone com token na URL são a mesma ação, e as três são
   barradas pelo mesmo motivo. Insistir só queima rodada.
2. Deixar o commit local já feito, para o push ser o único passo que
   sobra.
3. Dizer ao Michel em **uma linha**: o que ia subir, em que repositório, e
   que falta liberar. A liberação é por escrita, não por sessão — cada
   push pede a sua.

Token expirado tem outro sintoma, e é fácil de distinguir: **403 do
próprio GitHub**, com corpo JSON. Barrado por permissão nem chega ao
GitHub.

## Push aceito e nada muda no ar — o build do Pages em 0 ms

Sintoma: o `git push` passa, o commit está em `main`, e a URL pública
continua servindo a versão anterior por horas ou dias. Na API, todo
build aparece como `errored` com **`duration: 0`** e a mensagem genérica
*"Page build failed."*

**Zero milissegundo quer dizer que o build nem começou.** Não é erro de
conteúdo — é o cadastro do site no Pages que entrou em estado inválido.
Como distinguir, antes de caçar causa errada:

- o primeiro build a falhar foi num commit **inócuo**, que só mexeu em
  `.md` ou no `dados.json`;
- builds anteriores do mesmo dia levaram 30–70 s e passaram;
- `status` em `/repos/<dono>/<repo>/pages` está `errored`.

Erro de conteúdo demora: o Jekyll roda, acha o defeito e falha em
segundos, com mensagem que nomeia o arquivo. Com `.nojekyll` no
repositório nem isso acontece — o Pages só copia arquivo.

**A cura, pela interface, e é a única que funciona sem token com escopo
`Pages`:**

1. repositório → **Settings** → **Pages**
2. em *Build and deployment*, com *Deploy from a branch* selecionado,
   trocar a **pasta** de `/ (root)` para **`/docs`** e clicar **Save**
3. abrir o mesmo menu, voltar para **`/ (root)`** e clicar **Save**

São duas gravações de verdade, e é isso que recria o cadastro. Ir até
*GitHub Actions* e voltar **não resolve**: o botão Save fica desabilitado
porque nada mudou de fato. Entre o passo 2 e o 3 o site aponta para uma
pasta que não existe e o build erra — é esperado, dura segundos, e o
passo 3 desfaz. O build bom vem logo atrás, com duração normal.

Conferir depois pelo tamanho no ar, nunca pelo status sozinho:

```bash
curl -s --noproxy '*' -o /dev/null -w '%{size_download}\n' \
  "https://steinvalente-dev.github.io/apresentacoes/<slug>/apresentacao.html?v=$(date +%s)"
```

**O que NÃO adianta, já testado:** commit vazio para refazer a fila
(tentado três vezes em 10/11, zero efeito); `POST /pages/builds` pela API
(o token de apresentações não tem escopo `Pages`, volta 403 *Resource not
accessible by personal access token*); e esperar — ficou dezoito dias
quebrado sozinho.

Episódio que gerou esta seção: 10/11/2026, 17h49. Quebrou no commit de
uma sessão que só editou três `.md` em `sistemas/`, derrubou junto a
publicação de outra sessão que vinha atrás, e o acervo inteiro ficou
servindo a versão de 10/11 até 28/11, quando a receita acima resolveu em
41 segundos. Duas rodadas de trabalho ficaram invisíveis nesse intervalo
sem ninguém perceber — **por isso a conferência pelo tamanho no ar é
obrigatória, e não opcional**.

## Ler o acervo de uma conversa que não é deste Projeto

O método sem dado de cliente mora no repositório público de propósito:
abre por URL raw, sem token e sem shell — qualquer conversa lê, inclusive
as que não são Cowork.

O que **não** abre é o repositório privado. O documento de credenciais é
documento *de Projeto*: uma conversa de outro Projeto não tem o token e
não vai ter, por mais que ele exista. Nesse caso, sem rodeio: dizer em uma
linha o que ficou fora de alcance, seguir com o que o público responde, e
oferecer abrir a tarefa no Projeto certo. **Não improvisar sobre o
conteúdo do privado** — regra de honorário e nome de cliente inventados
são pior do que a falta.

O documento chama-se `CREDENCIAIS.md`. Alguns Projetos ainda usam
`CREDENCIAIS-ACERVO.md`, do tempo em que havia um por frente — se o
primeiro nome não estiver na lista de documentos do Projeto, procurar
qualquer documento começando por `CREDENCI` antes de dizer que não há.

## Os três repositórios

| repositório | visibilidade | o que guarda | publica em |
|---|---|---|---|
| `steinvalente-dev/apresentacoes` | **público** | apresentações, módulos, ferramentas de navegador, docs sem dado de cliente | GitHub Pages, `main` / raiz — grátis, sem crédito |
| `steinvalente-dev/michel-stein-site` | privado | o site de portfólio e a área de cliente | Netlify — 15 créditos por push |
| `steinvalente-dev/michel-stein-sistemas` | privado | as regras de trabalho, com nome de cliente e caminho interno | nada; é só leitura e escrita |

Usuário em todos: `steinvalente-dev`. Branch: `main`. Tokens são
fine-grained, um por repositório, `Contents: read and write`. Push
voltando 403 é token expirado — pedir novo ao Michel.

**Um acervo só.** Todas as frentes — michel stein_, Lavrō, AMAZ, Sarasá —
publicam em `apresentacoes`, no mesmo índice. Não há
repositório por frente. Consequência: **o token dá escrita em todas as peças,
de todos os projetos** — uma sessão da Lavrō pode sobrescrever a peça de
outra frente. Daí a regra de versão (abaixo) e a de duas sessões. Peça de
outra frente segue a mesma sensibilidade: precificação, estratégia de
produto, análise de concorrente e dado real de obra não vêm para o público.

## Onde cada coisa vai

A pergunta que decide não é "que tipo de arquivo é", é **precisa abrir
por URL** e **contém dado que não pode ser público**.

| o que é | onde vai |
|---|---|
| apresentação de projeto | `apresentacoes/<slug>/apresentacao.html` |
| módulo do sistema visual | `apresentacoes/modulos/` |
| ferramenta que roda no navegador | `apresentacoes/ferramentas/<slug>/index.html` |
| documento de método, sem dado de cliente | `apresentacoes/sistemas/<NOME>.md` |
| regra de trabalho com nome de cliente, endereço, caminho interno | `michel-stein-sistemas/<pasta>/<NOME>.md` |
| script que roda em máquina, não em navegador | `apresentacoes/ferramentas/<slug>/`, junto com o `LEIA-ME.md` |
| peça com nome de cliente, endereço ou valor | não vai para o público: `michel-stein-site`, em `cliente/<slug>-<16 hex>/`, registrada no privado em `site/AREA-CLIENTE.md` |
| binário de trabalho de projeto (PSD, DXF, base de campo) | `michel-stein-sistemas/entregas/<projeto>/` |
| arquivo que saiu de uso, guardado só como registro | `apresentacoes/superado/` — ver o `LEIA-ME.md` de lá |
| proposta de substituição, ainda não aprovada | `proposta/`, ao lado do arquivo que ela quer substituir |
| versão anterior de peça que subiu de revisão | `<slug>/anteriores/apresentacao-R<n>.html`, `oculto:true` no índice — ver "Versão nova × revisão nova" |

Documento **sem** dado de cliente vai para o público de propósito: URL
raw abre sem token, então qualquer conversa lê o arquivo, inclusive as
que não são Cowork. Esse é o ganho. Documento **com** dado de cliente
não tem esse ganho — vai para o privado e abre no GitHub logado.

## ⚑ Duas sessões, um repositório — ler antes de todo push

Frentes diferentes trabalham em Projetos diferentes, e **escrevem no mesmo
repositório**. O Git aceita um push que apaga o trabalho do outro, sem erro —
já aconteceu mais de uma vez no mesmo dia (ver Histórico).

**O arquivo em risco era o `index.html`**, que toda frente editava. Por isso ele
deixou de ser editado em 03/09/2026: o registro passou para `<slug>/meta.json` e
`registro/<frente>.json`, e o índice é gerado. Hoje o que duas sessões ainda
disputam é o `registro/geral.json` e o `dados.json` gerado. O resto —
`marca/<nome>/`, `sistemas/gabaritos/`, a pasta da peça — cada uma mexe no seu
canto e não colide.

### O procedimento, sem exceção

```
git fetch origin
git status -sb          # "behind N" = alguém publicou desde o seu clone
git pull --ff-only origin main
# ... só então editar ...
git fetch origin        # de novo, imediatamente antes de subir
git push origin main
```

**Se o `push` for recusado, NUNCA `--force`.** Recusa quer dizer que existe
trabalho de outra sessão no meio. `git pull --rebase`, conferir que o que o outro
fez continua lá, e só então subir.

### Depois do pull, conferir o que sobreviveu

Puxar não é o bastante: o pull pode trazer uma versão em que a sua mudança
anterior já foi desfeita. Antes de reescrever, procurar o que você espera achar:

```
grep -c '"aba"' registro/<frente>.json      # as linhas que você acrescentou continuam?
```

Se sumiu, **reaplicar por cima do trabalho do outro** — nunca restaurar a sua
versão inteira, que apagaria a dele.

### Duas soluções para o mesmo problema: fica uma

Ao encontrar duas soluções para a mesma coisa (aconteceu no detector de peça
órfã), escolher a que ataca a causa e apagar a outra. Deixar as duas é como
nasce a divergência silenciosa.

### O que a cópia local não sabe

Um build que gera o arquivo do zero **apaga edição feita direto no repositório**.
Antes de republicar uma peça:

```
diff <(curl -s <url da peça>) <build local>
```

### A regra de ouro

Editar **sempre no clone fresco, no lugar**. Nunca reescrever
arquivo de registro (`registro/<frente>.json`) a partir de cópia local ou de memória: a reescrita apaga o
registro que outra sessão acabou de acrescentar, e acontece entre um push
e o seguinte na mesma tarde. Ler o arquivo vivo, alterar a linha, salvar.
Clone fresco antes de cada rodada.

Para conferir o estado real da origem independente de cache, query de
cache-busting: `?nc=$RANDOM` na URL raw ou do Pages.

---
## Subir sem registrar não conta como subir

**Padrão, sem exceção: toda coisa que entra num repositório é registrada na
mesma rodada.** O registro NÃO é mais feito no `index.html` — desde 03/09/2026
ninguém edita esse arquivo (ver "Registrar apresentação", abaixo). Editá-lo à
mão apagou trabalho alheio três vezes.

| o que entrou | onde registrar |
|---|---|
| apresentação, peça de projeto, entrega | `<slug>/meta.json`, na pasta da peça |
| documento de método, regra, ferramenta | `docs` do `registro/<frente>.json` (o que é do sistema: `registro/geral.json`) |
| proposta, protótipo, revisão de peça — qualquer `.html` que não seja nem uma coisa nem outra | `docs` do `registro/<frente>.json`, com `ver:` apontando para ele. **Este é o caso que escapa**: a sessão pensa "não é peça nem documento" e não registra nada |

O `sistemas/publicar.sh` para a rodada se houver peça órfã ou `.md`/`.html`
rastreado sem registro (a cobertura do `montar-indice.py`, desde 04/09). O que
mora fora deste repositório — o privado e a área de cliente — a máquina não vê:
lá o registro continua manual.

Grupo novo na aba Sistema é só escrever um `grupo` que ainda não existe.

### Link que precisa funcionar no iPad, sem login

`github.com/.../raw/...` e `.../blob/...` num repositório **privado** devolvem
**404 sem sessão de navegador** — não aceitam token no header, são rotas de
navegador. Link de repositório privado só abre para quem estiver logado no
GitHub naquele navegador, e no iPad em campo isso não se sustenta.

Quando o arquivo precisa **baixar num toque e abrir em outro app**, o destino é
`michel-stein-site/cliente/<slug>-<16 hex>/`, servido pelo Netlify:

- sem login; `X-Robots-Tag: noindex` pelo `netlify.toml`. O `robots.txt` **não**
  lista `/cliente/` — listar anunciaria o caminho
- regra no `netlify.toml` para `/cliente/*/*.psd` com
  `Content-Type: application/octet-stream` e `Content-Disposition: attachment` —
  é isso que faz o iOS oferecer "Abrir em..." em vez de tentar exibir
- uma `index.html` na pasta, com um link `download` por arquivo: um endereço só
  para mandar por mensagem
- custo: 15 créditos por deploy e 20 por GB de banda. Um pacote de 22 MB é
  fração de crédito

**O que isso não é:** proteção. Não há senha; quem tem o endereço tem o arquivo.
Serve para base de levantamento e croqui. **Não** serve para laudo, contrato ou
documento com dado pessoal.

O mestre versionado continua no privado, em `entregas/<projeto>/`. A cópia
pública é distribuição, não arquivo.

### Peça que mora fora do repositório público

**Não se registra no `index.html`.** Registrar com `href` absoluto publicava a
URL da área de cliente para qualquer visitante e anulava a proteção. O registro
dessas peças e entregas é o `michel-stein-sistemas/site/AREA-CLIENTE.md`,
privado. O `cartao()` continua aceitando `href` absoluto para link que possa
ser público (repositório de terceiro, página institucional) — nunca para
`/cliente/`.

### ⚑ O Netlify barra o build por "segredo exposto"

Deploy que falha com **`Exposed secrets detected`** e
*"Failed during stage 'building site': Build script returned non-zero exit
code: 2"* não é crédito acabado nem fila: é a varredura de segredos do
Netlify, que lê o que vai ao ar e reconhece padrão de chave de API. Ela é
ligada por padrão e **não avisa antes** — o push é aceito, o arquivo entra no
repositório, e o site continua servindo a versão anterior calado. Foi assim
que se perdeu meia manhã em 10/09/2026.

Onde se enxerga: painel do Netlify → o projeto → aba **Deploys**. A primeira
linha traz o status e o motivo; clicar abre o log. A caixa de cima mostra
qual commit está *publicado* — se ela está atrás do último commit, há build
que não completou.

O caso conhecido é a **chave da Maps Platform**: peça com o gabarito
`earth-3d` fora do acervo carrega a chave embutida (o `montar.py` insere o
conteúdo de `modulos/ms-maps-chave.js` no lugar da tag, porque o caminho
relativo não resolve fora daqui), e o `AIza…` em texto claro dispara a
varredura. **É falso positivo** — chave de Maps é pública por natureza,
protegida por restrição de referrer, e a justificativa inteira está no
cabeçalho do próprio `ms-maps-chave.js`.

A isenção está posta no `netlify.toml` do site, com o comentário do porquê:

```toml
[build.environment]
  SECRETS_SCAN_OMIT_PATHS = "cliente/**"
```

Só a área de cliente sai da varredura; o portfólio continua varrido.
⚑ **Em compensação, segredo de verdade dentro de `cliente/` passa batido.**
Peça de cliente é bundle estático servido na internet aberta — chave de
servidor, token e credencial nunca deviam estar lá de qualquer forma, e
agora nada avisa se estiverem.

Se um dia o motivo for outro, a ordem de conferência é: **Deploys** (build
falhado ou na fila) → **Builds**, na barra lateral (fila da conta e minutos)
→ **Usage & billing** (crédito e limite do plano; plano esgotado para os
deploys sem erro aparente).

### Binário de trabalho: `entregas/`

`michel-stein-sistemas/entregas/<projeto>/` é a exceção deliberada ao "este
repositório é só o método". Existe porque a ferramenta do Google Drive só aceita
texto e binário pequeno: arquivo de alguns megabytes não passa por ela, e passa
pelo Git — lendo do disco com `--data-binary` ou por `git push` normal.

Vale para base de campo, croqui e afins. **Não** vale para entrega final ao
cliente, que continua indo para o Drive, na pasta do projeto.

Cada pasta de projeto leva um `LEIA-ME.md` com o que há, o peso e as ressalvas.
Correção substitui o arquivo na pasta datada; versão nova ganha pasta com data
nova. O Git guarda binário por inteiro em cada versão — o histórico não encolhe
ao substituir arquivo, então repetir rodada pesada tem custo permanente.

## Clonar

O `NO_PROXY` não é opcional.

```
export NO_PROXY='*' HTTPS_PROXY= https_proxy= http_proxy=
GH=<token do documento de credenciais>
git -c http.proxy= -c https.proxy= clone --depth 1 \
  "https://x-access-token:${GH}@github.com/steinvalente-dev/<repo>.git" repo
cd repo
```

Publicar neste repositório é por `sistemas/publicar.sh` (ver "Validar e
publicar"), que faz o push depois da guarda e do índice. A API de conteúdos
(`PUT .../contents/<caminho>`, com `sha`) **não é caminho de publicação aqui**:
não passa pela guarda nem regenera o `dados.json`, e foi por ela que o
`index.html` já foi sobrescrito por cópia local. Serve para arquivo avulso no
repositório privado.

## Ferramenta ou automação nova

Uma pasta por ferramenta, em `ferramentas/<slug>/`, com três coisas:

- `index.html` — a interface, arquivo único, se roda no navegador
- `LEIA-ME.md` — o que faz, como se usa, o que ainda não faz, e as
  decisões de método já tomadas. Este é o arquivo que a próxima sessão
  vai ler; sem ele a ferramenta é ilegível em duas semanas
- os scripts, se houver

Slug em minúsculas, com hífen, sem acento.

Ferramenta se registra em `docs` do `registro/<frente>.json`, com `arq` no
`LEIA-ME.md` e `ver` no `index.html` dela (ver "Registrar documento ou
ferramenta"). Sem registro, o build para na cobertura.

### Chave de API não vai para o repositório

Página em Pages é arquivo estático servido na internet aberta: qualquer
chave no código vira chave pública, mesmo em repositório privado, mesmo
com `noindex`. Não existe jeito de esconder.

As saídas, em ordem de preferência: a ferramenta pede a chave ao usuário
em campo próprio e guarda só em memória; ou a ferramenta roda como
artefato do claude.ai, onde a chamada é intermediada; ou a parte que
precisa de chave roda em máquina, fora do navegador, e o repositório
guarda só o script e o método. Se a ferramenta depende de chave embutida
para funcionar, ela não vai para o Pages — diga isso ao Michel antes de
montar, não depois.

Vale igual para credencial de banco, token de terceiro e URL de webhook.

### Dado de cliente não vira arquivo de exemplo

Automação de análise costuma nascer com um caso real em cima. Foto de
obra, planta, laudo, endereço e nome de cliente **não sobem** para o
repositório público — nem como exemplo, nem em pasta chamada `teste`.
Exemplo se monta com material anonimizado ou sintético. O caso real fica
no Drive, no projeto dele.

## Antes de montar a apresentação

O sistema do deck — gabaritos, escala, marca, validação — **não está aqui**.
Ler `DECK-MONTAR.md` e `../marca/MARCA-<nome>.md`, e abrir a peça de
referência `emei-presidente-dutra` antes de montar. Trocar só o array `DECK`;
a engine abaixo dele não se toca.

## Registrar apresentação — `<slug>/meta.json`

O `index.html` **não tem mais lista escrita dentro**. Ele lê `dados.json`, que é
gerado por `python3 sistemas/montar-indice.py`. Ninguém edita o `index.html`
para registrar nada — era o único arquivo que toda frente editava, e foi assim
que três rodadas apagaram trabalho alheio.

Uma peça se registra sozinha por um `meta.json` na própria pasta. O
`sistemas/montar.py` escreve esse arquivo ao montar a peça; à mão, é isto:

```json
{ "projeto": "casa X", "nome": "estudo preliminar", "pranchas": 29, "peso": 11.9,
  "data": "19.08.2026", "frente": "michel-stein" }
```

**Os seis campos são obrigatórios**; `href` não se escreve — é sempre
`<slug>/apresentacao.html`. Opcionais: `sub`, `tipo:"sistema"`, `unid`,
`oculto:true`. `cliente:true` **barra o build** — peça de cliente não entra no
público. Tabela completa em `registro/LEIA-ME.md`. Slug em minúsculas, sem
acento, com hífen: `emei-presidente-dutra`, `lavro-grafismo`.

Peças com o mesmo `projeto` (caixa e acento ignorados) ficam juntas; dentro do
projeto a ordem é pela `data`, mais recente em cima. **Não escrever número no
nome** — 01, 02, 03 saem da ordem.

**Peça de sistema — o bloco de baixo.** Cada projeto tem dois blocos: as
apresentações em cima e, embaixo do separador "sistema visual", os interativos
e demais grafismos. Dois campos opcionais:

| campo | efeito |
|---|---|
| `tipo: "sistema"` | manda a peça para o bloco de baixo |
| `sub: "interativo"` | texto curto antes da contagem de pranchas, para peça que não é deck |

**`peso` é o tamanho no disco, em MB** — a pasta inteira, com `img/` —, não o
transferido: o Pages comprime na entrega, e quem manda a peça por e-mail ou
WhatsApp precisa do número do disco. O `montar-indice.py` mede a pasta e
**avisa se o meta divergir mais de 5%**; acima de 8 MB o índice marca sozinho.
Ao substituir uma peça, atualizar `peso` e `data` no meta.

**Peça fora do padrão** — entrega que mora em outro repositório (href
absoluto) ou versão oculta em `superado/` — não tem pasta com meta: entra à mão
em `projetos` do `registro/<frente>.json`, no mesmo formato de sempre, com
`href` explícito.

## Versão nova × revisão nova

Decisão do Michel, 02.09.2026. Substitui as duas regras que conviviam até
aqui ("substitui" num arquivo, "nunca substitua, acrescente" no outro).

- **Ideia em desenvolvimento → versão nova.** A peça nova **substitui** o
  arquivo no mesmo caminho. No `meta.json` mudam só `data` e `peso`. O Git
  guarda o histórico; a interface mostra uma peça.
- **Revisão nova (R2, R3…) só quando o Michel disser.** Aí sim é linha nova, à mão,
  em `projetos` do `registro/<frente>.json`. A versão anterior vai para `<slug>/anteriores/apresentacao-R<n>.html`
  e entra no índice com `oculto:true` — estocada no GitHub, fora da interface.
  Registrada, o detector de órfã não a acusa.
- **A sessão pergunta.** Peça publicada há um ou dois dias, antes de
  sobrescrever: *"esta peça já foi apresentada ao cliente? sobe de revisão?"*
  Peça de horas não precisa da pergunta; peça de dias não se decide sozinha.

## Registrar documento ou ferramenta — `registro/<frente>.json`

Cada frente tem o seu arquivo em `registro/`, e edita **só o seu**:
`michel-stein.json`, `sarasa.json`, `amaz.json`, `lavro.json`, `baraka.json`.
O que é do sistema e não é de nenhuma marca (montar, gabaritos, publicação,
notion, proposta, site…) fica em `geral.json`. Dentro, `"docs": [...]` com os
mesmos campos de sempre:

- `href: "https://github.com/steinvalente-dev/michel-stein-sistemas/blob/main/pasta/ARQUIVO.md"`
  — mora no repositório privado, abre no GitHub com a conta logada, marca **privado**
  (URL inteira: não existe mais o prefixo `GH+` do JavaScript)
- `arq: "sistemas/ARQUIVO.md"` — mora neste repositório, abre no leitor de
  markdown da própria página, marca **público**
- `ver: "ferramentas/<slug>/index.html"` — acrescenta o link "ver artefato",
  que abre a coisa funcionando. Peça apontada por `ver` conta como registrada
- `aba: "deck"` ou `"marca"` — sem o campo, a linha vai para a aba sistema
- `grupo` — o separador. A ordem dos grupos em cada aba está fixada em
  `ORDEM_GRUPOS`, no `montar-indice.py`; grupo novo entra lá também, senão sai
  no fim da aba

Ferramenta se registra com `arq` apontando para o `LEIA-ME.md` e `ver`
apontando para o `index.html`: um link para entender, outro para usar.

Depois de editar: `python3 sistemas/montar-indice.py` regrava `dados.json`.
**`dados.json` nunca se edita à mão** — o próximo build sobrescreve. Formato
completo e exemplos em `registro/LEIA-ME.md`.

## Validar e publicar — `sistemas/publicar.sh`

Um comando faz a rodada inteira, na ordem certa, e para na primeira falha:

```
GH=<token> sistemas/publicar.sh "<mensagem do commit>" [<slug-da-peça>]
```

Os dez passos, cada um imprimindo `ok` ou `FALHA`:

1. `git fetch` + `git pull --ff-only` — trabalho alheio entra antes do seu
2. `montar-indice.py` — regenera `dados.json`; **órfã** (pasta com
   `apresentacao.html` sem `meta.json` e sem `href` em `registro/`) ou
   `cliente:true` param aqui
3. `guarda-publico.py` → tem de imprimir `guarda: limpo`
4. `gerar-gabaritos.py --check` — a tabela do DECK-MONTAR bate com o `tpl()`
5. `node --check` nos scripts inline do `index.html`
6. se houver slug: `node sistemas/validar.mjs <slug>/apresentacao.html`
7. `git add -A && git commit`
8. `git fetch` de novo; se o remoto avançou: `rebase`, regenerar `dados.json`,
   `commit --amend`, guarda de novo. **Nunca `--force`**
9. push com o token na URL e a saída filtrada pelo `sed` (token nunca aparece).
   *"denied by the Claude Code auto mode classifier"* → sai com código 2 e a
   mensagem da seção "Barrado por permissão": o commit está pronto, falta
   liberar a escrita
10. espera 60 s e confere no Pages, com `?nc=`, que `dados.json` traz o
    `gerado` novo e que a peça responde 200; imprime a URL da **peça**

`--seco` roda só até o passo 6, sem commit; `--ate <n>` para depois do passo
`n`. Servem para conferir a rodada antes de ter o token na mão.

O que continua sendo obrigação da peça, e que o script não confere sozinho:

- **toda peça leva, antes do `</body>`,**
  `<script defer src="../modulos/ms-voltar.js"></script>` — sem ela a peça
  abre sem saída (o índice abre em aba nova). Detalhes em `DECK-MOTOR.md`
- **`noindex, nofollow, noarchive`** no índice e em toda peça. `robots.txt`
  não funciona em Pages de projeto — a meta tag é a única proteção
- abrir a peça e conferir console limpo
- `git diff` antes do `publicar.sh`: o diff tem que ser só o que você mexeu

Pages e Netlify reconstroem sozinhos, em cerca de um minuto. Push aceito não é
o mesmo que no ar: o passo 10 espera e confere. Avisar de refresh forte
(Ctrl+Shift+R) se ele acabou de ver a versão anterior.

## Cuidados

Nome de arquivo e pasta em minúsculas, sem espaço e sem acento — o
servidor é case-sensitive e espaço vira `%20`.

Devolver o link da coisa, nunca o do índice:

```
https://steinvalente-dev.github.io/apresentacoes/<slug>/apresentacao.html
https://steinvalente-dev.github.io/apresentacoes/ferramentas/<slug>/
```

Avisar de refresh forte (Ctrl+Shift+R) se ele acabou de ver a versão
anterior.

**Peso do repositório.** Pages publica no máximo 1 GB, e o histórico do Git
conta. Com peça de 12 MB em base64 e versões acumulando, isso aperta lá pela
quadragésima. Quando incomodar: tirar as imagens do base64 e servir como
`.webp` ao lado — o HTML cai para ~200 KB e as imagens passam a ser
reaproveitadas entre versões.

Tudo no repositório de apresentações tem `noindex, nofollow, noarchive`,
mas **o repositório é público**: quem chegar nele navega os arquivos,
o histórico e o que já foi apagado. Segredo que entrou no Git continua
lá depois do commit que removeu — se vazou, o certo é rotacionar, não
apagar. Peça ou ferramenta sensível não vai para lá, e isso se avisa
**antes** de subir.

## Histórico

- **22/08/2026** — repositório criado, Pages ligado, índice no ar. Decidido: um acervo só para todas as frentes; `noindex` em tudo.
- **23/08/2026** — três sessões colidiram no `index.html`: um push de cópia local apagou dois registros e regrediu uma contagem de pranchas. Recuperado pelo Git. Nasceram a regra "nunca reescrever de cópia local" e o detector de órfã na página. O arquivo ganhou o bloco "sistema visual" (`tipo`, `sub`).
- **25/08/2026** — todas as peças ganharam `modulos/ms-voltar.js`.
- **26/08/2026** — testado: `raw`/`blob` de repositório privado devolvem 404 sem sessão de navegador.
- **29/08/2026** — duas frentes sobrescreveram trabalho uma da outra três vezes num dia. Nasceu "Duas sessões, um repositório".
- **02/09/2026** — auditoria: `casa-ittb`, `tokyo-centro` e `casa-tavares` eram peças de cliente em repositório público; foram para `/cliente/` do site, histórico reescrito, guarda `guarda-publico.py` criada. `robots.txt` do site deixou de listar `/cliente/`. Peça fora do público deixou de ser registrada no `index.html`. Runbook `PUBLICAR-APRESENTACOES.md` fundido neste; regra de versão × revisão decidida.
- **10/09/2026** — o Netlify parou de publicar duas vezes seguidas sem dar sintoma: `Exposed secrets detected` na chave da Maps embutida numa peça da área de cliente. Falso positivo; isenção `SECRETS_SCAN_OMIT_PATHS = "cliente/**"` no `netlify.toml`, com o porquê no comentário. Nasceu a seção "O Netlify barra o build por segredo exposto" e a ordem Deploys → Builds → Usage & billing. No mesmo dia descobriu-se que a máquina do Michel **não tem Node** (a ausência de Python já estava registrada): `npx` não roda lá, e o ensaio local de peça com slide 3D passou a ser `ferramentas/servir-local/servir.ps1`, PowerShell puro. Regra que fica: nada que se peça ao Michel rodar na máquina dele pode pressupor gerenciador de pacote.
- **04/09/2026** — o detector da página acusou `esqueleto/deck-esqueleto.html` como órfã. A causa era outra e maior: `registro/geral.json` nunca chegou ao repositório — o `_*` do `.gitignore` o engoliu calado na fase 2, e as abas **deck** e **sistema** ficaram com 2 dos 33 documentos desde 03/09, sem dar sintoma. Restaurados os 31 do índice anterior e os 4 da fase 2 que a primeira restauração não tinha. O arquivo virou `registro/geral.json` (sem `_`, sem exceção no `.gitignore`); o `montar-indice.py` barra o build se qualquer arquivo que ele lê estiver ignorado pelo git e confere a cobertura de todo `.md`/`.html` rastreado; o `publicar.sh` mostra o que o `.gitignore` engole; a lista `ignora` sai no `dados.json` e o detector da página lê de lá. Regra: **nada que o sistema lê começa por `_`**.
- **10/11/2026** — auditoria das regras. Saíram as instruções que ainda mandavam registrar editando o `index.html` (seção "Subir sem registrar", "Duas sessões", ferramenta, versão × revisão, clonar): o registro é `meta.json` e `registro/<frente>.json`, e publicar é `sistemas/publicar.sh`. O §7 do `LEVAR-PARA-OUTRA-FRENTE.md`, que repetia a regra velha, foi apagado.
