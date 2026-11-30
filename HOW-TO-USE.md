# How to Use CommonContext

CommonContext is the **content/curation companion** to Cosolvent. It turns raw reference
documents (contracts, standards, trade guides) into the two things a Cosolvent
marketplace needs:

1. **A domain schema** — the *structure* (participant roles + profile fields) that
   becomes a `marketplace.yaml`.
2. **A knowledge library** — the *content* (embedded text chunks) that powers the
   runtime Q&A `reference_library`.

> Both are derived from the **same** documents — read once for structure, once for
> content (the library also includes the wiki pages built from them). To stand up and
> run the resulting marketplace, see `../Cosolvent/HOW-TO-USE.md`.

---

## 1. Where things live

| Folder | What it holds |
|---|---|
| `inputs/` | **Source-of-truth documents** (the raw PDF, HTML, CSV and XLSX files you curate). |
| `outputs/` | Generated artifacts: converted Markdown (`*.md`) + embedded chunks (`*_processed.jsonl`). Cleared and regenerated on every build (see the warning in section 3). |
| `wiki/` | Persistent, LLM-maintained wiki pages built from the documents; also embedded into the library. |
| `schemas/` | Domain schemas (including the generated one), the input to Cosolvent's `configgen`. Also tag vocabularies (`*_metadata_schema.yaml`, not `configgen` input), Python models and the wiki frontmatter contract. |
| `provenance/` | JSON recording where documents came from (source URL, title, fetch date). Written by the GUI and `metadata_extractor.py`, not by the build. |
| `analyses/` | LLM schema-analysis proposals (for the human-review workflow). |
| `prompts/` | The LLM prompts (schema synthesis/analysis, chunk tagging, wiki ingest and lint, etc.). |

**You curate `inputs/`.** The build generates `outputs/`, `schemas/generated_schema.yaml`
and `generated_refs.jsonl`; `prompts/`, the hand-written schemas and `wiki/` persist
between builds.

---

## 2. Prerequisites

```bash
cd CommonContext
make install        # creates .venv, installs requirements.txt and requirements-dev.txt
```

The commands in this guide use macOS/Linux paths. On Windows, create the environment with
`python -m venv .venv`, install with `.venv\Scripts\pip install -r requirements.txt`, and
use `.venv\Scripts\python.exe` (the `make` targets assume `.venv/bin`). Also set
`PYTHONUTF8=1` before building or exporting: the export step can otherwise fail or garble
text.

