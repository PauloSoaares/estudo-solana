# Etapa 1 — Ambiente e primeira transação

**Objetivo:** sair daqui com a CLI da Solana funcionando, duas carteiras na devnet, e ter
mandado SOL de uma pra outra sabendo o que aconteceu em cada passo.

**Tempo:** 1 sessão.

---

## Parte 1 — Os conceitos (leia antes de instalar)

### O que é um "cluster"

A Solana não é uma rede só. Existem várias redes separadas, cada uma com os seus
computadores, os seus saldos e as suas contas. Elas se chamam **clusters**:

- **mainnet-beta** — a rede de verdade. SOL aqui vale dinheiro.
- **devnet** — rede de teste pública. Funciona igual à mainnet, mas o SOL é de mentira e
  você ganha de graça. **É onde vamos morar.**
- **testnet** — usada pelos próprios desenvolvedores da Solana pra testar versões novas.
  Ignore.
- **localnet** — uma Solana rodando só no seu computador (`solana-test-validator`). Vamos
  usar mais pra frente.

Pense como **ambientes do seu sistema**: mainnet é produção, devnet é homologação. Uma
conta criada na devnet **não existe** na mainnet, e vice-versa. Mesmo endereço, mundos
diferentes.

![Mesmo endereço, mundos diferentes](img/00-clusters.svg)

### O que é uma carteira (de verdade)

Esquece o app bonito de carteira. Uma carteira, por baixo, é **um par de chaves**:

- **Chave privada** — um número secreto. Quem tem esse número manda na carteira. Ponto.
  Não existe "esqueci a senha", não existe suporte, não existe estorno.
- **Chave pública** — derivada da privada por matemática de mão única (dá pra ir da
  privada pra pública, nunca o contrário). **A chave pública É o endereço da carteira.**
  É o que você passa pros outros, tipo uma chave PIX.

Na Solana o algoritmo é o **Ed25519**. A chave pública tem 32 bytes e aparece escrita em
**base58** — um jeito de escrever bytes com letras e números, sem os caracteres que
confundem (`0`, `O`, `I`, `l`). Por isso endereço Solana tem essa cara:
`7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU`.

**Assinar** uma transação = usar a chave privada pra provar "fui eu que autorizei isso",
sem revelar a chave. A rede confere a assinatura com a chave pública.

### Seed phrase (as 12 palavras)

Quando você cria uma carteira, recebe 12 palavras. Elas são **a chave privada escrita de
um jeito que humano consegue anotar**. Com as 12 palavras você recria a carteira em
qualquer lugar. Ou seja: **as 12 palavras são a chave privada.** Mesma regra: ninguém vê.

![Seed phrase, chave privada, chave pública e endereço](img/00-chaves.svg)

### O que é airdrop

Na devnet, "airdrop" é pedir SOL de graça pra rede. Ela credita na sua carteira. Na
mainnet isso não existe.

### Lamports

SOL tem 9 casas decimais. A menor unidade se chama **lamport**:
`1 SOL = 1.000.000.000 lamports`. Por dentro, a rede só trabalha com lamports (número
inteiro), igual a você guardar centavo em vez de real pra não ter erro de ponto flutuante.

---

## Parte 2 — Instalação

A CLI da Solana funciona muito melhor no Linux. Você já tem o **WSL com Ubuntu** instalado
(conferi), então vamos usar ele.

### Passo 1 — Abrir o Ubuntu

No Windows, abra o terminal e digite `wsl`. Você cai num terminal Linux. **Tudo daqui pra
frente roda dentro dele.**

### Passo 2 — Instalar a CLI

```bash
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
```

O que isso faz: baixa o instalador oficial (a Anza é a empresa que mantém o software da
Solana hoje) e instala os programas `solana`, `solana-keygen` e companhia em
`~/.local/share/solana/`.

No fim ele mesmo adiciona o PATH no seu `~/.profile` e avisa. Pra valer no terminal que
já está aberto, rode a linha que ele mostrou:

```bash
export PATH="$HOME/.local/share/solana/install/active_release/bin:$PATH"
```

(Nos próximos terminais não precisa: o `.profile` já cuida disso.)

**Travou no "Extracting..."?** Se o título da janela começa com "Selecionar", você clicou ou
selecionou texto no terminal, e isso pausa o programa. Aperte **Esc**.

### Passo 3 — Instalar a CLI de tokens

```bash
cargo install spl-token-cli
```

Se der "cargo: command not found", é porque falta o Rust. Duas opções:
- instalar o Rust e as bibliotecas de compilação do Ubuntu, e rodar de novo (demora uns
  minutos compilando):
  ```bash
  sudo apt update && sudo apt install -y build-essential pkg-config libudev-dev libssl-dev
  curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
  source ~/.cargo/env
  cargo install spl-token-cli
  ```
- ou deixar pra depois — o `spl-token` só entra na etapa 2 (criar o token).

### Passo 4 — Conferir

```bash
solana --version
```

Tem que aparecer algo como `solana-cli 4.4.2 (...client:Agave)`. O número da versão não
importa; se apareceu, instalou. ("Agave" é o nome do software da Anza.)

---

## Parte 3 — Configurar e criar a carteira

### Passo 5 — Apontar pra devnet

```bash
solana config set --url devnet
solana config get
```

