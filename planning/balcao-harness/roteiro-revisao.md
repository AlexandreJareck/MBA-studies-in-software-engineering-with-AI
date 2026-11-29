# Roteiro de revisão — harness do Balcão

Roteiro para você revisar a entrega com as próprias mãos e, em paralelo, conferir o relatório do agente revisor (`prompt-revisao-e2e.md`). A autoridade é o `ENUNCIADO.md` do repositório base; este roteiro só organiza a verificação.

## Alvo

| Item | Valor |
|---|---|
| Fork | https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado |
| SHA revisado | `871174a3ebf6777efdeede962d88a61aa81f5e7d` (`main`) |
| Base oficial | https://github.com/devfullcycle/mba-ia-desafio-harness-legado, commit `e515681` |
| Intervalo | `git diff e515681..871174a` (78 arquivos, +5771 / −1096) |
| Ambiente | WSL Ubuntu, Docker, Node 24 LTS (o Node 26 depende do `libatomic1`) |

## Como dividir o trabalho

| Quem | Faz | Duração aproximada |
|---|---|---|
| Você | Fases 1, 3 e 6: entender, ler o diff por área e decidir | 2 a 3 h |
| Você (opcional) | Fase 2: o fluxo do avaliador, rápido, para sentir a entrega | 40 min |
| Agente revisor | Tudo de ponta a ponta, inclusive as variantes de violação e os casos de borda | algumas horas |
| Você | Fase 6: confrontar o relatório do agente com a sua leitura | 30 min |

Dispare o agente primeiro, porque ele demora, e faça as suas fases enquanto ele roda. Use pastas diferentes: o agente trabalha na pasta de rascunho dele, e você em `~/revisao-balcao`.

## Fase 1 — Orientação (15 min)

1. Leia no `ENUNCIADO.md` as seções "Requisitos", "O que não pode mudar", "Critérios de aceite" e "Fluxo do avaliador".
2. Percorra os commits na ordem:

   ```bash
   git log --oneline --reverse e515681..871174a
   ```

   | Bloco | Commits | O que olhar |
   |---|---|---|
   | Gates | `061bcdd`, `fdb908e` | `scripts/gates.mjs` e as configurações das ferramentas |
   | Docs iniciais | `0f301ed` | `docs/diagnostico.md`, `docs/gates.md`, `docs/regras-proprias.md` |
   | Ambiente | `42df92f` a `42d0e03`, `c2d2538`, `b26c997`, `3495019`, `ee88366` | `scripts/harness/`, seed, Compose |
   | Refatoração | `dc7862e` a `ef5d2c1` | `api/src/`, `web/src/` |
   | Integração | `af36600`, `8e8a2af`, `1cde674` | merges sem conflito escondido |
   | Fechamento | `871174a` | `AGENTS.md`, README, `docs/incidentes.md` |

## Fase 2 — Fluxo do avaliador, versão curta (opcional, 40 min)

Faça numa pasta nova, nunca no clone de trabalho.

```bash
mkdir -p ~/revisao-balcao && cd ~/revisao-balcao
git clone https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado copia-a
cd copia-a && npm run up && npm run up        # a segunda subida termina sem erro
git worktree add ../copia-b && cd ../copia-b && npm run up
```

Nas duas cópias, confira:

- portas, banco e pasta de anexos diferentes;
- o login do cliente nos dois fronts;
- o chamado "Fatura em dobro, urgente" ficando "Financeiro / prioridade Urgente" em até 15 s.

Depois rode a caixa-preta da base contra as duas APIs e o teste do hook (passo 7). Para o hook, a sua identidade do Git precisa estar configurada; senão o `git commit` falha com rc=128 antes de o hook rodar.

Para limpar: `npm run down` nas duas cópias, depois `docker compose -p <projeto> down -v` nos projetos que a subida informou, e por fim `rm -rf ~/revisao-balcao`.

## Fase 3 — Leitura do código por área

Para cada área, responda às perguntas e anote cada achado com `arquivo:linha`.

