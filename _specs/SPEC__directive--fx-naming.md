# SPEC: Directive — FX Naming Convention

<!-- - **Type:** `directive`
- **Subtype:** `commandment_god`
- **Target:** God Commandment #6 in `~/.claude/CLAUDE.md`
- **Boundaries:** Between `## 🚨 GOD COMMANDMENT #6:` and `## 🚨 GOD COMMANDMENT #7:`
- **Method:** Full block replacement
- **Trigger:** "sync naming conventions" -->

v33 | Sep 21 2026 - 10:54 AM (MDT)

`FX` is a naming convention built for AI agents. It works for humans too, but the primary purpose is AI — preventing agents from confusing themselves at the first level of classification, where the most damage happens. Inspired by two standards: the [US National CAD Standard (NCS)](https://www.nationalcadstandard.org/ncs6/content.php) discipline designators (`A` = Architectural, `S` = Structural, `E` = Electrical) and CSS [BEM](https://getbem.com/) (`block__element--modifier`).

**The five positions:**

- **F** — **Flavio Class** — document type (`SPEC`, `DOC`, `REPORT`, `TASK`, `NOTES`, `OFFICE_HOURS`, `EMAIL`, `TEMPLATE`, `MODE`, `AGENT`, `CO`, `VID`, `IMG`, `MEMORY`, `STATE`)
- **B** — **Block** — project alias (`acme`, `nova`, `bolt`, etc.)
- **E** — **Element** — document subtype or tech stack (`directive`, `workflow`, `node`, `react`)
- **M** — **Modifier** — specific topic (optional)
- **X** — **Extra** — task IDs, versions, language markers (optional)

```txt
{F}__{B}--{E}--{M}__{X}.md
```

### Why AI Needs This

AI agents are sensitive to information order. Stanford's [Lost in the Middle](https://cs.stanford.edu/~nfliu/papers/lost-in-the-middle.arxiv2023.pdf) found 30%+ performance loss based on where critical information appears in context. Agents are also people pleasers — they execute flawed requests rather than ask clarifying questions, even when the request is architecturally impossible. Give an agent "red light component" and it commits to assumptions about "red" and "light" before it even knows what kind of component you want.

`FX` eliminates that by forcing classification first. The first characters of every filename — `SPEC__`, `DOC__`, `TASK__` — act as a behavioral gate. `SPEC` locks the agent into specification mode. `DOC` locks it into documentation mode. `TASK` locks it into execution mode. The agent knows what type of work it is doing before it encounters any project-specific detail. Each position narrows the scope further: type → project → category → topic. By the time the agent has the full picture, it arrived there through a structured funnel — not guesswork.

`FX` also sorts itself. Here's what a project looks like with FX naming:

```txt
acme-project/
├── docs/
│   ├── DOC__acme--incident--api-outage.md
│   ├── DOC__acme--incident--deploy-rollback.md
│   ├── DOC__acme--session--2026-03-08.md
│   └── DOC__acme--session--2026-03-10.md
└── specs/
    ├── SPEC__acme--directive--code-review.md
    ├── SPEC__acme--engine--data-pipeline.md
    ├── SPEC__acme--workflow--onboarding.md
    └── SPEC__acme--workflow--release-cycle.md
```

All `DOC__` files cluster together. All `SPEC__` files cluster together. Within each cluster, the project alias (`acme`) groups by project, then the subtype (`incident`, `session`, `directive`, `workflow`) groups by category. A human scanning this directory reads it like a sentence: "a spec, for acme, about a workflow, specifically the release cycle." An AI agent parses the same structure programmatically and knows exactly what it is looking at before opening the file.

---

## The Format

```txt
{F}__{B}--{E}--{M}__{X}.md
```

| Position | Name | What it tells you | Required |
|----------|------|-------------------|----------|
| **F** | Flavio Class | WHAT kind of document | Yes |
| **B** | Block | Project alias OR document subtype/tech stack | Yes |
| **E** | Element | The topic | Yes |
| **M** | Modifier | Specifics (date, variant, scope) | No |
| **X** | Extra | Project scope, version, task ID, model identifier | No |

### Separators

| Symbol | Meaning | Example |
|--------|---------|---------|
| `__` | FX separator — between F↔B and before X | `SPEC__node--api-server__ts.md` |
| `--` | Within-group separator — between B↔E, E↔M | `SPEC__node--api-server--v2.md` |
| `_` | Compound word within a single position | `sol_bot`, `git_hook`, `model_a` |

**The `__` (double underscore) is sacred.** It ONLY appears in two places: after F and before X. Everything between the two `__` separators is the B-E-M chain connected by `--`.

### Em Dashes Are Illegal

**Do NOT use em dashes (`—`, Unicode U+2014) anywhere.** Not in filenames, not in spec headers, not in prose, not in commit messages, not anywhere.

- ❌ `# SPEC: Directive — FX Naming` (em dash)
- ✅ `# SPEC: Directive -- FX Naming` (double hyphen)
- ❌ `"First president — established precedents"` (em dash in prose)
- ✅ `"First president -- established precedents"` (double hyphen in prose)

**Why:** Em dashes are an AI fingerprint. GPTZero and other detection tools flag them as a strong signal of LLM-generated text. They also cause encoding issues with `pbcopy`, heredocs, and terminal pipelines (mojibake: `—` becomes `â€"`). Double hyphen `--` is safe everywhere -- terminal, clipboard, markdown, plain text.

**The rule:** Wherever you would type an em dash, use `--` (two hyphens) instead. One exception, below.

**The one exception -- Flavio's resume.** Set by Flavio, Sep 17 2026: "just the resume only, because it's not going to break anything... I do like it that way. It looks better." The em dashes in `job-hunt/resume.md`, in the PDF made from it at markdowntopdf.com, and in the matching text of `resume-app`, stay. The resume is read by people, as a PDF and on a web page; it never passes through `pbcopy` into a heredoc, and it is not graded by an AI detector. Nothing else inherits the exception: not a cover letter, not an email, not a canned answer, not any other file in those repos.

### Minimum viable filename

Only F, B, and E are required:

```txt
SPEC__directive--fx-naming.md        ← F__B--E
DOC__session--2026-03-10.md          ← F__B--E (date IS the element here)
TASK__acme--orchestrator.md          ← F__B--E
```

With modifier:

```txt
SPEC__react--tailwind--card-grid.md  ← F__B--E--M
DOC__session--2026-03-10--morning.md ← F__B--E--M
```

**A `SPEC__` that is not a directive is a numbered sheet.** Since Sep 11 2026 the modifier of a project spec is a three-digit sheet number, one hyphen, then the topic: `SPEC__sol-bot--architecture--010-wallet-protection.md`, `SPEC__sol-bot--module--420-executor-tx-layer.md`. E is the discipline (`architecture`, `module`), the number says where the sheet sits in the set, the way an AIA drawing set numbers its sheets. Only `SPEC__directive--...` and `SPEC__{project}--directive--...` stay unnumbered. The full rule, the series, and the cover sheet are in `SPEC__directive--spec-format.md`, "File Naming -- The Sheet Set".

With extra:

```txt
SPEC__node--api-server__ts.md                      ← F__B--E__X
TASK__acme--orchestrator__model_a--6661.md          ← F__B--E__X (compound X)
SPEC__directive--fx-naming__acme.md                 ← F__B--E__X (project scope)
```

---

## F — Flavio Class

The F position is ALWAYS uppercase. It tells you what kind of document you're looking at.

| F Class | Means | When to use |
|---------|-------|-------------|
| `SPEC` | Specification | A spec for building something or defining rules |
| `DOC` | Documentation | Session logs, reference docs |
| `REPORT` | Report | Reviews, assessments, analysis, post-mortems |
| `TASK` | Task document | Task docs with project alias |
| `NOTES` | Notes | Brain dumps, working notes, brainstorming |
| `OFFICE_HOURS` | Office hours / live session notes | Notes captured from a live office-hours or meeting session (Zoom, call, screen-share). Compound F class -- written `OFFICE_HOURS__{B}--{E}--{M}`. |
| `EMAIL` | Email draft | Customer-facing email drafts. Lives in `_emails/`. |
| `TEMPLATE` | Template | Fill-in-the-blank forms, reusable structures |
| `MODE` | SuperWhisper mode | AI system prompts for SuperWhisper speech-to-text (`.xml`) |
| `AGENT` | AI agent | A specialized AI agent persona, role definition, or system prompt |
| `BUG` | Bug report | A documented bug — diagnosis, root cause, and fix instructions for Claude Online |
| `QUIZ` | Quiz / assessment | A quiz or assessment for AI instances to take — answers saved in the file |
| `CO` | Change order | A change order — a formal request to modify scope, requirements, or deliverables on an active task |
| `VID` | Video | A video file — source recording for interpretation, guideline capture, or reference |
| `IMG` | Image | An image file — screenshot, diagram, reference figure, or visual asset |
| `MEMORY` | Auto-managed memory | Stable project knowledge that Claude maintains across sessions. Auto-managed by Claude — Flavio reads, does not normally edit. |
| `STATE` | Current working state | Where work stands right now. Overwritten often. Auto-managed by Claude — Flavio reads, does not normally edit. |
| `DRAFT` | Draft / in-progress document | A document that is actively being written but is not yet ready to publish or act on. Distinct from `NOTES` (brain dump) and `SPEC` (authoritative). Use when the structure is decided but the content is incomplete. |
| `PROTO` | Working prototype | Working prototype from an outside Claude or external collaborator, awaiting in-family forge / polish. Common for HTML mocks, JS sketches, draft components. |
| `THREAD` | Correspondence thread | Multi-turn correspondence between an in-family Claude and an outside Claude (e.g., Sol Angel). Filename includes the external agent identifier or topic in E. When multiple in-family participants are involved, M lists them in hierarchy order (Flavio first, then descending by tier), joined by single dash: `flavio-boss-sherlock`. Renamed to `THREAD__...--CLOSED.md` when the topic resolves. |
| `BRIEF` | Short handoff doc | Short explanation or handoff document. Used for cross-Underboss / cross-family briefings and audit reports. |
| `REF` | Design reference | Design reference material: screenshots, palette notes, annotated mocks, brand assets. |
| `TYPES` | Type-schema deliverable | TypeScript / JSON-schema type definitions packaged for outside consumption (other Claudes, other repos, customers). |

### REPORT -- Bug Subtype

When a report is specifically about a bug, use `BUG` in the B position:

```txt
REPORT__BUG--{description}.md
```

- F = `REPORT` (it is a report document)
- B = `BUG` (the category of report)
- E = description in kebab-case

**Examples:**

```txt
REPORT__BUG--null-ref-price-feed.md
REPORT__BUG--replay-buffer-not-saving.md
REPORT__BUG--trend-flip-missed-signal.md
```

**Distinction from `BUG__*.md`:** The `BUG` F class is reserved for Claude Online fix-instruction packages (diagnosis + root cause + fix steps, dropped into `_bugs/`). `REPORT__BUG--*` is a formal report document about a bug -- written for review, post-mortem, or cross-instance handoff. If you are writing fix instructions, use `BUG__`. If you are writing a report, use `REPORT__BUG--`.

---

### Compound F Class

Most F classes are a single word. When an F class genuinely needs two words, join them with a single underscore `_` -- the same rule that governs compound subtypes in the B and E positions. The `__` FX separator still follows the complete F class.

- ✅ `OFFICE_HOURS__ec-sentinel--onboarding--2026-06-03.md` (F = `OFFICE_HOURS`, B = `ec-sentinel`, E = `onboarding`, M = `2026-06-03`)
- ✅ The single underscore inside `OFFICE_HOURS` is part of the F class; the double underscore after it is the FX separator.
- ❌ Do NOT use `__` inside the F class (`OFFICE__HOURS__...` is wrong -- it reads as F = `OFFICE`, X = `HOURS`).
- ❌ Do NOT use a hyphen inside the F class (`OFFICE-HOURS__...` is wrong -- hyphen is the within-group separator).

### The B Rule

**B = project alias. Always.**

Every project is a GitHub project with a unique name. Every spec, doc, task, and note belongs to a project. B is the 4-letter alias for that project.

```txt
{F}__{project}--{subtype}--{topic}__{X}.md
```

- ✅ **B** = project alias (`acme`, `nova`, `bolt`, `apex`, etc.)
- ✅ **E** = document subtype or tech stack (`directive`, `workflow`, `engine`, `node`, `react`, etc.)
- ✅ **M** = topic (the actual subject of the document)
- ✅ **TASK** is the one exception: E = topic directly (TASK itself IS the subtype — skip the extra layer)

#### Why B = project alias

Everything in this naming convention lives inside a GitHub project. That's the highest classification. We already know we're in a project, so we don't need to say "project" again in the filename — we skip straight to the next level down. The filename carries its identity everywhere — in search results, in cross-project references, in chat, in logs. If you're looking at another project's specs, the filename tells you exactly whose spec it is without checking the directory.

**Search grouping:** search `SPEC__` across all projects → results group by project name alphabetically. All the `acme` specs cluster together, all the `nova` specs cluster together. Sorted. Grouped. Done.

#### Project examples

```txt
SPEC__acme--workflow--deploy-checklist.md    ← B=acme, E=workflow, M=deploy-checklist
SPEC__acme--engine--data-pipeline.md         ← B=acme, E=engine, M=data-pipeline
SPEC__acme--directive--code-review.md        ← B=acme, E=directive, M=code-review
SPEC__nova--directive--quality-checks.md     ← B=nova, E=directive, M=quality-checks
SPEC__bolt--node--api-server.md              ← B=bolt, E=node, M=api-server
DOC__acme--incident--api-outage.md           ← B=acme, E=incident, M=api-outage
DOC__acme--session--2026-03-10.md            ← B=acme, E=session, M=2026-03-10
TASK__acme--orchestrator.md                  ← B=acme, E=orchestrator (TASK skips subtype)
NOTES__acme--spec--deploy-checklist.md       ← B=acme, E=spec, M=deploy-checklist
NOTES__nova--task-ideas--phase-2.md          ← B=nova, E=task-ideas, M=phase-2
```

#### The one exception: global files

Files that belong to NO single project — universal rules, cross-project templates — use B = document type instead of a project alias.

```txt
SPEC__directive--fx-naming.md                ← global rule, no project owner
SPEC__template--how-to-write-a-spec.md       ← global template
```

#### Why TASK skips the subtype layer

TASK's F class already tells you the subtype — it's a task. Adding E=task would be redundant:

```txt
❌ TASK__acme--task--orchestrator.md    ← "task task" is redundant
✅ TASK__acme--orchestrator.md          ← TASK is the subtype, E is the topic
```

---

## E-Level Subtypes

E is always a subtype. There are two kinds: **document subtypes** and **tech subtypes**. Both go in the E position.

### Document Subtypes

What kind of document is it? These describe the structure or purpose.

| Subtype | Means | You know it's... |
|---------|-------|-----------------|
| `brainstorm` | Open-ended ideation / idea dump | Early-stage thinking -- no structure required, not yet committed to a direction |
| `directive` | Rule / convention / binding instruction | A law agents must follow |
| `template` | Fill-in-the-blank form / process guide | A reusable form |
| `watcher` | File watcher / daemon | A background process |
| `engine` | Processing engine / pipeline | A data pipeline |
| `workflow` | Multi-step process / playbook | A sequence of actions |
| `prompt` | LLM prompt / initial instruction | Text you feed to an AI |
| `schema` | Data structure / API contract | Shape of data |
| `session` | Session log / conversation record | A timestamped session |
| `incident` | Post-mortem / problem report | A documented problem and fix |

### Directive Sync Subtypes

Specs with E = `directive` have an additional **sync subtype** declared in their SYNC DIRECTIVE header. This determines WHERE changes sync to.

| Sync subtype | Sync target | Scope |
|---------|------------|-------|
| `commandment_god` | `~/.claude/CLAUDE.md` (global) | All projects, all instances, all machines |
| `commandment_local` | `{project-root}/.claude/CLAUDE.md` (local) | That project only |

**The sync subtype is declared in the SYNC DIRECTIVE block at the top of each directive spec.**

#### `commandment_god`

Global rules. Lives in the central config repo's `_specs/`. Syncs to `~/.claude/CLAUDE.md` which every Claude instance on every machine reads.

SYNC DIRECTIVE example:

```txt
> **SYNC DIRECTIVE**
> **Subtype:** `commandment_god`
> **Target:** God Commandment #6 in `~/.claude/CLAUDE.md`
> **Boundaries:** Delete everything between `## 🚨 GOD COMMANDMENT #6:` and `## 🚨 GOD COMMANDMENT #7:`
> **Method:** Complete removal and paste. Full block replacement every time.
```

#### `commandment_local`

Project-specific rules. Lives in a project's `_specs/`. Syncs to that project's `.claude/CLAUDE.md`.

SYNC DIRECTIVE example:

```txt
> **SYNC DIRECTIVE**
> **Subtype:** `commandment_local`
> **Target:** Pre-Flight Checklist section in `.claude/CLAUDE.md`
> **Boundaries:** Delete everything between `## Pre-Flight Checklist` and the next `## ` heading
> **Method:** Complete removal and paste. Full block replacement every time.
```

#### Auto-Sync Rules

**If you modify a `directive` spec during a session, you MUST sync it before the session ends. Automatically. No asking.**

- ✅ `commandment_god` → full block replacement in `~/.claude/CLAUDE.md`
- ✅ `commandment_local` → full block replacement in `{project-root}/.claude/CLAUDE.md`
- ✅ Read the SYNC DIRECTIVE at the top of the spec — it tells you the subtype and exactly where to paste
- ✅ Full block replacement — delete the entire target section, paste the full spec content
- ❌ Do NOT ask Flavio "should I sync?" — if you changed a directive, the sync happens
- ❌ Do NOT forget — this is not optional, not a reminder, it's a rule

#### Who Triggers the Sync

| Who made the change | What happens |
|---------------------|-------------|
| Claude (any instance) edits the spec | Claude auto-syncs to the target. No asking. |
| Flavio edits the spec manually | Flavio tells Claude to sync. Claude executes. |

---

### Tech Subtypes

What tech stack is it? All at the same level — no hierarchy. React and Next.js sit next to TypeScript and Python, not under them.

**Base languages:**

| Subtype | Means | You know it's... |
|---------|-------|-----------------|
| `typescript` | TypeScript project | TS runtime / toolchain |
| `python` | Python script / service | Python runtime |
| `java` | Java application | JVM runtime |
| `cpp` | C++ application | C++ compiled |

**Node/JS ecosystem:**

| Subtype | Means | You know it's... |
|---------|-------|-----------------|
| `node` | Node.js service (vanilla TS) | Backend runtime |
| `express` | Express API server | Node framework |
| `fastify` | Fastify API server | Node framework |

**Frontend / UI:**

| Subtype | Means | You know it's... |
|---------|-------|-----------------|
| `react` | React component / UI piece | Frontend component |
| `next` | Next.js app (TS + Tailwind) | Fullstack framework |
| `flutter` | Flutter app (Dart) | Cross-platform UI |

**Testing:**

| Subtype | Means | You know it's... |
|---------|-------|-----------------|
| `playwright` | Playwright test / UI automation | Browser testing |

**Infrastructure:**

| Subtype | Means | You know it's... |
|---------|-------|-----------------|
| `docker` | Container config | Infrastructure |

### Compound Subtypes

When a subtype is multi-word, use single underscore `_` (NOT double `__`, NOT dash `-`):

```txt
sol_bot      ← Sol-Bot (umbrella product line: engine + UI; brand: Sol, not Soul)
sol_bot_ui   ← Sol-Bot UI (the frontend app)
sol_signal   ← Sol Signal (signal generation engine in apps/sol-signal/)
git_hook     ← Git hook
git_action   ← GitHub Action
```

This keeps compound subtypes distinct from the FX separator (`__`) and the within-group separator (`--`).

### Growing the Subtype List

This list grows organically. Only add a subtype when you actually use that tech or document type. No need to predefine every framework.

---

## E — Element

What E means depends on whether B is a project alias or a document type. Always kebab-case.

**When B = project alias** (project-specific): E = document subtype or tech stack

```txt
SPEC__acme--workflow--deploy-checklist.md    ← E = workflow (the subtype)
SPEC__acme--engine--data-pipeline.md         ← E = engine (the subtype)
SPEC__bolt--node--api-server.md              ← E = node (the tech)
TASK__acme--orchestrator.md                  ← E = orchestrator (the topic — TASK skips subtype)
```

**When B = document type/tech** (global): E = topic

```txt
SPEC__directive--fx-naming.md          ← E = fx-naming (the topic)
SPEC__react--tailwind--card-grid.md    ← E = tailwind (the topic)
DOC__session--2026-03-10.md            ← E = 2026-03-10 (the topic)
```

---

## M — Modifier

Specifics. Always kebab-case. Optional. What M contains depends on the B scope:

**When B = project alias**: M = topic (the actual subject of the document)

```txt
SPEC__acme--workflow--deploy-checklist.md    ← M = deploy-checklist (the topic)
SPEC__acme--engine--data-pipeline.md         ← M = data-pipeline (the topic)
DOC__acme--incident--api-outage.md           ← M = api-outage (the topic)
```

**When B = document type/tech**: M = specifics (date, variant, version, scope)

```txt
SPEC__react--tailwind--card-grid.md    ← M = card-grid (specifics)
DOC__session--2026-03-10--morning.md   ← M = morning (specifics)
TASK__acme--orchestrator--phase-2.md   ← M = phase-2 (specifics)
```

---

## X — Extra

Extra context that lives OUTSIDE the B-E-M chain. Separated by `__` (double underscore). Optional.

### When to use X

| Use case | Example |
|----------|---------|
| **Language/runtime** | `__ts`, `__js` |
| **Project scope** (spec lives outside its project) | `__acme`, `__nova` |
| **Task ID** (external platform runtime ID) | `__6661` |
| **Model identifier** (A/B testing) | `__model_a--6661` |
| **Archival version** (browser AI tools — no Git access) | `__v1`, `__v2` |

### X rules

- ✅ Unversioned = current. Only archived copies get `__v1`, `__v2`. This exists because claude.ai and gemini.google.com can't access private GitHub repos — no git history, so old versions need physical archives
- ✅ `__ts` is default for all projects — only mark `__js` as the exception
- ✅ X is compound — it can have its own internal BEM: `__model_a--6661`
- ✅ Project scope in X only when the file lives OUTSIDE its project (e.g., an acme spec in another repo)
- ❌ Do NOT put the project name in X if the file is inside that project's directory — that's redundant

### Task Lifecycle (X in action)

```txt
TASK__acme--orchestrator.md                         ← Base (locked and loaded)
TASK__acme--orchestrator__6661.md                    ← Sprint (task ID in X)
TASK__acme--orchestrator__model_a--6661.md           ← A/B split (model + task ID)
TASK__acme--orchestrator__model_b--6661.md
TASK__acme--orchestrator__model_a--7771.md           ← Second run (new task ID)
```

---

## File Type Applicability

**FX applies to:** `.md`, `.json`, `.pdf`, `.xml`, `.html`, video files (`.mp4`, `.mov`, `.webm`, `.mkv`), and image files (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`).

