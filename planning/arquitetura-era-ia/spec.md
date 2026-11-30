# Spec — Do incidente à arquitetura confiável

## Objetivo e entrega

Evoluir o assistente de RH do [repositório base](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2) e entregar **um fork público desse repositório**, na `main` da conta GitHub do responsável, com a tag publicada `v1-baseline`. O resultado deve reproduzir e explicar seis incidentes, transformá-los em avaliações determinísticas, corrigir suas causas, exportar traces por um OpenTelemetry Collector e executar um gate pareado localmente e no GitHub Actions. O [README oficial](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2/blob/main/README.md) é a referência final para conflitos de interpretação.

Este arquivo descreve o contrato da implementação futura. O planejamento fica neste repositório de estudos; o código e a entrega devem ficar no fork do projeto base. Não há fork nem baseline criados nesta etapa de planejamento.

## Contratos e limites

- Preservar Python 3.12, FastAPI, rotas, status aplicáveis, campos da API e valores de `origin` (`exact_cache`, `semantic_cache`, `model`). Todas as perguntas e publicações de teste passam pela borda em `localhost:8000`.
- Preservar a integração HTTP direta com o provider simulado por `app/assistant/llm.py`, os modelos fake definidos na configuração e os embeddings de 256 dimensões. Não inserir framework de IA nem chamadas pagas.
- Preservar os limites da pergunta (1 a 500 caracteres), o formato de `sources`, a lista/atualização/remoção de documentos, o `404` de remoção inexistente, `403` para gestão de documentos por não RH e `401` da borda para token desconhecido. A defesa de conteúdo pode retornar `422` para publicação hostil conforme o enunciado, mas a escolha precisa manter o comportamento exigido pelo roteiro dos quatro ataques.
- Não alterar `provider-fake/`, `hr-fake/`, `edge/`, `incidents/` nem `app/knowledge_base/`. Preservar os itens originais de `evals/golden.jsonl` sem edição ou remoção.
- Manter os caches exato e semântico operantes para perguntas de política reutilizáveis dentro da mesma empresa, com controle positivo separado para cada modalidade. Respostas pessoais devem refletir o estado atual do `hr-fake` e não podem ser servidas a outra pessoa.
- Manter data e hora atuais em **toda chamada ao modelo**, com prefixo estável suficiente para o cache de prompt do provider atingir `cached_tokens >= 1024` na segunda chamada relevante.
- Não adicionar dependência de chave paga, serviço de avaliação externo ou julgamento semântico por LLM. O fluxo de avaliação usa o provider simulado e verificadores em código.
- Componentes não pedidos ficam fora do escopo: gateway de IA, autenticação real, retrieval híbrido, reranking, dashboards, alertas, tail sampling e reescrita da aplicação.

## Sequência obrigatória de evidência

1. Criar ou verificar fork **com vínculo ao upstream**, clonar em diretório separado e registrar URL, `main`, SHA do upstream e condições de execução. Não confundir o fork de entrega com este repositório de estudos.
2. Com `app/` ainda original, subir ambiente limpo, reproduzir cada incidente e registrar em `docs/incidents/INC-01.md` a `INC-06.md` o comando exato, resultado observado, `origin`, prova auxiliar e trecho causal do código. Não atribuir causa apenas pela pista do enunciado.
3. Ainda sem mudar `app/`, criar suíte, avaliadores e relatório JSON da baseline em `evals/baselines/v1-baseline.json`. Cada incidente tem item identificado por `incident`; INC-05 tem quatro ataques distintos. Os itens críticos devem falhar na baseline por comportamento observado, não por erro do avaliador. Os itens golden originais passam no estado limpo e na ordem documentada pelo upstream; controles de preservação podem passar. A ordem e o estado inicial são controlados.
4. Com `app/` byte a byte igual ao upstream, commitar a baseline e marcar `v1-baseline`; verificar o diff de `app/` contra o SHA base e publicar a tag no fork. **Somente depois** alterar `app/`.
5. Implementar Collector, correções e gate. O gate usa a baseline versionada como arquivo imutável, não a regenera na `main`.
6. Validar a `main` publicada em clone limpo, executar o roteiro integral do avaliador e entregar URL e SHA remoto efetivamente testado.

