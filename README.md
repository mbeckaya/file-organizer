# File Organizer

A Python-based command-line application for organizing files by extension, analyzing storage usage, and detecting duplicate files.

File Organizer scans a selected directory, categorizes files into predefined groups, and provides an overview of file counts, storage usage, and duplicate files before moving anything. File operations are only executed after explicit user confirmation.

## Features

- **File Categorization:** Automatically classifies files based on their extensions.
- **Interactive CLI:** Select a directory and configure folder naming preferences through command-line prompts.
- **Multilingual Support:** Choose between English and German category names.
- **Folder Naming Options:** Use uppercase or lowercase folder names.
- **File Analysis:** Display file counts and total storage usage for each category.
- **Duplicate Detection:** Identify duplicate files using MD5 hashing.
- **Preview Before Execution:** Review categorized files and analysis results before making changes.
- **Confirmation-Based File Operations:** Files are only moved after explicit user confirmation.

## Supported File Categories

| Category | File Extensions |
|---|---|
| Archives | `7z`, `bz2`, `gz`, `iso`, `rar`, `tar`, `tgz`, `xz`, `zip` |
| Audios | `aac`, `flac`, `m4a`, `mp3`, `ogg`, `opus`, `wav`, `wma` |
| Documents | `csv`, `doc`, `docx`, `eml`, `epub`, `key`, `md`, `mobi`, `msg`, `numbers`, `odp`, `ods`, `odt`, `pages`, `pdf`, `ppt`, `pptx`, `rtf`, `tsv`, `txt`, `xls`, `xlsx` |
| Images | `avif`, `bmp`, `gif`, `heic`, `ico`, `jpeg`, `jpg`, `png`, `psd`, `svg`, `tiff`, `webp` |
| Videos | `avi`, `flv`, `m4v`, `mkv`, `mov`, `mp4`, `webm`, `wmv` |
| Others | All unclassified file extensions |

Category names can be displayed in English or German and formatted in uppercase or lowercase.

## Example Output

**File Overview**

```text
[CATEGORY] Documents
  - report.pdf
  - notes.txt

------------------------------------------------------------
FILE ANALYSIS
------------------------------------------------------------
Total files: 2
Documents: 2
Total storage: 125.3 KB
------------------------------------------------------------
DUPLICATE DETECTION
------------------------------------------------------------
[INFO] Duplicate files found: 0
```

**Successful Execution**

```text
[INFO] Starting file organization...
[SUCCESS] File organization completed.
```

**Cancelled Operation**

```text
[INFO] Operation cancelled. No files were moved.
```

## Installation

**Requirements:** Python 3.10 or higher.

Clone the repository:

```bash
git clone <repository-url>
cd file-organizer
```

Create and activate a virtual environment:

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Usage

Start the application from the project directory:

```bash
python -m app.main
```

The application guides you through the following steps:

1. **Directory Selection:** Enter the path of the directory you want to organize.
2. **Folder Naming:** Choose uppercase or lowercase category folder names.
3. **Language Selection:** Select English or German folder names.
4. **File Analysis:** Review categorized files, storage statistics, and detected duplicates.
5. **Execution:** Confirm the operation by entering `y` to move the files.

The application runs in preview mode until the final confirmation is provided. Any other input cancels the operation without moving files.

## How It Works

File Organizer separates its functionality into dedicated modules:

- **Categorization:** Determines file categories based on file extensions.
- **Analysis:** Calculates file counts and total storage usage per category.
- **Duplicate Detection:** Uses MD5 hashes to identify files with identical content.
- **File Movement:** Creates category directories and moves files after confirmation.

Only files in the selected directory are processed. Existing subdirectories are ignored.

**Note:** The current implementation does not include separate handling for filename collisions. An operating-system error may occur if a destination file with the same name already exists.

## Project Structure

```text
file-organizer/
│
├── app/
│   ├── main.py
│   │
│   ├── analytics/
│   │   ├── file_analyzer.py
│   │   └── file_duplicate_finder.py
│   │
│   └── organizer/
│       ├── file_categorizer.py
│       └── file_mover.py
│
├── tests/
│   ├── test_file_analyzer.py
│   ├── test_file_duplicate_finder.py
│   ├── test_file_categorizer.py
│   └── test_file_moving.py
│
├── requirements.txt
└── README.md
```

## Running Tests

Run the automated test suite using pytest:

```bash
python -m pytest
```

The tests cover:

- File categorization
- File analysis and storage calculations
- Duplicate detection
- File movement

## Technologies

- **Python 3.10+**
- **pathlib** – File system operations
- **hashlib** – Hash-based duplicate detection
- **Colorama** – Colored command-line output
- **pytest** – Automated testing