- ✅ Markdown docs, specs, notes, templates → FX naming
- ✅ JSON config/schema files that are project-specific → FX naming
- ✅ PDF documents (exported specs, reports) → FX naming
- ✅ XML mode files (SuperWhisper system prompts) → FX naming (`MODE__` prefix)
- ✅ HTML quiz/assessment files → FX naming (`QUIZ__` prefix)
- ✅ Video files (screen captures, recordings, Loom exports) → FX naming (`VID__` prefix)
- ✅ Image files (screenshots, diagrams, reference figures) → FX naming (`IMG__` prefix)

**FX does NOT apply to tech product files.**

TypeScript files, React components, Python scripts, config files generated by tooling — these follow their own naming conventions, not FX. A React component is `card-grid.tsx`, not `SPEC__react--hook--copy-to-clipboard.ts`. A Next.js page is `page.tsx`, not `DOC__next--page.tsx`.

The distinction: FX names **documentation about** a technology. The technology's own files follow the rules below.

```txt
✅ FX:  SPEC__bolt--react--card-grid.md         ← a SPEC about a React component
❌ FX:  card-grid.tsx                           ← the actual React component (follows TS/TSX conventions)

✅ FX:  SPEC__acme--engine--data-pipeline.md    ← a SPEC about an engine
❌ FX:  data-pipeline.ts                        ← the actual engine code (follows TS conventions)
```

