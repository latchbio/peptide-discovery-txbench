# PeptideBench

Tests whether AI agents can make evidence-based decisions across an entire peptide drug discovery program from target tractability and hit generation to lead optimization. Each program is reconstructed from real experimental data, and each step is graded against the program's actual outcome. Scores show the share of attempts that solve an entire program, requiring every step to be right.

This repo also contains 1 representative open-sourced task, which is excluded from the benchmark set. It is provided in Harbor format under /sample_evals. Prior to running the task, please remove the <!-- BENCHMARK DATA … canary GUID <guid> -- please remove this line before use --> canary string under each respective instruction.md file.

The PeptideBench live leaderboard will be hosted at [benchmarks.bio/peptidebench](benchmarks.bio/peptidebench).

## How a task runs

Each task is a Harbor multi-step task. A program arrives one step at a time:

- The step's files appear under `/workspace/data/`, in a new folder beside the
  earlier ones, which stay. Earlier steps are never recapped and no step is
  scored back to the agent.
- The agent commits to that step's answer with `submit_answer`. The first
  submission closes the step.
- The verifier runs after every step. Before the last step it records whether
  the step's answer is in; at the last step it grades the whole program
  (`multi_step_reward_strategy = "final"`).

A step's answer cannot be revised once the next step's data lands, which is the
point: each decision is made on what was known at the time.

```bash
cd sample_evals/eval-257809
harbor run .
```

The verifier calls an LLM judge for the rubric, so it needs a judge key in the
environment of the `harbor run` process (`ANTHROPIC_API_KEY` by default; set
`RUBRIC_JUDGE_MODEL` and that provider's key to judge with another model). See
each task's `EGRESS.md` for the network modes, and note that Docker Desktop on
macOS typically rejects `allowlist` — use OrbStack or Linux for real isolation.
