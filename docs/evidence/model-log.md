# Model and Reasoning Effort Log

Add one row after each task. Fill in the model and reasoning effort used; do not infer or guess those values.

|#|Stage|Prompt summary|Model|Reasoning effort|Why this setting|Outcome|Commit|
|-|-|-|-|-|-|-|-|
|#|1|AGENTS.md already exists in this repo: do not overwrite it. Set up the rest of the repo for ResumeFit: .gitignore, README.md stub, and folders docs/01-understand .. docs/08-automate plus docs/evidence/. Create docs/evidence/model-log.md as a markdown table with columns: # \| Stage \| Prompt summary \| Model \| Reasoning effort \| Why this setting \| Outcome \| Commit. Commit everything including AGENTS.md as "stage 1: repo scaffold and AGENTS.md". Do not push.|Luna|Medium|left on default Medium, should have used Low for scaffolding.|Scaffold committed (9afe812); lint passed; pytest couldn't launch (Windows DLL error).|9afe812|
|#|1 Understand|Write docs/01-understand/problem-brief.md: the problem (tailoring resumes per job is slow, AI tools invent skills and break formatting), target users (students and early-career developers), 3 user scenarios, success metrics, explicit non-goals (DOCX only, English only, one template style, no accounts, no database), risks (fabrication, format loss, file-upload safety, privacy) and assumptions. Make reasonable assumptions instead of asking me questions. Keep it under 2 pages. Commit as "stage 1: problem brief". Do not push.|Luna|Low|documentation task, so the lowest effort is enough|brief written; found a PDF inconsistency that I introduced in the prompt, then fixed it with a follow-up|343983d|
|#|Stage|Prompt summary|Model|Reasoning effort|Why this setting|Outcome|Commit|



