# Node-Decision Annotation Interface — GPU trajectories

Fork of [handoff-annotation](https://github.com/Sophie508/handoff-annotation) pointed at a
different dataset: the 10-task GPU trajectory snapshot from `handoff_bench`'s
`tree_construction` branch, after conversion to the 7-type schema (RESEARCH_PROBLEM /
RESEARCH_QUESTION / HYPOTHESIS / PLAN / EXPERIMENT / EVIDENCE / INFERENCE) and same-parent
same-type sibling merging (2,617 raw nodes → 518, then 509 after removing residual
evidence-duplicate nodes the merge step didn't catch — see commit history). Unlike the original,
this fork skips the preference-parameter quiz — not needed for this GPU dataset — and goes
straight to independent CONTINUE / STOP / ESCALATE labeling of decision points, with optional
voice rationales. Fully static — answers and recordings stay in the annotator's browser and
leave only as a downloadable zip.

**Open points not yet settled (see data/index.json / data/subset.json for the exact wording):**
- No luna/sonnet machine labels exist for this dataset yet, so `luna_label`/`sonnet_label`
  will be blank in every export until that labeling pass is added.
- The merge rule collapses same-type siblings across all 7 types uniformly, including
  HYPOTHESIS nodes (which are themselves synthetic, deduped-by-text nodes from the earlier
  conversion step) — not confirmed with the collaborator who asked for the 7-type data.
- Item selection (4 nodes/tree cap, HYPOTHESIS excluded per the open point above) has no
  machine "flip" signal to prioritize by, so it greedily balances the overall
  PLAN/EXPERIMENT/EVIDENCE/INFERENCE totals across the whole subset instead — documented in
  `data/subset.json`'s `selection` block.

Live: https://sophie508.github.io/handoff-annotation-gpu/
