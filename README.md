# Awesome Agent Evaluation [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Benchmarks, graders and experiments for measuring whether AI agents complete real tasks.

An assistant can write a convincing confirmation without changing the order. Pick a benchmark that checks the outcome, keep the tool budget fixed and read the cases where a previously correct agent regressed.

## Contents

- [Evaluation runners](#evaluation-runners)
- [Professional work](#professional-work)
- [Software and research tasks](#software-and-research-tasks)
- [Judges and uncertainty](#judges-and-uncertainty)
- [Tracing and regression tests](#tracing-and-regression-tests)
- [Related lists](#related-lists)
- [About](#about)

## Evaluation runners

- [Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai) - Connect a dataset, an agent and a scorer and inspect the record of a failed run.
- [Inspect Evals](https://github.com/UKGovernmentBEIS/inspect_evals) - Start with implemented benchmark tasks and check their setup and model requirements.
- [LM Evaluation Harness](https://github.com/EleutherAI/lm-evaluation-harness) - Measure a text-only baseline before attributing gains to an agent’s tools.
- [HELM](https://github.com/stanford-crfm/helm) - Compare scenarios on multiple metrics when a single accuracy figure obscures tradeoffs.
- [Lighteval](https://github.com/huggingface/lighteval) - Run task definitions across model backends and inspect sample-level outputs.
- [OpenAI Evals](https://github.com/openai/evals) - Study evaluation templates and how examples are passed to graders.

## Professional work

- [GDPval](https://openai.com/index/gdpval/) - Examine how expert reviewers compare professional deliverables across occupations.
- [APEX-Agents](https://arxiv.org/abs/2601.14242v3) - Study rubric-based assessment of legal, banking and consulting work across simulated applications.
- [HealthBench](https://openai.com/index/healthbench/) - Inspect physician-written criteria for medical conversations where a single reference answer is inadequate.
- [Tool and user interaction](https://arxiv.org/abs/2406.12045) - Compare the probability of a successful attempt with reliability across repeated customer service runs.

## Software and research tasks

- [SWE-bench](https://github.com/SWE-bench/SWE-bench) - Evaluate proposed fixes against tests in the repository where the issue arose.
- [LiveCodeBench](https://github.com/LiveCodeBench/LiveCodeBench) - Use dated programming problems to examine how evaluation windows affect results.
- [MLE-bench](https://github.com/openai/mle-bench) - Measure end-to-end machine learning work against competition scoring rules and resource limits.

## Judges and uncertainty

- [AlpacaEval](https://github.com/tatsu-lab/alpaca_eval) - Study length-controlled comparisons before relying on a model judge for open-ended responses.
- [Judging LLM judges](https://arxiv.org/abs/2306.05685) - Check how answer order and verbosity affect automated comparisons.
- [Statistical uncertainty in deep RL](https://arxiv.org/abs/2108.13264) - Use interval estimates and performance profiles when only a few runs are affordable.
- [Leakage in data mining](https://doi.org/10.1145/2382577.2382579) - Ask whether a feature existed when the decision had to be made.

## Tracing and regression tests

- [Phoenix](https://github.com/Arize-ai/phoenix) - Inspect agent traces to locate the first tool call that sent a task off course.
- [agentest](https://github.com/srpadmanabhuni/agentest) - Rerun fixed-rule checks on the recorded trace of a failure you fixed, and fail CI if a later change brings it back.
- [DeepEval](https://github.com/confident-ai/deepeval) - Turn example failures into repeatable checks with explicit evaluation metrics.
- [MLflow](https://github.com/mlflow/mlflow) - Connect evaluation results to experiment runs and compare traces across versions.
- [AIGov runtime enforcement benchmark](https://github.com/AIGovDev/aigov-openai-agents-runtime-benchmark) - Compare direct calls, decision-only checks and signed authorization by reading back SQLite state after each scripted tool call.

**Try an evaluation.** In [The Data Merchants, Chapter 9](https://github.com/ipto-ai/the-data-merchants#try-chapter-9-with-the-tools), a policy gets nine of twelve invoice decisions right. [Reproduce the result in RL-studio](https://github.com/ipto-ai/RL-studio#reproduce-the-book-experiment). Pick a grader above and ask how it would distinguish paying twice from paying late.

## Related lists

[RL Environments](https://github.com/ipto-ai/awesome-rl-environments#readme) · [Human Feedback](https://github.com/ipto-ai/awesome-human-feedback#readme) · [AI Data Provenance](https://github.com/ipto-ai/awesome-ai-data-provenance#readme)

## About

Maintained by [Dipankar Sarkar](https://github.com/dipankar) and [IPTO](https://github.com/ipto-ai) contributors. IPTO builds [RL-studio](https://github.com/ipto-ai/RL-studio) and has an interest in this field. Selection and descriptions were prepared with AI assistance. Linked projects and datasets have their own terms. Inclusion does not establish permission to train on a dataset.

[Suggest a resource](CONTRIBUTING.md) · [Changelog](CHANGELOG.md) · [Release plan](RELEASES.md) · [CC0](LICENSE)

[Shared IPTO roadmap](https://github.com/ipto-ai/.github/blob/main/ROADMAP.md#one-delivery-across-11-projects) · [Explain how replay fidelity differs from a policy improvement](https://github.com/ipto-ai/awesome-agent-evaluation/issues/4)
