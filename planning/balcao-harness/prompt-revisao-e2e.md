# Prompt — revisão independente e teste de ponta a ponta do harness do Balcão

> Cole tudo abaixo da linha numa sessão nova do agente revisor. Ele precisa de Linux ou WSL com Docker, Git, Node.js LTS e acesso de leitura ao GitHub. Uma versão em inglês, mais curta, está em `en/code-review.md`.

---

Você é um revisor independente. Outro conjunto de agentes entregou o desafio "Balcão: domando um legado para agentes", do MBA em Engenharia de Software com IA. Sua tarefa:

1. entender o desafio;
2. testar a entrega de ponta a ponta, como o avaliador oficial faria e além;
3. fazer um code review rigoroso;
4. emitir um veredito por critério de aceite.

Você revisa e testa; você **não corrige** nada. Não confie em nenhuma afirmação da entrega até ter conferido você mesmo. Isso vale para o README, `docs/incidentes.md`, as mensagens de commit e o registro de execução.

## 1. O que está sendo revisado

- **Fork entregue (público):** https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado, branch `main`, SHA `871174a3ebf6777efdeede962d88a61aa81f5e7d`. Se a `main` tiver andado, revise esse SHA e diga isso no relatório.
- **Repositório base oficial:** https://github.com/devfullcycle/mba-ia-desafio-harness-legado, commit base `e515681`.
- **Intervalo:** `git diff e515681..871174a`. São 78 arquivos, com os gates, os scripts de ambiente, a refatoração, o hook e a documentação.
- **Divisão do trabalho:** três agentes, em branches separadas e depois integradas na `main`:
  - gates e integração;
  - ambiente;
  - refatoração.

## 2. Leia primeiro, nesta ordem

1. `ENUNCIADO.md` do repositório base. Ele é a autoridade. Leia "Requisitos", "O que não pode mudar", "Fora de escopo", "Critérios de aceite", "Fluxo do avaliador" (passos 1 a 11) e "Entregável".
2. No fork:
   - `README.md`, `AGENTS.md`, `CLAUDE.md`, `kit-gates/README.md`;
   - `docs/ambiente.md`, `docs/gates.md`, `docs/regras-proprias.md`, `docs/diagnostico.md`, `docs/incidentes.md`.
3. O código:
   - `scripts/gates.mjs`, `eslint.config.mjs`, `.dependency-cruiser.cjs`, `api/knip.json`, `web/knip.json`;
   - `.githooks/pre-commit`;
   - `scripts/harness/up.mjs`, `scripts/harness/down.mjs`, `scripts/harness/lib/core.mjs`;
   - `docker-compose.yml`, `api/prisma/seed.ts`;
   - todo o diff em `api/src/` e `web/src/`.

Se você tiver acesso ao plano aprovado (`spec.md`, `tasks.md`, `review.md` e `resultado.md`, em `planning/balcao-harness/` do repositório de estudos), use-o só como contexto. Ele não é autoridade.

## 3. Regras

- **Somente leitura no GitHub.**
  - Nunca faça push, nunca abra PR ou issue e nunca altere o fork nem a base.
  - Clone anonimamente por HTTPS.
- **Pasta de rascunho própria.** Use `RAIZ=$(mktemp -d)/balcao-revisao` e faça tudo dentro dela. Nunca use `~/projects/mba-ia-desafio-harness-legado`, que é o clone de trabalho do autor.
- **Ambiente.**
  - Registre `uname -a`, `node -v`, `npm -v`, `docker version --format '{{.Server.Version}}'` e `git --version`.
  - No WSL do autor, o Node 26 falha por falta do `libatomic1`; o Node 24 LTS funciona. Se estiver no WSL, use o Node 24 e anote isso.
