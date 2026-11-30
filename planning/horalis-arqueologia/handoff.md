# Handoff — execução após aprovação

## Estado desta entrega

Este pacote contém o planejamento em português, revisado e liberado pelo usuário para tradução e preparação da execução. Não foi criado fork da Horalis, não foram escritas ADRs, HLD, C4 nem README da entrega, e nenhuma decisão do legado foi declarada como descoberta. As versões em inglês de `spec.md`, `tasks.md`, `handoff.md` e `review.md`, junto com `en/execute.md`, formam o pacote para o agente executor. O usuário informará o caminho absoluto de trabalho na sessão de execução.

## Entradas do futuro executor

- Caminho absoluto fornecido pelo usuário para o fork/clone ou diretório onde criá-lo.
- Acesso à conta GitHub que terá o fork público e permissão de push na `main`.
- `en/spec.md`, `en/tasks.md`, `en/handoff.md`, `en/review.md` e `en/execute.md`.
- Git com histórico completo; Java e `plantuml.jar` oficial para o check dos diagramas. Docker/Compose é opcional para inspecionar a aplicação.

## Ordem de autoridade e leitura

1. [Enunciado no README do upstream](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md), reconfirmado no início da execução.
2. Fontes no clone completo: `contexto/LEIA-ME.md`, demais rastros, código, Compose e histórico Git.
3. Spec aprovada para requisitos e aceite; tasks para ordem e gates; review para rastreabilidade das 26 caixas; este handoff para transferência de contexto.
4. Ao encontrar conflito entre plano e fontes atuais, não resolver por palpite. Registrar a diferença, seguir o enunciado oficial e comunicar o ajuste necessário.

## Protocolo de execução

O agente deve primeiro confirmar fork, histórico e SHA base. Investigar somente a ancestralidade desse SHA e construir a matriz de evidências antes de fixar títulos ou quantidade de ADRs. Para cada afirmação de motivo, perguntar qual rastro a sustenta; para cada afirmação de estado atual, conferir o HEAD. Pode usar IA para localizar candidatos e redigir rascunhos, mas validação de fonte é obrigatória. O README exige pelo menos dois erros de IA **reais e comprováveis**; não simular falhas nem atribuir à IA algo que não ocorreu. Se esse critério continuar pendente após novas revisões, reportar a pendência.

O agente publica somente os caminhos permitidos na `main` do fork. Verifica hashes, caminhos, datas, numeração, relações, Mermaid, HLD, PlantUML, ancestralidade do base e diff restrito. Depois do push, valida em novo clone da URL pública. Toda correção exige nova publicação e nova verificação do SHA final.

## Relatório final exigido

URL pública do fork, SHA da `main` efetivamente testado e SHA do base; contagem e faixa temporal das ADRs; resultado das verificações de hash/caminho/data e relação/índice; resultado do check PlantUML e inspeção do Mermaid; confirmação de ancestralidade, diff restrito, fork público e clone remoto; lacunas `Needs Input` relevantes e qualquer critério ainda não atendido, com evidência. Não declarar conclusão se a checagem remota ficou pendente.

## Próximo passo combinado

Entregar as versões em inglês e o `en/execute.md` ao usuário. Na outra sessão, o usuário informa o caminho de trabalho no prompt de execução; o agente executor realiza a implementação completa.
