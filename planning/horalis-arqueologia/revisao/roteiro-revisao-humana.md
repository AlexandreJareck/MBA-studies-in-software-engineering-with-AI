# Roteiro de revisão humana: entrega Horalis

Este roteiro serve para você mesmo revisar a entrega, na ordem em que o avaliador do desafio a lê. Os passos são de 20 a 40 minutos cada.

Referências fixas:

- Fork: https://github.com/AlexandreJareck/mba-ia-desafio-arqueologia-de-decisoes
- Base: `683762ff17c93179b597bb06c703a80d82d82d06`
- `main` validada: `3e1095be5298dd1b29e1226aa28a791534a633f6`
- Enunciado (fonte da verdade): https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md

Regra de ouro: não confie em nada que a entrega diz sobre si mesma, nem na tabela "Verificações executadas" do README. Confira na fonte.

## Passo 0: preparar um clone limpo

Use um clone novo, não o da sessão de trabalho:

```powershell
git clone https://github.com/AlexandreJareck/mba-ia-desafio-arqueologia-de-decisoes.git $env:TEMP\horalis-review
```

```powershell
cd $env:TEMP\horalis-review
```

```powershell
git rev-parse HEAD
```

O último comando deve mostrar o SHA de `main` acima ou um posterior. Se for diferente, anote o SHA.

## Passo 1: restrições (critérios 25 e 26)

```powershell
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main; $LASTEXITCODE
```

```powershell
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
```

Esperado: `0` no primeiro comando e nenhuma saída no segundo.

Confira também que o fork é público e aponta para o upstream. Na página do GitHub deve aparecer "forked from devfullcycle/...".

## Passo 2: ADRs, forma (critérios 1 e 2)

Abra a pasta `docs/adrs/` no GitHub e confira:

- [ ] Existem entre 8 e 16 arquivos `ADR-NNN-*.md`, numerados de 001 em diante sem buraco.
- [ ] As datas estão em ordem crescente. Empates no mesmo dia são aceitos.
- [ ] Cada arquivo tem `Status` com um dos valores `Proposed`, `Accepted`, `Rejected`, `Deprecated` ou `Superseded`, escrito em inglês, e `Data` no formato AAAA-MM-DD.
- [ ] Cada arquivo tem as seções Contexto, Opções consideradas, Decisão, Consequências (Positivas e Negativas) e Evidências.

## Passo 3: ADRs, conteúdo, por amostragem (critérios 3, 4, 5, 9 e 10)

Escolha **pelo menos 5 ADRs**, incluindo obrigatoriamente a 010 (Needs Input), a 014 (divergência) e uma `Superseded`. Para cada uma, faça três conferências.

**Atomicidade.** O título descreve uma única decisão?

**Hash e arquivo.** Escolha 2 hashes e 2 caminhos citados e rode:

```powershell
git cat-file -e <hash>; $LASTEXITCODE
```

```powershell
git log main --oneline -- <caminho>
```

O primeiro comando deve devolver `0`, e o segundo não pode voltar vazio.

**Data.** A data da ADR coincide com a de um commit ou rastro citado nela?

```powershell
git show -s --format="%h %ad %s" --date=iso <hash>
```

Para rastros do Slack, procure o carimbo com `Select-String -Path contexto\slack\*.md -Pattern "AAAA-MM-DD HH:MM"`.

**Citações.** Pegue 3 frases entre aspas e confirme no arquivo de origem: o texto, o autor e o horário. Esse foi o erro mais frequente da IA nesta entrega.

**Needs Input.** Onde a ADR afirma um porquê, ele está escrito numa fonte? Onde não está, aparece `Needs Input` com uma pergunta específica?

**Divergência.** Na ADR-014, confira as duas versões:

- `contexto/atas/2022-05-20-reuniao-tenancy.md`, que diz "Não foi motivo da escolha";
- `contexto/slack/geral.md`, `[2023-10-17 15:00]`.

A justificativa da fonte adotada convence?

