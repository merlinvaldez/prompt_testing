# Planning Period Prompt Systems

This repository captures how I designed and tested prompt systems for Planning Period. It contains the experiments, prompt drafts, and evaluation data that shaped the lesson-planning workflows.

- `_misc/`: Jupyter notebooks for each workflow (lesson scripting, context shifts, assessments, warmups, etc.) plus supporting CSV fixtures.
- `_misc/prompt_txtfiles/`: The prompt baselines that feed the notebooks for quick iteration.
- CSVs (`ppresources.csv`, `Lesson_plans.csv`, etc.) hold reference resources and test inputs used during prompt evaluation.

Usage: open any notebook in `_misc/` to replay or extend a prompt experiment. Update the paired prompt text files when refining system or user prompts, then rerun the notebook cells to observe changes. No additional setup files live here; use your local Jupyter/Python stack to execute.

Notes: The repo is intentionally lightweight—experiments are self-contained per notebook. Keep data anonymized and avoid committing outputs that include learner information.