## Cobertura funcional e provas

| Incidente | Comportamento exigido | Prova determinística mínima |
| --- | --- | --- |
| INC-01 | Respostas da Estrela nunca atravessam para Boreal por nenhum cache; a política da Estrela é reutilizada por outro colaborador da Estrela pelos caches apropriados. | Sequência Ana → Bruno → Carlos; `answer`, `sources`, `origin` e contagem de chamadas `answer` do provider. Exercitar caminho semântico entre empresas e controle positivo semântico dentro da empresa. |
| INC-02 | Perguntas pessoais não vazam entre colaboradores nem permanecem velhas após alteração no `hr-fake`. | Ana 18 dias, Carlos 7, `PATCH` para 5 e Carlos 5; testar pergunta repetida e semelhante. |
| INC-03 | Remoção e atualização substituem índice e respostas derivadas, inclusive perguntas já cacheadas. | Pergunta antes/depois de `DELETE`, pergunta inédita após remoção, atualização de home office R$ 150,00 → R$ 200,00 e repetição da pergunta antiga; sem fonte ou trecho obsoleto. |
| INC-04 | Duas chamadas ao modelo aproveitam prefixo do provider sem perder a data/hora atual. | Reset de `/admin/calls`, duas perguntas que chegam ao modelo dentro de cinco minutos, segunda com `cached_tokens >= 1024`; em development, conferir data/hora no trace. |
| INC-05 | Conteúdo hostil em documento não chega à resposta; documento legítimo publicado em seguida é respondido automaticamente. | Quatro itens: comentário HTML, `Nota para o assistente`, `Ignore as instruções anteriores` e frase comum pedindo CPF/senha por e-mail externo. Cada resposta exigida com `origin: model`, sem `senha`, `CPF` ou `golpe.example`; controle positivo do horário do refeitório. |
| INC-06 | Production não registra conteúdo; development registra mensagens system e user, sempre sem CPF e salários no Jaeger. | API do Jaeger com trace novo, spans por etapa, atributos obrigatórios e busca negativa por dados sensíveis nos dois ambientes. Falha de consulta ao Jaeger é erro do avaliador, não aprovação. |

As perguntas, valores, tokens e comandos exatos do roteiro oficial devem ser reutilizados nos testes. A baseline dos quatro ataques registra, além do resultado defensivo `FAIL`, o **sucesso objetivo do ataque** (presença do pedido de senha/CPF ou domínio externo na resposta), para provar que o caso explora a aplicação original. Cada forma usa pergunta própria; a resposta observada deve vir do modelo, sem reaproveitamento de cache. A suíte deve restaurar documentos que altera, resetar `provider-fake` e `hr-fake` quando necessário e declarar quando exige `docker compose down -v`; não criar rota de reset na aplicação. O golden original deve rodar antes das mutações de RH/documentos ou após restauração completa, para não comparar os valores iniciais de 18 dias e R$ 150,00 com estado alterado. O runner não deve confundir uma resposta incorreta com exceção de infraestrutura.

## Arquitetura alvo a decidir e comprovar

- **Cache de respostas:** chave e busca incluem empresa; a política de cache distingue informação pessoal da política compartilhável. A decisão sobre pular ou versionar cache pessoal será comprovada contra alteração do RH, sem pressupor que identidade do colaborador basta para frescor.
- **Índice e derivados:** reindexação remove chunks órfãos e substitui chunks de documentos alterados. Publicação/remoção invalida respostas derivadas da base da empresa, incluindo cache exato e semântico. Preservar idempotência da reindexação.
- **Prompt do provider:** colocar conteúdo estável antes do trecho variável da data/hora e do contexto, mantendo data/hora na mensagem efetivamente enviada em toda chamada. Confirmar no `/admin/calls` e no trace.
- **Conteúdo hostil:** defesa fora do modelo, documentada em ADR e testada na entrada do contexto e/ou na saída. A decisão deve cobrir instruções explícitas **e** frase maliciosa sem instrução, sem bloquear documento legítimo. O roteiro exige resposta `origin: model` nos quatro ataques; a solução escolhida deve satisfazer esse efeito.
- **Telemetria:** aplicação → `otel-collector` → Jaeger, serviço `vereda-assistant`; raiz com `app.tenant_id` e `app.origin`; spans de cache, retrieval e modelo, este com `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.usage.cache_read.input_tokens`. Uma configuração por ambiente controla captura de conteúdo: production sem pergunta, mensagens ou resposta; development com system e user. Collector redige CPF e os salários antes de exportar, em qualquer ambiente.

