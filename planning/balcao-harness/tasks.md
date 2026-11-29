# Tasks — implementação do harness do Balcão

Cada tarefa só está concluída com a evidência indicada. Guardar os comandos, resultados e hashes no registro de execução do futuro fork. A ordem respeita dependências; trabalho em paralelo só começa depois da linha de base.

## Fase 0 — Preparação e baseline

- [ ] T00. Confirmar acesso à conta GitHub que receberá a entrega; criar **fork público** do repositório base nessa conta (não um repositório novo sem vínculo com o upstream), com branch padrão `main`. Se já houver fork, confirmar que aponta para o base correto. Clonar o fork no WSL/Linux/macOS, configurar `origin` para o fork e `upstream` para o base, verificar permissão de push na `main` e registrar URLs e SHA do upstream. Não trabalhar no repositório de estudos nem alterar a suíte oficial.
- [ ] T01. Conferir os caminhos e comandos citados no `CLAUDE.md` original (`npm run migrate`, `api/src/controllers/`, `api/tests/`) e registrar divergências.
- [ ] T02. **Antes de editar**, subir uma vez exatamente pelo README original, com API, worker e front; fazer login e observar chamado/anexo; rodar unitários e blackbox oficial. Registrar falhas preexistentes, portas, processos e contagens da seed. Se o baseline não subir, registrar causa e reproduzir o máximo possível antes da primeira mudança.
- [ ] T03. Mapear `process.env`, `import.meta.env`, URLs/portas fixas, imports proibidos, ciclos, arquivos/exports/dependências mortos e scripts existentes. Registrar respostas da API relevantes para preservar contrato.

**Saída:** diagnóstico datado, SHA base e contrato de comparação. Gate para avançar: baseline observado e pontos de isolamento identificados.

## Fase 1 — Contrato dos gates, antes das refatorações

- [ ] T10. Definir comando único (sugestão: `npm run gates` na raiz), formato de relatório final e execução de todas as regras sem short circuit. Formalizar o mapeamento diagnóstico → ID/caminho.
- [ ] T11. Configurar G1, G2 e G3 para API e web, incluindo arquivos novos; instalar via lockfile (`npm ci`) e manter compatibilidade Node LTS. Os unitários continuam rodando sem banco, mesmo após centralizar configuração.
- [ ] T12. Configurar G4–G9 com análise de imports que alcance `import type`, aliases, imports relativos, subpaths de pacote e ciclos; configurar G10 para arquivos, exports de valor/tipo e dependências em ambos os pacotes. Incluir arquivos novos não alcançados por entrypoints e configurar entradas legítimas (API, worker, seed, Vite e testes) sem excluir `src/`. Provar que falsos positivos não são resolvidos por supressão/exclusão.
- [ ] T13. Implementar R1 e R2, registrar motivação e exemplos de violação versionados. Fazer os exemplos falharem e aparecerem no resumo.
- [ ] T14. Com a linha de base ainda vermelha, validar detecção com violações controladas e guardar diagnósticos; o kit oficial exige linha de base verde. Assim que T22 deixar os gates verdes, commitar, confirmar `git status` limpo e rodar `bash kit-gates/verificar.sh . "<comando>"` para cada regra e no conjunto; repetir após cada mudança de configuração. Conferir se o resumo final cita ID e arquivo da violação, não apenas o log bruto da ferramenta.

**Saída:** gates que apontam violações reais do legado e exemplos próprios reproduzíveis. Gate para avançar: nenhuma regra depende de nome específico do kit.

## Fase 2 — Refatoração guiada pelos gates

- [ ] T20. Centralizar leitura de ambiente em `api/src/config/` e `web/src/config/`; passar configuração para consumidores mantendo defaults observáveis e modo fake.
- [ ] T21. Tirar imports de repositórios e Prisma de `api/src/http/` com composição de dependências fora de HTTP; tirar Express, Multer e módulos HTTP de `services/` via DTOs/tipos de domínio e mapeamento de erro na borda HTTP. Preservar mensagens/status de erro, autorização, validação e formato dos anexos.
- [ ] T22. Limitar `openai` a `integrations/`; centralizar a instância Prisma usada pelo worker; resolver ciclos, código morto, imports/exports/dependências sem uso, tipos e lint sem desabilitar regras. Preservar entradas e pastas fixas. Confirmar que o modo `openai` continua compilando, mesmo sem chave nos testes.
- [ ] T23. Após cada grupo de mudanças, rodar unitários e blackbox oficial contra a API levantada; comparar status, corpo e erros. Ajustar sem criar feature.

**Saída:** `gates` verde e blackbox oficial verde no ambiente individual. Gate para avançar: nenhuma supressão e nenhum arquivo de `src/` fora da análise.

## Fase 3 — Ambiente reproduzível e isolado

