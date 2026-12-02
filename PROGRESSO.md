# Progresso do estudo — leia isto antes de continuar

Este arquivo é o "save game" do estudo. Ele existe porque o estudo acontece em **dois
computadores**, e o que fica só na conversa com o Claude se perde.

**Regra:** ao **começar** uma sessão, `git pull` e ler este arquivo. Ao **terminar**, pedir
"atualiza o progresso" e rodar os comandos de commit e push.

**Objetivo do estudo: criar e lançar uma memecoin na Solana.** O caminho completo está no
`README.md`.

---

## Onde parei (atualizado em 02/12/2026)

**Etapa 1 concluída. Próximo: Etapa 2 — Criar o token** (`02-criar-token.md`, ainda não
escrito: peça "etapa 2").

```
✅ 1. Ambiente e primeira transação
➡️ 2. Criar o token            ← aqui
   3. Nome, símbolo e logo
   4. Travar as regras
   5. Ensaio geral na devnet
   6. Liquidez
   7. Lançamento na mainnet
```

⚠️ **No PC 1 está sendo usada a rede LOCAL, não a devnet.** Então:
- a janela 1 do Ubuntu precisa estar rodando `solana-test-validator`;
- os comandos vão na janela 2;
- no explorer, trocar `?cluster=devnet` por
  `?cluster=custom&customUrl=http://localhost:8899`.

O PC 2 também já avançou em algumas coisas, mas ainda não commitou. Na próxima sessão lá:
pedir "atualiza o progresso", dar `git pull` **antes** de commitar e depois `git push`.

---

## Ambiente de cada computador

As ferramentas e as carteiras **não vão pelo Git**. Cada computador tem as suas.

### PC 1 (Windows, onde a trilha começou)

- WSL com Ubuntu 24.04.
- `solana-cli 4.4.2` (Agave). O PATH ficou no `~/.profile`.
- Rust `cargo 1.100.1` (via rustup) + bibliotecas de compilação.
- `spl-token-cli 5.7.1`.
- CLI apontando pra **localhost**.
- Rede local (`solana-test-validator`), com os dados em `~/test-ledger`.
- Carteira A: `~/.config/solana/id.json` = `CKnN2vPTruhuktNTMdkXHRtdGasXJqk1ZirJFFPXJj3N`,
  com ~500.000.009,5 SOL de mentira.
- Carteira B: `~/carteira-b.json` = `Dr2cG6N8TBFaAcz1WxxXWW9sPRViAJZP4tgP22QAeaAG`, com 0,5 SOL.
- Devnet ainda não usada: o faucet exige login com GitHub (vai ser necessário na etapa 5).

### PC 2

Já tem coisas feitas, mas este arquivo ainda não foi atualizado de lá. Comandos de
instalação que funcionaram no PC 1, em ordem:

```bash
# dentro do Ubuntu (WSL)
sh -c "$(curl -sSfL https://release.anza.xyz/stable/install)"
export PATH="$HOME/.local/share/solana/install/active_release/bin:$PATH"

sudo apt update && sudo apt install -y build-essential pkg-config libudev-dev libssl-dev \
  clang llvm cmake libclang-dev protobuf-compiler zlib1g-dev
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh      # Enter = padrão
source ~/.cargo/env
cargo install spl-token-cli                                          # 5 a 10 min

solana-keygen new                  # carteira deste PC (NÃO copiar a do PC 1)
solana config set --url localhost
# janela 1: solana-test-validator   (deixar aberta)
# janela 2: solana airdrop 10
```

Cada PC tem **outra carteira e outra rede local**. Isso é normal. **Nunca** colocar
`id.json` ou seed phrase no Git (o `.gitignore` já bloqueia os `.json` de carteira).

---

## O que já foi feito

**Etapa 1 inteira (no PC 1):**
- instalação completa (CLI, Rust, spl-token);
- carteira A criada (a primeira, `Hb9d…WdrY`, foi descartada porque a seed foi colada no
  chat);
- devnet bloqueada pelo faucet → rede local com `solana-test-validator`;
- carteira B criada e transferência de 0,5 SOL da A pra B
  (signature `5FwXQcdF…nFU8bc8`, slot 18.522);
- transação lida pelo `solana confirm -v` e no explorer.

