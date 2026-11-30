# Spec — Horalis decision archaeology

## Objective and authority

Deliver on `main` of a **real public fork** of [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes) an auditable reconstruction of architectural decisions from 2019–2025 and a picture of the system at HEAD. The [upstream README](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/main/README.md) and the repository's own sources take precedence over this plan. During preparation, record the SHA of the base repository's latest commit; at the initial check it was `683762ff17c93179b597bb06c703a80d82d82d06`, but it must be reconfirmed before execution.

This spec is **planning**; it does not claim the decisions have already been found. No title, reason, alternative, relationship, or component may be invented to meet the count. The executing agent must discover and prove each item in a full clone of the fork.

## Delivery boundaries

The only paths that may differ from the base commit are `docs/adrs/`, `docs/HLD.md`, `docs/c4/`, and `README.md`. Do not change code, configuration, tests, traces, the 2019 document, or the postmortem. Do not include a PRD, RFC, FDD, LLD, C4 level 4, engineering guidelines, or automatic documentation updates. The mobile app is only an external API client; its internals are unknown. Running the application is optional.

Preserve the entire upstream history. No shallow clone, rebase, squash, or force push over base commits. Every cited hash must be a reachable ancestor in the fork. The final delivery is the public URL of the fork with everything on `main`, not a local folder or pending PR.

## Evidence method

1. Read `contexto/LEIA-ME.md` before the other traces. Inventory `contexto/`, `docs/ARQUITETURA.md`, `docs/postmortems/`, the code, migrations, routes, configuration, Compose, and Git history. Distinguish the 2019 document from the current implementation.
2. Create an investigation map in `docs/adrs/`, without an ADR-style filename, covering candidates, first record, discussion, implementation commits, affected files, state at HEAD, traces supporting the reason, conflicts between sources, and classification under the 3 Es: structural, evident, and stable. This map is a working artifact allowed by the assignment.
3. Use `git log <SHA_BASE> --date=iso-strict --name-status`, `git show`, `git blame`, and `git log <SHA_BASE> --follow -- <path>` when useful. Limit the archaeology to the ancestry of the fixed base `main`; local branches, fork commits, and new drafts are not historical Horalis sources. Examine diffs and code as well as commit messages. A commit proves a change/date; reasons, alternatives, and consequences belong in an ADR only when supported by sources. Separate observation from interpretation; an interpretation cannot fill the absence of a documented reason or alternative.
4. For each decision, choose a `YYYY-MM-DD` date within the window from its first record to its last implementation commit, matching the date of a commit or trace cited **in that ADR itself**. Check the commit timestamp and timezone (`git show -s --format=fuller`) or the trace's internal date. Distinguish the event date from the material's 2026 export date; do not move 2019–2025 decisions to 2026.
5. If the reason or alternatives are absent from the sources, write `Needs Input` and state the specific question. If sources disagree, record both accounts, the source adopted, and the justification. Do not turn a plausible hypothesis into fact. A superseded or amended decision retains its own history and gets verifiable reciprocal relationships.
6. Check every claim about the **current** architecture against HEAD, including code and `docker-compose.yml`; history explains how the system got there, not what is currently in force. Do not treat development configuration as automatic proof of production topology.

## ADR contract

- Between 8 and 16 files directly in `docs/adrs/`, matching `ADR-NNN-titulo-em-kebab-case.md`; numbering starts at 001, is continuous, and follows decision dates (ties on the same day are unrestricted). Each file describes one decision that satisfies the 3 Es. The target is to cover at least eight real decisions from the implicit list without creating ADRs for discarded cases. `Proposed` and `Rejected` must not be used to inflate the count.
- MADR format: metadata with `Status` (`Proposed`, `Accepted`, `Rejected`, `Deprecated`, or `Superseded`) and `Date` (`YYYY-MM-DD`); context, considered options, decision, and positive and negative consequences. Section headings may be in Portuguese or use MADR's section names, while status values and `Needs Input` remain literal.
- Each ADR cites at least one existing commit hash and one file path present at HEAD or in some commit on `main`; `Needs Input` does not waive either requirement or the proven date. Identify traces that support reasons, alternatives, consequences, and disagreements. If the content of a reason, alternative, or consequence cannot be recovered, keep the required section and record `Needs Input` with the specific question; do not fill it with unsupported inference.
- Use only supported relationships: `supersedes`, `superseded by`, `amends`, `amended by`, `depends on`, and `relates to`, with links. Supersession and amendment must appear on both sides; a superseded ADR has status `Superseded`. Check chronological consistency and direction.
- Set status according to the observed lifecycle: `Superseded` when another decision replaced it, `Deprecated` when it was discontinued without a demonstrated replacement, and `Proposed`/`Rejected` only when sources support those states. An amendment does not automatically imply supersession. Keep older decisions in the index, and do not confuse an ADR's historical state with its current applicability in the HLD.

