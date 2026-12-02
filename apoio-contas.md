# Apoio — Tudo na Solana é conta (opcional)

**Objetivo:** entender o modelo de contas tão bem que você consegue desenhar de cabeça e
dizer quem pode mexer em quê. É a base de tudo: se este módulo ficar claro, tokens viram
consequência.

**Pré-requisito:** etapa 1. **Este arquivo é opcional:** o essencial dele entra na etapa 2. Leia se quiser entender o modelo de contas a fundo.

**Tempo:** 2 sessões.

---

## Parte 1 — Blockchain em 2 minutos (do jeito que um dev de backend entende)

Imagine um **banco de dados** com três regras estranhas:

1. **Ele está copiado em milhares de computadores** no mundo, de donos diferentes, que não
   confiam uns nos outros.
2. **Ninguém tem acesso de admin.** Não existe `UPDATE` direto. A única forma de mudar
   alguma coisa é mandar uma **transação assinada**, e as máquinas conferem se você tinha
   permissão.
3. **Nada se apaga do histórico.** Cada transação aceita fica registrada pra sempre. O
   "estado atual" (os saldos de agora) é o resultado de aplicar todas as transações, em
   ordem, desde o começo.

Isso é uma blockchain. Os computadores que guardam a cópia e processam as transações se
chamam **validadores**.

A **Solana** é uma blockchain feita pra ser rápida: um bloco novo sai a cada ~400
milissegundos (cada "vaga" de bloco se chama **slot**), e ela processa muitas transações em
paralelo. O preço dessa velocidade é um modelo de dados diferente do Ethereum, e é
exatamente isso que este módulo ensina.

---

## Parte 2 — A tabela de contas

Este é o conceito mais importante da trilha inteira. Leia duas vezes.

**O estado inteiro da Solana é uma tabela chave-valor gigante.** Cada linha é uma
**conta**. Se fosse Postgres, seria assim:

```sql
CREATE TABLE accounts (
  address     BYTEA PRIMARY KEY,   -- 32 bytes, escrito em base58 (o "endereço")
  lamports    BIGINT NOT NULL,     -- saldo em SOL (1 SOL = 1e9 lamports)
  data        BYTEA NOT NULL,      -- bytes livres: o "conteúdo" da conta
  owner       BYTEA NOT NULL,      -- endereço do PROGRAMA que é dono desta conta
  executable  BOOLEAN NOT NULL     -- esta conta é um programa?
);
```

**Só isso.** Não existe outro tipo de coisa na Solana. Carteira é uma linha dessa tabela.
Programa é uma linha. Saldo de token é uma linha. O próprio token é uma linha.

![A tabela de contas com exemplos reais](img/01-tabela-contas.svg)

Vamos campo por campo.

### `address` — o endereço

32 bytes. Normalmente é uma **chave pública** (tem uma chave privada correspondente, como
a sua carteira). Mas existe um tipo especial de endereço que **não tem chave privada
nenhuma** — a **PDA**. Guarde esse nome; ele aparece quando a gente falar de ATA, na etapa 2. Por enquanto: alguns
endereços ninguém consegue assinar, e isso é de propósito.

### `lamports` — o saldo em SOL

Toda conta tem saldo em SOL, até as que não são carteiras. Já já você vai ver por quê
(rent).

### `data` — o conteúdo

Um array de bytes. **A rede não sabe o que esses bytes significam.** Para ela é só
`BYTEA`. Quem dá significado é o programa dono, e quem quiser ler precisa conhecer o
formato — igual a você precisar do `schema.prisma` pra entender uma coluna JSON.

- Uma carteira comum tem `data` **vazio** (0 bytes). Ela só guarda SOL.
- Uma conta de token tem `data` de **165 bytes**: de quem é, de qual token, quanto.
- Um programa tem em `data` o **código compilado** (ou um ponteiro pra ele).

### `owner` — o dono (a regra mais importante)

**Atenção: o owner não é a pessoa. É um programa.**

A regra de ouro da Solana:

> **Só o programa owner pode alterar o `data` de uma conta e tirar lamports dela.**
> **Qualquer um pode colocar lamports em qualquer conta.**

Traduzindo pro Postgres: é como se cada linha tivesse um *row-level security* onde só uma
stored procedure específica tem permissão de `UPDATE`. Você, humano, nunca dá `UPDATE`.
Você **pede** pro programa dono, e ele decide se deixa.

Exemplos:
- Sua carteira: owner = **System Program** (`11111111111111111111111111111111`, o
  programa embutido que cria contas e transfere SOL). Quando você manda SOL, você pede ao
  System Program: "tira X da minha conta e põe na outra". Ele confere **sua assinatura** e
  executa.
