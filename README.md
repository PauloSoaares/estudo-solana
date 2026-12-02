# Trilha Solana — do zero até lançar uma memecoin

**Objetivo:** criar e lançar uma memecoin na Solana, entendendo cada passo, e não só
apertando botão.

Cada etapa tem um arquivo `0N-nome.md`, escrito quando você chega nela (peça "etapa N").
O `PROGRESSO.md` diz onde você parou.

---

## O que é uma memecoin, tecnicamente

Uma memecoin é **um token comum na Solana**. Não tem programa próprio nem código
especial. O que a torna uma "moeda" que as pessoas compram são quatro coisas:

1. **O token**: uma conta na rede (a *Mint Account*) que diz quantas unidades existem.
2. **Identidade**: nome, símbolo e logo, que aparecem na carteira e no explorer.
3. **Regras travadas**: ninguém pode emitir mais nem congelar a carteira de ninguém.
   Sem isso, ninguém sério compra.
4. **Liquidez**: uma *pool* numa corretora descentralizada (DEX), com o seu token de um
   lado e SOL do outro. É a pool que permite comprar e vender, e é ela que dá preço ao token.

As etapas abaixo constroem essas quatro coisas, nessa ordem.

---

## O caminho

### ✅ Etapa 1 — Ambiente e primeira transação · `01-ambiente.md`

**Pra que serve na memecoin:** tudo o que você vai fazer depois (criar o token, colocar
nome, travar, criar a pool) são **transações**. Aqui você aprende a mandar uma e a ler o
resultado, pra que nas próximas etapas nada seja "mágica".

**O que você aprendeu:**
- rede local × devnet × mainnet (desenvolvimento × homologação × produção);
- carteira = par de chaves; o arquivo `id.json` **é** a carteira;
- conta só existe na rede depois de receber SOL;
- transação = pedido assinado; ler assinatura, taxa, contas `srw`, instrução e saldos
  antes/depois.

**O que você fez:** instalou a CLI, subiu uma Solana local, criou as carteiras A e B e
transferiu SOL entre elas.

---

### Etapa 2 — Criar o token · `02-criar-token.md`

**Pra que serve na memecoin:** é o nascimento da moeda. No fim desta etapa existe um
token seu, com supply definido, na sua rede local.

**O que você vai entender:**
- **Mint Account**: a "ficha" do token, com quantas unidades existem, quantas casas
  decimais tem e quem pode emitir mais.
- **Token Account (ATA)**: onde fica o saldo de cada pessoa. Sua carteira de SOL não guarda
  tokens; cada carteira ganha uma conta separada para cada token que possui.
- **Decimals**: o token é guardado como número inteiro. Com 6 casas decimais, "1 token" são
  1.000.000 unidades por dentro (como centavos, mas com 6 casas). Memecoins costumam usar 6.
- **Supply**: quantos tokens existem. Memecoins costumam ter bilhões, pra que cada unidade
  custe frações de centavo.
- **Mint authority**: a carteira com poder de emitir mais tokens. No começo é você.

**O que você vai fazer** (com o `spl-token`, que já está instalado):
1. Criar o token com 6 casas decimais.
2. Criar a sua conta de token (ATA).
3. Emitir o supply, por exemplo 1.000.000.000.
4. Mandar uma parte pra carteira B (isso cria a ATA da B).
5. Inspecionar tudo: supply, saldos, a Mint Account e quanto SOL cada passo custou.

**No fim você tem:** um token funcionando, mas ainda sem nome (aparece como um endereço
estranho) e com você podendo emitir quanto quiser.

**Tempo:** 1 sessão.

---

### Etapa 3 — Nome, símbolo e logo · `03-metadata.md`

**Pra que serve na memecoin:** sem isso, na carteira e no explorer a sua moeda aparece
como "Unknown Token" + um endereço. Meme sem cara não vende.

**O que você vai entender:**
- **Metadata**: as informações "humanas" do token (nome, símbolo, descrição e o link da
  imagem).
- **On-chain × off-chain**: o nome e o símbolo ficam gravados na rede, mas a imagem é
  grande demais pra isso. Na rede fica só um **link** pra um arquivo JSON hospedado fora, e
  esse JSON aponta pra imagem.
- **Onde hospedar**: se o link morrer, o logo some. Pra lançamento de verdade se usa
  armazenamento permanente (IPFS ou Arweave), não um servidor comum.
- **Os dois padrões de metadata** e qual escolher:
  - **Token-2022**: o programa de token mais novo, que guarda a metadata dentro do próprio
    token. Mais simples de fazer pela CLI.
  - **Token clássico + Metaplex**: o padrão histórico, com a metadata numa conta separada.
    É o de maior compatibilidade com o ecossistema.
  - A escolha depende do suporte atual das DEXs, das carteiras e dos sites de gráfico. Na
    etapa, a gente confere esse suporte antes de decidir.

