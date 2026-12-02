\# AGENTS.md: ResumeFit



\## Project purpose

ResumeFit tailors a master resume (DOCX) to a pasted job description without

fabricating anything and without breaking the original formatting. It exports

DOCX and PDF plus a match report.



\## Stack

Python 3.11, FastAPI, python-docx, pytest, ruff, plain HTML/CSS/JS frontend,

LibreOffice headless for PDF conversion, Docker for deployment.



\## Commands

\- Install:  pip install -r requirements.txt

\- Run:      uvicorn resumefit.main:app --reload

\- Lint:     ruff check . \&\& ruff format --check .

\- Test:     pytest -q

Always run lint and tests before finishing any task. Never mark work done

if either fails.



\## Hard rules

1\. No LLM or network calls at runtime. Matching and rewriting are deterministic.

2\. Never create new resume text. Only reorder, select, or trim existing lines.

3\. Every output line must trace to a source line in the master resume.

4\. Never log resume or job description content.

5\. Validate every upload: extension, MIME type, size, and archive safety.

6\. Delete temp files after each request.

7\. Do not add dependencies without stating why in the commit message.

8\. Never push to the remote. Commit only.



\## Lifecycle stages and where artifacts live

1 Understand  -> docs/01-understand/

2 Plan/Spec   -> docs/02-plan/

3 Design      -> docs/03-design/ (decisions go in docs/03-design/adr/)

4 Build       -> src/resumefit/

5 Test        -> tests/ and docs/05-test/

6 Review      -> docs/06-review/

7 Deploy      -> Dockerfile and docs/07-deploy/

8 Automate    -> .github/, .codex/, docs/08-automate/

Each stage must leave at least one written artifact and at least one commit.



\## Conventions

\- Small functions, type hints, docstrings on public functions.

\- One module per pipeline step: parse, analyze, match, rewrite, verify, export.

\- Every new behavior needs a test. Every bug fix needs a regression test.

\- Commit format: "stage N: short summary". One logical change per commit.



\## Definition of done

Lint passes, tests pass, docs for the stage updated, change committed,

and no hard rule violated.



\## Model and reasoning-effort policy

\- Low effort: docs, scaffolding, README, UI boilerplate, evidence index.

\- Medium effort: normal feature code, tests, deploy and CI config.

\- High effort: architecture decisions, verifier logic, security review.

\- Prefer the smallest model/effort that can do the task well. Escalate only

&#x20; when a lower setting fails, and note why in docs/evidence/model-log.md.



\## Evidence logging

After each task, remind me to add a row to docs/evidence/model-log.md.

Never invent the model name or effort used; leave those cells for me.



\## When unsure

State assumptions in the stage document instead of stopping to ask, unless

the choice would break a hard rule.

