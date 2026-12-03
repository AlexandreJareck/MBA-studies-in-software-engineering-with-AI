# Resultado — execução do harness do Balcão

Registro da execução do plano (`spec.md`, `tasks.md`, `review.md`, `handoff.md`) em 2026-11-29, e da validação independente que veio depois, em 2026-11-30 (seção "Validação independente", no fim).

## Entrega

| Item | Valor |
|---|---|
| Fork público | https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado |
| Upstream (parent) | `devfullcycle/mba-ia-desafio-harness-legado` (base `e515681`) |
| Branch padrão | `main` |
| SHA final da `main` | `8227d77` (depois da validação independente) |
| SHA da primeira entrega | `871174a3ebf6777efdeede962d88a61aa81f5e7d` |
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
| `15d0e27` | gates/integração e ambiente | A revisão independente achou lacunas: G5 por `node:process`, `.js`/`.jsx` fora das ferramentas, G1 sem os arquivos de configuração, R2 por apelido, violações falsas com ferramenta quebrada, hook olhando o disco e não o stage, órfãos alheios encerrados | Seletores novos, `allowJs`/`checkJs`, pré-verificação de `node_modules` e tsconfigs, hook que recusava mudança fora do stage, órfãos só da própria cópia |
| `11a7525` | gates/integração | O conserto anterior trouxe falsos positivos na G5 e na R2, travou commits parciais válidos e deixou algumas extensões fora do G10 | Hook sobre uma cópia exata do stage (`git checkout-index`), G5 e R2 estreitadas, R1 com concatenação, Knip com todas as extensões |
| `4007c91` (+ `0f413d0`) | gates/integração | A G5 e a R2 estreitadas deixavam passar formas indiretas (`(0, process).env`, `Reflect.get`, `pc.PrismaClient`...), e o primeiro conserto acusava métodos e parâmetros chamados `process` | `process`/`import.meta` usados como valor, acesso ao construtor do `PrismaClient`, exceções para método, campo, parâmetro e `typeof` |

## Validação independente (2026-11-30)

Uma sessão separada, com contexto limpo e o roteiro de `prompt-revisao-e2e.md`, revisou a entrega como o avaliador faria e foi além: casos de borda do ambiente, variantes próprias de violação, ferramentas quebradas, hook adversarial e code review. Ela não corrigiu nada; cada rodada voltou com achados, que foram corrigidos no fork e conferidos de novo.

| Rodada | SHA | Matriz (21 itens) | Achados |
|---|---|---|---|
| 1 | `871174a` | 20 passa, 0 falha, 1 não verificado | 3 maiores (G5 por `node:process`, `.js`/`.jsx` fora das ferramentas, hook olhando o disco), 4 menores, detalhes |
| 2 | `0f3ee98` | 20 passa, 0 falha, 1 não verificado | Maiores resolvidos; 4 menores, 3 deles regressões das correções |
| 3 | `d4b01e3` | 20 passa, 0 falha, 1 não verificado | Tudo da rodada 2 resolvido; 2 menores (formas indiretas na G5 e na R2) |
| Curta | `8227d77` | — | Duas cópias, caixa-preta 51/51 nas duas, passo 3 no navegador, gates, kit e passo 7 certos |

O item não verificado em todas as rodadas é o X4 (scripts no macOS), por falta de máquina.

Depois da correção da rodada 3, o fluxo do avaliador (passos 1 a 11) foi refeito num clone anônimo novo da URL pública, em `4007c91`:

- as duas cópias com portas, bancos e anexos distintos;
- no navegador, "Fatura em dobro, urgente" virou "Financeiro / prioridade Urgente" em 3,6 s, e o chamado aberto na `copia-b` foi triado em 3,6 s;
- o `.txt` foi anexado pelo campo de arquivo do front e ficou só nos anexos da `copia-a`;
- caixa-preta 51/51 nas duas cópias;
- gates verdes, kit 19/19 e regras próprias 3/3;
- o hook bloqueou os dois commits do passo 7;
- o grep de supressões não achou nada, e o `down` seletivo funcionou;
- `AGENTS.md` com 50 linhas.

Os commits `0f413d0` e `8227d77` vieram depois, da sessão de revisão, e ajustam só a G5 e os docs. Em `8227d77`, os gates seguem verdes e o kit 19/19, e a rodada curta da revisão passou.

Os relatórios completos estão no WSL, em `/home/alexa/.balcao-revisao/` (`relatorio-revisao-e2e.md`, `-r2.md`, `-r3.md`).

## Pendências e limitações

- **macOS não testado.** O caminho sem `/proc` (`ps -o lstart`, `lsof -d cwd`) e o `mktemp -d` do hook foram revisados só pelo código.
- **Node 26:** o `libatomic1` foi instalado em 2026-11-30. As rodadas 1 a 3 repetiram no Node 26.13.1 a subida, a caixa-preta, os gates e o hook, com o mesmo resultado do Node 24.
- **Identidade do Git no WSL:** configurada em 2026-11-30 (`~/.gitconfig`).
- **Passo 3 com o painel do navegador oculto.** Na validação final, o login, o chamado e o anexo foram acionados por script na própria página do front, preenchendo os campos e clicando nos botões, e não por cliques de mouse nem pelo seletor nativo de arquivos.
- **Detalhes aceitos como estão:**
  - um `scripts/gates.mjs` adulterado no próprio stage passa pelo hook (equivale a `--no-verify`);
  - a R1 não pega URL montada por `join` nem template com expressão;
  - o `AppError` em `domain/` carrega o status HTTP;
  - não foi possível reproduzir as "68 violações" do `docs/diagnostico.md`.
