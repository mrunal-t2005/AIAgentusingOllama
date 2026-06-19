# Local AI Agent Tutorial

A minimal workspace for experimenting with a local AI/embedding pipeline and a small demo app.

## Contents
- `main.py` — demo runner / entry point
- `vector.py` — embedding/vector store helper
- `realistic_restaurant_reviews.csv` — sample dataset
- `requirements.txt` — Python dependencies
- `chrome_langchain_db/` — local Chroma DB files

## Setup
1. Create and activate a virtual environment (Windows PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

## Usage
- Build or refresh embeddings (if implemented in this workspace):

```bash
python vector.py
```

- Run the demo app:

```bash
python main.py
```

## Data & Storage
- The CSV dataset is `realistic_restaurant_reviews.csv` and is used by the embedding pipeline.
- The local Chroma DB file lives under `chrome_langchain_db/chroma.sqlite3`.

Notes: Storing DB files inside OneDrive can cause sync conflicts for active DB writes. Consider moving the DB to a non-synced folder if you see locking/sync issues.

## Contributing
- Make small, focused changes and open a PR. If you add features, update this README with example commands.

## License
This project is provided as-is for learning and experimentation.
