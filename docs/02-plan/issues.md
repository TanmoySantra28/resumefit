# ResumeFit Issue Backlog

## [Stage 3] Decide supported DOCX structure and preservation contract

**Description:** Document supported paragraph, list, table, style, and section features, plus unsupported content and expected behavior. Define the formatting comparison rubric and representative corpus.

**Acceptance check:** A design note lists supported and rejected constructs, the output preservation guarantees, and a repeatable fidelity rubric; decisions are recorded in `docs/03-design/adr/` where appropriate.

## [Stage 4] Parse DOCX into traceable source lines

**Description:** Implement safe DOCX parsing that assigns stable per-request source identifiers while retaining the structures needed for faithful export.

**Acceptance check:** Tests show source identifiers for supported text lines and confirm malformed or unsupported inputs fail without content logging.

## [Stage 4] Validate uploads and bound request resources

**Description:** Enforce DOCX extension, MIME, 2 MiB size, archive integrity/safety, job-description presence, and 20,000-character limit before processing.

**Acceptance check:** Tests cover valid uploads and each invalid, oversized, malformed, encrypted, traversal, or suspiciously expanded archive case; rejected files do not reach the parser.

## [Stage 4] Analyze job requirements deterministically

**Description:** Extract English job requirements and resume evidence using documented deterministic rules, without runtime network or LLM calls.

**Acceptance check:** Identical inputs produce identical requirement classifications and evidence; report entries distinguish matched from unmatched requirements.

## [Stage 4] Select and order existing resume lines

**Description:** Rank, select, reorder, or drop whole existing source lines for relevance without trimming, creating, or paraphrasing claims. Trimming may be considered as a future extension.

**Acceptance check:** Tests verify deterministic selection/order and demonstrate that every selected text fragment comes from source lines.

## [Stage 4] Verify output traceability

**Description:** Check every non-empty visible resume line for exact normalized equality to one whole source line and retain its source identifier mapping. Also verify that bullets remain under their original entry, bullets and entries are reordered only within their allowed parent, and sections retain source order.

**Acceptance check:** Valid unchanged and reordered whole lines pass; partial, merged, invented, modified, or unmapped text fails closed with no successful resume artifact. Tests also confirm bullets stay within their source entry, entries stay within their source section, and section order is unchanged.

## [Stage 4] Export tailored DOCX, converted PDF, and match report

**Description:** Apply selections to the supported source template, export DOCX, convert that DOCX to PDF, and produce a report with matched/unmatched requirements and evidence.

**Acceptance check:** Integration tests verify the output trio, DOCX formatting rubric, PDF conversion provenance, and traceability before delivery.

## [Stage 4] Add request API and user interface

**Description:** Provide a FastAPI endpoint and plain HTML/CSS/JS flow to upload a DOCX, paste a job description, receive validation feedback, and download results.

**Acceptance check:** An end-to-end flow returns all three artifacts for a valid request and clear validation errors for invalid requests.

## [Stage 4] Clean temporary files and prevent content logging

**Description:** Ensure request-scoped temporary files are removed on success, validation failure, processing failure, and timeout; keep diagnostics content-free.

**Acceptance check:** Tests inspect cleanup across success and failure paths and assert logs contain no fixture resume or job-description text.

## [Stage 5] Establish automated quality and security coverage

**Description:** Add automated tests for requirements, adversarial uploads, traceability, deterministic behavior, PDF conversion, privacy, cleanup, and performance limits.

**Acceptance check:** `ruff check .`, `ruff format --check .`, and `pytest -q` pass; results and representative corpus are documented in `docs/05-test/`.

## [Stage 6] Review release candidate

**Description:** Review privacy, security, output fidelity, accessibility, and limitations against the specification.

**Acceptance check:** Review report records findings, severity, and disposition; no unresolved release-blocking issue remains.

## [Stage 7] Package and document deployment

**Description:** Create a Docker deployment with the required LibreOffice conversion runtime and operational guidance.

**Acceptance check:** A clean documented deployment builds and completes a sample run within the stated limits; `docs/07-deploy/` covers configuration and troubleshooting.

## [Stage 8] Automate repository checks

**Description:** Add repository automation for lint, formatting, tests, and build validation.

**Acceptance check:** Workflow configuration runs on proposed changes, reports failures, and is documented in `docs/08-automate/`.