## Passo 4: cobertura e julgamento (critérios 6, 7 e 8)

Leia `contexto/slack/arquitetura.md` e `contexto/slack/geral.md` inteiros (são cerca de 300 linhas) e anote cada decisão que você enxerga. Depois compare com o índice:

- [ ] Alguma decisão sua ficou sem ADR **e** sem estar na lista de descartes?
- [ ] Algum descarte deveria ser ADR, ou alguma ADR deveria ser descarte? Pense em "estrutural, evidente, estável".
- [ ] As relações fazem sentido nos dois lados:
  - ADR-002 é `Superseded by` ADR-014, e ADR-014 `Supersedes` ADR-002;
  - o mesmo para 003 e 005, 004 e 011, e 007 e 006 com a 015 (`amends`).
- [ ] As ADRs `Superseded` têm esse status, e as emendadas continuam `Accepted`.

## Passo 5: índice (critérios 11 a 13)

Abra `docs/adrs/README.md` **no GitHub**:

- [ ] A tabela tem todas as ADRs, em ordem, com número, título, status, data e link. Clique em 3 links.
- [ ] O Mermaid renderiza. Para cada seta, confira que a relação está nos metadados da ADR de origem e que nenhuma relação dos metadados ficou sem seta.
- [ ] Há pelo menos 4 descartes, cada um com hash ou rastro e com os três Es avaliados.

## Passo 6: HLD (critérios 14 a 16)

Abra `docs/HLD.md` com o `docker-compose.yml` e o `routes/` lado a lado:

- [ ] As 10 seções estão presentes: objetivo, arquitetura, componentes, fluxo, dados, interfaces, escalabilidade, segurança, observabilidade e riscos.
- [ ] Os containers listados batem com os serviços do compose: nginx, app, worker, scheduler, postgres, redis e s3.
- [ ] Nenhum mecanismo morto aparece como atual: schema por clínica, `tenants:migrate`, disco local de anexos, sessão em arquivo, e-mail de lembrete, mailhog, MinIO, Meilisearch ou `scripts/deploy.sh`.
- [ ] As escolhas descritas linkam a ADR vigente correspondente.
- [ ] Os riscos ficaram no HLD e não viraram ADR.

## Passo 7: C4 (critérios 17 a 19)

Rode o mesmo comando do avaliador. Ele exige Java e o `plantuml.jar` das releases oficiais:

```powershell
java -jar plantuml.jar -checkonly "docs/c4/*.puml"; $LASTEXITCODE
```

Esperado: `0`. Depois gere as imagens (`java -jar plantuml.jar -tpng docs/c4/*.puml`) e confira:

- [ ] **C1**: pessoas (equipe e paciente) e sistemas externos (app, WhatsApp, Twilio, Sentry), sem SMTP nem e-mail.
- [ ] **C2**: os 7 containers, com tecnologia ou protocolo em **toda** relação.
- [ ] **C3**: os componentes da aplicação Laravel batem com `app/`.
- [ ] Os três contam a mesma história do HLD.

## Passo 8: README (critérios 20 a 24)

- [ ] As ferramentas de IA e o papel de cada uma estão descritos de forma verdadeira, conforme o que você viu acontecer na sessão.
- [ ] A ordem de trabalho descrita bate com o que foi feito.
- [ ] Há pelo menos 2 prompts em blocos de código.
- [ ] Há pelo menos 2 erros concretos da IA, cada um com evidência e correção. Rode o comando de evidência de pelo menos um deles, por exemplo `(Get-Content contexto\slack\geral.md)[104]`.
- [ ] O README explica onde está cada parte e a ordem de leitura. Os links funcionam.

## Passo 9: registro do resultado

Para cada critério de 1 a 26, anote ✅, ❌ ou ⚠️ com uma linha de evidência. Mande os ❌ e ⚠️ para a sessão de correção. Qualquer correção gera um novo SHA, e os passos 1, 2, 5 e 7 precisam ser repetidos nele.
