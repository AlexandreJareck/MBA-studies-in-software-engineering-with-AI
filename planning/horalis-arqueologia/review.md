# Revisão por partes — plano da arqueologia da Horalis

Revisão de `spec.md`, `tasks.md` e `handoff.md` contra o [enunciado oficial](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md), consultado em 2026-11-29, e o `contexto/LEIA-ME.md`. **Cobertura planejada não significa critério já cumprido:** o fork, as ADRs e os demais artefatos ainda não foram implementados. O SHA do base observado foi `683762ff17c93179b597bb06c703a80d82d82d06`; o executor deve reconfirmá-lo.

## Parte 1 — Fontes, fork e restrições

| Critério | Cobertura | Caso de borda e prova exigida |
| --- | --- | --- |
| Fork público real e clone completo | Spec: objetivo/limites; T00; handoff: entradas | Um repositório novo sem vínculo de fork ou clone `--depth` invalida a entrega. Confirmar parent, visibilidade, `main` e histórico completo. |
| Preservar o base e citar hashes existentes | Spec: limites/aceite; T02, T50–T52 | Fixar SHA do upstream antes de editar; inspecionar apenas sua ancestralidade. Rebase, squash ou commits de branch lateral não podem servir como evidência do legado. |
| Só caminhos permitidos podem mudar | Spec: limites/aceite; T50–T52 | `git diff` não mostra arquivos não rastreados. Conferir também `git status --porcelain` e validar em clone novo. |
| Fontes de 2019–2025 e rastros incompletos | Spec: método; T01–T02 | Começar por `contexto/LEIA-ME.md`. O export de 2026 não deve ser tomado como data das decisões. Mensagem Slack ou documento antigo não é prova automática do estado atual. |

## Parte 2 — ADRs e evidência histórica

| Critério | Cobertura | Caso de borda e prova exigida |
| --- | --- | --- |
| 8–16 ADRs atômicas, nome e numeração cronológica | Spec: contrato; T10–T13, T20 | Empates no mesmo dia são livres; status `Proposed`/`Rejected` não justifica ADR fora dos 3 Es. Se houver mais de 16 candidatas válidas, priorizar cobertura e explicar seleção. |
| MADR, status/data literais e seções completas | Spec: contrato; T20–T21 | Plugin pode traduzir `Needs Input` ou status, alterar formato de data ou omitir commits. Conferir valores literais e seções positivas/negativas. |
| Hash, arquivo e data por ADR | Spec: método/contrato/aceite; T10, T21, T50 | Verificar hash no Git, grafia/caminho no HEAD ou histórico e data em commit/rastro **citado na ADR**. Atenção a arquivos removidos ou renomeados e fusos horários de commits perto da meia-noite. |
| Motivos, opções e consequências sem invenção | Spec: método/contrato; T12, T20–T21 | O diff demonstra mudança, não razão. Se a fonte não responder, `Needs Input` com pergunta específica em vez de palpite; seção obrigatória permanece. |
| Divergência, ciclo de vida e relações | Spec: método/contrato; T10, T12, T22 | Registrar duas versões conflitantes do motivo e justificar a fonte escolhida. Substituição/emenda têm links nos dois lados; substituída recebe `Superseded`. Dependências sustentadas também entram. |
| Exclusão dos casos que não pedem ADR | Spec: contrato/índice; T11, T23 | Um candidato descartado no índice é diferente de ADR `Rejected`. Cada descarte exige evidência e justificativa pelos 3 Es. Nenhum descarte pode virar ADR para completar a contagem. |

## Parte 3 — Índice e diagrama de relações

| Critério | Cobertura | Caso de borda e prova exigida |
| --- | --- | --- |
| Linha do tempo completa | Spec: índice; T22–T23 | Conferir número, título, status, data, ordem e link de **todas** as ADRs, inclusive as que já foram substituídas. |
| Mermaid renderizado e equivalente aos metadados | Spec: índice/aceite; T22, T42, T50 | Cada par declarado aparece no grafo; nenhuma seta extra. Conferir também direção/rótulo e renderização real no GitHub. |
| Pelo menos quatro descartes | Spec: índice; T11, T23 | Candidatos devem ser realmente avaliados, cada um com hash ou rastro. Justificativas genéricas como “não é arquitetural” não demonstram a regra dos 3 Es. |

## Parte 4 — HLD e C4 do HEAD

