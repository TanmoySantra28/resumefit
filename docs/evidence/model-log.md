# Model and Reasoning Effort Log

Add one row after each task. Fill in the model and reasoning effort used; do not infer or guess those values.

|#|Stage|Prompt summary|Model|Reasoning effort|Why this setting|Outcome|Commit|
|-|-|-|-|-|-|-|-|
|1|1 Understand|Repo scaffold: .gitignore, README, docs folders, model log|Luna|Medium|left on default Medium, should have used Low for scaffolding.|Scaffold committed (9afe812); lint passed; pytest couldn't launch (Windows DLL error).|9afe812|
|2|1 Understand|Problem brief|Luna|Low|documentation task, so the lowest effort is enough|brief written; found a PDF inconsistency that I introduced in the prompt, then fixed it with a follow-up|343983d|
|3|2 Plan/Spec| Spec, roadmap and issue backlog|Luna|Medium|Requirements and acceptance criteria need careful reasoning|Spec, roadmap and issues created; diff check passed |e498f4a |
|4|2 Plan/Spec|Follow-up: tighten spec|Luna|Small, tightly scoped edit|Why this setting|Review found 4 gaps (context misattribution not caught, risky trimming rule, weak 95% target, 10 MiB limit too high); all fixed|82a8796|
|5|Stage|Spec, roadmap and issue backlog|Model|Reasoning effort|Why this setting|Outcome|Commit|
|6|Stage|Spec, roadmap and issue backlog|Model|Reasoning effort|Why this setting|Outcome|Commit|
|7|Stage|Spec, roadmap and issue backlog|Model|Reasoning effort|Why this setting|Outcome|Commit|
|8|Stage|Spec, roadmap and issue backlog|Model|Reasoning effort|Why this setting|Outcome|Commit|
|9|Stage|Spec, roadmap and issue backlog|Model|Reasoning effort|Why this setting|Outcome|Commit|



