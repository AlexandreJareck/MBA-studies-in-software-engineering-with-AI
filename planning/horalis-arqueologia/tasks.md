# Tasks — execução da arqueologia da Horalis

Cada tarefa fecha com evidência registrada. A sequência abaixo é uma investigação, não uma lista pré-escolhida de ADRs. O executor pode guardar matrizes e rascunhos dentro de `docs/adrs/`, sem criar outros caminhos de entrega no fork.

## Fase 0 — Fork, fontes e linha de base

- [ ] T00. Conferir o [upstream oficial](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes), criar ou verificar fork público real na conta responsável, clonar sem `--depth`, configurar `origin` e `upstream`, registrar SHA base, branch padrão, `git status` e alcance de todo histórico. Não usar a pasta local de outro desafio de Design Docs.
- [ ] T01. Ler `contexto/LEIA-ME.md`; inventariar rastros, documento de 2019, postmortem, código, Compose, migrations, rotas e versões. Registrar limites das fontes e discrepâncias iniciais. Verificar se o enunciado remoto mudou em relação ao texto fornecido.
- [ ] T02. Fazer varredura cronológica completa dos commits de 2019–2025 alcançáveis de `<SHA_BASE>`, com data, fuso, autor, arquivos e resumo das mudanças relevantes. Manter hashes completos ou curtos não ambíguos e caminhos literais. Identificar quando alterações foram revertidas/substituídas; não misturar branches ou commits posteriores do fork.

**Saída:** SHA base fixado, inventário de fontes e linha do tempo preliminar. Avançar só com histórico completo e rastros localizáveis.

## Fase 1 — Matriz de decisões e triagem

- [ ] T10. Cruzar linha do tempo com rastros e código. Para cada candidato, registrar decisão atômica, primeiro registro, janela de implementação, commits, arquivos, rastro de motivação, alternativas/consequências documentadas, status atual e possível relação com outro candidato.
- [ ] T11. Aplicar os 3 Es a todos os candidatos. Marcar os que pedem ADR, os descartados e os ambíguos; reexaminar candidatos ambíguos antes de numerar. Reservar pelo menos quatro descartes com evidência e justificativa individual para o índice.
- [ ] T12. Marcar explicitamente motivos e alternativas sem prova como `Needs Input`; listar divergências entre rastros e a escolha de fonte mais confiável no caso concreto. Não fixar a contagem final antes dessa auditoria.
- [ ] T13. Conferir se há pelo menos oito decisões arquiteturais independentes sustentadas; se a triagem não alcançar isso, expandir a investigação antes de escrever ADRs, nunca dividir decisões artificialmente. Se houver mais de dezesseis candidatas válidas, selecionar até dezesseis por impacto e cobertura do histórico, preservando decisões relacionadas e registrando a justificativa da seleção.

**Saída:** matriz de rastreabilidade auditável em `docs/adrs/` e lista de ADRs candidatas. Gate: cada uma tem hash, caminho e data defensável.

## Fase 2 — ADRs e índice

- [ ] T20. Ordenar decisões por data sustentada, atribuir `ADR-001` em diante sem buracos e redigir uma decisão por arquivo no MADR exigido. Manter seções de consequências positivas e negativas; preencher apenas com apoio das fontes e usar `Needs Input` quando a fonte não responder.
- [ ] T21. Revisar cada ADR contra `git show`, arquivo e rastro: hash existente, caminho histórico exato, data citada dentro da janela, motivo/alternativas/consequências sem extrapolação, `Needs Input` específico e divergência justificada. Se duas decisões vieram do mesmo commit, mantê-las separadas; se a implementação atravessou vários commits, usar a janela completa. Separar conclusão observada de hipótese.
- [ ] T22. Construir metadados de relação com links e reciprocidade para substituições/emendas; conferir também dependências e relações simples, direção, status `Superseded` e pares. Distinguir substituição de descontinuação sem substituta (`Deprecated`); uma emenda não muda automaticamente o status para `Superseded`. Produzir índice cronológico e grafo Mermaid a partir das relações efetivamente documentadas.
- [ ] T23. Registrar ao menos quatro candidatos excluídos no índice, com evidência e teste dos 3 Es; verificar que nenhum deles aparece entre as ADRs.

