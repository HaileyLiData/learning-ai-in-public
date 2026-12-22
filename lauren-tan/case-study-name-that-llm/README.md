# Human-designed AI orchestration: a pstack-inspired case study

**Hailey Li · December 2026 · Name That LLM (Kaggle)**

[LinkedIn case study](https://www.linkedin.com/feed/update/urn:li:activity:7539456350830067713/) · [Technical reproduction report](https://github.com/HaileyLiData/kaggle-name-that-llm/tree/main/reproduction) · [Original pstack by Lauren Tan](https://github.com/cursor/plugins/tree/main/pstack)

![Three workstreams and their verification results](pstack-name-that-llm-v16.gif)

## Why I ran this experiment

I wanted to learn where an agent workflow can reduce the work of reproducing multiple ML pipelines. I selected three publicly shared solutions to Name That LLM, an 18-class text authorship classification competition evaluated using balanced accuracy.

The initial attempt produced results quickly, but I noticed that the AI had substituted smaller models. Those scores did not answer my original question. I rejected the substitutions and clarified the acceptance criteria before proceeding with exact-method reruns.

## Three steps

| Step | Design choice | What it did |
|---|---|---|
| 01 · Set the rules | Pin the original notebook versions, model weights and dependencies. | Define what counts as a valid reproduction; a smaller model is not acceptable. |
| 02 · /swarm | Assign one agent to each of the three notebooks. | Prepare and check independent workstreams in parallel, with a coordinator handling blockers. |
| 03 · /show-me-your-work | Use a separate evidence review. | Check source versions, dependencies, setup and actual Kaggle submission outcomes. |

I adapted two of Lauren Tan's pstack playbooks using ChatGPT's native multi-agent capabilities. This was not a benchmark or native execution of the Cursor plugin.

## Results

| Public solution | Author public BA | My rerun public BA |
|---|---:|---:|
| Two-stage LoRA + SVM | 0.592 | 0.592 |
| Qwen LoRA + spectral ensemble | 0.661 | 0.661 |
| GLM likelihood + GPT variant scoring | 0.734 | 0.733 |

All three are official Kaggle rerun scores using the authors' released artifacts. They are not newly invented models or from-scratch training runs. See the [technical report](https://github.com/HaileyLiData/kaggle-name-that-llm/tree/main/reproduction) for the pinned versions, original authors, run IDs and method details.

## What changed for me

- **Less hands-on preparation and follow-up.** Agents could check three notebook environments in parallel; I did not need to inspect every dependency or continuously monitor each job.
- **Clearer evidence, not just faster output.** A successful run or plausible score is not sufficient evidence that the right experiment was performed. Human judgment was needed to catch the original substitution.
- **Compute remained a constraint.** Kaggle's queue and GPU quota still mattered; the three official submissions were not simultaneous. I did not measure a serial control or an overall speedup.

Next time, I would write step 01 before the first run, specifying what evidence is needed to approve the result. I would also measure active human time and total elapsed time separately before making any efficiency claim.

## Reusable checklist

1. Specify the objective, exact artifacts, scope and acceptance evidence.
2. Give each agent a distinct deliverable with version and dependency records.
3. Ask an independent reviewer to verify the evidence, not simply repeat the conclusion.
4. Record failed and blocked runs as such. Do not substitute easier methods without approval.
5. Separate preparation time, queue time, compute time and human effort.

Credit: [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack) inspired the workflow; the three source notebooks and their authors are credited in the companion ML report.