**O que você vai fazer:**
1. Preparar a imagem do logo e o arquivo JSON de metadata.
2. Hospedar os dois.
3. Criar o token já com metadata e conferir nome e logo no explorer.

**No fim você tem:** um token com cara de moeda.

**Tempo:** 1 sessão.

---

### Etapa 4 — Travar as regras · `04-travar.md`

**Pra que serve na memecoin:** é o que separa uma moeda confiável de um golpe. Antes de
comprar, as pessoas (e sites como o RugCheck e o Solscan) checam exatamente isto.

**O que você vai entender:**
- **Revogar a mint authority**: ninguém, nem você, consegue emitir mais tokens. O supply
  fica fixo pra sempre. Se não revogar, o dono pode criar bilhões do nada e derrubar o preço.
- **Revogar a freeze authority**: ninguém consegue congelar a carteira de quem comprou. Se
  não revogar, o dono pode travar os compradores pra eles não conseguirem vender (o golpe
  chamado *honeypot*).
- **Autoridade de update da metadata**: quem pode trocar nome e logo depois. Decidir se
  trava ou mantém.
- **Distribuição**: quanto do supply vai pra pool e quanto fica com você. Se o criador
  segura uma fatia grande, isso é visto como risco.
- **Irreversível**: revogar não tem volta. Por isso se ensaia antes.

**O que você vai fazer:** revogar as autoridades na rede local e conferir que uma tentativa
de emitir mais tokens é recusada pela rede.

**No fim você tem:** um token "à prova de dono", que é o que o mercado espera.

**Tempo:** curta, meia sessão.

---

### Etapa 5 — Ensaio geral na devnet · `05-devnet.md`

**Pra que serve na memecoin:** a rede local só existe no seu PC. Carteiras de verdade e
exploradores públicos não enxergam ela. Na devnet você vê a moeda **como o público vai ver**,
sem gastar dinheiro.

**O que você vai entender:**
- a diferença prática entre a rede local e uma rede pública;
- como uma carteira de navegador (Phantom) mostra tokens: lê a ATA e a metadata;
- por que **nunca** importar a chave de teste da CLI numa carteira de uso real.

**O que você vai fazer:**
1. Pegar SOL de teste no faucet (com login do GitHub).
2. Refazer as etapas 2, 3 e 4 na devnet, agora já com o nome e o logo que você quer.
3. Instalar a Phantom, ligar o modo de teste, mandar tokens pra ela e ver a sua moeda
   aparecer com nome e logo.
4. Conferir o token num explorer público e num verificador de risco.

**No fim você tem:** a sua memecoin pronta e testada numa rede pública. Só falta a pool.

**Tempo:** 1 sessão.

---

### Etapa 6 — Liquidez: como a moeda ganha preço · `06-liquidez.md`

**Pra que serve na memecoin:** sem pool, ninguém consegue comprar nem vender. É a etapa que
transforma o token em moeda negociável, e onde mais se perde dinheiro por não entender.

**O que você vai entender:**
- **Pool AMM**: um "cofre" com dois lados (token e SOL). Quem compra põe SOL e tira token;
  quem vende faz o contrário. O preço sai da **proporção** entre os dois lados.
- **Preço inicial**: é você que define, pela quantidade de SOL e de tokens que coloca na
  pool. Ex.: colocar 10 SOL e 800 milhões de tokens define quanto vale cada token no
  primeiro segundo.
- **Por que o preço sobe quando compram**: cada compra tira tokens e põe SOL, o token fica
  mais escasso na pool e o preço sobe. É a fórmula do AMM.
- **Slippage**: compras grandes movem o preço no meio da própria compra.
- **LP tokens**: o "recibo" da sua parte na pool. Quem tem o recibo pode sacar a liquidez.
- **Rug pull**: quando o criador saca a liquidez e a moeda vai a zero. Por isso se
  **queima** ou **trava** os LP tokens: é a prova pública de que você não vai sacar.
- **Onde criar a pool**: as DEXs da Solana (Raydium, Meteora, Orca), cada uma com o seu
  tipo de pool e a sua taxa de criação.
- **A alternativa dos launchpads** (o pump.fun é o mais conhecido): em vez de você montar
  a pool, a moeda nasce numa "curva de preço" deles e só vai pra uma DEX depois de atingir
  uma meta. É mais simples, mas você fica preso às regras e às taxas deles.
- **Bots**: assim que uma pool nasce, robôs compram nos primeiros segundos. Isso precisa
  entrar no plano de lançamento.