**Saída:** 8–16 ADRs e `docs/adrs/README.md`. Gate: contagem, datas, links, relações e fontes passam em revisão cruzada.

## Fase 3 — Arquitetura atual

- [ ] T30. Inventariar o HEAD: atores, sistemas externos, containers C4, serviços/processos de Compose, componentes da aplicação, rotas web/API, filas, persistência, integrações, autenticação/autorização, logs e agendamento. Para cada afirmação, anotar arquivo/trecho. Distinguir container C4 de serviço Docker e topologia de desenvolvimento de infraestrutura de produção não comprovada. Conferir também mecanismos antigos removidos para excluí-los do retrato atual.
- [ ] T31. Escrever HLD nas dez seções exigidas. Linkar ADRs vigentes onde descrevem escolhas atuais; colocar riscos observados na seção de riscos. Remover descrições de mecanismos descontinuados da arquitetura atual.
- [ ] T32. Criar C1 com C4-PlantUML e compilar imediatamente. Depois criar e compilar C2 com tecnologia/protocolo em **cada** relação. Por fim criar e compilar C3 da aplicação. Conferir a mesma nomenclatura, fronteiras e fluxos do HLD. Se usar o plugin do professor, fornecer o inventário do HEAD/HLD como entrada para C4, pois não existe FDD para este desafio; revisar a saída do plugin antes de aceitar.

**Saída:** HLD e três diagramas consistentes com HEAD. Gate: `plantuml.jar -checkonly` código 0 para os três e revisão manual de conteúdo.

## Fase 4 — Relato do uso de IA e revisão adversarial

- [ ] T40. Durante as fases anteriores, guardar os prompts efetivamente usados, saídas relevantes e momentos em que a IA errou. Confrontar afirmações da IA com hash e arquivo, registrar evidência da falha e correção. Se usar o gerador de ADRs do professor, verificar especialmente status e `Needs Input` em inglês, data ISO e citações de commits. Se houver menos de dois erros reais, solicitar revisões independentes do material e verificar as respostas; só relatar falhas observadas. Se ainda não houver dois, declarar o critério pendente em vez de inventar.
- [ ] T41. Substituir README da raiz pela história do trabalho: ferramentas e papéis, sequência de investigação, pelo menos dois prompts em blocos de código, dois erros reais comprovados, localização dos artefatos e ordem de leitura. Não alegar execução de ferramenta que não ocorreu.
- [ ] T42. Revisar a entrega integralmente como avaliador: datas, categorias excluídas, ausência de invenção, índice ↔ metadados ↔ Mermaid, HLD ↔ C1–C3 e README ↔ evidências do processo.

**Saída:** README factual e revisão cruzada documentada. Gate: nenhum item narrativo depende de incidente fictício.

## Fase 5 — Verificação remota e entrega

- [ ] T50. Rodar checagens mecânicas de numeração, ordem, hashes, caminhos, links, relações e arquivos alterados. Revisar manualmente cobertura, rastros contraditórios, `Needs Input`, status e estado atual. Executar PlantUML com jar oficial e conferir Mermaid renderizado no GitHub. Conferir `git status --porcelain` para não deixar arquivos novos fora do conjunto permitido; o `git diff` do avaliador não vê arquivos não rastreados.
- [ ] T51. Reconferir o HEAD do upstream; se avançou, integrar os novos commits preservando a ancestralidade e revisar os artefatos afetados. Committar apenas os caminhos permitidos em cima do base atualizado e fazer push para `main` do fork público. Confirmar `merge-base`, parent do fork, branch padrão, SHA remoto e diff restrito.
- [ ] T52. Fazer clone novo da URL pública entregue e repetir as verificações no SHA remoto. Corrigir qualquer falha, committar, publicar e repetir a prova no novo SHA. Entregar URL pública, SHA validado e limitações reais.

**Saída:** fork público validado a partir de sua própria URL, com toda a documentação na `main`.

## Prioridades e riscos

O caminho crítico é a matriz de evidências: ela governa seleção das ADRs, datas, vínculos e `Needs Input`. O HLD e os diagramas podem começar depois do inventário do HEAD, mas a revisão final precisa casar os links com as ADRs vigentes. Automatizar verificações de formato ajuda, porém não substitui a conferência humana de motivos e relações. O executor deve reservar tempo para a validação remota após o último push.
