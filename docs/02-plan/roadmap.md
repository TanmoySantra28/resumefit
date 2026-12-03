# ResumeFit Roadmap

Milestones follow the repository's eight lifecycle stages. Stage 1 understanding is recorded in `docs/01-understand/`; this Stage 2 plan defines the next work. Later scope may be refined based on implementation evidence, while hard rules and accepted requirements remain binding.

| Stage | Milestone | Exit evidence |
|---|---|---|
| 1. Understand | Establish users, problem, constraints, and assumptions | Problem brief and supporting research notes in `docs/01-understand/` |
| 2. Plan/Spec | Turn the brief into requirements, traceability rules, acceptance criteria, and sequenced work | `spec.md`, `roadmap.md`, and `issues.md` in `docs/02-plan/` |
| 3. Design | Decide pipeline boundaries, supported DOCX contract, verification approach, and security controls | Design notes and any decisions in `docs/03-design/adr/` |
| 4. Build | Implement parsing, analysis, matching, rewriting, verification, export, and the web interface | Code under `src/resumefit/` and user-facing setup documentation |
| 5. Test | Verify functional behavior, traceability, security rejection, cleanup, PDF conversion, and fidelity | Automated tests and results in `tests/` and `docs/05-test/` |
| 6. Review | Review correctness, privacy, security, accessibility, and known limitations | Review findings and dispositions in `docs/06-review/` |
| 7. Deploy | Package and document the supported runtime and LibreOffice conversion setup | Docker/deployment configuration and `docs/07-deploy/` runbook |
| 8. Automate | Add repeatable lint, test, and build checks in repository automation | Workflow/configuration and usage notes in `.github/`, `.codex/`, and `docs/08-automate/` |

## Delivery sequence

1. Agree on design decisions, especially the supported DOCX structures and exact source-line mapping model.
2. Build parser and verifier foundations, then matching and deterministic selection/reordering/trimming.
3. Add DOCX export, PDF conversion, match report, and request lifecycle cleanup.
4. Connect the API and plain HTML/CSS/JS interface; expose validation errors and downloadable artifacts.
5. Complete representative-document, security, privacy, performance, and fidelity evaluation before deployment.

The GitHub-issue-style task backlog and acceptance checks are in `issues.md`.