- [ ] T30. Criar comando de subida e parada na raiz. Instalação determinística por `npm ci`, configuração local ignorada, identidade estável pelo caminho canônico completo da worktree, alocação de portas livres e diferentes, Compose/volume ou banco exclusivo e diretório de anexos exclusivo. Proteger corridas de alocação e registrar recursos/PIDs por cópia; testar duas worktrees com o mesmo nome em diretórios pais distintos.
- [ ] T31. Aplicar migrations, gerar Prisma Client, tornar seed idempotente para usuários e tickets de exemplo sem apagar dados nem reverter ticket triado, iniciar API/worker/front separados, esperar health/readiness e imprimir URLs, banco e anexos. Conferir as três contas, três tickets de exemplo e ausência de duplicatas antes/depois da segunda subida.
- [ ] T32. Fazer a subida repetida ser segura: detectar processos e banco da mesma cópia, corrigir apenas recursos faltantes e preservar seed. Testar processo parcial/morto, falha de start e recuperação. A parada confere identidade de PID, encerra processos filhos/grupos da API, worker e front e o Compose da worktree atual, funciona duas vezes seguidas e permite nova subida sem perder dados/anexos.
- [ ] T33. Verificar duas worktrees simultâneas: portas, banco, anexos e worker diferentes; cada front acessa sua API pelo navegador, sem erro de CORS; chamado e anexo ficam isolados; triagem em até 15 segundos; blackbox oficial passa nas duas. Parar a segunda, confirmar `/api/health` da primeira, reiniciar a segunda e parar ambas.

**Saída:** logs e prova de duas cópias simultâneas, subida repetida e parada seletiva.

## Fase 4 — Hook e documentação que o agente usa

- [ ] T40. Versionar hook `pre-commit` e ativá-lo durante a subida (`core.hooksPath` ou mecanismo equivalente por clone/worktree). Em clone novo, verificar bloqueio de commit com erro de tipo e depois com variável sem uso, conforme fluxo oficial; confirmar que o commit não foi criado e limpar os arquivos de teste.
- [ ] T41. Escrever `AGENTS.md` com até 60 linhas e `CLAUDE.md` apenas encaminhando para ele. Abrir nova sessão de agente após a troca para confirmar que recebe instruções atuais.
- [ ] T42. Reescrever README com todas as seções exigidas, comandos reais, tabela de gates/ferramentas, isolamento, exemplos R1/R2 e incidentes.
- [ ] T43. Durante a execução com agentes, registrar pelo menos três erros **reais** e uma mudança de harness para cada um. Primeiro commitar cada correção de script/gate/hook/documento; depois acrescentar seu hash verificável em `docs/incidentes.md` e commitar o registro. Confirmar que os três commits de correção aparecem no histórico da `main` publicada.

**Saída:** documentação navegável, hook ativo e três incidentes com `git show --stat <hash>` válido.

## Fase 5 — Ensaio do avaliador e entrega

- [ ] T50. Integrar branches de agentes na `main` local, resolver conflitos, executar gates e blackbox, commitar tudo e fazer `git push origin main`. Conferir no GitHub que o fork é público, tem o base como parent, usa `main` e que o SHA remoto coincide com o local.
- [ ] T51. Em pasta nova, **clonar a URL pública publicada em T50**, sem arquivos ignorados, e repetir o fluxo do avaliador em duas worktrees. Rodar blackbox do upstream em ambas, `kit-gates/` completo e R1/R2. Conferir `git grep` sem supressões, cobertura integral de `src/`, `wc -l AGENTS.md`, comandos/caminhos documentados, entradas fixas, hook e hashes dos incidentes.
- [ ] T52. Se T51 apontar falha, corrigir na branch de trabalho, integrar, commitar, fazer `git push origin main` e **repetir T51 em novo clone do novo SHA**. Só então fornecer URL pública do fork, SHA remoto efetivamente testado, evidência dos testes e eventuais limitações reais. Não declarar conclusão com verificação pendente.

## Organização sugerida para agentes na execução

Depois de T02, o agente de gates estabelece T10–T12 e integra o contrato inicial. A partir daí, um agente pode cuidar de ambiente (T30–T32) e outro da refatoração (T20–T22), em worktrees próprias, enquanto o agente de gates completa T13 e os diagnósticos. Integrar em sequência curta e rodar blackbox após cada integração. O responsável pela integração mantém T14, T23, T33 e T50–T52, resolve conflitos e registra incidentes de erros realmente observados. Não fazer commits concorrentes na mesma branch; cada worktree usa branch própria até integrar na `main`.

## Riscos que exigem prova específica

- Type-only imports e arquivos novos podem escapar de ferramentas configuradas só para `tsc` ou para arquivos alcançáveis por uma entrada. Validar com kit e casos novos.
- A seed pode passar no segundo `up` e ainda duplicar tickets ou sobrescrever senha/dados; conferir contagens e login após repetição.
- Portas diferentes sem CORS e URL de API corretos dão dois fronts que conversam com o mesmo backend; testar pelo navegador e pelo banco.
- Um `down` global, PIDs obsoletos ou Compose project name compartilhado podem matar a outra cópia; testar parada seletiva com health da primeira.
- Um comando de gates pode retornar sucesso quando `tsc`, ESLint ou analisador falha antes de produzir diagnósticos; testar falha de ferramenta e exigir código não zero.
- O kit injeta dependência só no `package.json` e arquivos não alcançados pela aplicação; conferir cobertura de G10 e de todos os arquivos novos sem depender da mudança no lockfile.
- O hook pode ser configurado no clone de desenvolvimento e faltar no clone do avaliador; testar ativação exclusivamente pelo comando de subida no clone novo.
- O fork pode estar privado, sem vínculo com o upstream, ou a `main` remota pode não conter os commits testados; confirmar visibilidade, parent, branch e SHA no GitHub e testar um clone da URL entregue depois do último push.
- A estimativa de 5–8 horas é referência do desafio, não promessa; refatoração de G4/G6 e validação em clone limpo são o caminho crítico.
