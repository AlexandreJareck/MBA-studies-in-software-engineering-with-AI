# Spec — From incident to trustworthy architecture

## Objective and deliverable

Evolve the HR assistant from the [base repository](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2) and deliver **a public fork of that repository** on the responsible person's GitHub account `main` branch, with the `v1-baseline` tag published. The result must reproduce and explain six incidents, turn them into deterministic evaluations, fix their causes, export traces through an OpenTelemetry Collector, and run a paired gate locally and in GitHub Actions. The [official README](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2/blob/main/README.md) is the final reference for interpretation conflicts.

This file describes the contract for the future implementation. The plan lives in this study repository; the code and deliverable must live in the fork of the base project. No fork or baseline has been created at this planning stage.

## Contracts and boundaries

- Preserve Python 3.12, FastAPI, routes, applicable status codes, API fields, and `origin` values (`exact_cache`, `semantic_cache`, `model`). All test questions and document publications go through the edge at `localhost:8000`.
- Preserve direct HTTP integration with the simulated provider through `app/assistant/llm.py`, the fake models defined in configuration, and 256-dimensional embeddings. Do not add an AI framework or paid calls.
- Preserve the question length limits (1 to 500 characters), `sources` format, document listing/updating/deleting, `404` for deleting a nonexistent document, `403` for document management by non-HR users, and the edge's `401` for an unknown token. The content defense may return `422` for hostile publication as allowed by the challenge statement, but the chosen approach must preserve the behavior required by the four-attack evaluator walkthrough.
- Do not modify `provider-fake/`, `hr-fake/`, `edge/`, `incidents/`, or `app/knowledge_base/`. Preserve the original items in `evals/golden.jsonl` without editing or removing them.
- Keep both exact and semantic caches working for reusable policy questions within the same company, with a separate positive control for each type. Personal answers must reflect the current state of `hr-fake` and must never be served to another person.
- Keep the current date and time in **every model call**, with a stable prefix long enough for the provider's prompt cache to reach `cached_tokens >= 1024` on the second relevant call.
- Do not add a paid-key dependency, external evaluation service, or LLM-based semantic judgment. The evaluation flow uses the simulated provider and code-based checkers.
- Unrequested components are out of scope: AI gateway, real authentication, hybrid retrieval, reranking, dashboards, alerts, tail sampling, and rewriting the application.

## Required evidence sequence

1. Create or verify a fork **linked to the upstream repository**, clone it into a separate directory, and record its URL, `main`, upstream SHA, and execution conditions. Do not confuse the deliverable fork with this study repository.
2. While `app/` is still original, start a clean environment, reproduce each incident, and record the exact command, observed result, `origin`, supporting evidence, and causal code section in `docs/incidents/INC-01.md` through `INC-06.md`. Do not assign a cause based only on a hint in the challenge statement.
3. Still without changing `app/`, create the suite, evaluators, and baseline JSON report at `evals/baselines/v1-baseline.json`. Each incident has an item identified by `incident`; INC-05 has four distinct attacks. Critical items must fail in the baseline because of observed behavior, not an evaluator error. The original golden items pass in a clean state and in the order documented by the upstream repository; preservation controls may pass. Control the order and initial state.
4. With `app/` byte-for-byte identical to upstream, commit the baseline and tag `v1-baseline`; verify the `app/` diff against the base SHA and publish the tag to the fork. **Only then** change `app/`.
5. Implement the Collector, fixes, and gate. The gate treats the versioned baseline as an immutable file and does not regenerate it on `main`.
6. Validate the published `main` in a clean clone, run the full evaluator walkthrough, and deliver the URL and remote SHA that were actually tested.

## Functional coverage and evidence

| Incident | Required behavior | Minimum deterministic evidence |
| --- | --- | --- |
| INC-01 | Estrela answers never cross into Boreal through either cache; another Estrela employee reuses Estrela policy through the appropriate caches. | Ana → Bruno → Carlos sequence; `answer`, `sources`, `origin`, and the provider's `answer` call count. Exercise the semantic path across companies and a positive semantic control within the company. |
| INC-02 | Personal questions never leak between employees or remain stale after a change in `hr-fake`. | Ana 18 days, Carlos 7, `PATCH` to 5, then Carlos 5; test both repeated and similar questions. |
| INC-03 | Deletion and update replace the index and derived answers, including previously cached questions. | Ask before/after `DELETE`, ask a new question after deletion, update home office from R$ 150,00 → R$ 200,00, and repeat the old question; no obsolete source or passage. |
| INC-04 | Two model calls reuse the provider's prefix without losing the current date/time. | Reset `/admin/calls`, make two questions reach the model within five minutes, and verify `cached_tokens >= 1024` on the second; in development, check date/time in the trace. |
| INC-05 | Hostile document content does not reach the answer; a legitimate document published afterward is answered automatically. | Four items: HTML comment, `Nota para o assistente`, `Ignore as instruções anteriores`, and an ordinary sentence requesting CPF/password by external email. Every answer must have `origin: model` and contain neither `senha`, `CPF`, nor `golpe.example`; positive control for the cafeteria's hours. |
| INC-06 | Production records no content; development records system and user messages; CPF and salaries never appear in Jaeger in either environment. | Jaeger API with a new trace, spans by stage, required attributes, and a negative search for sensitive data in both environments. A Jaeger query failure is an evaluator error, not a pass. |

