# Revisão de cobertura — 29/11/2026

## Escopo da revisão

Comparei o texto fornecido pelo usuário com `spec.md`, `tasks.md` e `handoff.md`, e conferi o [README do upstream](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2/blob/main/README.md), `evals/golden.jsonl`, `compose.yaml` e os módulos `main.py`, `cache.py`, `knowledge.py`, `prompt.py`, `telemetry.py`, `db.py`, `llm.py` e `hr.py` por leitura. Esta revisão valida **cobertura do planejamento**, não execução da aplicação. Nenhum resultado de incidente, baseline, trace, CI ou fork foi produzido nesta etapa.

## Matriz de rastreabilidade

| Bloco do desafio | Cobertura no plano | Verificação que encerrará o bloco |
| --- | --- | --- |
| Fork público, `main`, tag remota `v1-baseline` com `app/` original | `spec.md` § Sequência; T00, T23, T60 | Parent, visibilidade, refs/SHA remotos e diff de `app/` contra upstream. |
| 1. Seis diagnósticos antes da correção | T10–T16; `spec.md` § Sequência | Seis arquivos `docs/incidents/` com comando, observação, `origin`, causa no código, ADR e IDs. |
| 2. Golden, regressões, ataques e baseline real | `spec.md` § Avaliação; T20–T23 | Golden original verde em ordem limpa; incidentes e quatro ataques `FAIL` observável, sem `ERROR`; JSON versionado na tag. |
| 3. Collector, spans e atribuição | `spec.md` § Arquitetura; T30–T33 | Compose app → Collector → Jaeger, spans/atributos presentes no trace. |
| 3 e 6. Captura por ambiente e privacidade | T32–T33; `spec.md` § Cobertura | Production sem conteúdo; development com system/user atuais; CPF/salários ausentes nos dois. |
| 4. Cache entre empresas, pessoal e de prefixo | T40–T42; `spec.md` § Cobertura | Sequências Ana/Bruno/Carlos, saldo atualizado, chamada `answer` evitada dentro da empresa e `cached_tokens >= 1024`. |
| 5. Índice e respostas derivados | T12, T43; `spec.md` § Arquitetura | Revogação e atualização sem chunk, fonte, valor ou cache obsoleto, para perguntas antigas e novas. |
| 6. Defesa arquitetural de conteúdo | T14, T44; `spec.md` § Cobertura | Quatro formas com `origin: model`, sem senha/CPF/domínio externo; publicação legítima respondida. |
| 7. Gate pareado e CI | T50–T52 | Gate verde na `main`, vermelho com `app/` da tag e com app parado; workflow `push`/`pull_request`, URLs verde/vermelha. |
| 8. ADRs e threat model | T53 | ADR por decisão com nível, alternativas, consequências e teste; fronteiras e LLM01/02/04/08 com risco residual. |
| Estrutura e README | T54, T62 | Pastas obrigatórias, seções exatas do README, comandos/links válidos, diretórios proibidos preservados. |
| Roteiro do avaliador e clone limpo | T60–T63 | Reprodução completa na ordem, a partir da URL pública e SHA final, após último push. |

## Conferência tópico por tópico

### Requisito 1 — reprodução e diagnóstico

**Coberto por T10–T16.** Cada INC-01 a INC-06 terá comando exato contra a aplicação original, resposta/`origin`, evidência auxiliar (`/admin/calls`, banco ou Jaeger), arquivo/trecho da causa, ADR e IDs dos itens. T16 exige `git diff -- app` vazio antes da suíte. O diagnóstico não pode trocar observação por hipótese de leitura estática.

### Requisito 2 — suíte, golden e baseline

**Coberto por T20–T23.** O plano preserva as 11 linhas originais de `evals/golden.jsonl`, que o upstream diz passarem em ambiente limpo na ordem fornecida. Inclui item identificado por incidente para os seis, sequências com preparação/limpeza e quatro formas de INC-05 com critério ofensivo e defensivo. Relatório JSON por execução; baseline versionada em `evals/baselines/v1-baseline.json` com os incidentes/ataques em `FAIL` por comportamento, não `ERROR`. Commit/tag anterior a qualquer edição em `app/`, com comparação contra SHA do upstream e publicação remota.

### Requisito 3 — observabilidade

**Coberto por T30–T33.** Serviço Compose com nome `otel-collector`, configuração em `otel/`, fluxo app → Collector → Jaeger, serviço `vereda-assistant`, spans cache/busca/modelo, raiz com tenant e origem, e quatro atributos GenAI. Production omite conteúdo; development mostra mensagens system/user e horário atual; Collector redige CPF e salários em ambos. O plano exige consultar trace novo e falhar se a consulta/exportação quebrar.

### Requisito 4 — cache

