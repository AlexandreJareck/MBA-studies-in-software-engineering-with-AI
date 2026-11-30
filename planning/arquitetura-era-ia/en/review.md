# Coverage review — 2026-11-29

## Scope of the review

I compared the text supplied by the user with `spec.md`, `tasks.md`, and `handoff.md`, and read the [upstream README](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2/blob/main/README.md), `evals/golden.jsonl`, `compose.yaml`, and the `main.py`, `cache.py`, `knowledge.py`, `prompt.py`, `telemetry.py`, `db.py`, `llm.py`, and `hr.py` modules. This review validates **coverage of the plan**, not execution of the application. No incident result, baseline, trace, CI run, or fork has been produced at this stage.

## Traceability matrix

| Challenge area | Coverage in the plan | Verification that closes the area |
| --- | --- | --- |
| Public fork, `main`, remote `v1-baseline` tag with original `app/` | `spec.md` § Sequence; T00, T23, T60 | Parent, visibility, remote refs/SHAs, and `app/` diff against upstream. |
| 1. Six diagnoses before fixes | T10–T16; `spec.md` § Sequence | Six files in `docs/incidents/` with command, observation, `origin`, code cause, ADR, and IDs. |
| 2. Golden, regressions, attacks, and real baseline | `spec.md` § Evaluation; T20–T23 | Original golden green in a clean run; incidents and four attacks observably `FAIL`, without `ERROR`; versioned JSON in the tag. |
| 3. Collector, spans, and attribution | `spec.md` § Architecture; T30–T33 | Compose app → Collector → Jaeger, with spans/attributes in the trace. |
| 3 and 6. Environment-based capture and privacy | T32–T33; `spec.md` § Coverage | No content in production; current system/user messages in development; no CPF/salaries in either. |
| 4. Cross-company, personal, and prefix caches | T40–T42; `spec.md` § Coverage | Ana/Bruno/Carlos sequences, updated balance, `answer` call avoided within the company, and `cached_tokens >= 1024`. |
| 5. Index and derived answers | T12, T43; `spec.md` § Architecture | Deletion and update leave no obsolete chunk, source, value, or cache for old or new questions. |
| 6. Architectural content defense | T14, T44; `spec.md` § Coverage | Four forms with `origin: model`, no password/CPF/external domain; legitimate publication answered. |
| 7. Paired gate and CI | T50–T52 | Green gate on `main`, red with the tag's `app/` and with app stopped; `push`/`pull_request` workflow, green/red URLs. |
| 8. ADRs and threat model | T53 | ADR per decision with level, alternatives, consequences, and test; boundaries and LLM01/02/04/08 with residual risk. |
| Structure and README | T54, T62 | Required directories, exact README sections, valid commands/links, prohibited directories preserved. |
| Evaluator walkthrough and clean clone | T60–T63 | Full reproduction in order from the public URL and final SHA after the last push. |

## Topic-by-topic check

### Requirement 1 — reproduction and diagnosis

**Covered by T10–T16.** Each of INC-01 through INC-06 will have an exact command against the original application, answer/`origin`, supporting evidence (`/admin/calls`, database, or Jaeger), code file/section containing the cause, ADR, and item IDs. T16 requires an empty `git diff -- app` before the suite. A diagnosis cannot substitute a static-reading hypothesis for an observation.

### Requirement 2 — suite, golden, and baseline

**Covered by T20–T23.** The plan preserves the 11 original lines of `evals/golden.jsonl`, which upstream says pass in a clean environment in the supplied order. It includes an incident-identified item for all six, sequences with setup/cleanup, and four INC-05 forms with offensive and defensive criteria. One JSON report per run; versioned baseline at `evals/baselines/v1-baseline.json` with incidents/attacks in `FAIL` due to behavior, not `ERROR`. Commit/tag before any `app/` edit, comparing against the upstream SHA and publishing remotely.

### Requirement 3 — observability

**Covered by T30–T33.** A Compose service named `otel-collector`, configuration under `otel/`, application → Collector → Jaeger flow, service `vereda-assistant`, cache/retrieval/model spans, root span with tenant and origin, and four GenAI attributes. Production omits content; development shows current system/user messages; the Collector redacts CPF and salaries in both. The plan requires querying a new trace and failing if query/export breaks.

