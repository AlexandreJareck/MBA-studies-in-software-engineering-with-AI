# Tasks — executing the Horalis archaeology

Each task closes with recorded evidence. The sequence below is an investigation, not a preselected ADR list. The executor may keep matrices and drafts inside `docs/adrs/` without adding other delivery paths to the fork.

## Phase 0 — Fork, sources, and baseline

- [ ] T00. Check the [official upstream](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes), create or verify a real public fork in the responsible account, clone without `--depth`, configure `origin` and `upstream`, and record the base SHA, default branch, `git status`, and reachability of the full history. Do not use the local folder for the other Design Docs assignment.
- [ ] T01. Read `contexto/LEIA-ME.md`; inventory the traces, 2019 document, postmortem, code, Compose, migrations, routes, and versions. Record source limitations and initial discrepancies. Check whether the remote assignment has changed from the text provided.
- [ ] T02. Survey the full 2019–2025 commit chronology reachable from `<SHA_BASE>`, recording date, timezone, author, files, and a summary of relevant changes. Keep full or unambiguous short hashes and literal paths. Identify changes that were reverted or replaced; do not mix in branches or later fork commits.

**Output:** fixed base SHA, source inventory, and preliminary timeline. Proceed only when the complete history and traces are locatable.

## Phase 1 — Decision matrix and screening

- [ ] T10. Cross-reference the timeline with traces and code. For every candidate, record the atomic decision, first record, implementation window, commits, files, motivation trace, documented alternatives/consequences, current status, and possible relationship to another candidate.
- [ ] T11. Apply the 3 Es to all candidates. Mark those warranting an ADR, those discarded, and those still ambiguous; reexamine ambiguous candidates before numbering. Reserve at least four exclusions with evidence and individual justifications for the index.
- [ ] T12. Explicitly mark reasons and alternatives without proof as `Needs Input`; list disagreements between traces and the choice of the most reliable source in that specific case. Do not fix the final count before this audit.
- [ ] T13. Check that there are at least eight independently supported architectural decisions; if screening does not reach that number, expand the investigation before writing ADRs, never split decisions artificially. If more than sixteen valid candidates are found, select up to sixteen for impact and historical coverage, preserve related decisions, and record the selection rationale.

**Output:** auditable traceability matrix in `docs/adrs/` and candidate ADR list. Gate: each has a defensible hash, path, and date.

## Phase 2 — ADRs and index

- [ ] T20. Sort decisions by supported date, assign `ADR-001` onward without gaps, and write one decision per file in the required MADR format. Keep positive and negative consequence sections; fill them only with source support and use `Needs Input` when a source does not answer.
- [ ] T21. Review each ADR against `git show`, the file, and the trace: existing hash, exact historical path, cited date within the window, reasons/alternatives/consequences without extrapolation, specific `Needs Input`, and justified disagreement. If two decisions came from one commit, keep them separate; if implementation spanned multiple commits, use the full window. Separate observed conclusions from hypotheses.
- [ ] T22. Build relationship metadata with links and reciprocity for supersession/amendment; also check dependencies and simple relationships, direction, `Superseded` status, and pairs. Distinguish replacement from discontinuation without a replacement (`Deprecated`); an amendment does not automatically change status to `Superseded`. Produce the chronological index and Mermaid graph from the relationships actually documented.
- [ ] T23. Record at least four excluded candidates in the index, with evidence and a 3 Es assessment; verify that none appears among the ADRs.

**Output:** 8–16 ADRs and `docs/adrs/README.md`. Gate: count, dates, links, relationships, and sources pass cross-review.

## Phase 3 — Current architecture

- [ ] T30. Inventory HEAD: actors, external systems, C4 containers, Compose services/processes, application components, web/API routes, queues, persistence, integrations, authentication/authorization, logs, and scheduling. Note a file/section for every claim. Distinguish a C4 container from a Docker service and development topology from unproven production infrastructure. Also check removed older mechanisms so they can be excluded from the current picture.
- [ ] T31. Write the HLD with the ten required sections. Link applicable ADRs where they describe current choices; put observed risks in the risks section. Remove descriptions of discontinued mechanisms from the current architecture.
- [ ] T32. Create C1 with C4-PlantUML and compile it immediately. Then create and compile C2 with a technology/protocol on **every** relationship. Finally, create and compile C3 for the application. Check that names, boundaries, and flows match the HLD. If using the instructor's plugin, supply the HEAD inventory/HLD as input for C4 because this assignment has no FDD; review the plugin output before accepting it.

**Output:** HLD and three diagrams consistent with HEAD. Gate: `plantuml.jar -checkonly` exits 0 for all three, and the content passes manual review.

## Phase 4 — AI-use account and adversarial review

- [ ] T40. During earlier phases, preserve the actual prompts used, relevant outputs, and moments when AI was wrong. Check AI claims against hashes and files, and record evidence of the mistake and its correction. If using the instructor's ADR generator, pay particular attention to English status values and `Needs Input`, ISO dates, and commit citations. If fewer than two real errors have appeared, request independent reviews of the material and verify the responses; report only observed failures. If there are still fewer than two, report the criterion as pending rather than inventing errors.
- [ ] T41. Replace the root README with the story of the work: tools and roles, investigation sequence, at least two prompts in code blocks, two proven real errors, artifact locations, and reading order. Do not claim use of a tool that was not used.
- [ ] T42. Review the entire delivery as an evaluator would: dates, excluded categories, absence of invention, index ↔ metadata ↔ Mermaid, HLD ↔ C1–C3, and README ↔ process evidence.

**Output:** factual README and documented cross-review. Gate: no narrative item depends on a fictional incident.

## Phase 5 — Remote verification and delivery

- [ ] T50. Run mechanical checks of numbering, order, hashes, paths, links, relationships, and changed files. Manually review coverage, conflicting traces, `Needs Input`, status, and current state. Run PlantUML with the official jar and check Mermaid as rendered on GitHub. Check `git status --porcelain` so that new files do not remain outside the allowed set; the evaluator's `git diff` does not see untracked files.
- [ ] T51. Recheck upstream HEAD; if it has advanced, integrate the new commits while preserving ancestry and review the affected artifacts. Commit only allowed paths on top of the updated base and push to the public fork's `main`. Confirm `merge-base`, fork parent, default branch, remote SHA, and restricted diff.
- [ ] T52. Make a fresh clone from the public URL being delivered and repeat verification against the remote SHA. Fix any failure, commit, publish, and repeat the proof on the new SHA. Deliver the public URL, validated SHA, and real limitations.

**Output:** public fork validated from its own URL, with all documentation on `main`.

## Priorities and risks

The evidence matrix is the critical path: it governs ADR selection, dates, links, and `Needs Input`. The HLD and diagrams can begin after the HEAD inventory, but final review must match links to applicable ADRs. Automated format checks help, but do not replace human verification of reasons and relationships. The executor should reserve time for remote validation after the final push.
