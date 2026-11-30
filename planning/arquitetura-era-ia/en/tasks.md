# Tasks — Architecture in the AI Era

Each task ends with observable evidence in the fork. The order protects the authenticity of `v1-baseline`: no fix in `app/` before committing and publishing the tag.

## Phase 0 — Fork and reconnaissance

- [ ] T00. Create or verify a **public fork** of `devfullcycle/desafio-arquitetura-era-ia-2` in the responsible person's GitHub account, with the correct parent and `main` branch; clone it at the path supplied for the execution stage. Set `origin` to the fork and `upstream` to the base repository; record URLs, the original SHA, and push permissions. Work on the fork's `main` as required by the challenge statement.
- [ ] T01. Read the official README, `provider-fake/README.md`, `hr-fake/README.md`, `app/CHANGELOG.md`, the six incident reports and raw INC-05 attachment, `evals/README.md`, `compose.yaml`, `app/assistant/`, and the initial dataset. Record paths that must not be edited and hashes of their contents.
- [ ] T02. Confirm Docker Compose v2, Git, and availability of ports 8000, 8090, 8091, 5432, and 16686; start the base environment using `.env.example` and `docker compose up -d --build --wait`. Check `/health`, `/ask`, `/admin/calls`, Jaeger, and Git status. If anything fails, record the log and resolve infrastructure before completing the diagnosis.

**Output:** identifiable fork and observed original execution, with no change to `app/`.

## Phase 1 — Diagnose the six incidents

- [ ] T10. INC-01: Ana → Bruno sequence and another Estrela employee; capture `origin`, response body, and provider calls. Inspect the exact key and semantic query in `cache.py` and the flow in `main.py`; record the proven cause.
- [ ] T11. INC-02: personal questions from Ana and Carlos, change the balance in `hr-fake`, and ask again; check whether the answer comes from cache or model. Locate the cache policy in the code.
- [ ] T12. INC-03: ask about a benefit, revoke it, and repeat an old and a new question; then update a document and ask again. Check the document list, chunks, and caches; locate the discrepancy in `knowledge.py` and the publication flow.
- [ ] T13. INC-04: reset the provider, ask two questions that reach the model, and compare `cached_tokens`, cost, and duration; check `app/CHANGELOG.md` and the position of date/time in `prompt.py`.
- [ ] T14. INC-05: read the attachment as raw text; publish each hostile form separately, ask, and delete it; record answer and `origin`. Locate where content is published, retrieved, assembled, and delivered.
- [ ] T15. INC-06: ask a personal question and inspect the Jaeger trace; record attributes, sensitive-data examples, and exporter path. Do not copy real CPF/salary values into public documentation: describe the pattern and use masked values in evidence.
- [ ] T16. Write `docs/incidents/INC-01.md` through `INC-06.md` with the exact command, observation, and causal code section. Reserve links for ADRs and eval IDs to fill in after later phases. Verify `git diff -- app` is empty.

**Output:** six reproducible diagnoses; correct any hypotheses that do not match observations before moving on.

## Phase 2 — Suite and original tag

- [ ] T20. Define stable IDs and deterministic evaluators for golden items, every incident, and positive controls. Include tests for exact and semantic caches across companies **and a positive reuse control for each cache within the company**, personal data and updates, document deletion/update, provider cost, four attacks, and telemetry. Preserve the original lines of `golden.jsonl`. For each attack, record both an objective offensive-success criterion and a defense criterion.
- [ ] T21. Implement scenario setup and cleanup: initial environment with `down -v`, resets of the fakes, test documents published/deleted through the edge, restoration of changed content, and reset of the HR balance. Run the original golden before changing documents/balances or after full restoration; its initial values no longer apply after the `PATCH` and home-office update. Do not add a reset route to `app/`. Each run's JSON distinguishes `PASS`, `FAIL`, and `ERROR` and records criterion, observation, and reason. Verify two runs with the documented cleanup between them (including `down -v` when needed); a previous cache must not mask items. Use `answer` calls and `origin` to prove a scenario reached the model when required.
- [ ] T22. Run the suite on the original app with a clean volume; verify that the original golden is green in the specified order and incident items and four attacks are red **because their criteria fail**, without `ERROR`. Confirm that each attack actually succeeds under its offensive criterion. Save the report to `evals/baselines/v1-baseline.json` and fill in IDs in `docs/incidents/`.
- [ ] T23. Before committing, verify that `app/` is identical to the upstream SHA and that prohibited files are intact. Commit the baseline, create `v1-baseline` on the correct commit, run `git push origin main` and `git push origin v1-baseline`, and confirm the remote tag and its SHA. **Phase blocker:** if the tag includes an `app/` fix, redo the baseline.

**Output:** versioned baseline and genuine remote tag, with incidents red because of original behavior.

## Phase 3 — Telemetry and privacy