API key: set `OPENROUTER_API_KEY` as an env var or in `CommonContext/.env` (copy
`.env.example`), and run tools from the repo root. `build_from_inputs.py` and the wiki
scripts also check `../Cosolvent/.env`; the GUI and the per-file tools do not.
```
OPENROUTER_API_KEY=sk-or-...     # required: schema synthesis (Claude Opus), wiki ingest
                                 # (Claude Sonnet), chunk tagging (google/gemini-2.5-flash),
                                 # and embeddings (openai/text-embedding-3-small)
```
> A **single OpenRouter key** does everything, including embeddings — OpenRouter proxies
> `openai/text-embedding-3-small` (1536-dim, matching Cosolvent's reference_library). The
> key is **required**: without it `build_from_inputs.py` exits before converting anything,
> and chunk tagging fails. `OPENAI_API_KEY` is not a substitute. For a schema without a
> knowledge library, pass `--skip-knowledge`.

`OPENROUTER_MODEL` overrides the model for chunk tagging, schema analysis and metadata
extraction, and, if set in the shell, for schema synthesis.

---

## 3. The one-command build (recommended)

`build_from_inputs.py` does the CommonContext half from the documents in `inputs/`.

> **Warning:** the build deletes every `outputs/*.md` and `outputs/*_processed.jsonl` before
> it converts anything, and overwrites `schemas/generated_schema.yaml` and, when the embed
> step succeeds, `generated_refs.jsonl`. Anything that exists only in `outputs/` (fetched web
> pages, hand-written Markdown, the CNC machining set committed in this repo) is removed and
> not rebuilt. Commit or copy it first, or pass `--keep-outputs` (files are kept, but only
> what is converted from `inputs/`, plus the wiki pages, goes into the export).
>
> `run_synthesis.py` and `run_knowledge.py` are one-off drivers that build the CNC machining
> schema and library from the existing `outputs/*.md`. `make clean` deletes the same files in
> `outputs/`; `make clean-all` also removes the generated schema and export.

```bash
cd CommonContext
.venv/bin/python build_from_inputs.py
```

Steps it runs:
1. **Clean** `outputs/` (see the warning above).
2. **Convert** every `.pdf`, `.html`, `.htm`, `.csv` and `.xlsx` file directly in `inputs/`
   → `outputs/<name>.md`. Other files (including `.md`) and subfolders are skipped without a
   message.
3. **Wiki ingest** (on by default): fold each document into `wiki/` (`--wiki-model`, default
   `anthropic/claude-sonnet-5`).
4. **Synthesize** one domain schema → `schemas/generated_schema.yaml`.
5. **Embed** the documents **and every page in `wiki/`** → `generated_refs.jsonl`.

`wiki/` persists between builds. Pass `--skip-wiki` to leave it out, or, before building a
different market, clear its content pages (everything except `CONVENTIONS.md`, `index.md`
and `log.md`). If the model returns an unusable reply during wiki ingest, the build stops
there and writes no schema or export.

Useful flags:
| Flag | Effect |
|---|---|
| `--out-schema PATH` | Where to write the schema (default `schemas/generated_schema.yaml`) |
| `--refs-out PATH` | Where to write the knowledge export (default `generated_refs.jsonl`) |
| `--model NAME` | OpenRouter model for schema synthesis (default: `OPENROUTER_MODEL` if set in the shell, else `anthropic/claude-opus-4.8`) |
| `--vertical SLUG` | Force the vertical slug (default: derived from the docs) |
| `--full` | Use marker-pdf (OCR) for PDFs |
| `--per-doc-chars N` | Characters of each document sent to schema synthesis (default 12000; that step does not read the rest) |
| `--skip-knowledge` | Skip the embed/export step (wiki ingest still runs) |
| `--no-cache` | Re-tag and re-embed every chunk (cache: `outputs/.chunk_cache.sqlite`; override with `CHUNK_CACHE_PATH`) |
| `--keep-outputs` | Don't wipe `outputs/` first |
| `--skip-wiki` | Skip wiki ingest and wiki embedding |
| `--wiki-model NAME` | Model for wiki ingest (default: `WIKI_MODEL` if set in the shell, else `anthropic/claude-sonnet-5`) |
| `--schema-from-wiki` | Synthesize the schema from wiki pages instead of the raw documents |

Chunk tagging has two vocabularies, `grain` and `manufacturing`. In this build, a vertical slug containing
`machin`, `manufact`, `equip` or `industrial` is tagged with the manufacturing one; every
other market gets the grain one.

> **Tip:** the schema is synthesized from what is in `inputs/`; the knowledge library also
> includes every page in `wiki/` unless you pass `--skip-wiki`. For a *machinery*
> marketplace, keep only machinery documents in `inputs/`; move others aside.

Then hand the schema to Cosolvent — or just run the cross-repo command from the Cosolvent
side, which calls this script for you. It runs the same build without `--keep-outputs` or
`--skip-wiki`, so the warning above applies:
```bash
cd ../Cosolvent && make build-from-docs
```

---

## 4. Manual / step-by-step tools

If you'd rather run each stage yourself:

```bash
cd CommonContext

# Convert documents → Markdown (batch over inputs/, or a single file)
.venv/bin/python convert_pdf.py                       # batch-convert all pending PDF/HTML/CSV/XLSX
.venv/bin/python convert_pdf.py inputs/file.pdf       # single file (add --full for OCR)
.venv/bin/python convert_url.py https://example.com/page    # see the known issue below
.venv/bin/python convert_tabular.py inputs/data.csv

# Analyze a doc for schema additions (proposal for human review → analyses/)
.venv/bin/python schema_analyzer.py outputs/document.md --schema schemas/<schema-file>.yaml

# Embed a doc into chunks (knowledge library)  [needs OPENROUTER_API_KEY]
# <tag-vertical> is grain or manufacturing
.venv/bin/python chunk_and_embed.py outputs/document.md schemas/<schema-file>.yaml <tag-vertical>

# Export embedded chunks to Cosolvent's ingestion format; <market-slug> is your marketplace's slug
# (the glob picks up every *_processed.jsonl in outputs/, including any committed ones)
.venv/bin/python export_references.py outputs/*_processed.jsonl --vertical <market-slug> -o refs.jsonl

# Wiki: fold in a document, check health, compile the generation contract
.venv/bin/python wiki_ingest.py outputs/document.md          # add --dry-run to preview (still calls the model)
.venv/bin/python wiki_lint.py --structural                   # no LLM
.venv/bin/python wiki_compile.py --vertical <market-slug>     # → outputs/generation_contract.json
```

> **Known issue:** conversion of web pages currently drops all Markdown structure (headings,
> lists, links, tables), and `--no-links` fails with an error. Until this is fixed, save the
> page as `.html` into `inputs/` and convert that file.

> `schema_analyzer.py` produces *proposals* (`proposed_additions` / `proposed_refinements`)
> for a human to merge into a `schemas/*.yaml`. `build_from_inputs.py` instead synthesizes
> a **complete, ready-to-use** schema in one shot (prompt: `prompts/schema_synthesis.md`).

The generation contract is a separate manual step. ClientSynth has a loader for it, but its
application does not currently call it. See the [README](README.md#generation-contract).
`make help` lists Make targets for most of these tools.

---

## 5. Loading the knowledge library into Cosolvent

The knowledge export (`generated_refs.jsonl`) is loaded into Cosolvent's running database.

> **Check the file first:** make sure `generated_refs.jsonl` was written by your build. The
> repo ships a CNC machining export, and a skipped or failed embed step leaves the existing
> file in place (a partial failure only prints a warning). `--vertical` below does not
> override the vertical already stamped on each record.

```bash
# from the folder that holds both repos; the ../../ below is relative to Cosolvent/backend
cd Cosolvent/backend
POSTGRES_DSN='postgresql+asyncpg://postgres:postgres@localhost:15432/cosolvent' \
    .venv/bin/python -m cli load-references \
    ../../CommonContext/generated_refs.jsonl --vertical <market-slug>
```
This requires the Cosolvent stack to be running (`make up`). After loading, the
marketplace's Q&A / Knowledge Query endpoint can answer from these documents.
`make load-references`, run in CommonContext, does the same step.

> **Connection gotcha:** the CLI runs from `Cosolvent/backend/` and does **not**
> auto-load `Cosolvent/.env`, so it falls back to port **5432**. The Docker stack
> publishes Postgres on **15432**, so if you have any local Postgres on 5432 the CLI
> will silently hit the wrong server (symptom: `InvalidCatalogNameError: database
> "cosolvent" does not exist`). Pass `POSTGRES_DSN=...localhost:15432/cosolvent`
> explicitly (as above), or `export` it / source the repo-root `.env` first.

---

## 6. The big picture

```
inputs/*  (PDF, HTML, CSV, XLSX: you curate — the source of truth)
   │  convert
   ▼
outputs/*.md
   ├─ wiki ingest ─► wiki/  (persists between builds)
   ├─ synthesize ─► schemas/generated_schema.yaml ─► (Cosolvent configgen) ─► marketplace.yaml ─► APIs
   └─ embed ──────► generated_refs.jsonl ───────────► (Cosolvent load-references) ─► reference_library ─► Q&A
                    (includes the wiki/ pages)

wiki/ ─ wiki_compile.py (manual) ─► outputs/generation_contract.json
```

- Curate documents in `inputs/`.
- `build_from_inputs.py` (or `make build-from-docs` from Cosolvent) generates the schema
  and knowledge library (mind the warning in section 3).
- Cosolvent turns the schema into a running marketplace and ingests the knowledge library.

For standing up and running the marketplace itself, see **`../Cosolvent/HOW-TO-USE.md`**.
