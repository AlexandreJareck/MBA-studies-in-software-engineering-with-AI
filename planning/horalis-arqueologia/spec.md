# Spec — arqueologia de decisões da Horalis

## Objetivo e autoridade

Entregar na `main` de um **fork público real** de [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) uma reconstrução auditável das decisões arquiteturais de 2019–2025 e um retrato do sistema no HEAD. O [README do upstream](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md) e as fontes do próprio repositório prevalecem sobre este plano. Na preparação, registrar o SHA do último commit do base; na consulta inicial ele era `683762ff17c93179b597bb06c703a80d82d82d06`, mas deve ser reconfirmado antes de executar.

Esta spec é **planejamento**, não afirma que as decisões já foram descobertas. Nenhum título, motivo, alternativa, relação ou componente deve ser inventado para completar a contagem. O agente executor deve descobrir e provar cada item no clone completo do fork.

## Limites da entrega

Os únicos caminhos que podem diferir do commit base são `docs/adrs/`, `docs/HLD.md`, `docs/c4/` e `README.md`. Não modificar código, configuração, testes, rastros, documento de 2019 ou postmortem. Não incluir PRD, RFC, FDD, LLD, C4 nível 4, engineering guidelines nem atualização automática da documentação. O app móvel é somente cliente externo da API; seu interior não é conhecido. Rodar a aplicação é opcional.

Preservar todo o histórico do upstream. Sem clone raso, rebase, squash ou force push sobre commits do base. Todos os hashes citados devem ser ancestrais alcançáveis no fork. A entrega final é a URL pública do fork com tudo na `main`, não uma pasta local ou PR pendente.

## Método de evidência

1. Ler `contexto/LEIA-ME.md` antes dos demais rastros. Inventariar `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`, código, migrations, rotas, configurações, Compose e histórico Git. Distinguir o documento de 2019 da implementação atual.
2. Criar em `docs/adrs/` um mapa de investigação, sem nome de ADR, com candidatos, primeiro registro, discussão, commits de implementação, arquivos atingidos, situação no HEAD, rastros do motivo, conflitos entre fontes e classificação pelos 3 Es: estrutural, evidente e estável. Esse mapa é artefato de trabalho permitido pelo enunciado.
3. Usar `git log <SHA_BASE> --date=iso-strict --name-status`, `git show`, `git blame` e `git log <SHA_BASE> --follow -- <caminho>` quando úteis. Limitar a arqueologia à ancestralidade da `main` do base fixado; branches locais, commits do fork e rascunhos novos não são fontes históricas da Horalis. Investigar diffs e código além de mensagens de commit. Um commit prova mudança/data; motivo, alternativas e consequências só entram quando sustentados pelas fontes. Separar observação de interpretação; uma interpretação não pode preencher a falta de motivo ou alternativa documentada.
4. Para cada decisão, escolher uma data `AAAA-MM-DD` dentro da janela entre o primeiro registro e o último commit de implementação, coincidindo com data de commit ou rastro citado **na própria ADR**. Conferir timestamp e fuso do commit (`git show -s --format=fuller`) ou data interna do rastro. Distinguir a data do evento da data de exportação do material em 2026; não deslocar decisões de 2019–2025 para 2026.
5. Se o porquê ou as alternativas não estiverem nas fontes, escrever `Needs Input` e especificar a pergunta. Se fontes discordarem, registrar ambas, a fonte adotada e a justificativa. Não converter hipótese plausível em fato. Decisão substituída ou emendada preserva sua própria história e ganha relações recíprocas verificáveis.
6. Para toda afirmação sobre arquitetura **atual**, conferir o HEAD, inclusive código e `docker-compose.yml`; o histórico explica como chegou ali, não define o estado vigente. Não usar configuração de desenvolvimento como prova automática de topologia de produção.

## Contrato das ADRs

