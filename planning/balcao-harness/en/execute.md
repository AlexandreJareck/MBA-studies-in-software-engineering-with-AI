# Execute — copy and paste into a new agent session

You are implementing the Balcão legacy harness challenge end to end. This is an execution request, not a request for another plan. Proceed autonomously through implementation, verification, GitHub publication, and final delivery.

Target path supplied by me: **[PASTE_ABSOLUTE_TARGET_PATH_HERE]**

Read these approved English documents first:

- `C:\Users\alexa\source\repos\FullCycle\MBA-studies-in-software-engineering-with-AI\planning\balcao-harness\en\spec.md`
- `C:\Users\alexa\source\repos\FullCycle\MBA-studies-in-software-engineering-with-AI\planning\balcao-harness\en\tasks.md`
- `C:\Users\alexa\source\repos\FullCycle\MBA-studies-in-software-engineering-with-AI\planning\balcao-harness\en\review.md`
- `C:\Users\alexa\source\repos\FullCycle\MBA-studies-in-software-engineering-with-AI\planning\balcao-harness\en\handoff.md`

On WSL, the same files are under `/mnt/c/Users/alexa/source/repos/FullCycle/MBA-studies-in-software-engineering-with-AI/planning/balcao-harness/en/`. Also read the official challenge statement at `https://github.com/devfullcycle/mba-ia-desafio-harness-legado/blob/main/ENUNCIADO.md` and the base repository's README and `kit-gates/README.md`. The official statement and its evaluator flow are authoritative if a planning detail is incomplete.

Use the target path as the working location. If it is already a clone, inspect its remotes and status before making changes; preserve unrelated work. If it is a directory for a new clone, create the clone there. Work in WSL on Windows. The deliverable must be a **public GitHub fork of `devfullcycle/mba-ia-desafio-harness-legado` in my authenticated account**, with all final commits on its remote `main` branch. Create the fork if it does not exist; if it exists, verify its upstream parent, public visibility, and push access. Set `origin` to the fork and `upstream` to the official base. Do not deliver only local files, a branch, or a pull request. The final deliverable is the public fork URL and the exact remote `main` SHA that passed validation.

Before editing the Balcão code, run the original README startup once and record the baseline. Check the original `CLAUDE.md` commands and paths before trusting them. Then follow `tasks.md` through the finish, including one clean-clone startup command and one stop command, two isolated worktrees, idempotent seed, G1–G10 plus two custom gates, pre-commit hook, AGENTS.md, README, and a record of at least three **real** agent errors with harness-fix commit hashes. Use multiple coding agents in separate worktrees/branches as the challenge requires, integrate carefully, and never invent incidents or bypass failing checks.

Preserve the existing API/front-end behavior and all fixed entry paths. Use the official upstream `blackbox/` suite as the behavior contract. Run the full official evaluator flow, including the gate kit and its output format, against two simultaneous copies. If a gate configuration changes, rerun the kit. No suppressions or artificial exclusions are acceptable. Keep fake AI as the default, the worker as a separate process, and the implementation compatible with Linux/macOS, Docker, Git, and Node.js LTS.

After local integration, commit and push everything to the fork's `main`. Then clone **the published fork URL** into a new empty directory and repeat the complete evaluator flow from that clone, with no preexisting `.env`, `node_modules`, or other ignored state. If any step fails, fix it, commit, push, and repeat the new-clone validation against the new remote SHA. Continue until all criteria pass. Only ask me for input if an indispensable account sign-in or unavailable credential blocks GitHub publication, or if the supplied path is inaccessible; complete all independent work first.

In your final response, give the public fork URL, tested remote `main` SHA, actual startup/stop/gates commands, evidence from both worktrees and the official black-box suite, gate-kit and custom-rule results, hook test, AGENTS.md line count, three incident commit hashes, and confirmation that a new clone of the delivered URL passed the evaluator flow. State any unmet criterion plainly instead of claiming completion.