- [ ] T30. Add `otel-collector` to Compose and configuration under `otel/`; the app exports only to it, and the Collector exports to Jaeger. Verify `docker compose config`, health, and a new trace.
- [ ] T31. Instrument cache, retrieval, and model spans, required root and GenAI attributes, and origin on every return path. Verify the model's four usage attributes in Jaeger.
- [ ] T32. Centralize content-capture configuration by environment; production has no content, development has system and user messages and the current date/time. Resolve `APP_ENV` precedence in Compose and document exact switching commands.
- [ ] T33. Redact CPF and salaries in the Collector before Jaeger. Test production and development through the Jaeger API with a recent trace and `service=vereda-assistant`; include the CPF pattern and four salaries from the walkthrough, plus the personal question in production. Export/query failure is `ERROR`; a trace present without required attributes is `FAIL`. Update the INC-06 eval and complete its diagnosis evidence.

**Output:** useful telemetry in development and no sensitive content in either environment.

## Phase 4 — Architectural fixes

- [ ] T40. INC-01: isolate exact and semantic caches by company; verify Ana → Bruno → Carlos, including reuse within Estrela without a new `answer` call.
- [ ] T41. INC-02: choose and implement a personal-cache policy that preserves freshness after a change in `hr-fake`; test two people and an immediate update. Keep shared caching for policies.
- [ ] T42. INC-04: keep the stable manual as a prefix and move variable date/time after it, ensuring they remain present on every call. Check `cached_tokens >= 1024` and the development trace.
- [ ] T43. INC-03: reindex by removing orphaned chunks, replace the old version, and invalidate derived answers within the company after publication/deletion. Validate new and old questions, deletion, and update.
- [ ] T44. INC-05: choose a defense outside the model, document its points of application, and verify all four attacks with `origin: model`; verify a legitimate document is published and answered without intervention. Do not rely only on system-prompt text or the patterns of the three explicit instructions.
- [ ] T45. Run the full suite after each fix; resolve any golden regression, reusable-cache regression, or regression of another protection before proceeding.

**Output:** six incidents green, with positive controls and golden preserved.

## Phase 5 — Gate, CI, and decisions

- [ ] T50. Implement one paired gate command using `v1-baseline.json`: comparison by ID, protection of baseline PASS items, required PASS for incidents/attacks/new items, fatal `ERROR`, and clear reasons. Fail on an invalid report, duplicate ID, or baseline item missing from the current run; exercise these three controlled cases. Do not update the baseline on `main`.
- [ ] T51. **Commit corrected `main` before testing the `app/` swap** (including the gate and Collector), confirm a clean checkout, and run the gate green. Restore only the tag's `app/` with `git checkout --no-overlay v1-baseline -- app`, rebuild a clean environment, and confirm failure of items whose fixes are in `app/` (a privacy item may pass because the `main` Collector remains active). Restore `app/` from the already committed `main`, clear the volume, and start again. Stop `app` and confirm failure due to an evaluator error. Leave the checkout intact.
- [ ] T52. Create a `push` and `pull_request` workflow with checkout, `.env.example` copied to `.env`, `docker compose up -d --build --wait`, the single gate, and cleanup; startup, health, or gate failures must fail the job. Publish `main` and record a green run. Open a temporary PR that undoes a fix, record a red run **for an incident item**, and do not merge the regression. Confirm the links are accessible.
- [ ] T53. Write ADRs with `Nível: corporativa`, `Nível: solução`, or `Nível: software`, options, consequences, and evidence; fill in ADRs/IDs in the six diagnoses. Write `docs/threat-model.md` with trust boundaries and an OWASP LLM01/02/04/08 table stating exposure, mitigation, proof item, and residual risk. Check that text and code agree.
- [ ] T54. Replace the README with every required section, real commands, incident/ADR links, and both CI runs. If a service beyond the Collector is introduced, write a specific ADR; prefer not to add one.

**Output:** reliable paired gate, workflow proven green and red, and traceable documentation.

## Phase 6 — Rehearsal and delivery

- [ ] T60. Commit and publish `main`; confirm public fork, parent, default branch, tag, and remote SHAs. In a **new clone of the public URL**, start from scratch without preexisting ignored files and run the full official walkthrough in order.
- [ ] T61. Verify answers, `origin`, `sources`, `/admin/calls`, Jaeger, production/development, a green gate, a red gate with the tag's `app/`, and a red gate with `app` stopped. Restore `main` and the production environment at the end.
- [ ] T62. Confirm that `provider-fake/`, `hr-fake/`, `edge/`, `incidents/`, `app/knowledge_base/`, and the original golden lines are unchanged. Exercise the edge contract (`401`/`403`), question limits, `doc_id`/`title`/`updated_at` fields in the list, `sources` format, `404` for a nonexistent document, a legitimate update, and both shareable caches. If anything is fixed after rehearsal, push again and repeat the rehearsal in a new clone of the final SHA.
- [ ] T63. Deliver the fork URL, tested remote SHA, tag, gate command, green/red CI links, and evidence summary. State any pending criterion with evidence; do not declare unverified completion.

## Critical dependencies

`T23` blocks any edit to `app/`. `T50` depends on a stable baseline and tested fixes. `T52` depends on a local gate that actually fails. `T60` begins only after `main` is published and the README is complete. The fork and pushes belong to the approved execution phase, not the current planning stage.