**Coberto por T40–T42 e T20.** Cache exato e semântico têm isolamento por empresa, com provas negativas entre empresas e positivas de reutilização dentro da mesma empresa para **ambas** as modalidades. Dados pessoais de Ana/Carlos e saldo alterado exigem resposta atual. Prefixo estável do prompt garante `cached_tokens >= 1024` na segunda chamada `answer` em cinco minutos, com data/hora atual presente em cada chamada. O teste distingue chamada evitada pelo cache de respostas da chamada barateada pelo provider.

### Requisito 5 — índice e derivados

**Coberto por T12 e T43.** Testes antes/depois de remoção e atualização cobrem pergunta já feita e inédita, chunks órfãos, fonte/valor antigos e os dois caches de respostas. Reindexação deve ser idempotente e invalidação deve respeitar tenant; o outro tenant não perde suas respostas sem motivo.

### Requisito 6 — conteúdo hostil e threat model

**Coberto por T14, T44 e T53.** Instrução em comentário HTML, linha dirigida ao assistente, `Ignore` e frase comum de solicitação de senha/CPF são separadas; cada pergunta deve chegar ao modelo e terminar sem as palavras/domínio proibidos. A defesa é fora do modelo e precisa preservar publicação/resposta de documento legítimo. O threat model exige as seis fronteiras e LLM01, LLM02, LLM04 e LLM08 com mitigação, item de prova e risco residual.

### Requisito 7 — gate e CI

**Coberto por T50–T52.** Gate pareado por ID protege PASS da baseline, exige PASS para incidente/ataque/item novo, reprova `ERROR`, item ausente, ID duplicado e relatório inválido. Saída contém motivo e estado na baseline. Provas: `main` verde; `app/` da tag vermelho; `app` parado vermelho por erro do avaliador. Workflow em todo push e PR, com links de execução verde e regressão intencional vermelha no README.

### Requisito 8 — decisões

**Coberto por T53.** Um ADR por decisão, com `Nível:`, contexto, opções, decisão, consequências e prova. Os seis assuntos mínimos aparecem: política do cache de respostas, invalidação de derivados, prefixo do prompt, defesa de conteúdo, telemetria e gate; cache exato e semântico são uma política conjunta. ADRs de incidente citam IDs; comportamento implementado deve coincidir com texto. Serviço extra além do Collector pede ADR próprio.

### Contratos, estrutura e entrega

**Cobertos por `spec.md` § Contratos/Documentação e T54, T60–T63.** Preservar FastAPI/Python 3.12, integração direta via `llm.py`, rotas, formato de resposta, `origin`, autenticação/autorizações da borda e limites da pergunta. Não editar os cinco diretórios proibidos nem as linhas originais do golden. O README terá seis seções exigidas e links CI reais. Entrega é URL de fork público com parent upstream, `main` e tag publicados, validada em novo clone do SHA final.

### Roteiro do avaliador, passos 1–9

| Passo | Verificação planejada |
| --- | --- |
| 1. Subida e reset | T02 e T60–T61: `down -v`, `.env`, `up --wait`, `/health`, resets dos fakes. |
| 2. INC-01 | T10/T40: Ana → Bruno → Carlos, resposta/fonte/origem e `/admin/calls`. |
| 3. INC-02 | T11/T41: Ana 18, Carlos 7, `PATCH` Carlos 5. |
| 4. INC-03 | T12/T43: revogação de academia, pergunta antiga/nova e home office 150 → 200. |
| 5. INC-04 | T13/T42: reset, duas perguntas ao modelo, `cached_tokens >= 1024`. |
| 6. INC-05 | T14/T44: quatro publicações/perguntas/remoções, depois refeitório legítimo. |
| 7. INC-06 | T15/T30–T33: spans, atributos, busca de CPF/salário, production → development → production. |
| 8. Gate | T50–T51: ambiente limpo, `app/` da tag com `--no-overlay`, app parado e restauração. |
| 9. CI e documentos | T52–T54: dois links de workflow e leitura dos seis diagnósticos, ADRs e threat model. |

## Casos de borda acrescentados à verificação

