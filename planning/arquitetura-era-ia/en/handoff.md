# Handoff — future execution of the challenge

## State of this package

This package contains the **approved plan in Portuguese** (`spec.md`, `tasks.md`, `handoff.md`), the coverage audit in `review.md`, the English versions in `en/`, and the `en/execute.md` prompt. The challenge code has not been modified, the deliverable fork has not been created, and no reproduction or tests have been run. The cited code paths were checked by reading the base repository; incident results and final decisions require observation in the environment.

The four documents were translated into English while preserving contracts, IDs, commands, and phase order. `en/execute.md` contains the prompt for another agent to carry out the full implementation; before sending it, replace `[ABSOLUTE_TARGET_PATH]` with the absolute path supplied by the user.

## Input for the executor

- The absolute path, supplied by the user, where the fork should be cloned or the working directory created.
- An authenticated GitHub account with permission to create a public fork, publish `main`, tag, workflow, and a temporary proof PR.
- Docker/Compose v2, Git, and the required ports available, or the ability to free them.
- This approved, translated plan, `en/execute.md`, and the [upstream README](https://github.com/devfullcycle/desafio-arquitetura-era-ia-2/blob/main/README.md).

## Authority and reading order

1. The official challenge statement in the upstream README, especially requirements, criteria, and evaluator walkthrough.
2. The approved `spec.md`: contracts, boundaries, and acceptance.
3. The approved `tasks.md`: order, dependencies, and evidence.
4. `review.md`: coverage matrix and edge cases to validate.
5. README, incidents, attachments, fake providers, golden, and code in the base clone. If a hypothesis in the plan differs from what is observed, follow the evidence and record the change in the diagnosis/ADR.

## Execution rules

- Work in the public fork of the upstream repository, in a directory separate from this study repository. Confirm parent, `main` branch, and remote before editing.
- Record the original SHA, Git status, and reproduction commands. Do not change `app/` until publishing the `v1-baseline` commit/tag with the original app and a real baseline report.
- Use the edge for questions and publications. Use `/admin/calls`, `hr-fake`, the database, and Jaeger as proof instruments; keep the same initial state for comparisons.
- Run the full suite after every fix. Never turn an evaluator failure into PASS. Keep a JSON report for each run and the tag's baseline immutable.
- Verify green CI on `main` and red CI in a temporary regression PR; do not merge the regression PR.
- Publish the final version and test a **new clone of the published URL**. Any later fix requires another push and validation of the final SHA again.

## Expected final report from the executor agent

Report the public fork URL and its upstream link, tested remote `main` SHA, `v1-baseline` tag SHA, suite/gate commands, results for the six incidents and four attacks, Jaeger evidence in production/development, gate results under all three conditions, green/red workflow URLs, preservation of prohibited directories, and observed limitations. Clearly distinguish verified fact from hypothesis or pending work.
