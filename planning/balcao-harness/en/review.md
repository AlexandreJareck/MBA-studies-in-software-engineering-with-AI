# Coverage review — Balcão Harness challenge

Review of the plan against the supplied challenge statement and base repository files. **Coverage here means a requirement is planned, not that implementation has been validated.** No Balcão tests were run during this stage.

## Traceability to the evaluator flow

| Step | What the evaluator checks | Plan coverage |
| --- | --- | --- |
| 1 | Clean clone; complete `up`; addresses/database/attachments printed; second `up`; login. | Spec environment 1–5; T00, T30–T32, T51. |
| 2 | Two simultaneous worktrees with distinct ports, database, and attachments. | Spec environment 3–4; T30, T33, T51. |
| 3 | Each front end accesses its own API; ticket, attachment, and worker are isolated; triage within 15 seconds. | Spec environment 2–3 and acceptance; T33. |
| 4 | The **upstream** black-box suite passes against both APIs without a key. | Spec contracts/acceptance; T02, T23, T33, T51. |
| 5 | Gates pass and block new G1–G10 violations, with an `ID path` summary and no early stop. | Spec gates; T10–T14, T20–T22, T51. |
| 6 | Two motivated custom rules with versioned examples that fail. | Spec R1/R2; T13, T42, T51. |
| 7 | Hook active after `up` blocks type and lint errors in a new clone. | Spec hook; T40, T51. |
| 8 | No suppressions or excluded `src/` files. | Spec gates/acceptance; T12, T22, T51. |
| 9 | Selective `down`; the other API stays alive; restarting the stopped copy works. | Spec environment 4; T32–T33, T51. |
| 10 | AGENTS <=60 lines; CLAUDE points to it; commands/paths; incidents and README. | Spec documentation; T41–T43, T51. |
| 11 | Fixed entries and directories preserved. | Spec contracts; T22, T51. |

## GitHub delivery: completion condition

The challenge requires a URL, not merely a finished local directory. T00 creates or confirms a **real public fork** of the upstream in the responsible person's account and verifies that `origin` points to it. Agents may work in branches, but T50 integrates and pushes all commits to remote `main`. T51 clones **that published URL** into an empty directory and executes all 11 steps. If any change is needed, T52 requires a new commit, push, and validation in another clone. Delivery is complete only when the public URL, upstream parent, default `main` branch, and tested remote SHA match. Incident hashes must also be in the published history.

## Edge cases requiring proof

1. **Duplicate startup:** `up` must not create a second API/worker/front end, duplicate tickets, or reset a ticket that the worker already triaged. Login for all three accounts remains valid.
2. **Partial failure:** the database starts but the API fails, or the API starts but the front end/worker fails; the next `up` recovers the copy without duplicate processes, and `down` cleans up what belongs to it.
3. **Occupied port and race:** two concurrent startups or a selected port becoming occupied between discovery and bind; allocate/retry without killing someone else's process. Directories with the same name under different parents must not share a Compose identity.
4. **Safe stop:** a reused PID must not cause an unrelated process to be terminated; two consecutive `down` calls must work and leave the other worktree and its data intact. `down`/`up` must not erase attachments or the database for the same copy.
5. **Correct front end:** distinct ports are insufficient. Login and ticket creation in the browser must confirm each front end's own API URL and CORS configuration.
6. **Gates on new code:** orphan files, type exports, `import type`, aliases, relative imports, an `openai` subpath import, a new cycle, and a dependency added only to `package.json` must be detected. G1/G2/G3/G10 must produce a usable file line.
7. **Tool failure:** failure to run `tsc`, lint, Vitest, or an analyzer must return nonzero; the orchestrator still attempts the other rules and does not invent a file diagnostic.
8. **Clean kit:** `kit-gates/` produces a valid result only when the gates already pass without violations and `git status` begins clean. Repeat after each gate-configuration change.
9. **Hook in a new clone:** local configuration in the development clone does not prove the deliverable; activation comes from `up`, and test commits must be rejected without dirtying final `main`.
10. **HTTP contract:** when separating HTTP/services, preserve error messages and codes, upload/download, authorization, date serialization, fake suggestions, and triage. OpenAI mode only needs to keep compiling.
11. **Reliable documentation:** every AGENTS and README command runs from the stated directory; every link/path exists. Three incidents require an observed error, a real adjustment, and a commit hash that changes the harness.
12. **Remote delivery:** success in a local worktree does not prove the fork. Confirm anonymous access to the URL, correct parent, `main` SHA, and no unpushed local commits; reproduce the evaluation from the final URL.
13. **Child processes:** npm wrappers can leave Node processes alive after only the parent PID is killed. Stop must terminate the whole tree/group it started while preserving other copies' processes.
14. **Configuration and unit tests:** moving `process.env` into `config/` must not make unit tests depend on a database or `.env`; preserve test injection/defaults and compile OpenAI mode without a key.
15. **Real incidents:** if there are fewer than three agent errors with a harness fix and commit, the deliverable does not yet meet the challenge. Continue the agents' real work and record only errors actually observed; do not create artificial failures to fill the log.

## Deliberately open decisions

- Exact lint, import-graph, and dead-code tools; decide only after proof with the kit and additional cases.
- Exact names of `up`, `down`, and `gates` commands; they must be unique and identical in README, AGENTS, and the report.
- Postgres isolation model (one instance per worktree or one database per worktree). The required outcome is an effectively isolated database and port, identified in `up` output.
- Background-process mechanism and PID tracking; it must work on Linux/macOS and survive the end of the terminal that invoked `up`.
- Operational tool used to create the fork and push (GitHub web, CLI, or an API available to the executor). The required outcome is verifiable on GitHub; the evaluator does not depend on that tool.

These are implementation decisions, not requirement gaps. If the baseline reveals a new constraint, update the spec and matrix before implementing a solution that changes the contract.