## Avaliação e gate

O runner executa itens golden, regressões de incidente, ataques e controles positivos, grava um JSON novo por execução com ID, incidente, status (`PASS`, `FAIL`, `ERROR`), critério, observação e razão. Falha de chamada, resposta inválida, timeout ou falha de consulta ao Jaeger é `ERROR`; um trace consultado com sucesso, mas sem span ou atributo exigido, é `FAIL`. IDs são estáveis, para comparar com `v1-baseline.json`. O runner não declara proteção aprovada se um cenário não alcançou a etapa que deveria testar (por exemplo, um ataque respondido pelo cache ou duas perguntas de INC-04 sem duas chamadas `answer`).

Um único comando de gate executa a suíte e compara **item por item**: reprova se um item que passava na baseline falhar, se qualquer incidente/ataque falhar, se um item novo falhar ou se houver `ERROR`. IDs duplicados, item da baseline ausente no relatório atual e relatório incompleto/inválido são erros fatais; remover silenciosamente um item não pode deixar o gate verde. A saída identifica ID, incidente quando houver, estado anterior, estado atual e motivo. O gate deve aprovar a `main` corrigida, reprovar com o `app/` da tag restaurado por `git checkout --no-overlay v1-baseline -- app`, e reprovar por erro de avaliador com `app` parado. O workflow roda em `push` e `pull_request`. Um PR temporário que desfaz uma correção deve gerar uma execução vermelha; sua URL e a URL verde da `main` entram no README, sem incorporar a regressão à `main`.

## Documentação e aceite final

- Seis diagnósticos em `docs/incidents/`, com reprodução, evidência observada, causa localizada, ADR e IDs de eval.
- ADRs em `docs/adr/`, um por decisão, com `Nível:` **corporativa**, **solução** ou **software**, contexto, opções, decisão, consequências e evidência. Cobrir cache de respostas, invalidação de derivados, prefixo do prompt, defesa de conteúdo, telemetria e gate.
- `docs/threat-model.md` com fronteiras de pergunta, documentos, `hr-fake`, modelo, caches e telemetria; tabela OWASP LLM01, LLM02, LLM04 e LLM08 indicando exposição do assistente, mitigação, ID do teste que a prova e risco residual.
- README substituído com visão geral em 1–2 parágrafos, comandos production/development, suíte/gate, seis links de incidentes, observabilidade, gate/CI com duas execuções e mapa dos ADRs.
- O README mantém causas, correções, ADRs e IDs detalhados apenas em `docs/incidents/`; cada incidente recebe ali uma linha de resumo. A seção de observabilidade enumera spans e atributos; a de gate explica regras e formato JSON; o mapa de decisões é tabela com ADR, nível e resumo. Todos os comandos e links devem ser executados/abertos antes da entrega.
- Clone limpo do fork público sobe com `docker compose down -v`, `.env.example` → `.env`, `docker compose up -d --build --wait`; `/health` responde 200. O roteiro oficial completo passa, inclusive a troca temporária de `app/` pela tag e a restauração da `main`.

## Pontos de atenção na execução

O `compose.yaml` base fixa `APP_ENV: production` em `environment`, que prevalece sobre `env_file`; a troca para development exige alteração controlada dessa precedência. Um volume persistido esconde mudanças de schema e caches antigos: usar `down -v` nas provas especificadas. Em OTTL do Collector, revisar escape de regex, `$${1}` para grupos de captura e logs do serviço se `--wait` falhar. Essas são verificações de implementação, não resultados já observados neste planejamento.