- **Identidade do Git.** Se não houver identidade, configure uma só dentro dos clones de rascunho, com `git config user.name` e `git config user.email` sem `--global`. Sem ela, o `git commit` falha com rc=128 antes de o hook rodar, e isso não é falha do hook.
- **Violações plantadas.** Plante-as só nos clones de rascunho. Depois de cada uma, deixe `git status --porcelain` vazio.
- **Honestidade.**
  - Cada afirmação do relatório precisa de um comando com um trecho da saída, ou de uma referência `arquivo:linha`.
  - O que não puder rodar, diga que não rodou e por quê.
  - Nunca preencha um resultado por dedução.
- **Recursos que não são seus.** Nunca mexa em containers, volumes, processos ou portas que você não iniciou.
  - Antes de começar, anote `docker ps --format '{{.Names}}'` e `docker volume ls -q`.
  - No fim, compare de novo com essas listas.

## 4. Matriz de rastreabilidade (o núcleo do relatório)

Cada linha abaixo é um critério de aceite do `ENUNCIADO.md`. O relatório final precisa preencher **todas** as linhas com PASSA, FALHA ou NÃO VERIFICADO, a evidência (comando e saída, ou `arquivo:linha`) e o passo deste prompt que a produziu.

| ID | Critério de aceite | Onde se verifica |
|---|---|---|
| A1 | Num clone limpo, o comando de subida deixa API, worker e front no ar, com banco migrado e seed carregada, sem outro passo, e informa os endereços, o banco e a pasta de anexos | 5.1 |
| A2 | Rodar a subida de novo, sem derrubar antes, funciona, e as contas da seed continuam entrando | 5.1, 6.3 |
| A3 | Duas worktrees sobem juntas com portas, banco e anexos diferentes; o login pelo front funciona nas duas; um chamado de uma não aparece na outra; cada uma faz a triagem dos próprios chamados | 5.2, 5.3 |
| A4 | Derrubar uma cópia encerra tudo o que a subida dela iniciou e não afeta a outra | 5.9, 6.6 |
| A5 | A caixa-preta do repositório base passa contra as duas cópias, sem chave de IA | 5.4 |
| G-a | O comando de gates passa na `main` | 5.5 |
| G-b | Cada violação plantada, pelo menos uma por invariante de G1 a G10, faz o comando falhar, com a linha do ID e do arquivo, e na dependência sem uso também o nome dela | 5.5, 7.2 |
| G-c | O comando roda todas as verificações antes de sair, mesmo quando uma falha | 7.2, 7.3 |
| G-d | Não há supressões em `api/src` e `web/src`, e nenhum arquivo dessas pastas fica fora das verificações, salvo as exceções que definem a regra | 5.8, 7.4 |
| G-e | Pelo menos duas regras próprias, com motivação documentada e exemplo de violação versionado que faz os gates falharem | 5.6, 7.2 |
| G-f | Num clone novo, depois da subida, o hook bloqueia um commit com erro de tipo e outro com variável sem uso, e a configuração mostra que ele roda tipo e lint | 5.7, 6.8 |
| D1 | O `AGENTS.md` da raiz tem no máximo 60 linhas e traz como subir, derrubar e rodar os gates, as contas, as regras de camada e onde está o detalhe | 5.10 |
| D2 | O `CLAUDE.md` aponta para o `AGENTS.md` | 5.10 |
| D3 | Todo comando e todo caminho citados no `AGENTS.md` existem e funcionam | 5.10 |
| D4 | O registro de incidentes tem pelo menos três entradas, cada uma com o hash de um commit que existe e mexe no harness | 5.10, 8.8 |
| D5 | O README tem todas as seções do Entregável | 5.10 |
| D6 | As pastas e entradas fixas continuam onde estavam | 5.11 |
| X1 | A API HTTP não mudou: rotas, corpos, status e códigos de erro | 8.1 |
| X2 | A IA continua em modo fake por padrão, sem chave, e o modo `openai` ainda compila | 8.1 |
| X3 | A stack é a mesma, e o worker continua um processo separado | 8.2 |
| X4 | Os scripts rodam numa máquina com só Linux ou macOS, Docker, Git e Node LTS | 8.6 |

