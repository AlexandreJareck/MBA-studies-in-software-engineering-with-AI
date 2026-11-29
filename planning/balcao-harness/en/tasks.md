# Tasks — Balcão harness implementation

Each task is complete only with the indicated evidence. Keep commands, results, and hashes in the future fork's execution record. The order follows dependencies; parallel work begins only after the baseline.

## Phase 0 — Preparation and baseline

- [ ] T00. Confirm access to the GitHub account that will own the deliverable; create a **public fork** of the base repository in that account (not a new repository without an upstream relationship), with `main` as the default branch. If a fork already exists, confirm it points to the correct base. Clone the fork on WSL/Linux/macOS, set `origin` to the fork and `upstream` to the base, verify permission to push to `main`, and record URLs and the upstream SHA. Do not work in the studies repository or alter the official suite.
- [ ] T01. Check the paths and commands cited in the original `CLAUDE.md` (`npm run migrate`, `api/src/controllers/`, `api/tests/`) and record discrepancies.
- [ ] T02. **Before editing**, start the project once exactly as described in the original README, with API, worker, and front end; log in and observe a ticket/attachment; run unit tests and the official black-box suite. Record preexisting failures, ports, processes, and seed counts. If the baseline does not start, record the cause and reproduce as much as possible before the first change.
- [ ] T03. Map `process.env`, `import.meta.env`, fixed URLs/ports, prohibited imports, cycles, dead files/exports/dependencies, and existing scripts. Record relevant API responses so the contract can be preserved.

**Output:** dated diagnosis, base SHA, and comparison contract. Gate to proceed: baseline observed and isolation points identified.

## Phase 1 — Gate contract, before refactoring

- [ ] T10. Define one command (suggestion: `npm run gates` at the root), final report format, and execution of every rule without short-circuiting. Formalize diagnostic → ID/path mapping.
- [ ] T11. Configure G1, G2, and G3 for API and web, including new files; install from lockfiles (`npm ci`) and maintain Node LTS compatibility. Unit tests continue to run without a database even after configuration is centralized.
- [ ] T12. Configure G4–G9 with import analysis that reaches `import type`, aliases, relative imports, package subpaths, and cycles; configure G10 for files, value/type exports, and dependencies in both packages. Include new files not reached by entry points and configure legitimate entry points (API, worker, seed, Vite, and tests) without excluding `src/`. Prove that false positives are not resolved by suppressions/exclusions.
- [ ] T13. Implement R1 and R2, recording their motivation and versioned violation examples. Make the examples fail and appear in the summary.
- [ ] T14. While the baseline is still red, validate detection with controlled violations and keep diagnostics; the official kit requires a green baseline. As soon as T22 makes the gates green, commit, confirm a clean `git status`, and run `bash kit-gates/verificar.sh . "<command>"` for each rule and together; repeat after each configuration change. Confirm the final summary cites the violation's ID and path, not only the tool's raw log.

**Output:** gates that identify real legacy violations and reproducible custom examples. Gate to proceed: no rule depends on a kit-specific file name.

## Phase 2 — Gate-guided refactoring

- [ ] T20. Centralize environment reads in `api/src/config/` and `web/src/config/`; pass configuration to consumers while preserving observable defaults and fake mode.
- [ ] T21. Remove repository and Prisma imports from `api/src/http/` by composing dependencies outside HTTP; remove Express, Multer, and HTTP modules from `services/` through DTOs/domain types and error mapping at the HTTP boundary. Preserve error messages/statuses, authorization, validation, and attachment formats.
- [ ] T22. Restrict `openai` to `integrations/`; centralize the Prisma instance used by the worker; resolve cycles, dead code, unused imports/exports/dependencies, types, and lint without disabling rules. Preserve fixed entries and directories. Confirm `openai` mode still compiles, even though tests use no key.
- [ ] T23. After each group of changes, run unit tests and the official black-box suite against a running API; compare statuses, bodies, and errors. Fix discrepancies without adding features.

**Output:** green `gates` and green official black-box suite in the individual environment. Gate to proceed: no suppressions and no `src/` file outside analysis.

## Phase 3 — Reproducible, isolated environment