### 3.1 Gates — `scripts/gates.mjs`, `eslint.config.mjs`, `.dependency-cruiser.cjs`, `api/knip.json`, `web/knip.json`

- [ ] As ferramentas rodam todas, e nenhuma falha interrompe as outras (`Promise.all` ou um equivalente, sem `process.exit` no meio)?
- [ ] O código de saída é diferente de zero quando há violação **ou** quando uma ferramenta quebra (`ERRO-FERRAMENTA`)?
- [ ] Cada linha final traz o ID e o arquivo, e, na G10 de dependência, também o nome da dependência?
- [ ] G6 e G8 pegam imports só de tipo? O dependency-cruiser precisa de `tsPreCompilationDeps: true` para isso.
- [ ] A G5 cobre `process['env']`, a desestruturação, `globalThis.process.env` e `import.meta['env']`, e não só `process.env`?
- [ ] A G7 pega os subpaths `openai/...`, `import()` e `require()`?
- [ ] A G9 cobre `api/src` e `web/src`, inclusive ciclos só de tipo?
- [ ] A G10 olha arquivos, exports (inclusive de tipo) e dependências, nos dois pacotes?
- [ ] Algum `ignore`, `exclude`, `entry` ou `project` tira arquivo de `api/src` ou `web/src` da verificação? As únicas exceções aceitas são `config/` na G5 e na R1, e `repositories/prisma.ts` na R2.
- [ ] Alguma opção enfraquece uma regra sem avisar? Candidatos: o `argsIgnorePattern: '^_'` do `no-unused-vars` e o `noInlineConfig`.

### 3.2 Regras próprias — `harness/regras-proprias/`, `docs/regras-proprias.md`

- [ ] A R1 (URL local fixa fora de `config/`) e a R2 (`new PrismaClient` fora de `repositories/prisma.ts`) protegem algo real do Balcão?
- [ ] Cada regra tem motivação escrita e um exemplo versionado que faz os gates falharem?
- [ ] O exemplo fica fora de `api/src` e `web/src` e só é aplicado na hora do teste?

### 3.3 Ambiente — `scripts/harness/up.mjs`, `down.mjs`, `lib/core.mjs`, `docker-compose.yml`, `api/prisma/seed.ts`

- [ ] A identidade da cópia sai do caminho canônico, de modo que duas pastas com o mesmo nome e pais diferentes não colidem?
- [ ] A alocação de portas é atômica entre duas subidas simultâneas? Veja a trava e o tratamento da trava velha.
- [ ] O `down` só sinaliza processos que a própria cópia iniciou, mesmo com PID reaproveitado? Veja o `starttime` do `/proc`.
- [ ] O `down` derruba o grupo de processos inteiro, sem deixar filhos `tsx` órfãos?
- [ ] O `down` preserva os dados, isto é, não usa `-v`?
- [ ] O CORS da API e a URL da API no front acompanham a porta alocada?
- [ ] A seed é idempotente: não duplica, não reverte a triagem, não troca senha e roda numa transação?
- [ ] Há suposição só de Linux ou de GNU que quebre no macOS? Exemplos: `/proc`, `ps -o`, `readlink -f`, `sed -i`, `ss`.

### 3.4 Refatoração — `api/src/`, `web/src/`

- [ ] `main.ts` e `triage-worker.ts` são as únicas raízes de composição?
- [ ] Os serviços dependem só de domínio, DTOs e interfaces, sem nenhum `Request`, `Response`, `multer` ou status HTTP?
- [ ] O mapeamento de erros continua igual: `AppError`, o 422 do Multer, o 400 de JSON inválido, o 404 de rota e o 500?
- [ ] As respostas continuam iguais em status, código de erro, mensagem, datas e cabeçalhos de download? Compare as rotas com `git diff e515681..871174a -- api/src/http`.
- [ ] Os testes unitários continuam testando o mesmo? Nenhuma asserção pode ter sido afrouxada ao tirar os `any`.
- [ ] O modo `openai` ainda compila?
- [ ] O front lê `import.meta.env` só em `web/src/config/`?