**O que você vai fazer:** simular os números (quanto SOL, quanto token, como fica o preço
depois de X compras) e, onde a DEX tiver suporte à devnet, criar uma pool de teste.

**No fim você tem:** o plano de liquidez da sua moeda, com os números decididos.

**Tempo:** 1 a 2 sessões.

---

### Etapa 7 — Lançamento na mainnet · `07-mainnet.md`

**Pra que serve na memecoin:** é o lançamento de verdade, com dinheiro de verdade. Tudo o
que veio antes foi pra que este dia seja só seguir um roteiro já ensaiado.

**O que você vai entender e preparar:**
- **Custos**: criar o token e a metadata custa centavos de SOL. O grosso é o SOL que você
  coloca na pool, mais a taxa de criação da DEX.
- **A carteira dona de tudo**: uma carteira nova e dedicada, de preferência numa hardware
  wallet, com a seed guardada offline. Nunca a carteira de teste.
- **O roteiro do dia**: criar o token → metadata → emitir → revogar as autoridades → criar
  a pool → queimar ou travar os LP tokens → divulgar. A ordem importa.
- **Depois do lançamento**: como o token aparece sozinho nos sites de gráfico
  (DexScreener, Birdeye) e nos agregadores (Jupiter) assim que a pool existe.
- **A parte legal**: no Brasil, token pode cair na regulação da CVM, principalmente se
  houver promessa de ganho ou ligação com uma empresa (referência: Parecer de Orientação
  CVM nº 40). **Se a moeda tiver qualquer ligação com a empresa, falar com o jurídico antes.**
- **Expectativa realista**: a grande maioria das memecoins vai a zero. Não prometer
  retorno a ninguém, inclusive por causa da parte legal.

**O que você vai fazer:** um checklist de lançamento, revisado item por item, e o
lançamento.

**No fim você tem:** a memecoin no ar.

---

## Fora do caminho (opcional, pra depois)

Não são necessários pra memecoin. Ficam pra quando quiser ir além:

- `apoio-contas.md`: o modelo de contas da Solana a fundo (o essencial já entra na etapa 2).
- **TypeScript**: criar e gerenciar o token por código, em vez da CLI.
- **Backend**: detectar depósitos e fazer saques de tokens num sistema (o mundo do trabalho).
- **Rust/Anchor**: programas próprios, como vesting (liberar tokens aos poucos) ou staking.

---

## Como estudar comigo

- Abra o Claude Code nesta pasta. Ele lê o `CLAUDE.md` e o `PROGRESSO.md` sozinho.
- Diga **"etapa N"** pra eu escrever a próxima, ou **"vamos continuar"**.
- Em cada passo eu explico **o que vamos fazer, pra que serve na memecoin e o que acontece
  por dentro**, e só depois passo o comando. Quando você colar a saída, eu explico o resultado.
- Travou? Cole o **erro** (nunca a chave nem a seed phrase).
- Ao terminar a sessão, peça **"atualiza o progresso"** e rode os comandos de commit que eu
  passar. No outro PC, comece com `git pull`.

**Regras de segurança, desde já:**
- Nunca cole seed phrase ou `id.json` em chat, site, print ou commit.
- Rede local e devnet até a etapa 7. Mainnet só no lançamento.

---

## Ponte: o que você já sabe → Solana

| Você conhece | Na Solana é |
|---|---|
| Postgres rodando local pra desenvolver | `solana-test-validator` (a rede local) |
| `psql` | o comando `solana` / `spl-token` |
| `DATABASE_URL` | RPC URL (`solana config set --url ...`) |
| Senha / credencial | `id.json` (só que sem "esqueci a senha") |
| Linha de uma tabela | Conta (endereço + saldo + dados + dono) |
| `SELECT` / `UPDATE` | Consulta / transação assinada |
| `BEGIN … COMMIT` | Transação com várias instruções: tudo ou nada |
| Guardar dinheiro em centavos | Lamports (SOL) e *decimals* (tokens): sempre inteiro |
| Hash de transação na TRON/BSC | Signature da transação |
| Contrato USDT na TRON | Mint Account + uma Token Account por dono |

---

## Fontes oficiais

- Documentação: https://solana.com/docs
- Tokens: https://solana.com/docs/tokens
- Explorer: https://explorer.solana.com (devnet: `?cluster=devnet`; rede local:
  `?cluster=custom&customUrl=http://localhost:8899`)
- Faucet (SOL de teste, exige GitHub): https://faucet.solana.com

Desconfie de tutorial de memecoin no YouTube: muitos estão desatualizados, e alguns são
golpe (pedem pra você colar a sua chave num site).
