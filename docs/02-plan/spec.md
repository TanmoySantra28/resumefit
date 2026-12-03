# ResumeFit Product and Technical Specification

## Scope and assumptions

ResumeFit accepts one DOCX master resume and one pasted English job description per run. It produces a tailored DOCX, a PDF converted from that DOCX, and a match report. The initial supported resume is a conventional single-column template. Processing is deterministic and local: no LLM or runtime network calls, accounts, database, or persistent resume storage. Users review outputs before applying.

Initial operational limits, to be validated against representative user files: 2 MiB maximum DOCX upload, 20,000 characters maximum job description, and 60 seconds maximum processing time for an accepted input on the documented reference environment. A request exceeding these limits is rejected with a clear, content-free error.

## Functional requirements

1. Accept a DOCX master resume and pasted job description; reject missing inputs.
2. Validate upload extension, declared MIME type, size, DOCX archive integrity, and archive safety before parsing. Reject malformed or unsafe documents without exposing internal details.
3. Parse the supported template into source lines with stable source identifiers and retain the source document structures and formatting needed for export.
4. Analyze job requirements and resume content using deterministic rules. Produce matched and unmatched requirements in a match report.
5. Select, reorder, or drop whole existing resume lines to emphasize relevant material. Do not trim, generate, paraphrase, or supplement resume claims. Trimming may be considered as a future extension.
6. Verify output traceability before export. If any output resume line fails verification, do not deliver that resume as a successful result.
7. Export the tailored resume as DOCX while preserving the supported source template's structure and key formatting; convert that DOCX to PDF without separate PDF editing.
8. Return the DOCX, its PDF copy, and the match report for the request. Do not retain request files after processing.
9. Return useful validation and processing errors without logging resume or job-description content.

## Non-functional requirements

### Privacy and security

- Never make runtime LLM or network calls.
- Never log or include resume or job-description content in diagnostics.
- Do not persist uploaded or generated documents in a database or durable application storage.
- Remove request temporary files on success and failure.
- Enforce the upload and archive checks before parsing; reject path traversal, encrypted, malformed, or suspiciously expanded archive entries.

### Performance and capacity

- For accepted inputs within the stated limits, complete the full run in 60 seconds or less on the documented reference environment, including PDF conversion.
- Enforce the 2 MiB DOCX and 20,000-character job-description limits before expensive processing.
- Report a clear timeout or processing error if the limit is exceeded; do not return partial artifacts as complete.

### Fidelity and correctness

- Every delivered output resume line must meet the traceability definition below.
- All files in a documented fixture corpus of at least 5 resumes must retain their source template structure and key formatting. Define and record the corpus and rubric before release evaluation.
- Matching and rewriting must be repeatable for identical inputs and configuration.

## Traceability definition

A **source line** is a discrete text line extracted from a paragraph or list item in the uploaded master DOCX and assigned a stable identifier for that request. A **verified output line** is a non-empty text line in the tailored DOCX that, after normalizing Unicode to NFC, trimming leading/trailing whitespace, and collapsing consecutive whitespace, equals the normalized text of exactly one source line. It must retain a mapping to that source line's identifier. The rewriter selects, reorders, or drops whole source lines only; partial lines and merged lines are invalid. Trimming is a possible future extension and is not permitted in v1.

**Context integrity** requires each bullet to remain under the same entry (job, project, or education item) it came from. Bullets may be reordered or dropped within their entry. Entries may be reordered within their section. Sections must retain their original order. The verifier checks these relationships against the source structure.

Headings and other visible textual lines in the tailored resume are subject to the same rule; unchanged template text must map to source text as well. Layout marks, page numbers, and converter-generated PDF artifacts are not resume text. The PDF is produced from the verified DOCX; no independent PDF text edits are allowed. A resume is verified only when every non-empty output resume line has a valid mapping and no unmapped text remains. The match report is not resume content and is not subject to source-line traceability.

## Acceptance criteria

1. **Valid run:** Given a supported DOCX and a non-empty job description within limits, when the user submits them, then ResumeFit returns a tailored DOCX, a PDF converted from that DOCX, and a match report.
2. **Unsupported input:** Given a file that is not a valid, safe DOCX or exceeds the size limit, when it is submitted, then processing is rejected before parsing and the user receives a clear error with no document content disclosed.
3. **Description limit:** Given an empty or over-limit job description, when submitted, then the request is rejected with a validation message and no artifacts are returned.
4. **Traceability:** Given a generated tailored DOCX, when verification completes, then every non-empty resume line equals the normalized text of exactly one whole source line and has that source line's identifier mapping; partial or merged lines fail.
5. **Verification failure:** Given any output line without a valid source mapping, when export verification runs, then the run fails safely and no resume is presented as successfully tailored.
6. **Match report:** Given a supported job description, when analysis completes, then the report lists requirements classified as matched or unmatched and identifies the resume evidence for each match.
7. **Repeatability:** Given identical input documents and application configuration, when the run is repeated, then matching, selected source lines, and their order are identical.
8. **Privacy:** Given a request that succeeds or fails, when processing ends, then temporary request files are deleted and logs contain no resume or job-description content.
9. **PDF relationship:** Given a verified tailored DOCX, when PDF export runs, then the PDF is converted from that DOCX and receives no separate content edits.
10. **Performance:** Given accepted inputs at or below both limits, when processed on the documented reference environment, then the full run completes within 60 seconds or returns a clear failure without partial success artifacts.
11. **Context integrity:** Given a generated tailored DOCX, when the verifier checks its structure, then each bullet remains under its original entry, bullets and entries are reordered only within their allowed parent, and sections remain in source order.