**Prever antes de rodar o `config get`:** o que você acha que vai aparecer no `RPC URL`?

O `config get` mostra:
- **RPC URL** — o endereço do servidor com quem a sua CLI conversa. Um **RPC** é só uma
  API HTTP que recebe pedidos tipo "qual o saldo dessa conta?" ou "envie essa transação".
  Sim, é só uma API JSON, igual às que você escreve.
- **Keypair Path** — onde a CLI procura a sua chave privada.

### Passo 6 — Criar a carteira principal

```bash
solana-keygen new
```

1. Pergunta uma **BIP39 passphrase** (senha extra opcional). Pra estudo, aperte Enter.
2. Mostra a **pubkey** (seu endereço) e a **seed phrase** (12 palavras).
3. Salva a chave privada em `~/.config/solana/id.json`.

Abra o arquivo pra ver com os próprios olhos (só desta vez, é carteira de teste):

```bash
cat ~/.config/solana/id.json
```

Vai aparecer uma lista de 64 números. Os **primeiros 32** são a chave privada (a
"semente"), os **últimos 32** são a chave pública. **Esse arquivo é a carteira.** Quem
copiar esse arquivo tem o seu dinheiro. Apagou sem backup, perdeu.

### Passo 7 — Ver o endereço e o saldo

```bash
solana address
solana balance
```

**Prever:** qual vai ser o saldo?

### Passo 8 — Pegar SOL de teste

```bash
solana airdrop 2
solana balance
```

Se der erro de **rate limit** (acontece muito, a devnet limita), use o site
https://faucet.solana.com: cole o seu endereço (o do `solana address`, a pública — nunca a
privada), escolha devnet e peça. O site **exige login com GitHub**.

**Sem GitHub? Use a rede local** (foi o que fizemos no PC 1). Ela é uma Solana inteira
rodando no seu PC, com airdrop ilimitado:

```bash
# janela 1 do Ubuntu (deixe aberta, é a rede):
solana-test-validator

# janela 2 (os seus comandos):
solana config set --url localhost
solana airdrop 10
```

Na rede local, a sua carteira já nasce com 500 milhões de SOL de mentira (o validador dá
esse saldo pra carteira da CLI quando cria a rede). Nos links do explorer, troque
`?cluster=devnet` por `?cluster=custom&customUrl=http://localhost:8899`.

---

## Parte 4 — Sua primeira transferência

### Passo 9 — Criar uma segunda carteira

```bash
solana-keygen new -o ~/carteira-b.json
solana address -k ~/carteira-b.json
```

O `-o` salva em outro arquivo, e o `-k` diz "use essa carteira em vez da padrão". Anote o
endereço da carteira B.

### Passo 10 — Mandar SOL da A pra B

```bash
solana transfer <ENDERECO_DA_B> 0.5 --allow-unfunded-recipient
```

**Por que esse `--allow-unfunded-recipient`?** A carteira B nunca recebeu nada, então ela
**ainda não existe** na rede (isso é explicado no `apoio-contas.md`). A CLI pede que você
confirme que sabe disso, pra evitar mandar dinheiro pra um endereço digitado errado.

O comando devolve uma **assinatura** (signature) — uma string base58 bem comprida. Ela é o
"id" da transação, o equivalente ao hash de transação que você já confere na TRON/ETH.

### Passo 11 — Conferir no explorer

Abra:

```
https://explorer.solana.com/tx/<ASSINATURA>?cluster=devnet
```

Ache na tela:
- **Result:** Success
- **Fee:** quanto você pagou (deve ser 0.000005 SOL = 5000 lamports)
- **Account Input(s):** as contas que participaram, com o saldo antes e depois

**Prever:** o saldo da A vai cair exatamente 0.5? Por quê?

Confira também pelo terminal:

```bash
solana balance
solana balance -k ~/carteira-b.json
solana confirm -v <ASSINATURA>
```

Depois de conferir, compare com o desenho do que aconteceu por trás:

![O que acontece num solana transfer](img/00-transferencia.svg)

---

## Quebre isso

1. **Rede errada:** rode `solana balance --url mainnet-beta`. Por que o saldo é zero se é o
   mesmo endereço?
2. **Carteira sem saldo pagando taxa:** tente mandar SOL **da B** pra A, com a B pagando
   tudo:
   ```bash
   solana transfer <ENDERECO_DA_A> 0.5 -k ~/carteira-b.json
   ```
   A B tem 0.5 e quer mandar 0.5. O que acontece? (Pista: quem paga a taxa?)
3. **Endereço inválido:** `solana balance 123abc`. Leia o erro.

---

## Checkpoint 00

Responda no seu `notas/00.md` sem olhar este arquivo. Depois me mande.

1. Qual a diferença entre devnet e mainnet, em uma frase?
2. Qual a relação entre chave privada, chave pública, endereço e seed phrase?
3. Onde mora a sua chave privada no seu computador, e o que acontece se esse arquivo vazar?
   E se for apagado?
4. Por que a carteira A não caiu exatamente 0.5 SOL?
5. O que é um RPC?
6. Por que a carteira B não conseguiu mandar todo o saldo dela?

**Prática:** mande pra carteira B o valor exato pra ela ficar com **1 SOL**, considerando a
taxa. Confira no explorer.

Próximo: **etapa 2, criar o token** (`02-criar-token.md`). Peça "etapa 2".
