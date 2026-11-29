# Handoff — execution of the approved plan

## Status of this deliverable

This package contains the approved plan in Portuguese and its English version in `en/`. **There is no fork yet, no change to Balcão, no baseline run, and no test result.** The `execute.md` document in this directory receives the project path and instructs another agent to complete the implementation.

## Input the executor must receive

- Absolute path to the clone or directory where the fork/clone should be created, to be provided by the user later.
- An authenticated GitHub account for creating the public fork and pushing commits. If a fork URL already exists, verify its parent/visibility; otherwise create the fork in T00 as part of the execution stage.
- The four approved, translated documents, plus `execute.md` in this directory.
- Access to Docker, Git, Node.js LTS, and a coding agent. On Windows, use WSL.

## Reading order and authority

1. `ENUNCIADO.md` from the [official upstream](https://github.com/devfullcycle/mba-ia-desafio-harness-legado/blob/main/ENUNCIADO.md), especially the evaluator flow.
2. Approved `spec.md`: contracts and acceptance criteria.
3. Approved `tasks.md`: sequence, evidence, and phase gates.
4. Approved `review.md`: traceability to the evaluator flow and edge cases.
5. README, `CLAUDE.md`, code, and `kit-gates/README.md` in the base clone. Check commands/paths in `CLAUDE.md` before following them because it contains incorrect instructions.

## Executor protocol

- Start with the original baseline described in the README **before editing**. Record SHA, commands, failures, HTTP behavior, and Git status.
- Create independent branches/worktrees for agents; integrate results in small steps. Using agents during execution is mandatory, as is recording three real errors with harness adjustments and commits; do not invent incidents.
- Implement gates early to reveal violations; refactor under their guidance. Rerun the kit after every configuration change. Preserve the official black-box contract and fixed entries.
- Deliver startup/stop/gates commands that work from a clean clone and with two simultaneous copies. The output of `up` supplies the addresses for testing. Partial failures must be recoverable, `down` must be selective and idempotent, and the hook must become active through startup in a new clone.
- Integrate and commit on `main`, push to the public fork, and run every evaluator-flow step in a **new clone from that remote URL**. Keep compact evidence. If fixing failures, repeat commit, push, and validation in another clone; the final URL and SHA must be the ones that passed.

## Expected final report from the executor

Provide the public fork URL, upstream relationship, and tested remote `main` SHA; final startup, stop, and gates commands; URLs/databases/attachment directories for the two test copies; official black-box result for each; `kit-gates/` and R1/R2 example results; hook test; AGENTS.md line count; three published incident hashes; confirmation of cloning the final URL and selective stop. Identify any criterion that did not pass with evidence, rather than replacing it with an assumption.

## Next step

Give the executor the project path and `execute.md` in this directory. The executor must implement, validate in a new clone of the public URL, and deliver the fork link and tested SHA.
