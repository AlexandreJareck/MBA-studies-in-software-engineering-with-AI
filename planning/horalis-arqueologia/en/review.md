# Part-by-part review — Horalis archaeology plan

Review of `spec.md`, `tasks.md`, and `handoff.md` against the [official assignment](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md), consulted on 2026-11-29, and `contexto/LEIA-ME.md`. **Planned coverage does not mean a criterion has already been met:** the fork, ADRs, and other artifacts have not yet been implemented. The observed base SHA was `683762ff17c93179b597bb06c703a80d82d82d06`; the executor must reconfirm it.

## Part 1 — Sources, fork, and restrictions

| Criterion | Coverage | Edge case and required proof |
| --- | --- | --- |
| Real public fork and full clone | Spec: objective/boundaries; T00; handoff: inputs | A new repository without a fork relationship or a `--depth` clone invalidates the delivery. Confirm parent, visibility, `main`, and complete history. |
| Preserve the base and cite existing hashes | Spec: boundaries/acceptance; T02, T50–T52 | Fix the upstream SHA before editing; inspect only its ancestry. Rebase, squash, or side-branch commits cannot serve as legacy evidence. |
| Only permitted paths may change | Spec: boundaries/acceptance; T50–T52 | `git diff` does not show untracked files. Also check `git status --porcelain` and validate in a fresh clone. |
| 2019–2025 sources and incomplete traces | Spec: method; T01–T02 | Start with `contexto/LEIA-ME.md`. The 2026 export must not be taken as the decision date. A Slack message or old document is not automatic proof of the current state. |

## Part 2 — ADRs and historical evidence

| Criterion | Coverage | Edge case and required proof |
| --- | --- | --- |
| 8–16 atomic ADRs, names, and chronological numbering | Spec: contract; T10–T13, T20 | Ties on the same day are allowed; `Proposed`/`Rejected` status does not justify an ADR outside the 3 Es. If there are more than 16 valid candidates, prioritize coverage and explain the selection. |
| MADR, literal status/date values, and complete sections | Spec: contract; T20–T21 | A plugin may translate `Needs Input` or statuses, change date format, or omit commits. Check literal values and positive/negative sections. |
| Hash, file, and date per ADR | Spec: method/contract/acceptance; T10, T21, T50 | Verify the hash in Git, exact path at HEAD or in history, and date in a commit/trace **cited in the ADR**. Watch for removed or renamed files and commit timezones near midnight. |
| Reasons, options, and consequences without invention | Spec: method/contract; T12, T20–T21 | A diff demonstrates a change, not its reason. If a source does not answer, use `Needs Input` with a specific question instead of a guess; keep the required section. |
| Disagreement, lifecycle, and relationships | Spec: method/contract; T10, T12, T22 | Record conflicting accounts of a reason and justify the chosen source. Supersession/amendment has links on both sides; a replaced ADR gets `Superseded`. Supported dependencies also belong in the record. |
| Exclusion of cases that do not warrant ADRs | Spec: contract/index; T11, T23 | A candidate excluded in the index differs from a `Rejected` ADR. Every exclusion needs evidence and a 3 Es justification. No exclusion may become an ADR to fill the count. |

## Part 3 — Index and relationship diagram

| Criterion | Coverage | Edge case and required proof |
| --- | --- | --- |
| Complete timeline | Spec: index; T22–T23 | Check number, title, status, date, order, and link for **every** ADR, including superseded ones. |
| Mermaid renders and matches metadata | Spec: index/acceptance; T22, T42, T50 | Every declared pair appears in the graph; no extra arrow appears. Also check direction/label and actual rendering on GitHub. |
| At least four exclusions | Spec: index; T11, T23 | Candidates must actually be assessed, each with a hash or trace. Generic reasons such as “not architectural” do not demonstrate the 3 Es rule. |

## Part 4 — HLD and C4 at HEAD

