# Trilha Solana — do zero até um token em produção

Esta pasta é o seu curso. Cada módulo é um arquivo `NN-nome.md` com explicação do zero,
comandos para rodar e um checkpoint no final. Você só avança quando passa no checkpoint.

---

## 1. De onde você parte

Montei a trilha olhando o que você já domina, para não perder tempo ensinando o que você
sabe e para usar isso como ponte.

**O que você já tem (e vai acelerar muito):**

- **Backend TypeScript/Node** — o SDK da Solana que vamos usar é TypeScript. Nada de
  linguagem nova até a fase 8.
- **Banco de dados relacional** — a Solana é, no fundo, um banco de dados chave-valor
  gigante. Vou explicar quase tudo comparando com tabela, linha, dono e permissão.
- **Livro-razão (ledger)** — você já vive `balance_after`, débito/crédito, estorno, drift
  entre "espelho" e "fonte da verdade". Isso é exatamente o problema de integrar backend
  com blockchain.
- **Cripto operacional** — você já conferiu hash em explorer, já viu transação "minerada
  mas falhada" (Out of Energy na TRON), já lidou com hot wallet sem saldo pra taxa. Na
  Solana vai ver as mesmas armadilhas com outros nomes.

**O que é novo pra você:**

- O **modelo de contas** da Solana (é bem diferente do Ethereum/TRON que você conhece).
- Como uma **transação** é montada por dentro (instruções, contas declaradas, blockhash).
- **Chaves e assinaturas** do ponto de vista de quem constrói, não de quem consulta.
- **Rust**, mas só se você quiser escrever programas próprios. Para criar um token, não
  precisa (explicado na fase 8).

---

## 2. O método — como estudar cada coisa

Todo conceito passa por 5 passos. Não pule nenhum, principalmente o 2.

1. **Ler** — o trecho do módulo, devagar.
2. **Prever** — antes de rodar o comando, escreva no seu caderno o que você *acha* que vai
   acontecer. Ex.: "essa conta vai ter owner = System Program e 0 bytes".
3. **Rodar** — na devnet (rede de teste, dinheiro de mentira).
4. **Conferir** — olhar o resultado no terminal e no explorer
   (`https://explorer.solana.com/?cluster=devnet`). Bateu com a previsão?
5. **Explicar** — escrever 3 a 5 linhas com as suas palavras, como se explicasse pra
   alguém que nunca programou. Se não consegue explicar simples, não entendeu ainda.

**Por que prever?** O aprendizado acontece no erro de previsão. Quando você achava que ia
dar X e deu Y, o cérebro grava. Se você só roda e lê, parece que entendeu e esquece em
uma semana.

**Regras da trilha:**

- **Devnet sempre**, até a fase 9. Nada de mainnet com dinheiro de verdade antes disso.
- **Nunca cole chave privada ou seed phrase** em chat, site, print ou commit — nem as de
  teste. Crie o hábito agora.
- **Quebre de propósito.** Todo módulo tem uma seção "Quebre isso". Erro que você provocou
  e entendeu vale mais que dez acertos.
- **Checkpoint é obrigatório.** Fase sem checkpoint passado = fase não terminada.

**Onde anotar:** crie uma pasta `notas/` aqui dentro (ou um vault pessoal no Obsidian —
*não* no vault da Hubib). Um arquivo por módulo, com as previsões, os erros e as
explicações do passo 5.

---

## 3. Como estudar comigo

- Abra o Claude Code nesta pasta e diga **"módulo N"**. Eu escrevo o próximo módulo no
  mesmo formato, já sabendo o que você viu.
- Travou num comando? Cole o **erro** (nunca a chave) e eu explico o que aconteceu.
- Terminou um checkpoint? Mande suas respostas, eu corrijo e aponto o que ficou raso.
- Os módulos são escritos sob demanda, de propósito: o módulo 3 sai melhor depois que eu
  vejo onde você tropeçou no 1 e no 2.