## Index, HLD, C4, and README

- `docs/adrs/README.md`: a complete chronological table with number, title, status, date, and link; a Mermaid graph that renders on GitHub and has exactly the relationship pairs declared in metadata, with consistent direction and labels; at least four candidates **discarded from ADR documentation** (not necessarily decisions with status `Rejected`), each with a hash or trace and an explicit 3 Es justification.
- `docs/HLD.md`: technical objective, overall architecture, components, request flow, data model, public interfaces, scalability, security, observability, and risks. Describe HEAD without presenting removed mechanisms as current; link applicable ADRs for the choices described. Evidence gaps remain explicit. Put observed problems under risks without creating opinion-based ADRs or fixing code.
- `docs/c4/horalis-c1.puml`, `horalis-c2.puml`, `horalis-c3.puml`: PlantUML with the C4-PlantUML library via `!include <C4/...>` or equivalent. C1: current people and external systems; C2: all current containers, every relationship labeled with its protocol or technology; C3: components of the application container. All three must match the HLD and compile with `java -jar plantuml.jar -checkonly "docs/c4/*.puml"` in an environment compatible with the evaluator; in shells that handle the glob differently, also check the three files explicitly. Validate from the first diagram onward.
- Root `README.md`: replace the assignment text with a **truthful** account of the AI tools used, each tool's role, the investigation order, at least two actual prompts in code blocks, at least two concrete AI errors with evidence and corrections, a delivery map, and reading order. If the initial workflow produces fewer than two errors, conduct further AI-assisted reviews and record only errors actually observed; never fabricate incidents. A link to the assignment in the upstream README pinned to the base SHA may be retained.

## Acceptance and proof commands

Run all of the assignment's review steps in a full clone of the fork, preferably a fresh checkout from the public URL after the final push. Record concise results and the SHA tested.

- `git merge-base --is-ancestor <SHA_BASE> main` returns 0; `git diff --stat <SHA_BASE> main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'` lists no files.
- Count and order ADRs; check that every date is supported, required sections and metadata exist, every decision is atomic, discarded candidates did not become ADRs, and relationships/`Needs Input`/disagreements match the sources.
- For every cited hash, run `git cat-file -e <hash>` and check that it identifies a commit in the base ancestry; for every cited path, check its existence at HEAD or in `main` history (`git log main --oneline -- <path>`). Check exact spelling and renamed/removed paths. Do not cite a path or hash because it merely seems likely.
- Compare the index and Mermaid with metadata; render Mermaid on GitHub; review the HLD and C1–C3 against the HEAD inventory; run `-checkonly` on all three PlantUML files with Java and the official jar.
- Confirm that the fork is public, linked to the upstream repository, has `main` as its default branch, has a remote SHA matching the validated one, and is accessible at the final URL. If a fix follows the proof, repeat validation on the new SHA.
- Before publication, recheck upstream HEAD. If it has advanced since the fixed base SHA, integrate the new commits without rewriting base history, update the base SHA, and review effects on the ADRs, HLD, and diagrams before final validation.

## Execution risks

- The evaluator's internal list is unknown: coverage requires broad investigation and reasoned exclusions, without optimizing for the minimum count.
- Incomplete or conflicting traces: `Needs Input` and recorded disagreements are part of the correct outcome.
- An invalid hash/path, a date outside the window, two decisions in one ADR, or a one-sided relationship can invalidate an otherwise convincing delivery.
- Current artifacts may differ from the 2019 document; HEAD governs the HLD and C4.
- The requirement for two real AI errors depends on the process: record contemporaneous evidence of the review without claiming an error that has not been observed.
