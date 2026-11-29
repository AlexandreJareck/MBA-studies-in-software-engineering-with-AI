# Prompt — independent review of the Balcão harness delivery

You are an independent reviewer. Another set of coding agents has delivered the "Balcão: domando um legado para agentes" challenge. Your job is to understand the challenge, verify the delivery against it independently, and do a rigorous code review. You review; you do not fix. Do not trust the delivery's own claims, including the README, `docs/incidentes.md`, the execution record and commit messages, until you have checked them yourself.

## What was delivered

- Public fork (the deliverable): https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado. The branch under review is `main` at `871174a3ebf6777efdeede962d88a61aa81f5e7d`. If `main` has moved, review that SHA and say so.
- Official base repository: https://github.com/devfullcycle/mba-ia-desafio-harness-legado, base commit `e515681`.
- Compare range: `git diff e515681..871174a`. This is the whole harness: gates, environment scripts, refactor, hook and docs.
- The work was split across three agents on separate branches, later merged into `main`:
  - gates and integration (`scripts/gates.mjs` and the gate configs);
  - environment (`scripts/harness/`, `docker-compose.yml`, the seed);
  - refactoring (`api/src/`, `web/src/`).

## Read first, in this order

1. `ENUNCIADO.md` in the base repo. This is the authority. Pay special attention to "Requisitos", "O que não pode mudar", "Critérios de aceite", "Fluxo do avaliador" (steps 1–11) and "Entregável".
2. The approved plan, in this folder: `spec.md`, `tasks.md`, `review.md`. Then the execution record: `result.md`, or `../resultado.md` for the Portuguese version.
3. In the fork:
   - `README.md`, `AGENTS.md`, `CLAUDE.md`, `kit-gates/README.md`;
   - `docs/ambiente.md`, `docs/gates.md`, `docs/regras-proprias.md`, `docs/diagnostico.md`, `docs/incidentes.md`.
4. The code:
   - `scripts/gates.mjs`, `eslint.config.mjs`, `.dependency-cruiser.cjs`, `api/knip.json`, `web/knip.json`;
   - `.githooks/pre-commit`;
   - `scripts/harness/up.mjs`, `scripts/harness/down.mjs`, `scripts/harness/lib/core.mjs`;
   - `docker-compose.yml`, `api/prisma/seed.ts`;
   - everything changed under `api/src/` and `web/src/`.

## Rules

- **Read-only toward GitHub.**
  - Never push to the fork and never open PRs or issues on it.
  - Never modify the base repository.
  - Work only in new clones in a scratch directory of your own.
- **Environment.**
  - Linux or macOS, with Docker, Git and Node.js LTS. On Windows, use WSL.
  - Known local constraint on the author's WSL: Node 26 needs `libatomic1`, which may be missing. Node 24 LTS works. Record which Node you used.
  - If git has no user identity, set one only inside your scratch clone. Otherwise `git commit` fails before the hook runs.
- **Planting violations.** Plant them only in your scratch clone, and restore a clean `git status` afterwards.
- **Cleanup when you finish.**
  - `npm run down` in each copy.
  - Remove your test Compose projects and volumes. `docker compose -p <your test project> down -v` is fine, but only for projects you created.
  - Delete your scratch directories.
  - Never touch containers, processes or volumes that you did not start.
- **Honesty.**
  - Do not invent results. Every claim in your report needs a command and an output excerpt, or a file:line reference.
  - If you could not run something, say so and say why.

## Part A: independent run of the evaluator flow

Run steps 1–11 of the "Fluxo do avaliador" exactly as written, in a new empty directory:

- clone the fork's URL anonymously, as `copia-a`;
- create `copia-b` with `git worktree add ../copia-b`;
- clone the official base repo as `base-oficial` for the black-box suite.

Use the start command exactly as the README gives it, and use the addresses that its output prints.

For step 3, use a real browser if you have one: log in on both fronts, open the ticket "Fatura em dobro, urgente" / "Paguei duas vezes a mesma fatura.", and check that it changes to "Financeiro / prioridade Urgente" within 15 s. Otherwise, reproduce it over HTTP and state that limitation.

