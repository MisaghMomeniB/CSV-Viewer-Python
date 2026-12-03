# Python CSV Viewer

A PyQt5 desktop application for opening and filtering tabular CSV data.

## Requirements

Python 3 and the packages in requirements.txt; graphical desktop.

## Getting started

```bash
git clone https://github.com/MisaghMomeniB/CSV-Viewer-Python.git
cd CSV-Viewer-Python
pip install -r requirements.txt
python src/main.py
```

## Features and usage

Open a CSV through the file menu and inspect its contents in the table. Select a column and type filter text. Loading uses a worker thread to reduce UI blocking.

## Project structure

src/main.py — GUI, table model, proxy filtering and worker; requirements.txt — dependencies.

## Limitations and development notes

Save and export methods are placeholders in the current source; do not rely on them for persistence. Loading large files still consumes memory. Keep the original dataset unchanged.

## Contributing

Report issues with reproducible steps and submit focused pull requests describing the change and validation performed. Respect existing project licenses and attribution.