- Sua conta de token: owner = **Token Program**
  (`TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA`). Só ele mexe no saldo do token.

**Pergunta que confunde todo mundo:** "se o owner da minha conta de token é o Token
Program, como eu mando nos meus tokens?" Resposta: **dentro do `data`** da conta de token
existe um campo `owner` (outro "owner"!) com o endereço da sua carteira. O Token Program
só move os tokens se a transação tiver a assinatura desse endereço. São duas camadas:

![As duas camadas de owner numa conta de token](img/01-owner-camadas.svg)

Esse "owner dentro do data" o Token Program chama de *owner* também. Na documentação, fique
atento a qual dos dois está sendo citado.

### `executable` — é programa?

Se `true`, a conta é um programa e pode ser chamada. Programas são contas como qualquer
outra, só com esse flag ligado.

---

## Parte 3 — Programas não guardam estado (stateless)

No Ethereum e na TRON (o mundo que você conhece do USDT), um **contrato** guarda o
código **e** os dados dentro dele. O contrato do USDT tem lá dentro um
`mapping(address => uint256) balances` com o saldo de todo mundo.

Na Solana, **o programa só tem código.** Ele não tem variáveis que sobrevivem entre uma
chamada e outra. Toda vez que é chamado, ele:

1. recebe uma lista de contas como parâmetro;
2. lê e altera essas contas (só as que ele é owner);
3. termina e esquece tudo.

O estado vive **nas contas**, fora do programa.

Analogia: o programa é uma **função pura de backend** que recebe as linhas do banco como
argumento, devolve as linhas alteradas, e não tem nenhuma variável global. Quem guarda
tudo é o banco (as contas).

### A consequência que muda tudo pros tokens

Como o programa não guarda estado, **um único programa serve para todos os tokens da
rede.** O Token Program é um só. O USDC, o seu token, e qualquer outro usam o **mesmo
código**. O que muda são as contas.

Compare:

![Ethereum/TRON × Solana: onde mora o saldo](img/01-evm-vs-solana.svg)

Por isso **criar um token na Solana não envolve escrever código.** Você só cria uma
conta nova (a Mint Account) e pede pro Token Program inicializá-la. É a etapa 2.

---

## Parte 4 — Rent: por que toda conta tem SOL

Cada conta ocupa espaço na memória de **todos** os validadores do mundo. Isso custa caro.
Então a Solana cobra um **depósito** pra você ocupar espaço:

> **Toda conta precisa ter um saldo mínimo de lamports, proporcional ao tamanho, para
> existir.** Esse mínimo se chama **rent-exempt minimum**.

A fórmula:

```
mínimo = (128 + bytes_de_data) × 6960 lamports
```

(Os 128 são o "custo fixo" de qualquer conta existir: endereço, owner, etc. O 6960 é o
preço por byte, equivalente a 2 anos de aluguel.)

Fazendo a conta:

| Conta | Bytes de data | Mínimo |
|---|---|---|
| Carteira comum | 0 | (128 + 0) × 6960 = **890.880 lamports** ≈ 0,00089 SOL |
| Mint Account (o token) | 82 | (128 + 82) × 6960 = **1.461.600 lamports** ≈ 0,00146 SOL |
| Token Account (saldo de token) | 165 | (128 + 165) × 6960 = **2.039.280 lamports** ≈ 0,00204 SOL |

Três coisas importantes:

1. **Não é taxa, é depósito.** Quando você **fecha** uma conta, os lamports voltam pra quem
   você indicar. É caução, como o depósito de um aluguel.
2. **Conta abaixo do mínimo não pode existir.** A rede recusa a transação que deixaria uma
   conta com saldo entre zero e o mínimo.
3. **Uma conta com 0 lamports não existe.** É por isso que a carteira B, na etapa 1,
   "não existia" antes de receber SOL. Na Solana, uma conta passa a existir quando recebe
   o mínimo de lamports, e deixa de existir quando fica com zero.

![Os dois estados válidos de uma conta](img/01-rent-linha.svg)

Isso explica o que você viu na etapa 1: o `--allow-unfunded-recipient` era a CLI
avisando "essa conta ainda não existe, você vai criá-la ao mandar SOL".

*Nota histórica:* o nome "rent" vem de quando a rede cobrava aluguel periódico de quem
tinha pouco saldo. Isso foi desligado. Hoje vale só a regra do mínimo.

---

## Parte 5 — Mão na massa

Para cada passo: **escreva a previsão no `notas/01.md` antes de rodar.**

### Exercício 1 — Sua carteira

```bash
solana account $(solana address)
```