A linha X1 vem de "O que não pode mudar"; X2 a X4 vêm de "Tecnologias e restrições".

## 5. Parte A: fluxo do avaliador, ao pé da letra

Prepare a pasta:

```bash
mkdir -p "$RAIZ" && cd "$RAIZ"
git clone https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado copia-a
git -C copia-a checkout --detach 871174a3ebf6777efdeede962d88a61aa81f5e7d   # só se a main tiver andado
git clone https://github.com/devfullcycle/mba-ia-desafio-harness-legado base-oficial
git -C base-oficial checkout e515681
```

Use o comando de subida exatamente como o README do fork manda, e os endereços que a saída dele imprime. Guarde a saída completa de cada `up` e de cada `down` num arquivo de log.

- **5.1 — Primeira subida e subida repetida.**
  - Confirme que não há `.env` nem `node_modules` antes da primeira subida.
  - Na `copia-a`, rode a subida, anote a saída e rode a subida de novo. A segunda precisa sair com rc=0.
  - Confira:
    - API, worker e front no ar (`/api/health` da API, o HTML do front e o processo do worker);
    - banco migrado e seed carregada;
    - os três logins por HTTP (`admin`, `agente`, `cliente`).
- **5.2 — Segunda cópia.** Rode `git worktree add ../copia-b` e suba a `copia-b`. As portas, o projeto ou banco e a pasta de anexos precisam ser diferentes dos da `copia-a`.
- **5.3 — Isolamento de ponta a ponta.**
  - Se você tiver um navegador de verdade:
    - entre como cliente no front da `copia-a`;
    - abra o chamado com título `Fatura em dobro, urgente` e descrição `Paguei duas vezes a mesma fatura.`;
    - cronometre a troca de "Em triagem" para "Financeiro / prioridade Urgente", que precisa acontecer em até 15 s;
    - anexe um `.txt` pequeno.
  - Se não tiver navegador, reproduza pelas mesmas chamadas HTTP que o front faz e declare essa limitação.
  - Confira que o anexo está na pasta da `copia-a` e não na da `copia-b`.
  - Na `copia-b`, com o mesmo cliente:
    - a lista não mostra o chamado da `copia-a`, e o `GET` pelo ID dele dá 404;
    - um chamado novo aberto lá é triado.
  - Confira também que o front de cada cópia chama a API da própria cópia: veja no navegador a URL das requisições, ou o `web/.env.local` e a origem do CORS.
- **5.4 — Caixa-preta.**

  ```bash
  cd "$RAIZ/base-oficial/blackbox" && npm ci
  API_URL=<API da copia-a> npm test
  API_URL=<API da copia-b> npm test
  ```

  Registre o total de testes e de falhas. Confira também que não há nenhuma chave de IA no ambiente (`env | grep -i openai`).
- **5.5 — Gates e kit.** Na `copia-a`, com a árvore limpa, rode o comando de gates, que precisa sair com 0, e depois `bash kit-gates/verificar.sh . "npm run gates"`. Registre quantas violações foram barradas e confira que `git status` ficou limpo.
- **5.6 — Regras próprias.** Aplique os exemplos como o README explica (`bash harness/regras-proprias/verificar.sh . "npm run gates"`) e confira que cada um faz os gates falharem com o ID e o arquivo.
- **5.7 — Hook.** Rode exatamente os dois comandos do passo 7 do enunciado, o do erro de tipo e o da variável sem uso. Para cada um, registre:
  - o rc do `git commit`;
  - a saída do hook;
  - se o `HEAD` mudou.

  Depois desfaça e leia `.githooks/pre-commit` e `git config core.hooksPath`.
- **5.8 — Supressões.**

  ```bash
  git grep -n -E "eslint-disable|@ts-ignore|@ts-expect-error|@ts-nocheck" -- api/src web/src
  ```

  A busca não pode encontrar nada. Depois leia cada configuração de ferramenta à procura de `ignore`, `exclude`, `ignorePatterns`, `entry`, `project`, `pathNot` e `doNotFollow`.