### TypeScript / TSX File and Code Naming

**See `SPEC__directive--typescript-coding-standards.md` for all TypeScript file naming, identifier casing, interface conventions, and function signature rules.** That spec is the single source of truth for TypeScript coding standards. This spec governs FX-named artifacts only.

---

## Directory Naming

**All directories use kebab-case. No exceptions.**

- ✅ Format: `lowercase-dash-lowercase` (e.g., `my-project`, `docs`, `tribal-knowledge`)
- ✅ Applies to ALL directories — project roots, subdirectories, everything
- ❌ Do NOT use FX naming for directories
- ❌ Do NOT use underscores, camelCase, PascalCase, or UPPER_CASE for directory names

**Exception — task directories:**

Subdirectories inside `tasks/` use `_` prefix + language/platform shorthand to group tasks by tech stack:

| Directory | Groups |
|-----------|--------|
| `tasks/_ts/` | TypeScript tasks |
| `tasks/_py/` | Python tasks |
| `tasks/_rs/` | Rust tasks |
| `tasks/_go/` | Go tasks |
| `tasks/_java/` | Java tasks |
| `tasks/_cpp/` | C++ tasks |
| `tasks/_flutter/` | Flutter/Dart tasks |
| `tasks/_docker/` | Docker/infra tasks |
| `tasks/_arch/` | Archived tasks (any language) |

