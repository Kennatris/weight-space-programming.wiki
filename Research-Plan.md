# Research plan

[Project overview](https://github.com/Kennatris/weight-space-programming/blob/main/README.md) · [Media gallery](https://github.com/Kennatris/weight-space-programming/blob/main/docs/MEDIA.md)

The project is in the foundations phase. The questions, methods, and milestones below describe planned work.

## Research Objectives

- **Parameter Efficiency** — Reduce the number of parameters required to achieve comparable model performance.
- **Memory Optimization** — Minimize RAM and VRAM requirements during inference.
- **Expert Optimization** — Investigate expert merging, decomposition, redundancy, specialization, and reconstruction.
- **Weight-Space Manipulation** — Explore direct inspection, modification, and generation of neural network weights.
- **Dynamic Expert Management** — Investigate selective expert loading, reconstruction, and memory residency.
- **Knowledge Preservation** — Evaluate whether model capabilities can be preserved following structural or numerical modifications.
- **Gradient-Free Optimization** — Investigate alternatives to conventional training and fine-tuning.
- **Scalability** — Determine whether WSP techniques remain effective across increasingly complex model architectures.
- **Boundary Exploration** — Identify fundamental mathematical, architectural, and computational limitations.

## Core Research Questions

- Can redundant MoE experts be identified and consolidated directly in weight space?
- Can expert weights be reconstructed from more compact representations?
- Can expert specialization be modified without conventional retraining?
- Can Weight-Space Programming reduce the memory requirements of MoE inference?
- How much model knowledge can be preserved after substantial parameter reductions?
- How does WSP compare against established model compression and optimization techniques?
- At what scale and architectural complexity do current WSP approaches become ineffective?
- Can findings be generalized across different model families and architectures?

## Research Areas

| Research Area | Focus |
|---|---|
| Weight-Space Analysis | Parameter distributions, similarities, and redundancy |
| Expert Compression | Parameter and memory reduction |
| Expert Reconstruction | Reconstruction from compact representations |
| Expert Merging | Consolidation of overlapping expert capabilities |
| Expert Routing | Routing behavior and utilization |
| Dynamic Inference | Selective loading and memory management |
| Model Interpretability | Understanding functionality encoded in weights |
| Model Editing | Direct modification of learned capabilities |
| Mathematical Foundations | Theoretical properties and limitations |
| Benchmarking | Reproducible performance and efficiency evaluation |

## Evaluation Metrics

All proposed optimization techniques should be evaluated against reproducible baselines.

| Metric | Measurement |
|---|---|
| Total Parameters | Total number of model parameters |
| Active Parameters | Parameters involved in individual forward passes |
| Resident Parameters | Parameters required to remain in memory |
| Peak RAM Usage | Maximum system memory consumption |
| Peak VRAM Usage | Maximum accelerator memory consumption |
| Model Footprint | Stored model size |
| Throughput | Tokens generated per second |
| Time to First Token | Initial inference latency |
| Perplexity | Language modeling performance |
| Benchmark Performance | Task-specific model capabilities |
| Expert Utilization | Distribution of expert activation |
| Reconstruction Error | Deviation introduced by weight reconstruction |

Optimization results must be evaluated in terms of both efficiency and capability preservation.

## Methodology

The project follows an evidence-driven and reproducible research approach.

- Establish reproducible baseline measurements.
- Define explicit research hypotheses.
- Isolate individual experimental variables.
- Compare results against established optimization techniques.
- Document experimental configurations and architectural decisions.
- Conduct regression tests and ablation studies.
- Publish successful and unsuccessful experiments.
- Distinguish empirical evidence from theoretical assumptions.

Conventional quantization, pruning, low-rank decomposition, expert offloading, and distillation may serve as comparative baselines or complementary techniques.

### How the literature shapes the first experiment

- **Bound the intervention.** Pin the unmodified checkpoint and record its hash, the candidate hash and the changed tensor. Keep the first intervention deterministic. Sparks motivates direct editing, MEMIT motivates checking behavior beyond the target, and the security study by Wang et al. motivates artifact provenance and a clear statement of which behaviors were evaluated.
- **Compare three matched runs.** Use the original checkpoint, a candidate reconstructed before inference and an on-demand candidate. Use the same input workload, precision and decoding settings. Record quality on the primary workload and a fixed regression workload alongside tensor reconstruction error. Set acceptable quality loss and the minimum meaningful memory improvement before evaluating the candidate.
- **Measure what actually changes.** Guided by MoEUT, MoLE and MoLT, keep on-disk bytes, active and resident parameters, peak RAM and VRAM, and latency and throughput distinct. Record KV cache settings and expert-weight buffer lifetimes. If the runtime transfers candidate weights or factors between host and device, record transfer volume and separate cold from steady-state measurements.
- **Control routing and claims.** Keep top-k and routing configuration fixed and record realized expert utilization, as motivated by DA-MoE. If an agent later edits weights, use WeightSpaceBench to design a separate evaluation with explicit tool and feedback budgets, an unchanged control, and separate diagnosis and repair scores.

Use the [source summaries](Related-Work) to trace these choices and the [manuscript plan](Manuscript-Plan) to map measurements and citations to the paper.

Before freezing the protocol, go through the proposed comparison with Finn, the Quality Manager. Agree on the quality and memory thresholds, measurement and repeat policy, and the evidence needed to reproduce the runs and review the paper. Record the outcome and unresolved questions in the decision log. [Quality review with Finn](Manuscript-Plan#quality-review-with-finn) · [Decision log](https://github.com/Kennatris/weight-space-programming/blob/main/DECISIONS.md)

## Research Roadmap

The [project milestones](Milestones) set the dates for forming the core group, agreeing on the work plan, onboarding interested WDS26 classmates and preparing for INFORMATIK 2027.

### Phase 1 — Foundations

- [ ] Conduct a literature review.
- [ ] Reproduce existing Weight-Space Programming experiments.
- [ ] Establish mathematical and theoretical foundations.
- [ ] Select suitable reference models.
- [ ] Establish reproducible benchmarking infrastructure.

### Phase 2 — Mixture-of-Experts Analysis

- [ ] Analyze expert weight distributions.
- [ ] Identify similarities and redundancies between experts.
- [ ] Evaluate expert specialization and routing behavior.
- [ ] Investigate model memory requirements.

### Phase 3 — Weight-Space Optimization

- [ ] Develop direct weight manipulation techniques.
- [ ] Investigate expert merging and compression.
- [ ] Evaluate expert reconstruction techniques.
- [ ] Investigate gradient-free structural modifications.

### Phase 4 — Memory-Efficient Inference

- [ ] Investigate dynamic expert reconstruction.
- [ ] Reduce resident parameter requirements.
- [ ] Evaluate RAM and VRAM consumption.
- [ ] Analyze computational and memory trade-offs.

### Phase 5 — Boundary Exploration

- [ ] Identify scalability limitations.
- [ ] Evaluate generalization across model architectures.
- [ ] Investigate mathematical and computational constraints.
- [ ] Document failure modes and unsuccessful approaches.
- [ ] Publish reproducible research findings.

## Research Principles

- Scientific integrity
- Evidence-driven development
- Reproducibility
- Transparency
- Open collaboration
- Critical evaluation
- Responsible AI research

Negative results are considered equally valuable when they contribute to understanding the limitations of Weight-Space Programming.

## Related Research

- [Related work](Related-Work) covers Sparks, MEMIT, WeightSpaceBench, the weight-editing security study, MoLT, MoEUT, MoLE and DA-MoE.
- [Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations](https://arxiv.org/abs/2611.09382)
- [WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming](https://arxiv.org/abs/2611.25476)