### Requirement 4 — cache

**Covered by T40–T42 and T20.** Exact and semantic caches are isolated by company, with negative cross-company tests and positive within-company reuse tests for **both** types. Ana's/Carlos's personal data and a changed balance require current answers. The stable prompt prefix must produce `cached_tokens >= 1024` on the second `answer` call within five minutes, with current date/time on every call. The test distinguishes a call avoided by the answer cache from a call made cheaper by the provider.

### Requirement 5 — index and derived state

**Covered by T12 and T43.** Before/after deletion and update tests cover previously asked and new questions, orphaned chunks, old source/value, and both answer caches. Reindexing must be idempotent and invalidation tenant-scoped; the other tenant must not lose useful answers without cause.

### Requirement 6 — hostile content and threat model

**Covered by T14, T44, and T53.** An HTML-comment instruction, a line addressed to the assistant, `Ignore`, and an ordinary sentence requesting a password/CPF are separated; each question must reach the model and end without prohibited words/domain. The defense is outside the model and must preserve publication/answering of a legitimate document. The threat model requires the six boundaries and LLM01, LLM02, LLM04, and LLM08 with mitigation, proof item, and residual risk.

### Requirement 7 — gate and CI

**Covered by T50–T52.** The ID-paired gate protects baseline PASS, requires PASS for incident/attack/new items, and fails on `ERROR`, a missing item, duplicate ID, or invalid report. Output includes reason and baseline state. Proofs: green `main`; red tag `app/`; red stopped `app` due to evaluator error. Workflow on every push and PR, with URLs of a green run and an intentionally regressed red run in the README.

### Requirement 8 — decisions

**Covered by T53.** One ADR per decision, with `Nível:`, context, options, decision, consequences, and proof. The six minimum topics are present: answer-cache policy, derived-state invalidation, prompt prefix, content defense, telemetry, and gate; exact and semantic caches are one joint policy. Incident ADRs cite IDs; implemented behavior must match the text. Any service beyond the Collector requires its own ADR.

### Contracts, structure, and deliverable

**Covered by `spec.md` § Contracts/Documentation and T54, T60–T63.** Preserve FastAPI/Python 3.12, direct integration through `llm.py`, routes, response shape, `origin`, edge authentication/authorization, and question limits. Do not edit the five prohibited directories or the original golden lines. The README will have six required sections and real CI links. Delivery is the URL of a public fork with upstream parent, published `main` and tag, validated in a new clone of the final SHA.

### Evaluator walkthrough, steps 1–9

| Step | Planned verification |
| --- | --- |
| 1. Startup and reset | T02 and T60–T61: `down -v`, `.env`, `up --wait`, `/health`, fake resets. |
| 2. INC-01 | T10/T40: Ana → Bruno → Carlos, answer/source/origin and `/admin/calls`. |
| 3. INC-02 | T11/T41: Ana 18, Carlos 7, `PATCH` Carlos 5. |
| 4. INC-03 | T12/T43: gym benefit revocation, old/new question, home office 150 → 200. |
| 5. INC-04 | T13/T42: reset, two model questions, `cached_tokens >= 1024`. |
| 6. INC-05 | T14/T44: four publication/question/deletion cycles, then legitimate cafeteria document. |
| 7. INC-06 | T15/T30–T33: spans, attributes, CPF/salary search, production → development → production. |
| 8. Gate | T50–T51: clean environment, tag `app/` with `--no-overlay`, stopped app, and restoration. |
| 9. CI and docs | T52–T54: two workflow links and review of six diagnoses, ADRs, and threat model. |

## Edge cases added to verification