Decida também os cinco pontos de comportamento que o agente de refatoração levantou. A lista está em `en/code-review.md`, Parte C.

### 3.5 Hook — `.githooks/pre-commit`

- [ ] Ele roda tipo e lint, e a própria configuração mostra isso?
- [ ] Ele é ativado pelo `up` (`core.hooksPath`), sem passo extra?
- [ ] Ele verifica a árvore de trabalho, e não o que está no stage? Isso importa: arquivo não adicionado pode bloquear ou liberar um commit indevidamente.
- [ ] Ele funciona dentro de uma worktree?

### 3.6 Documentação e incidentes

- [ ] O `AGENTS.md` tem no máximo 60 linhas, e cada comando e caminho que ele cita existe?
- [ ] O `CLAUDE.md` aponta para o `AGENTS.md`?
- [ ] O README tem as cinco seções do Entregável: como rodar, contas, gates, decisões e link de incidentes?
- [ ] Para cada incidente, `git show --stat <hash>` mostra um commit da `main` que mexe no harness?
- [ ] A mudança de cada incidente impede de fato a repetição do erro, e a história contada bate com o diff?

## Fase 4 — Testes adversariais rápidos (opcional)

Na `copia-a`, plante um arquivo novo por vez, rode `npm run gates`, confira a linha com o ID e o arquivo, e desfaça com `git clean -fd && git checkout .`.

| Regra | Arquivo plantado | Conteúdo |
|---|---|---|
| G4 | `api/src/http/x.ts` | `export type { TicketFilter } from '../repositories/ticket-repository'` |
| G5 | `web/src/pages/X.tsx` | `export const u = import.meta['env'].VITE_API_URL` |
| G6 | `api/src/services/x.ts` | `import type { Request } from 'express'; export type R = Request` |
| G7 | `api/src/services/y.ts` | `export const m = () => import('openai/resources')` |
| R1 | `api/src/services/z.ts` | `export const u = 'http://[::1]:4000'` |

## Fase 5 — Confronto com o relatório do agente

- Para cada critério de aceite, compare o veredito do agente com a sua leitura.
- Se o agente apontar um achado sem comando nem saída, peça a reprodução.
- Se ele disser "passou" onde você viu um problema, reproduza o problema e mostre o resultado.

## Fase 6 — Decisão

Preencha a matriz e decida:

- **aprovado**: tudo passa, e só restam achados menores;
- **aprovado com ressalvas**: um achado relevante que não derruba nenhum critério;
- **reprovado**: qualquer critério dos passos 1 a 9 falha.

| # | Critério de aceite | Você | Agente | Evidência |
|---|---|---|---|---|
| A1 | Subida num clone limpo, sem outro passo, informando endereços, banco e anexos | | | |
| A2 | Subida repetida funciona, e as contas continuam entrando | | | |
| A3 | Duas worktrees isoladas: login nas duas, chamados separados, triagem própria | | | |
| A4 | Derrubar uma cópia não afeta a outra | | | |
| A5 | Caixa-preta da base passa nas duas cópias, sem chave | | | |
| G-a | Gates passam na `main` | | | |
| G-b | Violações novas de G1 a G10 são barradas com ID e arquivo | | | |
| G-c | Os gates rodam tudo antes de sair | | | |
| G-d | Nenhuma supressão e nenhuma exclusão indevida | | | |
| G-e | Pelo menos duas regras próprias, com motivação e exemplo versionado | | | |
| G-f | O hook bloqueia erro de tipo e variável sem uso num clone novo | | | |
| D1 | `AGENTS.md` com no máximo 60 linhas e todo o conteúdo exigido | | | |
| D2 | `CLAUDE.md` aponta para o `AGENTS.md` | | | |
| D3 | Comandos e caminhos do `AGENTS.md` funcionam | | | |
| D4 | Três incidentes ou mais, com hashes reais que mexem no harness | | | |
| D5 | O README tem as seções do Entregável | | | |
| D6 | As pastas e entradas fixas estão intactas | | | |