| Criterion | Coverage | Edge case and required proof |
| --- | --- | --- |
| Ten HLD sections | Spec: HLD; T30–T31 | Technical objective, overall architecture, components, request flow, data model, public interfaces, scalability, security, observability, and risks. Where a source does not support operational detail, make that limit explicit. |
| Current picture, complete containers, links to applicable ADRs | Spec: method/HLD; T30–T31 | Check code/routes/configuration/Compose at HEAD; exclude removed components. Distinguish a Docker service from a C4 container and development configuration from undocumented production infrastructure. |
| Current C1, C2, C3 with C4-PlantUML | Spec: C4; T32 | C1 includes people and external systems, C2 every container and technology/protocol on **every** relationship, C3 application components. The mobile app remains a client; do not invent its internals. |
| Compilation and consistency across views | Spec: C4/acceptance; T32, T42, T50 | Compile starting with C1 using the official `plantuml.jar`; at the end, use the evaluator's `-checkonly` in a compatible shell. Review content, not only syntax. |

## Part 5 — Process README and AI tools

| Criterion | Coverage | Edge case and required proof |
| --- | --- | --- |
| Tools, roles, and investigation order | Spec: README; T40–T41 | Report only tools actually used. The narrated order must match the executed process. |
| Two real prompts in code blocks | Spec: README; T40–T41 | Preserve the original or adapted wording used and explain each prompt's role. |
| Two concrete AI errors, evidence, and correction | Spec: README; T40–T41; handoff | Record the observed error, hash/file that disproves it, and the correction. Further reviews may reveal errors; if they do not reveal two, the criterion remains pending and must not be invented. |
| Delivery navigation | Spec: README; T41 | Point to ADRs/index, HLD, and C4 with links and reading order. An assignment link may point to the upstream README at the base SHA. |
| Course plugins are optional | T32, T40 | The ADR generator needs corrections to status, date, `Needs Input`, and commits; the C4 generator expects an FDD that does not exist. If used, provide the HEAD inventory/HLD and review its output. |

## Part 6 — Final validation and transfer

| Criterion | Coverage | Edge case and required proof |
| --- | --- | --- |
| Evaluator's eight-step flow | Spec: acceptance; T42, T50–T52 | Mechanical checks cannot prove coverage of the hidden list; manually review decisions, exclusions, relationships, and architecture. |
| Verifiable publication | Spec: acceptance; T51–T52; handoff | Clone the public URL **after the final push**. Any correction requires a new SHA and new proof. Report the remote SHA actually validated. |
| User-requested sequence | Handoff: status/next step | Portuguese plan reviewed; now, faithful translation of spec/tasks/handoff/review and creation of `en/execute.md`. In the other session, the user will provide the path for execution. |

## Second pass — traceability for the evaluator's 26 checkboxes

In each row, **covered** means the spec defines the contract and the tasks require a check; approval of this plan is not approval of the future artifact.

### ADRs — checkboxes 1 through 10

| No. | Individual requirement | Plan and verification |
| --- | --- | --- |
| 1 | 8–16 direct files, pattern, continuous 001, ordered dates | Spec: contract; T13, T20, T50: list files, compare numbers and dates, allow same-day ties. |
| 2 | Status/date in metadata; context, options, decision, and positive/negative consequences | Spec: contract; T20–T21, T50: inspect each file and literal values. |
| 3 | One decision per ADR | Spec: contract; T10, T20–T21, T42: compare the decision matrix with each text, including two decisions in one commit. |
| 4 | Hash and path per ADR, all existing | Spec: contract/acceptance; T21, T50: `git cat-file -e` for each hash and `git log main --oneline -- <path>` or HEAD for each path. |
| 5 | Cited date matches a commit/trace and falls within the decision window | Spec: method/acceptance; T10, T21, T50: first record, last implementing commit, timestamp/timezone, and citation in the ADR itself. |
| 6 | At least eight decisions from the hidden list | Spec: contract; T10–T13, T42: broad investigation, matrix, and manual review. **The hidden list prevents advance proof of 100% actual coverage.** |
| 7 | No ADR for a case excluded by the 3 Es, at any status | Spec: contract; T11, T20, T23, T42: compare included and excluded candidates; do not use `Rejected` to evade the rule. |
| 8 | Supersession, amendment, and dependency with links, reciprocity, and `Superseded` | Spec: contract/lifecycle; T10, T22, T42: check each pair, direction, status, and source. |
| 9 | `Needs Input` where reason or alternatives are missing | Spec: method/contract; T12, T20–T21, T42: explicit question instead of an undocumented answer. |
| 10 | Disagreement over reasons recorded and chosen source justified | Spec: method/contract; T12, T21, T42: compare the conflicting traces. |

