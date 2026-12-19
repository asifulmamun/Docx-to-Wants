# AGENTS.md

Main instruction file for AI agents working in this repository. `CLAUDE.md` only links here.

## What this project is

Docx-to-Wants is a small Python script toolkit that processes Word (`.docx`) files in bulk. The active code extracts the images from every `.docx` file in `docs/` into `output/<file name>/`. Commented-out recipes in the same script show other jobs: docx to plain text, image extraction with another library, and merging several `.docx` files into one.

See `docs/analysis.md`, `docs/architecture.md` and `docs/structure.md` for details.

## Layout

- `runMeFirst.py`: creates the `docs/` and `output/` folders.
- `docstowant.py`: the main script. Edit it to switch between recipes.
- `docs/`: two roles. Input `.docx` files go here (git-ignored), and project documentation (`*.md`) lives here too. The script only reads files ending in `.docx`, so the Markdown docs never affect a run.
- `output/`, `final/`: generated output, git-ignored.
- `skills/`: project skills for agents.

## Running

```bash
python -m venv venv
# Windows: venv\Scripts\activate    Linux/macOS: source venv/bin/activate
pip install docx2python
python runMeFirst.py
# copy .docx files into docs/
python docstowant.py
```

## Rules for agents

- Never commit `.docx` input files or anything in `output/` or `final/`; they may hold private documents.
- Keep the `.gitignore` rules that track `docs/**/*.md` but ignore everything else in `docs/`.
- Paths in `docstowant.py` are relative, so run scripts from the repository root.
- There are no tests. Check a change by running the script on a sample `.docx` file.
- Docs and code comments are in English.

## Tasks, plans and logs

- Plans: `docs/plans/`. Tasks: `docs/tasks/` (see `docs/tasks/index.md`). Logs of finished work: `docs/logs/`.
- Follow `skills/task-log-manage/SKILL.md` when starting, updating or finishing a task.
- Do not read `docs/logs/` files or their index unless the current task needs past history.

## Commits

- Commit identity: name `asifulmamun`, email `asifulmamun@gmail.com`.
- Default branch: `main`.
