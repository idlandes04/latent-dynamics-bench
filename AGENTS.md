# Repository instructions

Before changing campaign prompts, agent-visible tools, compaction/wipe recovery,
scoring, termination rules, or model-specific configuration, read and preserve
`MEASUREMENT_INVARIANTS.md` and `research/BENCHMARK-PILLARS.md` (our Five Guiding
Pillars targeting Epoch AI "Verified", METR rigor, and frontier-lab adoption,
our construct taxonomy, and our mandatory 10-point Post-Result Audit Bar).

Benchmark mode is the default measuring instrument. Do not improve benchmark scores
by forcing or coaching the scientific behaviors Latent Dynamics Bench is intended to measure.
Behavioral guardrails belong exclusively in explicit development mode.

## Version control

Work only on `main`. Never create branches or git worktrees, and never move work
onto one — commit directly to `main` in this repository.
