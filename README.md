# Peptide-Discovery Bench

Tests whether AI agents can make evidence-based decisions across an entire peptide drug discovery program from target tractability and hit generation to lead optimization. Each program is reconstructed from real experimental data, and each step is graded against the program's actual outcome. Scores show the share of attempts that solve an entire program, requiring every step to be right.

This repo also contains 1 representative open-sourced task. It is provided in Harbor format under /sample_evals. Prior to running the task, please remove the  canary string under each respective instruction.md file. After this, from the repo root, run:

```bash
cd sample_evals/eval-257809
harbor run .
```

The PeptideBench live leaderboard will be hosted at benchmarks.bio/peptidebench.
# peptide-discovery-txbench
