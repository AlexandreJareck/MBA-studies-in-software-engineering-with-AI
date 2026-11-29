# Resultado — execução do harness do Balcão

Registro da execução do plano (`spec.md`, `tasks.md`, `review.md`, `handoff.md`) em 2026-11-29.

## Entrega

| Item | Valor |
|---|---|
| Fork público | https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado |
| Upstream (parent) | `devfullcycle/mba-ia-desafio-harness-legado` (base `e515681`) |
| Branch padrão | `main` |
| SHA remoto testado | `871174a3ebf6777efdeede962d88a61aa81f5e7d` |
| Clone de trabalho | WSL Ubuntu, `~/projects/mba-ia-desafio-harness-legado` (`origin` = fork, `upstream` = base) |
| Ambiente | WSL 2 Ubuntu, Docker 28.4.0, Node.js 24.22.3 (LTS), npm 11.19.1 |

Comandos, na raiz do clone ou da worktree:

- subir: `npm run up`
- derrubar: `npm run down`
- gates: `npm run gates`

## Como foi feito

- **T00–T03:**
  - O fork foi criado pelo `gh`.
  - A linha de base subiu exatamente pelo README original. O `npm run seed` executado uma segunda vez falha com `Unique constraint failed (email)`, e o `npm install` reescreve os lockfiles. Os testes unitários passaram 33/33 e a caixa-preta 51/51.
  - As discrepâncias do `CLAUDE.md` estão registradas no `docs/diagnostico.md` do fork.
- **T10–T14, agente de gates e integração:**
  - O orquestrador `scripts/gates.mjs` usa `tsc`, ESLint, Vitest, dependency-cruiser (com `tsPreCompilationDeps`) e Knip.
  - A primeira rodada no legado acusou 68 violações.
  - Com a linha de base ainda vermelha, o kit oficial barrou 19/19 e os exemplos R1/R2 barraram 3/3.
  - Também passaram 28 variações próprias, como `import type`, subpath e `import()` do `openai`, ciclo de três arquivos, `process['env']`, dependência só no `package.json` e falha de ferramenta.
- **T20–T23, agente de refatoração** (worktree `harness/refactor`, 7 commits):
  - G1–G10, R1 e R2 ficaram verdes sem supressão.
  - Os testes unitários passam 33/33 sem banco e a caixa-preta 51/51.
  - Uma comparação de cerca de 30 respostas HTTP, antes e depois, não mostrou mudança.
- **T30–T33, agente de ambiente** (worktree `harness/env`, 7 commits):
  - `up` e `down` em Node puro, com identidade por caminho canônico e portas sob trava global com registro.
  - Cada cópia tem um projeto Compose por cópia, anexos em `.balcao/uploads` e um grupo de processos por serviço.
  - A seed é idempotente.
- **T40–T43:**
  - O hook `.githooks/pre-commit` é ativado pelo `up`.
  - O `AGENTS.md` tem 50 linhas e o `CLAUDE.md` aponta para ele.
  - O README foi reescrito e o `docs/incidentes.md` registra os incidentes.
- **T50–T52:**
  - Integração na `main` e push.
  - Clone anônimo novo da URL publicada e fluxo do avaliador completo, sem nenhuma correção depois do push.

## Evidências do fluxo do avaliador (clone novo de `871174a`)

| Passo | Resultado |
|---|---|
| 1 | Clone sem `.env` nem `node_modules`. O `up` deu rc=0: API `:4077`, front `:5250`, banco `:5509` (projeto `balcao-copia-a-3e17d199`), anexos `copia-a/.balcao/uploads`. O segundo `up` deu rc=0 com os mesmos pids ("já estava rodando"). `core.hooksPath=.githooks` |
| 2 | `git worktree add ../copia-b` e `up`: API `:4022`, front `:5195`, banco `:5454` (projeto `balcao-copia-b-1135a566`), anexos `copia-b/.balcao/uploads` |
| 3 | No navegador, login do cliente nos dois fronts. "Fatura em dobro, urgente" passou a "Financeiro / prioridade Urgente" em menos de 6 s. A lista da copia-b não mostra o chamado, e o chamado aberto na copia-b foi triado. O `.txt` (35 B) ficou só nos anexos da copia-a; a API da copia-b dá 404 para o chamado da copia-a. Nenhum erro de console |
| 4 | Caixa-preta do upstream (`e515681`): 51/51 contra a copia-a e 51/51 contra a copia-b |
| 5 | `npm run gates` verde; kit oficial com linha de base verde, 19/19 barradas e `git status` limpo |
| 6 | `harness/regras-proprias/verificar.sh`: 3/3 barradas (R1 na API, R1 no front, R2) |
| 7 | Hook: o commit com erro de tipo foi bloqueado (`G1 ... TS2322`) e o com variável sem uso também (`G2 ... no-unused-vars`). HEAD inalterado e status limpo |
| 8 | `git grep` de supressões: nada. Nenhum arquivo de `src/` excluído das ferramentas |
| 9 | `down` na copia-b: `/api/health` da copia-a responde 200 e não sobra nenhum processo da copia-b. O segundo `down` deu rc=0 e o novo `up` também |
| 10 | `wc -l AGENTS.md` = 50; `CLAUDE.md` aponta para o `AGENTS.md`; os caminhos citados existem; `git show --stat` dos hashes mostra mudanças no harness |
| 11 | Todas as pastas e entradas fixas presentes |

## Incidentes registrados (`docs/incidentes.md` do fork)

| Commit | Agente | Erro | Mudança no harness |
|---|---|---|---|
| `fdb908e` | gates/integração | A R1 não pegava `postgresql://user:senha@localhost` | A regex da R1 passou a aceitar credenciais |
| `b26c997` (+ `c2d2538`) | ambiente | Subida concorrente não reconheceu os próprios processos e duplicou API, worker e front | Identidade pelo `starttime` de `/proc` e `ps -ww` |
| `ee88366` | refatoração | Caixa-preta 0/51 com a API na porta 4190 ("bad port" do fetch) | O alocador nunca escolhe portas bloqueadas pelo fetch ou pelo navegador |

## Pendências e limitações

- **Node 26 (LTS mais recente) não testado.** No WSL ele falha com `libatomic.so.1: cannot open shared object file`. Depois do pedido de instalação, a verificação de 2026-11-29 ainda mostrou o `libatomic1` ausente (`dpkg-query: no packages found`). A validação toda usou Node 24 LTS.
- **Identidade do Git no WSL não configurada** (`~/.gitconfig` não existe). O teste do hook usou uma identidade local temporária no clone de teste; sem identidade, o `git commit` falha antes do hook (rc=128).
- **macOS não testado.** Os caminhos alternativos do `ps` (sem `/proc`) só foram escritos.
- **Anexo do passo 3.** O painel do navegador não abre seletor de arquivo, então o envio do `.txt` foi feito pela mesma requisição multipart que o front usa. A exibição do anexo no front foi conferida no navegador.
