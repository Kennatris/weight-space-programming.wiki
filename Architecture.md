# Experiment architecture

The diagram sketches the first candidate experiment. The repository currently contains the design and explanatory media.

```mermaid
flowchart LR
    A["Pinned checkpoint"] --> B["Original inference"]
    A --> C["One expert weight matrix"]
    C --> D["Compact factors"]
    D --> E["Reconstructed tensor"]
    E --> F["Candidate inference"]
    B --> G["Paired evaluation"]
    F --> G
    G --> H["Memory, speed and quality"]
```

| Part | Responsibility |
| --- | --- |
| Checkpoint and tokenizer | Identify the same base model and tokenizer with immutable revisions |
| Intervention | Record the affected layer, expert, tensor name, shape, dtype and representation |
| Inference | Load the original or candidate with the same runtime and workload. Measure pre-reconstruction separately from on-demand reconstruction |
| Evaluation | Compare both runs under fixed settings and retain records for each variant and repeat |

For on-demand reconstruction, account for compact factors, reconstructed weights, temporary buffers and the rest of the model on the devices that hold them. [Experiment workflow](https://github.com/Kennatris/weight-space-programming/wiki/Research-Workflow) · [Visual walkthroughs](https://github.com/Kennatris/weight-space-programming/blob/main/docs/MEDIA.md)
