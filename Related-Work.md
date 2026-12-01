# Related work

These notes summarize the authors' reported results and explain how each source informs the MoE study. The [research plan](Research-Plan) turns those connections into evaluation choices. The [manuscript plan](Manuscript-Plan) maps the sources to sections and records how to track updates.

## Weight editing and evaluation

### Sparks of Weight-Space Programming

Takehi et al. (2026) describe a series of demonstrations in which a general-purpose LLM reads, repairs or writes neural network weights without gradient-based training. The examples include small game policies and a Qwen3.5-0.8B edit that reduced reasoning loops and improved MATH-500 in the authors' setup. Some demonstrations used raw weights alone and others allowed tools or forward passes. Introduce the term with this work and report what tools, feedback and search budget any agent-assisted experiment in our study used. Our first MoE pilot tests a deterministic tensor transformation. [alphaXiv](https://www.alphaxiv.org/abs/2611.weight-space-programming) · [Authors' research post](https://rikiyat.github.io/blog/weight-space-programming/)

### Can LLMs Write Backdoors?

Wang, Lu and Li (2026) report a security study in which direct LLM-driven weight edits changed targeted behavior while ordinary evaluation performance largely held up. Outcomes varied across editors and target architectures. Cite this in the manuscript's limitations and artifact-integrity discussion. In the pilot, retain the original checkpoint, record artifact hashes and document exactly which tensors changed. Aggregate quality metrics cover only the behaviors measured. [alphaXiv](https://www.alphaxiv.org/abs/2611.17395) · [arXiv v1](https://arxiv.org/abs/2611.17395v1)

### Mass-Editing Memory in a Transformer (MEMIT)

Meng et al. (ICLR 2023) distribute targeted parameter updates across transformer feed-forward layers to edit thousands of factual associations in GPT-J and GPT-NeoX. Their evaluation distinguishes success on intended facts, generalization to paraphrases and effects on unrelated facts. Use that distinction to motivate evaluation beyond reconstruction error. Measure quality on fixed primary and regression workloads. MEMIT targets factual editing, so it belongs in related work on direct interventions. [alphaXiv](https://www.alphaxiv.org/abs/2210.07229) · [arXiv v2](https://arxiv.org/abs/2210.07229v2) · [Author project page](https://memit.baulab.info/)

### WeightSpaceBench

Gani and Rahman (2026) introduce benchmark tracks for evaluating claims about reading and repairing weights. In WSB-LM, agents diagnose or repair damaged SmolLM2 checkpoints without a pristine reference. The authors report no fully correct diagnosis on the 14-task exact-diagnosis track under either access mode. Tool access helped some agents on the separate repair track. Cite it alongside Sparks to distinguish demonstrations from controlled evaluation. For a later agent-assisted study, predefine weight access, tool and query budgets, include an unchanged control, and score diagnosis and repair independently. [alphaXiv](https://www.alphaxiv.org/abs/2611.weightspacebench-llms-can-t-feel-neural-network-weights-yet) · [Authors' WSB-LM repository](https://github.com/WeightSpaceBench/WSB-LM)

## Expert architectures, routing and residency

### Mixture-of-Loops Transformer (MoLT)

Zhu et al. (2026) selectively reuse attention keys and values across repeated transformer passes. Their U-shaped variant separates memory construction from prediction readout. The preprint reports quality gains in several training settings, and a small-model configuration with latency close to its non-looped baseline. Cite MoLT as architecture-level work on reuse and inference cost. Its memory is attention KV. In our experiment, account for KV cache and expert-weight buffers separately so a latency or memory delta can be interpreted. [alphaXiv](https://www.alphaxiv.org/abs/2611.34923) · [arXiv v1](https://arxiv.org/abs/2611.34923v1)

### MoEUT: Mixture-of-Experts Universal Transformers

Csordás et al. (NeurIPS 2024) combine depth-wise parameter sharing with sparse feed-forward and attention experts. They report competitive language-modeling results with lower compute and memory in their comparisons. Use MoEUT to discuss trained parameter reuse and to motivate reporting unique stored parameters, active parameters and resident memory separately. Its architecture and training regime make it a contextual comparison for our post-training edit. [alphaXiv](https://www.alphaxiv.org/abs/2405.16039) · [arXiv v2](https://arxiv.org/abs/2405.16039v2)

### Mixture of Lookup Experts (MoLE)

Jie et al. (ICML 2025) design embedding-conditioned experts whose outputs can be precomputed as token-indexed lookup tables. They report faster inference than conventional expert offloading under their matched FLOP and VRAM setting, with comparable model performance to their MoE comparator. Use this work to motivate measuring stored bytes, host-to-device transfer and latency under controlled warm and cold conditions if data moves during inference. MoLE's lookup conversion relies on its trained architecture. [alphaXiv](https://www.alphaxiv.org/abs/2503.15798) · [arXiv v2](https://arxiv.org/abs/2503.15798v2)

### DA-MoE: Towards Dynamic Expert Allocation for Mixture-of-Experts Models

Akhavan Aghdam et al. (2024) propose an attention-derived token importance score to vary the number of routed experts per token. They report improvements on GLUE in their experimental setup. Use DA-MoE to distinguish routing workload from weight residency. Keep the routing algorithm and its settings fixed in the pilot, and measure realized routing frequencies because a tensor edit can still change downstream expert choices. Evaluate variable top-k separately if routing becomes a research question. [alphaXiv](https://www.alphaxiv.org/abs/2409.06669) · [arXiv v1](https://arxiv.org/abs/2409.06669v1)