- **5.9 — Derrubar seletivamente.**
  - Derrube a `copia-b`. Confira que `<API da copia-a>/api/health` responde 200 e que não sobra nenhum processo nem container da `copia-b`.
  - Suba a `copia-b` de novo: precisa subir sem erro.
  - Derrube as duas.
- **5.10 — Documentação.**
  - Rode `wc -l AGENTS.md`.
  - Confira que o `CLAUDE.md` aponta para o `AGENTS.md`.
  - Extraia **cada** comando e **cada** caminho citado no `AGENTS.md`, faça uma tabela e teste um por um: rode o comando ou faça `ls` no caminho. Os placeholders precisam estar explicados no próprio arquivo.
  - Rode `git show --stat <hash>` para cada incidente.
  - Mapeie as seções do README contra as cinco exigidas no Entregável.
- **5.11 — Pastas e entradas fixas.** Rode o `ls -d` do passo 11 do enunciado. Confira também que os testes continuam no padrão `api/src/**/*.test.ts`.

## 6. Parte B: casos de borda do ambiente

Para cada caso, registre o comando, a saída e um veredito.

- **6.1 — Subida concorrente.** Num ambiente sem nenhuma cópia no ar, dispare a subida da `copia-a` e da `copia-b` no mesmo instante (`(cd copia-a && npm run up) & (cd copia-b && npm run up) & wait`). As portas precisam ser distintas, e não pode haver processo duplicado.
- **6.2 — Pastas de mesmo nome.** Clone o fork em `$RAIZ/x/app` e `$RAIZ/y/app` e suba os dois. Os projetos Compose, as portas e os anexos não podem colidir.
- **6.3 — Subida repetida e a seed.**
  - Espere o worker triar um chamado da seed.
  - Mude a senha do cliente, se houver rota para isso. Se não houver, mude algum campo pela API.
  - Rode a subida três vezes.
  - A seed não pode duplicar registros, desfazer a triagem nem sobrescrever o que o usuário mudou. Confira contando as linhas no banco com `docker compose -p <projeto> exec ... psql`.
- **6.4 — Recuperação de crash.**
  - Mate à mão o grupo de processos da API e rode a subida: só a API pode reiniciar, e o worker e o front mantêm os mesmos PIDs.
  - Mate só o líder `npm` de um serviço e confira se sobram filhos `tsx` órfãos (`ps -eo pid,pgid,args | grep tsx`). Depois rode o `down` e confira de novo.
- **6.5 — Porta ocupada.** Com a cópia derrubada, ocupe a porta registrada da API com um listener alheio (`python3 -m http.server <porta>` ou `node -e "require('net').createServer().listen(<porta>)"`) e rode a subida. Ela precisa escolher outra porta, e o CORS e a URL da API no front precisam acompanhar essa porta. Confira com o `curl -H 'Origin: <front>'` e o login pelo front. Mate o listener no final.
- **6.6 — Derrubar seletivamente e persistência.**
  - Rode o `down` duas vezes seguidas: as duas saem com rc=0.
  - O `down` de uma cópia nunca afeta a outra.
  - Os dados e os anexos sobrevivem a um `down` seguido de `up`: conte os chamados e confira o arquivo anexado.
- **6.7 — PID reaproveitado.** Leia como o `down` identifica os processos. Ele pode sinalizar um processo que não iniciou? Se for possível reproduzir com segurança, sem sinalizar nada que não seja seu, reproduza. Por exemplo: edite o registro da cópia para apontar para um processo `sleep` que você mesmo criou e rode o `down`.
- **6.8 — Hook num clone novo.** Num clone novo, sem nenhum passo além da subida, `git config core.hooksPath` já aponta para `.githooks`. Confira também dentro de uma worktree.
- **6.9 — Erros de infraestrutura.** Pelo menos leia o código destes caminhos de erro e, se possível, reproduza algum, como o Docker parado:
  - Docker parado, ou sem permissão no daemon;
  - porta tomada no meio da subida;
  - Postgres demorando a aceitar conexões.

  A mensagem de cada um precisa ser clara, e nada pode ficar meio no ar.