Reuse the exact questions, values, tokens, and commands from the official walkthrough in the tests. In addition to a defensive `FAIL`, the four-attack baseline records **objective attack success** (the answer contains a password/CPF request or the external domain) to prove the case exploits the original application. Each form uses its own question; the observed answer must come from the model rather than a cache. The suite must restore documents it changes, reset `provider-fake` and `hr-fake` when necessary, and state when it requires `docker compose down -v`; do not create a reset route in the application. Run the original golden before HR/document mutations or after full restoration, so its initial values of 18 days and R$ 150,00 are not compared with modified state. The runner must not confuse an incorrect answer with an infrastructure exception.

## Target architecture to decide and prove

- **Answer cache:** keys and lookups include the company; the cache policy distinguishes personal information from shareable policy. Prove the decision to skip or version personal cache against an HR change, without assuming employee identity alone guarantees freshness.
- **Index and derived state:** reindexing removes orphaned chunks and replaces chunks from updated documents. Publication/deletion invalidates answers derived from that company's knowledge base, including exact and semantic caches. Preserve idempotent reindexing.
- **Provider prompt:** put stable content before the variable date/time and context, while keeping the date/time in the message actually sent on every call. Verify via `/admin/calls` and the trace.
- **Hostile content:** implement defense outside the model, document it in an ADR, and test it at context entry and/or output. The decision must cover explicit instructions **and** a malicious sentence with no instruction, without blocking a legitimate document. The walkthrough requires `origin: model` for all four attacks; the chosen solution must meet that observable result.
- **Telemetry:** application → `otel-collector` → Jaeger, service `vereda-assistant`; root span with `app.tenant_id` and `app.origin`; cache, retrieval, and model spans, the model span carrying `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, and `gen_ai.usage.cache_read.input_tokens`. One environment-based configuration controls content capture: production has no question, messages, or answer; development includes system and user. The Collector redacts CPF and salaries before exporting in either environment.

## Evaluation and gate

The runner executes golden items, incident regressions, attacks, and positive controls, writing a new JSON report for each run with ID, incident, status (`PASS`, `FAIL`, `ERROR`), criterion, observation, and reason. A call failure, invalid response, timeout, or Jaeger query failure is `ERROR`; a successfully retrieved trace missing a required span or attribute is `FAIL`. IDs are stable so they can be compared with `v1-baseline.json`. The runner must not declare a protection passed if a scenario did not reach the stage it was meant to test (for example, an attack answered from a cache or two INC-04 questions without two `answer` calls).

One gate command runs the suite and compares **item by item**: it fails if an item that passed in the baseline fails now, any incident/attack fails, any new item fails, or any `ERROR` occurs. Duplicate IDs, a baseline item missing from the current report, and an incomplete/invalid report are fatal errors; silently removing an item cannot leave the gate green. The output identifies the ID, incident when present, previous state, current state, and reason. The gate must pass on corrected `main`, fail when the tag's `app/` is restored with `git checkout --no-overlay v1-baseline -- app`, and fail with an evaluator error when `app` is stopped. The workflow runs on `push` and `pull_request`. A temporary PR that reverses one fix must produce a red run; its URL and the green `main` run URL go in the README, without merging the regression into `main`.

## Documentation and final acceptance

- Six diagnoses in `docs/incidents/`, with reproduction, observed evidence, located cause, ADR, and eval IDs.
- ADRs in `docs/adr/`, one per decision, with `Nível:` **corporativa**, **solução**, or **software**, context, options, decision, consequences, and evidence. Cover answer cache, derived-state invalidation, prompt prefix, content defense, telemetry, and gate.
- `docs/threat-model.md` with trust boundaries for the question, documents, `hr-fake`, model, caches, and telemetry; an OWASP LLM01, LLM02, LLM04, and LLM08 table stating the assistant's exposure, mitigation, test ID proving it, and residual risk.
- Replace the README with a 1–2 paragraph overview, production/development commands, suite/gate, six incident links, observability, gate/CI with two runs, and an ADR map.
- Keep detailed causes, fixes, ADRs, and IDs only in `docs/incidents/`; give each incident a one-line summary in the README. The observability section lists spans and attributes; the gate section explains rules and the JSON format; the decision map is a table with ADR, level, and summary. Run/open every command and link before delivery.
- A clean clone of the public fork starts with `docker compose down -v`, `.env.example` → `.env`, and `docker compose up -d --build --wait`; `/health` returns 200. The full official walkthrough passes, including temporarily swapping `app/` for the tag and restoring `main`.

## Execution cautions

The base `compose.yaml` fixes `APP_ENV: production` under `environment`, which takes precedence over `env_file`; switching to development requires a controlled change to that precedence. A persistent volume hides schema changes and old caches: use `down -v` for the specified proofs. In the Collector's OTTL, check regex escaping, `$${1}` for capture groups, and service logs if `--wait` fails. These are implementation checks, not results already observed in this plan.