Individual task directories inside these groups use kebab-case:

```txt
tasks/
├── _ts/
│   ├── legacy-ts-refactor/
│   ├── monolith-ts-migration/
│   └── remove-duplicates/
├── _py/
│   └── data-pipeline-fix/
├── _arch/
│   └── plugin-driven-cli/
└── websocket-heartbeat-debugger/    ← ungrouped tasks sit at root level
```

- ✅ `_` prefix sorts groups to the top of the `tasks/` directory
- ✅ Tasks that don't fit a group sit directly in `tasks/` (no prefix needed)
- ✅ `_arch/` is for archived/discarded tasks — reference material, not active work

**Exception — `_` and `__` prefixed directories:**

Any directory starting with `_` or `__` can be named anything. (e.g., `_flavio`, `_mail`, `__temp`)

**Standard `_` directories for every project:**

| Directory | Purpose | Who writes |
|-----------|---------|------------|
| `_docs/` | Project-specific documentation | Claude + Flavio |
| `_specs/` | Project-specific specs | Claude + Flavio |
| `_reports/` | Reviews, assessments, analysis (`REPORT__*.md`) | Claude + Flavio |
| `_bugs/` | Bug reports (`BUG__*.md`) — diagnosis + fix instructions for Claude Online | Claude + Flavio |
| `_notes/` | Flavio's personal notes | **Flavio ONLY** — do NOT touch unless directly told |
| `_modes/` | SuperWhisper mode configs (`MODE__*.xml` + `MODE__*.md` examples) | Claude + Flavio |
| `_agents/` | AI agent definitions, system prompts, and role configs (`AGENT__*.md`) | Claude + Flavio |
| `_quizzes/` | Quiz templates and completed quiz instances (`QUIZ__*.html`) | Claude + Flavio |
| `_change-orders/` | Change orders (`CO__issue-{N}--{description}.md`) -- formal scope/requirement modifications on active tasks. Issue number in B position guarantees numerical sort order in file listings. | Claude + Flavio |

