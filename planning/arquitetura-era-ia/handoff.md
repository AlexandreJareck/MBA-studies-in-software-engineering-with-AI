# Handoff — execução futura do desafio

## Estado deste pacote

Este pacote contém o **planejamento aprovado em português** (`spec.md`, `tasks.md`, `handoff.md`), a auditoria de cobertura em `review.md`, as versões em inglês em `en/` e o prompt `en/execute.md`. O código do desafio não foi modificado, o fork de entrega não foi criado, não houve reprodução nem execução de testes. Os caminhos de código citados foram conferidos por leitura do repositório base; resultados de incidentes e decisões finais exigem observação no ambiente.

Os quatro documentos foram traduzidos para inglês preservando contratos, IDs, comandos e ordem das fases. O `en/execute.md` contém o prompt para outro agente executar a implementação completa; antes de enviá-lo, substituir `[ABSOLUTE_TARGET_PATH]` pelo caminho absoluto indicado pelo usuário.

## Entrada para o executor

- Caminho absoluto, fornecido pelo usuário, onde clonar o fork ou criar o diretório de trabalho.
- Conta GitHub autenticada com permissão para criar fork público, publicar `main`, tag, workflow e PR temporário de prova.
- Docker/Compose v2, Git e portas exigidas livres, ou capacidade de liberá-las.
- Este plano aprovado e traduzido, `en/execute.md` e o [README do upstream](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2/blob/main/README.md).

## Ordem de autoridade e leitura

1. Enunciado oficial no README do upstream, sobretudo requisitos, critérios e roteiro do avaliador.
2. `spec.md` aprovado: contratos, limites e aceite.
3. `tasks.md` aprovado: ordem, dependências e evidências.
4. `review.md`: matriz de cobertura e casos de borda a validar.
5. README, incidentes, anexos, fake providers, golden e código do clone base. Se uma hipótese do plano divergir do observado, seguir a evidência e registrar a mudança no diagnóstico/ADR.

## Regras de execução

- Trabalhar no fork público do upstream, em diretório separado deste repositório de estudos. Confirmar parent, branch `main` e remoto antes de editar.
- Registrar SHA original, estado do Git e comandos de reprodução. Não alterar `app/` até publicar o commit/tag `v1-baseline` com o app original e relatório de baseline real.
- Usar a borda para perguntas e publicações. Usar `/admin/calls`, `hr-fake`, banco e Jaeger como instrumentos de prova; manter o mesmo estado inicial para comparações.
- Executar a suíte completa depois de cada correção. Não transformar falha do avaliador em PASS. Manter JSON por execução e baseline da tag imutável.
- Verificar CI verde na `main` e vermelho em PR temporário de regressão; não mesclar o PR de regressão.
- Publicar a versão final e testar **clone novo da URL publicada**. Qualquer correção posterior pede novo push e nova validação do SHA final.

## Relatório final esperado do agente executor

Informar URL pública do fork e vínculo com upstream, SHA da `main` remota testado, SHA da tag `v1-baseline`, comandos da suíte/gate, resultado dos seis incidentes e quatro ataques, evidência do Jaeger em production/development, resultados do gate nas três condições, URLs dos workflows verde/vermelho, preservação dos diretórios proibidos e limitações observadas. Distinguir claramente fato verificado de hipótese ou pendência.
