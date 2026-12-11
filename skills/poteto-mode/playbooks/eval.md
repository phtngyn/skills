### Eval

**You own the experiment design. Plan, blind, run, synthesize.** Scale the design to the change: skip full evals for mechanical fixes, and use only the controls that can change the merge decision.

**Non-negotiables for blinding:**

- No `eval`, `test`, `judge`, `experiment`, `rubric`, `score`, `compare`, `benchmark`, `candidate`, or `arena` in any directory, file, or prompt the candidate sees.
- The candidate prompt looks like an organic user request. State the goal, not the meta.
- No chain-eliciting cues. Don't ask the candidate to list which skills, principles, or files they applied. Ask for design notes generally and grade chain-following from code shape, not self-report.
- Sanitize directory and slug names. Use project-shaped names a user might pick.
- Don't tell the candidate other candidates exist.
- The judge can know it's judging but sees outputs by sanitized label only, never by model name.
- Comparing two variants: one judge scores both sets in a single pass on one scale, blind to which set each output came from. For pairwise judging, swap A/B order across two passes (count order flips as ties) to cancel position bias, and check whether winners are simply longer (verbosity bias).

**Steps:**

1. **Frame and preregister.** Freeze the variants, tasks, grading checks, exclusion rule, and promote threshold before running. Pair the variant against an unmodified control arm on identical `(task, model)` cells. Add a negative-control task when the edit could over-trigger or bloat unrelated work. For multi-part edits, run an ablation (minimal subset or leave-one-out) so dead clauses do not ride along. Define deterministic behavioral checks first; write a 3-6 criterion rubric only for subjective dimensions a judge must score, and hold both back from candidates.
2. **Set up sanitized environments.** Per-candidate working dir with the variant in place. Plant any context an organic task would have: a project skeleton, the skills the candidate would naturally read.
3. **Author organic prompts.** Use what a user would type. No leakage of what's being measured. Pilot baseline once to rule out ceiling or floor effects before scaling up.
4. **Run each Codex configuration** per [$arena](../../arena/SKILL.md). Use independent, sanitized workspaces and the same prompt and settings within each `(task, model)` cell. Record the actual models and settings. Run at least two independent trials per cell when variance could change the decision. Report spread or `pass^k`, and call gaps inside noise inconclusive. If the host or authorization limits you to serial runs, keep the artifacts separate and disclose any shared context.
5. **Grade deterministically first.** When subjective scoring can change the decision and independent review is available, use a blinded Codex judge per [$arena](../../arena/SKILL.md). Give the judge anonymized outputs and the subjective rubric. State when the result relies on a single judge or self-review.
6. **Verify available traces.** Use [scoped host history](../references/codex.md) to check that treatment runs opened the variant and control runs stayed clear of sibling variants, Git history, and other runs. Score observable behavior independently. Report adherence and contamination checks as unverified when traces are unavailable. For dropouts or non-adherence, report totals for all assigned runs before reporting the subset that followed the protocol.
7. **Read every candidate output yourself** end to end. When a judge ran, resolve disagreements against the evidence and rubric. When output quality is prose or judgment, include blinded baseline and variant pairs so the operator can judge them directly.

**Reply:** variant under test, checks and rubric, per-candidate notes, judge's verdict (if run), blinded pairs (when prose or judgment matters), your synthesis, and a recommendation for whether to promote, trim, or reject the variant.
