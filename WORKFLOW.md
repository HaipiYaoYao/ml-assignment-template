# Workflow

## 1. Documentation-Driven Execution

This template is designed so that execution is led by written project state rather
than memory or ad hoc task switching. Before changing code or running experiments,
review `PLAN.md` to identify the current stage and update `PROJECT_STATE.md` to
record what is active, what has already been completed, and what should happen
next.

Use the documentation files with the following responsibilities:

- `PLAN.md` defines the high-level sequence of work.
- `PROJECT_STATE.md` records the current step, accepted outputs, and next task.
- `EXPERIMENT_LOG.md` records each experiment execution and its outcome.
- `REPRODUCIBILITY.md` captures environment and deterministic execution rules.
- `README.md` provides the repository overview for collaborators or graders.

The expected operating pattern is:

1. Select the next step from `PLAN.md`.
2. Reflect that step in `PROJECT_STATE.md`.
3. Implement or adjust scripts in `scripts/`.
4. Run the experiment and store outputs in the correct artifact locations.
5. Record the run in `EXPERIMENT_LOG.md`.
6. Update `PROJECT_STATE.md` once results are accepted or rejected.

## 2. Experiment Lifecycle

Each experiment should follow the same lifecycle so that comparisons remain fair
and easy to audit:

1. Define the purpose of the run.
   State what hypothesis is being tested, which dataset split is used, and which
   metrics will determine success.
2. Prepare the script and configuration.
   Use a dedicated script in `scripts/` or add a clear parameterized entry point.
3. Fix the random seed.
   Use the default seed `42` unless there is a documented reason to vary it.
4. Execute the run.
   Capture the exact command used and ensure outputs are written into the
   repository structure.
5. Review the results manually.
   Validate that the outputs are complete, plausible, and correspond to the
   intended experiment.
6. Log the run.
   Add the script name, command, seed, artifacts, summary, and notes to
   `EXPERIMENT_LOG.md`.
7. Accept or reject the output.
   If the run is valid, add the artifact names or result sets to
   `PROJECT_STATE.md`. If invalid, note why and rerun.

## 3. Artifact Pipeline

Artifacts should move through a consistent pipeline so the repository remains
organized and recoverable.

- Raw experiment outputs belong in `artifacts/`.
- Generated plots, diagrams, or visualizations belong in `artifacts/images/`.
- Structured result tables belong in `tables/`.
- Run-specific logs belong in `logs/`.
- Final curated results or summary outputs belong in `results/`.
- Written deliverables and report drafts belong in `report/`.

Recommended pipeline:

1. A script runs from `scripts/`.
2. Standard output and debugging information are saved in `logs/`.
3. Intermediate model outputs, serialized objects, or cached data are saved in
   `artifacts/`.
4. Figures are exported into `artifacts/images/`.
5. Clean tables for comparison are copied or generated into `tables/`.
6. Accepted summary metrics are consolidated into `results/`.
7. Final analysis is written in `report/`.

Every accepted artifact should be traceable back to:

- the script that generated it
- the command that was used
- the random seed
- the relevant experiment log entry

## 4. AI + Manual Verification Workflow

AI assistance is useful for acceleration, but all substantive outputs still
require human review before they are treated as final.

Use AI for:

- generating boilerplate scripts
- suggesting experiment variants
- drafting documentation
- summarizing logs or metrics
- proposing visualization or reporting structure

Do not accept AI-generated outputs blindly. Manual verification is required for:

- algorithm choice and implementation correctness
- hyperparameter interpretation
- metric calculations
- chart labeling and narrative claims
- final conclusions in the report

Recommended process:

1. Ask AI to propose or scaffold the next task.
2. Run or inspect the generated code manually.
3. Verify that commands, paths, and seeds are correct.
4. Check resulting metrics and artifacts directly.
5. Only then mark the result as accepted in `PROJECT_STATE.md`.

## 5. Recovery Prompt System

This repository is intended to support interruption and later recovery with
minimal context loss. The core recovery files are `PLAN.md`, `PROJECT_STATE.md`,
and `EXPERIMENT_LOG.md`.

When resuming work:

1. Read `PROJECT_STATE.md` first to identify the current step and next task.
2. Read the most recent relevant section of `EXPERIMENT_LOG.md`.
3. Confirm which artifacts were accepted.
4. Resume from the step indicated in `PLAN.md`.

Suggested recovery prompt for an AI assistant:

`Read README.md, WORKFLOW.md, PLAN.md, PROJECT_STATE.md, and EXPERIMENT_LOG.md. Summarize the current project state, identify the active step, list accepted artifacts, and propose the next concrete experiment command.`

Suggested recovery prompt for manual restart:

`Review project state, confirm the last valid experiment, verify artifact locations, and continue with the next planned step only after reproducibility requirements are satisfied.`

## 6. Reproducibility Rules

Reproducibility is mandatory for every assignment run recorded in this template.

Rules:

1. Use a defined environment from `environment/`.
2. Record dependencies in `environment/requirements.txt` or
   `environment/conda_env.yml`.
3. Use explicit random seeds and document them in the script and experiment log.
4. Record the exact command used for every run.
5. Save outputs into stable repository paths instead of temporary locations.
6. Do not overwrite accepted artifacts without recording the replacement.
7. Keep narrative conclusions aligned with stored tables, logs, and images.
8. Prefer deterministic preprocessing and fixed train/validation/test splits.

Minimum reproducibility checklist before accepting a result:

- The environment can be recreated.
- The script used for the run is stored in `scripts/`.
- The command is recorded in `EXPERIMENT_LOG.md`.
- The seed is documented.
- The produced artifacts are saved in the repository tree.
- The current step and next task are reflected in `PROJECT_STATE.md`.