| Critério | Cobertura | Caso de borda e prova exigida |
| --- | --- | --- |
| Dez seções do HLD | Spec: HLD; T30–T31 | Objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos. Onde a fonte não sustenta detalhe operacional, explicitar limite. |
| Retrato atual, containers completos, links para ADRs vigentes | Spec: método/HLD; T30–T31 | Conferir código/rotas/configuração/Compose no HEAD; excluir componentes removidos. Distinguir serviço Docker de container C4 e configuração de desenvolvimento de produção não documentada. |
| C1, C2, C3 atuais com C4-PlantUML | Spec: C4; T32 | C1 contém pessoas e sistemas externos, C2 todos os containers e tecnologia/protocolo em **cada** relação, C3 os componentes da aplicação. App móvel permanece cliente, sem interior inventado. |
| Compilação e coerência entre visões | Spec: C4/aceite; T32, T42, T50 | Compilar desde C1 com `plantuml.jar` oficial; no final usar o mesmo `-checkonly` do avaliador em shell compatível. Revisar conteúdo, não só sintaxe. |

## Parte 5 — README do processo e ferramentas de IA

| Critério | Cobertura | Caso de borda e prova exigida |
| --- | --- | --- |
| Ferramentas, funções e ordem de investigação | Spec: README; T40–T41 | Relatar apenas ferramentas realmente usadas. A ordem narrada deve corresponder ao processo executado. |
| Dois prompts reais em blocos de código | Spec: README; T40–T41 | Guardar a redação original ou adaptação usada e explicar o papel de cada prompt. |
| Dois erros concretos da IA, evidência e correção | Spec: README; T40–T41; handoff | Registrar erro observado, hash/arquivo que o denuncia e correção aplicada. Revisões extras podem revelar erros; se não revelarem dois, o critério permanece pendente e não deve ser inventado. |
| Navegação da entrega | Spec: README; T41 | Indicar ADRs/índice, HLD e C4 com links e ordem de leitura. Link para enunciado pode apontar para README do upstream no SHA base. |
| Plugins do curso são opcionais | T32, T40 | Gerador de ADR requer correções de status, data, `Needs Input` e commits; gerador C4 espera FDD inexistente. Se usado, fornecer inventário do HEAD/HLD e revisar saída. |

## Parte 6 — Validação final e transferência

| Critério | Cobertura | Caso de borda e prova exigida |
| --- | --- | --- |
| Fluxo de oito passos do avaliador | Spec: aceite; T42, T50–T52 | Checagens mecânicas não provam cobertura da lista oculta; revisar manualmente decisões, descartes, relações e arquitetura. |
| Publicação verificável | Spec: aceite; T51–T52; handoff | Clonar a URL pública **após o último push**. Qualquer correção exige novo SHA e nova prova. Reportar SHA remoto efetivamente validado. |
| Sequência solicitada pelo usuário | Handoff: estado/próximo passo | Planejamento em português revisado; agora, tradução fiel de spec/tasks/handoff/review e criação de `en/execute.md`. Na outra sessão, o usuário fornecerá o caminho para executar. |

## Segunda passagem — rastreabilidade das 26 caixas do avaliador

Em cada linha, **coberto** significa que a spec define o contrato e as tasks exigem uma verificação; a aprovação deste plano não equivale à aprovação do artefato futuro.

### ADRs — caixas 1 a 10

| Nº | Exigência individual | Plano e verificação |
| --- | --- | --- |
| 1 | 8–16 arquivos diretos, padrão, 001 contínuo, datas ordenadas | Spec: contrato; T13, T20, T50: listar arquivos, comparar número e datas, permitir empate no dia. |
| 2 | Status/data nos metadados; contexto, opções, decisão e consequências positivas/negativas | Spec: contrato; T20–T21, T50: inspeção de cada arquivo e valores literais. |
| 3 | Uma decisão por ADR | Spec: contrato; T10, T20–T21, T42: comparar matriz de decisões com cada texto, inclusive duas decisões no mesmo commit. |
| 4 | Hash e caminho por ADR, todos existentes | Spec: contrato/aceite; T21, T50: `git cat-file -e` para cada hash e `git log main --oneline -- <caminho>` ou HEAD para cada caminho. |
| 5 | Data citada coincide com commit/rastro e cai na janela da decisão | Spec: método/aceite; T10, T21, T50: primeiro registro, último commit implementador, timestamp/fuso e citação na própria ADR. |
| 6 | Pelo menos oito decisões da lista oculta | Spec: contrato; T10–T13, T42: investigação ampla, matriz e revisão manual. **A lista oculta impede prova antecipada de 100% de cobertura real.** |
| 7 | Nenhuma ADR para caso excluído pelos 3 Es, em qualquer status | Spec: contrato; T11, T20, T23, T42: comparar aprovadas e descartadas, sem usar `Rejected` para contornar a regra. |
| 8 | Substituições, emendas e dependências com links, reciprocidade e `Superseded` | Spec: contrato/ciclo de vida; T10, T22, T42: conferir cada par, direção, status e fonte. |
| 9 | `Needs Input` quando faltam motivo ou alternativas | Spec: método/contrato; T12, T20–T21, T42: pergunta explícita no lugar da resposta não documentada. |
| 10 | Divergência de motivos registrada e fonte escolhida justificada | Spec: método/contrato; T12, T21, T42: confrontar os rastros conflitantes. |

