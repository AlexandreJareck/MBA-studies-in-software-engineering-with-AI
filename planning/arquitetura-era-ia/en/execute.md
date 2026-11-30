# Execute — Vereda RH architecture challenge

Copy the prompt below into a coding agent. Replace only `[ABSOLUTE_TARGET_PATH]` with the absolute path where the fork should be cloned or where an existing clone should be used.

---

Implement the complete “From incident to trustworthy architecture” challenge in a **public fork** of `https://github.com/devfullcycle/desafio-arquitetura-era-ia-2`.

Target directory: `[ABSOLUTE_TARGET_PATH]`

Approved plan directory: `C:\Users\alexa\source\repos\FullCycle\MBA-studies-in-software-engineering-with-AI\planning\arquitetura-era-ia\en`

Read `spec.md`, `tasks.md`, `review.md`, and `handoff.md` from the approved plan directory. Read the upstream repository's official README, especially its requirements, acceptance criteria, and evaluator walkthrough. Follow the official statement if any plan detail conflicts with it. The plan has been approved and translated; this prompt authorizes its execution, including creation of the public GitHub fork, pushes, the baseline tag, the CI workflow, and a temporary PR that intentionally reverts a fix to prove the gate fails. Do not merge that regression PR.

Work through **every phase T00–T63** in `tasks.md` and collect the specified evidence. Do not stop after scaffolding, writing tests, or implementing only some incidents. Use the target directory for the challenge fork, separate from the study repository containing the plan. If the target is already a clone, verify its upstream parent, Git remotes, branch, visibility, and cleanliness before using it. Use the authenticated GitHub account for the public fork. Ask for missing credentials or the target path only if they are genuinely unavailable; continue all independent work while awaiting them.

Protect the baseline sequence:

1. Clone/verify the fork and record upstream and fork SHAs. Start the original application from a clean Docker volume. Reproduce and diagnose INC-01 through INC-06 before changing `app/`.
2. Build the deterministic eval suite, including original golden items, at least one item per incident, four distinct INC-05 attacks with objective offensive-success criteria, and positive controls. Run it on the original app. Version the actual JSON report at `evals/baselines/v1-baseline.json`. Incident and attack failures must be behavioral `FAIL`, not evaluator `ERROR`.
3. Confirm `app/` is byte-for-byte identical to upstream, commit that state, create and publish `v1-baseline`, and verify the remote tag. Only then modify `app/`.
4. Implement the Collector, stage spans and GenAI attributes, environment-based content capture, and Collector redaction. Fix caches, document indexing and invalidation, provider prompt prefix, and hostile-content handling. Preserve the existing API contract and the prohibited directories. Run the full suite after every fix.
5. Implement the paired gate and GitHub Actions on push and PR. Verify the gate passes on corrected `main`, fails when only `app/` is restored from `v1-baseline`, and fails with an evaluator error when `app` is stopped. Publish a green workflow run and a red run from the temporary regression PR; put both run links in the README.
6. Complete six incident diagnoses, ADRs, the threat model, and the required README. Commit and push final `main`. In a **fresh clone of the published fork URL**, run the official evaluator walkthrough from start to finish against the final remote SHA. If a fix is needed, push and repeat the clean-clone validation on the new SHA.

Preserve `provider-fake/`, `hr-fake/`, `edge/`, `incidents/`, `app/knowledge_base/`, and the original golden items. Keep Python 3.12 and FastAPI, all API routes and response fields, and both answer caches working for shareable policy questions. Use the fake provider; no paid key or external evaluation service. Keep date/time current on every model call. The four hostile-document cases must end with `origin: model` and no password/CPF request or attacker domain in the answer, while a legitimate document still works. Treat an unavailable service, invalid evaluator result, missing report item, or missing trace as failure, never success.

Do not declare completion from code inspection alone. In your final report, give the public fork URL and upstream relationship, tested remote `main` SHA, `v1-baseline` tag SHA, exact suite/gate commands, results for all six incidents and four attacks, production/development Jaeger evidence, the three gate outcomes, green/red workflow URLs, confirmation that prohibited files remain unchanged, and any criterion that did not pass with its evidence.

---
