# Fable Book Writer

A Google Colab notebook that helps you write a book with a team of AI agents, from the initial idea and outline to editorial reviews, manuscript continuation, and export.

[Open the notebook in Google Colab](https://colab.research.google.com/github/aithec77/fable-book-writer/blob/main/fable_book_writer.ipynb)

Main file: [`fable_book_writer.ipynb`](fable_book_writer.ipynb). The notebook interface and guidance are mostly in Ukrainian. The book's language is configured separately, with Russian, Ukrainian, and English among the available options.

## Features

| Feature | What it does |
| --- | --- |
| Book configuration | Set the idea, genre, audience, language, point of view, tense, structure, chapter count, and length. |
| Author style analysis | Describe the author's voice from uploaded samples; use style presets and custom instructions. |
| Story bible | Create characters, world rules, a glossary, and a planned ending. |
| Planning | Build a chapter outline, have an editor review it, and optionally break chapters into scenes. |
| Chapter writing | Generate chapters sequentially using the outline, book memory, and the end of the preceding text. |
| Checks without AI | Flag length deviations, cliches, repetition, and repetitive sentence openings. |
| Editorial agents | Review continuity, style and language, and story and pacing in parallel; optionally add a blind reader and custom critics. |
| Revision | Revise chapters based on feedback within a configured number of rounds, score versions, and select the best one. |
| Book memory | Store chapter summaries, facts, character states, and open plot threads. |
| Manuscript continuation | Import an existing manuscript, propose chapter boundaries, analyze its style, and plan a continuation. Supported inputs: DOCX, FB2, EPUB, TXT, MD, PDF, and ZIP. |
| Recovery | Save progress in project files; with Google Drive, resume after a Colab runtime restart. |
| Costs and models | Assign models to agent groups, compare estimated costs, log token usage, and apply an estimated-budget guard. |
| Export | Assemble Markdown, DOCX, EPUB, and TXT files, a quality report, and a project ZIP; optionally generate a blurb, logline, keywords, and a book audit. |
| Manual controls | View chapters and reviews, revise or rewrite a chapter, and change the remaining outline. |

For the main classes and methods, see the [function reference](docs/functions.md).

## Quick start in Google Colab

1. Open [Google Colab](https://colab.research.google.com/), choose **Open notebook > GitHub**, and paste this repository's URL. Alternatively, download the `.ipynb` file and open it through the **Upload** tab.
2. In the **Secrets** panel, create an `ANTHROPIC_API_KEY` secret and grant the notebook access. The notebook can also read the key from an environment variable or request it through a hidden-input prompt.
3. Run cells **1**, **2**, **3**, and **4**. Configure the book's idea, language, length, models, and budget. Connect Google Drive to preserve your project between sessions.
4. Run **4b** for a preliminary budget estimate. If needed, upload materials, styles, and custom prompts in **5**.
5. Run **6 - Stage 1**. Read `plan/outline.md` and edit `plan/outline.json` if needed.
6. Run **7 - Stage 2** to write chapters. Use `CHAPTERS_PER_RUN` to pause after a chosen number of chapters for reading.
7. Run **8 - Stage 3**, choose the output formats, and download the book or project ZIP.

To continue an existing book, choose a new `PROJECT_NAME` and use **5b** after the initial setup: upload the manuscript and specify the total chapter count. First set `CHECK_SPLIT_ONLY=True` to preview chapter boundaries without API calls. Then set it back to `False` to import the manuscript and plan through the API. A manuscript cannot be imported into a project that already has an outline for a new book.

After a session disconnects, run **1**, **2**, and **4**, then the **Resume** cell and select your saved project. Recovery depends on the project files being preserved between sessions, for example on Google Drive.

## Settings

| Parameters | Purpose |
| --- | --- |
| `PROJECT_NAME`, `BOOK_TITLE`, `AUTHOR_NAME` | Project name, book title, and author name. |
| `IDEA`, `IDEA_TEXT`, `EXTRA_INSTRUCTIONS` | Book concept and additional instructions; a nonempty `IDEA_TEXT` overrides `IDEA`. |
| `LANGUAGE`, `GENRE`, `AUDIENCE`, `POV`, `TENSE`, `STRUCTURE` | Language and narrative settings. |
| `NUM_CHAPTERS`, `WORDS_PER_CHAPTER` | Planned chapter count and target length per chapter. |
| `STYLE_PRESET`, `BANNED_PHRASES`, `CHAPTER_NOTES` | Style, phrases to avoid, and chapter-specific instructions. |
| `MODEL_PLAN`, `MODEL_WRITING`, `MODEL_PLANNING`, `MODEL_REVIEW`, `MODEL_MEMORY` | Overall model plan and overrides for individual agent groups. |
| `MAX_REVISION_ROUNDS`, `ACCEPT_THRESHOLD` | Revision round limit and acceptance score threshold. |
| `MAX_BUDGET_USD`, `BUDGET_GUARD` | Estimated budget and a guard based on projected costs. |
| `SCENE_PLAN`, `OUTLINE_REVIEW`, `POLISH_PASS`, `TYPOGRAPHY` | Scene planning, outline review, optional polishing, and typography. |
| `CRITIC_CONTINUITY`, `CRITIC_STYLE`, `CRITIC_STORY`, `CRITIC_BLIND_READER` | Enable or disable individual critics. |
| `CHAPTERS_PER_RUN`, `TAIL_WORDS`, `CACHE_TTL` | Chapter batch size, preceding-text context length, and cache duration. |

## Dependencies and data

Cell **1** installs `anthropic`, `python-docx`, `ebooklib`, `pypdf`, and `PyYAML`. They are also listed in [`requirements.txt`](requirements.txt). Google Colab provides the notebook environment, file upload tools, Secrets, and Drive integration.

Generation requires internet access, an Anthropic API key, and access to the selected models. Requests send the external API the book concept, samples and materials included in the context, and generated text. With Google Drive enabled, project files are saved in your chosen Drive folder.

This repository contains the notebook and documentation. Books, uploaded manuscripts, and user project files are not included in the publication.

## Limitations and validation

- Model identifiers, prices, and API beta parameters come from the original notebook. Check their availability and compatibility with the installed SDK before generating text; an entry in the list does not guarantee access to that model. Model assignments can be changed in cell **3**; the estimated-price table is in cell **4**.
- The budget guard uses token estimates and the configured price table. It is not a hard provider billing limit. An interrupted request may incur charges even without a completed response or a full entry in the local log.
- PDF import extracts text; there is no built-in OCR for scanned pages. Review the proposed chapter boundaries before continuing a manuscript.
- Editorial agent scores support revision but still require author review, especially for factual accuracy, consistency, and final proofreading.
- Before publication, the notebook's JSON structure and all 13 code cells were checked for syntax, accounting for the Colab installation command. No saved execution outputs were present. Paid API generation and export in Colab were not run.

No reuse license has been specified for this repository yet.