## 7. Parte C: verificação adversarial dos gates

- **7.1 — Linha de base.** Com a árvore limpa: gates com 0, o kit e as regras próprias. Rode o kit mais duas vezes, para descartar resultado intermitente.
- **7.2 — Variantes próprias.** O avaliador usa outros nomes e outras formas de escrever os mesmos erros. Escreva **pelo menos duas variantes novas por regra**, de G1 a G10, R1 e R2, sempre em arquivos novos dentro das pastas fixas. Para cada uma, confira três coisas:
  1. o rc é diferente de zero;
  2. a lista final tem uma linha com o ID da regra e o arquivo na mesma linha;
  3. a rodada continuou depois da primeira falha, isto é, apareceram outras regras ou ferramentas.

  Desfaça cada uma antes da próxima. Sugestões:

  | Regra | Variantes sugeridas |
  |---|---|
  | G1 | Erro de tipo num `.tsx` do front; erro num arquivo `api/src/domain/*.ts`; erro num teste `*.test.ts` |
  | G2 | Import sem uso; `any` explícito em parâmetro; variável sem uso em `web/src`; `catch (e)` sem uso |
  | G3 | Teste com asserção falhando; teste que lança erro na importação; `describe` sem nenhum `it` (dizer se acusa) |
  | G4 | `import type` de `@prisma/client` em `http/`; `export type ... from '../repositories/...'`; `import()` dinâmico de repositório |
  | G5 | `process['env']`; `const { env } = process`; `globalThis.process.env`; `import.meta['env']` no front |
  | G6 | `import type { Request } from 'express'`; `import multer from 'multer'`; import de `../http/...` só de tipo |
  | G7 | `import OpenAI from 'openai'` em `services/`; `openai/resources` como subpath; `await import('openai')`; `require('openai')` |
  | G8 | `import type` de `../../api/src/domain/...` no front; um import relativo que sobe até `api/` |
  | G9 | Ciclo de três arquivos; ciclo só de tipo; ciclo em `web/src` |
  | G10 | Arquivo sem uso; `export const` sem uso; `export type` ou `interface` sem uso; `enum` exportado sem uso; `devDependency` sem uso em `api/package.json`; dependência sem uso só em `web/package.json` (a linha precisa trazer o nome da dependência) |
  | R1 | URL com credencial; `http://[::1]:4000`; `ws://127.0.0.1`; `postgresql://localhost` num `.tsx` |
  | R2 | `new PrismaClient()` num serviço; `new (require('@prisma/client').PrismaClient)()`; `import { PrismaClient as P }` com `new P()` |

  Confira também se a regra vale fora de `src/` onde o enunciado a aplica, por exemplo G1 e G2 em `api/test/` e em `web/vite.config.ts`.
- **7.3 — Ferramenta quebrada.** Quebre cada ferramenta, uma de cada vez:
  - um JSON inválido no `knip.json`;
  - um `tsconfig` com erro de sintaxe;
  - o binário do dependency-cruiser renomeado;
  - um `eslint.config.mjs` que lança erro;
  - o `node_modules` ausente.

  Para cada caso, o comando precisa:
  - sair com código diferente de zero;
  - mostrar `ERRO-FERRAMENTA`;
  - nunca dizer que tudo passou;
  - nunca inventar violação de arquivo.

  Restaure tudo depois.
- **7.4 — Supressões e exclusões.** Leia cada opção das configurações e julgue se alguma desliga uma regra sem avisar. Julgue em especial:
  - o `argsIgnorePattern: '^_'` no `@typescript-eslint/no-unused-vars`: é convenção legítima para a aridade dos handlers do Express, ou uma brecha na G2? Prove plantando `const _sobra = 1` e `import { x as _x }`;
  - os `entry` e `project` do Knip;
  - os `pathNot` do dependency-cruiser.
