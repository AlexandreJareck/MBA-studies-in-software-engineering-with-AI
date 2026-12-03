# Result — Balcão harness execution

Record of the execution of the approved plan on 2026-11-29, and of the independent validation that followed on 2026-11-30. The full record, in Portuguese, is in `../resultado.md`.

## Delivery

| Item | Value |
|---|---|
| Public fork | https://github.com/AlexandreJareck/mba-ia-desafio-harness-legado |
| Upstream parent | `devfullcycle/mba-ia-desafio-harness-legado` (base `e515681`) |
| Default branch | `main` |
| Final `main` SHA | `8227d77` (after the independent validation) |
| First delivery SHA | `871174a3ebf6777efdeede962d88a61aa81f5e7d` |
| Environment | WSL 2 Ubuntu, Docker 28.4.0, Node.js 24.22.3 LTS and 26.13.1, npm 11 |

Commands, run from the root of the clone or worktree:

- start: `npm run up`
- stop: `npm run down`
- gates: `npm run gates`

## Outcome of the first delivery (2026-11-29)

- **Evaluator flow:** steps 1–11 passed in a new anonymous clone of the published URL, with two worktrees.
  - Both copies had distinct ports, databases (Compose projects) and attachment directories.
  - Browser login worked on both fronts, and triage finished within 6 s.
  - Tickets and attachments stayed isolated between the copies.
- **Black-box suite:** the official upstream suite passed 51/51 against each API.
- **Gates:** green. The official kit blocked 19/19 and the R1/R2 examples 3/3.
- **Hook:** it blocked both the type-error commit and the unused-variable commit.
- **Selective stop:** stopping one copy left the other's health check at 200.
- **Docs:** `AGENTS.md` is 50 lines.
- **Agents:** three agents worked on separate worktrees and branches (gates/integration, environment, refactoring).
- **Incidents:** three, each with a harness-fix commit: `fdb908e`, `b26c997` (+ `c2d2538`), `ee88366`.

## Independent validation (2026-11-30)

A separate session with a clean context ran `prompt-revisao-e2e.md`: the evaluator flow, environment edge cases, its own violation variants, broken tools, an adversarial hook test and a code review. It fixed nothing. Each round's findings were fixed in the fork and checked again.

| Round | SHA | Matrix (21 items) | Findings |
|---|---|---|---|
| 1 | `871174a` | 20 pass, 0 fail, 1 not verified | 3 major, 4 minor, nits |
| 2 | `0f3ee98` | 20 pass, 0 fail, 1 not verified | Majors fixed; 4 minor, 3 of them regressions from the fixes |
| 3 | `d4b01e3` | 20 pass, 0 fail, 1 not verified | All round-2 findings fixed; 2 minor |
| Short | `8227d77` | — | Both copies, black box 51/51 on each, step 3 in the browser, gates, kit and step 7 correct |

The three majors in round 1 were:

- G5 missed `import { env } from 'node:process'`;
- new `.js`/`.jsx` files escaped the tools;
- the hook checked the disk instead of the staged content.

The fixes are recorded as incidents 4 to 6 in the fork's `docs/incidentes.md` (`15d0e27`, `11a7525`, `4007c91` + `0f413d0`). The final hook runs the gates on an exact copy of the index (`git checkout-index`).

After the round-3 fixes, steps 1–11 were run again on a fresh anonymous clone of `4007c91`:

- triage in 3.6 s on each copy;
- the attachment was uploaded through the front's file input;
- black box 51/51 on both copies;
- kit 19/19 and the custom rules 3/3;
- both step-7 commits were blocked.

The reviewing session then added `0f413d0` and `8227d77` (G5 refinement and docs). Gates and the kit stay green at `8227d77`.

The full reports are in WSL, in `/home/alexa/.balcao-revisao/`.

## Open items

- **macOS untested:** the non-`/proc` paths (`ps -o lstart`, `lsof -d cwd`) and the hook's `mktemp -d` were only reviewed.
- **Node 26:** `libatomic1` was installed on 2026-11-30. The review rounds repeated the start, the black box, the gates and the hook on Node 26.13.1, with the same results.
- **Git identity in WSL:** configured on 2026-11-30.
- **Step 3 with the browser pane hidden:** in the final run, the login, the ticket and the attachment were driven by script inside the front's own page (filling fields, clicking buttons), not by mouse clicks or the native file picker.
- **Accepted nits:**
  - a tampered `scripts/gates.mjs` in the staged content passes the hook, which is equivalent to `--no-verify`;
  - R1 does not catch URLs built with `join` or templates with expressions;
  - `AppError` in `domain/` carries the HTTP status;
  - the "68 violations" figure in `docs/diagnostico.md` could not be reproduced.
