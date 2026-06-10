# AGENTS.md

## Project context

This repository contains QMT strategy research notes, trading-system reference documents, logs, and Python strategy code. Prefer small, focused changes that preserve existing behavior unless the task explicitly asks for restructuring.

Before making changes:

- Read the relevant files first.
- Understand existing strategy logic, file naming, and output patterns before editing.
- Keep changes scoped to the requested script, document, output, or workflow.
- Do not perform broad cleanup or reorganization unless asked.

## Development workflow

- Prefer existing project conventions over new patterns.
- Preserve research notes, logs, manuals, and generated outputs unless the user asks to modify them.
- Treat trading logic, signal rules, and data transformations as high-risk code.
- Explain assumptions when changing strategy logic or analysis criteria.
- Explain any verification step that could not be run.
- Do not change dependencies, scripts, or generated files unless needed for the task.

## Review guidelines

Prioritize serious, actionable findings.

Flag as high priority:

- Incorrect trading-signal logic.
- Incorrect calculations, thresholds, filters, or data transformations.
- Data loss risks.
- Accidental overwrites of research notes, logs, or generated outputs.
- Broken scripts or workflow commands.
- Missing verification for generated reports, tables, or dashboards.
- Risky behavior changes not mentioned in the request.

Do not nitpick:

- Pure style preferences.
- Minor wording changes unless the task is editing copy.
- Formatting that does not affect readability or correctness.
- Alternative implementations that are not clearly safer or simpler.

## Fix style

When fixing issues:

- Address the specific issue first.
- Keep the patch minimal.
- Preserve existing files unless replacement is explicitly requested.
- Run relevant checks when practical.
- Summarize what changed and what was verified.
