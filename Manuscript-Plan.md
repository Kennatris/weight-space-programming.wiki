# Manuscript plan

## Working direction

| Question | Working choice |
| --- | --- |
| What would the paper contribute? | A reproducible empirical study of whether a post-training low-rank representation of one routed expert matrix changes inference memory under a fixed quality bound. Compare the original checkpoint, pre-reconstructed weights and on-demand reconstruction. Treat expert merging, learned routing and agent-assisted editing as follow-up questions. |
| What language should we write in? | Draft the manuscript in English, consistent with the project documentation and primary literature. Choose any translated abstract after the audience or venue is fixed. |
| How should we pursue publication? | Start the methods and related-work draft now. Aim for an English technical report or preprint once the paired evaluation and reproducibility review are complete. Shortlist a workshop or conference once the contribution, evidence and fit are clearer. |
| How should the paper be maintained? | Use a shared, version-controlled LaTeX draft and BibTeX bibliography when drafting starts. Review changes in GitHub and tie every result claim to a run ID and frozen artifact revisions. |
| What if the pilot is inconclusive? | Record the measurements, failures and practical limits. A clear null result can support a bounded report if the evaluation can distinguish a small effect from measurement noise. |

These are working choices for discussion by the project owners. The venue, author order and contributions, release date, and artifact publication terms still need agreement. Before the final evaluation, settle the checkpoint, workload, hardware, repeat count, practical memory threshold and quality tolerance in the [decision log](https://github.com/Kennatris/weight-space-programming/blob/main/DECISIONS.md).

## Quality review with Finn

Before freezing the protocol, discuss the pilot and planned paper with Finn in his role as Quality Manager. Bring the research question, the three run configurations, the proposed measurements and a draft run manifest. Ask Finn what we should check, where he sees risks in the comparison, and which review steps give us the clearest evidence for the effort involved.

| Discuss with Finn | Record after the discussion |
| --- | --- |
| What counts as a fair comparison? | Required workload and runtime controls, acceptable quality loss, minimum meaningful memory improvement, and how to handle noisy or failed runs. |
| How should we implement and verify the protocol? | The order of checks, repeat and warm-up policy, which steps to automate, and which preflight or independent rerun would catch the most consequential errors. |
| What evidence should accompany the paper? | The run records, artifact versions and hashes, negative results, and how to trace manuscript figures, tables and claims back to measurements and citations. |
| What should get a second review before release? | Which evidence and manuscript sections Finn should review, what requires a rerun or revision, and which findings can be published with stated limitations. |

Record the agreed criteria and any remaining questions in the [decision log](https://github.com/Kennatris/weight-space-programming/blob/main/DECISIONS.md). Use one review checklist from protocol freeze through manuscript review so the evidence collected during the pilot answers the release questions.

## Where the sources enter the paper

| Section | Use of the literature |
| --- | --- |
| Introduction and related work | Use Sparks to introduce weight-space programming and WeightSpaceBench to establish what controlled diagnosis or repair tests add. Use MEMIT to situate direct parameter edits and their evaluation. |
| Related work on efficient inference | Compare the mechanisms conceptually. MoLT reuses attention KV across depth, MoEUT shares trained layers, MoLE retrieves precomputed expert outputs, and DA-MoE varies expert activation per token. Our paired evaluation is against the same checkpoint and inference settings. |
| Methods and results | Connect MEMIT to tests of behavior beyond the intervention target, MoLT to separating KV from weight memory, MoEUT to separate parameter counts, MoLE to transfer and residency costs, and DA-MoE to recording routing behavior. Report paired deltas and repeats for each candidate. |
| Limitations and artifact integrity | Use Wang et al. to motivate checkpoint provenance and limits of aggregate quality tests. Use WeightSpaceBench to bound any claims about agent-assisted diagnosis. State the checkpoint, tensor, workload and device covered by the results. |

See the [source summaries and versioned links](Related-Work) and the [research plan](Research-Plan) for experiment-level implications.

Use the [INFORMATIK 2027 timeline](Milestones#informatik-2027-submission-and-registration) to decide whether to aim for a workshop paper in May or prepare material for the September festival. The decision depends on the selected format and the evidence available by its submission deadline.

## How to track the literature

1. Use [Related work](Related-Work) as the shared reading list. Record authors, title, venue or source type, version or date, primary link, the claim being cited, and the section or result that supports it.
2. Before freezing the protocol, check revisions and follow-up work for the sources that affect the design. Recheck before releasing the draft. Cite the published proceedings when available and pin the version or date behind each technical claim.
3. If a revision changes a method, result or limitation that affects our plan, update its summary and record the affected decision or follow-up issue. Add the versioned citation to the manuscript bibliography when used.

## Review before release

- [ ] Review the evidence and manuscript against the quality criteria agreed with Finn. Record findings and how they were addressed.
- [ ] Reproduce the baseline and both candidates under the recorded settings, or document which runs failed and why.
- [ ] Trace tables, figures and claims to run IDs, source versions and artifacts that can be shared.
- [ ] Report memory, speed and quality separately, with the comparison limits and any negative results.
- [ ] Agree on authorship, publication route and what can be released under the relevant licenses.