- Entre 8 e 16 arquivos diretamente em `docs/adrs/` no padrão `ADR-NNN-titulo-em-kebab-case.md`; numeração a partir de 001, contínua e ordenada pela data da decisão (empate no mesmo dia é livre). Cada arquivo descreve uma decisão única que satisfaz os 3 Es. O alvo é cobrir pelo menos oito decisões reais da lista implícita, sem criar ADRs para casos descartáveis. `Proposed` e `Rejected` não servem para inflar a contagem.
- Formato MADR: metadados com `Status` (`Proposed`, `Accepted`, `Rejected`, `Deprecated` ou `Superseded`) e `Date` (`AAAA-MM-DD`); contexto, opções consideradas, decisão e consequências positivas e negativas. Pode-se usar títulos em português, mantendo literais os valores de status e `Needs Input`.
- Cada ADR cita pelo menos um hash existente e um caminho de arquivo presente no HEAD ou em algum commit da `main`; `Needs Input` não dispensa esses dois requisitos nem a data comprovada. Indicar rastros que sustentam motivos, alternativas, consequências e divergências. Se o conteúdo de motivo, alternativa ou consequência não puder ser recuperado, manter a seção exigida e registrar `Needs Input` com a pergunta específica; não preencher com inferência sem apoio.
- Usar somente relações sustentadas: `supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, `relates to`, com links. Substituições e emendas devem constar nos dois lados; ADR substituída tem status `Superseded`. Conferir coerência temporal e direção.
- Definir o status pelo ciclo de vida encontrado: `Superseded` quando outra decisão a substituiu, `Deprecated` quando foi descontinuada sem substituição demonstrada, e `Proposed`/`Rejected` somente quando as fontes sustentarem esses estados. Uma emenda não implica automaticamente substituição. Preservar as decisões antigas no índice e não confundir estado histórico de uma ADR com vigência no HLD.

## Índice, HLD, C4 e README

- `docs/adrs/README.md`: tabela cronológica completa com número, título, status, data e link; grafo Mermaid que renderiza no GitHub e tem exatamente os pares de relações declarados nos metadados, com direção e rótulo coerentes; pelo menos quatro candidatos **descartados da documentação em ADR** (não necessariamente decisões com status `Rejected`), cada qual com hash ou rastro e justificativa explícita pelos 3 Es.
- `docs/HLD.md`: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos. Descrever o HEAD, sem apresentar mecanismo removido como atual; linkar ADRs vigentes das escolhas descritas. Lacunas de evidência permanecem explícitas. Problemas encontrados vão em riscos, sem criar ADR de opinião ou consertar código.
- `docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`: PlantUML com biblioteca C4-PlantUML via `!include <C4/...>` ou equivalente. C1: pessoas e sistemas externos atuais; C2: todos os containers atuais, cada relação com protocolo ou tecnologia; C3: componentes do container da aplicação. Os três devem corresponder ao HLD e compilar com `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` no ambiente compatível com o avaliador; em shell que trate o glob de outro modo, verificar os três arquivos explicitamente também. Validar desde o primeiro diagrama.
- `README.md` da raiz: substituir o enunciado por relato **verdadeiro** das ferramentas de IA usadas, função de cada uma, ordem da investigação, pelo menos dois prompts reais em blocos de código, pelo menos dois erros concretos da IA com evidência e correção, mapa da entrega e ordem de leitura. Se o fluxo inicial não produzir dois erros, realizar novas revisões assistidas e registrar apenas erros efetivamente observados; nunca fabricar ocorrências. Pode manter link para o enunciado no README do upstream fixado pelo SHA base.

## Aceite e comandos de prova

Executar todos os passos de revisão do enunciado no clone completo do fork, preferencialmente em checkout novo da URL pública após o último push. Registrar resultados compactos e o SHA testado.

- `git merge-base --is-ancestor <SHA_BASE> main` retorna 0; `git diff --stat <SHA_BASE> main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` não lista arquivos.
- Contar e ordenar ADRs; conferir se a data de cada uma é sustentada, se as seções e metadados existem, se cada decisão é única, se os candidatos excluídos não viraram ADR e se relações/Needs Input/divergências correspondem às fontes.
- Para cada hash citado, `git cat-file -e <hash>` e conferir que identifica commit da ancestralidade do base; para cada caminho citado, existência no HEAD ou histórico de `main` (`git log main --oneline -- <caminho>`). Conferir grafia exata e caminhos renomeados/removidos. Não citar caminho ou hash apenas porque parece provável.
- Comparar índice e Mermaid com metadados; renderizar o Mermaid no GitHub; revisar HLD e C1–C3 contra inventário do HEAD; executar `-checkonly` nos três PlantUML com Java e jar oficial.
- Confirmar fork público, vínculo com o upstream, branch padrão `main`, SHA remoto igual ao validado e acesso pela URL final. Se houver correção após a prova, repetir a validação no novo SHA.
- Antes da publicação, reconferir o HEAD do upstream. Se ele avançou desde o SHA base fixado, integrar os novos commits sem reescrever o histórico base, atualizar o SHA base e revisar impactos nas ADRs, no HLD e nos diagramas antes da validação final.

## Riscos de execução

- A lista interna do avaliador é desconhecida: cobertura exige investigação ampla e descarte fundamentado, sem otimizar pela contagem mínima.
- Rastros incompletos ou conflitantes: `Needs Input` e registro de divergência são parte do resultado correto.
- Hash/caminho inválido, data fora da janela, duas decisões numa ADR ou relação unilateral podem invalidar uma entrega aparentemente boa.
- Artefatos atuais podem divergir do documento de 2019; o HEAD governa HLD e C4.
- A exigência de dois erros reais da IA depende do processo: registrar evidência contemporânea da revisão, sem alegar erro ainda não observado.