Record pass or fail for each step, with evidence.

Then go beyond the scripted flow. These are edge cases from the approved `review.md`:

1. **Concurrent startup.** Start both copies at the same moment and check that they get distinct ports.
2. **Same folder name.** Use two clones whose final folder has the same name, under different parents.
3. **Repeated `up` and the seed.** Run `up` repeatedly after the worker has triaged a seed ticket. The seed must not duplicate, revert the triage or change passwords.
4. **Crash recovery.**
   - Kill the API's process group by hand, then run `up` and check that only the API restarts.
   - Kill only the `npm` leader, then check that no orphaned `tsx` children remain.
5. **Partial failure.** Occupy the recorded API port with an unrelated listener before `up`, and check that `up` moves to another port and that CORS and the front's API URL follow it.
6. **Selective stop.** `down` twice in a row; `down` on one copy never affects the other; data and attachments survive `down` then `up`.
7. **Reused PIDs.** Can `down` ever signal a process it did not start?
8. **Fresh-clone state.** The hook must be active right after the first `up`, with no extra step.

## Part B: gate verification

1. In `copia-a`, on a clean tree:
   - run `npm run gates`, which must exit 0;
   - run `bash kit-gates/verificar.sh . "npm run gates"`;
   - run `bash harness/regras-proprias/verificar.sh . "npm run gates"`.
2. **Write your own violations.** The official grader uses other names and other ways of writing the same errors; a gate that only recognises the kit fails. Plant at least two new variants per rule, G1 to G10 plus R1 and R2, always as new files inside the fixed folders. For each one, check three things: the gates exit non-zero, the final list has a line with the rule's ID and the file on the same line, and the run did not stop at the first failure. Ideas:
   - `export type ... from` re-exports;
   - `import()` and `require()`;
   - `openai/...` subpath imports;
   - three-file cycles and type-only cycles;
   - `process['env']`, `const { env } = process`, `globalThis.process.env`, `import.meta['env']`;
   - URLs with credentials or IPv6 (`[::1]`);
   - `new (require('@prisma/client').PrismaClient)()`;
   - an unused `enum` or class member;
   - an unused `devDependency`, or a dependency added only to `web/package.json`;
   - a test file that throws at import;
   - a `.tsx` file with a type error;
   - violations in files outside `src/`, for example `api/test/` or `web/vite.config.ts`, where the rule applies there.
3. **Tool failure.** Break each tool in turn (an invalid config, a missing binary, a broken tsconfig). The command must exit non-zero, show `ERRO-FERRAMENTA`, never report green, and never invent a file violation.
4. **Suppressions and exclusions.**
   - Run the step-8 grep.
   - Read every tool config and confirm no file under `api/src/` or `web/src/` is excluded, except the exceptions that define a rule (`config/` for G5 and R1, `api/src/repositories/prisma.ts` for R2).
   - Judge whether any config option weakens a rule silently. Example to judge: `argsIgnorePattern: '^_'` in `@typescript-eslint/no-unused-vars`. Is it a legitimate convention for Express handler arity, or a loophole for G2? Could an unused variable or import escape?
5. **Repeated runs.** Run the kit twice more. If you find a gap, prove it with the planted file and the gates output.

## Part C: code review

Review `e515681..871174a` file by file, prioritising correctness, then robustness, then maintainability. Look in particular at the following.

**Behaviour contract.** The black-box suite passing is necessary but not sufficient. Compare the refactored HTTP layer with the original, by reading code and with curl against a running copy, checking:

- status codes, error codes and messages for every route;
- error mapping: `AppError`, the Multer 422, JSON parse 400, the 404 route, the 500 fallback;
- auth: missing, invalid and expired tokens, roles;
- validation messages;
- date serialization;
- the download headers `Content-Type` and `Content-Disposition`, including non-ASCII names;
- the upload size and type limits;
- the fake AI classification and suggestion texts, and the `[falha-ia]` triage failure;
- that the `openai` mode still compiles.

The refactor agent itself flagged these behaviour questions. Decide whether each one is acceptable under "nenhuma resposta diferente":

