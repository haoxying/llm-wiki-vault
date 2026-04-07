# LLM Wiki

A personal knowledge base where the LLM writes and maintains everything — you curate sources, ask questions, and think. Built for **VS Code + GitHub Copilot + Obsidian**.

> Pattern credit: [Karpathy, "LLM Wiki" (2026)](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f)

---

## What this is

Most people's experience with LLMs and documents is RAG: upload files, the LLM retrieves chunks at query time, generates an answer. Nothing accumulates. Ask a subtle question that requires synthesizing five documents, and the LLM re-derives it from scratch every time.

This is different. Instead of retrieving from raw sources at query time, the LLM **incrementally builds and maintains a persistent wiki** — a structured, interlinked collection of markdown files. When you add a new source, the LLM reads it, extracts key information, and integrates it into the existing wiki — updating entity pages, revising concept summaries, flagging contradictions, strengthening the evolving synthesis. The knowledge is compiled once and kept current.

**Obsidian** is your reader — you browse the wiki, follow links, use graph view to see connections. **VS Code + GitHub Copilot** is your writer — it does all the summarizing, cross-referencing, and bookkeeping. This vault is the shared workspace between them.

---

## Quick start

### 1. Clone or copy this vault

Place it wherever you keep projects. The folder is both a VS Code workspace and an Obsidian vault.

```
llm-wiki/              ← this is your vault root
├── .github/
│   ├── copilot-instructions.md
│   └── prompts/
├── raw/
│   ├── articles/
│   ├── books/
│   └── transcripts/
├── wiki/
│   ├── entities/
│   ├── concepts/
│   ├── sources/
│   ├── analyses/
│   ├── manifest.md
│   ├── index.md
│   └── log.md
├── templates/
├── .gitignore
└── README.md          ← you are here
```

### 2. Open in Obsidian

Open Obsidian → **"Open folder as vault"** → select the **vault root** (`llm-wiki/`). This is the directory that contains `raw/`, `wiki/`, `templates/`, and `.github/`. Obsidian will create its `.obsidian/` config directory inside it.

You'll see the entire structure — raw sources, wiki pages, templates — all in one vault. The wiki pages are the ones you'll browse most; the raw sources are reference material.

### 3. Open in VS Code (side by side)

Open VS Code → **File → Open Folder** → select the **same vault root** (`llm-wiki/`). Copilot automatically picks up `.github/copilot-instructions.md` as workspace context, and the prompt files in `.github/prompts/` become available as slash commands.

**Recommended layout:** Obsidian on one side of your screen, VS Code on the other. The LLM makes edits in VS Code; you browse the results in real time in Obsidian.

### 4. Install Obsidian plugins

Open Obsidian Settings → Community plugins → Browse, and install:

| Plugin | Why | Required? |
|--------|-----|-----------|
| **Dataview** | Query wiki pages by frontmatter (tags, status, confidence). The wiki's YAML frontmatter is designed for Dataview. | Recommended |
| **Templater** | Use the templates in `templates/` to manually create new pages with pre-filled structure. | Recommended |
| **Obsidian Web Clipper** | Browser extension that converts web articles to markdown. Clips go into `raw/articles/`. | Recommended |

Also configure these Obsidian settings:

- **Files and links → New link format:** Set to **"Shortest path when possible"**. This lets wikilinks like `[[Scaling Laws]]` resolve without typing the full `wiki/concepts/Scaling Laws` path.
- **Files and links → Use [[Wikilinks]]:** Make sure this is **ON** (it's the default). The wiki uses wikilink syntax, not markdown links.
- **Files and links → Attachment folder path:** Set to `raw/assets/` so downloaded images land in the right place.
- **Hotkeys → "Download attachments for current file":** Bind to a hotkey (e.g., `Ctrl+Shift+D`). After clipping an article, hit this to download all images locally.

### 5. Initialize git

The wiki is just markdown files — git gives you version history for free.

```bash
cd llm-wiki
git init
git add .
git commit -m "Initial wiki scaffold"
```

### 6. Add your first source

Drop a markdown file (article, notes, whatever) into `raw/articles/` or create a topic folder like `raw/my-research/`. Then open VS Code chat and type:

```
/status
```

Copilot will scan `raw/`, create the manifest, and show you what's ready to process. Then:

```
/ingest raw/articles/my-first-article.md
```

Copilot reads the source, discusses key takeaways with you, creates wiki pages, and updates all the bookkeeping files. Open Obsidian and watch the pages appear.

---

## How it works

### The three layers

**Raw sources** (`raw/`) — Your curated collection of source documents. Articles, papers, book chapters, transcripts. These are immutable — the LLM reads from them but never modifies them. Organize them however you like: fixed folders (`articles/`, `books/`, `transcripts/`) for common types, plus any topic folders you create. Nesting is supported to any depth.

**The wiki** (`wiki/`) — LLM-generated markdown files. Summaries, entity pages, concept pages, comparisons, analyses. The LLM owns this layer entirely. It creates pages, updates them when new sources arrive, maintains cross-references, and keeps everything consistent. You read it; the LLM writes it.

**The schema** (`.github/copilot-instructions.md`) — The document that tells Copilot how the wiki is structured, what conventions to follow, and what workflows to execute. This is what makes Copilot a disciplined wiki maintainer rather than a generic chatbot. You and Copilot co-evolve this file over time.

### The four operations

| Command | What it does |
|---------|-------------|
| `/ingest {file}` | Process a single raw source into the wiki. Creates a source summary, updates entity/concept pages, maintains manifest/index/log. Interactive — discusses takeaways before writing. |
| `/process-folder {folder}` | Batch-process a folder. Three modes: **A** (reprocess all), **B** (unprocessed only — the default), **C** (connect new files to existing pages without full summaries). |
| `/lint` | Health-check the wiki. Finds orphan pages, dead links, contradictions, stale content, frontmatter issues, and suggests improvements. |
| `/status` | Dashboard view. Shows processing state across all folders, wiki stats, and suggests next actions. |

### The manifest

`wiki/manifest.md` tracks which raw files have been processed. Each folder in `raw/` gets a section with a table showing file-by-file status. This is how Copilot knows what's new when you say "process unprocessed files."

### The index and log

`wiki/index.md` is a catalog of every wiki page — Copilot reads it first when answering questions to find relevant pages. `wiki/log.md` is a chronological record of every operation (ingests, queries, lints). Together they give both you and Copilot a map of the wiki's state.

---

## Folder structure in detail

### `raw/` — your sources (read-only)

```
raw/
├── articles/           # fixed: web clips via Obsidian Web Clipper
├── books/              # fixed: chapter-level reading notes
├── transcripts/        # fixed: meeting notes, podcasts
├── {your-topic}/       # any name, any nesting depth
│   ├── {sub-topic}/
│   │   └── source.md
│   └── source.md
└── assets/             # shared downloaded images
```

Create topic folders freely. Examples: `raw/trip-planning/japan/`, `raw/research/ml/transformers/`, `raw/career/interview-prep/`. Copilot adapts — it uses the full path in the manifest.

### `wiki/` — the compiled knowledge (Copilot writes this)

```
wiki/
├── entities/           # people, organizations, systems, tools
├── concepts/           # ideas, frameworks, methodologies
├── sources/            # one summary per ingested source
├── analyses/           # filed query results and syntheses
├── manifest.md         # processing state tracker
├── index.md            # master catalog
└── log.md              # chronological operation record
```

Every page has YAML frontmatter that Dataview can query:

```yaml
---
title: "Page Title"
type: entity | concept | source | analysis
aliases: ["Alt Name", "Abbreviation"]
tags: [topic/something, type/article]
created: 2026-04-07
updated: 2026-04-07
sources: ["[[raw/folder/file]]"]
confidence: high | medium | low | contested
status: stub | draft | mature
---
```

### `.github/` — the schema and commands

```
.github/
├── copilot-instructions.md     # always-on schema (Copilot reads automatically)
└── prompts/
    ├── ingest.prompt.md        # /ingest slash command
    ├── process-folder.prompt.md # /process-folder slash command
    ├── lint.prompt.md          # /lint slash command
    └── status.prompt.md        # /status slash command
```

### `templates/` — Obsidian page templates

For manual page creation in Obsidian via Templater. Three templates matching the wiki's page types:

- `source-summary.md` — when you want to hand-write a source summary
- `entity-page.md` — for people, organizations, systems
- `concept-page.md` — for ideas, frameworks, methods

These produce the same structure as Copilot's automated output, so manual and automated pages are consistent.

---

## Workflows

### Daily use: "I found an interesting article"

1. Use **Obsidian Web Clipper** to clip it into `raw/articles/`.
2. In Obsidian, open the clipped file and hit your "download attachments" hotkey to save images locally.
3. In VS Code chat: `/ingest raw/articles/clipped-article.md`
4. Copilot discusses takeaways → you confirm → pages appear in Obsidian.

### Deep dive: "I'm researching a topic over weeks"

1. Create a folder: `raw/my-research-topic/`
2. Collect sources over time — papers, articles, notes.
3. Periodically: `/process-folder raw/my-research-topic/` (Mode B processes only new files).
4. Ask questions: "What does the wiki say about X vs Y?" Copilot synthesizes from wiki pages.
5. Good answers get filed: `/ingest` the answer as `wiki/analyses/x-vs-y.md`.
6. Run `/lint` every 10-15 sources to keep the wiki healthy.

### Reading a book

1. Create a folder: `raw/books/book-name/`
2. After each chapter, add notes: `raw/books/book-name/ch01.md`, `ch02.md`, ...
3. `/process-folder raw/books/book-name/` after a few chapters to build out character/concept/theme pages.
4. By the end of the book, you have a rich companion wiki.

### Maintenance: "Is the wiki healthy?"

1. `/status` — see what's processed, what isn't, and basic stats.
2. `/lint` — find orphans, dead links, contradictions, stubs ready for promotion.
3. Fix issues Copilot flags, or ask it to fix them.

---

## Useful Dataview queries

Paste these into any Obsidian note to create live-updating tables.

**All stubs (pages needing more content):**
```dataview
TABLE type, tags
FROM "wiki"
WHERE status = "stub"
SORT created DESC
```

**Recently updated pages:**
```dataview
TABLE type, status, confidence
FROM "wiki"
WHERE type != "index" AND type != "log" AND type != "manifest"
SORT updated DESC
LIMIT 10
```

**All pages for a specific topic:**
```dataview
TABLE status, confidence, updated
FROM "wiki"
WHERE contains(tags, "topic/your-topic")
SORT updated DESC
```

**All sources from a specific folder:**
```dataview
TABLE confidence, updated
FROM "wiki/sources"
WHERE contains(sources, "raw/your-folder")
SORT updated DESC
```

**Contested claims (potential contradictions):**
```dataview
LIST
FROM "wiki"
WHERE confidence = "contested"
```

---

## Tags

Tags use a hierarchical `prefix/value` format. Start with these structural prefixes and extend as your wiki grows:

| Prefix | Purpose | Examples |
|--------|---------|---------|
| `topic/` | Subject area (mirrors your raw/ themes) | `topic/machine-learning`, `topic/cooking` |
| `type/` | Source type | `type/article`, `type/paper`, `type/book` |
| `person/` | Notable people | `person/karpathy` |
| `org/` | Organizations | `org/openai` |
| `meta/` | About the wiki itself | `meta/workflow`, `meta/schema` |

Domain-specific prefixes emerge naturally. A cooking wiki might grow `cuisine/` and `technique/`. A research wiki might grow `method/` and `theory/`. Copilot suggests new tags during ingest and consolidates near-duplicates during lint.

---

## Customizing the schema

The schema (`.github/copilot-instructions.md`) is a living document. After your first 5-10 sources, review it with Copilot and adjust:

- **Page structure** — Maybe your domain needs different sections than the default Key Points / Details / Connections / Open Questions.
- **Tag taxonomy** — Add domain-specific prefixes that keep emerging.
- **Frontmatter fields** — Add custom fields your Dataview queries need.
- **Processing modes** — Maybe you want a Mode D that does something specific to your workflow.

To review: ask Copilot "Let's review the schema based on how the wiki has been going. What should we change?"

---

## Troubleshooting

### Wikilinks show up as unresolved (greyed out or "no file found")

The most common cause: **the filename doesn't match the wikilink text.** The schema enforces that filenames use the human-readable title with spaces, not slugified names. So:

| If the link says | The file must be named | NOT |
|------------------|----------------------|-----|
| `[[Scaling Laws]]` | `Scaling Laws.md` | `scaling-laws.md` |
| `[[DDIA Ch01 Summary]]` | `DDIA Ch01 Summary.md` | `ddia-ch01-summary.md` |

If Copilot created a slugified filename, rename it in VS Code (or Obsidian — it will update backlinks automatically if you use Obsidian's rename). Then run `/lint` to catch any remaining mismatches.

Also check: **Obsidian → Settings → Files and links → New link format** should be set to "Shortest path when possible" so links resolve across folders.

### Copilot doesn't know about the wiki schema

Make sure `.github/copilot-instructions.md` exists in the vault root. Copilot reads it automatically when the folder is open as a VS Code workspace. If you opened a subfolder instead of the root, Copilot won't see it.

### Slash commands not showing up

The prompt files need to be in `.github/prompts/` with the `.prompt.md` extension. Check that VS Code has the workspace open at the vault root. You may need to reload the window after adding new prompt files.

---

## Tips

- **Obsidian's graph view** is the best way to see the shape of your wiki — what's connected, what's a hub, what's orphaned. Open it regularly.
- **The wiki is a git repo.** Commit after each batch of ingests. You get version history, branching, and the ability to revert if an ingest goes wrong.
- **File good query answers back into the wiki.** When you ask Copilot a question and get a great synthesis, tell it to save it as an analysis page. Your explorations compound.
- **The LLM doesn't get bored.** The tedious part of maintaining a knowledge base — updating cross-references, keeping summaries current, flagging contradictions — is exactly what LLMs are good at. Let it do the grunt work.
- **Start small.** One folder, 3-5 sources, one lint pass. Get a feel for the rhythm before scaling up.

---

## Files in this vault

| File | Purpose | Who writes it |
|------|---------|--------------|
| `README.md` | This guide | You |
| `.github/copilot-instructions.md` | Wiki schema — conventions, workflows, rules | You + Copilot |
| `.github/prompts/ingest.prompt.md` | `/ingest` slash command | You (template) |
| `.github/prompts/process-folder.prompt.md` | `/process-folder` slash command | You (template) |
| `.github/prompts/lint.prompt.md` | `/lint` slash command | You (template) |
| `.github/prompts/status.prompt.md` | `/status` slash command | You (template) |
| `wiki/manifest.md` | Processing state tracker | Copilot |
| `wiki/index.md` | Master catalog of all wiki pages | Copilot |
| `wiki/log.md` | Chronological operation record | Copilot |
| `templates/source-summary.md` | Obsidian template for source pages | You (template) |
| `templates/entity-page.md` | Obsidian template for entity pages | You (template) |
| `templates/concept-page.md` | Obsidian template for concept pages | You (template) |
| `.gitignore` | Excludes Obsidian config from git | You |
