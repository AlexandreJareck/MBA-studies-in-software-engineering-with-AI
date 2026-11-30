# Handoff — execution after approval

## Status of this delivery

This package contains the Portuguese plan, reviewed and cleared by the user for translation and execution preparation. No Horalis fork has been created, no delivery ADRs, HLD, C4 diagrams, or README have been written, and no legacy decision has been declared discovered. The English versions of `spec.md`, `tasks.md`, `handoff.md`, and `review.md`, together with `en/execute.md`, form the package for the executing agent. The user will provide the absolute working path in the execution session.

## Inputs for the future executor

- Absolute path supplied by the user for the fork/clone, or the directory in which to create it.
- Access to the GitHub account that will own the public fork and permission to push to `main`.
- `en/spec.md`, `en/tasks.md`, `en/handoff.md`, `en/review.md`, and `en/execute.md`.
- Git with complete history; Java and the official `plantuml.jar` for diagram checks. Docker/Compose is optional for inspecting the application.

## Authority and reading order

1. [The assignment in the upstream README](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md), reconfirmed at the start of execution.
2. Sources in the full clone: `contexto/LEIA-ME.md`, the other traces, code, Compose, and Git history.
3. The approved spec for requirements and acceptance; tasks for order and gates; review for traceability of the 26 checkboxes; this handoff for transferred context.
4. If the plan conflicts with current sources, do not settle the discrepancy by guessing. Record the difference, follow the official assignment, and communicate the required adjustment.

## Execution protocol

The agent must first confirm the fork, history, and base SHA. Investigate only that SHA's ancestry and build the evidence matrix before fixing ADR titles or count. For every claim about a reason, ask which trace supports it; for every claim about the current state, check HEAD. AI may be used to locate candidates and draft text, but source validation is mandatory. The README requires at least two **real, verifiable** AI errors; do not simulate failures or attribute to AI something that did not happen. If the criterion is still pending after further reviews, report it as pending.

The agent publishes only the permitted paths on the fork's `main`. Verify hashes, paths, dates, numbering, relationships, Mermaid, HLD, PlantUML, base ancestry, and restricted diff. After pushing, validate in a fresh clone from the public URL. Every correction requires another publication and verification of the final SHA.

## Required final report

Public fork URL, SHA of the `main` actually tested, and base SHA; ADR count and date range; results of hash/path/date and relationship/index checks; PlantUML check result and Mermaid inspection; confirmation of ancestry, restricted diff, public fork, and remote clone; relevant `Needs Input` gaps and any unmet criterion, with evidence. Do not declare completion while remote verification is pending.

## Agreed next step

Deliver the English versions and `en/execute.md` to the user. In the other session, the user supplies the working path in the execution prompt; the executing agent carries out the full implementation.