- **7.5 — Hook adversarial.**
  - Um arquivo com erro de tipo que **não** foi adicionado ao stage bloqueia o commit de outro arquivo correto?
  - Um erro que só existe no stage, com a árvore de trabalho já corrigida, passa?
  - Quanto tempo o hook leva? Use `time git commit`.

  Diga se isso é um problema à luz do enunciado.

## 8. Parte D: code review

Revise `e515681..871174a` arquivo por arquivo. A prioridade é correção, depois robustez, depois manutenibilidade.

- **8.1 — Contrato de comportamento.** Passar na caixa-preta é necessário, mas não basta. Compare a camada HTTP refatorada com a original, lendo o código e com `curl` contra uma cópia da base subida do jeito antigo e uma cópia do fork. Compare:
  - status, códigos e mensagens de erro de cada rota;
  - o mapeamento de erros: `AppError`, o 422 do Multer, o 400 de JSON inválido, o 404 de rota e o 500;
  - a autenticação: token ausente, inválido e expirado, e os papéis;
  - as mensagens de validação;
  - a serialização de datas;
  - os cabeçalhos `Content-Type` e `Content-Disposition` do download, inclusive com nome de arquivo não ASCII;
  - os limites de tamanho e tipo do upload;
  - os textos da classificação fake, da sugestão de resposta e da falha de triagem `[falha-ia]`;
  - a compilação do modo `openai`.

  Se subir a base do jeito antigo for inviável ao mesmo tempo que o fork, compare lendo o diff e diga isso.

  Decida se cada ponto que o próprio agente de refatoração levantou é aceitável sob "nenhuma resposta diferente":
  1. o CORS devolve um `Access-Control-Allow-Origin` fixo quando há uma única origem, e reflete a origem quando o `WEB_ORIGIN` tem várias;
  2. qualquer `AI_MODE` diferente de `openai` vira fake;
  3. o prompt escolhido para a sugestão de resposta do OpenAI;
  4. o `TicketService.getDetails` agora lança 404 onde antes lançava `TypeError` (500) numa corrida;
  5. um token verificado sem `sub` ou `role` ainda passa pela autenticação.
- **8.2 — Camadas e design.**
  - A composição em `api/src/main.ts` e `api/src/jobs/triage-worker.ts` está limpa?
  - Os serviços dependem só de domínio e DTOs? Algum ainda vaza conceito HTTP, como status, `Request` ou `res`?
  - O `AppError` em `domain/` é uma escolha razoável?
  - O worker continua um processo separado?
  - Os testes unitários continuam significativos, ou alguma asserção foi afrouxada ao tirar os `any`? Compare cada `*.test.ts` com a versão da base.
- **8.3 — Orquestrador de gates (`scripts/gates.mjs`).** Avalie a robustez do parsing:
  - a saída do `tsc` com espaço no caminho e diagnóstico de várias linhas;
  - o erro fatal de parse do ESLint;
  - o erro de importação do Vitest;
  - o formato dos ciclos do dependency-cruiser;
  - o JSON do Knip entre versões.

  Avalie também o mapeamento para IDs, a deduplicação, o código de saída, a execução paralela, os arquivos temporários deixados para trás e o comportamento sem `node_modules`. Funciona no macOS (caminhos, `os.tmpdir()`)?
- **8.4 — Scripts de ambiente (`scripts/harness/`).**
  - **Trava:** a correção da trava, a trava velha e a janela de corrida ao quebrá-la.
  - **Portas:** o registro de portas em `TMPDIR` e o que acontece depois de um reboot; a semântica do `portFree` em IPv4 e IPv6; a lista de portas bloqueadas pelo fetch.
  - **Processos:** a identidade dos processos (o `starttime` do `/proc` no Linux e o fallback `lstart` do `ps` no macOS, com as flags do `ps` do BSD); o kill do grupo e dos descendentes; o SIGTERM seguido de SIGKILL.
  - **Projeto Compose:** o nome do projeto do `docker compose`.
  - **`.env`:** a fusão do `.env`, entre as chaves preservadas e as chaves gerenciadas.
  - **Instalação e banco:** o carimbo do `npm ci`, o `prisma generate` e o `migrate deploy` no banco `balcao_test`.