Sem prazo. Ritmo sugerido: 2 a 3 sessões por módulo. Devagar e entendido vale mais que
rápido e decorado.

---

## 4. O mapa

Cada fase diz **o que você vai entender**, **o que vai fazer** e **quando terminou**.

### Fase 0 — Ambiente · `00-ambiente.md` ✅ escrito
- **Entender:** o que é cluster (devnet/mainnet), carteira, keypair, airdrop, explorer.
- **Fazer:** instalar a CLI da Solana no WSL, criar duas carteiras, mandar SOL de uma pra
  outra e achar a transação no explorer.
- **Terminou quando:** consegue explicar onde mora sua chave privada e o que acontece se
  você perder o arquivo.

### Fase 1 — Contas: tudo na Solana é conta · `01-contas.md` ✅ escrito
- **Entender:** conta, endereço, owner, programa *stateless*, rent. Por que um token não é
  um "contrato" como o USDT na TRON.
- **Fazer:** inspecionar contas reais (sua carteira, o programa de token, o mint do USDC
  na mainnet) e prever cada campo antes de olhar.
- **Terminou quando:** desenha de cabeça a "tabela de contas" e diz quem pode alterar o
  quê.

### Fase 2 — Transações e instruções · `02-transacoes.md`
- **Entender:** instrução = programa + contas + dados. Transação = instruções + assinaturas
  + blockhash. Atomicidade (tudo ou nada). Taxa, compute units, priority fee. Por que o
  blockhash expira (~1 minuto) e como isso resolve o problema do "timeout que executou
  depois". Níveis de confirmação (processed/confirmed/finalized). **Transação que falha
  entra no bloco e paga taxa assim mesmo** — o mesmo susto do Out of Energy.
- **Fazer:** ler uma transação real campo a campo; provocar uma falha e achar o erro.
- **Terminou quando:** explica por que "a transação está no bloco" não significa "deu
  certo", e como checar do jeito certo.

### Fase 3 — Seu primeiro token pela CLI · `03-token-cli.md`
- **Entender:** Mint Account, Token Account, ATA, decimals, supply, mint authority, freeze
  authority, burn, fechar conta e recuperar o rent.
- **Fazer:** criar um token, emitir, transferir para a segunda carteira, revogar a mint
  authority (supply fixo para sempre), fechar uma conta vazia.
- **Terminou quando:** cria um token com supply fixo de 1.000.000 e explica cada conta
  criada e cada fração de SOL gasta.

### Fase 4 — Ler a chain com TypeScript · `04-ts-leitura.md`
- **Entender:** RPC (é só uma API JSON), `@solana/kit`, base58/base64, layout binário de
  uma conta.
- **Fazer:** projeto Node; ler o mint do seu token e **decodificar os 82 bytes na mão**,
  byte a byte, antes de usar a biblioteca.
- **Terminou quando:** olhando os bytes crus, você aponta onde está o supply e o decimals.

### Fase 5 — Escrever na chain com TypeScript · `05-ts-escrita.md`
- **Entender:** montar instruções na mão, assinar, enviar, confirmar. PDA (endereço sem
  chave privada) e como a ATA é derivada.
- **Fazer:** refazer a fase 3 inteira em código; derivar o endereço de uma ATA sem
  perguntar pra rede.
- **Terminou quando:** seu script cria token + ATA + emissão numa transação só e você
  sabe por que a ordem das instruções importa.

### Fase 6 — Token-2022 e metadata · `06-token-2022.md`
- **Entender:** o programa de token novo e suas extensões (metadata embutida, taxa de
  transferência, etc.). Por que carteiras mostram nome e logo de alguns tokens e de
  outros não.
- **Fazer:** criar um token com nome, símbolo e imagem que aparece bonito no explorer e
  na carteira.
- **Terminou quando:** sabe escolher entre Token clássico e Token-2022 e justificar.

