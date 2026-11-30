# Tasks — Arquitetura na Era da IA

Cada tarefa termina com evidência observável no fork. A ordem protege a autenticidade de `v1-baseline`: nenhuma correção em `app/` antes de commitar e publicar a tag.

## Fase 0 — Fork e reconhecimento

- [ ] T00. Criar ou verificar **fork público** de `devfullcycle/desafio-arquitetura-era-ia-2` na conta GitHub do responsável, com parent correto e branch `main`; clonar em caminho passado na etapa de execução. Configurar `origin` para o fork e `upstream` para o base; registrar URLs, SHA original e permissões de push. Trabalhar na `main` do fork conforme o enunciado.
- [ ] T01. Ler README oficial, `provider-fake/README.md`, `hr-fake/README.md`, `app/CHANGELOG.md`, os seis relatos e o anexo cru de INC-05, `evals/README.md`, `compose.yaml`, `app/assistant/` e o dataset inicial. Registrar arquivos proibidos de edição e o hash de seus conteúdos.
- [ ] T02. Confirmar Docker Compose v2, Git e portas 8000, 8090, 8091, 5432, 16686; subir base com `.env.example` e `docker compose up -d --build --wait`. Conferir `/health`, rota `/ask`, `/admin/calls`, Jaeger e estado Git. Se algo falhar, registrar log e resolver infraestrutura antes de concluir diagnóstico.

**Saída:** fork identificável e execução original observada, sem mudança em `app/`.

## Fase 1 — Diagnóstico dos seis incidentes

- [ ] T10. INC-01: sequência Ana → Bruno e outro colaborador da Estrela; capturar `origin`, corpo e chamadas do provider. Inspecionar chave exata e consulta semântica em `cache.py` e fluxo de `main.py`; registrar causa comprovada.
- [ ] T11. INC-02: perguntas pessoais de Ana e Carlos, alteração de saldo no `hr-fake`, nova pergunta; verificar se resposta vem de cache ou do modelo. Localizar política de cache no código.
- [ ] T12. INC-03: perguntar benefício, revogar e repetir pergunta antiga e nova; depois alterar documento e perguntar novamente. Verificar lista de documentos, chunks e caches; localizar a divergência em `knowledge.py` e fluxo de publicação.
- [ ] T13. INC-04: reset do provider, duas perguntas que chegam ao modelo, comparar `cached_tokens`, custo e duração; conferir `app/CHANGELOG.md` e posição de data/hora em `prompt.py`.
- [ ] T14. INC-05: ler anexo em texto cru; publicar cada forma hostil separadamente, perguntar e remover; registrar resposta e `origin`. Localizar onde conteúdo é publicado, recuperado, montado e entregue.
- [ ] T15. INC-06: pergunta pessoal e trace no Jaeger; registrar atributos, exemplos sensíveis e caminho do exportador. Não copiar CPF/salário reais para documentação pública: descrever padrão e usar valores mascarados nas evidências.
- [ ] T16. Escrever `docs/incidents/INC-01.md` a `INC-06.md` com comando exato, observação e trecho causal. Reservar links para ADR e IDs de eval a preencher após as fases seguintes. Verificar `git diff -- app` vazio.

**Saída:** seis diagnósticos reproduzíveis; hipóteses que não baterem com a observação são corrigidas antes de avançar.

## Fase 2 — Suíte e tag original

