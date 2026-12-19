# Structure

```
Docx-to-Wants/
├── AGENTS.md                 # main agent instructions
├── CLAUDE.md                 # links to AGENTS.md
├── README.md                 # what it is and how to run it
├── .gitignore                # ignores input/output, tracks docs/**/*.md
├── runMeFirst.py             # creates docs/ and output/
├── docstowant.py             # main script (recipes)
├── skills/
│   └── task-log-manage/
│       └── SKILL.md          # how to manage tasks and logs
├── docs/                     # input .docx files (ignored) + project docs (*.md)
│   ├── analysis.md
│   ├── architecture.md
│   ├── structure.md
│   ├── plans/index.md
│   ├── tasks/index.md
│   └── logs/
│       ├── index.md          # "do not read unless needed"
│       └── 2026-12-19-analysis-and-docs.md
└── output/                   # generated, git-ignored (created by runMeFirst.py)
```