### Fase 7 — Backend de verdade (seu terreno) · `07-backend.md`
- **Entender:** detectar depósito (monitorar ATA, ler saldo antes/depois na transação),
  saque idempotente (a assinatura existe *antes* de enviar), retry seguro, provedores de
  RPC, reconciliar ledger × chain.
- **Fazer:** mini-custódia na devnet: Postgres + worker que detecta depósito do seu token
  e faz saque sem nunca pagar em dobro.
- **Terminou quando:** derruba o worker no meio de um saque, sobe de novo, e prova que
  não pagou duas vezes.

### Fase 8 — Programas próprios (Rust + Anchor) · `08..10` — *opcional*
- **Só precisa se** o seu token tiver regra que o programa de token não oferece: vesting
  (liberar aos poucos), staking, escrow, distribuição automática.
- **Entender:** o básico de Rust (ownership, `Result`), Anchor, contas do programa, PDA
  como "dono" de tokens, CPI (programa chamando programa).
- **Fazer:** um programa de vesting que segura tokens e libera por data.
- **Terminou quando:** escreve e testa um programa que move tokens que ninguém (nem você)
  consegue mover fora da regra.

### Fase 9 — Mainnet, segurança e lançamento · `11-mainnet.md`
- **Entender:** higiene de chaves, multisig para as authorities, o que é pool de liquidez,
  como golpes de token funcionam (pra não parecer um), e a parte regulatória (token
  público no Brasil = conversar com jurídico antes).
- **Fazer:** checklist de lançamento aplicado a um token de verdade (pode ser simbólico).
- **Terminou quando:** consegue revisar o token de outra pessoa e dizer se é confiável.

> **Atalho por objetivo:** se o seu objetivo é *só* criar e lançar um token, o caminho é
> 0 → 1 → 2 → 3 → 6 → 9. As fases 4, 5 e 7 são para quem vai integrar com sistema (o
> seu caso, pelo trabalho). A 8 é para quem precisa de lógica própria.

---

## 5. Ponte: o que você já sabe → Solana

Volte aqui sempre que um conceito parecer estranho.

| Você conhece | Na Solana é |
|---|---|
| Linha de uma tabela | **Conta** (endereço + saldo em SOL + bytes de dado + dono) |
| Chave primária | **Endereço** (pubkey de 32 bytes, escrita em base58) |
| Permissão de UPDATE na tabela | **Owner** da conta: só o programa dono altera os dados |
| Stored procedure que não guarda variável | **Programa** (*stateless*: recebe contas, altera, esquece) |
| `schema.prisma` | **Layout** dos bytes da conta (quem lê precisa saber o formato) |
| Transação do Postgres (`BEGIN … COMMIT`) | **Transação** Solana: várias instruções, tudo ou nada |
| Contrato USDT na TRON (mapping de saldos dentro dele) | **Mint Account** + uma **Token Account** por dono, todas do mesmo programa |
| `token_ledger` com histórico | A conta guarda **só o saldo atual**; o histórico são as transações |
| Hubib espelho × Hub-Swap verdade | Seu banco espelho × **a chain** como verdade |
| Lock de linha / fila do Redis | **Write lock** de conta: duas escritas na mesma conta viram fila |
| Energy/TRX pra pagar taxa na TRON | **SOL** pra taxa da transação e pro rent das contas |
| `receipt.result == SUCCESS` na TRON | `meta.err == null` na transação Solana |
| Chave de idempotência | **Assinatura** da transação + **blockhash** que expira |

---

## 6. Fontes oficiais (para quando quiser ir além)

- Documentação: https://solana.com/docs
- Tokens: https://solana.com/docs/tokens
- Explorer: https://explorer.solana.com (use `?cluster=devnet` no fim da URL)
- Faucet (SOL de teste): https://faucet.solana.com
- Anchor (fase 8): https://www.anchor-lang.com

Desconfie de tutorial de blog/YouTube com mais de um ano: as bibliotecas JavaScript mudaram
bastante (`@solana/web3.js` 1.x virou `@solana/kit`). Os conceitos não mudam; o código sim.