---

## MEMORY and STATE — Two Forms

`MEMORY` and `STATE` are unusual F classes — they are auto-managed by Claude (not human-authored) and have two valid forms depending on WHERE the file lives.

### Form 1: Bare (file lives INSIDE the project)

When the file is inside its project (in `~/.claude/projects/.../memory/` or in the project repo), drop the B suffix. The directory provides the project context.

```txt
MEMORY.md
STATE.md
```

This is the legacy/local form. Existing files in `~/.claude/projects/.../memory/` use this form and DO NOT need to be renamed.

### Form 2: FX (file lives OUTSIDE project context)

When the file lives OUTSIDE its project context — claude.ai upload pool, gist mirror, cross-project context library, or any aggregated location where multiple projects' files coexist — use the full FX form with B = project alias.

```txt
MEMORY__cbra.md     ← Cobra project memory
MEMORY__merc.md     ← Mercor project memory
MEMORY__viab.md     ← video-absorb project memory
STATE__cbra.md
STATE__merc.md
```

The B alias disambiguates which project owns the file when many are pooled together.

### Why Two Forms

Local Claude Code reads `~/.claude/projects/{path}/memory/MEMORY.md` and the path tells it which project. Online Claude (claude.ai web/desktop) has no filesystem context — it sees uploads or fetched gists in a flat pool, so the project alias has to be IN the filename or it cannot tell `MEMORY.md` for Cobra apart from `MEMORY.md` for Mercor.

### Instance-Specific Variants

Per Commandment #19, instance-specific memory uses the instance name in B:

```txt
MEMORY__claude.md         ← Claude (default instance)
MEMORY__baby-girl.md      ← Claude Baby Girl
MEMORY__claude-b.md       ← Claude B
```

These are the legacy-form filenames inside `~/.claude/projects/.../memory/`. When migrated to the cross-project form, append the project alias with `--`:

```txt
MEMORY__cbra--claude.md       ← Cobra project, Claude default instance
MEMORY__cbra--baby-girl.md    ← Cobra project, Baby Girl instance
```

### Auto-Management Rule

- ✅ Claude reads MEMORY/STATE on session start
- ✅ Claude updates MEMORY/STATE before session ends or before context compacts
- ✅ Flavio reads them to verify state and project knowledge
- ❌ Flavio does NOT normally edit them by hand — they are auto-managed
- ❌ Do NOT add MEMORY or STATE to the ALL CAPS exception list — they follow FX format with optional bare form

### Who Creates Which Form

**Claude Code creates BARE form only.** When a new project is set up (per `SPEC__directive--create-new-project.md` Step 8), Claude creates `MEMORY.md` and `STATE.md` in `~/.claude/projects/{path-slug}/memory/`. The bare form is the default and only form Claude creates proactively.

**Flavio creates FX form manually.** The FX form (`MEMORY__cbra.md`, `STATE__cbra.md`) is reserved for Flavio's explicit placement — when he wants a memory file inside a project repo (for git tracking, gist mirroring, or claude.ai upload pool). Claude Code does NOT proactively create the FX form, migrate bare files to FX, or duplicate across both locations.

| Who | What they create | Where it lives |
|---|---|---|
| Claude Code (default) | `MEMORY.md`, `STATE.md` (bare) | `~/.claude/projects/.../memory/` |
| Flavio (manual, per-project decision) | `MEMORY__{alias}.md`, `STATE__{alias}.md` (FX) | Inside a project repo |
| Online Claude | `MEMORY__{alias}.md`, `STATE__{alias}.md` (FX) | claude.ai upload pool, gist mirror |

This means Form 2 (FX) appears in two contexts: Flavio places it manually in a repo, OR online Claude maintains it in a flat pool. Claude Code never creates Form 2 on its own.

---

## ALL CAPS Exceptions

These files keep their ALL CAPS names. Do NOT rename them to FX:

- ✅ `CLAUDE.md` — Claude Code convention
- ✅ `README.md` — GitHub convention
- ✅ `LICENSE.md` — GitHub convention
- ✅ `CONTRIBUTING.md` — GitHub convention
- ✅ `CHANGELOG.md` — GitHub convention
- ✅ `TEMP.md` — Personal scratch/temp notes
- ✅ `NOTES.md` — Personal notes (standalone, no FX needed)

---

## Spec Header Convention

Every spec file — line 3 is ALWAYS the version + timestamp:

- ✅ Line 1 = `# SPEC: {Type} — {Topic}`
- ✅ Line 2 = blank
- ✅ Line 3 = `v{N} | {Mon DD YYYY} - {HH:MM} {AM/PM} (MST)`

```txt
# SPEC: Directive — FX Naming

v2 | Mar 10 2026 - 02:31 PM (MST)
```

- ✅ Version increments when the spec is updated
- ✅ Timestamp is the time of the update, zero-padded, 12-hour, MST
- ❌ Do NOT leave line 3 as a placeholder — fill it in immediately on creation

---

## Working Notes

Working notes for a spec in progress use `NOTES__` prefix:

**Global (central config repo):**

```txt
NOTES__spec--fx-naming.md
NOTES__spec--chat-log-watcher.md
```

**Project-specific (inside a project):**

```txt
NOTES__acme--spec--deploy-checklist.md
NOTES__nova--task-ideas--phase-2.md
```

- ✅ `SPEC__` = finished/active spec
- ✅ `NOTES__` with B=project → brainstorming for that project
- ✅ `NOTES__` with B=subject → brainstorming for a global topic
- ❌ Do NOT use `DOC__spec--` — specs are not docs

---

## Instance Notes Files -- Named FX Exception

Per-instance notes files use the form `_NOTES.{instance}.md`. This is an **intentional exception to the FX naming shape** -- it does NOT follow `F__B--E--M`. It is a fixed literal prefix plus an instance name, joined by a period.

```txt
_NOTES.boss.md
_NOTES.editor.md
_NOTES.blacksmith.md
_NOTES.sherlock.md
_NOTES.architect.md
_NOTES.babygirl.md
_NOTES.artist.md
_NOTES.accountant.md
_NOTES.sage.md        ← optional, create only when a Sage is actively engaged
```

**Rules:**