1. CORS returns a fixed `Access-Control-Allow-Origin` with a single origin, and reflects the matching origin when `WEB_ORIGIN` has several.
2. Any `AI_MODE` value other than `openai` is treated as fake.
3. The OpenAI suggest-reply prompt chosen.
4. `TicketService.getDetails` now throws 404 where it used to throw a TypeError (500) on a race.
5. A verified token with no `sub` or `role` still passes auth.

**Layering and design.**

- Is the composition root (`api/src/main.ts`, `api/src/jobs/triage-worker.ts`) clean?
- Do services depend only on domain types and DTOs?
- Is `AppError` in `domain/` a reasonable choice?
- Does any service still leak HTTP concepts?
- Are the unit tests still meaningful, or were assertions weakened while removing `any`?

**Gates orchestrator (`scripts/gates.mjs`).**

- Parsing robustness: tsc output with spaces in paths, multi-line diagnostics, ESLint fatal parse errors, Vitest import errors, dependency-cruiser cycle payloads, the Knip JSON shape across versions.
- Mapping to IDs, deduplication, the exit code, parallel execution, temporary files left behind, behaviour when `node_modules` is missing.
- Does it work on macOS (paths, `os.tmpdir()`)?

**Environment scripts (`scripts/harness/`).**

- Lock correctness and stale-lock handling, including the race window when breaking a stale lock.
- The port registry in `TMPDIR`, and what happens after a reboot.
- `portFree` semantics on IPv4 and IPv6, and the fetch-blocked port list.
- Process identity: `/proc` starttime on Linux, the `lstart` fallback on macOS, BSD `ps` flags.
- Process-group kill and descendants; SIGTERM then SIGKILL.
- `docker compose` project naming, so two folders with the same name never collide.
- `.env` merge: preserved keys versus managed keys.
- `npm ci` stamp logic, `prisma generate` and `migrate deploy` on `balcao_test`.
- Error paths: Docker down, no daemon permission, a port taken mid-start, Postgres slow to start.
- Look for Linux-only or GNU-only assumptions. The evaluator may use macOS.

**Seed (`api/prisma/seed.ts`).** Idempotency under repeated runs and on a database created by the old seed. The transaction. It must not overwrite user changes.

**Hook.** `.githooks/pre-commit`:

- Does it run type checking and lint visibly from its own configuration?
- Does it check the working tree instead of the staged content, and does that matter?
- How long does it take?
- What happens in a worktree, and with `core.hooksPath` shared across worktrees?

**Docs.**

- Every command and path cited in `AGENTS.md` exists and works; placeholders are explained; it is at most 60 lines.
- `CLAUDE.md` points to `AGENTS.md`.
- The README has every section the "Entregável" requires.
- The docs match the code: commands, file names, output format, isolation design.

**Incidents.**

- For each entry in `docs/incidentes.md`, `git show --stat <hash>` must show a commit that is in `main` and changes the harness (scripts, gate config, hooks or agent docs).
- Judge whether the change actually prevents the described error from happening again.
- Flag anything that looks fabricated or unsupported by the history.

**Fixed paths.** Step 11's `ls -d` passes, and the tests still match `api/src/**/*.test.ts`.

## Report format (your final message)

1. **Verdict.** Does the delivery meet the challenge? Say yes, yes with reservations, or no, in one paragraph.
2. **Evaluator flow table.** Steps 1–11 and the extra edge cases: pass, fail or not run, each with a short evidence excerpt.
3. **Gate verification.** Kit result, custom-rule result, a table of your own planted variants (rule, file, caught or not, the output line), and the tool-failure results.
4. **Findings,** most severe first. Each finding has:
   - a severity: blocker (fails an acceptance criterion), major (a real bug or risk), minor, or nit;
   - a `file:line`;
   - what is wrong;
   - a concrete failure scenario or reproduction (command and output);
   - a suggested fix, in one or two sentences.

   Separate confirmed findings, which you reproduced, from suspected ones, which come from reading only.
5. **Behaviour-contract notes.** Your decision on each of the five flagged behaviour questions.
6. **What you could not verify,** and why (for example macOS, or Node 26).
7. **Cleanup confirmation:** what you started and that you removed it.
