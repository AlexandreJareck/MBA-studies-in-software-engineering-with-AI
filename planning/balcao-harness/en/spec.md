# Spec — Balcão Harness

## Objective and source

Install a harness in the [Balcão base repository](https://github.com/devfullcycle/mba-ia-desafio-harness-legado) and deliver the result on the `main` branch of a **public fork created in the responsible person's GitHub account**. The deliverable is the URL of that fork, with all commits on the remote `main` branch and a result that anyone can reproduce by cloning that URL. The harness must let an agent start a clean copy, work in an isolated worktree, and prove that behavior has been preserved. The [official challenge statement](https://github.com/devfullcycle/mba-ia-desafio-harness-legado/blob/main/ENUNCIADO.md) and the base repository's `blackbox/` suite are the final references.

This spec defines the approved implementation contract. The exact command and tool names will be finalized during implementation after the baseline, provided the interface published in the README, AGENTS.md, and handoff is single and consistent.

## Out of scope and immutable contracts

- No feature, HTTP response, route, body, status, or error-code changes; do not change the contract observed by the official black-box suite.
- Keep the seed accounts and passwords, fake AI mode without a key by default, worker as a separate process, Express, Prisma, Postgres, React, and Vite.
- Keep `api/src/main.ts`, `api/src/config/`, `api/src/domain/`, `api/src/http/`, `api/src/services/`, `api/src/repositories/`, `api/src/integrations/`, `api/src/jobs/triage-worker.ts`, `web/src/`, `web/src/main.tsx`, and tests matching `api/src/**/*.test.ts`.
- No CI, deployment, remote application environment, or integration-test scope. The public GitHub fork is mandatory as the delivery artifact.
- Run on Linux/macOS with Docker, Git, and Node.js LTS. On Windows, develop through WSL.

## Diagnosis confirmed in the base code

- The README requires six steps in three terminals; `CLAUDE.md` names nonexistent directories and `npm run migrate`, and mandates fixed ports.
- `docker-compose.yml` publishes `5432`; the API and Vite start on `4000` and `5173`; CORS accepts only `http://localhost:5173`; the web client falls back to `http://localhost:4000`.
- `.env.example` and `attachment-service.ts` point to `/tmp/balcao/uploads`; two copies share attachments unless this changes.
- `api/prisma/seed.ts` uses `create` for users and tickets; a second run conflicts or duplicates data.
- `api/src/http/routes/attachments.ts` imports repositories; `api/src/services/attachment-service.ts` knows about `Request`, `HttpError`, and `process.env`. Rules G4, G5, and G6 require refactoring without changing behavior.

## Environment requirements

1. One documented command at the root installs dependencies reproducibly, configures the copy, starts Postgres, applies migrations, generates Prisma Client if needed, runs an idempotent seed, and starts the API, worker, and front end. No manual step beyond the Docker, Git, and Node.js LTS prerequisites; AI remains in fake mode.
2. Startup waits until Postgres and the API are ready, confirms that the worker and front end are alive, and prints the API and front-end URLs, database identifier/address, and absolute attachment directory path. A second invocation without stopping first succeeds and keeps the seed and processes correct.
3. Each worktree has free and distinct API/front-end/Postgres ports, a Compose identity derived from its full canonical path, its own volume or database, attachment directory, and API/worker/front-end processes. CORS and the front-end API URL point to that copy. Generated state is ignored by Git. Port allocation handles collisions and concurrent startup, including directories with the same name.
4. An idempotent stop command terminates only resources recorded for that copy, including child processes/groups started by npm wrappers and the worker, checks process identity before signaling PIDs (which may have been reused), and preserves the other copy. A partially failed startup either cleans up only resources it started or leaves state recoverable by the next startup/stop. Do not use `kill -9` by port or a generic `docker compose down -v` as the normal stop operation.
5. The seed uses stable identifiers and upserts/transactional checks to preserve the three accounts and example tickets without overwriting user-modified data, reverting already triaged tickets, or duplicating records on each startup. Preserve relationships between tickets, replies, and accounts. Check counts and login after the second startup, as well as behavior observed by the black-box suite.

## Mandatory gates

One command at the root runs every check even if one fails. At the end, it prints one line per violation, `G<n> path` (for a G10 unused dependency, also the package name), and returns a nonzero exit code if anything fails. A tool failure also fails the command; do not turn an execution failure into green gates. Tools must analyze all relevant files, including new files not imported by an entry point, type-only imports, and dependencies added only to `package.json`; no artificial suppressions or exclusions.

| ID | Contract to detect |
| --- | --- |
| G1 | TypeScript errors in `api/` and `web/`. |
| G2 | Lint with no errors or warnings; detect unused variables/imports and explicit `any` in both. |
| G3 | All `api/src/**/*.test.ts` unit tests pass. |
| G4 | `api/src/http/` does not import `@prisma/client` or `api/src/repositories/`. |
| G5 | `process.env` occurs only in `api/src/config/`; `import.meta.env` only in `web/src/config/`. |
| G6 | `api/src/services/` does not import `express`, `multer`, or `api/src/http/`, including `import type`. |
| G7 | The `openai` package is imported only in `api/src/integrations/`. |
| G8 | `web/` does not import files from `api/`, including `import type`. |
| G9 | No import cycles in `api/src/` or `web/src/`. |
| G10 | No unused files, exports (including types), or declared dependencies in `api/` and `web/`. |

Candidate tools: `tsc`, ESLint, Vitest, an import/dependency analyzer that includes type-only imports, and Knip. The final choice must be proven with `kit-gates/` and additional violations; names of files or patterns specific to the kit must not be hard-coded as shortcuts. The orchestrator must normalize diagnostics with an ID and path; if a tool fails without identifying a file, record an explicit infrastructure failure and return nonzero without inventing a code violation. Check relative imports, aliases, package/subpath imports, `import type`, type exports, and cycles among new files.

## Proposed custom rules

| ID | Motivation | Versioned violation to prove |
| --- | --- | --- |
| R1 | A literal address in code breaks two worktrees again. | Insert a fixed local API/front-end/database URL outside the permitted configuration modules; the gate reports the file and R1. |
| R2 | Ad hoc Prisma instances create connections and bypass the single data-access point; the current worker has one. | Insert `new PrismaClient()` outside the client module in `repositories/` and the seed; the gate reports the file and R2. |

These rules are proposals and will be adjusted only if the baseline reveals a false positive or a more relevant protection. Keep the motivation and an applicable example in a versioned file outside `api/src/` and `web/src/`.

## Hook and documentation

- Version a `pre-commit` hook and activate it during startup in a new clone. It runs the gates, covering at least types and lint; a commit with a type error or unused variable is blocked.
- Root `AGENTS.md` with at most 60 lines, serving as an index: startup, stop, gates, credentials, layer rules, and links to details. Every command/path it mentions must exist.
- `CLAUDE.md` points to `AGENTS.md`. The human-facing README contains prerequisites, commands, startup output, accounts, a G1–G10 and custom-rule table with tools and examples, decisions, and a link to incidents.
- `docs/incidentes.md` records at least three real errors by agents used during execution, the harness adjustment made in response, and the hash of an existing commit that contains it. Do not create fictional incidents during planning.
- R1/R2 examples must include a command to apply them, observe failure, and undo them without leaving the checkout dirty; the official kit also requires a clean `git status` at the start and end.

## Acceptance criteria

Reproduce steps 1–11 of the "Evaluator flow" in a clean clone and two worktrees: repeated startup; login and triage in both within 15 seconds; ticket/attachment/database isolation; the **official base repository's** black-box suite against each API; selective stop followed by restart; green gates; G1–G10 kit violations and R1/R2 examples failing with IDs and paths; hook blocking type and lint errors; no suppressions found; documentation and paths checked. Repeat the kit after changing gate configuration. Final validation must use a **new clone of the already published public fork URL**, without preexisting `.env`, `node_modules`, or other ignored files. Run the kit on a clean checkout after integrating and committing the green baseline. Confirm the fork has the correct upstream, public visibility, default `main` branch, and that the tested SHA is the remote SHA delivered.
