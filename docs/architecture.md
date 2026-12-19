# Architecture

A single-process command-line script with no configuration file and no package structure.

```
 docs/*.docx ──► docstowant.py ──► docx2python ──► output/<file>.docx/image*.png
                     │
                     └── other recipes (commented out): mammoth, docx2txt, aspose-words
```

## Components
- **`runMeFirst.py`**: setup helper. Creates `docs/` and `output/` with `os.mkdir`.
- **`docstowant.py`**: the job runner. Module-level constants set the folders:
  - `sourcePath = './docs/'` (input)
  - `distPath = './output/'` and `distPathOnly = 'output'` (output)
  The body holds independent recipes; only the docx2python loop is active.

## Data flow
1. Input `.docx` files are copied into `docs/` by hand.
2. The loop creates one output folder per input file and lets docx2python write the images there.
3. Results stay on disk in `output/`; nothing is uploaded or sent anywhere.

## Extending
Add a new recipe as another block in `docstowant.py`, reading from `sourcePath` and writing under `distPath`. Keep input and output out of git.