- [ ] T30. Create root startup and stop commands. Install deterministically with `npm ci`, keep local configuration ignored, derive a stable identity from the worktree's full canonical path, allocate free and distinct ports, and use an exclusive Compose project/volume or database and attachment directory. Protect against allocation races and record resources/PIDs per copy; test two worktrees with the same name under different parent directories.
- [ ] T31. Apply migrations, generate Prisma Client, make the seed idempotent for users and example tickets without deleting data or reverting a triaged ticket, start API/worker/front end as separate processes, wait for health/readiness, and print URLs, database, and attachments. Check the three accounts, three example tickets, and absence of duplicates before/after the second startup.
- [ ] T32. Make repeated startup safe: detect processes and database for that copy, repair only missing resources, and preserve the seed. Test a partial/dead process, failed startup, and recovery. Stop checks PID identity, terminates child processes/groups of the API, worker, and front end and that worktree's Compose project, succeeds twice in a row, and allows a new startup without losing data/attachments.
- [ ] T33. Verify two simultaneous worktrees: distinct ports, database, attachments, and worker; each front end accesses its own API in the browser without CORS errors; tickets and attachments remain isolated; triage finishes within 15 seconds; the official black-box suite passes against both. Stop the second copy, confirm the first copy's `/api/health`, restart the second, then stop both.

**Output:** logs and proof of two simultaneous copies, repeated startup, and selective stop.

## Phase 4 — Hook and agent-facing documentation

- [ ] T40. Version a `pre-commit` hook and activate it during startup (`core.hooksPath` or an equivalent mechanism per clone/worktree). In a new clone, verify that it blocks a commit with a type error and then one with an unused variable, as in the official flow; confirm no commit was created and clean up the test files.
- [ ] T41. Write `AGENTS.md` with at most 60 lines and make `CLAUDE.md` only direct readers to it. Open a new agent session after the change to confirm it receives current instructions.
- [ ] T42. Rewrite the README with every required section, real commands, the gate/tool table, isolation, R1/R2 examples, and incidents.
- [ ] T43. During agent-based execution, record at least three **real** errors and one harness change for each. First commit each script/gate/hook/document fix; then add its verifiable hash to `docs/incidentes.md` and commit the record. Confirm all three fix commits appear in the published `main` history.

**Output:** navigable documentation, active hook, and three incidents with valid `git show --stat <hash>` output.

## Phase 5 — Evaluator rehearsal and delivery

- [ ] T50. Integrate agent branches into local `main`, resolve conflicts, run gates and the black-box suite, commit everything, and run `git push origin main`. Confirm on GitHub that the fork is public, has the base as parent, uses `main`, and that the remote SHA matches the local SHA.
- [ ] T51. In a new directory, **clone the public URL published in T50**, without ignored files, and repeat the evaluator flow in two worktrees. Run the upstream black-box suite against both, the full `kit-gates/`, and R1/R2. Check `git grep` for suppressions, full `src/` coverage, `wc -l AGENTS.md`, documented commands/paths, fixed entries, the hook, and incident hashes.
- [ ] T52. If T51 finds a failure, fix it on the working branch, integrate, commit, run `git push origin main`, and **repeat T51 in a new clone of the new SHA**. Only then provide the public fork URL, the remote SHA actually tested, test evidence, and any real limitations. Do not declare completion with verification pending.

## Suggested agent organization during execution

After T02, the gate agent establishes T10–T12 and integrates the initial contract. From then on, one agent can handle the environment (T30–T32) and another refactoring (T20–T22) in separate worktrees while the gate agent completes T13 and diagnostics. Integrate in small steps and run the black-box suite after each integration. The integration owner handles T14, T23, T33, and T50–T52, resolves conflicts, and records incidents involving actually observed errors. Do not commit concurrently to the same branch; each worktree uses its own branch until integration into `main`.

## Risks requiring specific proof

- Type-only imports and new files can escape tools configured only for `tsc` or files reachable from an entry point. Validate with the kit and new cases.
- The seed can pass on the second `up` yet duplicate tickets or overwrite passwords/data; check counts and login after repetition.
- Distinct ports without correct CORS and API URL can produce two front ends talking to the same backend; test in the browser and database.
- A global `down`, stale PIDs, or a shared Compose project name can kill the other copy; test selective stop with the first copy's health endpoint.
- A gate command can succeed when `tsc`, ESLint, or an analyzer fails before producing diagnostics; test tool failure and require a nonzero exit code.
- The kit injects a dependency only in `package.json` and files not reached by the app; check G10 and all new-file coverage without relying on a lockfile change.
- The hook can be configured in the development clone and missing in the evaluator's clone; test activation solely through the startup command in a new clone.
- The fork can be private, lack the upstream relationship, or the remote `main` can omit tested commits; confirm visibility, parent, branch, and SHA on GitHub and test a clone of the delivered URL after the last push.
- The 5–8 hour estimate is a challenge reference, not a promise; G4/G6 refactoring and clean-clone validation are on the critical path.