### Índice — caixas 11 a 13

| Nº | Exigência individual | Plano e verificação |
| --- | --- | --- |
| 11 | Lista completa, em ordem, com número/título/status/data/link | Spec: índice; T22–T23, T50: comparar uma a uma com ADRs diretas. |
| 12 | Mermaid renderiza e tem os mesmos pares dos metadados | Spec: índice/aceite; T22, T42, T50: comparação bidirecional de pares e visualização no GitHub. |
| 13 | Quatro descartes com evidência e aplicação dos 3 Es | Spec: índice; T11, T23: conferir hash/rastro e justificativa individual. |

### HLD — caixas 14 a 16

| Nº | Exigência individual | Plano e verificação |
| --- | --- | --- |
| 14 | Dez seções exigidas | Spec: HLD; T31, T42: conferir todas as seções e conteúdo sustentado. |
| 15 | Estado do HEAD, nenhum legado removido como atual, todos containers atuais | Spec: método/HLD; T30–T31, T42: inventário do código e Compose, revisão de mecanismos removidos. |
| 16 | Links para ADRs vigentes das escolhas descritas | Spec: HLD; T31, T42: cruzar escolhas do HLD com status/ciclo de vida das ADRs. |

### C4 — caixas 17 a 19

| Nº | Exigência individual | Plano e verificação |
| --- | --- | --- |
| 17 | Um PlantUML por C1/C2/C3, nome com nível e inclusão C4 | Spec: C4; T32, T50: conferir três arquivos e `!include <C4/...>` ou equivalente. |
| 18 | Os três passam no `-checkonly` oficial | Spec: C4/aceite; T32, T50: executar desde C1 e repetir no conjunto final com Java/jar oficial. |
| 19 | Conteúdo atual de C1, C2 e C3; protocolo/tecnologia em cada relação C2 | Spec: C4; T30, T32, T42: comparação semântica com inventário do HEAD e HLD. |

### README — caixas 20 a 24

| Nº | Exigência individual | Plano e verificação |
| --- | --- | --- |
| 20 | Ferramentas de IA e função de cada uma | Spec: README; T40–T41: conferir relato com registros reais do trabalho. |
| 21 | Ordem de investigação e produção | Spec: README; T40–T41: confrontar narrativa com sequência executada. |
| 22 | Dois prompts usados/adaptados em blocos de código | Spec: README; T40–T41: guardar e transcrever os prompts efetivos. |
| 23 | Dois erros reais, evidência e correção | Spec: README; T40–T41, handoff: registrar saídas erradas e sua refutação. **Não pode ser certificado antes da execução.** |
| 24 | Localização de todos os artefatos e ordem de leitura | Spec: README; T41–T42: conferir links e navegação. |

### Restrições — caixas 25 e 26

| Nº | Exigência individual | Plano e verificação |
| --- | --- | --- |
| 25 | SHA atual do base ancestral da `main` do fork | Spec: limites/aceite; T00, T51–T52: reconferir upstream antes de publicar e executar `git merge-base --is-ancestor`. |
| 26 | Diff fora dos quatro caminhos permitidos é vazio | Spec: limites/aceite; T50–T52: executar o comando exato do avaliador, revisar `git status --porcelain` e repetir no clone remoto. |

### Requisitos fora das caixas

| Tema | Cobertura |
| --- | --- |
| Somente documentação, sem correção de bugs, refatoração ou artefatos excluídos | Spec: limites; T50–T52. |
| Fontes incompletas, divergentes e confiabilidade do contexto exportado | Spec: método; T01, T10–T12, T21. |
| README original substituído, com opção de link para o enunciado | Spec: README; T41. |
| App mobile apenas como cliente externo | Spec: limites; T30–T32. |
| Aplicação opcional de executar; plugins opcionais e suas armadilhas | Spec: limites; T32, T40; handoff: entradas. |
| Entrega URL pública com tudo em `main`, sem rebase/squash/force push no histórico base | Spec: objetivo/limites/aceite; T00, T51–T52. |

## Resultado da revisão

As **26 caixas explícitas** e os requisitos fora delas estão representados no planejamento revisado. Foram corrigidos pontos que poderiam produzir evidência falsa ou insuficiente: varredura de todas as branches, consequências preenchidas por inferência, confusão entre candidato descartado e ADR `Rejected`, data do export versus data da decisão, serviços Docker versus containers C4, glob do PlantUML em shells diferentes, arquivos não rastreados ignorados pelo `git diff`, ciclo de vida de ADRs e avanço do upstream antes da publicação. A cobertura real das decisões da lista interna, a existência de dois erros de IA observados e a correspondência dos diagramas com o HEAD só podem ser confirmadas na execução.
