# Analysis

## Summary
Docx-to-Wants ("docx to whatever you want") is a personal utility written by asifulmamun in January 2023 (commits on 2023-01-23 and 2023-01-24). It batch-processes Word `.docx` files with Python. It is a script, not a package: you change behaviour by editing `docstowant.py` and commenting recipes in or out.

## What it does today
The only active code in `docstowant.py`:
1. Lists every entry in `./docs/`.
2. For each name ending in `.docx`, creates `output/<file name>/` (for example `output/report.docx/`).
3. Calls `docx2python(source, image_folder)`, which writes every embedded image of that document into the folder.

The text that docx2python also returns is not saved by the active code.

## Inactive recipes (commented out)
| Recipe | Library | Output |
|--------|---------|--------|
| Docx to plain text (one hard-coded file) | `mammoth` | `output/output.txt` |
| Image extraction (one hard-coded file) | `docx2txt` | images in `output/` |
| Single-file docx2python extraction | `docx2python` | images in `output/` |
| Merge several `.docx` files into one | `aspose-words` | `output/output.docx` |

To use one, uncomment it, set the file names, install its library and comment out the active loop if not needed.

## Dependencies
- Python 3 (tested with 3.13).
- `docx2python` for the active code (tested with 3.7.2).
- Optional, only for the commented recipes: `mammoth`, `docx2txt`, `aspose-words` (commercial library; unlicensed use adds an evaluation watermark).
- No `requirements.txt` in the repository.

## Observations
- `docs/` is both the input folder and the documentation folder. The script only picks up `.docx` files, so Markdown docs and subfolders are skipped.
- `.gitignore` keeps input and output out of git; it was extended so `docs/**/*.md` is tracked.
- Paths are relative, so the scripts must run from the repository root.
- `runMeFirst.py` prints an error (harmless) if the folders already exist.
- No tests, no CI, no licence file.
- No secrets or credentials were found in the code or history.
