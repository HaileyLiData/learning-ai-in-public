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

## A run record for future experiments

*December 24, 2026 — a reusable template derived from the completed case study, not a new Kaggle experiment.*

The first result looked plausible but used different model weights. To catch that kind of mismatch before accepting a result, use one record per workstream:

| Evidence to record | Value |
|---|---|
| Objective and acceptance criteria | `<what must be reproduced; metric and permitted deviations>` |
| Source version and model artifacts | `<notebook revision, model/checkpoint IDs>` |
| Execution configuration | `<dependencies, hardware, data version and seed if applicable>` |
| Changes from the source | `<exact diff and approval for any substantive change>` |
| Execution evidence | `<job ID, logs, output artifact and completion status>` |
| Evaluation evidence | `<metric, reference result, actual result and submission ID>` |
| Independent review | `<reviewer, verified evidence, remaining uncertainties>` |
| Timing | `<active human time, queue time, compute time, total elapsed time>` |

Acceptance requires both matching the agreed method and producing verifiable evaluation evidence. A high score cannot compensate for an unapproved model substitution. A small score difference should be recorded and assessed separately from method fidelity; a successful job is not automatically a successful reproduction. Mark unavailable evidence as unknown rather than estimated.

### Example: acceptance test for a retrieval-based QA feature

*December 26, 2026 — a proposed test fixture for future projects, not a completed experiment.*

Use a deliberately small, synthetic knowledge base before introducing an LLM or a larger dataset:

- Source ID: `guide-01`
- Source text: "Session A lasts five minutes."

| Test input | Expected behavior |
|---|---|
| How long is Session A? | Answer "five minutes" and cite `guide-01`. |
| How long is Session B? | Report insufficient evidence; do not invent a duration or citation. |

**Acceptance criteria:** both cases must pass. For the supported question, check retrieval of the correct passage and whether the answer is grounded in it. For the unsupported question, check abstention separately. A retrieval miss, an unsupported answer and an incorrect citation are distinct failure modes.

An agent can prepare the fixture, another can implement the feature, and a reviewer can check the outputs against the fixed expectations. Record the actual results only after running the tests. This makes verification independent of whether the generated answer sounds plausible.

Credit: [Lauren Tan's pstack](https://github.com/cursor/plugins/tree/main/pstack) inspired the workflow; the three source notebooks and their authors are credited in the companion ML report.