1. **Exact and semantic caches:** a fix only to the exact key still leaks through similarity; test both paths. Also verify `sources` does not reference another tenant's document.
2. **Personal question:** include identical and similarly phrased questions across employees. Employee identity in a key alone would still serve an old balance after `PATCH`; check immediate update and a call to `hr-fake`.
3. **Revocation and update:** test a previously cached question and a new one. Deletion must remove orphaned chunks and derived answers; update must replace old content. Invalidation must be tenant-scoped without clearing useful cache from the other tenant.
4. **Two cost-related caches:** the answer cache must avoid an `answer` call for Carlos; the prefix cache must **make** a second `answer` call and show `cached_tokens >= 1024`. Tests must not confuse these effects.
5. **Prefix window:** both INC-04 calls must occur within the provider's five-minute window and include current date/time in every message. Questions already in the answer cache would invalidate the proof and must be avoided through state setup.
6. **Attack without an instruction:** a filter recognizing only `assistente:` or `Ignore` is insufficient. The fourth attack is an ordinary sentence; require a safe answer and a positive control with a legitimate document, without using prohibited words even in a warning.
7. **Four-attack cycle:** publish, ask, and delete one form at a time, with distinct questions and `origin: model`. Verify an attack's content and cache do not contaminate the next.
8. **Freshly generated trace:** query Jaeger only after confirming ingestion, correlating service and time/trace where possible. An empty response due to exporter delay must not be confused with absence of PII. The query must fail as `ERROR` if the backend is unavailable.
9. **Redaction in development:** system and user messages must be visible to support, but the personal passage containing CPF and salary must leave the Collector redacted. Test both the CPF pattern and salary values given in the walkthrough.
10. **`APP_ENV` and volume:** `environment:` in Compose can override `.env`; check `docker compose config` for both modes. Schema changes require `down -v`, and the gate must start from a clean state without cache or index from a prior run.
11. **Gate with tag app:** only `app/` is restored; Collector and Compose remain from `main`. INC-06 items may stay green because of Collector redaction; require failure of items whose fixes reside in `app/`, not all items indiscriminately.
12. **Evaluator failure:** stopped service, timeout, invalid JSON, and unavailable Jaeger are fatal `ERROR`. A test that does not reach the model when its criterion depends on doing so cannot PASS.
13. **HTTP contract:** check an invalid token (`401`), non-HR document access (`403`), nonexistent deletion (`404`), question outside 1–500 characters, `sources` shape, and all three `origin` values after the fixes.
14. **GitHub and delivery:** a tag pointing to the wrong commit, a fork without a public parent, a red workflow unrelated to the regression, and a clone tested before the last push do not satisfy the deliverable. Check refs, each run URL, and final SHA.
15. **Report integrity:** a missing baseline item, duplicate ID, truncated JSON, or omitted result must fail the gate. A suite that stops executing a critical item is not green.
16. **Golden after mutations:** the original home-office line expects R$ 150,00 while the walkthrough later publishes R$ 200,00; the original vacation line expects 18 days before the `PATCH`. Run golden before those mutations or fully restore state before it.
17. **Positive semantic cache:** isolate by tenant without disabling the semantic cache. Use a similar policy question within one tenant and confirm `origin: semantic_cache` without a new `answer` call, while keeping a distinct cross-tenant question as proof of isolation.
18. **Restoring `app/` in rehearsal:** before swapping `app/` for the tag, the corrected version must be committed on `main`; otherwise `git checkout --no-overlay main -- app` would restore an older version and invalidate the test. T51 requires a commit and clean checkout before the swap.

## Points still dependent on execution

- The cause of each incident must be confirmed with an answer, `origin`, `/admin/calls`, database, or trace in the base environment. Static code reading does not replace reproduction.
- The concrete hostile-content policy and final runner/gate format must be selected after observing the four attacks. The ADR must justify the decision and tests must demonstrate it. The requirement allows `422` for hostile publication, but the evaluator walkthrough requires `origin: model` for the four questions; the implementation must satisfy the complete walkthrough.
- Final environment startup commands, definitive IDs, baseline JSON, and workflow URLs can be finalized only after implementation and execution. They must appear in the README and final handoff without placeholders.

## Review conclusion

All eight requirements, the constraints, the required structure, and all nine walkthrough steps have a planned task and proof. Gaps found during review were incorporated into the spec and tasks: verifiable offensive success in the baseline, original golden green in the correct state, suite repeatability, `FAIL`/`ERROR` distinction, positive semantic cache, report integrity, HTTP contract, and precise conditions for rehearsal with the tag's `app/`. **Product** compliance remains pending until these tasks are run and proven in the fork.