**Material:** `README.md` com o caminho da memecoin, `01-ambiente.md`, `apoio-contas.md`
(opcional) e 7 diagramas em `img/`.

## O que ficou de fora (opcional)

- "Quebre isso" e Checkpoint da etapa 1.
- `apoio-contas.md` (o essencial entra na etapa 2).

---

## O que já foi explicado (resumo para revisar)

1. **Memecoin, tecnicamente** = token comum + identidade (nome/símbolo/logo) + regras
   travadas (mint e freeze revogadas) + liquidez (pool numa DEX). Sem programa próprio.
2. **Redes:** mainnet = produção, devnet = homologação pública, rede local = só no seu PC.
   Mesmo endereço, mundos diferentes.
3. **Carteira = par de chaves.** As 12 palavras **são** a chave privada. O `id.json` fica
   em texto puro: quem copia o arquivo vira dono. A passphrase protege a seed, não o arquivo.
4. **Conta só existe na rede depois de receber SOL.** Criar a chave é só matemática local
   (`AccountNotFound` antes da transferência).
5. **Rede local:** é como subir um Postgres local. No genesis ela deu 500 mi de SOL pra
   carteira da CLI. Processed / Confirmed / Finalized = níveis de confirmação.
6. **Owner `111…111` = System Program**, dono de toda carteira comum. Só o owner tira SOL
   de uma conta, e só com a assinatura do dono da carteira.
7. **Transação:** montar → assinar → enviar ao RPC → a rede confere e executa → registra.
   A signature é o "id" (igual ao hash na TRON/BSC).
8. **Lendo a transação:** slot; recent blockhash (validade de ~1 min, contra replay);
   contas com `s` (assinou), `w` (vai ser alterada), `x` (programa). Isso é uma
   **declaração da transação**, não uma permissão como no Linux. Instrução = programa +
   contas + dados. Taxa de 5000 lamports por assinatura. Compute units. Limite de 1232
   bytes por transação.
9. **Saldo `…499994993`:** erro de arredondamento de `float` na hora de *exibir*. A rede
   guarda em lamports (inteiro, exato): `solana balance --lamports`.
10. **"Not found" numa transação antiga:** a rede local apaga blocos antigos (o histórico),
    mas o estado (os saldos) continua. Na mainnet, arquivos permanentes guardam todo o
    histórico.

**A analogia que funciona:** `solana-test-validator` = o banco rodando; `solana` = o
`psql`; RPC URL = a `DATABASE_URL`; `id.json` = a credencial; conta = linha da tabela.

---

## Como o instrutor (Claude) deve conduzir

- **Explicar primeiro, depois mandar executar.** Ordem: o que vamos fazer → **pra que serve
  na memecoin** → o que acontece por dentro → o comando → o que a saída significa.
- **Não** ficar perguntando "bateu com a sua previsão?". Não é quiz.
- Ficar no caminho da memecoin. Nada de TypeScript, backend ou Rust sem pedido.
- Analogias do mundo de backend. Diagramas SVG em `img/` quando ajudarem.
- Nunca pedir nem aceitar seed phrase ou `id.json`. Só a pubkey.

## Armadilhas que já aconteceram

- **Terminal "congelado":** título da janela com "Selecionar" = texto selecionado pausa o
  programa → **Esc**.
- `cargo: command not found` → instalar o Rust pelo rustup (não pelo `apt`).
- `CC = None` / `CFLAGS = None` → instalar clang, llvm, cmake, protobuf-compiler.
- `solana-test-validator` ocupa a janela: **uma janela pra rede, outra pros comandos**.
- Airdrop na devnet: rate limit, e o faucet exige GitHub.

---

## Diário

| Data | PC | O que aconteceu |
|---|---|---|
| 30/11/2026 | PC 1 | Trilha criada. Instalação completa. Carteira A criada. Devnet bloqueada → rede local com 500 mi SOL. |
| 01/12/2026 | PC 1 | Ajuste no jeito de ensinar (explicar antes, sem quiz). Repositório no GitHub criado. |
| 02/12/2026 | PC 1 | Carteira B + primeira transferência + leitura da transação. Etapa 1 concluída. Objetivo esclarecido (**memecoin**) → trilha reorganizada em 7 etapas, arquivos renumerados. |
