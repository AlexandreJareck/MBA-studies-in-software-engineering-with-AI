# Revisão de cobertura — desafio Harness do Balcão

Revisão do planejamento contra o enunciado fornecido e os arquivos do repositório base. **Cobertura aqui significa requisito planejado, não implementação validada.** Nenhum teste do Balcão foi executado nesta etapa.

## Rastreabilidade com o fluxo do avaliador

| Passo | O que o avaliador verifica | Cobertura no plano |
| --- | --- | --- |
| 1 | Clone limpo; `up` completo; saída de endereços/banco/anexos; segundo `up`; login. | Spec ambiente 1–5; T00, T30–T32, T51. |
| 2 | Duas worktrees simultâneas com portas, banco e anexos distintos. | Spec ambiente 3–4; T30, T33, T51. |
| 3 | Cada front acessa sua API; chamado, anexo e worker isolados; triagem em até 15 s. | Spec ambiente 2–3 e aceite; T33. |
| 4 | Blackbox **do upstream** passa nas duas APIs sem chave. | Spec contratos/aceite; T02, T23, T33, T51. |
| 5 | Gates passam e bloqueiam novas violações G1–G10, com resumo `ID arquivo`, sem parar cedo. | Spec gates; T10–T14, T20–T22, T51. |
| 6 | Duas regras próprias motivadas, com exemplos versionados que falham. | Spec R1/R2; T13, T42, T51. |
| 7 | Hook ativo após `up` bloqueia tipo e lint em clone novo. | Spec hook; T40, T51. |
| 8 | Sem supressões nem `src/` excluído. | Spec gates/aceite; T12, T22, T51. |
| 9 | `down` seletivo; a outra API vive; nova subida da cópia parada funciona. | Spec ambiente 4; T32–T33, T51. |
| 10 | AGENTS <=60 linhas; CLAUDE aponta; comandos/caminhos; incidentes e README. | Spec documentação; T41–T43, T51. |
| 11 | Entradas e pastas fixas preservadas. | Spec contratos; T22, T51. |

## Entrega no GitHub: condição de conclusão

O desafio exige uma URL, não somente uma pasta pronta. T00 cria ou confirma um **fork público real** do upstream na conta do responsável e verifica que `origin` aponta para ele. Os agentes podem trabalhar em branches, mas T50 integra e envia todos os commits para a `main` remota. T51 clona **essa URL publicada** em diretório vazio e executa os 11 passos. Se houver ajuste, T52 exige novo commit, push e nova validação em outro clone. A entrega só termina quando URL pública, parent upstream, branch padrão `main` e SHA remoto testado coincidirem. Os hashes dos incidentes também precisam estar no histórico publicado.

## Casos de borda que precisam de prova

1. **Subida duplicada:** `up` não deve gerar segunda API/worker/front, duplicar tickets ou redefinir um ticket que o worker já triou. Login das três contas permanece válido.
2. **Falha parcial:** banco sobe mas API falha, ou API sobe mas front/worker falha; `up` seguinte recupera a cópia sem duplicar processos, e `down` limpa o que pertence a ela.
3. **Porta ocupada e corrida:** duas subidas em paralelo ou porta escolhida ocupada entre descoberta e bind; alocar/repetir sem matar processo alheio. Diretórios com mesmo nome em pais diferentes não podem compartilhar identidade de Compose.
4. **Parada segura:** PID reaproveitado não pode causar término de processo alheio; `down` duas vezes deve funcionar e deixar a outra worktree e seus dados intactos. `down`/`up` não deve apagar anexos nem banco da mesma cópia.
5. **Front correto:** portas distintas não bastam. Login e criação de chamado pelo navegador devem confirmar URL de API e CORS específicos de cada front.
6. **Gates sobre código novo:** arquivos órfãos, exports de tipo, `import type`, alias, import relativo, import `openai` por subpath, ciclo novo e dependência adicionada só ao `package.json` precisam ser vistos. G1/G2/G3/G10 devem produzir linha de arquivo utilizável.
7. **Falha de ferramenta:** erro de execução de `tsc`, lint, Vitest ou analisador deve retornar não zero; o orquestrador ainda tenta as demais regras e não inventa diagnóstico de arquivo.
8. **Kit limpo:** `kit-gates/` só fornece resultado válido quando gates já passam sem violação e `git status` começa limpo. Repetir após cada alteração de configuração de gate.
9. **Hook no clone novo:** configuração local do clone de desenvolvimento não prova a entrega; ativação vem de `up`, e commits de teste devem ser recusados sem sujar a `main` final.
10. **Contrato HTTP:** ao separar HTTP/serviços, preservar mensagens e códigos de erro, upload/download, autorização, serialização de datas, sugestão fake e triagem. O modo OpenAI apenas precisa continuar compilando.
11. **Documentação confiável:** cada comando do AGENTS e do README roda a partir da pasta declarada; todo link/caminho existe. Três incidentes exigem erro observado, ajuste real e hash de commit que altera harness.
12. **Entrega remota:** sucesso na worktree local não prova o fork. Confirmar acesso anônimo à URL, parent correto, SHA da `main` e ausência de commits locais não enviados; reproduzir a avaliação a partir da URL final.
13. **Processos filhos:** wrappers `npm` podem deixar processos Node vivos após matar só o PID pai. A parada precisa encerrar toda a árvore/grupo que iniciou e preservar processos de outras cópias.
14. **Configuração e unitários:** mover `process.env` para `config/` não pode tornar os unitários dependentes de banco ou de `.env`; preservar injeção/defaults de teste e compilar modo OpenAI sem chave.
15. **Incidentes reais:** se houver menos de três erros de agentes com correção de harness e commit, a entrega ainda não atende ao desafio. Continuar o trabalho real dos agentes e registrar somente erros efetivamente observados; não criar falhas artificiais para preencher o registro.

## Decisões abertas deliberadamente

- Ferramentas exatas de lint, grafo de imports e código morto; só ficam definidas depois de prova com o kit e casos adicionais.
- Nome exato dos comandos `up`, `down` e `gates`; devem ser únicos e iguais em README, AGENTS e relatório.
- Modelo de isolamento do Postgres (instância por worktree ou banco por worktree). O resultado obrigatório é banco e porta efetivamente isolados, com identificação impressa no `up`.
- Mecanismo de processo em segundo plano e registro de PIDs; precisa funcionar em Linux/macOS e sobreviver ao fim do terminal que invocou `up`.
- Ferramenta operacional para criar o fork e fazer push (GitHub web, CLI ou API disponível ao executor). O resultado exigido é verificável no GitHub; o avaliador não depende dessa ferramenta.

Essas decisões são de implementação, não lacunas de requisito. Se o baseline mostrar uma restrição nova, atualizar a spec e a matriz antes de executar uma solução que mude o contrato.
