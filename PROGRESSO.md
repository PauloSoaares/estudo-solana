# Progresso do estudo — leia isto antes de continuar

Este arquivo é o "save game" do estudo. Ele existe porque o estudo acontece em **dois
computadores**, e o que fica só na conversa com o Claude se perde.

**Regra:** ao **começar** uma sessão, ler este arquivo inteiro. Ao **terminar**, atualizar
as seções "Onde parei", "Ambiente" (se mudou algo) e acrescentar uma linha no "Diário".
Depois: `git add . && git commit -m "progresso: ..." && git push`. No outro computador,
sempre começar com `git pull`.

---

## Onde parei (atualizado em 01/12/2026)

**Fase 0 (Ambiente), módulo `00-ambiente.md` — no Passo 9.**

O próximo comando é criar a carteira B:

```bash
solana-keygen new -o ~/carteira-b.json
```

Depois disso: Passo 10 (mandar 0,5 SOL da carteira A pra B) e Passo 11 (achar a transação
no explorer). A aula sobre "o que é uma transação" já foi dada (ver "O que já foi
explicado", item 9) — dá pra ir direto pro comando.

⚠️ **Estou usando a rede LOCAL, não a devnet** (motivo em "Ambiente"). Então:
- a janela 1 do Ubuntu precisa estar rodando `solana-test-validator`;
- os comandos vão na janela 2;
- no explorer, trocar `?cluster=devnet` por
  `?cluster=custom&customUrl=http://localhost:8899`.

---

## Ambiente de cada computador

As ferramentas e a carteira **não vão pelo Git**. Cada computador tem as suas.

### PC 1 (Windows, onde a trilha começou)

- WSL com Ubuntu 24.04.
- `solana-cli 4.4.2` (Agave), instalada pelo instalador da Anza. O PATH ficou no `~/.profile`.
- Rust `cargo 1.100.1` (via rustup) + bibliotecas de compilação (build-essential, clang,
  llvm, cmake, protobuf-compiler, libssl-dev, libudev-dev, pkg-config, zlib1g-dev).
- `spl-token-cli 5.7.1` (via `cargo install spl-token-cli`).
- Carteira A (principal): `~/.config/solana/id.json`, endereço
  `CKnN2vPTruhuktNTMdkXHRtdGasXJqk1ZirJFFPXJj3N`.
- CLI apontando pra **localhost** (`solana config set --url localhost`).
- Rede local criada com `solana-test-validator`: a carteira A tem ~500.000.010 SOL de
  mentira (500 mi do genesis + 10 de airdrop). Os dados dessa rede ficam em `~/test-ledger`
  no Ubuntu.
- Devnet: o airdrop pela CLI deu *rate limit*, e o site https://faucet.solana.com agora
  **exige login com GitHub**. Ainda não foi feito. Por isso a escolha da rede local.

### PC 2 (ainda não configurado)

Para montar o ambiente, seguir o `00-ambiente.md` Partes 2 e 3. Os comandos que já foram
testados e funcionaram no PC 1, em ordem:

```bash
# dentro do Ubuntu (WSL)
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
export PATH="$HOME/.local/share/solana/install/active_release/bin:$PATH"
solana --version

sudo apt update && sudo apt install -y build-essential pkg-config libudev-dev libssl-dev \
  clang llvm cmake libclang-dev protobuf-compiler zlib1g-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh      # Enter = padrão
source ~/.cargo/env
cargo install spl-token-cli                                          # 5 a 10 min
spl-token --version

solana-keygen new                  # carteira A deste PC (NÃO copiar a do PC 1)
solana config set --url localhost
# janela 1: solana-test-validator   (deixar aberta)
# janela 2: solana airdrop 10
```

O PC 2 vai ter **outra carteira e outra rede local**. Isso é normal: o que se estuda são
os conceitos, não aquele endereço específico. **Nunca** colocar `id.json` ou seed phrase no
Git (o `.gitignore` já bloqueia os `.json` de carteira).

---

## O que já foi feito

- Trilha montada: `README.md` (método e mapa das fases 0–9), `00-ambiente.md`,
  `01-contas.md` e 7 diagramas em `img/`.
- Instalação completa no PC 1 (Passos 2 a 4).
- Passo 5: CLI configurada (primeiro devnet, depois localhost).
- Passo 6: carteira A criada. A primeira carteira gerada (`Hb9d…WdrY`) foi **descartada**
  porque a seed phrase foi colada no chat, e foi gerada outra com `--force`.
- Passo 7: endereço e saldo consultados (0 SOL, a conta ainda não existia na rede).
- Passo 8: devnet falhou (rate limit / GitHub) → subiu a rede local → airdrop de 10 SOL.
- `solana account` na carteira A: Owner = System Program, sem Length (0 bytes).

## O que ainda não foi feito

- Passos 9, 10 e 11 do módulo 00 (carteira B, transferência, explorer).
- "Quebre isso" e Checkpoint do módulo 00.
- Módulo 01 inteiro (`01-contas.md`).
- Airdrop na devnet com login do GitHub (opcional; a rede local resolve por enquanto).
- Módulos 02 em diante ainda **não foram escritos**: são escritos sob demanda ("módulo 02").

---

## O que já foi explicado (resumo para revisar)

1. **Solana vs. o texto colado no início:** programas são *stateless* e o estado vive em
   contas; o token não é um contrato, é uma **Mint Account** do Token Program; os saldos
   ficam em **Token Accounts / ATA**. Duas correções: o SPL Token **não** é programa nativo
   (nativo é o System Program), e a cobrança periódica de rent acabou. Hoje toda conta só
   precisa nascer com o mínimo, que volta quando ela é fechada.
2. **Cluster:** redes separadas. mainnet = produção, devnet = homologação pública, localnet
   = uma Solana só no seu PC. Mesmo endereço, mundos diferentes.
3. **Carteira = par de chaves.** Chave privada (segredo) → chave pública (só vai, não volta)
   → endereço em base58. As 12 palavras **são** a chave privada escrita pra humano.
4. **`id.json`** = 64 números (32 privada + 32 pública), em **texto puro**. A passphrase
   BIP39 protege a seed, **não** o arquivo. Quem copia o arquivo vira dono da carteira.
5. **`solana config get`:** RPC URL (a API HTTP da rede), WebSocket (a rede avisa você),
   Keypair Path (onde está a chave), Commitment `confirmed` (quanto esperar).
6. **Conta só existe na rede depois de receber SOL.** Criar a chave é só matemática local.
7. **Rede local (`solana-test-validator`):** é como subir um Postgres local pra desenvolver.
   No genesis ela deu 500 mi de SOL pra carteira da CLI. Os slots Processed / Confirmed /
   Finalized são os níveis de confirmação. "Transactions" sobe sozinho porque votos também
   são transações.
8. **`solana account`:** Owner `111…111` = System Program; Length omitido = 0 bytes; Rent
   Epoch = maior número de 64 bits = isenta de rent.
9. **Transação (aula dada, ainda não praticada):** consultar é `SELECT`; transação é
   `UPDATE`. Mas não existe "senha do banco": cada conta só muda com a **assinatura** do
   dono. Fluxo: montar o pedido → assinar com o `id.json` → enviar ao RPC → a rede confere
   e executa → registra e devolve a *signature* (o "id"/hash da transação).

**A analogia que funciona:** `solana-test-validator` = o banco rodando; o comando `solana` =
o `psql`; RPC URL = a `DATABASE_URL`; `id.json` = a credencial (que não tem "esqueci a
senha"); conta = linha da tabela.

---

## Como o instrutor (Claude) deve conduzir

- **Explicar primeiro, depois mandar executar.** Ordem: o que vamos fazer → por que importa
  → o que acontece por dentro → o comando → o que a saída significa.
- **Não** ficar perguntando "bateu com a sua previsão?". Não é quiz.
- Usar analogias do mundo de backend (Postgres, ledger, API, homologação × produção).
- De tempos em tempos, dar o "mapa de onde estamos".
- Diagramas em SVG na pasta `img/` quando ajudarem.
- Nunca pedir nem aceitar seed phrase ou `id.json`. Só a pubkey.

## Armadilhas que já aconteceram

- **Terminal "congelado"** no `Extracting...`: o título da janela mostrava "Selecionar". Texto
  selecionado no terminal do Windows pausa o programa → apertar **Esc**.
- `cargo: command not found`: falta o Rust. **Não** usar `apt install cargo` (versão
  velha). Usar o rustup.
- Linhas `CC = None` / `CFLAGS = None` = compilação em C falhando → instalar clang, llvm,
  cmake, protobuf-compiler.
- `solana-test-validator` ocupa a janela enquanto roda: **uma janela pra rede, outra pros
  comandos**.

---

## Diário

| Data | PC | O que aconteceu |
|---|---|---|
| 30/11/2026 | PC 1 | Trilha criada (README, módulos 00 e 01, diagramas). Instalação completa. Carteira A criada. Devnet bloqueada → rede local com 500 mi SOL. |
| 01/12/2026 | PC 1 | Ajuste no jeito de ensinar (explicar antes, sem quiz). Aula de transação dada. Repositório no GitHub criado com este arquivo. Parado no Passo 9. |