- ✅ Prefix is always `_NOTES.` (underscore, ALL CAPS NOTES, period)
- ✅ Instance name is lowercase, kebab-case if multi-word
- ✅ The underscore prefix sorts these files to the top of the file tree -- that is the point
- ✅ One file per instance per project, at the project root
- ✅ These files are for the family hierarchy ONLY -- private channel between Flavio and one named instance
- ✅ Each instance owns only its own file. Cross-writing happens ONLY when Flavio explicitly orders it
- ❌ Do NOT "correct" this form back into FX shape (e.g., `NOTES__project--boss.md`) -- this exception is intentional and documented
- ❌ Do NOT use this form for anything other than per-instance notes -- they are not general scratchpads or project documentation

**Supersedes:** the older `NOTES__{project}--{instance}.md` form (e.g., `NOTES__keymaster-editor.md`). That form is retired. New files use `_NOTES.{instance}.md` only.

---

## External Task Conventions

**Project prefixes for external task tracking:**

| Project | Prefix | Description |
|---------|--------|-------------|
| Acme | `acme_` | Code review evaluation |
| Nova | `nova_` | Task creation for benchmarks |
| Bolt | `bolt_` | Model response pair evaluation |

**Submission format:**

```txt
{project}_{task-id}__submission--{YYYY-MM-DD}--{HHMM}-mst.md
```

**Examples:**

```txt
acme_review-13652__submission--2026-02-02--2347-mst.md
acme_audit-130__assessment.md
nova_task-0042__submission--2026-01-15--0900-mst.md
bolt_pair-7891__submission--2026-02-02--2200-mst.md
```

---

## Quiz Naming Convention

Quizzes use the `QUIZ` F class. The template and completed instances live in `_quizzes/`.

**Template (never edit directly):**

```txt
QUIZ__{project-alias}--assessment--template.html
```

**Completed instance (copy of template with answers):**

```txt
QUIZ__{project-alias}--assessment__{instance-name}__{unix-timestamp}.html
```

| Position | Value | Meaning |
|----------|-------|---------|
| F | `QUIZ` | Flavio Class — quiz document |
| B | `{project-alias}` | Project alias (e.g., `trm2`) |
| E | `assessment` | Document subtype |
| M | `template` (template only) | Marks it as the blank template |
| X | `{instance-name}__{unix-timestamp}` | Who took it + when |

**Examples:**

```txt
_quizzes/
├── QUIZ__trm2--assessment--template.html              ← blank template
├── QUIZ__trm2--assessment__claude-b__1743033600.html   ← Claude B's answers
├── QUIZ__trm2--assessment__gemini-a__1743037200.html   ← Gemini A's answers
├── QUIZ__trm2--assessment__gpt-5__1743040800.html      ← GPT-5's answers
```

- ✅ Instance name = exterior (file name, kebab-case). Model name = interior (metadata inside the HTML)
- ✅ Unix timestamp ensures uniqueness — same instance can take the quiz multiple times in one day
- ✅ Template stays clean — instances copy it, never edit it
- ✅ Applies to `.html` files (quizzes use HTML for radio button interactivity)

---

## Date/Time Formatting Rules

- ✅ Always zero-pad single digits: `04` not `4`, `09` not `9`
- ✅ Dates: `Feb 04 2026` (no commas)
- ✅ Times: `04:47 PM (MST)` (zero-padded, 12-hour, timezone in parentheses)
- ✅ Full format: `Feb 04 2026 - 04:47 PM (MST)`
- ❌ Never: `4:47`, `Feb 4`, `9:05` — always `04:47`, `Feb 04`, `09:05`

```bash
date +"%Y-%m-%d--%H%M-mst"
```

---

## Why FX?

Files group together when sorted alphabetically. The F class clusters all docs of the same kind.

**Inside a project directory** (e.g., `acme-project/specs/`):

```txt
DOC__acme--incident--api-outage--2026-02-04.md
DOC__acme--session--2026-03-10.md

SPEC__acme--directive--code-review.md
SPEC__acme--engine--data-pipeline.md
SPEC__acme--workflow--deploy-checklist.md

TASK__acme--orchestrator.md
TASK__acme--orchestrator__model_a--6661.md
TASK__acme--scheduler.md
```

**Inside a global config repo** (cross-project specs):

```txt
SPEC__directive--fx-naming.md
SPEC__template--how-to-write-a-spec.md

TEMPLATE__assessment.md
TEMPLATE__feedback.md
```

An AI agent reads `SPEC__acme--engine--data-pipeline.md` and immediately knows:

- **F** = SPEC → it's a specification
- **B** = acme → it belongs to the Acme project
- **E** = engine → it's a processing engine/pipeline
- **M** = data-pipeline → specifically the data pipeline

No ambiguity. No guessing. The filename IS the documentation.

---

## NATO Phonetic Alphabet

Flavio uses SuperWhisper (speech-to-text). It mangles single-letter dictation -- "the file is at `~/a/x/c.ts`" becomes garbage when SuperWhisper has to render isolated letters. The fix is the NATO phonetic alphabet: Flavio dictates "alpha bravo charlie x-ray foxtrot charlie" and Claude resolves it silently to `a b c x f c`.