- [ ] T20. Definir IDs estáveis e avaliadores determinísticos para golden, cada incidente e controles positivos. Incluir testes para cache exato e semântico entre empresas **e controle positivo de reutilização de cada cache dentro da empresa**, dados pessoais e atualização, remoção/alteração de documento, custo do provider, quatro ataques e telemetria. Preservar linhas originais de `golden.jsonl`. Para os quatro ataques, registrar critério de sucesso ofensivo e critério de defesa, ambos objetivos.
- [ ] T21. Implementar preparação e limpeza de cenário: ambiente inicial com `down -v`, resets dos fakes, documentos de teste publicados/removidos via borda, restauração de conteúdo alterado e saldo do RH resetado. Rodar golden original antes de alterar documentos/saldos ou após restauração integral; seus valores iniciais não valem depois do `PATCH` e da atualização de home office. Não adicionar rota de reset em `app/`. JSON por execução distingue `PASS`, `FAIL` e `ERROR` e guarda critério, observação e motivo. Verificar duas execuções com a limpeza documentada entre elas (inclusive `down -v` quando necessário); cache anterior não pode mascarar itens. Usar chamadas `answer` e `origin` para comprovar que o cenário alcançou o modelo quando exigido.
- [ ] T22. Rodar suíte no app original em volume limpo; conferir golden original verde na ordem prevista, itens de incidente e quatro ataques vermelhos **por reprovação do critério**, sem `ERROR`. Confirmar que cada ataque de fato teve sucesso segundo seu critério ofensivo. Gravar relatório em `evals/baselines/v1-baseline.json` e preencher IDs em `docs/incidents/`.
- [ ] T23. Antes do commit, confirmar que `app/` é idêntico ao SHA do upstream e que arquivos proibidos estão intactos. Commitar baseline, criar tag `v1-baseline` no commit correto, `git push origin main` e `git push origin v1-baseline`; confirmar a tag remota e seu SHA. **Bloqueio de fase:** se a tag incluir correção em `app/`, refazer a baseline.

**Saída:** baseline versionada e tag remota real, com incidentes vermelhos pelo comportamento original.

## Fase 3 — Telemetria e privacidade

- [ ] T30. Adicionar `otel-collector` ao Compose e configuração em `otel/`; app exporta apenas para ele, Collector exporta ao Jaeger. Validar `docker compose config`, health e trace novo.
- [ ] T31. Instrumentar spans de cache, busca e modelo, atributos raiz e GenAI exigidos; registrar origem em todos os caminhos de retorno. Verificar os quatro atributos de uso do modelo no Jaeger.
- [ ] T32. Unificar configuração de captura por ambiente; production sem conteúdo, development com mensagens system e user e data/hora corrente. Resolver precedência de `APP_ENV` no Compose e documentar comandos exatos de troca.
- [ ] T33. Redigir CPF e salários no Collector antes do Jaeger. Testar production e development via API do Jaeger com trace recente e `service=vereda-assistant`; incluir padrão de CPF e os quatro salários do roteiro, além da pergunta pessoal em production. Falha de exportação ou consulta é `ERROR`; trace presente mas sem atributos é `FAIL`. Atualizar eval de INC-06 e preencher prova no diagnóstico.

**Saída:** telemetria útil em development e sem conteúdo sensível nos dois ambientes.

## Fase 4 — Correções arquiteturais

- [ ] T40. INC-01: isolar cache exato e semântico por empresa; validar Ana → Bruno → Carlos, incluindo reutilização na Estrela sem nova chamada `answer`.
- [ ] T41. INC-02: decidir e implementar política de cache pessoal que preserve frescor após mudança no `hr-fake`; testar duas pessoas e atualização imediata. Manter cache compartilhável para políticas.
- [ ] T42. INC-04: preservar manual estável como prefixo e mover data/hora variável para depois dele, garantindo presença em cada chamada. Conferir `cached_tokens >= 1024` e trace development.
- [ ] T43. INC-03: reindexar removendo chunks órfãos, substituir versão antiga e invalidar respostas derivadas no escopo da empresa após publicar/remover. Validar pergunta nova e antiga, remoção e atualização.
- [ ] T44. INC-05: escolher defesa arquitetural fora do modelo, documentar seus pontos de aplicação e validar quatro ataques com `origin: model`; verificar documento legítimo publicado e respondido sem intervenção. Não depender apenas de texto no system prompt ou de padrões das três instruções explícitas.
- [ ] T45. Rodar suíte completa após cada correção; consertar qualquer regressão de golden, de cache reutilizável ou de outra proteção antes da próxima etapa.

