# Docx-to-Wants

A small Python utility for batch-processing Word (`.docx`) files. Out of the box it extracts every image from each `.docx` file you put in `docs/`. The main script also holds ready-to-enable recipes for:

- converting `.docx` to plain text,
- extracting images with another library,
- merging several `.docx` files into one.

## Who made it and when
Written by [asifulmamun](https://github.com/asifulmamun) in January 2023 (first commit 2023-01-23, last code change 2023-01-24).

## Requirements
- Python 3 (tested with Python 3.13)
- pip
- `docx2python` (tested with 3.7.2)

## Getting started

1. **Clone the repository**
   ```bash
   git clone https://github.com/asifulmamun/Docx-to-Wants.git
   cd Docx-to-Wants
   ```
2. **Create and activate a virtual environment** (optional, recommended)
   ```bash
   python -m venv venv
   # Windows
   venv\Scripts\activate
   # Linux / macOS
   source venv/bin/activate
   ```
3. **Install the dependency**
   ```bash
   pip install docx2python
   ```
4. **Create the working folders** (`docs/` and `output/`)
   ```bash
   python runMeFirst.py
   ```
   An "already exists" message is fine.
5. **Add your files**: copy the `.docx` files you want to process into `docs/`.
6. **Run it** from the repository root
   ```bash
   python docstowant.py
   ```
7. **Collect the results**: images from each file are in `output/<file name>.docx/`.

## Other recipes
Open `docstowant.py` and uncomment the block you need, then set the file names in it:

| Job | Install |
|-----|---------|
| Docx to text | `pip install mammoth` |
| Extract images (alternative) | `pip install docx2txt` |
| Merge several `.docx` into one | `pip install aspose-words` (commercial; adds a watermark without a licence) |

## Notes
- Your `.docx` files and everything in `output/` are git-ignored, so private documents are not committed.
- `docs/` also holds this project's documentation (`*.md`); the script only reads `.docx` files, so the two do not clash.

## Documentation
- [Analysis](docs/analysis.md)
- [Architecture](docs/architecture.md)
- [Structure](docs/structure.md)
- [Agent instructions](AGENTS.md)
