# Spec — Harness do Balcão

## Objetivo e fonte

Instalar um harness no [repositório base do Balcão](https://github.com/devfullcycle/mba-ia-desafio-harness-legado) e entregar o resultado na `main` de um **fork público criado na conta GitHub do responsável**. A entrega é a URL desse fork, com todos os commits na `main` remota e o resultado reproduzível por qualquer pessoa que clone essa URL. O harness deve permitir que um agente suba uma cópia limpa, trabalhe em uma worktree isolada e prove que preservou o comportamento. O [enunciado oficial](https://github.com/devfullcycle/mba-ia-desafio-harness-legado/blob/main/ENUNCIADO.md) e a suíte `blackbox/` do repositório base são a referência final.

Esta spec define o contrato aprovado para implementação. Nomes exatos dos comandos e ferramentas serão fechados na implementação após o baseline, desde que a interface publicada no README, no AGENTS.md e no handoff seja única e consistente.

## Fora de escopo e contratos intocáveis

- Nenhuma feature, mudança de resposta HTTP, rota, corpo, status ou código de erro; não alterar o contrato observado pela suíte caixa-preta oficial.
- Manter contas e senhas da seed, IA fake sem chave por padrão, worker em processo separado, Express, Prisma, Postgres, React e Vite.
- Manter `api/src/main.ts`, `api/src/config/`, `api/src/domain/`, `api/src/http/`, `api/src/services/`, `api/src/repositories/`, `api/src/integrations/`, `api/src/jobs/triage-worker.ts`, `web/src/`, `web/src/main.tsx` e testes `api/src/**/*.test.ts`.
- Sem CI, deploy, ambiente de aplicação remoto ou escopo de testes de integração. O fork público no GitHub é obrigatório como artefato de entrega.
- Execução no Linux/macOS com Docker, Git e Node.js LTS. No Windows, desenvolver pelo WSL.

## Diagnóstico confirmado no código base

- O README pede seis passos em três terminais; `CLAUDE.md` cita pastas e `npm run migrate` inexistentes e manda usar portas fixas.
- `docker-compose.yml` publica `5432`; API e Vite partem de `4000` e `5173`; CORS aceita só `http://localhost:5173`; cliente web tem fallback `http://localhost:4000`.
- `.env.example` e `attachment-service.ts` apontam para `/tmp/balcao/uploads`; duas cópias compartilham anexos se isso não mudar.
- `api/prisma/seed.ts` usa `create` para usuários e chamados; a segunda execução conflita ou duplica dados.
- `api/src/http/routes/attachments.ts` importa repositórios; `api/src/services/attachment-service.ts` conhece `Request`, `HttpError` e `process.env`. As regras G4, G5 e G6 exigem refatoração sem alteração do comportamento.

## Requisitos de ambiente

1. Um comando documentado na raiz instala dependências de modo reprodutível, configura a cópia, inicia Postgres, aplica migrations, gera Prisma Client se necessário, executa seed idempotente e inicia API, worker e front. Nenhum passo manual além dos pré-requisitos Docker, Git e Node.js LTS; a IA permanece fake.
2. A subida espera Postgres e API prontos, confirma worker e front vivos, informa URL da API e do front, identificador/endereço do banco e caminho absoluto dos anexos. Uma segunda chamada, sem parada prévia, termina com sucesso e mantém a seed e processos corretos.
3. Cada worktree tem portas API/front/Postgres livres e diferentes, identidade de Compose derivada do caminho canônico completo, volume ou banco, diretório de anexos e processos de API/worker/front próprios. CORS e URL do front apontam para a própria cópia. O estado gerado é ignorado pelo Git. A alocação de portas lida com colisões e concorrência, inclusive entre diretórios com o mesmo nome.
4. Um comando de parada idempotente encerra apenas recursos registrados daquela cópia, inclusive processos filhos/grupos iniciados por wrappers npm e o worker, verifica a identidade antes de sinalizar PIDs (que podem ter sido reutilizados) e preserva a outra. Uma subida parcialmente falha limpa apenas os recursos que iniciou ou deixa um estado recuperável pela próxima subida/parada. Não usar `kill -9` por porta nem `docker compose down -v` genérico como parada normal.
5. A seed usa identificadores estáveis e upsert/checagem transacional para preservar as três contas e os chamados de exemplo sem sobrescrever dados alterados por usuários, reverter tickets já triados ou duplicar registros a cada subida. Preservar a relação entre tickets, respostas e contas. Verificar contagens e login após segunda subida, além do comportamento observado pelo blackbox.

## Gates obrigatórios

Um único comando na raiz executa todas as verificações mesmo que alguma falhe. Ao fim, imprime uma linha por violação, `G<n> caminho` (em G10 de dependência, também o nome do pacote), e retorna código não zero se houver qualquer falha. Falha de ferramenta também falha o comando; não converter uma falha de execução em gates verdes. Ferramentas devem analisar todos os arquivos relevantes, inclusive novos arquivos não importados por uma entrada, imports de tipo e dependências adicionadas apenas ao `package.json`; sem supressões ou exclusões artificiais.

| ID | Contrato a detectar |
| --- | --- |
| G1 | Erros TypeScript em `api/` e `web/`. |
| G2 | Lint sem erros e warnings; detectar variável/import sem uso e `any` explícito em ambos. |
| G3 | Todos os unitários `api/src/**/*.test.ts` passam. |
| G4 | `api/src/http/` não importa `@prisma/client` nem `api/src/repositories/`. |
| G5 | `process.env` só em `api/src/config/`; `import.meta.env` só em `web/src/config/`. |
| G6 | `api/src/services/` não importa `express`, `multer` nem `api/src/http/`, mesmo `import type`. |
| G7 | Import do pacote `openai` só em `api/src/integrations/`. |
| G8 | `web/` não importa arquivos de `api/`, mesmo `import type`. |
| G9 | Não há ciclo de imports em `api/src/` nem `web/src/`. |
| G10 | Não há arquivos, exports (inclusive tipos) nem dependências declaradas sem uso em `api/` e `web/`. |

Ferramentas candidatas: `tsc`, ESLint, Vitest, um analisador de dependências/imports que inclua type-only, e Knip. A escolha final deve ser provada com `kit-gates/` e violações adicionais; nomes de arquivo ou padrões específicos do kit não podem ser codificados como atalhos. O orquestrador deve normalizar diagnósticos com ID e caminho; se uma ferramenta falhar sem identificar arquivo, registrar uma falha explícita de infraestrutura e retornar não zero, sem inventar violação de código. Conferir padrões de import relativos, aliases, importações de pacote/subpath, `import type`, exports de tipo e ciclos entre arquivos novos.

## Regras próprias propostas

| ID | Motivação | Violação versionada a provar |
| --- | --- | --- |
| R1 | Endereço literal no código volta a quebrar duas worktrees. | Inserir uma URL local fixa de API/front/banco fora dos módulos de configuração permitidos; o gate aponta arquivo e R1. |
| R2 | Instâncias avulsas do Prisma criam conexões e contornam o ponto único de acesso a dados; o worker atual tem uma delas. | Inserir `new PrismaClient()` fora do módulo de cliente de `repositories/` e da seed; o gate aponta arquivo e R2. |

Essas regras são propostas e serão ajustadas apenas se o baseline revelar falso positivo ou uma proteção mais relevante. Manter a motivação e o exemplo aplicável em arquivo versionado, fora de `api/src/` e `web/src/`.

## Hook e documentação

- Hook `pre-commit` versionado e ativado pela subida num clone novo. Ele executa os gates, cobrindo no mínimo tipos e lint; commit com erro de tipo ou variável sem uso é bloqueado.
- `AGENTS.md` da raiz com até 60 linhas, como índice: subir, parar, gates, credenciais, regras de camadas e links para detalhes. Todo comando/caminho citado deve existir.
- `CLAUDE.md` passa a apontar para `AGENTS.md`. README humano contém pré-requisitos, comandos, saídas da subida, contas, tabela G1–G10 e regras próprias com ferramentas e exemplos, decisões e link de incidentes.
- `docs/incidentes.md` registra pelo menos três erros reais de agentes usados na execução, o ajuste de harness feito em resposta e o hash de commit existente que o contém. Não criar incidentes fictícios na fase de planejamento.
- Exemplos R1/R2 devem incluir comando para aplicar, observar falha e desfazer, sem deixar o checkout sujo; o kit oficial também exige `git status` limpo no início e ao fim.

## Critérios de aceite

Reproduzir os passos 1–11 de "Fluxo do avaliador" em clone limpo e duas worktrees: subida repetida; login e triagem em ambas em até 15 segundos; isolamento de chamado/anexo/banco; blackbox **do base oficial** contra cada API; parada seletiva seguida de nova subida; gates verdes; kit de G1–G10 e exemplos R1/R2 vermelhos com IDs e arquivos; hook bloqueando tipo e lint; busca sem supressões; documentação e caminhos conferidos. Após ajuste de configuração de gate, repetir o kit. A validação final deve usar **clone novo da URL pública do fork já publicada**, sem `.env`, `node_modules` ou outros arquivos ignorados preexistentes. Rodar o kit em checkout limpo, após integrar e commitar a linha de base verde. Conferir que o fork tem upstream correto, visibilidade pública, branch padrão `main` e que o SHA testado é o SHA remoto entregue.
