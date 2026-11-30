# Execute — paste this prompt into the implementation session

Replace `[PASTE ABSOLUTE WORK PATH HERE]` with the absolute path of the existing Horalis fork clone or the directory where the fork should be cloned. Then send the following prompt to the other agent.

```text
Execute the complete Horalis Decision Archaeology assignment.

WORK_PATH: [PASTE ABSOLUTE WORK PATH HERE]
PLAN_DIR: C:\Users\alexa\source\repos\FullCycle\MBA-studies-in-software-engineering-with-AI\planning\horalis-arqueologia\en
UPSTREAM: https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes

You are authorized to carry out the full implementation and publish the completed documentation to the main branch of a real public fork in my GitHub account. Persist through investigation, writing, corrections, publication, and final validation. If WORK_PATH is an existing unrelated repository, leave it untouched and ask for the correct path. If it is an existing Horalis clone, verify its origin, fork relationship, cleanliness, and complete history before editing. If it is a parent directory, create or verify the public fork and clone it there without --depth. Do not substitute my separate Design Docs project for this repository.

Read PLAN_DIR/spec.md, tasks.md, handoff.md, and review.md in full. If PLAN_DIR is inaccessible in your session, ask me to attach those four files before starting dependent work. Read the official assignment in UPSTREAM's README and compare it with the plan; the current official assignment and repository sources take precedence if they differ. Start source review with contexto/LEIA-ME.md. Use the task phases and the review's 26-checkpoint matrix as your execution and final verification checklist. Report a material source or requirement conflict promptly while continuing work that does not depend on it.

Investigate the full base history and source traces before deciding which ADRs to write. Maintain an evidence matrix, distinguish change from reason, use literal Needs Input for unanswered reasons or alternatives, document conflicting sources, and verify every cited hash, path, and decision date. The deliverable must contain 8–16 atomic MADR ADRs, their index/timeline/Mermaid relationship graph and at least four justified exclusions; a HEAD-accurate HLD; current C1, C2, and C3 C4-PlantUML diagrams; and a truthful root README about the AI-assisted process. Keep work in the fork restricted to docs/adrs/, docs/HLD.md, docs/c4/, and README.md. Do not change application code, configuration, tests, or historical traces.

Use AI deliberately for discovery/drafting and independent critical review. Preserve at least two prompts actually used, plus evidence of any real AI mistakes and their corrections, for the README. The README requires two concrete mistakes; do not fabricate them. If fewer than two occur, carry out additional genuine critical reviews and verify their claims. If the criterion remains unmet, report it plainly.

Compile each C4 diagram as it is created, then run the evaluator's three-file PlantUML -checkonly using the official jar. Cross-check HLD and all diagrams against HEAD and check Mermaid rendering on GitHub. Verify all 26 explicit criteria, the additional scope restrictions, and the Git ancestry/diff commands in review.md. Recheck upstream HEAD before publication and account for any advancement without rewriting base history.

Commit only permitted files on top of the base, push the completed work to the fork's main branch, and verify the public fork relationship and remote SHA. Make a fresh full clone from the final public URL and repeat validation there. If a fix is needed, publish and repeat validation on the new SHA. Do not call the task complete based only on the working clone.

Finish with the public fork URL, base SHA, tested remote main SHA, ADR count, concise results for the 26 checks (including PlantUML, Mermaid, hashes, paths, dates, ancestry, and restricted diff), and any actual unmet criteria with evidence. Do not claim a check passed unless you ran or inspected it.
```