**Prever:** Owner? Executable? Length (tamanho do data)?

O que aparece:
- `Balance` — os lamports, em SOL
- `Owner` — quem é dono
- `Executable` — é programa?
- `Length` — tamanho do `data`

### Exercício 2 — O Token Program

```bash
solana account TokenkegQfeZyiNwAJbNbGKPFXCWuBvf9Ss623VQ5DA
```

**Prever:** Executable? O owner é ele mesmo ou outro?

Vai aparecer um monte de bytes: é código compilado. Repare no owner: é um **loader** (um
programa do sistema que sabe carregar e executar outros programas). Programas também têm
dono.

### Exercício 3 — O USDC de verdade, na mainnet

Ler a mainnet é de graça (só enviar transação custa). O endereço do USDC na Solana é
`EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`.

```bash
solana account EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v --url mainnet-beta
```

**Prever:** Owner? Length? Balance (aproximado)?

Se a sua previsão de Length foi 82 e de Balance foi ~0,00146 SOL, você entendeu a Parte 4.
(Se o Balance vier um pouco maior, alguém mandou SOL pra essa conta. Lembra da regra:
qualquer um pode *colocar* lamports em qualquer conta. Tirar, só o owner.)
Isso é **o USDC inteiro** — dezenas de bilhões de dólares — e a "conta do token" tem 82
bytes. Os saldos de cada pessoa estão em milhões de outras contas de 165 bytes.

Abra no explorer pra ver de forma legível:
`https://explorer.solana.com/address/EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`
Ache: **Current Supply**, **Decimals**, **Mint Authority**, **Freeze Authority**. Esses são
os campos dentro dos 82 bytes. Na etapa 2 você vê esses campos no seu próprio token.

### Exercício 4 — Conferir a fórmula do rent

```bash
solana rent 0
solana rent 82
solana rent 165
```

**Prever:** os três valores, usando a fórmula. Depois confira.

### Exercício 5 — O System Program

```bash
solana account 11111111111111111111111111111111
```

**Prever:** executable? Repare que é um programa embutido (nativo): o `data` dele tem só
o nome, não código compilado como o Token Program, porque o código está dentro do próprio
validador. Compare o owner dele com o do Token Program.

---

## Quebre isso

1. **Mandar menos que o rent para uma conta nova.** Crie uma carteira C e tente mandar uma
   mixaria pra ela:
   ```bash
   solana-keygen new -o ~/carteira-c.json --no-bip39-passphrase
   solana transfer $(solana address -k ~/carteira-c.json) 0.0001 --allow-unfunded-recipient
   ```
   **Prever:** dá certo? Leia o erro e explique com a Parte 4. Depois mande 0.001 e veja
   passar. Por que 0.001 passa e 0.0001 não?

2. **Conta que não existe.**
   ```bash
   solana account $(solana-keygen pubkey ~/carteira-c.json)
   ```
   Rode **antes** e **depois** de mandar o 0.001. O que muda?

3. **Esvaziar uma conta abaixo do mínimo.** A carteira C tem 0.001. Tente mandar 0.0005 de
   volta pra A, deixando 0.0005 nela:
   ```bash
   solana transfer $(solana address) 0.0005 -k ~/carteira-c.json --fee-payer ~/.config/solana/id.json
   ```
   (O `--fee-payer` faz a A pagar a taxa.) **Prever:** passa? E se mandar **tudo** (0.001)?
   Explique a diferença com a regra "conta com 0 lamports não existe".

---

## Checkpoint 01

No `notas/01.md`, sem olhar o módulo. Depois me mande.

1. Desenhe (em texto mesmo) a "tabela de contas" com os 5 campos e explique cada um em uma
   linha.
2. Qual a regra de quem pode alterar uma conta? Quem pode **colocar** SOL nela?
3. O owner da sua carteira é quem? E o owner de uma conta de token? Como você controla seus
   tokens se o owner da conta não é você?
4. Por que dizemos que programas na Solana são *stateless*? Onde fica o estado?
5. Por que um único Token Program serve todos os tokens, e no Ethereum cada token tem o
   seu contrato?
6. Quanto de SOL é preciso pra criar uma conta de token? Esse SOL é perdido? Mostre a conta.
7. No "Quebre isso" 3, explique por que mandar tudo passa e deixar metade não passa.

**Desafio (opcional):** escolha uma carteira qualquer na mainnet que tenha USDC (ache uma
em `https://solscan.io/token/EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`, aba "Holders"). Ache a conta de token USDC dela e diga: qual o
`owner` da tabela, qual o `owner` dentro do data, e qual o `amount`.

Volte pro caminho principal: **etapa 2, criar o token**.
