# ResumeFit Problem Brief

## Problem

Tailoring a resume for each job is slow and repetitive. General-purpose AI tools can invent skills or experience, and automated document edits can damage carefully maintained formatting. ResumeFit should help people select and reorder relevant material from a master resume while preserving its source and layout.

## Target users

Students and early-career developers applying to internships, entry-level roles, or their first few professional positions. They have a reusable master resume and need to adapt it efficiently without overstating their experience.

## User scenarios

1. **Internship applicant:** A student pastes an internship description and uploads a DOCX master resume. ResumeFit highlights relevant existing content and produces a tailored DOCX and PDF copy plus a match report.
2. **Early-career applicant:** A developer applying to several roles uses the same master resume to make separate versions, checking which requirements are supported by existing resume lines.
3. **Careful reviewer:** A user compares the tailored result with the source, confirms every line is traceable, and rejects or revises a selection before using the file.

## Success metrics

- Every output resume line maps to a source line in the master resume; zero unsupported claims.
- In an agreed representative document set, at least 95% of tested outputs retain the source's template structure and key formatting.
- A user can produce and review a tailored resume in under five minutes after providing the inputs.
- The match report identifies matched and unmatched job requirements for every completed run.
- Invalid, oversized, or unsafe uploads are rejected, and temporary files are removed after processing.

These are initial targets; validate them with representative DOCX files and user feedback before treating them as release guarantees.

## Explicit non-goals

- Input is DOCX only; PDF input is out of scope; PDF output is a conversion of the tailored DOCX.
- English only.
- One supported template style.
- No accounts or sign-in.
- No database or persistent resume storage.

## Risks

- **Fabrication:** Rewriting may introduce claims absent from the source. Mitigation: deterministic selection/reordering/trimming only, with source-line traceability checks.
- **Format loss:** DOCX structures may not survive processing. Mitigation: limit supported template features and verify output structure against representative files.
- **File-upload safety:** Malformed or hostile archives may exploit document parsing. Mitigation: validate extension, MIME type, size, and archive contents; process safely and clean temporary files.
- **Privacy:** Resumes and job descriptions contain personal information. Mitigation: no runtime network calls, no content logging, and no persistent storage.

## Assumptions

- Users provide a DOCX master resume and paste one job description per tailoring run.
- The supported template is a conventional, single-column DOCX; complex layouts, embedded objects, and unusual document features may be unsupported.
- Matching and tailoring are deterministic and run locally, without an LLM or network service.
- Users review the generated resume and match report before submitting an application.
- Initial success targets will be refined after testing with representative documents and target users.
