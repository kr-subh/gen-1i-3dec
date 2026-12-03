# Document Embedding & Excel Reader Utilities

Python utilities for loading and chunking PDF documents, building a persistent Chroma vector store with Google Gemini embeddings, and inspecting/searching Excel (`.xlsx`) workbooks.

## Project Structure

```text
.
├── .env.example          # Environment variable template
├── .gitignore            # Git ignore rules (.env, .venv/, chroma_db/, etc.)
├── requirement.txt       # Python dependencies
├── load.py               # Preview PDF page counts and first-page text
├── split.py              # Split PDFs into overlapping LangChain Document chunks
├── embed.py              # Embed PDF chunks into a local Chroma vector store
├── excel_ext.py          # Print column names of an .xlsx file
├── excel_reader.py       # Display workbook sheets, stats, and search rows
└── sample.pdf/           # Sample PDFs and Excel workbook
    ├── Binary-Trees-Complete-Course.pdf
    ├── Graphs-Complete-Course.pdf
    └── random_sample_data.xlsx
```

## Prerequisites

- Python 3.10+
- A Google AI Studio API key (`GOOGLE_API_KEY`) for generating embeddings in `embed.py` (get one at [Google AI Studio](https://aistudio.google.com/apikey)).

## Local Setup

1. **Create and activate a virtual environment:**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. **Install dependencies:**

   ```bash
   pip install -r requirement.txt
   ```

3. **Configure environment variables:**

   ```bash
   cp .env.example .env
   ```

   Edit `.env` and set your `GOOGLE_API_KEY`:

   ```env
   GOOGLE_API_KEY=your_gemini_api_key_here
   ```

## Usage

### 1. Preview PDFs (`load.py`)

Prints the page count and the first 300 characters of the first page for all PDFs in `sample.pdf/` (or a custom file/folder path):

```bash
python load.py
python load.py path/to/file_or_folder
```

### 2. Split PDFs into Chunks (`split.py`)

Splits all `*.pdf` files in `sample.pdf/` into overlapping chunks (`chunk_size=2000`, `chunk_overlap=200`) and prints the total chunk count and sample output:

```bash
python split.py
```

### 3. Build Chroma Vector Store (`embed.py`)

Embeds the chunked PDFs using `gemini-embedding-001` in batches of 20 (with automatic retry on rate limits) and persists the index to `chroma_db/`:

```bash
python embed.py
```

If `chroma_db/` already contains indexed chunks, `embed.py` skips re-embedding and returns the existing store.

### 4. Inspect Excel Columns (`excel_ext.py`)

Prints column names from `sample.pdf/random_sample_data.xlsx` (or a custom `.xlsx` path):

```bash
python excel_ext.py
python excel_ext.py path/to/workbook.xlsx
```

### 5. Read & Search Excel Workbooks (`excel_reader.py`)

Displays all sheets, dimensions, rows, and numeric summary statistics, then starts an interactive keyword search prompt:

```bash
python excel_reader.py
python excel_reader.py path/to/workbook.xlsx --search "keyword"
python excel_reader.py path/to/workbook.xlsx --no-interactive
```