### Index — checkboxes 11 through 13

| No. | Individual requirement | Plan and verification |
| --- | --- | --- |
| 11 | Complete ordered list with number/title/status/date/link | Spec: index; T22–T23, T50: compare one by one with direct ADR files. |
| 12 | Mermaid renders and contains the same pairs as metadata | Spec: index/acceptance; T22, T42, T50: two-way pair comparison and viewing on GitHub. |
| 13 | Four exclusions with evidence and application of the 3 Es | Spec: index; T11, T23: check hash/trace and individual justification. |

### HLD — checkboxes 14 through 16

| No. | Individual requirement | Plan and verification |
| --- | --- | --- |
| 14 | Ten required sections | Spec: HLD; T31, T42: check all sections and supported content. |
| 15 | HEAD state, no removed legacy mechanism presented as current, all current containers | Spec: method/HLD; T30–T31, T42: code and Compose inventory, review of removed mechanisms. |
| 16 | Links to applicable ADRs for the choices described | Spec: HLD; T31, T42: cross-check HLD choices with ADR status/lifecycle. |

### C4 — checkboxes 17 through 19

| No. | Individual requirement | Plan and verification |
| --- | --- | --- |
| 17 | One PlantUML file per C1/C2/C3, level in name, C4 inclusion | Spec: C4; T32, T50: check three files and `!include <C4/...>` or equivalent. |
| 18 | All three pass official `-checkonly` | Spec: C4/acceptance; T32, T50: run from C1 onward and repeat on the final set with official Java/jar. |
| 19 | Current C1, C2, and C3 content; protocol/technology on each C2 relationship | Spec: C4; T30, T32, T42: semantic comparison with the HEAD inventory and HLD. |

### README — checkboxes 20 through 24

| No. | Individual requirement | Plan and verification |
| --- | --- | --- |
| 20 | AI tools and each one's role | Spec: README; T40–T41: check the account against actual work records. |
| 21 | Investigation and production order | Spec: README; T40–T41: compare narrative with the sequence executed. |
| 22 | Two used/adapted prompts in code blocks | Spec: README; T40–T41: preserve and transcribe the actual prompts. |
| 23 | Two real errors, evidence, and correction | Spec: README; T40–T41, handoff: record wrong outputs and their refutation. **Cannot be certified before execution.** |
| 24 | Locations of all artifacts and reading order | Spec: README; T41–T42: check links and navigation. |

### Restrictions — checkboxes 25 and 26

| No. | Individual requirement | Plan and verification |
| --- | --- | --- |
| 25 | Current base SHA is an ancestor of fork `main` | Spec: boundaries/acceptance; T00, T51–T52: recheck upstream before publication and run `git merge-base --is-ancestor`. |
| 26 | Diff outside the four permitted paths is empty | Spec: boundaries/acceptance; T50–T52: run the evaluator's exact command, review `git status --porcelain`, and repeat in the remote clone. |

### Requirements outside the checkboxes

| Topic | Coverage |
| --- | --- |
| Documentation only, with no bug fixes, refactoring, or excluded artifacts | Spec: boundaries; T50–T52. |
| Incomplete, conflicting sources and reliability of exported context | Spec: method; T01, T10–T12, T21. |
| Original README replaced, with optional assignment link | Spec: README; T41. |
| Mobile app only as an external client | Spec: boundaries; T30–T32. |
| Running the application is optional; plugins are optional and have pitfalls | Spec: boundaries; T32, T40; handoff: inputs. |
| Deliver a public URL with everything on `main`, without rebasing/squashing/force pushing base history | Spec: objective/boundaries/acceptance; T00, T51–T52. |

## Review outcome

All **26 explicit checkboxes** and the requirements outside them are represented in the revised plan. The following issues that could have produced false or insufficient evidence were corrected: surveying every branch, filling consequences by inference, confusing an excluded candidate with a `Rejected` ADR, confusing export and decision dates, treating Docker services as C4 containers, PlantUML glob behavior in different shells, untracked files missed by `git diff`, ADR lifecycle, and upstream changes before publication. Actual coverage of the hidden decision list, two observed AI errors, and diagram correspondence with HEAD can only be confirmed during execution.