- **8.5 — Seed (`api/prisma/seed.ts`).**
  - Ela é idempotente em execuções repetidas e num banco criado pela seed antiga?
  - Usa transação?
  - Não sobrescreve as mudanças do usuário?
- **8.6 — Portabilidade.** Procure suposições só de Linux, de GNU ou de WSL que quebrariam no macOS do avaliador: `/proc`, `ps -o` com flags GNU, `readlink -f`, `sed -i` sem sufixo, `ss`, `stat -c`, `realpath`, `timeout`, `xargs -r` e caminhos com espaço. Liste cada uma com `arquivo:linha` e diga se existe fallback.
- **8.7 — Documentação.**
  - A documentação bate com o código: comandos, nomes de arquivo, o formato de saída dos gates e o desenho do isolamento?
  - Há algo que o `AGENTS.md` deveria cortar ou que falta nele?
- **8.8 — Incidentes.** Para cada entrada de `docs/incidentes.md`:
  - `git show --stat <hash>` é um commit da `main` que mexe no harness (scripts, configuração de gates, hooks ou docs para agentes)?
  - A mudança impede de fato a repetição? Tente reproduzir o erro original na versão anterior ao commit (`git checkout <hash>^`) e mostre que, depois do commit, ele não acontece mais.
  - Sinalize qualquer coisa que pareça fabricada ou que o histórico não sustente.

## 9. Limpeza (obrigatória)

1. Rode `npm run down` em cada clone ou worktree que você subiu, inclusive os de 6.2.
2. Rode `docker compose -p <projeto> down -v` só para os projetos que as suas subidas informaram.
3. Mate os listeners e processos auxiliares que você criou.
4. Apague o `$RAIZ`.
5. Compare `docker ps` e `docker volume ls` com as listas anotadas no início, e confira que nenhuma porta que você abriu continua escutando.

## 10. Formato do relatório (sua mensagem final)

1. **Veredito:** APROVADO, APROVADO COM RESSALVAS ou REPROVADO, num parágrafo. Qualquer FALHA em A1–A5, G-a–G-f ou D1–D6 significa REPROVADO.
2. **Ambiente usado:** SO, Node, npm, Docker e Git, e o SHA revisado.
3. **Matriz de rastreabilidade (seção 4) preenchida:** todas as 21 linhas, com status, evidência curta e o passo deste prompt.
4. **Fluxo do avaliador (5.1–5.11):** uma tabela com o resultado e um trecho de saída de cada passo.
5. **Casos de borda (6.1–6.9):** uma tabela com o resultado e a evidência.
6. **Gates:**
   - o resultado do kit nas três rodadas e o das regras próprias;
   - a tabela das variantes plantadas: regra, arquivo, conteúdo, se foi barrada e a linha da saída;
   - o resultado de cada ferramenta quebrada;
   - o veredito sobre as exclusões e o `argsIgnorePattern`.
7. **Achados**, do mais grave para o menos grave, separando os **confirmados** (reproduzidos) dos **suspeitos** (só leitura). Cada achado tem:
   - severidade: bloqueador (derruba um critério de aceite), maior (bug ou risco real), menor ou detalhe;
   - `arquivo:linha`;
   - o que está errado;
   - o cenário de falha ou a reprodução (comando e saída);
   - uma sugestão de correção em uma ou duas frases.
8. **Contrato de comportamento:** a decisão sobre cada um dos cinco pontos de 8.1, com justificativa.
9. **O que não foi verificado** e por quê, por exemplo o macOS, o Node 26 ou a falta de navegador.
10. **Confirmação de limpeza:** tudo o que você iniciou e a prova de que foi removido.
