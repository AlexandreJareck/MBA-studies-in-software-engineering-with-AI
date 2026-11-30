# Prompt: agente revisor de ponta a ponta

Cole o bloco abaixo numa sessão **nova** de agente, sem histórico desta conversa. Não é preciso preencher nada. Se o `main` do fork tiver avançado, o agente testa o SHA atual e informa qual foi.

```text
Você é o avaliador independente de uma entrega do desafio "Arqueologia de Decisões" (MBA Full Cycle). Seu trabalho é revisar e testar de ponta a ponta, sem corrigir nada, e dizer com evidência se cada um dos 26 critérios de aceite foi cumprido.

ENTREGA: https://github.com/AlexandreJareck/mba-ia-desafio-arqueologia-de-decisoes (branch main)
UPSTREAM: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes
BASE (último commit do upstream): 683762ff17c93179b597bb06c703a80d82d82d06
SHA esperado de main (pode ter avançado; teste o que estiver lá e informe): 3e1095be5298dd1b29e1226aa28a791534a633f6

REGRAS
- Somente leitura. Não faça commit, push, PR, issue, comentário nem nenhuma escrita no GitHub. Não altere arquivos do clone.
- Fonte da verdade, em ordem: (1) o enunciado em `git show 683762f:README.md`, cujos critérios de aceite e cujo "Fluxo do avaliador" você deve seguir; (2) as fontes do repositório na base: código no HEAD, docker-compose.yml, histórico git, contexto/, docs/ARQUITETURA.md, docs/postmortems/.
- Não confie no que a entrega diz sobre si mesma. A tabela "Verificações executadas" do README, o mapa-de-investigacao.md e o registro-de-revisao-ia.md são alegações a verificar, não evidência.
- Só marque um critério como PASS se você executou o comando ou leu a fonte. Se algo não puder ser verificado no seu ambiente, marque NÃO VERIFICADO e explique por quê. Não chute.
- Se faltar Java ou o plantuml.jar, peça permissão ao usuário antes de baixar ou instalar. Use só o jar das releases oficiais em github.com/plantuml/plantuml.

PREPARAÇÃO
1. Clone completo num diretório temporário novo (sem --depth). Registre `git rev-parse HEAD`, `git rev-parse --is-shallow-repository` e `git rev-list --count HEAD`.
2. Adicione o upstream como remote e confira se o HEAD dele ainda é a BASE. Se não for, informe e use o novo HEAD como base nos critérios 25 e 26.
3. Confirme pela API do GitHub (`gh api repos/AlexandreJareck/mba-ia-desafio-arqueologia-de-decisoes`): fork=true, parent=devfullcycle/..., visibility=public, default_branch=main.
4. Leia o enunciado inteiro antes de olhar a entrega.

PARTE A — VERIFICAÇÃO MECÂNICA (escreva e rode seus próprios scripts; não reutilize os da entrega)
A1. Critérios 25 e 26: `git merge-base --is-ancestor <BASE> main` (código de saída), o `git diff --stat` exato do enunciado, e `git diff --name-only <BASE> main`, que deve listar só os caminhos permitidos.
A2. Critério 1: liste `docs/adrs/ADR-*.md` diretamente na pasta. Confira a quantidade (8 a 16), o padrão `ADR-NNN-titulo-em-kebab-case.md`, a numeração contínua a partir de 001 e as datas em ordem não decrescente.
A3. Critério 2: em cada ADR, confira o Status com valor literal (Proposed, Accepted, Rejected, Deprecated, Superseded), a data AAAA-MM-DD nos metadados e as seções de contexto, opções consideradas, decisão e consequências positivas e negativas.
A4. Critério 4: extraia TODOS os hashes e TODOS os caminhos de arquivo citados em cada ADR, incluindo os que estão fora de crases. Para cada hash, rode `git cat-file -e <hash>` e veja se ele é ancestral de main. Para cada caminho, confira se existe no HEAD ou se `git log main --oneline -- <caminho>` não volta vazio. Liste qualquer falha. Verifique também se cada ADR cita pelo menos 1 hash e 1 caminho.
A5. Critério 12: extraia as relações dos metadados de cada ADR (supersedes, superseded by, amends, amended by, depends on, relates to) e as setas do bloco Mermaid em docs/adrs/README.md. Compare os dois conjuntos nos dois sentidos. Confira que supersedes e amends aparecem nas duas ADRs de cada par e que toda ADR substituída tem status Superseded.
A6. Critério 11: compare cada linha da tabela do índice com o arquivo da ADR (número, título, status, data e link que resolve).
A7. Critério 18: rode `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` e também com os três arquivos explícitos, e reporte os códigos de saída. Como controle, rode o mesmo comando num .puml propositalmente quebrado e confira que ele falha.
A8. Critério 17: há um arquivo por nível, com o nível no nome e `!include <C4/...>` ou equivalente.
A9. Critério 12 (renderização): abra docs/adrs/README.md no GitHub num navegador e confira que o Mermaid renderiza, sem "Unable to render". Se o seu navegador não renderizar nem um Mermaid conhecido de outro repositório, marque NÃO VERIFICADO.

PARTE B — VERIFICAÇÃO SEMÂNTICA (leia as fontes; esta é a parte que decide a nota)
B1. Leia as fontes primeiro, na ordem: contexto/LEIA-ME.md, as atas, o e-mail, os dois canais do Slack, docs/ARQUITETURA.md e o postmortem. Depois percorra `git log --reverse --name-status <BASE>`. Monte a SUA lista de decisões arquiteturais de 2019 a 2025 e a SUA lista de casos que não pedem ADR pela regra dos 3 Es (estrutural, evidente, estável), antes de ler as ADRs.
B2. Critério 6: compare a sua lista com as ADRs. Aponte decisões suas sem ADR e sem descarte justificado, e estime quantas das suas decisões a entrega cobre.
B3. Critério 3: em cada ADR, existe uma única decisão? Aponte qualquer ADR que junte duas.
B4. Critério 7: alguma ADR, em qualquer status, registra algo que não é matéria de ADR, como um experimento revertido, tooling, upgrade, ajuste de parâmetro ou bugfix? Algum descarte deveria ter sido ADR?
B5. Critério 5: para cada ADR, identifique o primeiro registro da decisão nas fontes e o último commit que a implementa. Confira se a data da ADR cai nessa janela e se coincide com a data de um commit (`git show -s --format=fuller`) ou de um rastro citado NA PRÓPRIA ADR.
B6. Citações: em cada ADR, sorteie pelo menos 3 trechos entre aspas e confira no arquivo de origem o texto, o autor, o carimbo de data e hora e o canal ou arquivo. Este tipo de erro já aconteceu nesta entrega.
B7. Critério 9: liste cada porquê, alternativa e consequência afirmados como fato e diga se há fonte. Onde não houver fonte, a ADR deveria dizer Needs Input com uma pergunta. Procure inferências disfarçadas de fato.
B8. Critério 10: procure nas fontes todos os casos em que duas fontes discordam sobre o MOTIVO de uma decisão. Verifique se cada um aparece na ADR correspondente, com a fonte adotada e a justificativa.
B9. Critério 8: verifique se as relações de substituição, emenda e dependência que as FONTES sustentam estão todas registradas, e se nenhuma relação registrada deixa de ter base.
B10. Critério 13: confira se há pelo menos 4 descartes, cada um com hash ou rastro que existe, e com justificativa pelos 3 Es que seja específica, não genérica.

PARTE C — ESTADO ATUAL (HLD e C4 contra o HEAD)
C1. Monte o seu inventário do HEAD: serviços do docker-compose.yml, rotas web e api, middlewares, models e tabelas (migrations), jobs, comandos, listeners, integrações externas (procure por Http::, Storage::, Mail, config de canais), autenticação, logs e Sentry.
C2. Critério 14: confira se o HLD tem as 10 seções (objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade, riscos).
C3. Critério 15: compare cada afirmação do HLD com o seu inventário. Nenhum mecanismo removido pode aparecer como atual. Procure especialmente schema por clínica, tenants:migrate, disco local de anexos, sessão em arquivo, lembrete por e-mail ou SMTP, mailhog, MinIO, Meilisearch ou Scout e scripts/deploy.sh. Nenhum container atual pode ficar de fora. Teste afirmações numéricas como limites, timeouts, versões e rate limit.
C4. Critério 16: para cada escolha descrita no HLD que tem ADR vigente, confira se existe o link e se ele aponta para a ADR certa.
C5. Critério 19: gere os PNGs dos três diagramas e leia. O C1 deve mostrar só pessoas e sistemas externos atuais. O C2 deve mostrar todos os containers atuais e tecnologia ou protocolo em TODA relação; confira relação por relação no .puml. O C3 deve mostrar os componentes do container da aplicação de acordo com app/. Nenhum dos três pode mostrar o que deixou de existir. Os três devem ser coerentes com o HLD.

PARTE D — README DO PROCESSO (critérios 20 a 24)
D1. Confira se ferramentas e papéis estão listados, se a ordem de trabalho está descrita, se há pelo menos 2 prompts em blocos de código, se há pelo menos 2 erros concretos da IA com evidência e correção, e se há mapa da entrega com ordem de leitura e links que funcionam.
D2. Reproduza a evidência de pelo menos 2 dos erros descritos, rodando o comando citado, e confirme que a correção está mesmo na entrega.
D3. Aponte qualquer afirmação do README sobre a entrega que você tenha verificado como falsa, como contagens, SHAs ou resultados.

PARTE E — TESTE OPCIONAL DA APLICAÇÃO
E1. Só se houver Docker disponível e o usuário permitir: `cp .env.example .env` e `docker compose up -d --build`. Confira que o painel abre em http://localhost:8080 com recepcao@bem-estar.test / password, que os containers listados no C2 sobem e que `/health` responde. Este passo não é critério de aceite; trate o resultado como evidência extra do HLD. Derrube os containers no fim (`docker compose down -v`).

RELATÓRIO FINAL (em português)
1. Cabeçalho: URL, SHA testado, BASE usada, data, ferramentas e versões (git, java, plantuml).
2. Tabela dos 26 critérios: nº | critério | PASS, FAIL, PARCIAL ou NÃO VERIFICADO | evidência (comando e saída resumida, ou arquivo:linha ou carimbo).
3. Achados, do mais grave ao menos grave: o que diz a entrega, o que diz a fonte (com prova), por que é problema e severidade (alta, média ou baixa).
4. A sua lista independente de decisões (B1) lado a lado com as ADRs, com a estimativa de cobertura.
5. Itens que você não conseguiu verificar e por quê.
Seja conciso. Não invente problemas para parecer rigoroso: se uma verificação passou, diga em uma linha.
```

## Como usar

1. Cole o bloco numa sessão nova (Claude Code, outro agente ou outra ferramenta) com acesso a terminal, `git`, `gh` e um navegador.
2. Faça a sua revisão pelo [roteiro humano](roteiro-revisao-humana.md) em paralelo, sem olhar o relatório do agente, e depois compare os dois.
3. Se houver ❌, leve os achados, com a prova, para uma sessão de correção. Qualquer correção gera um novo SHA, e o agente deve ser rodado de novo nele.
