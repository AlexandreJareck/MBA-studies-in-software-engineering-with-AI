# Handoff — execução do plano aprovado

## Estado desta entrega

Este pacote contém o planejamento aprovado em português e a versão em inglês em `en/`. **Ainda não há fork, alteração no Balcão, execução do baseline nem resultado de testes.** O documento `en/execute.md` recebe o caminho do projeto e instrui outro agente a fazer a implementação completa.

## Entrada que o executor deverá receber

- Caminho absoluto do clone ou diretório onde deve criar o fork/clone, passado pelo usuário no futuro.
- Conta GitHub autenticada para criar o fork público e fazer push. Se já existir URL de fork, verificar parent/visibilidade; caso contrário, criar o fork na fase T00 conforme a etapa de execução.
- Os quatro documentos aprovados e traduzidos, mais `en/execute.md`.
- Acesso a Docker, Git, Node.js LTS e agente de código. No Windows, usar WSL.

## Ordem de leitura e autoridade

1. `ENUNCIADO.md` do [upstream oficial](https://github.com/devfullcycle/mba-ia-desafio-harness-legado/blob/main/ENUNCIADO.md), sobretudo o fluxo do avaliador.
2. `spec.md` aprovado: contratos e critérios de aceite.
3. `tasks.md` aprovado: sequência, evidências e gates de fase.
4. `review.md` aprovado: rastreabilidade do fluxo do avaliador e casos de borda.
5. README, `CLAUDE.md`, código e `kit-gates/README.md` do clone base. Conferir comandos/caminhos do `CLAUDE.md` antes de segui-los, pois ele contém instruções erradas.

## Protocolo do executor

- Começar pelo baseline original descrito no README **antes de editar**. Registrar SHA, comandos, falhas, comportamento HTTP e estado do Git.
- Criar branches/worktrees independentes para agentes; integrar resultados em passos pequenos. É obrigatório usar agentes durante a execução e registrar três erros reais com ajustes de harness e commits, sem inventar incidentes.
- Implementar gates cedo para expor violações; refatorar guiado por eles. Reexecutar o kit após qualquer mudança de configuração. Preservar blackbox oficial e entradas fixas.
- Entregar comandos de subida/parada/gates que funcionem de clone limpo e em duas cópias simultâneas. A saída de `up` é a fonte dos endereços a usar nos testes. Falha parcial deve ser recuperável, `down` deve ser seletivo e idempotente, e o hook deve nascer ativo pela subida do clone novo.
- Integrar e commitar na `main`, fazer push para o fork público e executar todos os passos do fluxo do avaliador em **novo clone dessa URL remota**. Guardar evidências compactas. Se corrigir falhas, repetir commit, push e validação em outro clone; a URL e o SHA finais precisam ser os que passaram.

## Relatório final esperado do executor

Informar URL pública do fork, vínculo com o upstream e SHA remoto testado da `main`; comandos finais de subida, parada e gates; URLs/bancos/pastas das duas cópias de teste; resultado do blackbox oficial em cada uma; resultado de `kit-gates/` e exemplos R1/R2; teste do hook; contagem de linhas do AGENTS.md; três hashes de incidentes publicados; confirmação de clone da URL final e parada seletiva. Apontar qualquer critério que não passou com evidência, sem substituir por suposição.

## Próxima etapa

Passar ao executor o caminho do projeto e `en/execute.md`. O executor deve implementar, validar em clone novo da URL pública e entregar o link do fork e o SHA testado.
