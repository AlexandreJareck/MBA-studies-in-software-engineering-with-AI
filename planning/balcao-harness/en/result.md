# Result — Balcão harness execution

Record of the execution of the approved plan on 2026-11-29. The full record, in Portuguese, is in `../resultado.md`.

## Delivery

| Item | Value |
|---|---|
| Public fork | https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado |
| Upstream parent | `devfullcycle/mba-ia-desafio-harness-legado` (base `e515681`) |
| Default branch | `main` |
| Tested remote SHA | `871174a3ebf6777efdeede962d88a61aa81f5e7d` |
| Environment | WSL 2 Ubuntu, Docker 28.4.0, Node.js 24.22.3 LTS, npm 11.19.1 |

Commands, run from the root of the clone or worktree:

- start: `npm run up`
- stop: `npm run down`
- gates: `npm run gates`

## Outcome

- **Evaluator flow:** steps 1–11 passed in a new anonymous clone of the published URL, with two worktrees, and no fix was needed after the push.
  - Both copies had distinct ports, databases (Compose projects) and attachment directories.
  - Browser login worked on both fronts, and triage finished within 6 s.
  - Tickets and attachments stayed isolated between the copies.
- **Black-box suite:** the official upstream suite passed 51/51 against each API.
- **Gates:** green. The official kit blocked 19/19 and the R1/R2 examples 3/3.
- **Hook:** it blocked both the type-error commit and the unused-variable commit, with no commit created.
- **Selective stop:** stopping one copy left the other's health check at 200.
- **Docs:** `AGENTS.md` is 50 lines.
- **Agents:** three agents worked on separate worktrees and branches (gates/integration, environment, refactoring).
- **Incidents:** three real ones, each with a harness-fix commit: `fdb908e`, `b26c997` (+ `c2d2538`), `ee88366`.

## Open items

- **Node 26 untested:** `libatomic1` is still missing in WSL. Node 24 LTS was used throughout.
- **No global git identity in WSL:** the hook test used a temporary repo-local identity.
- **macOS untested.**
- **Attachment in step 3:** it was sent with the same multipart request the front makes, because the browser pane cannot drive a file picker. The front's display of the attachment was checked in the browser.