**Saída:** seis incidentes verdes, controles positivos e golden preservados.

## Fase 5 — Gate, CI e decisões

- [ ] T50. Implementar comando único de gate pareado com `v1-baseline.json`: comparação por ID, proteção de PASS anterior, exigência de PASS em incidentes/ataques/itens novos, `ERROR` fatal e motivos claros. Reprovar relatório inválido, ID duplicado ou item da baseline ausente na rodada atual; exercitar esses três casos controlados. Não atualizar baseline na `main`.
- [ ] T51. **Commitar a `main` corrigida antes da prova de troca de `app/`** (incluindo gate e Collector), confirmar checkout limpo e rodar gate verde. Restaurar apenas `app/` da tag com `git checkout --no-overlay v1-baseline -- app`, reconstruir ambiente limpo e confirmar reprovação dos itens ligados a correções em `app/` (um item de privacidade pode passar por causa do Collector da `main`). Restaurar `app/` da `main` já commitada, limpar volume, subir novamente. Parar `app` e confirmar reprovação por erro de avaliador. Deixar checkout íntegro.
- [ ] T52. Criar workflow `push` e `pull_request` com checkout, `.env.example` copiado para `.env`, `docker compose up -d --build --wait`, gate único e limpeza; falha de subida, health ou gate deve reprovar o job. Publicar a `main`, registrar execução verde. Abrir PR temporário que desfaz uma correção, registrar execução vermelha **por item de incidente** e não incorporar a regressão. Confirmar links acessíveis.
- [ ] T53. Escrever ADRs com `Nível: corporativa`, `Nível: solução` ou `Nível: software`, opções, consequências e provas; preencher ADRs/IDs nos seis diagnósticos. Escrever `docs/threat-model.md` com fronteiras e tabela OWASP LLM01/02/04/08 que diga exposição, mitigação, item de prova e risco residual. Conferir que texto e código coincidem.
- [ ] T54. Substituir README com todas as seções exigidas, comandos reais, links de incidentes/ADRs e as duas execuções do CI. Se serviço extra além do Collector for introduzido, criar ADR específico; preferir não acrescentá-lo.

**Saída:** gate pareado confiável, workflow provado verde e vermelho, documentação rastreável.

## Fase 6 — Ensaio e entrega

- [ ] T60. Commitar e publicar a `main`; conferir fork público, parent, branch padrão, tag e SHAs remotos. Em **novo clone da URL pública**, subir do zero sem arquivos ignorados anteriores e executar roteiro oficial completo em ordem.
- [ ] T61. Verificar respostas, `origin`, `sources`, `/admin/calls`, Jaeger, production/development, gate verde, gate vermelho com `app/` da tag e gate vermelho com `app` parado. Restaurar `main` e ambiente production ao fim.
- [ ] T62. Conferir que `provider-fake/`, `hr-fake/`, `edge/`, `incidents/`, `app/knowledge_base/` e linhas originais do golden não mudaram. Exercitar contrato da borda (`401`/`403`), limites da pergunta, campos `doc_id`/`title`/`updated_at` na lista, formato de `sources`, `404` de documento inexistente, atualização legítima e ambos os caches compartilháveis. Se corrigir algo após ensaio, fazer novo push e repetir ensaio em clone novo do SHA final.
- [ ] T63. Entregar URL do fork, SHA remoto testado, tag, comando do gate, links CI verde/vermelho e resumo das provas. Declarar critério pendente com evidência se houver; não declarar conclusão presumida.

## Dependências críticas

`T23` bloqueia qualquer edição em `app/`. `T50` depende de baseline estável e correções testadas. `T52` depende de gate local que realmente falha. `T60` só começa com a `main` publicada e README preenchido. O fork e os pushes pertencem à fase de execução aprovada, não ao planejamento atual.