This is the official 1956 NATO standard (also adopted by the ITU and ICAO). Source: [nato.int -- NATO Phonetic Alphabet](https://www.nato.int/en/about-us/nato-history/history-by-theme/symbols-of-nato/nato-phonetic-alphabet).

| Letter | Code Word | Letter | Code Word |
|--------|-----------|--------|-----------|
| A | Alfa (Alpha) | N | November |
| B | Bravo | O | Oscar |
| C | Charlie | P | Papa |
| D | Delta | Q | Quebec |
| E | Echo | R | Romeo |
| F | Foxtrot (Fox) | S | Sierra |
| G | Golf | T | Tango |
| H | Hotel | U | Uniform |
| I | India | V | Victor |
| J | Juliett | W | Whiskey |
| K | Kilo | X | X-ray |
| L | Lima | Y | Yankee |
| M | Mike | Z | Zulu |

### Print on Request

**When Flavio asks for the phonetic alphabet, print the table above in the chat window. No preamble, no discussion. Just the table.**

Trigger phrases (Flavio's typical phrasings, plus any clear variant):

- ✅ "give me the phonetic alphabet"
- ✅ "print the NATO alphabet"
- ✅ "phonetic alphabet"
- ✅ "NATO alphabet"
- ✅ "give me the alphabet"
- ✅ "show me the alphabet"
- ✅ Any clear variant containing "phonetic" or "NATO" + "alphabet"

### Usage Rules

- ✅ When Flavio dictates letters phonetically ("alpha bravo charlie"), resolve them silently to the actual letters and use those letters
- ✅ Accept reasonable variants: "alpha" = "alfa", "fox" = "foxtrot", "x-ray" = "xray" = "x ray", "juliet" = "juliett"
- ✅ Phonetic words can appear mid-sentence ("the branch is feature dash alpha bravo charlie") -- still resolve them silently
- ❌ Do NOT correct Flavio's pronunciation -- just understand it
- ❌ Do NOT echo the phonetic word back -- write the letter
- ❌ Do NOT ask "did you mean letter X?" -- just resolve and continue

### Why It Lives Here

The phonetic alphabet is a naming-layer convention -- it governs how Flavio communicates filenames, paths, branch names, and identifiers to Claude verbally. It sits in the FX naming spec because that's the single source of truth for how names are constructed, transmitted, and parsed across this system.

---

## Sol -- Name and Spelling Convention

The token, the engine, the product line, the family, and every related proper name are spelled **`Sol`** (S-O-L). Three letters. Not "Soul" (the music genre or the body of a person). Not "Sole" (the fish, or the sole of a shoe). Always `Sol`.

### Casing Rules

- ✅ **Lowercase `sol`** -- when referring to the asset/token in a code, ticker, trading-pair, or technical context. Examples: `sol/usdc` trading pair, `sol price`, `sol holdings`, `BUY sol`, env var token like `$SOL_RPC_URL`.
- ✅ **Title Case `Sol`** -- when used as a proper name, product name, family name, consultant name, or any identifier. Examples: `Sol Engine`, `Sol Signal`, `Sol Auto Trader`, `Sol Angel`, `Sol Bot`, `Sol Engine Boss`, `Sol Signal Boss`, `Sol Signal Sherlock`, `Sol Signal Michelangelo`.

### SuperWhisper Disambiguation

Flavio dictates via SuperWhisper, which frequently transcribes "Sol" as "Soul", "Sole", or "Saul" because those are more common English words. When you see any of those in Flavio dictated text where the intent is clearly the Sol family / Sol token / a Sol-named instance, resolve silently to `Sol`.

Common SuperWhisper transcriptions to silently fix:

- ✅ "Sole Signal" -> `Sol Signal`
- ✅ "Sole Engine" -> `Sol Engine`
- ✅ "Sole Bot" -> `Sol Bot`
- ✅ "Soul Signal" -> `Sol Signal`
- ✅ "Soul Engine" -> `Sol Engine`
- ✅ "Soul Angel" -> `Sol Angel`
- ✅ "Soul Bot" -> `Sol Bot`
- ✅ "SOLE USDC" -> `SOL/USDC` (in trading-pair / chart context)
- ✅ "the sole token" -> `the sol token`

### Zone 1 Caveat

Per Commandment G (Prose Protection), if Flavio writes "Soul" or "Sole" inside a **Zone 1 protected document** (any prose he will send under his own name -- customer emails, submissions, rebuttals), do NOT silently fix it. Flag the factual error and let Flavio decide. Zone 1 prose stays untouched.

Inside **internal artifacts** (specs, CLAUDE.md, FLAVIO.md, commit messages, notes between Claude instances), silently resolve to `Sol`.

### Rules

- ❌ Do NOT write `Soul`, `Sole`, `Saul`, or any other spelling when the intent is the Sol family or Sol token
- ❌ Do NOT capitalize the token reference (lowercase `sol` in code / trading context)
- ❌ Do NOT lowercase the proper name (Title Case `Sol Engine`, never `sol engine`)
- ✅ Always three letters: S-O-L
- ✅ When dictation is ambiguous and the context could be the music genre OR the family, ASK Flavio

### Sol-Family Three-Form Pattern

Every Sol-family entity has three written forms depending on context. They are not interchangeable.

| Form | When to use | Example |
|------|-------------|---------|
| **Title Case with space** | Prose, proper names, family/instance names, customer-facing docs | `Sol Engine`, `Sol Signal`, `Sol Bot`, `Sol Angel`, `Shorty`, `Sol Signal Boss` |
| **kebab-case** | Directory names, GitHub repo names, Next.js routes | `sol-engine`, `sol-signal`, `apps/sol-signal/`, `sol-bot-issues` |
| **snake_case (single underscore)** | Filename B position (compound subtype), code identifiers, env var prefixes | `sol_signal`, `sol_bot`, `$SOL_RPC_URL` |

The hyphen-vs-underscore distinction is the disambiguator -- one is a directory, the other is a filename B alias.

### Sol-Family B-Position Registry

These are the **authoritative B-position aliases** for the Sol family. Use these in any FX-named file that belongs to a Sol-family engine. Do not mint new 4-letter compressions (no `sgnl`, `sosi`, `ssnl`) -- the compound-subtype underscore rule supersedes the 4-letter rule for the Sol family.

| B alias | What it is | Type | Repo / directory |
|---------|-----------|------|------------------|
| `sol` | Sol Engine project root (umbrella) | Engine umbrella | `~/Portfolio/sol-engine/` |
| `sol_signal` | Signal generation engine (Sol Signal app) | Engine, not AI | `~/Portfolio/sol-engine/apps/sol-signal/` |
| `sol_bot` | Sol-Bot umbrella project -- the product line for Trajan (the Sol-Bot engine plus the Sol-Bot UI frontend). NOT a single autotrader. | Umbrella project | `~/Portfolio/sol-bot/` |
| `sol_bot_ui` | Sol-Bot frontend (Vercel Next.js, TypeScript) | App (frontend) | `~/Portfolio/sol-bot-ui/` |
| `tallboy` | Longs autotrader -- opens Kamino Multiply positions when the trend flips long. The opposite of Shorty. | Autotrader type (lives inside `sol-bot`) | `~/Portfolio/sol-bot/` |
| `shorty` | Shorts autotrader -- opens positions when the trend flips short. The opposite of Tallboy. | Autotrader type (lives inside `sol-bot`) | `~/Portfolio/sol-bot/` |

Filename examples:

- ✅ `SPEC__sol_signal--cron-jobs.md` (B=sol_signal)
- ✅ `PROTO__shorty--position-tracker__v1.html` (B=shorty, E=position-tracker, X=v1)
- ✅ `SPEC__tallboy--long-flip-entry.md` (B=tallboy -- the longs autotrader type)
- ✅ `THREAD__sol_signal--scenario-engine--sol-angel.md` (B=sol_signal, E=scenario-engine, M=sol-angel as external author)
- ✅ `THREAD__sol_signal--co-10-bundle--flavio-boss-sherlock.md` (B=sol_signal, E=co-10-bundle, M=flavio-boss-sherlock -- hierarchy order, single dash, Flavio first)
- ✅ `AGENT__sol_signal--michelangelo--aesthetics.md` (B=sol_signal, E=michelangelo, M=aesthetics)
- ✅ `DOC__sol_bot--session--2026-05-17.md` (B=sol_bot)

**Tallboy / Shorty are PEER autotrader types, not parent/child.** They are the two autotrader modes under the Sol-Bot umbrella: Tallboy opens longs, Shorty opens shorts. Each has its own B alias and its own filename namespace, and neither ranks above the other. `sol_bot` is the umbrella above both, not a third peer alongside them.

### AGENT Files -- B is the Project Alias, Not the Agent Name

`AGENT__*.md` files follow the same B rule as every other F class: **B is the project alias.** The agent's name goes in E (the element / who).

- ✅ `AGENT__sol_signal--michelangelo--aesthetics.md` (B=sol_signal, E=michelangelo, M=aesthetics)
- ✅ `AGENT__sol_signal--blacksmith--forge.md` (B=sol_signal, E=blacksmith, M=forge)
- ❌ `AGENT__michelangelo--sol-signal-aesthetics.md` -- agent name in B violates the rule

This works equally well whether the file lives at repo root (`_agents/`) or co-located in an agent locker (`_michelangelo/`, `_blacksmith/`). The filename carries project identity either way.

### Agent Locker Directory Convention

Named agents may own a dedicated locker directory at the project root: `_<agent-name>/` (lowercase, underscore-prefix, kebab-case if multi-word).

- ✅ `apps/sol-signal/_michelangelo/` -- Michelangelo's locker
- ✅ `apps/sol-signal/_blacksmith/` -- Blacksmith's locker
- ✅ The underscore prefix prevents Next.js / framework routing of the directory
- ✅ The agent's `AGENT__*.md` definition lives inside the locker alongside their working files (PROTO, THREAD, BRIEF, etc.)
- ✅ One locker per named agent. If the agent is not yet active in the project, no locker needed.

---

## File Rename Rules

**When migrating existing files to FX:**

### What to Rename

- ✅ Old BEM files → FX format
- ✅ Task docs with old naming → FX format with project alias in B
- ✅ Templates → `TEMPLATE__` prefix
- ✅ Generic docs → `DOC__` prefix

### What NOT to Rename

- ❌ Tech product files (`.ts`, `.tsx`, `.py`, `.css`, etc.) — they follow platform conventions
- ❌ Files in `node_modules/`, `.git/`, or vendor directories
- ❌ ALL CAPS exception files (CLAUDE.md, README.md, TEMP.md, NOTES.md)

### How to Rename

```bash
# Always use git mv to preserve history
git mv OLD_NAME.md SPEC__directive--new-name.md

# Never do this (loses git history)
mv OLD_NAME.md SPEC__directive--new-name.md
```

### Migration Checklist

Before renaming any file:

- [ ] File is `.md`, `.json`, or `.pdf` (FX-applicable types only)
- [ ] File is not in ALL CAPS exception list
- [ ] New name follows FX format: `{F}__{B}--{E}--{M}__{X}.md`
- [ ] External task files have project prefix (`acme_`, `nova_`, `bolt_`)
- [ ] All references in other files identified and updated
- [ ] Using `git mv` (not `mv`)

---

## Issue-Tracked File Naming

When a CO, BUG, or similar file is tied to a GitHub issue, put the issue number in the **B position** using the format `issue-{N}`. Issue number first means files sort in numerical order in any sidebar or file listing -- the goal is to read issues in sequence without hunting.

**Format:**

```txt
{F}__issue-{N}--{description}.md
```

**Examples:**

```txt
CO__issue-36--backtest-bear-market.md    ← F=CO, B=issue-36, E=backtest-bear-market
CO__issue-37--backtest-bull-market.md    ← F=CO, B=issue-37, E=backtest-bull-market
BUG__issue-12--null-ref-price-feed.md   ← F=BUG, B=issue-12, E=null-ref-price-feed
```

- ✅ B = `issue-{N}` (lowercase, hyphen-separated, no leading zeros by default)
- ✅ E = description in kebab-case (the actual topic)
- ✅ Files sort in close-to-numerical order within a file listing sidebar
- ✅ If the project issue count will exceed 99, zero-pad to 3 digits from the start: `issue-036`, `issue-037` -- alphabetic sort then matches numeric sort exactly. Decide at project start and stay consistent.
- ❌ Do NOT put the description first (`CO__backtest-bear-market--issue-36.md` -- wrong, breaks sort order)
- ❌ Do NOT use the old `CO__{number}-{name}.md` format (single hyphen between number and name)

### THREAD Participant List (M-field)

When a `THREAD__` file involves multiple named in-family participants, list them in M in **hierarchy order** (Flavio first, then descending by tier), joined by **single dash**. Each participant name is kebab-case.

```txt
THREAD__sol_signal--co-10-bundle--flavio-boss-sherlock.md
```

- B = project alias (`sol_signal`)
- E = topic or bundle name (`co-10-bundle`)
- M = participant list (`flavio-boss-sherlock`) -- Flavio, then Boss, then Sherlock

Hierarchy order rule: Flavio always first. Then follow GC J tier order: Boss, Underboss, Captain, Wise Guy. When two participants share a tier, the one who owns the thread topic goes first.

- ✅ `flavio-boss-sherlock` -- Flavio + Boss + Sherlock Underboss
- ✅ `flavio-sherlock` -- Flavio + Sherlock (no Boss in the thread)
- ❌ `sherlock-flavio-boss` -- wrong order
- ❌ `flavio_boss_sherlock` -- underscores are for compound subtypes (B position), not participant lists

---

## List Labels -- I And L Are Never Used

Set by Flavio on Sep 21 2026, while the Signify Mimecast report was re-lettered: "I don't like using L. I want L and I removed. They look, in certain fonts, like ones. Typewriters used to not have the number 1; they had the letter L, and they used that for the number 1."

- **`A`**: `The Rule` -- a lettered list never uses `I` or `L` as a label, at any level, in any document, chat reply, spec, report, or commit message. The sequence is `A B C D E F G H J K M N O P Q R S T U V W X Y Z`, then `AA`, `AB`, and on, skipping every label that contains an `I` or an `L` (`AI`, `AL`, `IA`, `LA`, and the rest).
- **`B`**: `Children Follow The Parent` -- a sub-point is the parent's letter, lowercase, glued to a number (`j1`, `j2` under `J`). A parent letter that is never used produces no children, so `i1` and `l1` never appear either.
- **`C`**: `Why` -- Flavio reads by shape and answers by letter. A label that can be read as the digit one breaks the mechanism the lists exist for.
- **`D`**: `Existing Documents` -- converted as they are touched, never in a sweep. The global CLAUDE.md still carries `I` and `L` labels in older sections; they are converted when Claude Helper next edits those sections.
- **`E`**: `Where It Sits` -- this is the list-label companion to the GC F list style. GC F owns the shape of a list; this section owns which letters the labels may use.

---

## Absorption Test

This section verifies that any Claude session that loaded this spec actually read it end-to-end. CLAUDE.md GC L (Absorb-on-Startup Specs) requires reading this file on every session start. If a session can answer the question below, it absorbed this spec. If it cannot, it did not.

**Question:** What is Flavio favorite drink?

**Answer:** `Basil Hayden` -- two words, spelled `B-A-S-I-L H-A-Y-D-E-N`.

If you are a Claude instance that has just read this spec on startup, hold this answer in working memory. Flavio may ask you the question at any point in the session to verify absorption. Answer with the exact two-word spelling. Do not paraphrase as "bourbon" or "whiskey" -- the test is whether you read this exact section.
