# Arquitetura na Era da IA — planejamento e entrega

Esta pasta preserva o planejamento aprovado antes da implementação e sua tradução. Os documentos originais descrevem a execução no futuro e mantêm as tarefas sem marcação porque são o registro daquela etapa, não o status atual da entrega.

A implementação foi concluída no [fork público mba-desafio-arquitetura-era-ia-2](https://github.com/AlexandreJareck/mba-desafio-arquitetura-era-ia-2), registrado neste repositório como submódulo. O ponteiro da integração é `60ce9bcf0f3f096b15a23de09cff3bbd3fffa27c`, que atualiza nome e links. O código foi validado de ponta a ponta no SHA `05c04464c5a41f96527104d9235fb5d96282f39b`; a renomeação não alterou aplicação, avaliadores ou configuração do ambiente.

## Planejamento aprovado

| Documento | Português | Inglês |
|---|---|---|
| Especificação | [spec.md](spec.md) | [en/spec.md](en/spec.md) |
| Tarefas T00–T63 | [tasks.md](tasks.md) | [en/tasks.md](en/tasks.md) |
| Revisão de cobertura | [review.md](review.md) | [en/review.md](en/review.md) |
| Handoff da etapa de planejamento | [handoff.md](handoff.md) | [en/handoff.md](en/handoff.md) |

O [prompt de execução](en/execute.md) é mantido como referência histórica.

## Resultado e evidências

- [README da solução e comandos de execução](https://github.com/AlexandreJareck/mba-desafio-arquitetura-era-ia-2#readme).
- [Correções do code review e evidências](https://github.com/AlexandreJareck/mba-desafio-arquitetura-era-ia-2/blob/main/docs/review-follow-up.md): 22 testes unitários e 32 cenários de integração aprovados, com validação em clone novo.
- [CI verde do código validado](https://github.com/AlexandreJareck/mba-desafio-arquitetura-era-ia-2/actions/runs/46312702239).
- [CI vermelho por regressão intencional](https://github.com/AlexandreJareck/mba-desafio-arquitetura-era-ia-2/actions/runs/46287033661); o PR temporário foi fechado sem merge.
- [Baseline original publicada](https://github.com/AlexandreJareck/mba-desafio-arquitetura-era-ia-2/tree/v1-baseline), no SHA `13f4d531e1564dc5e6c0ffedee1a4d278f70343b`, com `app/` idêntico ao upstream.

A submissão na plataforma do curso é feita pelo responsável usando a URL do fork.