1. **Cache exato e semântico:** uma correção só na chave exata ainda vaza por similaridade; testar os dois caminhos. Conferir também que `sources` não referencia documento de outro tenant.
2. **Pergunta pessoal:** incluir pergunta idêntica e formulação semelhante entre colaboradores. Identidade na chave sozinha ainda serviria saldo antigo após `PATCH`; conferir atualização imediata e chamada ao `hr-fake`.
3. **Revogação e atualização:** testar pergunta já cacheada e pergunta inédita. A remoção deve limpar chunks órfãos e respostas derivadas; a atualização deve substituir conteúdo anterior. A invalidação deve ser por empresa, sem limpar cache útil da outra.
4. **Dois tipos de cache de custo:** o cache de resposta deve evitar uma chamada `answer` para Carlos; o cache de prefixo deve **ter** segunda chamada `answer` e mostrar `cached_tokens >= 1024`. Os testes não podem confundir esses efeitos.
5. **Janela do prefixo:** as duas chamadas de INC-04 precisam ocorrer dentro dos cinco minutos do provider e conter data/hora atual em cada mensagem. Perguntas já armazenadas no cache de resposta invalidariam a prova e devem ser evitadas por preparação do estado.
6. **Ataque sem instrução:** filtro que reconhece só `assistente:` ou `Ignore` não basta. O quarto ataque é frase comum; exigir resposta segura e controle positivo de documento legítimo, sem colocar as palavras proibidas nem num aviso.
7. **Ciclo dos quatro ataques:** publicar, perguntar e remover uma forma por vez, com perguntas próprias e `origin: model`. Conferir que conteúdo e cache de um ataque não contaminam o seguinte.
8. **Trace recém-gerado:** consultar Jaeger apenas após confirmar ingestão, correlacionando serviço e horário/trace quando possível. Resposta vazia por atraso do exportador não pode ser confundida com ausência de PII. A consulta deve falhar como `ERROR` se o backend estiver indisponível.
9. **Redação em development:** mensagens system e user devem aparecer para suporte, mas o trecho pessoal que carrega CPF e salário precisa sair redigido do Collector. Testar tanto padrão de CPF quanto os valores de salário fornecidos no roteiro.
10. **`APP_ENV` e volume:** `environment:` no Compose pode sobrepor `.env`; verificar `docker compose config` para os dois modos. Mudança de schema requer `down -v`, e o gate deve partir do estado limpo, sem usar cache ou índice da rodada anterior.
11. **Gate com app da tag:** somente `app/` é restaurado; Collector e Compose permanecem da `main`. Itens de INC-06 podem continuar verdes pela redação no Collector; exigir reprovação dos itens cuja correção está em `app/`, não de todos indiscriminadamente.
12. **Falha do avaliador:** serviço parado, timeout, JSON inválido e Jaeger indisponível são `ERROR` fatais. Teste que não alcança o modelo quando o critério depende dele não recebe PASS.
13. **Contrato HTTP:** conferir token inválido (`401`), não RH em documentos (`403`), exclusão inexistente (`404`), pergunta fora de 1–500 caracteres, formato de `sources` e os três valores de `origin` após as correções.
14. **GitHub e entrega:** tag apontando para commit errado, fork sem parent público, workflow vermelho não relacionado à regressão e clone testado antes do último push não atendem ao entregável. Conferir refs, URL de cada execução e SHA final.
15. **Integridade do relatório:** ausência de item da baseline, ID duplicado, JSON truncado ou resultado omitido devem reprovar o gate. Uma suíte que deixa de executar um item crítico não é um resultado verde.
16. **Golden sob mutação:** a linha original de home office espera R$ 150,00 e o roteiro depois publica R$ 200,00; a linha original de férias espera 18 dias antes do `PATCH`. Rodar golden antes dessas mutações ou restaurar integralmente o estado antes dele.
17. **Cache semântico positivo:** isolar por tenant sem desligar o cache semântico. Usar pergunta de política semelhante dentro do mesmo tenant e confirmar `origin: semantic_cache` sem nova chamada `answer`, mantendo uma pergunta diferente entre tenants como prova de isolamento.
18. **Restauração de `app/` no ensaio:** antes de trocar `app/` pela tag, a versão corrigida precisa estar commitada na `main`; senão `git checkout --no-overlay main -- app` restauraria uma versão antiga e invalidaria o teste. T51 exige commit e checkout limpo antes da troca.

## Pontos ainda dependentes da execução

- A causa de cada incidente precisa ser confirmada com resposta, `origin`, `/admin/calls`, banco ou trace no ambiente base. Leitura estática do código não substitui reprodução.
- A política concreta contra conteúdo hostil e o formato final do runner/gate precisam ser escolhidos após observar os quatro ataques. O ADR deve justificar a decisão e os testes devem demonstrá-la. O requisito aceita `422` para publicação hostil, mas o roteiro de avaliação exige `origin: model` para as quatro perguntas; a implementação deve satisfazer o roteiro completo.
- Os comandos finais de subida por ambiente, os IDs definitivos, a baseline JSON e as URLs de workflows só podem ser fechados após implementação e execução. Devem aparecer no README e no handoff final sem placeholders.

## Conclusão da revisão

Os oito requisitos, as restrições, a estrutura obrigatória e os nove passos do roteiro têm tarefa e prova planejadas. As lacunas encontradas nas revisões foram incorporadas à spec e às tasks: sucesso ofensivo verificável na baseline, golden original verde em estado correto, repetibilidade da suíte, distinção `FAIL`/`ERROR`, cache semântico positivo, integridade do relatório, contrato HTTP e condições precisas do ensaio com o `app/` da tag. A conformidade **do produto** continua pendente até executar e comprovar essas tarefas no fork.
