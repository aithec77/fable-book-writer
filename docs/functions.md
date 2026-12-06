# Function Reference

The engine is defined in notebook cell **4**. Its main class is `BookEngine`; the usual entry point is `book = open_book()`. Run the examples in the same session after setting up the API key, storage, and book settings. Planning, writing, and editorial agents make paid API calls.

## Opening a Project

| Function | Parameters | Purpose |
| --- | --- | --- |
| `open_book` | `settings=None, root=None, client=None, project=None, resume=False, rebuild=False` | Create or open a project. Use `resume=True` to load its saved settings. |
| `list_projects` | `root=None` | Display the projects in the storage root and return a list of their names. |

```python
book = open_book()  # settings from cell 3
book.status()
print(book.next_step())
```

## Planning and Writing

| Method | Parameters | Purpose |
| --- | --- | --- |
| `book.plan` | `force=False` | Prepare the style guide, memory for imported chapters, story bible, and outline. |
| `book.build_style_guide` | `force=False` | Build the style guide; `force=True` rebuilds it. |
| `book.write` | `chapters=None, outage_retries=3, outage_wait=300` | Write unfinished chapters, optionally restricted to a list of chapter numbers. Includes retries after failures. |
| `book.resume` | `continue_after_plan=False, assemble=True` | Continue preparation or writing from saved state; assemble the book when finished. |
| `book.rewrite_chapter` | `n, instruction="", mode="revise"` | Revise a chapter according to an instruction; use `mode="rewrite"` to write it again from scratch. |
| `book.replan_from` | `n, instruction` | Change the outline starting from the selected chapter. |

```python
book.plan()
# Read plan/outline.md before writing.
book.write(chapters=[1])
book.rewrite_chapter(1, "Strengthen the conflict in the final scene", mode="revise")
```

Drafts, reviews, scene plans, and memory are stored separately. Limiting the number of revisions does not guarantee that the acceptance threshold will be reached: the engine selects the best available version. With `MAX_REVISION_ROUNDS=0`, chapters are saved without review.

## Importing a Manuscript

```python
book.import_manuscript(
    count,
    count_means="total",
    split="auto",
    pattern="",
    finish_last=False,
    new_chapter_words=0,
    notes="",
    genre="",
    audience="",
    check_only=False,
)
```

First upload the manuscript through cell **5b** into the project's `inputs/manuscript/` directory.

| Parameter | Meaning |
| --- | --- |
| `count` | The final chapter count or the number to add, depending on `count_means`. |
| `count_means` | `"total"` means the total number of chapters; `"new"` means the number to add. |
| `split` | `"auto"`, `"by heading pattern"`, `"by length"`, or `"one file = one chapter"`. The internal equivalents of the last three are `"pattern"`, `"length"`, and `"files"`. |
| `pattern` | A regular expression for a custom heading pattern. |
| `finish_last` | Finish the last imported chapter first. |
| `new_chapter_words` | Target length of new chapters; `0` uses the average length of the author's chapters as a guide. |
| `notes`, `genre`, `audience` | Instructions for the continuation, genre, and target audience. |
| `check_only` | Preview the chapter split without making API calls. |

Supported formats are DOCX, FB2, EPUB, TXT, MD, and PDF. For ZIP archives, the first supported file is read; multiple separate files are processed in alphabetical order. PDFs need a text layer: OCR is not included. Automatic splitting looks for chapter headings and numbers, falling back to text length.

Import normalizes line breaks and paragraphs. Once writing the continuation has begun, the imported manuscript cannot be replaced: use a new project or work with the current outline.

## Status and Costs

| Method | Parameters | Purpose |
| --- | --- | --- |
| `book.next_step` | — | Return the next step as a string. |
| `book.status` | — | Display chapter status and costs. |
| `book.budget_plan` | `target=None, budget=None, calibrate_from=None, plans=None` | Compare model plans and estimated budgets. |
| `book.estimate` | — | Display a forecast for the current model plan. |
| `book.cost_report` | — | Display costs by agent, model, and chapter. |

Forecasts use the built-in pricing table and logs of received responses. These are application estimates; check actual charges with the API provider.

## Assembly and Download

| Method | Parameters | Purpose |
| --- | --- | --- |
| `book.assemble` | `formats=("md", "docx", "epub", "txt"), with_blurb=True, with_audit=False` | Assemble the selected formats and a quality report. The blurb and book audit require API calls. |
| `book.download` | — | Create a project ZIP and offer it for download in Colab. |

```python
book.assemble(formats=["md", "docx", "epub", "txt"], with_blurb=False, with_audit=False)
book.download()
```

The project ZIP includes user input files, chapters, prompts, and logs. Review its contents before sharing it with others.

## Project Files

By default, projects are saved on Google Drive under `FableBooks/<project_name>/`. Some files are created only when the corresponding feature is used.

```text
FableBooks/<project_name>/
├── config.json
├── state.json
├── prompt_pack_template.md
├── inputs/
│   ├── prompts/
│   ├── styles/
│   ├── samples/
│   ├── materials/
│   └── manuscript/
├── plan/
│   ├── style_guide.md
│   ├── style_profile.md
│   ├── bible.json
│   ├── bible.md
│   ├── outline_v1.json
│   ├── outline_review.json
│   ├── outline.json
│   ├── outline.md
│   ├── author_chapter_NN.md
│   ├── manuscript_front_matter.md
│   └── scenes/chNN.json
├── chapters/chNN.md
├── drafts/
│   ├── chNN_vV.md
│   ├── chNN_vV.partial.md
│   └── chNN_polish.partial.md
├── reviews/
│   ├── chNN_vV.json
│   └── chNN_vV_<critic>.json
├── memory/
│   ├── summaries.json
│   └── ledger.json
├── logs/
│   ├── calls.jsonl
│   └── run.log
├── export/
│   ├── <book>.md
│   ├── <book>.txt
│   ├── <book>.docx
│   ├── <book>.epub
│   ├── blurb.md
│   ├── book_audit.md
│   ├── quality_report.md
│   └── <project_name>_project.zip
└── archive/
```

This working directory is not included in the published repository. The original notebook is published unchanged; this reference describes its code and does not replace API compatibility checks in the environment where you run it.
