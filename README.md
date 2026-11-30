# CommonContext

> **Where this fits.** CommonContext is one part of the DeeperPoint toolkit. To build a market with it, start at
> [MarketForge](https://github.com/DeeperPoint/MarketForge#readme-ov-file): what to do, in what order,
> and why. This README carries CommonContext's own detail.

CommonContext is the content and curation companion to Cosolvent. It turns a market's reference documents and wiki pages into a domain schema and an embedded reference library (the Knowledge Slot). It can also compile curator-written wiki pages into a [generation contract](#generation-contract) intended for ClientSynth. For the build and the handoff to Cosolvent, see [How to Use CommonContext](HOW-TO-USE.md).

## Overview

The Knowledge Slot is a sponsor-curated reference library that provides domain knowledge for AI-powered features in a Cosolvent marketplace, including:

- Answering participant questions with citations
- Adding curated context to the AI assistant
- Informing Deal Brief value drivers

This repository contains a **GUI application** and **CLI scripts** for building and maintaining the Knowledge Slot. Conversion and schema synthesis work for any market. Chunk tagging currently has two vocabularies, `grain` and `manufacturing` (`schemas/reference_metadata_schema.py`). The one-command build tags a market whose slug contains `machin`, `manufact`, `equip` or `industrial` with the manufacturing vocabulary, and every other market with the grain one.

## Repository Structure

```
CommonContext/
├── .venv/                    # Python virtual environment (created locally)
├── inputs/                   # Raw source documents (PDF, HTML, CSV, XLSX)
├── outputs/                  # Converted Markdown files and embedded chunks
├── schemas/                  # Domain schemas, tag vocabularies, wiki frontmatter contract
├── wiki/                     # LLM-maintained wiki pages
├── analyses/                 # LLM-generated schema analysis results
├── provenance/               # Source URL and acquisition metadata (JSON)
├── prompts/                  # Editable LLM prompt templates
│   └── schema_analysis.md    # Prompt for schema extraction (edit to tune)
├── static/                   # GUI web interface
│   └── index.html            # Single-page application
├── docs/                     # Integration notes and analysis
├── tests/                    # Test suite
├── migrations/               # SQL for the knowledge gap signal table
├── build_from_inputs.py      # One-command build: schema + knowledge library
├── run_synthesis.py          # One-off driver: CNC machining schema
├── run_knowledge.py          # One-off driver: CNC machining library
├── chunk_and_embed.py        # Chunk, tag and embed Markdown
├── chunk_cache.py            # Cache for tagging and embedding
├── export_references.py      # Export chunks in Cosolvent's ingestion format
├── seed_reference_library.py # Load chunks into a standalone test table
├── wiki_ingest.py            # Fold documents into wiki/
├── wiki_lint.py              # Wiki health check
├── wiki_compile.py           # Compile wiki pages into a generation contract
├── gap_signal.py             # Knowledge gap signal model and emitter
├── server.py                 # FastAPI backend (wraps CLI scripts)
├── schema_analyzer.py        # LLM-assisted schema extraction (OpenRouter)
├── metadata_extractor.py     # LLM-assisted document metadata extraction
├── provenance.py             # Source URL and provenance tracking
├── convert_pdf.py            # PDF/HTML/CSV/XLSX → Markdown conversion
├── convert_url.py            # Web page → Markdown conversion
├── convert_tabular.py        # CSV/XLSX → Markdown conversion
├── generated_refs.jsonl      # Knowledge export (committed copy: CNC machining)
├── Makefile                  # Shortcuts for setup, build, GUI and tests
├── Dockerfile                # Container image for the GUI
├── docker-compose.yml        # Run the GUI in a container
├── docker-compose.test.yml   # Postgres + pgvector for the integration test
├── launch-gui.bat            # One-click GUI launcher (Windows)
├── requirements.txt          # Python dependencies
├── requirements-dev.txt      # Test dependencies
├── .env.example              # Template for your API key
├── HOW-TO-USE.md             # Build and handoff guide
├── FEATURES.md               # Feature sheet
├── recipe.md                 # Process documentation and guidelines
├── ROADMAP.md                # Development roadmap
├── LICENSE                   # MIT License
└── README.md                 # This file
```

## Getting Started

### Prerequisites

- Python 3.10+ (marker-pdf requires `>=3.10, <4.0`)
- pip (Python package installer)
- An [OpenRouter](https://openrouter.ai/keys) API key, for the build and the LLM features

### Setup

1. **Create virtual environment:**
   ```bash
   python -m venv .venv
   ```

2. **Activate virtual environment:**
   ```bash
   .venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Add your API key:** copy `.env.example` to `.env` and set `OPENROUTER_API_KEY`.

The commands in this README use Windows paths. On macOS/Linux use `source .venv/bin/activate` and `.venv/bin/python`, or run `make install` to set up the environment in one step.

## Usage

Run all tools from the repository root.

### GUI (Recommended)

**Double-click `launch-gui.bat`** or run:
```bash
.venv\Scripts\python.exe server.py
```

The GUI is at **http://localhost:8400** and provides:

- **File Upload** — Drag-and-drop PDF, HTML, Markdown, CSV and XLSX files (the browse dialog does not list CSV or XLSX)
- **URL Fetch** — Enter a URL to fetch and convert a PDF or a web page (web pages are affected by the [known issue](#convert-web-pages) below)
- **Batch Conversion** — Convert all pending PDF, HTML, CSV and XLSX files in one click (Markdown files are converted one at a time)
- **Schema Analysis** — LLM-assisted domain schema extraction from converted documents (via OpenRouter)
- **Metadata Extraction** — LLM imputes organization, author, date, document type for locally-uploaded files
- **Provenance Tracking** — Documents added through the GUI get acquisition metadata in `provenance/`, plus the source URL when fetched from one (source URLs are not carried into exported chunks)
- **Document Viewer** — Preview converted Markdown content with provenance info bar
- **Schema List** — Lists the YAML files in `schemas/`
- **Analysis Browser** — View saved LLM-generated schema proposals

The GUI also runs with `docker compose up --build`. Use Compose rather than a bare `docker run`: the image relies on the mounted `schemas/` folder for some of its Python modules.

#### Supported Source Types

| Type        | Status     | Method                                                                                  |
| ----------- | ---------- | --------------------------------------------------------------------------------------- |
| PDF         | ✅ Ready   | pymupdf4llm (default); marker-pdf (OCR) via CLI `--full` or API `fast=false`            |
| HTML        | ✅ Ready   | BeautifulSoup + markdownify                                                             |
| URL         | 🟡 Partial | URLs of PDFs convert; web pages lose their Markdown structure                           |
| CSV         | ✅ Ready   | Python `csv` module                                                                     |
| XLSX        | ✅ Ready   | openpyxl                                                                                |
| Markdown    | ✅ Ready   | Direct import in the GUI, one file at a time; skipped by batch conversion and the build |
| Image (OCR) | 🟡 Planned | Pillow + OCR pipeline                                                                   |
| DOCX        | 🟡 Planned | python-docx conversion                                                                  |

### CLI Scripts

The original CLI scripts remain available for automation and scripting:

#### Convert PDF Documents

```bash
.venv\Scripts\python.exe convert_pdf.py inputs/document.pdf
.venv\Scripts\python.exe convert_pdf.py inputs/document.pdf -o outputs/document.md
.venv\Scripts\python.exe convert_pdf.py inputs/document.pdf --full                    # marker-pdf (OCR)
.venv\Scripts\python.exe convert_pdf.py inputs/document.pdf --full --extract-images
.venv\Scripts\python.exe convert_pdf.py            # Batch mode, all pending files
```

Text extraction with pymupdf4llm is the default; `--full` switches to marker-pdf. `--extract-images` only works with `--full`. The same script converts local `.html`, `.csv` and `.xlsx` files, and batch mode picks up all of these.

#### Convert Web Pages

```bash
.venv\Scripts\python.exe convert_url.py https://example.com/page
.venv\Scripts\python.exe convert_url.py https://example.com/page -o outputs/page_name.md
```

**Options:**
- `--no-links` — Strip hyperlinks from the output
- `--include-images` — Preserve image references

> **Known issue:** conversion of web pages currently drops all Markdown structure (headings, lists, links, tables), and `--no-links` (or unticking *Include links* in the GUI) fails with an error. Until this is fixed, save the page as `.html` into `inputs/` and convert that file.

#### Convert Tabular Data

```bash
.venv\Scripts\python.exe convert_tabular.py inputs/data.csv
.venv\Scripts\python.exe convert_tabular.py inputs/workbook.xlsx -o outputs/workbook.md
```

### One-Command Build

`build_from_inputs.py` converts the documents in `inputs/`, folds them into `wiki/`, synthesizes `schemas/generated_schema.yaml` and writes the knowledge export, `generated_refs.jsonl`.

> **Warning:** the build deletes every `outputs/*.md` and `outputs/*_processed.jsonl` before it converts anything, and overwrites `schemas/generated_schema.yaml` and, when the embed step succeeds, `generated_refs.jsonl`. Anything that exists only in `outputs/` (fetched web pages, hand-written Markdown, the CNC machining set committed in this repository) is removed and not rebuilt. Commit or copy it first, or pass `--keep-outputs`: the files are then kept, but only what is converted from `inputs/` (plus the wiki pages) goes into the export.

```bash
.venv\Scripts\python.exe build_from_inputs.py
```

On Windows, set `PYTHONUTF8=1` first (`$env:PYTHONUTF8=1` in PowerShell, `set PYTHONUTF8=1` in cmd): the export step can otherwise fail or garble text.

`run_synthesis.py` and `run_knowledge.py` are one-off drivers that build the CNC machining schema and library from the existing `outputs/*.md`. For the build's steps and flags, and for loading the result into Cosolvent, see [HOW-TO-USE.md](HOW-TO-USE.md).

## Wiki

`wiki/` is a persistent, LLM-maintained set of interlinked pages that sits between the source documents and the library. Its rules are in [`wiki/CONVENTIONS.md`](wiki/CONVENTIONS.md). The one-command build ingests into it by default.

```bash
.venv\Scripts\python.exe wiki_ingest.py outputs/document.md --dry-run   # show planned edits (still calls the model)
.venv\Scripts\python.exe wiki_ingest.py                                  # ingest all outputs/*.md
.venv\Scripts\python.exe wiki_lint.py --structural                       # no LLM
.venv\Scripts\python.exe wiki_lint.py                                    # adds editorial findings (LLM)
```

`wiki_lint.py` checks links, provenance, staleness and frontmatter, and writes `wiki/lint-report.md`. `--strict` exits non-zero on broken links, provenance violations, stale pages or frontmatter errors. `--emit-signals --dsn <postgres-url>` writes the coverage gaps found by the editorial pass to the `knowledge_gap_signals` table (needs `requirements-dev.txt`).

Every chunk carries four governance tags, declared on its source page or derived from it: `ownership_layer`, `editorial_standing`, `evidence_class` and `purpose` (see `schemas/wiki_page_frontmatter.schema.json`). Cosolvent's `/api/knowledge/ask` endpoint excludes `demo_invented` and `generation` chunks by default. Cosolvent's other retrieval paths do not apply that filter.

## Generation Contract

`wiki_compile.py` compiles wiki pages of type `vocabulary`, `rule`, `exemplar` and `axis` into `outputs/generation_contract.json`. A rule type the compiler does not support fails the compile.

```bash
.venv\Scripts\python.exe wiki_compile.py --vertical <market-slug> --check   # report only
.venv\Scripts\python.exe wiki_compile.py --vertical <market-slug>           # default vertical: grain
```

It is a separate manual step: neither the build nor the Makefile runs it. ClientSynth has a loader for the file, but its application does not currently call it.

Wiki ingest rewrites the frontmatter of any page it edits, and does not keep the keys these pages rely on (such as `field`, `rule`, `examples` and `values`). Check such pages after a build, or build with `--skip-wiki`.

## Make Targets and Settings

`make help` lists the targets, including `install`, `build`, `build-schema`, `build-and-load`, `load-references`, `gui`, `convert`, `analyze`, `embed`, `export` and `test`. They assume macOS/Linux paths (`.venv/bin`). `make build`, `make build-schema` and `make build-and-load` run the one-command build, so its warning applies, and `build-schema` still runs the wiki ingest. `make clean` deletes the same files in `outputs/`; `make clean-all` also removes the generated schema and export.

| Variable             | Used for                                                                                          |
| -------------------- | ------------------------------------------------------------------------------------------------- |
| `OPENROUTER_API_KEY` | LLM features and embeddings                                                                       |
| `OPENROUTER_MODEL`   | Schema analysis, metadata extraction and chunk tagging; also schema synthesis if set in the shell |
| `WIKI_MODEL`         | Wiki ingest and lint (set in the shell)                                                           |
| `HOST`, `PORT`       | GUI server address (default `127.0.0.1`, `8400`)                                                  |
| `CHUNK_CACHE_PATH`   | Location of the tagging and embedding cache (default `outputs/.chunk_cache.sqlite`)               |
| `POSTGRES_DSN`       | Database for `wiki_lint.py --emit-signals` when `--dsn` is not given                              |

## API Reference

When the server is running, interactive API docs are available at:

- **Swagger UI:** http://localhost:8400/docs
- **ReDoc:** http://localhost:8400/redoc

Key endpoints:

| Endpoint                 | Method | Description                                |
| ------------------------ | ------ | ------------------------------------------ |
| `/api/status`            | GET    | Health check and stats                     |
| `/api/documents`         | GET    | List all documents                         |
| `/api/upload`            | POST   | Upload a file for conversion               |
| `/api/convert/file`      | POST   | Convert a specific file                    |
| `/api/convert/url`       | POST   | Fetch and convert a URL                    |
| `/api/convert/batch`     | POST   | Convert all pending files                  |
| `/api/document/{name}`   | GET    | Get converted document content             |
| `/api/document/{name}`   | DELETE | Delete a converted document                |
| `/api/schemas`           | GET    | List domain schemas                        |
| `/api/analyse`           | POST   | Analyse a document for schema extraction   |
| `/api/analyses`          | GET    | List saved analysis results                |
| `/api/analysis/{name}`   | GET    | Get a specific analysis result             |
| `/api/provenance`        | GET    | List all provenance records                |
| `/api/provenance/{stem}` | GET    | Get provenance for a specific document     |
| `/api/extract-metadata`  | POST   | Extract document-level metadata via LLM    |
| `/api/chunk-and-embed`   | POST   | Chunk, tag and embed a document (API only) |

### Schema Analysis Configuration

The schema analysis feature uses OpenRouter to send converted documents to an LLM for structured domain analysis.

| Setting              | How to configure                                                                     | Default                   |
| -------------------- | ------------------------------------------------------------------------------------ | ------------------------- |
| **API key**          | `OPENROUTER_API_KEY` env var, or `.env` in the repository root (copy `.env.example`) | — (required)              |
| **LLM model**        | `OPENROUTER_MODEL` env var (also affects metadata extraction and chunk tagging)      | `google/gemini-2.5-flash` |
| **Prompt template**  | Edit `prompts/schema_analysis.md`                                                    | Provided                  |
| **Output directory** | `analyses/`                                                                          | —                         |

`build_from_inputs.py` and the wiki scripts also check `../Cosolvent/.env` for the key; the GUI and the per-file tools do not.

The analysis prompt is loaded from `prompts/schema_analysis.md` at runtime. Edit this file to adjust the analysis behaviour, output format, or domain-specific instructions — no code changes required.

## Testing

The suite is split into fast unit tests (no network, no DB) and an opt-in
integration test that runs against a real Postgres + pgvector container.

```bash
# Install test dependencies (in addition to the runtime requirements)
pip install -r requirements-dev.txt

# Fast unit + end-to-end tests (paid LLM/embedding APIs are mocked)
pytest -m "not integration"

# Full suite including the Dockerized pgvector integration test
#   (spins up docker-compose.test.yml, runs seed_reference_library.py, tears down)
pytest -m integration        # requires Docker
pytest                        # everything
```

What the suite covers:

| Test file                   | Scope                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `test_chunking.py`          | Heading-based splitting, frontmatter stripping, standard/standard-body normalisation, vertical-aware metadata mapping |
| `test_chunk_cache.py`       | Tagging and embedding cache                                                                                           |
| `test_metadata_schema.py`   | Grain + manufacturing pydantic schemas, registry, YAML generation                                                     |
| `test_provenance.py`        | Provenance record round-trip and frontmatter injection/merge                                                          |
| `test_seed_validation.py`   | Seed-record validation and JSONL I/O helpers                                                                          |
| `test_gap_signal.py`        | Curatorial pull-signal model and emitter                                                                              |
| `test_pipeline_e2e.py`      | Full chunk→tag→embed→JSONL run (external APIs mocked), schema-validated output                                        |
| `test_cross_vertical.py`    | Same pipeline drives both grain and manufacturing verticals                                                           |
| `test_output_artifacts.py`  | Structural validation of on-disk `outputs/*.jsonl`                                                                    |
| `test_export_references.py` | Cosolvent export adapter                                                                                              |
| `test_wiki.py`              | Wiki frontmatter, provenance honesty, staleness and structural checks                                                 |
| `test_wiki_frontmatter.py`  | Frontmatter contract and governance tag derivation                                                                    |
| `test_wiki_compile.py`      | Generation contract compiler                                                                                          |
| `test_db_integration.py`    | Real pgvector seed + metadata/vector retrieval queries + idempotent re-seed                                           |

The integration test auto-detects `docker compose` (v2) or `docker-compose`
(v1) and skips cleanly if Docker is unavailable.

`seed_reference_library.py`, which the integration test runs, targets a standalone
test table, not Cosolvent's schema. To load Cosolvent, use `export_references.py`,
then Cosolvent's `python -m cli load-references`.

## Process Documentation

For detailed information on the curation process, tools, and best practices, see:

- [How to Use CommonContext](HOW-TO-USE.md)
- [Knowledge Slot Curation Recipe](recipe.md)
- [ROADMAP](ROADMAP.md)

## License

Released under the [MIT License](LICENSE). Copyright © 2026 Mustafa Uzumeri.
