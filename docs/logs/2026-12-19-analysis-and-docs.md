> **Do not read unless needed.** This is a work log kept for history.

# 2026-12-19: Repository analysis and documentation setup

## What was done
- Analysed the repository (two Python scripts, three commits from January 2023).
- Ran the main script on a sample `.docx` file with Python 3.13 and docx2python 3.7.2: the embedded image was extracted to `output/sample.docx/image1.png`. Markdown files and subfolders inside `docs/` were skipped, as expected.
- Added project documentation, agent files and a task/log skill.

## Files changed
- Added: `AGENTS.md`, `CLAUDE.md`, `skills/task-log-manage/SKILL.md`, `docs/analysis.md`, `docs/architecture.md`, `docs/structure.md`, `docs/tasks/index.md`, `docs/plans/index.md`, `docs/logs/index.md`, this log.
- Rewrote: `README.md`.
- Changed: `.gitignore` now tracks `docs/**/*.md` while still ignoring input files in `docs/`.
- No application code was changed.

## Result
Docs are in place; the script runs unchanged.

## Open issues
- `docs/` is both the input folder and the documentation folder. Moving input to its own folder (for example `input/`) would need a code change in `docstowant.py`.
- No `requirements.txt`; dependencies are only named in comments.
